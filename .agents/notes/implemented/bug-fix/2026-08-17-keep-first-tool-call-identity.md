# Agent Note: DeepSeek tool-call streams keep the first non-empty call identity

Status: implemented

English | [中文](2026-08-17-keep-first-tool-call-identity.zh.md)

## Problem

A basic conversation in the web UI failed the turn on a malformed tool call. The model streamed a `glob` call with a valid id (`call_5f…`) and name (`glob`) on its first delta, but the assembled `tool/call` event carried `callId: ""` and `name: ""` — the harness answered `unknown tool ""` (`UNKNOWN_TOOL`), fed that error back to the model, and the following request died with a 400 `INVALID_REQUEST` from the provider. The model's arguments were intact; only the call identity had been lost.

The loss happened in `dsh-llm-deepseek`'s `translate.ts`. The stream translator kept one open block per wire tool-call index and wrote the identity with:

```ts ignore-check
if (call.id !== undefined) block.callId = call.id
if (call.function?.name !== undefined) block.name = call.function.name
```

DeepSeek's `deepseek-v4-pro` repeats the tool-call identity on later argument fragments as **empty strings** (`id: ""`, `name: ""`) instead of omitting the fields. The `!== undefined` guards treat an empty string as a present value, so each later fragment overwrote the id and name captured on the first delta. A provider that omits the fields on later deltas (the shape the existing tests exercised) never hit the overwrite; a provider that echoes them empty did. `dsh-llm`'s `BlockAssembler` then assembled the block from the last-seen empty values, `executeToolCalls` dispatched against the empty name, and the loop recorded the failure.

## Decision

The translator keeps the **first non-empty** identity per tool-call block, and only while the block has none:

```ts ignore-check
if (call.id && block.callId === undefined) block.callId = call.id
if (call.function?.name && block.name === undefined) block.name = call.function.name
```

A truthy check drops both `undefined` and `""`, and the `=== undefined` guard makes the write sticky: whichever wire delta carries the identity first wins, whether it is the first fragment or a later one. Later empty echoes can no longer clobber it. The fallback behavior is unchanged — a block that never receives an id or name still assembles with `id: ""` / `name: ""` (the `empty-string fallbacks` path), so a genuinely anonymous tool call keeps working exactly as before.

## Alternatives considered

- **Overwriting only when the new value is non-empty, without the stickiness guard.** `if (call.id) block.callId = call.id` fixes the reported provider but lets a later *non-empty* delta replace an earlier one. DeepSeek does not stream a second non-empty identity today, but a provider that split the identity across deltas would flip the assembled call mid-stream. The stickiness guard is free and removes that class entirely.
- **Repairing at the `BlockAssembler` level instead of the translator.** The assembler already carries the fallback `CallId(\`call-${index}\`)` when a block has no id, but it cannot distinguish "provider never sent an id" from "provider echoed an empty id later" — both look like an empty first write. Fixing the source of the overwrite in the translator keeps each layer's contract single-purpose: the translator owns provider-wire tolerance, the assembler owns delta-to-block assembly.
- **Normalizing empty strings to `undefined` before the guard.** Equivalent behavior, but an extra transform for no readability gain; the truthy check states the intent directly.

## Consequences

`deepseek-v4-pro` tool-call streams assemble with their real id and name preserved, so the `glob` turn and any other tool-calling conversation on that model run to completion. Providers that omit the identity on later deltas (the previously-tested shape) are unaffected — their first-delta identity still wins, and anonymous tool calls still assemble with empty identity. The web-UI failure mode — a tool call whose identity is stripped, an `unknown tool ""` error fed back, then a 400 `INVALID_REQUEST` from the retried request — no longer starts at the translator.

## Testing

The regression test streams a `deepseek-v4-pro`-shaped tool call whose later argument fragments repeat `id: ""` / `name: ""`, and pins that every emitted `tool-call-delta` carries the first delta's id and name and the final `block-end` keeps them. The existing `empty-string fallbacks` test still passes, which is what shows the decision did not narrow genuinely anonymous tool calls. `translate.ts` remains at 100% statement, branch, function, and line coverage under the focused run.
