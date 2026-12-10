# 变更记录

本包遵循[语义化版本](https://semver.org/lang/zh-CN/)。dsh 宿主版本线的对应关系写在
`package.json` 的 `engines.dsh` 与 `dsh.compatibility` 里，插件市场按它判断"这个插件跟你的宿主兼不兼容"。

## 1.8.0

**主题：适配 dsh 0.2.3 的 workspace 边界 —— 会话切换目录（含 worktree）后，/team 不再写到旧目录**。
**本版不改工件格式、不改协议；0.2.2 上行为逐字不变。**

### 为什么

dsh 0.2.3 把 `sandboxPolicy.resolve({session}).workspaceRoot` 的来源从 `session.header.cwd` 改成了
`workingDirectory.get(session) ?? session.header.cwd`（见 `dsh-sandbox-policy` 的 `sessionWorkspaceRoot`）。
插件此前按 `header.cwd` 推导目标路径与归属会话：一旦用户进入 worktree / 切换会话 cwd，两者分叉 ⇒
工件被写到**原项目**，而宿主围栏只允许**当前工作目录** ⇒ 写入被拒（Issue #1 的同类失败，触发条件变了）。
0.2.2 上宿主仍以 `header.cwd` 为边界，所以那个版本上的行为不变。

### 变更

- 新增 `hostWorkspaceRootFor(ctx, session)`：**问宿主，不猜字段** ——
  ① `sandboxPolicy.resolve({session}).workspaceRoot`（权威；0.2.2 = header.cwd，0.2.3+ 跟随 workingDirectory）
  ② 没有 sandboxPolicy ⇒ `workingDirectory.get(session)` ③ 再退 `header.cwd`；任何一步抛错都继续回退，绝不抛。
- 用它替换 `sessionOwningTarget` / `cwdFromSession` / `/team` 建 run 的 cwd 来源；授权链
  （`policyResolverForTargets` → `sp.resolve({session})`）不变 —— 它本来就交给宿主解析，现在**选会话**与**授权根**同源。
- 新增 ⑬ 组单测（`cordis-fs-port.test.mjs`）：宿主 root 优先、目标在旧 header.cwd 下不再当选、
  回退链（无 sp / resolve 抛错 / 无 workspaceRoot）、授权凭据 = 宿主 root；0.2.2 行为原样。
- 兼容表增补 `0.2.3-alpha.4: compatible`（实测：17 份 preset 全部挂载、无 `broken`，
  `/plugins/dsh-expert-team/state` 200、客户端 bundle 正常加载）。
- 新增变异体 `M177-workspace-root-ignores-host-policy`（忽略宿主 `workspaceRoot` ⇒ ⑬ 组必须变红），变异目录 177 条。

### 兼容性

- `engines.dsh` 不变（`>=0.2.2-rc.1 <0.3.0-0`）；无配置/工件/preset 结构变更。

## 1.7.1

**主题：对齐 dsh 0.2.2 的三处口径 —— 文档、兼容表、macOS 浮层拖拽；不改工件格式、不改协议。**

- **SKILL 规则 21**：0.2.2 起委派时的 `reasoning_effort` **必须与 `provider` + `model` 同时给**——只给 effort 会在创建子代理前被宿主拒绝（`child LLM reasoning_effort requires both provider and model`）。默认推荐**三个都不给**，吃 preset 里该角色的 `agentOptions.reasoningEffort` 基线，路由继续继承会话、`auto` 的 failover 仍然有效；凑三件套只在"确实要换档"时用，代价是 pin 掉路由。
- **兼容表**：`engines.dsh` 与 `compatibility.dsh` 补上限 `<0.3.0-0`（0.3 需重新验证后再放开），`dshReleases` 增补 `0.2.2-rc.5: compatible`——本机 rc.5 上 13 个 preset 声明（lead + 12 角色）全部 active，`gate:preset` 158 行零失败。
- **客户端浮层（macOS Desktop）**：`.exp-panel` 是 `position:fixed;top:0` 的右侧面板，会盖住标题栏；dsh 0.2.2-rc.1 起窗口拖拽区只认 `data-window-drag` 行内的控件，故给面板根节点加 `data-window-drag-exclude`，否则点面板里的按钮会变成拖窗口。
- **文档**：`llms.txt` 宿主下限与 Node 下限（≥ 24.9.0）同步为真实值。

## 1.7.0

**主题：成本与循环治理 —— 少绕步、少重放、早压缩**。
**本版不改工件格式、不改协议；改的是默认值与一个只提醒不阻断的预算守门。**

### 为什么（实测，不是推测）

`team/METRICS.md` 的 token 一节（5 个 run / 5,861 步）：**输出 token 只占总量 0.34%**，费用结构是
未缓存输入 30% · 缓存输入 52% · 输出 18% ⇒ **费用 = 步数 × 每步上下文**，"让模型少说点"不是杠杆。
两个 run 的 lead 占比 **84% / 92%**，单 run 最高 **3,475 步**；峰值 prompt **807K**（默认压缩要到 ~800K 才触发）。

### 变更

- **lead 步数预算**（`lib/lead-budget.js`，新）：只数 **lead（depth 0）且属于某个 run** 的工具调用，
  到 **200 / 600 / 1200** 各提醒一次（`additionalContexts` 的 `form:'notice'` 消息，与宿主
  `dsh-repeat-tool-reminder` 同一套非阻断通道；同一阈值只提醒一次，按 run 计数、上限 256 个 run）。
  文案逐级升级：派工 → 收敛（P3 进 backlog）→ 收尾（交给用户决定）。**不阻断**：判据不是可证明的违规。
- **更早压缩**：preset 里 `compaction-basic.thresholdRatio: 0.5`（host 默认 0.8）—— 1M 窗口下
  从 ~800K 降到 ~500K 折叠，直接压住每步 prompt（lead + 12 个角色子预设全部生效）。
- **轮次默认 3 → 2**（`maxReviewRounds` / `maxTestRounds`）：`DEFAULT_ROUND_LIMITS` 与设置默认同步；
  到顶的动作仍是**先升级用户**（规则不变），只是自动重试少一轮。想更严在设置里调回 3。
- 文档：SKILL 新增规则 39（成本预算）、`references/EFFICIENCY.md` §12、README FAQ「怎么让一次 run 更省」。

### 抑制噪声（本轮刻意不做的）

- **不**用 `block` 拦工具调用：调用次数不是可证明的违规，硬拦会把"做到一半"变成失败。
- **不**改输出/提示词长度：那 0.34% 不是杠杆。
- **不**自动降档/减角色：档位是用户的选择（快速档已能省，但不替用户决定）。

### 兼容性

- 无配置/工件/preset 结构变更；`engines.dsh` 不变（`>=0.2.2-rc.1`）。
- 测试面：90 个测试文件 / 176 条变异目录（新增 M176：子代理调用被计入 lead 预算 ⇒ 必须变红）。

## 1.6.1

**主题：修 GitHub issue #2 —— 空闲时输入框上方的状态条不再占位**。
**本版是补丁：只改渲染与一条 CSS，不动 preset / 协议 / 工件格式。**

### 修复

- **`SubagentBar` 在空闲态常驻一行灰字「无子代理在运行」**（GitHub issue #2，报告人 `WiseXin`）：该 dock 条目注册在
  `conversation.input.dock`，对本插件的**每个会话**都生效 —— 即使从没用过专家团，输入框上方也常驻一行，占掉间距、影响视觉。
  现在空闲态**渲染为 `null`**（不占位）；busy 仍有横幅，「未知」（会话快照还没到）本来就不渲染。同时删除只为那一行存在的
  `.exp-subbusy-idle` CSS。
- 模型层语义**不变**：`subagentBarModel` 仍区分 `idle`（确定没人跑）与 `null`（未知）—— 渲染层只是选择"不占位"，
  绝不把"未知"渲染成"无子代理在运行"。
- 新增变异体 `M175-subagent-bar-idle-occupies-composer`（把 `return null` 换回旧灰字 ⇒ `subagent-bar.test.mjs` 必须变红）。

### 兼容性

- 无配置/工件/preset 变更；`engines.dsh` 不变（`>=0.2.2-rc.1`）。测试面：90 个测试文件 / 175 条变异目录。

## 1.6.0

**主题：适配 DeepSeek Harness 0.2.x —— 把「专家团模式」preset 从目录副本迁移到 bundle 补丁，并按 0.2.2 的新契约重建 12 个角色的配置层边界**。
**本版是破坏性升级：`engines.dsh` 抬到 `>=0.2.2-rc.1`，Node 抬到 `>=24.9`；旧宿主（0.1.x / 0.2.0）安装会被兼容性策略拒绝。**

### 为什么必须改（dsh 0.2.x 的三处硬变更）

- **preset 目录不再被发现**：0.2.0 起 `@deepseek-ai/dsh-agent-preset-registry` **不扫描目录**，`$DSH_HOME/.agent-presets/<id>/` 不再生效 —— 旧实现"加载时把 preset 铺到那里"在 0.2.x 上等于**铺了一份没人读的文件**。
- **`persona` / `toolFilter` 已从 `dsh-tool-subagent` 移除**：0.2.2 的 `apply()` 见到这两个键**直接抛错**（"configure persona and tool plugins in an Agent Preset and select it with agentPreset"）⇒ 旧 preset 在 0.2.2 上**整份挂不上**，12 个角色工具全部消失，且没有任何提示。
- **默认 preset 组成漂移**：官方 `standard` 在 0.2.x 换了若干行（`dsh-workflow-worker-thread` 已移除、`dsh-tool-subagent-control/list-agents` 子路径已并入主包、`tool-fs`/`tool-todo`/`tool-web` 新增配置项、新增 `time-context`/`command-goal`/`tool-schedule`/`present`）。

### 变更

- **preset 交付方式**：新增 `presets/expert-team.patch.yml`（在 `package.json` 的 `dsh.bundle.patch` 里声明），里面是 **13 份 `@deepseek-ai/dsh-agent-preset` 声明**：lead 的 `expert-team` + 12 份角色子预设 `expert-team-<角色>`。删除旧的 `presets/expert-team/`（目录式 preset 与 `preset.yml`）。
- **角色边界迁到角色子预设**：12 个角色工具改为 `agentPreset: expert-team-<角色>`，persona 与可用工具集写进对应子预设；`toolFilter` 删除。只读角色（pm/architect/researcher/ui/reviewer/sec/docs）的子预设不再挂 `bash`，实现/测试角色保留 shell + jobs。
- **跟进 0.2.2 的委派语义**：删除 `backgroundMode`（已无后台模式，调用立即返回 child id）、`modelSelectionSettings` → `modelSelection` + `modelDiscovery`；`workflow-worker-thread` → `workflow-ptc`；新增 `time-context` / `command-goal` / `tool-schedule` / `present` 与 `tool-fs.applyPatch: false` / `tool-todo.allowParallelInProgress` / `tool-web.fetch` 等 0.2.x 标准配置。
- **模型计划文案跟随官方 changelog**：`deepseek-flash` 自 2026-10-17 起服务 V4.1-Flash-1017（同一 id）；注释与 skill 同步，tier 结构不变。
- **preset 健康检查**：插件加载时只读探测 `agentPresets.resolve('expert-team')`，把 `registered / broken / missing / unknown` 四态写进 `/team status` 与设置页；挂载失败会打一行带宿主原文的 warn。**不再往 `$DSH_HOME/.agent-presets` 写任何东西**（`/team uninstall` 仍可回收历史副本）。
- **校验器升级**：`gate:preset` 现在会递归校验 preset 子插件列表、拦截 0.2.2 的 `persona`/`toolFilter` 挂载期错误、检查 `agentPreset` 引用是否都有声明；宿主版本低于 `engines.dsh` 时以 exit 2 明说"验不了"，不再把旧宿主的失败报成"预设写错了"。

### 兼容性

- `engines.dsh: >=0.2.2-rc.1`；`engines.node: >=24.9.0`；`dsh.compatibility.dsh` 与 `dshReleases` 同步。
- 旧的 `$DSH_HOME/.agent-presets/expert-team/` 副本不再被读取，也不会自动删除；`/team uninstall` 可回收它（只回收带我们版本戳、或身份可判定为本插件产物的目录）。
- 测试面：90 个测试文件；`bootstrap.test.mjs` 的 preset 段重写为「不写盘 + 健康检查四态」，`preset-lint.test.mjs` 增加 0.2.2 结构断言（13 份声明 / 12 个 agentPreset 引用 / 无 `toolFilter`）。

## 1.5.3

**主题：精简插件介绍文案 —— 统一为「数字员工」口径，并补上「九阶段门控流水线」的可读表述**。
**本版是纯文案版 —— 没有新能力、没有新设置项、没有新开关、没有工件格式变化、未改 `presets/**`**。

### 变更

- 介绍文案统一收口为三条卖点：**角色化多智能体专家团 = 你的数字员工**、一句目标自动组建多角色团队、按九阶段门控流水线协作交付。
- `package.json` 的 `description`、`skills/expert-team/SKILL.md` 的 frontmatter `description`、`README.md` / `README.en.md` 引言、`llms.txt` 简介同步精简，删除九阶段全名罗列、工件清单（SPEC/PLAN/TASKS…）等实现细节。
- 英文文案同步改为 `your digital workforce` 口径，保留 npm 英文检索关键词。
- `## Unreleased` 保持为 `（暂无）`；`## 1.5.2` 及更早版本节**逐字未动**。

### 兼容性

- 无破坏性变更：`skills/expert-team/SKILL.md` 的 `name` 与 `whenToUse` 字段未动，技能自动路由行为不变。
- 测试面：90 个测试文件全通过（无任何测试把介绍文案写死，仅 `bootstrap.test.mjs` 断言 `description.length > 40`）。

## 1.5.2

**主题：修 Issue #1 —— 会话项目目录与 DSH 启动目录不同时，`/team` 只建得出空目录、一个工件也写不进去**。
**本版是补丁 —— 没有新能力、没有新设置项、没有新开关、没有工件格式变化**：修的是**适配层丢掉了宿主一次调用的授权参数**，
恢复的是工件写入**本来应有的**落盘能力。**本版未改 `presets/**`**（persona 契约与 1.5.1 一致）。

### 修复

- **`/team` 建出 `team/<RUN_ID>/` 之后，每个工件写入都被 `FS_SANDBOX_DENIED` 拒掉**（`lib/artifact-writer.js`、
  `lib/command.js`；issue #1，报告人 `fyisgod`）。
  - **现象**：脚手架跑到**第一个**模板写入即失败，报
    `工件写入失败[FS_SANDBOX_DENIED] <绝对路径>：cannot write "<路径>": file access denied under workspace-write mode`；
    而建目录走的是裸 `node:fs/promises`（`lib/command.js:1624` 的 `mkdir`）—— **根本不经过沙箱** —— 所以目录留了下来，
    反复尝试就累积出多个空 `team/<RUN_ID>/`。这条「建目录不过沙箱、写文件过沙箱」的**不对称**，正是报告人那句
    「文件夹建好了，文件却一个也没写进去」的来源。
  - **触发条件（比报告人口径窄）**：会话项目目录**既不在** DSH 启动目录（`process.cwd()`）**之下、也不在**平台临时区
    （`/tmp`、`os.tmpdir()`）**之下**时才复现。可写根集合是 `{policy.workspaceRoot, '/tmp', os.tmpdir()}`
    三者 canonicalize 后的并集（`deepseek-harness/packages/sandbox/sandbox/src/roots.ts:52-54`）⇒ 报告写的
    「启动目录 ≠ 项目目录 ⇒ 必然失败」**过宽**：项目目录落在临时区下时写入是被允许的。这也解释了「为什么有的人复现不了」。
  - **根因（参数级，不是逻辑级）**：宿主 `@deepseek-ai/dsh-fs-sandbox` 的签名是
    `writeText(target, content, expected?, signal?, sandboxPolicy?)`，**第 5 参 `sandboxPolicy` 才是一次调用的授权凭据**
    （`deepseek-harness/packages/fs/fs-sandbox/src/index.ts:80-88`）。围栏判定只用它一个值：
    `const policy = sandboxPolicy ?? this.ctx.sandboxPolicy.resolve()`（同文件 `:123`），`workspace-write` 下目标
    canonicalize 后必须落在 `writableRoots(policy)` 内，否则抛结构化 `FS_SANDBOX_DENIED`（`:132-141`）。
    而本插件的适配层 `cordisFsPort` **只传了前 3 个参数**（原 `lib/artifact-writer.js:110-113` 的
    `ctxFs.writeText(t, content, intent)`）⇒ 宿主走 `resolve()` 的**无会话**分支 ⇒
    `workspaceRoot = config.workspaceRoot ?? process.cwd()`，而 `dsh-base` 的 `cordis.patch.yml` 把
    `workspaceRoot` 显式钉成 `process.cwd()`，也就是**启动 DSH 的那个目录**。于是写
    `<会话项目目录>/team/<RUN_ID>/...` 被判越界（错误标记 `[FS_SANDBOX_DENIED]` 是**插件**加的，见
    `lib/artifact-writer.js:420`；宿主原文不含方括号）。宿主官方写入链路 `dsh-tool-fs` 是**两个都传**的：
    `resolve(path, {cwd: policy.workspaceRoot})`（`deepseek-harness/packages/fs/tool-fs/src/write.ts:107`）
    **加** `writeText(..., exec.signal, sandboxPolicy)`（同文件 `:113`）—— 本适配层此前与它不一致，缺的正是后者。
  - **修法**：`cordisFsPort(ctxFs, resolvePolicy = null, onEvent = null)` 新增「**按本次写入的目标解析授权**」的可选解析器
    （`lib/artifact-writer.js:125`、`:147-157`）：解析到 policy 就（a）让相对路径按授权根解析
    （`resolve(p, {cwd: policy.workspaceRoot})`，与宿主官方同形状）、（b）把 policy **透传到第 5 参**
    `ctxFs.writeText(t, content, intent, undefined, policy || undefined)`（`:159`、`:162`）。第 4 参 `signal` 显式传
    `undefined`：工件写入这一层手里没有 `exec`，语义是「工件写入不可中断」—— **是有意的**，不是漏传。
    第三个参数 `onEvent`（`:154`）与 `createArtifactWriter({onEvent})` 用的是**同一个通道**（`writerEvents`），
    本层只用它上报授权解析失败 —— 为什么这条通道**适配层与解析器两处都得拿到**，见下文「随后揪出的三处缺陷」。
    解析器由 `adoptHostFs` 装配（`lib/command.js:288-309`）：机会式 `ctx.get('sandboxPolicy')`（**不进 `inject`**，
    与 `fs` 同理 —— 注入一个宿主没有的服务会让整条 `/team` 挂不上）。授权**不再取自环境状态**：
    `policyResolverForTargets(ctx, sp, writerEvents)`（`:273-285`）给出的解析器接收**本次要写的目标路径**，
    先由 `sessionOwningTarget(ctx, targetPath)`（`:217-230`）挑出**拥有这个目录的那个会话**，再以**会话对象**调
    `sp.resolve({ session })`（`:277`）。宿主 `resolve()` 读的是 `session.header.cwd` 与 `session.id`
    ⇒ **必须传 Session 对象，传 id 无效**（为什么必须按目标判定，见下文「第一版修复带出的新失败方向」）。
  - **顺带钉死一条「不要这么修」**：只给 `ctx.fs.resolve(path, {cwd})` 传 cwd **修不好本缺陷** —— 那个 cwd 只影响
    **相对路径解析**，`checkedTarget` 会忽略它、重新 canonicalize 后再按授权参数判归属
    （`fs-sandbox/src/index.ts:132-143`）。宿主官方两处都传，就是这个原因（对照见
    `docs/专家团-Issue1-跨目录写入根因与修复方案.md` 6.4）。
- **写入路径的 cwd 与「会话的真实项目目录」同源**（`lib/command.js`）。旧口径是
  `invocation.agent?.session?.header?.cwd ?? process.cwd()`（原 `:6229`）：**只读 `header.cwd`，缺失就静默回落到启动目录**。
  主因修好后，这层偏差会把「围栏拒绝」变形为「**写到了错误的目录**」—— 而沙箱判定与路径推导本该同源。现在把 4 级回落
  （`header.meta.cwd → header.cwd → session.meta.cwd → session.cwd`）抽成**唯一出处** `sessionCwdOf(session)`
  （`:3282-3287`），既有的权威取法 `cwdFromSession(ctx, sid)` 改为复用它（`:3308-3316`，不再各抄一份 ⇒ 不会下次只改
  一处就漂移），写入路径取 `sessionCwdOf(CURRENT_SESSION) ?? cwdFromSession(ctx, CURRENT_SESSION?.id) ?? process.cwd()`
  （`:6430`）。`process.cwd()` **保留**为最后兜底：拿不到 cwd 时 `/team` 仍然可用，不硬失败。
- **降级方向是刻意选的，写进了注释与测试**：会话对象拿不到、宿主没有 `sandboxPolicy` 服务、或授权解析失败时，本次写入
  **不带授权参数**（解析器内部 `catch` 后返回 `undefined`，`lib/command.js:278-283`；适配层
  `lib/artifact-writer.js:147-157` 还留着一层同样的 `catch` 作**纵深防御**），宿主于是回到「按部署根判定」——
  即**与修复前逐字相同的行为**。**不允许出现「以前能写、修完写不了」**：「拿不到会话」不能被放大成一次新的写入失败。
  **但降级本身不再静默**：`{type:'policy-resolve-error', target, error}` 会在同一个 `writerEvents` 通道上被上报，
  由 `pushActivityEvent` 的新分支（`lib/command.js:347-352`）喊出来，如实说明「本次按无授权处理 ⇒ 回落宿主部署根」
  以及写入目标 —— 授权解析失败会把围栏**静默地**从「会话项目目录」退回「部署根」，正是最难被发现的一类回归。
- **第一版修复带出一个新失败方向：授权取自「环境里最后见过的会话」，而好几个写入点写的根本不是那个会话的工作区**
  （`lib/command.js`；**独立评审发现**）。`CURRENT_SESSION` 只在 `executeTeamCommand` 里更新（`:6422`），它代表的是
  「**最后执行过 `/team` 的那个会话**」，而不是「**这次要写的目录归谁**」—— 两者不同时就出错：
  - **被代码结构证实的三处**（`lib/command.js`）：
    - `GET /state` 的写副作用写的是**用户正在看的那个 run** —— `join(sel.workspace, 'team', sel.runId, 'STATE.json')`
      （`:7256`、`:7262`），`sel.workspace` 来自**请求**、不属于当前会话；这一处还被
      `catch { /* best-effort：登记失败不影响读取 */ }`（`:7266`）吞掉 ⇒ **失败连一条日志都没有**
      （「看不见的失败」正是最难发现的一类回归）。
    - `/decide`·`/plan`·`/plan/approve`·`/plan/discard` 写 `body.workspace`（`:7594`、`:7724`、`:7889`、`:7917`）。
    - `dispatchLedger`（`tools/post-execute`）把 `TASKS.json` 回写到**执行者会话**的 cwd 下（`lib/command.js:6826-6837`
      的 `runFor` 取 `exec.agent.session` 的 cwd → `lib/dispatch-ledger.js` 的 `writeTasks`）。
  - **为什么算「新引入」而不是老缺陷**：修复前围栏根是 `process.cwd()`（DSH 启动目录）。一笔目标**在启动目录之下、
    却不在该会话 cwd 之下**的写入，按旧口径是**通过**的；把根换成「环境会话的 cwd」之后，同一笔写入会翻成
    `FS_SANDBOX_DENIED` —— 也就是说，围栏根从一个固定的宽根换成了一个**可能更窄**的根，而上面这些写入点从来
    没打算受「当前会话」管辖。
  - **修法：授权改由「被写目录的归属会话」给出**，与环境状态彻底脱钩。`resolvePolicy(targetPath)` 现在**收到本次要写的
    目标路径**（`lib/artifact-writer.js:150`），由 `sessionOwningTarget(ctx, target)`（`lib/command.js:217-230`）在候选
    会话里做**最长前缀匹配**：目标落在谁的 cwd 之下就由谁授权（最长的那个 cwd = 最具体的那个工作区）。候选会话
    （`candidateSessions`，`:233-255`）有三支：① `ctx.get('sessions').list()` 的**活会话**（纯内存、零持久化 IO）、
    ② `CURRENT_SESSION`（本次调用留下的会话对象；它可能已不在活存储里，所以必须单独作为候选）、③ 前两支都没命中、
    又只拿得到 id 时，退回旧口径的 `sessions.get(id)` 反查一次（`:248-253`）。⇒ `/state` 的写入由「正在看的那个 run
    的会话」授权、`dispatchLedger` 由「执行者会话」授权、`body.workspace` 由「该工作区的会话」授权 —— 各自归位。
  - **没有候选会话拥有这个目标时不授权** ⇒ 宿主回落部署根 = **修复前逐字相同的行为**（安全方向、不新增失败）。
    但**这**不是「把围栏放宽」：授权根仍然是**某个会话的 cwd**，目标不在它之下照样被宿主拒
    （`cordis-fs-port.test.mjs` ⑧d 的假阳性守卫就是这一条）。
- **随后揪出的三处缺陷：上面的「按目标授权」本身又被一次对抗式评审推翻了三处，逐条已修**
  （`lib/command.js`、`lib/artifact-writer.js`）。按本仓惯例如实记下 —— 三条里有两条属于「声称修好了、其实没生效」：
  - **`pathIsUnder` 会放过 `..` 穿越**（`lib/command.js:168-179`）：`pathIsUnder('/proj', '/proj/../etc/passwd')`
    曾经返回 `true` —— 因为比较里带了一对**未归一化的原始串**，而 `'/proj/../etc/passwd'.startsWith('/proj/')`
    先命中就直接放行；可这个目标的 `path.resolve` 是 `/etc/passwd`，**根本不在 `/proj` 之下**。这个 `true` 会让
    `sessionOwningTarget` 把目标判给一个**并不拥有它**的会话 ⇒ 围栏根被设成 `/proj` ⇒ 一笔越界写入被**真的放行**
    （不是「漏判退回无授权」的安全方向）。**修法**：只比较 `path.resolve` 归一化后的形态，那对原始串**整对删掉** ——
    不是挪到后面、更不是「两者取或」：取或就等于漏洞仍在。盘根（`''` / `/` / `C:`）归一化前后各判一次，理由见函数注释。
  - **`policy-resolve-error` 事件在实践中不可达**（`lib/command.js:273-285`、`lib/artifact-writer.js:147-157`）：
    `policyResolverForTargets` 自带 `catch { return undefined }`，异常在**解析器内部**就被吞掉了 ⇒ 适配层那层的
    同名 `catch` 永远看不见它，上一稿写的「降级不再静默」是**空头承诺**（独立评审判定为这批缺陷里最严重的一条）。
    **修法**：**由解析器自己负责上报**，走的还是 `createArtifactWriter({onEvent})` 那条同一个 `writerEvents` 通道
    （`adoptHostFs` 现在把 `writerEvents` 同时交给适配层**与**解析器，`:302-303`）；适配层那层 `catch` **保留为纵深防御**
    （万一调用方传进来的不是本函数；重复上报无副作用）。另有一处只有细读才会发现的细节：必须写成
    `return await sp.resolve(...)` —— `return <被拒绝的 promise>` **不会**被本层的 `try/catch` 接住，少了 `await`，
    **异步**形态的解析失败会穿透到适配层、而**同步**抛错（宿主 `resolve()` 就是同步方法）仍被吞掉 ⇒「谁来观测」
    会随调用形态而变；`await` 让两种形态落进同一个 `catch`、同一份上报。**降级方向不变**：仍返回 `undefined`、
    绝不 rethrow，本次写入照旧不被打断。
  - **cwd 取值口径与宿主不一致**（`lib/command.js:3301-3304`）：归属判定原用 `sessionCwdOf` 的 4 级回落，而宿主
    `sandboxPolicy.resolve()` **只读** `session.header.cwd`（`resolveWorkspaceRoot(session?.header.cwd ?? this.workspaceRoot)`）
    —— 靠回落级 cwd 命中而当选的会话（例如只有顶层 `session.cwd`），交给宿主时会**静默回落部署根** ⇒ 目标再被判越界、
    写入被拒，**现象与 Issue #1 逐字相同、且没有任何信号**（解析器返回的还是一份「看起来有授权」的凭据）。
    **修法**：归属判定只认**宿主会采纳的那一个来源**（`hostHonoredCwdOf`）；没有 `header.cwd` 的会话**不当选** ——
    返回「没有凭据」，而不是一份宿主会忽略的凭据。代价明说、刻意不回退：只有顶层 `session.cwd` 的会话不会被选中
    ⇒ 该会话的写入按部署根判定 = **修复前行为**（不阻断写入、也不新增失败方向）。`sessionCwdOf` 的 4 级回落
    **原样保留**给其它既有调用方（`/team` 的 cwd 推导等，`:6430`）。
- **`lib/host-state-file.js` 只改注释**（`:28-37`）：该文件头原有的结论「`ctx.fs` 出不了工作区」**只覆盖了 `$DSH_HOME`
  这类绝对越界**，没有覆盖**另一个项目目录**这种**相对**越界（同一个 `<项目目录>/team/<RUN_ID>/...` 在「项目目录 =
  启动目录」时合法、在两者不同时被拒）—— 这正是本次的盲点。补上覆盖面之后**结论不变**：宿主状态文件仍走本模块的
  「同目录临时文件 + fsync + rename」，不走 `ctx.fs`。

### 守门

- **测试盲点本身就是根因的一半**：`cordis-fs-port.test.mjs` 的宿主 mock 早先只声明 3 个参数
  （`async writeText(target, content, intent)`），而**一个不接第 5 参的 mock 在结构上不可能发现「第 5 参没传」** ——
  于是「宿主路径已实跑验证」是**假阳性**：它验证的只有版本栅栏（`createIfAbsent` / `replaceIfVersion`）与陈旧重试，
  **从未验证沙箱授权**。这与本仓已登记过的教训同类（断言「函数存在 / 字段有值」，而不是「参数真的被传了」）。
  本次把 mock 升到与宿主同 arity（断言 `writeText.length >= 5`），并把收到的 `sandboxPolicy` 与 `resolve` 的 `opts`
  **记进 `stats`**（`cordis-fs-port.test.mjs:59-75`、`:99-103`、`:268-269`）—— `undefined` **也要记**，因为「没传」本身
  就是要被断言的事实，不能被「没记录」掩盖。
- **新增 ⑧ 组回归**（`cordis-fs-port.test.mjs:260-370`）：⑧a 有授权 ⇒ 第 5 参收到**同一个**凭据对象、且 `resolve`
  收到 `{cwd: policy.workspaceRoot}`；⑧b 无授权（`resolvePolicy = null` 与「解析器返回 undefined」两种形态）⇒
  第 5 参 `undefined`、`resolve` 不带 cwd、**写入照旧成功**；⑧c 解析器抛错 ⇒ **降级**，写入仍然成功；⑧d
  **端到端围栏仿真**：同一个 mock、同一条路径，「无授权 ⇒ `FS_SANDBOX_DENIED`、宿主侧 0 个文件」与「有授权 ⇒ 落盘成功」
  成对断言 —— 这条测试按旧实现就该红，正是本次事故的回归锚点；并带一条**假阳性守卫**：授权根**之外**仍然被拒
  （证明修的是「授权错位」，**不是**「把围栏放宽」）；⑧e `must()` 如实上抛宿主的 code 与文案、只尝试一次、不留半成品，
  `write()` 则返回 `ok:false + code`（不静默成功）。
- **新增变异 `M173-cordis-fs-port-drops-sandbox-policy`**（`regression.fixtures/mutations.json`）：把那次第 5 参转发退回
  3 参形态 ⇒ 授权凭据再次缺席、Issue #1 的机制逐字复现 ⇒ ⑧ 组必红。变异目录 **172 → 174** 条，
  `mutation-catalog.test.mjs` 的 `EXPECTED_CATALOG_SIZE` 与 `README.md` / `README.en.md` / `llms.txt` /
  `docs/images/hero.svg` 里的同一数字已同步。
- **上面那三处修正的守卫已从「待补项」变成有直接锚点的测试**（如实记录，不粉饰）：最初那批 90 个测试文件对
  「按目标授权」那条链 —— `pathIsUnder` / `sessionOwningTarget` / `candidateSessions` /
  `policyResolverForTargets` / `hostHonoredCwdOf` / `policy-resolve-error` —— 是**0 命中**；现在它们各自有了
  **直接**断言（把 `candidateSessions` 与 `hostHonoredCwdOf` 加进 `_live` 导出（`lib/command.js:6580`）之后才有可能）：
  - **⑧ 组仍守第 5 参转发**：变异 `M173` 的 `find` 串仍逐字锚在**未被改动**的那一行转发上
    （`lib/artifact-writer.js:162`）⇒ 它照旧必红；⑧a–⑧e 一字未改、仍然全绿。
  - **新增 ⑧f 与 ⑨–⑫**（`cordis-fs-port.test.mjs`：⑧f `:372-421`、⑨ `:422-459`、⑩ `:461-620`、⑪ `:621-672`、
    ⑫ `:674-721`）：⑧f 直调 `policyResolverForTargets`，断言 `policy-resolve-error` 在**同步抛**与**被拒的 promise**
    两种形态下都**恰好上报一次**（顺带守住那句 `return await`）；⑨ 直调 `pathIsUnder` —— `..` 穿越在**未归一化的
    原始串**与归一化两种形态下都必须为 false，以及前缀陷阱（`/proj` **不**含 `/project/x`）、文件系统根 / 空根 /
    Windows 盘根、非字符串输入一律不归属且不抛；⑩ 直调 `sessionOwningTarget` / `candidateSessions` —— 最长前缀与
    「顺序无关」、**只认宿主会采纳的 `header.cwd`**（只有回落级 cwd 的会话**即便前缀更长也不当选**）、候选去重
    （键优先 `header.id`、回退顶层 `id`，**无 id 不合并**）、非对象过滤、退化 ctx 一律不抛并返回空数组；⑪ 直调
    `policyResolverForTargets` —— 确认 `sp.resolve` 收到的是**会话对象本身**（不是 id），且解析出的 `workspaceRoot`
    == 归属会话的 `header.cwd`；⑫ 直调 `hostHonoredCwdOf` —— 取值来源严格性（只认非空的字符串 `header.cwd`，
    其余一律 `undefined`）。这些新断言连同既有的 ⑧ 组，共 **122 条 `check(...)` 调用点**（`cordis-fs-port.test.mjs`
     里 `grep -c "check("` 共 122 行 —— 该模式**只**匹配调用点（`:50` 的辅助函数**定义** `const check = (ok, name, detail) => {` 里没有 `check(` 子串）；其中 **95 条**是本版新增 ——
     `git diff` 新增 95 行、删除 0 行 ⇒ 改动前（`HEAD`）是 **27** 个调用点）。
  - **新增变异 `M174-path-is-under-raw-string-compare`**（`regression.fixtures/mutations.json`）：把归一化退回
    **未归一化的原始串**比较 ⇒ `..` 洞复发 ⇒ ⑨ 抓住。变异目录 **172 → 174** 条（`mutation-catalog.test.mjs` 的
    `EXPECTED_CATALOG_SIZE` 与 `README.md` / `README.en.md` / `llms.txt` / `docs/images/hero.svg` 里的同一数字已同步）。
  - **这些守卫经对抗式验证确实能失败**（不是「写了就算守住」）：**4 条定向变异各自产出 1 / 8 / 5 / 3 条红色断言**。
    这 4 条是**即席验证** —— 在 `/tmp` 副本上手工注入、手工计数，**没有登记进 `regression.fixtures/mutations.json`
    的变异目录**（本版登记在那里的只有 `M173` 与 `M174` 两条）⇒ 与目录内那两条一样，**CI 都不会自动复跑它们**
    （CI 只校验目录的形状与条数，变异体本身需手动注入，见上文）。
- **仍未覆盖的缺口如实登记，不假装覆盖**（三条，与上一条「已有直接锚点」并列，别混读）：
  - **`candidateSessions` 里 `sessions.get(id)` 兜底支在测试中不可达**：`CURRENT_SESSION` / `WRITER_IDENTITY` 是
    模块级变量、既无 setter 也没有经 `_live` 导出 ⇒ 该支的触发条件不存在。测试文件**明确断言这份不可达性本身**
    （spy：`sessions.get` 调用次数 = 0），而不是伪造那份模块级状态去「覆盖」它。
  - **⑧d 的围栏仿真是词法层面的 mock，不是真的跑一次 `@deepseek-ai/dsh-fs-sandbox`** ⇒ 单元测试全绿**不等于**
    真机全绿。
  - 这次修复**仍从未在真实 `dsh web` 会话里端到端跑过**（其余处已如实标注）。

### 升级步骤

- 插件在 `apply()` 里接管 `ctx.fs` ⇒ 升级到 1.5.2 后**重启 `dsh web`** 即生效。
- **不需要任何数据迁移、不需要改任何设置**：本版无新设置项、无开关、无工件格式变化。
- 恢复验证：在「启动目录 ≠ 会话项目目录」的布局下执行一次 `/team <目标>`，`team/<RUN_ID>/` 下应出现 13 个模板文件
  （`ARTIFACT_TEMPLATES`：`TASK.md` / `ROSTER.json` / `STATE.json` / `任务看板.md` / `SPEC.md` / `PLAN.md` /
  `RESEARCH.md` / `TASKS.json` / `REVIEW.md` / `TEST.md` / `SUMMARY.md` / `RETRO.md` / `AUTHORITY.md`）。
- 此前失败留下的空 `team/<RUN_ID>/` **不会被自动清理**（本版未改动失败回滚路径）：用 `/team clear <run>` 清指定 run，
  或 `/team clear` 清本工作区全部 run。空目录不含状态，删除不丢数据。

## 1.5.1

**主题：三处真机缺陷修复（含一处「同一个值、两个路由两种说法」）+ 一处文档更正**。
**本版是补丁 —— 没有新能力、没有行为变更、没有开关变化**：下面第一条修的是"读错了存储"，恢复的是
**本来应有的**行为；其余是渲染与文案。**本版未改 `presets/**`**（persona 契约与 1.5.0 一致）。

### 修复

- **选 Midas 后重启 `dsh web`，设置页下拉又跳回 `Hindsight`**（`lib/command.js`）。值**从来没有丢过**，是读错了地方：
  `/settings` 的 GET 分支是**唯一**绕开 `currentSettings()` 的设置读取口 —— 它读 `SETTINGS_CACHE || loadSettingsSync()`，
  即**只读文件存储** `~/.dsh/expert-team/settings.json`。而 `memory.backend` 是 `enum`、宿主表达得了，按设计
  `persistSettingsPatch` **从不**把它写进文件存储，它只落在**宿主命名空间** `~/.dsh/settings.yaml` ⇒ 文件里压根没有
  `memory` 这个键 ⇒ `normalizeSettings` 填上 spec 默认 `hindsight`。于是同一个进程、同一个键出现两个**互斥**的答案：
  `/settings` 答 `hindsight`，而 `/memory-backend` 答真值 `midas`（后者用的是 `currentSettings()`）—— 用户看到的正是
  「同一个值，两个路由两种说法」。**修法**：settings 一律走 `currentSettings()`，与 `/memory-backend`、`compilePolicy`
  等**所有**消费者同一口径（宿主不可用时它内部同样退回文件值，行为与 1.1.x 一致）；`repaired` 仍取自缓存 ——
  那是**加载时**的文件解析修复记录，而 `currentSettings()` 返回的是裸设置对象，响应形状保持不变。
- **设置页说明把 markdown 标记原样显示给用户**（`client.js`）。截图里是 `三种选择**互斥**（…`。
  **两条独立渲染路径**都只做了 `esc(...)`（仅转义 HTML、**没有**剥标记），而面板没有 markdown 渲染器：
  - **组说明**（`esc(g.hint)`）—— 当前 5 条组 hint 都是干净散文，属**潜伏**缺陷，本次一并收口；
  - **行说明** —— 用户实际看到的那条。
  两处都改成 `esc(plainText(...))`（先剥标记、再转义 HTML，与其它 10 处服务端文案同一套顺序），
  不靠"作者记得别写 markdown"这条纪律兜底。
- **`memory.backend` 的说明 804 字 → 158 字**（`lib/settings.js`）。旧 hint 804 字、9 对 `**`、16 个反引号，是全 spec
  **唯一**带标记的一条，也是次长一条（221 字）的 3.6 倍。改写成 **158 字纯散文**（实测：0 对 `**`、0 个反引号），
  只留三个帮用户做决定的事实：三选一互斥 / **选 Midas 会停掉 Hindsight，前提是二进制真的找得到**（没接通就不关，
  否则两个后端一起失去）/ **改这一项要重启 `dsh web` 才生效**。操作细节（`- insert:` 行、`disabled: true`、
  `MIDAS_MCP_DB` 没有默认值、装法步骤）全部移出 —— 那些已由状态块与 `midasSetup` 引导在**恰当时机**渲染，
  写进 hint 只会多一份会漂的拷贝。

### 文档

- **中英 README 加入 dsh-plugin.org 收录徽章，并修正一处过时表述**（`README.md` / `README.en.md`）。
  插件已于 2026-09-15 被 dsh-plugin.org 收录（[收录页](https://dsh-plugin.org/zh/plugins/yangdcm/dsh-expert-team)），
  原文「收录**已提交**、待上游合并、未合并前请用方式一」已不成立 ⇒ 改为如实陈述并链回收录页，
  「方式二：插件市场」的步骤不再带"若已被收录"的前提。

### 升级步骤

- 前两条是**宿主路由与面板渲染**的修复，hint 文案同样在重启后刷新 ⇒ **重启 `dsh web`** 后全部生效。
- 本版**无行为变更、无新能力、无开关变化**，不需要改任何设置。

## 1.5.0

**主题：把只写在"按需加载"处的规则，搬到"常驻"的通道上 —— lead 拿到只读 shell，交互改走可点击选项**。
两处根因都是同一族病（本仓反复登记过的「承诺 ≠ 能力，且不告诉你」）：

- lead 此前**一个 shell 都没有** ⇒ 它把 `grep` / `md5` / `stat` 这类**诊断/校验**命令写成一段文字
  **交给用户**，让用户自己去终端里跑。本包的用户大多不会跑 shell ⇒ "agent 自己能做的事"变成了
  "用户的工作"，也违背本包的基本契约（agent 自己执行、把结果回给用户）。
- 12 个角色 persona 都写了"必须用简体中文"，而 **lead 自己的 persona 是纯英文默认值** ⇒ 用户只跟 lead
  说话，于是他看到的是英文。`SKILL.md` 里那句救不了：**技能是按需加载的**，没被 `skill` 工具读到就等于
  不存在。契约的权威只能是**常驻通道**（preset 的 persona 行）。

**本版有两处对所有人生效、无开关的行为变更**（见下），这也是它为什么是 1.4.x → **1.5.0** 的小版本号。

### 行为变更（两处，均无开关）

- **① lead 现在能执行白名单内的只读 shell**（`lib/lead-toolface.js` + `lib/command.js` 接线）。
  此前 lead 的 shell 被一并 deny；现在改为**保留 shell + 只读白名单门禁**：
  - **allow-list 而不是 deny-list**。表内命令（逐条核过）：`pwd` · `echo` · `ls` · `cat` · `head` ·
    `tail`（禁 `-f`/`-F`/`--follow`，只读诊断不该阻塞会话）· `wc` · `stat` · `md5`/`md5sum` · `grep` ·
    `sed`（仅只读形态，`w`/`W`/`e` 被拒）· `git`（**只许 `diff`/`status`/`log`**，并挡掉 `-c` / `-C` /
    `--output` / `--ext-diff` / `--textconv` / `--exec-path` / `--config-env` / `--upload-pack`）·
    `node`（**只许 `--version`/`-v`**）。**`find` 故意不在表里**（`-exec`/`-delete` 是写与执行入口）。
    **没见过的命令一律拒绝**（fail-closed）。
  - **含 shell 元字符整条拒绝、不做净化**：`;` `|` `&` `>` `<` 反引号 `$` 换行/NUL 命中即整条拒绝 ——
    "只看第一个词"不可靠（`grep x f; rm -rf y` 的首词完全合法）。`\` `*` `?` `[` `'` `"` `~` 有意**不拒**
    （转义/只读通配/引号/家目录展开，拒它们只会误伤正当诊断）。
  - **门禁没挂上就不放行**（`shellGuardAvailable`，fail-closed）：宁可 lead 没有 shell，也不能给它一个
    **无约束**的 shell。挂载点是插件级 `tools/pre-execute`（与 R1 归属门禁同一挂法），且只对 lead 生效
    （对象身份判据）—— **角色子代理（qa 跑测试、backend 跑构建）保留完整 shell**。
  - **拒绝理由可读、可行动**：写明"为什么拒绝 + 还能做什么 + 该怎么做"，并**明说不要把命令交给用户去
    终端里跑**（那正是本次要修的产品问题）。
  - 顺带把一直没被调用的 `artifactReadDecision` 接进读路径：`read`/`read_image` 仍按**路径**收窄到工件子树，
    与诊断按**命令种类**收窄是两条口径 —— 这是有意的取舍，已写进代码注释。
- **② 凡需用户做选择，一律走可点击选项**（lead persona 新增【交互】契约）：澄清提问、方案确认、二选一/多选、
  档位选择、授权申请**必须用 `ask_user_question`** 把候选项做成可点击选项（每项带 `label` + `description`，
  推荐项排第一并标注「推荐」），**不得**写成"回复 A 或 B"这类纯文本。对**所有人、所有会话**生效，无开关。

### 修复

- **lead 不再用英文回答**（用户报障）：lead 的 **persona**（唯一常驻提示通道）新增【语言】契约，与 12 条
  角色 persona 同一条；`SKILL.md` 里那句自此是**从属表述**。
- **12 条角色 persona** 的【语言】条款各追加一句（共 12 处）：**结构化返回值**（`report` / `summary` /
  `verdict` 等字段的自然语言内容）与**子代理列表里显示的最终消息**同样使用简体中文；枚举值（`pass` /
  `needs_revision` / `reject`）、字段名、`path` 等机器可读标识保持原样、不翻译。
- **设置页的 hint 不再把标记原样显示**（`client.js`）：hint 与原生 `title` 都先过 `plainText()` 再 `esc()`
  （与其它 10 处调用点同一套顺序）。面板没有 markdown 渲染器 ⇒ 服务端 hint 一旦带标记就原样显示给用户；
  现存 19 条 hint 里 18 条本就是纯文本，故这是**防御性收口**，不靠"作者记得别写 markdown"这条纪律兜底。

### 守门

- `preset-lint.test.mjs` 新增 **§⓪ persona 语言/交互契约**断言，且**排在宿主探针之前**（该节只读文本、
  不需要宿主 schema ⇒ CI 也会真跑；若放在探针之后就会"本机绿、CI 恒不跑"）。
- `lead-toolface.test.mjs` 新增白名单 / 门禁 / 拒绝理由断言；`settings-page.test.mjs` 新增 hint 转义断言。
- 变异目录**仍 172 条**（`M132` 的 `find`/`replace` 随 `planLeadToolFace` 重写迁到新写法，**语义一字不变**）。

### 升级步骤

- lead 的 persona 与只读白名单在**插件加载时**生效，**无需**额外动作；但**正在运行的旧会话不会热更新** ——
  **新开一个会话**（或重启 `dsh web`）后才吃到新的【交互】契约与只读 shell 能力。
- 角色子代理的完整 shell 不受影响；本版**没有**"关掉 lead 只读 shell"的开关。

## 1.4.0

**主题：记忆后端三选一收成真正的互斥 —— 对已经在用 `midas` 的人是一次行为变更**。本版把
`memory.backend` 的三档（`hindsight` / `midas` / `off`）从"只做加法"改成"两行都归设置值管"：
**这是本版唯一的行为变更，也是它为什么是 1.3.x → 1.4.0 的小版本号而非补丁号。**

- **已经在用 `midas` 的人**：下一次在设置页保存后端选择（或再点一次那项配置）、**并重启 `dsh web`**
  之后，Hindsight 会被**真的关掉**（`- id: hindsight` 那一行写成 `disabled: true`）。后果是实打实的：
  **不再有 Hindsight 的上下文注入，也不再走它那套带 token 成本的整会话摘要**。这是**预期**的结果
  —— 三选一的语义就是"要么 Hindsight、要么 Midas、要么都不用"，此前选 `midas` 时两个后端同时在跑。
  不想失去 Hindsight 的人，把选择改回 `Hindsight` 即可（那一行会被恢复）。变更会在**当次**回执里
  说明，**不静默**改你的 profile。
- **已经在用 `off` 的人**：除了 `hindsight: disabled: true`，那个 `- insert:` 包裹的 `mcp-midas` 行
  现在会被**一并移除**（此前它被留在原处 ⇒ MCP 服务照旧随 `dsh web` 启动、工具照旧注册在模型工具面上，
  而界面说"不会有任何记忆调用"）。**其余行、注释、空行逐字保留**。
- **用默认 `hindsight` 的人不受影响**：什么都不改的人，补丁里那一行不会被禁用，MCP 行该在的在、
  该移除的移除 —— 与升级前一致。
- **升级步骤**：更新之后**重启 `dsh web`**（profile 补丁只在加载 profile 时读），然后**重新保存一次
  后端设置**，让补丁被改写成与设置值一致。在此之前界面上的"实际状态"与你的选择可能不一致，
  `readMemoryBackendState()` 会把这种不一致如实报出来，而不是假装已经生效。
- **安全前提不变**：选 `midas` 时"关掉 Hindsight"只在**真的接上了**（找得到 Midas 二进制、那一行马上
  要被写进补丁）才发生；二进制没找到时**一个都不关**（否则用户会同时失去两个后端）。

**主题：记忆后端可以选了 —— Hindsight / Midas / 不使用**。设置页新增一组「记忆」，里面只有一个
设置项 `memory.backend`（三选一），默认 `hindsight` = **本版之前的行为**，所以什么都不改的人不受影响。

三种选择的落地方式完全不同，本版把差别**如实摊在界面上**：

- **`不使用` 是真的关掉**：插件自己往 dsh profile 的补丁文件
  （`$DSH_HOME/profiles/<profile>/cordis.patch.yml`）写一行 `- id: hindsight` + `disabled: true`
  （"禁用某一行"的官方写法，事实来源：该文件自己的注释 + Hindsight 插件 `cordis.patch.yml` 里的
  `- id: hindsight` 与包名 `@vectorize-io/hindsight-coding-agents/dsh`）。切回 `hindsight` 时：
  那一行若与本插件写下的**规范形态逐字相同**就整行删掉，否则只把 `disabled: true` 改成 `false`
  （那一行可能夹着别的键、可能是别的工具写的 —— 整行删比改一个值冒险）。
- **`Midas` 真的接通了**（见下面「一期」那节）：选中时插件往 profile 补丁写 `- insert:` 包裹的
  `mcp-midas` 行，并把**就绪与否**如实报成五种状态之一；没就绪时**明说"未接通 + 记忆此刻仍走
  Hindsight、仍按 token 计费"**，并给出首装引导 —— **不静默 no-op**（否则用户会以为已经换到本地
  零 LLM 的后端，却在继续按 token 计费）。
- **`hindsight`（默认）**：什么都不写（profile 里没有 override ⇒ 默认就是启用）。

### Midas 一期：本地零 LLM 记忆真的接通（2026-09-19）

**这一节改掉了上一版那句"`Midas` 本轮只记住选择、不接线"** —— 从本期起它是真的接线，所以那句
"本轮未接通"只在**未就绪时**照说（说的是"此刻缺哪一步"，不是"这个功能没做"）。

- **写进去的是什么**：一行 `- insert:` 包裹的
  `{id: mcp-midas, name: '@deepseek-ai/dsh-mcp-client', config: {transport: 'stdio', serverName: 'midas',
  command: 'node', args: [<二进制**绝对**路径>], cwd: <Midas 安装目录>,
  env: {MIDAS_MCP_DB: '<DB 路径>', NODE_NO_WARNINGS: '1'}}}`。
  三条都不是随手写的：
  · **必须裹在 `- insert:` 里**（宿主 `dsh-app-boot` 的 `applyEntryPatches` 逐字为证：不带 id 的
    `- insert:` 把内层条目追加到顶层；而裸的 `- id:` 行是"覆盖一个不存在的条目" ⇒ 只打一行 warn 就跳过
    ⇒ **静默不生效**，这正是要防的"假接通"）；
  · **绝对路径 + 显式 `node`**（本机 `.../node/current/bin` 是两跳软链，切 Node 版本后全局 bin 会静默
    离开 PATH ⇒ 不靠裸名字、不靠 exec 位）；
  · **`MIDAS_MCP_DB` 必须显式给**（实测它**没有默认值**：不设 ⇒ 回落到 `InMemoryStore`，记忆悄悄蒸发、
    磁盘上不留痕迹）。路径按本仓惯例取 `$DSH_HOME/storages/midas/memory.sqlite3`，目录在切换时建好
    （SQLite 要在里面写 `-wal`/`-shm`）。`NODE_NO_WARNINGS=1` 消掉它每次 spawn 都打的
    `ExperimentalWarning: SQLite is an experimental feature`（MCP 客户端把子进程 stderr 直通宿主）。
- **分层发现二进制**（顺序即优先级，**结论永远是绝对路径**，且**逐条记下找过哪里**）：
  `MIDAS_MCP_BIN` → `npm prefix -g` + `/bin/midas-mcp`（⚠️ `npm bin -g` 在 npm 11 已被删除，只能由
  `prefix` 推）→ `$DSH_HOME/midas/node_modules/...`、`<工作区>/.midas-runtime/node_modules/...`、
  `/opt/homebrew/bin`、`/usr/local/bin` → `PATH` 逐目录扫 → 最后才是 `require.resolve`（Node 只从本插件
  目录向上找，**找不到全局安装**，所以它排最后只当兜底）。
- **五态就绪**（`midas-ready` / `midas-needs-mcp-client` / `midas-not-installed` / `midas-start-failed`
  / `unknown`）：判定要素 = 二进制在不在 + `@deepseek-ai/dsh-mcp-client` **有没有被 loader 装载**
  （查 loader 条目名，不查文件 —— 补丁行没有那个依赖时 dsh 只打一行 warn 就跳过）+ 补丁里那一行在不在；
  另有一档"用户点了才跑"的**启动探测**（真的 spawn 一次并做 MCP `initialize` 握手，失败时附**截断**的
  stderr 摘要）。`unknown` 那一档**不给结论**（探测不可用时"没装"与"装了没配"分不开）。
- **首装引导**（客户端那块 `MemoryBackendBlock`）：三步 + 每步一条**可复制**的命令
  （装本体 / 把 MCP 客户端装进**当前 profile** / 回来选 + 重启 `dsh web`），命令**由服务端下发**
  （客户端是手写 bundle、不能 `import lib/`，硬编一份就会与 profile 名分叉）。同时明说一句代价：
  **Midas 不做整会话摘要**（设计取舍）—— 需要"总结整段对话"仍应走 Hindsight。
- 推荐插件自检里也加了 `midas` 一行，但**只在用户真的选了 `midas` 时才会出现**（默认走 Hindsight 的人
  不该每次加载都被劝装一个用不上的东西）。`installed-not-ready` 那一档照旧**不给安装命令**。

### Midas 二期：三选一收成真正的互斥（2026-09-19）

**这是一次行为变更，先把话说在前面**：在这之前，选 `midas` 只是做加法 —— 它清掉 Hindsight 的
禁用位、再把 MCP 行写进去，**不动**别的。于是选它的人**两个后端同时在跑**：Hindsight 仍在注入
上下文、仍按 token 计费，而设置页只报了一个后端。用户对这一点的要求是明确的 —— 要么 Hindsight、
要么 Midas、要么都不用，**要真的三选一**。这一节就是把它做成真的。

**现在的语义（设置值是用户的声明，两行都归它管）**：

| 设置 | `- id: hindsight` 那一行 | `- insert:` 包裹的 `mcp-midas` 那一行 |
|---|---|---|
| `hindsight`（默认） | **启用**（我们写的规范行整行删掉，别人的行只把 `disabled` 改成 `false`） | **移除** |
| `midas`（二进制找得到 = 真的接上了） | **`disabled: true`** | 写入 / 替换（含绝对路径、显式 `node`、显式 `MIDAS_MCP_DB`） |
| `midas`（**二进制没找到**） | **保持启用**（一个都不关） | **不写**（写了就是"假接通"） |
| `off` | **`disabled: true`** | **移除** |

- **对已经选了 `midas` 的人**：下一次在设置页保存后端选择（或再点一次那项配置）时，插件会把
  `hindsight` 那一行写成 `disabled: true`；**重启 `dsh web` 之后**就**不再有 Hindsight 的上下文
  注入**，也不再产生它的 token 成本。变化会在**当次**回执里说明（不静默改你的 profile）；不想失去
  Hindsight 的人，把选择改回 `Hindsight` 即可（那一行会被恢复）。
- **`off` 现在连 `mcp-midas` 那一行一起删掉**（此前它只写 `hindsight: disabled: true`，
  **不碰**那个 `- insert:` 行 ⇒ Midas 的 MCP 服务照旧随 `dsh web` 启动、它的工具照旧注册在模型的
  工具面上，而界面却说"不会有任何记忆调用"——**那句话在那个格子里是假的**）。现在三档的出口自检
  都**同时**回读两件事（Hindsight 那一行的启用位 × MCP 行在不在），对不上就 `ok:false`、
  **一个字节都不落盘**。
- **安全不变式（这条最要紧）**：选 `midas` 时"关掉 Hindsight"是**有前提**的 —— 只有**真的接上了**
  （找得到 Midas 二进制，那一行马上要被写进补丁）才关。**二进制没找到时不关**：那时 MCP 行写不进去
  （写一条指向不存在命令的行就是"假接通"），若顺手把 Hindsight 也关掉，用户就**同时失去两个后端**
  —— 那是最坏的结果。所以未接通时**默认路径不变**：记忆仍走 Hindsight（设置页如实说"未接通 + 记忆
  此刻仍走 Hindsight、仍按 token 计费"，并给出首装引导）。这不是漏做，是**故意的**。
- **代价照旧明说**：Midas **不做整会话摘要**（设计取舍）。切到 Midas = 省掉 token 与把记忆留在本地，
  换来的是"跨项目知识页不再由 LLM 汇总整段会话"；需要那一项就选 Hindsight。
- **不是"没有行为变更"**：上面一期那节末尾"本版不改任何既有设置的默认值"说的是**默认值**（默认仍是
  `hindsight`，什么都不改的人确实不受影响），但**已经选了 `midas` / `off` 的人**下次保存会被改写补丁
  —— 所以整个 `Unreleased` **有**行为变更，那一句已在原处就地更正（没有删：它在一期落地时是真的）。

### 新增：`lib/memory-backend.js`（读的归读，写的归写）

补丁文件是**用户与别的插件都会写**的共享文件，所以这个模块守三条纪律（都有测试盯着）：
**最小保真编辑**（只动 hindsight 那一行，其余行/注释/空行逐字保留；看不懂的写法 —— 顶层不是数组、
流式 YAML、`disabled: yes` —— 一律**拒绝写**并说明原因）、**写入只走受控入口**
（`writeHostStateFileAtomic`，本模块里没有 `writeFile`/`appendFile`/`rename`，写绕过棘轮豁免面仍是两个文件）、
**幂等**（同一目标跑两次，第二次 `changed:false` 且文本逐字不变）。出口还有一道自检：把生成的新文本
只读地回读一遍，确认它**真的**编码了请求的状态；不一致就 `ok:false`、**一个字节都不落盘**。

`readMemoryBackendState()` 回答"**现在到底走哪个后端**"：设置值是多少、补丁文件到底有没有禁用
Hindsight、两者是否一致。于是这两件事在界面上是**两种不同的说法**（本仓纪律：两种零必须分得开）：
「你选了不使用」是用户的选择，「你选了 Hindsight 但补丁禁用了它 / 找不到配置文件 / 有未恢复的失败」
是故障 —— 处置动作正好相反，渲染成同一个灰掉的东西会让人做错事。

### 路由与客户端

- 新增 `GET/POST /plugins/dsh-expert-team/memory-backend`（走 `registerLocal` + `withRoute`）：
  GET 回实际状态，POST `{backend}` 先落地补丁、再把值经**同一份** `persistSettingsPatch()` 落进
  宿主命名空间/`settings.json`，最后回读一次真实状态。回执里**绝不含机密**（只有路径/计数/文案）。
- **这是本插件唯一需要重启 `dsh web` 的设置**：profile 补丁在**加载 profile 时**读。`/settings` 那条
  路由的 `needsRestart` 仍恒为 `false`（对它自己写下去的值仍然成立），但注释与 `note` 都点明了这条例外：
  通用路由**只存值**，要落地请走专用路由。客户端把 `memory.backend` 从通用保存路径**分流**到专用路由，
  并把回执里的 `needsRestart` 显示出来（"需重启 dsh web 才生效"）。
- 三选一控件放在**「记忆后端（Hindsight）· 诊断与配置」那一块里**（用户看诊断的地方），候选值与中文
  标签由服务端给（`lib/settings.js` 的 spec 是唯一真源，客户端不另写一份值域）；同时设置表单里那一行
  也由 schema 自动生成 —— 两个入口做的是同一件事（都走专用路由），没有哪条路是"看着能改其实没用"。

### 真机三处 UI 缺陷：三选一被拉宽 / 重启提示看不见 / 「实际状态」行渲染成破框（2026-09-17 截图）

**这是上面那个新功能的界面缺陷，不是新功能**。用户拿真机截图报了三件事，三件都只改客户端
（`client.js`）；值域、中文标签与文案真源（`lib/settings.js` / `memoryBackendParts()`）一个字没动。

- **① 下拉被拉到 ~626px，同一块里两条竖线各走各的**：控件吃的是共享规则的 `flex:1`，标签列却只有
  104px，而下方 `.exp-hs-kv` 的键列是 152px ⇒ 标签与控件的间距、以及控件右边那一大片空白，读起来
  像"控件被拉坏了"。现在标签列与键列对齐到 **152px**、这个下拉收到 **320px**（实测最长那条中文标签
  ~237px，够放）。两处**都挂在元素自身的专用类**上（`.exp-hs-label-mb` / `.exp-hs-select-narrow`），
  **刻意不用祖先选择器**：`HindsightBlock` 里那张配置表单（部署形态 / 服务地址 / 访问令牌）用的是
  同一个共享类 `.exp-hs-label`，靠 `.x .y` 那种写法，一旦有人把表单搬进三选一这块，三个标签会
  **静默**变宽而没有任何断言会红。共享的 `.exp-hs-label` / `.exp-hs-input,.exp-hs-select` 基础规则
  **逐字未动**（有断言钉住），所以配置表单那三行仍是 104px。另外给设置表单的 enum 控件一个
  340px 的**全局**上限（真机量过六个 enum 行的固有宽度 89 / 142 / 89 / 142 / 188 / 248 px，
  今天一个都没被裁），并让**超过 120 字**的说明整行换到下一行 —— 长说明以前会被控件列挤成
  又窄又高的文字柱，而**说明那列才是给人读的**。
- **② 重启要求印在最底下，用户看不到**（用户原话：「重启提示出现了 但是在最下面 用户可能看不到
  需要有明显提示」）：原来它只是块底那行绿色回执里的一段。现在提为选择器**正下方**的琥珀色显著告警框
  （复用本块既有的 `.exp-hs-warn` 视觉 + 加粗标题 + `role=status`）。三条纪律一个不少：
  **有条件渲染**（判据是"这一轮真的改了 profile 补丁"的分段回执，不是一块常驻告示）、
  **每次改动前先清空**（防假阳性：这一次没有重启要求时不会留着上一次的告警）、
  **分段回执写在成功分支里**（防假阴性：失败早退不会误报"需重启"）。顶部只报**事件**、底部只说
  「已保存 / 未接通」那半句 ⇒ 同一句话不印两遍。整句文案仍只有 `memoryBackendParts()` 一处
  （`memoryBackendMsg()` 改为由它拼出，对外输出与拆分前**逐字相同**，用 11 组输入比对过）。
- **③ 「实际状态」那一行渲染成一个「缺边的琥珀色破框」**（用户原话：「这个选择之后还是排版乱」——
  正是选了 `Midas` 那一档时）：文字外圈出现半截琥珀色边框 + 左侧一道重色条 + 渐变底色，文字在框里
  折行，而下一行「profile 补丁」却是正常的键/值行。根因是**一个类名担了两种用途**：`.exp-hs-warn`
  根本不是文字色类，而是一整个告警**框**（`margin` / `padding` / 1px 边 / 3px 左重条 / 圆角 /
  渐变背景），却被挂在值列里的内联 `<span>` 上冒充"琥珀色文字"。三档状态里**只有 `warn` 这一档**
  如此（`.exp-hs-ok` / `.exp-hs-bad` 本来就只有 `color` + `font-weight`），而 `midas-not-wired` /
  `off-not-applied` / `on-unconfigured` 这几个状态**恰好全是 `warn`** ⇒ 一选 Midas 就撞上。
  处置：把两种用途**拆成两个类** —— 新增纯文字级的
  `.exp-hs-warn-text{color:#8a6100;font-weight:700}`（色值取本文件既有的琥珀色墨水 `.exp-hs-tag`），
  状态文字改用它；`.exp-hs-warn` **一个字都没动**，它仍是重启提示与诊断块那两处**真**·告警框的样式
  （那两处挂在块级 `<div>` 上，本来就对）。同一条纪律钉进 `memory-backend.test.mjs` 的 ⑦d：带裸
  `exp-hs-warn` 的挂点**只允许出现在块级 `<div>` 上**、状态文字类里**不许有任何盒子声明**，且框规则
  与共享的值列规则**逐字未动**。
- 顺带：状态那一列不再吃共享值列的 `word-break:break-all`（它会把 `disabled:`、`Hindsight` 这类
  拉丁词从**词中间**劈开），改挂专用类
  `.exp-hs-v.exp-hs-v-status{word-break:normal;overflow-wrap:break-word}` 退回正常断词（CJK 本来就能
  在任意字间断，`overflow-wrap` 兜住万一出现的超长不可断 token）；**「profile 补丁」那行的长路径仍用
  共享规则，`break-all` 一个字节没动**。
- 顺带把那段「重启语义」整块长文改成 **4 条可扫条目**（原有的每条事实一个字没丢），并与顶部告警
  **分工**：告警说的是"这一次真改了补丁"（事件），列表说的是一直成立的规则 —— 读起来不重复。
- **深色主题：新增一条 `body[data-ds-dark-theme]` 覆写（记忆后端状态墨水），刻意「只增不改」**
  （2026-09-19，由一次独立审计暴露）：宿主的深色**不是** OS 媒体查询，而是
  `document.body.toggleAttribute('data-ds-dark-theme', dark)`，`dark` 来自**三选一偏好**
  `light | dark | system`（只有 `system` 那一档才去读 `matchMedia('(prefers-color-scheme: dark)')`，
  见宿主 `packages/client/ui-theme/src/boot-theme.ts`）。本插件此前**只**认
  `@media (prefers-color-scheme:dark)` ⇒「宿主里选 Dark、操作系统仍是浅色」的用户拿到宿主的深色底、
  却一条插件深色样式都没生效。上面 ③ 那处修复又恰好把 `.exp-hs-warn-text` 从浅色底衬的 callout 盒里
  **搬到了面板底上**，于是琥珀墨水 `#8a6100` 在宿主的深色底 `--dsw-alias-bg-base`（`rgb(21,21,23)`）上只剩
  **3.29:1**（低于 WCAG AA 正文 4.5:1；绿 `#1a7f5a` 3.67:1、红 `#b3291e` 2.82:1 同理）——
  缺陷由此暴露。处置：**新增** 8 条 `body[data-ds-dark-theme] .exp-hs-*{color:…}`，覆盖记忆后端那一块
  **全部**状态墨水 —— `.exp-hs-warn-text` / `.exp-hs-tag` 用本文件深色块**既有的**深色琥珀 `#f7ad31`
  （数值上等于宿主 `--dsw-static-amber-400` = `rgb(247,173,49)`，深色底上 **9.53:1**；`#4ed17e` 9.33:1、`#ff7b7b` 7.27:1），`.exp-hs-ok` / `.exp-hs-hist .exp-hs-tag-ok`
  / `.exp-hs-msg` 用 `#4ed17e`，`.exp-hs-bad` / `.exp-hs-msg.bad` / `.exp-hs-btn.danger` 用 `#ff7b7b`
  （后四个字面量就是 `.etv-*` 与 `.etc-*` 两处深色块**已经在用**的值 —— 不新造色，插件内部两处深色
  配色不打架）。**只覆写 `color`**：半透明底衬（rgba wash）与非文字边框在深色下不构成对比度缺陷。
  ⚠️ 不能用 `--dsw-alias-state-warn-secondary` / `state-success-*` 来「自动适配」—— 这两族令牌在明暗
  两套调色板里**取值相同**（本来就不随主题翻转），想要深色下**另一个**琥珀色只能写显式字面量；
  而 `.exp-hs-hist .exp-hs-tag` 用的 `--dsw-alias-label-secondary` 是**真的**随主题翻转的，故不覆写。
  **刻意不动**那 4 个历史 `@media (prefers-color-scheme:dark)` 块（`.exp-warming` / `.exp-scope` /
  `.etv-*` / `.etc-*`）：它们是「机制选错」的历史包袱，但完整迁移要连带重写 `dag-status.test.mjs` 的
  `stripDark()` 花括号配平口径与两条「浅/深取值必须不同」的 NEGATIVE —— 那是**另一轮**，本轮只做
  最小新增，历史块一个字未动。`memory-backend.test.mjs` 新增 **⑦e** 钉住四件事：覆盖面是一个 **8 条的
  集合**（逐条钉选择器 + 声明，只补 warn-text 一条的局部修复必红）、判据**与 OS 无关**（把历史媒体块
  花括号配平地剥掉后这 8 条仍在 ⇒ 有人把它们写进媒体查询里也红）、浅色基规则**逐字未动**
  （`#8a6100`）、历史媒体块**仍然是 4 个**（防「删掉旧块冒充修好」）。同时 ⑦d 那句
  「`exp-hs-warn-text` 恰好 2 处」的老口径按「**JSX 挂点**」与「**样式表规则条数**」**拆成两半** ——
  老口径会把**正当的**深色覆写判红；拆完**更紧**：删掉深色覆写照样红，而复制出一个新挂点立刻红。
- **⑦e 的守卫再收紧三个盲区**（2026-09-19，由一次独立核验用**可复现反例**证明；只改测试，`client.js`
  一个字没动。本包版本号未变，因为这是**守卫**改动、不是行为改动）：那 8 条覆写的判据是
  `css.includes('body[data-ds-dark-theme] <sel>{<decl>}')`，它守得住"规则在不在"，守不住下面三件事 ——
  而这三件事都能让深色修复**静默失效**却全绿：
  **① 不可达规则**：把任意一条覆写包进 `@media print{…}` 或 `@media (min-width:99999px){…}`，子串一字不少、
  `node --check` 绿、本文件 **exit 0**（含"覆盖 8/8"），可屏幕上那条规则**永远不生效** —— 原来的剥块检查
  只认 `prefers-color-scheme` 字面量，其它媒体条件不在射程内。现在改用**通用**花括号配平剥块器（凡
  `@media`/`@supports` 一律剥掉其内容）再跑同一批检查，要求 8 条**全在顶层级联**，并加反空转（剥完必须
  真的变短），否则"剥块器成了 no-op"也能空转通过（`@media print` / `@media (min-width:99999px)` /
  `@supports` 三种裹法实测均判红）。
  **② 深色值 = 浅色值也能过**：原口径只有 `.exp-hs-warn-text` 一条"浅≠深"的 NEGATIVE，其余 7 条只被
  `DARK_INK` 字面量瞄着 ⇒ 保证的是"等于我钉的那个常量"，**不是**"不等于浅色值"：把 `.exp-hs-ok` 的深色值
  写成 `#1a7f5a`（= 它的浅色值）**并顺手把 `DARK_INK` 一起改**，旧口径 **exit 0**、色差其实没了。现在对
  **8 条逐条**从样式表里**真解析**浅色基规则的 `color`（取基准的手法对 8 条一视同仁：先剥掉所有
  `body[data-ds-dark-theme]` 影子副本，再取该选择器源码顺序上最后一条声明 `color` 的规则 ——
  `.exp-hs-hist .exp-hs-tag-ok` 由此自动落到它自己那条 `#1a7f5a`，`.exp-hs-btn.danger` / `.exp-hs-msg` /
  `.exp-hs-msg.bad` 各取各自那条，不靠裸类或祖先的 `inherit` 猜），断言 8 对**全部**浅 ≠ 深；浅色值
  **抽不到就红**（本仓反假绿纪律：抽不到不是"跳过"，是"判据失效"）。实测把深色值写成浅色值且同步改常量 ⇒
  只有这条新 NEGATIVE 变红，而"覆盖 8/8"与字面量 grep 全绿 —— 这正是它必须独立存在的原因。
  **③ 后来者可以把覆写盖回去**：追加 `body[data-ds-dark-theme] .exp-hs-hist .exp-hs-tag{color:#8a6100}`
  （选择器比 `.exp-hs-tag` 的覆写更长 ⇒ 特异度更高、源码更靠后）就能把它重新画回浅色琥珀，旧口径
  **exit 0**。现在扫全部 `body[data-ds-dark-theme] …{…color:…}` 规则，要求**只允许**这 8 条（整条规则
  与 `DARK_INK` 逐字一致，多一条即红），并逐条要求深色规则在**源码顺序上晚于**自己的浅色基规则。
  不做**完整特异度模拟**的理由写在测试注释里：能盖掉覆写的后来者必须也带 `body[data-ds-dark-theme]` 前缀
  （浅色规则一条都到不了这个特异度量级）⇒ "这类规则只许有 8 条 + 深色晚于浅色"已把危险面完整枚举，
  比一套要处理 `:not()` / `:is()` / 伪元素 / 选择器列表取最大的特异度计算器更简单也更难写错。两条反例
  （上面那条 + `body[data-ds-dark-theme] .exp-hs-kv span.exp-hs-ok{color:#1a7f5a}`）实测均判红。
  另：测试文件里因此多了一个**最小**的 CSS 解析器（注释跳过、字符串跳过、`@media`/`@supports` 剥壳、
  花括号不配平即抛错）—— 因为"在不在顶层级联""这条规则的 `color` 是什么""谁更靠后"这三个问题
  `String.includes` 一个都答不了，而**恰好**这三个问题就是上面的盲区。
  ⚠️ **上面「浅色规则一条都到不了这个特异度量级」这句是错的** —— 见下面 ⑧ 那条（原文保留，不静默删掉）。

- **⑦e 的 ⑧ 号守卫（H5）：把"只枚举带深色前缀的规则"换成"检查真的有没有规则能赢过覆写"**（2026-09-19，
  第二次独立核验发现并用**真实样式表 + Chromium `getComputedStyle`** 证明；只改测试，`client.js` 一个字没动，
  版本号不变）：上一条的 ③ 只枚举**带 `body[data-ds-dark-theme]` 前缀**的规则，于是**不带前缀、但真的能赢**
  的规则对它完全不可见。反例：`html body .exp-hs-kv span.exp-hs-ok{color:#1a7f5a}` —— 它**没有**深色前缀，
  所以既不在「不多不少」的射程里、也不被任何字符串断言看见，实测 `memory-backend.test.mjs` **exit 0**、
  `npm run test:all` **exit 0（90 文件 0 失败）**，而浏览器里那个元素被画成 `rgb(26,127,90)`（浅绿）压在
  `rgb(27,31,36)`（深底）上 —— 正是 ⑦e 存在的唯一理由（WCAG AA 文字对比度）静默失效。
  **它为什么能赢**：特异度是三元组 **(id, 类/属性/伪类, 类型/伪元素)** 逐列比较，
  `body[data-ds-dark-theme] .exp-hs-ok` = **(0,2,1)**，而上面那条 = **(0,2,3)** —— 类列打平、**类型列 3 > 1**：
  一个属性选择器只在第二列记 1 分，**多堆几个类型选择器就能在第三列把它压过去**。所以「浅色规则一条都
  到不了这个量级」是假的，危险面也不是"另一条深色规则"，而是**任何一条能命中同一元素、且赢得级联的规则**；
  旧口径只能抓"冒充深色规则的攻击"，抓不住"真的在遮蔽"。（顺便解释它为什么一直没被发现：旧注释里那条反例
  写成了**带前缀**的 `body[data-ds-dark-theme] .exp-hs-kv span.exp-hs-ok{…}`，那条确实会被 ⑦ 抓住；
  把前缀去掉，同一个攻击就从"被抓"变成"全绿"。）
  现在 ⑧ **逐条**算 8 条覆写自己的特异度（不写死），扫**全部**声明 `color`（或影响文字着色的 `all:` /
  `-webkit-text-fill-color`、含 `@media` 块内的）且"**可能**命中同一元素"的规则，任何一条在
  「特异度更高 / 同特异度但源码更靠后 / 带 `!important`」上赢 ⇒ **红**。候选口径是**三条通道**（任一即算
  "可能命中"，刻意过报）：① 覆写选择器的**整词类名 token**（`.exp-hs-ok` → `exp-hs-ok`，
  `(?<![\w-])…(?![\w-])`，转义先还原，token 出现在属性值里也算）；② 分支的**主题没有任何类/属性/id 约束**
  （`*` / `html body *` 这类 —— 它们永远不可能靠特异度赢，只可能靠 `!important` / `all:` / `fill-color`；
  没有这条通道，那三条判据对它们就是**不可达**的）；③ `[class…=v]` 这种**属性选择器上的类匹配**：
  **六个操作符全都判**（`=` 与 `~=` 精确 / `|=` 等于 `v` 或以 `v-` 开头 / `^=` 前缀 / `$=` **后缀** /
  `*=` 子串；值支持单双引号，末尾 `i` 标志按大小写不敏感比）—— F1 之前只做了前缀，后缀方向整类漏掉，见下。
  另外「带 `!important` 的 color/all/fill 声明」**本身就是
  （`.exp-hs-msg.bad` / `.exp-hs-hist .exp-hs-tag-ok`）不是互相遮蔽 ⇒ 按 `selector+body` 逐字剔出候选
  （⑦ 已把 8 条逐字锁死：剔得掉本体、剔不掉第 9 条）。反空转三条：特异度计算器在 **6 个**已知向量上体检
  （含 (0,2,3) > (0,2,1) 这个反例本身、N-2 的转义写法、`*` = (0,0,0)）、8 条覆写本体全部定位到、
  候选扫描真的扫过 ≥12 个分支（真实表实测 **72**）。
  ⚠️ **别把 ⑧ 读成"完全建模了 `!important`"**：它只对**能进候选**的规则判 `!important`，而候选靠上面三条
  通道 + `!important` 本身；**靠元素上"别的类"命中的规则**（覆写选择器里没提到的那个类）仍不在射程内。
  `@layer` 层叠层顺序、`var()` 求值、`:not()` / `:is()` / `:has()` / `@scope` 的**选择器语义**也不建模
  （`:is/:not` 只按"伪类 1 分 + 内层取最大"保守算**特异度**）。
  **边界（诚实写明，且逐条在 Chromium 里实测过）**：`html body .exp-hs-v > *{color:…}`、**不加**类垫脚的
  `[class*=exp-hs]{…}`、`:root`/`html`/`body` 上的 `color:…!important` —— 这三类 ⑧ 放过，但浏览器里
  **也画不出浅绿**（前两者特异度赢不了；后者只影响**继承**，而覆写是元素**自身**的声明）⇒ 是"逃过但无害"，
  不是风险；而**加类垫脚的** `[class*=exp-hs]` / **后缀** `[class$=ok]`（形如 `html body .a.b [class$=ok]`）
  **真的**能画回浅绿，已按通道 ③（六个操作符）收口。
  🧪 取证（每个都附 `node --check` 绿、求值后 CSS 长度、注入子串确实在求值结果里 —— 免得 `len=0` 的语法
  假象冒充"抓住了"；并逐条说明该注入**有没有隔离**它要证明的机制）：修复前的守卫下 **A / B / C / E / F
  五条全部 exit 0**（假绿），⑧ 下全部 exit 1；同特异度更靠后的重复深色规则（D）旧口径就已抓住（3 项红）；
  未注入的真实样式表 **exit 0**、候选 72 条、无一条能赢过对应覆写。

- **⑦e 的第二轮补丁：N-1 / N-2 / N-3 —— 上一轮 ⑧ 的候选口径仍然太窄**（2026-09-19，同一轮独立核验追加；
  全部在**真实 Chromium** 里实测过；仍然只改测试，`client.js` / `lib/**` 一个字没动，版本号不变）：
  - **N-1（高）**：`*{color:#1a7f5a!important}` —— 24 个字符、没有任何类名 token ⇒ 上一轮 ⑧ 的候选里
    **根本没有它**，实测本文件 **exit 0**，而 Chromium 里深底上的 `.exp-hs-ok` 被画成 `rgb(26,127,90)`
    （浅绿）。根因是 `!important` 只被当作"已匹配候选之间的裁决者"、从不作为**进候选的理由**，且候选只认
    类名 token。修法见上一条（通道 ② + `!important` 进候选）。
  - **N-2（中）**：`html body .exp\-hs\-kv span.exp\-hs\-ok{color:#1a7f5a}`（反斜杠转义）——
    `.exp\-hs\-ok` 与 `.exp-hs-ok` 是**同一个类**（Chromium 实测同样画出浅绿），而上一轮既不还原转义
    （匹配不上 token）、又把 `\` 之后的 `hs`/`ok` 当成**类型选择器**数进特异度 ⇒ 双向都错。现在两处都先
    `cssUnescape`（`\31 23` 这类十六进制写法也还原）。
  - **N-3（中）**：行内 `style={{color:'#1a7f5a'}}`（实测：给挂 `.exp-hs-ok` 的那个 span 加
    `style.color` ⇒ 深底画出 `rgb(26,127,90)`）。行内样式**连样式表都不在** ⇒ ⑧ 结构上看不见它，所以新增
    **⑨ 行内样式闸**，**按元素**判：扫 JS/JSX 侧每一处 `className:`、取出该元素的 props 对象，只要它是
    "挂着这 8 个墨水类之一"的位点，就要求 props 里**没有**行内 `color` / `-webkit-text-fill-color` / `all`
    （`style` 的值不是对象字面量 ⇒ **也红**：判不了就不放过；本文件另有 30 处行内 color 用在**别的**组件上，
    所以不能一刀切禁行内色）。反空转：切不出 JS 侧、或认不出 ≥12 个位点（阈值 12 留足余量：本轮实测 21、并发改动后 24）即红。
    覆盖范围只到"挂在元素**自己**身上"的行内样式 —— `setAttribute('style',…)` / `Object.assign` 与
    `className` 由别的表达式算出的写法不在射程内（已写进注释）。
  - **同轮撤回一条假警报**：独立核验的中间结论曾把 `html body div div div div span.exp-hs-ok{color:…}`
    判成"类型选择器堆够多就能赢"，它自己复核后**撤回** —— 特异度**逐列**比较，第二列（类/属性）一票否决，
    `(0,1,N) < (0,2,1)` 对任何 N 都成立。⑧ 报"赢不了"是**对的**，本轮**没有**去动类型选择器逻辑。
  - 🧪 取证：**17 个注入**（上一轮 6 条反例 + N-1 / N-1b / N-2 / 类属性垫脚 ×2 / `all:unset!important` /
    隔离 `!important` ×2 / 行内样式 ×3 + 2 个**必须绿**的行内反例）逐条在"修复前 vs 修后"两侧跑过；
    行内那三条的**求值后 CSS 逐字未变**（证明机制在 JS 侧、不在样式表）；两个反例**新增红 0 条**。
    另：本节上一轮那条注入 B（`…span.exp-hs-ok{color:#1a7f5a!important}`）**没有隔离** `!important`
    （它自带 token 且特异度已经赢了）—— 这条**证据错误**已写进测试注释，并补了两条**隔离型**注入
    （`.exp-hs-ok{color:…!important}`、`.not-an-ink-class{color:…!important}`）。

- **⑦e 的第三轮补丁：F1 —— 通道 ③ 只做了"前缀"，漏了后缀 `$=`**（2026-09-19，第五轮独立核验 +
  我在真实 Chromium 里逐条复核；仍然只改测试，`client.js` / `lib/**` 一个字没动，版本号不变）：
  `couldMatchReason` 的通道 ③ 当初为封 `html body .a.b [class*=exp-hs]`（**前缀**方向）而加，判据写成了
  「值等于某个 token、**或是它的前缀**」⇒ **后缀方向整类漏掉**。Chromium 实测（深色底 + `getComputedStyle`，
  浅绿 = `rgb(26,127,90)`）：`[class$=ok]`、`[class$=-ok]`、`[class*=-ok]`、`[class$="ok"]`、`[class$=tag]`、
  `[class$=msg]`、`[class$=OK i]` **全部把对应元素画成浅绿**，而当时本文件 **exit 0**
  （`ok` 既不是任何 token 的精确值、也不是它的前缀；`[class$=bad]` / `[class$=danger]` 只是**恰好撞上**精确值
  才被抓到 ⇒ 更说明判据是"按值"而不是"按操作符"）。现在按**操作符**分别判，CSS 里 `[attr op value]` 的六个
  操作符**一次覆盖全**：`=` 与 `~=` 精确、`|=` 等于 `v` 或以 `v-` 开头、`^=` 前缀、`$=` **后缀**、`*=` 子串；
  值支持双引号/单引号/裸写，末尾 `i` 标志按大小写不敏感比。
  边界（诚实写明）：判据比的是"**token 对 value**"而不是"真实 class 属性串对 value" ⇒ 对 `=`/`~=`/`|=` 是**过报**
  （元素上可能还有别的类），方向安全；空值与 `^=`/`*=`/`$=` 组合按 Selectors 4 其实匹配不到任何东西，这里仍
  收进候选（只过报、不假绿）。**不可能命中而因此不判**的操作符：没有 —— 六个操作符在这批类名上都可达。
  🧪 取证：**13 条**注入（六个操作符各一条 + 双引号 + 单引号 + `i` 标志 + `$=tag` / `$=msg` 两条换目标的
  + 2 条**必须绿**的反例：`[class$=zzz]`（后缀不是任何 token 的后缀 ⇒ 命不中）与**不加垫脚**的 `[class$=ok]`
  （(0,1,0) < (0,2,1)，真 CSS 也赢不了）），每条都附 `node --check`、求值后 CSS 长度、注入子串确实在求值结果里、
  真 exit 与红断言原文；11 条攻击**全部 exit 1 并打出 ⑧ 红**，2 条反例**新增红 0 条**（13/13 符合预期）。
  顺带确认（**不要回退**）：十六进制转义那条 `html body .exp\-hs\-kv span.exp-hs-\45 XP` 是**逃过但无害**
  （`\45 ` = U+00E9 é ⇒ 类名 `exp-hs-EXP` 匹配不到任何东西）；而真能还原成目标类的十六进制写法
  （`\65\78\70\2d\68\73\2d\6f\6b`、`exp-hs-\6fk`、`exp-hs-\6f k`）**仍全部被 `cssUnescape` 抓住** ⇒ 转义通道本身是好的。

### 门禁与测试

- 新增 `memory-backend.test.mjs`（纯函数 / 真实临时文件读回 / 状态分叉 / **源码级接线断言** /
  受控写入口断言），并登记进 `package.json` 的 `test:files`（测试文件数 89 → **90**）。
- 变异目录 165 → **170**（五条都用 `node scripts/mutate.mjs --only …` 验证过被抓住）：
  - `M166`：把"选 hindsight/midas 时清除禁用"这一分支改成恒不成立 ⇒ 设置页说记忆开着、实际整条
    后端是死的。该缺陷**只有测试能抓住** —— 出口自检只审"这次生成的新文本"，而变异走的是
    `changed:false` 的早退分支。用注入法逐条数过：**5 条断言**变红（含 `applyMemoryBackend()` 那一侧
    的"恢复原样（逐字）"与"真的有改动时才 needsRestart:true"）。
  - `M167`：把**主分支**里那次 `h(MemoryBackendBlock, …)` 删掉 ⇒ 设置页只剩只读诊断、用户没有入口
    去选后端。这是**静默降级**：加载分支仍渲染它，函数还在、`node --check` 绿、纯函数断言全绿 ⇒
    只有"两个分支各渲染一次 + 主分支顺序"这类**结构断言**能抓住它（2 条断言变红）。
  - `M168`：删掉重启告警框的 `role: status` ⇒ 肉眼一模一样（选择器、类名、文案、位置、样式全在），
    但它不再是**可被读屏/自动化识别的状态区**（1 条断言变红）—— 这条框是"只在需要重启时出现"的
    运行时状态，必须自报身份。
  - `M169`：把标签宽度退回**祖先选择器**（`.exp-hs-mb .exp-hs-label`）⇒ 标签实际退回 104px、与下方
    152px 键列又错开（用户截图里那条缺陷**原样复现**），而规则在场、类名在场、渲染不报错 ⇒
    没有任何"看起来不对"的信号（3 条断言变红）。这是本轮独立核验指出的**结构性风险**的常驻守卫。
  - `M170`：删掉 `.exp-hs-restart-h` 的 `font-weight:700` ⇒ 框还在、位置还在，只有"第一眼"没了
    （1 条断言变红）。**这一条是覆盖度变异，不是已发生的事故** —— 写清楚免得后人误读：它守的正是
    "只查选择器文本存在"抓不住"声明被改"这件事（独立核验用同一个反例证明过）。
- 补了一节 ⑦b **界面接线断言**（独立只读核验指出：这块新 UI 当时零覆盖）：三选一**真的被渲染**、
  在 `HindsightBlock` 的两个分支里都是「组标题 → 三选一 → 诊断 rows」这个**顺序**、候选值/标签/初值
  都来自服务端（客户端那份兜底值域与 `MEMORY_BACKENDS` 断言为集合相等）。
- 又补了一节 ⑦c **版式与重启提示断言**（30 条，落在既有 `memory-backend.test.mjs` 里，**不新增测试
  文件** —— 上面那两处 UI 缺陷恰恰是"接线断言全绿、用户却看不到"那一类）：钉住告警框的形态
  （`.exp-hs-warn.exp-hs-restart` + `role: status` + 加粗标题）、**条件渲染**与**"开新一轮先清空"**
  （假阳性/假阴性各一条）、**位置**（与选择器那一行平级、紧跟其后、在诊断行之前，且全块只有一个渲染
  位点）、**单一文案真源**（这条回执链里"需重启 dsh web 才生效"只出现一次）、专用类的**计数**
  （各恰好 2 处：1 CSS + 1 JSX）、长说明的 **120 字宽行阈值**，以及**样式表级**：7 条关键规则按
  **逐字声明**钉住、两条共享基础规则逐字未动、表里没有任何祖先依赖选择器。假绿守卫：两条
  "函数体切不出来必须红"的反空转。
  断言**能变红**已逐条实证 —— 往 `/tmp` 副本注入 **12 个回归**（删 `role`、改成无条件渲染、把告警
  挪回块底、**把告警塞进选择器那一行**、阈值改 9999、删 CSS、**删 `font-weight:700`**、退回祖先
  选择器、**整行复制出第二个下拉**、渲染处把整句重抄一遍、去掉开头的清空…），**12/12 全部被抓住**，
  每个都留下了红断言原文。
- ⑦c 落地后又被独立核验找出**三个"断言名字比它真正证明的更强"的洞**，三个都补上并各配反例（这是
  本轮最值得记的一条：断言的名字不是证据，**能变红**才是）：
  - **位置断言只比字符偏移** ⇒ 把告警框塞进同一个 `.exp-hs-row`（贴着控件右边）仍然全绿。现在改为钉
    **嵌套层级**：告警框必须是与 `.exp-hs-row` **平级的兄弟节点**（行收尾之后、缩进与诊断行一致）。
  - **CSS 只查规则文本存在** ⇒ 删掉 `font-weight:700` 全绿。现在 7 条关键规则按**逐字声明**钉
    （与既有的 `.exp-hs-label` 基础规则同一口径）。
  - **专用类只查"有没有"** ⇒ 复制出第二个三选一下拉全绿。现在按**计数**钉。
- 顺手收紧一处已过期的文案与判据：`host-settings.test.mjs` 里"四个分组都在 schema 里"的子集断言改成
  "分组集合 == `SETTINGS_GROUPS`"（现在五组，多一组少一组都红）—— 原写法在新分组落地后**既过时、
  又钉不住集合**。
- 活文档里的数字同步（README / README.en / llms.txt / `docs/images/hero.svg`：测试文件数 **90**、
  变异目录 **170**），并把 llms.txt 里「记忆后端诊断（**只读**）」那句改成与现状相符的描述
  （1.3.21 二期起就有写入控件了）。
- 如实记一条**测试护栏被放宽过**（不是新功能，也不是新缺陷）：`hindsight-config.test.mjs` 里"设置页
  渲染了这个块"原本钉的是**零参**调用 `/h\(HindsightBlock\)/`，而 1.3.21 起这个块**带 props 渲染**
  （`onSettings` 回调），旧判据被**正确代码**证伪 ⇒ 不得不放宽。但当初那版放宽写成了
  `/h\(HindsightBlock[,)]/`，等于把判据从"零参"改成"有调用、参数可省"，**顺手丢掉了覆盖**：它一并接受
  `h(HindsightBlock,)`（合法 JS，但**零参** ⇒ `props` 为 `undefined` ⇒ `onSettings` / `memoryBackend`
  双双退回 null / `''`，设置表单与三选一之间的同步、以及"另一处改完重新拉状态"的刷新信号**静默失效**）、
  注释里的调用、以及 `h(HindsightBlock)` 本身；而**没有别的测试钉这个挂点**（`memory-backend.test.mjs`
  里 `h(HindsightBlock` 一处都搜不到，那份断言切的是函数体，挂点被整个删掉也照样绿）。现在收紧成
  **必须真的跟一个 props 对象字面量**（`/h\(HindsightBlock,\s*\{/`，且先剥注释 —— `cliSrc` 是原文），
  三个反例逐一实测变红；并补上此前**全仓零覆盖**的 `onSettings` 接线断言（定义体真的读
  `props.onSettings` / `props.memoryBackend`；两个渲染位点都把 `onSettings` 原样交给三选一）。
  判据放宽这件事本身现在**有记录、也有补偿断言**。

### 两处修复：推荐插件自检的 midas 那条断言在"装了"的机器上假红 + `effective` 没回答"现在到底走哪个后端"

- **① 测试在"用户真的装了"的机器上假红（`node memory-backend.test.mjs` 一条 ✗）**：这条断言要证明的是
  "选了 midas 却没装 ⇒ 提示里含安装命令"，可它当时是**拿真实的宿主环境**去问的
  （`delete process.env[MIDAS_MCP_BIN]` 之后 `detectOptionalPlugins` 会继续扫 PATH 里的裸名字
  `midas-mcp`）。用户自己把 `midas-memory-mcp` 装成全局命令之后，探针就命中它 ⇒ 那一档从
  `missing` 变成 `installed-not-ready`，**同一条断言在开发机上红、在干净 CI 上绿** —— 那不是测代码，
  是测宿主（发现层早有这个教训：状态机用例一律注入 `midas:` 夹具）。
  修法**不是放宽断言**，而是给它补上和发现层同一套的**注入口**：
  `detectOptionalPlugins(ctx, { env })` → `probe(names, env)` → `probeMidasBinarySync({ env })`
  （不传 `env` 时仍是 `process.env`，生产路径一个字没变；注入只改"看哪些路径"，分档判据不动）。
  于是 **`missing` 与 `installed-not-ready` 两档都由夹具驱动**：前者把 `MIDAS_MCP_BIN` 指到一个
  **不存在**的路径（发现的第一层命中即停 ⇒ 与宿主 PATH 无关），后者指向一个**真实存在**的文件。
  断言强度原样保留：`missing` ⇒ 提示里**必须**含安装命令；`installed-not-ready` ⇒ **midas 那一段里
  一个安装命令都不许有**。另加两条反空转守卫：两个夹具路径"一个确实不存在、一个确实存在"，
  以及"同一台机器上注入这两档**必须**给出不同结论"（注入没接线 ⇒ 两档都退化成宿主的结论 ⇒ 红）。
- **② `readMemoryBackendState()` 的 `effective` 没回答它自己文档里的那个问题**：它的 JSDoc 写着
  "用户真正关心的是**现在到底走哪个后端**"，而实现是 `hindsightDisabled ? 'off' : 'hindsight'`
  —— **从不看 `stored`**。于是"选了 Midas 且五态里确实就绪"也会被报成 `effective: 'hindsight'`
  （`statusKind: 'midas-ready'`、`notWired: false` 同时在同一个对象里 ⇒ 自相矛盾）。
  修法就是**重排 + 一行**：`effective` 挪到 `notWired` 之后求值（`midasDisplay` / `notWired` 都是
  先声明后赋值，放在原来的位置只会撞 TDZ），判据写成
  `(stored === 'midas') ? (notWired ? 'hindsight' : 'midas') : (hindsightDisabled ? 'off' : 'hindsight')`。
  刻意**复用 `notWired`**、不重新推一遍 `midasDisplay.kind === 'midas-ready'`：两个 flag 同源
  ⇒ 结构上不可能漂移（重推一遍等于同一件事写两份，下次改一处就分叉）。
  **八种情形**逐条核对过（下表是修好之后的实测值，八格都来自真跑 `readMemoryBackendState`）：

  | # | 情形 | `effective` |
  |---|---|---|
  | 1 | `hindsight` + Hindsight 行未禁用 | `hindsight` |
  | 2 | `hindsight` + Hindsight 行禁用 | `off`（**以文件为准** —— conflict 那档的文案也是这么说的） |
  | 3 | `off` + 行未禁用（选了但没落地） | `hindsight`（如实："想关"不等于"已关"） |
  | 4 | `off` + 行禁用 | `off` |
  | 5 | `midas` + 五态就绪 | `midas` |
  | 6 | `midas` + 未就绪（四态任一）+ 行未禁用 | `hindsight` |
  | 7 | **`midas` + 未就绪 + 行禁用** | **`hindsight`** |
  | 8 | `midas` + **盲探**（`probeOk:false`，五态走 `unknown`）+ 行禁用 | `hindsight` |

  **第 7 格是本轮独立核验抓出来的、上一版被漏掉的一格（如实记下，不是"已文档化的取舍"）**：
  第一版的三元把 else 分支写成 `hindsightDisabled ? 'off' : 'hindsight'`，在 `stored === 'midas'` 时
  那个 else **根本不该适用** —— 用户不在 Hindsight 上，Hindsight 行禁不禁用改变不了"此刻真正在走谁"。
  于是出现镜像的自相矛盾：`effective: 'off'`，而同一个对象里的文案写着"Midas **未接通** …… 记忆仍走
  Hindsight"。**第 8 格同一形状**（`midasDisplay` 为 null 时也走 else ⇒ 被判成 `off`）：本轮一并按
  "先按 `stored` 分叉"改掉，`stored === 'midas'` 时 `effective` 只可能是 `'midas'` / `'hindsight'`。
  「Hindsight 行被禁用」这个细节由 `hindsightDisabled` / `display` / `notes` 表达，不由 `effective`
  表达 —— 两个语义层，别混。
  （独立核验另外裁定：`midas` 就绪 **且** 行被禁用那一格回 `effective: 'midas'` 是**可接受的** ——
  Midas 确实在走，且那一档的文案对 Hindsight 一个字都没说 ⇒ 本轮**不改**那一格。）
  既有两条断言（`effective === 'hindsight'` / `effective === 'off'`）保持绿。
  补 **6 条断言**堵住这个覆盖缺口（均落在既有 `memory-backend.test.mjs`，**不新增测试文件**）：
  · midas **未就绪**（复用 `MIDAS_ABSENT` 夹具，Hindsight 行未禁用）⇒ `effective === 'hindsight'`；
  · midas **就绪**（复用端到端那套 `MIDAS_FOUND` + `mcpClientInstalled:true` + 补丁行已落盘）⇒
    `effective === 'midas'`（**这条是那个 latent bug 的看门人**）；
  · **第 7 格** ×3：`stored=midas` + `MIDAS_ABSENT` + **另造一份"hindsight 行 `disabled: true`"的补丁夹具**
    （原来的 `s4` 用的是没禁用的补丁 ⇒ 这一格此前**零覆盖**，正是它没被发现的原因）⇒ 前提成立 +
    `effective === 'hindsight'` + 同一对象内 `effective === 'hindsight'` 与
    `display.zh` 含"仍走 Hindsight"说的是同一句话（任一边漂移就红）；
  · **第 8 格** ×2（**这一格现在也有常驻断言**）：`stored=midas` + `MIDAS_BLIND`（**盲探** ⇒
    `probeOk:false`、五态 `unknown`）+ 同一份"hindsight 行被禁用"的夹具 ⇒ 前提成立（`statusKind=unknown`
    / `notWired:true` / `midasSetup.ready:false`）+ `effective === 'hindsight'` + 同一对象内
    `effective === 'hindsight'` 与 display 的"⇒ 这里不给结论。**记忆仍走 Hindsight**"是同一句话、
    且**不许**出现"已关闭"。**为什么值得单独立**：第 7 与第 8 格虽走同一条新分支，但**触发条件不同**
    —— 一个是"确定没装"、一个是"**不知道**装没装"；而"两种零必须分得开"（`probeOk:false` 不许被读成
    "没装"）正是本轮反复出问题的地方 ⇒ 把「**无法判断就绪 ≠ 记忆已关**」这条纪律钉成常驻断言。
- 两处修复各自在 `/tmp` 副本上做过**注入变红**实证（回退 `effective` 的旧写法 ⇒ 新增的"就绪 ⇒ midas"
  红；把判据改成恒 `midas` ⇒ 新增的"未就绪 ⇒ hindsight"红；把 midas 探针改回读 `process.env` ⇒
  分档那条红），每处都附 `node --check` 与改动行的 `grep` 证明注入真的落到了文件里。第 7 / 第 8 格
  的修复另做了**三次**注入，每次都先 `grep` 注入行、再 `node --check`、再贴裸红输出：
  ① **把 else 分支退回旧写法** ⇒ 第 7 格与第 8 格的断言各 ✗ 两条（`effective=off` 与 display 的
  "记忆仍走 Hindsight" 同时成立 —— 核验报的那句自相矛盾原样复现）；② **第 7 格显式回 `off`**；
  ③ **第 8 格（盲探）显式回 `off`** —— 这一条注入**只**让第 8 格的两条断言变红、第 7 格仍绿，
  证明第 8 格那条常驻断言是**独立承重**的，不是靠第 7 格顺手命中。三次注入的真值表都逐格打过：
  修复后第 7 / 第 8 格从 `off` 变成 `hindsight`，**第 1–5 格一格都没动**。
  （第一次给第 8 格写注入时我把条件猜成了"`midasDisplay` 为 null" —— 实测它不是 null 而是
  `{kind:'unknown',…}`，那次注入因此**没碰到目标**（测试全绿、真值表没变）；我据此换了条件并重新
  证明。这条如实记下：**注入"没落地"与"落对了但断言不承重"必须分得开**，否则会把无效注入当成
  守卫生效 —— 与本仓"抽不到不是跳过、是判据失效"同一条纪律。）
- **本版不改版本号、不新增依赖、不改任何既有设置的默认值。** ⚠️ 这句只在**一期**（上面这一节）的
  范围内成立；**整个 `Unreleased` 并非没有行为变更**：二期把三选一收成真正的互斥之后，已经选了
  `midas` / `off` 的人下次保存时补丁会被改写（逐条见下面「二期」那一节）。原句留着会被读成
  "整个 Unreleased 都没有行为变更" —— 那是假的，所以在这里**就地更正**（不删：它在一期落地时
  是真的，删掉等于把当时说过的话抹掉）。

## 1.3.34

**主题：专家团子代理默认用简体中文回复**。12 条 persona（pm/architect/researcher/backend/frontend/
reviewer/qa/ui/dba/sec/devops/docs）在原有英文职责描述**之后**追加同一条语言约束：无论上游输入、
代码、日志、工具返回、文件名是什么语言，回复/汇报/进度/结论/交接信息一律用简体中文；代码、命令、
路径、标识符、专有名词与引用原文保持原样。**不改动 persona 原有任何英文内容，只做追加。**
副作用是会话标题同时回流中文 —— 标题语言跟随触发消息的语言（`dsh-session-title-llm` 的
"Use the language of the messages."），派工消息是中文，标题即中文。本版只改 `presets/expert-team/
agent.cordis.yml` 与 `package.json`（版本戳，用于触发 `$DSH_HOME/.agent-presets` 的重铺）。

## 1.3.33

**主题：把「归属」的真源收口到可核实的事实上**。三批改动一条主线 —— **宁可空归属，不要错归属**：
会话→run 的归属表只认 `create`、只写本工作区；workflow 子代理的归域判据补上「run 目录名」这一真源；
运行副本的漂移检测面改从 `package.json.files` 派生，不再手写第二份清单。**本版不新增测试文件**
（本仓测试文件数是棘轮），新断言全部落进既有文件；变异目录 163 → **165** 条（新增 `M164`/`M165`），
`gate:mutation` **165/165 被抓住**，`test:all` **89 文件 / 0 失败**。

### G1：会话→run 归属 —— 删掉「最早一条」兜底，补两道写入守卫

- **旧行为（会造出假归属）**：`runOwnerSession()` 找不到 `via==='create'` 的记录时，会把该 run
  **最早的一条记录**当归属（只标 `ownerResolved:false`）。实测它能用一条纯 `view` 记录造出归属 ⇒
  面板把**别的会话/工作区**的人算成这个 run 的人（人取自"归属会话"、run 元信息来自别处 ⇒
  两个 run 的人被混在一起）。
- **新口径**：只认 `via==='create'`；**无 create ⇒ 返回 `{sid:'', ownerResolved:false}`**，不猜。
  「该 run 最早一条记录」的兜底**已删除**。函数注释同时如实写明残留边界：同一 `runId` 理论上可跨工作区
  重名，而本函数只收 `runId`、**无法比对 workspace** ⇒ 取的是最早的 create 记录，调用点若需更强归属须另传 workspace。
- **守卫①（view 不得改写 create）**：`rememberSessionRun()` 在已有 `via==='create'` 归属、且本次是 view
  又指向**别的 `runId`/工作区**时直接 return —— 旧实现只保 `via` 却覆盖 `runId`/`workspace`，
  于是一条记录会对**另一个 run** 自称 `create`（正是假归属的成因）。真正的 `create`
  （同一会话建第二个 run，正常业务流）**仍放行**，否则 `/team tier`、`/team task` 这类不带 `--run`
  的子命令会退回"工作区最新的 run"。
- **守卫②（跨工作区不写）**：一条会话记录只属于一个工作区；面板选看别的工作区的 run 是合法操作，
  但**不得改写归属表**。`prev=view` 的跨工作区写入**只有守卫②**能拦（守卫① 不适用）。
- **新增 `sessionOwnsWorkspace(ctx, sid, ws)`**：`/state` 里那处 `view` 记忆在 `sessionExists` 之外再加一道
  "会话的 cwd 就是该工作区"才落盘；取不到 cwd ⇒ `false`（宁可少写一条，也不要把别的 run 记成自己的）。
  取 cwd 复用本仓既有唯一取法 `cwdFromSession`（宿主 `Session` 只暴露 `id` getter，cwd 住在 `session.header`；
  若按"逐字版本"取 `ctx?...get(sid).cwd` 则本函数恒 false ⇒ 静默变成假守卫）。该函数已从 `_live` 导出。
- **调用点收口**：`filterRunScopedSubs` 的 `ownerSession` 由 `peopleSid`（= 归属会话**或退回请求会话**）
  改为**解析出来的归属** `owner.sid` —— 拿"请求者"去比 `parentId` 会在别的会话里看这个 run 时恒不成立、
  `members` 静默为空。
- **如实披露（新增第③支）**：归属解析不出（`owner.sid === ''`）时人员会被 `|| sid` 静默替换成
  **请求会话**的人。面板新增提示「该 run 没有可核实的归属会话，人员取自当前会话（可能不是这个 run 的人）」
  —— 删掉旧兜底后 ①② 恒不成立，这一条是唯一的披露出口。

### G2：workflow 子代理归域 —— 补上「run 目录名」这一真源

- **为何要改**：`tool-workflow/run-start` 只带宿主 UUID（`randomUUID`），与 `team/<slug>` 目录名
  **恒不相等**，所以 `filterRunScopedSubs()` 第①道原先的 `wfLabels[id].runId === runId` 在真实宿主形状下
  **从不命中**（本 run 的腿也被拒）。
- `workflowEventIndex()` 现在按调用顺序处理 `tool/call`（`name === 'workflow'`，它在 `run-start` **之前**出现），
  从 `arguments.script` 里抽 `/team/<slug>`，并**只认确实是 `team/` 下目录名**的那些（惰性读一次的目录名集合
  做噪声过滤，判据"只要目录"与 `listRunsInWorkspace` 同源）；抽不到／核不上 ⇒ 保持空 ⇒ 下游第①道一律拒
  （**行为与从前逐字一致**，宁可拒）。
- `filterRunScopedSubs()` 第①道判据改为 `wf.runId === runId` **或**（非空且相等的）`wf.runDir === runId`
  —— 别的 run 的 label 仍被拒，不放松 R12 的串号防线；`regression.fixtures/mutations.json` 里对应变异体的
  `find` 串同步更新为新的代码原文。

### G3：`check-sync` 的检测面改从 `package.json.files` 派生（补上被永久漏检的三个文件）

- **旧缺陷**：运行副本**顶层单文件**的比对名单是**手写**的 `['client.js','cordis.patch.yml','package.json']`，
  与 `only` 字段分叉 ⇒ `README.en.md` / `CHANGELOG.md` / `LICENSE` 会被 `--fix` 覆盖、却**从不被检测**，
  形成"报了却永不修 / 修了却从不报"的死角（与脚本 `:60-61` 明写的纪律"检测范围与修复范围必须一致"相悖）。
- **`only` 从 `files` 派生**：`PUBLISHED = [...package.json.files, 'package.json', 'README.md']`
  （后两项是 npm 必然包含的），与 `docs-integrity.test.mjs` 里"待发布文件"的口径**同源**，
  不在别处再写第二份清单。
- **顶层单文件比对也从 `only` 派生**（排除 `lib` 与 `m.nested` 的顶层目录 —— 二者另有专门循环；
  若对目录走 `sha1()`，在"源存在、目标缺失"时会误报 `onlySrc`）。往 `only` 加条目即自动进入检测。
- `sync-gate.test.mjs` 的夹具同步补齐检测面（原先缺 `LICENSE`/`README.en.md`/`CHANGELOG.md`，
  测的是"夹具缺文件"而不是门禁语义）。

### G4：损坏 run 的显式徽标 + 文档定量断言保守化 + 数字同步

- **`client.js` 新增 `runHealthBadge()`**：`health === 'broken'` 时给出显式 `⛔ 损坏 · <原因>`，
  否则返回空串（正常 run 仍由 phase/status 渲染，不插手）。为什么必须显式：缺 `STATE.json` 的 run
  其 `phase`/`status` 都是空串，面板会渲染成 `/ · 0/0`、下拉渲染成 `2026-09-17-160412 ()` ——
  用户看不出这是"坏了"，只会以为面板自己故障。文案与 host 侧 `lib/command.js` 的 `⛔ 损坏：` 逐字对齐
  （同一事实不在两侧两套词表）；run 下拉（纯文本前缀，`<option>` 不支持富 DOM）与「全部 run」列表
  都已接上，`_live` 导出以便脱离浏览器断言。
- **措辞保守化（不改行为）**：把"真实 run"改为"**样本**"，并删掉 `全程 9h54m / 58 任务 / 74 次派工`
  这类在 `docs/专家团-开发计划.md` 里核不上的具体数字（`SKILL.md` 第 32 条的
  "该 run 全程 9h54m / 58 任务 / 29 个 repair" 改为"该 run 任务数与时长都创了纪录 / 其中 repair 占很大比例"）；
  `22:21:03 → 次日 08:15:30` 这一**可测事实本身保留**（裸减得负数是本模块要修的真实成因）。
  涉及 `lib/tier.js`（注释）、`lib/metrics/timing.js`（注释）、`skills/expert-team/SKILL.md`（1.1 节与第 32 条）、
  `tier.test.mjs`（测试头注释）、`first-runnable.test.mjs`（测试头注释）。
- **变异目录 163 → 165**：新增 `M164-session-run-create-overwritten-by-view`（守卫① 的判别变异，
  预期红 2 项）、`M165-session-run-cross-workspace-write`（守卫② 的判别变异，预期红 1 项），
  两者各自写明"必须仍然绿"的正对照；`mutation-catalog.test.mjs` 的 `EXPECTED_CATALOG_SIZE` 同步改 165。
- **数字同步**：`README.md` / `README.en.md` / `llms.txt` / `docs/images/hero.svg` 的"163 条变异"→"165 条"。
- **测试**：`member-registry.test.mjs` 新增 `⑨d`（真实宿主形状：runId 是 UUID、run 目录只出现在 `tool/call`
  脚本里 ⇒ 本 run 的腿仍须归回来）与 `⑪`（create 不被"查看"改写／跨工作区不写／无 create 不给归属）；
  `run-ownership.test.mjs` ② 改为"无 create 记录 ⇒ 空 sid"；`state-perf-guard.test.mjs` 的守卫正则
  加上 `sessionOwnsWorkspace`。

## 1.3.32

**主题：把三道门禁的"绿"变成可信的绿**。三批改动一条主线 —— **没有失败信号的规则视为未定义**：
门禁要么能咬合上事实、要么当场出声；扫描器的判据要么可机判、要么不许假装覆盖。**本版不新增测试文件**
（本仓测试文件数是棘轮），新断言全部落进既有文件；变异目录 156 → **163** 条（新增 `M157`–`M163`），
`gate:mutation` **163/163 被抓住**，`test:all` **89 文件 / 0 失败**。

### G1：`scan-authority` 新增**退出码 3** —— 「全体事实 0/0」是**空转绿**，不再返回 0

- **旧行为（空转绿）**：退出码只按"有没有分叉"给（`0` 无分叉 / `1` 有分叉）。于是**扫描器一处都没咬合上**
  的运行（声明的事实名与其权威文件里的定义式**语法不咬合**）与"真的干净"**在退出码上完全同形** ——
  门禁绿得毫无信息量。实测反例：一次真实 run 的 19 条事实里，**0 条**在其权威文件内命中定义式、
  权威之外**也没有**任何定义。
- **新语义（fail-closed）**：`FACTS_UNMATCHED` ⇒ **退出码 3**。触发条件是 **AND**：
  `matchedFacts === 0`（全体事实在其权威文件内命中定义式数 **0**）**且** `defsElsewhereTotal === 0`
  （权威之外也没有任何定义）⇒ 本次"无分叉"是**空转**，不是干净。`0` / `1` 的既有语义不变。
- **判据是"全体"而不是"逐条"**（刻意）：只要有**一条**事实咬合上（`> 0`），guard 就**不得**触发 ——
  「某条事实确实无关 / 仅被引用 / 尚未落笔」不是失败（`authority.test.mjs` 构造的正是这条正对照，
  逐条判会当场打破它）。汇总区新增一行**如实说明**：命中定义式的事实条数 + 退出码 3 的含义与常见成因。
- **配套**：变异 `M157-empty-scan-guard-disabled` 把 guard 拆掉 ⇒ 预期红（`⑦ 全体 0/0 ⇒ 退出码 3`）。

### G2：`check-evidence` 扫描面扩到 `references/**`，并给"忽略掉的噪声"一条**可见**通道

- **覆盖面（此前完全失明）**：默认扫描面 = `team/**` **∪** `skills/expert-team/references/**`。
  那些参考文档里的锚点同样是**证据性引用**（改了代码、锚点就失效），但它们不在 `team/` 下 ⇒
  此前门禁**一个字都不说**。
- **覆盖记账（沉默不允许）**：`--json` 新增 `scope.{team,references}`，`covered:false` 时 `reason` **必填**
  —— "没提"与"覆盖了且没问题"在输出上**不许同形**；显式传参时不打默认面，`reason` 会写明本次面是哪几个。
- **弱证据棘轮加第四个 key**：`fragmentOnlyReferences`（references 面的弱证据）**独立成桶**、同一套
  fail-closed 纪律，**不许**与 `fragmentOnly` 合并（合并会让一个面的债掩盖另一个面）；老基线文件缺该 key
  按 **0** 处理。
- **警示通道可见**：`ignoredUnattributedWarnings = driftWarnings + loneLineRefs + emptyAnchors + leanAnchors
  + exemptPlaceholder + exemptFenced`（**不含** `fragmentOnly` —— 它有自己的 enforced 棘轮，不得被并进
  "忽略"通道）。`N > 0` 时汇总区**必然**出现「**已忽略 N 条未归因警示**（不计入退出码）」一行。
  `DRIFT` / 空锚点 / 豁免量**仍然不改成失败**（并发写入造成的行号偏移不算错；大量假阳性会让门禁被整体忽略）。
- **配套**：变异 `M158-unattributed-warnings-silenced` 让计数不再输出 ⇒ 预期红。

### G3：契约依赖「停滞」从**无人可判**变成**可机判**（`CONTRACT_DEP_STALLED`）

- **事故形状**：契约类任务（"先冻结契约再实现"的上游）迟迟不落终态，而下游已「**其余依赖全部就绪、
  只差它一个**」⇒ 整条 DAG 卡在一个点上却**没有任何地方会报**：`/team check` 只说「依赖 [X] 未完成，
  不应进入 Y」，读到的是"下游乱动了"，而不是"上游卡住了"。
- **新违规（读侧，只报告不阻断）**：`CONTRACT_DEP_STALLED`，并要求 **lead 裁决：继续等 / 覆写 / 换人**。
  **报违规不自动解锁、不自动覆写**（自动"解锁"等于把并发写事故请回来）。存量 run 不因新规消失。
- **数据源纪律（宁可少报，不得误报）**：`checkTasks` 是**纯函数**、看不出时钟 ⇒ 不许凭空算时间。
  attempt 维永远可用；时间维**只在调用方显式传 `clock.startedAt[<id>]`** 时才可能触发，取不到就只走 attempt。
- **阈值**：`DEFAULT_CONTRACT_STALL_LIMITS = { maxPendingAttempts: 3, maxPendingMs: 1800000 }`，
  优先级 **config > env > 默认**（`DSH_EXPERT_TEAM_CONTRACT_STALL_ATTEMPTS` / `…_MS`），
  非法值（`0` / 负数 / `NaN` / 空串 / `null`）一律**回默认**；与 `ROUND_LIMITS` **同一套**上限纪律，
  **没有** per-run 覆写。
- **配套**：变异 `M159-contract-stall-check-disabled` ⇒ 预期红；**必须仍然绿**：不误报三分支、无 clock ⇒ 只走 attempt 维。

### 判据可信度收口：`zh-table` 收紧 + 引用语境 + 两份解析器对称

- **`zh-table` 只在"恰好 2 个非空单元格且第 2 格是**定义正文**"时才算定义**（原实现只看行首形状）：
  台账行 `| 变现体系 | 说明 | 台账行 |`（3 格）与"指针/状态"形态的第 2 格（`*.md`、`待定`、`进行中`、
  `已完成`、`见上`、`同上`、`—`、`N/A` …）不再被算成**定义** —— 它们曾把**真分叉掩盖**成"已定义"。
  状态词表是**显式列举**的短词表：**新增状态词 = 改契约**。
- **引用语境 `isRefContext`（行标记级两条，无散文关键词启发式）**：① 行内代码 span 包住事实名（`` `…名…` ``）；
  ② 块引用标记行（行首 `>`，PR/评审里"转述别人的表格/定义"的典型形态）。放在"表格/引号/列表"三支**之前**，
  标题与加粗**不受影响**（它们本身就是最强的定义信号）。
  - **删掉的两条候选规则各带可证伪理由**：「含 `引用/证据/参见` 即判引用」是散文关键词启发式（不可枚举、
    不可证伪，还会把 `- 变现体系：参见三大域` 这类合法定义**漏判**成引用 —— 方向与目标相反）；
    「表格单元格内代码 span」**零可达性**（事实名一旦被反引号包住，`zh-table` 外层正则必然不匹配 ⇒
    有没有这条规则判定结果**完全相同**，删前删后在真文件上各实测一次，两次都是 `null`）。
  - **如实注明作用域**：规则 ② 匹配不上 `zh-table` 的外层正则（`\s*` 不跨 `>`），实际只对 `zh-quoted`
    生效；**围栏块内的引用本批不做**（需跨行状态），显式登记为 `BL-23`，不是静默放过。
- **`AUTHORITY.md` 模板**：表头「事实**类别**」→「**事实**」（旧表头诱导人把**类别标签**写进第 1 列），
  并新增**原子事实名规则**：① 单个词/短语，**不得**用 `、`/`，` 作**并列枚举**；② 该名字必须在其权威
  文件里以五种定义式之一**逐字**出现；③ 不得写权威文件里搜不到的串；④ 第 1 列**不要**用反引号包
  （含反引号会被判成**引用语境**；需要引用代码标识符时写进第 4 列）。示例行同步改（`术语与中英口径`
  → `变现体系`）。为什么：`功能目标、验收标准、业务规则` 这类类别标签在 `SPEC.md` 里是**分节标题**
  ⇒ 完整串**必然 0 命中** ⇒ 触发上面的退出码 3，而真分叉反而被漏掉。
- **两份解析器**用**列标签**判表头（`lib/validate.js` 与 `skills/expert-team/scripts/scan-authority.mjs`
  **各一行**，规则同一条，不得对表头判定不一致）：新表头原本会被当成一条**幻影事实** `{fact:'事实',file:''}`
  ⇒ 计数各多 1，且 `事实` 是极常见子串 ⇒ 只要 run 里别的文件有一行"定义式形状且含 `事实`"就**假分叉
  EXIT=1**。**刻意不用第 1 列的措辞判** —— 否则事实名恰为「事实」/「事实类别」的**真实数据行会被静默吞掉**。
- **配套**：变异 `M160-zh-table-ledger-row-counts`、`M161-ref-context-not-reference`、
  `M162-authority-header-label-only-old`、`M163-authority-facts-phantom-header` ⇒ 各自预期红。

### 另：run 工件定权威 + 技能文本单源化（Batch 1）

- run 工件（`TASK.md` / `AUTHORITY.md` / `RETRO.md` 等）的**唯一权威**与**唯一写者**在技能文本里
  **单源化**：同一句话只在一处写定义，其余位置只许**指针引用**（`scan-single-source.mjs` 负责咬合）。
  这是上面 G1 退出码 3 的**直接动因** —— 判据可信度取决于"事实名能在权威文件里逐字命中"。

## 1.3.31

### `PANEL ERR:` 文本框的真身是 React #310 —— `canvasView` 的 3 个 hook 被早退跳过（54 vs 57）

- **现象（真机）**：面板一开/一关，整块区域变成 `PANEL ERR: …` 文本框。那行字不是宿主画的，是 `Panel`
  自己的 `catch (e)` 把**渲染期抛出的 React 错误**当成错误卡渲染出来 —— 框架级的 hook 数错误被显示成
  一张"面板坏了"的卡片，看不出真因。
- **根因**：`canvasView` 的子树里有 3 个 hook（`useRef` → `useCanvasEdges` 的 `useState`/`useEffect`）。
  旧实现把 `if (!isOpen && !viewMode) return null` 放在调用它**之前** ⇒「面板关着」的渲染只跑到前面那
  54 个 hook 就返回，「打开/全屏」的渲染跑满 57 个 ⇒ **两次渲染 hook 数不同** ⇒ React 抛 #310
  （Rendered more hooks than during the previous render）。
- **修法（只挪位置，不改逻辑）**：`canvasView(...)` 移到 `try {` 的**第一条语句**（每次渲染都无条件求值
  一次），早退紧随其后、仍在同一个 try/catch 里 ⇒ hook 数在"关着/打开/全屏"三种情形下都恒定；关着时的
  快路径也保住（下面那几百行 DOM 构造照样跳过）。放在 `try` 首句是刻意的第二道保险：此后 try 内任何
  throw 都发生在 3 个 hook **之后**（"这次算到一半抛了"同样会少 3 个 hook、同样触发 #310）。
- **新离线断言**（`panorama.test.mjs` 的 ⑨ 节，**不新增测试文件** —— 本仓的测试文件数是棘轮）：先按花括号
  抽 `Panel` 源码，断言 `var canvasEl = canvasView(` 与那行早退各**恰好一处**、调用在早退**之前**、不在
  `? :` / `&&` 分支里、且是 `try {` 的第一条语句；再用**计数桩 hook** 真跑 `canvasView`，按真实源码偏移量
  排序执行"调用片段"与"早退片段"，断言「关着」与「打开」两次渲染的 hook 调用数**相等**（实测 3 vs 3）。
- **红→绿证据**（失败那半在**临时副本**上做，真文件只跑绿的那半）：把早退改回调用之前 ⇒ 新断言
  `✗ closed=0 open=3`（连同"顺序"与"try 首句"两条共 4 项红）、**EXIT=1**；真文件上 **EXIT=0**（⑨ 节
  14 条全绿）。
- **反空转**：⑨ 节自带对照 —— 把两个片段按**旧（错误）顺序**再跑一遍，若关/开两次的 hook 数**相同**即报红
  （相同就说明这条断言抓不住 #310）；且"静态 hook 数 == 3"是一条带维护说明的常数：`canvasView` 合法地
  增删 hook 时必须同步改数字与理由，不许把棘轮改松。

### README 改写：面向推广，但**一个字的事实都没放松**

- **删/改的三类劝退式表达**：① 自我否定 —— 第 50 行那句「它**不是**人类团队」（读起来像自我贬低）改成**适用性说明**（团队负责推进与验证，产品级/范围级仍由你拍板）；② 主叙事里的实现细节 —— 「质量门禁」表格里塞的 `tools/pre-execute` 接线与 `lib/artifact-ownership.js` 引用**压缩**，绕过边界**挪进「适用性与边界」**；③ **劝退式说法** —— 「仅 web profile：无浮层时命令与工件仍然可用」改成「**浮层需要 `web` profile**：其它场景 `/team` 与工件协议**照常可用**，少的只是可视化那一层」。
- **黄金位去内部化**：前 20 行那张表里的「含 156 条变异目录与多组棘轮」换成「CI 每次 push 跑全套测试」；变异目录机制、棘轮测试清单、「两种零」、「失败必须出声」**下沉**到文末新增的「**内部机制与保障范围（给贡献者与好奇者）**」。
- **新增**：「**上手：三步搞定**」（装 → 重启 → `/team` → 去哪看结果，命令与当前实际一致）；「**为什么值得装**」五条（每条都是已实现事实）；「**实测数字（带来源与条件）**」表（真机 3.5–5.8 ms / 4–13 ms / ~70×，并新增"不同负载下数字不可直接比"这一条条件）；「**现在就试**」CTA。
- **改准**：插件市场那节原文写「收录尚未提交 ⇒ 目前可能搜不到」，实际**已提交（PR #5235）待上游合并**，改成与事实一致。
- **拒绝改写**：没有把任何"计划中/未验证"写成"已有"；没有为推广新增一个数字（所有数字现查真源：测试文件 **89**、变异条目 **156**）；「作者与联系」与「为谁而做」一字未动。

### 首屏插图上的过期数字：`hero.svg` 写「80 个测试文件」，真值是 **89** —— **图不在任何棘轮范围内**

- **怎么发现的**：README 改写后去 GitHub 看**渲染效果**（面向推广的改动必须眼见）时，第一屏那张 hero 图上写着
  「**80** 测试文件（含变异目录）」，而现查真源是 **89**（`scripts["test:files"]`）。**活文档有 E/G/H 盯着，
  插图一张都没盯** ⇒ 它在**最显眼的位置**静静漂了好几版，谁也没发现。
- **改法**：图上的 `80` → **`89`**；`aria-label` 里的「80 个测试文件」同步改。顺带把会混淆的图注
  「测试文件（**含**变异目录）」改成「测试文件（**另有 156 条**变异）」—— 测试文件数与变异目录条数是**两样东西**，
  原措辞把两个数字混成了一句。
- **补棘轮（这才是重点）**：`docs-integrity.test.mjs` 新增第 ⑥ 节，把 `docs/images/*.svg` 纳入扫描，
  而且**两条路都查**：① 数字与"测试文件/变异"写在**同一段文本**里（句子、`aria-label`）；
  ② **指标块形状** —— 大号数字与紧随其后的图注被拆成两个 `<text>`（hero.svg 那三个指标正是这种形状）。
  只查 ① 的话，**只改裸数字、不动 `aria-label` 就能绕过**；只查 ② 则漏掉句子里的数字。
  规矩同本仓：**写了数字就必须对；一张都不写也允许** ⇒ 因此刻意**没有**"必须命中"的反空转
  （"没写数字"不是缺陷，把检查装成通过才是）。
- **红→绿证据**（在真实仓库上做，两条都还原后 sha256 逐字节一致 `4f14a8a77868e9f9…`）：
  · 只把**裸数字** 89 改回 80 ⇒ `✗ docs/images/hero.svg:34 指标「80」+ 图注「测试文件（另有 156 条变异）」== 实数 89`，**EXIT=1**；
  · 只把 **`aria-label`** 里的 89 改回 80 ⇒ `✗ docs/images/hero.svg:1 写的「80（测试文件）」== 实数 89`，**EXIT=1**；
  · 还原后 EXIT=0。
- **不需要发版**：`docs/` 不在 `package.json` 的 `files` 里 ⇒ 这张图**不进 npm 产物**；GitHub 上的 README
  直接读 `raw/main` 的同一份文件，所以**提交即生效**。

## 1.3.30

**主题：1.3.29 的画布在真机上"量得到坐标却看不见箭头、点头部却变成拖列宽"——四处只有装进宿主才暴露的缺陷，本版逐条修掉**。
它们**不是**样式微调：① 与 ② 让依赖箭头在真机上一次都没画出来，③ 让「编队」的成员列表**每 3 秒被清空一次**，
④ 让全屏画布的顶部被宿主的列宽手柄压住并**抢走点击**。四处都已在真机复核修后行为。

### ① 箭头被裁在 `<svg>` 的默认尺寸里

- 现象：`.etc-edges` 用 `position:absolute;inset:0`，但 **`<svg>` 是替换元素，`inset:0` 不会撑开它** ⇒ 真机算出的
  `<svg>` 尺寸是浏览器默认的 **300×150**，而容器实际是 **962×297** ⇒ 即使每一条边的坐标都量对了，也**全被裁在
  300×150 的画布之外**，一个箭头都看不见。
- 修法：给 `.etc-edges` 补 `width:100%;height:100%`（源码现为 `.etc-edges{position:absolute;inset:0;width:100%;height:100%`）。
- 修后实测：`.etc-edges` 尺寸 **962×297**。

### ② 箭头测量的 effect 依赖不足：切页签后不再重跑

- 现象：`useCanvasEdges` 旧签名的依赖只有 `[sig]`。首帧画布**不在 DOM**（面板默认停在「人」页签）⇒ `boxRef.current`
  为空、提前 return（**连 ResizeObserver 都没挂上**）；等切到「事」页签时任务集合没变 ⇒ `sig` 未变 ⇒ effect
  **不再重跑** ⇒ 真机 `.etc-edges` 的子节点数**恒为 0**。
- 修法：签名加一个"激活/可见性"依赖——`useCanvasEdges(boxRef, eg, sig, active)`，不可见时 `if (!active) return undefined`
  （不量、也不挂观察器）；并在挂载后补一次 `requestAnimationFrame` 测量（没有 rAF 的环境退回 `setTimeout 0`，cleanup 里取消）。
- 修后实测：同一 run 画出 **6 条边**（真实依赖 `T1→T2/T3/T4`、`T2→T4`、`T4→T5/T6`）。

### ③ 编队成员恒为空：每 3 秒一发的 summary 把 enrich 过的成员抹掉

- 根因（已钉死）：host 的 `snapshotRun()` **永远返回 `members`**（summary 响应里是没有 enrich 的 `{}` 桩值），而
  `members` **只在 `want('people')` 时才 enrich**；旧 `mergeStatePayload` 是"新键覆盖旧键" ⇒ **每 3 秒一发（`pollMs: 3000`）
  的 summary 把刚 enrich 出来的 6 个成员抹成空**。而「人」页签读的是 `roles`（summary 永远带）⇒ 那里照旧列 6 人
  ⇒「编队」一直显示「成员明细还在就绪中（未读出来 ≠ 没有人）」。
- 修法：`mergeStatePayload` **提为模块级**并加**派生字段保护**——负载显式带 `sections`（分段负载）且该段不含 `people` 时，
  `members`/`agents` 保留旧值；不含 `feed` 时 `feed` 保留（源码原文：
  `if (scoped && secs.indexOf('people') < 0) keepDerived(['members', 'agents'])`、
  `if (scoped && secs.indexOf('feed') < 0) keepDerived(['feed'])`）；`publishToLive` 走**同一条规则**
  （`d = mergeStatePayload(liveStore.data, d)`）。`keepDerived` 的语义是"连桩值也不留"：`prev` 里没有这个键就 `delete`
  ——**"没算过"不许冒充"是空的"**。
- **没有**改成"从 `roles` 猜成员"：那是把一次真实的合并缺陷换成一次推断。
- 修后实测：`.etc-member` **0 → 6**（Ivy / Sam / Zoe / Jack / Alex / Tina）；并做了**抗拍打采样**：连采 **24 次 ×600 ms**
  （跨 ≥4 个 summary tick），恒为 **6/6**。

### ④ 全屏视图被宿主的列宽拖拽手柄遮挡并抢点击

- 现象：`.exp-panel.exp-canvas` 原本是 `position:static` ⇒ 它自己那个 `z-index:120` **完全不生效**（静态定位元素的
  z-index 无效），而宿主的 `.wSkVaW_widthHandle`（`position:absolute;z-index:8`，**40px 宽**竖带，真机实测 **724px 高**、
  `cursor:col-resize`）仍留在原地、压在视图之上。真机 `document.elementFromPoint` 打在「编队画布」chip 中心，
  命中的是 `DIV.wSkVaW_widthHandle` ⇒ **既遮挡又劫持点击**（在那里按下会变成拖列宽）。
- 修法：`.exp-canvas` 改 `position:relative;z-index:9`（源码：`.exp-canvas{position:relative;z-index:9;width:100%;height:100%;…}`）
  ——全屏视图**取代**了对话列，其拖拽手柄在视图打开期间不该压在它上面；切回「对话」时本视图卸载、手柄自然恢复。
  **不改宿主**。

### 诚实口径：这四处只有真机暴露

- 既有画布护栏（**24 条画布断言，已入库、可复现**）与变异实测全部通过；变异实测为一次性 harness、**未入库、不可复现**，故此处不记条数。
- 但四处**全部逃过了**它们，也逃过了 `client-css-integrity` 与 **89 个文件 / 0 失败**的 `test:all`，以及离线预览器
  （`preview:canvas`）——**只有把插件装进宿主、在真实布局与真实轮询下量 DOM 才暴露**。
- 尤其 ③ 是一个"**每 3 秒把数据抹空一次**"的合并缺陷：断言看的是"某一刻的数据对不对"，而它错在**时间轴上**；
  靠看图与读代码都不一定发现。
- 同轮还改掉一处**注释撒谎**：`canvasFormation` 的 doc block 原写「`lead.label` 返回 `null`」，与实现不符——它实际返回
  **ASCII 契约值 `'team-lead'`**（不是 `null`，也不是人名），来源语义由 `lead.badges`（`长` + `本会话`）如实标出。
  本轮按真实行为改为如实描述（本仓纪律：注释不许撒谎）。

### 工具与证据

- `client.js` 本轮 **+114 / −34**，工作树 md5 `ed1ebd27bae71577d81f26cdb6084aad`。
- `npm run test:all`（官方 runner `scripts/run-tests.mjs`）：**89 个文件 / 0 失败**；本轮新增 **20 条护栏**
  （12 条覆盖 `mergeStatePayload` 的派生字段保护与 `useCanvasEdges` 接线、8 条覆盖两处 CSS）。**诚实边界**：
  其中 `useCanvasEdges` 那 4 条是**源码文本棘轮**（只能证明"接线被改回去会红"，证明不了运行期行为）；
  运行期那半的证据是真机实测（见上）。测试文件数**仍为 89**（未新增测试文件）。
- 真机复现用的临时脚本放在 `/tmp`，**未入库、不可复现** ⇒ **不作为证据**（本仓规矩）。

## 1.3.29

**主题：把「专家团 → 事 → 团队视图」的默认视图从「任务依赖图」换成一张新画布——「编队画布」**：
上半部画**编队**，下半部是**按 `dependsOn` 分层的共享任务列表**。旧视图**没有删**：`dagSvg` 降为同一行的
次级开关「紧凑图」（live 投影下仍显示「按角色分组」），「任务人员流转」原样保留。

### 这是什么（编队 + 共享任务列表）

- 上半部「编队」：队长居中置顶（内联 SVG 徽章），成员在下带状态行与状态色进度条，虚线总线 + 每成员一条落线 +「指派」胶囊。
- 下半部「共享任务列表」：按 `dependsOn` **最长路径分层**、左→右排列成列；层标题由 `canvasLayerTitle` 逐字给出：
  - 首层（第 0 层）：`无依赖 · 可立即领`（不叫「第 1 层」，以免让人以为还有第 0 层）；
  - 中间层：`第 N 层`（从 `第 2 层` 起）；
  - 末层且确实有依赖：`收尾`。
- 任务卡含 `#id`、上报状态胶囊、标题、拥有者、依赖 chips、「起点」标注、状态驱动进度条；列头右侧是 `已完成/总数`
  计数（真实 done/total，不是估算）。
- 列间的**虚线依赖箭头按真实 DOM 测量定位**（`.etc-cols` 相对坐标）；上游已完成时改用实线样式，图例写「依赖已满足」，否则为 warn 虚线。

### 诚实口径：不是 Claude Code 的同款分层视图

- 这套「按依赖分层 + 编队」的**视图形态是本插件自研的**，**不是** Claude Code 的移植或同款。分层视图是本插件的
  **自研口径**：Claude Code 的共享任务列表**没有**按依赖分层的视图（本插件只对齐它的任务/依赖/认领语义，
  不声称同款）。页面上也印了这行小字：`分层由本插件按 dependsOn 推导（Claude Code 无此视图）`。
- 语义对齐 Claude Code 的部分：Claude Code 的共享任务列表**存储态只有三个**（`pending/in_progress/completed`）；本画布里的
  **「受阻」是派生展示态（依赖未满足），不是存储状态**（源码注释原文：「派生受阻：该任务**已存在但未完成**的依赖 id 列表」）。
  卡片上的**上报状态胶囊与派生受阻行并存，派生态绝不覆盖上报态**——源码里写明理由：胶囊是上报的事实，「受阻」是我们推的，
  用推导结论覆盖上报事实，用户就再也分不清「任务自己报了受阻」和「我们算出它现在动不了」。
- **绝不推断完成**：官方明写任务状态会滞后；本画布只显示被上报的状态。源码注释原文：「"绝不推断完成"：satisfied 只认上报的
  completed/done」，即 `satisfied = (status === 'completed' || status === 'done')`。

### 四种降级态

1. `TASKS.json` 为空、服务端回退 `tasksLive`（**完全没有 `dependsOn`**）⇒ **不分层**，只出一列 `依赖关系未知`，并给明确横幅：
   原文含「依赖关系无从得知」。
2. 依赖成环 ⇒ 单独一列 `成环 · 无法分层`（Kahn 剥离不掉的进 `cycles`，**不死循环、不塞进某层**），列注写明「这 N 个任务的依赖
   互相成环，无法分层」，页脚另报 `⚠ 依赖成环 #… （单独成列，层号对它们无意义）`。
3. 依赖指向不存在的任务 ⇒ 记进 `unknownDeps` 并在列表上方如实报数：`⚠ N 条依赖指向不存在的任务：`（**不静默删**）。
4. 同层/反向边 ⇒ **跳过不画但计数**，页脚原文：`⚠ N 条依赖同层或反向：只计数不画线（硬画会暗示错误的先后）`。
   （**实测**：在当前最长路径分层下该分支不可达 ⇒ 该计数恒为 0、页脚告警不会出现；源码保留它是"只画跨层边"口径的显式表达，
   并被一条邻接不变量断言钉住。）

### 顺带修掉：`--etv-*` 浅色值缺失

`--etv-*` 这一族私有 CSS 变量**此前浅色值从未定义**（只有 `@media (prefers-color-scheme:dark)` 覆写），却被无 fallback 使用
（`--etv-idle/line/gap/card-min/…`，如 `.etv-card{border:1.4px solid var(--etv-idle)}`、`.etv-rail-i{background:var(--etv-line)}`）
⇒ **浅色下边框/导轨/间距整条失效**。本次在 `.exp-panel,.exp-canvas` 上、**与深色同一选择器**补上浅色值。

### 工具与证据

- `client.js` 是唯一客户端文件，**无构建步骤**。
- 新增 `scripts/preview-canvas.mjs` + `npm run preview:canvas` 离线预览器：可用**真实** `/state` 负载或内置 fixture 渲染独立 HTML
  供截图核对，缺函数时优雅报错退出；`browser-screenshots/` **不在**发布 `files` 里。
- 新增客户端纯函数 `canvasLayers / canvasBlockedBy / canvasLayerTitle / canvasColumns / canvasFormation / canvasEdges /
  roleAvatarColor / roleAvatarSvg`，均写成**工厂作用域 `function` 声明**（本仓测试按函数名从源码抽取）。
- `npm run test:all`（官方 runner `scripts/run-tests.mjs`）：**89 个文件 / 0 失败**；新增 24 条画布断言，测试文件数**仍为 89**（未新增测试文件）。

### 文档

- `README.md` / `README.en.md` 新增「作者与联系 / Author & contact」一节：作者微信二维码
  `docs/images/author-wechat.jpg`，**并加一行文字微信号 `ppppue`**，中英各一份（内容等价），放在
  `## License` 之前。**纯文档改动**：`docs/` **不在** `package.json` 的 `files` 里 ⇒ **不进 npm 产物**，
  只影响 GitHub 上的 README 展示。
- **为什么图和文字都留**：个人微信二维码会被微信轮换、**会过期**，而**微信号不变** ⇒ 文字那一行才是**耐久
  渠道**。因此文案里**不写**"二维码永久有效/长期有效"这类话，也不把微信号写成排他渠道（仓库 issue 同样可用）。
- 二维码是**字节拷贝**（未重新编码）：888×1131 JPEG / 97,434 字节，与源文件 `cmp` 与 sha256 均一致。
- 图片用**绝对 raw URL** 引用（与 README 里既有 9 张图一致），**不用相对路径**：README 会进 npm 产物而
  `docs/` 不进 ⇒ 相对路径在 npm 页面上会裂图。

## 1.3.28

**主题：1.3.26/1.3.27 声称"冷启动时会如实标 `warming:['subs']`"——独立验收在 222 个样本 / 三个场景里
一次都没观测到。这一版修掉**判据**（说明它以什么为准）并补上**能真红**的断言，同时把那条窗口有多窄
量出来。**按本仓纪律不改已发布的 1.3.25/1.3.26/1.3.27 条目。

### 独立验收的实测：那条标记在真实场景里**从未出现**

三个场景（临时实例 + 真实语料，从第一个可连接毫秒起每 50–100 ms 探测）：

| 场景 | 观测 |
|---|---|
| 冷启动（`members:13`，两次独立运行一致） | `t≈6.7s`：`warming:['wf']` / `subsPending:13` / `agents:0` / `degraded:true(subs:deadline)`；**紧随其后三发**（t≈8.2/9.7/11.1 s）只剩 `subsPending:13`，**既无 `warming:['subs']` 也无 `degraded`**；`t≈12.5s` 就绪（`agents:95`） |
| 只有一个成员、且它的行**永远解析不出来** | **200 个样本 / 约 37 s** 全程 `agents:0 / subsPending:1 / members:1`，**连 `warming:['wf']` 都没有**，`degraded` 只在第一发出现后清零 ⇒ **一个长期为空的列表，一次都没被标成"还没就绪"** |
| 反向（真没有成员） | 不应挂 `warming:['subs']`（这一条本来就对，本次继续用断言守住） |

⇒ 实测窗口：**首个可连接响应在 spawn 后 6.7–7.8 s，"未就绪"窗口 ≤ 约 5.8 s**。这也解释了为什么
"手快抓一发"基本抓不到它，**必须自动化采样**（派工方两次真机重启都没抢到，是准备不足而非实现问题）。

### 根因：判据挂在**生产者走了哪条支路**，而不是**消费者看到的事实**

旧判据要求 `SUB_ROWS_MEMO.get(root)` **存在** 且 `provisional === true`，而 `provisional` **只由预热
路径**在"枚举返回 0 行 **且** `expectRows` 为真"时写入。于是三种真实情形全都标不出来：

1. **预热还在飞**（备忘压根不存在）—— 冷启动首轮就是这个；
2. **预热返回了别的行**（备忘写的是 `provisional:false`）—— 上面第三个场景就是这个；
3. 该成员的行**永远解析不出来**（同上，且没有 120 s 兜底可言）。

而消费者侧的事实只有一件：**在册成员非空、却一个都没被覆盖**。三种原因在面板上是**同一个事实**，
不该由生产者走了哪条支路来决定标不标。

### 改法

- **判据只看消费者侧**：`ids.length > 0 && !covered` ⇒ 置位 `notReady`（⇒ `warming:['subs']`），
  **不依赖行备忘**是否写过、写的是什么。
- **起算点独立**：新增 `SUB_UNCOVERED_SINCE`（`root -> ms`，第一次发现"有人在册却一个都没覆盖"的时刻），
  限时的起算不再借用 `memo.provisionalSince`。
- **上限照旧**：`SUBS_NOT_READY_MAX_MS`(120 s) 到点收回，交给 `subsPending` 如实表达"明细拿不到"
  —— 否则它自己就变成一盏常亮灯。
- **两个方向都守住**：① 在册成员为空（这个 run 真没有成员）⇒ **绝不**置位；② 一旦覆盖上 ⇒ **起算点清掉**
  （下次再出现重新计时，不许粘住）。这条在测试里是独立断言。
- **判据写进注释**："期待有成员"以**在册成员 id（`memberAgentIds` 过滤 `isAgentIdLike` 后）非空**为准。

### 证据（可复跑）

- **旧码（`9e0832f`）+ 新测试** ⇒ `state-bounded` **7 项红、逐条报红、无崩溃**（`⑩①`/`⑩②`/`⑩③` 全是
  `notReady=false`；另两条是超时机制与源码接线棘轮）。新码 **0 红**。
  红跑不再崩溃：测试用局部别名 + 空 Map 兜底，因为旧码根本不导出 `SUB_UNCOVERED_SINCE`
  （本仓纪律：**崩溃不算体面地红**）。
- **变异账本两半互补**：`M156`（把"该亮时必须亮"那道判据改回依赖备忘）与**重写后的** `M149`
  （去掉 120 s 上限 ⇒ 变成常亮灯），各自被抓住；目录 **155 → 156**，5 处文档计数同步。
  （`M149` 原先是咬旧形状的"不标记"那一半；判据改动后它命中 0 次，**目录测试当场报出来** ——
  这正是那条测试的用处。两条互补，不是删一条覆盖。）

### 修完判据还不够：**归属权**才是第二半（只靠单测发现不了）

判据改对之后，**临时实例上的真实冷启动依然不亮**。定位到的是另一个问题：同一个请求里
`listSubagentStatusBySession` 会被调**两次** —— 归属会话拿不到人时会「退回请求会话」再调一次。
而旧写法在**每次调用开头**复位 `notReady` ⇒ 第二次调用（它的 `root` 往往是空串、整个判据分支
压根进不去）把第一次刚立的事实**原样抹掉**。

⇒ 改法：**该函数只负责置位、不复位**；复位权归**每请求一次**的调用点（`SUB_HEADER_STATS.cut = ''`
那一处），另加一条防假阳性：退路那一轮若真的拿到了覆盖在册 id 的行 ⇒ 这一发**不许**再说"还没就绪"。
接线也用断言钉住了（复位必须在调用点、函数内不许再出现"每次调用开头复位"）。

**为什么单测发现不了**：单测直接调那个函数，天然"一次调用 = 一次请求"；而真实请求里它是**两次**。
这条只能靠端到端观测发现 —— 也正是它让"222 个样本一次都没亮"与"判据明明改对了"这两件事同时成立。

### 临时实例端到端实测（本轮唯一直接证据）

`DSH_HOME` 指向临时目录 + 把 run 目录复制到 `/tmp` 当工作区 + 插件软链到工作副本，从启动瞬间每 ~50 ms 探测：

```
t≈7.35s  {"warming":["subs","wf"],"subsPending":13,"agents":0,"members":13,"degraded":null}
t≈7.85s  {"warming":["roles"],     "subsPending":0, "agents":95,"members":13,"degraded":null}
```

⇒ **首轮如实标"还没就绪"**（在册 13 人、一行都没拿到），**~0.5 s 后自己收回**（`subsPending:0`、
`agents:95`）。反向场景（把 run 的 `members` 清空 ⇒ 在册 id 为空）实测**不挂** `warming:['subs']`。

### 顺带：`preset-lay` 里那个字段名会被读偏

全新 `DSH_HOME` 上铺盘成功时，状态里 `outcome:'succeeded'` 与 `missing:['agent.cordis.yml','preset.yml']`
**并列**出现（后者是**铺设前**的分类快照），极易被读成"成功了但文件缺"（独立验收就是这么被读偏的）。
⇒ 改名 **`missingBeforeLay`**（与 1.3.27 把 `version` 改成 `pluginVersion` 同一类修法），
并把"不许再出现裸 `missing`"写成测试断言。

### 未验边界（不粉饰）

- **真机上没观测到**（两次重启窗口都错过，是我的准备问题）；上面所有数字来自**临时实例**。
- 第三个场景（成员行永远解析不出来）里，**120 s 之后**的界面表现（收回后由 `subsPending` 表达）
  只有单测覆盖，**没有真机/长时观测**。
- 真机上"确实没有成员的 run"没构造出来，反向只由单测覆盖。
- **临时实例与真实 sessions 库**（独立验收报告，**本次发版未复核该判定**）：验证者原本以为把真实
  `sessions` **只读软链**进临时 `DSH_HOME` 是安全的，却观察到 `--…php-liangge--` 下新增了两个会话目录
  （实测该目录里最近两条为 `14:48` 与 `15:02`）。它给出的判定是"**不是临时实例所为**"，但同时声明
  **无法证明这个否定**。⇒ 结论：**下次应复制 sessions 而不是软链**，别把"软链"当成"只读"的同义词。
- **"在册 id"与响应里的 `members` 不是同一个东西**（独立验收报告，**只记现象、暂不定性为缺陷**）：
  反向场景里清空 run 的 `members` 后，响应**仍显示 `members:13`**（来自名册），而本轮判据依据的是
  "**在册成员 id**（`memberAgentIds` 过滤后）"。两者同屏出现却语义不同，容易被读成矛盾 —— 记在这里，
  等下一次有人真正需要区分它们时再定性质。

## 1.3.27

**主题：修两处"状态展示不可信"的缺陷** —— ① **铺盘失败却显示「已铺设」**（把失败说成成功）；
② **skill 走运行时注册（正常情形）却常亮「铺设状态未知」**（把正常说成未知）。
两处都**不影响数据安全**，坏的是**界面可信度** —— 与这几天一直在修的是同一类：**界面说得比事实满 / 说不清**。

### ① 铺盘失败被渲染成「已铺设」

**代码级证据**：
- 失败路径 `lib/command.js` 记的是 `{ ...plan, action:'lay', reason:'lay-failed:'+msg, … }` —— **展开 `plan` 沿用了它的 `state`**（`state` 不被覆盖）；
- 判据 `lib/preset-lay.js` 的 `describeLayOutcome` 只做 `if (state==='ours' || state==='absent') { if (rec.action==='lay') return ok '已铺设 '+version }` —— **完全不看 `reason`**；
⇒ **一次"试图铺但失败"被渲染成 `ok` 级「已铺设 1.3.26」**；而 `state:'absent'` + `action:'lay'` **只可能来自 catch** ⇒ **首次铺设失败也一样**。唯一线索 `lay-failed:` **永远不被 display 读取**。

**改法**：由**写入点给出显式结果** `outcome: 'planned'|'succeeded'|'failed'|'skipped'`（新常量 `LAY_OUTCOMES`），`describeLayOutcome` **只认结果、不再由 `action` 反推**；并兼容旧记录（`reason` 以 `lay-failed:` 开头同样判失败）。
话术改成 **「上次铺设：…（截至 <ISO>）」** —— 这些字段是**记录时刻的快照、不是实时**（实测连打 3 次 `GET /plugins/dsh-expert-team/preset-lay`，`at` 恒为同一值：路由直接返回模块级 `STATUS`、**不重算**），所以人话里必须能看出"截至某时刻"。

**顺带修掉字段名歧义**：`version` → **`pluginVersion`**。它指"**本条记录针对的插件版本**"，**不是盘上戳的版本**（反证：跳过用户定制/半成品那条路径记的是空串）。消费者只有 `client.js` 两处（已同步，并把「当前版本」改成「本插件版本」）与测试一处示例。

**证据（可复跑）**：
- 旧码（`06efcda`）+ 新测试 ⇒ `bootstrap.test.mjs` **EXIT=1 / 12 项红**，**逐条报红**（不是崩溃），首条即 `① outcome=failed ⇒ bad 级 — ok | 已铺设`；
- 新码 ⇒ **EXIT=0**；
- 新增变异 **M153**（把失败判定整条关掉）⇒ **被抓住**。

### ② skill 的「铺设状态未知」是一盏**不会自己灭**的灯

**代码级证据**：`lib/command.js` 的 `ensureSkillInstalled()` 在 `RUNTIME_SKILL_REGISTERED` 为真时**直接 return、根本不调 `layInstalledAsset`** ⇒ `recordLayOutcome('skill', …)` **永不被调用** ⇒ `STATUS.skill` 恒 `null` ⇒ 落到默认 warn「铺设状态未知」。而这条知识**本来就在代码里**（`relayInstalledAssets` 会 push `skipped:'runtime-registered'`），只是**从未记进状态**。

**改法**：① 该分支**如实记录** `{state:'absent', action:'skip-fresh', outcome:'skipped', reason:'runtime-registered', pluginVersion}`（新函数 `skillRuntimeRegisteredRecord`，单列以便单独断言）；② **纵深防御**：路由把"运行时已注册"这个事实交给 `presetLayStatus({runtimeSkillRegistered})` —— **即使写入点将来漏了**，界面也不该显示"未知"，因为那是**已知的正常**。
**判据（两个方向都钉住）**：正常情形**不许常亮 warn**；**真判不出来时仍必须说"未知"**（测试同时断言"无事实时"仍是 warn+未知 —— **不许为了消灯把未知说成正常**）。
新增变异 **M154**（删掉那行记录 ⇒ 接线断言红）、**M155**（关掉兜底 ⇒ 行为断言红）。变异目录 **152 → 155**，5 处文档计数同步。

### ③ 顺带修掉一处**测试竞态**（1.3.27 第一次 CI 实测暴露，只在 Node 20.x 上红）

第一次 CI（run `35056233740`）**只有 Node 20.x 红**：`bootstrap.test.mjs` 的 §⑨.1 报
`ENOENT ... .agent-presets/expert-team/.expert-team-version`。CI 日志给出了**确切机制**：

```
✗ 前置：清单也不存在（否则"完成信号"是上一轮的台账 ⇒ 竞态/假绿）
✓ apply() 之后铺盘**真的做完**（清单已登记 preset） — waited=1ms
✗ apply() 之后 preset 已在位
| [expert-team] ... 已存在但内容**不完整/归属判不出来**（entries-missing；缺 preset.yml）⇒ 未覆盖
```

⇒ 上一轮（前面几段的 fire-and-forget 铺设）在测试 `rm` 掉清单之后**又把清单写了回来**，于是"完成信号"
（清单里有 preset）**立刻为真**（`waited=1ms`）⇒ 测试在这一轮铺盘完成前就往下走 ⇒ 目标目录尚未出现 ⇒ ENOENT。
**上一轮把信号从"文件出现"改成"清单里有 preset"只解决了一半** —— 清单本身是会被上一轮重写的。

**改法**：① 前置先**等上一轮安静**（心跳用**进程内**的 `presetLayStatus().preset.at`：它是本进程写下的、
不会被外部重写；连续 120 ms 没有新记录才算安静），**然后**才清目录与清单；② ⑨.1/⑨.2 的完成信号改成
**本轮自己的记录**（`at >= t0` 且 `outcome === 'succeeded'`，`t0` 取在 `apply()` 之前）—— 旧台账再也无法
冒充本轮完成；清单断言降级为**附加**信号。

**未验边界**：**没能在本地复现**这个竞态（连跑 12 次 + 高负载并发压测全绿），所以这是**由 CI 日志定位、
按机制加固**的确定性修复，**不是**"复现后修好"。

### 未验边界（不粉饰）
- **没有真机复现"真实铺设失败"**（要制造磁盘/权限故障并重启宿主）：本轮是**确定性修复 + 单测/变异证据**，**不是**"复现了线上故障"。
- 上一条 ⑤ 是**源码级接线断言**（**不是**运行期行为断言）：它挡的是"将来有人把那行 `recordLayOutcome` 删掉"。引用时别当行为证据读。
- 修 `presetLayStatus` 兜底时我**先踩了一个自己造的崩**（生成的兜底记录缺 `missing` 数组 ⇒ 快照函数 `rec.missing.slice()` 抛 TypeError），被新测试当场抓到，已修（`one()` 对缺失字段健壮 + 生成器补齐形状）。

## 1.3.26

**主题：把 1.3.25 条目里三处"声称改过、实际没改到 / 数字口径没交代"如实补上。**
按本仓纪律（`CHANGELOG` 是历史记录、**写的就是当时的值**），**已发布的 1.3.25 条目一个字不改**，更正写在这里。

### 更正一：README 那两行**声称改了、实际没改**

1.3.25 的条目写"README 里那句过期的「11 条浮层路由」改成**不写数字**的「全部浮层路由」"。
**实际那两行根本没有被改动** —— 发版后核对时它们仍是：

- `README.md:347`：`lib/command.js  /team 命令：… + 11 条浮层路由`
- `README.en.md:391`：`lib/command.js  /team command: … + 11 overlay routes`

（一处容易误判的地方：「全部浮层路由」这个短语**确实存在**于 `README.md:400` —— 但那是**另一句**、讲本机来源守卫覆盖范围的那句，**不是** `:347` 的替代品。所以"短语在文件里搜得到"**不能**当作"那句话被改过"的证据；这是本仓"字符串匹配 ≠ 证据"那条教训的又一次实例。）

本版把 `:347` / `:391` 改成**不写数字**的措辞：数字会漂，措辞不会。

### 更正二：截图 alt / 图注里的设置项数**过期未随本版更新**

同一轮通读还发现 `README.md:133` / `:135` 与 `README.en.md:147` / `:149` 的截图 alt 文本与图注写的是「**18 个设置项**」/「**18 settings**」，而单一真源（`lib/settings.js` 的 `SETTINGS_SPEC`，由 `settings.test.mjs` 断言共 **19** 项）在本版已是 **19**（1.3.25 新增 `display.subagentListNewestFirst`）。
⇒ 四处一并改为 **19**。**截图图片本身未重拍**：图里渲染的仍是旧界面，本次只让 alt 文本与图注和真实数量对齐；重拍截图不在本次范围。

### 更正三：权限归一化的数字混用了两个口径

1.3.25 的条目写"把 `package.json` 的 `files` 覆盖到的**全部 60 个待发布文件归一化为 0644**"。这句把两个不同的口径写成了同一个数字：

- **权限棘轮的扫描范围**（`docs-integrity.test.mjs` 第 ⑤ 节）= `files` 覆盖的文件 **+ `package.json` + `README.md`**。静态点数：`lib` **29** + `skills` **23** + `presets` **2** + `client.js` + `cordis.patch.yml` + `LICENSE` + `README.en.md` + `CHANGELOG.md` = **59**，再加 `package.json`、`README.md`（后两者不写在 `files` 里，但 npm 会自动打进包，所以棘轮必须一起扫）= **61**。
- **tarball 里的文件条数**是**另一个数**（1.3.24 的 tarball 曾实测 `fileCount = 60`；当时 `lib` 只有 28 个文件，`lib/subagent-order.js` 尚未加入）。

⇒ 60 既不等于本版的棘轮范围（61），也没交代它指的是哪个口径。**本是"待实测"的一条，已实测完毕**：
`npm pack` 两段式解包后 `tar -tzf <tgz> | grep -v '/$' | wc -l` = **61**，且与权限棘轮扫描的 **61** 个文件**逐名比对完全相同**（`ONLY IN TARBALL` 与 `ONLY IN RATCHET` 均为空）⇒ **本版两个口径都是 61**：`lib 29 + skills 23 + presets 2 + 根 7（client.js / cordis.patch.yml / LICENSE / README.en.md / CHANGELOG.md / package.json / README.md）= 61`。**60 是 1.3.24 时期的 tarball 条数**（当时 `lib` 28 个文件），它被误当成了 1.3.25 的数字。

### 更正四：图注 / alt 的设置项数**改为不写数字**（口径变更留痕）

上一节 `更正二` 把 `README.md:133` / `:135` 与 `README.en.md:147` / `:149` 的「18 个设置项」/「18 settings」
**改成了 19**，而**截图未重拍** ⇒ 图里渲染的仍是旧界面。**"改成当前数字"只是把矛盾推迟到下一版**：
设置项每加一个，文本与图片就又要对不上一次，而重拍截图不在每次改动的范围内。

**本版把这四处改为不写数字**（`全部设置项` / `all settings`）：**不写数字，就不会与任何版本的截图矛盾** ——
这是唯一不依赖重拍截图的写法。数值真源仍在 `lib/settings.js` 的 `SETTINGS_SPEC`（由 `settings.test.mjs` 断言），
需要数字的地方去那里取，而不是抄进图注。
（口径变化留痕：1.3.25 的 `更正二` 选了"改成 19"，本版改为"不写数字"；按本仓纪律，**已发布的 1.3.25 条目不改**。）

### 更正五：`rename` 的那两个数字**既过期、又本质上不可固定**

三处**互相矛盾**、且**没有棘轮盯着**：

- `README.md:365`：`# fork 后改名：自动同步 13 个文件里 4 种包名写法`
- `README.en.md:410`：`# after forking: syncs 4 package-name spellings across 13 files`
- `scripts/rename-package.mjs:4`（注释）：`散落在 14 个文件里的三种书写形状`

**实测**（`node scripts/rename-package.mjs <目标名>` 预演，**不写盘**；`--check` 只报占位残留，**算不出这两个数**）：

| 目标名 | 命中文件 | 命中处数 | 出现的写法 |
|---|---|---|---|
| `@acme/my-plugin`（带 scope） | **15** | 44 | **4 种**（literal / escaped / segments-sq / scope-sq） |
| `acme-plugin`（无 scope） | **15** | 43 | **3 种**（`scope-sq` 在新名无 scope 时被 `rulesFor` 丢弃） |

⇒ 文件数**是 15，不是 13 也不是 14**；而"几种写法"**随目标名而变**（规则由「旧名 → 新名」派生并按 `from !== to` 过滤）
⇒ 这两个数字**本质上不可固定**，写成固定值必然漂。

故三处一并改为**不写数字**，并在脚本注释里写明"**要数字就跑一次预演**"—— **脚本自身的预演输出就是唯一真源**
（它逐文件列出命中处与写法，不需要任何人抄一遍）。

### 更正六：设置页截图**已重拍**（结清 `更正二` / `更正四` 里那条"图里仍是旧界面"）

`更正二` / `更正四` 当时都记着同一件事：**截图未重拍**，图里渲染的仍是旧界面 —— 所以那两轮只让 alt 文本与
图注先跟真实数量对齐、随后干脆改成不写数字。本版把图**重拍了**：**图与文字的矛盾从根上结清**，而图注
**仍然保持不写数字** —— 本仓的结论没变（见 `更正四`）：**不写数字，就不会与任何版本的截图矛盾**，
重拍只是让"当下这一张"也是对的，不是把数字请回图注的理由。

**这张图是真是假，是怎么核的**（不是"换了个文件"就算数）：

- 实测 **PNG 1280×800 / 218,814 字节**（上一版 218,291 字节），`docs/images/settings.png` 在 git 里
  显示为**已修改**，且模式是 `0644`；
- **看图内容**（逐字核对过渲染结果）：取景停在「显示 · 面板与浮层」分组及其下一屏，**包含 1.3.25 新增的
  `display.subagentListNewestFirst`**（勾选态）与它的**如实披露文案**（"只改展示顺序；……服务端
  `listChildren` 的契约（按 `createdAt` 升序）保持不变……宿主结构不匹配时自动退回宿主默认顺序（最旧在上），
  并在设置页如实显示「未生效」"），并带出底部的**「子代理列表顺序 · 已生效」状态行** ——
  即这次新能力那条"**装了没生效必须说出来**"。

**它对发布产物没有任何影响**：`package.json` 的 `files` **不含 `docs`** ⇒ 这张图**不进 npm tarball**，
只影响 GitHub 上 README 的展示。**因此不需要发版**：本节与其余五条更正一起，等下一个**有实质改动**的版本
升号时才随产物出去（现在 `npm publish` 会因版本已存在而失败 —— 那是安全方向）。

（一处**不再追逐**的历史数字：`CHANGELOG.md:1129`（`## 1.3.6` 条目）对这张图的描述仍写「18 项」。
它描述的是**当时的**界面，按本仓纪律**不改历史条目**，故在此留痕，而不是回头去改。）

### 变异账本补齐：1.3.20–1.3.25 的九条承重断言入库（`M141`–`M149`）

变异目录是本仓"**护栏到底有没有牙**"的正式账本，但 1.3.20 以来新增的一批承重断言**一条变异都没有** ——
每个 fork 都以"要同步 `EXPECTED_CATALOG_SIZE` 并牵动文档数字棘轮、超出本次范围"为由跳过。本版专门做它。

- **九条**：子代理列表反转（`M141`）、包装函数**不得转发 `this`**（`M142`）、
  「历史失败 ≠ 当前故障」的恢复统计（`M143`）、宿主状态文件 **0600**（`M144`）、
  写路径**校验必须拦**（`M145`）、回执**不得回显提交原值**（`M146`）、
  1.3.22 那个"**期限在延迟之前算**"的零读回归（`M147`）、
  「按设计的上限」**不得塞回 `degraded`**（`M148`）、冷启动 `notReady` 不得缺席（`M149`）。
- `EXPECTED_CATALOG_SIZE` **140 → 149**（本版后续又各补一条：A 线的 `M150`、preset 铺设的 `M151` / `M152`
  —— 见下文各自小节）⇒ **发版时真值 152**；三条都没漏掉同步 `README.md` / `README.en.md` / `llms.txt` 里那 5 处计数
  （数字棘轮盯着，改错就跑不过）。
- **每条都在真实仓库上实测**：基线绿 → 注入 → 目标测试**红**（红在哪条断言都记进了条目的 `why`）→
  **逐字节还原后 sha256 一致** → 再跑绿。官方运行器复核：`node scripts/mutate.mjs --only M141,…,M149`
  ⇒ **9 个变异体 9 个被抓住**。
- **`M142` 的不对称**（值得单独记）：变异下**代理形态**那条断言**仍然通过**（代理的 shadow method
  本就以裸实例调用），真正有牙的是**直接调用**那两条 —— 若有人只留代理那条，这道护栏就是摆设。

### `bootstrap.test.mjs` ⑨：把"猜一个时长"换成"等真实完成信号"（**未被证明是那个偶发的解药**）

- **现象**：`npm run test:all` 里**连续两次**红在 ⑨「再次加载 ⇒ preset 又铺回来了」，
  而**单独跑 5 次全绿**、干净副本全量跑也绿。
- 失败那两次的日志里出现 `$DSH_HOME/.agent-presets/expert-team 已存在且不是本插件所铺，未覆盖（用户的定制优先）`
  ⇒ 那一轮 `apply()` 走的是"把它当用户的定制、不覆盖"的分支。
- **旧实现**固定 `setTimeout(r, 100)` 后**只检查文件在不在**。preset 铺盘是 fire-and-forget：
  **"文件出现"不等于"整轮做完"**，而 `recordInstalled()`（写清单）发生在**整目录拷贝 + 版本戳之后**
  ⇒ 现在改成等**清单里出现 preset**（真实完成信号），并在失败时报出实际等待时长。
- **诚实边界**：这个偶发**我没能复现** —— CPU 负载（10 个忙进程）与 I/O 负载（整包 rsync 循环）下，
  新旧各 3 次**全部绿**，实测铺盘约 **26 ms**。所以本改动是**确定性加固**（去掉一个猜出来的 sleep），
  **不是**"已修复某偶发"的证据。若它再现，日志里的 `waited=` 会直接区分「还没铺完」与「根本没铺」。

### 顺带记录一个**未修**的产品观察（不在本次范围）

若 preset / skill 的铺盘被**中途打断**（进程被杀、磁盘满），`$DSH_HOME/.agent-presets/expert-team`
会留下一个**没有登记、没有版本戳的半成品目录**；此后每次 `apply()` 都会把它当成"用户的定制"，
**永不覆盖**，只打一行 warn。⇒ **一次中断可能让 preset 再也铺不上，而只有一行日志。**
这条我**没有改**（它涉及"用户定制优先"的语义，是需要确认的产品决策，不是随手能改的），如实记录在此。

### A 线：「已恢复」的证据必须**同类**（1.3.25 的"结论对、但证据撑不起结论"）

**症状（真机）**：面板显示「历史 · 已恢复」，可那次失败是 **`retain_failed`（写 memories）**，
而支撑它的 `lastSuccessEvent` 却是 **`inject_ok`（读路径）**。**结论碰巧是对的**（其后确实有 `retain_ok`），
但**读者无法从响应判断"写入"是否恢复** —— 这仍是"界面在说它拿不出证据的话"，只是这次犯在**证据归类**上。

**根因（两处，都是"归类"而不是"算术"）**：

- `sinceFailure.successes` 是个**混合计数**：只把 `inject_empty` 分流出去，**其余一切无 error 的记录都算成功**
  ⇒ `inject_ok`（读路径）、`session_start` / `pages_ok`（生命周期）、
  `reflect_deferred_new_bank`（**被推迟，根本没干活**）全被算成"成功"；
- 客户端据此判 `successes > 0` ⇒ 任何一类成功都能把**写路径**的失败降级成"已恢复"。

**改法（三个承载位）**：

1. **按类分开计数**：`sinceFailure.byKind`（`write` / `read` / `reflect` / `lifecycle` / `unknown`）＋
   `sinceFailure.byOperation`（`retain` / `pages` / `inject` / `reflect` / …，**按端点**分开 —— 那次 WAF 403
   就出在 `/pages` 上，把 `pages_ok` 与 `retain_ok` 混成一类会让"写入恢复了"这句话失真）。
   `ok`（`_ok` 结尾）与 `neutral`（只是发生了，例如 `session_start`、`*_deferred_*`）**分列** ——
   **"被推迟"不许记成功**；`emptyRecalls`（召回为空）既不算成功也不算失败，单独计数。
2. **判据只认同类证据**：`sinceFailure.recovered` **= 其后存在与那次失败 `op` 相同、且以 `_ok` 结尾的记录**，
   并在 `recoveredBasis` 里说明依据；`sameKind` 给出该类的次数与最近一次时间/耗时。
   `lastFailure` 自己也带上 `op` / `kind`（判"同类"的前提）。
3. **客户端**：`recovered === true` 才走中性的「历史 · 已恢复」，且**说清是哪一类**成功
   （"此后已有 N 次同类成功"）；**没有同类成功**时明说"**不能据此说它已恢复**"，并把其它类别的计数
   （读路径 / 生命周期 / 召回为空）摆出来**同时声明它们不构成证据**；**拿不到证据时明说"无法判定"** ——
   **证据不足时一律不许出现「已恢复」**。

**顺带统一了两处自相矛盾的说明**（"注释撒谎与代码撒谎是同一类问题"）：

- 旧注释写「成功 = **非失败**记录（**含** `inject_empty`）」，而代码**恰恰把 `inject_empty` 排除**；
- 旧注释写「已按路径分开计数」，而代码把其余一切无 error 记录都并进一个 `successes`。

**失败的定义也收紧成一条**：**失败 = 带非空 `error` 的记录**（不再对事件名做例外）。
依据：宿主插件里 `inject_empty` 的**全部**发射点都不带 `error`（`dist/dsh.js:18150`、
`dist/kilo.js:30551`、`dist/opencode2.js:30542` …，形如 `diag(h, "inject_empty", {session})`）
⇒ "召回到空"天然不是失败；反过来，**若它哪天带着 error 出现，那它就是失败**，
不许被当成"一次良性的空召回"吞掉（那正是"两种零混成一个"）。

**77 vs 78 的差额：查了，但**未复现****。同一瞬间用 `scanDiag` 与手写统计对齐 ⇒ **82 / 82 完全一致**；
且这条路 **没有任何缓存**（路由每请求现算）。所以差额最可能是**两次读取的时刻不同**（诊断日志一直在追加），
**不是**计数 off-by-one。**我不把它记成"已修复的 bug"**，因为它没被复现。

**两处口径也一并说清**（都在实现里，此前没写进本节；写文档的第 2 条规矩要求它们必须被交代）：

- **坏行单独计数**：诊断日志里解析不了的行走 `unparsable`（`lib/hindsight-config.js:254` / `:257`，
  与 `parsedRecords` / `failureCount` 一起返回）——**坏行既不算成功也不算失败**，免得"半写的一行"
  把某一类计数污染成假证据。
- **只看尾部 `DIAG_TAIL_LINES`(200) 行**（`lib/hindsight-config.js:46`，说明在 `:234`）：**窗口之外**发生的
  "之后成功"**不计入** `sinceFailure` —— 这是**范围限制，不是 bug**；但它同时意味着"**没看到**同类成功"
  **不等于**"**没有**同类成功"（两种零仍要分开）。真出现这一情形时，`notes` 会明说
  「尾部 N 行里没有一条可解析的记录（坏行/半写）⇒ 无法判断有没有失败（这与"没有失败"是两件事）」。

**证据**（全部可复跑）：

- 新树：`node hindsight-config.test.mjs` **153 项全绿 / 0 红**；
- **旧树（`72637e0`）＋ 新测试**：`130 绿 / 11 红`，红项正是上面那些承重断言
  （含"写失败 + 其后只有读路径/生命周期 ⇒ `recovered=false`"）——**先红**因此是真的；
- 变异账本新增 **`M150`**（把同类判据放宽成 `if (true)`）：`scripts/mutate.mjs --only M150`
  ⇒ **基线绿 → 变异红，被抓住**（同步 `EXPECTED_CATALOG_SIZE` 149 → **150** 及所有盯着它的文档）。

### 口径更正：那句「事件循环最大停顿 41 ms」与真机 ~0.6 s **不同量纲，且 41 ms 不可复现**

1.3.24 的 ① 写过"分块让出时**事件循环最大停顿 41 ms**；不让出则 482 ms"。1.3.25 真机验收则量到
`wfIndex` 从 `stale→fresh` 转换那两发请求是 **0.643 / 0.618 s**（其余 16–34 ms，当时 `uptime`
实测 **20.99 / 18.31 / 12.86**）。

- **两者不可比（有据）**：41 ms 描述的是**事件循环停顿**（一次分块解码占住循环的时长），
  0.643 s 是**请求端到端时延** —— 后者包含 `WF_EVENT_FIRST_DEADLINE_MS`(800 ms) 的**有界首等**本身，
  而"等"不是"卡"。**把两者并列比较会得出"慢了一个数量级"的错误结论。**
- **41 ms 这个数不可复现**：它**没有**测试、也**没有**保留下来的装置。全仓 grep 只在两处出现：本 CHANGELOG，
  以及 `lib/command.js:4433` / `:4436` 里**引用并限定它**的注释（那两行自己就写着"不可复现（apparatus 未保留）"）
  —— **没有任何一处是产生它的代码或数据**。（注意别把代码里另一个 `441 ms` 混进来：那是 `assemble` 步的数字。）
  按本仓 1.3.25 刚立的三条规矩，它必须被显式标注 —— 故在此更正：**该数字来自一次性 harness，
  apparatus 未保留，不可复现**；引用它时必须带上"事件循环停顿"这个定义域，且**不得**与请求时延并列。
- **真机那 ~0.6 s 的成因：未归因**。可给的只有**相关**（只出现在 wf 刷新附近 + 当时 load 21），
  把"我们的后台分块解码 / 请求路径的有界等待 / 宿主其它工作"三者分开需要
  `DSH_EXPERT_TEAM_STATE_PROFILE=1`（要重启服务，本次不做）。**不写成一个看起来已知的数。**

### 预设/技能铺设：**原子换名** + 「假用户定制」可辨识（(a)+(b)，用户批准）

**真问题（代价只有一行 warn）**：铺盘是 fire-and-forget（`copyDir` → 写版本戳 → 登记清单）。中途被
打断（进程被杀 / 磁盘满）会留下**没有戳的半成品**；若打断发生在**身份文件落地之前**（例如只拷了
`preset.yml` 就被杀），归属判定的两条判据（版本戳 / 身份启发式）**都不成立** ⇒ 此后每次 `apply()`
都把它当成「**用户的定制**」而**永不覆盖**，只打一行
`已存在且不是本插件所铺，未覆盖（用户的定制优先）` —— **看起来完全正常**。
⇒ **一次中断可能让插件预设再也铺不上**，而唯一的信号是那行 warn。

**改法 (a)：原子换名**（原语在 `lib/host-state-file.js` 的 `layHostDirAtomic`，由 `lib/preset-lay.js` 编排）。
同一父目录建临时目录 → 把源**完整拷进临时目录**（含版本戳）→ `rm(target)` → `rename(tmp, target)`；
被打断只会留下"什么都没有"或**我们自己的**临时目录（下次自动清理），**不再产生"看起来像用户定制"
的半成品**。放在 `lib/host-state-file.js` 而不是新模块，是因为 `gate:bypass` 棘轮不许 `lib/` 里新增
`rename`（基线 0）—— 受控入口仍只有两个，不为它开口子。

⚠️ **它不是"完全原子"**（这句不许被改写成"完全原子"）：`rm(target)` 与 `rename` 之间若被打断，
target 会**不存在**（而**不是**半成品）—— 下次加载会重新铺。它消灭的是"**假用户定制**"这一类，
不是"任何时刻都存在一份完整副本"。

**改法 (b)：四态判定 + 没覆盖就必须说出来**（`lib/preset-lay.js` 的 `classifyLayTarget`，纯函数、单一真源）：

- `absent` ⇒ 铺；
- `ours`（带我们的戳，**或**身份可判为本插件产物；含 stale）⇒ fresh 直接返回，stale 原子重铺；
- `foreign-complete`（身份**明确不是**我们的，且期望入口文件**齐全**）⇒ **绝不覆盖**（用户的定制优先）；
- `partial-or-unknown`（缺文件 / 身份判不出来）⇒ **绝不覆盖**，且**显眼报告**。

**两个方向都守着**：① **任何不确定都不许归成 `ours`**（宁可多报一次"内容不完整/判不出来"，
**绝不覆盖可能是真用户定制的东西**）；② 反向也防：**"ours 但 stale"不许错判成
`partial-or-unknown`**（那会给用户一个无谓告警）——「**我们自己的残留**」与「**可能是用户的**」必须分得开。

判定结果进**只读路由** `GET /plugins/dsh-expert-team/preset-lay` 与设置页新增的
「**预设铺设 · 归属与状态**」（含"缺哪些入口文件"与一句可显示结论；**没铺上就必须说没铺上**）。
`POST {action:'relay'}` 是**用户显式**要求重铺（设置页那个「重新铺设」按钮**要再点一次确认**，
与「清除 token」同一套防误触）；此时即使目标是用户的定制也照铺，但**如实记录替换了什么**
（状态里的 `replaced` 字段，**不静默覆盖**）。

**测试**（`bootstrap.test.mjs` 新增 ⑩；测试文件数仍 **89**）：四态 + 两个方向 + 原子换名不留半成品 +
**preset 与 skill 两条路径各自**的 foreign-complete / partial-or-unknown / 显式重铺 / ours-stale。
**红→绿证据**：新测试跑在 `8d1f512` 上 ⇒ **15 项断言失败、0 次崩溃**（不是 TypeError 崩掉，做法是
先动态 `import` 再断言导出存在）；修后全绿。变异目录新增 **`M151` / `M152`**（把两个"失败方向"的判据
各放宽一格）⇒ 各自命中 **2 项**变红（无崩溃），逐字节还原后 sha256 一致、基线恢复绿；
`EXPECTED_CATALOG_SIZE` **150 → 152**，并同步 `README.md` / `README.en.md` / `llms.txt` 那 5 处计数。

**未验边界（如实记）**：真实的"进程被杀 / 磁盘满"**没有实机复现**（做不到可靠复现）—— 本节是
**确定性加固**：测的是"拷贝中途失败"这一**等价情形**（注入一个必抛错的 `copyInto`）与四态判定本身；
`rm`→`rename` 之间的残余窗口如上所述。

## 1.3.25

**主题：三件事 —— ① 更正 1.3.24 条目里三处"让读者以为已经验证过"的表述（引用像原文 / 语料像真机 / 数字像可复现），
并把它们固化成写文档的规矩；② 修掉"可发布产物权限混杂"这个真实卫生问题；
③ 新能力：宿主 GUI 的子代理列表「最新在上」（默认开、设置里可关）。**
按本仓纪律（`CHANGELOG` 是历史记录、**写的就是当时的值**），**已发布的 1.3.24 条目一个字不改**，更正写在这里。

### 更正一：引用 UI 文案**不是**原文

1.3.24 的 ③ 写客户端"按『**尚无快照**』与『**上一份快照**』**分开措辞**"。**实质为真，但 `尚无快照`
这个字符串在 `client.js` 里根本不存在** —— 那是**转述**，却被加了引号，读起来像原文。真实原文在
`client.js:2436-2437`：

- `subs` 出现在 `warming` 里 ⇒ `）—— 本轮人员明细尚未就绪，不是"这个团队没有人"`
- 其余 ⇒ `）—— 本轮显示的是上一份完整快照`

### 更正二：`24.2 MiB` 的**语料来源与单位都交代不清**

1.3.24 的 ① 写"**真实语料**：13 个真实子会话目录 / **24.2 MiB**"。本次**实测**（只读、只统计大小；
这些日志自 2026-09-13 起未再变动，所以今天可复现）：

| 口径 | 数值 |
|---|---|
| 用户真机、该 run 的 **13 个成员目录**，**压缩态**（`session.v3.jsonl.zstd`） | **5.57 MiB**（5,844,065 B） |
| 同上，**解压后** | **21.46 MiB**（22,508,979 B） |
| 同一个 run 的**父会话**（**不是**成员）日志，解压后 | 23.38 MiB（且它是活跃会话，仍在增长） |

⇒ `24.2 MiB` **既不是真机压缩态、也不等于可复现的真机解压态**；它最接近"**父会话解压后的规模**"，
而那**不是**"13 个成员目录"。把它标成"真实语料"，读者会当成真机成员语料 —— **该数字不可复现**。

**顺带一个会坑死人的事实**：真实事件日志是**多帧 zstd**（实测某个 385 KB 的文件里有 **94 个 frame**）。
`zlib.zstdDecompressSync()` 这类**单次调用只解出第一帧** —— 同一个文件只得到 **298 B**（约 0.02% 的内容），
**而且不报错**。任何"每条日志读取代价"的数字，**不写清用的是哪种解码路径，就没有可比性**。

### 更正三：`1.9 ms` 是**不可复现**的数字，且与本次实测不同量级

1.3.24 的 ① 写"单条读取代价（真实 zstd 解码 + 逐行 JSON 解析）**1.9 ms**（这是**下界**）"。
产生它的 harness **未随仓库保留**：`/tmp` 下只剩**核对方**的那几个脚本（`/tmp/verif-harness/`，
且它们用的是**合成桩**、产不出这个数），产生它的语料副本也已不在 ⇒ 任何人**无法复现**。
本次在同一批**真机日志**上按**同样的字面描述**实测：

- 13 个日志**多帧解码**合计 **0.05 s**（≈ **3.8 ms/个**）；
- **3,737 个事件**逐行 `JSON.parse` 合计 **95.3 ms**（≈ **7.3 ms/个**）；
- 合计 ≈ **11 ms/个**，是 1.9 ms 的约 **6 倍**。

结论不是"harness 错了"（它可能测的是别的语料或别的解码路径），而是：**一个不写清语料与解码路径的
数字，读者会把它当成"单条日志的真实代价"，从而低估约 6 倍。**

### 写文档的三条规矩（本仓从此照此办理）

1. **引用 UI 文案必须逐字**；转述不许加引号（要转述就写"大意是…"）。
2. **给数字必须交代语料来源**：真机 / 同机 harness / 合成，以及它是**压缩态还是解压态**、
   用的是**哪种解码路径**。
3. **凡取自一次性 harness 的数字，必须显式标注"该数字不可复现（apparatus 未保留）"**，
   或者把 harness **与语料一并留进仓库** —— **不许让读者以为它随时可验**。
   （本次核查的精确结论：`/tmp/verif-harness/` 下**确实**留着核对方的脚本，但 ① `/tmp` 不是耐久位置、
   ② 那些脚本用合成桩、产不出 1.9 ms 与 24.2 MiB ⇒ "**留着了**"不等于"**可复现**"。
   规矩要的是**进仓库**或**显式标注**，不是"曾经在临时目录里出现过"。）

### 可发布产物的文件权限（真实卫生问题，已修）

**实测 npm 上 1.3.24 的 tarball**：**60 个文件里 45 个是 `0600`**（例如 `package/client.js`、
`package/LICENSE`、`package/lib/index.js`、`package/lib/artifact-writer.js`、`package/cordis.patch.yml`、
`skills/**` 下**全部模板与 references**、`presets/expert-team/preset.yml`），另 15 个是 `0644`。
根源是工作区里这些文件本身被写成了 0600。**危害**：以 root 安装、以**别的用户**运行时，那批 0600
文件**读不了** —— "装上就能用"当场破产（而本包最大的卖点之一正是"装上就能用"）。

**改法**：把 `package.json` 的 `files` 覆盖到的**全部 60 个待发布文件归一化为 0644**（目录 0755），
并在 `docs-integrity.test.mjs` 新增第 ⑤ 节**棘轮**：待发布文件必须对**组/其他**可读，失败时列出
**具体文件与当前八进制权限**。（`git` 只跟踪可执行位，所以这次 `chmod` **不会**让工作区变脏 —— 若变脏，
说明改到了可执行位，那是另一个 bug。）

### 新能力：宿主 GUI 的子代理列表「最新在上」（默认开，设置里可关）

**它到底改了什么**：浏览器拿子代理目录走 remote 方法 `subagents/list`（`implementation: 'remoteExportList'`），
而网关**按名字取方法**（`Reflect.get(receiver, implementation)`，`dsh-api-gateway/lib/types/index.js`）。
插件在服务实例上定义**同名自有属性**接管这一次调用，把返回 catalog 的 `entries` 反转 ⇒ **GUI 每层都变成最新在上**。

**它没改什么（这是本条最重要的部分）**：服务端 `listChildren` 的**写明契约**（`ordered by createdAt, then id`）
**原样不动**；模型侧 `list_agents`、本插件自己的 `/state`、`listDescendants` 的稳定 pre-order **全部不受影响** ——
我们改的只是"**送到浏览器那一份**"的数组顺序，**不是**让宿主自己的 API 说谎。

**为什么不做成"复用宿主组件只重排数据"**：那条路**物理上不存在** —— 宿主那个列表在 `kind:'single'` 插槽里，
占用组件**不可被插件 import 复用**，而槽的 owner props **只有** `{lineageSessionId, displayTitle, openTitle?}`，
**根本没有数据数组**。改成"遮蔽槽、自己重实现整个控件"则要复刻计数/树展开/面包屑/刷新，且属于遮蔽官方 UI（会随宿主漂移）。
两害相权，改"送给浏览器的那一份顺序"是**侵入最小**的那条。

**为什么自有属性能被网关读到（在真实 cordis 4.0.2 上实测，不是推断）**：`ctx.get()` 可能返回**每次新建的
traceable 代理**（服务带 `Symbol.for('cordis.tracker')` 时）。实测两条：
① 代理**没有 `defineProperty` 陷阱** ⇒ 定义按默认语义落到**裸实例**上；
② 代理的 `get` 对**自有 value 属性**直接取值 ⇒ 网关读到的是我们的实现；`delete` 之后原型方法自动恢复。
⚠️ 由此得到一条**容易写错的判据**：**不能用 `fn === 我们的函数` 判活**（代理会把函数包成 shadow method），
必须读**自有描述符** `Object.getOwnPropertyDescriptor(target, METHOD)?.value === wrapper`。

**三个必须遵守的实现细节（spike 实测；踩了就白做）**：
① **线上条目里没有 `createdAt`**（entry keys 实测为 `kind,id,mode,label,activity,hasChildren`）⇒ **不能"按时间排"**，
只能**直接反转数组**。这也意味着我们依赖宿主"**创建时间升序**"这条**隐含契约** —— 宿主哪天改成降序，我们会**静默变成"最旧在上"**。
因此加了一条**源码级接线断言**盯住 `compareCorpusRecords` 仍是 `a.header.createdAt - b.header.createdAt`
（**它明确是接线断言、不是行为断言**；CI 上没有宿主 ⇒ **跳过并打印原因**，不假装通过）。
② **包装函数不能依赖 `this`**：网关是 `Reflect.apply(method, receiver, args)`，而 `receiver` **不是**服务裸实例
（cordis 的 apply trap 会换掉 `thisArg`）⇒ 包装函数**始终以捕获到的裸实例 target 作为 `this`** 去调原方法，
**不转发外来的 `this`**（否则原方法可能在错误的 `this` 上执行）。
③ **不能缓存代理**（`ctx.get()` 每次可能返回新代理）：锚点只能是 `Symbol.for('cordis.original')` 取到的**裸实例**。

**诚实性（本仓纪律）**：
- 设置项 `display.subagentListNewestFirst`（默认**开**）的 hint **披露**了"只改展示顺序 / 服务端契约不变 / 不匹配会退回"；
- 新增只读路由 `/plugins/dsh-expert-team/subagent-order` 与设置页状态行，**如实显示"已生效 / 未生效（已退回宿主默认顺序）/ 已关闭"**
  —— 装了却没生效**必须说出来**，不许让人以为生效；
- 宿主结构不匹配（改名/换服务/方法不存在）⇒ **不装**、记一行日志、状态标 `service-missing` / `host-method-missing`，
  **插件照常加载**；`dispose` 时删掉自有属性（只删我们自己装的那个，绝不动别人的遮蔽）。
- `README.md` / `README.en.md` 在显眼处披露此行为（会改变宿主界面行为的插件必须自己说出来）。

**验证到什么程度（不粉饰）**：机制在**真实 cordis** 上 spike 通过；网关"按名字读同一实例"由源码确认；
单测覆盖反转/不吃入参/形状不符原样返回/幂等/只卸自己装的/删净后原型恢复/状态机（含"未生效"三条成因）/
**忠实模拟 traceable 代理**的读路径；并在**临时 dsh 实例**（端口 3099，未碰用户 3080）实测状态路由返回
`{"enabled":true,"installed":true,"effective":true,"reason":"installed"}` ⇒ 在那个真实应用里**装上了并通过复核**。
**未验的**：浏览器里**肉眼可见的列表顺序**（临时实例没有会话数据）—— 这条要在真机装好后看。

**顺带**：两处计数棘轮按实况更新（路由 `12 → 13`、设置项 `18 → 19`）；README 里那句过期的
「11 条浮层路由」改成**不写数字**的「全部浮层路由」—— 数字会漂，措辞不会（这正是本仓"要么别写数字、
要么由测试盯着"的同一课）。

## 1.3.24

**主题：修掉三处"看起来在动"的假象（后台批排空速率 / `rolesPending` 的假下限 / 冷启动空列表），
并把 Hindsight 面板里的**历史失败**从**当前故障**里分出来 —— 后者在真机上刚把用户和派工方都误导了。**

### ① 角色解析：从"30 s 才一个"到"一批读完"

- **真机现象**：`rolesPending` 每 **30.4 s** 才降 1（89 个积压 ≈ 45 分钟），而 13 个成员目录合计只有
  **5.6 MiB** —— 所以瓶颈**不是**日志读得慢。
- **根因**：这个**没人等它**的后台批沿用了**请求路径**的两个旋钮：`ROLES_READ_PER_BURST`(1 条/批) ×
  `ROLES_READ_MIN_INTERVAL_MS`(30 s 才允许踢一次) ⇒ **30 s / 条**，恰好等于实测值。
  请求路径早就不读角色日志了（`maxReads: 0`），那两个数字对它已无意义，对后台批则是纯瓶颈 ——
  "宁慢勿并"在这里退化成了"慢到等于没做"。
- **改法**：后台批走自己的闸 —— `ROLES_WARM_BUDGET_MS`(8000 ms 墙钟预算) + `ROLES_WARM_MAX_READS`(240 条)
  + `ROLES_WARM_CHUNK`(1 条/块) + `ROLES_WARM_MIN_INTERVAL_MS`(2000 ms 踢出闸)，**每分块让出事件循环**。
- **实测（真实语料：13 个真实子会话目录 / 24.2 MiB）**：旧版一次踢批只读 **1** 条；新版一批读 **13** 条、
  队列**一次排空**。单条读取代价（真实 zstd 解码 + 逐行 JSON 解析）**1.9 ms**（这是**下界**：宿主真实的
  `readSession` 还要做多帧解码 + `Session.create` 重放校验 + 事件克隆）。
- ⚠️ **"把读挪到后台"本身不够**（1.3.22 的教训在这一轮被量化了）：分块让出时**事件循环最大停顿 41 ms**
  （≈ 单条读的 CPU 时长）；不让出则 **482 ms**（≈ 整批）—— 时间没消失，只是换到请求的收尾里去付。

### ② `rolesPending` 不再永久停在"超出上限的条数"

- **旧病**：请求路径用**全量** subs 重建队列 ⇒ 硬上限（`MAX_ROLE_SUBS`=60）之外那批**永不被读**却
  **永远躺在队列里** ⇒ 真机排空后 `rolesPending` **永久停在 35**（95−60），而同一次响应里没有任何东西
  说明"这 35 个是按设计跳过的"；更糟的是 `roleWarmHasWork()` 因此恒为真 ⇒ `warming:['roles']` 变成
  **常亮**，且每轮都踢一个"注定读 0 条"的批 —— 正是本仓最忌讳的"报进行中却没有进行"。
- **改法**：`queueCap = MAX_ROLE_SUBS` ⇒ 队列与 `rolesPending` 只算**可解析**的那些（能真的**归零**），
  被上限挡住的条数由 `scopeCaps.roles`（over/limit/total）在**同一份响应**里如实解释。

### ③ 冷启动"还没就绪的空" ≠ "真的没有成员"

- **旧病**：重启后首轮是 `agents=[] / subsPending=13`，而且**没有任何标记**，几分钟后才自愈 ⇒
  这一发与"这个团队真的没有人"在响应里**一模一样**（两种零分不开）。
- **改法**：`SUB_HEADER_STATS.notReady`（沿用既有 `warming` 语义，**不造新概念**）⇒ 调用方挂
  `warming:['subs']`。**限时** `SUBS_NOT_READY_MAX_MS`(120 s)：超时就把"还没就绪"这句话**收回**，
  交给 `subsPending` 如实表达"明细拿不到" —— 否则它自己又会变成一盏常亮灯。
  客户端认识 `subs`，且标题按"**尚无快照**"与"**上一份快照**"**分开措辞**（旧文案一律写"本轮显示的是
  上一份完整快照"，对这种情况就是假话）。

### ④ Hindsight 面板：**历史失败 ≠ 当前故障**（真机误导事故，两处缺陷分开写）

- ① **分类与话术超出证据**：`403 + HTML` **推不出** "WAF 拦的"。旧分类名 `waf-blocked` 把**猜测固化成了
  事实**，还给出"检查 WAF 是否拦了 `/v1/` 的 POST，或把该客户端 IP/UA 加入白名单"这种**听起来权威、
  前提却没被验证**的整改指令。现在分类名只描述**观察到的现象**（`http-403-html`），话术只陈述事实
  （"应用层返回了 403 的 HTML 页，该页自称「网站防火墙」"）+ 候选环节（反代 / 面板安全插件 / CDN / 临时拦截），
  并**不再给**未经验证的动作。
- ② **从不与后续成功比较**：旧 `pickLastFailure()` 取"尾部最后一条带 `error` 的记录"就完事 ⇒ 把**两小时前**
  的失败以**现在时**呈现，还挂红色告警框与整改指令。现在解析时**同时统计它之后的成功**
  （`sinceFailure: {successes, lastSuccessAt, lastSuccessMs, lastSuccessEvent, emptyRecalls}`）：
  **有后续成功 ⇒ 中性「历史 · 已恢复」**（说清"这是 <ts> 的历史失败；此后已有 N 次成功（最近 <ts>，耗时 <ms> ms）"，
  且**不再给整改动作**）；**没有后续成功 ⇒ 才按当前故障处理**（告警框 + "尚无后续成功"）。
- `retain_ok` 与 `inject_empty` **分开计数**：前者证明**写入路径**恢复了；后者只证明**读路径**在响应，
  拿它当"已恢复"就是把话说满。
- 「**读不到**日志」「日志**读不懂**」「**确实没有**失败」**三种情况三种说法**（旧实现把前两种都说成"没有失败"）。
- **诚实边界**：那个 HTML 403 页面**当时确实存在**（不是误报）；本轮改的是上面 ①②，**不是**断言
  "WAF 是误报"，也**没有**去猜历史 403 的真实来源。

### 修正 1.3.23 条目里的一处数字口径

1.3.23 的条目写 markdown 泄漏"共 **17 处**"，实为 **21 个站点 / 19 行（去重）/ 17 条字符串** —— 单位没交代，
"处"字与实际计数不符。按本仓纪律（`CHANGELOG` 是历史记录，**不改已发布条目**），在此更正；
**1.3.23 已发布的 tarball 里仍是旧数字**（不为一段文档再让用户重装一次）。

## 1.3.23

**主题：修 1.3.22 引入的一个**真回归** —— 后台角色批**一条日志都没读**（按构造必然），
并把"注释在撒谎"当作与代码撒谎同一类问题，做了一次系统清扫。**

### 先公开承认：1.3.22 让"角色解析"整体停摆

- **症状**：`?section=people,feed` 的 `rolesPending` **永远不下降**（真机基线：恒为 95，8 次请求 / 约 60 s
  一动不动；同机 harness 里 13 条子会话、14 轮请求、35 s，**也是恒为 13、角色日志读 0 次**）。
- **根因（按构造必然，不是竞态）**：`warmSubRoles` 拿到的是调用方在 **kick 那一刻**算好的**绝对**期限
  （`Date.now() + ROLES_READ_DEADLINE_MS`，默认 **600 ms**），而这一批要延迟 `rolesWarmDelayMs()`
  （默认 **1000 ms**）才开跑 ⇒ **1000 > 600 恒成立** ⇒ `resolveSubRoles` 的 `while` 第一件事就是
  `if (Date.now() > deadlineAt) { cut='deadline'; break; }` ⇒ **在第一次读之前就退出**，队列永不前进。
- **它为什么是隐性的（本轮真正的教训）**：`ROLE_READ_STATS.cut` 只在循环里写、每轮开头清，
  **从不进 `cutFacts`** ⇒ 不变成 `degraded`；而调用方照旧 `warming.push('roles')` ⇒ 用户只看到
  "约 30 s 闪一下「更新中」+ 一个不动的「待解析」计数"，**看起来和正常等待一模一样**。
  一次完整的功能损失，没有任何一个字段说它不对。**没有账本，故障就只能是隐性的。**
- 相对 1.3.21 是**净功能损失**（1.3.21 的请求路径受期限约束，至少能解析一部分）。

### 改法

- **期限从"批真正开跑"那一刻起算**：调用方改传**时长** `deadlineMs`，绝对期限在 `setTimeout` 回调里算；
  额度（`ROLE_READS_LEFT`）也挪到同一刻垫 —— 否则中间插入的请求会把它复位成 0，本批就"有期限却零读"
  （同一个坑换个入口）。`warmSubRoles` **只认时长**，绝对 `deadlineAt` 一并作废（不让"延迟"与"期限"
  再互相打架）。
- **"注定做不了活"的路径一律不踢批、不挂 `warming`**：队列空、无未缓存 id（新增谓词 `roleWarmHasWork()`）、
  额度为 0、已有批在跑 —— 逐一早退。
- **零进展变成可见事实，且恢复后自灭**：新增 `ROLE_WARM_STATS.noProgress`（＋`lastReads` / `lastQueued`）。
  它是**真故障**（有活、有期限、却一条都没读成）⇒ 经单一判据 `classifyStateShortfall` 送进 `degraded`
  （`roles:no-progress`）；**恢复即清零**（这一批真读到东西、或队列被读空都算恢复），
  且队列里已无未缓存 id 时不再上报 —— 不许再造一盏常亮灯。
- **分批账本无竞态**：这一批读了几条、结束时队列还剩多少，由调用方传入的对象承载（`resolveSubRoles`
  的 `stats`），不写模块级字段 —— 并发请求会互相覆盖。

### 注释与代码一致性清扫（"注释撒谎"与代码撒谎是同一类问题，只是更隐蔽）

| 位置 | 改前 | 改后 |
| --- | --- | --- |
| `lib/command.js` 有界化总纲 | "纪律不变：截断一律进 `degraded`" | 拆成两句：**真截断**（软期限/读失败）→ `degraded`；**按设计的能力上限** → `scopeCaps` |
| `lib/command.js` 角色解析段 | "被上限挡住的条数**如实进 `degraded`**" | 上限进 `scopeCaps`（1.3.22 起），并说明为什么（否则大团队降级标记常亮） |
| `lib/command.js` `MAX_ROLE_SUBS` 定义处 | "超限只解析前 N 条并如实标注"（含糊） | 明确"超出上限如实进 `scopeCaps`（**不是故障**）" |
| `lib/command.js` `MAX_FEED_AGENTS` 定义处 | "超出的条数**如实进 degraded**" | 改 `scopeCaps`；并点明"只有软期限截断才算真故障" |
| `lib/command.js` feed 收集处 | "被截断的条数如实进 degraded" | 改 `scopeCaps`（不是 degraded） |

### 面板文案不再泄漏 markdown（真机实测）

真机设置页把 `**HTML 防火墙页**` 的星号、`` `serverMode` `` 的反引号**字面显示**出来 —— 这些字符串
以 `esc()` 原样进 DOM，面板**没有** markdown 渲染器。本轮**不是只补那两处**，而是对三个会原样渲染的
文件做了系统清扫（`client.js` / `lib/hindsight-config.js` / `lib/hindsight-config-write.js`，
共 **17 处**），统一改写为**纯文本**（强调用「」），**信息一个字都没删**；并新增一条 lint 棘轮
（带反空转 + 用当初那两处泄漏自证"不是空壳断言"）防止复发。
`multi-session-and-confirm.test.mjs` 里那条**钉住带 `**` 文案**的断言也跟着改成钉纯文本，并反向断言星号不再出现。

### 实测（同机 A/B：旧 `5fd9593` vs 本版；同一语料 + 同一 run 副本；宿主真实读路径）

| 观测 | 旧 1.3.22 | 本版 |
| --- | --- | --- |
| 14 轮请求的 `rolesPending` 轨迹 | **13 → 13 → … → 13（14 轮全不动）** | 13 → 13 → 11 → 9 → 7 → 5 → 3 → 1 → **0** |
| 角色日志读总次数（35 s 内） | **0** | **13**（= 子会话数，全部解析完） |
| `ROLE_WARM_STATS.errors` | 0 | 0 |
| 稳态耗时 | 8–14 ms | 8–14 ms |
| 窗口重开（wf 30 s 到期） | 15 ms | 12 ms |
| `degraded` | 空 | 空（无假告警） |

⚠️ 诚实边界：上表的绝对值来自**过程内 harness**（stub 的 `readSession` 走宿主真实读路径：
`readStoredLog` 真解码 + `Session.create` 真重放 + `snapshotSessionEvent` 真克隆），
**不是**浏览器链路；且该 harness 的子会话是 13 条（真机是 95 条），所以"真机绝对时延"仍未测。

## 1.3.22

**主题：`/state`「窗口重开那一发」从秒级压回稳态，纠正我上一轮读错的两个事实，
以及把「按设计的能力上限」从 `degraded` 里拆出来（常亮的告警等于没有告警）。**

### 诊断（先把矛盾钉死再动手）

- **`wfLabels` 贵在哪**：`workflowChildLabels(ctx, peopleSid)` → `workflowEventIndex` → `sessionQuery.readSession(父会话)`
  ＝ **全量读一遍父会话日志**（本机那个带 workflow 扇出的会话：7.7 MB zstd / 4343 事件 / 走宿主的
  `readStoredLog` + `Session.create` 重放校验）。`WF_EVENT_TTL_MS = 30000` 只是"多久允许重读一次"，
  **不是期限** —— TTL 到点的那一发请求得把这次读**付满**（同机 `profile.wfLabels` 335–2683 ms）。
- **`roles:35` / `feed:35` 里的 `35` 不是毫秒，是条数**（`subs.length - MAX_ROLE_SUBS` /
  `subs.length - MAX_FEED_AGENTS`）。我上一轮把它读成"35 ms 预算"，并据此提了"抬预算"的方案 ——
  那个结论是错的，**抬预算根本不是杠杆**（见下一条）。已纠正。
- **`roles` 那 179–2023 ms 的来源**：`resolveSubRoles` 的期限检查在**每次读之前**，所以它只能拦住
  "**下一次**读"，拦不住"**正在进行**的那一次读" —— 单条子会话日志的全量读就有这么长。
- **客户端不会走"不传 `section`"的全量路径**：`heavySectionsForTab('board')` 返回 `''`，而订阅处是
  `heavy ? stateHubSubscribe(stateUrl(heavy), …) : noop`；`stateUrl` 的其它调用点（summary / artifacts /
  徽章 `liveUrl`）一律带 `section`。⇒ 冷实例上"不传 section 30 s 未返回"那条路是**遗留路径**，
  不是活的 bug（本轮**没有**动它，理由见末尾"未做"）。

### 改法

- **请求路径零日志读**（两处"不受任何预算管辖的重读"一起摘掉）：
  · `wfLabels` 改走 `workflowEventIndexForRequest` —— 有快照（不管新不新）**一次都不等**；没有快照才踢后台并
    **有界**等一小会儿（`DSH_EXPERT_TEAM_WF_FIRST_DEADLINE_MS`，默认 800 ms，保住首屏"派工即可见"）。
  · `roles` 的日志读整体挪到后台单飞批 `warmSubRoles`（请求路径只走便宜来源 + 缓存，`maxReads: 0`）。
- **后台批必须延迟开跑**（本轮最有价值的一条教训）：把读"挪到后台"**还不够** —— 它是 **CPU 密集型**、跑在
  **同一个事件循环**上。第一版实现（kick 之后立刻 `Promise.resolve().then(...)`）实测总体 444 ms：
  `wfLabels` 步 0 ms，但 `assemble` 步 **441 ms** —— 时间没消失，只是换了地方计入（后台读抢在请求收尾的
  文件 I/O 间隙里把循环占住）。现在后台批统一**延迟 1000 ms** 再开跑（`DSH_EXPERT_TEAM_WF_WARM_DELAY_MS` /
  `DSH_EXPERT_TEAM_ROLES_WARM_DELAY_MS`），那一刻当前请求早已响应完毕，重读落在两次轮询的间隙里；
  冷启动那一次例外（调用方本来就在等它，走 `immediate`）。
- **`warming` 与 `degraded` 是两个承载位**（本仓纪律：两种零分得开）：
  · `degraded` ＝ 本轮**真的少算了东西**（硬上限 / 软期限截断）⇒ 报警；
  · `warming` ＝ 本轮把这次重读挪到了后台 ⇒ 数据来自上一份**完整**快照或暂时缺席，**不是失败**。
  · 判据是"**真的有刷新在飞 / 这一段根本没有数据**"，不是"备忘过期" —— 否则 30 s TTL 配 6 s 轮询会让它常亮成噪声。
  · **数据其实完整时不许标 warming**：`stale`（有旧快照、正在后台刷新）不标 warming，改成随负载下发
    `wfIndex: {state, ageMs, refreshing}` 把"这是 N 秒前的快照"**明示**出来（客户端在分批依据里按秒显示）。
- **读失败不再覆盖好快照**：`workflowEventIndex` 以前把 `readSession` 抛错当成"这个会话没有 workflow 事件"
  缓存 30 s（假零）。现在区分 `readerAvailable` / `readOk`：读失败时**保住旧快照、不刷新 `at`**，下一个 tick 再试，
  并如实计数 `readErrors`；从未有过快照时才给空值，且由 `state='missing'` 让上层标 warming。
- **写盘守门：读可以拿不完整数据，写不行**。"派工即登记"的**退路**分支（本 run 还没登记过成员）依赖
  `wfLabels` 判定"哪些子代理属于本 run"（R12/R17 那条串号事故链）；wf 索引不是 `fresh` 时**跳过本次登记**、
  下一轮再登，并如实记 `warming: members:write-skipped`。**精确路径**（`STATE.members` 已有角色映射）不吃
  `wfLabels`，照常落盘、不受影响。
- **硬上限继续收口后台批**：交给后台的是 `subs.slice(0, MAX_ROLE_SUBS)`（`resolveSubRoles` 内部会按传入列表
  重建队列）—— 否则超出上限的人迟早也会被解析，而 `degraded` 里的 `roles:N` 就成了一句假话。
- **客户端显式渲染 warming**（不许静默用旧数据假装正常）：表头加 `.exp-warming`「更新中」标签（title 逐段说明
  是哪一块在刷）；流转视图在 wf warming 时把话**改成**"工作流元数据正在后台读取…（**不是**"没有记录"）"，
  不再用空数据得出"无创建时间记录，无法分批"这个**编出来的结论**；`stale` 时在分批依据里显示快照年龄。
- **测试**（`state-bounded.test.mjs` 新增第 ⑤ 节 + 更新接线断言，**不新增测试文件**）：请求路径零日志读、
  单飞（同刻再踢返回 `null`）、队列空时不踢（否则 warming 常亮）、过期先给完整旧快照、读失败不覆盖好快照、
  后台批延迟开跑（这条是上面那个 441 ms 教训的棘轮）；`client.js` 的 warming 渲染与"流转视图改口"也有断言。

### 同机 A/B（旧 `13834ca` vs 本提交；同一语料 + 同一 run 副本；`DSH_EXPERT_TEAM_STATE_PROFILE=1`）

| 场景 | 旧 `13834ca` | 本提交 |
|---|---|---|
| 冷启动第一发 | 589 ms（`wfLabels` 528 + `roles` 51，**2 次**日志读） | 498 ms（`wfLabels` 489 ＝ 有界首等，**1 次**日志读）＋如实标 `warming: roles` |
| 稳态 | 2–9 ms | 2–3 ms |
| **窗口重开**（wf TTL 30 s 与 roles 窗口 30 s 同时到期） | **381 ms**（`wfLabels` 335 + `roles` 43，**2 次**读） | **13 ms**（请求路径 **0 次**读；`wfIndex=stale` + `warming: roles`） |
| 全窗口重开（含 subs 120 s 窗口） | 49 ms | 7 ms |
| 整段会话的日志读总次数 | 5 | **1**（只有冷启动那一次） |

测量方式：同机、同一份**真实** session 日志与同一个 run 副本，桩里的 `readSession` **走宿主的真实读路径**
（`dsh-session-persistence-jsonl` 的 `readStoredLog` 真解码多帧 zstd + `dsh-session` 的 `Session.create`
真重放校验 + `snapshotSessionEvent` 真逐事件克隆），不是"假装慢一点"。

### 上限与真故障分开承载（本轮第二件事，1.3.22 的另一半）

- **问题**：真机 95 个 agent、`MAX_ROLE_SUBS=60` ⇒ `degradedReason="roles:35,feed:35"` **每一轮都出现**。
  可那 35 是**按设计的能力上限**（我们主动规定"只对前 60 条做最贵的日志解析"），**不是故障**。
  后果是那盏降级标记**长期常亮** ⇒ 真正的"期限截断"与"读失败"被它一起降权 ——
  **常亮的告警等于没有告警**（本仓在 `subs:throttled` / `warming` 上已经吃过两次同样的亏）。
- **改法**：新增纯函数 `classifyStateShortfall({cuts, readErrors, caps})` 作为**唯一判据**，把"缺了什么"分成
  两个承载位：`degraded`（真故障：软期限截断、读失败）与 `scopeCaps`（按设计的上限）。
  上限以**事实**收集（`capFacts.push({key:'roles', total: subs.length, limit: MAX_ROLE_SUBS})`），
  数字来自实际条数与真实上限常量，不是手写的字符串；**恰好等于/低于上限时什么都不报**（不无中生有）。
- **"不报警" ≠ "隐藏"**：`scopeCaps` 的数字**一个不少**地照发（`{over, limit, total}` 三样都在，
  而不是只报一个 `35`），客户端表头新增 `.exp-scope` 徽章「另有 N 条按上限只列名」（实线中性样式，
  与 `.exp-warming` 的虚线金黄、degraded 的告警色三者区分）—— 上限既不伪装成告警，也不被静默吞掉。
- **读失败不再被伪装成"刷新中"**：`wf` 索引读失败（IO 错）与"还没有快照"原本都落到 `warming`
  ⇒ 一次**真实读失败**会被显示成"后台刷新中"。现在按**本次请求的增量** `WF_EVENT_STATS.readErrors`
  判定，读失败进 `degraded`（`wf:read-error`），`warming` 只留给"确实在后台刷新/这一段暂时没有数据"。
- **顺手修掉一处"标记粘住"**：`warming` / `scopeCaps` 只在非空时下发，而客户端 `mergeStatePayload`
  的规则是"缺键 = 保留旧值" ⇒ 一旦出现过就**永久粘住**（"更新中"徽章再也消不掉）。现在当这一发
  **重算过**这两个标记（`sections` 含 `people` 的连续重负载）时，缺席即"现在真的没有"，显式清掉。
- **测试**（`state-bounded.test.mjs` 新增第 ⑥ 节、`state-sections.test.mjs` 的 ③ 节改判据，
  **不新增测试文件**，仍是 89 个）：① 只有上限 ⇒ `degraded` 不设置且 `scopeCaps` 三样数字正确；
  ② 软期限截断 ⇒ `degraded` 仍设置且**没有**混进 `scopeCaps`；③ 读失败 ⇒ `degraded` 仍设置；
  ④ 上限与真截断同时发生 ⇒ 两者都如实出现；⑤ 未越限 ⇒ `scopeCaps` 为空；外加服务端接线与
  客户端渲染（`.exp-scope`、样式区分、条数文案、标记不粘住）的棘轮。

### 不传 `section` 的全量路径：本轮补测（结论：**不动**）

上一版只从客户端代码推出"这条路径不可达"，没有实测数字。本轮在**临时实例**（临时 DSH_HOME + 真 `sessions`
软链 + 真实 run 目录**副本**，端口 3121–3127，`DSH_EXPERT_TEAM_STATE_PROFILE=1`）上补测，跑的就是本提交：

| 场景 | 实测 |
|---|---|
| **冷启动第一发**（5 次独立冷启动，每次新进程 + 状态重置） | **1.636 / 1.659 / 1.667 / 1.669 / 1.752 s**（中位 1.667、最大 1.752），全部 200、~229 KB、**无超时** |
| 同实例第 2 发 | 0.93–1.25 s（`subs` 已节流；`wfLabels` 1018–1154 ms） |
| 同实例第 3 发起 | **5.6–18 ms** |
| **窗口重开**（wf TTL 30 s 过期那一发） | **11.1 ms**（`wfIndex=stale`、`wfLabels=0` ⇒ 返回旧快照 + 后台刷新，**不等**） |
| **窗口重开**（subs 节流窗 120 s 过期那一发） | **25.0 ms**（`subsCut=warming` ⇒ 不阻塞枚举） |
| 参照 `?section=summary` 冷启动 | **15.9 ms**（完全不碰 subs/wf） |
| 参照 `?section=people,feed` 冷启动 | **1.636 s** ⇒ 这笔代价挂在 `people` 那一步，不是"全量路径"独有 |

- **冷启动 = 两次 800 ms 期限之和**（`subs` 813–836 ms + `wfLabels` 800–801 ms）。冷响应如实：
  `degraded=true (subs:deadline)`、`warming=["wf"]`、`agents=0`、`subsPending=13`；**第 3 发起 `agents=95`、
  `subsPending=0`** —— 1.3.21 那个"空结果被当成基线"的缺陷在**真负载**上确认修好了。
- **结论：不需要动它**（≤2 s，且只在冷启动前两发付费；旧的"窗口重开 1–3 s"已消失，旧版"30 s 未返回"
  也没能复现 —— 见诚实边界）。
- **一处必须记下的偏差：这些"期限"是软界。** 实测 `WF_EVENT_FIRST_DEADLINE_MS=800`（`lib/command.js:3899`）
  过冲到 **最多 +354 ms**（800→1154 ms），原因是源码注释 `:3901–3907` 自己写明的：后台预热是
  **CPU 密集型（zstd 解码 + `Session` 重放 + 逐事件克隆）且跑在同一个事件循环上**，`setTimeout` 只能等
  CPU 让出才触发。⇒ 设计上限 1.6 s、实测上限 1.75 s。**本轮没有为它改动**（要削只能削首屏那两次 800 ms
  期限，或把预热分片让出事件循环，收益都小于风险）。

### 诚实边界

- **真机（浏览器里的那条链路）没验**：用户机器上装的是**已发布的 1.3.21**（不含本提交），我不会为了验收去重启
  用户的 `dsh web`。上表全部来自同机**进程内** A/B 与**临时实例**。
- 上表的绝对值是**下界**：真机 1.3.20 窗口重开实测 **1.196 s**，而 harness 里旧代码那一发只有 381 ms
  （活的 host `sessionQuery.readSession` 还额外做语料/活源解析与 `structuredClone`）。**真机"改前"以 1.196 s 为准。**
- **没有复测旧代码**：那条"不传 section 冷实例 30 s 超时"是**更早版本**的实测，本轮**未复现它**
  ⇒ "30 s → 1.67 s"这个对比**没有验证**，只能确认**现版本**是 1.67 s。
- `?section=artifacts` 单独冷启动、以及"boot 期别的插件（cost-meter 扫 705 份会话日志）造成的启动噪声"
  都没有量化（5 次冷启动彼此相差 ≤116 ms，噪声看起来不大，但不能证明为零）。
- **`degraded` 的条目跨分段产生**（people 的 `subs:`/`wf:` 与 artifacts 的 `artifacts:`/`files:`），
  而一次重分节只覆盖一个分段 ⇒ 客户端**没有**把 `degraded` 也做"缺席即清空"：一刀清掉会把另一分段的
  **真**告警抹成"一切正常"（那比粘住更糟）。这条**未修**，如实记录。
- 变异目录未新增条目（加一条要同步 `EXPECTED_CATALOG_SIZE` 140→141 并牵动 README/llms.txt 的数字棘轮）。

## 1.3.21

**这一版有三件事：Hindsight 配置页从"只能看"变成"能改"；写入绕过棘轮从"一直红着没人知道"修到真绿；
以及 `/state` 三处"看起来正常其实在骗人"的地方。**

- **新写路由**：`POST /plugins/dsh-expert-team/hindsight-config`（与诊断 GET **同一路径**、同一命名空间，
  同样走 `registerLocal` 的本机来源守卫 ⇒ 跨站写 403、非 JSON content-type 415、非回环 Host 403）。
  它**不走**宿主的设置命名空间：那份 JSON 是 Hindsight 自己的真源（还认 `HINDSIGHT_CONFIG` 与默认路径），
  插件替它另存一份就是"同一个字段两个家"。
- **只改你提交的键**：读-改-写合并，**文件里所有未知/未来键逐字节保留**（升级后多出来的键、别人手写的
  字段，都不许因为"我不认识"被写没）；现有文件存在但不是合法 JSON 对象 ⇒ **拒绝写入**（盲目合并等于
  把你原有的内容整段写没）。
- **原子写 + 权限**：同目录临时文件 → `fsync` → `chmod 0600` → `rename`（同目录 rename 才原子；
  目录不存在则按 `0700` 创建，目录项也 fsync）。**校验不过 ⇒ 一个字节都不落盘**。
- **校验**：`serverMode` 只认 `cloud`/`self-hosted`/`daemon`；`apiUrl` 必须能解析为 `http(s)` 且
  **不能带 `/v1`**（Hindsight 自己会拼 `/v1/...`）；尾部斜杠会去掉，并且**写进 notes**（不是悄悄改）。
- **daemon 的强制地址如实说**：`serverMode=daemon` 时把 `apiUrl` 写成别的值 ⇒ **拒绝**并给出两条出路
  （同一请求里 `clear:["apiUrl"]`，或改用 `self-hosted`）；若文件里**本来就有**一个别的值 ⇒ 允许、不擅自删，
  但在 notes 与诊断报告里都写明"它不会生效、要清掉请显式清除"。
- **空串 ≠ 删除**：空/空白输入 = **保持原值不变**；清除必须是**显式**动作 `clear: ["apiToken"]`
  （白名单只允许清 `apiToken` / `apiUrl`）。
- **token 永不回显**：写模块对外的一切字段**只从 `parseConfigText()` 来**（它按构造只产出三个键，token
  只折算成布尔）；前端是 password 输入框、保存后立刻清空、从不预填。**错误信息同样不回显"用户提交的
  原值"** —— "哪个字段装的是 token"是个靠不住的判据（粘错栏就会漏），所以这条保证做成**结构性的**：
  回执里根本没有提交原文（唯一保留的派生值是 URL 解析器给出的协议名）。测试用"把哨兵 token 误粘进
  `serverMode` / `apiUrl` / `clear`"反向验证。
- **重启提示按事实说**：改了 `serverMode`/`apiUrl` ⇒「需重启 `dsh web`」；只改 `apiToken` ⇒
  「无需重启（401 时会重读）」；**没有任何改动 ⇒ `saved:false` 并显示"未写盘"**（不假报成功）。
- **模块边界**：写路径独立成 `lib/hindsight-config-write.js` —— 诊断模块**继续**保证"它不会写任何东西"
  （源码级断言仍在），写模块只从它 import（叶子纪律，不成环）。
- **测试**（`hindsight-config.test.mjs` 由六节扩到九节，**不新增测试文件**）：纯函数层钉"保留未知键 /
  校验拒绝 / 空串不改值 / 显式清除 / daemon 强制地址"；路由层在**临时目录 + `HINDSIGHT_CONFIG`** 上真落盘，
  实测文件 `0600`、目录 `0700`、被拒绝时盘上逐字节不变、回执与诊断响应全文不含 token 明文、
  跨站写 403 / 415 / 非回环 Host 403。全程不碰真实 `~/.hindsight`。
- **写入绕过棘轮：从"一直是红的却没人知道"修到**真绿且被 CI 强制****（同一轮里的第二件事）。
  - **两个事实叠在一起才让门禁失效**：`regression.fixtures/write-bypass-baseline.json` 写的是 `total: 0`，
    而真实值是 **4**（`lib/command.js` 的 runs-index 2 处 + 本模块 2 处）；同时 `.github/workflows/ci.yml`
    **故意不跑** `npm run gate`，`write-bypass-ratchet.test.mjs` 又只在**临时目录**里验脚本逻辑 ——
    真实仓库**从来没有任何一处会被比对**。于是从 2026-09-11 起，这道门禁在本仓一直是红的。
  - **分类先钉死**：runs-index 写的是 `runsIndexPath()` = `$DSH_HOME/expert-team/runs-index.json`
    —— **工作区之外**的**宿主状态文件**，不是工作区工件 ⇒ 不该走 `lib/artifact-writer.js`
    （那会套上工件归属门禁与工作区范围硬排除）。
  - **新增 `lib/host-state-file.js`**：宿主状态文件的**单一受控入口**（同目录临时文件 → `fsync` →
    `chmod` → `rename` → 目录项 fsync；默认 `0600`／目录 `0700`；失败清临时文件；唯一临时名）。
    `lib/command.js` 的 runs-index 与 `lib/hindsight-config-write.js` 都改成走它 ⇒ 两者的直写**归零**，
    `gate:bypass` 报 `0 / 基线 0 / 差值 0`（**没有去抬高基线**，脚本本身也拒绝抬高）。
  - **为什么这类写入不能用宿主现成的栅栏**（实测证据，不是猜测）：`dsh-base` 的 `cordis.patch.yml`
    挂的 fs 后端是 `@deepseek-ai/dsh-fs-sandbox`（不是 `fs-local`），`sandbox-policy` 默认
    `workspace-write` + `workspaceRoot = process.cwd()`，而该后端 README 与源码
    （`lib/index.js` 的 `FS_SANDBOX_DENIED`）写死"越出工作区即拒" ⇒ `ctx.fs` **够不到** `$DSH_HOME/...`。
    宿主的 `@deepseek-ai/dsh-atomic-write` 在插件目录下 `import` 解析不到（`ERR_MODULE_NOT_FOUND`），
    而本包承诺 `dependencies: {}` ⇒ 不能借它，只能把同样的语义在本模块里实现一份。证据写在模块文件头。
  - **让棘轮真的会被执行**：`write-bypass-ratchet.test.mjs` 增两节（**不新增测试文件**，仍 89）——
    ⑥ 在**真实仓库**（用仓库自己的基线文件）断言 `delta <= 0` 且 `baselinePresent === true`，失败信息带
    perFile 分布；⑦ **同源锁**：从脚本源码解析 `EXEMPT`，断言它**恰好**等于
    `['lib/artifact-writer.js', 'lib/host-state-file.js']`，并断言两个受控入口文件真实存在。
    这两节跑在 `npm run test:all` 里 ⇒ CI 从此强制它。
  - **如实记一处行为变化**：runs-index 文件权限由 umask 默认（`0644`）变为**显式 `0600`**（路径、内容、
    失败语义、并发语义都没动；它会话状态里带工作区路径，收紧属主可读与该文件的性质一致）。
    红→绿证据（临时造一处直写 ⇒ ⑥ 报 `delta=1｜分布：lib/vocab.js:1` ⇒ 逐字节还原 sha256 一致）
    与 ⑦ 的反向验证（往 `EXEMPT` 里塞第三个文件 ⇒ 当场红）都已实测。

**`/state` 的三处"看起来正常其实在骗人"**（真机 1.3.20 验收挖出来的 A/B/C 三项，同一轮里的第三件事）。

- **A · 幽灵 agent id（`subsPending` 恒 ≥1 的第二个根因，1.3.19 就有）**：真机 13 条 `STATE.members`
  被 `memberAgentIds` 解析成 **14** 个 id，多出来的是**角色名 `product-analyst`** —— `membersFromState`
  把 `role→id` 与 `id→role` 塞进了**同一个 Map 的键空间**，而 `isAgentIdLike` 当时只排除 `DEFAULT_ROLES`
  的 12 个**固定**角色（`product-analyst` 不在里面，它的首段 `product` 也不在）⇒ 角色名当 id 放行 ⇒
  `missingIds` **永久非空** ⇒ 每个节流窗口（120 s）打开都触发一次**全库 rescue 枚举**。两条一起上：
  ① **键空间按构造分离**（`membersFromState` 现在返回 `byRole` 只装角色、`byId` 只装 id，"用 id 反查角色"
  归 `byId`）；② 判据的角色词表改成 `KNOWN_ROLES ∪ ROLE_LABELS_ZH.values()`（同一真源 `lib/vocab.js`，
  不再抄 `DEFAULT_ROLES` 这个子集 —— `debugger` 就是这么漏过去的）。
- **B · 空结果被当成基线（1.3.20 引入的行为差）**：重启后宿主第一轮 `listChildren` 返回**空集**
  （它自己的索引还没热），旧实现无条件把它当基线缓存 `SUBS_ENUM_MIN_INTERVAL_MS`(120 s) ⇒ 真机面板
  **22:34 空、22:40 才自愈**。现在：`knownIds` 非空却拿到 0 行 ⇒ 记 `provisional`，按 `retryMs`
  （2 s 起、每次翻倍、上限 120 s；`DSH_EXPERT_TEAM_SUBS_RETRY_MS` 可覆盖，测试用它）退避重试，
  且这一轮**像"首次基线"一样在请求内等一小会儿**（仍受 800 ms 期限约束）⇒ 下一轮就自愈；
  `knownIds` 本来为空 ⇒ 空集是**合法基线**，不重试风暴；空结果**不冲掉**已有的非空行（旧实现会把
  95 行直接覆盖成 0 行）。如实上报：`cut='warming'`（**不进 degraded**，"细节不可得"由 `subsPending`
  表达），真被期限截断时仍优先 `deadline`。
- **C · 非法段名静默回落成 summary**：`?section=roles` 这类打错的探测以前返回一份**看起来完全正常**的
  summary 载荷 —— 我本人据此把 summary 的耗时当成了"roles 段的耗时"写进验收结论（"两种零分不开"的
  又一例）。现在纯函数如实列 `invalid` + `valid`，**路由在任何 await 之前 400** 并回执合法清单；
  缺省 / `all` 的兼容性不变。
- **同机 A/B 实测**（临时 DSH_HOME + 真 `sessions` 软链 + 同一个 run：`php/liangge` 的
  `有一个系统需要重构-141003`，`DSH_EXPERT_TEAM_STATE_PROFILE=1`）：

  | 指标 | 旧（1999c66） | 新 |
  |---|---|---|
  | `subsPending`（稳态） | **1**（幽灵 id） | **0** |
  | `profile.subsCounters.enumCalls`（冷启动 / 窗口重开） | **1 / 2** | **0 / 0** |
  | 冷启动 `agents` | 0 → 95 | 0 → 95 |
  | `subs` 步耗时（当时只能由 profile 各步与总耗时之差反推，见下） | ~193 ms（窗口重开那发） | ~4 ms |

  同一轮也确认**没有把 1.3.20 的提速弄回去**：`?section=summary` 5.4–7.3 ms（中位 ~5.8 ms）、
  `?section=people,feed` 稳态 8.1–12.6 ms，`agents=95` / `stateMembers=13` 不变。
  **诚实边界**：窗口重开那一发的**总耗时**新旧都是 ~3 s 量级，因为它在**冷实例**上由 `wfLabels`
  （~0.8–2.7 s）与 `roles` 突发读主导 —— 那不是这两处修复的目标；修复消掉的是 `enumCalls` 那一项
  （旧代码最多为此付满 800 ms 期限）。

- **`profile` 键空间：分步耗时与附带账本不再同名互相覆盖**（可观测性瑕疵，1.3.20 就在）：
  `mark('subs')` 写 `profile.subs` = **该步耗时**（数值），而 subs 段的计数器对象**也叫 `subs`**，
  合成时后者盖掉前者 ⇒ 那一步的耗时在 profile 里**根本看不见**（上面表里那一行就是这么被迫用
  "各步之和与总耗时之差"反推的 —— 用算术补测量，而不是读测量）。现在计数器改名 **`profile.subsCounters`**，
  **两者同时可见且命名无歧义**；合成统一走 `assembleStateProfile()`，它**结构性地**不许撞名：
  真撞了就保留步耗时（测量值丢了就没法复现）并把撞名如实记进 `profileKeyCollisions`，**绝不静默覆盖**。
  只在 `DSH_EXPERT_TEAM_STATE_PROFILE=1` 时可见，默认响应体不变。
- **`state-perf-guard` 的"索引落盘"断言：硬等改成轮询 + `saveErrors === 0`**（CI 假红修复）：
  旧断言是"防抖 1 500 ms vs 硬等 1 700 ms"，只剩 200 ms 余量；runs-index 改走原子入口后多了一次
  `fsync`，CI 一忙就把这点余量吃掉 ⇒ 报"没落盘"。但真因**不是写失败**（`saveErrors: 0`），而是
  **还没写完** —— 现在轮询（每 25 ms、上限 6 s）并在失败信息里带实际等待时长，同时补一条
  `saveErrors === 0` 把"写失败"与"还没写完"分开（这两种零必须分得开）。
- **文档数字归位**：README / README.en 里那句"修复后的端到端数字**待实机复测**"换成**真机实测值**
  （`summary` 中位 3.5–5.8 ms、`people,feed` 稳态 4–13 ms，1.3.19 约 280 ms/次 ⇒ 约 70×），
  `llms.txt` 的"84 个测试文件 / 138 条变异"归位为 **89 / 140**，并把 `llms.txt` 的可引用事实
  （包名 / 宿主下限 / 角色数及逐 id 清单 / 阶段数）纳入 `docs-integrity` 棘轮。

## 1.3.20

**`subs` 段：把那 800 ms 的期限变成真的**（`?section=people,feed` 真机 2,680–2,724 ms ⇒ 有界）。

- **根因（可复核）**：`listSubagentStatusBySession` 里那句 `await runtime.listChildren(root)`
  **不受任何节流管辖**；而宿主实现（`@deepseek-ai/dsh-subagent` 的 `list-children.js` →
  `prepareListing`）**无条件**先做一次 `sessionQuery.listSessions()` —— 全库枚举（本机 475 条
  artifact，每条 `lstat + stat + 读首行`）。真机 profile 实测：`people,feed` 2,686 / 2,724 / 2,697 ms，
  其中 `profile.subs` 2,680 / 2,717 / 2,686 ms（≈100%）；而 `SUBS_ENUM_DEADLINE_MS` 只在
  "**被 await 的那段返回之后**"才被检查 ⇒ 期限是**装饰性**的。
- **改法**：热路径只读**内存**（活子会话 `sessions.list()` + 上一次预热留下的行 `SUB_ROWS_MEMO`）；
  `listChildren` 挪到**后台预热**（同一 root 同刻只跑一个，结果落备忘，顺带把 header 灌进永久备忘）。
  只有"从没有过基线"的那一轮会按期限等一小会儿（机器快/库小时 ⇒ 首个响应就是完整的）；
  等不到 ⇒ 如实 `cut='deadline'`（真截断 ⇒ 进 `degraded`），后台继续跑，下一轮（≤一个轮询间隔）就有基线。
  备忘过期只触发**后台刷新**、从不等 ⇒ `cut='warming'`（**不是失败**：成员不丢，细节由 `subsPending` 表达）。
- **期限现在真的会咬人**：`listChildren` 慢过期限时，响应 **121 ms** 就返回（测试里用一个"挂 3 s 的桩"
  钉死；旧实现必须等满那 3 s）。rescue 枚举也改成**先看预算再起手**：期限已过 ⇒ **一次都不发**
  （旧实现会先发起 2.7 s 的全库枚举、读回全部结果，然后在第一行上才发现超期）。
- **节流间隔 30 s → 120 s**：这个窗口现在同时管"预热刷新"与"rescue 枚举"。活代理状态仍然**实时**读
  （`sessions` / `agents` 注册表赢），且备忘行**不再被就地改写**（否则"此刻的状态"会被写进快照，
  某个 id 结束后就顶着陈旧值）。
- **可观测**：profile 负载新增 `subs` 汇总（`cut` / `rowsHits` / `rowsMisses` / `liveRows` / `warms` /
  `warmErrors` / `warmTimeouts` / `warmMs` / `memoHits` / `memoWrites` / `enumCalls`）——
  "热路径到底还去不去做那次全库枚举"从此是**数字**，不是注释里的承诺。
- **棘轮**：`state-bounded.test.mjs` 新增三条（挂起桩 ⇒ 到点即返回、预热一次后续请求零调用、
  期限已过零枚举），并把旧断言"期限到点**立即停**"改成更强的"**一次都不发**"。

## 1.3.19

**文档与 CI 工具的三件收口**（纯文档/工作流，**不改任何产品代码**）。

- **更正：本文件里 `## 1.3.17` 与 `## 1.3.16` 曾被追加到文件末尾**（挂在 `## 1.1.0` 之后），
  违反"最新在上"的约定，**且已随 1.3.18 发到 npm**。本版把两节**原样归位**到
  `1.3.18` 与 `1.3.15` 之间 —— 已用脚本证明**搬前/搬后 25 个版本节内容逐字节一致**（只动位置）。
  自本版起有断言防回归（见下一条）。
- **新增 `docs-integrity.test.mjs`**（进 `test:all`），钉住四类"文档与实况脱节"：
  ① 本文件首个版本节 == `package.json` 的 version；② 版本节**严格降序**（语义化版本比较，不是字符串比较）；
  ③ 无重复版本节；④ **活文档里的「NN 个测试文件」/「NN 条变异」必须等于实数** ——
  单一真源分别是 `scripts["test:files"]` 与 `regression.fixtures/mutations.json`；
  **不扫本文件**（那是历史记录，写的就是当时的值）。四条都带**反空转**断言
  （解析不到 ⇒ 判红，不允许"零标题/零数字"静默通过）。
  它上线即抓到 **7 处过期数字**：`README.md`/`README.en.md` 各写"84 个测试文件"（实际 89）、
  各写"138 条变异"（实际 140）、CI step 名写"75 个测试文件"。
- **CI step 名不再写死数字**：`全套测试（75 个测试文件，零依赖）` → `全套测试（零依赖、无需 install）`
  —— 治本：数字不再会漂。
- **新增零依赖 runner `scripts/run-tests.mjs`**：测试清单仍是**单一真源**
  `scripts["test:files"]`（同一串 `node X.test.mjs && …`），`test:all` 改为 `node scripts/run-tests.mjs`。
  它**逐文件跑、每个文件的输出实时透传**（CI 日志形态不变），结束时**汇总一次**：文件数、总耗时、
  失败清单，以及**每个失败文件的最后 30 行**。语义等价（任一文件失败 ⇒ 退出非 0），
  但**不再"一红遮八十"**：旧 `&&` 链在第一个失败处就停 —— 2026-09-15 排查真机 CI 红时
  "31 秒就失败却看不到任何失败细节"正是它。另有**反空转**：清单为空 / 清单里的文件不存在 ⇒ 直接判失败
  （不允许出现"零测试报绿"）。
- 验证：`npm run test:all` **EXIT=0**（**89 个测试文件**）；`rename-package --check` 绿；
  实测演示：把一处断言反转（令**第 2 个**文件失败）⇒ runner **仍跑完其余文件**、汇总报出该文件最后 30 行、
  退出码非 0；还原后全绿。

## 1.3.18

**记忆后端（Hindsight）的只读诊断面板**（一期：只"看"，**不改它的任何行为**）。

- 背景：用户的两类记忆故障都发生在**服务端**，客户端此前只把原始 JSON/HTML 抛出来 ——
  `… -> 500 {"detail":"could not resize shared memory segment … No space left on device"}`
  （服务端 PostgreSQL 分配共享内存失败；自托管最常见成因是容器 `/dev/shm` 只有 64 MB）
  与 `… -> 403 <!doctype html>…网站防火墙…`（**WAF 返回 HTML 防火墙页**，**不是 token 问题**）。
  两者此前只能看到一坨原文 ⇒ 用户不知道该改哪里。
- 新路由 `GET /plugins/dsh-expert-team/hindsight-config`（走 `registerLocal` 的同源守卫；**只读**）：
  读配置真源 `HINDSIGHT_CONFIG || ~/.hindsight/coding-agent.json`（只输出 `serverMode` / `apiUrl` /
  **token 是否已配置**）、读诊断日志尾部（`diag.jsonl`）、**启发式分类 + 可操作 hint**；
  **只有 `?probe=1` 才**探一次连通性，且**任何 HTTP 响应（含 401/403）都算「可达」** ⇒ "连通 ≠ 鉴权"。
- **错误分类**（两类真实故障各自成类、不混成一个）：`waf-blocked`（403 + HTML 防火墙页 ⇒ 查 WAF/白名单，
  **不是 token**）· `server-shm-or-disk`（PG 共享内存/磁盘 ⇒ `--shm-size=1g`、`df -h`、并行度）·
  `server-5xx` · `auth`（401/403 且无 HTML）· `unreachable` · `unknown`。
  **分类是启发式提示、不是断言**（hint 的措辞如实说明）。
- 设置页新增「记忆后端（Hindsight）· 只读诊断」块：配置路径（可复制）· 形态 · 地址 ·
  **token 是否已配置（值不显示）** · 本工作区 bank（`coding-agent::<workspace>`）· 最近一条失败
  （分类 + 处理建议）· 可选的一次连通性探测；并写明**重启语义**（改 `serverMode`/`apiUrl` 需重启
  `dsh web`，只改 `apiToken` 免重启）。
- **两条硬纪律（有测试盯着）**：① **只读** —— 模块内没有任何写入 API、路由**只暴露 GET**、界面无写入控件；
  ② **token 值绝不回显** —— 只给布尔，连长度/前后缀都不给（测试用哨兵串断言**响应全文不含它**）。
  另外：**不带 `?probe=1` 时一次网络请求都不发**（进设置页不会去打服务端）。
- `inject_empty`（召回为空）**不算失败** —— 与本仓"两种零必须分得开"的纪律一致（`deferred`/`unresolved` 同理）。
- **诚实边界**：本版只做"看"，**不写任何文件、不改 Hindsight 的行为**（配置仍由它自己读）；
  三种形态的**写入**（读-改-写合并 / 0600 原子写 / 明确重启提示）在**二期**。
- 顺带修 README FAQ 两处**被串行**的条目（"浮层/画布很慢"答案的尾巴被误粘到"reasoning effort"那条后面，中英各一处）。

## 1.3.17

**重活有界化 + 「为谁而做」前置与其主视觉。**

### 性能：把两段最贵的活变成"有界"（不是"更快"）

真机基线（30+ 子代理的重会话，用户实测）：`?section=people,feed` 单发 **5.4–9.2 s**，分段
`subs` **2.9–3.7 s**、`roles` **2.4–5.5 s** —— 两段都**没有上限**，请求还压在事件循环上
（`summary` 与重活并发时从 16 ms 涨到 **772 ms**）。

- **`subs`**：枚举整棵 sessions 树是最贵的一步 ⇒ 两次之间至少 N 秒
  （`DSH_EXPERT_TEAM_SUBS_ENUM_MIN_INTERVAL_MS`，默认 30 s），窗口内**零枚举**；另给枚举期限
  （`DSH_EXPERT_TEAM_SUBS_DEADLINE_MS`，默认 800 ms），到点即停。被挡住的 id **不丢成员**：
  它只是没有 header，按既有口径如实显示"细节不可得"（不假装 0）。
- **`roles`**：读 MB 级子会话日志很贵且**不紧急** ⇒ 实时路径**默认零读**，未知角色如实显示为
  **待解析**（新字段 `rolesPending`，替代旧名 `rolesDeferred`；客户端**真的渲染**它），解析交给
  低频后台（每轮 ≤`DSH_EXPERT_TEAM_ROLES_PER_BURST`（默认 1）条、两次间隔
  ≥`DSH_EXPERT_TEAM_ROLES_MIN_INTERVAL_MS`（默认 30 s）），期限
  `DSH_EXPERT_TEAM_ROLES_DEADLINE_MS`（默认 600 ms）。已解析结果永久缓存 ⇒ `rolesPending`
  **单调下降收敛到 0**（旧实现每请求从零重算 ⇒ 实测 16→40 **上涨**）。
- **噪声纪律**（新）：**节流不是失败**，绝不每轮进 `degraded` —— 节流窗口内每次轮询都会命中，
  否则面板会长期挂一个降级标记，把真告警一起降权。节流的事实由 `subsPending` / `rolesPending`
  诚实表达；`degraded` 只承载**真截断**（`subs:deadline` / `roles:deadline`）。"缺块 ≠ 空数据"不变。
- 护栏：新增 `state-bounded.test.mjs`（13 条）钉死"零枚举 / 期限即停 / 零读 / 收敛 / 字段单一真源
  且被渲染 / 节流不进 degraded"。
- 顺带修两处**源码级断言与文本强耦合**（加五行代码就假红，属"断言失去判据对象"那一类）：
  `run-ownership` 的固定 2600 字符窗口改为**语义锚点切片**；`state-sections` 的正则改为只表达
  意图（不再绑死参数表）。**断言本身一字未改**。
- **诚实边界**：端到端墙钟需实机复测（本机装不进运行中的宿主）；本版给的是"机制级证据 +
  单位成本账"。默认值都可用上面的环境变量覆盖 —— 想更激进就调小间隔。

### 文档：「为谁而做」前置 + 主视觉（图 1）

- 「为谁而做 / Who it is for」提到 hero + 指标行之后、`速览` 之前（中英同序）；
- 新增 `docs/images/who-is-it-for.svg`（中）与 `.en.svg`（英，同布局同生成器）：顶带主张
  「一句话 → 一支完整技术部」、左带三类对象、主带 **12 个岗位卡 4×3**、
  「**你 · lead**」橙色胶囊**独占一带**、底带诚实边界；纯矢量、系统字体栈、配色克制；
- **保留**「岗位 → 角色 → 做什么」对照表（图下方）：**图给冲击力、表给检索**（表格是机读文本，
  比 SVG 里的字更可靠）；图号顺延为 图 1…图 8（中英一致、无重复）；图用绝对地址 + 关键词 alt；
- 自检：包围盒估算 → 两两相交 → 带约束 → 越界 → **文字溢出父容器**；首轮抓到英文 chip 超框
  16.8px 并修掉，最终两语言 无相交/无跨带/无越界/无溢出 + `xmllint` 良构；渲染由父会话浏览器核对。

## 1.3.16

**三件收尾：`/state` 重活的最大一段（`subs`）、冷启动、以及 R1 的"bash 绕过"坦白。**

### A. `subs` 2,398 ms —— 根因不是缓存不够，而是"永远查不完"

- **真机 profile 定位**：重活 `?section=people,feed` 单发 3,295 ms = `subs` **2,398** + `roles` 874 + 其余 ~2。
- **根因（真 bug）**：`STATE.members → membersFromState().byRole` 这个 Map **同时**存了
  `role→agentId` 与 `agentId→role` 两种键，而调用点直接取 `.values()` ⇒ **一半是角色名**
  （`backend` / `reviewer`）。角色名永远不可能是 session header 的 id ⇒ `missingIds` **永久非空**
  ⇒ **每个请求都重新枚举 475 个 artifact**，`SUB_HEADER_MEMO`（1.3.11 加的按 id 备忘）因此形同虚设。
- **修法**：新增 `memberAgentIds()`（只取真 id）并在调用点使用；`isAgentIdLike()` **按角色名精确排除**
  （等于角色 id，或首段是角色 id 的 `frontend-F4`/`reviewer-R1` 这类带后缀标签），**不按长度猜**
  —— 长度阈值会误伤短 id（`ended-x`/`live-1`），那才是真丢数据。函数内**再兜一道过滤**，
  防止未来调用方又把角色名传进来。顺带修掉 `buildRoleSubMap` 把 id 当角色的同一处根因。
- **效果**（进程内、可复现）：同一份数据第二次请求 `listSessions` **调用 0 次**（原为每次 1 次）。

### B. 冷启动 1,313 ms → 打**逐 run 戳缓存**（含落盘）

- **真机 profile 定位**：重启后第一次 `?section=summary` = 1,313 ms，其中 `runs+select` **876 ms**
  （每个 run 都要读 `STATE.json` + `TASKS.json` 再算 health/violations/owner）；随后 267 ms → 17 ms。
- **修法**：按**每个 run 自己**的 `STATE.json`/`TASKS.json` 的 `(mtimeMs, size)` 作失效键缓存"列表行"，
  索引**落盘**到 `$DSH_HOME/expert-team/runs-index.json`（可用 `DSH_EXPERT_TEAM_RUNS_INDEX` 覆盖位置）
  ⇒ **重启后第一次**也只是 stat 校验 + 命中，不必从零算。
- **为什么不能只戳 run 目录**：改文件**不会**改父目录 mtime（只有增删条目会）⇒ 那样会读到旧阶段/旧计数。
  戳到文件本身才是"看到的就是真的"。
- **实测**（进程内、`/tmp` 索引）：第一次算 5 个 run 并落盘 2,558 B；**模拟重启后第一次 1 ms、命中 5、零重算**；
  只改一个 run 的 `STATE.json` ⇒ **恰好重算那 1 个**；新增 run ⇒ **立即可见**。
- **顺带修**：`team/` 根下的**普通文件**（`CODEINDEX.json` / `LEARNINGS.md`…）过去被当作 run 读
  `STATE.json` ⇒ 面板 run 下拉里出现一串假的 "broken run"（画布上真能看到）。现在**只列目录**。

### C. R1 的 `bash` 绕过：**只报不拦**（刻意不阻断）

- R1 硬门禁只覆盖 `write`/`edit`；持 `bash` 的 backend/frontend/researcher/qa/dba/devops 理论上可
  `cat > SPEC.md` 绕过。**静默绕过**违背本仓纪律，但静态判断 bash 写目标不可靠（重定向/变量/子命令）
  ⇒ 新增 `lib/artifact-redirect-watch.js`：挂在 `tools/post-execute`，**只在**"命令里明显写向
  `<team 根>/<runId>/<已知工件>`"时**留痕一行 + onEvent**。
- **绝不**阻断、**绝不**改结果、**绝不**抛错（沿用"监听器不得成为故障源"的纪律，有源码级禁令断言）；
  含变量/`/dev/null`/工作区代码/更深路径一律**不命中**（宁可漏报，不可误伤）。
- 已知工件名来自**两处既有真源的并集**（`ARTIFACT_TEMPLATES` ∪ `ARTIFACT_OWNERS`）—— 同时把模板清单
  提升为模块级单一真源 `ARTIFACT_TEMPLATES`，`authority` / `artifact-ownership` 两组断言改为**读这份真源**
  （原先按源码字面量解析，重构后会"失去判据对象"—— 那比断言失败更危险，它看起来像通过）。
- **验收样例**：7 个命中形态（`cat > SPEC.md`、`>>`、`tee`、`tee -a`、带引号绝对路径、`2>`）
  + 9 个不命中形态（工作区代码、`/tmp`、无写目标、工作区根的 `SPEC.md`、非工件名、含变量、
  `/dev/null`、只读命令、更深路径）全部符合预期（`artifact-redirect-watch.test.mjs`）。

### D. 会话模型 effort 预检（**只告警，不阻断**）—— 一次真实故障的定性

- **故障现象**：`model "deepseek-flash" does not support reasoning effort "low"`。**不是插件的错，
  也不是宿主缺 `low`** —— 是用户 `~/.dsh/settings.yaml` 里会话默认路由（命名空间 `agent-default-model`）
  的模型条目**漏写 `reasoningEfforts`** ⇒ 宿主能力表里该模型只剩 `off` ⇒ **任何**显式 effort 都被拒
  （`dsh-llm` 的 `resolveCallWithInfo`：`reasoning === undefined` 时只要传了 `reasoningEffort` 就抛
  `UNSUPPORTED_REASONING_EFFORT`）。而本 preset **8 个角色声明 `high`、4 个声明 `low`** ⇒ 该路由下
  **12 个角色全会失败**；"只有 low 报错"是假象（先派谁先报谁）。宿主在**任何网络 I/O 之前**就拒。
- **插件能做什么 / 不能做什么（如实写）**：派工由宿主 `tool-subagent` + LLM 运行时执行，插件**无法**
  在派工前改变宿主行为；能做的是**提前一行告警** + 给出修法。因此本项**只告警、不阻断、不改 preset 的
  effort 分档**（那是设计意图）。
- **实现**：新增 `lib/effort-preflight.js`（纯函数判定 + 有界重探接线）：读 preset 声明的 effort（真源，
  按行正则，不引 YAML 解析器）→ 读宿主公开入口 `agentDefaultModel.currentSelection()` 与
  `llm.resolveModelInfo(provider, model)` → 覆盖不全就**打一行**（含"改哪个命名空间/字段/值域"）。
  **读不到/抛错一律静默**（fail-open）；一次加载最多一行；服务晚挂则 `ctx.inject` 事件驱动重探。
- **`scripts/validate-agent-preset.mjs`** 补**值域**校验（`reasoningEffort ∈ off/low/high/max`）+ 结尾指路
  （脚本**不读用户机器**，只校验 preset 侧）。
- **文档**：README 中英 FAQ 各补一条（自然语言问句，便于检索）+ `llms.txt` 一行故障排查指针。
- **测试**：`effort-preflight.test.mjs`（真源分档 8/4 / 判定矩阵 / 只报一次且可操作 / fail-open 静默 / 只告警不阻断）；
  变异体 `M140-effort-preflight-blind`（缺档也不报 ⇒ 预检变睁眼瞎）**已实测**能杀死测试（5 条断言失败）。
### 其它

- 新增变异体 `M139-artifact-redirect-watch-blind`（候选提取恒空 ⇒ 观测器变睁眼瞎），
  catalog 139 条；**已实测**注入后该测试 **10 条断言失败**、还原后逐字节恢复。
- 测试文件 **85 个**；`npm run test:all` EXIT=0。

## 1.3.15

**R1 从"协议约定"升级为 `write`/`edit` 通道的硬门禁**（写盘之前拦）+ 三处文档口径改准。

- **门禁语义：创建放行、覆写才拦。** 判据只需一次存在性查询、**不读内容**，因此可以挂在宿主
  `tools/pre-execute`（**写盘之前**，`{kind:"deny"}` 会短路在 dispatch 之前 ⇒ 真拦得住），
  与既有的 `post-execute` 内容级校验（台账/规格边界）分工并存、互不冲突。
  为什么必须"创建放行"：`SKILL.md` §3 要求**首个成员**一次性把 13 份骨架落到 `team/<run-id>/`，
  其中大多数**不属于它** —— 天真的"角色 ≠ 负责人就拦"会**直接打死建 run**。
- **唯一机读真源**：`lib/artifact-ownership.js` 的 `ARTIFACT_OWNERS`（"哪份工件归谁"只有这一份）。
  表格从两张真源推导（`SKILL.md` 的角色/产出表 + `WORKSPACE.md` 的文件/维护者表），
  口径是**宁可漏拦、不可误伤**：真源有歧义/多负责人就取宽松（`PLAN.md` = pm/architect/dba），
  `STATE.json`/`ROSTER.json` **显式为空数组**（运行时专属 ⇒ 角色一律不得覆写），
  "lead 口述 + 指派成员落盘"的那几份（`TASK.md`/`任务看板.md`/`SUMMARY.md`/`RUN.log.md`/`RETRO.md`）**不限制**。
- **fail-open 的每一种理由都有断言守着**：角色认不出、存在性查不到、目标不在 run 目录、非 `write`/`edit`、
  终态 run、门禁自身抛错 —— 一律放行，且**降级必留痕**（`ownership-gate-degraded`）。
  真实事故教训（`post-execute` 签名写错曾让**全工具瘫痪**）在这里被写成断言：门禁**绝不允许**成为工具故障源。
- ⚠️ **诚实边界**：只覆盖 `write`/`edit` 通道。preset 里持有 `bash` 的角色（backend/frontend/researcher/
  qa/dba/devops）理论上可用重定向绕过；**首版刻意不对 bash 参数做启发式检查**（易误伤）。
  对外表述应为"normal 通道有门"，不是"不可能违反"。
- **测试**：新增 `r1-ownership-gate.test.mjs`（判定矩阵 + 接线断言 + "所有权表只有一份"的单源棘轮）；
  `artifact-ownership.test.mjs` 扩到 8 条，新增 **F/G 双向一致性**（表→真源防发明拼错；真源→表防漏项）；
  变异目录 **+M138**（表失效 ⇒ 门禁静默失效 ⇒ 三处断言必红）。
- **文档改准**：
  ① `WORKSPACE.md` 的 `STATE.json.members` 示例原写作 `"backend:<subagentId>"`（**与代码相反**）
  ⇒ 改为 `<agentSessionId>:backend` 并标注真源（`ROSTER.json.members` 的对象形状是另一回事，未动）；
  ② `SKILL.md` 的 R1 段补"机读真源"与上述诚实边界；
  ③ **更正两版 README 里一处不成立的强声明** —— 原文写"`mutation-catalog` 要求每个变异体都至少被一个测试杀掉"，
  而 CI 实际只校验目录**形状**（id 唯一 / `find` 恰好命中一次 / 目标测试存在 / 条数一致），**变异体需手动注入**；
  同时把两处数字改准（测试文件 **84**、变异 **138**，中英与 `llms.txt` 一致）。

## 1.3.14

**性能收尾：同一时刻至多一条重活 + profile 补账**（性能修复 #4）

- **真相换了一次**：上一版（1.3.13）把首屏从 3.4 s 打到 9–16 ms ✓，但真机连续采样发现
  **重分节单次 4 805 ms、每 ≥6 s 一次**，而且**重活在飞时 summary 被拖到 772 ms**。
  本轮先补账、再按数据改。
- **profile 补账（`DSH_EXPERT_TEAM_STATE_PROFILE=1`）**：原先只有 `runs+select / subs / wfLabels / roles / tail`
  五个点，其中 `tail` 把"从角色解析之后到回响应"的**全部**工作都吞进一段（真机上那段约 2 s 无账）。
  现按执行顺序补齐：`people-enrich`（过滤/映射/登记/workflow 元数据/enrich）、`agents`（agents 映射 + 实时投影）、
  `assemble`（违规/schema 校验/告警）、`artifacts`（`RUN.log` 尾 + git）、`tail`（持久化 + 序列化）
  ⇒ **账目逐段对齐，不再有"无账的 2 秒"**。
- **`feed` 也依赖 subs**：原先只有 `want('people')` 才算 subs，于是单独请求 `section=feed` 会**静默返回空 feed**
  —— 典型的"两种零分不清"。现在 `needSubs = want('people') || want('feed')`，该花的一次枚举照花。
- **新增两道上限（都带如实降级）**：
  - `DSH_EXPERT_TEAM_ARTIFACTS_DEADLINE_MS`（默认 2 500 ms）：artifacts 段要读 `RUN.log` 尾、还要跑 `git`，
    是**全链最不可控**的一段。超期限就跳过，并如实记 `artifacts:deadline`（读完日志再超就记 `files:deadline`），
    跳过时**不写**那些键 —— 缺块 ≠ 空数据。
  - `DSH_EXPERT_TEAM_MAX_FEED_AGENTS`（默认 60）：feed 按子代理条数封顶，被挡住的条数记 `feed:<n>`。
- **客户端：重分节改为"只拉当前可见子标签那一块"**（此前无条件每 ≥6 s 拉 `people,feed,artifacts`）：
  - `team`（人）→ `people,feed`；`tasks`（事）→ `people,feed`；`info`（料）→ `artifacts`；
    **`board`（盘）→ 不拉任何重分节**（它只渲染 `runs[]`，而 runs 在 `summary` 里就有）；
  - 「事」点开任务详情（需要 `files`/`logTail`）时才**一次性**补拉 `artifacts`，不常驻；
  - 映射收敛成**只有两个 canonical 重分节 URL**（`people,feed` / `artifacts`）⇒ `stateHub` 的同 URL 在飞合并
    能把面板、画布、徽章压成**同一条**。
- **徽章不再与「料」标签并发两条重活**：徽章原先一直自己订阅 `people,feed`（2.5 s 一拍 ⇒ 重活常驻）。现在
  面板/画布开着时由它们**发布**同一份 payload（`publishToLive`，发布时**合并**：缺块 ≠ 空数据），
  徽章只在**无人发布**时才自己轮询，且节奏放宽到 **10 s**（子代理出现时另有 `liveTick()` 主动催一次）。
- **真机数字的解释（诚实标注口径）**：`4 805 ms ≈ 2 × 2 400 ms` —— 当时画布同时订阅了 `people,feed` 与
  `people,feed,artifacts` 两条**不同 URL** 的重活，服务端在同一事件循环上串行处理 ⇒ 各自看着慢一倍，
  并把 `summary` 拖到 772 ms。本轮把重活收敛成"同一时刻至多一条"，这类并发在结构上不再可能。
- 本机可复现的旁证（真实 run、进程内计时）：`snapshotRun` **1.3 ms**、`runLogTail` **0.3 ms**、
  `liveFiles`（git）**0.3 ms 冷 / 0.0 ms 命中缓存** ⇒ artifacts 段**不是**那 2 s 的来源，
  与"并发才是主因"的判断一致。
- 端到端复测仍归用户（本机装不进运行中的宿主）：预期**同一时刻只有一条重活**、
  `summary` 在重活在飞时仍为**十毫秒级**（此前 772 ms）、停留在某标签时后台不再出现不相干分节。
## 1.3.13

**渐进式状态：`/state` 支持 `?section=`，首屏与会话体量解耦**（性能修复 #3）

- 背景（真机实测，`DSH_EXPERT_TEAM_STATE_PROFILE=1` 分步）：完整负载里 `subs` **1 327–1 388 ms**、
  `roles` **638–869 ms**、`runs+select` 15–21 ms、`tail` 3 ms；重会话（20+ 子代理、仍在活跃写日志）
  总耗时 **2.1–6.2 s**，成本随「子代理数 × 日志体量」线性增长。
- 新增 `?section=summary|people|feed|artifacts`（逗号可多选；**缺省或 **ALL** = 完整负载、字段语义不变**
  ⇒ 老客户端/脚本/既有测试不受影响）：
  - `summary`（首屏用）：阶段/进度/计数/违规/告警 —— 真机 `snapshotRun` 中位 **0.3 ms**；
  - `people`：子会话清单/角色/成员时间线（最贵的那两块就在这里）；
  - `feed`：每 agent 最近事件；`artifacts`：`RUN.log` 尾 + 工作区改动文件。
- **上限 + 如实降级**：角色解析硬上限 `DSH_EXPERT_TEAM_MAX_ROLE_SUBS`（默认 60；超出部分如实进
  `degraded: "roles:<n>"`）；people 软期限 `DSH_EXPERT_TEAM_PEOPLE_DEADLINE_MS`（默认 2500 ms；超时跳过
  workflow 元数据并记 `wf:deadline`）。响应新增 `sections`/`degraded`/`degradedReason`（缺块 ≠ 空数据）。
- **副作用修正**：`summary` 路径不再触发「派工即登记」写 `STATE.json`（原先每轮询都可能因空 `subById`
  算出"清空成员"而覆写工件）⇒ **摘要轮询是纯读**。
- 客户端：**一快一慢双订阅**（`summary` 按 `pollMs`；`people,feed,artifacts` ≥ 6 s）＋
  `mergeStatePayload` **合并**（摘要那一拍不再抹掉已知成员）；`stateHub` 改为**按 URL 各自计时**
  （`stateHubBaseOf/DueAt`，tick 只发已到期的 URL）—— 旧实现"全局取最小 base、每 tick 拉全部 URL"
  正是"慢端点被快钟拖着跑"的根源。
- 口径对齐（同批）：`templates` 常量与两个 e2e 的"run 必需文件"清单**语义不同、关系确定**，
  由 `artifact-ownership.test.mjs` 的 **E 断言**钉死（常量 ≡ 模板目录；e2e 清单 ≡ 常量 ∪ `RUN.log.md`）；
  README/README.en/llms 写实 `METRICS.md` 的来源与位置（**`team/` 根的聚合快照**，`/team learn` 产出），
  并补一句 **R1 工件归属**（工件由产出它的角色自己写；lead 只读门控）。
- 验证：`npm run test:all` EXIT=0（**82 个测试文件**；新增 `state-sections.test.mjs`）；
  变异目录随源码文本**同提交**更新（`M70` 的 `find` 串）。

## 1.3.12

**面向"可被 AI 检索与引用"的文档与元数据补齐**（纯文档/元数据，代码与 1.3.11 完全相同）。

- README（中英各自对等）新增：
  - **速览 / At a glance** 事实表：包名 · npm · 仓库 · 宿主版本 · 运行时依赖 · Node · License · 一行安装 · 一行上手 · 过程产物路径 · 本机数据路径；
  - 一句**同义词行**（dsh 插件 · DeepSeek Harness 多智能体 · agent team · orchestration · 角色化 subagent · DAG 并行 · 阶段门控 · 质量门禁 · 工件留痕）—— 自然成句，不堆砌关键词；
  - **常见问题 / FAQ**：用自然语言问句覆盖「是什么 / 与"一个 agent 硬做"的区别 / 是否必须装别的插件 / 支持哪些 dsh 版本 / 数据放在哪 / 怎么卸载 / 会不会联网 / 支持哪些模型 / 不切 preset 能否用 / 打开很慢怎么办」；
  - **术语 / Glossary**：12 角色 ↔ 代码 id、9 阶段 ↔ id（以 `lib/vocab.js` 为唯一真源）、主要工件清单；
  - 主要小节标题改为**双语**（安装 / 依赖与推荐插件 / 快速上手 / 自定义预设 / 常见问题 / 术语）。
- **图片 alt 文本**全部换成带关键词的描述性文案（此前偏短 —— alt 是可机读文本，不该白丢）。
- 「快速上手」的命令块改为 **14 行速查表**（命令 + 一句话用途），措辞以 `lib/command-parse.js` 的 `USAGE` 为真源。
- 新增仓库根 [`llms.txt`](https://github.com/yangdcm/dsh-expert-team/blob/main/llms.txt)：按 [llmstxt.org](https://llmstxt.org) 约定给 LLM 用的索引 —— 事实块（可逐条核对）+ 文档链接（只列仓库里真实存在的文件）+ 诚实边界；README 顶部加一行指路。
- `package.json` `keywords` 补 4 个：`role-based` / `spec-driven` / `dag` / `agentic-workflow`（`description` 未动）。
- GitHub 仓库 topics 补齐：`ai-agents` / `agent-orchestration` / `multi-agent-systems` / `llm` / `cordis` / `code-generation` / `workflow-automation`。

> 两条**没有做**的（有意）：不写隐藏关键词/meta 标签（GitHub 会剥掉，且属取巧）；不写夸大话术 —— 本节所有事实都能在仓库或实测里核到。

## 1.3.11

**`/state` 的 `subs` / `roles` 两段收口 —— 这次不靠预测，靠 1.3.10 留下的分步计时开关实测定位。**
父会话在真机上带 `DSH_EXPERT_TEAM_STATE_PROFILE=1` 复测，拿到确切归属（同一台机器、同一 session、
连续两次请求）：

```
totalMs 2222 / 2047
profile.runs+select   21 / 15  ms   ✓ 便宜
profile.subs        1327 / 1388 ms  ✗ 主犯
profile.wfLabels       0 / 0   ms   ✓
profile.roles        869 / 638 ms  ✗ 次犯
profile.tail           3 / 3   ms   ✓
rolesBudget: {per:4, left:0, deferred: 16 → 40}   ← deferred 在**涨**
```

### ① `subs` 段：按 session id 备忘（并纠正两处"看起来像缓存、其实没用"的设置）

- **根因**：1.3.10 的"只在真缺人时才查"**没真正省下钱** —— 已结束/历史子会话本来就不在活注册表里，
  `missingIds` 每请求都非空 ⇒ 每请求都退化成对 **475 个 artifact 逐个读 header** 的枚举；
  而当时设的 **2 s TTL 恰好等于真实请求间隔**（轮询 + 退避），**必然过期** ⇒ 等于没有缓存。
- **改法**：新增 `SUB_HEADER_MEMO`（按 session id 永久记住 `createdAt/parentId/depth`）——
  这条分支上的 id 恰恰是"活注册表里查不到"的那些，其 header 不可变，记住它们不会让用户看到旧状态；
  枚举本身的主失效键改为 **`(sessions 根目录, mtimeMs, size)`**（`sessionsRootStamp()`，实测 0.56 ms），
  TTL 只作兜底并放宽到 **60 s**。
- **口径不变**：**活代理一律实时读，绝不进任何缓存**（有断言守着：活代理不写入备忘）。
- **折算前后**（单位成本取自上面的真机 profile：一次枚举 ≈ 1500–2400 ms，本机取 1800 ms）：
  **旧：每请求 ≈ 1800 ms；新：第 1 次 1800 ms，第 2 次起 0.02–0.09 ms** ⇒ 热态 `subs` ≈ **0 ms**。

### ② `roles` 段：限次摊平改成**跨请求推进的队列**

- **根因**：1.3.10 每请求都把候选集**从零重算**，预算永远喂给队首同几条，而新派的子代理不断出现在队尾
  ⇒ **进度不前进、`deferred` 只增不减**（实测 16 → 40）。"限次摊平"退化成"永远摊不完"。
- **改法**：模块级 `ROLE_PENDING` 队列 —— 每请求按"当前 subs 里仍未缓存"的顺序**重建队列**
  （已缓存的自动掉队、既有顺序保留、新人追加队尾），再从队首消费 ≤ 4 条；角色结果**永久缓存**
  （对已结束会话不可变）。`resetRoleReadBudget()` 只复位**本请求额度**，**不丢队列进度**。
- **两种零仍然分得开**：`deferred` = **还没解析**（队列长度，单调不增）；`unresolved` = **解析不出来**
  （读过但日志里没有角色）—— 新增这个数，正是为了不让两者混成一个。
- **实测（21 个子会话，每次 4 条预算）**：`deferred` **17 → 13 → 9 → 5 → 1 → 0**；
  6 个 tick 后**零次日志读**。折算：**旧 860 ms/请求且永不收敛 → 收敛后 ≈ 0 ms**。

### ③ 推荐插件自检的**假警报**（用户贴的启动日志直接坐实）

- **现象**：日志说 `@vectorize-io/hindsight-coding-agents` 与 `dsh-cost-meter`"已安装但当前不可用 ⇒
  `dsh plugin … add`"，**紧跟着 `dsh-cost-meter` 自己就加载成功了** ⇒ 判定是错的、建议是误导的。
- **根因（两条）**：① 我们的 `apply()` 跑在其它插件之前，那一刻 `ctx.get('costMeter')`/工具表里当然还没有它们；
  ② 对 `installed-not-ready` 也拼了安装命令，等于叫用户装一个**已经装好**的东西。
- **宿主没有 app 级 ready 事件**（已核源码）：`dsh-app-boot` 的 `boot()` 顺序是
  `mountRootInclude → await ctx.get('loader').await() → assertEntriesActivated → return`，
  期间不 emit 任何"就绪"事件；而 `loader.await()` 我们**不能用** —— 那棵树包含我们自己的挂载任务，
  在 init 里 await 它会**自等死锁**。
- **改法**：`scheduleOptionalPluginCheck()` —— **有界延迟重探**（250/1000/3000 ms，最后一次才下结论）
  ＋ **`ctx.inject([服务])` 事件驱动**（服务一出现立刻重探；服务始终不出现则回调不触发，零副作用）；
  外加 **`/team help` 懒重探**（刚装上/刚修好配置不必为了这行提示再重启）。
- **文案分档**：`missing` ⇒ 给安装命令；`installed-not-ready` ⇒ 只说"已安装但当前未就绪（可能未配置或被关闭）"，
  **不再给安装命令**；`unknown` ⇒ 不出现（四态与"两种零可区分"的语义不变）。

### 验证与口径

- `npm run test:all` **EXIT=0**（**80** 个测试文件；`state-perf-guard` 扩到 37 条断言：备忘只枚举一次、
  活代理不入备忘、目录戳失效、队列跨请求推进、deferred 单调不增、额度复位不丢进度、
  `installed-not-ready` 不含安装命令、服务晚挂不再误报、就绪后重探与懒重探的接线）。
- **诚实边界**：上面"折算前后"的数字是**用父会话真机实测的单位成本 × 新代码的调用次数**折算的
  （本机宿主仍跑 1.3.10，我无法把新代码装进运行中的进程）。**端到端 `totalMs` 请装完 1.3.11 后带
  `DSH_EXPERT_TEAM_STATE_PROFILE=1` 复测**：预期 `subs`/`roles` 两段都接近 0，
  `totalMs` 由 `runs+select`（~20 ms）+ `tail`（~3 ms）主导。

## 1.3.10

**四项一次收口：推荐插件自检 · 画布轮询也走 single-flight · 底盘缓存 · 角色解析限次。**
这一版全部由**真机实测**驱动，改动都带可复现的判据（下面每条都写明"改前 → 目标"）。

### ① 启动时自检推荐插件（缺了说一句，装了不吭声）

- 事实前提（只读调查）：本插件**零硬依赖** —— `package.json` 连 `dependencies` 字段都没有，
  全库没有一条外部 import；点名到的外部插件只有 `@vectorize-io/hindsight-coding-agents`（工具名
  `hindsight_*`）与 `dsh-cost-meter`，**缺了都不会报错**，只是少了对应体验。
- `detectOptionalPlugins(ctx)`（**纯读、无副作用**）三条探测路径：
  ① `ctx.get('loader').entries()` 的 `options.name` = **装没装**；
  ② `ctx.get('costMeter')`（服务名是**驼峰**）= 费用插件是否可用；
  ③ `ctx.get('tools').get('hindsight_ingest_document')` = **此刻能不能用** —— Hindsight 在
  "装了但未配置/被 opt-out"时**根本不注册工具**，所以这一条天然把「没装」与「装了没配」分开。
- 状态四态：`ready` / `missing` / `installed-not-ready` / `unknown`（loader 探测不可用 + 服务也
  拿不到时**不假装知道**，且不进提示）。
- 加载时**最多一行**（进程内去重），都齐则**完全不打扰**；`/team help` 里加一行说明。

### ② 客户端的**所有** /state 轮询统一走一个 hub（上一版只护住了面板）

- 实测问题：面板一套 `load()`（1.3.5 已加守卫），而 `HeaderButton` 徽章与画布另走 `liveStore` 的
  `setInterval(liveTick, 2500)` —— **画布一开就有 2–3 个轮询并发压同一个重端点**：10 秒 **7 发**、
  **6 次重叠**，单发被拖到 **5,891 / 8,347 ms**（并发叠加服务端约 2 s 的同步 CPU）。
- 现在只有 `stateHub` 一个时钟、一份在飞表：**同 URL 同刻只跑一次**（后来者复用在飞 promise）、
  全局单一时钟、统一退避 `clamp(max(基础间隔, 最慢一次×2), 基础间隔, 30000)`，
  团队有人跑时基础间隔按 40% 加速（面板原有意图，现在对徽章/画布同样生效）。
- 结构性护栏：`client.js` 里**不再存在**任何裸的 `fetch('/plugins/dsh-expert-team/state…')`
  （唯一调用点在 `stateHubFetch` 内），也**只剩一个** `setInterval(stateHubTick, …)`。

### ③ 底盘：`listSessions` 只在真缺人时查 + 并发合并 + 短 TTL

- 实测残留：`/state` 热态仍是 **2,887 / 2,603 ms**（诊断点名的"固定底盘 1500–2400 ms"）。
- 两处都遵循"**先证明需要，再花这笔钱**"：① 旧实现只要 `knownIds` 非空就无条件
  `listSessions()`（宿主侧 = 枚举全部 artifact、逐个读 header，本机 475 个、~1.5–2.4 s），
  现在先算"活注册表里查不到的人"，一个不缺就整段跳过；② 真的要查时**并发合并 + 2 s TTL**。
- **缓存纪律（写死在注释里）**：只服务"已结束/已释放子代理"这一支（其 header 不再变化）；
  **活代理一律走 listChildren/agents 实时读，绝不经过缓存**；失败不毒化缓存。
- 另加**分步计时**（`DSH_EXPERT_TEAM_STATE_PROFILE=1` 才收集，默认响应体不变）：
  `profile: {runs+select, subs, wfLabels, roles, tail, rolesBudget}` —— 让"哪一步还贵"下一次**可测**
  而不是靠猜。

### ④ 角色解析：**限次摊平**（不是流式，且不假装流式）

- 诊断建议"真流式：读到首条 `user/message` 即停"。**做不到**：宿主公开 API
  （`readSession/listEvents/filterEvents/readEvent`）**没有**投影/限量/流式参数
  （`projectionMode` 只在内部 corpus.read），要"只读首帧"只能碰持久化层的非契约内部方法。
- 改为**有界**：每次 `/state` 最多读 **4** 条子会话日志（角色结果**永久缓存** ⇒ 几个 tick 内收敛），
  其余留到下一 tick，并把"本轮被推迟"的条数作为 `rolesDeferred` **如实**交给调用方 ——
  「还没解析」与「解析不出来」两件事**分得清**（两种零可区分），**不臆造角色**。

> 本版**未**改文档/图片（`README*.md`、`docs/images/*` 是前几版刚定稿的）；未改 `files` 字段。

## 1.3.9

**新增第二张真实画布截图：`事` 视图（任务依赖图）**（纯文档/资产：`lib/`、`client.js` 零改动）。

- 素材：真实 `dsh web` 全屏画布的 **`事 11`** 子标签 —— 11 个任务按依赖 DAG 并行推进，图例显示「已完成 7 / 失败 4」；
  任务卡带 `T-01…T-05`、`repair-1/2`、`review-2/3`、`test-3` 与「任务·角色·判定」，节点右侧是轮次标记（`r3-a1` / `r2-a1`）。
  它同时展示 **DAG 并行** 与 **失败的返工闭环**（`repair-1 → review-2 → repair-2 → review-3`）。
- 裁切：`sips -c 570 1005 --cropOffset 85 275`，去掉左侧工作区 / 会话侧栏与底部合成器 + 费用页脚，产物 **1005×570**（120 KB）。
- 核验（不靠肉眼）：用 Node `zlib` **直接解 PNG 字节**（不经过 `sips` 探针）抽样 7 个点，
  裁图 `(x,y)` 与源图 `(x+275, y+85)` **逐像素相同** ⇒ 偏移精确、无像素改动。
- README(中英)：作为**图 3**（`Figure 3`）放在全屏画布（人）之后、三张窄浮层截图之前；其后图号顺延为图 4–7。

## 1.3.8

**定位前置 + 真实画布截图**（纯文档/资产版本 —— `lib/`、`client.js` 零改动）。

### README：新增「为谁而做」

放在**最显眼的位置**（顶部一句话组队交付 + 关键指标行之后、图 1 之前）：明确"**给中小团队与个人接单者的一支
「完整技术部」**"，并用一张「技术部岗位 → 角色 id → 在这个流程里做什么」的对照表把 12 个角色映射到真实岗位
（产品经理 `pm` / 架构师 `architect` / 调研 `researcher` / UI·UX `ui` / 后端 `backend` / 前端 `frontend` /
数据 `dba` / 安全 `sec` / 评审 `reviewer` / 测试 `qa` / 运维 `devops` / 文档 `docs`），
外加"**你**（lead）只拍板产品级与范围级决策"与典型场景。节尾一句**简短诚实边界**：它不是人类团队。
中英两版**信息对等**，口径克制（未使用"替代团队""比人强"这类说法）。

### hero.svg：新增定位 tagline

标题下方**独占一带**（新的 B2）写成「给中小团队与个人接单者的一支「完整技术部」」；
横幅高度 `260 → 300`，分带表扩成 6 带（B1 标题 / B2 tagline / B3 副标题 / B4 命令框·指标 / B5 进度条 / B6 页脚），
注释与重叠自检脚本的 BANDS 同步更新 ⇒ 加完这一行仍是 **0 部分相交、0 跨带**（21 元素 / 210 对比较）。

### 新增真实截图 `docs/images/canvas.png`（全屏画布）

- 素材：真实 `dsh web` 里掀开「🧑‍🔬 专家团」全屏画布后的截图（源 1280×800）。展示阶段条与进度、
  团队编制（谁在跑、用哪个模型）、`人 / 事 / 料 / 盘` 四个视角。
- 裁切：用 macOS 自带 `sips` 去掉**私人信息** —— 左侧工作区/会话侧栏（x < 275）与底部合成器 + 费用页脚
  （含余额/token 账，y > 545）：`sips -c 545 1005 --cropOffset 0 275`，产物 **1005×545**。
- 核验（不靠肉眼）：① 用 1×1 BMP 探针抽样 11 个点，裁图 `(x,y)` 与源图 `(x+275,y)` 逐字节相同；
  ② 再用 Node `zlib` **直接解 PNG 字节**确认裁图 `(0,0)` == 源图 `(275,0)`（`27,27,28`）⇒ 偏移精确、无像素改动。
- 在 README 中作为**图 2**（`Figure 2`）放在「看一眼它在干什么」**首位**（比三张窄浮层截图更有冲击力），
  其后四张图号顺延为图 3–6；中英同步。

### README：新增「依赖与推荐插件」

在「安装」之后新增一节，把"依赖"讲清楚：**必需：无** —— `package.json` **无 `dependencies` 字段**，
`lib/` 只 import 同目录文件与 Node 内建，`client.js` 只 `require('react')`（宿主提供），
只要求宿主 dsh ≥ 0.1.5-rc.1。Hindsight（跨项目记忆）、`dsh-cost-meter`（费用视图）、
`dshmarket`（市场安装 / 备份恢复）一律写成**推荐或可选 + 缺了会怎样**：
**不报错、团队照常交付**；并点明团队自身的跨 run 学习走本地 `LEARNINGS.md`，**与 Hindsight 无关**。
另说明活动流工具名的**中文兜底**（`TOOL_LABEL` / `TOOL_LABEL_FAMILIES`：`browser_*` → 已操作浏览器 等）。
顶部关键指标行附近加一行指针指向该节。中英对等。

## 1.3.7

**修掉 1.3.6 两张手绘矢量图的文字重叠，并让 npm 页面也能显示 README 图片。**

纯文档/资产版本 —— `lib/`、`client.js` **零改动**，无依赖变化，`files` 字段未动。

### 两张 SVG：改为**分带布局**（band layout）

上一版的问题不是"画得不好"，而是**两条信息共用了同一 y 带**：

- `hero.svg`：指标行与副标题同带 ⇒ 大数字 `12` **压在副标题尾部**；副标题/页脚在深底上对比度偏低。
- `pipeline.svg`：「硬门」徽标与图例行同带 ⇒ 徽标**压住图例第三项**「同一阶段内并行扇出」，
  「确认门」徽标也飘在图例那一行而不是它注记的方框上方。

改法：每张图先把垂直空间切成**互不重叠的带**，每个元素**只能落在自己的带内**，带范围写进文件注释便于后续修改。

- `hero.svg` 带表：B1 标题 `[44,84]` · B2 副标题 `[88,114]` · B3 命令框（左 x≤600）/ 指标（右 x≥636）`[118,178]`
  · B4 进度条 `[190,210]` · B5 页脚 `[218,246]`。指标整体下移，数字与图注留 7px 净空；
  副标题 `#94a3b8 → #c7d2fe`、页脚 `→ #a5b4fc`（深底对比度）。
- `pipeline.svg` 带表：B1 标题 `[30,60]` · B2 副标题 `[62,82]` · B3 图例 `[86,104]` · **B4 门徽标 `[110,136]`（独占一带）**
  · B5 阶段行 `[140,212]` · B6 并行扇出 `[212,330]` · B7 角色 chip `[334,382]` · B8 工件脚注 `[400,440]`。
  两个徽标各自落在**它注记的方框正上方**（硬门 → 规格评审 `x 428..532`；确认门 → 方案确认 `x 548..652`，
  徽标 x 区间被断言**包含于**对应方框）；阶段行下移 24px，全图高度 `430 → 460`；阶段间箭头的线段改为在箭头**起点**处结束，
  不再与箭头包围盒相交。

信息量未减：9 阶段、硬门/确认门的区分（规格评审=硬门；方案确认=确认门，默认开启、可在设置里关）、
DAG 并行扇出、角色 chip、工件脚注全部保留。

### 类级防复发：**真重叠自检**（这一环上一轮缺失）

上一轮只做了"矩形不越界"的几何自检，**抓不到"文字压文字"**。本次补上一次性自检脚本（`/tmp`，不提交）：

- 对每个 `<text>`/`<rect>`/`<path>` **估算包围盒**（CJK/全角按 `1.0em`、拉丁/数字按 `0.6em`，高 `1.2×font-size`，
  上 `0.9` / 下 `0.3` 于基线；`path` 按 `M/H/V/L/l/v` 逐段追踪绝对坐标）；
- **两两检测"部分相交"**（完全包含＝父子/背景关系，允许并单独列出）；
- **校验元素不跨带**（强制分带布局）；另做 x 越界与"徽标在对应方框正上方"的语义断言。

有效性验证：脚本先对 **1.3.6 的两张图**运行，**复现了报告里的两处重叠**（坐标级：副标题 `64,95.4→682.8,112.2` × `12` `636,94.8→669.6,128.4`；
`rect@446,88` × 图例第三项 `420,96.1→519,109.3`）；修复后两张图 **0 部分相交、0 跨带**（hero 190 对、pipeline 3403 对比较）。

### npm 页面上的 README 图片

`files` 未含 `docs/` ⇒ README 里的**相对**路径在 npm 页面渲染不到。改为**绝对地址**
`https://raw.githubusercontent.com/yangdcm/dsh-expert-team/main/docs/images/<file>`（中英各 6 处），
`LICENSE` 链接同样改为绝对地址。这样 GitHub、npm、以及将来插件市场的抽图都能用，且**不必**动 `files`（不增大产物）。

## 1.3.6

**文档与素材：README 重写成"能一眼看懂它在干什么"的结构，并补上手绘矢量图。**

纯文档/资产版本 —— `lib/`、`client.js` **零改动**，无依赖变化，`files` 字段未动。

### README（中英一致）

- 新骨架：一句话组队交付 → **一行关键指标** → 流水线图 → **30 秒看懂**（阶段 → 谁在做 → 落哪个工件，
  工件名全部取自包内模板与代码）→ 为什么不是"一个 agent 硬做" → **看一眼它在干什么**（图 2–5，逐图编号图注）
  → 它为什么可靠 → 安装/上手/插件结构/开发/排障/自定义预设/**诚实边界**/兼容性/许可。
- 新增"它为什么可靠"一节，把工程纪律写成可核对的卖点：状态机由**插件代码**强制（`lib/interception.js` 挂
  `tools/post-execute`）、零依赖零构建零安装钩子、**80 个测试文件**、**136 条变异目录**、多组棘轮
  （`vocab-consistency` / `scan-single-source` / `write-bypass-ratchet` / `settings-consumers` / `state-perf-guard`）、
  "两种零要分得清"、失败必须出声。
- 关键数字都标注了出处（`lib/vocab.js`、`presets/expert-team/agent.cordis.yml`、`package.json`），不写没有出处的指标；
  性能修复的端到端数字明确标注**待实机复测**。

### 新增素材

- `docs/images/pipeline.svg` —— 手绘矢量：9 阶段流水线、**硬门**（规格评审）与**确认门**（方案确认，默认开、可关）
  的区分、实现阶段的依赖 DAG 并行扇出、每阶段下挂角色 chip。
- `docs/images/hero.svg` —— 横幅（深色底、项目名、一句话、三个数字）。
- `docs/images/settings.png` —— 官方 `设置 →「专家团」` 分节截图（18 项、中文标签、改动即保存并即时生效）。
- 两张 SVG 均为**纯矢量**：无脚本、无 `<style>`、无外部引用（属性直挂，避免被托管方消毒器剥掉样式）。

### 已知取舍

- `files` 未包含 `docs/`，因此 **npm 页面上的 README 图片可能不显示**（GitHub 上正常）。若要两处都显示，
  需要把 `docs/images` 加进 `files`（改变产物契约）或改用绝对图片地址 —— 本轮**有意未改**，留待决定。

## 1.3.5

**性能：修掉 `/state` 的 30 秒级阻塞（它会把整个 `dsh web` 一起拖慢）**，另带两件早已排定的小事。

### 症状与根因（都是实测值，不是估算）

- `GET /plugins/dsh-expert-team/state` 实测 **热态 7.1–9.8 s、冷态 283.6 s**，而面板**绘制只要 52 ms**。
- **根因 D（最大头）**：端点对**每个**子会话 `await childSessionTiming`，而它对"活存储里查不到"的子代理
  退回 `sessionQuery.readSession(id)` —— 那是**全量读该子会话日志**。本机实测：单条最大日志
  **23.4 MiB（70,008 个 zstd frame）→ 解压 0.44 s / 45.4 MiB / 94,820 个事件**；21 条 >1MB 的会话日志
  仅"解压 + 过管道"就要 **1.11 s**（纯磁盘下限；host 还要逐行 `JSON.parse` + `structuredClone` + replay）。
- **根因 B**：`WF_EVENT_TTL_MS` 原来是 **3000 ms —— 恰好等于默认轮询间隔 3000 ms** ⇒ **每个 tick 必失效**，
  父会话日志（多 MB）被一遍遍全量重读。
- **根因 H3**：客户端**没有 single-flight** —— 实测 8 秒内发出 5 个 `/state`、其中 **4 个重叠**（上一个没回就发下一个）。
- **后果（这才最要紧）**：这些同步 CPU（≈2.3 s/请求）压在事件循环上，把**整个 web** 拖慢 ——
  轻量端点 `/settings` 实测被拖到 **20.7 s / 42.5 s**（关掉面板后仍在排队，因为积压已经形成）。

### 修复

- **热点 D**：新增 `subHeaderIndex()` —— 子会话时间**只查表、永不读日志**。三个来源都便宜：
  ① `listSubagentStatusBySession` 的 `listSessions()` 分支本来就顺带带出了 `createdAt/parentId/depth`；
  ② 活存储 `ctx.sessions.get(id).header`；③ workflow 事件流的 `startedAt`（父会话日志已按 TTL 缓存）。
  `/state` 的两个计时调用点全部改用它。三源都拿不到仍**如实降级** `0/''/0`（UI 显示「无时间记录」），**不臆造**。
- **热点 B**：`WF_EVENT_TTL_MS` 3000 → **30000**（TTL 只是兜底；代价是"run 在会话中途结束"最多晚 30 秒反映到面板）。
- **客户端**：`load()` 加 **single-flight**（未回绝不发下一个）+ **自适应退避**
  `clamp(max(基础间隔, 上次耗时×2), 基础间隔, 30000)`；`display.pollMs` 仍是基础节奏（设置说了算）。
- **写侧守卫**：`/state` 只在**该 session 真实存在**时才 `rememberSessionRun` 落盘 —— 诊断时一个**假 id**
  曾被写进 `$DSH_HOME/expert-team/session-runs.json`（污染用户数据）。

预计效果：热态从 7.1–9.8 s 降到 **0.15–0.4 s** 量级（以实机复测为准）。

### 另两件小事

- 设置页页头那句「标着「暂未生效」的项尚未接线…」改为**条件渲染**：`INERT_SETTINGS` 现在是空的，
  无条件渲染会让用户去找一个不存在的标注。判据直接取 hint 里的标记（与后端**同一真源**）。
- 新增反向参数 **`--one-shot`** / **`--code`**：1.3.4 把设置接成"无 flag 时的默认"之后出现不对称 ——
  设置成 `persist=true` / `artifacts-only` 后，单条命令**没法反悔**。解析改为**三态**
  （`true` 显式要 / `false` 显式不要 / `null` 未表态听设置），优先级仍是 **flag > 设置 > 常量**。
  （曾加过一个 `--no-persist` 别名，被本仓「实现了就必须有文档」的双向一致性断言挡下 ⇒ 去掉别名，一概念一名。）

### 护栏（进 `test:all`）

新增 `state-perf-guard.test.mjs`：热路径**零次 `readSession`**（spy 计数）、源码里不再有
`await childSessionTiming(ctx, s.id)`、客户端 single-flight 与退避公式、假 id 不落盘、三态反向参数与优先级。

### 1.3.6 待办（诊断列出、本版**有意不做**，避免扩大范围）

懒加载分节（`?section=people`）、`roleFromChildLog` 流式首帧、`listPersisted` 475 个文件的 header 缓存、
`maxSubs` / deadline 截断。
## 1.3.4

**把 1.3.2 留下的 7 个"有持久化、无消费者"的设置真的接上**（display 4 + roster 3），并清掉当时的假承诺。

- **display 四项**（此前只有存储层、零消费者；根因是客户端**全仓只有一处 `/settings` 拉取**、且只在设置表单里）：
  - `pollMs`：浮层/面板轮询与画布 `--watch` 轮询都读它（此前分别写死 3000/1200 与 3000）；
  - `capsuleMs`：**真正实现**"胶囊 N 毫秒后自动消失"。此前只入队、**永不自动出队** —— 旧代码里的
    `4000` 是**同文本去重窗口**、被误当成停留时长，所以这个功能**压根不存在**；`0 = 不自动消失` 保留；
  - `panelWidth`：设置值 = **默认宽度**；拖动结束**防抖写回设置**（单一真源，localStorage 只作首帧缓存），
    并把三处互不一致的默认/值域对齐（设置 280..900/420、拖动 clamp 640→900、CSS 与画布回退 360→420）；
  - `defaultTab`：面板初始页签取设置（用户点过就以点击为准）。
  - 新增**客户端设置桥** `useDisplaySettings()`/`EXPERT_DISPLAY`：挂载时拉一次，**保存成功即当场生效**
    （不必重启/刷新）；失败静默回默认值，不影响面板工作。
- **roster 三项**：命令行**没给**对应参数时用设置兜底，优先级 **flag > 设置 > 常量**：
  - `deliverable`（`artifacts-only` ⇒ `noCode`）、`persist`、`defaultRoles`；
  - **档位收窄的基线也跟着设置走**（否则"设了默认班底"会让 `--tier` 静默失效）；
  - 落点是 `createRun` 的**唯一一处**（覆盖 `/team`、浮层决策、`/decide` 等所有建 run 入口），
    判定抽成纯函数 `resolveRosterDefaults()` 便于单测；`--profile` 点过名的仍优先于设置。
- **清掉假承诺**：`INERT_SETTINGS` 现为**空对象**（7 项全部接线，机制保留作棘轮落点）；
  标记文案改为**版本中立**（`（暂未生效：尚未接线 —— …）`），并**移除用户可见文案里的行号**
  （行号会腐烂、且对用户无意义 —— 证据一律写进代码注释）。
- **新增护栏** `settings-wiring.test.mjs`（进 `npm run test:all`）：roster 三项**行为级**（真跑 `createRun`，
  断言 `STATE.json`/`ROSTER.json`/`RUN.log` 三处一致 + flag 优先级 + 档位收窄基线）、画布轮询**行为级**
  （生成的 live 脚本里就是设置值；越界回默认）、`gates.loopGuard` 的 **getter 语义**（同一钩子实例下改设置
  ⇒ 行为**双向即时翻转**、**无需重建钩子**），display 四项为**源码级**断言（本包无 DOM、不引依赖）。
- **更正 1.3.2 的描述**：1.3.2 曾写"待 1.3.3 接线"，而 1.3.3 实际发的是宿主 schema 的枚举中文描述，
  接线在本版完成 —— 因此标记文案改为**不承诺版本号**。

## 1.3.3

**宿主 schema 的枚举成员带上中文描述**（1.3.2 记录为"跳过"的那条，实测后补上）。

- 1.3.2 记的是"无法核实 schemastery 的可靠写法 ⇒ 跳过"；随后查到其类型定义里
  `description(text)` 的注释就写着 **"for documentation or form UIs"**，且用真 schemastery 实测：
  `z.const('developer').description('技术开发者')` 能把标签写进成员的 `meta.description`，
  schema 照常建成、**值域/类型/默认值完全不变** ⇒ 于是补上（`buildHostSchema` 里按
  "方法确实存在才调用" 的既定纪律挂描述）。
- 本版**无功能改动之外的任何行为变化**；对设置页无影响（那一侧用 1.3.2 的 `labels`）。

## 1.3.2

**诚实性收口：把"点了没反应"的设置项要么接线、要么如实标注。**
起因是一次审核（两轮独立只读核验 + 全库 grep）：20 个设置项里 **10 项的设置值没有任何消费者** ——
用户在设置页勾了、改了，什么都不会发生。本版处理其中 3 项，并把剩下 7 项**如实标注** +
登记在**单一真源** `INERT_SETTINGS` 里（界面上直接可见）。

### 接线：`gates.loopGuard`（唯一"变成真的"的开关）

- 事实：行为在（`lib/loop-guard.js`）、模块能力也在（`loop-guard.test.mjs` 已证明 `{enabled:false}` 完全放行），
  但**设置值从未被读** —— 真正决定开关的是 `config.loopGuard.enabled`，而默认 bundle 的
  `cordis.patch.yml` 两条 insert 行都没有 config 字段 ⇒ 设置页那个复选框是空转的。
- 接法照 `resolveTierGate` / `resolveLeadToolFace` 同一套：**config > env（`DSH_EXPERT_TEAM_LOOP_GUARD`）> 设置 > 默认(on)**，
  两个汇合点（`apply()` 与 `reapplySettingsDerived()`）各解析一次，非法值一律回默认（不猜不报错）。
- **即时生效**：`createLoopGuard` 在**构造时**就把 `enabled` 解构成常量，因此 `lib/loop-guard.js`
  现在也接受**函数/getter**，插件传 `enabled: () => LOOP_GUARD_ENABLED` ⇒ 改设置**当场生效**，
  不必重建钩子（重建会丢掉每 agent 的振荡链）。
- 关掉时**出声一次**（照 1.2.3 为 `leadToolFace` 立的纪律："否则『我明明关了』与『开关没生效』看起来一模一样"）。

### 删除两条**装饰性**门禁开关

- `gates.boundaryTasks` / `gates.boundarySpec`：两条行为**本就无条件强制**
  （`lib/interception.js` 的 `HARD_GRAPH_CODES` 与 `SPEC_COMPLETE_PHASES`；装配处 `createBoundaryInterceptor`
  的 deps 根本没有开关参数），README 也把"门禁由插件代码强制、不是提示词请求"当卖点 ⇒
  做成可关开关是**安全回退**，故**删除 spec**（共 18 项：4+5+4+5）。只把 hint 改成"预留"更糟：
  UI 上留一个点了没反应的复选框本身就是一句承诺。
- 容错：设置文件里残留这两个键时**不崩、也不产生噪声 repair**（有断言守着）。

### 回执与界面不再说谎

- `POST /settings` 的 `needsRestart` **恒为 false**：逐项查明上限/轮次/档位门/振荡开关都由
  `reapplySettingsDerived()` 当场重算、`identity.*` 每次建 run 经 `compilePolicy(currentSettings())` 现读、
  `SETTINGS_CACHE` 就地刷新 ⇒ **没有任何一项需要重启**。此前按"补丁顶层键 ∈ {roster,gates}"置 true
  并回一句"重启后生效"，是假话（同一个补丁刚在上一行被重算过）。
- 客户端那句死分支（`needsRestart ? '已保存 —— 重启后生效' : '已保存'`）一并删除；设置页头部改为
  "改动即保存并即时生效"，并加一句指向逐项的「暂未生效」标记。
- 相关测试与注释同步改准（`settings.test.mjs` 的项数与 `needsRestart` 断言、`settings-page.test.mjs`
  的死分支断言、路由处的"诚实边界"注释）。

### 未接线的 7 项：如实标注 + 单一真源

- `lib/settings.js` 新增 `INERT_SETTINGS`（键 = 限定路径，值 = "为什么现在没用"，写**实测来源**）：
  `display.pollMs` / `display.capsuleMs` / `display.panelWidth` / `display.defaultTab` /
  `roster.deliverable` / `roster.persist` / `roster.defaultRoles`。
- `decorateHint()` 是**唯一加工点**：设置页 schema（`settingsSchema()`）与扁平视图（`flatSpec()`，
  宿主 schema 侧的取值口）都经它 ⇒ 两处结果必然一致；标记**幂等**（不重复追加）。
- 这些项的 hint 现在带「（暂未生效：待 1.3.3 接线 —— …）」。**1.3.3 接线后从该表删一行，标注自动消失。**
- 设计已验证：删掉 `INERT_SETTINGS` 的某一行 ⇒ 该项界面标注**自动消失**，同时新测试转红
  （"无消费者又没登记"）；恢复后两者复原、文件逐字节一致。

### 新增 ratchet 测试 `settings-consumers.test.mjs`

- 每个设置项要么在生产代码里被读、要么在 `INERT_SETTINGS` 里；语义是**集合相等**（不是包含）：
  新增死开关 ⇒ 红；接线后忘了删白名单 ⇒ 也红（白名单**只减不增**）。
- 判真口径处理了本仓的"同名不同物"：`mode.deliverable` / `mode.persist` / `TIER_SPEC[].defaultRoles`
  都不是设置消费者 ⇒ 歧义叶子必须**限定路径**命中；**注释行不算消费者**；`lib/settings.js`
  **不能整文件排除**（`compilePolicy` 在里面，否则 `identity.askBudget`/`offerDecideForMe` 会被误判）。
- 该测试写出来就当场纠正了一次误判（上条），并确认 7 项白名单与实测完全一致。

### 设置页枚举下拉改为中文标签（**值仍是英文标识**）

- 症结：`settingsFormModel()` 把 `it.values` 原样交给渲染器 ⇒ 下拉里显示的是 `developer` /
  `code+artifacts` / `team` / `soft` / `on` 这些**标识**。
- 修法：中文标签做成**规格层单一真源** —— `lib/settings.js` 的每个 enum 项新增
  `labels: { '<值>': '<中文>' }`，**值域 / 类型 / 默认值 / 持久化格式 / 宿主 schema 一律不变**；
  `settingsSchema()` 把 `labels` **显式透传**（该响应按字段白名单构造，漏一个字段就会静默消失），
  `client.js` 的 `<option>` 文本用 `labels[值] || 值`（**缺标签退回裸值，绝不留空白**）。
- 为什么必须走响应体：`client.js` 是手写 bundle（`__ModuleLoader__` 工厂）**不能 import `lib/`**
  ⇒ 标签只能随 `GET /plugins/dsh-expert-team/settings` 的 schema 到达设置页。
- 防回归：`settings.test.mjs` 断言每个 enum 项的 `Object.keys(labels)` 与 `values` **集合相等**
  （新增枚举值忘配中文会红）；`settings-page.test.mjs` 断言模型带出 `labels` 且渲染取用 `labels[值] || 值`。
- **宿主的 schemastery schema 不带标签**：本仓的 `@deepseek-ai/schemastery` 里无法核实"给枚举成员挂描述"
  的可靠写法，而 schema 建错会让官方设置注册失败（本仓既有纪律："表达不可靠就退回文件层"）⇒ **明确跳过**，不硬做。

### 仍未接线（计划 1.3.3）

`display.*` 4 项与 `roster.deliverable` / `roster.persist` / `roster.defaultRoles` 3 项 ——
**本版只标注、不接线**（不碰它们的行为），接线后从 `INERT_SETTINGS` 删行即可。

## 1.3.1

**只改文案与文档，不动任何功能逻辑。**

### 设置页那句"需重启"改成与事实一致

- 页面顶部原文是「改动即保存（`编制` / `门禁` 两类需重启 `dsh web` 后生效）」——这在 1.1.x 成立，
  **1.2.0 起不再成立**：设置写入后两条路径都会在进程内重算派生值（容量上限 `resolveLimits`、
  轮次上限 `resolveRoundLimits`、档位门 `resolveTierGate`、A 线开关 `resolveLeadToolFace`，见
  `reapplySettingsDerived()`）：
  - **宿主路径**（宿主有 settings 服务时，也就是官方面板/浮层实际在用的那条）：
    `scope.watch()` → `onResolved` → 重算；保存回执原文即"已在进程内重算，**无需重启**"；
  - **文件回退路径**（宿主不可用、写 `settings.json`）：路由里同样显式调用了重算；
    但该路径的保存回执仍按既有契约返回 `needsRestart: true`（被 `settings.test.mjs` 钉住），
    因此文案**不能一概而论**。
- 新文案如实覆盖两种形态：「改动即保存。宿主设置可用时（默认）上限与档位门在进程内即时重算，
  无需重启；若保存提示"重启后生效"，按提示操作。」（英文版同步）
- 没有测试断言过这句话，故无需改任何断言。

### README 新增「装上之后怎么用」

- 写实"装完**重启一次** `dsh web` 即自动就位"：插件加载时把「专家团模式」预设铺到
  `$DSH_HOME/.agent-presets/expert-team`（带版本戳、升级整目录重铺），**不需要手工创建预设**。
- 实测依据（2026-09-15）：删掉该目录模拟全新安装 → 仅重启一次 ⇒ 目录被**自动新建**
  （APFS birth time 落在该次启动内，比插件落盘晚 621 秒 ⇒ 排除"安装时铺"）、版本戳 = 插件版本、
  与包内逐字节一致；选择器里随即出现「专家团模式」，`会话插件` 页 12/12 角色行齐全。

### README 新增「自定义预设」

- 创建入口与机制（`设置 → Agent 预设 → 用「创造模式」创作自定义预设`，本质是"复制一份既有预设"）。
- 陷阱写清：**不要**用 `expert-team` 这个 id 去「创建 preset」——那只会得到所选**源**的组合
  （通常是标准模式），既不是我们的预设，还会占住该 id 让自动重铺失效；要给专家团做定制，
  请以「专家团模式」为源、**另用一个自己的 id**，改动只写在自己的目录里（`expert-team/` 归插件所有，
  加载/升级会整目录重铺）。
> ⚠️ **更正（1.3.2 补记）**：本节曾写"该路径的保存回执仍按既有契约返回 `needsRestart: true`"，
> 读起来像"回执已与事实一致"——**实际那次只改了设置页顶部那一句文案**
> （`git show --stat bad5468` = 仅 `client.js` 一个文件），`lib/command.js` 的保存回执**一字未动**，
> 当时仍在说"`编制` / `门禁` 两类设置在插件加载时解析 ⇒ **重启 dsh web 后生效**"（假话）。
> 1.3.2 才真正修掉：`needsRestart` 恒 false、回执如实、客户端死分支删除。

## 1.3.0

**设置页搬进官方「设置」菜单 + 预设在插件加载时就位 + 门禁两处修复**

### 设置页进官方设置菜单（`settings.section`）

- `client.js` 新增 `SettingsSection` 组件并通过 `ctx.slots.inject('settings.section', …)` 注册
  （`id: expert-team`、`order: 50`、label 走语言 thunk）⇒ 设置出现在 **设置 →「专家团」**，
  与其它插件的设置同一入口、同一套面板 chrome。
- **浮层第 5 个「设」页签已移除**：同一份表单不再两处渲染。
- 样式改由 `ensureCss()` 在 `apply()` 里注入 —— 官方设置菜单**可以在没有会话时打开**，
  而原实现只在 HeaderButton 渲染路径注入 CSS ⇒ 那种情况下面板是一堆裸控件。
- 读设置失败改为**显式报错 + 重试按钮**（旧写法把 404 静默变成 null ⇒ 永久停在"正在读取设置…"）。
- 数据层不变：宿主命名空间 `expert-team`（随插件市场的备份/恢复走；改值后上限/轮次/档位门即时重算）。
- **诚实边界**：`默认班底`（角色 id 数组）刻意不上宿主 schema（类型表达不可靠），
  继续由该页里的对应控件与 `$DSH_HOME/expert-team/settings.json` 负责。

### 预设在插件加载时就位（修一次真实事故）

- `apply()` 里 `void ensurePresetInstalled()` / `void ensureSkillInstalled()`：
  **插件装着 ⇒ 它的 preset 就该在位**（失败只 warn，绝不影响插件加载）。
- 事故：`/team uninstall` 按设计回收了 `$DSH_HOME/.agent-presets/expert-team`，而铺设此前只发生在
  `/team <任务>` 时 ⇒ **使用该预设的会话当场丢掉 12 个角色工具**（`subagent_pm`…），
  选择器里那条也退化成裸 id（只剩标准模式的描述）。现在加载即铺；对带我们版本戳的目录还会
  **整目录重铺** ⇒ 该状态可自愈；对"无戳且内容不像我们"的同名目录仍**不覆盖**（尊重用户内容）但会出声告警。
- `/team uninstall` 输出补契约说明：插件仍装着时，下次加载会重新铺一份；真正的卸载是在插件市场移除插件。

### 门禁修复（`scripts/check-sync.mjs`）

- **普通模式崩溃**：`ABSENT_OPTIONAL`（可选映射目标不存在）此前落进读 `onlySrc/onlyDst/differ` 的分支
  ⇒ `TypeError`；而 skill 是第一个映射，于是整份报告**一行都打不出来**。现在四种状态各有显式出口。
- `preset` 映射改为**可选**（全新安装、刚 uninstall 都属正常缺席；**存在时照旧逐文件比对**，
  仍能抓"改了源码没同步"）。
- `.expert-team-version`（归属标记、不是包内资产）计入忽略项 —— 否则 1.3.0 起每个用户带戳后
  `gate:sync` 会假红。

## 1.2.3

**给 lead 工具面收窄加开关**（因为 1.2.2 让一个从未生效的行为突然生效了）

- 背景：A 线"把执行类工具从 lead 手上拿走"此前因取错作用域**从未真正生效**，1.2.2 修好后它会
  立刻改变日常形态 —— expert-team 会话的 lead 不再持有 `bash/write/edit/grep/glob`。
  这是设计意图，但**没有开关的行为变更不该只留一个"忍着或回退版本"的选项**。
- 新增开关 `gates.leadToolFace`（`on`/`off`，默认 `on`）：优先级与档位门一致
  **`config.leadToolFace` > `DSH_EXPERT_TEAM_LEAD_TOOLFACE` > 设置（官方面板/浮层） > 默认 on**；
  非法值一律回默认 on（不猜、不报错 —— 与档位门同一条纪律）。
- 关掉时**出声一次**（`[expert-team] lead 工具面收窄已关闭…`）：否则"我明明关了"与
  "开关没生效"看起来一模一样。
## 1.2.2

**修掉"lead 工具面收窄静默失效"**（拿真机启动日志换来的）

- 症状：每次创建 agent 都刷一行 `lead 工具面**未**收窄（nothing-to-deny）… 宿主里这些名字一个都不存在`，
  而实际上模型可见的 `bash/write/edit/grep/glob` **存在** —— 结论不成立，收窄也没发生。
- 根因：宿主 `tools.view(scope)` **不传 scope = 全局视图**；0.1.5 起模型可见工具由 preset 注册在
  **agent 平面**，于是全局视图"非空但缺这几个名字"，纯函数据实报 `nothing-to-deny`。
  宿主自己的 `restrict()` 用的就是 `scopeOf(this.ctx)`，我们却用了不传 scope 的 `view()`。
- 修法：新增 `agentScopedToolNames()`（动态 import `@deepseek-ai/dsh-scope` 取 `scopeOf(agent.ctx)`，
  再 `view(scope)`）；取不到 scope 时返回 `knownNames: undefined` ⇒ 如实报 **no-known-names**
  （"我不知道有什么"），绝不再退化成"宿主里没有这些工具"这种不成立的结论。
- 告警去重：同一 status 每进程只喊一次（十行同样的 warn 会把"响亮"变成噪声，
  而噪声的代价是所有告警一起被降权）。两种零仍然分得清。
## 1.2.1

**卸载回收覆盖历史副本**（1.2.0 的补丁）

- `/team uninstall` 此前只遍历登记清单，而 **1.2.0 之前铺下的 skill/preset 没有登记过**
  （那时还没有清单）—— 从 1.1.x 升上来的用户跑它只会得到"没有需要回收的副本"，
  而 `$DSH_HOME/skills/expert-team` 里的旧副本仍在（`gate:sync` 会一直报漂移）。
  现在除清单外还会看两个众所周知的自举落点，判据仍是"有戳或身份对得上"，
  用户自己写的同名内容照样不动。
## 1.2.0

**安全加固（本机来源守卫）+ 自举安装收口 + 设置接进宿主命名空间**

### 设置接进宿主命名空间

- 插件加载时把设置注册为宿主命名空间 `expert-team`（`ctx.inject(['settings'], …)` 作为优雅降级边界）：
  - **数据层已就位**：设置由宿主服务持有，随插件市场的备份/恢复走；schema 由
    `lib/settings.js` 的 `SETTINGS_SPEC` **生成**（字段/范围/默认值单一真源，不抄第二份）。
    ⚠️ **更正（2026-09-14 实机核验）**：本节先前写的"出现在 设置 → 插件 → 插件配置"当时**并不成立** ——
    那张页面渲染的是「宿主服务的命名空间 ∩ 已注册卡片」的交集，我们只交付了数据层。
    → **已于 1.3.0 解决**：设置页走 `settings.section` 槽，作为 **设置 →「专家团」** 一整页出现
    （不是 dshmarket 那种"插件配置"卡片），见 1.3.0 段。
  - 改动**即时生效**：`scope.watch()` → 用同一份 `config` 重算容量上限/轮次上限/档位门，不必重启。
- `base` 用**当前生效设置**填充 ⇒ 面板一打开看到的就是真正在用的值，**不需要任何一次性迁移**；
  优先级不变：`schema 默认 < 我们传的 base < 官方面板用户层`。
- **诚实边界**：`roster.defaultRoles`（角色 id 数组或 null）**不上**官方面板 —— 它在 schemastery 里的
  表达方式跨版本没把握，一旦 schema 建错宿主会拒绝注册、面板里什么都看不到。该字段继续由浮层设置
  页签与 `$DSH_HOME/expert-team/settings.json` 负责；写入时**每个字段只进一个存储**
  （可表达的进宿主、表达不了的进文件），不制造"一个字段两个家"。
- 宿主没有 settings 服务、或 `@deepseek-ai/schemastery` 解析不到（例如在仓库里跑测试）⇒ 完全回退到
  `settings.json`，行为与 1.1.x 一致；失败原因会被记下并出声，不静默。
- `POST /settings` 响应新增 `settingsSource: 'host' | 'file'`，便于排查"这次改到底写哪儿了"。

### 自举安装收口

- **skill 改为运行时注册**（`ctx.skills.register`）：默认**一个文件都不再写到 `$DSH_HOME/skills`**，
  相对资源用 `resourceBase` 指回包内目录。宿主没有 skill 注册表时才回退到复制（行为与 1.1.x 相同）。
  宿主优先级是 项目条目 > 运行时条目 > 用户根，因此运行时注册还能压过历史遗留的旧副本。
- **preset 仍走复制**（宿主 `dsh-agent-presets` 没有"运行时加扫描根"的 API，roots 只来自配置），
  但现在：① 带**版本戳** `.expert-team-version`，升级后**整目录重铺**（旧实现"存在即 return"，
  于是插件升级后运行时永远停在旧副本，且没有任何报错）；② 登记到
  `$DSH_HOME/expert-team/installed.json`；③ 只在目标**确属本插件产物**时才覆盖
  （用户自己写的同名 preset 不认、不动）。
- 新增 **`/team uninstall`**：回收本插件铺到 `$DSH_HOME` 的副本（skill/preset 与清单本身），
  **只删带我们戳或身份可判定为本插件产物的目录**，用户内容一律保留并如实列出；幂等。
  它不碰工作区里的 `team/` 运行目录，也不碰插件包本身（那由插件市场卸载）。
- `scripts/check-sync.mjs`：skill 那一份副本改为**可选目标** —— 1.2.0 起它默认不存在，
  再按硬性目标比对就会在正常安装上误报漂移。

### 安全加固

**安全加固：浮层路由的本机来源守卫 + `/file` 走宿主策略**

- 11 条浮层路由（`/state` `/artifact` `/codeidx` `/file` `/decide` `/plan` `/plan/approve`
  `/plan/discard` `/task` `/metrics/refresh` `/settings`）此前只校验 HTTP 方法，现在在**唯一的注册入口**
  `registerLocal` 上统一套 `localOnly` 守卫：
  - `Host` 非回环 ⇒ 403 —— 挡 **DNS rebinding**（攻击页把自己的域名解析到 127.0.0.1 后即为同源）
  - **写方法**的 `Origin` 非回环 ⇒ 403 —— 挡跨站写入；GET 刻意放行，因为浏览器不会把无 CORS 头的
    响应体交给跨站页面，而放行它能保住 `/team canvas --watch` 生成的 `file://` 页面（`Origin: null`）
  - `socket.remoteAddress` 非回环 ⇒ 403 —— 挡局域网（宿主配 `host: 0.0.0.0` 时）
  - **写方法** `content-type` 非 `application/json` ⇒ 415 —— 挡 form / text-plain 这类不触发预检的简单请求
  - 三条规则都**只在相应头部存在时生效**：浏览器必然带 Host、POST 必然带 Origin，而本地非浏览器
    客户端本就能自造头部（插件没有鉴权模型，这一点写在 README 的已知限制里）
- `/file`：有宿主 `ctx.fs` 时改走宿主策略（`resolve` + `readText`），**策略拒绝时如实报 403，
  不再退回裸 `readFile`**；响应新增 `source: 'host-fs' | 'node-fs'` 便于排查
- 新增棘轮：`routes-shared.test.mjs` 断言 `lib/command.js` 里真正调用宿主 `register` 的地方只有
  `registerLocal` 内部那一处、11 条路由全部声明 `methods` —— 新加路由不可能忘记加固

## 1.1.1

**兼容性声明 + 可移植性修复**（不含功能变更）

- 新增 `engines.dsh: ">=0.1.5-rc.1"`、`dsh.compatibility`（含 `dshReleases` 与 `profiles: ["web"]`）
  与 `@deepseek-ai/dsh-*` 的 `peerDependencies`：市场卡片与插件市场据此显示宿主要求，
  不再一律显示"未知"。目前**实测通过**的宿主版本是 `0.1.5-rc.1`。
- 修复"只在作者机器上能过"的测试（这类问题会让任何 clone 下来跑 `npm run test:all` 的人全红）：
  - `flow.test.mjs` 原来读作者工作区里的真实 run 目录 → 夹具已入库 `regression.fixtures/waves.sample.json`
  - `log-parse-module.test.mjs` 原来读 `/tmp` 里的手工备份 → 基准已入库
    `regression.fixtures/live-keys-before-logparse.json`
  - `check-evidence.mjs` / `preview-dag.mjs` 不再假设"工作区根 = 包根往上两级"
  - `preset-lint.test.mjs` 在没有 dsh 的机器上跳过（而不是把它当成 15 项失败）
  - `token-accounting.test.mjs` 不再顶层静态导入 `zstdCompressSync`（Node 20 没有该导出）
- CI：Node 20 / 22 / 24 三档跑 `npm run test:all` 与包名残留检查；失败时把输出尾部贴成注解
  （job 日志下载需要仓库 admin 权限，注解无需鉴权）。

## 1.1.0

首次公开发布。

- 12 角色专家团（产品/架构/调研/界面设计/后端/前端/数据/安全审计/评审/测试/运维/文档）+
  9 阶段门控流水线（澄清 → 调研 → 设计 → 规格评审 → 方案确认 → 实现 → 审查 → 测试 → 交付）
- 共享工作区工件协议（`team/<run-id>/` 下的 SPEC / PLAN / TASKS / ROSTER / STATE / REVIEW / TEST / SUMMARY）
- 质量门禁由插件代码强制（状态机一致性、任务完成度、覆盖率、返工轮次），违规实时显示在浮层与 `/team status`
- live 团队浮层：阶段推进、成员与模型、任务 DAG、工件预览、人工决策按钮
- `/team` 命令面：一次性组队 / 持久化活团队 / 仅工件 / 先确认后开工 / 流程档位 / 画布 / 代码索引 /
  自学习 / 配额 / 冷启动清算
- 零运行时依赖、无构建步骤、无安装钩子
