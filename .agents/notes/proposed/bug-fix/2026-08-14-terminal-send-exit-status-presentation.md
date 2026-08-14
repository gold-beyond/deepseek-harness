# Agent Note: Present terminal_send exit status from the structured outcome

Status: proposed

English | [中文](2026-08-14-terminal-send-exit-status-presentation.zh.md)

## Problem

`renderSend` renders the model-facing `terminal_send` result as the viewport plus `[wait: ...]` and `[session: ...]` envelope lines, then `presentResult` projects that whole model text into the terminal card `output` without the structured `exitCode`/`signal`. UI failure detection reads only the structured fields, so a failed foreground command shows as a clean green completion and the tool envelope leaks into the card body as if the command printed it. The shell tool already strips its exit marker into a structured pill (`parseExitStatus`, whose contract says a terminal presentation shows exit status as its own pill so it is not rendered twice), and `presentationMeta` already projects `{ viewport, waitReason, sessionStatus, truncated }` into `ToolResult.meta`.

## Proposal

`presentResult` reads `ToolResult.meta` when the declared projector payload is present: the card output becomes `meta.viewport` (an empty viewport falls back to the `renderSend` placeholder), and an `exited` `sessionStatus` fills `exitCode` (including 0, mirroring bash's clean-exit pill) or `signal`. The model-facing text is unchanged. Without the projector payload (nested composite transports), the existing raw-content projection remains as the fallback. Tests cover exited-with-code, exited-with-signal, clean exit 0, running, empty viewport, and malformed-meta fallback.

## Alternatives considered

**Parse the envelope back out of the model text in `presentResult`.** Rejected because the structured meta is already projected and threaded verbatim from the `tool/result` event; re-parsing duplicates rendering knowledge.

**Keep the envelope in the card and only add `exitCode`/`signal`.** Rejected because the card would show the exit twice (pill plus text), the exact double-render the shell marker contract avoids.

**Change `renderSend` to drop the envelope.** Rejected because the model still needs the wait/session markers; UI projection belongs to the presentation layer, not the model layer.

## Acceptance criteria

- A foreground `terminal_send` card renders `meta.viewport` as its output with no `[wait: ...]`/`[session: ...]` lines.
- An `exited` outcome fills `exitCode` (0 included) or `signal`; a `running` outcome fills neither.
- Background sends, error results, and missing or malformed meta keep the existing behavior.
- `packages/terminal/tool-terminal` tests and the repository typecheck pass.

## Risks

- Transports that omit the projector payload keep the old envelope-in-output behavior through the fallback path; they gain the pill only when the payload is declared and threaded.
- Exit 0 now appears in the structured `exitCode`; clients already render a pill only for non-zero values and treat 0 as clean, matching the bash tool.

## Consequences

Cards for foreground sends no longer contain `[wait: ...]`/`[session: ...]` lines, and failed commands render the failure state. This is presentation only: no session-log format change (`presentationMeta` was already persisted), model-visible text is unchanged, and the client needs no change because `terminalFailed` already reads the structured fields.
