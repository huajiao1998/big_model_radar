# OpenClaw 生态日报 2026-12-04

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-04 10:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-04）

> 数据口径：过去 24 小时 Issues 更新 500 条、PR 更新 500 条；以下明细基于展示的 50 条高评论 Issues 与 30 条 PR，不代表全量。PR 评论数未提供，PR 热度按影响面、标签与变更范围选取。  
> 健康度速评：**活跃度极高，发布节奏快；但稳定性债务和更新路径风险偏高，P0/P1 长尾积压明显。** Issues 关闭率约 24%（120/500），PR 合并/关闭率约 53.4%（267/500），待合并 PR 仍有 233 条。

---

## 1. 今日速览

1. **发布活跃**：OpenClaw 发布 **v2026.12.2**，包含 **108 commits、65 PRs、38 contributors**，显示核心开发吞吐仍处于高位。[Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)
2. **Issue 流入压力大**：过去 24 小时 Issues 更新 500 条，其中新开/活跃 380、关闭 120，活跃 Issue 远高于关闭量，维护者分流压力较大。
3. **PR 吞吐尚可但积压仍高**：PR 合并/关闭 267、待合并 233，说明合并管线在运转，但待合并队列依然庞大。
4. **稳定性是今日主线**：社区讨论集中在 Gateway 主线程阻塞、大插件捕获、SQLite/WAL 数据完整性、Codex 集成回归和更新失败，多个 P0/P1 问题标签显示“暂无新 fix PR”。
5. **项目向前迈进但风险未消**：v2026.12.2 与安全/更新类 PR 推进明显，但 P0 级稳定性问题和长期 P1 积压仍是项目健康度的主要扣分项。

---

## 2. 版本发布

### v2026.12.2

