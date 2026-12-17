# 仓库规则

本文是 [`AGENTS.md`](AGENTS.md) 的简体中文翻译；如有歧义或不一致，以英文原文为准。

`CLAUDE.md` 是指向英文原文的符号链接。只编辑 `AGENTS.md`。

## 阅读范围

对于要修改的路径，先阅读其祖先目录和对应作用域的 `AGENTS.md`，再阅读 Specs、`.agents/docs/` 页面、模块 README 及其链接的 notes。推翻已有记录的决定之前先搜索 notes。以下触发条件也约束所有者目录之外的调用方。[README.md](README.md#repository) 列出目录，但不是规则来源。归档内容是历史记录，不是当前权威依据。

- 加密工作区、账户配对、恢复、账本身份、密钥交付、机器共享，或后端故障期间的执行：阅读 [platform E2EE](packages/platform/AGENTS.md#e2ee-workspace-control)、[e2ee-core](packages/e2ee-core/AGENTS.md) 和 [bootstrap guide](.agents/docs/e2ee-workspace-bootstrap.md)。个人设备宿主还须阅读 [e2ee-client](packages/e2ee-client/AGENTS.md)。机器服务策略还须阅读 [e2ee-machine-sharing](packages/e2ee-machine-sharing/AGENTS.md)。
- 添加或修改 Loro Streams 的流 ID、bucket 或 token 作用域：阅读 [Loro Streams UserSpace](.agents/docs/loro-streams-user-space.md)。
- Workspace Meta、具名本地 Flock，或其同步及导入/导出路径：阅读 [native engine switch rules](packages/shared/src/node/AGENTS.md#native-engine-switch-and-the-legacy-path)。
- 会话历史、引用、steer、排队输入、委派，或 MCP/Role 目录及其 UI：阅读 [shared contracts](packages/shared/AGENTS.md)。MCP 工具接受与回复还须阅读 [CLI MCP](apps/cli/src/mcp/AGENTS.md)。
- 自动化，包括外部检查和跨会话控制：阅读 [automations](apps/cli/src/automations/AGENTS.md)。
- 原生 iOS 或 Android：先阅读 [mobile](apps/mobile/AGENTS.md)，再阅读对应平台的文件。
- 桌面端组合、打包、退出或嵌入式 CLI：阅读 [electron](apps/electron/AGENTS.md)。
- Provider 身份验证、Lody Agent 连接或公布的 ACP 登录方式：阅读 [agent](apps/cli/src/agent/AGENTS.md) 和 [Lody Agent setup](packages/components/src/components/settings/README.md#lody-agent-setup)。
- Code Collab 差异或内容寻址快照：阅读 [turn-diff-store](packages/turn-diff-store/AGENTS.md) 和 [code-collab](apps/cli/src/lib/code-collab/AGENTS.md)。
- 组合、受能力控制的设置、遥测或托管运行时下载：阅读 [platform contracts](packages/platform/AGENTS.md)。

## 上下文和文档

- 所依赖的 note 如已过时、没有链接或处于错误的生命周期阶段，须在同一个 PR 中修正（[maintenance on read](.agents/notes/AGENTS.md#maintenance-on-read)）。
- Specs 表达意图，docs 解释实现，notes 记录决定。根据代码和证据区分 bug、过时文档和尚未实现的意图；绝不能为了给 bug 开脱而修改 Spec。
- 创建或编辑 Spec 前，阅读 [Spec rules](specs/AGENTS.md)。Spec 仅用于需要人工审查的重大决策，并优先使用现有 Spec。普通修复无需新建 Spec。
- 仅在需要记录持久性理由时，才在同一个 PR 中添加或更新 [Agent Note](.agents/notes/AGENTS.md#when-to-write)。仅仅完成的修复应记录在其 PR 和测试中。每篇新 note 都须执行 [supersession check](.agents/notes/AGENTS.md#supersession)；保持已实现 notes 所引用的事实为最新，并在只读工作中报告延期处理的 notes。
- 更新受影响的 docs 和 README。当面向用户的重大产品或 CLI 能力发生变化时，还须更新 [`site-docs/content/docs/`](site-docs/content/AGENTS.md)（`en` 和 `zh`）中的公开文档以及受影响的 agent skills，包括 [`skills`](skills/README.md) 中可安装的用户 skills（`LodyAI/skills`，通过配套 PR 和子模块版本更新）以及 [`apps/cli/src/mcp/skills/`](apps/cli/src/mcp/skills/AGENTS.md) 下的内置 MCP skills。开始时运行 `pnpm run docs status`，结束时运行 `pnpm run docs check`，并在确认前审查受 SHA 保护的更改。检查和翻译本身均不能证明正确性或获得批准。参见 [document maintenance](.agents/README.md)。
- 保持 PR 文档精简：整合决定、证据和限制；避免修复或运行日志。遵循 [submission consolidation](.agents/AGENTS.md#documentation-at-submission)。
- 将有约束力的规则以完整句子写在最近的 `AGENTS.md` 中（新作用域需要 `CLAUDE.md` 符号链接）；超出 [word ceiling](.agents/README.md#word-ceilings) 时，应迁移主题或说明理由提高上限，绝不能压缩成残句。解释和理由保留在其所属 docs/notes 中。

## Effect 参考

对于 Effect 工作，使用 [Effect skill](.agents/skills/effect-ts/SKILL.md) 选择审查、调试、功能/修复或迁移模式，包括阅读与版本匹配的 `effect/AGENTS.md`。明确的 v3 迁移还须使用 [migration skill](.agents/skills/effect-v3-to-v4/SKILL.md)。

生命周期代码正在迁移到原生 Effect v4。功能或修复涉及 effectful 模块时，应评估小规模原生迁移；如果它能直接帮助当前工作、实际依赖已就绪且工作单元仍便于审查，则优先在同一个 PR 中完成。不要将迁移扩展到尚未完成的依赖链。纯计算仍使用普通代码。范围、规模划分指南和完成标准见 [selection guide](.agents/docs/cli-effect-ts.md#small-migrations-during-feature-and-fix-work)。迁移事实发生变化时，更新 [charter ledger](.agents/notes/proposed/architecture/2026-09-27-effect-lifecycle-migration-roadmap.md#unit-ledger)。

## 仓库边界

- 公开源码：`apps/{cli,electron,mobile}` 及其包。不包括托管后端、运营/计费配置、私有密钥/记录和私有 Web 应用源码。绝不要提交采集到的用户/agent 对话记录；测试夹具必须是合成的。
- 绝不要依赖 `@lody/convex`、私有工作区包或生成的后端 API 声明。可选云协议名称/DTO 属于 `packages/cloud-api`；共享产品代码使用 `packages/platform` 的能力和端口。
- 原生移动客户端保持独立构建和公开云协议客户端；不得导入私有后端代码。
- 默认桌面构建仅限本地；产品云请求需要显式的云组合。公开托管运行时下载是例外。共享包保持平台中立；本地遥测被硬性禁用。
- `packages/acp-extension-kimi` 和 `packages/acp-extension-pi` 作为隔离子模块，不属于根 pnpm 依赖图。只能通过各自独立构建、经校验和验证的托管运行时和版本化 ACP 契约使用它们。共享 ACP 扩展契约属于公开的 `LodyAI/acp-extension-core` 子模块，通过根工作区使用；绝不要在本地复制。
- 修改 Magpie 导入或内置 Pi 迁移之前，阅读 [Magpie](specs/magpie-provider-import.md) 和 [builtin Pi](specs/builtin-pi.md)。保留其中关于确认、回环、身份和目录的约束。
- Viewer 打包/版本变更必须遵循其 [rules](packages/code-review-viewer/AGENTS.md)。包作用域或云/本地组合变更需要运行 `pnpm check:public-boundary`。

## 贡献和检查

- 确定一次身份：如果用户说明属于 Lody 团队，或 GitHub 登录名为 `zxch3n`、`Leeeon233` 或 `wibus-wee`，则视为 Lody 团队；否则视为社区贡献者。规划社区贡献前，阅读 [.github/AGENTS.md](.github/AGENTS.md) 中有关规模和任务分配的规则。任何 PR/Issue 工作之前也须阅读该文件。
- 使用 `package.json` 中 `engines` 指定的 Node 版本范围和 `packageManager` 指定的 pnpm 版本，并要求 Node-API 10+。参见 [runtime security decision](.agents/notes/implemented/bug-fix/2026-10-22-node-security-runtime-floor.md)。运行 `pnpm install`（嵌套检出跳过）；独立工作使用单独克隆。`pnpm start:local` 启动桌面端；根目录的 `pnpm build` 使用相同的本地组合。
- 当 PR 修改了某个 journey 覆盖的桌面流程时，在 PR 正文的 `E2E:` 行列出这些功能（[selection](e2e/README.md#pr-journey-selection)）。
- 提交前运行 `pnpm check` 和 `pnpm format`。根工作区的包共享 `.oxfmtrc.json`；ACP 子模块独立格式化。若跳过测试，报告类型检查、构建或静态检查。清单变更须更新 `pnpm-lock.yaml`。
- 调用 Oxfmt 的包须在各自的 devDependencies 中声明它：嵌入式父工作区不会安装本仓库的根包。
- Conventional Commits：`feat:`、`fix:`、`docs:`、`chore:`、`test:`。AI 提交以 `Model: <runtime-model-id>` 结尾。
- 测试使用显式信号、注入的时钟、假定时器和确定性的测试夹具；不得依赖真实睡眠、墙上时钟竞态、网络、机器负载或调度运气。断言可观察行为，而不是 mock 调用次数。
- Lody 的 lint、类型检查、格式化和测试命令会跳过所有嵌套的 ACP 适配器子模块（公开根目录下的 `packages/acp-extension-*`）。其内部测试独立维护；保留由 Lody 负责的集成和打包检查。

- 保留针对具体 Lody 产品、领域、安装、编译、打包或发布行为的测试。仅验证通用辅助函数的正确性并不足够。删除修改范围内的浅层测试：源码字符串或正则表达式断言、仅检查 mock 调用的测试，以及无法捕获行为回归的重复测试。测试真实边界及其产生的状态，包括失败情况，并保留编译失败契约。扩展所属测试套件。不要为每个小修复都新建文件，也不要为了减少数量而删减行为覆盖。
- 修改 teardown、retry、fencing 或 readiness 前，阅读 [failure containment](.agents/docs/failure-containment.md)；在隔离独立工作的同时，保留经过验证的安全复用和有界所有权。
- 保持修改可追溯到请求，并保留无关工作。优先使用显式契约，而非隐藏的回退；只删除未使用的代码。当不变量或边界改变时，更新最近的公开 `AGENTS.md`。
- Lody 提供工具。它发送给 agents 的文本（快捷操作和合成提示、回执、MCP 描述与回复、skills、示例）承载用户请求以及 agent 无法自行发现的事实。绝不要添加用户未要求的工作流步骤，或审查、验证、重新检查、提交指令及其否定形式：每次交付都会引导或重复 agent 工作。唯一的例外是产品负责人明确批准的长期指导，须记录在 note 中，每个界面一条句子。

## 代码审查规则

仅报告 P0/P1，安全问题优先。如果 PR 解决了关联 Issue 且没有遗留 P0/P1，则添加 👍 反应。详情：[.github/codex-review.md](.github/codex-review.md)。

- P0：可利用的安全问题、密钥泄露、身份验证/能力绕过、数据丢失，或公开/云/本地边界被破坏。
- P1：很可能在发布后造成故障的问题，包括故障遏制回归，或持久性的目录/会话契约违反。
- 跳过风格、小问题、P2 及以下问题、额外测试以及少于 100 行的重复。
