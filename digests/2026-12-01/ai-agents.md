# OpenClaw 生态日报 2026-12-01

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-01 10:17 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-01）

> 数据窗口：过去 24 小时。Issues 更新 500 条（新开/活跃 335、已关闭 165）；PR 更新 500 条（待合并 298、已合并/关闭 202）；新 Release 2 个。展示样本为评论最多的 50 条 Issue 与 30 条 PR；PR 评论数字段缺失，PR 热度不做同口径排名。

## 1. 今日速览

- OpenClaw 继续保持高强度迭代：24 小时内 Issues 与 PR 各更新 500 条，并发布 2 个版本；其中 [v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13) 显示 706 commits、511 PR、54 contributors，发布吞吐很高。
- 今日已合并/关闭 202 个 PR、关闭 165 个 Issue，修复与清理动作明显；但仍有 335 条 Issue 新开/活跃、298 个 PR 待合并，积压压力偏大。
- 新 beta [v2026.12.1-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.3) 聚焦 Gateway crash-loop safe mode 下的 webhook 投递，以及 Claude fork/compaction 会话隔离。
- 社区最大焦点是更新路径设计 [#204775](https://github.com/openclaw/openclaw/issues/204775)（103 评论），叠加 macOS/Windows 服务管理、SQLite WAL 数据完整性、ARM64 内存等稳定性议题。
- 健康度判断：迭代活跃、发布节奏快；主要风险集中在升级可靠性、平台差异、数据完整性与消息/语音投递链路。

## 2. 版本发布

### [v2026.12.1-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.3)

- **更新内容**：提供的 release 片段中 Highlights/Changes 为空；可见修复包括：
  - Gateway recovery：当 crash-loop safe mode 暂停 channels 时，保持 webhook deliveries 可用（[#208356](https://github.com/openclaw/openclaw/issues/208356)，关联 [#208355](https://github.com/openclaw/openclaw/issues/208355)）。
  - Conversation isolation：保持 Claude forks 及其 compaction 相互隔离（片段截断，完整说明需查看 release notes）。
- **破坏性变更**：提供片段未列出明确 breaking changes，不能确认无破坏性变更。
- **迁移注意事项**：升级后重点验证 crash-loop/safe-mode 下 webhook 是否持续投递，以及多 Claude fork/compaction 会话是否隔离；完整迁移说明以官方 release notes 为准。

### [v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13)

- **发布体量**：706 commits、511 PR、54 contributors，是今日项目进展的最大载体。
- **更新内容**：release notes 与 changelog 同源，片段仅给出 release notes 链接；未提供完整变更清单。
- **破坏性变更/迁移注意事项**：提供片段未列出，需以完整 release notes 为准。建议升级前重点检查 Gateway 服务、状态库与插件安装记录。

## 3. 项目进展

- **吞吐数据**：今日 202 个 PR 已合并/关闭、165 个 Issue 已关闭；叠加 v2026.11.13 的 511 PR 体量，项目整体向前推进明显。但 298 个待合并 PR 与 335 条新开/活跃 Issue 说明 review/triage 仍是瓶颈。
- **今日关闭的样本 PR**：
  - [#209912](https://github.com/openclaw/openclaw/pull/209912) `fix(ci): keep requested upgrade checks from silently disappearing`：避免发布后升级验证矩阵静默丢检查，提升 release/upgrade 验证可靠性。
  - [#207727](https://github.com/openclaw/openclaw/pull/207727) `test(agents): remove unused private fixture defaults`：测试清理，降低维护成本。
- **今日关闭的重点 Issue**：
  - [#209690](https://github.com/openclaw/openclaw/issues/209690) WhatsApp 405 `client_too_old` 永久下线问题已关闭。
  - [#209350](https://github.com/openclaw/openclaw/issues/209350) Gateway 泄漏 `chrome-devtools-mcp` 子进程树问题已关闭。
  - [#200756](https://github.com/openclaw/openclaw/issues/200756) Windows beta 更新 package-swap 失败已关闭。
  - [#112313](https://github.com/openclaw/openclaw/issues/112313) outbound delivery 死信队列条目永久不可清除问题已关闭。
  - [#192252](https://github.com/openclaw/openclaw/issues/192252) Android 新聊天模型选择延迟已关闭。
- **高信号待合并 PR**：
  - [#209842](https://github.com/openclaw/openclaw/pull/209842) 修复 memory provenance，防止子代理网络来源结果被父代理写成可信记忆，P2/security，已 ready for maintainer look。
  - [#209929](https://github.com/openclaw/openclaw/pull/209929) 处理用户插入自动 follow-up turn 时的回复/失败交付，P2/message-loss。
  - [#209931](https://github.com/openclaw/openclaw/pull/209931) 允许 Doctor 在旧安装目录删除后清理 bundled plugin 安装记录，P2/session-state。
  - [#209923](https://github.com/openclaw/openclaw/pull/209923) 升级 `cross-spawn` 至 7.1.2，修复 Windows batch 文件命令注入风险，P2/security。
  - [#209609](https://github.com/openclaw/openclaw/pull/209609) 缩短 PostgreSQL Gateway 重启时间且不延长 cron deadline，P3。
  - [#208903](https://github.com/openclaw/openclaw/pull/208903) 将 assistant 回复中的 `file:` 链接转为可下载附件，P2/ux。

## 4. 社区热点

> PR 评论数字段缺失，以下以 Issue 评论数与 reactions 为主要热度依据。

| 排名 | 条目 | 热度 | 背后诉求 |
|---|---|---|---|
| 1 | [#204775](https://github.com/openclaw/openclaw/issues/204775) Design: prepared-release updates（state, ownership and plan） | 103 评论 | 更新路径的状态、归属与计划是社区最大焦点；用户与维护者都希望升级可预测、可回滚、可交接。 |
| 2 | [#191944](https://github.com/openclaw/openclaw/issues/191944) macOS `gateway stop` / `stop --force` 失败 | 39 评论 | macOS 服务进程祖先检查失败，影响托管式停止/更新，平台服务管理痛点明显。 |
| 3 | [#192547](https://github.com/openclaw/openclaw/issues/192547) 降低受限 ARM64 主机 Gateway 启动内存 | 30 评论 | 1 GiB 级 cgroup 下启动后 OOM，边缘/低配设备部署诉求强。 |
| 4 | [#200756](https://github.com/openclaw/openclaw/issues/200756) Windows beta.2→beta.4 更新 package-swap 失败 | 23 评论，已关闭 | 更新候选验证通过但包交换/回滚树失败，用户要求升级事务性更强。 |
| 5 | [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL sidecar inode 被替换导致 B-tree 损坏和 SIGKILL | 22 评论，P0 | 生产数据完整性事故，社区高度关注状态库 WAL 生命周期。 |

- **反应较多**：[#209690](https://github.com/openclaw/openclaw/issues/209690) 获 2 个 👍 并已关闭；[#150238](https://github.com/openclaw/openclaw/issues/150238)、[#131768](https://github.com/openclaw/openclaw/issues/131768)、[#158154](https://github.com/openclaw/openclaw/issues/158154)、[#158277](https://github.com/openclaw/openclaw/issues/158277)、[#205456](https://github.com/openclaw/openclaw/issues/205456) 各获 1 个 👍。
- **分析**：热点集中在“升级可控性”和“平台稳定性”，而非单一新功能。说明项目进入复杂部署场景后，发布工程、服务托管与状态存储可靠性已成为社区最核心诉求。

## 5. Bug 与稳定性

| 级别 | 问题 | Fix PR 状态 | 影响 |
|---|---|---|---|
| P0 | [#207162](https://github.com/openclaw/openclaw/issues/207162) Linux ext4 上 `openclaw.sqlite-wal` inode 被替换，导致 B-tree 损坏与 SIGKILL | 标记 `no-new-fix-pr`，需维护者 review | 数据丢失、crash-loop，今日最高风险。 |
| P0 | [#137177](https://github.com/openclaw/openclaw/issues/137177) 内置 `@wecom/wecom-openclaw-plugin@2026.7.2` 无法安装 | `no-new-fix-pr`、needs-info | 插件安装失败，release-blocker 级 UX。 |
| P0 | [#203065](https://github.com/openclaw/openclaw/issues/203065) macOS app-owned bundled Gateway 停留在 2026.11.4，凭据恢复循环 | `fix-shape-clear`/`queueable-fix`，未见明确 fix PR | 应用无法完成服务替换，影响 macOS 升级。 |
| P0 | [#158277](https://github.com/openclaw/openclaw/issues/158277) Apple Watch 上 Talk 报 “Voice changed its remote network address” | `no-new-fix-pr` | 实时语音在 Watch 端不可用。 |
| P1 | [#140010](https://github.com/openclaw/openclaw/issues/140010) Windows sleep/resume 后 UI/WebSocket 重连失败 30–60s+ | `no-new-fix-pr` | 高频移动办公场景体验受损。 |
| P2 | [#192547](https://github.com/openclaw/openclaw/issues/192547) 受限 ARM64 主机 Gateway 启动内存过高 | `no-new-fix-pr` | 低配/边缘部署 OOM。 |
| P1 | [#209349](https://github.com/openclaw/openclaw/issues/209349) Gateway 主线程在 plugin uninstall/reload、Google OAuth 切换时冻结约 19s | `no-new-fix-pr` | 插件与认证路径卡顿。 |
| P1 | [#158154](https://github.com/openclaw/openclaw/issues/158154) Telegram 子代理结果公告 30 分钟后过期未投递 | `no-new-fix-pr` | 消息丢失，topic lane 被阻塞。 |
| P1 | [#206032](https://github.com/openclaw/openclaw/issues/206032) 非法 background result placement marker 阻止既有会话回复 | `no-new-fix-pr` | 会话被卡死，重启无效。 |
| P1 | [#135704](https://github.com/openclaw/openclaw/issues/135704) iMessage `reply_to_guid` 反射绕过 echo cache | 标记 `no-new-fix-pr` 但存在 `linked-pr-open`，需确认可合并性 | 出站反射可能被当作新入站文本。 |
| 已关闭 | [#209690](https://github.com/openclaw/openclaw/issues/209690) WhatsApp 405 `client_too_old` 永久下线 | 已关闭，含 `fix-shape-clear`/`queueable-fix` | 今日关闭的重要消息通道故障。 |

## 6. 功能请求与路线图信号

| 需求 | 信号 | 纳入下一版本判断 |
|---|---|---|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) prepared-release 更新状态、归属与计划 | 103 评论，设计级 Issue | **高关注、路线图级**；更新路径很可能持续进入后续 beta/稳定版。 |
| [#209842](https://github.com/openclaw/openclaw/pull/209842) 子代理结果保留网络 provenance | P2/security，已 ready for maintainer look，closes #209748 | **较高**；安全修复适合进入下一 beta/补丁。 |
| [#209923](https://github.com/openclaw/openclaw/pull/209923) `cross-spawn` 安全升级 | P2/security，waiting on maintainer | **较高**；依赖安全补丁通常优先合入。 |
| [#209039](https://github.com/openclaw/openclaw/pull/209039) 仅在涉及你的会话中通知 agent 回复 | XL、merge-risk message-delivery/security，依赖已合并并 rebase | **中高**；功能价值大但审查面广，可能需更多证明。 |
| [#150238](https://github.com/openclaw/openclaw/issues/150238) Skill Workshop Experience Review 的 context budget/skip policy | `linked-pr-open`、needs-product-decision | **中**；有 PR 信号，但需产品决策。 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) 多个 policy alias 解析到同一模型 | needs-product-decision | **中低**；配置模型诉求明确，但路线图优先级未定。 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) Telegram `sendDice` 支持 | P3、`linked-pr-open` | **低**；有 PR 但优先级较低。 |

## 7. 用户反馈摘要

- **升级/更新可靠性是最大痛点**：用户反复报告更新候选启动失败、candidate-doctor 阻断、package-swap 失败、app-owned Gateway 不替换、凭据恢复循环等问题，涉及 [#200756](https://github.com/openclaw/openclaw/issues/200756)、[#203065](https://github.com/openclaw/openclaw/issues/203065)、[#205430](https://github.com/openclaw/openclaw/issues/205430)、[#205202](https://github.com/openclaw/openclaw/issues/205202)、[#193001](https://github.com/openclaw/openclaw/issues/193001)、[#200224](https://github.com/openclaw/openclaw/issues/200224)。用户诉求是升级事务化、可回滚、状态可解释。
- **平台差异导致稳定性体验不一致**：macOS 停止服务失败 [#191944](https://github.com/openclaw/openclaw/issues/191944)，Windows 睡眠恢复重连 [#140010](https://github.com/openclaw/openclaw/issues/140010)、冷启动挂起 [#140161](https://github.com/openclaw/openclaw/issues/140161)、性能回归 [#171831](https://github.com/openclaw/openclaw/issues/171831)、Norton 拦截 [#139468](https://github.com/openclaw/openclaw/issues/139468)，以及 ARM64 内存 [#192547](https://github.com/openclaw/openclaw/issues/192547)。
- **数据完整性与后台进程泄漏引发高信任风险**：SQLite WAL 损坏 [#207162](https://github.com/openclaw/openclaw/issues/207162)、`chrome-devtools-mcp` 进程树泄漏 [#209350](https://github.com/openclaw/openclaw/issues/209350)、主线程冻结 [#209349](https://github.com/openclaw/openclaw/issues/209349)、文件系统发现忙循环 [#134993](https://github.com/openclaw/openclaw/issues/134993)。这些不是普通 UX 问题，而是生产可用性风险。
- **消息与实时语音投递仍是高敏链路**：Telegram 子代理公告过期 [#158154](https://github.com/openclaw/openclaw/issues/158154)、cron tick 静默丢失 [#139215](https://github.com/openclaw/openclaw/issues/139215)、iMessage echo cache [#135704](https://github.com/openclaw/openclaw/issues/135704)、Android Talk 掉线 [#138272](https://github.com/openclaw/openclaw/issues/138272)/[#131768](https://github.com/openclaw/openclaw/issues/131768)、Watch Talk 失败 [#158277](https://github.com/openclaw/openclaw/issues/158277)。用户场景覆盖 Telegram、WhatsApp、iMessage、Teams、Meet、Android/iOS Watch。
- **记忆 provenance 的可操作性不足**：用户不知道如何重新信任被标记的 `MEMORY.md`/`USER.md`，见 [#205456](https://github.com/openclaw/openclaw/issues/205456)；也有用户认为当前 provenance 会静默丢弃 curated memory，见 [#209164](https://github.com/openclaw/openclaw/issues/209164)。这与 [#209842](https://github.com/openclaw/openclaw/pull/209842) 的修复方向一致。
- **满意度信号**：未见集中正面评价；但大量详细复现、日志和跨版本验证说明核心用户投入度高。维护者关闭 WhatsApp 405、进程泄漏、Windows 更新失败等 Issue，有助于恢复信心。

## 8. 待处理积压

| 条目 | 创建时间 | 状态 | 关注理由 |
|---|---|---|---|
| [#137177](https://github.com/openclaw/openclaw/issues/137177) P0 WeCom 插件无法安装 | 2026-09-03 | OPEN，`no-new-fix-pr`/needs-info | P0 且长期开放，涉及内置插件安装与 release-blocker。 |
| [#158277](https://github.com/openclaw/openclaw/issues/158277) P0 Watch Talk 失败 | 2026-09-25 | OPEN，`no-new-fix-pr` | P0 实时语音不可用，已持续两月余。 |
| [#134993](https://github.com/openclaw/openclaw/issues/134993) P1 Gateway 忙循环占满 CPU | 2026-09-01 | OPEN，`no-new-fix-pr` | 大型 skill/agent fleet 下 CPU 占满，影响长期运行。 |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) P1 Windows 睡眠恢复重连失败 | 2026-09-06 | OPEN，`no-new-fix-pr` | 18 评论，Windows 高频场景，长期未闭环。 |
| [#131768](https://github.com/openclaw/openclaw/issues/131768) P1 Android Talk 工具调用后掉线 | 2026-08-28 | OPEN | 创建最早的高热度语音问题之一。 |
| [#138272](https://github.com/openclaw/openclaw/issues/138272) P1 Android Talk “no live response owner” | 2026-09-04 | OPEN | 跨三个版本复现，消息/语音链路稳定性问题。 |
| [#142116](https://github.com/openclaw/openclaw/issues/142116) P1 restart recovery 卡住 Telegram ingress | 2026-09-08 | OPEN，`no-new-fix-pr` | 重启恢复与消息投递交叉故障。 |
| [#138629](https://github.com/openclaw/openclaw/issues/138629) P1 Codex ACP adapter 将终态失败返回成功 | 2026-09-04 | OPEN，`no-new-fix-pr` | 影响 ACP 客户端错误语义与可靠性。 |
| [#163765](https://github.com/openclaw/openclaw/pull/163765) iOS Tailscale Serve Gateway 登录 | 2026-10-02 | OPEN，needs proof，compatibility/security-boundary | 长期开放的功能 PR，审查风险高，需明确证明与安全边界。 |
| [#195876](https://github.com/openclaw/openclaw/pull/195876) 在 agent roster 外重连共享 provider 凭据 | 2026-11-09 | OPEN，security-review-required | 安全敏感改动，需维护者安全 review 推进。 |

**维护者关注建议**：优先处理 P0 长期开放的 [#137177](https://github.com/openclaw/openclaw/issues/137177)、[#158277](https://github.com/openclaw/openclaw/issues/158277) 与数据完整性 [#207162](https://github.com/openclaw/openclaw/issues/207162)；同时对 [#204775](https://github.com/openclaw/openclaw/issues/204775) 的更新路径设计给出阶段性结论，以降低升级类 Issue 的重复讨论成本。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-01）

> 数据口径：过去 24 小时 GitHub 更新量；“Issue/PR 更新”含新开、活跃、关闭/合并，不等同净新增。DeepSeek Harness 未启用 Issues/PR，以 Discussions 为社区指标。

## 1. 生态全景

个人 AI 助手与自主智能体开源生态已进入“工程化竞赛”阶段：功能补齐不再是唯一主线，升级可靠性、状态存储、多通道消息、成本可观测性与插件安全成为共同战场。头部项目保持 500 级 Issue/PR 日吞吐与高频发布，中型项目则在快速提交与评审瓶颈之间拉扯。生态分化明显：平台型项目追求全栈网关与插件生态，轻量项目聚焦边缘/低资源场景，官方 Harness 类项目仍以社区讨论和生态扩展为主。整体看，竞争焦点正从“能不能跑 Agent”转向“能否长期稳定、可审计、可回滚、可扩展地运行”。

## 2. 各项目活跃度对比

| 项目 | 24h Issues 更新 | 24h PR 更新 | 24h Release | 健康度评估 |
|---|---:|---:|---:|---|
| **OpenClaw** | 500（活跃 335 / 关闭 165） | 500（待合并 298 / 合并关闭 202） | 2（含 v2026.11.13、beta.3） | 高活跃、发布吞吐强；积压与升级/数据完整性风险高 |
| **Zeroclaw** | 40（活跃 33 / 关闭 7） | 50（待合并 48 / 合并关闭 2） | 0 | 社区提交强、合并瓶颈突出；P1 计费/MCP 连接风险 |
| **PicoClaw** | 0（零新增零关闭） | 5（待合并 2 / 合并关闭 3） | 0 | 低噪声维护期；评审吞吐不足、stale PR 风险 |
| **QwenPaw** | 4（活跃 3 / 关闭 1） | 41（待合并 26 / 合并关闭 15） | 0 | 良好偏警示；通道 P0 无 assignee、待合并队列偏高 |
| **Hermes Agent** | 500（活跃 273 / 关闭 227） | 500（待合并 342 / 合并关闭 158） | 2 canary | 高活跃、清理中；待合并池大于合并吞吐，性能/安全积压 |
| **AstrBot** | 18（活跃 12 / 关闭 6） | 101（待合并 58 / 合并关闭 43） | 0（未提及） | 良好；报告—修复闭环快，schema/provider 边界风险待消化 |
| **DeepSeek Harness** | Discussions 115 | 未启用 PR | 0 | 社区热、官方交付静默；高严重度稳定性问题无 Release 修复 |

**简评：** OpenClaw 与 Hermes 处于 500 级日吞吐第一层；AstrBot 以 101 PR、43 合并/关闭展现较高闭环效率；Zeroclaw 提交快但仅 2 条合并/关闭，评审瓶颈最明显；PicoClaw 处于存量维护；DeepSeek Harness 是“讨论活跃、交付静默”的特殊形态。

## 3. OpenClaw 在生态中的定位

**优势：规模与发布工程领先。** OpenClaw 单日 Issues/PR 各更新 500 条，发布 2 个版本；其中 v2026.11.13 含 706 commits、511 PR、54 contributors，发布体量显著高于同批项目。其优势不只是功能广度，而是已形成 Gateway、通道、插件、Agent、发布验证与 beta 通道的完整工程闭环。

**技术路线差异：平台型 Gateway 架构。** OpenClaw 以 Gateway 为核心，强调多通道接入、服务托管、插件/技能、崩溃安全模式、webhook 投递和会话隔离。与 Hermes 偏桌面/多 profile/凭证池、AstrBot 偏聊天机器人/RAG/多适配器、Zeroclaw 偏 v1.0 registry/Goal/ACP 重构相比，OpenClaw 更像“个人 Agent 操作系统/网关基础设施”。

**社区规模对比：领先约一个数量级。** OpenClaw 24h PR 更新 500，Zeroclaw 50、QwenPaw 41、AstrBot 101；OpenClaw 单版本贡献者 54 人，发布吞吐和贡献者密度均处头部。但其复杂部署也带来更高风险：更新路径设计 #204775 达 103 评论，SQLite WAL 损坏 #207162 为 P0，macOS/Windows/ARM64 平台问题持续。

**定位判断：** OpenClaw 是生态中的“核心参照/平台型领跑者”，功能覆盖和社区规模最强；代价是升级可靠性、平台一致性和数据完整性治理压力最大。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **升级/发布可靠性** | OpenClaw、Hermes、QwenPaw、AstrBot、PicoClaw | OpenClaw 更新路径与 package-swap；Hermes update/restart 状态机卡住；QwenPaw Windows 桌面验证阻塞；AstrBot 降级后 WebChat 500 且无 schema 提示；PicoClaw 长期 PR/stale 需闭环 |
| **成本与 usage 可观测性** | Zeroclaw、Hermes、QwenPaw | Zeroclaw OpenRouter $0.00、classifier usage 丢失；Hermes 凭证池轮换与回退计费不透明；QwenPaw 超大历史图片反复重发推高 token 成本 |
| **多通道消息投递与重连** | OpenClaw、Zeroclaw、QwenPaw、Hermes、AstrBot | OpenClaw Telegram/WhatsApp/iMessage/Talk 投递；Zeroclaw MCP 连接中毒、SimpleX；QwenPaw 飞书长连接失联；Hermes WhatsApp/Telegram 超时；AstrBot OneBot 误判 |
| **插件/工具安全与生命周期** | OpenClaw、Zeroclaw、AstrBot、Hermes、PicoClaw | OpenClaw memory provenance、进程泄漏；Zeroclaw 插件 CLI/runtime 状态不一致、stdio 环境泄漏；AstrBot 权限白名单绕过；Hermes 密钥脱敏误伤；PicoClaw 通道反馈生命周期 |
| **记忆/上下文连续性** | OpenClaw、Zeroclaw、Hermes、QwenPaw、DeepSeek Harness | OpenClaw provenance 可操作性；Zeroclaw Core 冲突误隐藏记忆；Hermes 压缩后 doc-chain 溯源 RFC；QwenPaw 长会话图片历史；DeepSeek 1GB 会话 OOM |
| **跨平台一致性** | OpenClaw、QwenPaw、Hermes、AstrBot、DeepSeek Harness | macOS/Windows/ARM64；Windows 桌面/SQLite 路径；Windows DACL/WinError 5；Windows CI 超时；Windows 沙箱 Low 完整性标签 |
| **移动/语音/国际化** | OpenClaw、Zeroclaw、DeepSeek Harness、PicoClaw | OpenClaw Watch/Android Talk；Zeroclaw realtime voice-host；DeepSeek 移动端与 RTL/俄语；PicoClaw 巴西葡语 i18n |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 Agent 网关、多通道、插件/技能、服务托管 | 高级用户、自托管/企业、复杂部署者 | Gateway 为核心，强调 crash-loop safe mode、webhook、Claude fork/compaction、跨平台服务 |
| **Zeroclaw** | v1.0 前架构重构：provider/model registry、Goal V1、ACP/WebChat、MCP | 开发者、平台集成者 | 重规范化注册表与执行控制，PR 多为 XL 堆叠，评审集成是主瓶颈 |
| **PicoClaw** | 轻量通道/工具反馈、低维护成本 | 边缘/硬件/轻量部署用户 | 偏轻量运行时，当前以存量修复与积压清理为主 |
| **QwenPaw** | AgentScope 生态、飞书/Console、桌面端、插件 SDK | 中文/企业通道用户、AgentScope 开发者 | 通道稳定性与 Windows 桌面转正并行，插件 SDK 可贡献性较好 |
| **Hermes Agent** | 多 profile、凭证池、桌面/Kanban、provider 兼容 | 企业多租户、VPS/桌面重度用户 | 桌面 + canary 快速迭代，salvage 清理历史 PR，安全脱敏与认证诊断活跃 |
| **AstrBot** | 聊天机器人平台、多适配器、插件市场、RAG/知识库 | 社区机器人开发者、私有化部署者 | WebUI + 适配器 + 插件生态，报告—修复闭环快，RAG/Provider 路径复杂 |
| **DeepSeek Harness** | 官方模型配套 Harness、Docker/桌面、插件控制面 | DeepSeek 生态开发者、自托管用户 | 未启用 Issues/PR，Releases 驱动交付，社区 Discussions 承担反馈与生态扩展 |

## 6. 社区热度与成熟度

**第一层：500 级高吞吐快速迭代。** OpenClaw、Hermes。二者均出现“合并/关闭量高、待合并池更高”的特征：OpenClaw 待合并 298，Hermes 待合并 342。说明社区供给旺盛，但 review 带宽是共同瓶颈。OpenClaw 发布工程更成熟；Hermes 处于 salvage 清理与 canary 高频出包阶段。

**第二层：40–100 PR 的架构/质量并行期。** AstrBot、Zeroclaw、QwenPaw。AstrBot 闭环最好，43 条合并/关闭；Zeroclaw 提交快但仅 2 条合并/关闭，处于 v1.0 前架构集成前夜；QwenPaw 15 条合并/关闭，处于 beta 收敛与 Windows/通道修复期。

**第三层：低噪声维护/生态培育。** PicoClaw 进入存量清理，评审吞吐与 stale 治理是主要风险；DeepSeek Harness 社区讨论热但无 Release，高严重度 OOM、TEMP 泄漏、Windows 沙箱问题缺少官方修复落地。

**成熟度判断：** OpenClaw 发布工程最成熟但系统复杂度最高；AstrBot 维护闭环较健康；QwenPaw 处于质量巩固；Zeroclaw 处于重构前夜；Hermes 高活跃但积压重；PicoClaw 需补评审 SLA；DeepSeek Harness 仍需建立官方问题闭环。

## 7. 值得关注的趋势信号

1. **“可升级性”成为 Agent 平台的核心竞争力。** 多项目痛点集中在更新失败、回滚、schema 迁移、重启状态机。开发者应将事务化更新、down-migration、健康检查与回滚设计前置，而非发版后补。

2. **成本治理从后台报表变成产品能力。** 多 provider、回退路由、图片/长上下文使 token 成本不可控。建议默认提供 usage 归因、provider 级成本、回退计费提示和异常重发审计。

3. **多通道可靠性需要统一生命周期契约。** 飞书、Telegram、WhatsApp、MCP、WebSocket 反复出现重连、限流、死信、孤儿反馈。通道层应统一心跳、重连、限流、消息终态与审计日志，避免各通道打补丁。

4. **插件/工具安全边界是生态扩张的前提。** 密钥脱敏、provenance、权限白名单、stdio 环境隔离、沙箱完整性标签成为高频问题。插件 API 应默认最小权限、可审计、可回滚。

5. **记忆与上下文压缩需要“可解释的持久化”。** 大会话 OOM、记忆冲突、压缩后溯源丢失表明：上下文管理不能只做截断，需设计分层记忆、来源标记、压缩审计与恢复策略。

6. **跨平台一致性决定企业采纳上限。** Windows/macOS/ARM64/移动端问题在多个项目高频出现。技术决策者应将 Windows 桌面、服务托管、权限模型和 CI 跨平台验证纳入发布门槛。

7. **评审吞吐正在成为开源项目健康度的硬指标。** Zeroclaw 48 待合并、PicoClaw 8.5 个月 PR、QwenPaw 76 天 XXXL PR、Hermes 342 待合并，均说明“提交热”不等于“交付快”。建议采用主题批量评审、首个响应 SLA、大 PR 拆分与 stale 前明确结论机制。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-01）

> 数据窗口：过去 24 小时。今日 Issues 更新 40 条（新开/活跃 33，关闭 7）；PR 更新 50 条（待合并 48，已合并/关闭 2）；新版本 0 个。

## 1. 今日速览

- 项目活跃度维持高位：24 小时内 40 条 Issue、50 条 PR 更新，但 PR 合并/关闭仅 2 条，**review/merge 吞吐明显低于社区提交速度**。
- 讨论焦点集中在**成本与 usage 可观测性、技能学习循环覆盖、插件加载状态一致性、MCP 连接恢复、记忆冲突**。
- 仍有多个 P1/high-risk Bug 开放，其中 [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) 的 OpenRouter 计费为 $0、[#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) 的 MCP 连接永久中毒、[#10782](https://github.com/zeroclaw-labs/zeroclaw/issues/10782) 的 classifier usage 丢失，直接影响生产可信度。
- 正向信号是安全 Issue [#9883](https://github.com/zeroclaw-labs/zeroclaw/issues/9883) 已关闭，cron 更新 Bug [#12228](https://github.com/zeroclaw-labs/zeroclaw/issues/12228) 也已关闭。
- 整体健康度评估：**社区参与强、维护积压高、合并瓶颈突出**；项目功能演进主要卡在大型堆叠 PR 的评审与集成阶段。

## 2. 版本发布

无新版本发布（0 个），本节省略详细更新说明。

## 3. 项目进展

今日已合并/关闭 PR 共 2 条，展示数据中可见：

- [#12406](https://github.com/zeroclaw-labs/zeroclaw/pull/12406) `feat(tools): add Parallel as an opt-in web search provider` — 状态为 **CLOSED**。该 PR 为内置 `web_search_tool` 增加 Parallel 可选搜索 provider，通过 `[web_search] search_provider = "parallel"` 启用。注意：展示状态为 CLOSED，是否实际合并需以仓库记录为准。
- 已关闭 Issue [#9883](https://github.com/zeroclaw-labs/zeroclaw/issues/9883) — 修复入站 WebP 转换在共享图片校验器前无界解码的安全问题，属于安全加固进展。
- 已关闭 Issue [#12228](https://github.com/zeroclaw-labs/zeroclaw/issues/12228) — `cron update --agent` 报告成功但未重新分配 agent 的 Bug。

待合并队列显示多个大型功能线正在推进，但尚未合并：

- Goal V1 系列：[#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)、[#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883)、[#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)。
- Canonical provider/model registry：[#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450)、[#12452](https://github.com/zeroclaw-labs/zeroclaw/pull/12452)、[#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453)。
- ACP/WebChat 迁移：[#12652](https://github.com/zeroclaw-labs/zeroclaw/pull/12652)、[#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654)。
- 新通道能力：[#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) SimpleX messaging/voice notes/encrypted calls。

**进展评价**：今日实际合并吞吐低，但待合并 PR 覆盖 v1.0 前关键架构方向。项目“向前迈进”更多体现为评审管线中的集成准备，而非已落地功能。

## 4. 社区热点

### 高评论 Issues

| 条目 | 评论 | 诉求分析 |
|---|---:|---|
| [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) OpenRouter spend shows $0.00 and all tokens classified "free tok" | 7 | 计费与 usage 摄入链路失效，Dashboard 成本完全不可信；影响多 provider 成本治理。 |
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) Skill review/creation never run for channel、webhook、gateway turns | 7 | 技能学习循环只在 CLI/cron 生效，Matrix/webhook/Web UI 用户无法触发技能改进，功能覆盖不一致。 |
| [#11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336) `plugin info/list --verify` 报告 loads，但 runtime 拒绝注册 | 6 | CLI 校验与 runtime 注册状态不一致，插件可“假加载”，导致模型看不到工具。 |
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) Realtime voice-host channel | 6 | 期望 backend-agnostic WebSocket voice host，ZeroClaw 作为 agent/RAG/MCP 大脑；长期 parking-lot。 |
| [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) MCP connection permanently poisoned by one failed recovery | 5 | MCP HTTP/SSE 短暂不可达后恢复机制过弱，直接阻塞工作流。 |
| [#11655](https://github.com/zeroclaw-labs/zeroclaw/issues/11655) Core conflict supersede hides unrelated memories | 5 | 默认无向量分数时，记忆冲突处理会误隐藏无关 Core 记忆，影响记忆可靠性。 |

### PR 热点

展示数据未提供 PR 评论数（`undefined`），无法按评论排序。从标签与规模看，重点集中在：

- Goal V1 堆叠 PR：[#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)–[#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)。
- Provider/model registry 重构：[#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450)、[#12452](https://github.com/zeroclaw-labs/zeroclaw/pull/12452)、[#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453)。
- ACP/WebChat cutover：[#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654)。
- Anthropic adaptive-thinking 适配：[#10611](https://github.com/zeroclaw-labs/zeroclaw/pull/10611)。

背后诉求是：在 v1.0 前完成 **provider/model 规范化、Goal 执行控制、ACP 会话迁移、通道扩展**，同时解决计费和安全长尾问题。

## 5. Bug 与稳定性

今日未报告明确崩溃；问题以 S2 degraded behavior 和 workflow blocked 为主。按严重程度：

| 严重度 | 问题 | 影响 | 可见 fix PR |
|---|---|---|---|
| P1/high | [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) OpenRouter spend $0.00，tokens 全归类 free | 成本统计与配额治理失真 | 展示 PR 中未见直接修复 |
| S1/P1 | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) MCP 一次恢复失败后连接永久中毒 | 工具调用工作流阻塞 | 未见直接修复；#12878 为 MCP stdio 环境隔离，非该恢复逻辑 |
| P1 | [#10782](https://github.com/zeroclaw-labs/zeroclaw/issues/10782) channel reply-intent precheck 丢弃 LLM usage | classifier 成本/配额从未记录 | 未见直接修复 |
| P1/已关闭 | [#9883](https://github.com/zeroclaw-labs/zeroclaw/issues/9883) WebP 无界解码在共享校验器前运行 | 安全风险 | 已关闭 |
| S2 | [#11771](https://github.com/zeroclaw-labs/zeroclaw/issues/11771) bootstrap 文件 cap 在 gateway 与 channel/agent-loop 不一致 | prompt 行为不一致 | 未见直接修复 |
| S2 | [#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815) 外部停止 turn 时 tool loop 丢弃 model call usage | 成本漏记 | 未见直接修复 |
| S2 | [#12665](https://github.com/zeroclaw-labs/zeroclaw/issues/12665) 恢复的 tool result 缺少 name，Groq replay 失败 | provider replay 失败 | 未见直接修复 |
| S2 | [#12606](https://github.com/zeroclaw-labs/zeroclaw/issues/12606) `a2a.client.peers` 无法通过 config set/patch 设置，前缀错误 | 配置面失效 | 未见直接修复 |
| S2 | [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655) autonomous skill creation 从不触发 | 技能自动创建失效 | 未见直接修复 |
| S2 | [#12569](https://github.com/zeroclaw-labs/zeroclaw/issues/12569) 插件名与内置工具名冲突时 CLI 报告加载但 runtime 拒绝 | 工具不可见 | 未见直接修复 |
| S2 | [#11655](https://github.com/zeroclaw-labs/zeroclaw/issues/11655) 默认无 vector score 时 Core conflict 误隐藏记忆 | 记忆召回质量下降 | 未见直接修复 |
| S3 | [#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661) Dashboard “Generate” pairing-code 始终 403 | 登录体验受阻 | 未见直接修复 |
| S3 | [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660) Agent cards “this month” 实为 all-time spend | 成本展示误导 | 相关显示修复见 [#12639](https://github.com/zeroclaw-labs/zeroclaw/pull/12639)，但非完整口径修复 |

**稳定性判断**：计费/usage 链路问题呈集群出现（#11204、#10782、#12815、#12660），是当前最值得优先收敛的系统性风险。

## 6. 功能请求与路线图信号

| 需求 | 链接 | 路线图信号 |
|---|---|---|
| Roadmap to v1.0.0 tracker | [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | 明确发布顺序与目标日期，是判断下一版本范围的核心入口。 |
| Realtime voice-host channel | [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | 长期 parking-lot，需求明确但实现复杂，短期进入下一版本概率较低。 |
| Web managed document upload | [#12181](https://github.com/zeroclaw-labs/zeroclaw/issues/12181) | #9488 Phase 2 Web slice，若 Web/ACP 迁移推进，可能进入后续版本。 |
| Honor Retry-After for provider 429 | [#11768](https://github.com/zeroclaw-labs/zeroclaw/issues/11768) | provider reliability 长尾，和现有 reliable provider 工作方向一致。 |
| MITM egress proxy RFC | [#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001) | 安全架构 RFC，属于中长期能力。 |
| WASM observer lifecycle callbacks | [#10574](https://github.com/zeroclaw-labs/zeroclaw/issues/10574) | icebox，短期信号弱。 |
| ask_user over gateway WebSocket | [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) | accepted + parking-lot，和 gateway/Web 交互完善相关。 |
| shell/script 工具无 shell 运行以支持自由文本参数 | [#12625](https://github.com/zeroclaw-labs/zeroclaw/issues/12625) | skills 工具安全与参数传递改进，可能作为中小型修复进入后续版本。 |

**可能纳入下一版本的重点**：ACP/WebChat cutover（[#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654)）、canonical provider/model registry（[#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450) 系列）、Goal V1（[#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) 系列）和 SimpleX 通道（[#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)）若完成评审，最可能成为 v1.0 前的主线进展。

## 7. 用户反馈摘要

- **成本统计不可信**：OpenRouter 显示 $0.00、tokens 全归 free；reply-intent classifier 的真实计费调用被丢弃；外部停止 turn 时 usage 漏记；Agent cards 的“本月”实为全时。用户需要的是可审计、可归因的 provider 成本。
- **技能学习循环覆盖不全**：`skill_improvement`/`skill_creation` 开启后只在 CLI/cron 生效，Matrix、webhook、gateway Web UI 不触发；另有 autonomous skill creation 完全不生效。
- **插件状态一致性差**：CLI 的 `plugin info/list --verify` 与 runtime 注册结果不一致；内置工具名保留会导致“安装成功但模型不可见”；缺少 `config_schema` 时配置值处理也不一致。
- **MCP 与连接恢复脆弱**：一次失败恢复即可永久毒化 MCP 连接；stdio MCP 还会继承 daemon 全环境变量，暴露 provider key、channel token、审计签名 key 等。已有 PR [#12878](https://github.com/zeroclaw-labs/zeroclaw/pull/12878) 尝试收紧 stdio 环境继承。
- **记忆与时间处理问题**：默认 `embedding_provider = "none"` 时 Core conflict 会误隐藏无关记忆；SQLite recall/retention 以文本比较时间，跨时区/DST 会误删或误留。相关修复 PR：[#12720](https://github.com/zeroclaw-labs/zeroclaw/pull/12720)、[#12859](https://github.com/zeroclaw-labs/zeroclaw/pull/12859)。
- **配置与上手体验长尾**：bootstrap 文件 cap 不一致、`a2a.client.peers` 前缀错误、Dashboard pairing-code 403、Quickstart 对 Lark/Feishu、QQ、DingTalk、WeCom、Matrix 等通道未收集必需凭证。已有 [#12865](https://github.com/zeroclaw-labs/zeroclaw/pull/12865)、[#12868](https://github.com/zeroclaw-labs/zeroclaw/pull/12868) 等 quickstart 修复待合并。
- **典型使用场景**：OpenRouter 多模型成本治理、Matrix/webhook/gateway Web UI 多通道 agent、MCP stdio 工具集成、ACP Dashboard 会话迁移、Lark/飞书/QQ/钉钉/企微/Matrix 企业通道。
- **满意/不满意**：满意点是安全 Issue 关闭、quickstart/memory/SOP/MCP 环境隔离修复已进入 PR；不满意集中在计费可观测性、CLI/runtime 状态不一致、配置长尾和大型 PR 合并缓慢。

## 8. 待处理积压

### 长期 Issue

| 条目 | 创建/状态 | 风险 |
|---|---|---|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) Realtime voice-host channel | 2026-06-18，parking-lot，6 评论 | 需求明确但长期未排期，影响语音场景规划。 |
| [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) ask_user over gateway WebSocket | 2026-06-16，accepted + parking-lot | Gateway Web 交互能力缺口。 |
| [#10574](https://github.com/zeroclaw-labs/zeroclaw/issues/10574) WASM observer lifecycle callbacks | 2026-09-03，icebox | 插件/观察者架构长期能力。 |
| [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) MCP 连接永久中毒 | 2026-09-12，P1，in-progress | S1 工作流阻塞，应优先跟进。 |
| [#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) channel provenance through runtime admission | 2026-09-15，follow-up | 安全与架构基础能力。 |
| [#11012](https://github.com/zeroclaw-labs/zeroclaw/issues/11012) Runtime ingress/adapter migration tracker | 2026-09-20，tracker | 影响多通道统一接入。 |
| [#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001) MITM egress proxy RFC | 2026-10-23，RFC | 安全模型重要演进，仍待决策。 |

### 长期/大型 PR

- [#10611](https://github.com/zeroclaw-labs/zeroclaw/pull/10611) Anthropic/Bedrock adaptive-thinking 适配，自 2026-09-04 起。
- [#11621](https://github.com/zeroclaw-labs/zeroclaw/pull/11621) ZeroCode mid-turn steering，自 2026-10-08 起。
- [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)、[#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883)、[#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) Goal V1 5/12–7/12，自 2026-10-19 起。
- [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) SimpleX messaging/voice/calls，自 2026-11-09 起。
- [#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450)、[#12452](https://github.com/zeroclaw-labs/zeroclaw/pull/12452)、[#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453) canonical registry 系列，自 2026-11-15 起。

**维护者关注建议**：当前最大健康度风险不是社区活跃度，而是 **48 条待合并 PR 与多个 P1 计费/连接 Bug 并存**。建议优先明确 P1 Bug 的 owner 与修复 PR，同时对 Goal V1、registry、ACP 等 XL 堆叠 PR 给出分批合并或关闭重提策略，避免评审队列继续膨胀。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**报告日期：2026-12-01** ｜ 数据窗口：2026-11-30 ~ 2026-12-01（过去 24 小时）
**仓库：** [github.com/sipeed/picoclaw](https://github.com/sipeed/picoclaw)

---

## 1. 今日速览

1. 项目今日处于**低噪声、高维护密度**状态：Issues 零新增零关闭，PR 侧有 5 条更新（3 条关闭/合并、2 条待合并），无新版本发布。
2. 工作重心明显偏向**存量清理与稳定性修复**，而非新功能交付——3 条关闭 PR 中有 2 条属于缺陷修复（WebSocket 鉴权、通道反馈动画），1 条为跨 PR 合并的积压清理。
3. 出现一个**值得警惕的共性缺陷簇**：`#3353` 与 `#3482` 均指向"工具反馈动画未正确终止"，其中 `#3482` 记录了单条进度消息被持续编辑近 9 小时的实测影响，属于跨通道（Telegram 等）的系统性问题。
4. 社区侧新增两条待合并 PR：`#3478`（巴西葡萄牙语 i18n 修正）与 `#3482`（Telegram 反馈与限流修复），均由外部贡献者提交，说明**外部贡献通道仍然通畅**。
5. 综合健康度评估：**中等偏健康**。维护响应链路活跃，但积压 PR 的存续时间过长（`#1546` 创建于 2026-03-14，滞留约 8.5 个月）暴露出**评审吞吐能力不足**的结构性风险。

> ⚠️ 数据说明：本次数据中所有 PR 的 `评论数` 字段均为 `undefined`、`👍` 均为 0，且 Issues 数据为空。因此第 4、7 节无法基于评论量与反应数做量化排序，相关分析改为基于 PR 摘要、跨引用关系与时间戳推断，结论置信度相应下调。

---

## 2. 版本发布

**无新版本发布**，今日无 Release 记录。因此不涉及更新内容、破坏性变更与迁移注意事项。

需注意：本次更新涉及的 3 条已关闭 PR（`#1546`、`#2363`、`#3353`）是否已进入任何发布分支，从所给数据中无法判定，建议维护者在下次发版说明中明确 changelog 归属。

---

## 3. 项目进展

今日 **3 条 PR 关闭/合并**，推进方向集中在"修 bug"与"清积压"两条线：

| PR | 状态 | 推进内容 | 价值评估 |
|---|---|---|---|
| [#2363](https://github.com/sipeed/picoclaw/pull/2363) | CLOSED | 修复 WebSocket 鉴权并统一 header 大小写规范（关联 issue [#2354](https://github.com/sipeed/picoclaw/issues/2354)） | **高**。鉴权类缺陷属安全与连通性关键路径；header 大小写标准化可消除一类隐蔽的兼容性回归 |
| [#3353](https://github.com/sipeed/picoclaw/pull/3353) | CLOSED（标记 `[stale]`） | 为工具反馈动画设置上界，避免生命周期清理遗漏导致消息被无限编辑；对齐 Telegram typing feedback 已有的 5 分钟上限，并在首次编辑失败后立即停止 | **中高**。直接抑制资源泄漏与平台限流风险 |
| [#1546](https://github.com/sipeed/picoclaw/pull/1546) | CLOSED | 批量合并 #1480、#1479、#1478、#1473、#1467 五个开放 PR 的修复 | **中**。属于积压疏通，但"打包合并"方式会削弱变更可追溯性，且暗示单个 PR 评审链路长期失效 |

**整体推进量判断：** 今日为**维护型推进日**，无新增能力面。项目在稳定性维度前进约一小步；`#1546` 一次性消化 5 个积压 PR，短期降低了待处理队列，但属于"补偿性操作"而非流程改善。

---

## 4. 社区热点

> 受限于评论数与反应数缺失，本节按"跨引用密度 + 影响面描述具体度 + 时间新鲜度"综合排序。

**① [#3482 fix(telegram): stop orphaned feedback and honor flood cooldowns](https://github.com/sipeed/picoclaw/pull/3482)** — 今日新建即更新，最新鲜的讨论焦点
作者 @alanbulan 报告了**可直接复现的严重现象**："一个已完成的定时任务让进度消息被持续编辑了近 9 小时"，同时指出多个独立发送方无视 Telegram 的 flood-control 截止时间。这是今日摘要中**影响描述最具体、用户可感知度最高**的一条。
**背后诉求：** 用户对"任务已完成但 UI 仍在动"的失控感极为敏感；更深层诉求是希望通道层具备**统一的生命周期与限流契约**，而非各通道各自打补丁。

**② [#3478 fix(i18n): translate device code labels into Brazilian Portuguese](https://github.com/sipeed/picoclaw/pull/3478)** — 待合并的社区共建信号
修正 OpenAI 登录流程中 4 处残留英文的设备码文案（含操作项与对话框标签），使 "código do dispositivo" 用法保持一致。
**背后诉求：** 巴西葡语用户正在真实使用 OpenAI 登录链路；i18n 缺口集中在**认证/登录等高频路径**，说明本地化测试覆盖不足。

**③ [#2363](https://github.com/sipeed/picoclaw/pull/2363)** — 高价值但讨论已收敛
WebSocket 鉴权 + header 大小写标准化，关联 issue #2354。标注为 "Mostly AI-generated (AI draft, Human verified/modified)"，是观察项目 **AI 辅助贡献治理**的一个样本。

---

## 5. Bug 与稳定性

按严重程度排列（今日无 Issues 报告，以下缺陷均来自 PR 描述）：

**🔴 严重 — Telegram 反馈消息孤儿化（近 9 小时持续编辑）**
- 来源：[#3482](https://github.com/sipeed/picoclaw/pull/3482)
- 现象：已完成的 turn 的 tool-feedback 动画继续编辑 Telegram 消息；定时任务场景下实测持续近 9 小时。
- 次生风险：独立发送方忽略 flood-control 截止时间 → 触发平台限流甚至封禁。
- **Fix PR 状态：已有（#3482，OPEN，待合并）** ✅

**🟠 中高 — 工具反馈动画无上界（跨通道通用）**
- 来源：[#3353](https://github.com/sipeed/picoclaw/pull/3353)
- 现象：生命周期清理被遗漏时，动画会无限编辑通道消息；首次编辑报错后仍重复重试。
- 该 PR 以 5 分钟上限 + 首错即停作为兜底，与 Telegram typing feedback 的既有上限对齐。
- **Fix PR 状态：已关闭（标记 `[stale]`）** ⚠️ —— 需维护者确认是"已合并"还是"因过期被关"，若为后者则问题仍存活。

**🟠 中高 — WebSocket 鉴权失败 / header 大小写不一致**
- 来源：[#2363](https://github.com/sipeed/picoclaw/pull/2363)，关联 [#2354](https://github.com/sipeed/picoclaw/issues/2354)
- 影响：通道连接建立失败，属可用性关键路径；header 大小写敏感性可能导致部分客户端/代理下静默失败。
- **Fix PR 状态：已关闭** ✅

**🟡 低 — 巴西葡语 UI 文案未本地化（4 处）**
- 来源：[#3478](https://github.com/sipeed/picoclaw/pull/3478)
- 影响：纯展示层，不影响功能；但出现在登录关键路径，影响信任感。
- **Fix PR 状态：已有（#3478，OPEN）** ✅

**⚠️ 回归风险提示：** `#3353`（动画加界）与 `#3482`（终止孤儿反馈 + 限流）修改同一代码域。若两者独立合入，存在语义重叠与合并冲突风险，建议**合并评审并统一为一次通道生命周期改造**。

---

## 6. 功能请求与路线图信号

今日无 Issues 形式的功能请求。从 PR 摘要可提取三条**隐性路线图信号**：

| 信号 | 依据 | 纳入下一版本的可能性 |
|---|---|---|
| **通道层统一的生命周期 / 限流抽象** | #3353 与 #3482 从两个角度修同一问题（动画未终止 + 无视 flood cooldown） | **较高**。重复修复同一根因，是抽象层缺失的典型征兆，建议提为正式 roadmap 项 |
| **i18n 工程化与本地化 QA 流程** | #3478 修正登录路径残留英文；说明缺少"文案键覆盖率"类校验 | **中等**。单点修复成本低，但建立流程需维护者投入 |
| **AI 生成代码的合入规范** | #2363 明确标注 "Mostly AI-generated (AI draft, Human verified/modified)" | **中等**。项目已在使用该分类标签，可能演化为 CONTRIBUTING 中的强制声明项 |

**建议：** 若下一版本以稳定性为主题，`#3482` 应作为必入项；`#3478` 属低风险、可随时搭车合入。

---

## 7. 用户反馈摘要

> 本次数据不含任何 Issue 评论，无法直接提炼用户原声。以下为从 PR 描述反推的**贡献者/用户痛点**，非严格意义上的用户反馈。

- **痛点一：任务完成状态与 UI 反馈不一致。** `#3482` 的核心不满不是"动画存在"，而是"任务早已结束，界面还在动"——这是**状态可信度**问题，而非美观问题。使用场景为**定时/后台任务**，即用户不在场时缺陷会持续累积。
- **痛点二：长时间运行下的资源与配额消耗。** 近 9 小时的持续编辑意味着大量无效 API 调用，直接换算为 Telegram 限流额度消耗。
- **痛点三：非英语用户在认证路径上的割裂体验。** `#3478` 显示巴西葡语用户已在真实使用 OpenAI 登录，但界面中英混杂。
- **满意度侧写（推断）：** 外部贡献者持续提交结构完整、带 `Type of Change` 勾选与关联 Issue 的 PR，说明**贡献者模板与项目规范运作良好**，社区对项目的投入意愿为正。
- **不满意侧写（推断）：** `#1546` 需以"打包合并 5 个 PR"的方式疏通，`#3353` 被打上 `[stale]` 后关闭——这两点共同指向**评审等待时间过长**，是外部贡献者流失的主要风险源。

---

## 8. 待处理积压

**🔴 高优先级关注**

1. **[#3482](https://github.com/sipeed/picoclaw/pull/3482)（OPEN，2026-11-30 创建）** —— 虽是今日新建，但修复的是唯一被量化验证的严重线上问题（9 小时孤儿编辑）。**建议 48 小时内给出首次评审意见**，避免重演 #3353 的 stale 命运。

2. **[#1546](https://github.com/sipeed/picoclaw/pull/1546)（创建 2026-03-14，滞留约 8.5 个月）** —— 该 PR 本身是积压的"症状"。真正的积压对象是其打包的 #1480、#1479、#1478、#1473、#1467 五个原 PR。**建议维护者核查这 5 项修复是否已随 #1546 完整落地**，否则存在修复静默丢失的风险。

3. **[#3353](https://github.com/sipeed/picoclaw/pull/3353)（创建 2026-08-31，关闭时标记 `[stale]`，存续 3 个月）** —— 需明确关闭性质：
   - 若为已合并 → 应确认修复进入发布分支，并关闭 #3482 中的重复部分；
   - 若为过期关闭 → **该缺陷仍处于未修复状态**，且今日 #3482 已再次踩中同一问题，应重新开启或由 #3482 吸收。

**🟡 流程性积压（非单一 PR，但值得提级）**

4. **评审吞吐能力**：今日 5 条 PR 中，2 条为待合并状态且均来自外部贡献者（@jepharaujo、@alanbulan）。结合 #1546 的 8.5 个月滞留与 #3353 的 stale 关闭，建议引入**首个响应 SLA（如 7 天内首次评审）** 与 **stale 前必须给出明确结论**的规则。
5. **数据可观测性缺口**：本次数据中评论数全为 `undefined`，导致社区活跃度与讨论热度无法量化。建议维护者检查数据采集管道，否则"社区健康度"将长期只能靠推断。

---

## 附：今日健康度记分卡

| 维度 | 评级 | 依据 |
|---|---|---|
| 交付活跃度 | 🟡 中 | 5 条 PR 更新，但 0 新版本、0 新 Issue |
| 缺陷响应速度 | 🟢 良 | 严重问题当日即有 fix PR（#3482） |
| 积压治理 | 🔴 待改善 | 8.5 个月滞留 PR、stale 关闭未闭环 |
| 社区参与 | 🟢 良 | 2 条外部贡献者 PR 同日活跃 |
| 数据可信度 | 🟡 中 | 评论/反应数缺失，Issue 面无数据 |

**一句话结论：** 今日 PicoClaw 在"修对的问题"上表现合格，`#3482` 的当日提交是亮点；但 `#1546` 与 `#3353` 揭示的**评审链路长期低吞吐**，是本项目当前最需要治理的系统性风险，优先级高于任何单个功能项。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报
**日期：2026-12-01（UTC）** ｜ 数据源：GitHub 仓库 agentscope-ai/QwenPaw

---

## 1. 今日速览

- 项目今日维持**高强度迭代**：过去 24 小时 PR 更新 41 条（待合并 26 / 已合并或关闭 15），Issues 更新 4 条，**零新版本发布**，属于典型的“高吞吐、低发版”开发周中态。
- 合并/关闭的 PR 集中在**通道稳定性（飞书 / Windows 桌面）与 Console 体验修复**，说明 2.3.1 系列的回归收尾工作正在推进。
- 风险点在于**通道级可用性**：飞书长连接轮换后失联（#8991）为当日最高严重度问题，目前无对应 fix PR；QQ 通道同类重连缺陷已有 PR #8963 在审，可作参考范式。
- 贡献者结构呈现出明显的“核心维护者 + 单一高频外部贡献者（@passionworkeer，今日 9 条 PR）”模式，代码入库节奏受 review 带宽制约，待合并队列已累积至 26 条。

---

## 2. 版本发布

无新版本发布（过去 24 小时 Releases = 0）。当前主线版本仍为 `2.3.1b1/b2` 预发布阶段，暂无破坏性变更需要迁移说明。

---

## 3. 项目进展

今日已合并/关闭的 PR 中，以下几项具有实质推进意义：

| PR | 规模 | 内容 | 价值 |
|---|---|---|---|
| [#8946](https://github.com/agentscope-ai/QwenPaw/pull/8946) | size/L | 飞书表格卡片保留 fenced code block 原样，修复 `|` 行被误判为表格、标题被误转加粗 | 关闭 Issue [#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945)，飞书富文本渲染正确性 +1 |
| [#8994](https://github.com/agentscope-ai/QwenPaw/pull/8994) | size/L | 修复 Windows 下 Tauri `\\?\` verbatim 路径导致 SQLite URI 解析失败、`POST /api/chats` 返回 500 | 解除 Windows Desktop 验证阻塞，属于发版前置条件 |
| [#8997](https://github.com/agentscope-ai/QwenPaw/pull/8997) | size/L | 恢复备份期间对 agent 启动加闸，规避 Windows 目录交换的锁竞争（`restore_target_busy` / WinError 5/32） | 提升备份恢复可靠性，降低 Windows 数据面故障率 |
| [#8983](https://github.com/agentscope-ai/QwenPaw/pull/8983) | size/S | 引用操作改为鼠标释放后出现；修复行内公式在标点前的换行 | Console 交互细节打磨 |
| [#8842](https://github.com/agentscope-ai/QwenPaw/pull/8842) | size/S | `web_search` 配置弹窗不再在“未修改”状态下自动回写服务端 | 关闭 [#8836](https://github.com/agentscope-ai/QwenPaw/issues/8836)，消除静默脏写 |

**整体判断**：今日进展以**稳定性与平台兼容性偿还技术债**为主，功能性增量有限。Windows 桌面端的两处修复（#8994、#8997）对后续 beta 转正具有闸门意义，是本日最有分量的推进。

---

## 4. 社区热点

> 说明：本次数据中 PR 的 `comments` 字段均为 `undefined`，故以 Issues 评论数与更新活跃度作为热点判据。

1. **[#8991 飞书通道在服务端轮换长连接后彻底失联（14 分钟无重连）](https://github.com/agentscope-ai/QwenPaw/issues/8991)** ｜ @lxinyu628 ｜ 2 评论
   - 诉求核心：**失败可观测性缺失**。用户明确指出“worker 侧没有任何重连日志、警告或报错”，这比连接本身断开更令人不安——通道静默死亡且无告警。用户还提供了英文 TL;DR，说明其希望获得更广泛的维护者关注。
2. **[#8629 超大历史图片在每次模型调用时重发](https://github.com/agentscope-ai/QwenPaw/issues/8629)** ｜ @dxww123 ｜ 2 评论
   - 从 11-08 持续活跃至 12-01，用户显然在做**长会话 + 多图场景**的压力使用，问题直接关联 token 成本与请求体膨胀。
3. **[#8993 旧版插件生命周期集成测试在 Windows 上超时](https://github.com/agentscope-ai/QwenPaw/issues/8993)** ｜ @xiaoyesoso ｜ 1 评论
   - 由贡献者而非终端用户提出，反映**跨平台 CI 稳定性**已成为外部贡献者的实际阻塞点（`timeout=30` 跑四个 Python 子进程）。

**背后信号**：今日热点全部指向“**静默失败**”与“**跨平台一致性**”两个主题，而非功能缺失。这与近期大量 Windows / 通道相关修复 PR 互相印证。

---

## 5. Bug 与稳定性

按严重程度排序：

| 级别 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **P0 通道完全不可用** | [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) 飞书长连接轮换后不重连，所有回复 `CHANNEL_NOT_CONNECTED`，需人工介入恢复；且无任何重连日志 | OPEN（11-30） | ❌ 无。同类问题 [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)（QQ 通道 cleanup 异常后停止重连）可作为修复范式 |
| **P1 成本/性能回归** | [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) 超大历史图片每次模型调用都重发；stripped retry 后仍保留误导性的 “Image loaded: <name>” 文本 | OPEN（11-08 起，已 3 周+） | ❌ 无 |
| **P2 渲染正确性** | [#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945) 飞书表格卡片把代码块内的 `|` 行当表格、标题当加粗 | ✅ CLOSED（12-01） | ✅ [#8946](https://github.com/agentscope-ai/QwenPaw/pull/8946) 已关闭 |
| **P3 测试基建** | [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) Legacy 插件生命周期集成测试在 Windows 上超出 30s 子进程超时（仍使用 `timeout=30`） | OPEN（11-30） | ❌ 无 |

**健康度评估**：今日 4 条 Issue 中仅 1 条被关闭，且关闭的是最低优先级的渲染问题；两条高价值问题（通道失联、图片重发）均处于**无 fix PR 状态**。通道类问题的“无日志”特征意味着即便修复了重连逻辑，缺少诊断埋点仍会延长未来 MTTR，建议与 #8963 一并补齐通道心跳/重连审计日志。

---

## 6. 功能请求与路线图信号

| 候选 | PR/Issue | 判断 |
|---|---|---|
| **Chat 草稿预填（prompt link 深度链接）** | [#8998](https://github.com/agentscope-ai/QwenPaw/pull/8998) `feat(chat): prefill new chat drafts from prompt links` | 轻量（size/S）、无破坏性、与平台分享场景天然契合，**纳入下一版本概率较高**。注意其描述中 Issue 编号和变更清单仍为模板占位，建议先补充完整再 review |
| **Record & Replay 可复用录制回放工作流** | [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) size/XXXL | 定位为**独立可安装插件**（依赖 plugin SDK 1.2.0，含 macOS 通用二进制），架构上解耦良好，但体量 XXXL + 已搁置 2.5 个月，更适合走插件市场独立分发而非并入主线 |
| **OpenAI 兼容 Provider 识别 `max_input_tokens`** | [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)（Fixes #8890） | 属于**模型发现元数据对齐**，与 `anthropic_provider.py`、`dashscope_discovery.py` 行为拉齐，低风险高一致性收益，适合随下个 patch 版本进入 |
| **二维码登录状态机修正 + 手机访问优化** | [#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999) | 修复“关闭/刷新二维码弹窗被误判为登出”的状态混淆，属体验修复而非新功能，合入意愿应较高 |

**路线图信号**：今日无用户直接提出的新功能类 Issue，需求侧声音全部集中在“把现有能力做稳”。这与项目处于 beta 收敛期相符——**建议下个版本主题定为“通道可靠性 + Windows 桌面转正”，而非引入新特性**。

---

## 7. 用户反馈摘要

从 Issues 正文与评论中提炼的真实痛点：

- **痛点一：静默失败比失败本身更糟。** #8991 用户详细记录了时间线（03:32:11 UTC 断开、当晚此前已成功重连三次、此次 14 分钟无日志），并明确区分“应用主进程健康 / console 通道正常 / agent 正常执行”与“飞书回复全部失败”。这是典型的**局部组件死亡但全局健康检查无感知**，用户最终靠人工介入恢复——运维成本被转嫁给了使用者。
- **痛点二：长会话成本失控。** #8629 用户使用 `2.2.2.post1` pip 安装版，反馈的是**请求作用域媒体被拒（request-scoped media rejection）**场景：provider 因图片像素/尺寸超限拒绝当前媒体负载，而非模型不支持多模态。两种缺陷叠加——图片反复重发 + 重试后残留误导性 “Image loaded” 提示——用户既承受 token 成本，又被 UI 文案误导为“图片已加载”。
- **痛点三：富文本通道的 Markdown 语义丢失。** #8945 用户（`main@879d07d`，2.3.1b2）实测飞书场景，代码块内的表格示例被渲染成原生表格、shell 管道符把代码块切成碎片、标题被转加粗。该反馈质量很高（直接定位到 `build_interactive_content_chunks()` 不识别 fenced block），并且**已由同一用户提交 PR #8946 修复**——属于社区自愈的正面样本。
- **满意度信号**：贡献者愿意为 Windows 测试超时（#8993）、飞书渲染（#8945/8946）、多类边界条件（@passionworkeer 的 9 条 size/XS~S PR）持续投入，说明**插件 SDK 与工具链的可贡献性是正向的**。

---

## 8. 待处理积压（请维护者关注）

| 对象 | 时长 | 风险提示 |
|---|---|---|
| [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) `feat(recording)` size/XXXL | 创建于 **2026-09-16**，距今约 **76 天** | 最长寿的待合并 PR。XXXL 体量 + API/SDK 1.2.0 依赖，review 成本极高。建议给出明确裁决：要么拆分（UI / backend / 打包）分批合入，要么引导作者转为独立插件发布，避免贡献者流失 |
| [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) 图片重发 | 创建于 **2026-11-08**，约 23 天 | 有持续更新但**无 fix PR**，涉及成本与用户体验双损，建议至少先给出 triage 结论与 workaround |
| [#8739](https://github.com/agentscope-ai/QwenPaw/pull/8739) `fix(console): prevent hidden terminal dock from resizing chat` | 创建于 **2026-11-14**，约 17 天 | size/XS 的小修复长期挂起，成本收益比极佳，属于“应快速清账”的类型 |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) 飞书失联 | 创建于 11-30 | 虽仅 1 天，但为 P0 且无 assignee，建议**今日内完成分诊并指派** |
| 待合并队列整体 | **26 条 open PR** | 其中 @passionworkeer 独占 9 条 size/XS~S 的边界修复（#8905/#8907/#8909/#8911/#8915/#8917/#8932/#8933/#8974），合并粒度小、风险低，**批量 review 可一次性清掉近三分之一的积压** |

---

### 附：今日数据汇总

| 指标 | 数值 |
|---|---|
| Issues 更新 | 4（新开/活跃 3，关闭 1） |
| PR 更新 | 41（待合并 26，已合并/关闭 15） |
| 新版本 | 0 |
| 最高严重度问题 | #8991 飞书通道失联（P0，无 fix PR） |
| 单日最高产贡献者 | @passionworkeer（9 条 PR，均为边界/健壮性修复） |
| 待合并队列 | 26 条 |

**综合健康度评级：良好偏警示。** 合并吞吐（15 条/日）与维护者响应速度表现健康，跨平台缺陷正在被系统性清除；但**通道级 P0 问题缺乏 assignee、26 条 PR 队列持续堆积、76 天未决的 XXXL PR** 构成三项需要本周内明确处置的隐患。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-01

> 数据窗口：过去 24 小时 | 数据源：github.com/NousResearch/hermes-agent
> 注：日报基于抓取的 Issues 前 30 条（按评论数）、PR 前 20 条（按评论数）及 2 条 Release 元数据分析，非全量样本。

---

## 1. 今日速览

- **项目处于极高活跃期**：24 小时内 Issues 更新 500 条（新开/活跃 273、关闭 227），PR 更新 500 条（待合并 342、合并/关闭 158），关闭率与待合并池同步膨胀，说明既有大量新提交涌入，也有集中清理动作。
- **两位一体的维护节奏**：`@teknium1` 单日集中投放约 10+ 条 "salvage"（打捞旧 PR）PR，覆盖安全脱敏、认证诊断、Anthropic/Codex 登录体验，是一次典型的**积压清理 + 体验修复冲刺**。
- **认证与密钥处理是今日绝对主线**：PR #162350、#162348、#162364、#162222、#162228、#162210、#161830、#137791、#135359 均围绕凭证解析、provider 路由、登录提示与计费提示展开。
- **安全/隐私类缺陷仍存高优先级未决项**：#82936（多 profile 密钥泄漏，已挂起 4 个月）、#143379（文档链子网 RFC，101 条评论的架构级讨论）是两组最需要关注的长期议题。
- **Canary 频道当日发布 2 次**（v0.23.5 快照），主干保持高速迭代；稳定频道未见新版本。

**健康度判断：高活跃 / 中高复杂度 / 清理中。** 关闭吞吐健康，但待合并 PR 池（342）显著高于合并吞吐（158），存在合并队列堆积风险。

---

## 2. 版本发布

当日发布 2 个 canary 快照，均为 **v0.23.5 构建**，无稳定版发布：

| 版本 | 发布时间 | 说明 |
|---|---|---|
| `canary.20261201T024413Z-v0.23.5` | 2026-12-01 | canary 构建，带 Hermes Desktop 下载表 |
| `canary.20261130T232922Z-v0.23.5` | 2026-11-30 | canary 构建，同上 |

**变更内容**：两条 Release 正文仅包含标题、日期与构建下载表，**未提供 changelog / 破坏性变更 / 迁移说明**。从时间戳看为同一版本线的连续快照（间隔约 3.5 小时），属 CI 自动出包。

- 🔗 https://github.com/NousResearch/hermes-agent/releases

> **建议**：canary Release 缺 changelog 会削弱用户对"是否升级"的判断力。建议在 build 表中附带 commit 区间或自动生成变更摘要，至少标注 `feat/fix/breaking` 标签。

---

## 3. 项目进展

今日合并/关闭的 PR 以"salvage 打捞"模式为主，即将历史挂起或关闭的修复重新整理后合入。代表性进展：

| PR | 推进内容 | 状态 |
|---|---|---|
| [#162228](https://github.com/NousResearch/hermes-agent/pull/162228) | **provider 级 `.env` base-URL 覆盖随 key 一起生效**：多 profile 网关下，`XIAOMI_BASE_URL` 等自定义端点被忽略、请求误发默认端点的问题修复 | ✅ 已关闭 |
| [#162318](https://github.com/NousResearch/hermes-agent/pull/162318) | **修复秘密脱敏误伤**：Python 中 `SG.xxx` 别名被误判为 SendGrid key 而被截断 | ✅ 已关闭 |
| [#162371](https://github.com/NousResearch/hermes-agent/pull/162371) | sudo 密码不再"静默丢失"，Bot Screen 安装卡在 Bots 视图可见（salvage #148893） | 🟡 待合并 |
| [#162313](https://github.com/NousResearch/hermes-agent/pull/162313) | **仅"引用"密钥的配置/命令不再被打码**（`Bearer ${MY_KEY}`、`-H "api-key: $TOKEN"` 等），避免 agent 误"修复"掩码回写（salvage #96539） | 🟡 待合并 |
| [#162316](https://github.com/NousResearch/hermes-agent/pull/162316) | **修复脱敏误伤**：含 `)-token` 的代码/散文不再被整行截断（salvage #154300） | 🟡 待合并 |
| [#162350](https://github.com/NousResearch/hermes-agent/pull/162350) | Anthropic 登录 401 时提示"重新登录"而非"替换 API key" | 🟡 待合并 |
| [#162348](https://github.com/NousResearch/hermes-agent/pull/162348) | `hermes doctor` 的 Anthropic 检查改为探测**聊天实际使用的网关** | 🟡 待合并 |
| [#162364](https://github.com/NousResearch/hermes-agent/pull/162364) | 终端 Anthropic 登录在 Accounts 标签页显示为 Connected（salvage #130488） | 🟡 待合并 |
| [#162222](https://github.com/NousResearch/hermes-agent/pull/162222) | ChatGPT(Codex) 用量冷却期间 /model picker 仍拉取实时目录 | 🟡 待合并（hold） |

**整体推进量评估**：今日的合并集中在**"摩擦消除型"修复**——密钥脱敏、认证诊断、登录提示、端点解析。这些不是新功能，但直接降低企业/多 profile 用户的配置成本。**净新增能力有限，工程质量提升明显。** 多个 "salvage" PR 带 `hold` 标签，说明合并前仍需 review 确认，短期难全部落地。

---

## 4. 社区热点

| 排名 | 议题 | 评论 | 热度分析 |
|---|---|---|---|
| 1 | [#143379 RFC: DOC-CHAIN SUBSTRATE'S NETWORK — the read, the governance, the compaction](https://github.com/NousResearch/hermes-agent/issues/143379) | **101** | 架构级 RFC：可持久化记录在会话压缩后仍保留溯源、agent 重新读取而非让用户重复。这是当日唯一"百评论级"讨论，核心诉求是**上下文压缩后的记忆连续性**，直接触及 Hermes 的长期记忆与压缩机制设计 |
| 2 | [#107402 `hermes update` 延迟重启后留下永久"未重启网关"警告](https://github.com/NousResearch/hermes-agent/issues/107402) | 28 | 用户对 update 的误报状态感到困扰，反映**升级流程的状态机设计缺陷** |
| 3 | [#146955 Windows Kanban worker 收到 prompt 却永不投递](https://github.com/NousResearch/hermes-agent/issues/146955) | 17 | v0.22.5 回归，Windows 多 profile 场景；✅ 已关闭 |
| 4 | [#122935 Windows `hermes update` 加固 DACL 导致非提权进程 WinError 5](https://github.com/NousResearch/hermes-agent/issues/122935) | 16 | Windows 权限模型与自动更新的冲突；✅ 已关闭 |
| 5 | [#82936 多 profile 下默认 profile 密钥泄漏进次级 profile](https://github.com/NousResearch/hermes-agent/issues/82936) | 16 | **安全问题，自 8 月挂起至今仍未关闭**，`sweeper:risk-security-boundary` |
| 6 | [#49422 [Feature] 希望 Enter/Shift+Enter 可自定义换行与发送](https://github.com/NousResearch/hermes-agent/issues/49422) | 12（👍 6） | 唯一进入前 10 的**纯功能请求**，且是当日👍最高项之一，桌面端快捷键习惯差异 |
| 7 | [#143065 MiniMax Anthropic 端点忽略 thinking budget_tokens](https://github.com/NousResearch/hermes-agent/issues/143065) | 8（👍 3） | `/reasoning` 开关对该 provider 实际无效，用户要求 adapter 侧适配上游真实字段 `output_config.effort` |

**诉求归纳**：
- 最大声量是 **agent 记忆/上下文的连续性（#143379）**，这是产品定位级议题。
- 第二梯队是 **Windows 平台质量 + 更新/重启流程**，反复出现（#146955、#122935、#107402、#147873）。
- 第三梯队是 **多 profile 安全隔离**，长期未闭环。

---

## 5. Bug 与稳定性

按严重程度排列（P1 优先）：

| 级别 | Issue | 问题 | Fix PR |
|---|---|---|---|
| **P1** | [#156978](https://github.com/NousResearch/hermes-agent/issues/156978) | 全量路由重写持有 state.db 写锁 **20–35 秒**（GIL 争用），已结束会话的本地路由从不清理 | ❌ 未见关联 PR |
| **P1** | [#160281](https://github.com/NousResearch/hermes-agent/issues/160281) | 空闲网关占用 **~50-70% 单核、读 ~110 MB/s**：change-watcher、/board 诊断、/api/status lineage 在繁忙多 profile 安装上重建 | ❌ 未见关联 PR |
| **P2** | [#82936](https://github.com/NousResearch/hermes-agent/issues/82936) | 多 profile 密钥泄漏（安全边界） | ❌ 未见关联 PR |
| **P2** | [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) | WhatsApp Baileys 配对 HTTP 405，stale WA Web 版本 | ❌（`cause/upstream`） |
| **P2** | [#156504](https://github.com/NousResearch/hermes-agent/issues/156504) | Telegram getFile/send_voice 在陈旧连接池上三次重试全超时 | ❌ |
| **P2** | [#149057](https://github.com/NousResearch/hermes-agent/issues/149057) | `context_compression_timeout` 自动重置导致长会话"搁浅"：`_CHAIN_STEP_SQL` 只遍历 `compression` 不识别 `session_reset` | ❌ |
| **P2** | [#133946](https://github.com/NousResearch/hermes-agent/issues/133946) | 插件 `pre_tool_call` 的 `approve` 升级无法到达所选审批通道（`_ACTION_GATE transport=False`） | 🟡 相关 [#162227](https://github.com/NousResearch/hermes-agent/pull/162227)（无人值守场景提示词，非同一问题） |
| **P2** | [#117869](https://github.com/NousResearch/hermes-agent/issues/117869) | 自述 `server_error` 的 403 被误判为凭证拒绝，不重试 | ❌ |
| **P3** | [#109765](https://github.com/NousResearch/hermes-agent/issues/109765) | Cron 创建快照对命名自定义 provider 有损，replay 被钉到 OpenRouter fallback | ❌ |
| **P3** | [#99988](https://github.com/NousResearch/hermes-agent/issues/99988) | Cron 失败摘要器用正则匹配全文，把非认证错误误报为"provider authentication error" | ❌ |

**已关闭的回归/修复（今日消化）**：#146955（Windows Kanban）、#122935（DACL）、#118379（Anthropic 凭证刷新回退池轮换）、#122555（pm 激活错 ABI 环境）、#132550（桌面渲染 RangeError）、#139825（v0.22.3 卫星 cron 投递回归）、#142488 / #142017（桌面 /model 切换崩溃，tuple 被当 dict）、#88661（MCP 超时使整工具集注销）。

> **趋势判断**：Windows 平台相关缺陷密度显著偏高（#146955、#122935、#147873、#122935、#152035 Docker/Windows 生态），且 "update 流程状态机" 成为一个反复出现的故障域。**性能类 P1（#156978、#160281）尚无 fix PR，是当前最大的技术债风险点。**

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 被纳入下一版本的可能性评估 |
|---|---|---|
| **桌面端 Enter/Shift+Enter 自定义**（12 评论、👍6） | [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | **较高**。低风险 UI 改动，有明确同类产品先例（微信/飞书），社区点赞高，仅缺实现者认领 |
| **Intel Mac 桌面构建支持**（9 评论） | [#42928](https://github.com/NousResearch/hermes-agent/issues/42928) | 已 CLOSED，但事实性结论不明；若关闭为 "won't fix"，建议在 Release notes 中明示架构支持矩阵 |
| **MiniMax thinking 预算适配**（8 评论、👍3） | [#143065](https://github.com/NousResearch/hermes-agent/issues/143065) | **中**。需 provider adapter 层改动，属"provider 能力矩阵"长期工作；今日大量 PR 已证明 provider 兼容层是活跃投入方向 |
| **辅助请求跨 provider 回退前警告计费** | [#137791](https://github.com/NousResearch/hermes-agent/pull/137791) | **较高**。PR 已存在且针对 #136687 的可视化部分，只待 review |
| **`hermes doctor` 检测环境变量覆盖路由** | [#145437](https://github.com/NousResearch/hermes-agent/pull/145437) | **较高**。PR 已提交（100yenadmin），与今日 doctor 系列修复同频 |
| **插件读取 root Hermes home 配置的公开 API** | [#162370](https://github.com/NousResearch/hermes-agent/pull/162370) | **中高**。解决 Chronos cron provider 私自 import 内部函数的问题，属架构解耦 |

---

## 7. 用户反馈摘要

从 Issues 评论区提炼的真实场景与情绪：

**痛点（满意度低）**
1. **"更新之后状态卡住"** 是高频抱怨族：`hermes update` 相关的 #107402、#147873 均描述"每次 CLI 调用都打印未重启警告"，且 **owed-restart 义务无法清除**（同一 PID 同时被记为 mapped 与 stopped_unmapped）。用户感到"一次操作被永久记账"。
2. **多 profile / 多租户用户的隔离焦虑**：#82936 明确指出"次级 profile 配置为最小权限仍能被 `terminal` 工具看到默认 profile 密钥"，这类用户（企业、VPS 托管）是付费意愿最强、容忍度最低的群体。
3. **Windows 用户被系统性忽视感**：DACL 加固导致 `WinError 5`、Kanban worker 假死、Docker dashboard 13 次/分钟重启循环（#152035），多条评论带有"仅 Windows 复现"标签。
4. **计费不透明**：Anthropic 凭证池轮换被 per-request 刷新回退，导致"两个池化订阅按一个计费"（#118379），以及辅助请求静默回退到另一 provider 产生额外费用（#137791）。用户对"钱花在哪"高度敏感。

**满意点 / 正向信号**
- RFC #143379 的 101 条讨论显示核心社区愿意投入长线架构设计，且讨论质量高（分 read / governance / compaction 三层）。
- 多条 #salvage PR 说明维护团队在**主动回收历史贡献**，而非简单关闭，对社区贡献者有正向激励。
- `ci-reviewed` 标签在今日 PR 中广泛出现，说明有自动化审查流程托底。

**典型使用场景画像**
- 多 profile 网关 + Kanban 多 worker 编排（Windows 11 / VPS）。
- 长生命周期 bot 会话（Desktop Bot Mode、Telegram 群组带 topics）。
- 凭证池化（Anthropic OAuth 订阅 + OpenAI Codex + xAI OAuth）混合路由。
- 大规模状态：单 `state.db` 达 2.36 GB / 9.6k 会话（#160281），已逼近 SQLite 单库的运维边界。

---

## 8. 待处理积压（提醒维护者关注）

按"时长 × 严重度 × 是否阻塞"排序：

| 风险 | 条目 | 已挂起 | 说明 |
|---|---|---|---|
| 🔴 高 | [#82936 多 profile 密钥泄漏](https://github.com/NousResearch/hermes-agent/issues/82936) | **~3.7 个月**（2026-08-10） | 安全边界问题，16 条评论仍无 fix PR，`needs-decision` 标签表明卡在方案决策 |
| 🔴 高 | [#156978 路由重写持锁 20–35s](https://github.com/NousResearch/hermes-agent/issues/156978) | ~2 周 | P1 性能，无关联 PR |
| 🔴 高 | [#160281 空闲网关烧 50-70% 单核](https://github.com/NousResearch/hermes-agent/issues/160281) | ~5 天 | P1 性能 + 资源浪费，直接影响长期运行成本 |
| 🟠 中 | [#73700 WhatsApp 桥 405](https://github.com/NousResearch/hermes-agent/issues/73700) | **~4 个月**（2026-07-29） | 标记 `cause/upstream`，但 WhatsApp 通道长期不可用等于该集成事实下线 |
| 🟠 中 | [#109765 Cron 自定义 provider 快照有损](https://github.com/NousResearch/hermes-agent/issues/109765) | ~2.6 个月 | 影响所有使用 `custom:<name>` 的 cron 用户 |
| 🟠 中 | [#99988 Cron 失败误分类](https://github.com/NousResearch/hermes-agent/issues/99988) | ~3 个月 | 误报会诱导用户去修认证，浪费排查时间 |
| 🟡 低 | [#143065 MiniMax thinking 预算](https://github.com/NousResearch/hermes-agent/issues/143065) | ~1.3 个月 | 有 3 👍，属 provider 适配 |
| 🟡 低 | PR [#137791](https://github.com/NousResearch/hermes-agent/pull/137791) / [#136154](https://github.com/NousResearch/hermes-agent/pull/136154) / [#135359](https://github.com/NousResearch/hermes-agent/pull/135359) | 1.7–1.9 个月 | 均带 `needs-decision`，Anthropic 计费/标签语义待产品裁决 |

**维护者行动建议**
1. 对 **#82936** 给出明确的"接受/拒绝/延期到哪个里程碑"的决定，避免安全类 issue 长期悬空消耗社区信任。
2. 为 **#156978 / #160281** 指定 owner 或至少贴出 profiling 结论，否则大规模部署用户会持续遭遇性能投诉。
3. 将 "update / restart 状态机"（#107402、#147873）作为**一个主题**集中修复，而非逐条打补丁。
4. 对今日 10+ 条 `hold` 中的 salvage PR 设定 SLA（例如 72h 内完成 review），防止新的待合并池继续膨胀到 342 以上。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目日报 · 2026-12-01

---

## 1. 今日速览

过去 24 小时，AstrBot 项目活跃度维持高位：**101 条 PR 更新（合并/关闭 43 条，待合并 58 条）**，**18 条 Issue 更新（关闭 6 条，新增/活跃 12 条）**。合并吞吐率约为 42.6%，说明维护团队的评审节奏稳健，积压的待合并 PR 数量虽多，但整体流转健康。今日关闭的 6 条 Issue 覆盖安全、知识库、事件系统和适配器等核心模块，其中包含一条 **fail-open 安全缺陷（#11539）**，说明项目对高危问题响应及时。值得注意的是，多项 Bug 已在同日获得配套 Fix PR（如 #11541、#11543、#11546、#11549），呈现出“报告—修复”闭环快速收敛的良好态势。整体判断：**项目处于高强度开发期，代码贡献与问题反馈两旺，健康度良好，但在 schema 迁移兼容性与 provider 路径健壮性上仍有系统性风险待消化**。

---

## 2. 项目进展

今日合并/关闭的 PR 主要在**测试稳定性、序列化正确性、回复拆分逻辑**三个方向推进：

| PR | 状态 | 内容 | 影响 |
|---|---|---|---|
| [#11542](https://github.com/AstrBotDevs/AstrBot/pull/11542) | CLOSED | `to_openai_tool_calls*` 使用 `ensure_ascii=False` 序列化工具参数 | 修复中日韩文本在工具调用回放中被转义为 `\uXXXX` 的问题，与 RFC 8259 UTF-8 对齐 |
| [#11343](https://github.com/AstrBotDevs/AstrBot/pull/11343) | CLOSED | 保留重放工具调用参数中的非 ASCII 文本 | 与 #11542 同源问题，消除多轮对话中 `web_search` 等工具的语义失真 |
| [#11435](https://github.com/AstrBotDevs/AstrBot/pull/11435) | CLOSED | 优化默认回复拆分正则 | 旧正则 `.*?[。？！~…]+\|.+$` 会在引号/括号内断句，导致 `你完了（我也是。` 与 `）` 被拆成两条消息；新逻辑修正了标点上下文判断 |
| [#11545](https://github.com/AstrBotDevs/AstrBot/pull/11545) | CLOSED | 修复 Windows shell 超时清理测试的偶发失败 | 解决 `windows-latest` 上 `test_windows_shell_timeout_cleans_children_after_wait_finishes` 的 `FileNotFoundError` 抖动，提升 CI 确定性 |

**整体推进评估**：本轮合并集中于“打磨期”修复——序列化、正则、CI 稳定性，而非大功能落地。真正的架构性动作（如 [#11547 插件隔离运行时边界](https://github.com/AstrBotDevs/AstrBot/pull/11547)、[#11283 ChatUI 工具审批](https://github.com/AstrBotDevs/AstrBot/pull/11283)）仍在 OPEN 状态，预计下一阶段才会进入主线。项目今日“向前迈进”的量级属于**中等偏上**：质量修复多、功能增量少。

---

## 3. 社区热点

> 注：PR 侧评论数字段在数据源中缺失，以下以 Issue 评论数与议题影响面综合排序。

**① [#10262 Provider 热重载后知识库 Rerank 永久失效（6 条评论，今日关闭）**
[session/10262](https://github.com/AstrBotDevs/AstrBot/issues/10262)
- 长期悬而未决的高频痛点：WebUI 保存 Rerank Provider 配置触发热重载后，每次检索都打印空错误信息（`AssertionError` 的 `str()` 为空），重排序**静默失效**。评论数最多，反映 RAG 用户对“热重载 + 资源句柄”组合的持续不满。今日关闭，配套 [#11544 复用知识库向量数据库资源](https://github.com/AstrBotDevs/AstrBot/pull/11544) 正在评审中。

**② [#10676 增强文档站对 AI Agent 的友好性（4 条评论，今日关闭）**
[issues/10676](https://github.com/AstrBotDevs/AstrBot/issues/10676)
- 诉求：提供 `llms.txt` / Markdown 导出，减少 AI 编码工具读取 HTML 时的 Token 浪费与导航噪声。背后是 Claude Code / Codex 用户群对“文档即上下文”的刚需，也呼应了 AstrBot 自身作为 Agent 平台的定位。

**③ [#10770 `OnLLMResponseEvent` 在工具调用场景下不派发（4 条评论，仍 OPEN）**
[issues/10770](https://github.com/AstrBotDevs/AstrBot/issues/10770)
- 框架级静默缺陷：响应同时携带文本与 tool call 时，`@filter.on_llm_response()` 钩子被跳过，导致所有做出站文本脱敏/改写的插件在工具步骤失效。这是**插件生态可信度**问题，评论活跃但尚无 fix PR，值得优先处理。

**④ [#11539 Provider pin 失效导致对话泄露（安全，今日关闭）**
[issues/11539](https://github.com/AstrBotDevs/AstrBot/issues/11539)
- 虽然评论仅 1 条，但属于数据驻留边界被击穿的 fail-open 安全缺陷，影响私有化部署用户的合规信任。当日即关闭，响应速度值得肯定。

---

## 4. Bug 与稳定性

按严重程度排列：

### 🔴 严重

| Issue | 描述 | Fix PR | 状态 |
|---|---|---|---|
| [#11539](https://github.com/AstrBotDevs/AstrBot/issues/11539) | **安全**：Provider pin 在 pinned provider 失败时 fail-open，会话内容可能流向未授权 provider，绕过数据驻留边界 | — | ✅ 已关闭 |
| [#11527](https://github.com/AstrBotDevs/AstrBot/issues/11527) | 从 v4.30.0-beta.2 降级到 v4.29.4 后，所有 WebChat 会话 500，**无 schema 不兼容提示**，`GET /api/v1/chat/sessions/{id}` 直接报错 | — | ⚠️ OPEN，无 fix |
| [#11447](https://github.com/AstrBotDevs/AstrBot/issues/11447) | 流式回复已输出部分内容后模型报错，tool loop 会重发同一轮请求；断连触发 fallback provider，`EmptyModelOutputError` 也被重试 | — | ⚠️ OPEN，无 fix |

### 🟠 中高

| Issue | 描述 | Fix PR | 状态 |
|---|---|---|---|
| [#11528](https://github.com/AstrBotDevs/AstrBot/issues/11528) | `_PermissionGuardedTool.handler=None` 导致 `tool_loop_agent_runner` 跳过工具参数白名单过滤，模型多传参数时插件 `llm_tool` 抛 `TypeError`（v4.26.0 起回归） | — | ⚠️ OPEN |
| [#11532](https://github.com/AstrBotDevs/AstrBot/issues/11532) | 三处 provider 路径缺口：KB 清洗在无 `<repaired_text>` 时静默丢 chunk；截断的工具调用以空参数执行；OpenRouter 无 cache marker | [#11546](https://github.com/AstrBotDevs/AstrBot/pull/11546) | 🔧 已提 PR |
| [#11536](https://github.com/AstrBotDevs/AstrBot/issues/11536) | `FaissVecDB.retrieve` 在 `DocumentStorage` 默认 limit 处截断排序 ID，Top-1 最近结果被其他记录顶替（复现：101 条记录中 Cedar 容量 18 被 Studio 1 的 8 覆盖） | — | ⚠️ OPEN |
| [#11412](https://github.com/AstrBotDevs/AstrBot/issues/11412) | `astrbot_grep_tool` 在无界收集全部匹配后才应用 `result_limit`，大目录下内存占用失控 | [#11543](https://github.com/AstrBotDevs/AstrBot/pull/11543) | 🔧 已提 PR |
| [#11548](https://github.com/AstrBotDevs/AstrBot/issues/11548) | 重置单个 T2I 模板会恢复整套集合并把活动选择切回 `base` | [#11541](https://github.com/AstrBotDevs/AstrBot/pull/11541) | 🔧 已提 PR |

### 🟡 中低（今日已关闭）

| Issue | 描述 |
|---|---|
| [#10262](https://github.com/AstrBotDevs/AstrBot/issues/10262) | Rerank provider 热重载后永久失效，日志错误信息为空 |
| [#10958](https://github.com/AstrBotDevs/AstrBot/issues/10958) | `AgentWakeupEvent` 的 `self_id` 为空、`sender` 复用旧值，cron 唤醒被插件误判 |
| [#10884](https://github.com/AstrBotDevs/AstrBot/issues/10884) | OneBot 图片下载 400 被误判为模型故障，触发不必要的 provider 回退 |

**稳定性小结**：今日 Bug 报告呈“**框架内部一致性**”特征——权限包装、事件派发、向量库截断、provider 路径各不相同，但都指向**边界条件与包装层**缺乏契约测试。已关闭的 6 条中 5 条为长期回归，说明此前测试覆盖存在盲区；#11446（测试精简 RFC）恰与此呼应。

---

## 5. 功能请求与路线图信号

| 需求 | Issue | 关联 PR | 纳入下一版本可能性 |
|---|---|---|---|
| 插件向 WebUI 推送应用内通知的官方 API | [#11351](https://github.com/AstrBotDevs/AstrBot/issues/11351) | 无 | 🟡 中——需先定 API 契约与 UI 形态，短期难落地 |
| 平台适配器统一引导式接入流程（声明式步骤 + 状态推进） | [#11146](https://github.com/AstrBotDevs/AstrBot/issues/11146) | 无 | 🟢 较高——与 Dashboard 首次引导 [#10329](https://github.com/AstrBotDevs/AstrBot/pull/10329) 方向一致，可合并设计 |
| 插件模板单项还原 | [#11534](https://github.com/AstrBotDevs/AstrBot/issues/11534) | [#11549](https://github.com/AstrBotDevs/AstrBot/pull/11549) | 🟢 高——PR 已就绪，与 #11541 同一作者同一批次 |
| 文档站 AI 友好化（`llms.txt` / Markdown 导出） | [#10676](https://github.com/AstrBotDevs/AstrBot/issues/10676) | 无 | 🟡 中——已于今日关闭，可能转为文档站独立仓库任务 |
| 测试套件精简 / 路径过滤 / CI 瘦身 RFC | [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) | 无 | 🟢 高——标记 `open-for-contribution`，且 PR CI 平均 13 分钟的现实压力明显 |
| ChatUI 工具审批与按会话权限模式 | — | [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) | 🟢 高——已有完整实现，依赖项已合并 |
| ChatUI 失败语音/KB 模型调用可视化 | — | [#11304](https://github.com/AstrBotDevs/AstrBot/pull/11304) | 🟢 高——与 #11303 配套，属于可观测性增量 |

---

## 6. 用户反馈摘要

**真实痛点：**

1. **“热重载即失效”的信任危机**（#10262）：用户在 WebUI 改个配置，RAG 重排序就永久静默失效，且日志只有空冒号——这类“改了配置反而坏掉且无提示”的体验，比崩溃更伤用户信心。
2. **升级/降级双向兼容缺失**（#11527）：用户从 beta 回滚稳定版后所有 WebChat 会话 500，且**没有 schema 不兼容提示**。反映发行版数据库迁移缺少 down-migration 保护与版本闸门。
3. **图表/模板类 UI 的“全量还原”反模式**（#11548、#11534）：两个独立用户报告同一类问题——单项操作误触发全量重置。说明 Dashboard 中“restore/reset”语义在多个编辑器里未统一。
4. **大目录下的内存放大**（#11412）：grep 工具在带依赖树或单行 sourcemap 的目录上“分配几十 MB 中间匹配再丢弃”，是典型的先收集后裁剪反模式。
5. **向量检索 Top-K 语义错误**（#11536）：用户用体育场馆 CSV 导出场景实测，最相近记录被顶替——这是 RAG 质量问题的“可感知化”，比抽象 bug 更易引发不满。

**使用场景画像：**
- 私有化/VPS 部署（#11538 Zenavo 模板、#11539 数据驻留）
- 插件开发者做脱敏/改写/通知（#10770、#11351）
- 多模板重度用户（#11534、#11548）
- AI 编码工具辅助部署与插件开发（#10676）

**满意侧信号：**
- 安全 Issue 当日即关闭（#11539），响应速度获认可。
- 多项 Bug 当日即有社区 PR 提交（#11541/#11543/#11546/#11549），贡献者活跃度高。
- 有开发者主动为适配器生态提交 RFC（#11146），显示平台吸引力。

---

## 7. 待处理积压

以下条目**长期未闭环**或**关键但无响应**，建议维护者优先排期：

| 对象 | 创建时间 | 积压时长 | 为何重要 |
|---|---|---|---|
| [#10770](https://github.com/AstrBotDevs/AstrBot/issues/10770) `OnLLMResponseEvent` 工具调用场景不派发 | 2026-10-26 | ~36 天 | 框架级钩子静默跳过，影响所有出站文本处理插件；4 条评论但**无 fix PR** |
| [#10329](https://github.com/AstrBotDevs/AstrBot/pull/10329) Dashboard 首次运行引导 | 2026-10-02 | ~60 天 | 新用户转化关键路径，PR 已完整但长期 OPEN，可能与 4.30 设计系统调整冲突需重基 |
| [#11303](https://github.com/AstrBotDevs/AstrBot/pull/11303) Provider 请求修复合集（24 文件 +301/−21） | 2026-11-21 | ~10 天 | 体量大、跨 OpenAI/Anthropic/音频多路径，评审成本高，易被“大 PR 惰性”搁置 |
| [#11351](https://github.com/AstrBotDevs/AstrBot/issues/11351) 插件 WebUI 通知 API | 2026-11-24 | ~7 天 | 仅 1 条评论，尚无维护者回应，生态扩展性诉求易被淹没 |
| [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) 测试精简 RFC | 2026-11-28 | ~3 天 | 标记 `open-for-contribution`，但 3264 个测试函数 / 单 job 30 分钟上限的压力是**全项目 CI 成本问题**，建议给出明确 owner 与分阶段目标 |
| [#11528](https://github.com/AstrBotDevs/AstrBot/issues/11528) `_PermissionGuardedTool` 导致参数白名单绕过 | 2026-11-30 | 1 天 | v4.26.0 起的权限管理回归，涉及安全语义，虽新但应尽快确认 |

**积压健康度提示**：101 条 PR 中 58 条待合并，其中多条为同一作者（如 @liquidtoy001 的 ChatUI 系列 7 条、@icyaaaww 的 KB/插件运行时 2 条）。建议维护者**按作者/主题批量评审**，避免单条孤立处理造成长尾；同时 #10329 已积压两个月，需明确“合并 / 关闭 / 转设计文档”三选一，避免成为僵尸 PR。

---

*报告基于 2026-12-01 抓取的 GitHub 数据生成。PR 评论数字段在数据源中缺失，社区热点以 Issue 评论数排序。*

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目日报（2026-12-01）

> 数据范围：过去 24 小时 Discussions 更新 115 条；新版本发布 0 个；最新 Releases 为空。仓库未启用 Issues/PR，代码合并经 Releases 落地；以下分析仅基于给定 Discussions 与 Release 数据，未展示的其余更新未纳入。

## 1. 今日速览

2026-12-01，DeepSeek Harness 官方交付侧处于静默状态：过去 24 小时无新 Release，最新 Releases 为空，因此没有可引用的版本合并摘要。社区侧保持高活跃，115 条 Discussions 更新，展示的 15 条高评论讨论合计 112 条评论，热度集中在 Docker 部署、插件生态、RTL 国际化、超大会话稳定性与移动端需求。稳定性风险较突出，超大 1GB 会话 OOM 死循环、TEMP 目录 60GB 泄漏、Windows 沙箱 Low 完整性标签等问题仍在开放且未见修复落地。整体健康度判断：社区活跃度高、生态贡献意愿强，但官方交付节奏今日偏低，高严重度积压需关注。

## 2. 版本发布

今日无新版本发布：过去 24 小时新版本 0 个，最新 Releases 为空。无更新内容、破坏性变更或迁移注意事项可报告。

## 3. 项目进展

- **官方合并/修复进展**：不适用 PR 口径；代码合并经 Releases 落地，但本次 Releases 为空，故今日无可引用的合并摘要，不能从 changelog 提取新功能或修复。
- **社区生态侧增量**：Docker 部署方案持续维护并同步 Docker Hub/GHCR（[#1762](https://github.com/deepseek-ai/deepseek-harness/discussions/1762)）；插件 `dsh-berrycode v0.1.1` 分享工程自治控制面能力（[#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530)）；俄语本地化有社区审计补丁（[#12350](https://github.com/deepseek-ai/deepseek-harness/discussions/12350)）。这些属于社区侧推进，不等同官方 Release 合并。
- **整体推进幅度**：官方代码交付今日 0 个版本；生态与反馈侧有活跃增量。项目当前更像“社区讨论热、版本交付静默”的状态，需关注高严重度问题是否进入下一 Release。

## 4. 社区热点

展示的 15 条高评论讨论合计 112 条评论；所有展示条目 👍 均为 0，热度主要由评论驱动，反应信号较弱。

| 讨论 | 热度 | 核心诉求 |
|---|---:|---|
| [#1762 Docker 部署 dsh 在线体验](https://github.com/deepseek-ai/deepseek-harness/discussions/1762) | 23 评论 | 低门槛自托管与在线体验需求强；镜像同步 Docker Hub/GHCR，说明社区希望官方部署路径更简单。 |
| [#14530 dsh-berrycode 插件](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 12 评论 | 高级用户将 DSH 视为可扩展的 Agent 运行时/控制面，关注 T0–T3、SQLite FSM、R1–R4 Firewall 等工程自治能力。 |
| [#10144 RTL 支持请求](https://github.com/deepseek-ai/deepseek-harness/discussions/10144) | 11 评论 | 波斯语/阿拉伯语用户界面布局错乱，属于国际化与可访问性缺口。 |
| [#12708 超大会话崩溃](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 10 评论 | 三个月长项目会话约 1GB，启动恢复即 OOM，崩溃后自动重开同一会话形成死循环。 |
| [#13724 DSH for Android/iOS](https://github.com/deepseek-ai/deepseek-harness/discussions/13724) | 9 评论 | 希望离开电脑时用移动设备远程执行 Agent，减少云环境依赖。 |
| [#14497 桌面端不更新](https://github.com/deepseek-ai/deepseek-harness/discussions/14497) | 7 评论 | 仓库已到 0.2.3-alpha3，桌面端仍停留在 0.2.2-rc5，用户关注版本同步。 |
| [#14494 本地 Web 认证体验](https://github.com/deepseek-ai/deepseek-harness/discussions/14494) | 6 评论 | `127.0.0.1` 本地访问仍需认证，nssm 自托管场景下 token 获取困难，体验被认为“反人性”。 |

**分析**：社区热点已从单纯功能讨论扩展到部署、插件、国际化、移动端和长期运行稳定性。Docker 与插件讨论反映生态粘性；RTL、移动端、桌面端版本同步反映产品化缺口；OOM、认证、快捷键等问题则直接影响留存。

## 5. Bug 与稳定性

以下均未见 fix PR 或新 Release 修复落地；项目未启用 PR，修复只能经 Release 体现。

| 严重度 | 讨论 | 问题与影响 | 修复状态 |
|---|---|---|---|
| 严重 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 超大会话约 1GB，host 组装上下文 OOM；崩溃恢复自动重开同一会话，形成死循环。 | 未见 fix PR/Release |
| 严重 | [#10336](https://github.com/deepseek-ai/deepseek-harness/discussions/10336) | `workspace-changes` 的 per-session scratch 目录在 `dispose()` 未执行时泄漏，观察到 60GB TEMP 占用。 | 未见 fix PR/Release |
| 高 | [#9649](https://github.com/deepseek-ai/deepseek-harness/discussions/9649) | Windows 沙箱给工作区根目录打可继承 Low 完整性标签，构建产物低完整性运行、无法写工作区外对象，造成多工具静默故障。 | 未见 fix PR/Release |
| 高 | [#10073](https://github.com/deepseek-ai/deepseek-harness/discussions/10073) | `ctx.agents.create({ setup })` 每次模型调用报 TRANSPORT，实际被掩码的是 PlatformAuthError，诊断性差。 | 未见 fix PR/Release |
| 高 | [#14494](https://github.com/deepseek-ai/deepseek-harness/discussions/14494) | nssm 拉起 `dsh web` 后，`127.0.0.1:3080` 返回 authentication required，token 获取路径不清晰。 | 未见 fix PR/Release |
| 中 | [#3021](https://github.com/deepseek-ai/deepseek-harness/discussions/3021) | rc.7 中 reasoning/thinking 间歇性被存为 text block，思考内容泄漏到可见 transcript。 | 未见 fix PR/Release |
| 中 | [#14134](https://github.com/deepseek-ai/deepseek-harness/discussions/14134) | `Ctrl+Alt+A` 归档快捷键与 QQ 截图冲突，易误删对话且恢复路径不明。 | 未见 fix PR/Release |
| 中 | [#14497](https://github.com/deepseek-ai/deepseek-harness/discussions/14497) | 桌面端版本落后仓库版本，存在发布同步/回归风险。 | 未见 fix PR/Release |
| 中 | [#10144](https://github.com/deepseek-ai/deepseek-harness/discussions/10144) | RTL 语言下页面对齐与文本布局错乱，影响波斯语/阿拉伯语可用性。 | 未见 fix PR/Release |
| 中 | [#12350](https://github.com/deepseek-ai/deepseek-harness/discussions/12350) | 俄语内置词典机翻，742 处修正补丁称部分字符串改变控件语义。 | 社区补丁可用，非官方 fix PR |

## 6. 功能请求与路线图信号

当前无 PR/Release 可结合判断，以下仅为需求侧信号，不代表官方路线图。

| 需求 | 讨论 | 信号与判断 |
|---|---|---|
| 移动端 Android/iOS | [#13724](https://github.com/deepseek-ai/deepseek-harness/discussions/13724)、[#14617](https://github.com/deepseek-ai/deepseek-harness/discussions/14617) | 需求明确且重复出现，但产品范围大，短期进入下一小版本的概率偏低，更像中长期路线图议题。 |
| RTL 国际化 | [#10144](https://github.com/deepseek-ai/deepseek-harness/discussions/10144) | 11 条评论，属于明确可用性缺陷；若项目推进国际化，优先级应较高。 |
| Gemini 4 Hydrogen XHigh 思考档位 | [#13177](https://github.com/deepseek-ai/deepseek-harness/discussions/13177) | 模型 API 对齐需求，涉及 Gemini 原生接入；若维护该 provider，较可能作为小版本增强。 |
| 本地 Web 认证体验 | [#14494](https://github.com/deepseek-ai/deepseek-harness/discussions/14494) | 自托管/headless 场景阻塞性强，短期修复价值高。 |
| 快捷键可配置/冲突处理 | [#14134](https://github.com/deepseek-ai/deepseek-harness/discussions/14134) | 误归档造成数据丢失感强，适合优先做快捷键自定义或二次确认。 |
| 桌面端版本同步 | [#14497](https://github.com/deepseek-ai/deepseek-harness/discussions/14497) | 发布流程问题，短期可通过版本对齐缓解。 |
| 俄语本地化修正 | [#12350](https://github.com/deepseek-ai/deepseek-harness/discussions/12350) | 已有社区补丁，工程成本相对低，较可能被采纳。 |
| Docker 部署与在线体验 | [#1762](https://github.com/deepseek-ai/deepseek-harness/discussions/1762) | 社区生态信号强，但更偏分发/部署，不是核心功能路线图。 |
| 插件控制面能力 | [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 展示 DSH 作为 Agent 控制面的扩展潜力，值得官方关注插件 API 稳定性。 |

## 7. 用户反馈摘要

- **核心痛点**：长周期项目会话体积失控导致 OOM 与崩溃死循环；TEMP  scratch 目录泄漏可达 60GB；Windows 沙箱 Low 完整性标签导致构建产物异常且难排查。
- **使用场景**：三个月级长项目单会话、Windows 本地构建、nssm 自托管 `dsh web`、Docker 快速体验、移动端远程执行 Agent、波斯语/阿拉伯语 RTL 环境、俄语本地化环境、插件开发者。
- **不满意点**：本地 Web 认证流程复杂；`Ctrl+Alt+A` 误归档且恢复困难；桌面端版本落后仓库；RTL 布局错乱；俄语机翻改变控件语义；TRANSPORT 掩码真实认证错误，诊断体验差。
- **满意/正向信号**：社区愿意维护 Docker 镜像、开发 `dsh-berrycode` 等高级插件、提交俄语本地化审计补丁，说明生态参与意愿和扩展性受到认可。
- **情绪观察**：部分标题情绪化（如 #14494、#14134），反映本地认证与快捷键误操作已造成较强挫败感；展示条目点赞均为 0，说明反应信号弱，评论是主要反馈渠道。

## 8. 待处理积压

以下为长期开放且今日仍有更新的重要 Discussions；给定数据未见官方修复落地，建议维护者优先排查高严重度稳定性问题。

| 讨论 | 创建/更新 | 评论 | 积压原因 |
|---|---|---:|---|
| [#1762 Docker 部署](https://github.com/deepseek-ai/deepseek-harness/discussions/1762) | 2026-08-15 / 2026-12-01 | 23 | 最长活跃讨论，部署生态需求持续。 |
| [#3021 thinking 泄漏](https://github.com/deepseek-ai/deepseek-harness/discussions/3021) | 2026-08-18 / 2026-12-01 | 4 | 旧版本 rc.7 的 reasoning 泄漏问题仍开放。 |
| [#9649 Windows 沙箱 Low 完整性](https://github.com/deepseek-ai/deepseek-harness/discussions/9649) | 2026-10-14 / 2026-12-01 | 4 | 影响 Windows 构建与多工具静默故障。 |
| [#10073 TRANSPORT 掩码 PlatformAuthError](https://github.com/deepseek-ai/deepseek-harness/discussions/10073) | 2026-10-17 / 2026-12-01 | 5 | 开发者 API 诊断性差，排查成本高。 |
| [#10144 RTL 支持](https://github.com/deepseek-ai/deepseek-harness/discussions/10144) | 2026-10-18 / 2026-12-01 | 11 | 国际化可用性缺口，评论热度较高。 |
| [#10336 TEMP 60GB 泄漏](https://github.com/deepseek-ai/deepseek-harness/discussions/10336) | 2026-10-19 / 2026-11-30 | 4 | 磁盘耗尽风险，严重度高。 |
| [#12350 俄语本地化补丁](https://github.com/deepseek-ai/deepseek-harness/discussions/12350) | 2026-11-05 / 2026-12-01 | 4 | 已有社区补丁，等待官方评估。 |
| [#12708 1GB 会话 OOM 死循环](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 2026-11-09 / 2026-12-01 | 10 | 严重稳定性问题，建议最高优先级。 |

**维护建议**：短期优先处理 #12708、#10336、#9649、#10073 等稳定性/诊断问题；产品体验侧关注 #14494、#14134、#14497；国际化侧可低成本吸纳 #12350，并评估 #10144。移动端 #13724/#14617 需求强但范围大，适合放入中长期路线图讨论。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*