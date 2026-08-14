# Agent Note：terminal_send 的退出状态改由结构化结果呈现

Status: proposed

[English](2026-08-14-terminal-send-exit-status-presentation.md) | 中文

## 问题

`renderSend` 把 `terminal_send` 的模型可见结果渲染为 viewport 加上 `[wait: ...]`、`[session: ...]` 信封行，随后 `presentResult` 把整段模型文本投影进终端卡片的 `output`，且不填结构化的 `exitCode`/`signal`。UI 的失败判定只读结构化字段，因此失败的前台命令显示为干净的绿色完成，工具信封混进卡片正文，看起来像命令自己打印的输出。shell 工具已用 `parseExitStatus` 把退出标记剥离成结构化 pill（其契约写明：终端呈现把退出状态作为独立 pill 展示，避免渲染两次），且 `presentationMeta` 早已把 `{ viewport, waitReason, sessionStatus, truncated }` 投影进 `ToolResult.meta`。

## 提案

`presentResult` 在声明的投影载荷存在时改读 `ToolResult.meta`：卡片输出改为 `meta.viewport`（空 viewport 回退到 `renderSend` 的占位文案），`exited` 的 `sessionStatus` 填充 `exitCode`（含 0，与 bash 干净退出的 pill 对齐）或 `signal`。模型可见文本不变。没有投影载荷（嵌套复合 transport）时保留现有正文投影作为回退。测试覆盖：非零退出码、信号、干净退出 0、running、空 viewport、malformed meta 回退。

## 已否决的替代方案

**在 `presentResult` 里从模型文本反解信封。** 否决：结构化 meta 已投影并自 `tool/result` 事件原样透传，反解重复了渲染知识。

**卡片保留信封，只补 `exitCode`/`signal`。** 否决：卡片会把退出显示两次（pill 加文本），正是 shell 标记契约要避免的双重渲染。

**改 `renderSend` 去掉信封。** 否决：模型仍需要 wait/session 标记；UI 投影属于呈现层而非模型层。

## 验收条件

- 前台 `terminal_send` 卡片以 `meta.viewport` 为输出正文，不含 `[wait: ...]`/`[session: ...]` 行。
- `exited` 结果填充 `exitCode`（含 0）或 `signal`；`running` 结果两者都不填。
- 后台发送、错误结果、缺失或 malformed 的 meta 保持既有行为。
- `packages/terminal/tool-terminal` 测试与仓库级 typecheck 通过。

## 风险

- 不提供投影载荷的 transport 走回退路径，保持旧的"信封混入正文"行为；只有载荷被声明并透传时才有 pill。
- 退出码 0 现在出现在结构化 `exitCode` 中；客户端本就只对非零值渲染 pill、把 0 视为干净退出，与 bash 工具一致。

## 后果

前台发送的卡片不再包含 `[wait: ...]`/`[session: ...]` 行，失败命令呈现失败状态。纯呈现层改动：无会话日志格式变化（`presentationMeta` 早已持久化）、模型可见文本不变、客户端无需改动（`terminalFailed` 本来就只读结构化字段）。
