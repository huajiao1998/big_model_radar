# OpenClaw 生态日报 2026-11-29

> Issues: 318 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-11-29 02:43 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-11-29

> 数据窗口：过去 24 小时｜数据来源：GitHub Issues / PRs / Releases

---

## 1. 今日速览

OpenClaw 今日维持**超高强度迭代**：24 小时内 Issues 更新 318 条（新开/活跃 198、关闭 120），PR 更新 500 条（待合并 316、已合并/关闭 184），并发布 v2026.11.11（134 commits / 100 PRs / 40 contributors）。项目活跃度处于开源 AI 助手领域的第一梯队，社区贡献面广、修复粒度细。

但健康度呈现明显的**结构性压力**：P0/P1 级 release-blocker 高度集中在“更新/升级路径”（update、doctor、schema migration），且多数标记为 `clawsweeper:no-new-fix-pr`，说明问题被准确定位但修复供给不足。316 条待合并 PR 与 120 条日关闭 Issue 形成“入口宽、出口窄”的审查瓶颈。

整体判断：**开发热度 A+，发布稳定性 B-，维护者负载预警**。

---

## 2. 版本发布

### v2026.11.11

- 链接：https://github.com/openclaw/openclaw/releases
- 规模：**134 commits · 100 pull requests · 40 contributors**
- 发布说明：https://docs.openclaw.ai/releases/（抓取时链接被截断，完整 changelog 需以官方页面为准）

**已知信息与风险提示：**

1. 本次发布说明在数据抓取中不完整，**无法确认具体破坏性变更清单**，建议升级前查阅完整 Release Notes。
2. 从同期 Issue 可观察到，2026.11.x 系列存在跨版本升级兼容问题，涉及：
   - 2026.11.1 → 2026.11.3：Doctor WAL 发布验证失败，更新“部分完成”（#197083）
   - 2026.11.4 → 2026.11.10-beta.1：激活阶段 Doctor 因插件源未准备失败（#203442）
   - 2026.11.5：死锁文件导致维护被阻塞并回滚更新（#201472）
3. **迁移建议**：升级前完整备份 state 数据库与插件目录；在非生产环境先验证 `openclaw doctor`；关注 `state-migrated-no-rollback` 状态，该状态会阻止自动回滚。

> 注：版本号标签为 2026.11.11，但在 11-29 日报中作为“最新版本”出现，可能存在发布标签与实际推送时间的滞后，建议以 GitHub Releases 时间戳为准。

---

## 3. 项目进展

### 3.1 整体推进量

过去 24 小时 **184 条 PR 已合并/关闭**，叠加 v2026.11.11 的 100 个 PR，项目在更新器、Doctor、Codex 运行时、Control UI 四条主线上均有实质推进。

### 3.2 样本中确认关闭的 PR

| PR | 内容 | 链接 |
|---|---|---|
| #207859 | 修复 Activity 午夜刷新在夏令时切换下的测试失败（跨时区 CI 稳定性） | https://github.com/openclaw/openclaw/pull/207859 |
| #207861 | 修复 Control UI 队列图片交接测试中持久化消息 ID 不一致导致的误报 | https://github.com/openclaw/openclaw/pull/207861 |

> 说明：500 条 PR 更新中 184 条已合并/关闭，但样本仅展示评论数最多的 30 条且评论数缺失，故无法完整枚举已合并 PR；上述为样本中明确标注 CLOSED 的条目。

### 3.3 高价值待合并 PR（项目下一阶段方向）

- **#207617** `fix(codex): recover a managed worker's final reply after a Gateway restart`
  31 个文件、XL 规模，解决 Gateway 崩溃后托管 Codex worker 最终回复丢失。直击“消息丢失/会话状态”类 P1 问题。
  https://github.com/openclaw/openclaw/pull/207617
- **#207713** `stop reporting a child worker as finished when the Gateway loses contact`
  修复父会话在 Gateway 失联后误判子任务完成、导致重复执行的问题。
  https://github.com/openclaw/openclaw/pull/207713
- **#207900** `reduce CPU and memory for large tool catalogs`
  针对 Code Mode / Tool Search 的包装器重建开销做优化，直接回应 ARM64 内存压力（#192547）。
  https://github.com/openclaw/openclaw/pull/207900
- **#207897** `distinguish unresolved delivery failures from delivery history`
  将“未解决投递失败”与“历史投递记录”分离，修复投递队列警告长期不消失。
  https://github.com/openclaw/openclaw/pull/207897
- **#207884** `keep inherited tools when changing agent settings`
  修复 Agents → Tools 中全局继承工具被误关闭的问题。
  https://github.com/openclaw/openclaw/pull/207884
- **#163267** `feat(sessions): allow same-channel thread recall without agent-wide visibility`
  自 10-02 起持续迭代的会话可见性特性，允许同频道兄弟线程召回。当前 `waiting on author`。
  https://github.com/openclaw/openclaw/pull/163267

**推进评估**：今日 PR 流以“小而准”的 UX/测试修复为主（XS/S 规模占多数），大型 PR（#207617、#201274、#163267）仍在审查队列。项目在**稳定性补丁层面快速前进**，但在**架构级更新器重构**上仍处于设计阶段（见 #204775）。

---

## 4. 社区热点

### Top Issues（按评论数）

| 排名 | Issue | 评论 | 状态 | 核心诉求 |
|---|---|---|---|---|
| 1 | **#204775** Design: prepared-release updates (state, ownership and plan) | 75 | OPEN / P2 | 更新路径的架构设计：状态归属、发布准备、回滚语义 |
| 2 | **#197083** Post-install Doctor WAL 验证导致 11.3 更新部分完成 | 41 | OPEN / **P0** | 更新原子性失败，外部插件状态残留 |
| 3 | **#178359** `doctor --fix --non-interactive` 挂起 15+ 分钟无输出 | 33 | OPEN / P1 | Doctor 可用性，macOS crash-loop |
| 4 | **#192547** 降低受限 ARM64 主机的 Gateway 启动内存 | 30 | OPEN / P2 | 1 GiB cgroup 下 OOM |
| 5 | **#200756** Windows beta.2 → beta.4 更新在 package-swap 失败 | 22 | **CLOSED** | Windows 更新回滚树变更 |
| 6 | **#50093** WhatsApp 重连后补投丢失消息 | 21 | OPEN / P1 | 消息可靠性，已挂起 8 个月 |

**链接：**
- #204775 https://github.com/openclaw/openclaw/issues/204775
- #197083 https://github.com/openclaw/openclaw/issues/197083
- #178359 https://github.com/openclaw/openclaw/issues/178359
- #192547 https://github.com/openclaw/openclaw/issues/192547
- #200756 https://github.com/openclaw/openclaw/issues/200756
- #50093 https://github.com/openclaw/openclaw/issues/50093

### 热点分析

**“更新路径”是绝对核心矛盾。** 评论数前 5 中有 3 条直接围绕 update/doctor，第 1 名 #204775 以 75 条评论成为设计级讨论中心。背后诉求非常清晰：用户不再接受“更新后需要手工修状态”，要求**原子化、可回滚、可观测**的升级体验。这与 40 位贡献者、100 PR/版本的发布节奏形成张力——**发布越快，升级可靠性越成为信任瓶颈**。

**第二热点是会话状态一致性。** #190563（P0，15 评论）的 Codex provider review/native thread 不匹配、#172031 的 modelPromptProjection 失效、#177210 的 webchat 重复回答，共同指向“长会话 + 多运行时”下的状态机脆弱性。

**第三热点是安全与密钥管理。** #76493（15 评论、6 👍）要求 `mcp.servers[].env` 支持 SecretRef 对象，是今日点赞最高的功能请求；#65624 的 Mattermost 明文回调 token（CVSS 7.6/8.6）仍是未决 P1。

---

## 5. Bug 与稳定性

### P0（发布阻断）

