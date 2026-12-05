# OpenClaw 生态日报 2026-12-05

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-05 03:12 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-05）

> 说明：以下分析基于给定 GitHub 数据，其中 Issues 为评论数最多的 50 条样本，PR 为评论数最多的 30 条样本；PR 评论数字段缺失，PR 侧主要结合标签、状态与更新密度判断。

## 1. 今日速览

过去 24 小时 OpenClaw 保持高活跃：Issues 更新 500 条（新开/活跃 272，关闭 228），PR 更新 500 条（待合并 184，已合并/关闭 316），并发布 1 个新版本。PR 合并/关闭率约 **63.2%**，说明维护吞吐较高；Issues 关闭率约 **45.6%**，仍有大量活跃讨论。今日社区焦点集中在数据库损坏、更新失败、会话恢复、消息丢失与访问控制安全等稳定性议题。整体看项目迭代速度快，但 P0/P1 稳定性问题与长期 stale 积压仍是健康度主要风险。

## 2. 版本发布

### v2026.12.3

发布页：https://github.com/openclaw/openclaw/releases/tag/v2026.12.3

- **插件安装安全**：中断安装的插件在能力获批前不能加载，降低不完整安装带来的风险（#211376，感谢 @obviyus）。  
  链接：https://github.com/openclaw/openclaw/pull/211376
- **消息访问规则收紧**：WhatsApp 与 Matrix 在 allowlist 没有可用条目时拒绝消息；摘要中“linked sender”部分被截断。  
  链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.3
- **破坏性变更/迁移注意事项**：摘要未列出明确 schema 破坏性变更，但访问规则收紧可能影响依赖空 allowlist 或宽松 sender 匹配的部署；升级后应检查 WhatsApp/Matrix allowlist 配置、中断的插件安装状态及插件能力批准记录。  
  链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.3

## 3. 项目进展

今日 PR 更新 500 条，已合并/关闭 316 条，待合并 184 条。展示的高评论 PR 中，已关闭/合并的代表性进展包括：

- #212806 **修复 SSH 沙箱中多行粘贴被终端转义序列污染**，解决 `json.load(sys.stdin)` 等场景首字节被破坏的问题，已关闭。  
  链接：https://github.com/openclaw/openclaw/pull/212806
- #212769 **修复暂停流监听器在重试耗尽后仍显示旧失败状态**，已关闭。  
  链接：https://github.com/openclaw/openclaw/pull/212769
- #212770 **刷新 Control UI locales**，保持生成本地化文件同步，已关闭。  
  链接：https://github.com/openclaw/openclaw/pull/212770

在审的重要修复显示项目正集中推进安全隔离、消息可靠性与恢复体验：

- #212835 防止私有后台命令输出进入无关聊天轮次，涉及安全与消息丢失。  
  链接：https://github.com/openclaw/openclaw/pull/212835
- #212834 限制 worker 结果暂存路径，防止路径别名/规范化逃逸私有暂存目录。  
  链接：https://github.com/openclaw/openclaw/pull/212834
- #212818 修复空白密集页面 web fetch 阻塞 Gateway 的 P1 crash-loop 风险。  
  链接：https://github.com/openclaw/openclaw/pull/212818
- #206522 Telegram 自动化结果在发送中断后重发；#211390 保持 Telegram/Discord 步骤列表可见；#205730 修复 cron session turn 提前结束。  
  链接：https://github.com/openclaw/openclaw/pull/206522  
  链接：https://github.com/openclaw/openclaw/pull/211390  
  链接：https://github.com/openclaw/openclaw/pull/205730
- #212762 备份恢复后警告 agent workspace 路径失效；#212809 修复 gateway restart 后端口检查；#206558 保持排队 CLI agent run 中的插件工具可用。  
  链接：https://github.com/openclaw/openclaw/pull/212762  
  链接：https://github.com/openclaw/openclaw/pull/212809  
  链接：https://github.com/openclaw/openclaw/pull/206558

整体判断：项目今日在安全隔离、消息投递可靠性、更新/恢复体验上明显向前推进；但大量高优修复仍在等待维护者，合并压力仍集中在安全与稳定性方向。

## 4. 社区热点

Issues 侧讨论最活跃的条目集中在数据安全、更新迁移与跨平台稳定性：

- #207162 **23 评论，P0**：SQLite WAL sidecar inode 在运行中的 Gateway 下被替换，导致 B-tree 损坏与 SIGKILL。诉求是生产数据安全与数据库生命周期管理。  
  链接：https://github.com/openclaw/openclaw/issues/207162
- #205007 **20 评论，安全审查**：用户声称设备被接管，内容混杂并引用 Go 标准库路径。诉求是安全响应、许可证/代码路径审查与可验证结论。  
  链接：https://github.com/openclaw/openclaw/issues/205007
- #205456 **19 评论**：MEMORY.md/USER.md 被 memory provenance 标记为不可信后，用户不知道如何重新信任。诉求是 doctor 可操作性与记忆来源恢复路径。  
  链接：https://github.com/openclaw/openclaw/issues/205456
- #200224 **19 评论，P0**：2026.11.5 beta 拒绝已退役的 `agents.defaults.heartbeat`，但稳定版移除后又会重新启用 heartbeat。诉求是配置迁移可逆、避免隐式行为。  
  链接：https://github.com/openclaw/openclaw/issues/200224
- #140010 **18 评论，P1**：Windows 睡眠/恢复后 UI/WebSocket 重连失败 30–60 秒以上。诉求是跨平台恢复稳定性。  
  链接：https://github.com/openclaw/openclaw/issues/140010

PR 侧值得关注的高优先级条目：

- #212538 对重复自动化建议脚本化，P1，涉及成本优化与 Web UI。  
  链接：https://github.com/openclaw/openclaw/pull/212538
- #201338 让 Doctor 迁移 Codex 历史 completion 记录，解决升级后 Codex 被禁用。  
  链接：https://github.com/openclaw/openclaw/pull/201338
- #211839 允许用户从看板解绑自动化，ready for maintainer look。  
  链接：https://github.com/openclaw/openclaw/pull/211839

背后诉求：社区最关心“升级后不出事、数据不丢、消息必达、安全边界清晰”；同时自动化成本与本地模型管理开始成为路线图信号。

## 5. Bug 与稳定性

按严重程度排列（“无新 fix PR”依据 `clawsweeper:no-new-fix-pr` 标签；“相关修复在审”指存在可能相关的 OPEN PR）：

### P0 / 严重

- #207162 SQLite WAL 损坏导致 B-tree corruption 与 SIGKILL，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/207162
- #210913 Google AI Ultra OAuth 登录被 Google 403 access_denied 阻止，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/210913
- #211931 Control-UI 发起的 npm 安装更新报 no-target，CLI 路径正常，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/211931
- #140085 `ask_user` 工具无法投递到 Telegram 且 session 挂起，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/140085
- #203134 session 卡在 “SQLite session entry changed before lifecycle upsert”，仅重启 Gateway 可解，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/203134
- #200224 heartbeat 配置迁移在稳定版/测试版间产生副作用，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/200224

### P1 / 高

- #140010 Windows 睡眠恢复后 WebSocket 重连失败，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/140010
- #206032 无效后台结果 placement marker 阻塞已有 session 回复，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/206032
- #196820 Control UI 在 `Element.getAnimations()` 循环中约 100% CPU 锁死，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/196820
- #142116 重启恢复失败卡住 Telegram lane ingress，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/142116
- #101793 Signal 渠道丢弃同一 turn 中 tool call 前的 assistant 文本，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/101793
- #207930 2026.12.1 release line 缺少启动修复 #207500/#207502，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/207930
- #193028 Gateway 因大 session 慢读被 OOM 杀死，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/193028
- #203121 启动 schema 升级在监听端口前复制约 33GB/138,511 文件，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/203121
- #139082 更新后重启健康检查假阴性并留下 Gateway 停止，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/139082
- #138972 Talk realtime session 在 tool-result 往返完成前变成 “Unknown Talk session”，**无新 fix PR**。  
  链接：https://github.com/openclaw/openclaw/issues/138972

### 已有相关修复 PR 在审/已关闭

- #212818 修复 web fetch 在空白密集页面阻塞 Gateway，P1，PR 自身在审。  
  链接：https://github.com/openclaw/openclaw/pull/212818
- #212835 私有命令输出进入无关聊天，安全/消息丢失，PR 在审。  
  链接：https://github.com/openclaw/openclaw/pull/212835
- #212834 worker 结果暂存路径包含问题，安全，PR 在审。  
  链接：https://github.com/openclaw/openclaw/pull/212834
- #212796 sandbox grant 在 queued delivery/reply tool authority 中保持，安全敏感，PR 在审。  
  链接：https://github.com/openclaw/openclaw/pull/212796
- #204816 2026.11.4→2026.11.8 更新回滚/Invalid config，已关闭。  
  链接：https://github.com/openclaw/openclaw/issues/204816
- #208464 Groq 立即失败，已关闭。  
  链接：https://github.com/openclaw/openclaw/issues/208464

## 6. 功能请求与路线图信号

用户功能请求集中在会话生命周期、消息渠道体验、记忆/模型策略与自动化控制：

- #138990 前台 WebChat 长任务的可执行检查点与有界 yield，P2，等待产品决策。  
  链接：https://github.com/openclaw/openclaw/issues/138990
- #143387 Android 通知 QoL：会话感知、来源标签、跨设备抑制，P2。  
  链接：https://github.com/openclaw/openclaw/issues/143387
- #140213 多个 policy aliases 解析到同一配置模型，P2。  
  链接：https://github.com/openclaw/openclaw/issues/140213
- #151178 Active Memory 将升级决策委托给插件 provider，P2。  
  链接：https://github.com/openclaw/openclaw/issues/151178
- #137110 Telegram `sendDice` 支持，P3。  
  链接：https://github.com/openclaw/openclaw/issues/137110
- #189815 WhatsApp progress drafts / 编辑自己的消息，P2。  
  链接：https://github.com/openclaw/openclaw/issues/189815
- #200344 单向 A2A dispatch 并抑制失败回执，P2。  
  链接：https://github.com/openclaw/openclaw/issues/200344
- #187972 Codex native replay 的 preservation-safe pre-relay image budget，P1。  
  链接：https://github.com/openclaw/openclaw/issues/187972
- #103067 集中聊天会话命名并定义子代理 session 生命周期，P2。  
  链接：https://github.com/openclaw/openclaw/issues/103067

结合已有 PR 判断：

- **较可能进入下一版本**：#212538 重复自动化脚本化建议（P1、已有 PR）、#211839 自动化从看板解绑（ready for maintainer）、#212713 Settings>Models 拉取本地模型（llmman/Ollama，已有 PR 但等待作者）。  
  链接：https://github.com/openclaw/openclaw/pull/212538  
  链接：https://github.com/openclaw/openclaw/pull/211839  
  链接：https://github.com/openclaw/openclaw/pull/212713
- **中期路线图信号**：#127770 OpenAI native PDF document opt-in 等待维护者；A2A、Active Memory delegate、会话命名属于设计级议题，需要产品决策。  
  链接：https://github.com/openclaw/openclaw/pull/127770

## 7. 用户反馈摘要

基于 Issues 摘要与标签，真实痛点集中在以下场景：

- **更新与迁移不可靠**：更新失败、回滚、健康检查假阴性、heartbeat 配置迁移副作用频繁出现。用户希望升级可预测、可回滚、doctor 能给出可操作修复。  
  链接：https://github.com/openclaw/openclaw/issues/204816  
  链接：https://github.com/openclaw/openclaw/issues/139082  
  链接：https://github.com/openclaw/openclaw/issues/200224
- **数据安全与性能压力**：SQLite WAL 损坏、大库启动复制 33GB、OOM、session wedged 等生产事故影响信任。  
  链接：https://github.com/openclaw/openclaw/issues/207162  
  链接：https://github.com/openclaw/openclaw/issues/203121  
  链接：https://github.com/openclaw/openclaw/issues/193028
- **消息可靠性仍是核心诉求**：Telegram 自动化结果丢送、Signal 文本丢弃、WebChat/Telegram threadId 混用、后台结果阻塞回复。  
  链接：https://github.com/openclaw/openclaw/issues/101793  
  链接：https://github.com/openclaw/openclaw/issues/206032  
  链接：https://github.com/openclaw/openclaw/issues/198388
- **安全与隐私边界敏感**：私有后台命令输出进入无关聊天、插件安装安全、WhatsApp/Matrix allowlist 收紧引发关注。  
  链接：https://github.com/openclaw/openclaw/pull/212835  
  链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.3
- **跨平台体验不均衡**：Windows 睡眠恢复/冷启动、Norton 拦截、macOS Control UI CPU 锁死。  
  链接：https://github.com/openclaw/openclaw/issues/140010  
  链接：https://github.com/openclaw/openclaw/issues/140161  
  链接：https://github.com/openclaw/openclaw/issues/196820
- **记忆与本地模型用户需要更清晰的可观测性**：MEMORY.md/USER.md 不可信后无法恢复信任、德语召回意图缺失、estimatedPromptTokens 偏差、本地模型 observer prompt 缺少任务框架。  
  链接：https://github.com/openclaw/openclaw/issues/205456  
  链接：https://github.com/openclaw/openclaw/issues/151766  
  链接：https://github.com/openclaw/openclaw/issues/203594  
  链接：https://github.com/openclaw/openclaw/issues/211199

满意点：PR 关闭/合并量大，维护者在高评论 Issue 中持续更新；不满意点：P0/P1 问题仍长期开放，stale 标签较多，用户对升级与数据安全缺乏确定性。

## 8. 待处理积压

以下长期未关闭的重要 Issue/PR 建议维护者优先分诊：

- #140010 P1，Windows 睡眠/恢复 WebSocket 重连失败，2026-09-06 创建，18 评论，仍 OPEN，无新 fix PR。  
  链接：https://github.com/openclaw/openclaw/issues/140010
