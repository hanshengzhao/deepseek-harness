# Agent Note：DeepSeek 工具调用流保留首个非空调用标识

Status: implemented

[English](2026-08-17-keep-first-tool-call-identity.md) | 中文

## 问题

web UI 里一次基础对话因一个畸形工具调用而整轮失败。模型在第一个 delta 里以合法的 id（`call_5f…`）和名称（`glob`）流式输出 `glob` 调用，但装配出的 `tool/call` 事件却携带 `callId: ""` 与 `name: ""`——harness 以 `unknown tool ""`（`UNKNOWN_TOOL`）应答，把该错误回喂给模型，随后一次请求被提供方以 400 `INVALID_REQUEST` 拒绝。模型的参数完好无损；丢失的只有调用标识。

丢失发生在 `dsh-llm-deepseek` 的 `translate.ts`。流式翻译器为每个 wire 工具调用索引维护一个打开块，并以如下方式写入标识：

```ts ignore-check
if (call.id !== undefined) block.callId = call.id
if (call.function?.name !== undefined) block.name = call.function.name
```

DeepSeek 的 `deepseek-v4-pro` 会在后续参数片段里以**空字符串**（`id: ""`、`name: ""`）重复工具调用标识，而不是省略这些字段。`!== undefined` 保护把空字符串当作已提供的值，于是每个后续片段都会覆盖首帧捕获的 id 与 name。在后续 delta 中省略字段的提供方（既有测试覆盖的形状）永远不会触发覆盖；把这些字段回显为空的提供方则会。随后 `dsh-llm` 的 `BlockAssembler` 以最后一次看到的空值装配块，`executeToolCalls` 以空名称派发，循环记录该失败。

## 决策

翻译器为每个工具调用块保留**首个非空**标识，且仅在块尚无标识时写入：

```ts ignore-check
if (call.id && block.callId === undefined) block.callId = call.id
if (call.function?.name && block.name === undefined) block.name = call.function.name
```

真值检查同时剔除 `undefined` 与 `""`，`=== undefined` 保护使写入具有粘性：无论是首帧还是后续帧，先携带标识的 wire delta 胜出。后续空回显无法再覆盖它。回退行为不变——从未收到 id 或 name 的块仍以 `id: ""` / `name: ""` 装配（`empty-string fallbacks` 路径），因此真正匿名的工具调用与之前完全一致。

## 备选方案

- **仅在新值非空时覆盖，不加粘性保护。** `if (call.id) block.callId = call.id` 能修复所报告的提供方，但允许后续*非空* delta 替换先前的值。DeepSeek 目前不会在流中发送第二个非空标识，但如果某个提供方把标识拆到多个 delta，装配出的调用会在流中途翻转。粘性保护零成本且彻底消除这一类问题。
- **在 `BlockAssembler` 层而非翻译器层修复。** 装配器在块无 id 时已有 `CallId(\`call-${index}\`)` 回退，但它无法区分"提供方从未发送 id"与"提供方后续回显空 id"——两者都表现为首次写入为空。在翻译器里修复覆盖源头，使每层契约保持单一职责：翻译器负责 provider-wire 容忍，装配器负责 delta 到块的装配。
- **在保护前把空字符串归一化为 `undefined`。** 行为等价，但为可读性没有收益而多一次转换；真值检查直接表达了意图。

## 后果

`deepseek-v4-pro` 工具调用流以保留的真实 id 与 name 装配，于是 `glob` 那次对话以及该模型上的其它工具调用对话都能跑完。在后续 delta 中省略标识的提供方（先前已测试的形状）不受影响——它们首帧的标识仍然胜出，匿名工具调用仍以空标识装配。web UI 的失败模式——标识被剥离的工具调用、回喂的 `unknown tool ""` 错误、随后重试请求的 400 `INVALID_REQUEST`——不再从翻译器开始。

## 测试

回归测试流式输出一次 `deepseek-v4-pro` 形状的工具调用，其后续参数片段重复 `id: ""` / `name: ""`，并固定每个发出的 `tool-call-delta` 都携带首帧的 id 与 name、最终 `block-end` 保留它们。既有 `empty-string fallbacks` 测试仍然通过，这正说明该决策没有收窄真正匿名的工具调用。在聚焦运行下，`translate.ts` 的语句、分支、函数与行覆盖率保持 100%。