| Issue | 问题 | Fix PR 状态 |
|---|---|---|
| [#197083](https://github.com/openclaw/openclaw/issues/197083) | Doctor WAL 发布验证失败，11.3 更新部分完成，拒绝回滚 | ❌ `no-new-fix-pr` |
| [#190563](https://github.com/openclaw/openclaw/issues/190563) | 无法恢复暂停的 Codex chat：provider review 与 native thread 不匹配 | ❌ `no-new-fix-pr`，需安全评审 |
| [#201468](https://github.com/openclaw/openclaw/issues/201468) | macOS 启动告警给出通用凭据恢复步骤，未提示 schema 迁移拒绝 | ⚠️ `linked-pr-open` |
| [#201472](https://github.com/openclaw/openclaw/issues/201472) | 死 Gateway lock（无 `processNamespace`）阻塞维护并回滚 11.5 更新 | ❌ `no-new-fix-pr` |

### P1（高影响）

| Issue | 问题 | Fix PR 状态 |
|---|---|---|
| [#178359](https://github.com/openclaw/openclaw/issues/178359) | `doctor --fix` 挂起 15+ 分钟，crash-loop | ❌ `no-new-fix-pr` |
| [#50093](https://github.com/openclaw/openclaw/issues/50093) | WhatsApp 重连后消息静默丢失 | ❌ `no-new-fix-pr`，需 live repro |
| [#203442](https://github.com/openclaw/openclaw/issues/203442) | 更新激活 Doctor 报 “deepseek Doctor source must be prepared” | ❌ `no-new-fix-pr` |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm 更新期间 Gateway 停机约 19 分钟，且逐版本恶化 | ❌ `no-new-fix-pr` |
| [#65624](https://github.com/openclaw/openclaw/issues/65624) | Mattermost slash command 明文回调泄露可复用 token | ⚠️ `linked-pr-open`，需安全评审 |
| [#191855](https://github.com/openclaw/openclaw/issues/191855) | 更新器在可写 npm prefix 上误报 EACCES | ⚠️ `linked-pr-open` |

### P2/P3（性能与体验）

- [#163107](https://github.com/openclaw/openclaw/issues/163107) HEIC `view_image` 失败时每次泄漏 250–400 MB RSS
- [#182143](https://github.com/openclaw/openclaw/issues/182143) sqlite-vec KNN 重复计算余弦距离，650 向量索引约 1.1 秒/查询
- [#181084](https://github.com/openclaw/openclaw/issues/181084) 35k 事件 / 228 MB 主会话导致多秒 SQLite 快照读
- [#168743](https://github.com/openclaw/openclaw/issues/168743) macOS Control UI 每 12–16 秒重连，14,243 次 4008 关闭
- [#92473](https://github.com/openclaw/openclaw/issues/92473) Model fallback notice 泄露到外部用户频道
- [#177210](https://github.com/openclaw/openclaw/issues/177210) Webchat continuation 基于过期用户请求产生重复回答

**稳定性结论**：今日 P0 全部集中在**更新/迁移链路**，且 4 条 P0 中 3 条无 fix PR。这不是零散 bug，而是**更新器架构债务的集中暴露**。#204775 的设计讨论若不能尽快收敛，后续每个版本都可能重复触发同类阻断。

---

## 6. 功能请求与路线图信号

### 高概率进入下一版本（已有 linked PR 或明确设计）

| 需求 | Issue | 信号 |
|---|---|---|
| Skill Workshop 超大会话的上下文预算/跳过策略 | [#150238](https://github.com/openclaw/openclaw/issues/150238) | `linked-pr-open`，P2，diamond lobster |
| memory FTS 增加 CJK bigram 分词器 | [#170997](https://github.com/openclaw/openclaw/issues/170997) | `linked-pr-open`，中文 2 字查询当前 0 命中 |
| memory 可配置 per-entry chunking | [#179954](https://github.com/openclaw/openclaw/issues/179954) | `linked-pr-open` |
| prepared-release 更新架构 | [#204775](https://github.com/openclaw/openclaw/issues/204775) | 75 评论设计讨论，属发布基础设施 |
| 同频道线程召回 | [#163267](https://github.com/openclaw/openclaw/pull/163267) | PR 已开，`waiting on author` |

### 中期候选（需求明确、缺实现）

- **#76493** `mcp.servers[].env` 支持 SecretRef 对象（6 👍，今日点赞最高）
  https://github.com/openclaw/openclaw/issues/76493
- **#179292** 按 surface（agent/channel/cron/subagent）的用量预算与成本归因
  https://github.com/openclaw/openclaw/issues/179292
- **#130247** cron 增加 `--until` / `--max-runs` 与累计运行计数
  https://github.com/openclaw/openclaw/issues/130247
- **#107433** `openclaw backup` 支持 manifest 声明的有意省略路径
  https://github.com/openclaw/openclaw/issues/107433
- **#170562** Doctor 恢复 stranded requester settle wake
  https://github.com/openclaw/openclaw/issues/170562
- **#138990** 前台 WebChat 长任务的强制检查点与有界让出
  https://github.com/openclaw/openclaw/issues/138990

### 低优先级但社区有明确场景

- #137110 Telegram `sendDice`
- #184803 Talk 关闭/替换语音任务回执
- #170261 Matrix 最终回复以新消息投递
- #167341 可覆盖的模型请求失败文案
- #179685 IMAP durable handoff

**路线图判断**：下一版本大概率围绕**更新可靠性 + 记忆检索质量（CJK/chunking）+ 会话状态修复**展开；成本治理（#179292）与备份完整性（#107433）尚未形成 PR，属于下一阶段议题。

---

## 7. 用户反馈摘要

**最强烈的不满：升级体验。**

用户反复描述同一类场景——“更新看起来成功了，但系统处于半完成状态”。#197083 的 `state-migrated-no-rollback` 让用户既不能回滚也不能继续；#181662 报告 npm 更新期间 Gateway 停机约 19 分钟且“每个版本都在变长”；#191855 则是可写目录被误判 EACCES。这些不是边缘案例，而是**生产部署的日常路径**。

**Doctor 从“救火工具”变成“新的故障点”。**

#178359 中 `doctor --fix` 静默挂起 15 分钟以上，#201472 中一个残留锁文件就让维护无法进入。用户对 Doctor 的期待是“最后一道保险”，当前体验削弱了这一信任。

**消息可靠性仍是跨平台痛点。**

WhatsApp 重连丢消息（#50093，已挂 8 个月）、reasoning-only 重试导致重复发送（#179003）、投递失败警告长期不消失（#207897 正在修）。IM/渠道类用户对“静默丢失”容忍度最低。

**性能诉求集中在资源受限环境。**

ARM64 1 GiB 下 Gateway 就绪后仍 OOM（#192547），大会话 SQLite 快照多秒阻塞（#181084），HEIC 处理内存泄漏（#163107）。自托管与容器用户是主要发声群体。

**正面信号：**

40 位贡献者、单日 184 条 PR 合并/关闭，说明社区参与度高、小修复流转快；大量 PR 附带截图证明与行为用例（`proof: 📸 screenshot`），工程质量意识在提升。用户也愿意以 Agent 代笔方式提交高质量复现（如 #181084、#179003），形成“AI 辅助报障”的新模式。

---

## 8. 待处理积压

### 长期未决的高价值 Issue

| Issue | 创建时间 | 优先级 | 积压天数 | 备注 |
|---|---|---|---|---|
| [#50093](https://github.com/openclaw/openclaw/issues/50093) WhatsApp 重连补消息 | 2026-03-19 | P1 | ~255 天 | 消息丢失，需 live repro |
| [#65624](https://github.com/openclaw/openclaw/issues/65624) Mattermost 明文 token | 2026-04-13 | P1 | ~230 天 | CVSS 7.6/8.6，安全 |
| [#76493](https://github.com/openclaw/openclaw/issues/76493) SecretRef in mcp env | 2026-05-03 | P2 | ~210 天 | 6 👍，安全最佳实践 |
| [#107433](https://github.com/openclaw/openclaw/issues/107433) backup manifest omissions | 2026-07-14 | P2 | ~138 天 | 数据完整性 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) cron 结束条件 | 2026-08-26 | P3 | ~95 天 | 调度器缺终止语义 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) WebChat 检查点 | 2026-09-05 | P2 | ~85 天 | 长任务可控性 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) Telegram sendDice | 2026-09-03 | P3 | ~87 天 | 低复杂度 |

### 长期挂起的 PR

- **#163267** 同频道线程召回（2026-10-02 创建，XL，`waiting on author`）
  https://github.com/openclaw/openclaw/pull/163267
- **#201274** 移除未使用的 automation wake setting（2026-11-18，XL，兼容风险 🚨）
  https://github.com/openclaw/openclaw/pull/201274

### 维护者负载预警

- **316 条待合并 PR**，而今日仅 184 条完成合并/关闭，净积压仍在扩大。
- 多条 P0/P1 Issue 标记 `clawsweeper:needs-maintainer-review` / `needs-product-decision`，说明瓶颈不只在代码，也在**产品决策**。
- 建议优先处理：
  1. 收敛 #204775 的更新器设计，明确 ownership 与回滚契约；
  2. 为 4 条 P0 中的 #197083、#201472 指派 owner；
  3. 对 `no-new-fix-pr` 的 P1 安全类 Issue（#65624）设定 SLA。

---

**日报结论**：OpenClaw 今日展现出顶级开源项目的吞吐能力，但“发布速度”与“升级可靠性”之间的剪刀差正在扩大。短期健康度取决于维护者能否把 #204775 的设计共识转化为可合并的更新器改造；中期则需解决 316 条 PR 的审查瓶颈，否则社区贡献热情将先于代码质量见顶。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告  
**数据日期：2026-11-29｜样本：OpenClaw、Zeroclaw、PicoClaw、QwenPaw、Hermes Agent、AstrBot、DeepSeek Harness**

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态已进入“功能扩张与稳定性债务并行”的阶段：头部项目单日可处理数百条 Issue/PR，版本列车高速推进；中小项目则围绕 MCP、插件、安全隔离和多平台适配快速补位。竞争焦点正从“能否调用工具”转向“升级是否可回滚、权限是否可治理、长会话是否可靠、插件生态是否可管理”。MCP/连接器、语音/Office/IM 等入口扩张明显，但更新链路、状态恢复和资源上限正在成为新的信任瓶颈。社区对“半完成升级、静默丢失、误恢复、安全边界绕过”的容忍度显著下降。整体看，生态已从 Demo 竞争进入生产可用性与平台治理竞争。

---

## 2. 各项目活跃度对比

| 项目 | Issues 24h | PR 24h | Release 情况 | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 更新 318（活跃 198 / 关闭 120） | 更新 500（待合并 316 / 合并关闭 184） | v2026.11.11：134 commits、100 PR、40 contributors | 开发热度 A+；发布稳定性 B-；审查出口窄，P0 集中于更新/迁移链路 |
| **Zeroclaw** | 更新 7（活跃 6 / 关闭 1） | 更新 49（待合并 48 / 合并关闭 1） | 0 | 高活跃、低合并吞吐；安全审计 PR 集中，MCP 健康检查 S1 待处理 |
| **PicoClaw** | 更新 4（活跃 3 / 关闭 1） | 更新 5（待合并 2 / 合并关闭 3） | 0 | 活跃度中等偏低；新增两条高危安全边界 Bug 且暂无 fix；维护信任风险上升 |
| **QwenPaw** | 更新 7（活跃 6 / 关闭 1） | 更新 6（待合并 5 / 合并关闭 1） | 0 | 中高活跃、合并吞吐偏低；Windows 一致性与配置热重载回归需优先 |
| **Hermes Agent** | 更新 500（活跃 115 / 关闭 385） | 更新 500（合并关闭 337；待合并约 163） | v0.23.5 稳定版 + canary（窗口内） | 良好偏活跃；关闭率高、积压消化强，但 P0/P1 长尾与 163 待合并 PR 仍存 |
| **AstrBot** | 更新 19（活跃 9 / 关闭 10） | 更新 41（待合并 27 / 合并关闭 14） | 0 | 中高活跃、修复响应积极；待合并 PR 占当日约 65.9%，审查吞吐为瓶颈 |
| **DeepSeek Harness** | 未启用 Issues/PR；Discussions 更新 109 | 未启用 | dsh-v0.2.3-alpha.3：24 项变更（5 新功能/13 优化/6 修复） | 功能扩张与生态成型健康；长会话 OOM 问题成簇，桌面端分发滞后 |

> 注：Hermes 的“待合并约 163”来自报告摘要；DeepSeek Harness 未启用 Issues/PR，代码合并经 Releases 落地，不能以 PR=0 判定无进展。

---

## 3. OpenClaw 在生态中的定位

**优势：规模与链路完整度处于第一梯队。** OpenClaw 单日 Issues 更新 318、PR 更新 500、184 条 PR 合并/关闭，v2026.11.11 含 100 PR、40 contributors；与 Hermes 同处超高吞吐层。其覆盖更新器、Doctor、Codex 运行时、Control UI、MCP、memory 等核心链路，更接近“个人 AI 助手运行时/控制平面”，而非单一聊天机器人。

**技术路线差异：强版本列车 + 本地状态迁移 + 自愈工具链。** 相比 Hermes 的平台矩阵与企业 RBAC、DeepSeek Harness 的桌面通用助手+连接器、AstrBot 的 IM/插件平台、Zeroclaw 的安全审计+Wasm 插件、PicoClaw 的轻量安全边界，OpenClaw 更强调版本化发布、state/schema migration、Doctor 诊断与 Control UI 控制面。

**社区规模对比：贡献面最广，但审查出口压力最大。** OpenClaw 待合并 316 条，远高于 Zeroclaw 48、AstrBot 27、QwenPaw 5、PicoClaw 2；40 contributors/版本显示贡献面广。但 4 条 P0 中 3 条无 fix PR，说明“入口宽、出口窄”已成维护瓶颈。

**核心风险：发布速度与升级可靠性的剪刀差。** 用户不再接受“更新成功但系统半完成”。#204775 更新器设计讨论 75 评论、#197083 的 `state-migrated-no-rollback` 等问题，表明升级/回滚契约是 OpenClaw 当前最需要架构级收敛的信任基础设施。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目与证据 | 具体诉求 |
|---|---|---|
| **升级/恢复的原子化与可回滚** | OpenClaw #204775/#197083/#201472；Hermes #147938/#145469；AstrBot #11287；DeepSeek #14497/#12808 | 更新失败可回滚、状态迁移可观测；避免误恢复陈旧快照、Docker 非优雅退出、桌面端版本滞后 |
| **MCP/插件从“能用”到“可管理、可隔离”** | OpenClaw #76493；Zeroclaw #12766/#12767、`.cwasm` 加固；PicoClaw #3480；QwenPaw #8929；AstrBot #11408；DeepSeek 连接器标签；Hermes #161084 | MCP SecretRef、header 表单、健康检查、工具命名空间隔离、插件 provenance、按请求凭证路由 |
| **长会话/内存/状态一致性** | OpenClaw #181084/#190563；Hermes #145215/#161060/#139959；DeepSeek #12708/#14512/#14320/#14343；AstrBot #11244 | 会话体积上限、日志懒加载、崩溃后不自动重开、CJK 检索、工具调用上下文一致 |
| **安全边界与权限治理** | PicoClaw #3479/#3480；Zeroclaw P0/P1 安全 PR #12785/#12791；OpenClaw #65624/#76493；AstrBot #11283；Hermes OIDC/RBAC | workspace/exec 防护一致、工具执行前审批、明文 token 治理、企业 SSO 与多租户隔离 |
| **多平台/分发工程一致性** | Hermes Windows P0/P1；QwenPaw #8967/#8968/#8969/#8970；DeepSeek #6441/#14497/#12808；OpenClaw ARM64/macOS | Windows/WSL/ARM/容器/桌面包对齐；跨平台 CI 与发布矩阵补齐 |
| **插件/技能生态可发现与质量治理** | DeepSeek #1024/#2453；AstrBot #11444/#11437；Hermes #136931；OpenClaw #150238 | 插件导航、更新日志、版本可见性、技能自进化质量分层、上下文预算 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手运行时：更新器、Doctor、Codex runtime、Control UI、MCP、memory | 自托管开发者、生产部署者、核心贡献者 | 强版本列车、本地 state/schema 迁移、Doctor 自愈、控制面完整 |
| **Zeroclaw** | 安全审计、网关、MCP 健康、Wasm 插件加载 | 安全敏感型、K8s/容器运维用户 | 安全修复集中、`.cwasm` provenance、DNS 固定直连、插件加固 |
| **PicoClaw** | 轻量助手与 workspace/exec 安全边界 | 轻量自托管用户 | 活跃度低；重点暴露 workspace、MCP、子进程隔离、exec 防护绕过 |
| **QwenPaw** | AgentScope 生态、本地模型管理、Windows 桌面、MCP 配置 | 本地模型用户、Windows 桌面用户、中文社区 | MLX/llama.cpp 本地模型控制、stacked PR、配置热重载与 Windows CI |
| **Hermes Agent** | 广谱平台矩阵：Telegram/Signal/Tlon/Discord、桌面、profile、OIDC、Workflows | 团队/多 profile/企业用户 | 高吞吐发布、平台适配广、企业 RBAC/OIDC 与凭证路由信号强 |
| **AstrBot** | 聊天机器人/IM 适配器/插件平台、Dashboard、MCP | 社群运营、聊天机器人开发者 | 插件生态与 IM 适配器丰富；CI/测试治理、MCP 配置表单、工具审批 |
| **DeepSeek Harness** | 桌面通用 AI 助手：语音、Office 预览、IM 插件、连接器/MCP | 个人知识工作者、长周期开发者 | CLI/内核+桌面分发；插件/MCP 管理基础设施；alpha 快速扩张 |

---

## 6. 社区热度与成熟度

**第一层：超高吞吐、规模成熟但进入稳定性巩固。**  
- **OpenClaw**：单日 318 Issues、500 PR，发布密集，但 P0 集中于更新/迁移，316 待合并 PR 显示审查瓶颈。属于“开发热度高、发布稳定性需巩固”。  
- **Hermes Agent**：Issues 关闭率约 77%、PR 合并/关闭 337，v0.23.5 汇总约 338 PR，处于发布窗口后的积压消化期；但 Windows `state.db` P0、Docker 崩溃循环等长尾仍需处理。

**第二层：快速迭代、生态扩张。**  
- **DeepSeek Harness**：alpha.3 单版 24 项变更，语音/Office/IM/连接器齐发，插件生态自组织明显；但长会话 OOM 已成簇，需从“功能扩张”转向“资源治理”。  
- **AstrBot**：Issue 关闭率约 52.6%，同日出现 Bug→fix PR 配套；CI、Python 基线、MCP 配置、插件管理是当前工程治理主线。  
- **QwenPaw**：社区参与健康，3 条 first-time-contributor PR；但本地模型 stacked PR 开放约 20 天，Windows 测试与配置热重载是短板。  
- **Zeroclaw**：安全审计集中收敛，P0/P1 安全 PR 在审；但 48 条待合并、仅 1 条合并/关闭，交付吞吐明显偏低。

**第三层：轻量维护、信任修复。**  
- **PicoClaw**：24h 仅 4 Issues、5 PR、0 Release；新增 #3479/#3480 两条高危安全边界问题且暂无 fix，叠加 #3417“Active Fork & Continued Maintenance”讨论，维护信任风险高于代码风险。

---

## 7. 值得关注的趋势信号

1. **“可回滚的升级”正在成为 AI 助手的基础信任能力。** OpenClaw 的更新器 P0、Hermes 的 state.db 误恢复、AstrBot 的 Docker 优雅停止、DeepSeek 的桌面端滞后，均说明发布工程不再是后台问题，而是用户可感知的核心体验。开发者应将原子更新、备份、回滚、迁移可观测性列为非功能需求。

2. **MCP/插件治理从“接入”转向“安全与可管理”。** SecretRef、header 表单、工具命名空间、插件 provenance、workspace 隔离、执行前审批、按请求凭证路由等需求跨 OpenClaw、Zeroclaw、PicoClaw、QwenPaw、AstrBot、Hermes、DeepSeek 同时出现。下一阶段竞争点是“插件生态的权限模型与可发现性”。

3. **长会话是当前最集中的稳定性债务。** DeepSeek 三条独立 OOM/崩溃讨论、OpenClaw 大会话 SQLite 阻塞、Hermes >1 MiB 快照丢消息与 CJK 检索退化，均指向会话体积无上限、持久化全量解码、崩溃恢复缺少保护。建议将“会话资源上限、懒加载、崩溃恢复隔离”作为架构级主题。

4. **多平台一致性决定可感知质量。** Windows/WSL/ARM/容器/桌面分发的重复问题表明，跨平台 CI 与发布矩阵不是边缘工作。Hermes 的 Windows 欠账、QwenPaw 的 Windows 测试集中爆发、DeepSeek 的 Intel macOS 停更，都会直接消耗社区信任。

5. **企业化与多租户能力开始显性化。** Hermes 的 Keycloak OIDC + MCP 凭证路由、OpenClaw 的 SecretRef、AstrBot 的工具审批、Zeroclaw 的安全审计，说明个人助手正在向团队/企业场景延伸。多 profile 隔离、RBAC、成本归因、凭证路由将成为下一阶段平台能力。

6. **社区自组织能力增强，但官方响应速度决定留存。** DeepSeek 社区自建 28 项目插件导航、AstrBot 插件 changelog 诉求、PicoClaw fork 讨论，显示用户愿意补生态，但若官方缺少缺陷入口、更新日志和维护回应，贡献热情会先于代码质量见顶。

**对 AI 智能体开发者的参考：** 功能迭代可以快，但升级/恢复、MCP 权限、长会话资源上限必须作为“第一天设计约束”；同时建立跨平台 CI、审查吞吐机制和插件治理规范，否则高速迭代会被稳定性债务与社区信任流失反噬。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-11-29）

> **数据口径**：过去 24 小时 GitHub 更新数据。Issues 更新 7 条（新开/活跃 6、关闭 1）；PR 更新 49 条（待合并 48、已合并/关闭 1）；新版本 0 个。  
> **数据限制**：PR 评论数在提供数据中为 `undefined`，无法按评论量排序；已合并/关闭的 1 条 PR 未在样本中展示具体编号；以下分析基于 Issue 摘要、标签和 PR 描述。

---

## 1. 今日速览

- **高活跃、低合并吞吐**：24 小时 PR 更新 49 条，但待合并 48 条、仅 1 条合并/关闭，合并/关闭占比约 **2.0%**；无新版本发布。项目处于“修复与审查高活跃、交付落地偏慢”的状态。
- **安全修复供给集中**：多条 XL/高安全标签 PR 在审，包括 P0/P1 审计修复、DNS 固定直连、插件 `.cwasm` 反序列化加固、Provider 鉴权与 SSE 修复，说明安全审计正在集中收敛。
- **稳定性风险仍存**：S1 开放 Issue [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) 涉及 MCP 启动期间 `/health` 不可用导致 Kubernetes 存活探针重启守护进程；S2 [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) 涉及 MCP 工具静默丢失且 `/health` 仍为绿色。
- **单个 S1 已关闭**：[#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187) 关闭，严格 Provider 下 cached-turn 归一化污染会话的问题得到状态收敛，但样本中未展示对应 fix PR。
- **健康度判断**：活跃度高，安全响应积极；但 **48 条待合并 PR** 与长期 accepted 未闭环 Issue 形成审查积压风险。建议优先处理 S1 MCP 健康检查、P0/P1 安全 PR 和合并队列。

---

## 2. 版本发布

过去 24 小时新版本发布 **0 个**，最新 Releases 为空。无版本更新内容、破坏性变更或迁移注意事项可列。

---

## 3. 项目进展

- **已关闭重要 Issue**：[#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187) `[CLOSED]` S1 channel bug。`normalize_cached_channel_turns()` 在缓存轮次中将 `role=user` 文本合并进 `role=tool` 消息，导致严格 Provider 下会话被永久污染。该 Issue 已关闭，属于今日最明确的稳定性收敛信号。  
- **PR 合并/关闭**：24 小时 PR 更新 49 条，其中已合并/关闭 1 条，但提供样本未展示具体编号，无法复盘具体功能推进。待合并 48 条，说明大量工作仍在审查或修订阶段。  
- **在审高优先级安全 PR**：  
  - [#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785)：修复 runtime、gateway、channels、providers、plugins、memory、UI 的 P0/P1 审计发现，规模 XL，是今日安全收敛核心。  
  - [#12791](https://github.com/zeroclaw-labs/zeroclaw/pull/12791)：为 multimodal/LinkedIn 强制 DNS 固定直连，校验 browser goto，加固 `git_operations`，并排序 MCP tools。  
  - [#12789](https://github.com/zeroclaw-labs/zeroclaw/pull/12789)：要求 `.cwasm` 反序列化前具备可区分的 native-builder provenance，属于插件加载安全加固。  
  - [#12790](https://github.com/zeroclaw-labs/zeroclaw/pull/12790)：加固 auth-profiles/kilocli，修复 compatible proxy key 与 SSE 解码，改善 OpenAI wire handling。  
- **小型修复在途**：[#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788) Docker 默认启用 gateway pairing；[#12787](https://github.com/zeroclaw-labs/zeroclaw/pull/12787) 修复 tool_call 包装器引号闭合标签解析；[#12786](https://github.com/zeroclaw-labs/zeroclaw/pull/12786) 修复 PostgresMemory 未限定 agent 的 forget；[#12704](https://github.com/zeroclaw-labs/zeroclaw/pull/12704) 恢复工具结果时携带配对 tool name。  

**进展评估**：Issue 侧有 1 条 S1 关闭；PR 侧以安全加固与小型修复排队为主，实际合并交付有限。项目“向前迈进”更多体现在风险识别与修复提交，而非版本交付。

---

## 4. 社区热点

> PR 评论数缺失，以下热点以 Issue 评论数和标签风险综合判断。

- [#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187)：**3 条评论，今日评论最多**。严格 Provider 下 channel 缓存轮次归一化将 user turn 合并到 tool envelope，造成会话永久污染；S1、workflow blocked。背后诉求是 Provider 兼容层需要更稳健、幂等的消息归一化与损坏恢复。  
- [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104)：2 条评论，OpenAI Responses 丢弃 tool-result 图片附件。诉求是多模态工具结果在 Native tool results 中完整透传，而不是退化为纯文本 `function_call_output`。  
- [#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005)：2 条评论，要求 RPC 拒绝原因拆分为稳定机器标识 + 本地化人类消息，并完成 selector denial 本地化。标签含 `status:accepted`、`priority:p2`、`risk:high`，属于身份访问体验与自动化可观测性诉求。  
- MCP 启动韧性集群：[#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) 与 [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) 各 1 条评论，均由 K8s/container 场景触发。前者是启动期 `/health` 不响应导致 liveness 重启，后者是 MCP 启动失败后工具静默缺失但 `/health` 仍绿，反映健康检查语义与 MCP 重试/退避机制不足。  
- PR 侧按风险与规模看，[#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785)、[#12791](https://github.com/zeroclaw-labs/zeroclaw/pull/12791)、[#12443](https://github.com/zeroclaw-labs/zeroclaw/pull/12443) 和 [#12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) 值得关注：分别代表 P0/P1 安全修复、安全传输加固、破坏性 channel 插件迁移、被 blocked 的 OIDC 浏览器语音功能。

---

## 5. Bug 与稳定性

| 严重度 | 编号 | 状态 | 问题与影响 | Fix PR 情况 |
|---|---|---|---|---|
| **S1** | [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) | OPEN | gateway 在启动期 MCP tool listings 连接时不响应 `/health`，Kubernetes liveness probe 会在 MCP 故障期间重启 daemon，workflow blocked。 | 样本中未见直接 fix PR；与 #12767 同源场景，需优先处理。 |
| **S1** | [#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187) | CLOSED | channel cached-turn normalization 将 user turn 合并进 `role=tool` envelope，严格 Provider 下永久污染会话。 | 已关闭；具体 fix PR 未在样本中展示。 |
| **S2** | [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) | OPEN / in-progress | OpenAI Responses 将带图片附件的工具结果序列化为纯文本 `function_call_output`，多模态工具结果丢失。 | 样本中无直接 OpenAI Responses fix PR；[#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776) 涉及 OpenRouter tool-result 图片投递，非同一 Provider。 |
| **S2** | [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) | OPEN | channel 启动时 MCP 瞬时失败（HTTP 429/503、connection refused）后 agent 无 MCP 工具直至重启，且 `/health` 保持绿色，形成静默降级。 | 样本中未见直接 fix PR；与 #12766 构成 MCP 健康语义问题组。 |
| 未分级 UI/安全一致性 | [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) | OPEN | 0.8.7 `PairingDialog` 仍限制 6 位，而 `PairingCodePolicy` 默认 32 位字母数字；前端占位符与 `maxLength` 不匹配，影响配对体验与安全预期。 | 样本中无直接 fix PR；[#12788](https://github.com/zeroclaw-labs/zeroclaw/pull/12788) 仅调整容器默认配对开关，非该 UI 修复。 |

**稳定性结论**：今日关闭 1 条 S1，但仍存在 1 条开放 S1 和 2 条 S2；MCP 启动期健康检查/工具可用性是当前最需要维护者介入的稳定性主题。

---

## 6. 功能请求与路线图信号

- [#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005)：`status:accepted`、`priority:p2`，稳定 RPC 拒绝原因与本地化 selector denial。已被接受且 in-progress，**较可能进入后续版本**，但涉及 `risk:high` 和身份访问域，需安全评审。  
- [#12662](https://github.com/zeroclaw-labs/zeroclaw/issues/12662)：移除 `zeroclaw-hardware` 中二进制永不加载的 Raspberry Pi LED 工具。属低风险清理，**适合作为下一版本维护项**。  
- [#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776)：新增 feature-flagged macOS `computer_use` 工具与 OpenRouter tool-result 图片投递。默认关闭、风险配置控制，**可能以实验特性进入后续版本**。  
- [#11845](https://github.com/zeroclaw-labs/zeroclaw/pull/11845)：Dashboard 展示 OpenRouter 信用余额。用户可见、凭证保持服务端，若长期开放 PR 收敛，可能进入 Web/Dashboard 版本。  
- [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596)：浏览器用户名/密码与 TOTP 访问独立授权，含 Permissions 面板。依赖链较长，**大概率分阶段纳入**。  
- OIDC 系列：[#12716](https://github.com/zeroclaw-labs/zeroclaw/pull/12716)、[#12717](https://github.com/zeroclaw-labs/zeroclaw/pull/12717) 推进 refresh/revocation 请求与 certificate ledger，属身份架构能力，呈 stacked PR 分片推进。  
- [#12440](https://github.com/zeroclaw-labs/zeroclaw/pull/12440)：插件 host-mediated agent wake dispatch（`dispatch.wake`），平台能力信号强，但 XL 且涉及 Wasm/WIT 不稳定接口。  
- [#12443](https://github.com/zeroclaw-labs/zeroclaw/pull/12443)：将 IRC/Twitch 移出二进制转为 registry 插件，带 `breaking-change`、`risk:high`，是潜在 major 版本信号。

---

## 7. 用户反馈摘要

> 评论正文未提供，以下从 Issue 描述、评论数量和标签提炼。

- **严格 Provider 兼容性痛点**：用户遇到 cached-turn 归一化将用户消息并入 tool envelope，导致严格 Provider 会话永久污染（[#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187)）。这是 S1 workflow blocked，对生产会话影响大。  
- **多模态工具结果完整性不足**：OpenAI Responses 下工具结果图片附件丢失（[#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104)），影响依赖图片回传的 agent 工作流。  
- **Kubernetes/MCP 运维可靠性**：用户使用 Linux container、多个 `zeroclaw daemon`，MCP 瞬时 429/503/connection refused 会导致工具静默缺失或 liveness 重启；`/health` 语义不符合运维预期（[#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766)、[#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767)）。  
- **配对体验与策略不一致**：Dashboard 仍显示 6 位配对码，而默认策略为 32 位，用户会困惑（[#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)）。  
- **身份访问可观测性**：RPC denial 需要稳定错误码以便自动化处理，同时保留本地化消息（[#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005)）。  
- **满意度信号**：S1 Issue 关闭、accepted Issue 持续推进，显示维护者响应存在；但开放 S1、MCP 静默降级和 48 条待合并 PR 仍是用户可感知的风险与交付瓶颈。

---

## 8. 待处理积压

| 类型 | 编号 | 创建/开放时长 | 风险与建议 |
|---|---|---|---|
| Issue | [#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005) | 2026-09-20，约 **70 天** | 已 accepted、in-progress，但 `risk:high`、身份访问域，长期未闭环；建议拆分机器标识与本地化两部分推进。 |
| Issue | [#12662](https://github.com/zeroclaw-labs/zeroclaw/issues/12662) | 2026-11-22，约 **7 天** | 0 评论、低风险清理项；建议标记 good first issue 或直接排期删除不可达工具。 |
| PR | [#11845](https://github.com/zeroclaw-labs/zeroclaw/pull/11845) | 2026-10-18，约 **42 天** | OpenRouter 余额展示，size:L，长期开放；建议确认是否仍符合 Dashboard 规划。 |
| PR | [#12440](https://github.com/zeroclaw-labs/zeroclaw/pull/12440) | 2026-11-14，约 **15 天** | 插件 wake dispatch，size:XL、Wasm/WIT 平台能力，审查成本高；建议明确是否进入下一里程碑。 |
| PR | [#12443](https://github.com/zeroclaw-labs/zeroclaw/pull/12443) | 2026-11-14，约 **15 天** | IRC/Twitch 移出二进制，`breaking-change`、`risk:high`、size:XL；需版本发布策略与迁移文档协同。 |
| PR | [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) | 2026-11-19，约 **10 天** | 浏览器凭证/TOTP 独立授权，依赖 #12517、#12438、#12266；建议先解除依赖链。 |
| PR | [#12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) | 2026-11-15，约 **14 天** | 标记 `status:blocked`、`do-not-merge`；OIDC 浏览器语音需等待阻塞条件解除。 |
| PR 堆叠 | [#12717](https://github.com/zeroclaw-labs/zeroclaw/pull/12717) | 2026-11-26，约 **3 天** | 依赖 [#12716](https://github.com/zeroclaw-labs/zeroclaw/pull/12716)；虽非长期积压，但需按栈顺序审查，避免重复审阅成本。 |

**维护者关注建议**：今日优先级应为 **① 处理开放 S1 #12766 与关联 #12767 的 MCP 健康/重试语义；② 推进 P0/P1 安全 PR #12785、#12791、#12789、#12790 的审查拆分；③ 清理 48 条待合并 PR 中的小型低风险项，提升合并吞吐。**

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-11-29）

> 数据窗口：过去 24 小时｜数据来源：GitHub Issues / PR / Releases  
> 总体健康度判断：**活跃度中等偏低，社区贡献仍在，但维护风险与安全修复压力上升。**

## 1. 今日速览

- 过去 24 小时 Issues 更新 4 条（新开/活跃 3，关闭 1），PR 更新 5 条（待合并 2，已合并/关闭 3），新版本 0 个，版本节奏处于停滞状态。
- 新增动态以**安全边界类 Bug**为主：同日新开 #3479、#3480 两条高严重度问题，均涉及 workspace 限制、MCP 工具、子进程隔离与 exec 防护绕过，且暂未看到对应 fix PR。
- PR 侧有 1 个新 i18n 修复（#3478）和 1 个 OpenAI-compatible Provider 扩展待合并（#3471）；同时 3 个长期 PR 在 11-28 关闭，显示积压清理动作，但实际合并落地情况需以仓库为准。
- 社区关注点集中在**仓库维护状态**：#3417 “Active Fork & Continued Maintenance” 已有 6 条评论，反映部分社区成员对原仓库维护节奏的担忧。  
  链接：[Issues](https://github.com/sipeed/picoclaw/issues)｜[PRs](https://github.com/sipeed/picoclaw/pulls)｜[Releases](https://github.com/sipeed/picoclaw/releases)

## 2. 版本发布

- 过去 24 小时**无新版本发布**，无 Release Notes、破坏性变更或迁移注意事项可报告。  
  链接：[Releases](https://github.com/sipeed/picoclaw/releases)

## 3. 项目进展

今日无新版本，代码推进以**积压清理、小修复和 Provider 扩展待审**为主，整体向前迈进有限。

- **[CLOSED] PR #1158**：新增 `anthropic-messages` 协议，支持 Anthropic 原生 Messages API 格式，关联 Fixes #269。该 PR 自 2026-03-06 创建、2026-11-28 关闭，属于长期功能 PR 的清理；若已合并，将增强对 Anthropic 兼容代理服务的接入能力。  
  链接：https://github.com/sipeed/picoclaw/pull/1158
- **[CLOSED] PR #1555**：聚合合并 #1390、#1389、#1383、#1381 的修复，今日状态为关闭，利好积压 PR 清理。  
  链接：https://github.com/sipeed/picoclaw/pull/1555
- **[CLOSED] PR #1558**：聚合合并 #1344、#1342、#1341、#1331 的修复，同样属于长期积压清理。  
  链接：https://github.com/sipeed/picoclaw/pull/1558
- **[OPEN] PR #3478**：巴西葡萄牙语 i18n 修复，统一 OpenAI 登录设备码相关 UI 文案，待合并。  
  链接：https://github.com/sipeed/picoclaw/pull/3478
- **[OPEN] PR #3471**：新增 `llmtr` 作为 OpenAI-compatible Provider，默认 API Base 为 `https://llmtr.com/v1`，待合并。  
  链接：https://github.com/sipeed/picoclaw/pull/3471

**进展评估**：今日 3 个 PR 关闭/合并、2 个待合并、0 release。项目在积压清理上有动作，但新增安全 Bug 尚无 fix PR，实际稳定性收益有限。

## 4. 社区热点

- **Issue #3417 [OPEN] [Notice] Active Fork & Continued Maintenance**  
  作者 @afjcjsbx，创建于 2026-10-06，更新于 2026-11-28，评论 6 条。讨论焦点是原仓库“appears to be unmaintained”，社区仍有显著需求，因此作者建立并维护 fork。背后诉求是**持续维护、明确路线图与官方回应**，也是当前项目健康度的重要风险信号。  
  链接：https://github.com/sipeed/picoclaw/issues/3417
- **Issue #3454 [CLOSED] [stale] Model identifier validation suggests lowercasing unknown provider prefixes**  
  作者 @SecInsight，评论 5 条。问题指出模型编辑界面会对未知 provider 前缀建议小写化，可能破坏大小写敏感的上游模型 ID（如 `ACME/gpt-4o-mini`）。该 Issue 已 stale 关闭，但反映 **Provider 校验与上游兼容性之间的冲突**。  
  链接：https://github.com/sipeed/picoclaw/issues/3454

## 5. Bug 与稳定性

按严重程度排列：

- **高｜Issue #3480 [OPEN] [BUG] Guards cover less than the docs suggest**  
  摘要指出三类防护不一致：workspace restriction 不适用于 MCP tools；子进程隔离不适用于 `edit_file` / `append_file`；exec deny patterns 在命令词被引用后可绕过。该问题直接削弱文档承诺的安全边界，属于高严重度隔离/防护绕过。当前 0 评论，**未在今日 PR 列表中看到 fix PR**。  
  链接：https://github.com/sipeed/picoclaw/issues/3480
- **高｜Issue #3479 [OPEN] [BUG] Workspace and path checks can be left**  
  摘要指出在默认 `restrict_to_workspace: true` 下，allow-path siblings、符号链接目录、shell 前 swap、`.git` pointer 等路径可绕过 workspace/path 检查。该问题影响文件工具与 exec 的安全防护一致性，属于高严重度路径逃逸风险。当前 0 评论，**暂无可见 fix PR**。  
  链接：https://github.com/sipeed/picoclaw/issues/3479
- **中｜Issue #3454 [CLOSED] [stale] 模型标识小写化建议破坏大小写敏感上游 ID**  
  该问题可能导致大小写敏感的上游模型无法正确调用。虽已 stale 关闭，但数据中未提供关联 fix PR，存在未真正修复或重复报告的可能。  
  链接：https://github.com/sipeed/picoclaw/issues/3454

**稳定性结论**：今日新增两条高严重度安全边界 Bug，且均由同一安全分析方向提交，说明项目在 MCP、文件工具、子进程隔离和 exec 防护上的“文档承诺 vs 实际覆盖”存在系统性差距。

## 6. 功能请求与路线图信号

- **Provider 扩展**：PR #3471 新增 `llmtr` OpenAI-compatible Provider，若合并可丰富 `model_list` 的 provider 选择，属于低破坏性扩展，较可能进入后续版本。  
  链接：https://github.com/sipeed/picoclaw/pull/3471
- **Anthropic 原生协议**：PR #1158 曾提出 `anthropic-messages` 协议，今日关闭。若已合并，将补齐 Anthropic 原生 API 接入能力；若未合并，该需求仍值得在路线图中明确。  
  链接：https://github.com/sipeed/picoclaw/pull/1158
- **国际化**：PR #3478 修复巴西葡萄牙语设备码文案，显示 Web UI 本地化仍在补齐，适合作为小步快跑的维护型更新。  
  链接：https://github.com/sipeed/picoclaw/pull/3478
- **安全加固信号**：Issue #3479、#3480 虽为 Bug，但明确指向下一版本应优先处理的“防护一致性”路线图：MCP 工具纳入 workspace 限制、`edit_file`/`append_file` 纳入隔离、exec deny pattern 解析加固、路径检查覆盖符号链接与 `.git` pointer。  
  链接：https://github.com/sipeed/picoclaw/issues/3479｜https://github.com/sipeed/picoclaw/issues/3480

## 7. 用户反馈摘要

- **维护状态担忧**：Issue #3417 的 6 条评论表明，社区仍对 PicoClaw 有使用需求，但部分用户认为原仓库维护不活跃，因而转向 fork。核心诉求是官方明确维护计划与响应节奏。  
  链接：https://github.com/sipeed/picoclaw/issues/3417
- **模型配置兼容性痛点**：用户使用大小写敏感的上游模型命名空间时，不希望被自动建议改写为小写。反馈指向“校验规则应仅对已知 provider 生效，或允许用户覆盖”。  
  链接：https://github.com/sipeed/picoclaw/issues/3454
- **安全预期落差**：安全类 Issue 指出文档声称 agent 只能访问 workspace 文件，但 MCP tools、`edit_file`/`append_file`、exec quoting 等路径存在绕过。用户期待的是“所有入口一致执行同一套 guard”，而非仅主路径受限。  
  链接：https://github.com/sipeed/picoclaw/issues/3480｜https://github.com/sipeed/picoclaw/issues/3479
- **本地化贡献正向**：巴西葡萄牙语 UI 仍有英文残留，社区提交 PR #3478 修复，显示用户愿意为小范围体验改进贡献代码。  
  链接：https://github.com/sipeed/picoclaw/pull/3478

## 8. 待处理积压

- **Issue #3417**：自 2026-10-06 开放至今，更新至 11-28，6 条评论，涉及 fork 与持续维护声明。建议维护者正式回应维护状态、路线图与社区协作方式。  
  链接：https://github.com/sipeed/picoclaw/issues/3417
- **PR #3471**：自 2026-11-14 开放，至 11-28 仍待合并，约 15 天。属于低风险 Provider 扩展，建议尽快 review 或给出阻塞原因。  
  链接：https://github.com/sipeed/picoclaw/pull/3471
- **PR #1158**：2026-03-06 创建、2026-11-28 关闭，长期功能 PR。建议确认是否已合并、是否被替代，以及 `anthropic-messages` 需求是否仍开放。  
  链接：https://github.com/sipeed/picoclaw/pull/1158
- **PR #1555 / #1558**：均创建于 2026-03-14，2026-11-28 关闭，属于长期聚合修复 PR。建议维护者确认其中修复是否已实际落地，避免“关闭但未修复”的积压风险。  
  链接：https://github.com/sipeed/picoclaw/pull/1555｜https://github.com/sipeed/picoclaw/pull/1558
- **Issue #3454**：已 stale 关闭但评论 5 条，涉及模型 ID 大小写兼容。若未真正修复，建议补充回归测试或明确关闭原因，防止重复报告。  
  链接：https://github.com/sipeed/picoclaw/issues/3454

**维护提醒**：当前最需要关注的是 #3479/#3480 两条高严重度安全边界问题，以及 #3417 暴露的维护信任风险。前者影响稳定性与安全承诺，后者影响社区留存与贡献意愿。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报  
**报告日期：2026-11-29**｜统计窗口：过去 24 小时（数据更新日 2026-11-28）

## 1. 今日速览
1. 过去 24 小时 QwenPaw 共产生 **13 条 Issue/PR 更新**：Issues 7 条（新开/活跃 6、关闭 1），PR 6 条（待合并 5、已合并/关闭 1），**新版本发布 0 个**。
2. 整体活跃度评估为 **中高**：Issue 侧有持续缺陷报告和功能请求，PR 侧有 3 条 `first-time-contributor` 提交，社区参与面健康。
3. 但合并吞吐偏低：仅 1 个 PR 关闭，5 个待审；其中 [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) 已开放 20 天，属于大体量 stacked 功能。
4. 风险集中在 Windows 跨平台一致性与配置反馈：[#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) 报告配置保存返回 HTTP 200 但运行 workspace 未热重载，属于需优先关注的回归。
5. 项目健康度判断：**输入活跃、路线图信号明确，但交付节奏与 PR 评审吞吐需提升**；Windows 测试稳定性是当前明显短板。

## 2. 版本发布
本期 **无新版本发布（0 个）**，最新 Releases 为空；无破坏性变更或迁移注意事项需要提示。

## 3. 项目进展
本期唯一关闭的 PR 为 [#8854](https://github.com/agentscope-ai/QwenPaw/pull/8854)（CLOSED，size/S）：`fix(console): make conversation history keyboard focusable`，使 SDK 的反向消息滚动器成为具名可聚焦区域，改善键盘用户浏览会话历史的可访问性，关联修复 #8844。

待审 PR 中补充了若干修复/功能管线：
- [#8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)：隔离 Code Mode 在 spawn 子代理轮次中的 execution toolkit 上下文，避免单工具 Toolkit 污染后续轮次；首次贡献者提交。
- [#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965)：修复 cron 路由通过已移除的 `MultiAgentManager._workspaces` 查找默认工作区导致列表 500 的问题。
- [#8928](https://github.com/agentscope-ai/QwenPaw/pull/8928)：支持自定义 decision model endpoint，修复自定义 provider 决策模型无法设为默认的问题。
- [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)：本地模型管理的 MLX / llama.cpp GPU 控制与运行时自动更新，仍处于 stacked 待审状态。

**整体推进评估：小幅推进。** 本期实际关闭的 PR 仅 1 个，但修复队列得到补充；本地模型大功能仍在评审管线中，尚未转化为交付增量。

## 4. 社区热点
- [#8627](https://github.com/agentscope-ai/QwenPaw/issues/8627)（4 评论，已关闭）：Windows 下 Checkpoint 服务受 Git 长路径前缀影响，WeChat channel 卡在 `DEPENDENCY_ENVIRONMENT_AMBIGUOUS`。这是本期评论最多的条目，反映复杂 Windows 环境下的依赖诊断与长路径兼容仍是高成本问题。
- [#8732](https://github.com/agentscope-ai/QwenPaw/issues/8732)（2 评论，OPEN）：希望在 Settings Center 增加 Appearance 页面，自定义欢迎头像、问候语、布局位置和背景。诉求从“功能可用”转向“界面个性化”。
- [#8929](https://github.com/agentscope-ai/QwenPaw/issues/8929)（2 评论，OPEN）：MCP 配置页缺少 header 表单，许多 MCP 需要 header 认证，用户只能转原生 JSON 配置。核心诉求是降低协议配置门槛。

**热度判断：** 绝对讨论量不高，所有条目 👍 均为 0，社区反应信号弱；PR 评论数未提供，无法横向比较。当前热点集中在 **Windows 稳定性、配置 UI 易用性、个性化能力**。

## 5. Bug 与稳定性
| 严重度 | 条目 | 状态 | 影响 | 是否已有 fix PR |
|---|---|---|---|---|
| 高 | [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) 保存 channel 配置后默认 Scroll workspace 未热重载，回归自 #8532 | OPEN | HTTP 200 假成功，运行配置与保存结果不一致 | 本期数据未显示直接 fix PR |
| 高 | [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) Windows Desktop Tauri/WebView2：中文日期格式硬编码、粘贴图片附件截断到 `C:\`、宽 Markdown 表格无滚动条 | OPEN | 日常 UI 与附件可用性受损 | 未显示 |
| 高（已关闭） | [#8627](https://github.com/agentscope-ai/QwenPaw/issues/8627) Checkpoint 长路径失败 + WeChat channel 依赖环境歧义 | CLOSED | Windows 2.3.0-beta.2 环境阻塞 | 已关闭；关闭原因及关联修复未在数据中提供 |
| 中 | [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968) Windows ACP stdin-close 集成测试在全量 pytest 中挂起 | OPEN | 贡献者测试套件阻塞 | 未显示 |
| 中 | [#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970) Windows shell 集成测试成功用例使用 POSIX `printf` / `true` | OPEN | PowerShell 下测试无法命中成功路径 | 未显示 |

本期未见新崩溃或数据丢失报告；稳定性风险主要集中在 **配置热重载一致性** 与 **Windows 测试/桌面兼容性**。

## 6. 功能请求与路线图信号
| 需求 | 信号与现状 | 关联 PR/基础 | 纳入下一版本判断 |
|---|---|---|---|
| [#8929](https://github.com/agentscope-ai/QwenPaw/issues/8929) MCP 配置页增加 header 表单 | 认证类 MCP 配置需手写 JSON，UI 覆盖不足 | 暂无直接 PR | 需求明确，但短期不一定进入下一版本；建议排期评估 |
| [#8732](https://github.com/agentscope-ai/QwenPaw/issues/8732) Settings Center 增加 Appearance 页面 | 欢迎屏/背景定制，摘要称多数底层组件已存在 | 暂无直接 PR | 中短期可行，取决于产品与 UI 决策 |
| [#8928](https://github.com/agentscope-ai/QwenPaw/pull/8928) 支持自定义 decision model endpoint | 已有实现 PR，处于 Under Review / first-time-contributor | PR #8928 | 最接近落地，可能进入下一功能版本 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) 本地模型 MLX / llama.cpp GPU 与自动更新 | XXL/L 体量，stacked 合并顺序明确 | PR #8647、#8649 | 路线图信号强，但评审周期长，预计不会快速进入补丁版 |

## 7. 用户反馈摘要
基于 Issue/PR 标题与摘要（未提供评论正文）提炼：

- **Windows 场景是主要痛点**：长路径、WeChat channel 依赖歧义、Tauri/WebView2 下中文日期硬编码、粘贴图片路径截断、宽表格裁剪，以及 PowerShell 下测试不兼容。相关：[#8627](https://github.com/agentscope-ai/QwenPaw/issues/8627)、[#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)、[#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)、[#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)。
- **配置体验存在“可发现性”和“假成功”问题**：MCP header 需转 JSON；保存配置返回 200 但 workspace 未热重载；cron 默认工作区查找失效导致 500（由 [#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965) 修复）。用户期望“表单化配置”和“保存即生效”。
- **需求从“能用”转向“好用/可配置”**：外观定制 [#8732](https://github.com/agentscope-ai/QwenPaw/issues/8732)、自定义决策模型端点 [#8928](https://github.com/agentscope-ai/QwenPaw/pull/8928) 均体现个性化与模型配置诉求。
- **满意度信号**：本期数据未提供明确正面反馈；从修复内容看，[#8854](https://github.com/agentscope-ai/QwenPaw/pull/8854) 对键盘可访问性有正向价值。不满意主要集中在跨平台一致性、配置反馈失真和测试稳定性。

## 8. 待处理积压
- [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)：开放约 20 天，XXL，managed MLX engine + runtime auto-update，stacked 在 #8649 之上。建议明确 review owner 与合并顺序，避免长期占用评审带宽。
- [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)：开放约 20 天，size/L，llama.cpp GPU controls + auto-update，是 #8647 的前置 PR。若路线图确认本地模型优先级，应优先推进。
- [#8732](https://github.com/agentscope-ai/QwenPaw/issues/8732)：开放约 15 天，2 评论，Appearance 页面需求。建议给出 roadmap 标签或拆分可落地的最小 UI 范围。
- [#8929](https://github.com/agentscope-ai/QwenPaw/issues/8929)：开放 3 天，2 评论，MCP header 表单。尚属正常窗口，但 MCP 认证是高频配置场景，可提前评估设计。
- 已关闭但值得复盘的 [#8627](https://github.com/agentscope-ai/QwenPaw/issues/8627)：4 评论、Windows 长路径与依赖诊断问题，建议沉淀为知识库/诊断工具需求。

**维护提醒：** 当前最大积压风险是本地模型 stacked PR；Windows 测试相关 Issue 集中出现（#8968/#8969/#8970），建议指定 CI/Windows 兼容性 owner 并优先处理 #8969 的配置热重载回归。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-11-29

> 数据窗口：过去 24 小时 | 数据源：github.com/NousResearch/hermes-agent

---

## 一、今日速览

1. **高热度收敛日**：过去 24 小时 Issues 更新 500 条（关闭 385、新开/活跃 115），PR 更新 500 条（合并/关闭 337），日均吞吐处于本月高位，维护团队正在消化 v0.23.5 发布窗口的集中积压。
2. **版本节奏紧凑**：稳定版 v0.23.5（11-27）与 canary 版 v0.23.5+canary（11-28）相继发布，v0.23.5 一次性汇总了自 v0.23.4 以来约 **338 个 PR**，完整整理说明将随 v0.24.0 发布。
3. **P0/P1 稳定性风险浮现**：Windows `state.db` 误判损坏恢复陈旧快照（#147938，P0）、Docker 网关启动崩溃循环（#142743，P1）等长周期高优问题仍在开放状态，需持续关注。
4. **社区讨论集中在"profile 生命周期""权限边界""跨平台可用性"** 三大主题，功能类与稳定性类诉求并行。
5. **健康度评估：良好偏活跃**。高关闭率（Issues 77%、PR 67.4%）与高合并吞吐显示积压清理效率高，但 163 个待合并 PR 和多个 P0/P1 长尾问题提示存在流程瓶颈与质量风险点。

---

## 二、版本发布

### v0.23.5（稳定版，2026-11-27）
- **性质**：补丁版本，将自 v0.23.4 以来合并的 **约 338 个 PR** 汇总发布，覆盖 GitHub Release（CLI 与安装器）、Microsoft Store 应用、Docker 与 Hermes Cloud。
- **破坏性变更**：Release 条目未明确列出破坏性变更，但 338 个 PR 的聚合体量意味着升级后行为变化面较大，建议升级前重点验证自定义配置与插件兼容性。
- **迁移注意**：本轮完整的"精选更新说明"将随 **v0.24.0** 发布，v0.23.5 仅作为稳定承载版本，因此细节内容需以 v0.24.0 的笔记为准。
- 链接：https://github.com/NousResearch/hermes-agent/releases

### canary.20261128T064458Z-v0.23.5（2026-11-28）
- **性质**：基于 v0.23.5 的 canary 构建，面向桌面端分发验证，含 macOS Apple Silicon (DMG)、安装包等下载矩阵。
- **影响面**：仅面向尝鲜渠道，不建议生产环境使用。
- 链接：https://github.com/NousResearch/hermes-agent/releases

---

## 三、项目进展

今日合并/关闭的 PR 覆盖 **CLI 命令、办公文档工具、桌面 UX、网关性能与平台适配** 多条主线，项目实质向前推进的幅度明显：

| 方向 | PR | 说明 |
|---|---|---|
| CLI/自动化 | [#43989](https://github.com/NousResearch/hermes-agent/pull/43989) `feat: /loop` | 新增持久化定时 Agent 循环，支持固定周期与动态自适调节，并含去重与自动暂停 |
| 平台适配 | [#19019](https://github.com/NousResearch/hermes-agent/pull/19019) | Telegram 新增 `/yalla` 长任务模式，保护运行中会话不被误停 |
| 平台扩展 | [#26300](https://github.com/NousResearch/hermes-agent/pull/26300) | Tlon 适配器扩容，补齐 OpenClaw 风格群组/频道读路径 |
| 平台扩展 | [#84592](https://github.com/NousResearch/hermes-agent/pull/84592) | Signal 新增"观察未提及群消息"开关（默认关闭，按群缓冲窗口） |
| 桌面体验 | [#61381](https://github.com/NousResearch/hermes-agent/pull/61381) | 聊天可读性（气泡、过程追踪折叠）与 Windows 托盘常驻行为优化 |
| 桌面体验 | [#50922](https://github.com/NousResearch/hermes-agent/pull/50922) | 状态栏显示当前 profile 与运行会话数，多 profile 场景更清晰 |
| 桌面可用性 | [#38904](https://github.com/NousResearch/hermes-agent/pull/38904) | 支持 JIS 键盘缩放快捷键 |
| 模型兼容 | [#32731](https://github.com/NousResearch/hermes-agent/pull/32731) | 修复 GPT-5.5 Codex 后端流式兼容性 |
| 视觉能力 | [#7713](https://github.com/NousResearch/hermes-agent/pull/7713) | Vertex AI 异步视觉适配器修复（去重 `close()`、更新文档） |
| 文档/流程 | [#43684](https://github.com/NousResearch/hermes-agent/pull/43684) | 固化 Studio Hermes 运营与交接流程文档 |

**评估**：本日合并方向以"平台矩阵扩展（Telegram/Signal/Tlon）+ 桌面体验打磨 + 模型兼容修复"为主，属**广谱性能力补齐**而非单点突破。结合 v0.23.5 的 338 PR 汇总，整体向前迈进属于**中等偏大的一步**，为 v0.24.0 的正式说明积累了大量素材。

---

## 四、社区热点

以下按评论活跃度排序，反映社区真实关注焦点：

1. **[#155595 [OPEN] [P3] Profile 创建与生命周期追踪](https://github.com/NousResearch/hermes-agent/issues/155595)** — 23 条评论
   多 profile 体系的正式调查与跨模块 handoff 跟踪：网关所有权/恢复、共享凭证、模型继承、clone 安全、Honcho 抽取、客户端反馈。**诉求：多租户/profile 隔离的体系化治理**，是当前讨论最集中、跨度最大的议题。

2. **[#34390 [OPEN] [P3] dashboard 支持 `--allowed-hosts`](https://github.com/NousResearch/hermes-agent/issues/34390)** — 18 条评论，3 👍
   反向代理与 Tailscale Serve 场景下，dashboard 默认绑定 `127.0.0.1` 且强制 Host 头校验（防 DNS rebinding，GHSA-ppp5-vxwm-4cf7）。**诉求：安全校验与自托管易用性的平衡**，属典型"安全特性牺牲可用性"的社区摩擦点。

3. **[#147938 [OPEN] [P0] Windows `state.db` 误判活锁为损坏并回滚陈旧快照](https://github.com/NousResearch/hermes-agent/issues/147938)** — 14 条评论
   更新暂停窗口期头读取失败被当作损坏处理，进而恢复数月前的 snapshot，并把成功恢复误报为"未完成"。**诉求：数据安全与恢复语义正确性**，P0 优先级且已持续近一个月，是最值得警惕的稳定性黑点。

4. **[#122349 [OPEN] [P3] 插件运行态触发无限 sync/rebuild/re-exec 循环](https://github.com/NousResearch/hermes-agent/issues/122349)** — 13 条评论
   `members_stamp()` 对成员目录做全量哈希，运行态写入导致哈希持续变化，引发无限重建。**诉求：插件依赖环境判定的稳定性意识**。

5. **[#136931 [OPEN] [P3] 技能自进化可能反向退步](https://github.com/NousResearch/hermes-agent/issues/136931)** — 11 条评论
   一次性绕行方案或窄化澄清被固化为"持久经验"，污染技能库。**诉求：自进化质量的"经验分层"机制**（持久经验 vs 临时修复 vs 任务局部约束）。

6. **[#145215 [OPEN] [P1] 会话恢复快照超过 1 MiB 时 Owner 转发丢消息](https://github.com/NousResearch/hermes-agent/issues/145215)** — 11 条评论
   websocket 默认 `max_size` 与长会话快照冲突，导致长 Bot Chat 中用户消息静默丢失。**诉求：长会话的可靠性保障与错误可见性**。

> **信号解读**：社区讨论从"单点功能"转向**架构级治理**（profile 隔离、技能进化质量、消息可靠性），说明项目已进入规模用户的真实痛点阶段。

---

## 五、Bug 与稳定性

按严重程度排列（标注是否存在对应 fix PR：本次数据中未见明确关联 PR）：

### 🔴 P0
- **[#147938](https://github.com/NousResearch/hermes-agent/issues/147938)** Windows：`state.db` 校验误将活锁当损坏，回滚数月前快照并误报恢复成功。
  → **数据安全级风险**，无关联 fix PR；建议优先排期。

### 🟠 P1
- **[#145215](https://github.com/NousResearch/hermes-agent/issues/145215)** 会话恢复快照 >1 MiB 导致 Owner 转发丢消息 → 长会话消息丢失，无 fix PR。
- **[#142743](https://github.com/NousResearch/hermes-agent/issues/142743)** Docker 全新网关在自建 `gateway.sock` 上触发 `unsafe_control_permissions` 崩溃循环（v0.22.3–v0.23.5）→ 影响容器化部署，无 fix PR。
- **[#142670](https://github.com/NousResearch/hermes-agent/issues/142670)** Discord 重连失败后 watcher 在 `_cancel_bot_task` 永久挂起，后续所有消息报 `RuntimeStoreError: not_found` → 平台通道失效，无 fix PR。
- **[#145469](https://github.com/NousResearch/hermes-agent/issues/145469)** 装有 musl-libc 的 glibc 主机被误判为 musl 目标，`hermes update` 失败（8 KiB 探测不足）→ 升级链路断裂，无 fix PR。

### 🟡 P2
- **[#138974](https://github.com/NousResearch/hermes-agent/issues/138974)** Windows 升级破坏 `%LOCALAPPDATA%\hermes\tools\*` 继承 ACL，桌面后端无法拉起（Access denied）。
- **[#139959](https://github.com/NousResearch/hermes-agent/issues/139959)** 多进程共享 `state.db` 时租约续期被 writer 锁饿死，长健康回合被硬中断。
- **[#143065](https://github.com/NousResearch/hermes-agent/issues/143065)** MiniMax Anthropic 端点忽略 `thinking.budget_tokens`，`/reasoning` 形同虚设（3 👍）。
- **[#144334](https://github.com/NousResearch/hermes-agent/issues/144334)** Kanban owner-run worker 日志无实时工具流，退出尾部早于回复。
- **[#131751](https://github.com/NousResearch/hermes-agent/issues/131751)** 桌面 `@file` 补全在启动 profile 的 Docker 沙箱执行，导致其他 profile 容器被孤立创建。
- **[#157439](https://github.com/NousResearch/hermes-agent/issues/157439)** 开启 `runtime_footer` 后 `deepcopy` 失败，每轮结算报 `TypeError`。
- **[#161060](https://github.com/NousResearch/hermes-agent/issues/161060)** CJK 短 token 使 `session_search` 退化为 LIKE 全扫，日文查询仅返回最新会话。
- **[#161023](https://github.com/NousResearch/hermes-agent/issues/161023)** Windows 桌面聊天输入框 Ctrl+C/V/X/A/Z 全部失效（11-28 新报）。

### 🟢 P3 / 平台细节
- [#142157](https://github.com/NousResearch/hermes-agent/issues/142157) profile 路由频道内"Always Approve"写入根配置导致反复弹窗
- [#35184](https://github.com/NousResearch/hermes-agent/issues/35184) `_find_skill` 用 `rglob` 不跟随符号链接，软链技能不可见
- [#122349](https://github.com/NousResearch/hermes-agent/issues/122349) 插件目录无限重建循环

**今日已修复/关闭的相关 Bug（正向信号）**：
- [#156777](https://github.com/NousResearch/hermes-agent/issues/156777)（已关闭）Windows ACP `session/new` / `session/load` 永久挂起
- [#157671](https://github.com/NousResearch/hermes-agent/issues/157671)（已关闭）Windows GNU `whoami.exe` 遮蔽导致桌面启动失败
- [#46771](https://github.com/NousResearch/hermes-agent/issues/46771)（已关闭）Qwen CLI 现代认证不兼容

---

## 六、功能请求与路线图信号

结合已有关联 PR，判断如下：

| 功能请求 | 状态 | 关联 PR / 信号 | 是否可能进 v0.24.0 |
|---|---|---|---|
| 自托管/反代场景开放 dashboard Host 白名单（[#34390](https://github.com/NousResearch/hermes-agent/issues/34390)） | OPEN，18 评论 | 无 | 可能性中等，需安全评审 |
| `/reload-plugins` 热重载（[#54941](https://github.com/NousResearch/hermes-agent/issues/54941)） | OPEN | 无 | 社区呼声稳定，中短期 |
| 内存压力阈值可配置（[#90713](https://github.com/NousResearch/hermes-agent/issues/90713)） | OPEN | 无 | 需产品决策，中短期 |
| 桌面自定义链接处理器 / 本地文件内联导航（[#117715](https://github.com/NousResearch/hermes-agent/issues/117715)） | OPEN | 无 | 设计提案阶段 |
| **Keycloak OIDC 登录 + 按请求 MCP 凭证路由** | — | **[#161084 OPEN](https://github.com/NousResearch/hermes-agent/pull/161084)** | **强信号**：多用户 RBAC 场景落地在即 |
| **可视化 Workflows 编辑器（Webhook/定时/手动触发图）** | — | **[#161313 OPEN](https://github.com/NousResearch/hermes-agent/pull/161313)** | **强信号**：与 #43989 `/loop` 合并形成"编排层" |
| 签名 Windows 可下载安装包（[#125601](https://github.com/NousResearch/hermes-agent/issues/125601)） | OPEN | 无 | 依赖发布工程，中长期 |
| Vaultwarden 原生密钥加载（[#33126](https://github.com/NousResearch/hermes-agent/issues/33126)） | **CLOSED / not-planned**，10 👍 | — | **明确排除**，社区高赞但官方暂不计划 |

> **路线图信号**：`/loop`（已合）+ Workflows 编辑器（PR #161313）指向**"Agent 编排/自动化"主线**；Keycloak OIDC（PR #161084）指向**"企业多用户/RBAC"主线**。二者若同时落地，v0.24.0 的能力叙事将从"个人 Agent"转向"团队 Agent 平台"。

---

## 七、用户反馈摘要

从 Issues 正文与评论中提炼的真实反馈：

**痛点（不满意处）**
1. **"恢复比损坏更可怕"**：#147938 反映用户对自动恢复机制的不信任——当工具在压力下选择回滚，用户可能一夜之间丢失数月会话。核心诉求是"宁可停在错误状态，也不要做不可逆的误操作"。
2. **"安全加固与自托管体验相撞"**：#34390 显示防 DNS rebinding 的强校验让 Tailscale/反代用户无法正常使用 dashboard，安全保障变成了部署门槛。
3. **"长会话是二等公民"**：#145215、#144334、#161060 三条不同层次的反馈共同指向长上下文/长会话场景下的可靠性、可观测性与检索质量不足。
4. **"自进化会退化"**：#136931 用户明确肯定"自主改进技能"是最好特性之一，但对"学到坏规则"的担忧正在侵蚀信任。
5. **"Windows 是二等平台"**：#161023、#138974、#157671、#125601 在键盘交互、ACL、启动链路、签名分发四层反复暴露 Windows 适配欠账。

**满意/正向处**
- 关闭高优问题（#156777、#157671、#46771）获得快速响应，说明 Windows/平台问题并非无人处理。
- `/loop`、`/yalla`、Signal 群上下文等新能力获合并，说明维护团队对"长任务、群聊协作、多平台接入"的社区方向判断与用户需求一致。

**典型使用场景**（从 Issue 描述归纳）
- 多 profile 团队部署 + 反代/Tailscale 远程访问（#34390、#155595、#131751）
- 单机共享 `state.db` 的高负载多 worker 运行（#139959）
- 桌面 + 后端分离（Desktop-SSH `serve --isolated`）双后端架构（#145215）
- 企业 SSO 接入与按用户凭证访问 MCP 工具（PR #161084）

---

## 八、待处理积压

长期未关闭且影响面较大的条目，建议维护者关注：

| 类型 | 条目 | 创建时间 | 评论 | 风险点 |
|---|---|---|---|---|
| Issue | [#34390](https://github.com/NousResearch/hermes-agent/issues/34390) dashboard `--allowed-hosts` | 2026-05-29（≈6 个月） | 18 | 自托管可用性长期阻塞，社区热度最高之一 |
| Issue | [#35184](https://github.com/NousResearch/hermes-agent/issues/35184) `_find_skill` 不跟随软链 | 2026-05-30（≈6 个月） | 7（2 👍） | 软链技能工作流持续失效，修复面小但搁置久 |
| Issue | [#90713](https://github.com/NousResearch/hermes-agent/issues/90713) 内存压力阈值可配置 | 2026-08-20 | 9（2 👍） | ZFS/大内存机器误报，配置缺失 |
| Issue | [#122349](https://github.com/NousResearch/hermes-agent/issues/122349) 插件无限重建循环 | 2026-09-25 | 13 | 插件生态地基问题，影响面广 |
| Issue | [#125601](https://github.com/NousResearch/hermes-agent/issues/125601) 签名 Windows 包 | 2026-09-27 | 7 | Windows 分发与 SAC 兼容长期未决 |
| Issue | [#136931](https://github.com/NousResearch/hermes-agent/issues/136931) 技能自进化质量 | 2026-10-12 | 11 | 涉及核心特性信任度，需设计决策 |
| Issue | [#147938](https://github.com/NousResearch/hermes-agent/issues/147938) **P0** state.db 误恢复 | 2026-11-02 | 14 | **最高优先**，已近一个月无 fix PR |
| PR | [#155526](https://github.com/NousResearch/hermes-agent/pull/155526) 附件首轮标题预览 | 2026-11-14 | — | 与外部仓库联动，依赖双方合入 |
| PR | [#156238](https://github.com/NousResearch/hermes-agent/pull/156238) 缓存解析后的 skin | 2026-11-15 | — | 性能优化，待评审 |
| PR | [#161084](https://github.com/NousResearch/hermes-agent/pull/161084) Keycloak OIDC + MCP 凭证路由 | 2026-11-28 | — | 企业级特性，评审成本高 |

**维护者建议**
1. 优先处理 [#147938](https://github.com/NousResearch/hermes-agent/issues/147938)（P0）与 [#145215](https://github.com/NousResearch/hermes-agent/issues/145215)、[#142743](https://github.com/NousResearch/hermes-agent/issues/142743)、[#142670](https://github.com/NousResearch/hermes-agent/issues/142670)、[#145469](https://github.com/NousResearch/hermes-agent/issues/145469) 四条 P1，形成"恢复安全 + 通道可用 + 升级链路"的稳定性三支柱。
2. 将 [#34390](https://github.com/NousResearch/hermes-agent/issues/34390) 等 6 个月以上高评论 Issue 纳入 v0.24.0 明确决策（接受/拒绝/排期），避免社区热情冷却。
3. 对 Windows 平台问题做一次横向复盘（键盘、ACL、whoami、签名分发），减少"点对点修"带来的重复回归。
4. 关注 163 个待合并 PR 的评审瓶颈，尤其是 #161084、#161313 这类高复杂度特性，建议提前指定 reviewer 与拆分策略。

---

*报告生成时间：2026-11-29 | 数据口径：过去 24 小时 GitHub 事件 | 如需逐条追溯，请访问各条目所附链接。*

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报｜2026-11-29

> 数据口径：过去24小时 GitHub 公开数据；PR 评论数字段部分为 `undefined`，社区热点以 Issue 评论/点赞及 PR 影响面综合判断。

## 1. 今日速览

- 过去24小时 Issues 更新 **19 条**（新开/活跃 9，关闭 10），PR 更新 **41 条**（待合并 27，已合并/关闭 14），**无新版本发布**。
- 项目活跃度评估为 **高**：Issue 关闭率约 52.6%，PR 关闭/合并 14 条；新报 Bug 中已有多条同日配套 fix PR，维护响应较快。
- 工程治理信号明显：Python 3.12 启动门槛、CI 测试优化、MCP 配置体验、文档入口调整等 PR 进入 CLOSED 状态。
- 稳定性议题集中在运行时退出、Docker 优雅停止、流式回复重试、Gemini 客户端资源回收和 Provider 兼容性。
- 健康度判断：**中高活跃、修复推进积极，但待合并 PR 仍有 27 条（约占当日 PR 更新 65.9%），审查吞吐与长期积压需持续关注**。

## 2. 版本发布

过去24小时 **无新版本发布**（0 个），无破坏性变更或迁移注意事项。

## 3. 项目进展

今日状态为 CLOSED 的 PR 中，以下推进较关键（数据未区分“合并”与“关闭”，以下按 CLOSED 口径分析）：

| 方向 | PR | 进展与影响 |
|---|---|---|
| Python 版本基线 | [#11469](https://github.com/AstrBotDevs/AstrBot/pull/11469) CLOSED；关联 [#10192](https://github.com/AstrBotDevs/AstrBot/pull/10192) CLOSED | 修复 #9945：在导入应用依赖前强制执行 Python 3.12 最低版本，避免旧 Python 绕过 `pyproject.toml` 约束后在运行时崩溃。工程基线更明确。 |
| CI 与测试效率 | [#11465](https://github.com/AstrBotDevs/AstrBot/pull/11465) CLOSED；[#11467](https://github.com/AstrBotDevs/AstrBot/pull/11467) CLOSED；[#11468](https://github.com/AstrBotDevs/AstrBot/pull/11468) OPEN | 引入 PR 并发取消、路径过滤、独立脚本测试去重，以及基于 AST 反向导入图的选择性测试。与 #11446 测试优化 RFC 形成呼应，CI 提速方向明确。 |
| MCP 配置体验 | [#11408](https://github.com/AstrBotDevs/AstrBot/pull/11408) CLOSED | 为 MCP Server 增加共享创建/编辑表单，支持 stdio、HTTP/SSE、Bearer Token，并对不同 MCP Server 的工具做命名空间隔离，降低配置门槛和工具名冲突。 |
| 文档入口 | [#11464](https://github.com/AstrBotDevs/AstrBot/pull/11464) CLOSED | 删除中英文首页，将 `/` 301 重定向到 `/what-is-astrbot`，统一文档入口，减少首页维护成本。 |
| Gemini 资源修复 | [#11474](https://github.com/AstrBotDevs/AstrBot/pull/11474) CLOSED；[#11475](https://github.com/AstrBotDevs/AstrBot/pull/11475) OPEN | 针对 #11466 的 Gemini 客户端资源与流并发修复仍在迭代：尝试 PR 已关闭，跟进 PR #11475 仍开放，暂不宜视为完全闭环。 |

**整体推进幅度**：今日进展偏“工程治理 + 稳定性修复”，包括 Python 基线、CI 效率、MCP 可用性和文档结构。大功能推进有限，但项目基础设施健康度有所改善。

## 4. 社区热点

> PR 评论数缺失，以下以 Issue 评论/点赞和影响面为主。

- **部署依赖风险成为最高讨论热点**：[#11394](https://github.com/AstrBotDevs/AstrBot/issues/11394)（4 评论，CLOSED）。文档推荐部署方法几乎依赖 NapCat，而 NapCat“坠机”引发用户对部署方案单一性的担忧。背后诉求是提供非 NapCat 或多适配器部署路径。
- **Agent 工具调用状态一致性**：[#11244](https://github.com/AstrBotDevs/AstrBot/issues/11244)（3 评论，CLOSED）。本地工具 list 参数消费后丢失订单动作记录和下一轮顺序引用，真实业务场景是 CSV 订单保存。用户关注工具结果、对话上下文和后续轮次引用的一致性。
- **国际化与中文提示回归**：[#11434](https://github.com/AstrBotDevs/AstrBot/issues/11434)（2 评论，👍1）。用户反馈 `reset`、`help` 等指令回复全英文，希望按地区/语言提供 Bot 提示翻译。反映本地化配置仍是体验缺口。
- **个人微信适配器群聊能力**：[#11457](https://github.com/AstrBotDevs/AstrBot/issues/11457)（2 评论，CLOSED）。私聊可正常收发，但微信群聊无响应，用户希望对齐 QQ 机器人群聊能力。平台适配器能力是社区关注重点。
- **插件生态与插件管理体验**：插件提交 [#11462](https://github.com/AstrBotDevs/AstrBot/issues/11462) 天气插件、[#11461](https://github.com/AstrBotDevs/AstrBot/issues/11461) 成本统计插件（各 2 评论）显示生态持续扩展；插件更新日志 [#11444](https://github.com/AstrBotDevs/AstrBot/issues/11444) 与待更新插件置顶 [#11437](https://github.com/AstrBotDevs/AstrBot/issues/11437)（👍1）反映用户对更新透明度和管理效率的诉求。
- **PR 侧值得关注**：工具审批与权限模式 [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283)、Dashboard 编辑器重构 [#11352](https://github.com/AstrBotDevs/AstrBot/pull/11352)、CI 优化 [#11468](https://github.com/AstrBotDevs/AstrBot/pull/11468)。其中 #11283 涉及 Agent 工具执行安全，影响面较大。

## 5. Bug 与稳定性

按严重程度排列今日更新/关闭的稳定性问题：

| 严重度 | 问题 | 状态与 fix PR |
|---|---|---|
| 高 | [#11470](https://github.com/AstrBotDevs/AstrBot/issues/11470) 运行时任务抛异常时跳过 shutdown，可能导致 Core/WebUI 兄弟任务未关闭、数据库释放回退未执行。 | OPEN；已有 fix PR [#11471](https://github.com/AstrBotDevs/AstrBot/pull/11471) OPEN。 |
| 高 | [#11287](https://github.com/AstrBotDevs/AstrBot/issues/11287) Docker `stop`/`compose down` 无法优雅退出，退出码 137，易出现 `data_v4.db-wal`/`shm`，需 `SIGINT` 才完整停止。 | CLOSED；影响部署数据一致性，建议确认修复进入版本。 |
| 高 | [#11447](https://github.com/AstrBotDevs/AstrBot/issues/11447) 流式回复已输出部分内容后发生错误仍触发重试，可能产生重复或半截回复。 | OPEN；已有 fix PR [#11448](https://github.com/AstrBotDevs/AstrBot/pull/11448) OPEN。 |
| 中高 | [#11466](https://github.com/AstrBotDevs/AstrBot/issues/11466) Gemini Provider 切换 API Key 时覆盖 `_stale_http_clients`，更早客户端无法在 `terminate()` 中关闭，存在资源泄漏。 | OPEN；已有 fix PR [#11475](https://github.com/AstrBotDevs/AstrBot/pull/11475) OPEN，相关 [#11474](https://github.com/AstrBotDevs/AstrBot/pull/11474) 已 CLOSED。 |
| 中 | [#11458](https://github.com/AstrBotDevs/AstrBot/issues/11458) System One 决策适配层要求 probabilities 之和精确等于 1.0（`rel_tol 1e-9`），真实服务商返回 0.9x 的合法 choice 被拒。 | OPEN；暂未见 fix PR，属 Provider 兼容性问题。 |
| 中 | [#11244](https://github.com/AstrBotDevs/AstrBot/issues/11244) 本地工具 list 参数消费导致动作记录和下一轮顺序引用丢失。 | CLOSED；已关闭，建议关注回归覆盖。 |
| 中 | [#9945](https://github.com/AstrBotDevs/AstrBot/issues/9945) `pyproject.toml` 约束 Python 3.12，但旧版本 Python 仍可启动。 | CLOSED；由 [#11469](https://github.com/AstrBotDevs/AstrBot/pull/11469)、[#10192](https://github.com/AstrBotDevs/AstrBot/pull/10192) 推进修复。 |
| 低/已关闭 | [#9595](https://github.com/AstrBotDevs/AstrBot/issues/9595) 无法读取文档但能调用工具；[#10405](https://github.com/AstrBotDevs/AstrBot/issues/10405) 设置页系统配置分组显示异常。 | 均 CLOSED；#9595 评论 0、跨度较长，建议复盘长期问题闭环效率。 |

## 6. 功能请求与路线图信号

| 需求 | Issue/PR | 纳入下一版本可能性判断 |
|---|---|---|
| 插件更新前查看 changelog、待更新插件置顶 | [#11444](https://github.com/AstrBotDevs/AstrBot/issues/11444)、[#11437](https://github.com/AstrBotDevs/AstrBot/issues/11437)（👍1） | **较高**。需求集中、实现成本相对低，直接改善插件管理体验，适合作为下一版本 UI/插件管理增强。 |
| ChatUI 工作区二层折叠/树型归档 | [#11456](https://github.com/AstrBotDevs/AstrBot/issues/11456) | **中等**。与近期 ChatUI 交互 PR [#11453](https://github.com/AstrBotDevs/AstrBot/pull/11453)、[#11454](https://github.com/AstrBotDevs/AstrBot/pull/11454) 方向一致，但树型归档涉及数据组织，可能排期靠后。 |
| 个人微信适配器支持微信群聊 | [#11457](https://github.com/AstrBotDevs/AstrBot/issues/11457) | **中等偏低**。依赖适配器和平台接口能力，短期不一定进入主版本，但属于重要平台能力缺口。 |
| Bot 指令回复国际化/本地化 | [#11434](https://github.com/AstrBotDevs/AstrBot/issues/11434) | **中等**。涉及 i18n 体系和指令层，用户有明确感知，但改动面较大。 |
| 测试精简与 CI 优化 | [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) RFC；[#11465](https://github.com/AstrBotDevs/AstrBot/pull/11465)、[#11467](https://github.com/AstrBotDevs/AstrBot/pull/11467)、[#11468](https://github.com/AstrBotDevs/AstrBot/pull/11468) | **较高**。已有连续 PR 推进，属于当前工程治理主线。 |
| 工具执行前审批与会话级权限模式 | [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) | **中等偏高**。若设计审查通过，可能成为 Agent 安全能力的重要版本特性。 |
| 人格选择与全局设置按来源作用域 | [#11460](https://github.com/AstrBotDevs/AstrBot/pull/11460) | **中等**。PR 已开放，涉及配置模型演进，可能随下一版本配置体系迭代进入。 |

## 7. 用户反馈摘要

- **部署依赖痛点**：用户对文档推荐方案高度依赖 NapCat 不满，NapCat 故障会直接阻断部署。场景为新手/生产部署，情绪偏焦虑。链接：[#11394](https://github.com/AstrBotDevs/AstrBot/issues/11394)。
- **Agent 业务可靠性**：保存 12 箱纸订单到 CSV 后，助手丢失订单引用，说明工具调用成功不等于对话状态一致。场景为真实业务数据录入，用户期待可追溯、可引用。链接：[#11244](https://github.com/AstrBotDevs/AstrBot/issues/11244)。
- **环境兼容不满**：旧 Python 能启动但运行时崩溃，用户希望启动阶段即阻断不满足要求的版本。链接：[#9945](https://github.com/AstrBotDevs/AstrBot/issues/9945)。
- **平台能力缺口**：个人微信私聊已可用，但群聊消息无响应；用户明确希望对齐 QQ 机器人群聊体验。链接：[#11457](https://github.com/AstrBotDevs/AstrBot/issues/11457)。
- **本地化体验回归**：`reset`/`help` 等回复全英文，用户怀念中文提示，希望按地区/语言配置 Bot 回复。链接：[#11434](https://github.com/AstrBotDevs/AstrBot/issues/11434)。
- **插件管理透明度不足**：更新前看不到 changelog，担心破坏性更新；待更新插件不够显眼。用户希望类似 dshmarket 的更新日志展示。链接：[#11444](https://github.com/AstrBotDevs/AstrBot/issues/11444)、[#11437](https://github.com/AstrBotDevs/AstrBot/issues/11437)。
- **Docker 数据安全焦虑**：`stop`/`down` 后退出码 137，出现 WAL/SHM 文件，用户需手动清理才能恢复。链接：[#11287](https://github.com/AstrBotDevs/AstrBot/issues/11287)。
- **流式回复体验**：部分输出后重试可能造成重复/半截回复，影响对话可信度。链接：[#11447](https://github.com/AstrBotDevs/AstrBot/issues/11447)。
- **正向反馈信号**：维护者对新 Bug 同日提交 fix PR（如 #11470→#11471、#11447→#11448），说明响应链路较顺畅；MCP 配置表单和 CI 优化也回应了配置门槛与等待时长痛点。

## 8. 待处理积压

- [#10826](https://github.com/AstrBotDevs/AstrBot/pull/10826) OPEN（创建 2026-10-27，更新 2026-11-29）：Gemini thinking tokens 未计入 output tokens，影响计费和成本统计准确性。待合并已超一个月，建议优先审查。
- [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) OPEN（创建 2026-11-20）：工具执行前审批 + ChatUI 会话级权限模式，涉及 Agent 安全与权限模型，影响面大，需设计审查。
- [#11352](https://github.com/AstrBotDevs/AstrBot/pull/11352) OPEN（创建 2026-11-24）：Dashboard 用 stream-diffs 替换 Monaco editor，标记 ready for review，属前端重构，建议安排前端 reviewer。
- [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) OPEN（创建 2026-11-28）：测试精简/调整/优化 RFC，标记 `open-for-contribution`，需要维护者定调和拆分任务。
- 历史闭环复盘： [#9595](https://github.com/AstrBotDevs/AstrBot/issues/9595) 从 2026-08-08 拖至 2026-11-29 才关闭且评论 0；[#10192](https://github.com/AstrBotDevs/AstrBot/pull/10192) 从 9 月拖至 11 月关闭；[#10405](https://github.com/AstrBotDevs/AstrBot/issues/10405) 从 10 月拖至 11 月关闭。建议维护者复盘长周期 Issue/PR 的响应与分诊机制。
- 当日待合并 PR 27 条，占 PR 更新量约 65.9%。在保持修复响应速度的同时，审查吞吐是当前项目健康度的关键瓶颈。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报
**日期：2026-11-29** ｜ 仓库：github.com/deepseek-ai/deepseek-harness

---

## 1. 今日速览

- **活跃度处于高位**：过去 24 小时 Discussions 更新 **109 条**，15 条高热讨论中多条在今日仍有新评论，社区讨论密度显著高于日常维护型仓库。
- **发布节奏稳定**：发布 **dsh-v0.2.3-alpha.3**，单版合并 **24 项变更**（5 项新功能 / 13 项体验优化 / 6 项问题修复），并首次将语音输入输出、Office 预览、IM 插件、连接器（MCP）管理纳入主线，产品定位继续从「编码智能体」向「通用桌面 AI 助手」扩张。
- **主要风险集中在长会话内存**：今日热榜中出现 **3 条相互独立的长会话 OOM/崩溃报告**（#12708、#14512、#14320），其中 #14512 为今日新增，均未在本版修复，是本周期最需要关注的问题。
- **分发包滞后引发集中质疑**：仓库已到 0.2.3-alpha.3，桌面端仍停留在 0.2.2-rc.5（#14497），Intel macOS 构建更停更 14 天以上（#12808），版本可见性与信任度受影响。
- **健康度评价**：功能推进与修复节奏健康，社区生态（插件/MCP）活跃；但**稳定性债务（长会话内存）与分发一致性**是两项明确扣分项。

> 说明：该仓库**未启用 GitHub Issues / Pull Requests**，代码合并全部经 Releases 落地，因此下文「项目进展」以 changelog 作为合并摘要，不以 PR 数为 0 判定为无进展。

---

## 2. 版本发布：dsh-v0.2.3-alpha.3

🔗 https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3

### 2.1 新增功能（5 项）

| 功能 | 说明 | 贡献者 |
|---|---|---|
| 语音输入（云端识别） | 接入 DeepSeek 云端语音识别，补齐语音输入入口 | @LegGasai |
| 语音朗读插件（实验性） | 用 DeepSeek 语音合成朗读已完成的助手回复 | @LegGasai |
| Office 桌面原生预览（实验性） | 侧栏/浮窗预览文档，支持缩放、内容选取、全屏放映幻灯片 | @yudshj |
| IM 即时通讯插件（实验性） | 在群聊/私聊中向智能体下发任务并接收回复 | @shigma, @std-microblock |
| 插件管理「连接器」标签 | 管理官方连接器、添加并测试自定义 MCP 服务器；官方连接器可从推荐卡片安装 | @grllll, @ZiyaZhang |

**判读**：5 项中有 3 项明确标注「实验性」，说明团队在快速铺开形态的同时对成熟度做了显式标注。其中「连接器」标签是**生态基础设施**层面的变更，直接对应自定义 MCP 服务器，是本次发布中影响半径最大的一项。

### 2.2 体验优化（13 项，摘要）

- **可观测性/可审计**：对话与轨迹按来源显示系统指令更新，轨迹可回看当时生效的提示词与工具增删（@Tuyixiang）；统一交付、模型重试与工具行的显示入口，可从重试记录直达对应请求轨迹（@turtle2099, @Yifffan, @imccyu, @std4453）。
- **子智能体**：支持切换模型、选择图片附件，发送/停止入口与主会话一致（@Dudu-0223, @turtle2099, @Yifffan）。
- **工作区与 Git**：文件树可展开并浏览指向工作区外的目录链接（写权限不变）；启用工作树后，以链接 Git 工作树为根目录的会话可在写模式下暂存并提交（@LegGasai）；集中审阅 GitHub PR 与 GitLab MR，支持暂存、还原本地文件、查看其他工作树改动（@LegGasai, @shigma）。
- **插件生态**：对话中可用 `@` 引用已安装插件，使智能体获知版本、安装位置与启用状态；手动刷新时显示「已检查/总数」（@turtle2099）。
- **提醒与设置**：待办提醒（默认关闭，清单长期未更新时提醒智能体核对进度，@kermanx）；通用设置按用途分组，模型设置支持拖动排序、直接更换/清除 API 密钥（@Yifffan, @LegGasai）。
- **桌面端细节**：macOS 全屏时侧栏改为不透明背景，窗口模式保留毛玻璃（@turtle2099, @Yifffan, @std4453）；会话标题「更多」菜单可直接复制会话 ID（@turtle2099, @CreatixChu, @mektpoy, @tianyicui）。

### 2.3 问题修复（6 项）

1. 步骤开始前非预期异常可能导致**待处理消息丢失**（@liukx0205）——数据安全问题，优先级实际最高。
2. 智能体思考下一步时，工作步骤未显示已完成操作（@turtle2099, @imccyu）。
3. 正常等待子智能体/后台任务/用户回答时误触发**重复工具调用提醒**（@turtle2099, @Magolor, @koalazf99）。
4. 工具请求低于当前沙箱权限时被拒绝；现改为沿用当前权限，请求更高权限仍需审批（@turtle2099）——**权限模型语义修正**，影响插件与工具链行为。
5. 会话持续输出时，统计与上下文用量面板偏离（@shigma）。
6. 查看子智能体会话时侧栏丢失选中状态（@turtle）。

### 2.4 破坏性变更与迁移注意

- **未声明破坏性变更**：全部条目为增量功能与行为修正，alpha 通道内演进。
- **需注意的行为变化**：第 4 项修复改变了沙箱权限判定语义（低权限请求不再被拒），依赖「被拒绝」这一旧行为做分支判断的插件/脚本应复核。
- **分发滞后风险**：桌面端仍未跟进（见 #14497、#12808），**alpha.3 的新能力目前主要对 CLI/内核用户可见**，桌面端用户无法获得语音、Office 预览、IM、连接器等更新。迁移建议：需要尝鲜上述能力的桌面用户暂需等待桌面版跟进，不建议混装不同通道。
- **勘误提示**：changelog 中「`@` 引用插件」条目署名为 `@turtle1999`，与本版其他条目 `@turtle2099` 疑为同一人笔误，建议发布说明校对。

---

## 3. 项目进展

本次发版经 Releases 合并上线，共 **24 项变更**，可归纳为三条主线：

**（1）交互形态扩展 —— 从「写代码」走向「日常助手」**
语音输入/朗读 + Office 原生预览 + IM 插件，三项组合使 DSH 具备「听、说、看文档、在聊天软件里被调用」的完整入口。这是产品定位层面的一次实质性外扩，而非局部打磨。

**（2）生态基础设施 —— 插件与 MCP 从「能用」到「可管理」**
「连接器」标签（官方连接器 + 自定义 MCP 服务器 + 测试）、`@` 引用插件（暴露版本/位置/状态）、刷新时显示检查数量，三者共同把插件从「装完就忘」推进到**可发现、可诊断、可引用**。这一组变更与社区侧插件目录类讨论（#1024、#2453）形成正向呼应。

**（3）协作与可审计 —— 面向真实工程流**
GitHub PR / GitLab MR 集中审阅、Git 工作树会话可提交、外部目录链接可浏览（只读边界不变）、轨迹可回看当时生效的提示词与工具集。这一组直接提升「多工作树 + 多来源评审」场景的可用性。

**修复侧**：6 项修复中，「待处理消息丢失」属数据安全级缺陷，「沙箱权限误拒」属权限语义级缺陷，两项的修复价值高于其余 UI 类修复。

**整体推进幅度评估**：本版是一次**功能面显著扩张 + 关键缺陷收敛**的版本，主线推进幅度大；但修复项均为「中短尾」问题，**未触及长会话内存这一类结构性风险**（详见第 5 节）。

---

## 4. 社区热点

今日高热讨论（按评论数排序，均为 OPEN）：

| # | 标题 | 评论 | 创建 | 最后更新 | 链接 |
|---|---|---|---|---|---|
| 1886 | `tokenUsage` projection 未折叠 `compaction/summary.usage`，重试步骤为替换而非累加 | 31 | 08-15 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/1886) |
| 12708 | 超大会话导致整体崩溃（解压后约 1GB，host OOM，崩溃后自动恢复形成死循环） | 9 | 11-09 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) |
| 13724 | DSH for Android and iOS | 8 | 11-18 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/13724) |
| 14497 | 桌面端怎么不更新了（仓库 0.2.3-alpha3，桌面端仍 0.2.2-rc5） | 5 | 11-28 | **11-29** | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14497) |
| 6441 | [WSL2] `dsh web` 启动数秒后冻结（flock libc probe 同步反向 DNS，缺 excludeNetwork） | 5 | 09-12 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/6441) |
| 11893 | `LocalSubprocessRuntime.spawn()` 漏传 `internals`，WindowsJob/LinuxScope 注入点全失效 | 5 | 11-02 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/11893) |
| 14320 | 会话日志持久化每次访问都重读重解码整个 zstd 日志 → 长会话堆 OOM | 4 | 11-25 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14320) |
| 1024 | DSH Meme Hub：社区整活/趣味插件精选导航（收录 28 个项目） | 4 | 08-14 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/1024) |
| 12808 | Intel macOS (x64) 桌面包停在 0.2.1-rc.4，arm64/Windows 已到 0.2.2-rc.1 | 4 | 11-10 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/12808) |
| 14220 | 助手回复把下一轮用户消息与运行时上下文续写进正文 | 4 | 11-24 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14220) |
| 2453 | `dsh-web-search-ollama`：不依赖 DEEPSEEK_API_KEY 的 web_search | 4 | 08-16 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/2453) |
| 14343 | Web UI 打开长历史会话时完全冻结（渲染进程 100% CPU，自评 P1） | 4 | 11-26 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14343) |
| 12532 | `LocalSubprocessRuntime.spawn()` 未透传 Internals，runner 启动 seam 生产路径不可达 | 4 | 11-07 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/12532) |
| 14512 | 长会话把 host 顶到 V8 堆上限后 SIGABRT（exit 134） | 3 | 11-28 | **11-29** | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) |
| 14381 | 复用空白 Session 时保留旧 preset 定义，新会话跑旧工具面 | 3 | 11-26 | 11-28 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14381) |

**诉求分析：**

- **#1886（31 评论，跨 3 个半月）是社区最"较真"的一条**：报告者自行把问题拆成 D-3 单项，并逐项跟踪修复状态（重试替换问题已于 `b565df34` 修复、随 dsh-v0.1.2-alpha.1 发布）。这说明社区中存在**高质量、可持续跟踪的深度技术用户**，其产出对维护者价值很高，但目前缺少正式 issue 追踪器，讨论区承担了缺陷跟踪的职责。
- **崩溃与卡顿类讨论占据 4 席**（#12708、#14320、#14343、#14512），且均指向**长会话/大历史**这一共同场景，构成今日最强的社区情绪来源。
- **分发渠道一致性**在今日被顶起（#14497 今日仍有更新），叠加 #12808 的 Intel mac 停更，已经形成「版本发布了但用户拿不到」的观感落差。
- **平台扩展诉求稳定存在**（#13724，8 评论），用户明确表达「离开笔电时也想用智能体」，且希望不依赖云端环境。
- **插件生态自组织**：#1024（28 个社区项目导航）、#2453（用 Ollama 替代内置 web_search）显示插件层已形成**自发目录与替代实现**，社区在替官方补「发现」和「可替换性」。

---

## 5. Bug 与稳定性

按严重程度排列。**本版（0.2.3-alpha.3）6 项修复均不覆盖以下条目**，即下列问题在其报告版本上仍应视为未解决。

### P0 —— 会话崩溃 / 数据不可用

| 问题 | 关键事实 | 状态 |
|---|---|---|
| **#12708 超大会话整体崩溃**（9 评论） | 约 3 个月会话，解压后 ~1GB（已解码 308MB/8.3 万行，assistant 消息占 176MB）；DSH 桌面版启动自动恢复该会话，输入即 OOM（host 堆上限约 4GB）；**崩溃后恢复助手又自动重开同一会话，形成死循环** | 无 fix；报告者明确指出「会话装载无体积保护」+「崩溃把会话顶到最近使用」两个成因 |
| **#14512 长会话 host SIGABRT（exit 134）**（今日新增） | DSH 0.2.2-rc.5 / Electron 44.7.0 / Node 24.21.0 / win32 x64；物理内存 47.6GB，崩溃时 free 17.7GB，**非系统内存不足**；连续使用约 2 小时后 `MarkCompactCollector: young object promotion failed` | 今日新报，尚无 fix |
| **#14320 会话日志持久化重复解码** | `@deepseek-ai/dsh-session-persistence-jsonl` 0.2.2-rc.1，每次访问重读并重解码整个 zstd 日志 → 堆 OOM；报告者自评 critical，并因 Issues 关闭而主动说明"愿移到任意渠道" | 无 fix；**根因最清晰，修复路径最短** |

> 三条问题指向同一族：**会话体积无上限 + 持久化层全量解码 + 崩溃后自动重开**。其中 #14320 给出了组件级定位，建议作为切入点优先处理；#12708 的"死循环恢复"是可用性放大器，应单独加保护（装载体积上限、崩溃后不自动恢复同一会话）。

### P1 —— 核心功能不可用

| 问题 | 关键事实 | 状态 |
|---|---|---|
| **#14343 Web UI 打开长历史会话冻结**（4 评论） | 0.2.2-rc.1，Windows 11 / Edge 158、Chrome 157 均可复现；渲染进程 100% CPU，自评 P1，**产品内无恢复手段** | 无 fix |
| **#6441 WSL2 `dsh web` 冻结**（5 评论，已悬置 78 天） | 端口保持 LISTENING 但所有 HTTP 请求超时，CPU 近 0%，永不恢复；根因已用 gdb 确认为首次会话写租约获取时懒加载触发的**同步反向 DNS**（flock libc probe 缺 `excludeNetwork`） | 无 fix；**根因已确诊，属"低工作量高收益"修复** |

### P2 —— 行为正确性

| 问题 | 关键事实 | 状态 |
|---|---|---|
| **#14220 回复续写下一轮用户消息** | 助手正文末尾接上带 `user` 前缀的下一轮消息与运行时上下文；严重时「下一轮问题 + 本该下一轮才给的回答」同时出现，观感为"有人顶替用户发言" | 无 fix |
| **#14381 复用空白 Session 保留旧 preset** | `reuseLive()` 只比对预设 id 字符串，不比对定义版本；`cordis.patch.yml` 同名 preset 工具行增删后，复用的空白会话仍跑旧 generation，首轮工具面与系统提示词均为上一版 | 无 fix |
| **#11893 / #12532 子进程 `internals` 未透传** | `spawn()` 调用 `launchWindowsJob()/launchLinuxScope()` 时漏传第三参，导致 `runnerInvocation`/`spawn`/`taskkill`/`platform` 等注入点在生产路径**恒不可达**，仅单测能触达；报告者称外部插件生态无其他接缝可用 | 无 fix；#12532 自述为 #11893 的补充/延续，**建议合并处理** |

### 计量口径（非崩溃，但影响信任）

- **#1886**：`compaction/summary.usage` 未被折叠（D-3 仍未解决）；重试步骤"替换而非累加"已在 `b565df34`（Aug 25）修复并随 dsh-v0.1.2-alpha.1 发布。本版「修复统计与上下文用量面板偏离」属**相邻但不相同**的问题，不应视为 #1886 已闭环。

**稳定性小结**：今日无回归报告新增于本版；缺陷分布高度集中在「长会话」这一单一维度，说明该路径缺少压力测试与资源上限设计，而非零散缺陷。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 信号强度 | 纳入下一版本的可能性 |
|---|---|---|---|
| **移动端（Android / iOS）** | #13724（8 评论） | 中高——诉求明确（脱离笔电远程执行、不想自建云），但工程量大、与 0.2.x 迭代节奏不匹配 | **低（近期）**；更可能先以 IM 插件（本版已上线实验性）作为"移动可达"的过渡方案 |
| **自建模型/搜索的完整可替换性**（Ollama 场景下 `web_search` 仍需 `DEEPSEEK_API_KEY`） | #2453（4 评论） | 中——与「连接器」标签、自定义 MCP 上线方向一致 | **中高**：本版已开放自定义 MCP 与官方连接器管理，第三方搜索实现有可落地路径 |
| **插件发现 / 目录 / 版本可见性** | #1024（28 个项目导航）、#2453 | 高——本版已用 `@` 引用插件（暴露版本/位置/启用状态）+ 刷新计数回应了一半 | **高**：官方插件市场式入口是被社区反复倒逼的方向 |
| **会话体积治理（上限、归档、懒加载）** | #12708、#14320、#14512、#14343 | **很高**——4 条独立讨论指向同一处 | **高**：虽属"缺陷"而非"功能"，但已具备版本级主题的体量 |
| **桌面端与内核版本对齐 / 分平台发布补齐** | #14497、#12808 | 高 | **高**：属发布工程问题，短期可解 |
| **计量与成本可视化准确性** | #1886 | 中 | **中**：本版已修面板偏离，剩余折叠问题待排期 |

**路线图判断**：从 0.2.3-alpha.3 的构成看，团队当前优先级是**形态扩张（语音/文档/IM）+ 生态基础设施（MCP/插件管理）**；社区最强烈的诉求（长会话稳定性）尚未进入版本主题，二者存在明显错位，建议下一版（0.2.3 正式或 0.2.4）将「会话体积与内存治理」列为显式主题。

---

## 7. 用户反馈摘要

**真实痛点：**

1. **"重度用户被自己的会话埋掉"**。#12708 描述的是 3 个月长项目的真实工作流：会话越长越有价值，也越接近崩溃阈值；更糟的是崩溃后自动重开同一会话，用户**无法自救**。这是典型的"成功导致失败"路径。
2. **"版本发布了，但我拿不到"**。#14497 的表述直白（"仓库已经 0.2.3-alpha3 了，桌面端还在 0.2.2-rc5 呢？"），#12808 更指出 Intel mac 已 14 天无新包、`feeds/mac-x64/nightly-mac.yml` 停留在 2026-10-27。**平台间发布不均等正在消耗信任**。
3. **"缺陷无处安放"**。#14320 的报告者主动写明"issues 已关闭，所以发在讨论区，愿意移到任何团队偏好的渠道"——社区在替项目承担缺陷追踪的摩擦成本。
4. **"插件接缝不够用"**。#11893/#12532 指出文档标注为 test hook 的 `internals` 注入点在生产路径不可达，而外部插件生态**没有别的接缝**可用，只能改源码。这是插件生态规模化的硬约束。

**使用场景画像：**
- 长周期单人开发（数月级单会话）——#12708、#14512；
- 桌面端 + WSL2 混合环境做 Web 端调试——#6441；
- 自建/第三方模型（Ollama、OpenAI 兼容端点）替代官方 API——#2453；
- 多工作树 + 跨平台评审（GitHub PR / GitLab MR）——本版对应功能已上线；
- 移动/离线场景远程驱动智能体——#13724。

**满意侧（可从讨论行为推断）：**
- 插件生态活跃度是明确的正向指标：社区自发整理 28 个项目的导航（#1024），并出现"整活"类插件（侧栏页游广告、QQ2006 皮肤、等投喂的鲸鱼娘），说明扩展点足够自由、上手成本可接受。
- 深度用户愿意花数月跟踪单一计量缺陷（#1886，31 评论），侧面反映**核心能力被认真使用**。

**不满意侧：**
- 内存/崩溃类问题的响应节奏与问题严重度不匹配（P0 级问题跨 3 周未见修复标记）；
- 分发通道不一致、缺少官方缺陷入口；
- 计量口径（token/上下文用量）不准，直接影响成本判断。

---

## 8. 待处理积压（提醒维护者关注）

| 条目 | 类型 | 悬置时长 | 为何值得优先看 |
|---|---|---|---|
| [#6441](https://github.com/deepseek-ai/deepseek-harness/discussions/6441) WSL2 `dsh web` 冻结 | Bug（P1） | **78 天**（09-12 起） | 根因已由报告者用 gdb 定位到「同步反向 DNS + 缺 `excludeNetwork`」，**修复成本极低、影响面明确（WSL2 用户 Web 端完全不可用）**，长期挂起性价比最差 |
| [#1886](https://github.com/deepseek-ai/deepseek-harness/discussions/1886) `tokenUsage` 未折叠 summary.usage | Bug（计量） | **106 天**（08-15 起） | 评论数全站最高（31），报告者已把范围收敛到单项 D-3，**验收标准清晰**，适合作为"社区共建闭环"的示范案例 |
| [#1024](https://github.com/deepseek-ai/deepseek-harness/discussions/1024) 社区插件导航（28 项目） | 生态 | **107 天**（08-14 起） | 社区自建的发现入口，官方若给予一次正式回应/收录，可低成本放大生态效应 |
| [#2453](https://github.com/deepseek-ai/deepseek-harness/discussions/2453) 无 `DEEPSEEK_API_KEY` 的 web_search | 功能/插件 | **105 天**（08-16 起） | 与本版「连接器 / 自定义 MCP」方向完全一致，现已有落地接口，宜明确"官方不做 / 社区做 / 我们支持"的态度 |
| [#12808](https://github.com/deepseek-ai/deepseek-harness/discussions/12808) Intel macOS 包停更 | 分发 | **19 天**（11-10 起） | 涉及一整类平台用户，且数据可核验（yml 最后修改时间），需要一句明确结论（继续支持 / 停止支持） |
| [#11893](https://github.com/deepseek-ai/deepseek-harness/discussions/11893) + [#12532](https://github.com/deepseek-ai/deepseek-harness/discussions/12532) `internals` 未透传 | Bug（插件 API） | 27 / 22 天 | 同一根因的两份报告，**建议合并定性并标注是否按设计如此**；若确认是缺陷，是插件生态的关键解锁项 |
| [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 超大会话崩溃 + 恢复死循环 | Bug（P0） | 20 天（11-09 起） | 与今日新增 #14512、#14320 构成同一问题簇，**建议以"会话体积与内存治理"为名统一收口**，避免逐条零散回应 |

---

## 附录：今日数据一览

| 指标 | 数值 |
|---|---|
| Discussions 24h 更新 | 109 条 |
| 新版本 | 1 个（dsh-v0.2.3-alpha.3） |
| 本版合并变更 | 24 项（新增 5 / 优化 13 / 修复 6） |
| 本版涉及贡献者 | 约 20 人（@LegGasai、@turtle2099、@Yifffan 出现频次最高） |
| Issues / PRs | 未启用（合并经 Releases 落地） |
| 高热讨论（≥3 评论，Top15） | 15 条，其中 2 条今日仍有更新 |
| 稳定性问题集中度 | 长会话/内存类 4 条（占高热榜 27%） |

**结论**：项目处于**功能快速扩张 + 生态初步成型**的良性阶段，发布节奏与社区参与度均健康；主要风险是**长会话内存问题已成簇**且未进入版本主题，以及**桌面端分发滞后**削弱了新版本的可感知度。建议下一版本以稳定性为主题收口。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*