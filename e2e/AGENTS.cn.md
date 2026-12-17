# 桌面端 E2E 贡献指南

> 本文是同目录英文 `AGENTS.md` 的中文译文，仅供参考。如有歧义或不一致，以英文原文为准。

`CLAUDE.md` 是指向英文 `AGENTS.md` 的符号链接。只编辑 `AGENTS.md`。根目录的 `AGENTS.md` 同样适用。

## 运行时边界

- 应用 E2E 始终通过 Playwright Electron（`@playwright/test`）启动构建好的 OSS 桌面端。仅在浏览器中运行的渲染器测试应放在 `packages/components`。
- 运行前通过 `pnpm e2e:build` 构建一次（`apps/electron/scripts/build-e2e-fast.mjs`，基于内容哈希的增量构建）。场景使用 `apps/electron/out/main/index.js` 和同步到 `apps/electron/resources/cli` 的 CLI，绝不重新构建。
- 使用真实的 Electron 主进程、预加载脚本、渲染器、IPC 拓扑和随应用提供的 CLI。只有与外部模型或提供方的通信可以模拟，通过统一的 HTTP 控制服务 `ScriptedAcpServer`（`src/harness/scripted-acp-server.ts` + `fixtures/unified-acp.mjs`）实现。
- 非引导场景直接进入工作区（`forceOnboarding: false`），并通过未打包环境下的 `LODY_E2E=1` 桥接（`window.__LODY_E2E_BRIDGE__`）预置所需的代理和项目。该桥接将操作委托给真实的生产 atom 和命令。
- 每次运行独占临时 Electron 用户数据目录、Lody 数据目录、工作区、产物目录，以及由内核分配的 CLI 宿主回环端口（Windows 上也可以是唯一的命名管道）。`LODY_E2E=1` 和宿主端点一同传给 Electron 及所有派生的 CLI 进程。绝不能终止或附加到用户现有的 Lody 进程。
- 场景默认在彼此隔离的 Electron worker 中并行运行。为了将本地迭代缩短到 2 秒以内，`pnpm e2e:warm`（`LODY_E2E_WARM=1`）会在同一 worker 内跨非 `@isolated` 测试文件复用 Electron 和 CLI 进程。重启或终止 Electron、更改主题、快捷键或引导流程，或安装初始化脚本的测试，均应标记为 `@isolated`。
- 未打包的冒烟测试在一次性配置中设置仅供开发使用的现有明文认证存储标志（`LODY_ELECTRON_PLAINTEXT_AUTH_STORAGE=1`，macOS 上还加上 `--use-mock-keychain`），以避免 macOS 钥匙串审批和“找不到钥匙串”（Keychain Not Found）对话框。这类运行不能验证原生钥匙串的验收情况，也不能验证打包应用的认证行为。
- 嵌入本项目的仓库可以启动同一桌面端的自有组合。为此可设置 `LODY_E2E_APP_DIR`（包含 `package.json`、`out/` 和 `resources/cli/` 的目录）、`LODY_E2E_APP_CONFIG`（JSON `{ env, args }`），以及 `LODY_E2E_TARGET` / `LODY_E2E_TARGET_MODULE`（调用 `registerPlaywrightDesktopTarget`）。不设置时，测试框架原样启动 OSS 构建。隔离配置项始终优先于额外配置值，本仓库不指名任何私有内容。
- 未打包 E2E 的 BrowserWindow 应默认隐藏，并禁用渲染器的后台节流。可设置 `LODY_E2E_SHOW_WINDOW=1` 显示窗口进行调试。

## 场景契约