- #140085 P0，`ask_user` Telegram 投递失败并挂起，2026-09-06 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/140085
- #139082 P1，更新后健康检查假阴性，2026-09-05 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/139082
- #138972 P1，Talk realtime session 变成 Unknown，2026-09-05 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/138972
- #140161 P1，Windows 计划任务冷启动挂起/静默退出，2026-09-06 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/140161
- #151766 P2，Active Memory 缺少德语召回意图，2026-09-18 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/151766
- #155908 P2，memory-wiki 编译缓存清理超时导致语料不可用，2026-09-22 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/155908
- #103067 P2，会话命名与子代理生命周期未集中定义，2026-07-09 创建，15 评论，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/103067
- #137110 P3，Telegram `sendDice` 支持，2026-09-03 创建，仍 OPEN。  
  链接：https://github.com/openclaw/openclaw/issues/137110
- PR #127770，OpenAI native PDF document opt-in，2026-08-22 创建，仍 OPEN 等待维护者。  
  链接：https://github.com/openclaw/openclaw/pull/127770

**积压提醒**：待合并 PR 仍有 184 条；长期积压集中在 Windows 稳定性、更新健康检查、会话恢复与记忆/本地模型体验。建议维护者按 P0/P1 与 stale 时间排序，优先清理可能影响数据安全、升级成功率和跨平台可用性的条目。

---

## 横向生态对比

> 口径说明：各项目统计口径不同（部分为 Issues/PR 更新量，DeepSeek Harness 为 Discussions），下表用于量级与结构对比，不宜直接做绝对排名。

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已从“功能扩张”进入“运行时可靠性、安全边界与生态治理”并行阶段：高频迭代仍在继续，但 PR 评审吞吐、升级迁移、数据安全成为共同瓶颈。社区诉求正从“能不能用”转向“升级不丢数据、消息必达、凭证不泄露、上下文可追溯、成本可解释”。多渠道路由、插件生态、桌面/Web/Gateway 多入口一致性持续扩张，但安全与稳定性修复正在吞噬越来越多维护资源。发版可见性、P0 闭环速度和关闭理由透明度，正成为项目信任度的重要指标。

## 2. 各项目活跃度对比

| 项目 | 今日 Issues 更新（活跃/关闭） | 今日 PR 更新（待合并/合并关闭） | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500（272/228） | 500（184/316） | 1 个正式版 | 高活跃、高吞吐；PR 合并/关闭率约 63.2%，Issue 关闭率约 45.6%。风险在 P0/P1 稳定性与 stale 积压 |
| **Zeroclaw** | 20（19/1） | 50（47/3） | 0 | 高强度开发，安全治理积极；但 47 条待合并、S1 #9421 逾 4 个月，缺陷响应偏慢 |
| **PicoClaw** | 2（2/0） | 7（3/4） | 0 | 低-中维护状态；清理历史积压，但社区互动低，stale 策略误伤有效修复 |
| **QwenPaw** | 18（16/2） | 39（29/10） | 0 | 高活跃，待合并:关闭约 2.9:1；beta 存储膨胀、历史游标、tool-call 执行风险集中 |
| **hermes-agent** | 500（471/29） | 500（334/166） | 1 个 canary | 超高频活跃，但 Issue 关闭率仅约 6.2%；上下文压缩/记忆架构为绝对热点，吞吐偏紧 |
| **AstrBot** | 9（7/2） | 39（32/7） | 0 | 高活跃、修复响应快；ChatUI PR 集中且评审瓶颈，平台适配与资源泄漏风险需关注 |
| **DeepSeek Harness** | Issues/PR 未启用；Discussions 120 更新 | — | 0 | 社区高活跃、交付可见度低；会话 OOM、计费信任、插件依赖问题形成 P0/P1 积压 |

## 3. OpenClaw 在生态中的定位

**优势：规模与维护吞吐显著领先。** OpenClaw 今日 Issues/PR 更新均达 500 条，并发布正式版；PR 合并/关闭率约 63.2%，Issue 关闭率约 45.6%。同为 500 条量级的 hermes-agent，Issue 关闭仅 29 条、待合并 PR 达 334 条，说明 OpenClaw 在“高活跃”之外具备更强的关闭/合并吞吐。除 hermes-agent 外，OpenClaw 的 Issue/PR 更新量约为其余项目的 10–70 倍，社区规模处于核心参照地位。

**技术路线差异：Gateway 中心化全栈平台。** OpenClaw 以 Gateway、多渠道路由、插件沙箱、Control UI、Doctor、cron/自动化、A2A 等构成较完整的产品化运行时；相比 Zeroclaw 更偏安全身份与运行时模块化，PicoClaw 更轻量 Web/provider 接入，AstrBot 更偏 IM 机器人平台，hermes-agent 更偏桌面端+压缩/记忆 RFC，OpenClaw 的优势是覆盖面和发布节奏，短板是 P0/P1 数据安全、更新失败、消息可靠性和 stale 积压长期并存。

**社区规模对比：** OpenClaw 与 hermes-agent 同属超高频层，但 OpenClaw 的关闭吞吐和正式发版更稳定；Zeroclaw、QwenPaw、AstrBot 处于中高强度层，PR 更新量约为 OpenClaw 的 1/10–1/13；PicoClaw 为轻量维护层；DeepSeek Harness 无 PR 机制，以 Discussions 驱动，社区热度高但交付可见度低。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求/证据 |
|---|---|---|
| **会话/存储可靠性** | OpenClaw、QwenPaw、DeepSeek Harness、hermes-agent、Zeroclaw、AstrBot | OpenClaw SQLite WAL 损坏、大 session OOM；QwenPaw transcript 膨胀约 30 倍、历史游标 400；DeepSeek 约 1GB 会话 OOM 后死循环；hermes 上下文丢失/Kanban WAL 损坏；Zeroclaw 不完整响应误报成功；AstrBot shell 僵尸耗尽 PID。诉求是数据不丢、恢复熔断、存储压缩/归档、资源上限。 |
| **消息必达与渠道一致性** | OpenClaw、QwenPaw、AstrBot、hermes-agent、PicoClaw、Zeroclaw | OpenClaw Telegram/Signal/WhatsApp/Matrix 丢消息与 allowlist 收紧；QwenPaw QQ 流式与 tool-call 未执行；AstrBot QQ 频道 304049 限频、微信登录卡死；hermes Signal/WhatsApp/Google Chat 适配碎片化；PicoClaw Web 长会话卡顿；Zeroclaw 非 CLI 场景技能闭环失效。 |
| **安全边界与最小权限** | OpenClaw、Zeroclaw、hermes-agent、DeepSeek Harness、AstrBot | OpenClaw 插件安装安全、私有后台输出隔离、worker 暂存路径；Zeroclaw 凭证不外泄 RFC、紧急停止、MCP 描述清洗、OIDC 刷新令牌；hermes 审批器结合用户意图；DeepSeek 插件 T0–T3 自主等级、沙箱 ACL；AstrBot 工具审批与会话权限。 |
| **上下文/记忆可追溯** | hermes-agent、OpenClaw、QwenPaw、DeepSeek Harness | hermes #143379 达 129 评论，核心是压缩后保留来源、可重读；OpenClaw MEMORY.md/USER.md provenance 不可信后难恢复；QwenPaw 聊天修订存储压缩；DeepSeek 只读历史不应激活 Agent、需要步数/成本上限。 |
| **升级迁移与 Doctor 可操作性** | OpenClaw、Zeroclaw、QwenPaw、hermes-agent、AstrBot | OpenClaw heartbeat 配置迁移副作用、更新失败、doctor 可操作性；Zeroclaw `config migrate` 生成无法加载配置；QwenPaw beta 历史兼容；hermes PyPI wheel/doctor 误报、per-profile systemd 过期；AstrBot 升级后 `/llm` 报错。 |
| **插件/provider 生态治理** | OpenClaw、DeepSeek Harness、AstrBot、QwenPaw、Zeroclaw、PicoClaw | OpenClaw 插件安装安全；DeepSeek 缺 `zod` 依赖、重复包阻塞会话；AstrBot 插件 WebUI 通知 API、配置默认值校验；QwenPaw 插件热重载后工具失效；Zeroclaw MCP 工具描述清洗；PicoClaw MiniMax-M4/AI-ML API 准入。 |
| **成本与模型路由透明** | DeepSeek Harness、hermes-agent、OpenClaw、PicoClaw、QwenPaw | DeepSeek 未配置却被扣费、无步数上限；hermes `max_tokens`/`api_mode`/`context_length` 静默丢弃；OpenClaw 自动化成本与本地模型管理；PicoClaw provider 预设；QwenPaw decision-model 选择器不一致。 |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | Gateway、多渠道路由、插件沙箱、Control UI、Doctor、cron/自动化 | 自托管重度用户、团队、跨渠道个人助手 | Gateway 中心化全栈运行时，强调渠道矩阵、插件安全与运维诊断 |
| **Zeroclaw** | 身份访问、最小权限、紧急停止、MCP 安全、运行时模块化 | 安全敏感企业、运维/平台团队 | crate/运行时拆分、wasmtime 安全栈、SOP/cron 与凭证治理 |
| **PicoClaw** | 轻量 Web 聊天、OpenAI 兼容 provider、模型预设 | 个人/小团队、Web 入口用户 | 轻量前端+provider 适配，追求低部署成本与快速接入 |
| **QwenPaw** | AgentScope 生态、企业 Platform-Worker、QQ/飞书渠道、ChatUI | 企业落地、多用户/渠道运营 | 企业扩展接口、渠道能力与聊天存储优化并行 |
| **hermes-agent** | 桌面端、Gateway/Webapp、上下文压缩、记忆/RFC、i18n | 长会话重度用户、编码工作流、桌面用户 | 桌面+Gateway 双线，压缩/记忆架构讨论驱动，canary 发布 |
| **AstrBot** | IM 机器人平台、ChatUI、插件、多平台适配 | QQ/Telegram 等机器人运营者、插件开发者 | 机器人消息链路+ChatUI+插件生态，平台适配层复杂 |
| **DeepSeek Harness** | 桌面 Harness、插件生态、Agent 自主等级与策略治理 | DeepSeek 模型用户、桌面重度用户、插件开发者 | 无 PR 机制，Discussions 驱动；插件权限/状态机/防火墙由社区先行探索 |

## 6. 社区热度与成熟度

| 层级 | 项目 | 阶段判断 | 依据 |
|---|---|---|---|
| **超高频、快速迭代+质量巩固并行** | OpenClaw | 规模化产品化阶段，吞吐强但稳定性债务显性化 | 500/500 更新、1 正式版、PR 关闭率高；P0/P1 与 stale 并存 |
| **超高频、架构攻坚/质量巩固** | hermes-agent | 大型 RFC 与压缩架构攻坚期 | 500/500 更新，但 Issue 关闭率约 6.2%；#143379 单帖 129 评论 |
| **中高强度、技术债偿还/安全重构** | Zeroclaw | 安全与运行时架构重构期 | 50 PR、47 待合并；安全 RFC 集中，S1 长期未决 |
| **中高强度、beta 质量巩固+企业扩展** | QwenPaw | beta 回归治理与企业化落地并行 | 39 PR、29 待合并；存储/历史/tool-call 风险集中 |
| **中高强度、功能迭代+稳定性修复** | AstrBot | ChatUI/插件功能快速推进，平台稳定性补课 | 39 PR、ChatUI PR 集中；QQ/微信适配与 PID 泄漏待收敛 |
| **轻量维护、积压清理** | PicoClaw | 维护状态，社区偏冷 | 2 Issues/7 PR；清理历史 PR，但 stale 误伤有效修复 |
| **特殊：社区活跃但交付可见度低** | DeepSeek Harness | 早期/预发布，稳定性与信任风险偏高 | Discussions 120 更新、0 Release；P0 会话 OOM 与计费争议积压 |

## 7. 值得关注的趋势信号

1. **可靠性成为生产化分水岭。** 数据不丢、崩溃恢复熔断、消息必达、升级可回滚，已与模型能力同等重要；开发者应优先建设存储预检、恢复安全模式、失败重发和迁移回滚测试。
2. **安全左移：从模型对齐转向运行时权限。** 凭证不进入模型上下文、secret 引用、工具审批、插件沙箱、MCP 描述清洗、依赖锁定，正在成为 Agent 平台标配；默认拒绝应替代默认放行。
3. **上下文工程从“压缩”升级为“可追溯压缩+预算治理”。** 社区不再满足于摘要压缩，而要求来源保留、可重读、时间线一致、步数/token/成本上限；开发者应把压缩设计成可审计的数据链，而非一次性文本裁剪。
4. **多入口一致性是下一阶段体验短板。** CLI/cron 之外，WebUI、webhook、Matrix、QQ、Telegram、Gateway 轮次中的技能学习、消息路由、thread/session 隔离仍不均衡；需要统一事件模型与权限上下文。
5. **升级/迁移/Doctor 正成为核心竞争力。** 配置迁移不可逆、健康检查假阴性、doctor 误报会直接侵蚀升级信心；建议将迁移测试、诊断命令和关闭理由纳入发布门禁。
6. **插件生态进入治理期。** 依赖缺失、重复包、热重载失效、权限清单缺失、provider 准入标准不清，说明插件从“能装”走向“可管、可回滚、可审计”是必然路径。
7. **成本透明与模型路由透明度受关注。** 计费归因、默认不回退个人凭证、`max_tokens`/`api_mode` 不静默丢弃、本地模型兼容，将影响重度用户和企业的采用决策。
8. **社区运营本身成为健康度指标。** stale 策略误伤、PR 积压、关闭理由不透明、发版可见性低，都会放大“项目是否停滞”的感知；维护者应把评审吞吐、关闭说明和 Release Note 当作产品能力经营。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报

**日期：2026-12-05** ｜ 数据窗口：过去 24 小时

---

## 1. 今日速览

