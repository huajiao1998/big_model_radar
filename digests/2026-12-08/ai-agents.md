# OpenClaw 生态日报 2026-12-08

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-08 07:19 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报｜2026-12-08

> 数据口径：过去 24 小时 Issues 更新 500 条、PR 更新 500 条、Release 1 个。整体判断：**项目活跃度高、维护吞吐健康，但稳定性风险仍集中在 SQLite 状态一致性、内存占用、升级/重启恢复与多平台服务管理**。

## 1. 今日速览

1. **活跃度处于高位**：过去 24 小时 Issues 更新 500 条（新开/活跃 290、关闭 210），PR 更新 500 条（待合并 232、已合并/关闭 268），PR 关闭/合并率约 **53.6%**，维护侧吞吐尚可。
2. **发布节奏继续**：发布 `v2026.12.6-beta.2`，核心亮点是“重启后继续聊天”，保留已确认 follow-up 与子智能体结果，并按原始请求者权限恢复工作。
3. **高危问题仍未清零**：开放 P0 包括 SQLite WAL sidecar 被替换导致 B-tree 损坏/SIGKILL、heartbeat 配置升级阻断、macOS 应用启动无界面、Telegram owner 会话被 `providerReview` 卡住等。
4. **社区讨论集中在生产可靠性**：评论最多的问题集中在 ARM64 低内存 OOM、SQLite 数据损坏、基线 RSS 过高、长会话上下文读取慢、子智能体结果丢失。
5. **项目健康度判断**：功能迭代和 UX 修复推进正常，但**数据安全/会话恢复/跨平台升级**是当前最需要优先处理的稳定性主线；建议 beta 版本灰度升级并重点验证重启恢复权限边界。

---

## 2. 版本发布

### `v2026.12.6-beta.2`
链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.2

**更新内容**
- **重启后保持聊天继续**：OpenClaw 会保留已确认的 follow-up 和 child-agent 结果，恢复后的工作仍受原始请求者访问权限约束。
- 相关 PR/Issue：#211352、#212145、#212137，关联 #211337。
- 致谢：@daniel-lxs、@RomneyDa、@joshavant。

**破坏性变更**
- Release notes 未明确标注破坏性变更；但这是 **beta.2**，不建议生产环境无灰度全量升级。

**迁移与验证注意事项**
- 重点验证重启恢复后的 **requester 权限映射**，尤其是共享 Gateway、多用户频道、Telegram/Slack 等场景，确保 follow-up 与子智能体结果不会越权返回。
- 建议升级前备份 `state/openclaw.sqlite` 及相关 WAL 文件；结合今日仍开放的 #207162，SQLite 状态安全仍是高风险区。
- 对依赖 heartbeat、cron、持久会话的部署，建议先验证升级后任务恢复行为。

---

## 3. 项目进展

过去 24 小时 PR 已合并/关闭 268 条，待合并 232 条。今日可见的关闭/合并项主要集中在 UI 性能、可穿戴通知、Codex 计费诊断、NixOS 打包兼容和测试稳定性。