- **发布元数据**：108 commits · 65 pull requests · 38 contributors。
- **更新内容**：可见数据仅提供发布元数据和 release notes/changelog 入口，未展开具体条目；发布说明同时提供 release notes 与 changelog 两种格式。
- **破坏性变更**：展示片段中**未列出明确破坏性变更**，需以完整 release notes 为准。
- **迁移注意事项**：结合近期更新相关 Issue，升级时建议重点关注 candidate Doctor、插件数据库迁移、SQLite/WAL 状态目录和并行 Gateway 实例。近期已出现更新阻塞、`state-migrated-no-rollback`、Docker Doctor 挂起等问题，建议升级前备份 `state/openclaw.sqlite` 与插件 DB，并避免多实例同时操作同一安装。[#205202](https://github.com/openclaw/openclaw/issues/205202) [#194655](https://github.com/openclaw/openclaw/issues/194655) [#205402](https://github.com/openclaw/openclaw/issues/205402) [#212089](https://github.com/openclaw/openclaw/pull/212089)
- **链接**：[v2026.12.2 Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)

---

## 3. 项目进展

### 可观察到的已关闭/合并 PR

展示数据中明确为 `CLOSED` 的 PR 主要集中在 CI 稳定性、测试确定性和模型选项修正：

| PR | 状态 | 推进内容 | 影响 |
|---|---|---|---|
| [#212179](https://github.com/openclaw/openclaw/pull/212179) | CLOSED | 让 tagged reply stream 回归测试不依赖 runner 速度 | 降低 CI flake |
| [#211926](https://github.com/openclaw/openclaw/pull/211926) | CLOSED | 展示 fal MiniMax Live / HeyGen 支持的视频选项 | 修正模型能力展示 |
| [#212174](https://github.com/openclaw/openclaw/pull/212174) | CLOSED | 稳定慢 CI 上的 worker bootstrap receipt 检查 | 降低慢 runner 失败 |
| [#212176](https://github.com/openclaw/openclaw/pull/212176) | CLOSED | 让 queued-child Stop 回归测试确定化 | 降低 CI 不确定性 |
| [#212187](https://github.com/openclaw/openclaw/pull/212187) | CLOSED | Signal monitor 测试分片探针（do not merge） | CI 诊断，非产品变更 |

### 仍在 OPEN 的高价值 PR

今日 PR 队列显示项目正在推进**安全边界、更新鲁棒性、消息不丢失和渠道上下文统一**，但多数尚未落地：

- **权限与安全**：[#212197](https://github.com/openclaw/openclaw/pull/212197) 仅对可调用工具授予 native/scheduled/worker authority；[#212163](https://github.com/openclaw/openclaw/pull/212163) Bash 命令审批与执行对齐；[#212137](https://github.com/openclaw/openclaw/pull/212137) 重启后恢复工作保持原始请求者权限；[#211997](https://github.com/openclaw/openclaw/pull/211997) 将转发的手机通知标记为不可信内容。
- **更新可靠性**：[#212089](https://github.com/openclaw/openclaw/pull/212089) 防止另一个 Gateway 回滚更新；[#212160](https://github.com/openclaw/openclaw/pull/212160) 修复第二安装导致误拒绝更新。
- **消息/会话不丢失**：[#212196](https://github.com/openclaw/openclaw/pull/212196) 保留 WhatsApp 引用回复的聊天历史；[#211352](https://github.com/openclaw/openclaw/pull/211352) 重启中断时保留已确认 follow-up；[#212195](https://github.com/openclaw/openclaw/pull/212195) Slack 紧凑进度回复跟随运行任务。
- **性能与可诊断性**：[#212157](https://github.com/openclaw/openclaw/pull/212157) 加速 Gateway compaction 内存检查；[#212167](https://github.com/openclaw/openclaw/pull/212167) 允许 workspace-only 会话读取自身命令日志；[#212194](https://github.com/openclaw/openclaw/pull/212194) Automations 列表显示漏投递。
- **渠道重构**：[#211993](https://github.com/openclaw/openclaw/pull/211993) 统一 bundled channel context 构建，涉及 10 个插件、14 个调用点，属于兼容性敏感的大改动。

**推进评估**：发布层面推进强（108 commits），安全与更新类 PR 方向正确；但可观察到的关闭 PR 多为测试稳定性修复，重大 P0/P1 修复仍大量停留在 OPEN 状态，稳定性债务消化有限。

---

## 4. 社区热点

### 高评论 Issues

| Issue | 评论 | 主题与诉求 |
|---|---:|---|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) | 110 | 设计 prepared-release 更新路径：状态、所有权与计划。社区最关注“更新如何可靠执行、失败如何回滚”。 |
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 89 | P0：Gateway 捕获大型外部插件时阻塞数分钟，2026.9.6 回归。诉求是避免主线程同步捕获插件。 |
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | 45 | Gateway state DB WAL auto-checkpoint 永不完成，被进程内 reader 钉住。涉及 SQLite 状态库长期健康。 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 34 | 短期 recall 保留策略夜间驱逐，导致 dreaming deep phase 永不提升。涉及记忆系统行为一致性。 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 31 | 受限 ARM64 主机 Gateway 启动内存过高，1 GiB 限制下可能在首次模型响应前 OOM。 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | 23 | P0：WAL sidecar inode 被替换，导致 B-tree 损坏与 SIGKILL。属于数据完整性高风险。 |
| [#196199](https://github.com/openclaw/openclaw/issues/196199) | 23 | P1：Codex helper 完成后无法恢复 parent，暂停目标并锁住用户。 |
| [#205007](https://github.com/openclaw/openclaw/issues/205007) | 20 | 安全/设备接管类报告，内容混杂，需安全 triage 与分流。 |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) | 18 | Windows 睡眠/恢复后 UI/WebSocket 重连失败 30–60 秒以上。 |
| [#190563](https://github.com/openclaw/openclaw/issues/190563) | 18 | P0：暂停的 Codex 聊天无法恢复，provider review 与 native thread 不匹配。 |

### 高影响 PR 热点

PR 评论数未提供，按影响面选取：

- [#212197](https://github.com/openclaw/openclaw/pull/212197)：工具权限授予边界，安全敏感。
- [#212163](https://github.com/openclaw/openclaw/pull/212163)：Bash 审批与真实执行对齐，安全敏感。
- [#212137](https://github.com/openclaw/openclaw/pull/212137)：重启恢复工作保持原始请求者访问权限，涉及会话状态与安全。
- [#211997](https://github.com/openclaw/openclaw/pull/211997)：Android 转发通知标记为不可信内容，安全审查中。
- [#212089](https://github.com/openclaw/openclaw/pull/212089)：防止并行 Gateway 回滚更新，直击更新痛点。

**分析**：社区诉求高度集中在“**更新可靠性 + Gateway 稳定性 + 数据完整性 + Codex 集成**”。评论最多的 #204775 不是单点 Bug，而是更新路径的系统设计问题；#160959 与 #207162 则把主线程阻塞和 SQLite/WAL 风险推到 P0 级别。维护者需要同时处理产品设计、运行时架构和发布治理。

---

## 5. Bug 与稳定性

> 以下为过去 24 小时有更新的高严重度问题；“fix PR 状态”依据标签与链接 PR 判断。

### P0

| Issue | 问题 | Fix PR 状态 |
|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway 捕获大型外部/工作区插件时阻塞数分钟，2026.9.6 回归，crash-loop 影响 | 标签 `no-new-fix-pr`，暂无新修复 PR |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | WAL sidecar inode 在运行中 Gateway 下被替换，B-tree 损坏并 SIGKILL，数据丢失风险 | 标签 `no-new-fix-pr` |
| [#190563](https://github.com/openclaw/openclaw/issues/190563) | 暂停的 Codex 聊天无法恢复，provider review/native thread 不匹配，UX release blocker | 标签 `no-new-fix-pr` |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) | Codex protected continuation 阻塞所有 follow-up，Stop 却报告无活跃运行 | `linked-pr-open`，已有链接 PR |
| [#167406](https://github.com/openclaw/openclaw/issues/167406) | Windows MSIX 下启用 Codex 导致 Gateway 启动主线程饥饿，P0 | 标签 `no-new-fix-pr` |

### P1

| Issue | 问题 | Fix PR 状态 |
|---|---|---|
| [#196199](https://github.com/openclaw/openclaw/issues/196199) | 2026.10.10 后 Codex helper 完成无法恢复 parent，消息/会话状态受影响 | `no-new-fix-pr` |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) | Windows 睡眠恢复后 WebSocket 重连失败 30–60 秒+ | `no-new-fix-pr` |
| [#167557](https://github.com/openclaw/openclaw/issues/167557) | 插件 data/settings 迁移永不收敛，package recovery 报告 lease DB 身份变化 | `no-new-fix-pr` |
| [#206032](https://github.com/openclaw/openclaw/issues/206032) | 后台结果 placement marker 非法，现有会话被阻塞无法回复 | `no-new-fix-pr` |
| [#138272](https://github.com/openclaw/openclaw/issues/138272) | Android Talk 在任务型回合掉线，“no live response owner” | `no-new-fix-pr` |
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI 在 `Element.getAnimations()` 循环中 100% CPU 锁死 | `no-new-fix-pr` |
| [#194655](https://github.com/openclaw/openclaw/issues/194655) | 更新以 `state-migrated-no-rollback` 结束且 Gateway 停止，插件 DB 迁移未完成 | `no-new-fix-pr` |
| [#207930](https://github.com/openclaw/openclaw/issues/207930) | 2026.12.1 release line 缺少启动修复 #207500/#207502，main 版本落后于已发布版本 | 需 release owner 处理 |
| [#170001](https://github.com/openclaw/openclaw/issues/170001) | 优雅重启中断回合后 session lane 卡死，消息被消费但不启动回合 | `no-new-fix-pr` |
| [#208686](https://github.com/openclaw/openclaw/issues/208686) | 调度任务 work scope 排空后 session 永久失败 `AsyncWorkScopeClosedError` | `no-new-fix-pr` |
| [#205402](https://github.com/openclaw/openclaw/issues/205402) | Docker 从 2026.11.8 升 2026.11.10，entrypoint Doctor 挂在 “Database engines” | `no-new-fix-pr` |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) | Windows scheduled-task 模式冷启动挂起 5–7 分钟或静默退出 | `no-new-fix-pr` |
| [#166641](https://github.com/openclaw/openclaw/issues/166641) | `web_fetch` 冷回退同步捕获无关插件，Gateway 主线程 liveness 停顿 | `linked-pr-open` |

### P2 / 其他值得关注

- [#192547](https://github.com/openclaw/openclaw/issues/192547)：ARM64 受限内存启动 OOM，crash-loop 风险，`no-new-fix-pr`。
- [#181662](https://github.com/openclaw/openclaw/issues/181662)：npm update 使 Gateway 停机约 19 分钟，停机时间随版本增长。
- [#205202](https://github.com/openclaw/openclaw/issues/205202)：11.9→11.10 更新被 candidate Doctor legacy-main 迁移阻塞，标签 `fix-shape-clear`/`queueable-fix`，较可能可排队修复。
- [#210520](https://github.com/openclaw/openclaw/issues/210520)：2026.12.1 更新失败报告，`needs-info`。
- [#204283](https://github.com/openclaw/openclaw/issues/204283)：Discord 在 `commands.nativeSkills` 开启后永不完成 client init，P2 但造成消息丢失。

**稳定性判断**：P0 问题涵盖 Gateway 主线程阻塞、SQLite/WAL 损坏、Codex 会话锁死和 Windows 启动饥饿；多数标签为 `no-new-fix-pr`，说明修复供给不足。更新路径相关 Bug 已形成系统性风险，建议优先处理。

---

## 6. 功能请求与路线图信号

| 需求/Issue | 内容 | 路线图判断 |
|---|---|---|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) | prepared-release 更新状态、所有权与计划 | 评论 110，最高热度；与 #212089/#212160 更新修复呼应，最可能成为下一阶段重点。 |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 集中聊天会话命名，定义子代理生命周期与跨渠道持久化 | 长期产品决策项，涉及会话模型，短期难落地。 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | 前台 WebChat 可执行 checkpoint 与 bounded yield | 与长回合 UX 相关，但尚未见直接实现 PR。 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | Active Memory 将升级决策委托给插件 provider | 架构扩展需求，已有 `linked-pr-open`，可能进入实验性路径。 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice 支持 | 小而明确，优先级 P3，短期内不太可能进入主线。 |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | Android 通知 QoL：会话感知、来源标签、跨设备抑制 | 提案状态且作者已不推进实现，短期路线图信号弱。 |
| [#181784](https://github.com/openclaw/openclaw/issues/181784) | 跨 Gateway 重启复用 verified plugin source captures，内容寻址存储 | 与 #160959/#166641 插件捕获性能问题高度相关，若性能修复优先，可能被纳入。 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | durable owner-native execution provenance，用于安全中断恢复 | 与 #212137 重启权限恢复方向一致，但更长期。 |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) | outbound queue 提供 CLI 检查/结算 `unknown_after_send` | 运维可诊断性需求，可能以较小 PR 进入。 |
| [#205456](https://github.com/openclaw/openclaw/issues/205456) | MEMORY.md/USER.md 被标记不可信后如何重新信任 | 记忆安全与可用性冲突，需产品决策。 |

**判断**：从 PR 队列看，下一版本更可能优先**更新鲁棒性、安全权限边界、会话/消息不丢失、插件捕获性能**，而非新增渠道小功能。Telegram dice、Android 通知 QoL 等需求短期优先级偏低。

---

## 7. 用户反馈摘要

### 主要痛点

1. **更新路径是最大系统性痛点**：用户报告更新被 candidate Doctor 阻塞、更新后 Gateway 停止、Docker Doctor 挂起、npm update 停机 19 分钟、2026.12.1 更新失败，以及 release line 缺少启动修复。[#205202](https://github.com/openclaw/openclaw/issues/205202) [#194655](https://github.com/openclaw/openclaw/issues/194655) [#205402](https://github.com/openclaw/openclaw/issues/205402) [#181662](https://github.com/openclaw/openclaw/issues/181662) [#207930](https://github.com/openclaw/openclaw/issues/207930)
2. **Gateway 主线程和大插件/大库性能承压**：大型插件捕获、`web_fetch` 冷回退、ARM64 内存限制、WAL checkpoint 长期阻塞，直接影响启动和响应。[#160959](https://github.com/openclaw/openclaw/issues/160959) [#166641](https://github.com/openclaw/openclaw/issues/166641) [#192547](https://github.com/openclaw/openclaw/issues/192547) [#164294](https://github.com/openclaw/openclaw/issues/164294)
3. **Codex 集成回归影响核心可用性**：helper 完成不唤醒 parent、暂停聊天无法恢复、protected continuation 阻塞 follow-up，用户会被锁在自己的助手之外。[#196199](https://github.com/openclaw/openclaw/issues/196199) [#190563](https://github.com/openclaw/openclaw/issues/190563) [#194664](https://github.com/openclaw/openclaw/issues/194664)
4. **会话/消息状态不可靠**：通知唤醒虚构发送者、后台结果标记阻塞回复、优雅重启卡死 session lane、WhatsApp 引用回复丢失历史。[#194662](https://github.com/openclaw/openclaw/issues/194662) [#206032](https://github.com/openclaw/openclaw/issues/206032) [#170001](https://github.com/openclaw/openclaw/issues/170001) [#212196](https://github.com/openclaw/openclaw/pull/212196)
5. **记忆系统存在信任与保留策略冲突**：短期 recall 驱逐导致 deep phase 不提升，MEMORY/USER 被标不可信后缺少重新信任路径。[#150635](https://github.com/openclaw/openclaw/issues/150635) [#205456](https://github.com/openclaw/openclaw/issues/205456)
6. **安全类报告需要更清晰的分流**：#205007 内容混杂，评论较多但不像标准可复现 Bug，容易消耗维护者注意力。[#205007](https://github.com/openclaw/openclaw/issues/205007)

### 满意/不满意信号

- **正向**：发布节奏快，108 commits/65 PRs/38 contributors；安全权限类 PR 密集；CI flake 修复持续进行。
- **负向**：P1 长尾缺少 fix PR；更新失败和停机让用户不敢升级；WAL/SQLite 损坏属于数据安全级风险；部分 P0 问题已存在数月仍在讨论。

---

## 8. 待处理积压

> 待合并 PR 233 条、活跃 Issue 380 条。以下为长期未关闭或长期待决策、且影响较大的条目，建议维护者优先分流。

| 条目 | 创建/更新 | 积压风险 | 建议 |
|---|---|---|---|
| [#167406](https://github.com/openclaw/openclaw/issues/167406) P0 Windows MSIX Codex 启动主线程饥饿 | 2026-10-08 | P0 长期未修复，Windows 用户启动不可用 | 优先复现与分配 owner |
| [#166641](https://github.com/openclaw/openclaw/issues/166641) P1 `web_fetch` 同步捕获插件导致停顿 | 2026-10-07 | 与 #160959 同源性能风险，已有 linked PR | 推动 linked PR 评审 |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) P1 Windows 睡眠恢复重连失败 | 2026-09-06 | 长期 P1，无新 fix PR | 需要 Windows 专项复现 |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) P1 Windows scheduled-task 冷启动挂起 | 2026-09-06 | 长期 P1，影响服务化部署 | 与 #140010 合并排查 |
| [#138272](https://github.com/openclaw/openclaw/issues/138272) P1 Android Talk 掉线 | 2026-09-04 | 跨三个版本确认，仍无 fix PR | 需移动端/实时语音 owner |
| [#167557](https://github.com/openclaw/openclaw/issues/167557) P1 插件迁移永不收敛 | 2026-10-09 | 更新/插件迁移长期问题 | 与更新路径设计 #204775 联动 |
| [#164294](https://github.com/openclaw/openclaw/issues/164294) WAL checkpoint 永不完成 | 2026-10-03 | stale 标签但数据完整性重要 | 重新评估 stale 是否合适 |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) 会话命名/子代理生命周期 | 2026-07-09 | 长期产品决策，15 评论 | 给出明确 roadmap 或关闭 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) WebChat checkpoint/yield | 2026-09-05 | 长期 UX 需求 | 产品决策后拆分实现 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) Telegram sendDice | 2026-09-03 | P3 长期挂起 | 标记 good-first-issue 或关闭 |
| [#187401](https://github.com/openclaw/openclaw/pull/187401) automation owner 更新 schema 错误 | 2026-10-29 | PR ready for maintainer look 近一个月 | 安排评审 |
| [#207300](https://github.com/openclaw/openclaw/pull/207300) PostgreSQL state store plugin receipts | 2026-11-28 | `needs proof`，影响 PostgreSQL 迁移 | 要求补充证明或缩小范围 |
| [#209923](https://github.com/openclaw/openclaw/pull/209923) cross-spawn 安全更新 | 2026-12-01 | 安全依赖更新，等待 maintainer | 优先合并安全补丁 |
| [#211993](https://github.com/openclaw/openclaw/pull/211993) 渠道上下文统一重构 | 2026-12-04 | 大范围兼容性风险，等待作者 | 要求分阶段/补充迁移说明 |

**维护建议**：当前最需要的是**发布治理与 P0/P1 稳定性专项**：明确 #204775 更新路径 owner，优先推动 #160959/#207162/#167406 等 P0 的复现与修复，并对长期 `no-new-fix-pr` 的 P1 做批量分流，避免高影响 Issue 在 500 条/日的更新流中被淹没。

---

## 横向生态对比

> 口径说明：各项目数据披露维度不同（Issues/PR 更新量、Discussions、Releases 粒度不一致），下表以“过去 24 小时更新量”为主，绝对数不宜直接等同社区规模；健康度为基于稳定性、关闭率、积压和发布节奏的综合判断。

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正从“功能竞赛”进入“可靠性竞赛”：高吞吐项目普遍暴露更新迁移、会话状态、数据完整性和插件安全债务。生态呈三层分化：以 OpenClaw、Hermes Agent 为代表的高吞吐“个人 Agent OS/网关”平台；以 QwenPaw、AstrBot、Zeroclaw 为代表的多通道/企业化/安全强化路线；以及 PicoClaw、DeepSeek Harness 等轻量维护型或生态驱动型项目。共同瓶颈集中在**升级回滚、长任务可靠性、静默失败、多入口行为一致性和插件治理**。发布节奏快并不等于成熟度高，P0/P1 长尾和评审带宽正成为更关键的竞争变量。

## 2. 各项目活跃度对比

| 项目 | 今日 Issues 更新 | 今日 PR 更新 | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500 更新；活跃 380 / 关闭 120，关闭率约 24% | 500 更新；待合并 233 / 已合并或关闭 267，处理率 53.4% | **v2026.12.2**：108 commits、65 PRs、38 contributors | **极高活跃，稳定性风险高**。发布吞吐强，但 P0/P1 长尾多、更新路径与 SQLite/WAL 风险突出 |
| **Zeroclaw** | 19 更新；活跃 16 / 关闭 3 | 50 更新；待合并 40 / 已处理 10 | 无 | **高活跃，评审瓶颈明显**。安全整改 PR 落地，但待合并/已处理约 4:1；配置迁移与 S1 长尾需关注 |
| **PicoClaw** | 0 | 6 更新；待合并 3 / 已处理 3 | 无 | **低—中活跃，维护型**。积压收敛、依赖 PR 被 stale；Issue 零流入需确认是稳定还是分诊缺位 |
| **QwenPaw** | 18 更新；活跃 16 / 关闭 2，关闭率 11.1% | 47 更新；待合并 36 / 已处理 11，处理率 23.4% | 无；`v2.3.1-beta.2` 安装验证中 | **高活跃、中等健康**。提交快评审慢；b2 暴露存储膨胀、历史分页等阻断级回归 |
| **Hermes Agent** | 365 更新；关闭 67，关闭率 18.4% | 500 更新；待合并 306 / 已处理 194，处理率 38.8% | canary `v0.23.6+canary.20261204T064749Z` | **极高吞吐，基本面健康但评审瓶颈**。无未决 P0/P1；数据完整性与平台问题持续出血 |
| **AstrBot** | 16 更新；活跃 11 / 关闭 5 | 41 更新；待合并 32 / 已处理 9，处理率约 22% | **v4.30.3**（2026-12-03） | **高活跃、回归风险偏高**。4.30.x 引入多起平台/沙箱/会话问题，部分严重 Bug 无 fix PR |
| **DeepSeek Harness** | Discussions 更新 144；展示高互动 15 条合计 132 评论 | Issues/PR 未启用 | 0 | **社区热、核心交付冷**。插件生态活跃，但无 Release 可核验；长会话 OOM、压缩日志损坏等 P0 未确认闭环 |

## 3. OpenClaw 在生态中的定位

- **规模与发布节奏处于第一梯队**：单日 Issues/PR 各 500 条更新、v2026.12.2 含 108 commits/65 PRs/38 contributors，发布吞吐明显强于 QwenPaw（65 条合计更新）、AstrBot（57 条）、Zeroclaw（69 条）等；与 Hermes Agent 同属超高吞吐层。
- **定位更接近“个人 AI 助手操作系统/网关”**：覆盖 Gateway、跨渠道消息、插件、记忆、自动化、Codex 集成、权限与更新治理，功能面最宽；相比 Zeroclaw 的 Rust 模块化/typed media、PicoClaw 的轻量 provider 接入、AstrBot 的 IM Bot 框架，OpenClaw 更像统一运行时与渠道编排层。
- **技术路线差异**：OpenClaw 以 Gateway 为中心，强调 bundled channels、插件数据库、SQLite/WAL、多实例更新与权限边界；Hermes 更偏 Desktop + Gateway + MCP/插件生态；QwenPaw 偏企业 Platform-Worker 与 Web Console；AstrBot 偏多 IM 适配器与 Provider 矩阵。
- **社区规模对比**：OpenClaw 热评 Issue 达 110 评论、PR 待合并 233；Hermes 热评 121 评论、待合并 306；二者社区体量最大。QwenPaw/AstrBot/Zeroclaw 属中高活跃，PicoClaw 明显轻量。
- **核心优势与风险并存**：优势是发布快、渠道广、安全/更新类 PR 密集；风险是 P0 级 Gateway 阻塞、SQLite/WAL 数据完整性、Codex 会话锁死等多数仍为 `no-new-fix-pr`，稳定性债务高于 Hermes 当前“无未决 P0/P1”的基本面。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求/证据 |
|---|---|---|
| **升级、迁移与回滚可靠性** | OpenClaw、Zeroclaw、QwenPaw、AstrBot、Hermes | OpenClaw #204775 更新路径设计、Docker Doctor 挂起；Zeroclaw #12943/#12944 配置迁移无法加载；QwenPaw b2 升级后 history.db 膨胀 30 倍；AstrBot 4.30 降级/再升级迁移冲突；Hermes 发布说明透明度不足 |
| **会话/长任务状态一致性** | OpenClaw、Zeroclaw、QwenPaw、Hermes、AstrBot、DSH | Codex 暂停无法恢复、session lane 卡死；Zeroclaw S1 不完整响应被报成功；QwenPaw doom-loop 误杀、max_iters 无提示；Hermes 网关重读全量历史、转录乱序；AstrBot 会话覆盖 API 异常；DSH 长会话 OOM/压缩损坏 |
| **数据完整性与存储治理** | OpenClaw、QwenPaw、Hermes、DSH、AstrBot | OpenClaw WAL inode 替换导致 B-tree 损坏；QwenPaw history.db 203 MB→6 GB；Hermes state.db 无界增长约 1 GB；DSH SessionFormatError；AstrBot SQLite 迁移冲突 |
| **安全权限与工具调用边界** | OpenClaw、Zeroclaw、AstrBot、Hermes、DSH | OpenClaw 工具 authority、Bash 审批、转发通知不可信；Zeroclaw P0/P1 安全审计整改；AstrBot `_PermissionGuardedTool` 白名单被跳过；Hermes 记忆/技能写入审批；DSH API 扣费与路由透明 |
| **多渠道/多入口行为一致性** | OpenClaw、Zeroclaw、QwenPaw、AstrBot、Hermes | OpenClaw WhatsApp/Slack/Signal；Zeroclaw skill learning 对 channel/webhook/gateway 不生效；QwenPaw 飞书失联；AstrBot Telegram/QQ/aiocqhttp 回归；Hermes Windows/macOS 平台差异 |
| **插件生态治理与隔离** | OpenClaw、Zeroclaw、QwenPaw、Hermes、AstrBot、DSH | OpenClaw 大插件捕获阻塞；Zeroclaw typed-media/runtime 拆分；QwenPaw 插件热重载失效；Hermes 插件目录扩张；AstrBot 插件与本体隔离 RFC；DSH 1700+ 插件发现困难 |
| **模型接入标准化与推理保真** | PicoClaw、AstrBot、Hermes、QwenPaw、OpenClaw | PicoClaw MiniMax-M4 `thinking_level` 丢失；AstrBot Gemini/Vertex/MiniMax/火山 TTS；Hermes MiniMax/Gemma 思维链泄漏；QwenPaw provider 禁用回退；OpenClaw Codex 集成回归 |
| **静默失败与可观测性** | Zeroclaw、QwenPaw、AstrBot、Hermes、DSH | Zeroclaw 失败被报成功；QwenPaw 工具未执行却当文本下发；AstrBot 文档字段缺失无报错；Hermes 用量显示 ×100 错误；DSH 扣费与 SSE keepalive 中断 |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 Agent OS：Gateway、跨渠道、插件、记忆、自动化、Codex、权限/更新治理 | 自托管重度用户、多 IM 用户、开发者 | Gateway 中心化 + bundled channels + 插件 DB + SQLite/WAL；覆盖面最广，系统复杂度最高 |
| **Zeroclaw** | 安全强化、Rust runtime 模块化、typed media、多内存后端、Web 仪表盘 | 安全敏感型自托管、工程团队 | 拆分 runtime crate；在 provider 请求边界统一 typed media；强调权限与审计整改 |
| **PicoClaw** | 轻量模型接入、provider preset、launcher 推荐、下游 fork 同步 | 轻量部署、硬件/边缘场景、低维护用户 | provider 层 opt-in preset；扩展点随上游目录重构漂移，下游移植成本较高 |
| **QwenPaw** | 企业/平台化：Platform-Worker、Web Console、PawApps、飞书、多 provider 回退 | 企业生产部署、NAS/云主机自托管、团队用户 | Python/Agent 平台 + per-chat transcript store；企业版上游化诉求强 |
| **Hermes Agent** | Desktop + Gateway + MCP + 插件生态 + 自我改进/审批 | 桌面重度个人用户、开发者、插件生态参与者 | Desktop/Gateway 双端、MCP 工具透传、canary 快速迭代；体验打磨与平台兼容并重 |
| **AstrBot** | 多 IM Bot 框架：QQ/Telegram/aiocqhttp、Provider 矩阵、Dashboard | IM Bot 运营者、社区机器人开发者 | pipeline + 平台适配器 + Provider 插件；发布频繁但 4.30 回归密集 |
| **DeepSeek Harness** | 插件生态与社区分发、DeepSeek 模型 harness | 插件开发者、社区工具维护者 | 无 Issues/PR，依赖 Discussions + Releases；生态热度高但核心交付透明度低 |

## 6. 社区热度与成熟度

- **超高吞吐快速迭代层：OpenClaw、Hermes Agent**  
  两者日更新量均达数百级，发布/canary 节奏快。Hermes 当前无未决 P0/P1，基本面更健康，但 306 个待合并 PR 和存储/平台问题显示评审与质量巩固压力；OpenClaw 发布吞吐更强，但 P0 稳定性债务与更新路径风险更高，属于“快速迭代但质量巩固不足”。
- **高活跃、质量巩固层：Zeroclaw、QwenPaw、AstrBot**  
  Zeroclaw 安全整改落地但评审积压与配置迁移风险并存；QwenPaw 处于 beta 密集迭代，存储膨胀/历史分页属阻断项；AstrBot 版本发布活跃，但 4.30.x 回归密度偏高，需要灰度验证和补丁治理。
- **维护型/轻量层：PicoClaw**  
  Issue 零流入、PR 单边活跃、积压清理中，健康度中性偏正；但评审吞吐低、依赖 PR 易 stale，扩展接口稳定性是长期风险。
- **生态热、核心交付冷：DeepSeek Harness**  
  插件生态与 Discussions 讨论活跃，但无 Release、无 Issues/PR 可核验，P0 问题未确认闭环；成熟度体现在生态社区，而非核心发布治理。

## 7. 值得关注的趋势信号

1. **“可靠性工程”成为 Agent 平台的核心竞争力**：升级回滚、迁移收敛、数据完整性、静默失败和可观测性，正从运维问题上升为产品信任问题。开发者应优先建设迁移测试、灰度发布、回滚路径和失败可见性。
2. **Gateway/运行时是新内核，也是新单点**：主线程阻塞、插件捕获、WAL/SQLite、会话增量索引、资源限额反复出现。建议采用异步隔离、插件沙箱、增量索引和资源配额，避免“功能越全、主线程越脆”。
3. **长任务与持久化会话进入分水岭阶段**：doom-loop 误判、max_iters 收尾、resume 失败、压缩损坏、OOM 表明 Agent 需要 durable execution、checkpoint、幂等和 provenance，而不仅是对话 UI。
4. **多入口一致性成为体验底线**：CLI、Web、IM、Desktop 的行为差异会被用户直接感知。平台适配器需要语义级契约测试，而非仅接口连通测试。
5. **插件生态从“数量增长”转向“治理与安全”**：插件发现、隔离、权限审批、供应链和 manifest 规范将成为下一阶段重点；否则生态繁荣会转化为维护成本和安全风险。
6. **模型接入层标准化加速**：provider preset、推理强度保真、工具调用参数容错、fallback、成本/路由透明，正在成为多模型 Agent 的基础能力。
7. **自托管/轻量场景的资源效率不可忽视**：NAS、ARM64、Windows、Docker 等环境下的内存、磁盘、PID 泄漏问题频繁出现。面向个人和边缘部署的项目，需要把资源上限和故障自愈纳入设计。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-04）

## 1. 今日速览

过去 24 小时项目维持高强度开发节奏：19 条 Issue 更新（16 条新开/活跃、3 条关闭）、50 条 PR 更新（40 条待合并、10 条已合并/关闭），无新版本发布。合并侧以安全与 Web/CI 修复为主，其中 P0/P1 安全审计整改 PR #12785 关闭，是今日权重最高的一次落地。待合并 PR 与已处理 PR 比例约为 4:1，评审吞吐已成为当前主要瓶颈。Bug 面集中在**配置迁移**与**多渠道行为一致性**两个主题，同时一条 S1 级问题已挂起超过四个月，需重点关注。

## 2. 版本发布

过去 24 小时无新 Release（0 个），项目处于版本间隙的 PR 密集累积阶段。

## 3. 项目进展

今日已合并/关闭的 10 条 PR 中，公开可见的重点如下：

| PR | 内容 | 推进意义 |
|---|---|---|
| [#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785) | fix(security): 修复 runtime、gateway、channels、providers、plugins、memory、UI 的 P0/P1 审计问题 | 今日最重要的落地，覆盖 `deny_all_tools` / `__none__` 策略执行、`excluded_tools` 与 delegate 去重豁免等权限与提权路径，直接提升整体安全基线 |
| [#12803](https://github.com/zeroclaw-labs/zeroclaw/pull/12803) | fix(web): `/api/status` 与仪表盘改为上报**生效**的内存后端 | 修复 #12802，消除“显示 sqlite、实际跑 PostgreSQL”的运维误导 |
| [#12867](https://github.com/zeroclaw-labs/zeroclaw/pull/12867) | fix(web): 分屏视图正确显示所选会话 | 修复分屏/标签切换时会话错位与刷新丢失 |
| [#12955](https://github.com/zeroclaw-labs/zeroclaw/pull/12955) | test(telegram): 为 mock 通道测试加 10s 超时预算 | 对应关闭 #12350，Telegram 测试不再挂死到 30 分钟 CI 超时 |
| [#12927](https://github.com/zeroclaw-labs/zeroclaw/pull/12927) | ci(web): 在 CI 中运行仪表盘逻辑测试 | 补齐此前 11 个从未被 CI 执行的 Web 测试文件 |
| [#11922](https://github.com/zeroclaw-labs/zeroclaw/pull/11922) | ci(web): 将仪表盘回归纳入必需门禁 | 与 #12927 配合，前端回归从“靠人工”转为“靠门禁” |
| [#12991](https://github.com/zeroclaw-labs/zeroclaw/pull/12991) | ci(github): 限制 path label 仅作用于 master PR，固定风险报告输入 | 修复 2026-12-02 起 `pull_request_target` 策略变更导致的三个 labeler `startup_failure` |

**结构性推进信号**：待合并队列中，@NiuBlibing 提交了一组同日系列重构（[#13042](https://github.com/zeroclaw-labs/zeroclaw/pull/13042)、[#13041](https://github.com/zeroclaw-labs/zeroclaw/pull/13041)、[#13040](https://github.com/zeroclaw-labs/zeroclaw/pull/13040)、[#13039](https://github.com/zeroclaw-labs/zeroclaw/pull/13039)、[#13038](https://github.com/zeroclaw-labs/zeroclaw/pull/13038)、[#13037](https://github.com/zeroclaw-labs/zeroclaw/pull/13037)、[#13036](https://github.com/zeroclaw-labs/zeroclaw/pull/13036)），统一收敛为「类型化多媒体（typed media）在 provider 请求边界成为唯一权威来源」，并移除 `ToolDispatcher::parse_response` / `format_results` 等废弃分发路径。这组 PR 与 #12697「拆分 zeroclaw-runtime crate」的架构方向一致，若成组合入，将显著降低 runtime 的隐式状态与重复解析逻辑。

## 4. 社区热点

| 条目 | 热度 | 诉求分析 |
|---|---|---|
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) Skill review/creation 对 channel、webhook、gateway 轮次完全不生效 | 8 评论，`priority:p2`、`status:accepted`、`risk:high` | 今日讨论最集中。用户开启了 `skill_improvement` 与 `skill_creation`，却发现学习闭环只在 CLI/cron 运行。背后是**能力在不同入口间不对等**：Web UI 与 IM 渠道被当作“二等公民”，这会直接削弱“个人 AI 助手越用越懂你”的核心卖点 |
| [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) 不完整的终端响应被上报为成功 | 5 评论，S1、`priority:p1`、`status:in-progress` | 最严重的信任类问题：provider 未给出可信最终答案时，runtime 或 delegate 仍向调用方返回成功。对自动化/Agent 编排场景是致命的——失败被静默吞掉 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 拆分 zeroclaw-runtime 为更小 crate | 4 评论，1 👍，`type:tracker` | 唯一获得点赞的条目，说明核心贡献者对模块化有共识；tracker 已明确 PR 顺序与认领人，属于“有计划的债务偿还” |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode 实施路线图 | 2 评论，`type:tracker` | V1/V2 决策已接受、V3 仍为未来 RFC，说明路线图治理相对克制，未提前承诺未定项 |

## 5. Bug 与稳定性

今日 16 条活跃 Issue 中绝大多数为 Bug，按严重程度排列：

| 级别 | Issue | 问题 | Fix 状态 |
|---|---|---|---|
| **S1** | [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | 不完整终端响应被报告为成功，工作流被阻断 | `status:in-progress`，无对应 fix PR 出现在今日列表；已挂起超 4 个月 |
| **S2** | [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | 技能学习闭环对 channel/webhook/gateway 不生效 | 已 accepted，无 fix PR |
| **S2** | [#12619](https://github.com/zeroclaw-labs/zeroclaw/issues/12619) | gateway 会话状态写入失败被忽略，`running` 卡死到重启，Stop 无法清除 | 无 fix PR |
| **S2** | [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | `config migrate` 同时保留 `channels` 与 `channels_config`，迁移结果无法加载 | 无 fix PR |
| **S2** | [#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998) | Discord/Matrix `multi_message` 模式丢失工具调用前的叙述文本（回归，源于未合并的 #12992） | 依赖 #12992 先落地，属分支头部回归而非 master 回归 |
| **S2** | [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) | Telegram 审批卡片将工具参数硬截断至 80 字符且无配置项 | 无 fix PR；安全相关性高（审批人看不到完整参数） |
| **S2** | [#12932](https://github.com/zeroclaw-labs/zeroclaw/issues/12932) | 配置响应性测试在多线程 Tokio runtime 内修改环境变量 | 无 fix PR，属 CI 稳定性隐患 |
| **S3** | [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | Live Logs 首屏请求失败后保持空白，需手动刷新才恢复 | 无 fix PR |
| **S3** | [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) | 创建技能中断留下的空目录永久占用该技能名（#12845 引入） | 无 fix PR |
| **S3** | [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) | 无 `schema_version` 且仅含空表通道段时，被误读为 V1 并生成损坏的默认别名 | 无 fix PR，与 #12944 同源（配置版本推断） |

**今日已闭环**：[#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)（内存后端上报错误，由 #12803 修复）、[#11658](https://github.com/zeroclaw-labs/zeroclaw/issues/11658)（Web 聊天输入框回复后不恢复焦点）、[#12350](https://github.com/zeroclaw-labs/zeroclaw/issues/12350)（Telegram 测试挂死 CI，由 #12955 修复）。

**风险评估**：配置子系统（#12943、#12944）在两天内连报两例，均集中在 `schema_version` 推断与 V2→V3→V4 迁移链路上，且都无 fix PR。考虑到迁移失败会直接导致 daemon 无法启动，建议优先于其他 S2 处理。

## 6. 功能请求与路线图信号

| 需求 | 关联 PR / 判断 |
|---|---|
| [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) 会话选择器显示简短主题摘要 | 无关联 PR，属体验增强；但与会话管理方向一致，可能被合并进下一次 Web UI 迭代 |
| [#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285) 允许从 ZeroCode 重命名会话 | 提出于 8 月，仅 1 评论，无 PR；与 #12968 同属“会话可识别性”诉求，建议合并设计 |
| [#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969) 区分“未设置”与“已设置但不覆盖”的内存选择器 | 与今日关闭的 #12803 同一作者、同一问题域，落地概率高，属 #12803 的收尾补丁 |
| [#12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960) 测试 CLI 保留插件名与工具工厂拒绝名单一致 | 承接 #12837，属测试补齐，成本低、易合入 |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode V1/V2 实施 | tracker 已接受决策，是最可能进入下一版本的大型特性 |
| PR [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) 可选 MariaDB/MySQL 内存后端 | size:XL，已持续更新 5 天；若通过评审，将补上“标准化 MariaDB 部署”这一明确用户场景 |
| PR [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) 浏览器用户名/密码与 TOTP 授权独立作用域 | 依赖 #12517/#12438/#12266，链式依赖较重，短期难合入 |
| PR [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) gateway 通过 RPC 转发插件 webhook | 标记 `needs-author-action`，作者侧需响应 |

## 7. 用户反馈摘要

- **多渠道能力不对等是最大不满来源**：多条 Issue（#11332、#12998、#12924）指向同一模式——CLI 路径行为正确，Matrix/Discord/Telegram/Web UI 路径出现缺失或退化。用户的真实场景是“把 Agent 常驻在 IM 与 Web 里”，而非只在终端使用。
- **对静默失败零容忍**：#9421 的核心不是功能缺失，而是“失败被伪装成成功”。在 delegate/自动化编排场景中，这会让上游系统基于错误结果继续执行。
- **配置迁移是升级摩擦的主要来源**：#12943、#12944 的配置均由用户手工维护或历史遗留（无 `schema_version`），迁移器把“能读”当成“读对了”，产出的配置反而无法加载。这类问题会直接劝退休眠用户升级。
- **安全审批的可观测性不足**：#12924 中审批卡片截断参数，审批人实际上无法判断自己批准了什么；这与今日合并的 #12785（P0/P1 安全整改）形成对照——策略层收紧了，但呈现层还没跟上。
- **正向信号**：今日关闭的 #11658（输入框焦点）、#12802（后端显示错误）均属“小而具体的体验刺点”，说明维护者对低级别可用性反馈仍有响应，而非只处理架构议题。

## 8. 待处理积压

**长期未闭环的高优先级 Issue：**

- [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421)（S1，创建于 2026-07-27，**逾 4 个月**）— 唯一的 S1，且直接关系结果可信度，建议提升为本周最高优先级。
- [#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285)（创建于 2026-08-23）— 会话重命名，长期仅 1 条评论，需明确“接受/拒绝”。
- [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341)（创建于 2026-08-25）— Goal Mode tracker，作为路线图锚点应定期同步进展。
- [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332)（创建于 2026-10-01，`status:accepted` + `risk:high`）— 已接受但两个月无 fix PR，存在“接受即搁置”的风险。

**长期挂起的 PR：**

- [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322)（2026-10-01，`needs-author-action`，size:XL）— 插件 webhook RPC 转发，需作者回应后推进。
- [#11634](https://github.com/zeroclaw-labs/zeroclaw/pull/11634)（2026-10-09）— Rust 工具链 1.98.0 → 1.100.1，CI 类 PR 积压近两月，会拖慢后续所有 CI 相关改动。
- [#11999](https://github.com/zeroclaw-labs/zeroclaw/pull/11999)（2026-10-23，dependabot，`risk:high`）— 9 项 GitHub Actions 升级，长期未合入会持续扩大与上游的差距。
- [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596)（2026-11-19）— 浏览器凭据作用域，链式依赖需拆解。

**维护者提示**：当前 40:10 的待合并/已处理比例，叠加 7 条同日提交的 runtime 重构系列 PR，评审队列存在集中拥堵风险。建议对 NiuBlibing 的 typed-media 系列做一次性成组评审，避免逐条往返消耗；同时把配置迁移两例（#12943/#12944）指派给同一 owner，一并修复版本推断逻辑。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-04｜数据源：sipeed/picoclaw GitHub**

> **数据说明**：本期 Issues 通道为 0 条（新开/活跃 0、关闭 0），PR 评论数与点赞数在原始数据中为 `undefined / 0`，因此第 5–7 部分无法基于用户评论做实证提炼，相关结论均标注为「基于 PR 元数据的推断」，不作为用户声音引用。

---

## 1. 今日速览

2026-12-04 的 PicoClaw 呈典型的**「PR 单边活跃、Issue 完全静默」**维护型状态：过去 24 小时 Issue 更新 0 条、PR 更新 6 条（待合并 3 / 已合并或关闭 3）、新版本 0 个。

当日唯一同日创建并更新的功能型 PR 是 **#3485（MiniMax-M4 直连 provider 支持）**，说明新增能力仍集中在模型接入层；关闭侧 3 条 PR（#1551、#1558、#2810）存续时长分别为约 265 / 264 / 210 天，属于长周期积压清理与下游 fork 同步，**当日没有面向终端用户的功能落地**。

待合并队列中 **2/3 为 Dependabot 依赖升级且已被打上 `stale` 标签**（#3473、#3474），依赖维护吞吐是当前最明显的短板。

**活跃度评估：偏低—中等（工程维护型日）**；**健康度：中性偏正面**——积压在收敛、功能线仍有迭代，但评审吞吐与依赖更新滞后，且 Issue 通道零流入需确认是「质量稳定」还是「分诊缺位」。

---

## 2. 版本发布

本期无新版本发布（0 个），无 Releases 数据，故不展开。

---

## 3. 项目进展

**今日关闭/合并 3 条 PR，全部为长周期存量，非新功能交付：**

| PR | 标题 | 作者 | 创建 | 存续 | 性质 |
|---|---|---|---|---|---|
| [#1551](https://github.com/sipeed/picoclaw/pull/1551) | fix: merge PR #1428 #1422 #1417 | @xuwei-xy | 2026-03-14 | ~265 天 | 多修复聚合 |
| [#1558](https://github.com/sipeed/picoclaw/pull/1558) | fix: merge PR #1344 #1342 #1341 #1331 | @xuwei-xy | 2026-03-14 | ~264 天 | 多修复聚合 |
| [#2810](https://github.com/sipeed/picoclaw/pull/2810) | Sync with upstream/main (1095 commits) + forward-port magicform customizations | @nuestraai | 2026-05-07 | ~210 天 | 下游 fork 同步 |

**推进解读：**

- **#1551 / #1558**：同一作者在 3 月发起的「聚合式合并 PR」，分别打包 3 个与 4 个上游修复（#1428/#1422/#1417、#1344/#1342/#1341/#1331）。两者在同一时间窗口被关闭，说明维护者正在**批量清理早期积压的修复通道**。⚠️ 需注意：数据口径为「已合并/关闭」合并统计，无法区分二者是否真正合入；建议维护者核对 #1551/#1558 所引用的 7 个底层 PR 是否已独立落地，避免修复在聚合 PR 关闭时被静默丢弃。
- **#2810**：下游（nuestraai / magicform）将上游约 1095 个提交同步进来，并把 6 个定制提交前向移植到上游重构后的新目录结构（agent loop 拆分为 `agent_*.go`、工具重组到 `pkg/tools/{fs,integration}/`、channel 配置迁移）。该 PR 关闭意味着**上游架构重构已完成一轮「下游可跟进」的验证**，但也暴露了明显的下游维护成本。
- **整体前进度**：本日进展以「存量收敛 + 下游对齐」为主，功能增量仅 #3485 一条且仍在评审中，项目净前進幅度**有限**（约等于一次中等规模的债务偿还）。

---

## 4. 社区热点

**本期无可量化的讨论热度**：0 条 Issue，6 条 PR 的评论数为 `undefined`、点赞均为 0。仅按「新鲜度 + 变更影响面」排序给出关注建议：

1. **[#3485](https://github.com/sipeed/picoclaw/pull/3485) feat: support MiniMax-M4 in the direct provider** — 当日唯一同日开更的 PR，作者 @octo-patch。诉求直指直连 provider 的**推理参数保真**：MiniMax-M4 路径在构造请求前丢失 `thinking_level`，且在返回工具结果时剥离了模型推理内容。方案是将 M4 作为**可选预设（opt-in preset）**并加入 launcher 的推荐模型列表。背后诉求是「同一模型在不同接入路径下行为一致」。
2. **[#2810](https://github.com/sipeed/picoclaw/pull/2810) upstream 同步（1095 commits）** — 变更体量最大，虽是 fork 侧动作，但其关闭时点对上游内部 API 稳定性具有参考价值（下游需为目录重构付出移植成本）。
3. **[#3474](https://github.com/sipeed/picoclaw/pull/3474) / [#3473](https://github.com/sipeed/picoclaw/pull/3473)** — 机器人依赖升级，零讨论、已被标记 `stale`，反映**自动化 PR 无人应答**的流程问题，而非技术争议。

---

## 5. Bug 与稳定性

> 本期 Issues 为 0，无用户侧 Bug 报告。以下为从 PR 描述中提取的**已存在缺陷（由 PR 自带修复）**：

| 严重度 | 问题 | 影响面 | Fix PR | 状态 |
|---|---|---|---|---|
| 中 | 直连 MiniMax provider 在请求构造前丢弃 `thinking_level`，导致 M4 推理强度设置失效 | 使用 MiniMax-M4 直连路径的用户，推理行为与配置不符 | [#3485](https://github.com/sipeed/picoclaw/pull/3485) | OPEN，待评审 |
| 中 | 返回工具结果时剥离模型推理（reasoning），造成多轮工具调用上下文丢失 | Agent 工具链场景下的推理连续性、可观测性 | [#3485](https://github.com/sipeed/picoclaw/pull/3485) | OPEN，待评审 |
| 低—中 | 依赖滞后：`aws-sdk-go-v2` 1.42.0 → 1.48.0（跨 6 个 minor）、`azcore` 1.22.0 → 1.24.0 | 潜在 CVE 与上游行为变更累积 | [#3474](https://github.com/sipeed/picoclaw/pull/3474)、[#3473](https://github.com/sipeed/picoclaw/pull/3473) | OPEN + `stale` |
| 观察项 | 上游目录重构（agent loop 拆分、tools 重组）带来的下游移植成本 | 下游 fork / 扩展开发者 | [#2810](https://github.com/sipeed/picoclaw/pull/2810) | CLOSED（下游已完成适配） |

**无崩溃、无回归级 Issue 上报**，稳定性面在数据上表现平静。

---

## 6. 功能请求与路线图信号

> 本期无用户提交的功能请求（Issues 0 条）。以下信号来自 PR 内容推断：

- **多 provider 能力对齐正在成为主线**：#3485 显示 MiniMax-M4 的接入形态是「opt-in preset + launcher 推荐模型」，这一模式很可能被复用于后续新模型接入。**判断：若评审通过，M4 预设与 launcher 推荐项可进入下一版本**（改动面限于 provider 层与配置，破坏性低）。
- **`thinking_level` / reasoning 保真度**被明确视为契约问题而非可选优化——信号是项目正把「推理强度与推理内容的端到端一致」作为 provider 实现的质量门槛。后续可能扩展到其他 provider 的同类校验。
- **扩展接口稳定性诉求上升**：#2810 中下游需前向移植 6 个定制提交以适配 `agent_*.go` 拆分与 `pkg/tools/{fs,integration}/` 重组，隐含路线图需求——**插件/工具扩展点的接口冻结或版本化**，否则下游同步成本会持续放大。
- **云 SDK 依赖（AWS / Azure）仍在维护**：说明项目保留了云厂商集成面（如 Bedrock / Azure 相关能力），后续依赖升级节奏需跟上。

---

## 7. 用户反馈摘要

**本期无可用素材**：Issues 为 0 条，PR 评论数为 `undefined`，全量 PR 点赞为 0，因此**无法提炼真实用户痛点、使用场景与满意度**。

方法论建议：若需稳定的用户声音板块，请在采集端补齐 `comments`、`reactions` 字段并纳入 PR 评论正文；同时可考虑对 `stale` 标记的 PR 增加「是否有维护者回应」的统计，用于量化响应缺口。**本期不以推断替代用户反馈。**

---

## 8. 待处理积压

**需维护者关注（按优先级）：**

1. **[#3485](https://github.com/sipeed/picoclaw/pull/3485)（OPEN，当日新建）** — 唯一功能增量且自带两处缺陷修复，建议优先安排评审，避免其像 #1551/#1558 一样滑入长周期队列（后两者存续约 9 个月）。
2. **[#3474](https://github.com/sipeed/picoclaw/pull/3474)（OPEN，`stale`，创建 2026-11-26）** — `aws-sdk-go-v2` 1.42.0 → 1.48.0，跨 6 个 minor 版本，跨度较大，尽早合入可降低后续冲突成本。
3. **[#3473](https://github.com/sipeed/picoclaw/pull/3473)（OPEN，`stale`，创建 2026-11-26）** — `azcore` 1.22.0 → 1.24.0，同上。两条依赖 PR 仅 8 天即被标 `stale`，建议核对 stale 策略阈值是否过激，或补充「依赖类 PR 免 stale」规则。
4. **存量核验（流程项）** — #1551 / #1558 关闭时引用的 #1428、#1422、#1417、#1344、#1342、#1341、#1331 共 7 个底层 PR 是否已独立合入，建议做一次批量核对，防止修复在聚合 PR 关闭时失效。
5. **Issue 通道零流入需定性** — 连续 0 条 Issue 更新既可能是版本稳定，也可能是模板/分诊流程阻碍上报；建议与历史均值对比确认基线。

---

**健康度小结**：项目处于「低 Issue 噪声 + 中等 PR 吞吐 + 债务清理中」的状态。正面信号是积压收敛与 provider 层仍在迭代；风险集中在**评审吞吐（新 PR 易转长期）、依赖滞后与下游扩展接口的架构漂移**三点。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报 · 2026-12-04

---

## 1. 今日速览

今日项目维持**高强度吞吐**：24 小时内 Issues 与 PR 合计更新 **65 条**（Issues 18 / PRs 47），社区提交侧十分活跃。但处理侧明显滞后——PR 待合并 **36 条**、已合并或关闭仅 **11 条**（处理率 23.4%），Issues 关闭率 11.1%（2/18），呈现典型的**"提交快、评审慢"积压形态**。

质量信号值得警惕：新开 Bug 中至少 **3 条属高影响回归**（#9061 存储膨胀 30 倍、#8991 飞书通道失联 14 分钟、#9060 会话加载失败），其中两条直接指向 `2.3.1-beta.2`，而该版本今日仍在 Release Duty 安装验证中（#9045）。

正面信号是**企业级采用与外部贡献者活跃度上升**：#8959 带来企业版上游整合的技术评审诉求（唯一获得 👍 的 Issue），同时单一外部贡献者 @passionworkeer 提交的 8 个小型修复 PR 仍在排队等待评审。

**活跃度评估：高活跃 / 中等健康度**——输入旺盛，但评审带宽与 beta 质量收敛是当前两个主要风险点。

---

## 2. 版本发布

今日**无新版本发布**。`v2.3.1-beta.2` 仍处于 Release Duty 安装验证阶段（[#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)，由 github-actions[bot] 于 2026-12-03 创建，截止 2026-12-03 12:36 UTC）。值得注意的是，README 截图刷新 PR [#9066](https://github.com/agentscope-ai/QwenPaw/pull/9066) 已引用 `v2.3.1b3` 界面，暗示 **b3 已在筹备中**。

---

## 3. 项目进展

今日已合并/关闭的 PR 共 11 条（展示区可见 3 条），主要推进两条主线：

| PR | 内容 | 价值 |
|---|---|---|
| [#9064](https://github.com/agentscope-ai/QwenPaw/pull/9064) | `fix(chats)`: 迁移时仅保留最终 legacy runtime 边界，回收历史快照 | 直接削减 legacy 迁移的冗余快照，是今日存储膨胀问题（#9061）的同向缓解动作 |
| [#9042](https://github.com/agentscope-ai/QwenPaw/pull/9042) | `fix(console)`: PawApps 启动完成后重试打开 | 修复控制台应用启动竞态，改善首屏体验 |
| [#9066](https://github.com/agentscope-ai/QwenPaw/pull/9066) | `docs`: 五语 README 同步更新 Console 截图至 v2.3.1b3 | 文档一致性维护 |

同时今日关闭了 2 条长期 Issue：[#6283](https://github.com/agentscope-ai/QwenPaw/issues/6283)（会话上下文自动附加真实时间，挂起 137 天）与 [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)（decision-model provider 硬白名单导致静默降级）。**长尾 Issue 开始被清理，是维护者重新分配评审注意力的积极信号。**

**整体推进度评估：中等偏弱。** 已合并项集中在快照/文档/前端重试等"修补型"改动；36 条待合并 PR 中不乏功能性修复（如 [#8615](https://github.com/agentscope-ai/QwenPaw/pull/8615) 网关上下文溢出识别、[#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825) provider 禁用回退），其积压正在延迟净收益的兑现。

---

## 4. 社区热点

**① [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 企业版 Platform-Worker 上游整合建议** — 5 评论 / 👍2（今日唯一有正面反应的 Issue，创建于 11-27，持续发酵）
基于 `v2.2.2.post1` 的企业版已在实际项目落地，作者明确提出四个诉求：哪些改动适合上游、哪些保持独立扩展、**是否需要补充通用扩展接口**、PR 如何拆分。背后是**商业化部署方希望降低 fork 维护成本**的典型诉求，涉及架构层面的扩展点设计，建议维护团队给出正式回应。

**② [#9056](https://github.com/agentscope-ai/QwenPaw/pull/9056) 「当前版本越来越卡」** — 5 评论
NAS 用户反馈新版操作不顺畅，怀疑功能膨胀导致内存占用上升。与 [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)（存储 30 倍膨胀）共同指向**轻量自托管场景的资源回归**，可能是同一批架构变更的不同侧面。

**③ [#8184](https://github.com/agentscope-ai/QwenPaw/issues/8184) Doom-loop gate 误杀合法轮询** — 5 评论（已挂起 53 天）
看门狗无法区分"agent 卡死重复"与"按任务指令等待长时后台任务"，且终止后 cron 仍记录成功。属于**长任务自动化的信任问题**，与 #5101、#7775 构成同一主题簇。

**④ [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) 升级后 transcript 膨胀约 30 倍** — 2 评论（当日新开）
203 MB 的 `history.db` 迁移后变成 6.0 GB，单会话 5.7 GB。这是**生产实例升级的阻断级问题**，且与 #9060（旧消息游标 400）同源，均出自 per-chat transcript 存储改造。

**⑤ PR 侧**：[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934)（size/XXL，媒体省略与大截图保留，Under Review）与 [#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825)（size/L，provider 禁用回退）为当前体量最大、影响面最广的待评审项。

---

## 5. Bug 与稳定性

今日新报/活跃 Bug 按严重度排列：

### P0 — 数据与可用性
| Issue | 问题 | Fix PR |
|---|---|---|
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | `2.3.1b2` transcript store 膨胀 ~30×，203 MB → 6.0 GB（单会话 5.7 GB） | 疑似相关：[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)（revision 改为共享字段+增量）、[#9064](https://github.com/agentscope-ai/QwenPaw/pull/9064)（已关闭，回收旧快照）。两者均未显式标注 Fixes #9061 |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | 飞书长连接轮换后彻底失联 14 分钟，worker 零重连日志，全部回复 `CHANNEL_NOT_CONNECTED` | **无直接 fix**。[#9065](https://github.com/agentscope-ai/QwenPaw/pull/9065) 处理 remote-access 凭证丢失重试，方向相近但通道不同 |

### P1 — 功能错误 / 静默失败
| Issue | 问题 | Fix PR |
|---|---|---|
| [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) | `2.3.1b2` 旧消息 id 分页返回 400 `Invalid history cursor`，移动端 Web App 会话加载失败 | 无 |
| [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) | 仅含 tool-call、无文本的回复被当作纯文本下发，**工具从未执行**（静默错误行为） | 无直接 fix；[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907) 修正空文本块提取，疑为相关前置 |
| [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) | 插件热重载后，该插件工具在本轮内全部不可用（跨插件 generation 失效） | 无 |
| [#8184](https://github.com/agentscope-ai/QwenPaw/issues/8184) | Doom-loop gate 误杀合法轮询，cron 记录假成功 | 无（积压 53 天） |
| [#7775](https://github.com/agentscope-ai/QwenPaw/issues/7775) | 达到 `max_iters` 时无最终答案、无警告，最终强制收尾调用被抢占 | 无（积压 80 天） |

### P2 — 安装 / 开发体验 / UI
| Issue | 问题 | Fix PR |
|---|---|---|
| [#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987) | 官方安装脚本在 PyPI 镜像连通性检查处静默挂死（腾讯云 CVM） | 无 |
| [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) | Windows 下 `pre-commit run mypy` 报 10 个 `arg-type` 错误，Linux CI 全绿导致长期漏检 | ✅ [#9049](https://github.com/agentscope-ai/QwenPaw/pull/9049)（Under Review） |
| [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | legacy 插件生命周期集成测试在 Windows 超时（`timeout=30`） | 无 |
| [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063) | 工具卡片执行中标题行高度跳动，聊天内容上下抖动 | 无 |
| [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) | 新版在 NAS 上明显卡顿，疑内存占用上升 | 无 |

**稳定性小结**：`2.3.1-beta.2` 已暴露存储膨胀 + 历史分页两类数据层回归，建议在 b3 发布前作为**阻断项**收敛；飞书通道失联缺少重连兜底与可观测日志，属生产环境风险敞口。

---

## 6. 功能请求与路线图信号

| 诉求 | 来源 | 纳入可能性判断 |
|---|---|---|
| **企业版扩展接口 / Platform-Worker 上游化** | [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)（👍2，5 评论） | 中高。已有可运行实现，缺的只是拆分与接口约定，是低成本高回报的上游吸收机会 |
| **云端多用户托管版** | [#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059) | 低（短期）。与当前单实例架构差距较大，但与企业版诉求形成同一商业方向 |
| **长任务 / Agent Loop 稳定性优化** | [#5101](https://github.com/agentscope-ai/QwenPaw/issues/5101) + [#8184](https://github.com/agentscope-ai/QwenPaw/issues/8184) + [#7775](https://github.com/agentscope-ai/QwenPaw/issues/7775) | 高。三条独立 Issue 指向同一机制缺陷（迭代预算、看门狗判定、收尾保障），具备打包成"长任务可靠性"里程碑的条件 |
| **资源占用轻量化** | [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) + [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | 高。已由 #9064/#9067 从存储侧开始动手，内存侧尚无对应 PR |
| **飞书富媒体消息解析** | [#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029)（location 消息转可读文本） | 高。PR 已就绪，补齐通道能力拼图 |
| **会话上下文注入真实时间** | [#6283](https://github.com/agentscope-ai/QwenPaw/issues/6283)（今日关闭） | 已进入落地轨道，长会话日期混淆问题有望解决 |

---

## 7. 用户反馈摘要

**使用场景分布**：NAS / 家庭自托管、腾讯云 CVM 等轻量云主机、企业内生产部署、飞书作为主力 IM 通道、移动端 Platform Web App。

**真实痛点**：
- **"越升级越重"** — NAS 用户明确对比新旧版本流畅度，将卡顿归因于功能堆叠带来的内存膨胀（#9056）。轻量自托管是 QwenPaw 的差异化阵地，性能回归的感知成本很高。
- **升级即事故** — 长期运行实例升级到 b2 后磁盘从 203 MB 涨到 6 GB（#9061），且旧会话直接打不开（#9060）。用户对 **beta 版本的迁移安全性**信任受损。
- **通道可靠性焦虑** — 飞书轮换当晚前三次都 2–8 秒自愈，第四次却 14 分钟无日志、无重连、需人工介入（#8991）。用户要的不只是修复，更是**可观测性与自愈能力**。
- **静默错误最难排查** — 工具调用被当作文本发给用户（#9004）、doom-loop 误杀后 cron 记假成功（#8184）、`max_iters` 耗尽无任何提示（#7775）——三者共同点是**用户看不到失败**。
- **Windows 贡献者门槛** — 文档承诺的 pre-commit 门禁在 Windows 上直接失败（#9044、#8993），Linux CI 全绿掩盖了问题，对新人贡献者不友好。

**满意面**：企业用户愿意投入工程资源做上游整合（#8959），说明核心架构的可扩展性与实际生产价值获得认可；外部贡献者持续提交高质量小修复（@passionworkeer 单日 8 个 PR 在队列中），社区黏性良好。

---

## 8. 待处理积压

### 长期未闭环 Issue
| Issue | 挂起时长 | 说明 |
|---|---|---|
| [#5101](https://github.com/agentscope-ai/QwenPaw/issues/5101) Agent Loop 长任务稳定性优化 | **176 天**（2026-06-11） | 与今日仍活跃的 #8184、#7775 同源，建议合并为一个 tracking issue 统一收口 |
| [#7775](https://github.com/agentscope-ai/QwenPaw/issues/7775) `max_iters` 耗尽无最终答案 | 80 天 | 用户可见的静默失败，缺 fix PR |
| [#8184](https://github.com/agentscope-ai/QwenPaw/issues/8184) Doom-loop gate 误判 | 53 天 | 今日仍有更新，讨论未收敛 |

### 待评审 PR（评审带宽瓶颈）
| PR | 等待时长 | 说明 |
|---|---|---|
| [#8615](https://github.com/agentscope-ai/QwenPaw/pull/8615) 网关上下文溢出 400 识别 | **27 天**（Under Review） | 影响所有 OpenAI 兼容网关用户，长期 Under Review 易流失贡献者 |
| [#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825) provider 禁用时回退全局默认（size/L） | 15 天 | 修复 chat 执行、模型指示器、`/model` 命令多处失败 |
| [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) 媒体省略与大截图保留（size/XXL） | 8 天 | 体量大，需专门评审窗口 |
| **@passionworkeer 的 8 个 size/XS–S 修复**（[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)、[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)、[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)、[#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909)、[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)、[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)） | 8–9 天 | 均为边界条件加固（null 处理、JSON 解析、schema `allOf`、RFC 6901 索引），单条成本低、合并收益明确，**建议批量集中评审以快速清空队列** |

### 维护者行动建议
1. **阻断项优先**：#9061 / #9060 与 `2.3.1-beta.3` 发布绑定，需明确 #9067 是否覆盖该场景。
2. **批量清队**：9 个外部小修复 PR 可一次性 review，直接改善贡献者留存。
3. **统一收口**：#5101 / #7775 / #8184 合并为"长任务可靠性"tracking，避免同类问题散落。
4. **正式回应 #8959**：企业版上游化是当前唯一的架构级路线图输入，宜给出明确取舍标准。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-04

> 数据窗口：过去 24 小时（截至 2026-12-04）｜数据源：GitHub Issues / PRs / Releases
> 数据说明：PR 列表中的评论数字段为 `undefined`，因此 PR 部分改按“关闭状态 + 更新时效 + 变更主题”排序，不打评论量排名。

---

## 1. 今日速览

1. 项目处于**极高吞吐状态**：24 小时内 Issues 更新 365 条、PR 更新 500 条，合计触达 865 个协作对象，对一个单仓 Agent 项目而言属于超大规模并发。
2. **消化能力落后于流入速度**：Issues 关闭率 18.4%（67/365），PR 合并/关闭率 38.8%（194/500），仍有 306 个 PR 待合并，评审（review）而非开发是当前主瓶颈。
3. 今日发布 1 个 canary 版本 `v0.23.6+canary.20261204T064749Z`，仍处 0.23.x canary 通道，说明主干在快速迭代而非冻结。
4. 缺陷结构明显偏向**会话状态一致性与网关性能**（sessions/gateway 标签占今日热门 Issues 近半），桌面端（Desktop）与 Windows/macOS 平台问题次之。
5. 唯一 P1 级 Issue [#157356](https://github.com/NousResearch/hermes-agent/issues/157356)（Windows 网关 `service_identity_unverified`）已关闭，当前无未决 P0/P1，**稳定性基本面健康**。

---

## 2. 版本发布

### canary.20261204T064749Z-v0.23.6

- **版本号**：`Hermes Agent v0.23.6+canary.20261204T064749Z`
- **发布日期**：2026-12-04
- **渠道**：canary（预发布，非稳定通道）
- **链接**：Releases 页（tag `canary.20261204T064749Z-v0.23.6`）

**可见内容**：本次 Release Notes 公开部分主要为 **Hermes Desktop 下载矩阵**（macOS Apple Silicon 提供 DMG 产物，其余平台条目在抓取数据中被截断）。发布说明正文中的构建表（`HERMES_BUILDS_TABLE`）未在数据中展开，因此**无法从现有数据确认具体功能变更、破坏性变更或迁移步骤**。

**判断与建议**：
- 标记为 canary 且时间戳精确到分钟（`T064749Z`），符合“每次主干构建自动发版”的模式，**不建议生产用户跟进**。
- 由于 0.23.x 仍为 canary 序列，未出现 major/minor 跳跃，**暂无证据表明存在需要迁移配置的破坏性变更**；建议维护者在 canary 说明中补齐 build 表与变更摘要，否则下游（尤其 Docker 镜像用户，见 [#156311](https://github.com/NousResearch/hermes-agent/issues/156311)）难以判断是否值得升级。

---

## 3. 项目进展

今日 194 个 PR 被合并或关闭，以下为其中**语义上最有价值**的推进（按影响面排序）：

| PR | 状态 | 推进内容 | 意义 |
|---|---|---|---|
| [#150270](https://github.com/NousResearch/hermes-agent/pull/150270) | CLOSED | 在全部输出面上剥离 MiniMax/Gemma 的**非对称 channel 内联思维链**（`<\|channel>thought…<channel\|>`） | 修复兼容 OpenAI 协议的第三方中转模型“把推理过程当正文吐出”的渲染污染，影响所有流式界面 |
| [#147590](https://github.com/NousResearch/hermes-agent/pull/147590) | CLOSED | `cron` 的 `reconcile_pending` 在恢复投递前先安装 fire secret scope | 修复网关重启/崩溃后**定时任务投递目标解析失败**的隐性故障，提升 cron 可靠性 |
| [#163826](https://github.com/NousResearch/hermes-agent/pull/163826) | CLOSED | 修复 `_should_skip_external_secret_sources()` 只对 `hermes update` 生效，导致 `hermes kanban <verb>` 提前解析 `op://` 密钥 | 消除 Kanban 命令在无密钥环境下的启动阻塞，属可用性修复 |
| [#158295](https://github.com/NousResearch/hermes-agent/pull/158295) | CLOSED | 修复 `pytest tests/tools/` 同进程运行时 `plugins` 模块缺少 `platforms`/`web` 属性造成的 43 个错误簇 | 恢复测试套件可信度，间接改善后续 PR 的 CI 通过率 |
| [#161691](https://github.com/NousResearch/hermes-agent/pull/161691) / [#160866](https://github.com/NousResearch/hermes-agent/pull/160866) / [#162383](https://github.com/NousResearch/hermes-agent/pull/162383) / [#163996](https://github.com/NousResearch/hermes-agent/pull/163996) | CLOSED | 插件目录 pin 更新：hermes-resetwatch 0.2.31、hermes-tripo 0.4.1、OpenMail 0.4.3，新增 video_workflow | 生态目录持续扩张，插件供给是当前增长最快的产品面 |

**整体推进评估**：今日合并集中在**可靠性补丁 + 生态目录更新**两类，缺少架构级落地。与此同时主干上新增了大量桌面端 UI 修复 PR（见下节），说明 0.23.x 阶段重心在**打磨体验与收敛债务**。

---

## 4. 社区热点

### Issue 侧（按评论数）

| Issue | 评论 | 主题 | 诉求分析 |
|---|---|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | **121** | RFC：DOC-CHAIN 基底网络的读取、治理与压缩 | 全场唯一的超长讨论。核心诉求是**“持久记录必须熬过会话压缩且保留 provenance，Agent 应重读而非让用户复述”**。121 条评论 + 自 10-23 持续至今，说明这是社区主导的架构议题，但 **0 👍 且有 `P4` 标签**，反映维护者优先级低、社区热情高，存在预期错配风险 |
| [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) | 23 | 网关每次变更都重读全量会话历史 | 数千会话规模下吃 1.5–2.5 核、Desktop 请求 30s 超时。**这是规模化用户的硬阻塞**，与 [#156339](https://github.com/NousResearch/hermes-agent/issues/156339)（多 profile 空闲烧 0.5–1.2 核）同源：会话存储缺少增量索引 |
| [#137287](https://github.com/NousResearch/hermes-agent/issues/137287) | 21 | Desktop 会话记录随机重复/乱序/丢失消息 | 数据完整性问题，但 `needs-repro` 挂了一个多月，**复现困难导致长期悬空** |
| [#138836](https://github.com/NousResearch/hermes-agent/issues/138836) | 18 | Desktop Kanban 通知/唤醒/压缩/attention 事件的生命周期缺口 | 用户已自行做“合并式”总结，属高质量报告，缺的是策略定义而非代码 |
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) | 18（**9 👍，全场最高**） | Anthropic OAuth 用量 0–1% 被渲染成 100% 已用 | `used = float(util) * 100` 的 ×100 缩放错误，**一行修复、影响计费信任**，却已开放 5 个月，是“高性价比未修”典型 |

### PR 侧

今日 PR 讨论数据缺失，但**更新节奏本身构成热点信号**：维护者 `@teknium1` 在 12-04 当天连续提交 [#163957](https://github.com/NousResearch/hermes-agent/pull/163957)（聊天项目归属回弹）、[#163950](https://github.com/NousResearch/hermes-agent/pull/163950)（折叠侧栏分隔线对齐），均为细粒度桌面打磨，显示**核心团队今日产能投在 Desktop 体验**而非网关性能议题——与 #146643 的高热度形成落差。

---

## 5. Bug 与稳定性

### 已闭环
- **[P1] [#157356](https://github.com/NousResearch/hermes-agent/issues/157356)（CLOSED）** Windows 桌面版断电后无法启动：`whoami.exe` 被解析到捆绑 Git 的 coreutils，触发 `service_identity_unverified`。**今日关闭，是本期最重要的稳定性胜利**（P1 + 平台级不可用）。

### 未决 P2（按影响排序）

| Issue | 影响 | 是否已有 fix PR |
|---|---|---|
| [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) 网关重读全量历史 | 规模化部署不可用、Desktop 超时 | ❌ 无（需存储层改造） |
| [#158976](https://github.com/NousResearch/hermes-agent/issues/158976) `state_meta` 已结算条目永不删除，`state.db` 增长约 1 GB | 磁盘无界增长，长期必然爆 | ❌ 无，但修复面明确（结算后清理） |
| [#137287](https://github.com/NousResearch/hermes-agent/issues/137287) Desktop 转录重复/乱序/丢消息 | 数据可信度 | ❌ `needs-repro` |
| [#138836](https://github.com/NousResearch/hermes-agent/issues/138836) Kanban 投递策略缺口 | 消息可能丢失 | ❌ |
| [#137838](https://github.com/NousResearch/hermes-agent/issues/137838) macOS 网关反复 exit 75（存活探针漏检） | 后台服务不稳定，**根因未确认（作者已撤回原假设）** | ❌ |
| [#156339](https://github.com/NousResearch/hermes-agent/issues/156339) 多 profile 下网关空闲烧核 | 能耗/成本 | ❌ |
| [#140222](https://github.com/NousResearch/hermes-agent/issues/140222) 带 monitor 的 cron 每 tick 建空会话 | 会话库污染 | ❌ |
| [#123345](https://github.com/NousResearch/hermes-agent/issues/123345) `terminal(notify=true)` 被校验器拒绝 | 工具调用直接失败 | ❌（布尔/列表判别逻辑缺陷，易修） |
| [#88945](https://github.com/NousResearch/hermes-agent/issues/88945) Windows 无控制台进程弹黑窗（缺 `CREATE_NO_WINDOW`） | 体验粗糙 | ❌ |
| [#151351](https://github.com/NousResearch/hermes-agent/issues/151351) Windows ticket bridge 10s/30s 自杀计时器 | 一次慢请求引发整轮 boot 重跑 | ❌ |
| [#151619](https://github.com/NousResearch/hermes-agent/issues/151619) Safari 长 prompt 因 Web Lock 名 >1024 字符卡死 | 上游 cause，Web 端阻塞 | ❌（标注 `cause/upstream`） |

### 已在 PR 队列中的稳定性修复
- [#101966](https://github.com/NousResearch/hermes-agent/pull/101966)（OPEN，自 09-03）：终端超时后**拒绝完全相同的重试**，防止半完成的写入/部署被重复执行——安全相关，建议优先。
- [#144445](https://github.com/NousResearch/hermes-agent/pull/144445)（OPEN）：memoise 每次终端调用的 PATH 设置，缓解 64 子代理扇出时 GIL 阻塞。
- [#163989](https://github.com/NousResearch/hermes-agent/pull/163989)（OPEN）：修复 Vitest `isolate:false` 引入的跨文件状态泄漏，属测试基建回归。
- [#164010](https://github.com/NousResearch/hermes-agent/pull/164010)、[#164001](https://github.com/NousResearch/hermes-agent/pull/164001)（OPEN）：分别修复“完成态回复吞掉字面量 `*`（如 cron 表达式）”与 macOS 中日韩 IME 候选键被 composer 快捷键劫持——**两类都是会直接损坏用户输入内容的高感知缺陷**。

**稳定性结论**：无 P0/P1 未决，但**“数据完整性类”（转录错乱、state.db 无界增长、Kanban 丢消息）与“平台类”（Windows/macOS 各 4+ 条）构成两条持续出血线**，且大多没有对应 PR。

---

## 6. 功能请求与路线图信号

| 需求 | 热度 | 是否可能进入下一版本 | 判断依据 |
|---|---|---|---|
| [#86620](https://github.com/NousResearch/hermes-agent/issues/86620) Tool Search 延迟加载豁免白名单（把特定插件/MCP 工具固定为 always-eager） | 12 评论，`needs-decision` | **较可能** | 痛点明确（目前只能改 `_HERMES_CORE_TOOLS` 源码），实现面小，已有清晰设计方向 |
| [#81885](https://github.com/NousResearch/hermes-agent/issues/81885) 本地跨会话 intercom（发现 + 对等收件箱） | 9 评论，**4 👍** | 中期 | 多会话并行是 Agent 真实工作流，但涉及 sessions 架构，与 [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) 的存储重构耦合 |
| [#63651](https://github.com/NousResearch/hermes-agent/issues/63651) 记忆/技能写入审批的网关按钮与回复意图 | 7 评论，2 👍 | 较可能 | `memory.write_approval` 已存在，缺的只是 Telegram/网关侧交互层，属补全而非新建 |
| [#64890](https://github.com/NousResearch/hermes-agent/issues/64890) 把 `POST /v1/runs` 的 per-run metadata 透传到 MCP `tools/call` | 10 评论 | 中期 | 企业/多租户相关方可归因，是 MCP 生态落地的前置条件 |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) DOC-CHAIN 持久化压缩基底 | **121 评论** | 低（短期） | `P4` + RFC 形态，社区推动力远大于维护者排期 |
| [#145171](https://github.com/NousResearch/hermes-agent/issues/145171) 入口统一切换到网关会话权威（serve / remote Desktop / web） | 10 评论 | 中期 | 跟踪型 issue，是 #134889 的 fast-follow，属既有路线图 |
| [#88297](https://github.com/NousResearch/hermes-agent/pull/88297) Dashboard 输出 HSTS 头 | PR 开放中 | 较可能 | 改动小、纯增益，仅缺评审 |

**路线图判读**：今日社区信号集中在**“工具可见性控制”与“审批/权限交互”**两端，与项目“个人 AI 助手 + 自我改进写入”的定位一致；架构级提案（#143379）短期不会进入版本。

---

## 7. 用户反馈摘要

- **“规模一大就崩”是最高频的真实痛点**：多位用户描述同一场景——会话累积到数千条后，`session.resume` / `prompt.submit` 30 秒超时并报 “Hermes gateway connection closed”。这不是功能缺失，而是**存储层未做增量索引**导致的成长天花板。
- **对桌面端内容正确性极度敏感**：转录重复/乱序（#137287）、字面 `*` 被 Markdown 修复器吞掉（#164010）、CJK IME 候选键被劫持（#164001）、窗口整片变黑（#138546）——用户能精确描述“我的消息和助手回复随机散落成重复项”，说明**日常重度使用**，也说明 UI 层回归的**感知伤害远高于功能缺失**。
- **计费/用量显示不信任**：#58226 的 9 个 👍 是全场最高反应，评论直指“几乎未用的账号显示 100% 已用”。对个人助手类产品，**用量展示错误直接侵蚀订阅信任**。
- **平台差异带来的“二等公民”感**：Windows 侧集中出现弹黑窗（#88945）、ticket bridge 自杀（#151351）、网关无法启动（#157356，已修）；macOS 侧有 exit 75（#137838）与 `_pid_recycled` 指纹漂移（#135344）。用户报告普遍**自带复现步骤与源码定位**，质量很高。
- **满意度侧写**：多条 Issue 由 Hermes Agent 自身自动提交（如 #125702 注明 “auto-submitted by Hermes Agent”），用户已在用 Agent 管理 Agent 的缺陷——这是**产品黏性与自举能力的正面信号**。

---

## 8. 待处理积压（提醒维护者）

### 长期未响应的高价值 Issue

| Issue | 创建 | 停留 | 备注 |
|---|---|---|---|
| [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) Anthropic 用量 ×100 缩放错误 | 2026-07-04 | **约 5 个月** | 9 👍 全场最高，一行修复，建议立即处理 |
| [#63651](https://github.com/NousResearch/hermes-agent/issues/63651) 记忆/技能写入审批按钮 | 2026-07-13 | 约 4.7 个月 | 2 👍，方案已成形 |
| [#64890](https://github.com/NousResearch/hermes-agent/issues/64890) per-run metadata 透传 MCP | 2026-07-15 | 约 4.6 个月 | 10 评论，生态关键 |
| [#81885](https://github.com/NousResearch/hermes-agent/issues/81885) 跨会话 intercom | 2026-08-08 | 约 4 个月 | 4 👍 |
| [#86620](https://github.com/NousResearch/hermes-agent/issues/86620) Tool Search 豁免白名单 | 2026-08-15 | 约 3.6 个月 | 带 `needs-decision`，**需要一次明确的取舍结论** |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) DOC-CHAIN RFC | 2026-10-23 | 约 1.4 个月，**121 评论** | 讨论量第一但 `P4`，建议给出 accept / defer 的正式答复，避免社区空转 |

### 长期挂起的 PR

| PR | 创建 | 停留 | 风险 |
|---|---|---|---|
| [#82823](https://github.com/NousResearch/hermes-agent/pull/82823) 切换网关/Profile 时清理 Desktop 项目状态 | 2026-08-10 | **约 3.8 个月** | 与今日新 PR [#163957](https://github.com/NousResearch/hermes-agent/pull/163957)（项目归属回弹）**同一问题域**，存在重复劳动/冲突风险，建议合并处理 |
| [#88297](https://github.com/NousResearch/hermes-agent/pull/88297) Dashboard HSTS 头 | 2026-08-17 | 约 3.6 个月 | 纯安全增益、改动极小，仅缺评审 |
| [#101966](https://github.com/NousResearch/hermes-agent/pull/101966) 终端超时后拒绝完全相同的重试 | 2026-09-03 | 约 3 个月 | **防重复副作用的安全补丁**，长期未合入是实质风险敞口 |
| [#131479](https://github.com/NousResearch/hermes-agent/pull/131479) 流式输出经脱敏的工具参数与完整结果 | 2026-10-02 | 约 2 个月 | 涉及脱敏边界，需安全评审资源 |
| [#144445](https://github.com/NousResearch/hermes-agent/pull/144445) 终端 PATH 设置 memoise + 抑制 spill 清理 | 2026-10-25 | 约 1.3 个月 | 直接对应扇出场景性能问题 |

---

### 编辑备注（数据局限）

1. 本报告 Release 章节只能确认版本号、日期与 Desktop 下载矩阵，**变更清单因源数据截断而缺失**，故未对“破坏性变更/迁移注意事项”做任何推断性陈述。
2. PR 侧评论数为空（`undefined`），热点分析改用“更新时效 + 维护者参与 + 变更语义”替代，可能与真实讨论热度存在偏差。
3. 365/500 的日更量级意味着本报告仅覆盖按评论数排序的前 30 条 Issue 与前 20 条 PR，**长尾中可能仍有高严重度条目未被采样**。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报 · 2026-12-04

> 数据来源：GitHub AstrBotDevs/AstrBot｜统计窗口：过去 24 小时

---

## 1. 今日速览

- **整体活跃度：高**。过去 24 小时 Issues 更新 16 条（新开/活跃 11、关闭 5），PR 更新 41 条（待合并 32、已合并/关闭 9），并发布 v4.30.3 版本，属于典型的"高提交、高反馈"日。
- **核心矛盾集中在 v4.30 升级回归**：Telegram 长轮询丢消息（#11636）、本地 shell 沙箱僵尸进程耗尽 PID（#11635）、会话覆盖 API 异常导致 `/llm` 失败（#11632/#11643）三起问题均为 4.30.x 版本引入，且均无对应 fix PR 关联，需优先排期。
- **PR 供给侧健康但积压偏多**：32 条待合并 PR 中，平台适配器稳定性修复（Telegram/QQ/aiocqhttp）与 Provider 能力扩展（Gemini/Vertex/MiniMax/火山 TTS）两条主线并行，合并率约 22%，维护者负载较高。
- **架构级议题持续发酵**：[#3210 插件与本体隔离 RFC](https://github.com/AstrBotDevs/AstrBot/issues/3210) 累计 13 条评论、16 👍，是今日社区热度最高的条目，反映插件生态膨胀已构成真实维护压力。

---

## 2. 版本发布

### v4.30.3（2026-12-03）

- **发布说明**：这是 v4.30.x 系列的一个补丁版本，发布说明中特别提示——**若从 v4.30.0 之前版本升级，请先阅读 [v4.30.0 更新日志](https://github.com/AstrBotDevs/AstrBot/releases/tag/v4.30.0)**。
- **破坏性变更/迁移注意**：本版 release note 未列出新的破坏性变更，但**存在 v4.30 引入的数据迁移风险**，详见 [#11527](https://github.com/AstrBotDevs/AstrBot/issues/11527)：从 4.30.0-beta.2 降级到 4.29.4 后 WebChat 全量 500，再次升级回 4.30 时因 V2/V3 对话存储迁移冲突无法启动（SQLite `data_v4.db`）。该 Issue 已于今日关闭，但**建议所有通过 Launcher 本地部署且曾降级的用户先备份数据库再升级**。
- **配套修复建议**：同窗口内 Telegram 侧出现回归（#11636），社区已提交 [#11637](https://github.com/AstrBotDevs/AstrBot/pull/11637) / [#11639](https://github.com/AstrBotDevs/AstrBot/pull/11639) 两条修复 PR，尚未合入 v4.30.3，预计进入下一个补丁版本。

---

## 3. 项目进展

今日 9 条 PR 已合并/关闭，推进重点如下：

| 方向 | PR | 说明 |
|---|---|---|
| CI 提效 | [#11640](https://github.com/AstrBotDevs/AstrBot/pull/11640)（CLOSED） | 拆分自 #11468，为 Dashboard CI 增加 PR concurrency 取消 stale run、路径过滤跳过纯后端/文档 PR，直接减少无效构建。 |
| 生态治理 | [#11082](https://github.com/AstrBotDevs/AstrBot/pull/11082)（CLOSED） | "大肥鱼鱼咖" fork 产品化为托管 QQ 官方机器人 SaaS 的提案被关闭，说明上游对"在主干内产品化分叉"持保留态度，生态边界更清晰。 |
| 平台修复 | [#11640](https://github.com/AstrBotDevs/AstrBot/pull/11640)、#11636 关联的 Telegram 修复进入评审队列 | 平台适配器稳定性成为本周期主线。 |

**推进幅度评估**：今日合并以 CI 基础设施与社区治理为主，功能面增量有限；但待合并队列中已有多个高价值 PR 处于评审后期（见下节），预计未来 2–3 天会出现一次集中合并。

**重点待合并 PR（临近合入）**：

- [#10125](https://github.com/AstrBotDevs/AstrBot/pull/10125) — URL 下载 SSRF 防护（DNS pinning），安全向，已挂起约 2.5 个月。
- [#11641](https://github.com/AstrBotDevs/AstrBot/pull/11641) — Provider 凭证/通道耗尽时快速失败 + 故障转移软冷却，可消除 90–140s 的重试延迟尖刺。
- [#11642](https://github.com/AstrBotDevs/AstrBot/pull/11642) — 关闭 pipeline/aiocqhttp 的流式与阶段异步生成器，修复反向 WebSocket 断连与 ResultStore 并发问题。
- [#11616](https://github.com/AstrBotDevs/AstrBot/pull/11616) / [#11615](https://github.com/AstrBotDevs/AstrBot/pull/11615) / [#11614](https://github.com/AstrBotDevs/AstrBot/pull/11614) — Provider 层三连修：请求级 `response_format`/`max_tokens`/`temperature`、OpenAI `extra_body` 双重嵌套解包、Gemini `thinkingConfig` 线上大小写规范化。

---

## 4. 社区热点

1. **[#3210 [RFC] AstrBot Plugin and Core Isolation Architecture](https://github.com/AstrBotDevs/AstrBot/issues/3210)** — 13 评论、16 👍，今日热度第一。作者为项目核心维护者 @Soulter，创建于 2025-10-31，跨度超过一年仍在"修订阶段"。
   **背后诉求**：插件数量快速增长导致**依赖版本冲突、重复下载与报错**加剧，同时现有插件系统存在**安全隐患**。方案参考 Model Context Protocol 等隔离思路，试图在"可维护性/可扩展性/数据安全性"三者间取得新平衡。这是本项目当前最具战略分量的架构议题，建议关注其是否会在 v4.31 或 v5 路线中成为主线。

2. **[#11446 [RFC] 关于精简/调整/优化本仓库测试的计划](https://github.com/AstrBotDevs/AstrBot/issues/11446)** — 1 评论，但数据详实：3186 个测试函数、267 个测试文件、2117 个 async 测试（66.45%）、705 处 `parametrize`、CI 三矩阵全量跑、近 26 次 PR Tests 平均 13.8 分钟。与 [#11468](https://github.com/AstrBotDevs/AstrBot/pull/11468)（AST 选择性 pytest）形成"提案 + 实现"组合，说明社区已把 **CI 时长与维护成本**视为真实瓶颈。

3. **[#10420 QQ 频道消息无法回复：markdown 回退顺序有误导致 304049 限频](https://github.com/AstrBotDevs/AstrBot/issues/10420)** — 5 评论，长时间活跃（2026-10-06 起）。QQ 官方机器人在 `use_markdown = true` 时把被动回复误走主动消息通道触发限频，属于平台适配器的"语义级 bug"，用户侧表现为"机器人完全不能回复"。

4. **[#8940 合并转发消息中 bot 发送的内容不可见](https://github.com/AstrBotDevs/AstrBot/issues/8940)** — 4 评论，2026-06-21 起挂起近 5.5 个月。QQ 个人号场景下，bot 看不到合并转发中自己发出的消息，属于典型的"上下文缺失"体验问题。

---

## 5. Bug 与稳定性

按严重程度排序（🔴 严重 / 🟠 高 / 🟡 中）：

### 🔴 严重（系统级不可用）

- **[#11635 4.30 本地 shell 会话未回收沙箱包装进程，僵尸累积耗尽 PID 配额](https://github.com/AstrBotDevs/AstrBot/issues/11635)**
  现象：容器内所有需要 `fork` 的操作失败（`Cannot fork` / `OSError: [Errno 11]`），但容器 running、Dashboard 可开、消息可收发、无 OOM。属**渐进式资源泄漏**，故障发现难度高。**暂无 fix PR**，建议最高优先级跟进。

### 🟠 高（核心功能受损 / 回归）

- **[#11636 Telegram 长轮询在代理抖动时反复重建 client，重建期间 mark-all-fetched-updates 导致消息丢失（4.30.2）](https://github.com/AstrBotDevs/AstrBot/issues/11636)**
  v4.30.2 试图解决 Telegram 轮询问题但引入"吞信息"回归，用户已回退至 4.29.4。**已有两条 fix PR**：[#11637](https://github.com/AstrBotDevs/AstrBot/pull/11637)（防止 update 丢失与重建循环）、[#11639](https://github.com/AstrBotDevs/AstrBot/pull/11639)（in-flight 回复使用活跃 client）。

- **[#11643 / #11632 `/llm` 调用 `builtin_commands_extension` 时报 `Save session changes through the session override API`](https://github.com/AstrBotDevs/AstrBot/issues/11643)**
  v4.30.0 在 Docker + OneBot 部署下稳定复现，涉及内置插件会话覆盖 API 的调用契约变更。原 Issue #11632 已关闭但**今日以 #11643 重新复现**，说明修复不完整。**暂无对应 fix PR**。

- **[#11528 `_PermissionGuardedTool` 将 handler 置为 None，导致 tool 参数白名单过滤被跳过](https://github.com/AstrBotDevs/AstrBot/issues/11528)**
  自 v4.26.0（PR #8693）引入的逐工具权限管理带来的**回归**：模型多传参数时插件 `llm_tool` 抛 `TypeError`。属"安全包装与执行器契约不一致"，影响所有使用工具权限的插件。**暂无 fix PR**。

### 🟡 中（功能异常但有 workaround）

- **[#10420 QQ 频道消息无法回复（304049 限频）](https://github.com/AstrBotDevs/AstrBot/issues/10420)** — 长期未修，影响 QQ 官方机器人频道场景。
- **[#11628 知识库 WebUI 上传/URL 导入丢失显式设置的零分块重叠](https://github.com/AstrBotDevs/AstrBot/issues/11628)** — 字段 `chunk_overlap: 0` 在前端→后端链路被省略，回退为默认 50；影响 RAG 精度调参。
- **[#11430 aiocqhttp 私聊发文件后，用户下载触发文件消息回显导致模型重复读取](https://github.com/AstrBotDevs/AstrBot/issues/11430)** — 回显事件甚至被作为 `follow_up` 捕获进活跃 Agent Run，可能导致**重复触发工具调用**。
- **[#8940 合并转发中 bot 消息对 bot 不可见](https://github.com/AstrBotDevs/AstrBot/issues/8940)** — 上下文语义缺失，影响"引用合并转发再提问"场景。

### 已关闭（今日修复/澄清）

- [#11527 降级/升级引发的 V2/V3 迁移冲突](https://github.com/AstrBotDevs/AstrBot/issues/11527)（已关闭）
- [#11175 采样参数 UI 默认值与实际生效不一致](https://github.com/AstrBotDevs/AstrBot/issues/11175)（已关闭）
- [#11620 uv 安装无法通过 WebUI 更新](https://github.com/AstrBotDevs/AstrBot/issues/11620)（已关闭）
- [#11608 metadata 文档缺 `views` 字段导致入口名静默变为目录名](https://github.com/AstrBotDevs/AstrBot/issues/11608)（已关闭）

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 关联 PR / 判断 |
|---|---|---|
| **插件与本体隔离架构** | [#3210](https://github.com/AstrBotDevs/AstrBot/issues/3210) | 由核心维护者主导的 RFC，评论/👍 双高。预计为中长期（v4.31+ 或新 major）主线，短期不太可能落地。 |
| **群聊 @ 处理策略可配置（补充当前任务 vs 独立排队）** | [#11591](https://github.com/AstrBotDevs/AstrBot/issues/11591) | 用户描述了真实事故："A 要金发头像，B 引用自己的图要改帽子，结果 A 的头像也戴上了鸭舌帽"。属**多用户共享会话的上下文串扰**，与 #11430、#8940 同一问题族。当前无 PR，建议作为 v4.31 的功能项。 |
| **测试仓库精简与 CI 提效** | [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) | 已有实现 PR [#11468](https://github.com/AstrBotDevs/AstrBot/pull/11468)（AST 选择性 pytest），拆分出的 [#11640](https://github.com/AstrBotDevs/AstrBot/pull/11640) 已合并。**大概率纳入近期版本**。 |
| **火山引擎 Seed TTS 3.0 Provider** | [#11596](https://github.com/AstrBotDevs/AstrBot/pull/11596) | 新 Provider，保留旧 V1 不变，属低风险增量，合入概率高。 |
| **Google Vertex AI Provider** | [#10891](https://github.com/AstrBotDevs/AstrBot/pull/10891) | 复用 Gemini 适配器，但依赖 `google-genai >= 2.15.0`，会抬高全局依赖下限，需权衡。 |
| **Provider 级请求参数覆盖（response_format / max_tokens / temperature）** | [#11616](https://github.com/AstrBotDevs/AstrBot/pull/11616) | 为结构化输出与精细采样控制铺路，是 Provider 层的重要能力升级。 |
| **MiniMax Token Plan 升级到 M4** | [#11638](https://github.com/AstrBotDevs/AstrBot/pull/11638) | 模型默认值跟随上游 API 文档更新，替代 #10648。 |

**路线图信号判断**：项目当前有两条清晰的演进主线——① **平台适配器稳定性**（Telegram/QQ/aiocqhttp 三线并修），② **Provider 能力矩阵扩张**（Gemini/Vertex/MiniMax/火山 TTS/OpenAI 参数）。而 #3210 与 #11591 代表的**架构与多用户语义**问题则处于"需求已明确、实现未启动"阶段。

---

## 7. 用户反馈摘要

**高频痛点（按出现次数）：**

1. **升级即踩坑，降级成本高**：多位用户（#11527、#11636、#11643）在 4.30.x 升级后遭遇数据迁移冲突、消息丢失、插件异常，且**降级路径不干净**（4.29.4 ↔ 4.30.0 往返后数据库状态不一致）。用户 @lingyun14beta 的完整时间线是典型样本。
2. **平台适配器"做对一半"**：用户 @ZZhouWYuyu 在 #11636 中明确表示"看到 4.30.2 有 Telegram 修复就立即更新了，结果吞信息更严重"。这反映**修复验证不充分就发版的信任损耗**，其"已回退 4.29.4"的行为值得维护者重视。
3. **多用户共享群会话的上下文串扰**：#11591 中描述的头像串单事故、#11430 中文件回显被当成用户输入、#8940 中合并转发里 bot 消息不可见——三者本质都是**"谁的消息、属于哪个 Agent Run"判定不准**。这是 v4.30 "共享上下文 + 活跃 Agent Run"设计带来的新问题族。
4. **文档与实现不一致**：#11608 中，用户严格按官方示例写 `metadata.yaml`，结果插件入口名静默变成目录名 `dashboard`，**无报错无提示**。同类问题还有 #11175（采样参数 UI 显示默认值但实际不生效）。
5. **部署方式差异被低估**：#11620（uv 安装无法 WebUI 更新）已关闭，但暴露了 **uv / Docker / Launcher 三种部署路径的更新逻辑不一致**。

**满意侧反馈**：用户对"新版本主动尝试解决长期问题"的意愿给予认可（#11636 中明确致谢），对 RFC 类开放讨论（#3210、#11446）参与积极，社区协作氛围良好。

---

## 8. 待处理积压（提醒维护者关注）

按挂起时长排序：

| 挂起时长 | 条目 | 类型 | 备注 |
|---|---|---|---|
| ~13 个月 | [#3210 插件与本体隔离 RFC](https://github.com/AstrBotDevs/AstrBot/issues/3210) | 架构 RFC | 由维护者本人主导，评论/👍 最高，但仍在"修订阶段"，建议明确时间窗口或拆解为可执行子任务。 |
| ~5.5 个月 | [#8940 合并转发中 bot 消息不可见](https://github.com/AstrBotDevs/AstrBot/issues/8940) | Bug | 4 条评论后再无进展，无 fix PR。 |
| ~2.5 个月 | [#10125 URL 下载 SSRF 防护（DNS pinning）](https://github.com/AstrBotDevs/AstrBot/pull/10125) | 安全 PR | 安全类 PR 长期未合入，存在潜在风险窗口。 |
| ~2 个月 | [#10420 QQ 频道 304049 限频](https://github.com/AstrBotDevs/AstrBot/issues/10420) | 平台 Bug | 影响 QQ 官方机器人在频道场景的核心可用性。 |
| ~1 个月 | [#10891 Google Vertex AI Provider](https://github.com/AstrBotDevs/AstrBot/pull/10891) | 功能 PR | 依赖版本门槛需评估。 |
| ~1 个月 | [#10940 空 @ 后保留 follow-up](https://github.com/AstrBotDevs/AstrBot/pull/10940) | Bug 修复 | 与 #11591 同属"多轮 @ 语义"问题族，建议合并推进。 |
| ~3 周 | [#11334 QQ gateway 拒绝后恢复 WebSocket 会话](https://github.com/AstrBotDevs/AstrBot/pull/11334) | 平台修复 | 修复"能发不能收"的静默故障，价值高。 |
| ~1 周 | [#11410 保存消息对时保留临时标记](https://github.com/AstrBotDevs/AstrBot/pull/11410) | 数据一致性 | 修复 `_no_save` 标记在 journal 投影中丢失，影响历史记录正确性。 |

---

**健康度小结**：项目提交与社区参与度维持高位，Provider 层迭代节奏良好；但 **v4.30 系列的回归问题密度偏高**（今日 16 条 Issue 中至少 5 条直接涉及 4.30 升级），且三条严重/高优先级 Bug（#11635、#11643、#11528）**尚无 fix PR 关联**。建议在下一个补丁版本中优先处理 PID 泄漏与会话覆盖 API 两个系统级问题，并对 4.30.x 补丁增加灰度验证环节，以降低"修复引入新回归"的风险。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目日报（2026-12-04）

## 1. 今日速览

过去 24 小时 GitHub Discussions 更新 **144 条**，展示的 15 条高互动讨论合计 **132 条评论**，社区讨论热度处于高位。核心版本发布通道静默：**新版本 0 个、最新 Releases 为空**，本周期没有可核验的核心合并摘要。热点集中在插件生态展示与发现、API 调用与扣费争议、长会话稳定性、Windows 沙箱兼容性和 SSE 流容错。整体健康度呈“社区热、发版冷”：生态活跃度高，但高严重稳定性问题和发布透明度问题需要优先关注。

## 2. 版本发布

- **新版本发布：0 个**
- **最新 Releases：无**
- 因此本周期**无版本号、无 changelog、无破坏性变更、无迁移注意事项**可列。
- 该项目未启用 Issues/PR，代码合并经 Releases 落地；本次没有 Release，故无法列出“本次发版合并上线的功能与修复”。这不等于代码无进展，但**可观测的核心交付增量为 0**，代码推进无法从现有数据量化。

## 3. 项目进展

**核心仓库：**本周期无 Release、无合并摘要，核心功能与修复的可观测推进有限，无法量化“向前迈进多少”。建议后续通过 Release 说明或 commit 状态补充交付透明度。

**生态侧进展（非核心仓库发版，不计入 DSH 核心合并）：**

- [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) 第三方插件 `dsh-berrycode v0.1.1` 发布，定位为进程内工程自治控制面，包含 T0–T3、SQLite FSM、R1–R4 防火墙与 UltraCode，显示插件正向“工程控制面”复杂场景演进。
- [#11821](https://github.com/deepseek-ai/deepseek-harness/discussions/11821) `MoA+ v0.3.3` 更新，聚焦持久化 Agent、直接协作、共享上下文，以及 Worker 结束后残留本地服务器的收尾问题。
- [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) 社区项目 mydsh.dev 上线插件增长图表；[#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) 推进 AI 中文总结与智能搜索，回应插件发现痛点。
- 讨论区已成为插件分发、生态索引和缺陷反馈的主要入口；但 Discussions 活跃不能替代核心 Release 交付。

## 4. 社区热点

| 讨论 | 评论 | 热点信号 |
|---|---:|---|
| [#14530 dsh-berrycode v0.1.1](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 30 | 插件作者展示复杂工程自治控制面，插件生态向控制面、状态机和策略防火墙演进 |
| [#1597 DSH 插件 1700+，如何快速找到适合我的](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) | 22 | 插件数量增长带来发现成本、README 质量参差、中文索引需求 |
| [#2773 插件生态 3 天翻 3.5 倍](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) | 18 | 社区用数据可视化生态增长，反映对官方/半官方索引与增长监测的诉求 |
| [#4478 DeepSeek V4 API 被私自调用扣费](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) | 9 | 多模型配置下的路由透明、调用审计、预算护栏与信任问题；属用户报告，需官方核查 |
| [#5684 禁用单 `$` 行内数学解析](https://github.com/deepseek-ai/deepseek-harness/discussions/5684) | 8 | Markdown/KaTeX 解析影响普通美元符号文本，属低风险配置诉求 |
| [#14512 长会话 V8 堆上限 SIGABRT](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) / [#14472 压缩影子化导致日志重载失败](https://github.com/deepseek-ai/deepseek-harness/discussions/14472) | 各 7 | 长会话内存治理与会话日志持久化格式健壮性是生产级使用关键 |
| [#14864 快一周没有 commit，难道被禁了](https://github.com/deepseek-ai/deepseek-harness/discussions/14864) | 5 | 社区对发布节奏和项目状态透明度敏感 |

**分析：**今日讨论热度由“生态繁荣”与“稳定性/信任焦虑”共同驱动。插件作者和生态工具维护者非常活跃，但插件发现、成本透明、长会话可靠性仍是核心痛点。

## 5. Bug 与稳定性

> 说明：项目未启用 PR，无法从 PR 判断 fix；截至数据截止也未见对应 Release 修复。以下“fix 状态”均指**未从公开发版/合并摘要确认闭环**。

| 严重度 | 问题 | 影响 | fix 状态 |
|---|---|---|---|
| **P0** | [#14512 长会话把 host 顶到 V8 堆上限后 SIGABRT（exit 134）](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) | 约 2 小时开发会话后崩溃；系统仍有 17.7 GB free，属进程堆内存问题 | 未确认修复 |
| **P0** | [#14472 自动压缩影子化受保护系统头，导致 `SessionFormatError`、历史无法加载且反复产生](https://github.com/deepseek-ai/deepseek-harness/discussions/14472) | 持久化会话日志损坏风险高，影响历史恢复 | 未确认修复 |
| **P1** | [#14866 SSE keepalive 帧中止健康流](https://github.com/deepseek-ai/deepseek-harness/discussions/14866) | 在 OpenAI 兼容代理下，comment-only/event-only keepalive 均可能中止长生成 | 未确认修复；今日新建 |
| **P1** | [#11411 Windows 沙箱导致 Vite/esbuild 打包 `Access is denied`](https://github.com/deepseek-ai/deepseek-harness/discussions/11411) | 阻断 Windows 前端项目构建，需改 TEMP 路径规避 | 未确认修复 |
| **P2** | [#7907 Windows workspace-write 沙箱遗留常驻 Low 完整性标签](https://github.com/deepseek-ai/deepseek-harness/discussions/7907) | 每次授权重打标签，产生下游症状 | 未确认修复 |
| **P2** | [#14676 tool-call 参数 JSON 解析失败直接中止整个 turn](https://github.com/deepseek-ai/deepseek-harness/discussions/14676) | Windows 路径反斜杠等 malformed JSON 无重试/修复路径 | 未确认修复 |
| **P2** | [#13333 DSH Desktop 0.2.2-rc.3 启动崩溃](https://github.com/deepseek-ai/deepseek-harness/discussions/13333) | `fetch failed / ECONNRESET`，用户分析为 fire-and-forget 埋点 1 秒 AbortSignal 掐断 undici 共享连接 | 旧版本问题，仍更新；未确认修复 |
| **P3** | [#14827 回合结束后 Todo 面板一直转圈](https://github.com/deepseek-ai/deepseek-harness/discussions/14827) | 残留 `in_progress` 显示为进行中，UI 状态不一致 | 未确认修复 |

另：[#4478](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) 的 API 扣费争议不属于可复现崩溃，但属于高信任风险，建议官方给出调用路由与账单审计说明。

## 6. 功能请求与路线图信号

由于无 PR/Release 佐证，以下**不能确认纳入下一版本**；按影响面判断优先级：

- **高优先级可靠性**：[#14676](https://github.com/deepseek-ai/deepseek-harness/discussions/14676) 对 malformed tool-call JSON 增加重试/修复/可恢复错误；[#14866](https://github.com/deepseek-ai/deepseek-harness/discussions/14866) 按 SSE 规范处理 keepalive，避免代理场景中断；[#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512)/[#14472](https://github.com/deepseek-ai/deepseek-harness/discussions/14472) 内存治理与压缩日志安全。
- **信任与成本控制**：[#4478](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) 指向显式模型路由、调用日志、预算上限和异常调用提示，可能成为产品级需求。
- **低风险配置/UI**：[#5684](https://github.com/deepseek-ai/deepseek-harness/discussions/5684) 增加关闭单 `$` 行内数学解析的选项；[#14827](https://github.com/deepseek-ai/deepseek-harness/discussions/14827) 空闲会话中将残留 `in_progress` 显示为“未完成”。
- **生态治理**：[#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597)/[#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) 显示插件发现与元数据规范需求；核心可考虑官方 topic、插件清单规范或搜索入口，社区工具可继续承接。
- **发布透明度**：[#14864](https://github.com/deepseek-ai/deepseek-harness/discussions/14864) 反映社区对 commit/发布节奏的疑问，建议增加状态说明或 roadmap 更新。

## 7. 用户反馈摘要

- **插件生态使用者：**插件已 1700+，GitHub `dsh-plugin` topic 2300+，但英文名、README 质量参差导致“找不到适合我的插件”。社区用 AI 中文总结、智能搜索和增长图表自救，说明生态繁荣但官方发现与治理能力有缺口。
- **插件作者：**`dsh-berrycode`、`MoA+` 等向工程自治控制面、持久化 Agent、共享上下文、多 Agent 协作演进；作者高度依赖 Discussions 做发布和反馈。
- **成本与路由信任：**用户报告配置多个模型后仍意外调用 DeepSeek API 并扣费，核心诉求是调用来源可见、模型路由显式、预算护栏和可审计日志。
- **Windows 用户：**沙箱导致 Vite/esbuild `Access is denied`、ACL 低完整性标签残留、Desktop 启动崩溃等问题反复出现，Windows 兼容性是稳定性重点。
- **长会话/代理用户：**2 小时级会话 OOM、压缩破坏历史、SSE keepalive 中断长生成，说明生产级长任务需要更强的内存治理、日志格式健壮性和流容错。
- **满意与不满意：**满意点在于插件生态增长快、社区工具活跃；不满意集中在核心发版静默、长期高影响问题缺少闭环说明、以及计费透明度。

## 8. 待处理积压

以下为长期开放且持续更新、影响面较大的讨论，建议维护者优先核查或给出状态说明：

| 讨论 | 创建 | 评论 | 积压原因 |
|---|---:|---:|---|
| [#1597 插件 1700+ 如何快速找到适合我的](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) | 2026-08-14 | 22 | 插件发现与质量问题长期存在，社区方案活跃但缺官方闭环 |
| [#2773 插件生态增长图表](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) | 2026-08-17 | 18 | 生态监测需求持续，涉及官方索引/元数据规范 |
| [#4478 API 被私自调用扣费](https://github.com/deepseek-ai/deepseek-harness/discussions/4478) | 2026-08-25 | 9 | 高信任风险，跨 3 个月仍开放，需官方核查与路由透明说明 |
| [#5684 禁用单 `$` 行内数学解析](https://github.com/deepseek-ai/deepseek-harness/discussions/5684) | 2026-09-05 | 8 | 低风险 Markdown 配置诉求，长期未发版闭环 |
| [#7907 Windows workspace-write ACL 残留 Low 完整性标签](https://github.com/deepseek-ai/deepseek-harness/discussions/7907) | 2026-09-26 | 4 | Windows 沙箱长期问题，影响工作区权限与下游行为 |
| [#11411 Windows 沙箱导致 Vite/esbuild 打包失败](https://github.com/deepseek-ai/deepseek-harness/discussions/11411) | 2026-10-29 | 6 | 阻断前端构建，需沙箱/TEMP 路径兼容修复 |
| [#13333 Desktop 0.2.2-rc.3 启动崩溃](https://github.com/deepseek-ai/deepseek-harness/discussions/13333) | 2026-11-14 | 3 | 启动崩溃影响面大，虽为旧 rc 版本但仍需确认是否已修复 |

近期高严重问题 [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512)、[#14472](https://github.com/deepseek-ai/deepseek-harness/discussions/14472)、[#14866](https://github.com/deepseek-ai/deepseek-harness/discussions/14866) 更新活跃，建议优先于一般积压处理。数据截止 2026-12-04；项目未启用 Issues/PR，状态以 Discussions 与 Releases 为准。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*