今日项目保持**高强度开发节奏**：过去 24 小时共有 20 条 Issue 更新（19 条新开/活跃、1 条关闭）与 **50 条 PR 更新**（47 条待合并、3 条已合并/关闭），无新版本发布。核心推进方向有两条：一是 @NiuBlibing 发起的 **原生会话源（native session source）重构系列 PR**（#13063–#13070，约 6 个 XL 级 PR 协同推进），二是围绕**安全与身份访问（identity-access）**的多项 RFC 与修复（紧急停止、OIDC 刷新令牌移交、MCP 工具描述清洗、wasmtime RUSTSEC 升级）。整体活跃度处于高位，但 PR 积压（47 条待合并）与长尾 Bug（如 #9421 已挂起逾 4 个月）值得关注。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日合并/关闭的 PR 数量有限（3 条），但方向性明确：

| PR | 状态 | 推进内容 |
|---|---|---|
| [#12688](https://github.com/zeroclaw-labs/zeroclaw/pull/12688) | ✅ 已关闭 | **CI 稳定性**：统一 Linux CI、macOS/Windows 定时测试等 8 处 nextest 安装流程，改用 SHA 固定的 `taiki-e/install-action v2.90.8`，消除手工下载的解压环节 |
| [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) | ✅ 已关闭（Issue） | **状态上报修复**：`GET /api/status` 与 Web 仪表盘此前误报 `sqlite`，实际已使用 PostgreSQL；该 S2 降级问题已关闭 |

此外，**待合并 PR 中已形成清晰的架构主线**：

- **原生会话执行重构（#13063–#13070）**：为 `AgentBuilder`/`Agent` 引入宿主侧 `SessionExecutionPort` 绑定，将已准入的会话执行上下文跨 RPC / Gateway WebSocket / Channel 任务边界传递，解决 Tokio task-local 无法跨任务继承的问题。这是对运行时架构的一次系统性梳理。
- **紧急停止安全机制（#12797）**：修复 `zeroclaw estop` 写入状态文件却无人读取的问题，由运行中的 daemon 接管紧急停止状态，并接入 cron、SOP、工具分发等关键路径，属 `fix(security)!` 破坏性变更，是 #9390 第一阶段。
- **依赖安全（#13066）**：针对 2026-12-04 发布的 17 条 RUSTSEC 公告，将 `wasmtime` 栈升级至 48.0.11。
- **MCP 安全加固（#12950）**：对来自外部 MCP 服务器的工具描述进行脱敏、控制字符清洗与长度约束。

**整体评价**：项目在“运行时模块化 + 安全边界收紧”上持续推进，架构层重构占比高，功能净新增相对有限，属于典型的**技术债偿还期**。

---

## 4. 社区热点

| 排名 | 条目 | 互动量 | 核心诉求 |
|---|---|---|---|
| 1 | [#12422 RFC: Scoped use of operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | 17 评论 | 让运维（operator）授权 Agent 对某服务执行任务，而**不向模型、聊天、技能文本或通用工具泄露底层凭证** |
| 2 | [#11332 Skill review/creation never run for channel/webhook/gateway turns](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | 8 评论 | 学习闭环（技能审查/创建）只在 CLI/cron 生效，Matrix、webhook、Gateway Web UI 场景完全失效 |
| 3 | [#12373 Write-only WebUI credential management and scoped secret references](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 6 评论 | WebUI 凭据只写（write-only）+ 作用域化 secret 引用；内含 2026-12-04 的依赖关系图，明确多项下游工具开发被**暂停等待维护者决策** |
| 4 | [#9421 Incomplete terminal responses can be reported as successful](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | 5 评论 | S1 工作流阻塞：provider 未给出可信最终答案时，runtime/委派仍向调用方报告成功 |
| 5 | [#12697 Split zeroclaw-runtime into smaller crates](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 4 评论 + 1 👍 | 将 `crates/zeroclaw-runtime` 拆分为更小 crate，协调拆分顺序与负责人 |

**分析**：@CastelloBrancoTecnologia 一人贡献了榜单中的 3 条（#12422、#12373 及相关 RFC），**“最小权限 + 凭证不外泄”已成为社区最集中的诉求**。这条线不仅影响安全模型，也直接阻塞了 Remote Files（#12690）、Wazuh（#12447）等下游工具的开发——#12373 中已显式标注“Further downstream tool development is paused”。#11332 则暴露了**非 CLI 场景下 Agent 学习能力缺失**的结构性问题。

---

## 5. Bug 与稳定性

按严重程度排列（数据来自今日 20 条 Issue 更新）：

### S1 — 工作流阻塞
- **[#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421)** 不完整的终端响应被报告为成功（`priority:p1`，`status:in-progress`，`risk:high`）
  - 状态：**进行中，暂无对应 fix PR**；该 Issue 创建于 2026-07-27，已持续超过 4 个月，是当前最需要关注的稳定性风险。

### S2 — 功能降级
- **[#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332)** 技能审查/创建在 channel、webhook、gateway 轮次中不运行（`risk:high`）——**未见 fix PR**
- **[#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944)** `config migrate` 同时保留 `channels` 与 `channels_config`，迁移结果无法加载——**未见 fix PR**
- **[#12619](https://github.com/zeroclaw-labs/zeroclaw/issues/12619)** Gateway 会话状态写入失败时 `running` 状态残留至重启，且 Stop 无法清除——**未见 fix PR**
- **[#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)** 状态/仪表盘误报内存后端（**✅ 已关闭**，见第 3 节）

### S3 — 次要问题
- **[#12746](https://github.com/zeroclaw-labs/zeroclaw/issues/12746)** 页面重连后，轮次结束聊天输入框未恢复焦点
- **[#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958)** Live Logs 首次请求失败后界面持续空白，需手动刷新
- **[#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)** 被中断的技能创建会留下空目录，永久占用该技能名（自 #12845 引入的回归）

**整体判断**：今日无新增崩溃类 Bug，问题以**功能降级与状态一致性**为主；S1 问题长期悬而未决是主要健康度扣分项。

---

## 6. 功能请求与路线图信号

| 功能请求 | 信号强度 | 依据 |
|---|---|---|
| **作用域凭证与 secret 引用体系**（[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)、[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)） | ⭐⭐⭐ 强 | 讨论最活跃，已有明确依赖关系图，且被多个下游功能引为前置条件；配套 PR #12986（OIDC refresh-grant 移交）已落地基础 |
| **Remote Files 工具**（[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)） | ⭐⭐ 中 | 依赖凭证授权体系，短时间内难以独立推进 |
| **Wazuh SIEM 调查工具**（[#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)） | ⭐⭐ 中 | 同上，复用 ZeroClaw 授权与 secret 引用 |
| **每 Agent 隔离开发构建运行器**（[#12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494)） | ⭐⭐ 中 | 安全类 RFC，涉及不可信代码执行隔离 |
| **会话体验增强**（[#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285) 重命名、[#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) 主题摘要） | ⭐⭐⭐ 强 | 轻量、低风险、用户感知明显，最可能被优先纳入近期版本 |
| **插件命名一致性测试**（[#12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960)） | ⭐⭐ 中 | 测试补全类任务，易落地 |

**结论**：下一版本最可能落地的功能是 **WebUI 凭证管理 + 会话体验改进**；而 Remote Files、Wazuh 等工具需等待 #12373 的前置决策解锁。

---

## 7. 用户反馈摘要

从 Issues 评论中提炼的真实痛点：

- **“凭证不得进入模型上下文”是刚性需求**：运维人员希望授权 Agent 执行任务，但绝不能让服务凭证出现在聊天、技能文本或通用工具中（#12422、#12373）。这是企业场景落地的硬门槛。
- **非 CLI 场景被系统性忽视**：通过 Matrix / webhook / Gateway Web UI 使用 Agent 的用户，发现技能自学习闭环完全失效（#11332），说明多入口一致性仍是短板。
- **配置迁移数据损坏风险**：`config migrate` 产生无法加载的结果（#12944），对升级用户影响直接，属于**升级路径可信度**问题。
- **多后端配置的可观测性缺陷**：PostgreSQL 实际生效但界面显示 sqlite（#12802），反映 UI 与运行时状态解耦不彻底。
- **UI 细节仍需打磨**：聊天框焦点丢失、Live Logs 空白、会话难以辨认——说明从“能用”到“好用”仍有距离。

**用户满意度信号**：核心贡献者持续提交高质量 RFC，说明长期用户黏性高；但多个功能因安全前置未决而被**主动暂停**，短期内可能带来“迭代停滞”的观感。

---

## 8. 待处理积压

以下条目长期未闭环，建议维护者优先关注：

| 条目 | 创建时间 | 停留时长 | 风险等级 | 备注 |
|---|---|---|---|---|
| [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) 不完整响应误报成功 | 2026-07-27 | **约 4 个月+** | S1 / p1 / high | `status:in-progress` 但无 fix PR，最需推进 |
| [#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285) ZeroCode 会话重命名 | 2026-08-23 | 约 3.5 个月 | 低 | 轻量需求，适合作为新人任务 |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) 接收方自主会话消息 Tracker | 2026-09-25 | 约 2 个月 | high | 安全/架构类大 tracker，需分阶段推进 |
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) 非 CLI 场景技能闭环失效 | 2026-10-01 | 约 2 个月 | S2 / high | 影响面广，`status:accepted` 但无 PR |
| [#11677](https://github.com/zeroclaw-labs/zeroclaw/issues/11677) SOP 恢复后工具权限缺失 | 2026-10-12 | 约 1.5 个月 | 中 | 涉及 SOP 契约需明确定义 |
| [#12319](https://github.com/zeroclaw-labs/zeroclaw/issues/12319) XMPP 重复 crate 允许清单 | 2026-11-09 | 约 1 个月 | 中 | **阻塞 #11847 合并**，需维护者明确决策 |

**重点关注**：**#9421（S1 长期挂起）** 与 **#12319（显式阻塞其他 PR 合并）** 是当前最需要决策的两个节点；前者关系核心可靠性，后者关系依赖治理流程能否闭环。

---

## 项目健康度小结

| 维度 | 评估 | 说明 |
|---|---|---|
| 开发活跃度 | 🟢 高 | 50 条 PR / 24h，多人协同（NiuBlibing、tidux、joalvaradon、CastelloBrancoTecnologia 等） |
| 合并吞吐 | 🟡 中等 | 47 条待合并 vs 3 条已合并，积压偏大 |
| 安全治理 | 🟢 积极 | wasmtime RUSTSEC、紧急停止、MCP 清洗、OIDC 同步推进 |
| 缺陷响应 | 🟡 偏慢 | S1 #9421 逾 4 个月未决；S2 多项无 fix PR |
| 需求收敛 | 🟢 清晰 | 凭证/权限体系为主导主线，社区共识度高 |
| 发布节奏 | 🟡 观望 | 今日无发布，重构期属正常现象 |

> 报告基于 2026-12-05 当日 GitHub 公开数据生成，所有条目均附原始链接，便于复核。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**报告日期：2026-12-05** ｜ 数据窗口：过去 24 小时 ｜ 数据源：github.com/sipeed/picoclaw

---

## 1. 今日速览

今日 PicoClaw 处于**低-中活跃度的维护状态**：过去 24 小时无新版本发布，无新开 Issue，2 条既有 Issue 有新活动，7 条 PR 有更新（3 条待合并、4 条已关闭/合并）。最值得注意的变化是**积压清理**——3 条自 2026 年 3 月起长期挂起的「批量合并型」PR（#1559、#1560、#1551）与 1 条 4 月的 CI 类 PR（#2516）在同一天被关闭，说明维护者正在处理历史积压。产品质量层面，Web 聊天界面输入卡顿问题（#3475）已有对应修复 PR（#3476）在排队，但两者均被打上 `stale` 标记，回收节奏偏慢。整体判断：**项目健康度正常，但社区互动强度偏低，贡献闭环效率有待提升。**

| 指标 | 数值 | 评价 |
|---|---|---|
| Issues 更新 | 2（新增/活跃 2，关闭 0） | 偏低 |
| PR 更新 | 7（待合并 3，已关闭/合并 4） | 中等 |
| 新版本发布 | 0 | — |
| Issue 评论总量 | 3 条 | 极低 |
| 关键修复在途 | 2（Web 卡顿、DDG 抓取） | 正向 |

---

## 2. 版本发布

今日**无新版本发布**，最新稳定版本仍为 Issue #3475 中用户反馈的 **v0.3.1**。暂无破坏性变更与迁移注意事项需要说明。

---

## 3. 项目进展

今日 PR 侧共有 4 条完成闭环，全部为**关闭/合并**状态：

- **[#1559](https://github.com/sipeed/picoclaw/pull/1559) [CLOSED] fix: merge PR #1327 #1319 #1318 #1313**
- **[#1560](https://github.com/sipeed/picoclaw/pull/1560) [CLOSED] fix: merge PR #1312 #1311 #1308**
- **[#1551](https://github.com/sipeed/picoclaw/pull/1551) [CLOSED] fix: merge PR #1428 #1422 #1417**
- **[#2516](https://github.com/sipeed/picoclaw/pull/2516) [CLOSED] chore(ci): disable scheduled sync-rebase trigger**（移除 sync-rebase 工作流的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动触发能力）

**解读：** 前 3 条 PR 由同一作者 @xuwei-xy 于 2026-03-14 同日创建，属于将多个旧 PR 打包合并的「聚合型」PR，挂起约 9 个月后在今日统一关闭。这更像是**维护者批量清理历史 PR 队列的动作**，而非新增功能交付。需要提醒的是，数据源仅显示为 `CLOSED`，无法区分是否为「合并后关闭」还是「直接拒绝关闭」，建议维护者在 PR 中补充关闭理由，以便社区追溯这批修复（#1308–#1428 共 10 条）的最终去向——这些修复是否已通过其他途径落地，直接关系到用户侧的缺陷覆盖率。

**净推进度评估：** 今日实际代码层新增能力为 0（3 条功能/修复 PR 仍在待合并队列），主要为**仓库维护性收益**而非功能性收益。

---

## 4. 社区热点

今日讨论量整体偏低，热度 Top 2 如下：

**① [#3475](https://github.com/sipeed/picoclaw/issues/3475) [OPEN][stale][BUG] Web 端输入显著卡顿** — 2 条评论，今日 Issue 评论数最高
作者 @momomobinx。环境：PicoClaw v0.3.1、deepseek 提供方、Ubuntu 22.04 服务端 + Windows Chrome、web 频道。值得注意的是，**同一作者已在同一天提交修复 PR [#3476](https://github.com/sipeed/picoclaw/pull/3476)**，形成「报障 + 自修」的完整闭环。

**② [#3484](https://github.com/sipeed/picoclaw/issues/3484) [OPEN][Feature] 将 AI/ML API 添加为具名 OpenAI 兼容提供方** — 1 条评论
作者 @Lookoff-AIMLAPI，为 aimlapi.com 官方团队成员。诉求：聚合 10,000+ 模型与 MCP 工具、40 万+ 用户的平台希望成为 PicoClaw 的**具名内置提供方**，使用户在 Web UI 中可直接选择模型，而无需手动填写 OpenAI 兼容端点。

**背后诉求分析：** 两个热点分别对应 PicoClaw 的两条主线——**Web 前端的性能体验**与**模型接入层的可扩展性**。#3484 属于典型的「供应商主动接入」型需求，成本低、收益明确，但同时需要评估对内置 provider 列表的维护负担与商业中立性。

---

## 5. Bug 与稳定性

| 严重度 | 条目 | 状态 | 是否有 Fix PR |
|---|---|---|---|
| **中-高** | [#3475](https://github.com/sipeed/picoclaw/issues/3475) Web 聊天界面输入卡顿/掉帧，长会话下打字明显延迟 | OPEN（`stale`，已挂起 1 周） | ✅ 已有 [#3476](https://github.com/sipeed/picoclaw/pull/3476)（同为 `stale`，待合并） |
| **中** | DuckDuckGo 搜索结果摘要与链接错位（首条无摘要时，第二条文本会挂到第一条 URL 下）| 由 [#3483](https://github.com/sipeed/picoclaw/pull/3483) 描述 | ✅ 修复 PR 已就绪，待合并 |

**#3475 根因（据 #3476 描述）：** 每次草稿编辑都会触发整个聊天页面更新，导致历史消息重复渲染、Markdown 解析与语法高亮反复执行；在开启 reasoning 与工具输出可见的长会话中尤为明显。修复方案为将草稿状态下沉到 `ChatComposer` 组件，实现**输入态与消息渲染的隔离**——这是一次合理的渲染边界收敛，预计可显著改善长会话交互体验。

**风险提示：** 该 Bug 影响面覆盖所有 Web 频道用户，且 v0.3.1 为当前线上版本，属于**用户可感知的体验类缺陷**。修复 PR 从 11-27 提交至今仍未合并，建议提升优先级。

---

## 6. 功能请求与路线图信号

**① MiniMax-M4 直接提供方支持 —— 已有 PR，最可能落地**
[#3485](https://github.com/sipeed/picoclaw/pull/3485) [OPEN] feat: support MiniMax-M4 in the direct provider（@octo-patch，12-04 新建）
背景：当前 MiniMax 直接提供方在构造请求时会丢弃 `thinking_level`，且在返回工具结果时剥离模型推理内容。该 PR 将 MiniMax-M4 作为**可选预设**加入，并在 launcher 中作为推荐模型呈现。属于「模型适配 + 缺陷修复」二合一，改动面可控，**纳入下一版本的概率较高**。

**② AI/ML API 具名提供方 —— 需求明确，但需产品决策**
[#3484](https://github.com/sipeed/picoclaw/issues/3484)。技术上仅需在 OpenAI 兼容层注册一个具名条目，实现成本低；但涉及第三方聚合平台的品牌露出与列表治理策略，建议维护者明确「内置 provider 准入标准」。

**③ Web UI 性能优化（渲染隔离）—— 已由 #3476 覆盖**
若 #3476 合入，可作为 Web 前端后续优化的范式（状态局部化、避免全页重渲染），建议纳入前端贡献指南。

---

## 7. 用户反馈摘要

- **使用场景画像**：从 #3475 的环境信息可提炼典型部署形态——**服务端部署于 Ubuntu 22.04，客户端通过 Windows Chrome 访问 Web 界面，模型走 deepseek**。这说明 Web 频道是中重度用户的主力入口之一，其性能表现直接影响核心体验。
- **不满意点（体验）**：长会话 + reasoning/工具输出可见时输入卡顿，属于**高频、可复现、影响日常使用**的痛点。用户自建修复 PR，反映其对项目的投入意愿，但也侧面说明**官方在 Web 渲染性能上缺少前置优化与回归测试**。
- **满意/建设性反馈（生态）**：@Lookoff-AIMLAPI 主动申请接入，表明 PicoClaw 的 OpenAI 兼容层设计已被外部模型聚合平台视为**值得适配的客户端**，属于正向生态信号。
- **反馈渠道观察**：今日 Issue 评论总计仅 3 条，社区讨论氛围偏冷；`stale` 标记在 7 天内即触发（#3475/#3476 均在 11-27 创建、12-04 已标 stale），**自动化回收策略可能过激**，容易使有效修复被误伤。

---

## 8. 待处理积压

**① [#3475](https://github.com/sipeed/picoclaw/issues/3475) + [#3476](https://github.com/sipeed/picoclaw/pull/3476)（双双 `stale`）**
用户报障与配套修复同时进入 stale 状态，是最需要人工介入的一组。建议维护者：优先 Review #3476 → 合入 → 关闭 #3475 并解除 stale，避免贡献者流失。

**② [#3483](https://github.com/sipeed/picoclaw/pull/3483) DuckDuckGo 摘要错位修复（Open 3 天）**
涉及检索结果的**数据正确性**问题（摘要张冠李戴），影响 Agent 输出可信度，建议尽快排期 Review。

**③ [#1559](https://github.com/sipeed/picoclaw/pull/1559) / [#1560](https://github.com/sipeed/picoclaw/pull/1560) / [#1551](https://github.com/sipeed/picoclaw/pull/1551) 已关闭但结论不透明**
这 3 条聚合型 PR 覆盖 #1308–#1428 共约 10 个原始修复，挂起近 9 个月后才关闭。**建议维护者补充说明每条原始修复的最终处置结果**（已合并/被替代/不予采纳），否则社区难以判断相关缺陷是否真正修复，也会削弱后续贡献者的信心。

**④ [#3484](https://github.com/sipeed/picoclaw/issues/3484) 尚无维护者回应**
外部平台接入请求若长期无响应，容易给出「生态不开放」的信号，建议至少给出明确的产品态度或准入规范。

---

### 健康度小结

| 维度 | 评估 |
|---|---|
| 交付节奏 | ⚠️ 待合并队列 3 条、今日无功能 PR 合入，release 停滞 |
| 缺陷响应 | ⚠️ 修复 PR 齐备但合并链路慢，stale 策略误伤有效工作 |
| 社区生态 | ✅ 外部平台主动接入、用户主动提 PR，信号正向 |
| 积压治理 | ✅ 今日清理 4 条历史 PR，方向正确但需补齐结论透明度 |

**建议维护者今日三项动作：** ① Review 并合入 #3476，解除 #3475/#3476 的 stale 状态；② 给 #3483、#3485 明确排期；③ 在 #1559/#1560/#1551 中补充关闭理由与原始修复去向。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报｜2026-12-05

> 数据窗口：过去24小时。Issues 更新 18 条（新开/活跃 16、已关闭 2）；PR 更新 39 条（待合并 29、已合并/关闭 10）；新版本发布 0 个。PR 评论数字段缺失，社区热度排序以 Issues 的明确评论/点赞数据为主。

## 1. 今日速览

- 项目维持高活跃：过去24小时 39 条 PR 更新、18 条 Issue 更新，但待合并 PR 达 29 条，已合并/关闭 10 条，待审队列压力明显。[项目主页](https://github.com/agentscope-ai/QwenPaw)
- `v2.3.1-beta.2` 相关回归风险集中出现：历史游标 400、会话面板空白、transcript 存储膨胀约 30 倍等问题值得优先分诊。[#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)
- 社区讨论最集中的是企业版 Platform-Worker 与上游整合，反映外部团队已基于 QwenPaw 做企业化落地，并希望明确扩展接口与 PR 拆分路径。[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- 健康度判断：贡献活跃度高，但合并推进中等偏慢；核心稳定性修复多仍在待合并或未提交 PR 状态，建议将 beta 存储/历史回归和 tool-call 执行正确性列为近期最高优先级。

## 2. 版本发布

今日无新版本发布，无破坏性变更或迁移事项。`v2.3.1-beta.2` 的安装验证跟踪 Issue 仍开放。[#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)

## 3. 项目进展

- QQ C2C 流式消息支持 PR 已关闭，属于渠道能力的重要增量，补齐 QQ 渠道流式回复能力。[#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409)
- README Console 截图更新已关闭，覆盖英/中/日/俄/越五语言 README，改善新用户第一屏体验。[#9066](https://github.com/agentscope-ai/QwenPaw/pull/9066)
- 两个 Issue 今日关闭：一个涉及对话无答复、Ctrl+C 复制与 UI 流畅度；另一个涉及 decision-model 选择器与 resolver 白名单不一致。[#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521) [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)
- 关键待合并 PR 包括聊天修订存储压缩、无状态流式过载错误重试、渠道响应路由容量回收等，均有较强稳定性价值，但尚未合并。[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) [#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) [#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)
- 量化看，当前窗口 PR 合并/关闭占比约 25.6%（10/39），但待合并:已关闭约为 2.9:1；可见增量以渠道、文档和问题清理为主，核心稳定性改进仍需加速进入合并队列。

## 4. 社区热点

- **企业版上游整合讨论最热**：`#8959` 有 5 条评论、2 个赞，提出企业版 Platform-Worker 已实际部署运行，希望维护团队 Review 哪些改动可上游、哪些应保持扩展、是否需要通用扩展接口，以及后续 PR 如何拆分。[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **基础对话可靠性仍是痛点**：`#8521` 有 5 条评论，集中反映“只显示思考无答复”、Ctrl+C 需多次按键、新 UI 操作迟缓，并希望提供旧版 UI 切换。该 Issue 已关闭，但反馈具有代表性。[#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)
- **tool-call 协议正确性受关注**：`#9004` 有 4 条评论，报告当助手回复只包含 tool-call 块、没有文本时，工具调用未被识别执行，而是把原始标记作为普通文本发到渠道。[#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)
- **插件生命周期问题**：`#9005` 有 3 条评论，插件热重载后，其提供的工具在当前轮次剩余时间内全部不可用，下一轮才恢复。[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
- **beta 历史与存储问题形成讨论簇**：`#9071`、`#9061`、`#9059` 均有 2 条评论，分别涉及历史游标导致聊天面板空白、transcript 存储膨胀、以及云端多用户需求。[#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) [#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059)

## 5. Bug 与稳定性

| 严重程度 | 条目 | 问题概述 | Fix PR 状态 |
|---|---|---|---|
| 严重 | [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | `2.3.1b2` transcript store 相对旧 history 膨胀约 30 倍，203 MB 变 6.0 GB，单聊天 5.7 GB，存在磁盘耗尽风险 | 未见直接修复 PR；[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) 涉及修订存储压缩，但未声明修复该 Issue |
| 严重 | [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) | 仅含 tool-call 块、无文本的回复未被识别为工具调用，原始标记被发到渠道且工具不执行 | 未见直接 fix PR |
| 高 | [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | `agent2api` provider 下 usage 字段为 null 导致 `ValidationError`，每个模型轮次失败 | 未见 fix PR |
| 高 | [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) | Linux 默认浏览器探测把非浏览器程序误判为 Chromium，browser 工具完全不可用 | 未见 fix PR |
| 高 | [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) / [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) | `2.3.1b2` 历史分页返回 400 “Invalid history cursor”，移动端会话加载失败；随机 UUID 游标还触发无界前端重试并间歇清空聊天面板 | 未见直接 fix PR |
| 高 | [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) | 插件热重载后，当前轮次内插件工具全部失败 | 未见 fix PR |
| 高 | [#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987) | 官方安装脚本在 PyPI 镜像连通性检查阶段静默挂起，阻断安装 | 未见 fix PR |
| 中 | [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | Windows 下 legacy plugin 生命周期集成测试超过子进程 deadline | 已有相关 PR：[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068) |
| 中 | [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) | Windows 上 pre-commit mypy 因 `local_sandbox.py` 解包报 10 个 arg-type 错误 | 未见直接 fix PR；[#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072) 为 pre-commit CI 文档相关 |
| 低 | [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063) | 工具卡片执行中标题行高度跳动，连续命令时聊天内容上下抖动 | 未见 fix PR |
| 已关闭 | [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521) / [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) | 对话无答复/复制/UI 问题；decision-model provider 白名单不一致 | 今日已关闭 |

## 6. 功能请求与路线图信号

- **企业版扩展接口与上游贡献**：`#8959` 是今日最强的路线图信号，涉及平台 Worker、扩展接口和 PR 拆分。短期更像架构评审议题，需维护团队明确边界，暂未见对应 PR。[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **云端/多用户部署**：用户直接询问是否有云端 QwenPaw 和多用户能力，目前无 PR，属于中长期产品路线信号。[#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059)
- **工作区文件隔离**：建议把 harness 生成文件收拢到 `.qwenpaw/`，减少项目根目录污染；实现复杂度看似可控，但暂无 PR。[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)
- **CDP 浏览器文档补全**：希望说明 attach 到现有 CDP 浏览器时 avatar/guest 各使用哪个 context，以及必需 `cdp_url`；属于低成本文档改进。[#9075](https://github.com/agentscope-ai/QwenPaw/issues/9075)
- **渠道能力持续扩展**：QQ 流式消息 PR 已关闭，飞书位置消息解析 PR 仍开放，渠道生态仍是近期可交付方向。[#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) [#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029)
- **聊天存储优化**：`#9067` 将 agent revisions 存为共享字段与增量，若验证有效，可能与 `#9061` 的存储膨胀问题形成协同，应优先评估。[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)

## 7. 用户反馈摘要

- **满意度与正向反馈**：有用户明确表示整体喜欢 QwenPaw harness 的工作方式，但项目根目录生成大量内部文件影响使用体验；企业团队已完成可运行企业版并实际部署，说明项目具备生产落地吸引力。[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **核心痛点一：对话可靠性**：随机出现只显示思考、无最终答复；复制需多次 Ctrl+C；新 UI 反应迟缓且模型切换不便，用户希望旧版 UI 可切换。[#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)
- **核心痛点二：beta 历史与存储**：长生命周期实例升级后存储暴涨，移动端旧会话加载失败，桌面端间歇空白，用户对 `2.3.1b2` 的迁移与历史兼容性敏感。[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)
- **核心痛点三：工具与平台可用性**：tool-call 未执行、插件热重载后工具失效、Linux 浏览器探测失败、安装脚本挂起，均直接影响“能否顺利跑起来/跑完一轮”。[#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) [#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987)
- **贡献者体验**：Windows 下 mypy pre-commit 失败、legacy plugin 测试超时，说明 Windows 贡献路径与 Linux CI 存在差异，影响外部贡献者体验。[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993)

## 8. 待处理积压

- `#8959` 企业版上游整合评审自 2026-11-27 开放，已有 5 条评论和 2 个赞，涉及架构边界与后续 PR 拆分，建议维护团队给出明确响应。[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- `#8987` 安装脚本挂起自 2026-11-30 开放，仅 1 条评论，属于安装阻断问题，应优先复现。[#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987)
- `#8834` 为 first-time-contributor 的渠道响应路由修复，自 2026-11-20 开放，已等待较长时间，建议安排 reviewer 避免贡献者流失。[#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)
- `#8934` 为 size/XXL 的媒体显示修复，自 2026-11-26 开放，评审成本较高，但涉及图片媒体体验，建议拆分或明确优先级。[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934)
- `#8993` 与修复 PR `#9068` 已形成配对，建议合并处理 Windows 测试超时问题。[#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) [#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)
- `#9044` Windows pre-commit mypy 失败仍开放，直接影响 Windows 贡献者按照 CONTRIBUTING 流程提交代码。[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)
- `#9045` `v2.3.1-beta.2` 安装验证 Issue 仍无评论，发布后验证闭环需确认。[#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)
- 整体上，29 条待合并 PR 是当前主要积压；旧 PR `#8409` 自 2026-10-24 开放后于今日关闭，说明历史队列正在清理，但 review 吞吐仍需提升。[#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409)

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目日报（2026-12-05）

> 统计口径：过去 24 小时 Issues/PR 更新各 500 条；Issues 展示按评论数排序的前 30 条，PR 展示前 20 条。PR 评论数在提供数据中为 `undefined`，因此 PR 热点按标签、变更影响和状态筛选。  

## 1. 今日速览

1. 项目维持高强度活跃：过去 24 小时 Issues 更新 500 条，其中新开/活跃 471 条、关闭 29 条，关闭量仅为活跃量的约 6.2%，新增与讨论压力显著高于关闭吞吐。  
2. PR 流转有一定进展：500 条 PR 更新中待合并 334 条、已合并/关闭 166 条，关闭/合并量约为待合并量的一半，但总积压仍然偏高。  
3. 发布 1 个 canary 版本 `canary.20261204T064749Z-v0.23.6`，属于预发布通道；提供数据未展示具体变更日志，无法确认破坏性变更和迁移项。  
4. 社区讨论高度集中于上下文压缩/持久记忆与工具可靠性：`#143379` 单帖 129 条评论，远超第二名 14 条，说明“压缩后仍可追溯、可重读”的架构诉求是当前最强信号。  
5. 健康度评估：**活跃度高、维护吞吐中等偏紧**；P2 问题在热门 Issues 中占比约 17/30，风险集中在上下文/会话状态、网关平台适配、安装升级与配置静默丢失。  

---

## 2. 版本发布

### canary.20261204T064749Z-v0.23.6

- 版本：`Hermes Agent v0.23.6+canary.20261204T064749Z`
- 发布日期：2026-12-04
- 通道：canary 预发布
- 发布页：[GitHub Releases](https://github.com/NousResearch/hermes-agent/releases)

**可确认信息：**  
发布说明包含 Hermes Desktop 下载表，已展示 macOS Apple Silicon（M-series）DMG 入口；其余平台与下载链接在提供文本中被截断。

**破坏性变更与迁移注意事项：**  
提供数据未展示具体变更列表、破坏性变更或迁移说明，因此无法确认。鉴于这是 canary 版本，建议生产环境优先等待稳定版；桌面端升级前应核对完整 Release Note，并保留可回滚安装包。

---

## 3. 项目进展

今日已关闭/合并的 PR 主要集中在桌面端体验、插件安装、服务发现与自动化格式修复。数据未区分“已合并”与“仅关闭”，以下按 PR 状态和主题归纳。

| PR | 状态 | 推进内容 | 影响 |
|---|---|---|---|
| [#164258](https://github.com/NousResearch/hermes-agent/pull/164258) | CLOSED | 桌面端插件安装可后台运行，不再冻结整个应用 | 改善插件市场安装体验，降低长安装阻塞 |
| [#164356](https://github.com/NousResearch/hermes-agent/pull/164356) | CLOSED | 启用插件后展示“需要重启”状态，并提供一键重启 | 减少插件状态误判 |
| [#164203](https://github.com/NousResearch/hermes-agent/pull/164203) | CLOSED | 修复紧凑模式下 sticky prompt 可见性与边缘渐隐 | 改善长对话/小屏聊天可读性 |
| [#164315](https://github.com/NousResearch/hermes-agent/pull/164315) | CLOSED | Webapp 打开 agent 前刷新 served set，避免误报“机器不提供该 agent” | 提升多设备/多 agent 场景一致性 |
| [#164335](https://github.com/NousResearch/hermes-agent/pull/164335) | CLOSED | 桌面端 Release 折叠胶囊跟随拖拽 rail 边缘 | 桌面交互细节修复 |
| [#164379](https://github.com/NousResearch/hermes-agent/pull/164379)、[#164378](https://github.com/NousResearch/hermes-agent/pull/164378)、[#164372](https://github.com/NousResearch/hermes-agent/pull/164372) | CLOSED | `pnpm run fix` 自动格式化 | 自动化维护流程正常运转；[#164380](https://github.com/NousResearch/hermes-agent/pull/164380) 仍开放 |

**整体推进判断：** 今日进展属于“渐进式体验与稳定性改进”，重点在桌面端、插件安装和 Webapp/gateway 一致性；尚未看到大型核心架构 PR 完成合并。334 条待合并 PR 表明吞吐仍是瓶颈。

---

## 4. 社区热点

### Issues 热点：一个 RFC 占据绝对讨论中心

| Issue | 评论 | 标签重点 | 诉求 |
|---|---:|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) RFC: THE DOC-CHAIN SUBSTRATE'S NETWORK | 129 | security/agent/tools/file/memory/P4/compression | 持久记录需跨会话压缩保留来源，agent 应重读而非让用户重复；涉及读取、治理、压缩 |
| [#45983](https://github.com/NousResearch/hermes-agent/issues/45983) Skill-heavy orchestrator 聊天循环 | 14 | bug/P3/profiles/compression | 技能密集型 profile 下后台审查与内置压缩器冲突，约 19 轮后进入 chatloop |
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) patch 工具替换模式误改区域 | 13 | bug/P2/tool/file | `old_string` 非精确匹配时可能编辑错误区域，影响文件修改安全性 |
| [#69310](https://github.com/NousResearch/hermes-agent/issues/69310) Signal 健康检查端点不存在 | 10 | bug/P2/gateway/signal | `signal-cli-rest-api` 兼容性断裂，网关健康检查 404 |
| [#67458](https://github.com/NousResearch/hermes-agent/issues/67458) `-w/--worktree` 在 one-shot 模式被忽略 | 10 | bug/P3/cli | 预期在独立 worktree 提交，实际落到当前分支，存在误提交风险 |
| [#66255](https://github.com/NousResearch/hermes-agent/issues/66255) Gateway 会话恢复绕过错峰/重置策略 | 10 | bug/P2/sessions | 重启后会话“永生”，空闲时钟被重置，状态管理不可控 |
| [#49529](https://github.com/NousResearch/hermes-agent/issues/49529) PyPI wheel 安装 doctor 误报与 optional-skills 缺失 | 10 | bug/P3/install-update | 安装布局与打包完整性问题 |
| [#46276](https://github.com/NousResearch/hermes-agent/issues/46276) per-profile gateway units 更新后仍过期 | 10 | bug/P2/install-update/profiles | PATH 不匹配导致 systemd 用户服务反复提示过期 |

**分析：** 讨论核心不是单一功能，而是“压缩后的状态可信性”。`#143379` 将记忆、文件、工具调用和压缩治理串成一条架构主线；`#45983`、`#66255`、`#20849`、`#40979` 则从不同侧面暴露压缩/会话恢复的边界问题。其次才是平台适配（Signal、WhatsApp、Google Chat）和 CLI/安装兼容性。

### PR 热点：网关迁移、压缩时间线、i18n 是主线

PR 评论数缺失，以下按变更影响筛选：

- [#164298](https://github.com/NousResearch/hermes-agent/pull/164298)：时间线 rail 应列出所有压缩段落的 prompt，修复长对话压缩后历史提示缺失/错序。
- [#164373](https://github.com/NousResearch/hermes-agent/pull/164373)：Telegram topic 在 `/resume` 后与压缩完成事件竞争，避免切回旧聊天。
- [#164371](https://github.com/NousResearch/hermes-agent/pull/164371)：Codex 订阅下为 GPT-6.2 Sol/Astra、GPT-6.1 Terra 提供 `-900k` 大上下文选择。
- [#155023](https://github.com/NousResearch/hermes-agent/pull/155023)：审批器应结合用户请求判断被标记命令，减少“语义上合理但被规则误杀”。
- [#164247](https://github.com/NousResearch/hermes-agent/pull/164247)、[#164076](https://github.com/NousResearch/hermes-agent/pull/164076)、[#163968](https://github.com/NousResearch/hermes-agent/pull/163968)：将 standalone `serve/dashboard` 迁移到 gateway Webapp，支持 update 迁移和 per-profile 迁移。
- [#154467](https://github.com/NousResearch/hermes-agent/pull/154467)、[#154645](https://github.com/NousResearch/hermes-agent/pull/154645)：补全俄语桌面 locale、清理硬编码英文文案。

**信号：** 维护侧正在推进“gateway 统一承载 Webapp”和“压缩后会话时间线一致性”两条产品线；i18n 也在持续补债。

---

## 5. Bug 与稳定性

按严重程度与影响面排序。展示 PR 列表中多数问题未见直接关联 fix PR；以下“fix PR”判断基于标题/摘要，无法完全自动映射 issue 编号。

### P2 重点问题

| Issue | 问题 | 影响 | fix PR 状态 |
|---|---|---|---|
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) | `patch` replace 模式在非精确匹配时编辑错误区域 | 文件被误改，代码安全风险高 | 展示列表中未见直接 fix PR |
| [#69310](https://github.com/NousResearch/hermes-agent/issues/69310) | Signal 健康检查调用不存在的 `/api/v1/check` | Signal 网关不可用/误判 | 相关 [#71636](https://github.com/NousResearch/hermes-agent/issues/71636) 已关闭，但本 issue 仍开放；未见直接 PR |
| [#66255](https://github.com/NousResearch/hermes-agent/issues/66255) | Gateway DB 会话恢复绕过重置策略并重置空闲时钟 | 会话跨重启“永生”，状态与资源管理异常 | 未见直接 fix PR |
| [#46276](https://github.com/NousResearch/hermes-agent/issues/46276) | per-profile systemd gateway units PATH 不匹配 | 更新后服务定义反复过期 | 未见直接 fix PR |
| [#66429](https://github.com/NousResearch/hermes-agent/issues/66429) | 空 assistant 消息 + 空 tool_calls 进入失控循环 | 请求膨胀、模型空转 | 未见直接 fix PR |
| [#62553](https://github.com/NousResearch/hermes-agent/issues/62553) | v0.18 open-policy 启动门在 weixin/iLink 误报 | 网关拒绝启动 | 未见直接 fix PR |
| [#60388](https://github.com/NousResearch/hermes-agent/issues/60388) | `max_tokens` 配置被静默丢弃 | 输出不受限、成本/行为异常 | 未见直接 fix PR |
| [#47719](https://github.com/NousResearch/hermes-agent/issues/47719) | 自定义 provider `api_mode` 被丢弃，缓存效率损失约 48% | 性能与成本回归 | 未见直接 fix PR |
| [#29023](https://github.com/NousResearch/hermes-agent/issues/29023) | WhatsApp reply-to-bot 检测因设备后缀不匹配失败 | 群聊回复机器人无法识别 | 未见直接 fix PR |
| [#37632](https://github.com/NousResearch/hermes-agent/issues/37632) | `hermes -z` 退出时 Honcho 线程阻塞导致 SIGABRT | one-shot 模式退出崩溃 | 未见直接 fix PR |
| [#40979](https://github.com/NousResearch/hermes-agent/issues/40979) | `/model` 切换后 `model.context_length` 不重读 | 上下文窗口判断错误 | 未见直接 fix PR |
| [#20849](https://github.com/NousResearch/hermes-agent/issues/20849) | 复杂编码工作流中严重上下文丢失/截断覆盖 | 代码丢失、工作流破坏 | 未见直接 fix PR |

### P3/崩溃类补充

- [#68682](https://github.com/NousResearch/hermes-agent/issues/68682)：Holographic memory 维度不匹配导致整个搜索/推理管线崩溃；未见直接 fix PR。
- [#34385](https://github.com/NousResearch/hermes-agent/issues/34385)：Kanban DB 在 WAL 多进程并发下索引损坏；未见直接 fix PR。
- [#24443](https://github.com/NousResearch/hermes-agent/issues/24443)：MiMo reasoning 模型未保留 `reasoning_content`，多轮对话可能失败；未见直接 fix PR。

### 已有关闭信号

- [#71636](https://github.com/NousResearch/hermes-agent/issues/71636)：Signal SSE `/v1/events` 端点不存在，已关闭，但同族健康检查问题 [#69310](https://github.com/NousResearch/hermes-agent/issues/69310)、[#32337](https://github.com/NousResearch/hermes-agent/issues/32337) 仍开放，建议按“Signal adapter 兼容性”统一收口。
- [#64131](https://github.com/NousResearch/hermes-agent/issues/64131)：后台 curator `skill_manage` 循环与 guard/schema 失败，已关闭；相关 [#63964](https://github.com/NousResearch/hermes-agent/issues/63964) 仍开放，需确认是否完全解决。

---

## 6. 功能请求与路线图信号

| 方向 | 证据 | 路线图判断 |
|---|---|---|
| Gateway 统一承载 dashboard/serve | [#164247](https://github.com/NousResearch/hermes-agent/pull/164247)、[#164076](https://github.com/NousResearch/hermes-agent/pull/164076)、[#163968](https://github.com/NousResearch/hermes-agent/pull/163968)、已关闭 [#164315](https://github.com/NousResearch/hermes-agent/pull/164315) | **强信号**。多个 PR 同时处理默认路由、update 迁移和 per-profile 迁移，下一版本可能继续推进 |
| 压缩后会话时间线与 `/resume` 一致性 | [#164298](https://github.com/NousResearch/hermes-agent/pull/164298)、[#164373](https://github.com/NousResearch/hermes-agent/pull/164373)，以及 [#143379](https://github.com/NousResearch/hermes-agent/issues/143379)、[#20849](https://github.com/NousResearch/hermes-agent/issues/20849)、[#40979](https://github.com/NousResearch/hermes-agent/issues/40979) | **强信号**。既有高热度 RFC，也有具体 P2 PR，属于核心可靠性方向 |
| 大上下文 provider 选择 | [#164371](https://github.com/NousResearch/hermes-agent/pull/164371) | **中强信号**。面向 Codex 订阅用户，若 CI 通过可能较快进入 canary |
| 审批器结合用户意图 | [#155023](https://github.com/NousResearch/hermes-agent/pull/155023) | **中等信号**。解决安全审批误杀，但已开放约 3 周，需维护者推进 |
| i18n/本地化 | [#154467](https://github.com/NousResearch/hermes-agent/pull/154467)、[#154645](https://github.com/NousResearch/hermes-agent/pull/154645)、[#60535](https://github.com/NousResearch/hermes-agent/issues/60535) | **中等信号**。俄语桌面补全和硬编码清理在推进；法语文档请求尚属低风险 backlog |
| 技能创作规范与插件 hook 文档 | [#75909](https://github.com/NousResearch/hermes-agent/issues/75909)、[#63339](https://github.com/NousResearch/hermes-agent/issues/63339) | **低至中等信号**。文档/规范补债，适合社区贡献 |
| 本地模型与 cron 兼容 | [#67490](https://github.com/NousResearch/hermes-agent/issues/67490) | **中等信号**。本地模型用户对“换 base model 即破坏 cron”强烈不满，可能演变为兼容性修复 |

---

## 7. 用户反馈摘要

- **上下文压缩是最大痛点。** 用户反复反馈长对话/复杂编码工作流中上下文丢失、截断覆盖、时间线缺失、压缩后无法重读：[#20849](https://github.com/NousResearch/hermes-agent/issues/20849)、[#40979](https://github.com/NousResearch/hermes-agent/issues/40979)、[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)、[#164298](https://github.com/NousResearch/hermes-agent/pull/164298)。核心诉求是“压缩不能牺牲可追溯性和来源”。  
- **网关平台适配碎片化。** Signal 端点不兼容、WhatsApp 回复识别失败、Google Chat `bot_user_id` 未解析、weixin/iLink open-policy 误报，说明多平台适配仍是稳定性薄弱区：[#69310](https://github.com/NousResearch/hermes-agent/issues/69310)、[#29023](https://github.com/NousResearch/hermes-agent/issues/29023)、[#68387](https://github.com/NousResearch/hermes-agent/issues/68387)、[#62553](https://github.com/NousResearch/hermes-agent/issues/62553)。  
- **配置静默丢失引发不信任。** `max_tokens`、`api_mode`、`context_length` 等配置被丢弃或不重读，用户难以定位成本/行为异常：[#60388](https://github.com/NousResearch/hermes-agent/issues/60388)、[#47719](https://github.com/NousResearch/hermes-agent/issues/47719)、[#40979](https://github.com/NousResearch/hermes-agent/issues/40979)。  
- **安装升级与 profile 管理仍有摩擦。** PyPI wheel 打包、doctor 误报、systemd per-profile 单元过期等问题影响升级信心：[#49529](https://github.com/NousResearch/hermes-agent/issues/49529)、[#46276](https://github.com/NousResearch/hermes-agent/issues/46276)。  
- **本地模型用户对兼容性敏感。** 更换 base model 导致 cron 任务拒绝运行、MiMo reasoning_content 不保留、Kimi/本地模型空 assistant 循环，均会直接破坏日常自动化：[#67490](https://github.com/NousResearch/hermes-agent/issues/67490)、[#24443](https://github.com/NousResearch/hermes-agent/issues/24443)、[#66429](https://github.com/NousResearch/hermes-agent/issues/66429)。  
- **本地化需求真实存在。** 法语文档请求与俄语桌面补全 PR 表明非英语用户正在增加：[#60535](https://github.com/NousResearch/hermes-agent/issues/60535)、[#154467](https://github.com/NousResearch/hermes-agent/pull/154467)、[#154645](https://github.com/NousResearch/hermes-agent/pull/154645)。  
- **正向信号：** 桌面端插件安装后台化、重启提示、紧凑聊天修复等体验问题在当日关闭，说明桌面端反馈响应较快；但当前数据缺少满意度量化，无法判断整体满意比例。

---

## 8. 待处理积压

以下为创建时间较早、仍开放且影响面较大的 Issue/PR。建议维护者优先做“归并、明确 owner、标记是否接受”。

| 条目 | 创建时间 | 积压原因 | 建议 |
|---|---|---|---|
| [#20849](https://github.com/NousResearch/hermes-agent/issues/20849) 严重上下文丢失/截断覆盖 | 2026-05-06 | 约 7 个月；P2；复杂编码工作流核心可靠性 | 与 `#143379`、`#164298` 建立关联，明确是否由压缩架构改造覆盖 |
| [#34385](https://github.com/NousResearch/hermes-agent/issues/34385) Kanban DB WAL 并发索引损坏 | 2026-05-29 | 约 6 个月；数据损坏类风险 | 提升优先级或给出规避方案 |
| [#46276](https://github.com/NousResearch/hermes-agent/issues/46276) per-profile gateway units 过期 | 2026-06-14 | 约 5.7 个月；P2 安装升级 | 归入 gateway/systemd 安装兼容性专项 |
| [#45983](https://github.com/NousResearch/hermes-agent/issues/45983) 技能密集 profile chatloop | 2026-06-14 | 约 5.7 个月；P3 但影响 orchestrator 稳定性 | 与后台 curator/压缩器问题合并分析 |
| [#49529](https://github.com/NousResearch/hermes-agent/issues/49529) PyPI wheel doctor 误报/optional-skills 缺失 | 2026-06-20 | 约 5.5 个月；带 `wontfix` 仍开放 | 明确关闭或给出打包修复计划，避免长期悬挂 |
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) patch 工具误改区域 | 2026-06-29 | 约 5.2 个月；P2 文件安全 | 高优先级 triage，至少增加精确匹配保护 |
| [#66255](https://github.com/NousResearch/hermes-agent/issues/66255) Gateway 会话恢复永生 | 2026-07-17 | 约 4.6 个月；P2 会话状态 | 与 session reset 策略统一修复 |
| [#67458](https://github.com/NousResearch/hermes-agent/issues/67458) `-w` 在 one-shot 被忽略 | 2026-07-19 | 约 4.5 个月；P3 CLI 兼容 | 低复杂度但高用户信任影响，建议尽快处理 |
| [#69310](https://github.com/NousResearch/hermes-agent/issues/69310) Signal 健康检查 404 | 2026-07-22 | 约 4.4 个月；P2 网关 | 与 #71636/#32337 合并为 Signal adapter 兼容性修复 |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) Doc-chain substrate RFC | 2026-10-23 | 129 评论，P4 但讨论热度最高 | 非静默积压；需要 RFC 决策记录和分阶段实施计划 |
| [#155023](https://github.com/NousResearch/hermes-agent/pull/155023) 审批器结合用户请求 | 2026-11-13 | 约 3 周未合并；安全审批误杀 | 指定 reviewer，决定是否进入 canary |
| [#154467](https://github.com/NousResearch/hermes-agent/pull/154467) 俄语桌面 locale | 2026-11-12 | 约 3 周未合并；i18n 补债 | 与 #154645 一起评审，降低本地化回归 |
| [#154645](https://github.com/NousResearch/hermes-agent/pull/154645) 桌面硬编码文案 i18n | 2026-11-12 | 约 3 周未合并；影响非英语 UI | 分批合并或拆分低风险部分 |

**维护建议：**  
1. 将 Signal 相关 [#69310](https://github.com/NousResearch/hermes-agent/issues/69310)、[#32337](https://github.com/NousResearch/hermes-agent/issues/32337)、[#71636](https://github.com/NousResearch/hermes-agent/issues/71636) 统一为一个 adapter 兼容性 EPIC。  
2. 对上下文/压缩问题建立“RFC + P2 修复 PR”双轨：`#143379` 负责架构决策，`#164298`、`#164373` 负责用户可见修复。  
3. 对 `wontfix` 但仍开放的 [#49529](https://github.com/NousResearch/hermes-agent/issues/49529) 给出明确结论，减少积压噪声。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报（2026-12-05）

> 数据说明：本期 PR 评论数字段缺失，合并/关闭的 7 条 PR 明细未在提供的数据中列出；以下分析基于现有 Issues、PR 标题与摘要，未对未披露内容做推断。

---

## 1. 今日速览

- 过去 24 小时共 **9 条 Issue 更新**（7 条新开/活跃、2 条关闭）、**39 条 PR 更新**（32 条待合并、7 条已合并/关闭），**无新版本发布**，整体活跃度处于高位。
- 修复响应速度较好：Issue #11655、#11657 报告当天即出现对应 fix PR #11656、#11658，说明维护者/贡献者对 STT 与消息等待链路的问题反应迅速。
- 风险集中在 **4.30.x 稳定性**：本地 shell 进程泄漏导致 PID 耗尽（#11635）、微信 `weixin_oc` 扫码登录阻塞（#11650）、QQ 频道回复失败（#10420）等问题均直接影响生产可用性。
- PR 侧呈现明显的 **ChatUI 集中投入**：待合并 PR 中有大量 ChatUI 功能/样式改动，且多数来自同一贡献者，功能推进快但评审瓶颈与 bus factor 风险上升。
- 社区讨论热度最高的是长期未决的 QQ 频道回复问题 #10420（5 条评论，自 10 月 6 日持续至今），已构成需要优先清理的积压。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日共有 **7 条 PR 被合并/关闭**，但提供的数据未展示具体条目；从 Issue 侧可确认 2 条问题已关闭：

- [#11643](https://github.com/AstrBotDevs/AstrBot/issues/11643) `[bug] llm报错`：4.30.0 + Docker + OneBot 环境下 `/llm` 调用 `builtin_commands_extension` 时报 session override API 异常，创建后次日关闭，属于快速修复/收敛。
- [#11405](https://github.com/AstrBotDevs/AstrBot/issues/11405) `Temporary content returns on the next Agent turn after add_message_pair`：Agent SDK 中 `.mark_as_temp()` 标记的临时内容在恢复历史时被重新带入，已关闭，利于自定义 Agent 场景的上下文正确性。

待合并 PR 中，以下修复直接针对今日/近期 Bug，若合并将明显改善稳定性：

- [#11658](https://github.com/AstrBotDevs/AstrBot/pull/11658) 修复 #11657：`empty_mention_waiter` 在 `message_str` 为空时回退到引用链解析，避免“仅引用语音”被静默丢弃。
- [#11656](https://github.com/AstrBotDevs/AstrBot/pull/11656) 修复 #11655：Whisper API STT 正确接入 proxy、空 `api_base` 回退、timeout 默认值。
- [#11654](https://github.com/AstrBotDevs/AstrBot/pull/11654) 丢弃无法解析的媒体块，避免本地路径被转发至 OpenAI 兼容接口导致请求被拒。
- [#11651](https://github.com/AstrBotDevs/AstrBot/pull/11651) 修复问候等待器/后续轮次中图片事件被消费或扁平化的问题。
- [#11649](https://github.com/AstrBotDevs/AstrBot/pull/11649) 为 Gemini 增加原生文档、Office、视频文件输入支持。
- [#11653](https://github.com/AstrBotDevs/AstrBot/pull/11653) 校验插件配置默认值类型，减少 WebUI 配置保存链路的非法值。

整体看，项目在“修 Bug”和“扩能力”两个方向同时推进，但今日的净进展更多体现为**修复 PR 已提交、待评审合并**，实际落地量取决于后续合并速度。

---

## 4. 社区热点

按现有评论数排序：

1. [#10420](https://github.com/AstrBotDevs/AstrBot/issues/10420) **QQ 频道消息无法回复：markdown 回退顺序有误，误用主动消息导致 304049 限频**（5 条评论，OPEN，2026-10-06 创建）
   - 最高热度且持续时间最长。问题并非简单配置错误，而是 `use_markdown=true` 时回退链路错误地走了主动消息，触发 QQ 官方限频。影响 QQ 官方机器人这一核心平台，用户诉求是“普通被动回复不应被误判为主动消息”。
2. [#11643](https://github.com/AstrBotDevs/AstrBot/issues/11643) **llm 报错**（2 条评论，已关闭）
   - 典型的升级后插件命令异常，快速关闭有助于稳定 4.30.x 用户信心。
3. [#11351](https://github.com/AstrBotDevs/AstrBot/issues/11351) **为插件提供向 AstrBot Web 管理界面发送应用内通知的 API**（2 条评论，OPEN）
   - 插件开发者希望本地服务启动成功/失败等事件能显示在 WebUI，而不是发到 QQ/Telegram。背后是插件生态从“能跑”向“可运维、可观测”演进的需求。
4. [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) **关于精简/调整/优化本仓库测试的计划**（1 条评论，OPEN，open-for-contribution）
   - 3192 个测试函数、267 个测试文件、CI 按路径分流，说明项目已进入需要治理测试规模与 CI 时长的阶段，属于贡献者体验和长期维护成本问题。
5. [#11635](https://github.com/AstrBotDevs/AstrBot/issues/11635) **4.30 本地 shell 会话未回收沙箱包装进程，僵尸累积耗尽 PID 配额**（1 条评论，OPEN）
   - 技术含量高、影响严重，但讨论量偏低，存在被其他 PR 流量淹没的风险。

> PR 侧因评论数据缺失无法排序；但从更新时间看，ChatUI 系列 PR 持续活跃，是当前最集中的开发热点。

---

## 5. Bug 与稳定性

按影响严重程度排列：

| 严重度 | 问题 | 状态 | 影响 | 是否已有 Fix PR |
|---|---|---|---|---|
| 🔴 严重 | [#11635](https://github.com/AstrBotDevs/AstrBot/issues/11635) 本地 shell 会话未回收沙箱包装进程，僵尸累积耗尽 PID 配额 | OPEN | 长时间运行后容器内 `Cannot fork`、`Errno 11`，消息收发和 Dashboard 尚可但所有需创建进程的操作失败；属于资源泄漏型生产事故 | 未在数据中看到 |
| 🟠 高 | [#11650](https://github.com/AstrBotDevs/AstrBot/issues/11650) `weixin_oc` 扫码后报版本过低，改请求头后卡在“等待扫码确认” | OPEN | 微信平台机器人创建/登录流程阻塞，影响新平台接入 | 未在数据中看到 |
| 🟠 高 | [#11655](https://github.com/AstrBotDevs/AstrBot/issues/11655) `openai_whisper_api` 忽略 proxy、timeout 无默认值、空 `api_base` 不回退 | OPEN | 代理环境下 STT 直连超时，语音转写不可用 | ✅ [#11656](https://github.com/AstrBotDevs/AstrBot/pull/11656) |
| 🟡 中 | [#11657](https://github.com/AstrBotDevs/AstrBot/issues/11657) `empty_mention` 等待期间只发“引用语音”被静默丢弃 | OPEN | STT 已成功但 `message_str` 为空，用户消息无响应，等待窗口空转 60s | ✅ [#11658](https://github.com/AstrBotDevs/AstrBot/pull/11658) |
| 🟡 中 | [#10420](https://github.com/AstrBotDevs/AstrBot/issues/10420) QQ 频道消息无法回复，markdown 回退误用主动消息导致 304049 限频 | OPEN | QQ 官方频道核心回复链路失败，影响面大且持续约 60 天 | 未在数据中看到 |
| 🟢 已关闭 | [#11643](https://github.com/AstrBotDevs/AstrBot/issues/11643) `/llm` 调用报 session override API 异常 | CLOSED | 插件命令不可用，已关闭 | 已收敛 |
| 🟢 已关闭 | [#11405](https://github.com/AstrBotDevs/AstrBot/issues/11405) 临时内容在下一轮 Agent 恢复历史时重现 | CLOSED | 自定义 Agent 上下文污染，已关闭 | 已收敛 |

**稳定性判断**：今日没有崩溃型新问题，但 #11635 的资源泄漏属于“慢性死亡”型缺陷，对 Docker 长期运行用户威胁最大；#11650 和 #10420 则说明平台适配层仍是 Bug 高发区。STT/消息等待相关的两个问题已有当日 fix PR，修复节奏健康。

---

## 6. 功能请求与路线图信号

结合 Issue 与待合并 PR，可识别出几条较明确的路线图信号：

1. **ChatUI 持续加码（最强信号）**
   - [#11551](https://github.com/AstrBotDevs/AstrBot/pull/11551) 侧边栏上下文菜单与置顶（属于 #9003）
   - [#11630](https://github.com/AstrBotDevs/AstrBot/pull/11630) 在 ChatUI 设置中管理 subagents
   - [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) 工具执行前审批 + 会话级权限模式
   - [#11304](https://github.com/AstrBotDevs/AstrBot/pull/11304) 展示失败的语音/知识库模型调用
   - [#11440](https://github.com/AstrBotDevs/AstrBot/pull/11440)、[#11453](https://github.com/AstrBotDevs/AstrBot/pull/11453)、[#11443](https://github.com/AstrBotDevs/AstrBot/pull/11443)、[#11454](https://github.com/AstrBotDevs/AstrBot/pull/11454)、[#11487](https://github.com/AstrBotDevs/AstrBot/pull/11487) 等交互/视觉优化
   - 判断：ChatUI 正从“可用”走向“可管理、可观测、可定制”，下一阶段版本很可能集中体现这批能力。
2. **插件生态 API 扩展**
   - [#11351](https://github.com/AstrBotDevs/AstrBot/issues/11351) 插件向 WebUI 发送应用内通知；[#11653](https://github.com/AstrBotDevs/AstrBot/pull/11653) 插件配置默认值类型校验。
   - 判断：插件开发者群体正在扩大，需求从“发消息”扩展到“运维通知、配置健壮性”。
3. **多模态输入能力**
   - [#11649](https://github.com/AstrBotDevs/AstrBot/pull/11649) Gemini 原生文档/Office/视频输入。
   - 判断：减少附件降级为文本提示的信息损失，属于模型适配层的能力补齐，较可能进入后续版本。
4. **国际化**
   - [#11660](https://github.com/AstrBotDevs/AstrBot/pull/11660) 阿拉伯语 `ar-SA` 本地化（36 个文件、4735 条字符串）及 RTL 支持。
   - 判断：Dashboard 国际化继续推进，但大体积 PR 需要较多评审资源。
5. **测试与 CI 治理**
   - [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) 测试精简 RFC，标记 `open-for-contribution`。
   - 判断：短期不一定进入功能版本，但会影响贡献者体验和 CI 成本，属于长期健康度投资。

---

## 7. 用户反馈摘要

从 Issues 描述与评论中可提炼出以下真实痛点与使用场景：

- **平台适配可靠性是最大痛点**：QQ 官方频道普通被动回复被误走主动消息而限频（#10420），微信 `weixin_oc` 扫码登录卡死（#11650）。用户使用场景集中在官方机器人平台，对“消息发不出去/登录不上”的容忍度极低。
- **长期运行/容器部署的稳定性焦虑**：#11635 用户明确描述容器 running、Dashboard 正常、内存充足，但所有 fork 操作失败，排查困难。这类问题对 NAS、Docker、小主机用户影响很大，且现有日志不够直观。
- **代理与自建环境下 STT 配置不透明**：#11655 指出 `proxy` 完全未进入 SDK、`timeout` 无默认值、空 `api_base` 不回退。用户期望后台配置项“所见即所得”，而不是依赖进程环境变量。
- **语音交互链路存在静默失败**：#11657 中用户按“裸 @ 打开等待 → 引用语音发送”的正常操作路径，消息被静默丢弃且无提示，容易让用户误以为机器人宕机。
- **插件开发者需要更好的可观测性**：#11351 希望在插件服务就绪/失败时通知 WebUI，说明插件已进入“本地服务 + 长任务”场景，现有“发聊天消息”手段不匹配。
- **贡献者关注测试规模与 CI 效率**：#11446 给出 3192 个测试函数、267 个文件、CI 分流策略等数据，反映项目测试资产已较庞大，维护者需要在覆盖率和执行成本之间做权衡。
- **正向反馈**：2 条 Issue 在 24 小时内关闭，#11655/#11657 当天出现 fix PR，说明用户报告能得到较快响应；但“已提交 PR”与“已合并可用”之间仍有距离，用户最终感知取决于合并节奏。

---

## 8. 待处理积压

### 高优先级 Issue

- [#10420](https://github.com/AstrBotDevs/AstrBot/issues/10420) **QQ 频道消息无法回复 / 304049 限频**：自 2026-10-06 创建，已约 **60 天**，5 条评论，仍 OPEN。影响核心平台核心链路，建议维护者明确是否已有修复计划或需要社区 PR。
- [#11635](https://github.com/AstrBotDevs/AstrBot/issues/11635) **本地 shell 僵尸进程耗尽 PID**：创建 2 天，仅 1 条评论，严重度高但讨论量低。建议补充复现环境、泄漏进程树和修复方向，避免被新 PR 淹没。
- [#11351](https://github.com/AstrBotDevs/AstrBot/issues/11351) **插件 WebUI 通知 API**：自 2026-11-24，约 11 天，2 条评论。属于插件生态关键能力，建议给出 API 设计结论或纳入路线图。
- [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) **测试精简 RFC**：自 2026-11-28，约 7 天，标记 `open-for-contribution`，适合拆解为可执行子任务吸引贡献者。

### 长期待合并 PR（评审瓶颈）

以下 PR 已开放约 **7–15 天**，且多为 ChatUI 相关，建议维护者分批评审、拆分或明确优先级：

- [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283)（2026-11-20，工具审批 + 会话权限模式）
- [#11303](https://github.com/AstrBotDevs/AstrBot/pull/11303)（2026-11-21，OpenAI 工具回退/上下文计量/音频输入）
- [#11304](https://github.com/AstrBotDevs/AstrBot/pull/11304)（2026-11-21，失败语音/知识库调用展示）
- [#11440](https://github.com/AstrBotDevs/AstrBot/pull/11440)、[#11443](https://github.com/AstrBotDevs/AstrBot/pull/11443)、[#11453](https://github.com/AstrBotDevs/AstrBot/pull/11453)、[#11454](https://github.com/AstrBotDevs/AstrBot/pull/11454)（2026-11-28，ChatUI 交互优化）
- [#11487](https://github.com/AstrBotDevs/AstrBot/pull/11487)（2026-11-29，暗色主题样式）
- [#11551](https://github.com/AstrBotDevs/AstrBot/pull/11551)（2026-12-01，侧边栏菜单与置顶）
- [#11601](https://github.com/AstrBotDevs/AstrBot/pull/11601)（2026-12-02，Desktop 首次设置 WebUI 密码）

**健康度提示**：上述 20 条展示 PR 中约 **11 条来自同一贡献者**，且多条相互关联。功能推进效率高，但评审资源集中、合并周期偏长，存在“PR 堆积—冲突增加—评审成本上升”的循环风险。建议维护者按主题批量评审，或推动贡献者拆分大型 PR（如 #11660 的 36 文件/4735 字符串本地化）以降低单次评审负担。

---

**总体评价**：AstrBot 今日活跃度高、修复响应快，社区对核心平台稳定性和插件生态能力有明确诉求；主要风险不在“没人提问题”，而在 **32 条待合并 PR 的评审吞吐** 与 **4.30.x 平台适配/资源泄漏类 Bug 的收敛速度**。若 #11656、#11658 等修复能尽快合并，并结合 #10420、#11635 给出明确处理计划，项目健康度将进一步提升。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报（2026-12-05）

**仓库**：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)  
**统计窗口**：过去 24 小时（截至 2026-12-05）  
**数据口径**：Releases 0 个；Issues/PR 未启用；Discussions 更新 120 条，展示评论数 Top15。以下分析基于可见摘要，不含评论全文、提交日志与完整 Release Note。

## 1. 今日速览

2026-12-05，DeepSeek Harness 无新版本发布（0 个 Release），社区侧过去 24 小时有 **120 条 Discussions 更新**。展示的 Top15 帖子**全部为 OPEN**，累计评论 **108 条**，最高为 [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530)（30 条）、[#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708)（16 条）、[#4478](https://github.com/deepseek-ai/deepseek-harness/discussions/4478)（9 条）。今日讨论重心是**长会话内存治理与崩溃恢复**、**API 计费信任**和**插件生态与依赖隔离**。整体呈“**社区活跃度高、发版交付可见度低、稳定性风险偏高**”的状态；积极面是第三方插件持续迭代，用户提交了可复用的修复分支与较精准的根因分析。

**关键数据**

| 指标 | 数值 |
|---|---:|
| Discussions 更新 | 120 条 |
| Top15 累计评论 | 108 条（帖子历史累计） |
| 新版本 Release | 0 个 |
| Top15 状态 | 15/15 OPEN |
| Top15 👍 | 均为 0 |
| 最高评论帖 | #14530，30 条 |

## 2. 版本发布

- **本窗口新版本：0 个**，最新 Releases 为空。
- 因此无新增功能、破坏性变更或迁移注意事项可报告。
- 讨论中出现的版本包括 `0.2.2-rc.5`、`0.2.1-rc.2`、`0.1.7-rc.1`；[#14351](https://github.com/deepseek-ai/deepseek-harness/discussions/14351) 还提到用户已核对 `0.2.3-alpha.2` 源码。说明预发布线仍在被使用和审视，但**今日没有正式发布证据**。

## 3. 项目进展

该项目未启用 GitHub PR，合并经 Releases 落地。**本窗口 Releases 为空，因此没有可引用的合并摘要，也无法确认任何功能或修复已通过发版上线**。需要强调：不能仅凭 PR 数为 0 推断“无进展”；但同样不能把讨论中的修复线索等同于已交付。

| 类型 | 条目 | 可见进展 | 是否已上线 |
|---|---|---|---|
| 修复候选 | [#8559](https://github.com/deepseek-ai/deepseek-harness/discussions/8559) 多 Session 文件归属误判 | 作者附修复分支，问题定位清晰 | 未见 Release |
| 发布卫生 | [#13386](https://github.com/deepseek-ai/deepseek-harness/discussions/13386) `dsh-web` 的 `typert` 入口 import `zod` 但 manifest 未声明依赖 | 小而关键的依赖修复线索 | 未见 Release |
| 崩溃根因 | [#13333](https://github.com/deepseek-ai/deepseek-harness/discussions/13333) 启动崩溃定位到埋点请求 1 秒 AbortSignal 掐断 undici 共享连接 | 可操作诊断，作者已排除 WAF/网络回归 | 未见 Release |
| 生态进展 | [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) 第三方插件 `dsh-berrycode v0.1.1` | 第三方插件版本迭代，非核心仓库发版 | 第三方发布 |

**推进幅度评估**：按可核验发版口径，核心仓库今日推进为 **0 个 Release**；按社区可转化资产口径，至少有 **3 条高可操作修复线索 + 1 个第三方插件版本**。项目当前更接近“修复资产在积累、但交付出口未打开”的状态。

## 4. 社区热点

| 排名 | 讨论 | 评论 | 主题 | 观察 |
|---:|---|---:|---|---|
| 1 | [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 30 | 第三方插件 `dsh-berrycode v0.1.1`：T0–T3 自主等级、SQLite FSM、R1–R4 防火墙 | 插件生态热度最高，社区关注 Agent 自主性与安全治理 |
| 2 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 16 | 约 1GB 超大会话导致 host OOM，崩溃后自动重开形成死循环 | 稳定性第一痛点，影响桌面端可用性 |
| 3 | [#4478](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) | 9 | 用户称未配置 DeepSeek 调用却被扣费 | 计费信任与模型路由透明度问题 |
| 4 | [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) | 7 | 长会话触发 V8 堆上限，SIGABRT / exit 134 | 与 #12708 同属会话内存治理缺失 |
| 5 | [#14864](https://github.com/deepseek-ai/deepseek-harness/discussions/14864) | 6 | “快一周没有 commit，难道被禁了？” | 社区对提交/发版可见性敏感 |
| 6 | [#13386](https://github.com/deepseek-ai/deepseek-harness/discussions/13386) | 6 | `zod` 未声明依赖导致严格 pnpm 安装启动失败 | 发布包依赖卫生问题 |
| 7 | [#8559](https://github.com/deepseek-ai/deepseek-harness/discussions/8559) | 6 | 同一工作目录多个 Session 的“已更改文件”卡片互相认领 | 多会话隔离与正确性问题 |

**热点分析**：

- **插件生态是最大热度源，但更偏“能力展示”**。#14530 将自主等级、状态机、策略防火墙打包为工程自治控制面，说明核心用户不满足于“能调用工具”，而是需要**可配置的权限边界、审计与可回滚治理**。30 条评论也暴露插件发现、评审、分发机制仍稀缺。
- **稳定性讨论具有跨版本复现性**。#12708 与 #14512 都指向“会话装载无体积保护 + 上下文组装无上限”，前者更因崩溃后自动恢复同一会话而形成**不可用死循环**，严重度最高。
- **计费信任问题不可低估**。#4478 涉及“配置了公司 OpenAI 兼容网关却产生 DeepSeek 余额扣费”，可能牵涉默认模型路由、回退策略或后台辅助任务使用默认凭证；这类问题会直接侵蚀用户对 Agent 工具链的信任。
- **社区以长文评论表达优先级，而非点赞**。Top15 的 👍 均为 0，维护者难以用 reaction 排序，需要依赖严重度标签、复现步骤和影响面判断。

## 5. Bug 与稳定性

按影响面自评严重度如下。该项目无 PR 机制，故“fix 状态”以是否有可见修复线索/Release 为准。

| 级别 | 讨论 | 现象与影响 | 状态与 fix 线索 |
|---|---|---|---|
| **P0** | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 约 1GB 会话，host 组装上下文时 OOM；崩溃后恢复助手自动重开同一会话，形成死循环 | OPEN 26 天；无可见 fix release；建议会话体积保护、压缩/归档、崩溃恢复熔断 |
| **P0** | [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) | `0.2.2-rc.5` 长会话触发 V8 堆上限，`SIGABRT` / exit 134，系统内存仍充足 | OPEN 7 天；与 #12708 同族，建议合并追踪为“会话内存治理” |
| **P0** | [#4478](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) | 用户称未配置 DeepSeek API 却被扣费，余额耗尽 | OPEN 102 天；9 条评论；可见数据中无官方结论或修复 Release |
| **P1** | [#2821](https://github.com/deepseek-ai/deepseek-harness/discussions/2821) | `ReactLoopAgent.turn()` 无 `maxSteps`/step budget/timeout，停滞模型单轮可烧约 100 万 token | OPEN 110 天；成本与可靠性风险，建议默认步数上限与超时熔断 |
| **P1** | [#10382](https://github.com/deepseek-ai/deepseek-harness/discussions/10382) | Windows 插件安装后 profile `node_modules` 出现重复包，新建/恢复会话均失败 | OPEN 46 天；`agent-preset/invalid`、persona 重复注册；需依赖去重与单例校验 |
| **P1** | [#13333](https://github.com/deepseek-ai/deepseek-harness/discussions/13333) | Desktop 启动崩溃，`fetch failed` / `ECONNRESET`；定位为埋点请求 1 秒 AbortSignal 掐断 undici 共享连接 | OPEN 21 天；作者已排除 WAF/网络回归；需隔离连接池或调整超时 |
| **P2** | [#8559](https://github.com/deepseek-ai/deepseek-harness/discussions/8559) | 同一工作目录两个 Session 的改动卡片互相认领，可能暴露另一会话文件 | OPEN 65 天；作者附修复分支；需 session 级文件变更日志与回归测试 |
| **P2** | [#7907](https://github.com/deepseek-ai/deepseek-harness/discussions/7907) | Windows `workspace-write` 沙箱在整棵工作区留下常驻 Low 完整性标签，每次授权重打 | OPEN 70 天；权限残留与性能问题；需撤销时清理 ACL、缩小标签范围 |
| **P2** | [#13386](https://github.com/deepseek-ai/deepseek-harness/discussions/13386) | `dsh-web` 的 `typert` 入口 import `zod`，但 manifest 未声明依赖；严格 pnpm 下启动失败 | OPEN 20 天；修复明确：补 `zod` 依赖或 peerDependency，并加安装冒烟测试 |
| **P2** | [#7963](https://github.com/deepseek-ai/deepseek-harness/discussions/7963) | 本机 HTTPS 中间人（杀软/企业代理）导致登录证书校验失败，提示“登录未完成，请重试”且重试无反应 | OPEN 70 天；需更清晰的证书错误提示、代理配置入口与诊断命令 |
| **P2** | [#14351](https://github.com/deepseek-ai/deepseek-harness/discussions/14351) | 只读浏览历史会话仍强制 `activate: true` 唤醒冷 Session/Agent，后台活体与渲染负载累积 | OPEN 9 天；建议只读模式不 warm、不激活 Agent |

**稳定性判断**：当前最需要优先处理的是 **#12708 / #14512 同族的会话内存问题**。两者都表明“会话体积无上限 + 上下文组装无保护 + 崩溃恢复策略不设防”，单次 OOM 会被恢复逻辑放大为持续不可用。其次是 **#4478 的计费信任**，其影响超出技术故障，涉及用户资产与产品信任。

## 6. 功能请求与路线图信号

| 需求 | 讨论 | 信号强度 | 判断 |
|---|---|---|---|
| Linux 桌面版 | [#14079](https://github.com/deepseek-ai/deepseek-harness/discussions/14079) | 中 | 13 天、3 条评论；平台覆盖诉求明确，但讨论量不大，偏中期路线图 |
| 纯文本模型会话的图片降级/OCR 导出 | [#2782](https://github.com/deepseek-ai/deepseek-harness/discussions/2782) | 中低 | 已积压 110 天；适合作为插件能力或 opt-in 降级策略，而非核心阻塞项 |
| 只读历史浏览不激活 Agent | [#14351](https://github.com/deepseek-ai/deepseek-harness/discussions/14351) | 高 | 与性能/资源治理高度一致，改动边界清晰，较可能进入近期版本 |
| Agent 步数上限/成本预算/超时熔断 | [#2821](https://github.com/deepseek-ai/deepseek-harness/discussions/2821) | 高 | 已积压 110 天，但属于稳定性与成本控制基础设施，建议优先纳入 |
| 插件权限、自主等级与策略治理 | [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 高（战略性） | 第三方已自发实现 T0–T3、FSM、防火墙；官方可能需要插件权限清单与能力沙箱 |
| 插件依赖隔离与安装校验 | [#10382](https://github.com/deepseek-ai/deepseek-harness/discussions/10382)、[#13386](https://github.com/deepseek-ai/deepseek-harness/discussions/13386) | 高（近期） | 重复包、缺失依赖已造成启动/会话阻塞，属于发版质量必修项 |

**路线图推断**：若沿现有版本线，下一节点可能是 `0.2.3-alpha/rc` 系列。结合讨论热度与严重度，最可能优先纳入的是：**会话体积保护/压缩与崩溃恢复熔断、Agent 步数/成本上限、插件依赖隔离与安装校验、只读会话懒激活**。Linux 桌面与图片降级更可能是中期项。以上为基于社区信号的推断，非官方路线图。

## 7. 用户反馈摘要

- **长期项目用户是核心受害者，也是最专业的反馈者**。#12708 用户使用约 3 个月、会话解码后约 1GB，能给出 assistant 消息 176MB、压缩流推算等细节；#14512 用户提供完整环境、堆错误与系统内存数据。说明核心用户粘性高，但稳定性问题直接打击重度场景。
- **多会话/Agent Teams 场景存在隔离缺口**。#8559 中两个 Session 共用同一 checkout，改动卡片互相认领，甚至出现另一会话临时目录文件；用户需要的是 session 级隔离，而非 workspace 级近似。
- **插件用户的安装体验脆弱**。#10382 中安装插件后新建与恢复会话全部失败；#13386 中严格 pnpm 安装因缺失 `zod` 启动失败。用户期望插件“可装、可回滚、不污染核心依赖”。
- **企业网络与 Windows 安全软件场景缺少可诊断性**。#7963 的 HTTPS 中间人导致登录失败且重试按钮无反应；#7907 的沙箱 ACL 残留影响工作区。用户需要的是明确错误码、诊断命令与清理机制。
- **成本与凭证透明度是信任底线**。#4478 的扣费争议表明，用户需要按会话/按请求的模型路由与计费归因，以及默认不回退到个人凭证的明确保证。
- **社区情绪：高投入、高期待、伴随焦虑**。用户愿意提交修复分支、根因分析和长文复现；但 #14864 对“一周没有 commit”的追问，以及多起 2–4 个月未闭环的 P0/P1，容易放大“项目是否停滞”的感知。

## 8. 待处理积压

| 讨论 | 已持续 | 评论 | 积压风险 | 建议动作 |
|---|---:|---:|---|---|
| [#2782](https://github.com/deepseek-ai/deepseek-harness/discussions/2782) 图片转文本降级 | 110 天 | 4 | 跨模型 UX 缺口，长期无产品结论 | 明确是否走插件/opt-in 方案 |
| [#2821](https://github.com/deepseek-ai/deepseek-harness/discussions/2821) 无步数上限 | 110 天 | 3 | 成本失控与单轮卡死 | 增加 `maxSteps`、token budget、timeout |
| [#4478](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) 扣费争议 | 102 天 | 9 | 财务与信任风险最高 | 公布审计结论、按请求计费归因、回退需显式同意 |
| [#7963](https://github.com/deepseek-ai/deepseek-harness/discussions/7963) 登录失败 | 70 天 | 4 | 企业网络用户被阻塞 | 改进证书错误提示、代理配置与诊断工具 |
| [#7907](https://github.com/deepseek-ai/deepseek-harness/discussions/7907) Windows ACL 残留 | 70 天 | 4 | 权限卫生与性能 | 撤销授权时清理 ACL，缩小标签作用域 |
| [#8559](https://github.com/deepseek-ai/deepseek-harness/discussions/8559) 跨 Session 文件归属 | 65 天 | 6 | 正确性与隐私 | 合并社区修复分支，补双 Session 回归测试 |
| [#10382](https://github.com/deepseek-ai/deepseek-harness/discussions/10382) 插件重复包阻塞会话 | 46 天 | 4 | Windows 插件用户完全不可用 | 依赖去重、单例注册校验、安装后自检 |
| [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 超大会话 OOM 死循环 | 26 天 | 16 | 最高热度 P0，影响桌面端可用性 | 指定 owner，构造合成大会话复现，发 patch release |

**维护者优先级建议**：

1. **先闭环 #12708 / #14512 同族问题**：增加会话体积预检、上下文分块组装、崩溃后安全模式打开、禁止自动重开同一大会话；这是当前最高性价比的稳定性修复。
2. **对 #4478 给出公开结论**：即使根因是配置/路由/后台任务，也需要清晰的计费归因与默认回退策略，否则信任损失会持续累积。
3. **建立 Discussions → Release 的追踪机制**：当前 120 条更新无法映射到任何发版内容，社区无法判断修复是否在推进；建议用标签标注“已确认/已修复/待发版/需复现”，并定期发布合并摘要。

## 健康度结论

| 维度 | 评估 | 依据 |
|---|---|---|
| 社区活跃度 | **高** | 24 小时 120 条 Discussions 更新；Top 帖 30 条评论 |
| 交付可见度 | **低** | 0 个 Release，无 changelog 可核验 |
| 稳定性 | **高风险** | 3 个 P0；超大会话 OOM 与 SIGABRT 跨版本出现 |
| 生态活力 | **活跃** | 第三方插件迭代至 v0.1.1；插件治理与依赖问题同时增多 |
| 积压健康度 | **偏高** | 4 个重要讨论超过 60 天，2 个超过 100 天 |

**总评**：DeepSeek Harness 今日呈现“**高参与、低交付可见性、稳定性承压**”的状态。社区仍在持续贡献高质量诊断与修复资产，这是项目的重要韧性；但若 P0 会话内存问题与计费信任问题继续缺少可见的发版闭环，讨论热度可能逐步转化为对项目节奏的质疑。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*