- `journeys/registry.json` 是有效用户旅程和有证据支持的覆盖缺口的机器可读权威来源。`COVERAGE.md` 由它生成，绝不能手动编辑该矩阵。每个可执行场景必须恰好对应一条 `active` 登记记录，且 ID、优先级、运行时和功能路径一致。
- 待办评分必须是确定性的。候选项的语义指纹涵盖运行时、夹具、按顺序排列的动作、检查点及清理操作。受阻的覆盖缺口保留在登记表中，并通过 `blockedReason` 说明可采取行动的原因；选择时跳过这些项，不阻塞其余队列。有效旅程的 `blockedReason` 始终为 null；隔离旅程始终记录非空原因。
- 本地编写流程每次运行最多认领一条待办记录。Codex 在临时分离头指针的工作树中工作，不得修改产品代码、测试框架策略、登记表或生成的覆盖矩阵。它打包候选项，但不执行生成的代码。经人工明确审查后，第二个临时工作树将该记录提升为有效状态，证明移除一条断言后测试会失败，恢复文件的精确哈希，并运行三轮全新的针对性测试及完整套件。只有通过的候选项才会应用到维护者的检出目录。两条命令均不会发布候选项。
- 每个场景都有 `@lody`、`@essence`、`@P0` 或 `@P1` 中恰好一个标签、恰好一个表示所属运行时的 `@runtime-*` 标签，以及一个稳定的 `@LODY-AREA-NNN` ID。
- `@P0` 是简短且阻塞合并的用户旅程。`@P1` 是更深入的用户旅程，按计划或标签运行。`@runtime-none` 表示不需要 ACP 模型运行时，不表示可以模拟随应用提供的 CLI。
- 不要提交 `@wip` 场景。`src/specs/*.spec.ts` 中的测试规范应保持声明式；可复用的选择器和交互策略放在 `DesktopApp` 或页面对象中。
- 优先使用无障碍角色和由产品控制的稳定测试 ID。绝不能按生成的类名或动画时序选取元素。
- 等待可观察的状态或明确的协议响应。禁止使用真实等待、依赖实际时间的竞态、掩盖失败的重试和真实网络调用。

## 证据与测试通道

- 回归 E2E 是确定性的，失败时会阻塞流程。失败时保留截图、Playwright 跟踪记录、渲染器和主进程日志、CLI 积压记录、进程与内存快照，以及机器可读的失败索引。
- 每日回归独立录制每个场景，删除通过场景的视频，并为每个失败场景保留一个 `failure.webm`。每个套件运行一个包含 macOS、Linux 和 Windows 的矩阵；在其他平台的矩阵任务证实稳定之前，失败 Issue 协调器将 macOS 产物作为权威证据。只读运行器仅上传证据；默认分支上受信任的协调器校验每个有大小限制的 WebM 文件，并将其附加到一条可独立重试的每日失败 Issue 评论中。只有完整的每日回归成功才可以关闭该 Issue；冒烟测试成功绝不会清除可能涉及 P1 覆盖的失败状态。
- 当 PR 正文含有列出功能名称的 `E2E:` 行，或 PR 带有 `e2e` / `e2e-full` 标签时，PR 回归在 Linux 上运行。指定的功能与所有 P0 功能一同运行（[选择规则](README.md#pr-journey-selection)）。新增功能、重命名功能或调整其优先级时，保持该处的功能表同步更新。PR 回归同样录制场景并保留失败视频。其只读运行器上传证据；默认分支上受信任的协调器可以验证该产物，但只能将其附加到当前与之匹配的 PR 头提交。
- 验收是单独且不可变的一轮。它记录通过的用户可见检查点及指标，供人工审查；后续修复应开启新一轮。
- Scout 是单独的、不阻塞流程的长稳测试通道。它可以复用本测试框架和页面对象，但自行负责重复执行、显式 GC 检查点、斜率分析和诊断用堆快照采集。绝不能把长稳测试阈值放入 `@P0` 或 `@P1` 回归场景。
- `e2e/artifacts/` 下的运行产物不纳入版本控制。提交到套件中的夹具必须是合成的，不得包含任何用户或代理的对话记录。

修改套件元数据后运行 `pnpm e2e:check`；修改测试框架或有效的 P0 用户旅程后运行 `pnpm e2e:build && pnpm e2e:smoke`。