**今日已关闭/合并的重要 PR**
- [#215542](https://github.com/openclaw/openclaw/pull/215542) `improve: speed up switching between open chats`：优化在大量会话侧栏下切换已打开聊天的阻塞问题，涉及 5,056 行侧栏、4,961 个隐藏子智能体场景。
- [#215129](https://github.com/openclaw/openclaw/pull/215129) `fix: open watch reply notifications in their source chat`：修复 WearOS 通知打开后仍停留在旧聊天的问题。
- [#214979](https://github.com/openclaw/openclaw/pull/214979) `fix: stop Codex subscription turns from looking like billed API-key usage`：修复 Codex 订阅流量在 OTel/cost 诊断中被误标为 API-key 计费的问题。
- [#188061](https://github.com/openclaw/openclaw/pull/188061) `fix(ui): keep live context usage working during browser translation`：修复浏览器翻译替换文本节点后上下文 token 计数不更新的问题。
- [#215139](https://github.com/openclaw/openclaw/pull/215139) `fix: show bundled plugin icons when installed files are hard-linked`：修复 NixOS 因硬链接导致插件图标 404 的问题。
- [#215523](https://github.com/openclaw/openclaw/pull/215523)、[#215518](https://github.com/openclaw/openclaw/pull/215518)：测试与 CI 稳定性修复。

**推进中的重点 PR**
- [#215548](https://github.com/openclaw/openclaw/pull/215548)：修复模型选择器在 cloud session 启动、snapshot turnover 期间偶发 `UNAVAILABLE`。
- [#215557](https://github.com/openclaw/openclaw/pull/215557)：修复 PostgreSQL session recall 在消息并发到达时结果不完整。
- [#215151](https://github.com/openclaw/openclaw/pull/215151)：修复 Windows Gateway 卸载失败时误删 Startup 入口。
- [#215549](https://github.com/openclaw/openclaw/pull/215549)：恢复旧安装升级后归档聊天与旧 scheduled job 的兼容。
- [#215550](https://github.com/openclaw/openclaw/pull/215550)：修复 snoozed chat 超出第一页侧栏后不可见。
- [#215497](https://github.com/openclaw/openclaw/pull/215497)：修复 Discord busy 会话新建 thread 时排队回复引用错误。
- [#215545](https://github.com/openclaw/openclaw/pull/215545)：安全修复，限制 automation 在重放/改造后重新获得 Gateway owner 权限。
- [#215547](https://github.com/openclaw/openclaw/pull/215547)：安全修复，对存在歧义的 shell token 分隔符强制审批。
- [#215411](https://github.com/openclaw/openclaw/pull/215411)：支持在连接模型/SMS 时复用 Settings → Secrets 中已保存的凭据，对应 #214065。
- [#215232](https://github.com/openclaw/openclaw/pull/215232)：Knowledge 可从用户要求记住的聊天中回溯细节。
- [#214877](https://github.com/openclaw/openclaw/pull/214877)：Knowledge 支持学习 Notion 页面，规模较大，仍需 proof。

**进展评估**
- 项目在 **UI 性能、跨端通知、打包兼容、计费诊断、CI 稳定性** 上有实质推进。
- 但最高危的 **P0 状态损坏与升级阻断问题** 尚未在可见数据中关闭，稳定性和数据安全仍是当前迭代的主要缺口。
- PR 待合并 232 条，队列压力偏高；建议优先 review 安全类 #215545/#215547、消息丢失类 #215464、以及大功能 #215411/#215232。

---

## 4. 社区热点

> PR 展示数据未提供有效评论数，今日讨论热点主要集中在 Issues。整体看，社区关注点从“功能有没有”明显转向“生产环境是否可靠”。

| 热点 | 评论数 | 核心诉求 |
|---|---:|---|
| [#192547](https://github.com/openclaw/openclaw/issues/192547) Gateway 在受限 ARM64 主机上的启动内存优化 | 32 | 1 GiB cgroup、768 MiB service cgroup 下 Gateway 可 ready，但首个真实模型响应前 OOM。用户需要低内存部署可用。 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL sidecar inode 在运行中被替换，导致 B-tree 损坏与 SIGKILL | 25 | Linux ext4 生产事故，`openclaw.sqlite-wal` 被 unlink/recreate 后数据库损坏，属于数据丢失/崩溃循环级问题。 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) beta 升级拒绝已退役的 `agents.defaults.heartbeat` | 20 | 稳定版显式关闭 heartbeat 后升级 beta 失败；移除配置又会重新启用 heartbeat，升级路径存在行为冲突。 |
| [#181432](https://github.com/openclaw/openclaw/issues/181432) 基线 RSS 约 1.9 GB 与 SQLite 事务超时 | 18 | ARM64 从 2026.9.4 升到 2026.10.5 后内存从约 300 MB 涨到 1.89 GB，Telegram 消息触发内存告警和事务卡顿。 |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) 子智能体完成时最终答案丢失、settle 事件重复、`deliveryStatus` 卡 pending | 17 | 多智能体交付链路可靠性不足，最终回复可能被 retention 截断为 stub。 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) 前台 WebChat 长任务需要可执行 checkpoint 与 bounded yield | 16 | 长前台 agent run 需要运行时强制检查点、状态更新和干净让出，避免工具活动长时间静默。 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取扫描完整 transcript 后再应用上下文限制 | 16 | 231,865 事件会话出现 19–25 秒 context snapshot read，长会话性能问题突出。 |
| [#128140](https://github.com/openclaw/openclaw/issues/128140)（已关闭）`memory_search` 工具 15 秒超时 | 15 | CLI `openclaw memory search` 正常但工具超时；关闭说明相关路径得到清理，但记忆检索稳定性仍需关注。 |
| [#124306](https://github.com/openclaw/openclaw/issues/124306)（已关闭）exec approval 卡片不提示目标是 mount point | 15 | 审批 UI 只提示语法风险，不提示 `rm -rf` 目标是挂载点；安全 UX 诉求明确。 |

**分析**
- 评论热度最高的不是新功能，而是 **内存、SQLite、升级路径、会话交付、长会话性能**。
- 用户对“重启恢复”类能力有强需求，v2026.12.6-beta.2 的 highlight 正好命中该方向；但 #207162 等生产事故说明状态持久化仍需更强保护。
- 安全类讨论集中在审批上下文和权限边界：exec approval 需要展示“真实爆炸半径”，automation 不应因保存的 requester 配置获得 owner 权限。

---

## 5. Bug 与稳定性

> 按严重程度排列。“修复信号”以可见标签/PR 链接为准；未见 fix PR 不代表没有内部修复。

| 严重度 | 问题 | 状态 | 修复信号 |
|---|---|---|---|
| P0 | [#207162](https://github.com/openclaw/openclaw/issues/207162) `state/openclaw.sqlite` WAL sidecar inode 在 live Gateway 下被替换，导致 B-tree 损坏与 SIGKILL | OPEN | 标注 `no-new-fix-pr`、需 maintainer review；未见 fix PR |
| P0 | [#200224](https://github.com/openclaw/openclaw/issues/200224) 2026.11.5 beta 拒绝退役的 `agents.defaults.heartbeat`，移除后稳定版又重启用 heartbeat | OPEN | `no-new-fix-pr`；beta release blocker |
| P0 | [#178441](https://github.com/openclaw/openclaw/issues/178441) Owner Telegram 会话被 `providerReview` 卡住，无 continuation/recovery | OPEN | `no-new-fix-pr`；需 product/security decision |
| P0 | [#214279](https://github.com/openclaw/openclaw/issues/214279) macOS app 启动后无菜单栏图标/窗口，启动被自身 pending Gateway update trial 阻断 | OPEN | `no-new-fix-pr`；需 live repro |
| P0 | [#214065](https://github.com/openclaw/openclaw/issues/214065) Control UI 连接模型/服务时应提供匹配的已保存 secrets | OPEN | 已有开放 PR [#215411](https://github.com/openclaw/openclaw/pull/215411) |
| P0→已关闭 | [#211931](https://github.com/openclaw/openclaw/issues/211931) Control UI 发起更新在 npm 安装上失败 `no-target`，CLI 路径正常 | CLOSED | 已关闭，属于今日重要稳定性收敛 |
| P1 | [#181432](https://github.com/openclaw/openclaw/issues/181432) ARM64 基线 RSS 约 1.9 GB，SQLite 事务 >1.5s，Telegram 消息后崩溃 | OPEN | `no-new-fix-pr`；需 maintainer review |
| P1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话 context read 扫描完整 transcript，19–25 秒延迟 | OPEN | 有 source repro；未见 fix PR |
| P1 | [#206032](https://github.com/openclaw/openclaw/issues/206032) 非法 background result placement marker 阻塞既有会话回复 | OPEN | `no-new-fix-pr`；需 info |
| P1 | [#101793](https://github.com/openclaw/openclaw/issues/101793) Signal 频道同一 turn 中工具调用前的助手文本被静默丢弃 | OPEN | `no-new-fix-pr`；需 product decision |
| P1 | [#196820](https://github.com/openclaw/openclaw/issues/196820) Control UI 在 `Element.getAnimations()` 循环中约 100% CPU 锁死 | OPEN | `no-new-fix-pr`；回归问题 |
| P1 | [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE crypto store 在账号启动中 reload/stop 后进入不安全 final state | OPEN | `no-new-fix-pr`；需 maintainer review |
| P1 | [#200148](https://github.com/openclaw/openclaw/issues/200148) macOS in-process `/restart` 在 gateway close 失败后永久挂起，launchd 不 respawn | OPEN | `no-new-fix-pr`；需 info |
| P1 | [#203979](https://github.com/openclaw/openclaw/issues/203979) Telegram DM lane 被 cancelled pending input 阻塞最多 24h，重投递报 idempotency key 冲突 | OPEN | 需 product decision；未见 fix PR |
| P2 | [#210999](https://github.com/openclaw/openclaw/issues/210999) Telegram progress draft 在最终答案后 delete 失败一次就残留 | OPEN | `clawsweeper:linked-pr-open`，已有 fix PR 信号 |
| P2 | [#212774](https://github.com/openclaw/openclaw/issues/212774) 长生命周期 main session 超过 64 MiB/10,000 events 后 pre-compaction memory flush 永久失败 | OPEN | 标注 `queueable-fix`，但未见 fix PR |
| P2 | [#213148](https://github.com/openclaw/openclaw/issues/213148) 工具表面 pin 在 stale/partial checkpoint 后拒绝可用工具 | OPEN | `no-new-fix-pr`；需 info |

**稳定性结论**
- 今日可见的最高风险仍是 **SQLite WAL/事务与数据持久化**、**低内存 ARM64 OOM**、**升级/重启路径**。
- 多个 P1 问题已具备 source repro，但缺少 fix PR；建议维护者优先把 #207162、#181432、#185111、#200148 纳入热修/里程碑。
- 安全稳定性方面，#215545 与 #215547 两个开放 PR 值得优先 review。

---

## 6. 功能请求与路线图信号

**高概率进入近期迭代**
- **复用已保存 secrets**：[#214065](https://github.com/openclaw/openclaw/issues/214065) 已有开放 PR [#215411](https://github.com/openclaw/openclaw/pull/215411)，覆盖模型连接与 SMS 配置，用户不必重新查找/粘贴受保护 token。若 review 顺利，可能进入后续 beta。
- **Knowledge 从聊天与 Notion 学习**：[#215232](https://github.com/openclaw/openclaw/pull/215232) 支持从被要求记住的聊天中回溯细节；[#214877](https://github.com/openclaw/openclaw/pull/214877) 支持 Notion 页面。两者规模较大，可能先以实验/增量方式推进。
- **首轮 agent turn 的 thinking level 修复**：[#215210](https://github.com/openclaw/openclaw/pull/215210) 修复 `openclaw agent --thinking low` 在 fresh Gateway 首轮被拒的问题，属于行为一致性修复。
- **安装/服务管理健壮性**：[#215475](https://github.com/openclaw/openclaw/pull/215475) 跳过无关 Gateway 服务、[#215151](https://github.com/openclaw/openclaw/pull/215151) 保留 Windows Startup 入口，反映 macOS LaunchAgent、Windows npm-global 等升级痛点正在被系统处理。

**中期路线图信号**
- **运行时 checkpoint / bounded yield**：[#138990](https://github.com/openclaw/openclaw/issues/138990) 要求长前台 WebChat run 在静默时间或工具预算后发布状态并干净让出，涉及 runtime 策略，需产品决策。
- **调用者作用域的同会话调度**：[#187264](https://github.com/openclaw/openclaw/issues/187264) 面向共享 Slack builder 等非 owner 请求者，要求跨重启保留同会话检查点，且权限受限。与 #215545 的 automation 权限修复方向一致。
- **沙箱 agent 可选启用 skill workshop**：[#91676](https://github.com/openclaw/openclaw/issues/91676) 请求 `skills.workshop.allowSandboxedAgents` 配置项，当前被硬禁用；涉及安全审查，短期可能仍停留在设计阶段。
- **Workboard 会话入口恢复**：[#183966](https://github.com/openclaw/openclaw/issues/183966) 希望恢复 “Add to Workboard” 并支持从 session chip 打开关联卡片；已有 Workboard 文档 PR [#215556](https://github.com/openclaw/openclaw/pull/215556)，但功能回归仍待处理。
- **pending input TTL/手动清理**：[#141295](https://github.com/openclaw/openclaw/issues/141295) 中断/取消的 pending inputs 无 TTL、无清理、无上下文排除，会污染模型行为。
- **可选回复 / NO_REPLY 语义**：[#195397](https://github.com/openclaw/openclaw/issues/195397) 希望 Gateway-started run 可声明回复可选，显式 `NO_REPLY` 不被 settled-turn fallback 替换。与 #215395 的 missed reply fallback 相关，需要统一会话交付语义。
- **chat.inject 注释应进入模型上下文**：[#203582](https://github.com/openclaw/openclaw/issues/203582) 当前注释放到聊天里但 agent 看不到，影响自动化开场简报场景。

---

## 7. 用户反馈摘要

**真实痛点**
- **低资源部署不是“能启动”即可**：ARM64/1 GiB cgroup 用户在 Gateway ready 后仍 OOM；另有用户从约 300 MB RSS 涨到 1.89 GB，Telegram 消息触发 SQLite 事务卡顿。链接：[#192547](https://github.com/openclaw/openclaw/issues/192547)、[#181432](https://github.com/openclaw/openclaw/issues/181432)。
- **数据持久化事故最伤信任**：Linux ext4 生产环境中 WAL sidecar inode 被替换后数据库 B-tree 损坏并 SIGKILL，用户需要强一致恢复与防护。链接：[#207162](https://github.com/openclaw/openclaw/issues/207162)。
- **升级路径仍有平台差异坑**：macOS LaunchAgent 更新、Windows Scheduled Task access denied、npm 安装 Control UI 更新失败、heartbeat 配置迁移冲突。链接：[#200224](https://github.com/openclaw/openclaw/issues/200224)、[#207674](https://github.com/openclaw/openclaw/issues/207674)、[#211931](https://github.com/openclaw/openclaw/issues/211931)、[#212026](https://github.com/openclaw/openclaw/issues/212026)。
- **长会话/多智能体交付可靠性不足**：子智能体最终答案丢失、`deliveryStatus` 卡 pending、background marker 阻塞既有会话、Telegram DM lane 被 pending input 卡住 24h。链接：[#155119](https://github.com/openclaw/openclaw/issues/155119)、[#206032](https://github.com/openclaw/openclaw/issues/206032)、[#203979](https://github.com/openclaw/openclaw/issues/203979)。
- **Control UI 性能与可用性问题突出**：100% CPU busy loop、`/chat/main` 对普通用户不可见、浏览器翻译后上下文计数不更新、大量会话切换慢、snoozed chat 超出第一页不显示。链接：[#196820](https://github.com/openclaw/openclaw/issues/196820)、[#157182](https://github.com/openclaw/openclaw/issues/157182)、[#215542](https://github.com/openclaw/openclaw/pull/215542)、[#215550](https://github.com/openclaw/openclaw/pull/215550)。

**满意/正向信号**
- `v2026.12.6-beta.2` 的“重启后继续聊天”直接回应用户对 Gateway 重启丢 follow-up/子智能体结果的长期担忧。
- 今日关闭的 #211931 修复了 Control UI 在 npm 安装上的 P0 更新阻断；#215542、#215129、#215139 等修复改善了大侧栏切换、WearOS 通知和 NixOS 图标体验。
- 社区对可复现问题提供了较完整环境信息（Docker、ARM64、Linux ext4、macOS LaunchAgent、Windows npm-global、NixOS、Telegram topic lane），有利于维护者定位。

**不满意集中点**
- 高优先级事故仍缺 fix PR，用户会感知为“讨论很多但修复慢”。
- 多用户/共享频道权限边界不清：exec approval 不提示 mount point、automation 可能恢复 owner 权限、shared auth-profile 路由错误。
- 降级/回退信息不够：部分错误以笼统 “Something went wrong” 或 fallback 文案出现，掩盖真实 auth/policy/事务原因。

---

## 8. 待处理积压

> 关注长期开放、影响面大、且仍缺明确修复路径的 Issue。PR 侧待合并 232 条，今日展示列表多为 12/7–12/8 新 PR，主要体现为 review 队列压力。

| 积压 Issue | 创建时间 | 状态/风险 | 提醒 |
|---|---:|---|---|
| [#91676](https://github.com/openclaw/openclaw/issues/91676) 沙箱 agent 可选启用 `skill_workshop` | 2026-06-09 | OPEN，P2，security/product decision，11 评论、2 👍 | 最老的高讨论功能请求之一；需安全团队给出配置边界 |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) Signal 同 turn 工具调用前文本丢失 | 2026-07-07 | OPEN，P1，13 评论、1 👍 | 消息丢失类，影响 Signal 用户体验；未见 fix PR |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) Secrets apply 将共享 auth-profile 引用路由到 agent store | 2026-08-30 | OPEN，P1，security，10 评论 | 权限隔离问题，需安全 review |
| [#141017](https://github.com/openclaw/openclaw/issues/141017) dashboard-channel subagent 继承父工具权限绑定，100% 失败 | 2026-09-07 | OPEN，P1，security/session，8 评论 | 多智能体权限注册错误，需 live repro |
| [#142116](https://github.com/openclaw/openclaw/issues/142116) 重启恢复失败卡住 Telegram lane ingress | 2026-09-08 | OPEN，P1，message-loss，12 评论 | 与重启恢复主题高度相关，需 info/复现 |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) 子智能体最终答案丢失 + duplicate settle + deliveryStatus pending | 2026-09-21 | OPEN，P2，17 评论 | 高讨论、多智能体交付核心可靠性问题 |
| [#157182](https://github.com/openclaw/openclaw/issues/157182) Control UI 默认落到 `/chat/main`，不可见时无限重试 | 2026-09-24 | OPEN，P1，security/UX，7 评论 | 影响所有用户默认入口，需产品/权限决策 |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) cron 绑定持久会话在 session rotation 时 admission 拒绝并重试循环 | 2026-09-28 | OPEN，stale，P2，15 评论 | 自动化可靠性问题，已 stale 但讨论量高 |
| [#178441](https://github.com/openclaw/openclaw/issues/178441) Owner Telegram 会话被 providerReview 卡住 | 2026-10-20 | OPEN，P0，security/session，9 评论 | P0 且涉及 owner 会话恢复，建议提升优先级 |
| [#181432](https://github.com/openclaw/openclaw/issues/181432) ARM64 基线 RSS 1.9 GB + SQLite 事务超时 | 2026-10-23 | OPEN，P1，18 评论 | 与 #192547 共同构成内存主线，建议合并排查 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话 context read 19–25 秒 | 2026-10-26 | OPEN，P1，16 评论 | 长会话性能核心问题，需性能预算/分页读取 |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) Matrix E2EE crypto store unsafe final state | 2026-11-10 | OPEN，P1，security/data-loss，11 评论 | 平台加密状态恢复问题，需 maintainer review |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) heartbeat 配置 beta 升级阻断 | 2026-11-16 | OPEN，P0，20 评论 | 发布阻断级，建议纳入下一 beta 的迁移修复 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL 损坏/SIGKILL | 2026-11-28 | OPEN，P0，25 评论 | 当前最高危数据安全 Issue，需专门 owner |

**PR 积压提醒**
- 待合并 232 条，建议优先 review：
  - 安全类：[#215545](https://github.com/openclaw/openclaw/pull/215545)、[#215547](https://github.com/openclaw/openclaw/pull/215547)
  - 消息丢失/会话恢复：[#215464](https://github.com/openclaw/openclaw/pull/215464)、[#215395](https://github.com/openclaw/openclaw/pull/215395)
  - 安装/升级健壮性：[#215475](https://github.com/openclaw/openclaw/pull/215475)、[#215151](https://github.com/openclaw/openclaw/pull/215151)
  - 大功能但需 proof/review：[#215411](https://github.com/openclaw/openclaw/pull/215411)、[#215232](https://github.com/openclaw/openclaw/pull/215232)、[#214877](https://github.com/openclaw/openclaw/pull/214877)

---

**日报结论**：OpenClaw 今日保持高活跃和较强维护吞吐，beta 版本继续推进“重启恢复”这一关键能力；但生产级数据安全、低内存运行、长会话性能和跨平台升级仍是主要风险源。建议维护者将 **#207162、#200224、#181432、#185111、#200148** 作为下一阶段稳定性优先项，并加快安全类 PR #215545/#215547 的 review。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告  
**数据日期：2026-12-08**  
> 口径说明：OpenClaw、hermes-agent 的 Issues/PR 更新量均触及 500 条展示上限，宜视为“高活跃样本”而非全量；DeepSeek Harness 未启用 Issues/PR，仅统计 Discussions；部分 PR 评论数缺失。以下对比以项目日报可见数据为准。

## 1. 生态全景

1. **生态整体仍处高活跃扩张期**：头部项目单日 Issues/PR 更新可达 500 条量级，AstrBot、QwenPaw、Zeroclaw 等维持数十条 PR 流量；但 Release 节奏普遍放缓，今日仅 OpenClaw 发布 1 个 beta。
2. **竞争焦点已从“功能有无”转向“生产可靠性”**：SQLite/WAL 损坏、长会话 OOM、上下文膨胀、升级阻断、消息静默丢失、凭据泄露成为跨项目高频问题。
3. **上下文与记忆管理正在成为运行时核心能力**：token 预算、压缩摘要、checkpoint、长会话懒加载、子智能体结果恢复，在 OpenClaw、Zeroclaw、QwenPaw、Hermes、AstrBot、DeepSeek Harness 中同时出现。
4. **多智能体开始进入“权限、交付、可观测性”深水区**：子智能体结果丢失、事件钩子越界、远程 Agent + 本地工具、Team Run Trace 等诉求说明多 Agent 正从演示走向真实工作流。
5. **评审吞吐成为中游项目瓶颈**：QwenPaw 39 个待合并 PR、AstrBot 57 个、Zeroclaw 48 个，功能与修复供给充足，但合并速度限制净交付。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500（活跃/新开 290，关闭 210） | 500（待合并 232，合并/关闭 268） | 1 个：`v2026.12.6-beta.2` | 高活跃、高吞吐；发布节奏正常，但 P0 数据安全、内存、升级路径风险集中 |
| **Zeroclaw** | 9（活跃 9，关闭 0） | 50（待合并 48，合并/关闭 2） | 0 | 高提交、低合并；安全修复有落地，但 firmware lockfile 未闭环，XL/高风险 PR 积压 |
| **PicoClaw** | 1（活跃 0，关闭 1） | 6（待合并 2，合并/关闭 4） | 0 | 低至中活跃；以 stale 清理、上游同步和旧修复归并为主，新功能交付弱 |
| **QwenPaw** | 18（活跃 14，关闭 4） | 48（待合并 39，合并/关闭 9） | 0 | 高活跃偏积极；启动竞态、飞书长连接有闭环，但审查积压与存储/安全问题突出 |
| **hermes-agent** | 500（活跃 385，关闭 115） | 500（待合并 250，合并/关闭 250） | 0 | 高活跃、高吞吐；处于统一网关后集成维护期，canary 红灯与遗留问题需收尾 |
| **AstrBot** | 16（活跃 10，关闭 6） | 75（待合并 57，合并/关闭 18） | 0 | 高活跃；存量稳定性问题有闭环，但 57 个待合并 PR 形成明显评审瓶颈 |
| **DeepSeek Harness** | Issues/PR 未启用；Discussions 更新 151 | N/A | 0 | 讨论热、交付停滞；长会话 OOM、Windows 桌面端问题密集，稳定性债务为当前主矛盾 |

**横向判断**：OpenClaw 与 hermes-agent 处于更新量第一梯队；AstrBot、QwenPaw、Zeroclaw 为高活跃中坚；PicoClaw 活跃度最低；DeepSeek Harness 社区反馈强但发布侧不可见。

## 3. OpenClaw 在生态中的定位

**优势**
- **集成广度与产品完整度领先**：覆盖 Gateway、Control UI、Telegram/Slack/Discord/Signal/Matrix、多用户权限、子智能体、Knowledge、cron/heartbeat 等完整链路，类似“个人 AI 助手操作系统”。
- **社区规模处头部**：单日 Issues 与 PR 各 500 条更新，PR 合并/关闭 268 条，评论热点 #192547 达 32 条、#207162 达 25 条；与 hermes-agent 同属第一梯队。
- **发布与恢复能力形成差异化**：`v2026.12.6-beta.2` 主打“重启后继续聊天”，保留 follow-up 与 child-agent 结果，直接回应长任务与 Gateway 重启场景。
- **多通道、多用户权限边界更完整**：相比 PicoClaw、AstrBot 等更偏单一机器人框架，OpenClaw 更强调共享 Gateway、requester 权限映射、automation owner 权限限制。

**技术路线差异**
- OpenClaw 是 **Gateway 中心化 + 多通道路由 + 持久会话 + 多智能体交付** 路线，强项是跨平台个人助手与权限恢复。
- hermes-agent 同样有统一网关，但更突出插件目录、Desktop/TUI/API/Kanban 多入口与 SessionDB 可插拔。
- QwenPaw 走 **AgentScope 多智能体 + Hub/团队 Runtime + 外部 ACP runner**。
- Zeroclaw 偏 **Rust/A2A/固件与协议层**；PicoClaw 偏低成本/轻量硬件与 fork 维护；AstrBot 偏聊天机器人插件生态；DeepSeek Harness 偏桌面 coding harness。

**风险**
- OpenClaw 的技术广度带来更高状态一致性复杂度。当前最高危问题集中在 SQLite WAL 损坏、ARM64 OOM、heartbeat 升级阻断、macOS 启动失败；其“功能领先、稳定性巩固”特征明显。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目与具体诉求 |
|---|---|
| **长会话、上下文压缩与 token 预算** | OpenClaw：大会话 context read 19–25 秒、需 checkpoint/bounded yield；Zeroclaw：恢复主动 token-budget compaction，清理 inert 配置；QwenPaw：transcript 膨胀约 30 倍；hermes-agent：SessionDB 死锁/膨胀；AstrBot：摘要压缩吞工具链；DeepSeek：1GB 会话 OOM、Host exit 134 |
| **状态持久化与故障恢复** | OpenClaw：SQLite WAL sidecar 被替换导致 B-tree 损坏；QwenPaw：备份导出空表、transcript 膨胀；hermes-agent：`state.db` 增长约 1GB、可插拔 SessionDB；AstrBot：主库导出静默空表、SQLite 安全快照；DeepSeek：非法消息持久化后永久 422；Zeroclaw：ACP transcript 时间戳一致性 |
| **多智能体交付、隔离与可观测性** | OpenClaw：子智能体最终答案丢失、`deliveryStatus` pending；QwenPaw：外部 ACP runner 模型选择、Hub 团队 Runtime；AstrBot：子代理共享主事件、hooks 越界；hermes-agent：远程 Agent + 本地工具执行；DeepSeek：Agent Team Run Trace 导出 |
| **安全、权限与凭据治理** | OpenClaw：exec approval 需展示真实爆炸半径、automation 不应恢复 owner 权限；QwenPaw：API key 明文进入对话/工具回显，需输出脱敏；Zeroclaw：RUSTSEC 依赖扫描与 firmware lockfile 未闭环；hermes-agent：插件凭据规范；AstrBot：插件 hook 可靠性与事件契约 |
| **Provider/模型兼容与成本控制** | OpenClaw：Codex 订阅流量被误标 API-key 计费；Zeroclaw：thinking/reasoning effort、OpenAI TTS 停服；QwenPaw：`llm_max_qpm` 默认过高、免费额度被烧光；hermes-agent：Ollama 4096-token 限制、xAI reasoning 被忽略；AstrBot：Anthropic `content: null` 导致整轮失败；DeepSeek：自定义网关视觉能力被静默降级 |
| **跨平台安装、升级与通道可靠性** | OpenClaw：macOS/Windows/NixOS 服务管理；PicoClaw：Telegram flood-control 与进度消息残留；QwenPaw：飞书 WebSocket、UOS/ARM64 卡顿；hermes-agent：Windows Desktop、iMessage poll；AstrBot：QQ 官方适配器静默丢消息、Webhook 地址清洗；DeepSeek：Windows 时区阻断、图片上传失败、自动更新依赖漂移 |

**共性结论**：社区对“静默失败”容忍度显著下降，要求配置生效、错误可诊断、交付可确认、权限可解释。

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 通用个人 AI 助手、Gateway、多通道、多用户权限、子智能体、Knowledge | 高级个人用户、自托管团队、多频道运营者 | Gateway 中心化 + SQLite 持久化 + 多通道路由 + 权限恢复 |
| **Zeroclaw** | 上下文压缩、thinking level、A2A、频道媒体语义、固件/协议 | Rust 开发者、边缘/嵌入式与协议集成者 | Rust/Cargo workspace、firmware、A2A crate、强安全扫描 |
| **PicoClaw** | 轻量机器人、Telegram/i18n、provider 目录、上游同步 | 低成本硬件/创客、轻量部署用户 | 轻量 fork 维护、旧修复归并、上游大批量同步 |
| **QwenPaw** | 多智能体、记忆后端、ACP runner、Hub 团队 Runtime、远程 SSH | AgentScope 生态、多 Agent/团队协作用户 | 多 Agent 编排 + 可插拔记忆/通道 + 企业共享空间演进 |
| **hermes-agent** | 统一网关、插件目录、Desktop/TUI/API/Kanban、远程+本地工具 | 桌面重度用户、插件开发者、工作流用户 | 统一网关 + 插件 catalog + 多入口 + SessionDB 可插拔 RFC |
| **AstrBot** | 聊天机器人框架、插件 hooks、QQ/Lark、WebUI、知识库与备份 | 社区机器人运营者、插件开发者 | 事件 hook/插件框架 + 多平台适配器 + WebUI/知识库 |
| **DeepSeek Harness** | 桌面 coding harness、长开发会话、WSL、Agent Team 可观测性 | 开发者、编码 Agent 用户 | 桌面端 + coding-repos/WSL 沙箱 + Team Run Trace 需求 |

**定位总结**：OpenClaw 更接近“跨平台个人 AI 助手网关”；hermes-agent 更接近“插件化多入口 Agent 工作台”；QwenPaw 偏“多 Agent/团队 Runtime”；AstrBot 偏“聊天机器人插件平台”；Zeroclaw 偏“协议与边缘智能体基础设施”；PicoClaw 偏“轻量硬件/低成本部署”；DeepSeek Harness 偏“桌面编码 Agent”。

## 6. 社区热度与成熟度

**第一层：高位快速迭代 / 集成维护**
- **OpenClaw**：功能与发布节奏最强，但处于生产可靠性巩固期；P0 数据安全与内存问题决定其企业/自托管信任上限。
- **hermes-agent**：更新量同为 500/500，PR 合并/关闭 250 条；处于统一网关合并后的集成维护期，canary 红灯与多入口遗留问题需系统性收尾。
- **AstrBot**：75 条 PR 更新、57 条待合并，插件生态活跃；成熟度中上，但评审吞吐与 hook 语义是主要短板。
- **QwenPaw**：48 条 PR、39 条待合并，多 Agent/团队方向清晰；快速迭代但审查积压偏高。

**第二层：中位推进 / 评审瓶颈**
- **Zeroclaw**：50 条 PR 仅 2 条合并/关闭，待合并 48 条；v1.0.0 roadmap 清晰，但 XL/高风险 PR 与安全闭环拖慢交付。
- **DeepSeek Harness**：Discussions 151 条，讨论热度不低，但 0 Release、无 Issues/PR 可见；更像“高反馈、低交付”的 alpha/nightly 阶段，稳定性债务最重。

**第三层：低活跃 / 维护整理**
- **PicoClaw**：单日仅 1 条 Issue、6 条 PR，且待合并均 stale；处于积压清理与 fork 同步阶段，社区声量有限。

**成熟度判断**：OpenClaw、hermes-agent、AstrBot 功能成熟度较高但进入“质量巩固”；QwenPaw、Zeroclaw 处快速迭代与路线图收敛期；PicoClaw 偏低活跃维护；DeepSeek Harness 仍处高风险验证期。

## 7. 值得关注的趋势信号

1. **“可靠性即功能”成为 Agent 产品分水岭**  
   SQLite WAL 损坏、长会话 OOM、消息静默丢失、备份空表等问题直接伤害信任。未来 Agent 框架需把持久化、崩溃恢复、交付确认作为一等能力，而非附属模块。

2. **上下文管理从“裁剪消息”升级为运行时治理**  
   token 预算、摘要压缩、checkpoint、bounded yield、懒加载、会话体积上限、内存告警正在成为共同需求。单纯按消息数裁剪已无法满足长周期开发与长期个人助手场景。

3. **多智能体必须补齐权限、交付与可观测性**  
   子智能体结果丢失、hooks 越界、owner 权限恢复、Team Run Trace 等信号表明：多 Agent 的下一阶段竞争点是“可审计、可恢复、权限最小化”，而非仅增加 Agent 数量。

4. **安全边界从文件/工具扩展到模型输出与身份恢复**  
   API key 被模型明文说出、exec approval 不提示挂载点、automation 可能恢复 owner 权限，说明安全需要覆盖“输出脱敏、审批上下文、权限重放、插件凭据”。

5. **SQLite 单机持久化遇到规模化瓶颈**  
   OpenClaw、Hermes、AstrBot、QwenPaw 均出现 SQLite/状态库相关问题；可插拔 SessionDB、热更新安全、备份校验、WAL 保护将成为自托管 Agent 的基础设施议题。

6. **Provider 抽象层需要更强兼容与成本治理**  
   非标准 `content: null`、reasoning effort 被忽略、Ollama 上下文被截断、QPM 默认过高、订阅流量误计费，说明多模型接入不能只做协议适配，还要做默认值、限流、计费与能力发现。

7. **跨平台安装/升级/服务管理是实际采用门槛**  
   macOS LaunchAgent、Windows Scheduled Task、NixOS 硬链接、UOS/ARM64、WSL、时区与自动更新问题跨项目高频出现。对开发者而言，发布工程质量与平台适配将直接影响留存。

8. **社区治理瓶颈从“没人提需求”转为“评审吞吐不足”**  
   QwenPaw、AstrBot、Zeroclaw 均出现数十个待合并 PR。维护者需要按安全、数据完整性、核心链路、插件生态分层 triage，否则贡献者流失与 stale 积压会削弱生态活力。

**对 AI 智能体开发者的参考**：优先建设可恢复会话状态、上下文预算与压缩、交付幂等与确认、最小权限与输出脱敏、可观测事件与错误可操作提示；同时把跨平台升级、配置迁移和静默失败治理纳入核心设计，而非上线后补丁。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-08）

> 数据口径：过去24小时更新；PR 评论数字段未返回/为 `undefined`，因此 PR 热度以关联度、规模标签和风险标签综合判断。

## 1. 今日速览

- 项目保持高活跃：过去24小时 **9 条 Issue 活跃、50 条 PR 更新**，但 **0 条 Issue 关闭、仅 2 条 PR 合并/关闭**，待合并 PR 达 **48 条**，评审与合并吞吐仍是主要瓶颈。
- 安全修复有落地信号：已关闭 PR [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) 升级 root `serde_json`，但 [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 指出 firmware lockfiles 仍固定旧版本，安全闭环尚未完成。
- 社区焦点集中在 **上下文压缩/token 预算、thinking/reasoning 级别、频道媒体消息语义**，对应多项大型 PR 正在评审，尚未合并。
- 健康度判断：**社区参与稳定、安全响应及时，但高优先级 XL/高风险 PR 积压明显**；v1.0.0 路线图 tracker 活跃，项目处于“计划清晰、交付待加速”的状态。

## 2. 版本发布

无新版本发布（0 个），最新 Releases 为空；无更新内容、破坏性变更或迁移注意事项。

## 3. 项目进展

今日合并/关闭的重要 PR 以安全与一致性修复为主，功能大项推进有限：

- **[#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) [CLOSED] fix(deps): update serde_json to 1.0.157**  
  将 root `Cargo.lock` 中 `serde_json` 从 1.0.154 升至 1.0.157，针对 RUSTSEC-2026-0649 / RUSTSEC-2026-0650，缓解 `cargo deny check` 与 CI Required Gate 变红的问题。  
  但 [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 指出 `firmware/esp32/Cargo.lock` 与 `firmware/zeroclaw-fw-protocol/Cargo.lock` 仍为旧版本，需继续跟进。

- **[#12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) [CLOSED] fix(infra): keep created_at of retained rows when replacing an ACP transcript**  
  修复 ACP transcript 替换时对保留消息 `created_at` 的压平问题，提升 trim/restore 后会话历史时间戳的一致性。

- **推进幅度评估**：24小时内 PR 合并/关闭率约 **4%（2/50）**，Issue 关闭率为 **0%（0/9）**；今日进展主要是安全依赖和会话历史一致性修复，核心功能仍停留在评审阶段。

## 4. 社区热点

今日 Issue 讨论热度最高的是路线图与上下文管理问题：

- **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) [Tracker]: Roadmap to v1.0.0**  
  **7 条评论、1 个 👍**，为今日评论最多 Issue。诉求是明确 v1.0.0 的发布顺序、目标日期及各版本目的，社区对发布节奏和里程碑透明度高度关注。

- **[#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) Remove or implement inert context/history config keys**  
  **6 条评论**。用户设置 `context_compression.*`、`history_pruning.keep_recent` 等配置后行为不符合预期，核心诉求是“配置项要么实现，要么移除”，避免误导。

- **[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) Restore proactive token-budget context compaction**  
  **5 条评论**，优先级 P1、风险 high、状态 in-progress。用户指出 v0.8.5 缺少主动 token-budget 驱动的上下文压缩，仅按消息数裁剪，长对话场景体验退化。

- **PR 侧热点**（评论数未返回，按关联度/规模判断）：  
  [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) 上下文摘要压缩、[#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) turn-end summary compaction、[#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) 媒体 caption 合并、[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124) 自动 thinking level。  
  背后诉求集中在：**降低长对话 token 成本、控制推理成本、修正频道文本+媒体被拆成两条消息的语义问题**。

## 5. Bug 与稳定性

未报告崩溃问题；今日活跃问题以 S2 行为退化、安全 CI 和未来兼容性风险为主。按严重程度排列：

| 严重度 | 问题 | 状态与 fix |
|---|---|---|
| High / Security | [#13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) CI Advisory scan failed — RUSTSEC-2026-0649，`cargo-deny` 因依赖漏洞失败 | 已有 [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) 关闭并修复 root lockfile；但 [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 指出 firmware lockfiles 仍旧，安全修复未完全闭环 |
| S2 | [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) channel turn 在 `max_tool_iterations` 停止后持久化 `[turn-context]` 前导和重复 user row | 已有 fix PR [#13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131)（OPEN），拟将 summary prompt 排除出频道 transcript |
| S2 | [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) channel breadcrumb record 在首条历史行不再是 trim marker 后仍保持 `true` | 今日列表未见对应 fix PR，需维护者确认影响范围 |
| S2 / 运行时退化 | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 缺少主动 token-budget context compaction，仅按消息数 whole-turn 裁剪 | P1、in-progress；关联 PR [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123)、[#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) 仍在评审 |
| Low / 未来硬故障 | [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) OpenAI TTS 回退到 `tts-1`，该模型将于 2027-01-06 关停 | 当前 TTS 默认关闭，今日风险低；未见 fix PR，需在截止日前处理 |
| S3 | [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) 多个 context/history 配置项 inert | P2、accepted、follow-up；需实现或移除，避免用户误配 |

## 6. 功能请求与路线图信号

结合活跃 Issue 与 PR，下一版本较可能聚焦以下方向：

- **上下文压缩与 token 预算（高概率候选）**  
  [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 为 P1 in-progress，且已有 [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) opt-in turn-end summary compaction、[#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) 旧轮次摘要压缩。  
  [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) 的配置一致性清理（P2 accepted）也可能随同推进，但需明确 `context_compression.*` 最终语义。

- **Thinking / reasoning effort 控制（中高概率候选）**  
  [#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124) 按请求难度自动选择 thinking level，[#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125) 将 thinking level 作为 OpenAI-style reasoning effort 发送，[#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) 支持 runtime-profile thinking。多项 PR 指向同一能力群，若评审收敛，可能进入下一版本。

- **频道媒体 caption（中概率候选）**  
  [#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214) 指出文本+媒体总是拆成两条消息；对应 PR [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) 已实现“首个 caption-capable marker 携带消息文本”。若合并，将改善 WhatsApp/Telegram 等频道体验。

- **路线图明确信号**  
  [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 作为 v1.0.0 roadmap tracker，正在替代旧版本计划；后续版本范围应以其 release order 为准。

- **其他开放 PR（纳入版本不确定性较高）**  
  [#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712) A2A 协议核心拆 crate、[#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) scoped HTTP credentials、[#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) session ownership、[#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) async `sessions_message`、[#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061) Perplexity web search、[#13129](https://github.com/zeroclaw-labs/zeroclaw/pull/13129) LowRefusal provider。这些多为 XL/高风险或需要设计评审，短期合并概率需观察。

## 7. 用户反馈摘要

基于 Issue 摘要与评论热度，真实痛点集中在“配置承诺与实际行为不一致”和“长对话/频道消息语义”：

- **配置不生效带来信任损耗**：[#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) 用户合理设置 context/history 配置期望降低 token，但实际无效果；属于典型“文档/配置表面存在、运行时 inert”问题。
- **长对话上下文管理不满意**：[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 用户希望主动按 token 预算压缩上下文，而当前主要按消息数裁剪，长会话场景成本与体验不可控。
- **频道消息语义痛点**：[#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214) 文本+图片在 WhatsApp/Telegram 被拆成两条消息，用户期望单条 captioned media；[#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) 还出现 synthetic prompt 污染 transcript 的问题，已有 [#13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131) 修复。
- **未来兼容性风险**：[#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) 提醒 OpenAI `tts-1` 将于 2027-01-06 关停，受影响用户未来会遭遇硬故障；当前 TTS 默认关闭，属于可规划项。
- **安全与 CI 摩擦**：[#13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) 和 [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) 显示依赖安全扫描会阻塞 CI，用户/维护者需要同时处理 root 与 firmware 多 workspace lockfile。
- **正向信号**：v1.0.0 路线图 tracker 获得 7 条评论和 1 个 👍，说明社区愿意参与发布计划讨论；#13130 快速出现 fix PR，也显示 bug 响应链路有效。

## 8. 待处理积压

以下条目并非完全无响应，但已长期未决或长期处于高风险/XL 状态，建议维护者明确优先级与评审窗口：

| 类型 | 条目 | 创建时间 | 积压原因/风险 |
|---|---|---|---|
| Issue | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) Restore proactive token-budget context compaction | 2026-09-11 | P1、risk high、in-progress，已讨论 5 次；上下文管理核心痛点，关联多个大型 PR |
| Issue | [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) Remove or implement inert context/history config keys | 2026-09-11 | P2、accepted、follow-up，已讨论 6 次；配置一致性需与 #10780 一并收口 |
| PR | [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) session-ownership claim 抽取到共享 `SessionBackend` 契约 | 2026-08-27 | P1、breaking-change、risk high、size XL，长期开放，影响面大 |
| PR | [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) 上下文窗口满时摘要旧轮次 | 2026-10-25 | risk high、size XL；与 #10780 直接相关，评审周期长 |
| PR | [#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712) 抽取 `zeroclaw-a2a` crate | 2026-10-13 | risk high、size XL；架构级改动，需明确与 v1.0 路线图关系 |
| PR | [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) scoped HTTP credentials | 2026-11-13 | `needs-author-action`、risk high、size XL；作者侧维护状态影响推进 |
| PR | [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) async `sessions_message` scaffold | 2026-11-06 | risk high、size XL；依赖 RFC/tracker 推进，短期难合并 |

**维护者关注建议**：优先闭环 #13122/#13127 的安全扫描问题；对 #10780/#10781 给出明确版本归属；对 #10412、#12038、#11712 等 XL PR 设定评审结论或拆分计划，避免待合并队列继续膨胀。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-08）

> 数据口径：过去 24 小时；给定数据未区分 PR 的“合并”与“关闭”，下文统一称“已合并/关闭”。评论数为 `undefined` 的 PR 视为数据未提供。

## 1. 今日速览

- 过去 24 小时 Issues 更新 1 条：新开/活跃 0，关闭 1；PR 更新 6 条：待合并 2，已合并/关闭 4；新版本 0 个。整体活跃度评估为**低至中等，以积压清理为主**。
- 唯一更新的 Issue [#3470](https://github.com/sipeed/picoclaw/issues/3470) 以 `stale` 状态关闭，且有 3 条评论、0 个赞，说明社区讨论热度有限。
- 4 个 PR 进入已合并/关闭状态，占今日更新 PR 的 66.7%；但 2 个待合并 PR [#3482](https://github.com/sipeed/picoclaw/pull/3482)、[#3478](https://github.com/sipeed/picoclaw/pull/3478) 均带 `stale` 标签，积压信号仍明显。
- 今日无新版本、无新开活跃 Issue，项目推进主要体现为旧 PR 收敛和上游同步，而非新功能交付。

## 2. 版本发布

今日无新版本发布，按规则省略版本详情。

## 3. 项目进展

今日共有 4 个 PR 进入已合并/关闭状态，主要推进方向为**旧修复归并、上游同步和分支定制回迁**：

- [#1546](https://github.com/sipeed/picoclaw/pull/1546) 已关闭：用于合并多个旧修复 PR，属于修复积压归并类操作。该 PR 创建于 2026-03-14，至 2026-12-07 更新关闭，生命周期较长。
- [#1559](https://github.com/sipeed/picoclaw/pull/1559) 已关闭：同样用于合并多个旧修复 PR，说明维护者在集中收敛历史修复队列。
- [#2810](https://github.com/sipeed/picoclaw/pull/2810) 已关闭：同步上游约 1095 个提交，并前向移植 6 个定制提交。若已实际合并，将对仓库结构、Agent 循环拆分、工具目录重组和频道配置迁移产生较大维护价值；但数据未明确是合并还是关闭。
- [#2379](https://github.com/sipeed/picoclaw/pull/2379) 已关闭：主题为 Telegram Codex orchestrator，描述信息较少，无法判断是否作为功能合并。

**推进评估**：从数量看，本次更新以清理积压为主，可见待合并 PR 降至 2 个；但两者均 `stale`，且无新版本发布，因此“净向前推进”更多体现在维护整理，而非用户可感知功能交付。

## 4. 社区热点

今日讨论最集中的条目是 Issue [#3470](https://github.com/sipeed/picoclaw/issues/3470)：

- [#3470](https://github.com/sipeed/picoclaw/issues/3470) `[CLOSED] [stale] [Feature] Add LLMTR as an OpenAI-compatible provider`：3 条评论、0 个赞，是今日唯一有明确评论数的条目。用户希望 PicoClaw 在模型目录中内置 `llmtr` provider，而不是仅通过自定义 OpenAI-compatible endpoint 接入。
- 背后诉求：降低第三方 OpenAI-compatible 网关的配置成本，提升 provider 可发现性、密钥管理和开箱即用体验。该 Issue 被 `stale` 关闭，说明当前维护资源可能优先处理积压，而非扩展 provider 目录。
- 两个待合并 PR [#3482](https://github.com/sipeed/picoclaw/pull/3482)、[#3478](https://github.com/sipeed/picoclaw/pull/3478) 虽处于开放状态，但评论/反应数据未提供或为 0，未形成今日社区热点。

## 5. Bug 与稳定性

按描述影响评估，今日无新增崩溃或回归报告，但仍有待处理稳定性修复：

- **中高优先级**：[#3482](https://github.com/sipeed/picoclaw/pull/3482) `fix(telegram): stop orphaned feedback and honor flood cooldowns`。描述指出已完成的计划任务可能继续编辑 Telegram 进度消息近 9 小时，且独立发送者会忽略 Telegram flood-control 截止时间。该问题影响消息可靠性、频率限制合规和用户体验；已有 fix PR，但仍为 OPEN + `stale`，尚未合并。
- **低优先级**：[#3478](https://github.com/sipeed/picoclaw/pull/3478) `fix(i18n): translate device code labels into Brazilian Portuguese`。巴西葡萄牙语 Web UI 中 OpenAI 登录相关设备码标签部分仍为英文，属于本地化缺陷；已有 fix PR，风险较低，但仍为 OPEN + `stale`。
- **历史修复归并**：[#1546](https://github.com/sipeed/picoclaw/pull/1546)、[#1559](https://github.com/sipeed/picoclaw/pull/1559) 已关闭，但给定数据未提供具体修复内容和严重程度，无法进一步评估稳定性收益。
- 今日未提供新的 Bug Issue、崩溃或回归报告。

## 6. 功能请求与路线图信号

- [#3470](https://github.com/sipeed/picoclaw/issues/3470) 请求将 LLMTR 作为内置 OpenAI-compatible provider。该需求指向 provider 目录扩展和低摩擦接入，但 Issue 已 `stale` 关闭；若无更多社区呼声或维护者产品决策，短期内进入下一版本的可能性偏低。
- [#2379](https://github.com/sipeed/picoclaw/pull/2379) 涉及 Telegram Codex orchestrator，属于功能型 PR，但已关闭且描述不足。结合无新版本发布，暂无可确认的路线图纳入信号。
- [#2810](https://github.com/sipeed/picoclaw/pull/2810) 的上游同步和前向移植说明下游定制与上游演进之间存在兼容维护需求，可能影响后续分支策略和结构迁移，但不直接等同于新功能路线图。
- 相对更可能被优先处理的是低风险修复：[#3478](https://github.com/sipeed/picoclaw/pull/3478) 的 i18n 修复和 [#3482](https://github.com/sipeed/picoclaw/pull/3482) 的 Telegram 稳定性修复，但二者当前均处于 `stale` 待处理状态。

## 7. 用户反馈摘要

- [#3470](https://github.com/sipeed/picoclaw/issues/3470)：用户认可可通过自定义 OpenAI-compatible endpoint 接入 LLMTR，但希望官方内置命名 provider，减少配置摩擦并提升可发现性。评论具体内容未提供，无法进一步判断满意度；3 条评论、0 赞表明需求存在但声量有限。
- [#3482](https://github.com/sipeed/picoclaw/pull/3482)：从 PR 描述可见真实使用痛点——计划任务完成后 Telegram 进度消息仍持续编辑近 9 小时，且 flood-control 未被遵守。这属于长时间运行和消息通道稳定性问题。
- [#3478](https://github.com/sipeed/picoclaw/pull/3478)：巴西葡萄牙语用户在 OpenAI 登录流程中仍看到英文设备码标签，反映本地化覆盖不完整。
- [#2810](https://github.com/sipeed/picoclaw/pull/2810)：下游分支曾落后上游约 1095 个提交，并需前向移植 6 个定制提交，体现 fork 维护和上游同步成本较高。

## 8. 待处理积压

- [#3482](https://github.com/sipeed/picoclaw/pull/3482)：OPEN + `stale`，创建于 2026-11-30，涉及 Telegram 长时间编辑和 flood-control 问题，建议优先复核。
- [#3478](https://github.com/sipeed/picoclaw/pull/3478)：OPEN + `stale`，创建于 2026-11-29，低风险 i18n 修复，适合快速 triage。
- [#3470](https://github.com/sipeed/picoclaw/issues/3470)：创建于 2026-11-14，2026-12-07 以 `stale` 关闭；若 provider 扩展仍是产品方向，建议保留需求信号或明确关闭原因。
- [#1546](https://github.com/sipeed/picoclaw/pull/1546)、[#1559](https://github.com/sipeed/picoclaw/pull/1559)：均创建于 2026-03-14，直至 2026-12-07 才关闭，PR 生命周期接近 9 个月，提示旧修复队列收敛周期偏长。
- [#2810](https://github.com/sipeed/picoclaw/pull/2810) 创建于 2026-05-07，[#2379](https://github.com/sipeed/picoclaw/pull/2379) 创建于 2026-04-06，均在 2026-12-07 更新关闭。建议维护者明确 `stale` 策略、关闭原因和可重新开启条件，避免有效修复或功能信号被自动积压机制淹没。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报｜2026-12-08

> 数据窗口：过去 24 小时。说明：PR 评论数字段在快照中未展示；PR 的 `CLOSED` 状态未进一步区分“已合并”与“关闭未合并”。

## 1. 今日速览

| 指标 | 数量 |
|---|---:|
| Issues 更新 | 18（新开/活跃 14，已关闭 4） |
| PR 更新 | 48（待合并 39，已合并/关闭 9） |
| 新版本发布 | 0 |

今日项目活跃度维持高位，PR 更新量显著高于 Issues，说明开发侧提交和修复动作密集；但 39 个待合并 PR 表明审查吞吐是当前主要瓶颈。过去 24 小时有 4 个 Issue 关闭、9 个 PR 合并/关闭，内存后端启动竞态与飞书长连接恢复等高影响问题形成闭环。整体健康度判断为“活跃偏积极，但发布节奏暂停、审查积压偏高”；稳定性风险集中在 transcript 存储膨胀、密钥明文泄露、流式超时终止和通道交付失败导致整轮丢失。

## 2. 版本发布

今日无新版本发布（0 个 Release），无新增破坏性变更或迁移注意事项。

## 3. 项目进展

今日快照中可见 3 个 `CLOSED` PR，结合 Issue 关闭情况，项目在稳定性与多机接入方向有实质推进：

- **[PR #9106](https://github.com/agentscope-ai/QwenPaw/pull/9106) `fix(memory): wait for startup plugins before lazy workspace creation`（CLOSED）**：等待启动期插件注册完成后再懒创建 workspace，修复内存后端在插件尚未注册时静默回退 ReMeLight 的问题。对应 **[Issue #8867](https://github.com/agentscope-ai/QwenPaw/issues/8867)** 同日关闭，形成闭环。
- **[PR #9048](https://github.com/agentscope-ai/QwenPaw/pull/9048) `fix(feishu): recover from WebSocket connection and cleanup failures`（CLOSED）**：为飞书 WebSocket 初始连接与重连共享退避策略，并处理 SDK 循环退出/清理异常。对应 **[Issue #8991](https://github.com/agentscope-ai/QwenPaw/issues/8991)** 关闭，提升通道可用性。
- **[PR #9111](https://github.com/agentscope-ai/QwenPaw/pull/9111) `feat(console): connect selected remote agents over SSH`（CLOSED）**：Web Console 支持通过 SSH 接入远程 QwenPaw Agent，若已合并，将推进多机 Agent 管理与统一视图能力。

待合并管线中仍有多个高价值修复：**[PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132)** 对 Agent 输出和 provider 列表做凭据脱敏；**[PR #9129](https://github.com/agentscope-ai/QwenPaw/pull/9129)** 支持外部 ACP runner 选择模型；**[PR #9123](https://github.com/agentscope-ai/QwenPaw/pull/9123)** 防止聊天重复提交；**[PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124)** 保持流式消息与阅读位置。整体看，今日修复闭环质量较好，但待合并队列仍需加速清理。

## 4. 社区热点

> 展示的 Issues 中所有条目 👍 均为 0，暂无表情反应热点；PR 评论数字段缺失，以下以 Issues 评论数与议题影响面为主。

- **[Issue #9107](https://github.com/agentscope-ai/QwenPaw/issues/9107) 频道上下线提醒做成可开关内置功能（4 评论）**：今日评论最多。用户希望频道连接/断开时发送“QwenPaw已在线✅ / 已下线❌”，核心诉求是区分“Agent 在忙”和“Agent 根本没在跑”，避免消息石沉大海。属于典型的可观测性与通道可靠性需求。
- **[Issue #8867](https://github.com/agentscope-ai/QwenPaw/issues/8867) 内存后端启动竞态静默回退 ReMeLight（3 评论，已关闭）**：长生命周期实例在插件已安装但未注册时整进程回退内置后端，且不会自愈。该问题已由 PR #9106 收口，体现启动顺序与插件生命周期管理的重要性。
- **[Issue #9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) `qwenpaw task --model` 被静默忽略（3 评论）**：builder 重载 Agent 配置后丢弃模型覆盖，涉及 CLI 参数优先级与配置合并语义。用户对“静默忽略”尤其敏感，因为会直接影响任务成本与结果。
- **[Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) Transcript store 将历史膨胀约 30 倍（3 评论）**：203 MB 历史迁移后变为 6.0 GB，单个聊天 5.7 GB。该问题具备高严重度，涉及升级迁移、磁盘占用与长期实例健康。
- **[Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) 将共享空间能力迁移为 Hub 团队 Runtime（1 评论）**：企业版 `SHARED OwnerSpace` 实践向社区提案，属于战略性路线图讨论，短期评论不多但方向重要。

## 5. Bug 与稳定性

按影响程度排列：

### 高严重度

- **[Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) transcript store 膨胀约 30 倍**：升级后 `history.db` 203 MB 变为 6.0 GB，单聊天 5.7 GB，可能导致磁盘耗尽。**未见直接 fix PR**；相关诊断转储治理 PR **[#8678](https://github.com/agentscope-ai/QwenPaw/pull/8678)** 不直接解决 transcript 存储膨胀。
- **[Issue #9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) API 密钥明文出现在 Agent 对话回报与工具回显**：File Guard 只保护文件读取，无法阻止模型把密钥“说出来”。**已有 fix PR [#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132)（OPEN）**，在助手文本、推理和工具输出发布前做凭据脱敏。
- **[Issue #9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) 已输出部分内容后 `StreamIdleTimeoutError` 终止回合，30 秒空闲 watchdog 不重试**：用户会丢失已生成内容并看到通用客户端错误。**未见 fix PR**。
- **[Issue #9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) 通道投递错误取消整个 Agent 回合**：`CHANNEL_NOT_CONNECTED` / `MEDIA_FILE_NOT_FOUND` 等投递失败导致整轮答案丢失。**未见专门 fix PR**；PR #9048 仅覆盖飞书连接恢复，不是通用投递隔离。

### 中严重度

- **[Issue #9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) `qwenpaw task --model` 被静默忽略**：配置重载丢弃 CLI 覆盖，影响任务可复现性与成本控制。**未见 fix PR**。
- **[Issue #9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) 旧版聊天时间戳缺少时区导致会话查找/补全失败**：`offset-naive` 与 `offset-aware` 比较抛出 `TypeError`，属于升级兼容问题。**未见 fix PR**。
- **[Issue #9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) ARM64 UOS 20 + Chrome 下 Console UI 严重卡顿**：涉及麒麟 990/9000C 平台，点击、切换会话和流式对话响应慢。**未见 fix PR**。
- **[Issue #9121](https://github.com/agentscope-ai/QwenPaw/issues/9121) 平台实例内置终端未按官方认证设计接通**：平台用户无法设置 `QWENPAW_AUTH_ENABLED=true`，终端因此不可用；插件 Web 终端 `/terminal` 路径整页报错。**未见 fix PR**。
- **[Issue #9120](https://github.com/agentscope-ai/QwenPaw/issues/9120) `llm_max_qpm` 默认 600 与免费渠道限速严重不匹配**：默认值近似不限速，重试又放大 429 请求量。**未见 fix PR**。
- **[Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) Agent 先探索后执行、不遵守 AGENTS.md 执行纪律，烧光免费额度**：简单命令触发约 25 步预探索。**未见 fix PR**。

### 已闭环与已关闭

- **[Issue #8867](https://github.com/agentscope-ai/QwenPaw/issues/8867)** 已由 **[PR #9106](https://github.com/agentscope-ai/QwenPaw/pull/9106)** 关闭。
- **[Issue #8991](https://github.com/agentscope-ai/QwenPaw/issues/8991)** 飞书长连接轮换后 14 分钟失联，已由 **[PR #9048](https://github.com/agentscope-ai/QwenPaw/pull/9048)** 关闭。
- **[Issue #9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)**、**[Issue #9127](https://github.com/agentscope-ai/QwenPaw/issues/9127)** 均以 `invalid` 关闭，不纳入稳定性缺陷；但两者均反映 steer 续接、迭代预算与消息队列语义对用户不够清晰，存在文档/UX 改进空间。
- CI 稳定性方面，**[PR #9131](https://github.com/agentscope-ai/QwenPaw/pull/9131) `fix(ci): address Nightly 203 regressions`（OPEN）** 正在处理夜间构建回归，待验证。

## 6. 功能请求与路线图信号

- **高概率短期落点：外部 ACP runner 模型选择**。**[Issue #9128](https://github.com/agentscope-ai/QwenPaw/issues/9128)** 提出为 `delegate_external_agent` 增加 per-runner 模型选择，已有对应 **[PR #9129](https://github.com/agentscope-ai/QwenPaw/pull/9129)（OPEN）**，实现路径明确。
- **高概率短期落点：凭据脱敏**。**[Issue #9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)** 对应 **[PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132)（OPEN）**，若审查通过，将覆盖助手文本、推理、工具输出和 provider 列表，属于安全基线能力。
- **中等概率：频道上下线提醒可开关**。**[Issue #9107](https://github.com/agentscope-ai/QwenPaw/issues/9107)** 需求清晰、组件明确，适合作为通道可观测性小特性；但尚无可见 PR，需产品确认默认行为与开关粒度。
- **中等概率：Responses API 续传节省带宽**。**[Issue #9117](https://github.com/agentscope-ai/QwenPaw/issues/9117)** 希望启用 `previous_response_id` + `store`，减少多图多轮场景重复上传历史。价值明确，但涉及协议兼容与服务端状态管理，短期落地需评估。
- **中等概率：成本控制与默认值治理**。**[Issue #9120](https://github.com/agentscope-ai/QwenPaw/issues/9120)** 建议按供应商预设 QPM，**[Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)** 建议“直接执行/禁止预探索”模式。两者共同指向免费模型用户额度被快速烧光的痛点。
- **平台一致性：内置终端认证**。**[Issue #9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)** 暴露自部署环境变量前置条件与平台托管部署不匹配，属于平台产品化问题，需 Hub 侧认证链路补齐。
- **战略性长期方向：Hub 团队 Runtime**。**[Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)** 将企业版共享空间能力迁移为团队 Runtime，涉及多成员、权限、操作人身份与团队资源所有权，适合作为中长期路线图议题。

## 7. 用户反馈摘要

- **可观测性与消息可靠性是核心痛点**：用户需要明确知道 Agent 是否在线，避免“以为卡死、实际没跑”。相关诉求见 **[Issue #9107](https://github.com/agentscope-ai/QwenPaw/issues/9107)**；通道投递失败导致整轮丢失则见 **[Issue #9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)**。
- **免费渠道用户对额度消耗非常敏感**：默认 QPM 过高、重试放大 429、Agent 预探索过多步数，都会在简单任务中打满额度。相关反馈见 **[Issue #9120](https://github.com/agentscope-ai/QwenPaw/issues/9120)**、**[Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)**。
- **长期实例与升级迁移的存储健康需要重视**：203 MB 历史膨胀到 6 GB 的案例说明 transcript 存储缺少压缩/保留策略；旧时间戳兼容问题也会破坏会话查找。相关见 **[Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)**、**[Issue #9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)**。
- **安全边界从“文件保护”扩展到“输出脱敏”**：用户实测密钥被模型在对话中明文贴出，说明仅靠 File Guard 不足。相关见 **[Issue #9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)**。
- **平台托管与自部署体验存在落差**：平台用户无法设置进程环境变量，导致内置终端不可用；ARM64/UOS 上 Console 卡顿也影响可用性。相关见 **[Issue #9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)**、**[Issue #9116](https://github.com/agentscope-ai/QwenPaw/issues/9116)**。
- **扩展性与企业协作需求上升**：外部 ACP runner 模型选择、团队 Runtime、多机 SSH 接入等议题显示用户正在把 QwenPaw 用于更复杂的多 Agent/多成员场景。相关见 **[Issue #9128](https://github.com/agentscope-ai/QwenPaw/issues/9128)**、**[Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)**。
- **响应速度方面**：内存启动竞态和飞书长连接问题在 24 小时内有关闭动作，说明高影响连接/启动类问题响应较快；但安全、存储和超时类问题仍需更快形成 fix PR。

## 8. 待处理积压

当前最大积压是 **39 个待合并 PR**，且存在多个长期开放的小/中型修复，建议维护者按主题批量审查，降低冲突与贡献者流失风险。

- **[PR #8678](https://github.com/agentscope-ai/QwenPaw/pull/8678) `fix(query-error-dump): bound diagnostic dumps and retention`（OPEN，约 27 天）**：首次贡献者、`size/XL`，限制查询失败诊断转储的大小、数量、年龄与频率，直接关系临时目录膨胀。为当前开放时间最长的高价值 PR 之一。
- **[PR #8894](https://github.com/agentscope-ai/QwenPaw/pull/8894) `fix(session-thinking): render discovered models pinned by an agent`（OPEN，约 13 天）**：首次贡献者、`size/S`，修复 Agent 固定已发现但未加入模型池时的展示问题。
- **[PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) `fix(providers): recognize max_input_tokens in OpenAI-compatible model discovery`（OPEN，约 9 天）**：对齐 OpenAI-compatible provider 的上下文窗口字段识别，修复 #8890。
- **@passionworkeer 的小修复系列长期开放**：**[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)**、**[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)**、**[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)**、**[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)**、**[#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)**、**[#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909)**、**[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)**、**[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)**，多为 `XS/S`，集中在 video_memory、creator JSON 解析、web_grounding 和工具调用 schema 处理。单个影响小，但批次积压会降低边界健壮性修复的入库速度。
- **高影响未闭环 Issue 需优先关注**：**[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)**（存储膨胀，高严重度、无直接 fix PR）、**[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)**（旧时间戳兼容）、**[#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)**（通道投递失败取消整轮）。建议将 #9061 与 #9098 提升为下一轮稳定性专项，并尽快明确 #9122/#9132 的安全脱敏合并窗口。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报（2026-12-08）

> 统计口径：基于过去 24 小时 GitHub 更新数据。Issues 更新 500 条（新开/活跃 385，已关闭 115）；PR 更新 500 条（待合并 250，已合并/关闭 250）；新版本发布 0 个。PR 评论数字段未提供，PR 热点按状态与主题筛选。

## 1. 今日速览

今日项目维持高频维护节奏：Issues 与 PR 更新均达到 500 条，PR 合并/关闭 250 条、Issue 关闭 115 条，说明维护吞吐较高。但无新版本发布，且 canary 发布出现 10 个红灯任务（[#163973](https://github.com/NousResearch/hermes-agent/issues/163973)），质量门禁压力明显。核心讨论仍集中在统一网关合并后的遗留问题（[#143547](https://github.com/NousResearch/hermes-agent/issues/143547)）、远程 Agent + 本地工具执行（[#18715](https://github.com/NousResearch/hermes-agent/issues/18715)）和 SessionDB 可插拔架构（[#23717](https://github.com/NousResearch/hermes-agent/issues/23717)）。整体健康度评估：**活跃度高、闭环率尚可，但处于统一网关后遗问题与 CI 稳定性的集成维护期，净功能推进有限。**

## 2. 版本发布

无。过去 24 小时新版本发布 0 个，最新 Releases 为空。

## 3. 项目进展

今日 PR 侧“已合并/关闭”250 条，占 PR 更新量 50%。已关闭/合并的重点 PR 主要集中在插件目录扩展、网关事件循环阻塞、凭据池模型选择、技能符号链接安全和桌面交互修复：

| 方向 | PR | 状态 | 推进内容 |
|---|---|---|---|
| Discord 线程行为 | [#148625](https://github.com/NousResearch/hermes-agent/pull/148625) | CLOSED | `own_post_threads`：允许机器人回复其自身帖子下新开的线程 |
| 网关性能/稳定性 | [#141161](https://github.com/NousResearch/hermes-agent/pull/141161) | CLOSED | 将 profile policy 准备移出网关事件循环，降低阻塞风险 |
| 凭据池模型选择 | [#132231](https://github.com/NousResearch/hermes-agent/pull/132231) | CLOSED | 选择/轮换凭据池时保留有效模型范围，避免误判池为空 |
| 技能安全 | [#112321](https://github.com/NousResearch/hermes-agent/pull/112321) | CLOSED | 修复 `skill_manage` 对目录符号链接的处理，回滚与所有权保持在链接上 |
| 桌面交互 | [#166045](https://github.com/NousResearch/hermes-agent/pull/166045) | CLOSED | 修复桌面左侧栏按钮右键菜单异常 |
| 插件目录 | [#164954](https://github.com/NousResearch/hermes-agent/pull/164954)、[#164988](https://github.com/NousResearch/hermes-agent/pull/164988)、[#164537](https://github.com/NousResearch/hermes-agent/pull/164537)、[#164518](https://github.com/NousResearch/hermes-agent/pull/164518)、[#164350](https://github.com/NousResearch/hermes-agent/pull/164350)、[#164256](https://github.com/NousResearch/hermes-agent/pull/164256) | CLOSED | 新增/更新 gwscli-workspace、ROI、chime-scheduler、hermes-devin-acp、sortviral、deepseek-web-tools 等目录条目 |

**整体判断**：项目在插件生态、网关事件循环、凭据池、技能链接和桌面交互上持续修复，但统一网关遗留问题（[#143547](https://github.com/NousResearch/hermes-agent/issues/143547)）和 canary 红灯仍未消除，今日更多体现为“维护与生态扩展”，而非版本级功能推进。

## 4. 社区热点

### Issues 讨论热度 Top

| Issue | 状态/优先级 | 评论/点赞 | 核心诉求 |
|---|---|---|---|
| [#143547](https://github.com/NousResearch/hermes-agent/issues/143547) Unified gateway post-merge problems | OPEN / P2 | 91 评论 | 统一网关 #106742 合并后，CLI、TUI、Desktop、API、cron、Kanban 等多入口仍存在后遗问题，社区要求系统性收尾 |
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) Canary release red（10 jobs） | OPEN / P2 | 46 评论 | canary.20261208T031250Z-v0.23.6 失败，CI 红灯影响发布信心 |
| [#145022](https://github.com/NousResearch/hermes-agent/issues/145022) Kanban workers crash | CLOSED / P1 | 35 评论 | 网关卡顿时 Kanban worker 崩溃、进行中工作丢失；已关闭，说明 P1 得到处理 |
| [#18715](https://github.com/NousResearch/hermes-agent/issues/18715) Remote Hermes + local tool execution | CLOSED / P2 | 34 评论 / 55 👍 | 远端 Agent 使用本地工具执行，点赞最高，需求信号强 |
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) Pluggable SessionDB Provider RFC | OPEN / P2 | 30 评论 / 11 👍 | SQLite `state.db` 在热更新/多进程下存在死锁与膨胀风险，呼吁支持 PostgreSQL/MySQL |
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) Anthropic OAuth usage 显示错误 | OPEN / P2 | 22 评论 / 11 👍 | 低使用率被错误渲染为 100% used，影响计费/用量信任 |
| [#123926](https://github.com/NousResearch/hermes-agent/issues/123926) 插件启动时被静默丢弃 | OPEN / P2 | 22 评论 | `_evict_modules` 遍历 `sys.modules` 时字典尺寸变化，导致随机插件加载失败且无用户可见错误 |

### PR 侧关注点

PR 评论数未提供，以下为待合并重点：

- [#166043](https://github.com/NousResearch/hermes-agent/pull/166043)：`data_policy_denied` 拒绝在桌面/压缩等界面给出明确修复指引，避免建议 `/compress`。
- [#166033](https://github.com/NousResearch/hermes-agent/pull/166033)：带 `preview-image` 标签的 PR 生成经测试的 Docker Hub 预览镜像。
- [#166046](https://github.com/NousResearch/hermes-agent/pull/166046)：新增官方 Google 模型 provider 插件目录条目。
- [#163243](https://github.com/NousResearch/hermes-agent/pull/163243)：新增 1lev1 社区插件目录条目。

**背后诉求**：社区最关心的是统一网关后的稳定性、远程/本地混合执行能力、状态存储可扩展性、插件加载可靠性以及计费/用量准确性。PR 侧则继续向插件目录、CI 预览环境和错误提示可操作性推进。

## 5. Bug 与稳定性

按严重程度和状态排列。以下“fix PR 信号”仅基于本次 Top PR 数据，未显示的并不代表没有修复。

| 严重度 | Issue | 状态 | 问题 | fix PR 信号 |
|---|---|---|---|---|
| P1 | [#145022](https://github.com/NousResearch/hermes-agent/issues/145022) | CLOSED | Kanban worker 在网关卡顿时崩溃，进行中工作丢失 | 已关闭，P1 已处理 |
| P1 | [#158976](https://github.com/NousResearch/hermes-agent/issues/158976) | CLOSED | 网关 admission 结果不删除，`state.db` 增长约 1GB | 已关闭 |
| P2 / CI | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | OPEN | canary 发布 10 个 job 红灯 | 需优先排查 CI/发布门禁 |
| P2 | [#143547](https://github.com/NousResearch/hermes-agent/issues/143547) | OPEN | 统一网关合并后多入口遗留问题 | 本次 Top PR 未见直接 fix |
| P2 | [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) | OPEN | Anthropic OAuth 低使用率被显示为 100% used | 未显示直接 fix PR |
| P2 | [#123926](https://github.com/NousResearch/hermes-agent/issues/123926) | OPEN | 插件启动时随机静默丢失，`dictionary changed size during iteration` | 未显示直接 fix PR |
| P2 | [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) | OPEN | Ollama 本地模型被静默限制在 4096-token 上下文，导致 `finish_reason=length` | 未显示直接 fix PR |
| P2 | [#147873](https://github.com/NousResearch/hermes-agent/issues/147873) | OPEN | 网关 PID 同时记录为 mapped/stopped_unmapped，导致 owed-restart 永远无法清除 | 未显示直接 fix PR |
| P2 | [#151351](https://github.com/NousResearch/hermes-agent/issues/151351) | OPEN | Windows Desktop TicketBridge 10s/30s 定时器杀死 python helper，慢 ticket 引发整轮 boot 重跑 | 未显示直接 fix PR |
| P2 | [#79728](https://github.com/NousResearch/hermes-agent/issues/79728) | OPEN | Kanban block-loop recovery triage 被错误自动拆分为重复工作 | 未显示直接 fix PR |
| P2 | [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) | OPEN | 插件发现未跳过 `.muse-plugin`，仍产生 unsupported schema 警告 | 未显示直接 fix PR |
| P2 | [#94018](https://github.com/NousResearch/hermes-agent/issues/94018) | OPEN | 回归：常规 Desktop 会话中的 `@bot` handoff 无法投递 | 未显示直接 fix PR |
| P2 | [#76175](https://github.com/NousResearch/hermes-agent/issues/76175) | OPEN | 原生 iMessage poll 投票被静默丢弃，用户无错误提示 | 未显示直接 fix PR |
| P2 | [#134415](https://github.com/NousResearch/hermes-agent/issues/134415) | OPEN | Desktop 助手回复重复渲染，文本与工具行重复 | 未显示直接 fix PR |
| P2 | [#67764](https://github.com/NousResearch/hermes-agent/issues/67764) | OPEN | `cost_status` / `cost_source` 每次 API 调用被覆盖，成本统计失真 | 未显示直接 fix PR |
| P2 | [#121796](https://github.com/NousResearch/hermes-agent/issues/121796) | OPEN | xAI `grok-4.7` 的 reasoning.effort 被静默忽略 | 未显示直接 fix PR |
| P2 | [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) | OPEN | `hermes config set` 对 242 个运行时读取路径误报“未识别配置键” | 未显示直接 fix PR |

**稳定性判断**：P1 问题今日有 2 条关闭，说明高优缺陷处理仍在推进；但 OPEN P2 覆盖网关、插件、计费、桌面、平台适配多个面，且 canary 红灯是发布级风险。建议优先处理 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)、[#143547](https://github.com/NousResearch/hermes-agent/issues/143547)、[#123926](https://github.com/NousResearch/hermes-agent/issues/123926)。

## 6. 功能请求与路线图信号

| 需求 | Issue/PR | 信号 | 判断 |
|---|---|---|---|
| 远程 Hermes Agent + 本地工具执行 | [#18715](https://github.com/NousResearch/hermes-agent/issues/18715) | CLOSED，34 评论，55 👍，最高赞 | 强需求，虽已关闭但社区关注度高，可能以新方案或后续设计继续推进 |
| 可插拔 SessionDB（PostgreSQL/MySQL） | [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | OPEN，30 评论，11 👍，`needs-decision` | 架构级 RFC，涉及热更新死锁与 `state.db` 膨胀，下一版本前需设计决策 |
| Hermes 主动性/自动排程 | [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | OPEN，21 评论 | 路线图信号强，但涉及审批卡片、cron、工具链，短期落地难度较高 |
| 插件凭据规范：Google Workspace token | [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | OPEN，14 评论 | 插件生态安全与凭据管理需求，可能随 catalog 规则推进 |
| 内置记忆生命周期管理 | [#78307](https://github.com/NousResearch/hermes-agent/issues/78307) | OPEN，8 评论 | 面向 `MEMORY.md` / `USER.md` 的检查、去重、合并、清理，属于中长期能力 |
| 官方 Google 模型 provider 插件 | [#166046](https://github.com/NousResearch/hermes-agent/pull/166046) | OPEN PR | 目录数据型 PR，若 CI 通过较可能进入下一批插件目录更新 |
| PR 预览 Docker 镜像 | [#166033](https://github.com/NousResearch/hermes-agent/pull/166033) | OPEN PR | 改善 Cloud agent 预览测试流程，属于 CI/开发者体验推进 |
| `data_policy_denied` 可操作提示 | [#166043](https://github.com/NousResearch/hermes-agent/pull/166043) | OPEN PR | 错误提示 UX 修复，较可能近期合并 |

**下一版本可能纳入**：插件目录更新（Google provider、gwscli、ROI 等）、Docker 预览镜像 CI、`data_policy_denied` 提示修复。**需要决策**：SessionDB 可插拔、远程 Agent + 本地工具执行、Proactivity。**中长期**：记忆生命周期、插件凭据规范。

## 7. 用户反馈摘要

从高评论 Issue 提炼真实痛点：

- **统一网关后遗症影响面广**：[#143547](https://github.com/NousResearch/hermes-agent/issues/143547) 显示 CLI、TUI、Desktop、API、cron、Kanban、Group Chats 等多入口都受统一网关影响，用户需要系统性收尾而不是零散修补。
- **远程/本地混合执行是强需求**：[#18715](https://github.com/NousResearch/hermes-agent/issues/18715) 获 55 👍，用户希望远端保留 skills/memory/sessions，同时工具在本地执行，涉及安全边界与配置体验。
- **状态存储可靠性焦虑**：[#23717](https://github.com/NousResearch/hermes-agent/issues/23717) 提到 `state.db` 在热更新/并发下出现死锁与膨胀，[#158976](https://github.com/NousResearch/hermes-agent/issues/158976) 已报告 `state.db` 增长约 1GB，用户对长期运行稳定性敏感。
- **插件加载“静默失败”不可接受**：[#123926](https://github.com/NousResearch/hermes-agent/issues/123926) 中插件随机丢失且只有日志 WARNING，用户期望启动时可诊断、可恢复。
- **计费/用量显示错误影响信任**：[#58226](https://github.com/NousResearch/hermes-agent/issues/58226) 将低使用率显示为 100% used，[#67764](https://github.com/NousResearch/hermes-agent/issues/67764) 成本状态被覆盖，均属于“静默误报”类问题。
- **本地模型体验仍有硬伤**：[#43900](https://github.com/NousResearch/hermes-agent/issues/43900) 的 Ollama 4096-token 上限导致截断和乱码重试，影响本地模型用户。
- **平台适配问题集中**：Windows Desktop ticket bridge（[#151351](https://github.com/NousResearch/hermes-agent/issues/151351)）、Windows 更新后网关宕机（[#132645](https://github.com/NousResearch/hermes-agent/issues/132645)）、iOS beta 链接失效（[#147556](https://github.com/NousResearch/hermes-agent/issues/147556)）说明跨平台体验仍需投入。

**满意/积极信号**：插件目录 PR 密集关闭，社区贡献者活跃；P1 Kanban 崩溃和 `state.db` 增长问题已关闭，说明维护者对高优问题有响应。**不满意信号**：静默失败、错误提示不可操作、更新/网关状态不一致仍是主要抱怨点。

## 8. 待处理积压

以下为长期 OPEN 且讨论量较高、或带 `needs-decision` 的重要条目，建议维护者关注：

| 类型 | 条目 | 创建/更新 | 积压原因 |
|---|---|---|---|
| Issue | [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) Pluggable SessionDB RFC | 2026-05-11 / 2026-12-08 | 30 评论，`needs-decision`，架构级变更需明确取舍 |
| Issue | [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 4096-token 上下文 | 2026-06-11 / 2026-12-07 | 本地模型核心体验问题，长期未关闭 |
| Issue | [#67764](https://github.com/NousResearch/hermes-agent/issues/67764) cost_status 被覆盖 | 2026-07-19 / 2026-12-08 | 成本统计失真，影响计费信任 |
| Issue | [#76175](https://github.com/NousResearch/hermes-agent/issues/76175) iMessage poll 投票丢失 | 2026-08-01 / 2026-12-07 | 平台适配静默失败 |
| Issue | [#79728](https://github.com/NousResearch/hermes-agent/issues/79728) Kanban block-loop triage 误拆分 | 2026-08-05 / 2026-12-07 | Kanban 自动化可靠性 |
| Issue | [#94018](https://github.com/NousResearch/hermes-agent/issues/94018) `@bot` handoff 回归 | 2026-08-24 / 2026-12-07 | Desktop/Bot Mode 回归，3 👍 |
| Issue | [#123926](https://github.com/NousResearch/hermes-agent/issues/123926) 插件启动静默丢失 | 2026-09-26 / 2026-12-07 | 22 评论，影响插件可用性 |
| Issue | [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) `.muse-plugin` 未跳过 | 2026-09-27 / 2026-12-07 | 插件发现警告噪音，属未完成修复 |
| Issue | [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) config set 误报 | 2026-08-27 / 2026-12-08 | 配置校验覆盖不全，242 条运行时路径受影响 |
| PR | [#163243](https://github.com/NousResearch/hermes-agent/pull/163243) 新增 1lev1 插件 | 2026-12-03 / 2026-12-08 | OPEN，待目录审核 |
| PR | [#166033](https://github.com/NousResearch/hermes-agent/pull/166033) Docker 预览镜像 | 2026-12-08 / 2026-12-08 | OPEN，CI/基础设施变更 |
| PR | [#166043](https://github.com/NousResearch/hermes-agent/pull/166043) `data_policy_denied` 提示 | 2026-12-08 / 2026-12-08 | OPEN，错误 UX 修复 |
| PR | [#166046](https://github.com/NousResearch/hermes-agent/pull/166046) Google provider 插件 | 2026-12-08 / 2026-12-08 | OPEN，待 catalog CI 与信任层级审批 |

**维护建议**：优先清理发布级风险 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)，并对统一网关遗留 [#143547](https://github.com/NousResearch/hermes-agent/issues/143547) 建立收尾清单；对 `needs-decision` 的 [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) 给出明确路线图结论，避免长期悬置。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报（2026-12-08）

## 1. 今日速览

截至 2026-12-08 的过去 24 小时，AstrBot 共更新 16 条 Issue（新开/活跃 10、关闭 6）和 75 条 PR（待合并 57、已合并/关闭 18），无新版本发布。PR 流量显著高于 Issue，说明贡献与维护管线活跃，但 57 条待合并 PR 带来较高评审积压。已关闭项集中在 pip 进程内安装钩子污染、空 ThinkPart、WebUI 源码更新覆盖工作区、知识库恢复 FAISS ID 等稳定性问题，修复闭环有进展。新报告的高风险点集中在 Anthropic 兼容端点空 `content`、QQ 官方适配器静默丢消息、子代理生命周期与上下文压缩等核心链路。整体活跃度高，健康度中性偏积极，但核心 agent/provider/备份数据完整性仍需优先处理。

## 2. 版本发布

今日无新版本发布，无破坏性变更或迁移注意事项。

## 3. 项目进展

PR 侧过去 24 小时有 18 条已合并/关闭、57 条待合并；由于提供的数据榜单仅展示评论数最多的 20 条且均为 OPEN，无法逐条列出已合并 PR。结合已关闭 Issue 与高相关待合并 PR，可观察到以下进展方向：

- **依赖安装稳定性闭环**：pip 进程内调用导致 import audit hook 污染的问题连续关闭两条相关 Issue：[#10443](https://github.com/AstrBotDevs/AstrBot/issues/10443)、[#11578](https://github.com/AstrBotDevs/AstrBot/issues/11578)。这对插件依赖安装和并发加载稳定性是正向信号。
- **对话上下文清理修复闭环**：空 `reasoning_content` 生成空 ThinkPart 并写入上下文的问题以重复项形式关闭：[#11034](https://github.com/AstrBotDevs/AstrBot/issues/11034)、[#11033](https://github.com/AstrBotDevs/AstrBot/issues/11033)。
- **部署与知识库稳定性修复闭环**：WebUI 在 Git 源码部署中覆盖工作区文件的问题已关闭：[#11715](https://github.com/AstrBotDevs/AstrBot/issues/11715)；知识库备份恢复改变 chunk ID、破坏 FAISS 检索的问题已关闭：[#10529](https://github.com/AstrBotDevs/AstrBot/issues/10529)。
- **待合并修复覆盖多个核心模块**：Anthropic 空 `content` 修复 PR [#11749](https://github.com/AstrBotDevs/AstrBot/pull/11749)、主库导出失败中止 PR [#11738](https://github.com/AstrBotDevs/AstrBot/pull/11738)、子代理工具解析修复 PR [#11575](https://github.com/AstrBotDevs/AstrBot/pull/11575)、Lark 流式非文本组件发送 PR [#11750](https://github.com/AstrBotDevs/AstrBot/pull/11750)、v4.32 provider usage 迁移 PR [#11604](https://github.com/AstrBotDevs/AstrBot/pull/11604) 等，若合入将显著改善 provider 兼容性、备份完整性和适配器消息完整性。

整体看，项目在“关闭存量稳定性问题”和“积累核心修复 PR”两个方向同时推进，但评审吞吐是当前主要瓶颈。

## 4. 社区热点

- **[#10770](https://github.com/AstrBotDevs/AstrBot/issues/10770)（OPEN，5 条评论）**：`OnLLMResponseEvent` 在响应同时请求工具调用时未被派发，导致插件 `@filter.on_llm_response()` 的出站文本清洗/重写静默失效。这是插件生态最敏感的 hook 语义问题，讨论持续近一个半月，仍未关闭，建议优先处理。
- **[#10443](https://github.com/AstrBotDevs/AstrBot/issues/10443)（CLOSED，4 条评论）**：进程内 pip 安装遗留 import audit hook，影响 AstrBot 进程后续导入行为。与 [#11578](https://github.com/AstrBotDevs/AstrBot/issues/11578) 同属 pip 隔离问题，讨论热度反映用户对插件依赖安装稳定性的关注。
- **[#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446)（OPEN，👍3，1 条评论）**：测试套件精简/调整 RFC，列出 3205 个测试函数、267 个测试文件、5953 个参数化用例等指标。它是今日反应最多的 Issue，说明社区对 CI 成本、测试可维护性和贡献门槛有明确诉求，且带有 `open-for-contribution` 标签。
- **[#11034](https://github.com/AstrBotDevs/AstrBot/issues/11034)（CLOSED，2 条评论）**：空 `reasoning_content` 生成空 ThinkPart 并污染上下文。虽然已关闭，但重复出现说明 provider 返回边界值处理需要更系统的防御。

PR 评论数未提供，难以按讨论热度排序；从更新频率看，[#11604](https://github.com/AstrBotDevs/AstrBot/pull/11604) 涉及 v4.32 历史 provider usage 迁移，值得维护者重点关注。

## 5. Bug 与稳定性

| 严重度 | 条目 | 状态与影响 | 关联修复 |
|---|---|---|---|
| 高 | [#11748](https://github.com/AstrBotDevs/AstrBot/issues/11748) Anthropic 兼容端点返回 `content: null` 时抛 `TypeError` | 整轮对话报 `All chat models failed`，provider 兼容性风险高 | 已有 [#11749](https://github.com/AstrBotDevs/AstrBot/pull/11749) fix PR |
| 高 | [#11725](https://github.com/AstrBotDevs/AstrBot/issues/11725) qqofficial `raw_message` 为 `None` 时静默丢消息 | `send()` 不抛错，`OnAfterMessageSentEvent` 仍触发，造成“假发送成功”和插件状态污染 | 暂无 fix PR |
| 高 | [#11731](https://github.com/AstrBotDevs/AstrBot/issues/11731) 委派子代理共享主会话 `caller.event` 并挂载 `MainAgentHooks` | 生命周期钩子越界广播、主事件状态被污染，影响多会话/子代理隔离 | 暂无 fix PR |
| 高 | [#11728](https://github.com/AstrBotDevs/AstrBot/issues/11728) `LLMSummaryCompressor` 在工具循环中吞掉活跃工具链并注入英文摘要模板 | 上下文丢失、语言漂移，核心 agent 链路缺陷 | 相关 [#11673](https://github.com/AstrBotDevs/AstrBot/pull/11673) 仅覆盖另一路径，非直接修复 |
| 高 | [#11737](https://github.com/AstrBotDevs/AstrBot/issues/11737) 主库导出把表读取/序列化失败写成空备份表 | 备份 ZIP 校验和正常且报告成功，但数据实际缺失，数据完整性风险高 | 已有 [#11738](https://github.com/AstrBotDevs/AstrBot/pull/11738) fix PR |
| 中高 | [#10770](https://github.com/AstrBotDevs/AstrBot/issues/10770) 工具调用响应不派发 `OnLLMResponseEvent` | 插件出站文本处理静默失效，影响插件正确性和可调试性 | 暂无 fix PR |
| 中 | [#11719](https://github.com/AstrBotDevs/AstrBot/issues/11719) `callback_api_base` 含首尾空格或大写协议头时拼接出重复协议前缀 | 统一 Webhook 回调地址配置失败，影响平台适配器启动 | 暂无 fix PR |
| 已关闭 | [#10443](https://github.com/AstrBotDevs/AstrBot/issues/10443)、[#11578](https://github.com/AstrBotDevs/AstrBot/issues/11578)、[#11033](https://github.com/AstrBotDevs/AstrBot/issues/11033)、[#11034](https://github.com/AstrBotDevs/AstrBot/issues/11034)、[#11715](https://github.com/AstrBotDevs/AstrBot/issues/11715)、[#10529](https://github.com/AstrBotDevs/AstrBot/issues/10529) | pip 安装钩子污染、空 ThinkPart、WebUI 源码更新覆盖工作区、知识库恢复 FAISS ID 破坏等已关闭 | 已关闭，建议关注回归验证 |

## 6. 功能请求与路线图信号

- **[#11733](https://github.com/AstrBotDevs/AstrBot/issues/11733) 插件版本选择与回退**：用户担心插件更新后要求更高 AstrBot 版本而无法运行。当前无关联 PR，属于高价值但需设计的插件生态能力，短期内不一定进入下一版本。
- **[#11710](https://github.com/AstrBotDevs/AstrBot/issues/11710) 为插件开放原生后台子代理任务管理 API**：已有同作者 PR [#11718](https://github.com/AstrBotDevs/AstrBot/pull/11718) 实现“向插件暴露原生后台子代理 API”。这是今日最强的路线图信号之一，若评审通过，较可能进入后续版本。
- **[#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) 测试精简/调整 RFC**：带 `open-for-contribution` 标签且有 3 个 👍，可能影响 CI 和测试政策路线图；需要维护者明确范围和负责人。
- **[#11747](https://github.com/AstrBotDevs/AstrBot/pull/11747) 配置群聊直接 @ 如何加入活跃 agent 轮次**：修复 #11591，属于群聊多用户并发场景的功能增强，已进入 PR 阶段。
- **[#11604](https://github.com/AstrBotDevs/AstrBot/pull/11604) v4.32 历史 provider usage 迁移**：从 `provider_stats` 迁移到 `chat_request_stats`，并校验行数与 token 汇总后在同一事务删除源表。该 PR 明确指向 v4.32 数据迁移，是版本路线图的重要信号。

## 7. 用户反馈摘要

- **插件开发者最关注 hook 可靠性与版本兼容**：`OnLLMResponseEvent` 静默跳过、发送成功事件误触发、插件版本回退缺失，都会让插件作者难以保证行为一致性。用户需要更明确的事件契约和可回滚机制。
- **Provider 兼容性是高频痛点**：Anthropic 兼容端点返回 `content: null` 直接导致整轮失败；Gemini `thinking_config` 被覆盖、OpenAI timeout 被清空后禁用所有请求等 PR 也反映非标准返回值和配置边界需要更强防御。
- **部署/升级与备份场景对数据一致性敏感**：Git 源码部署更新覆盖工作区、Webhook 地址空格/大小写、主库导出静默生成空表、知识库恢复破坏 FAISS 映射，都是“表面成功但实际数据或配置不可用”的问题，用户对静默失败尤其不满。
- **高级 agent 用户关注隔离与上下文正确性**：子代理共享主事件、生命周期钩子越界、上下文压缩吞工具链并引入英文模板，说明多代理、工具循环、长上下文场景已成为真实使用场景。
- **社区对测试和 CI 成本有明确诉求**：测试 RFC 获得今日最高 👍，说明贡献者关注测试规模、CI 分流和维护成本。已关闭的 pip、空 ThinkPart、WebUI 更新、知识库恢复等问题则显示维护响应是正向的。

## 8. 待处理积压

- **[#10770](https://github.com/AstrBotDevs/AstrBot/issues/10770)**：创建于 2026-10-26，已开放约 43 天，5 条评论，仍是插件 hook 语义的重要缺陷。建议维护者优先给出修复或明确设计结论。
- **[#10364](https://github.com/AstrBotDevs/AstrBot/pull/10364)**：创建于 2026-10-03，已开放约 66 天，修复 OpenAI provider 清空 timeout 后禁用所有请求的问题。停留时间较长，影响 provider 稳定性，建议推进评审。
- **[#10845](https://github.com/AstrBotDevs/AstrBot/pull/10845)**：创建于 2026-10-29，已开放约 40 天，修复插件启动阶段 provider 初始化顺序问题。涉及插件启动生命周期，建议明确是否合入或关闭。
- **[#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446)**：测试 RFC 有 3 个 👍 且为 `open-for-contribution`，但需要维护者划定范围和验收标准，否则容易停留在讨论阶段。
- **待合并 PR 总量 57 条**：评审积压本身是当前最大瓶颈。高价值待评审项包括 [#11575](https://github.com/AstrBotDevs/AstrBot/pull/11575) 子代理工具解析、[#11556](https://github.com/AstrBotDevs/AstrBot/pull/11556) 运行中 SQLite 安全快照、[#11604](https://github.com/AstrBotDevs/AstrBot/pull/11604) v4.32 迁移，建议按核心链路优先排序。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报｜2026-12-08

> 数据口径：过去 24 小时 Discussions 更新 151 条；仓库未启用 Issues/PR；本期 Releases 为 0。以下热度以评论数为代理指标，Top15 点赞均为 0。样本为评论数最多的 15 条讨论，不代表全量 151 条更新。

## 1. 今日速览

2026-12-08，DeepSeek Harness 无新版本发布，Releases 为 0，社区活动全部集中在 GitHub Discussions。过去 24 小时 Discussions 更新 151 条，展示的 Top15 合计 116 条评论，互动主要由评论驱动而非点赞。长会话/内存 OOM 是最突出风险：4 条相关讨论合计 40 条评论，占 Top15 评论约 34.5%，并出现崩溃循环和整机卡死。Windows 桌面端问题密集，时区、图片上传、自动更新依赖漂移和完整性标签均影响可用性。整体健康度：社区反馈强、复现信息充分；但版本交付为 0，严重问题未见修复落地，稳定性债务是当前主矛盾。

## 2. 版本发布

本期无新版本发布（0 个 Release），Releases changelog 为空，因此无版本号、破坏性变更或迁移注意事项可列。讨论中出现的 `0.2.2-rc.5`、`0.2.3-alpha.2`、`0.2.3-alpha.4` 仅为用户运行版本，不能视为本期发布内容。

## 3. 项目进展

本期发布管道无记录：0 个 Release，合并摘要为空，无法注明“本次发版合并上线的功能与修复问题”。需要明确：这不等同于社区无活动，而是版本交付不可见。

可观察到的推进主要集中在社区验证与生态侧：

- **0.2.3 alpha 线持续被验证**：用户报告覆盖 `0.2.3-alpha.2` 桌面端图片上传问题（[#14183](https://github.com/deepseek-ai/deepseek-harness/discussions/14183)）和 `0.2.3-alpha.4` 大仓库会话不可用问题（[#15027](https://github.com/deepseek-ai/deepseek-harness/discussions/15027)）。
- **插件生态仍有活跃维护**：WSL 环境插件讨论 [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) 今日仍有更新，13 条评论；较早帖子 [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) 仍有 7 条评论。
- **功能设计讨论出现**：Agent Team 运行轨迹导出需求 [#14436](https://github.com/deepseek-ai/deepseek-harness/discussions/14436) 获得 5 条评论，说明多智能体可观测性开始进入用户诉求。
- **整体推进评估**：可量化交付为 0 个版本；可量化社区活动为 151 条更新、15 条高评论讨论。定性判断是“社区验证活跃、发布交付停滞”，核心稳定性问题尚未闭环。

## 4. 社区热点

| 排名 | 讨论 | 评论 | 热点主题 |
|---:|---|---:|---|
| 1 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 24 | 超大会话约 1GB，Host 组装上下文时 OOM；崩溃后自动恢复同一会话形成死循环 |
| 2 | [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) | 13 | WSL 环境插件：在 WSL 发行版内运行 DSH 会话并移动沙箱 |
| 3 | [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) | 12 | Windows 桌面端 `British Columbia Standard Time` 时区不可用，阻断所有聊天 |
| 4 | [#441](https://github.com/deepseek-ai/deepseek-harness/discussions/441) | 9 | `cordis.yml` 每次启动非原子重写，并发启动偶发加载失败 |
| 5 | [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) | 8 | 长会话把 Host 顶到 V8 堆上限后 SIGABRT，exit 134 |
| 6 | [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) | 7 | WSL 环境插件较早帖子，与 #11251 主题重合 |
| 7 | [#14183](https://github.com/deepseek-ai/deepseek-harness/discussions/14183) | 7 | Desktop `0.2.3-alpha.2` 无法上传图片，Network 中无请求 |
| 8 | [#15027](https://github.com/deepseek-ai/deepseek-harness/discussions/15027) | 6 | 大本地仓库树 + `coding-repos.json` 导致会话 2–3 秒后不可用 |
| 9 | [#14436](https://github.com/deepseek-ai/deepseek-harness/discussions/14436) | 5 | Agent Team 标准化机器可读 Team Run Trace 导出 |
| 10 | [#13730](https://github.com/deepseek-ai/deepseek-harness/discussions/13730) | 5 | 自动更新后官方可选 bundles 仍停留在 rc.3，preflight 禁用 session-query-sqlite |
| 11 | [#15005](https://github.com/deepseek-ai/deepseek-harness/discussions/15005) | 4 | 无 `role`/`id` 的消息被持久化，后续每轮 422，会话可能无法重开 |
| 12 | [#14845](https://github.com/deepseek-ai/deepseek-harness/discussions/14845) | 4 | Desktop Host 无界增长至 4096MB 钳制上限后 exit 134，无降级/告警 |
| 13 | [#13689](https://github.com/deepseek-ai/deepseek-harness/discussions/13689) | 4 | 自定义网关视觉模型被保存为纯文本模型 |
| 14 | [#14349](https://github.com/deepseek-ai/deepseek-harness/discussions/14349) | 4 | 桌面版启动后内存持续增长直至耗尽，系统卡死 |
| 15 | [#14229](https://github.com/deepseek-ai/deepseek-harness/discussions/14229) | 4 | Windows workspace 授权递归写入 Low 完整性标签，触发“Internet 区”安全警告 |

**热点分析：**

- **长会话/内存稳定性是绝对焦点**：#12708、#14512、#14845、#14349 合计 40 条评论，占 Top15 评论约 34.5%。用户描述的不是普通卡顿，而是 Host OOM、exit 134、崩溃循环、整机卡死，属于高严重度稳定性问题。
- **Windows 桌面端问题集中**：#9718、#14183、#14229 合计 23 条评论。时区问题会直接阻断聊天，图片上传失败影响多模态输入，Low 完整性标签则带来安全警告与权限困扰。
- **插件生态是正向信号**：WSL 插件两条讨论合计 20 条评论，说明 Windows-first、WSL 沙箱、本地开发环境隔离是真实使用场景，且插件作者在持续维护。
- **低热度但高风险的问题需要单独关注**：#15005 仅 4 条评论，但“错误消息持久化后永久破坏会话”的风险很高，不能仅按评论数排序处理。

## 5. Bug 与稳定性

> 仓库未启用 PR，本期 0 Release；下表“修复状态”统一为“未见版本修复”，表示无法从 Releases/PR 侧核验 fix，不代表维护者未处理。

| 严重度 | 讨论 | 问题 | 影响 | 修复状态 |
|---|---|---|---|---|
| 高 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 超大会话约 1GB，Host 组装上下文 OOM；崩溃后自动恢复同一会话 | 无法进入会话，形成崩溃死循环；用户估算 assistant 消息占 176MB | 未见版本修复 |
| 高 | [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512)、[#14845](https://github.com/deepseek-ai/deepseek-harness/discussions/14845)、[#14349](https://github.com/deepseek-ai/deepseek-harness/discussions/14349) | Host 堆内存无界增长，达到上限后 exit 134；无降级、无告警 | 物理内存充足仍 OOM；严重时整机卡死；观测通道被堵 | 未见版本修复 |
| 高 | [#15005](https://github.com/deepseek-ai/deepseek-harness/discussions/15005) | 公共 inbox API 接受缺少 `role`/`id` 的消息并原样持久化 | 后续每轮 422 `missing field role`，会话可能无法重开 | 未见版本修复 |
| 高 | [#15027](https://github.com/deepseek-ai/deepseek-harness/discussions/15027) | 大仓库树 + `coding-repos.json` 导致会话 2–3 秒后不可用 | `0.2.3-alpha.4` 上出现 “conversation service unavailable” | 未见版本修复 |
| 高 | [#13730](https://github.com/deepseek-ai/deepseek-harness/discussions/13730) | 自动更新后可选 bundles 仍为 rc.3，preflight 禁用 session-query-sqlite | `sessionController` 不可用，核心会话能力受损 | 未见版本修复 |
| 高 | [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) | Windows 新时区无法解析为 IANA 标识 | 所有聊天消息被 “browser time zone is unavailable” 阻断 | 未见版本修复 |
| 中 | [#14183](https://github.com/deepseek-ai/deepseek-harness/discussions/14183) | 桌面端图片上传失败，点击、粘贴、拖拽均无效 | 文本正常，图片输入完全不可用；Network 无请求 | 未见版本修复 |
| 中 | [#441](https://github.com/deepseek-ai/deepseek-harness/discussions/441) | `cordis.yml` 每次启动非原子重写 | 并发启动时偶发读到零长度文件，profile 加载失败 | 未见版本修复 |
| 中 | [#14229](https://github.com/deepseek-ai/deepseek-harness/discussions/14229) | workspace 授权递归写入 Low 完整性标签 | 目录被映射为 Internet 区，弹“打开文件-安全警告” | 未见版本修复 |
| 中 | [#13689](https://github.com/deepseek-ai/deepseek-harness/discussions/13689) | 自定义网关声明 `input_modalities`，保存后仍按纯文本处理 | 视觉模型能力丢失，用户配置被静默降级 | 未见版本修复 |

## 6. 功能请求与路线图信号

| 需求 | 讨论 | 信号与判断 |
|---|---|---|
| Agent Team 机器可读运行轨迹导出 | [#14436](https://github.com/deepseek-ai/deepseek-harness/discussions/14436) | 明确 Feature 请求。用户指出 task board 和 member logs 已含数据，但可观测性停留在 UI 或分散在会话中。实现重点可能是统一 schema 与导出，而非新增采集；无 PR 佐证，无法判断是否进入下一版本。 |
| 长会话体积保护、懒加载、崩溃隔离 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708)、[#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512)、[#14845](https://github.com/deepseek-ai/deepseek-harness/discussions/14845) | 虽以 Bug 形式提出，但实质是稳定性能力缺口：会话装载体积上限、上下文裁剪、崩溃后隔离最近会话、内存告警。应优先于新功能。 |
| WSL 沙箱环境官方化/更好集成 | [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251)、[#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) | 外部插件已提供六发行版兼容矩阵，说明需求真实存在；是否纳入核心路线图不可判断，但可作为 Windows 沙箱体验的生态参考。 |
| 自定义网关多模态能力保留 | [#13689](https://github.com/deepseek-ai/deepseek-harness/discussions/13689) | 更偏 Bug 修复而非新功能。若网关 listing 已声明 `input_modalities`，保存端应保留该元数据。 |

**路线图判断：** Top15 中明确的 Feature 请求只有 #14436；其余主要是 Bug、Q&A 和插件展示。结合 0 Release 与 OOM 集群，下一阶段更合理的优先级是“0.2.3 稳定性修复 + 会话恢复安全”，而非扩展新能力。

## 7. 用户反馈摘要

- **真实场景集中在长周期开发**：用户使用约 3 个月的项目会话，解压后约 1GB；另有 2 小时连续开发会话导致 Host exit 134。即使系统剩余 17.7GB 内存，Node 堆上限仍会触发 OOM，说明问题在会话体积与堆管理，而非机器内存不足。
- **最不满意的是“无保护、无告警、死循环”**：会话装载无体积保护，崩溃后自动恢复又把同一会话顶到“最近使用”，导致反复崩溃；用户明确要求降级、告警和可观测通道。
- **桌面端平台兼容性影响面大**：Windows 时区问题直接阻断聊天；图片上传失败且 Network 无请求，排查困难；自动更新造成依赖漂移，说明发布工程质量需要加强。
- **插件开发者需要公共 API 输入校验**：`agent.followup()/steer()/inject()/send()` 接受缺少 `role`/`id` 的对象并持久化，最终以 422 破坏整个会话。这是 API 契约与数据完整性问题。
- **正向信号**：WSL 插件作者提供了较完整的兼容矩阵，用户愿意在 alpha/nightly 渠道试用并提交详细复现；Agent Team 可观测性需求也开始具体化。整体社区参与度高，但满意度受稳定性问题明显拖累。

## 8. 待处理积压

| 讨论 | 创建 | 最近更新 | 评论 | 积压风险与建议 |
|---|---|---:|---:|---|
| [#441](https://github.com/deepseek-ai/deepseek-harness/discussions/441) | 2026-08-13 | 2026-12-07 | 9 | 已持续约 4 个月。`cordis.yml` 非原子重写影响并发启动，属于基础配置可靠性问题；建议标注状态或给出规避方案。 |
| [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) | 2026-10-14 | 2026-12-07 | 12 | 已约 2 个月。Windows 时区问题会完全阻断聊天，影响面明确；建议优先确认 Electron/IANA 映射修复路径。 |
| [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 2026-11-09 | 2026-12-07 | 24 | Top15 评论最高。1GB 会话 OOM + 自动恢复死循环，属于当前最高优先级稳定性问题；建议建立单一 tracking 项并关联 #14512/#14845/#14349。 |
| [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) | 2026-10-02 | 2026-12-08 | 7 | 与 #11251 主题高度重合，建议合并讨论或由作者更新主帖，避免插件反馈分散。 |
| [#13730](https://github.com/deepseek-ai/deepseek-harness/discussions/13730) | 2026-11-19 | 2026-12-08 | 5 | 自动更新后依赖未同步，属于发布工程问题；若不修复，会持续影响 nightly/rc 用户升级信心。 |
| [#15005](https://github.com/deepseek-ai/deepseek-harness/discussions/15005) | 2026-12-06 | 2026-12-08 | 4 | 新开但严重度高。错误消息持久化会永久破坏会话，建议尽快增加 schema 校验与持久化前拒绝机制。 |

**维护建议：** 将 OOM/长会话问题合并为一个稳定性里程碑，明确“会话体积上限、装载保护、崩溃后隔离、内存告警”四项；对 #441、#9718 给出状态标记；合并 WSL 插件重复讨论；在下一版发布说明中优先披露会话恢复与内存相关修复。否则，社区高活跃度会持续转化为稳定性不满，项目健康度将从“反馈充分”转向“修复滞后”。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*