# Grok Build (`grok`) — 技术架构详解

> 本文档是对 **Grok Build**（SpaceXAI 的终端 AI 编码 agent）源码的一次系统性架构分析。
> 覆盖：整体分层、五大子系统的内部机制、端到端数据流，以及设计亮点与工程质量。
> 正文标注了大量 `文件:行号` 锚点，可直接跳进代码印证。
>
> 分析基线：`SOURCE_REV = 2ec0f0c8488842da03a71eeee3c61154957ca919`；Rust 2024 / toolchain 1.92.0；约 133 万行 Rust、~70 个 crate、1250+ 测试文件。

---

## 目录

1. [它是什么](#1-它是什么)
2. [仓库布局与 crate 分层](#2-仓库布局与-crate-分层)
3. [十个关键架构决策](#3-十个关键架构决策)
4. [第 1 章 · 工具子系统](#4-第-1-章--工具子系统)
5. [第 2 章 · 工作区 / 执行 / 沙箱 / 权限](#5-第-2-章--工作区--执行--沙箱--权限)
6. [第 3 章 · Agentic 主循环 / Agent 运行时](#6-第-3-章--agentic-主循环--agent-运行时)
7. [第 4 章 · 扩展机制与上下文](#7-第-4-章--扩展机制与上下文)
8. [第 5 章 · TUI / Pager 渲染管线](#8-第-5-章--tui--pager-渲染管线)
9. [端到端：一个 turn 的完整数据流](#9-端到端一个-turn-的完整数据流)
10. [设计亮点与工程质量](#10-设计亮点与工程质量)
11. [附录 · 关键类型与入口速查](#11-附录--关键类型与入口速查)

---

## 1. 它是什么

**Grok Build** 是 SpaceXAI 用 **Rust** 写的终端 AI 编码 agent，与 Claude Code / OpenAI Codex / opencode 同类。仓库是从 xAI monorepo 定期同步出来的开源子集。

一个二进制 `xai-grok-pager`（官方发行为 `grok`），有多种运行形态：

| 形态 | 命令 | 用途 |
|------|------|------|
| 全屏 TUI | `grok` | 交互式（默认） |
| Headless | `grok -p "…"` | 脚本 / CI，单轮输出（`plain` / `json` / `streaming-json`） |
| ACP stdio | `grok agent stdio` | 编辑器 / IDE 集成（Zed、Neovim、Emacs…），JSON-RPC over stdio |
| Server | `grok agent serve --bind … --secret …` | WebSocket 服务，远程客户端接入 |
| Relay | `grok agent headless --grok-ws-url wss://…` | 反向连到中继，供 Web 前端 |
| Leader 守护进程 | 内部 | 多客户端复用同一 agent 进程 |

组合根是 `crates/codegen/xai-grok-pager-bin/src/main.rs`：`main()`（`:1592`）装分配器/崩溃处理/遥测/tokio runtime，`async_main()`（`:1666`）解析 `PagerArgs` 并按子命令分派到 `run_stdio_agent` / `run_headless` / `run_leader` / `run_pager` 等。

---

## 2. 仓库布局与 crate 分层

```
                      ┌─────────────────────────────┐
   组合根             │  xai-grok-pager-bin (main.rs)│  进程入口、模式分派、tokio runtime
                      └──────────────┬──────────────┘
        ┌────────────────────────────┼───────────────────────────┐
   UI 层 │ xai-grok-pager (TUI 389k)  │  xai-grok-pager-render     │  ratatui + 自研 inline/textarea 组件
        └────────────────────────────┼───────────────────────────┘
   运行时 │        xai-grok-shell (318k) —— 中枢：会话、leader、relay、sampling 粘合、扩展
        ├──────────┬──────────┬──────────┬──────────┬─────────────┤
   核心库 │ xai-grok- │ xai-grok-│ xai-grok-│ xai-grok-│  xai-grok-  │
        │  agent    │ sampler  │  tools   │ workspace│  mcp/memory │
        │ (定义/prompt)│(模型 I/O)│ (工具实现)│(宿主/执行)│  /hooks…     │
        └──────────┴──────────┴──────────┴──────────┴─────────────┘
   共享类型 │ *-types 叶子 crate（sampling-types / workspace-types / tool-types / config-types …）
```

按代码量排序的主要 crate：

| Crate | 行数 | 职责 |
|-------|------|------|
| `xai-grok-pager` | 389k | 全屏 TUI：scrollback、prompt、modal、渲染 |
| `xai-grok-shell` | 318k | Agent 运行时中枢：会话、leader/relay/remote、sampling 粘合、扩展加载 |
| `xai-grok-tools` | 111k | 工具实现（terminal、文件编辑、搜索、LSP、image、task…） |
| `xai-grok-workspace` | 78k | 宿主文件系统、VCS、执行、checkpoint、权限 |
| `xai-grok-pager-render` | 36k | ratatui 原生渲染原语 |
| `xai-grok-agent` | 21k | Agent 定义、system prompt 组装、compaction 策略 |

支撑 crate（节选）：`xai-codebase-graph`（tree-sitter 代码智能）、`xai-hunk-tracker`（diff/回滚 actor）、`xai-chat-state`（会话状态 actor）、`xai-fast-worktree`（CoW worktree）、`xai-grok-sandbox`（OS 沙箱）、`xai-grok-mcp`（MCP 客户端）、`xai-grok-memory`（语义记忆）、`ptyctl`（无头 PTY 控制器）、`xai-grok-mermaid`（纯 Rust Mermaid→PNG）。

> 依赖层次清晰：纯类型叶子 → 核心库 → `shell` 中枢 → `pager` UI → 组合根。`shell` 几乎依赖所有核心库，是名副其实的枢纽。

---

## 3. 十个关键架构决策

1. **一个二进制、多形态**（TUI / headless / ACP stdio / serve / leader），靠 **leader 守护进程**让多前端共享同一 agent 与会话状态。
2. **ACP（Agent Client Protocol）为中轴**：UI ↔ agent ↔ MCP ↔ subagent 全走 ACP（+ `x.ai/*` 扩展方法），对内对外同一套协议，因此能被 Zed/Neovim/Emacs 直接接入。
3. **协作式单线程 actor**（SessionActor / ChatState / Sampler / HunkTracker / Permission）：消息传递、无锁、`LocalSet` + `Rc`，既避开 `Send` 约束又保持并发。
4. **两层循环 + 流式解耦**：内层 sample→工具→回喂，外层 goal/recovery；渲染流由独立 drainer 并行推送，turn 控制则等"收齐"的响应。
5. **多线协议 sampler**（xAI Responses / OpenAI ChatCompletions / Anthropic Messages）+ **服务端 hosted tools** + **doom-loop 恢复**——既接 xAI 自家，也接任意 OpenAI/Anthropic 兼容端点。
6. **纵深防御的安全模型**：权限（7 步、deny 先于 YOLO、LLM 分类器兜底）× OS 沙箱（Landlock/seccomp/bubblewrap/Seatbelt，整进程不可逆）× 企业强制（Ed25519 签名策略、MDM、fail-closed）。
7. **可恢复性**：per-prompt 文件快照 `/rewind` + 逐 hunk accept/reject + CoW worktree 隔离 + 崩溃会话注册表 + JSONL 权威日志。
8. **渐进上下文管理**：token 预算驱动的 compaction（两遍预热、tool-result 边界吸附）、渐进披露的 skills、混合检索的语义 memory + "dream" 整合。
9. **多套工具"预设"**：`grok_build`（自研全集）、`codex`（移植自 openai/codex）、`opencode`（移植自 sst/opencode）、`concise`、`hashline`（行哈希锚点编辑），不同 agent preset 挂不同实现。
10. **深度跨 harness 兼容**：读写 Claude Code / Cursor 的 `.claude/`、`.cursor/` 配置、skills、rules、AGENTS.md、MCP、hooks，并能**恢复 Claude/Codex/Cursor 会话**。

---

## 4. 第 1 章 · 工具子系统

`xai-grok-tools` + `crates/common/xai-tool-*`

### 4.1 分层

- `crates/common/xai-tool-runtime` — 定义 `Tool` trait 与派发契约（进程内）
- `crates/common/xai-tool-protocol` — "Computer Hub" 的 JSON-RPC 2.0 线类型（跨进程 / MCP 式）
- `crates/common/xai-tool-types` — 纯数据类型
- `crates/codegen/xai-grok-tools` — ~40 个具体工具 + 注册表 + 元数据层 + 会话粘合
- `crates/codegen/xai-grok-tools-api` — protobuf 定义（`GrokToolsService`）

### 4.2 Tool trait（`xai-tool-runtime/src/tool.rs:36`）

```rust
trait Tool {
    type Args: Deserialize + JsonSchema + Send;   // 模型看到的 schema 由 schemars 生成
    type Output: Serialize + ToolOutput + Send;
    fn id() -> ToolId;
    fn description(&ListToolsContext) -> ToolDescription;
    // 只实现 run（阻塞）或 execute（流式）之一；runtime 只调 execute
}
```

- **流式契约**：`ToolStream<T> = Pin<Box<dyn Stream<Item=ToolStreamItem<T>>>>`，不变式 `[Progress*, Terminal]`。`ToolProgress = Text | Content(blocks) | Custom{...}`。
- **类型擦除**：`ToolDyn`（`tool.rs:306`）经 blanket impl 自动派生；在这里做 `serde_json::from_value` 反序列化入参、序列化出参，并同时算出 `model_output()` / `chat_completion_output()` 打包成 `TypedToolOutput`。擦除句柄 `ArcTool = Arc<dyn ToolDyn>`。
- 用原生 `async fn`-in-trait（RPITIT + `Send`），不是 `#[async_trait]`，future 不装箱。
- grok-tools 侧另有 `ToolMetadata`（`types/tool_metadata.rs:36`）：`kind()` / `tool_namespace()` / `description_template()` / `is_read_only()` / `versioned_definition()`。每个内置工具同时实现 `Tool` 与 `ToolMetadata`。

### 4.3 注册表与"每会话动态工具集"

- `ToolRegistryBuilder::new()`（`registry/types.rs:657`）注册全部内置工具，键为全限定名 `"GrokBuild:read_file"`。
- `finalize(config: ToolServerConfig, ctx: SessionContext)`（`:915`）**按客户端传入的 `config.tools` 只保留被点名的工具**，做需求校验（如 `run_terminal_cmd` 开后台需要 `get_task_output`+`kill_task`；`search_replace` 需要一个 Read 工具；标准/hashline 文件工具不可混用），产出 `FinalizedToolset`（`:445`，内含 `xai_computer_hub_sdk::LocalRegistry` 作为真正派发注册表）。
- **给模型的 schema**：`tool_definitions()`（`:1278`）→ `Vec<ToolDefinition>`，即 OpenAI function-tool 形状 `{type:"function", function:{name,description,parameters}}`。描述由 MiniJinja 模板 `description_template()` 渲染（可解析 `${{ tools.by_kind.read }}` 之类的交叉引用），并做参数改名、截断上限插值。MCP 工具运行时经 `register_tool`（`:1664`）加入。

### 4.4 多套"工具预设"（同一 `ToolKind`、不同实现）

| 预设目录 | 来源 | 代表工具 |
|---|---|---|
| `implementations/grok_build/` | Grok 自研全集 | `run_terminal_cmd`(bash)、`read_file`、`search_replace`、`grep`(ripgrep)、`todo`、`task`(子agent)、`web_search`/`web_fetch`、`lsp`、`image_gen`/`image_edit`/`image_to_video`、`enter/exit_plan_mode`、`ask_user_question`、`monitor`、`scheduler_*` |
| `implementations/codex/` | 移植自 **openai/codex** | `apply_patch`、`grep_files`、`list_dir`、`read_file` |
| `implementations/opencode/` | 移植自 **sst/opencode** | `bash`、`edit`、`write`、`glob`、`grep`、`read`、`todowrite`、`skill` |
| `grok_build_concise/` | 精简变体 | 更短的 bash/read/search_replace |
| `grok_build_hashline/` | 行哈希锚点编辑方案 | `hashline_read/edit/grep`（`anchor.rs`/`mutate.rs`/`scheme.rs`） |

> 版权：`apply_patch` 源自 openai/codex，`bash` 源自 sst/opencode（见 `xai-grok-tools/THIRD_PARTY_NOTICES.md`，Apache §4(b) 变更声明）。

### 4.5 两个代表工具的内部

- **BashTool**（`implementations/grok_build/bash/mod.rs`，id `run_terminal_cmd`）：`execute` 三条路径——后台/monitor 与"关闭流式"走单 `Terminal` 快路径；前台流式路径用偏置 `tokio::select!` 把周期性 `BashOutputChunk` **合并**成 `ToolProgress` 增量（UTF-8 安全）。`run()` 构造 `TerminalRunRequest`（命令、cwd、env、超时、`output_byte_limit`、`output_file = 会话目录/terminal/{call_id}.log`），路由到 `TerminalBackend::run`/`run_background`。输出截断到字节上限，但全量 tee 到 `output_file` 供 `get_task_output` 事后取。
- **SearchReplaceTool**（`search_replace/mod.rs`）：解析/规范化路径、拒绝目录/gitignore/`old==new`；空 `old_string`→建新文件；否则读文件、CRLF→LF 归一、`match_indices` 找匹配（0 匹配给"最近匹配/易混字符"提示，>1 且非 `replace_all` 报 `MultipleMatchesFound`），成功后写回并发 **`FileWritten` 通知（同时携带旧内容+新内容，供 rewind/undo）**。

### 4.6 结果回流与"系统提醒"

- 派发经 `FinalizedToolset::call_streaming`（`:1470`）：`Progress` 原样转发；`Terminal` 时 `finalize_output`（`:1582`）把 `Value`→`ToolOutput`，收集 **reminders**（`Reminder` trait：`LspDiagnosticsReminder`/`TaskCompletionReminder`/`SkillDiscoveryReminder`），以 `<system-reminder>` 块追加到工具输出（`reminders/mod.rs:73`），返回 `ToolRunResult{output, prompt_text, effective_tool_name}`——模型看到的是 `prompt_text`。实时/部分结果另经 `ToolNotificationHandle`（`futures::mpsc`）带外发出。
- **权限门不在工具 crate 内**：工具只提供信号（`is_read_only()`、`ToolScope::Write`、`capability_mode`/`yolo_mode`）；交互式批准在 shell/workspace 层（见第 2 章）。

### 4.7 三个易误解模块的澄清

- `tool_taxonomy.rs` — 跨 harness 词汇表：`ToolKind` 展示名/只读分类、`CanonicalToolMeta`（`x.ai/tool` 的 `_meta` 信封）。
- `normalization.rs` — `canonical_input()` 把不同预设（grok_build/codex/opencode/hashline）的**类型化入参**投影到统一线词汇（`path`/`command`/`pattern`…）。
- `attribution.rs` — **不是**改动归属，而是 **401 鉴权归属**遥测（记录是哪个 HTTP 工具端点返回 401，bearer 截断到 12 字符前缀）。真正的"文件改动作者"信息走 `FileWritten` 通知的内容快照。

### 4.8 `computer/` 澄清

不是 Anthropic 式 GUI computer-use（**没有截图/点击工具**），而是工具运行所依赖的 **OS 执行基座抽象**——`TerminalBackend` trait（`computer/types.rs:261`：`run`/`run_background`/`get_task`/`kill_task`/`wait_for_completion`）与 `AsyncFileSystem` trait（`:52`）。`computer/local/` 是进程内实现：`LocalTerminalBackend`（真进程 + `cgroup.rs` OOM 处理 + 持久登录 shell `shell_state.rs`）、`LocalFs`。另有 `AcpTerminalBackend`（远程/ACP，在 shell crate）实现同一 trait——**同一个 BashTool 既能本地跑，也能对远程沙箱跑**，取决于 `SessionContext` 注入哪个 backend。

---

## 5. 第 2 章 · 工作区 / 执行 / 沙箱 / 权限

`xai-grok-workspace` + `xai-grok-sandbox` + `xai-fast-worktree` + `xai-hunk-tracker` + …

### 5.1 Workspace 是什么

是**一切"碰宿主机"的边界对象**（会话、文件系统、VCS、权限、工具配置、事件总线、上传队列），并用**双传输 RPC 表面**暴露——同一套 API 无论 agent 进程内跑还是对远程沙箱守护进程跑。

- `WorkspaceHandle`（`handle.rs:370`）= `Arc<WorkspaceShared>`，**不是 actor**，靠内部可变性并发：`sessions: RwLock<HashMap>`、`hub_handle: Mutex`、`ArcSwap`（MCP/hub 工具快照）、`broadcast::Sender<WorkspaceEvent>` 事件总线。（但子组件 hunk tracker、permission manager **是** actor。）
- 每会话状态 `WorkspaceSession`（`session/mod.rs:52`）：`cwd`、`capability_mode`、`hunk_tracker`、三套 rewind 存储、`async_fs`、`toolset`(RwLock)、`yolo_mode`、会话生命期的 `terminal_backend`（持久 shell + 后台任务表，跨工具集切换存活）。
- **边界 = `WorkspaceOps` 枚举**（`workspace_ops.rs:1206`）：`Local{handle}` 直接调 `op.execute()`，`Proxy{client}` 经 `WorkspaceClient` 把 `{method,params}` 通过单个 `workspace_rpc` hub 工具走 WebSocket 发到远程。客户端/服务端**共用同一 request 结构体**（`hub_server.rs:337` 的 `match method`），漂移即编译错误。远程形态是**自守护化单实例进程**（`daemonize.rs`：double-fork + `setsid` + pidfile 锁，能从前任接管），且只有它启用 `confine_fs_to_workspace_root`。

### 5.2 命令执行（三套机制，PTY 不是默认）

1. **管道（默认，agent 的 bash）**：`StreamingLocalTerminalRunner` 用 `process-wrap` 包 `tokio::process::Command`，以 `bash -c <cmd>` 跑（shell 解析：`$GROK_SHELL > $SHELL > which > /bin/bash`）。stdout/stderr 读入 8KiB 缓冲**交错合并**，每 100ms 作为 ACP `ToolCallUpdate` 增量刷出，截断到**最后 30KB**（UTF-8 边界），全量另写 `output_file`。
2. **真 PTY（`portable-pty`）**：仅交互式 TUI 用（`terminal/pty_session.rs`）。
3. **`ptyctl`（独立守护进程）**：基于 `alacritty_terminal` 的无头 PTY 控制器，`vte` 解析成网格，axum HTTP+WebSocket 暴露 `send`/`screen`/`wait`/`stop`——供 TUI 测试 harness。

- **取消/超时**靠进程组：`setsid` 建新 pgid + `KillOnDrop`；超时 `select!` 触发 `child.start_kill()`；富 backend 走 `graceful_kill_and_wait`（SIGTERM 组 → 1s 宽限 → SIGKILL），`ProcessGroupId::new` 拒绝 pgid 0/1/自身组，绝不误杀 agent 自己。

### 5.3 VCS / Git（按职责分三后端）

- **gix (gitoxide)** — 只读结构化扫描（`xai-fast-worktree`/`xai-gix-status`）
- **git2 (libgit2)** — 会话层 status/diff（`session/git.rs:1217` 用 `Repository::discover` + `StatusOptions` 拆 staged/unstaged，`collect_diff_stats:707` 出行统计/patch，2s 缓存）
- **git CLI** — 变更操作（stage/commit/push、`worktree add --no-checkout`），jj 走 jujutsu
- `xai-gix-status` 单独存在只为在 `panic=abort` + 紧 `RLIMIT_NPROC` 下限制 gix 工作线程池不拖垮进程。

### 5.4 Worktree 隔离（`xai-fast-worktree`）

给 agent 一个**写时复制的独立检出**，绝不碰用户的树。`execute_create_worktree_dispatch`（`worktree/execute.rs:254`）在 Linux 依次尝试：overlayfs-on-FUSE（O(1)）→ **btrfs** 快照（O(1)）→ **reflink** CoW 拷贝（APFS/Btrfs/XFS）→ 普通拷贝。`IsolationMode`（`config.rs:922`）= **None**（共享父树）/ **Worktree**（CoW）/ **Sandbox**（容器），按 fork/子agent 会话施加。

### 5.5 Checkpoint 与 Hunk 跟踪（两层）

- **`xai-hunk-tracker`**（每会话 **actor**，`actor/mod.rs:103`）：无锁持有 `file_states`，用 **`similar`** crate 算 diff，hunk 有稳定 UUID + `HunkSource`（`AgentEdit{prompt_index}` / `ExternalEditOnAgentFile` / `External`），按**全内容相等**比较（非 mtime），基线从 git HEAD 经 gix 读。支持**逐 hunk accept/reject**：accept 改基线不动盘，reject 改当前内容并写盘。
- **Rewind checkpoint**（整文件撤销，按 prompt）：`on_turn_boundary`（`session/checkpoint.rs:238`）在每个 prompt 边界 `begin/end_prompt`；`FileStateTracker` 存 `RewindPoint`（前后 `FileSnapshot` 全内容）；`CheckpointStore` 落地为 `<cwd>/.grok/rewind-checkpoints/…/checkpoint-N.json`（仅镜像，恢复始终进程内）。`rewind_to`（`:372`）按序：git soft-restore → 逐文件写回最早快照（检测外部编辑冲突）→ 重新播种 hunk tracker。

### 5.6 权限系统（`spawn_local` actor，`permission/manager.rs`）

每次工具调用经一次门：`AccessKind::from(&tool_input)` → `permissions.request(...)` 发 `PermissionCommand::Request{respond_to: oneshot<Decision>}` 等回。**七步固定优先级决策管线**（每步发 `PermissionEvent` 带 `decision_reason` 遥测）：

1. **托管策略 deny**（`CompiledPolicy` 预编译 glob + 逐 bash 段规则）——**在 YOLO 之前**强制，返回 `PolicyDeny`（agent 看到并调整）
2. **YOLO/always-approve**——除非策略/shell `Ask` 底线强制提示；受托管 `yolo_pin` 钳制（受限用户不能自授权）
3. **会话 always-allow 授权**短路
4. **Auto 模式**——快路径 allowlist，再 **LLM 分类器**旁路（`ClassifierVerdict`）；Block/Unavailable 落到提示（绝不静默拒绝）
5. **沙箱自动放行**——若进程已被 OS 沙箱约束，bash 无需提示
6. 托管 allow/ask + 逐 AccessKind 预决策（Read/Grep/WebSearch 自动放行；**MCP 工具默认总提示**除非 allowlist；Edit 遵 `EditPolicy`；WebFetch 查域名 allowlist）
7. 落到交互式 `AcpPrompter`——`PromptOutcome` 变更并持久化 `PermissionState`（TOML 存 `~/.grok/sessions/<cwd>/permission.toml`）

- Bash 命令拆链段（`&&`/`||`/`;`/`|`）：任一 disallow 段拒整条；危险命令（`rm`/`chmod`/`kill`/`git push`…）总提示；仅当**每段**都安全/已授权才自动放行——`curl … && sh` 会对整条提示一次，堵住分段绕过。
- 兼容 Claude Code 的 `.claude/settings.json`（`permissions.allow/deny/ask` + `defaultMode`）。

### 5.7 沙箱（`xai-grok-sandbox`，基于 `nono` crate）

- **Linux 三层**：(a) **Landlock LSM** 文件系统 allow-list，进程内 `apply` 一次即不可逆、子进程继承；(b) **seccomp-BPF** 逐子进程网络封锁（手写经典 BPF 对 `connect/bind/sendto` 返回 `EPERM`，装在 `pre_exec`）；(c) **bubblewrap** 挂载命名空间做路径**拒绝**（Landlock 无法拒绝已允许树的子路径）。
- **macOS**：**Seatbelt/SBPL**（allow-list + 生成的 deny 规则）。
- `deny/` 模块是**用户在 `~/.grok/sandbox.toml` 指定的 denylist**：macOS 发锚定 SBPL 正则（运行时命中，连启动后新建文件也拒）；Linux 用 `ignore::WalkBuilder` 把 glob 展开为启动时存在的具体文件绑定覆盖（后建的不覆盖），**失败即 `exit(1)` 关闭**（如需 read-deny 但缺 bwrap）。
- Profile：`workspace`/`devbox`/`read-only`/`strict`/`off`/自定义。整进程启动时施加一次（`config/mod.rs:1249` `apply_sandbox`），与 §5.6 的 `should_auto_allow_bash()` 呼应。

---

## 6. 第 3 章 · Agentic 主循环 / Agent 运行时

`xai-grok-shell/session` + `xai-grok-sampler` + `xai-grok-agent`

### 6.1 总体：一组协作的单线程 actor

每个活跃会话约 4 个 actor（各是一个 `tokio` 任务，读命令邮箱、改自有状态、`Arc` 包裹）：

- **`SessionActor`**（`session/acp_session.rs:564`）—— 编排中枢，跑在 `LocalSet` 上
- **`ChatStateHandle`**（`xai-chat-state`）—— 拥有会话历史、token、采样配置、凭据、`build_request`
- **`SamplerActor`**（`xai-grok-sampler/src/actor/mod.rs:27`）—— HTTP/流式
- **持久化任务** —— 消费 `PersistenceMsg` 写 `chat_history.jsonl`

### 6.2 主循环（两层）

**入口**：`MvpAgent` 实现 ACP `Agent` trait，`prompt()`（`agent/mvp_agent/acp_agent.rs:2294`）发 `SessionCommand::Prompt` 到会话邮箱。

**Actor 循环**：`run_session`（`session/acp_session_impl/run_loop.rs:33`）是个 `tokio::select!`（`:153`），复用命令 / sampler 完成 / fs-watch / 模型切换 / memory 定时器。同一时刻只跑一个 turn（`state.running_task` 门闩，`state.pending_inputs` FIFO 队列）。`Prompt` 命令 → `queue_input` → `maybe_start_running_task` 把队头提升为 `AgentTask::new_prompt`，`spawn_local` 跑 `handle_prompt`（`turn.rs:210`），完成经 `completion_rx`（`run_loop.rs:205`）→ `handle_completion`。

**外层**：`handle_prompt` 解析 slash/skill、把用户消息推入 chat-state，跑 **goal-round 循环**（`turn.rs:759`）调 `process_conversation_turn_with_recovery`（completion-requirement 重试包装）。

**内层（真正的 agentic loop）**：`process_conversation_turn`（`turn.rs:1693`，无界 `loop {` 在 `:1799`）。每轮：

1. 注入到期 reminder（interjection/skill/memory/MCP），查自动 compaction（`:1827`）
2. 组装 `effective_tools: Vec<ToolSpec>`（`:1835`）+ `chat_state_handle.build_request(...)`（`:1853`）→ `ConversationRequest`
3. `run_turn_via_sampler(request)`（`:1915`）→ `SamplerTurnOutcome`；`CompactAndResubmit`/`RefreshAuthAndResubmit` 则 `continue`，`Response` 则继续
4. 记账 usage，把 `response.items` 推入 chat-state（assistant / tool-result），取 `response.tool_calls()`
5. **终止**：若 `tool_calls.is_empty()`（`:2112`），TodoGate 可能强制再来一轮（`:2119`），否则收尾返回 `TurnOutcome::Completed`
6. 否则映射为 `ToolCallResponse` 并 `execute_tool_calls`（`tool_calls.rs:284`），结果作为 `ToolResult` item 推回；查 `max_turns`（`:2289`）；循环

> 关键：**内层 sample→工具→回喂** 被 **外层 goal-round/recovery** 包裹；`TurnOutcome = Completed/Cancelled/MaxTurnsReached`。

### 6.3 采样 / 模型接口

- `run_turn_via_sampler`（`sampler_turn.rs:860`）→ `SamplerHandle::submit_and_collect`（`xai-grok-sampler/src/handle.rs:113`）：向 `SamplerActor` 发 mpsc，等 per-request `oneshot`，`CancelOnDrop` RAII 守卫。
- Actor 每请求 `spawn` 一个 `run_request_task` 进 `JoinSet`——请求并发、actor 本体仍单线程。`run_request_task`（`actor/request_task.rs:124`）持有**重试循环**（传输 + doom-loop 预算），成功发 `SamplingEvent::Completed`。
- **线协议层** `SamplingClient`（`client.rs`）按 `ApiBackend::{ChatCompletions, Responses, Messages}` 分派——OpenAI `/chat/completions`、xAI `/responses`、Anthropic `/messages`——各自的 SSE 方言由 Layer-2 变换归一成统一的 `ConversationResponse`。
- **会话表示**（`xai-grok-sampling-types/src/conversation.rs`）：`ConversationRequest`（`:516`，含 `items`、`tools: Vec<ToolSpec>`、`hosted_tools`、`tool_choice`、模型参数、xAI 追踪头）；`ConversationItem`（`:28`）= `System/User/Assistant/ToolResult/BackendToolCall/Reasoning`；**工具 schema** = `ToolSpec{name, description, parameters: Value}`（JSON Schema 直传）；**服务端执行的工具** = `HostedTool::{WebSearch, XSearch}`（`:478`）——这就是"服务端 agentic sampler"跑多轮的那部分。

### 6.4 流式与 turn 控制解耦（重要）

turn 循环 `await` 的是**收齐的** `ConversationResponse`；与此并行，一个 drainer 任务（`spawn.rs:1340` 接线）跑 `handle_sampling_event`（`tool_calls.rs:2304`）把 `SamplingEvent` 实时翻成 ACP：`ChannelToken{Text}`→`AgentMessageChunk`、`{Reasoning}`→`AgentThoughtChunk`、`ToolCallDelta`→`ToolCallDeltaChunk`；`Completed` 解 `turn_stream_drained` oneshot，turn 侧以 5s 屏障等它（`sampler_turn.rs:886`）保证事件顺序一致。

### 6.5 会话模型

`SessionActor` 字段含 `chat_state_handle`、`sampler_handle`、`agent: RefCell<Agent>`、`permissions`、`memory`、`compaction`、`goal_tracker`、`state: TokioMutex<State>`。Prompt 带 `PromptOrigin`（`session/mod.rs:58`）区分真实用户输入与**自动唤醒**（后台任务/子agent 完成、通知抽干、goal 摘要、scheduler）。持久化独立任务写 `chat_history.jsonl`；resume 经 `resolve_local_session`；`active_sessions.rs` 是独立于 leader IPC 的崩溃恢复注册表。

**会话磁盘布局**：`~/.grok/sessions/<encoded-cwd>/<uuidv7>/`，含 `updates.jsonl`（ACP 事件流，**权威源**）、`chat_history.jsonl`（发给模型的原始消息）、`summary.json`、`plan.json`、`rewind_points.jsonl`、`signals.json`、`compaction_checkpoints/`、`subagents/`。另有 SQLite FTS5 索引供 `grok sessions search`。

**`goal_classifier`（澄清）**：不是意图分类器，而是 `/goal`（Design-Execute-Verify）harness 的 **Verify 阶段**——并行起 N 个 skeptic 子agent、按**多数反驳**聚合，来把关 `update_goal(completed:true)`（默认上限 10 次）。配合 `goal_planner/strategist/tracker/summarizer/stop_detector`。

### 6.6 Leader / 客户端守护进程

**leader** = 每「机器 + 后端」一个后台守护进程，独占那唯一的 `MvpAgent` 与全部会话状态，让多个前端（TUI、IDE、headless、grok.com web）共享一个一致的 agent。

- `run_leader`（`agent/app.rs:917`），由 `spawn_leader_subprocess` 拉起为分离子进程；客户端经 `connect_or_spawn` 接入；**单 leader 选举** = `~/.grok/leader.lock` 咨询文件锁。
- 传输：Unix socket `~/.grok/leader.sock`（Windows 命名管道），**4 字节大端长度前缀 + serde-JSON**（64MB 上限）。`ClientMessage = Register/Acp/Control/Ping/Disconnect`；`Acp` 负载是不透明的嵌套 ACP JSON-RPC。`run_leader_server`（`server.rs:1494`）用 `clients` 表 + `session_subscribers` **多路复用**，请求 ID 命名空间化 `client_id|origId`，会话通知扇出给所有订阅者。
- **relay vs remote**：`relay/` 是到 grok.com 的**实时 WebSocket 桥**（首个 Headless 注册时懒启动）；`remote/` 是 **REST 持久化/同步客户端**（flush 会话、miss 时回灌本地 JSONL）。

### 6.7 Compaction（上下文压缩）

`CompactionPolicy`（`xai-grok-agent/src/compaction.rs`，默认阈值 85%，`wall_clock_budget_secs` 300）。**四个触发**：(a) 采样前 `check_auto_compact_needed`（≥85%）；(b) 预检溢出 `check_preflight_overflow`（工具输出撑过 100%）；(c) API-400 恢复 → `CompactAndResubmit`；(d) 手动 `/compact` / 模型切换。抑制作用域（`SUPPRESS_NONE/TURN/STICKY/UNTIL_SUCCESS`）防抖。

- **调模型**做摘要（`sample_full_replace_summary`，9 段 `SELF_SUMMARIZATION_PROMPT`），再**拼接**：`build_compacted_history` 把整个前缀换成 `[System, 用户前缀, AGENTS.md, 最后用户查询, 最近尾巴, 摘要项]`，摘要渲染成合成的"承接前文…"用户元消息。
- **两遍/预热**约 75% 起：pass1 后台 `spawn_local` 投机摘要前缀成 NOTE₁；pass2 再摘要 `system + NOTE₁ + 最近尾巴`。`memory_flush` 可在丢历史前先持久化事实。
- `select_turns_to_compact`（`select.rs:60`）**把切点吸附到 tool-result 段之后**，绝不孤立 tool-call/result 对（否则 API 400）。

### 6.8 系统提示词与提醒

- **系统提示**由 `PromptContext`（`prompt/context.rs:84`）组装：`render()` 选基模板（**运行时从 `prompt_encrypted.rs` 解密**，`Zeroizing<String>`；或 Codex `apply_patch_template`），再 `tool_bridge.render_prompt` 解析 Jinja 式占位符 `${{ tools.by_kind.read }}`，让提示词写出会话**实际（可能被改名）**的工具名；结果缓存于 `Agent.system_prompt`。post-compaction 用静态 `COMPACT_SYSTEM_PROMPT`。
- **系统提醒不属于系统提示**：以 `<system-reminder>` 包裹的**用户消息**注入（`reminders.rs:236`，`SyntheticReason::SystemReminder`），在 turn 循环安全点触发（interjection/skill/monitor/首轮 memory/MCP 变更）。**AGENTS.md 同样是前置用户消息提醒**（`context.rs:209`），以便命中 KV-cache 前缀、扛过 compaction。`ReminderPolicy` 管两个行为提醒：周期 **TodoNudge** 与可选的 turn 末 **TodoGate**（有未决 todo 就再注入提醒并强制再来一轮，`max_fires_per_prompt` 默认 2）。

---

## 7. 第 4 章 · 扩展机制与上下文

MCP / Hooks / Plugins / Skills / Memory / Config / Subagents / ACP

> 贯穿主题：grok-build **深度兼容 Claude Code / Cursor**——读 `.claude/`、`.cursor/` 目录，吃 Claude-settings 形状的 hook JSON，用 `mcpServers` 配置键，导出 `CLAUDE_PROJECT_DIR`。兼容性按厂商由 `CompatConfig` + 远端开关门控。**ACP 是把 pager-UI ↔ agent ↔ MCP servers ↔ subagents 串起来的主干**。

### 7.1 MCP 集成（`xai-grok-mcp`）

- 该 crate 部分是为了**隔离 `rmcp 2.1 + reqwest 0.13`** 不污染 0.12 工作区。
- 配置 `McpServerTransportConfig`（`config-types/src/mcp.rs:36`，`untagged`）：`Stdio{command,args,env,cwd}` 与 `StreamableHttp{url,type,bearer_token_env_var,headers,oauth_*}`。关键桥 `to_acp_mcp_server`（`:136`）→ **MCP server 被建模成 ACP `McpServer::{Stdio,Sse,Http}`**（`type=="sse"` 或 URL 以 `/sse` 结尾选 SSE）。
- 注册表 `McpState`（`servers.rs:340`）持 `owned_clients`、`shared_clients`（子agent 经 `SharedMcpPool` 继承）、`acp_mcp`、`InitProgress` 状态机 + `generation` 计数。`update_configs_diff` 只拆改动过的 server。
- 拉起：`start_mcp_server`（`:4042`），`start_mcp_servers` 每 8 个并发；Stdio 用 `SafeTokioChildProcess`（`setsid` 分离，stderr 抽到 `~/.grok/logs/mcp/`）；HTTP/SSE 走 `discover_and_prepare_auth` + `McpHttpClient`（给 rmcp 零退避 SSE 循环加退避）。握手固定 `ProtocolVersion::V_2025_06_18`。
- 工具暴露：`get_tool_registrations`（`:3784`）翻页 `list_tools`，每个 rmcp `Tool` → `McpTool` → **命名空间化 `server__tool`**（正则校验）；`McpErasedTool` 实现 `xai_tool_runtime::Tool`。**Resources 刻意不作为可调用工具暴露**（只发 `list_changed` 通知）。**OAuth**（`oauth.rs`）双层去重（进程内 watch + 跨进程 `flock`），loopback PKCE/DCR，凭据存 `$GROK_HOME/mcp_credentials.json`。**存活**每 500ms 轮询 `is_transport_closed()` 驱动 `reset_transport`/`recover`。

### 7.2 Hooks（`xai-grok-hooks`）

- **14 个事件**（`event.rs:13`）：`SessionStart/SessionEnd/Stop/StopFailure/PreToolUse/PostToolUse/PostToolUseFailure/PermissionDenied/UserPromptSubmit/Notification/SubagentStart/SubagentStop/SubagentEnd/PreCompact/PostCompact`；容错反序列化把 Claude/Cursor 名（`beforeShellExecution`→PreToolUse）映射过来。`is_blocking()` **仅 PreToolUse 为真**。
- 配置 = Claude-settings 兼容 JSON（`HooksMap → MatcherGroup{matcher,hooks} → RawHandler{type,command,url,timeout,env}`）。发现：全局 `~/.claude/settings.json`、`$GROK_HOME/hooks/`、`~/.cursor/hooks.json`；项目级**受信任门控** `.claude/settings*`、`.grok/hooks/`。
- **执行是顺序的**：`dispatch_pre_tool_use` 首个 `Deny` 即短路；`run_hook` 起子进程、把信封 JSON 写 **stdin**、输出上限 64KB、超时 `kill_on_drop`；HTTP handler 带 SSRF 加固（挡 RFC1918/metadata、仅 HTTPS、不跟随重定向）。
- **能力边界**：`HookDecision = Allow | Deny{reason,hook_name}`——hook **只能拦截（仅 PreToolUse），不能改工具入参、不能注入上下文、不能返回 "ask"**；策略 **fail-open**（只有显式 deny 才拦）。身份 env 键在 spawn 时剥离并重注，防伪造。

### 7.3 Plugins / Skills / Marketplace

- **Skill** = 单个 `SKILL.md` + YAML frontmatter（`name/description/when-to-use/allowed-tools/model/effort/user-invocable/...`）；`SkillScope` 优先级 `Local<Repo<User<Server<Bundled<Plugin`。
- **Plugin** = 命名空间捆绑包：`PluginManifest`（`plugin.json`，回退 `.grok-plugin/`、`.claude-plugin/`），含 `skills/commands/agents/hooks/mcpServers/lspServers`（hooks/MCP 可为文件路径**或内联 JSON**）。**一个 plugin 可同时贡献 skills、slash 命令、subagents、hooks、MCP 与 LSP server**——超级捆绑包。
- **Marketplace**：源 `Local{path}` / `Git{url,branch}`，官方源 `xai-org/plugin-marketplace`，远端 `IndexSource` **SHA 锁定**；安装原子暂存到 `~/.grok/installed-plugins/`，`InstallRegistry` 跟踪。`TrustStore` 门控**可执行**组件。
- **Skill 双通道注入（渐进披露）**：(a) 预算受限的 `<system-reminder>` 菜单列出 name+description+when-to-use+path；(b) 按需的 `SkillTool`（`ToolKind::Skill`）在被调用时读正文、返回 `<skill_content>` 块。`SkillDiscoveryReminder` 在 Read/List/Edit 后重扫。占位符 `$ARGUMENTS`、`${SKILL_DIR}`、`${GROK_PLUGIN_DATA}`。

### 7.4 Memory 与项目规则（两套并存）

- (a) **Markdown 上下文**：**没有 GROK.md**——约定是 `AGENTS.md`/`Claude.md` + `.grok|.claude|.cursor/rules/*.md`。`read_agents_config_with_paths`（`agent/src/prompt/agents_md.rs:72`）从 cwd 走到 repo root（越深越优先），作为 `SyntheticReason::ProjectInstructions` 的 `<system-reminder>` 用户项注入。
- (b) **持久语义记忆**（`xai-grok-memory`，`--experimental-memory`/`GROK_MEMORY=1` 门控）：`~/.grok/memory/` 下全局 `MEMORY.md` + 每工作区 `{slug}-{blake3(org/repo)8}/`（所有 clone 共享）；`index.sqlite` 含 `chunks`、FTS5 `chunks_fts`、sqlite-vec `vec0` 向量表。检索 **BM25 + 向量 KNN 混合** + 时间衰减 + 可选 MMR + `min_score`。**"Dream"**（`dream.rs`）后台整合：过了小时/会话门后，模型调用把会话日志并入 `MEMORY.md` 再删除。首轮与 compaction 后经 `MEMORY_CONTEXT` reminder 注入。

### 7.5 配置系统（`xai-grok-config` + `-config-types`）

- **合并顺序 低→高**：`/etc/grok/managed_config.toml` → `$GROK_HOME/managed_config.toml` → `$GROK_HOME/config.toml` → `$GROK_HOME/requirements.toml`（Ed25519 签名）→ `/etc/grok/requirements.toml` → macOS MDM。即 **`managed_config` 是低优先级组织基线，`requirements` + MDM 是高优先级强制策略**。`deep_merge_toml`（表合并、数组替换）。
- **逐 flag 更细**：`resolve_bool_flag` = **requirement > cli > env > config > managed > remote > default**，`ConfigSource` 记来源。
- **企业强制三板斧**：macOS MDM 强制项；`requirements.toml` 的 `fail_closed` 启动即中止（env 只能收紧）；**Ed25519 签名策略**（`SignedPayload` 对编译进二进制的 `EMBEDDED_DEPLOYMENT_CONFIG_PUBKEYS` 验签，`.sig.json` sidecar + `check_on_disk_matches` 抓就地篡改）。
- `config-types` 是纯 serde schema（无 I/O），`config` 负责加载/合并/展开/强制——刻意的依赖反转。
- 用户配置 `~/.grok/config.toml` 段：`[models] [model.<id>] [ui] [features] [session] [toolset.*] [mcp_servers] [memory] [subagents] [skills] [plugins] [permission] [sandbox] [telemetry] [hints]` 等；外观在独立的 `~/.grok/pager.toml`。

### 7.6 Models / Subagents / ACP / Compaction 核

- **Models**：`xai-grok-models` 很薄——默认 *ID* 来自内嵌 `default_models.json`。真正结构 `ModelInfo`（`shell/src/agent/config.rs:3716`）：`id/model(路由 slug)/base_url/context_window/api_backend/auth_scheme/auto_compact_threshold_percent/reasoning_effort/...`——**无定价字段**。自定义模型经 `[model."<id>"]`（`model/base_url/api_key/env_key/context_window/extra_headers`）注册任意提供商（GPT/Claude）。选择/切换走 ACP。
- **Subagents**：`AgentDefinition`（`agent/src/config.rs:714`）= `.md` + frontmatter（`name/description/tool_config/capability_mode/permission_mode/skills/tools(含 Agent(type) 指令)/effort/max_turns/isolation/background/model`），正文即系统提示。发现优先级 **project > built-in > user > bundled**。纯逻辑 crate `xai-grok-subagent-resolution` 按 **explicit > role > persona > parent** 解析 `EffectiveRuntimeConfig`，`normalize_forked_context` 把父历史渲染成 `<background_context>`。派生：`TaskTool`（`MAX_SUBAGENT_DEPTH=1`，子agent 不能递归）发 `SubagentRequest` 给 `SubagentCoordinator`，子会话**共享父的文件系统、终端、hunk-tracker**；`isolation: worktree` 可跑独立 git worktree。内置类型 `general-purpose`/`explore`/`plan`；capability_mode `read-only`/`read-write`/`execute`/`all`；persona 是叠加在子agent 提示上的行为覆盖。
- **ACP**：`xai-acp-lib` 包装上游 `agent_client_protocol`。分流：**agent-bound**（`Initialize/Authenticate/NewSession/LoadSession/SetSessionMode/Prompt/Cancel/SetSessionModel`）与 **client-bound**（`RequestPermission/ReadTextFile/WriteTextFile/SessionNotification/terminal ops`）。`acp_gateway` 同时实现 `acp::Client` 与 `acp::Agent`。生命周期 `initialize → authenticate → session/new`（或 `session/load` resume）→ 反复 `session/prompt` 流式 `session/update` → `session/cancel`。另有大量 `x.ai/*` 扩展方法（fs/git/worktree/search/terminal/session/rewind/compact…）。
- **Compaction 核**：`xai-grok-compaction` 传输无关（trait 缝 `CompactionItem/ItemTokenCounter/CompactionSampler`）。grok-build 用 **full-replace**（`apply_full_replace_compaction`，3 次尝试、120s）。

---

## 8. 第 5 章 · TUI / Pager 渲染管线

`xai-grok-pager`（389k）+ `xai-grok-pager-render` + 自研 ratatui 组件

### 8.1 架构范式：Elm-like MVU（Model-View-Update）

三个枚举（全在 `app/actions.rs`）构成单向数据流：

- **`Action`**（`:38`，~300 变体）—— 同步、无副作用的用户意图（`SendPrompt`/`ScrollUp`/`CancelTurn`/`SwitchModel`/`Rewind*`/`TaskComplete(TaskResult)`…）
- **`Effect`**（`:1320`）—— 异步工作的**描述**（`CreateSession`/`SendPrompt`/`FetchMcpsList`/`Quit`…）
- **`TaskResult`**（`:2050`）—— 派生任务的产出，作为 `Action::TaskComplete` 回喂

**Reducer** = `dispatch::dispatch(action, app) -> Vec<Effect>`（`app/dispatch/router.rs:129`），一个巨型 match，把每个 `Action` 映射为对 `&mut AppView` 的改动 + effects；不变式：**绝不碰终端/网络/文件系统，全同步可测**。**Effect 执行** 在 `effects::execute`（`effects/mod.rs:34`），把 `Effect` spawn 到 `tokio::task::JoinSet<TaskResult>`，经共享 ACP 通道 `acp_tx` 通信。

**根模型** `AppView`（`app_view.rs:534`）：`active_view: Welcome | Agent(AgentId) | AgentDashboard`、`agents: IndexMap<AgentId, AgentView>`、`models`、`registry: ActionRegistry`、`dashboard`。每会话 = `AgentView`（`session/scrollback/prompt/modals`）。

**事件循环** `event_loop::run`（`event_loop.rs:1680`）= **偏置 `tokio::select!`**，优先级：leader 取消 > SIGTERM > **`acp_rx`（agent 流，仅在输入队列空时）** > `tasks.join_next()` > 进度 > 后台更新 > 键盘输入 > 语音 STT（故意最后）。要点：agent token 洪流被"输入队列空"门控，**不会饿死按键**；批量抽干；绘制按 `min_draw_interval` 限速、resize 去抖、按需动画 tick。

**输入→Action**：`handle_input(ev)`→归一化→`ActionRegistry::lookup(key, context)`（`actions/mod.rs:240`）解析到编译期 `ActionId`，带上下文冒泡（pane→agent→global）。`InputOutcome` 驱动 dispatch 与双击确认。

### 8.2 渲染管线（`xai-grok-pager-render`，ratatui 原生）

- 不造自定义富文本类型，直接在 `ratatui::{Line,Span,Buffer}` 上加 **`Renderable` trait**（`render/renderable.rs:21`：`render(area,buf)` + O(1) `desired_height(width)`，为**虚拟化滚动**服务）、保样式的 wrap/truncate、**`vte` ANSI→ratatui 模拟器**、语义多主题（truecolor→256→16 量化、跟随系统明暗）、Kitty/iTerm2 内联图片编码、OSC 8 链接扫描。
- 帧驱动 `render/draw::draw_frame`（`draw.rs:334`）：每帧包在**同步更新**（DEC 2026 防撕裂）里，双缓冲 diff，**空闲帧发 0 字节**（保光标闪烁、低 CPU），字节送**后台 writer 线程**（happens-before 防与抢 tty 的 `$EDITOR`/`$PAGER` 竞争）。
- **内联终端** `xai-ratatui-inline`：ratatui `Terminal` 分叉 + `Viewport = Fullscreen | Inline(height) | Fixed` + 逐格超链接层。`insert_before` 把定稿内容打印到**固定底部区之上**、进入终端原生 scrollback；**minimal 模式**（`--minimal`）用它把定稿块一次性提交进原生 scrollback，只留小 live 区放 prompt/状态。

### 8.3 Scrollback（虚拟化）

- `ScrollbackState`（`scrollback/state/mod.rs:42`）= `IndexMap<EntryId, ScrollbackEntry>` + `running`/`dirty_heights` + `scroll_offset`/`total_height`（`usize`，撑超长会话）+ selection + `layout_cache`。
- `render_scrolled_entries_with_scratch`（`render.rs:223`）走 `entry_layouts_cache: &[EntryLayoutInfo]`（每条缓存 `height`+`gap_after`），**离屏历史不重新布局**，仅可见条目画进可复用 `ScratchBuffer`；每条 entry 有内部可变渲染缓存（`cached_output: RefCell`）。
- 每 entry 裹一个 **`RenderBlock`**（`block.rs:363`）：`Stub/UserPrompt/AgentMessage/ToolCall/Thinking/System/SessionEvent/BgTask/Subagent/...`；工具块再特化 `EditToolCallBlock`（diff 高亮）/`ExecuteToolCallBlock`/`Read/Search/ListDir/...`。

### 8.4 流式渲染（增量）

- Agent 事件经 **`AcpUpdateTracker`**（`acp/tracker.rs:214`，每 `AgentSession` 一个，**纯数据变换、无 UI/IO**）：`handle_update` 匹配 `acp::SessionUpdate`——`AgentMessageChunk→handle_agent_chunk`、`AgentThoughtChunk→...`、`ToolCall/ToolCallUpdate→handle_tool_call`；用 `pending_tools: HashMap` 按 ACP id 归集工具调用、延迟到真实 kind 到达才建 entry、`orphan_updates` 处理乱序；`finish_turn` 在 `PromptResponse` 定稿。
- `handle_agent_chunk` 惰性建流式 `AgentMessage` entry 再 `push_chunk`；`MarkdownContent`（`blocks/markdown_content.rs:56`）持 `StreamingMarkdownRenderer` + 按 `(width, generation, theme)` 的换行缓存，**冻结稳定前缀**（`frozen_wrapped_count`），只对增长的尾巴重排；`Utf8Decoder` 缓冲跨字节增量拆开的多字节序列。

### 8.5 视图与模态

- 三个整屏**视图**（`ActiveView`）：welcome、per-session agent view、**dashboard**（`views/dashboard/`，leader 模式舰队总览：每 agent+subagent 按状态分组、每帧重建 `DashboardRow`、内联 `peek` 预览/回复某行）。
- **模态是模式而非单一类型**：picker 类在装箱 **`ActiveModal`** 枚举（11 变体：`CommandPalette/SessionPicker/Settings/MemoryBrowser/...`，一次一个）；重型模态是 `AgentView` 上独立的 `Option<T>` 字段（`extensions_modal` 的 `/hooks`·`/plugins`·`/mcps`·`/skills` 标签页、`agents_modal`、`rewind_state`、`permission_queue: VecDeque<PermissionViewState>` 仅 `front()` 可交互）。渲染多为自由函数 `render_*(buf, area, &state, &theme)`。

### 8.6 输入与 slash 命令

- **`TextArea`**（`xai-ratatui-textarea/textarea.rs:186`）：文本是**单个扁平 `String` + 字节偏移光标**（非 rope），换行是按宽缓存的字节区间；**undo** 是全快照 + 按类批处理（深度 100）；**`TextElement`** 原子内联"药丸"（`@file` 引用、粘贴 chip，光标跳过、渲染成样式化 display）。键位是 `input` 里硬编码 match（Emacs/readline + 平台变体）。
- **Slash 命令 = trait + 可变注册表**（非枚举）：`trait SlashCommand`（`slash/command.rs:132`）的 `run(...) -> CommandResult`（`Handled | Message | Action | InjectSkill | PassThrough`）；`CommandRegistry` 持 `Vec<Arc<dyn SlashCommand>>`（~70 内置 + shell 广播的 `AcpSlashCommand`）；补全用 `nucleo` 模糊匹配 + MRU。三套补全面板并存：`slash_dropdown`、shell `completion_dropdown`、`@`-file `file_search`。

### 8.7 TUI ↔ Agent 连接

- 传输 = **ACP over `xai-acp-lib`**。`AcpConnection`（`acp/mod.rs:50`）= `tx/rx/ModelState/auth`（+ leader 模式的 `leader_status_rx`）。
- **进程内模式** `spawn_grok_shell`（`acp/spawn.rs:36`）：`MvpAgent` 跑在**专用 worker 线程 + 单线程 tokio `LocalSet`**，经内存 `acp_channels()` 以 `Rc<MvpAgent>` 直接 RPC 派发（无管道）。**Leader 模式**经 IPC 连协调进程管舰队（这门控 dashboard）。
- 入站：`acp_rx` → `acp_handler::handle`（`acp_handler/mod.rs:137`）；`SessionNotification` 按 session id 路由、`eventId` 高水位 + `promptId` 去重、`handle_update` → tracker → scrollback。交互**请求**：`RequestPermission → handle_permission_request`（入队 `PermissionViewState`）；ask-user-question/plan 审批作为内联待输入 entry（脉冲圆点）。用户回答 → `Action` → dispatch → `Effect` → 经 `acp_tx` 回送。出站 prompt：`Action::SendPrompt → Effect::SendPrompt → acp_send`。

---

## 9. 端到端：一个 turn 的完整数据流

以「用户在 TUI 里敲 `修复这个 bug 并跑测试` 回车」为例：

```
① TUI 输入 (pager)
   键入 → AgentView::handle_input → ActionRegistry.lookup → Action::SendPrompt
   → dispatch (reducer, 纯同步) → Effect::SendPrompt → effects::execute
   → acp_tx 发 ACP session/prompt
        │  (进程内: Rc<MvpAgent> 直派; leader 模式: Unix socket 长度前缀 JSON 多路复用)
        ▼
② 运行时接入 (shell)
   MvpAgent::prompt → SessionCommand::Prompt → SessionActor 邮箱
   run_session(select!) → queue_input → maybe_start_running_task
   → AgentTask::new_prompt → spawn_local(handle_prompt)
        ▼
③ Agentic 主循环 (shell/session + agent)
   handle_prompt: 解析 slash/skill → 推用户消息入 chat-state(actor)
   → 外层 goal-round 循环 → process_conversation_turn { loop:
        a. 注入到期 <system-reminder>(interjection/skill/memory/MCP/AGENTS.md)
        b. 查自动 compaction (≥85% → 调模型摘要, splice 历史)
        c. 组装 effective_tools(ToolSpec[]) + chat_state.build_request → ConversationRequest
        d. run_turn_via_sampler ─────────────┐
        ▼                                     │
④ 采样 (sampler, 多线协议)                     │
   SamplerHandle.submit_and_collect → SamplerActor(JoinSet)
   → run_request_task(重试 + doom-loop 预算)
   → SamplingClient 按 ApiBackend 分派:
        /responses (xAI) | /chat_completions (OpenAI) | /messages (Anthropic)
   ├─ 服务端 HostedTool(WebSearch/XSearch) 由后端 agentic sampler 自跑多轮
   └─ SSE 归一成 ConversationResponse
        │
        ├──(并行)──▶ 流式 drainer: SamplingEvent → ACP AgentMessageChunk/
        │            ThoughtChunk/ToolCallDelta → acp_rx → AcpUpdateTracker
        │            → scrollback 增量渲染 (冻结前缀, 只重排尾巴) ──▶ ① 屏幕
        ▼
   turn 循环拿到"收齐的"ConversationResponse (5s 屏障对齐事件顺序)
        ▼
⑤ 工具阶段 (若 response.tool_calls 非空)
   execute_tool_calls → 对每个调用:
     ├─ 权限门 (workspace/permission actor, 7 步):
     │    PreToolUse hook → 托管策略 deny(在 YOLO 前) → YOLO → 会话授权
     │    → auto/LLM 分类器 → 沙箱自动放行 → 托管 allow/ask → 交互 AcpPrompter
     │        │ (RequestPermission → TUI 弹批准; 用户选择回送)
     ├─ 派发 FinalizedToolset.call_streaming (Computer Hub / LocalRegistry)
     │    ├─ search_replace: 读→CRLF 归一→匹配→写回→FileWritten(旧+新, 供 rewind)
     │    │    → HunkTrackerActor(similar diff, 稳定 HunkId, AgentEdit 归属)
     │    │    → 每 prompt 边界 FileStateTracker 存 RewindPoint 快照
     │    └─ run_terminal_cmd: TerminalBackend(本地 process-wrap 管道 | 远程 ACP backend)
     │         → 100ms 增量刷 BashOutput → drainer → scrollback (ExecuteToolCallBlock)
     │         → 受 OS 沙箱(Landlock/seccomp/Seatbelt)整进程约束
     ├─ 工具输出追加 <system-reminder>(LSP 诊断/任务完成/skill 发现)
     └─ 结果作为 ToolResult item 推回 chat-state
        ▼ (回到 ③ 的 loop 顶: 带工具结果再采样)
⑥ 终止与收尾
   tool_calls 为空 → (TodoGate 可能强制再一轮) → TurnOutcome::Completed
   → 持久化任务写 updates.jsonl / chat_history.jsonl (+ SQLite FTS5 索引)
   → (可选) memory "dream" 整合 → 通知(OSC 终端提示) → TUI 空闲
```

> 若模型在 ③c 调 `spawn_subagent`：`SubagentCoordinator` 起子会话（独立上下文、共享父 fs/终端/hunk-tracker，深度上限 1，可选 worktree 隔离），并发跑另一套 ③–⑥，完成后把摘要作为 tool 结果回喂父循环。

---

## 10. 设计亮点与工程质量

**架构主线**

1. **一个二进制、多形态**（TUI / headless / ACP stdio / serve / leader），靠 **leader 守护进程**让多前端共享同一 agent 与会话状态。
2. **ACP 为中轴**：UI ↔ agent ↔ MCP ↔ subagent 全走 Agent Client Protocol（+ `x.ai/*` 扩展方法），对内对外同一套协议，也因此能被 Zed/Neovim/Emacs 直接接入。
3. **协作式单线程 actor**（SessionActor / ChatState / Sampler / HunkTracker / Permission）：消息传递、无锁、`LocalSet` + `Rc`，避开 `Send` 约束又保持并发。
4. **两层循环 + 流式解耦**：内层 sample→工具→回喂，外层 goal/recovery；渲染流由独立 drainer 并行推送，turn 控制等"收齐"的响应。
5. **多线协议 sampler**（Responses/ChatCompletions/Messages）+ **服务端 hosted tools** + **doom-loop 恢复**——既接 xAI 自家，也接任意 OpenAI/Anthropic 兼容端点。
6. **纵深防御的安全模型**：权限（7 步、deny 先于 YOLO、LLM 分类器兜底）× OS 沙箱（Landlock/seccomp/bubblewrap/Seatbelt，整进程不可逆）× 企业强制（Ed25519 签名策略、MDM、fail-closed）。
7. **可恢复性**：per-prompt 文件快照 `/rewind` + 逐 hunk accept/reject + CoW worktree 隔离 + 崩溃会话注册表 + JSONL 权威日志。
8. **渐进上下文管理**：token 预算驱动的 compaction（两遍预热、tool-result 边界吸附）、渐进披露的 skills、混合检索的语义 memory + "dream" 整合。

**兼容与"借用"策略**：工具实现移植自 **openai/codex**（`apply_patch`）与 **sst/opencode**（`bash`）；深度读写 **Claude Code / Cursor** 的 `.claude/`、`.cursor/` 配置、skills、rules、AGENTS.md、MCP、hooks，并能**恢复 Claude/Codex/Cursor 会话**——把生态既有资产直接纳入。

**工程质量**：Rust 2024 / 1.92，~70 crate 清晰分层（纯类型叶子 → 核心库 → shell 中枢 → pager UI → 组合根），**1250+ 测试文件**，release 用 thin-LTO + jemalloc，proto codegen（`GrokToolsService`），自研崩溃处理、遥测（Mixpanel/Sentry/OTel）、PTY 测试 harness（`ptyctl`）、纯 Rust Mermaid→PNG。

---

## 11. 附录 · 关键类型与入口速查

> 路径均相对 `crates/codegen/`（common crate 除外）。

**组合根 / 运行模式**
- `xai-grok-pager-bin/src/main.rs` — `main:1592`、`async_main:1666`
- `xai-grok-shell/src/agent/app.rs` — `run_stdio_agent`、`run_headless`、`run_leader:917`

**Agentic 循环**
- `xai-grok-shell/src/session/acp_session_impl/run_loop.rs:33` — `run_session`
- `.../turn.rs` — `handle_prompt:210`、`process_conversation_turn:1693`（loop@1799）、`process_conversation_turn_with_recovery:1346`
- `.../tool_calls.rs` — `execute_tool_calls:284`、`handle_sampling_event:2304`
- `.../sampler_turn.rs:860` — `run_turn_via_sampler`
- `.../types.rs` — `TurnOutcome`、`SamplerTurnOutcome`、`ToolLoop`
- `xai-grok-shell/src/session/acp_session.rs:564` — `SessionActor`

**Sampler**
- `xai-grok-sampler/src/handle.rs:113` — `SamplerHandle::submit_and_collect`
- `.../actor/mod.rs:27` — `SamplerActor`；`.../actor/request_task.rs:124` — `run_request_task`
- `.../client.rs` — `ApiBackend`（Responses/ChatCompletions/Messages）；`.../events.rs:28` — `SamplingEvent`；`.../doom_loop.rs`
- `xai-grok-sampling-types/src/conversation.rs` — `ConversationRequest:516`、`ConversationItem:28`、`ToolSpec:464`、`HostedTool:478`、`ConversationResponse:695`

**Agent 定义 / prompt / compaction**
- `xai-grok-agent/src/agent.rs` — `Agent`；`.../builder.rs` — `AgentBuilder`
- `.../prompt/context.rs:84` — `PromptContext`；`.../prompt/template.rs`、`prompt_encrypted.rs`
- `.../system_reminder.rs:14` — `ReminderPolicy`；`.../compaction.rs` — `CompactionPolicy`
- `xai-grok-agent/src/config.rs:714` — `AgentDefinition`；`.../discovery.rs:18`

**工具**
- `crates/common/xai-tool-runtime/src/tool.rs:36` — `Tool`；`:306` — `ToolDyn`；`:246` — `TypedToolOutput`
- `crates/common/xai-tool-runtime/src/{dispatch,context,error,notification}.rs`
- `crates/common/xai-tool-protocol/` — Computer Hub 线类型
- `xai-grok-tools/src/registry/types.rs` — `ToolRegistryBuilder:519`、`new:657`、`finalize:915`、`FinalizedToolset:445`、`call_streaming:1470`、`finalize_output:1582`
- `xai-grok-tools/src/implementations/grok_build/{bash,search_replace}/mod.rs`
- `xai-grok-tools/src/computer/types.rs:261` — `TerminalBackend`；`:52` — `AsyncFileSystem`
- `xai-grok-tools/src/{tool_taxonomy,normalization,attribution,bridge}.rs`

**工作区 / 执行 / 沙箱 / 权限**
- `xai-grok-workspace/src/handle.rs:370` — `WorkspaceHandle`；`session/mod.rs:441` — `WorkspaceShared`、`:52` — `WorkspaceSession`
- `.../workspace_ops.rs:1206` — `WorkspaceOps`（Local/Proxy）、`:87` — `WorkspaceOp`
- `.../session/git.rs:1217` — `status`；`.../session/checkpoint.rs:238/:372` — `on_turn_boundary`/`rewind_to`
- `.../permission/manager.rs` — `spawn_permission_manager:826`、`request:617`、决策管线 `:1156-1533`
- `xai-fast-worktree/src/worktree/execute.rs:254` — `execute_create_worktree_dispatch`
- `xai-hunk-tracker/src/actor/mod.rs:103` — `HunkTrackerActor`
- `xai-grok-sandbox/src/lib.rs` — `apply:137`、`bwrap_reexec_command:240`；`profiles.rs`、`child_net.rs:9`

**扩展**
- `xai-grok-mcp/src/servers.rs` — `McpState:340`、`start_mcp_server:4042`、`get_tool_registrations:3784`
- `xai-grok-hooks/src/event.rs:13` — `HookEventName`（14 事件）；`.../dispatcher.rs:31`
- `xai-grok-agent/src/plugins/manifest.rs:138` — `PluginManifest`
- `xai-grok-memory/src/{storage,index,search,dream}.rs`
- `xai-grok-config/src/loader.rs:189` — `ConfigLayers::load`；`config-types/src/flags.rs:101` — `resolve_bool_flag`
- `xai-grok-subagent-resolution/src/overrides.rs:41` — `resolve_effective_overrides`

**TUI**
- `xai-grok-pager/src/app/actions.rs` — `Action:38`、`Effect:1320`、`TaskResult:2050`
- `.../app/dispatch/router.rs:129` — `dispatch`；`.../app/effects/mod.rs:34` — `execute`
- `.../app/app_view.rs:534` — `AppView`；`.../app/event_loop.rs:1680` — `run`
- `.../scrollback/state/mod.rs:42` — `ScrollbackState`；`.../scrollback/render.rs:223`
- `.../acp/tracker.rs:214` — `AcpUpdateTracker`；`.../acp/spawn.rs:36` — `spawn_grok_shell`
- `xai-ratatui-inline/src/terminal.rs:157` — `Terminal`/`Viewport`；`xai-ratatui-textarea/src/textarea.rs:186` — `TextArea`
- `xai-grok-pager-render/src/render/draw.rs:334` — `draw_frame`

---

*本文档基于对源码的直接阅读整理，锚点行号对应上述 `SOURCE_REV`。如需就任一子系统继续深钻（如 sampler 的 doom-loop 恢复算法、hashline 锚点编辑方案、compaction 两遍算法、或 leader 多路复用协议细节），可在此文档基础上展开。*
