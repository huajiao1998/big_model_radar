# OpenClaw 生态日报 2026-12-16

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-16 09:39 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-16

## 1. 今日速览

- **处理量维持高位**：过去 24 小时 Issues 更新 500 条（新开/活跃 258、关闭 242），PR 更新 500 条（待合并 254、已合并/关闭 246），关闭率分别约 **48.4%** 与 **49.2%**，处理吞吐与新增基本持平。
- **发布节奏密集**：24 小时内出现 **3 个版本**（v2026.12.15-beta.1、beta.2、v2026.12.12），其中 v2026.12.12 为包含 2,017 commits / 1,278 PRs / 200 contributors 的大版本。
- **积压小幅增长**：按样本估算，Issues 净增约 **+16**、PR 净增约 **+8**，项目处于“高吞吐、低净减”状态，维护压力仍然存在。
- **稳定性债务集中**：P0 级消息丢失、会话状态卡死、插件激活失败等问题仍处于 OPEN，且多数未见明确 fix PR；今日关闭的 16 个高评论 Issue 中不少带 `stale` 标签，清理意义大于修复意义。
- **整体健康度评估**：活跃度高、响应充分、发布频繁，但核心链路（session state / delivery / resource lifecycle）的可靠性仍是制约用户信心的主要因素。

---

## 2. 版本发布

### v2026.12.15-beta.2

- **投递重试去重**：当 delivery check 仍在重试时，OpenClaw 等待结果，而不是再发送一份重复回复（[#201525](https://github.com/openclaw/openclaw/pull/201525)，感谢 @etzelm）。
- **命名会话定时任务回传**：在命名 session 中运行的定时任务，现在会把结果与失败告警发送回创建该任务的聊天。

### v2026.12.15-beta.1

- **iPhone Side Chat**：可从已保存的聊天中打开 Side Chat，就对话内容提问，而不打断 agent 正在执行的工作（[#220405](https://github.com/openclaw/openclaw/pull/220405)，相关 [#220404](https://github.com/openclaw/openclaw/pull/220404)，感谢 @vyctorbrzezowski）。
- **ACP 中途纠偏**：ACP agent 工作期间发送修正消息，agent 可在执行中处理该消息。

### v2026.12.12（稳定版）

- 规模：**2,017 commits · 1,278 pull requests · 200 contributors**。
- Release notes 与 changelog 内容一致，官方文档见 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases)。

### 破坏性变更与迁移注意事项

提供的 release notes 摘录**未显式标注破坏性变更**，但 Issue 区已出现与升级相关的迁移风险，建议升级前重点核对：

1. **状态库 schema 迁移风险**：升级到 2026.12.1 后，GitHub publication 因缺失 `verified_email_json` 列而失败（[#211218](https://github.com/openclaw/openclaw/issues/211218)）。
2. **插件配置重命名导致重启失败**：后台插件更新后，旧配置键残留会使下次启动配置校验失败。已有两个竞争性 fix PR：[#224565](https://github.com/openclaw/openclaw/pull/224565)、[#224553](https://github.com/openclaw/openclaw/pull/224553)，均指向 [#224299](https://github.com/openclaw/openclaw/issues/224299)。
3. **孤儿 session window 阻塞迁移**：schema 24 中存在已删除 session 的 window 时，外键校验会导致 Gateway 启动被拒绝，相关修复见 [#224480](https://github.com/openclaw/openclaw/pull/224480)。
4. **建议**：升级前备份 SQLite 状态库；在非关键 Gateway 上先行验证 beta；升级后检查插件 settings 是否被重命名或废弃。

---

## 3. 项目进展

> 说明：PR 样本中仅展示评论数最多的 30 条，其中明确标记为 CLOSED 的仅 2 条；以下结合已关闭 Issue 评估整体推进。

### 今日可见的已关闭 PR

| PR | 内容 | 意义 |
|---|---|---|
| [#222800](https://github.com/openclaw/openclaw/pull/222800) | 当添加 manifest 导致插件文件停止加载时给出警告（closes [#202830](https://github.com/openclaw/openclaw/issues/202830)） | 提升插件加载的可观测性，减少“静默失效” |
| [#224528](https://github.com/openclaw/openclaw/pull/224528) | 收窄 test-routing 编辑触发的扩展 lint 范围（fixes [#224376](https://github.com/openclaw/openclaw/issues/224376)） | CI 效率优化，降低无关变更的检查成本 |

### 已关闭的重要 Issue（按主题）

- **稳定性与崩溃**
  - [#153257](https://github.com/openclaw/openclaw/issues/153257)：2026.9.5 将稳定环境拖入 8 小时故障恢复（43 评论，crash-loop）。
  - [#163466](https://github.com/openclaw/openclaw/issues/163466)：嵌入式自动压缩挂起约 2.5 小时后失败。
  - [#156953](https://github.com/openclaw/openclaw/issues/156953)：Gateway 生命周期内固定出现 `MaxListenersExceededWarning`。
  - [#155271](https://github.com/openclaw/openclaw/issues/155271)：语音通话在告别音频播完前挂断。
  - [#135272](https://github.com/openclaw/openclaw/issues/135272)：macOS companion UI 控制间歇性 `COMPANION_APP_UNAVAILABLE`。
  - [#137710](https://github.com/openclaw/openclaw/issues/137710)：Codex 子任务完成但未唤醒 `sessions_yield` 父会话。
- **安全与权限**
  - [#6615](https://github.com/openclaw/openclaw/issues/6615)：exec-approvals 增加 denylist 支持（8 👍）。
  - [#7722](https://github.com/openclaw/openclaw/issues/7722)：`tools.fileAccess` 文件系统沙箱配置（4 👍）。
  - [#8673](https://github.com/openclaw/openclaw/issues/8673)：OAuth token 刷新增加重试逻辑。
- **平台与体验**
  - [#136271](https://github.com/openclaw/openclaw/issues/136271)：msteams 动态解析团队 SharePoint 站点。
  - [#143375](https://github.com/openclaw/openclaw/issues/143375)：扫描版 PDF 在无视觉模型时不可达。
  - [#151766](https://github.com/openclaw/openclaw/issues/151766)：active-memory 缺少德语召回意图模式。
  - [#181774](https://github.com/openclaw/openclaw/issues/181774)：Active Memory 召回上限可配置并显示进度。
  - [#6757](https://github.com/openclaw/openclaw/issues/6757)：agent 自触发上下文压缩（self-compact）。
  - [#7403](https://github.com/openclaw/openclaw/issues/7403)：演示/内容创作场景的 Private Mode。
  - [#138279](https://github.com/openclaw/openclaw/issues/138279)：Linux aarch64 companion 构建。

### 推进程度评估

- **正面**：关闭覆盖面广，涉及崩溃、安全、平台兼容、记忆系统与 CI，说明维护者仍在积极清理长期积压。
- **保留意见**：大量关闭项带有 `stale` 标签，部分属于“过期关闭”而非“已修复”；核心 P0 问题仍在 OPEN，项目净前进幅度中等。

---

## 4. 社区热点

### 讨论最活跃的 Issues

| Issue | 评论 | 核心诉求 |
|---|---:|---|
| [#153257](https://github.com/openclaw/openclaw/issues/153257) | 43 | 升级破坏稳定环境，要求升级安全性与可回滚性 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 36 | 短期记忆淘汰导致 dreaming deep phase 永不晋升，记忆系统一致性 |
| [#44925](https://github.com/openclaw/openclaw/issues/44925) | 33 | 子 agent 完成结果静默丢失，要求重试/通知/超时自动重启 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 32 | ARM64 受限主机上 Gateway 启动内存过高，1 GiB 环境下 OOM |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 29 | 大 session 上下文读取扫描全量 transcript，单次 19–25 秒 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 25 | 持久 session 反复重写 prompt 前缀，实测 21.3M cache-write tokens |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) | 24 | 显式多 agent 归属下 `AgentSelectionRequiredError` 刷屏 |
| [#157325](https://github.com/openclaw/openclaw/issues/157325) | 21 | agent-DB 资源卡死导致所有 agent 回复失败，只能重启 Gateway |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) | 20 | `write` 工具缺少 append 模式，cron 隔离会话覆盖共享文件造成数据丢失 |

### 讨论最活跃的 PRs

> 导出数据中 PR 评论数为 `undefined`，以下按标签、变更规模与合并风险排序。

- [#223649](https://github.com/openclaw/openclaw/pull/223649)：限流时保持转写使用首选账号。涉及大量 provider 扩展，带 `merge-risk: 🚨 compatibility` 与 `auth-provider`，状态为 waiting on author。
- [#224563](https://github.com/openclaw/openclaw/pull/224563)：OpenClaw ID 登录失效后允许成员 Mac 重新登录，涉及 `impact:security` / `auth-provider`。
- [#218762](https://github.com/openclaw/openclaw/pull/218762)：Create 模板保留 agent 原始指令与脚本，XL 规模，waiting on author。
- [#224553](https://github.com/openclaw/openclaw/pull/224553)：后台插件更新重命名配置后保持 Gateway 可重启，P1 / crash-loop。
- [#224536](https://github.com/openclaw/openclaw/pull/224536)：拒绝 `secrets apply` 中不可表示的 `agentId`，P1 / data-loss / security-review-required。
- [#224532](https://github.com/openclaw/openclaw/pull/224532)：Gateway 重启后恢复的 turn 保留请求者 sender，涉及 security-boundary。

### 背后诉求分析

热点高度集中在三类问题：

1. **“升级即事故”的信任危机**：用户反复描述从稳定版本升级后进入数小时甚至数天的故障恢复，核心诉求是升级前验证、可回滚、迁移可预期。
2. **静默失败不可接受**：子 agent 完成丢失、消息投递失败、错误文案泛化，用户要求显式告警、重试与可诊断的原因码。
3. **长会话与多 agent 的成本/性能焦虑**：prompt cache 重复写入、上下文全量扫描、ACP 子任务成本不可归属，说明用户已把 OpenClaw 用于长期、多通道、多 agent 的生产环境。

---

## 5. Bug 与稳定性

### P0 / 发布阻断

| Issue | 问题 | 状态 / Fix PR |
|---|---|---|
| [#157325](https://github.com/openclaw/openclaw/issues/157325) | agent-DB 资源卡死，所有 agent 回复返回通用失败文案，只能重启 Gateway | OPEN；未见 fix PR |
| [#152275](https://github.com/openclaw/openclaw/issues/152275) | 插件提交后激活失败，模型目录与回复分发不可用直至重启 | OPEN；带 `maintainer`，未见 fix PR |
| [#203134](https://github.com/openclaw/openclaw/issues/203134) | 2026.11.6 会话卡在 “SQLite session entry changed before lifecycle upsert”，仅重启可解 | OPEN；`fix-shape-clear`，需 maintainer review，最接近修复 |

### P1

| Issue | 问题 | 状态 / Fix PR |
|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大 session 上下文读取先扫描全量 transcript，231,865 事件会话单次 19–25 秒 | OPEN；`source-repro`，未见 fix PR |
| [#213571](https://github.com/openclaw/openclaw/issues/213571) | Telegram 热重启因已禁用账号的 SecretRef token 失败，单字段变更重启整个 Gateway | OPEN；`source-repro`，未见 fix PR |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | 2026.12.10 lean profile 下后台 usage-refresh 失败替换共享 worker host，拖垮无关 turn | OPEN；需 live repro |

### P2 / 回归与资源问题

| Issue | 问题 | 状态 / Fix PR |
|---|---|---|
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | ARM64 1 GiB 环境 Gateway 启动后 OOM，crash-loop | OPEN；未见 fix PR |
| [#171831](https://github.com/openclaw/openclaw/issues/171831) | Windows 2026.10.2 对比 2026.9.4：启动 320s vs 55s，每 turn 事件循环阻塞 112s | OPEN；`stale`，未见 fix PR |
| [#154104](https://github.com/openclaw/openclaw/issues/154104) | 4 个 Matrix E2EE 账号空闲时约 50% CPU、52 MB/min 写入 | OPEN；回归，未见 fix PR |
| [#137781](https://github.com/openclaw/openclaw/issues/137781) | WhatsApp 群组产生重复 `direct` conversation 行，触发 UNIQUE 约束失败 | OPEN；`bug:crash`，未见 fix PR |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | `gateway restart` 实际成功却报失败并退出 0，60s readiness 预算硬编码 | OPEN；未见 fix PR |

### 相邻修复信号

- [#224480](https://github.com/openclaw/openclaw/pull/224480)：修复 schema 迁移中的孤儿 session window，与状态库启动失败相邻。
- [#224553](https://github.com/openclaw/openclaw/pull/224553) / [#224565](https://github.com/openclaw/openclaw/pull/224565)：修复插件配置重命名导致的重启失败，对应 [#224299](https://github.com/openclaw/openclaw/issues/224299)。
- [#223586](https://github.com/openclaw/openclaw/pull/223586)：静默后台检查不再误报 “Couldn't finish this reply”，与 [#192688](https://github.com/openclaw/openclaw/issues/192688) 的群聊误报问题同域。
- [#223839](https://github.com/openclaw/openclaw/pull/223839)：失败的 dream diary 正确上报为失败自动化，与 [#150635](https://github.com/openclaw/openclaw/issues/150635) 同属 dreaming 链路。

**稳定性判断**：P0 问题均有详细复现与日志，但缺少明确 fix PR；P1/P2 中资源泄漏与平台回归占比高。短期风险集中在 **session state 一致性、插件生命周期、受限硬件内存** 三条线。

---

## 6. 功能请求与路线图信号

### 仍开放的高价值功能请求

| Issue | 需求 | 路线图信号 |
|---|---|---|
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | 前台 WebChat 长任务的可执行 checkpoint 与有界 yield | 18 评论，`needs-product-decision`；与 [#224142](https://github.com/openclaw/openclaw/pull/224142)“等待命令期间保持聊天可用”方向一致 |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | Android 通知 QoL：会话感知、来源标签、跨设备抑制 | 作者已声明不再推进实现，短期落地概率低 |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 集中化 chat-session 命名，定义 subagent session 生命周期与跨通道持久化 | 16 评论，涉及 session 模型底层，可能随 session 重构推进 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | Active Memory 将升级决策委托给插件 provider | 有 linked PR，插件化方向明确 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | 多个 policy alias 解析到同一模型 | 已有 maintainer decision packet，可能纳入后续版本 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron 支持 `--until` / `--max-runs` 与累计运行计数 | 15 评论，运维刚需，但长期 stale |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) | `write` 工具增加 append 模式，避免 cron 覆盖共享文件 | 数据丢失风险明确，适合作为小切口修复 |

### 已关闭功能请求的信号

[#181774](https://github.com/openclaw/openclaw/issues/181774)（Active Memory 召回上限可配置）、[#6757](https://github.com/openclaw/openclaw/issues/6757)（self-compact）、[#7403](https://github.com/openclaw/openclaw/issues/7403)（Private Mode）、[#138279](https://github.com/openclaw/openclaw/issues/138279)（Linux aarch64）均在今日关闭。结合 `stale` 标签，这更像**功能积压清理**而非全部落地，建议维护者在关闭时补充“是否纳入路线图”的明确说明。

### 已有 PR 支撑的下一版本候选

- **更新/插件迁移健壮性**：[#224553](https://github.com/openclaw/openclaw/pull/224553)、[#224565](https://github.com/openclaw/openclaw/pull/224565)。
- **会话状态正确性**：[#224562](https://github.com/openclaw/openclaw/pull/224562)（队列刷新按 session store 隔离）、[#224480](https://github.com/openclaw/openclaw/pull/224480)（孤儿 window 恢复）。
- **桌面/移动体验**：[#223677](https://github.com/openclaw/openclaw/pull/223677)（macOS agent 圈选控件并解释点击位置）、[#224563](https://github.com/openclaw/openclaw/pull/224563)（成员 Mac 重新登录）。
- **Provider 路由与成本**：[#223649](https://github.com/openclaw/openclaw/pull/223649)（限流时保持转写账号）、[#224535](https://github.com/openclaw/openclaw/pull/224535)（`/usage` 大库查询性能）、[#224543](https://github.com/openclaw/openclaw/pull/224543)（GPT-Live voice 选择）。

**判断**：下一版本更可能聚焦 **升级可靠性、session 状态修复、插件配置迁移与桌面端交互**，而非大规模新功能。

---

## 7. 用户反馈摘要

### 真实痛点

1. **升级破坏生产稳定性**
   - “OpenClaw 2026.9.5 Turned a Stable Environment Into an 8-Hour Failure Recovery Session”（[#153257](https://github.com/openclaw/openclaw/issues/153257)）。
   - 用户环境覆盖 Windows Server、Ubuntu、ARM64、Docker、npm 全局安装，升级路径差异大。

2. **静默失败与不可诊断**
   - 子 agent 完成结果丢失、无重试、无通知（[#44925](https://github.com/openclaw/openclaw/issues/44925)）。
   - 16 个调用点抛出完全相同的 “changed while starting work. Retry.”，无 reason code（[#127195](https://github.com/openclaw/openclaw/issues/127195)）。
   - 群聊中空 final 误发 “OpenClaw couldn't finish this request”（[#192688](https://github.com/openclaw/openclaw/issues/192688)）。

3. **重启是唯一解**
   - agent-DB 卡死（[#157325](https://github.com/openclaw/openclaw/issues/157325)）、session 卡死（[#203134](https://github.com/openclaw/openclaw/issues/203134)）、插件激活失败（[#152275](https://github.com/openclaw/openclaw/issues/152275)）均以 Gateway 重启恢复，用户对可运维性不满。

4. **性能与成本可观测性不足**
   - 大 session 上下文读取 19–25 秒（[#185111](https://github.com/openclaw/openclaw/issues/185111)）。
   - prompt 前缀反复重写导致 21.3M cache-write tokens（[#143017](https://github.com/openclaw/openclaw/issues/143017)）。
   - ACP 子任务成本不可归属，父 turn $0.04 vs 子任务 $14.14（[#130257](https://github.com/openclaw/openclaw/issues/130257)）。

5. **平台特定问题**
   - Windows 启动与事件循环回归（[#171831](https://github.com/openclaw/openclaw/issues/171831)）。
   - Matrix E2EE 空闲高 CPU/高写入（[#154104](https://github.com/openclaw/openclaw/issues/154104)）。
   - ARM64 内存受限 OOM（[#192547](https://github.com/openclaw/openclaw/issues/192547)）。

### 典型使用场景

- Telegram forum bot、WhatsApp 群组、9 个 Feishu websocket 账号、4 个 Matrix E2EE 账号。
- 多 agent 显式归属（6 agents / 22 plugins）与本地 LaunchAgent / Windows Scheduled Task 部署。
- Cron 定时任务、语音通话、macOS companion、Teams 文件上传、长会话记忆与 dreaming。

### 满意与不满意

- **满意**：维护者在高评论 Issue 中持续回复（43 / 36 / 33 评论），beta 迭代快，部分长期功能请求得到关闭或明确决策。
- **不满意**：3 月提交的 P2 问题到 12 月仍 OPEN（[#44925](https://github.com/openclaw/openclaw/issues/44925)、[#40001](https://github.com/openclaw/openclaw/issues/40001)）；`stale` 关闭缺少结论说明；P0 问题缺少 fix PR，用户被迫以重启作为运维手段。

---

## 8. 待处理积压

### 长期未响应的重要 Issues

| Issue | 创建时间 | 评论 | 为何需要关注 |
|---|---|---:|---|
| [#44925](https://github.com/openclaw/openclaw/issues/44925) | 2026-03-13 | 33 | 子 agent 完成静默丢失，消息可靠性核心问题，已 9 个月 |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) | 2026-03-08 | 20 | `write` 无 append，cron 覆盖共享文件，数据丢失风险 |
| [#72015](https://github.com/openclaw/openclaw/issues/72015) | 2026-04-26 | 12 | active-memory 阻塞回复、QMD 启动过载多 agent Gateway |
| [#74586](https://github.com/openclaw/openclaw/issues/74586) | 2026-04-29 | 15 | AM 中断 `memory_search` 并误判 timeout |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 2026-07-09 | 16 | session 命名与 subagent 生命周期缺乏统一定义 |
| [#112638](https://github.com/openclaw/openclaw/issues/112638) | 2026-07-22 | 17 | `session.maintenance` enforce 模式无法真正限制存储 |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) | 2026-08-19 | 24 | 显式多 agent 归属下日志刷屏，影响可观测性 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | 2026-08-26 | 15 | Cron 缺少终止条件与累计计数 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 2026-08-26 | 14 | ACP 子任务 token/成本不可归属 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 2026-09-09 | 25 | Prompt cache 前缀重写，成本影响大且已有生产测量 |

### 需要维护者决策的 PRs

| PR | 风险/状态 | 建议 |
|---|---|---|
| [#223649](https://github.com/openclaw/openclaw/pull/223649) | `merge-risk: compatibility` + `auth-provider`，waiting on author | 优先确认 provider 账号路由语义，避免限流场景误切换 |
| [#218762](https://github.com/openclaw/openclaw/pull/218762) | XL 规模，`merge-risk: compatibility`，waiting on author | 拆分或明确 Create 模板的兼容边界 |
| [#209918](https://github.com/openclaw/openclaw/pull/209918) | `needs proof`，session-state / compatibility 风险 | 补充 worktree GC 的边界测试 |
| [#224536](https://github.com/openclaw/openclaw/pull/224536) | P1 / data-loss / security-review-required | 安全评审优先，涉及 secrets 写入语义 |
| [#224532](https://github.com/openclaw/openclaw/pull/224532) | `merge-risk: security-boundary` | 需确认重启恢复 turn 的 sender 权限不会被放大 |
| [#224553](https://github.com/openclaw/openclaw/pull/224553) / [#224565](https://github.com/openclaw/openclaw/pull/224565) | 同一问题 [#224299](https://github.com/openclaw/openclaw/issues/224299) 的竞争实现 | 尽快选定方案，避免重复维护 |

### 维护建议

1. **P0 专项**：集中处理 [#157325](https://github.com/openclaw/openclaw/issues/157325)、[#152275](https://github.com/openclaw/openclaw/issues/152275)、[#203134](https://github.com/openclaw/openclaw/issues/203134)，至少给出根因定位与临时缓解方案。
2. **升级安全网**：为 schema 迁移与插件配置重命名增加预检/回滚指引，降低“升级即事故”的重复反馈。
3. **积压分级**：对 3–5 月的长期 Issue 给出明确结论（修复 / 降级 / wontfix），避免 `stale` 关闭被理解为放弃。
4. **成本可观测性**：将 ACP 子任务成本归属与 prompt cache 写入纳入使用统计，回应用户最直接的成本焦虑。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告  
**数据窗口：2026-12-16｜数据源：各项目 GitHub Issues / PRs / Releases 摘要**

> 数据口径说明：Zeroclaw、PicoClaw、AstrBot、DeepSeek Harness 摘要生成失败，未纳入定量对比；本报告重点对比 OpenClaw、QwenPaw、hermes-agent。

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态仍处于**高活跃、快迭代**阶段，但竞争主线正从“功能扩张”转向**可靠性、安全治理、会话状态一致性、成本可观测性与桌面体验**。头部项目日处理量可达数百条 Issue/PR，发布节奏密集；中小项目则以补丁修复、插件/provider 适配和特定场景打磨为主。多通道、多 agent、长会话、cron/自动化与跨客户端同步已成为生产级使用的高频场景，也集中暴露了静默失败、升级迁移和资源生命周期问题。生态长尾明显，部分项目数据透明度不足，横向监测覆盖仍不完整。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release 情况 | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | **500**（活跃/新开 258，关闭 242；关闭率约 48.4%） | **500**（待合并 254，合并/关闭 246；流转率约 49.2%） | **3 个**：v2026.12.15-beta.1、beta.2、v2026.12.12 稳定版（2,017 commits / 1,278 PRs / 200 contributors） | **中高，承压**：规模与吞吐最大、发布密集；但 Issues 净增约 +16、PR 净增约 +8，P0 可靠性问题缺明确 fix，积压呈“高吞吐、低净减” |
| **QwenPaw** | **39**（活跃/新开 20，关闭 19） | **50**（待合并 23，合并/关闭 27） | **0** | **良好**：高吞吐、快合入，性能/稳定性/插件生命周期修复形成闭环；但安全治理与上下文计量缺陷暂无 fix PR，风险集中 |
| **hermes-agent** | **364**（活跃/新开 332，关闭 32；关闭率约 8.8%） | **500**（待合并 385，合并/关闭 115；流转率约 23%） | **1 个 canary**：canary.20261216T064443Z-v1.0.4 | **中高，评审承压**：活跃度高、canary 迭代快；但待合并 PR 占 77%，Desktop 重设计回归、多客户端状态与 P1 自动化问题待收敛 |
| Zeroclaw | N/A | N/A | N/A | 数据缺失 |
| PicoClaw | N/A | N/A | N/A | 数据缺失 |
| AstrBot | N/A | N/A | N/A | 数据缺失 |
| DeepSeek Harness | N/A | N/A | N/A | 数据缺失 |

**对比结论**：OpenClaw 的日更新规模约为 QwenPaw 的 10 倍以上；hermes-agent 的 PR 更新量与 OpenClaw 相当，但待合并占比高达 77%，评审吞吐是更明显的瓶颈。QwenPaw 体量较小但合入效率最高，处于“快速修复 + 质量巩固”阶段。

---

## 3. OpenClaw 在生态中的定位

**优势与规模**  
- OpenClaw 是当前样本中**社区规模最大、发布最密集、功能覆盖最广**的核心参照项目：单日 Issues/PR 各更新 500 条，24 小时内 3 个版本，稳定版包含 2,017 commits、1,278 PRs、200 contributors。  
- 关闭率约 48%–49%，显著高于 hermes-agent 的 Issue 关闭率 8.8%，说明其维护吞吐和清理能力更强。  
- 功能面覆盖多通道、插件、ACP、cron、记忆/dreaming、macOS companion、iPhone Side Chat 等，已具备“平台型个人 agent 运行时”特征。

**技术路线差异**  
- OpenClaw 以 **Gateway + SQLite session store + 插件运行时 + 多通道投递** 为中心，核心矛盾集中在 session state 一致性、delivery 可靠性、插件生命周期和资源泄漏。  
- QwenPaw 更偏 **桌面 Console + 插件/provider catalog + 本地部署体验**；hermes-agent 更偏 **Desktop shell + Kanban/cron 自动化 + 主动式个人助手**。  
- OpenClaw 的路线更“运行时平台化”，QwenPaw 更“桌面产品化”，hermes 更“工作流自动化 + 主动助手”。

**社区规模对比**  
- OpenClaw 的日 Issues/PR 吞吐远超 QwenPaw（39/50），与 hermes-agent 的 PR 更新量相当，但 OpenClaw 关闭流转更均衡；hermes 待合并 385 条，积压压力更大。  
- 综合判断：OpenClaw 是生态中**规模领先但可靠性债务最突出**的项目；其优势在生态广度与贡献者规模，短板在 P0 问题和升级安全网。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **会话状态一致性 / 跨客户端同步** | OpenClaw、QwenPaw、hermes-agent | OpenClaw 的 session 卡死、SQLite lifecycle 冲突；QwenPaw 的 composer 残留、100 次迭代后会永久不可用、迁移顺序错乱；hermes 的取消 pin 被重新 pin、草稿跨机器恢复、queue 提示不可编辑 |
| **静默失败与可诊断性** | OpenClaw、QwenPaw、hermes-agent | OpenClaw 子 agent 完成结果丢失、16 个调用点同一错误文案；QwenPaw 附件下载静默吞掉、出站路由错误被降级；hermes relay/ACP/MCP 连接与通知失败缺少可诊断路径 |
| **升级 / 迁移 / 插件生命周期可靠性** | OpenClaw、QwenPaw、hermes-agent | OpenClaw schema 迁移缺列、插件配置重命名导致重启失败；QwenPaw 插件重装/容器重建后依赖丢失；hermes launchd 更新重启义务、插件凭据路由 |
| **上下文 / 压缩 / 成本治理** | OpenClaw、QwenPaw、hermes-agent | OpenClaw 大 session 扫描 19–25 秒、prompt cache 重复写入 21.3M tokens、ACP 子任务成本不可归属；QwenPaw CJK 上下文低估 5–7× 导致 349 万 token 会话；hermes 压缩估算偏低、用量尖峰归因 |
| **多 agent / 自动化调度可靠性** | OpenClaw、QwenPaw、hermes-agent | OpenClaw 子 agent 静默丢失、ACP 中途纠偏；QwenPaw cron 绕过治理、denied_tools 失效；hermes Kanban/cron worker 中 `session.create` 失败、并发上限执行问题 |
| **安全权限与凭据边界** | OpenClaw、QwenPaw、hermes-agent | OpenClaw secrets apply、重启恢复 turn 的 sender 权限；QwenPaw Tool Guard 与 policy 失效；hermes 插件凭据必须走 secret scope，禁止直读 `.env` |
| **桌面端启动与交互体验** | QwenPaw、hermes-agent、OpenClaw | QwenPaw 冷启动 11s 挂起、WebView2 静默崩溃；hermes Desktop 重设计回归、侧边栏分组丢失；OpenClaw macOS companion 与 iPhone Side Chat |
| **Provider 兼容与路由成本** | OpenClaw、QwenPaw、hermes-agent | OpenClaw 限流时转写账号保持、provider 路由兼容；QwenPaw SiliconFlow `pk-` 密钥被 `sk-` 前缀硬校验拒绝；hermes OpenRouter/DeepSeek DSML 泄漏 |

**共性判断**：用户已不再满足于“能对话”，而是要求 agent 在**长会话、多客户端、多通道、自动化任务**中保持可恢复、可审计、可计费、可回滚。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 多通道 Gateway、插件生态、ACP、cron、记忆/dreaming、移动 Side Chat、多 agent 运行时 | 自托管重度技术用户、多通道/多 agent 生产部署者、插件开发者 | Gateway 为中心，SQLite session store、插件运行时、多通道投递与资源生命周期治理 |
| **QwenPaw** | 桌面 Console、插件扩展、provider catalog、记忆标签索引、备份、安全治理、本地模型 | 桌面本地部署用户、创作/长任务用户、第三方模型/Provider 用户 | Desktop WebView + 后端服务 + 插件扩展系统 + provider catalog；强调冷启动、备份与插件数据隔离 |
| **hermes-agent** | Desktop 重设计、Kanban/cron 自动化、主动式助手、实时语音、skills/ACP、多客户端会话 | 知识工作者、自动化工作流用户、多客户端/多 profile 用户 | Desktop shell + gateway + ACP + skills + Kanban/cron worker；强调主动任务创建与审批卡 |

**定位总结**：OpenClaw 更像“个人 agent 操作系统/网关平台”，QwenPaw 更像“桌面一体化本地助手”，hermes 更像“Desktop 优先的主动式工作流助手”。三者在“多 agent + 自动化”上收敛，但入口和生态组织方式不同。

---

## 6. 社区热度与成熟度

**活跃度分层**  
- **头部高活跃、快速迭代**：OpenClaw。日 Issues/PR 各 500，24 小时 3 个版本，社区规模与发布密度领先；但 P0 问题未闭环，属“规模成熟、可靠性未完全成熟”。  
- **高活跃、产品迭代与评审承压**：hermes-agent。Issues 364、PR 500、canary 持续发布，Desktop 重设计与主动助手路线清晰；但待合并 PR 385 条，评审吞吐和 Desktop 回归是主要制约。  
- **中高活跃、质量巩固**：QwenPaw。Issues/PR 体量较小但合入快，今日修复覆盖冷启动、备份、插件重装、CLI 门禁；安全治理与上下文计量缺陷是下一阶段关键。  
- **数据缺失**：Zeroclaw、PicoClaw、AstrBot、DeepSeek Harness 暂无法评估。

**成熟度判断**  
- OpenClaw：社区与贡献者规模最成熟，但 session/delivery/plugin 三条核心链路的可靠性债务仍重，且部分关闭项带 `stale`，修复闭环质量需提升。  
- QwenPaw：工程流程健康，正从功能增量转向性能/安全基建；但安全类 #9243/#9244 与上下文 #9295 无 fix PR，需优先收敛。  
- hermes：产品演进快，主动化与 Desktop 方向明确；但重设计回归 tracker 和多客户端状态问题表明其处于“快速迭代后的体验巩固期”。

---

## 7. 值得关注的趋势信号

1. **从“被动聊天”走向“主动个人助手”**：hermes 的 Proactivity 议题、OpenClaw 的 Side Chat/ACP 中途纠偏、QwenPaw 的长任务与 checkpoint 诉求，均指向 agent 需要在不打断用户的前提下主动感知、创建任务并请求审批。  
2. **可靠性成为采用门槛**：升级即事故、静默失败、重启是唯一解——这些反馈在三个项目同时出现。开发者应优先建设**幂等重试、结构化错误码、迁移预检/回滚、会话状态单一事实源**。  
3. **成本可观测性从“nice-to-have”变为刚需**：OpenClaw 的 prompt cache 重复写入与 ACP 子任务成本不可归属、QwenPaw 的 CJK 上下文低估、hermes 的用量尖峰归因，说明用户需要按会话/子任务/工具结果归因成本。  
4. **多客户端与跨设备状态同步是高频痛点**：pin 状态、草稿、queue、导入会话在 hermes 与 QwenPaw 中反复出现；OpenClaw 的 session state 问题同样指向同一底层能力。  
5. **安全治理必须“默认生效”**：QwenPaw 的 Tool Guard/denied_tools 失效、OpenClaw 的 secrets/security-boundary、hermes 的插件凭据 secret scope，表明安全策略不能只停留在配置层，需要可验证的执行与审计。  
6. **桌面端体验决定个人助手入口**：冷启动、WebView 崩溃、侧边栏分组、composer 状态等“非 AI 能力”正成为用户留存关键；本地部署与第三方 provider 兼容同样影响采用。  
7. **上下文计量需本地化/多语言化**：CJK 估算偏差导致 compact 失效，提示 token 估算不能简单沿用英文经验，需按语言、媒体和工具结果分别建模。  

**对开发者的参考**：下一阶段竞争力不只取决于模型接入数量，而取决于**运行时可靠性、状态一致性、成本透明度、安全边界与桌面体验**的系统工程质量。OpenClaw 的规模优势、QwenPaw 的合入效率、hermes 的主动化探索，分别代表了平台化、产品化和工作流化三条值得跟踪的路线。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报 · 2026-12-16

> 数据窗口：过去 24 小时 | 数据源：GitHub Issues / PRs / Releases


## 1. 今日速览

今日项目维持**高位运转**：Issues 更新 39 条（新开/活跃 20、关闭 19），PR 更新 50 条（待合并 23、合并/关闭 27），呈现“高吞吐 + 快合入”的健康节奏。当日无新版本发布，社区主线集中在 **v2.3.1 系列回归修复**、**安全治理规则失效排查**、**上下文/compact 计量缺陷** 三大主题。合入侧完成多笔关键修复（桌面冷启动、备份性能、插件重装、CLI mypy 门禁），Issue 侧则有安全类问题（#9243、#9244）与长会话稳定性问题（#9295、#9257）待跟进，建议维护者优先排期。整体评估：**活跃度 A 级、响应度良好，但安全与上下文治理类缺陷需尽快收敛**。


## 2. 版本发布

无新版本发布（过去 24 小时 Releases 为 0）。当前安装版仍为 `2.3.0.post1` / `2.3.1` / `2.3.1-beta.3` 混用状态，多条 Bug 均指向 2.3.1 beta 线回归，建议关注下一补丁版本的发布节奏。


## 3. 项目进展

今日合入/关闭的 PR 覆盖了性能、稳定性、体验与文档多条线，项目整体**向前推进明显**：

| PR | 说明 | 关联 Issue |
|---|---|---|
| [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398) | 桌面冷启动提速 + WebView 冻结恢复（会话同步移出 lifespan，避免阻塞 `Server ready`） | 修复 #8115 |
| [#9294](https://github.com/agentscope-ai/QwenPaw/pull/9294) | 备份签名不再二次压缩，修复大备份（800MB+）缓慢 | 修复 #4678 |
| [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) | 插件 `register()` 不再按引用改写 manifest，修复重装/升级 `DEPENDENCY_ORIGIN_INVALID` | 修复 #9265 |
| [#9282](https://github.com/agentscope-ai/QwenPaw/pull/9282) | 修复 Windows 下 `parent_pid` 类型收窄，恢复 `pre-commit --all-files` 的 mypy 门禁 | 修复 #9279 |
| [#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) | 记忆标签索引异常可视化 + Console 重建入口，Windows 上无需依赖 embedding 模型恢复 | 修复 #8863 |
| [#5417](https://github.com/agentscope-ai/QwenPaw/pull/5417) | 修复 Windows ProactorEventLoop 下 uvicorn `get_remote_addr/get_local_addr` 崩溃 | — |
| [#7794](https://github.com/agentscope-ai/QwenPaw/pull/7794) | Provider 目录新增 DeepSeek V4 Flash 能力（图片输入、1M 上下文、推理档位） | — |
| [#7795](https://github.com/agentscope-ai/QwenPaw/pull/7795) | 扩展多智能体协作 skill 触发关键词，减少首轮选型失败与重试 | 修复 #3113 |
| [#8687](https://github.com/agentscope-ai/QwenPaw/pull/8687) | 插件文档明确“可变态应放 plugin-data，而非安装目录” | — |

**小结**：合入重心从“功能增量”转向“**性能/稳定性/安全基建**”，对桌面端长期存在的冷启动、备份性能、插件生命周期问题形成了闭环，项目健康度显著改善。待合并侧仍有 #9154（可插拔会话存储）、#9306/#9309（出站路由错误分类与可重放目标）、#9272（Windows 启动停顿）等 XL 级变更等待 review，建议关注 review 带宽。


## 4. 社区热点

今日讨论最活跃的 Issue / PR：

- **#9172 [已关闭]** [`bug`] QQ 通道入站附件下载失败被静默吞掉，消息以空正文进会话 — 4 评论
  [链接](https://github.com/agentscope-ai/QwenPaw/issues/9172)
  *诉求*：`QQMedia._download()` 四条失败路径全部 `return None`，零日志零异常，导致用户侧“机器人装死”且无从排查。属于**可观测性缺失**型故障，反馈强烈。

- **#9259 [未关闭]** [`Bug`][Desktop] v2.3.1-beta.3 composer 发送后残留提交文本（regression）— 4 评论
  [链接](https://github.com/agentscope-ai/QwenPaw/issues/9259)
  *诉求*：路由切换到新会话后，文本从 localStorage 恢复并重新出现在 composer，属**会话切换状态管理**回归，与 #9293（Console 同类问题，已关闭）叠加出现，说明前端 composer 状态清理仍有系统性隐患。

- **#8115 [已关闭]** 桌面控制台冷启动挂起 ~11s、降级视图持续 16–25s、WebView2 可静默崩溃 — 3 评论
  [链接](https://github.com/agentscope-ai/QwenPaw/issues/8115)
  *诉求*：桌面端启动体验长期痛点，已被 #8398 合入修复，但用户侧仍反馈 2.2.2b4 版本持续存在，需确认修复已进入分发版。

- **#9253 [未关闭]** [`Bug`] SiliconFlow 内置 provider 拒绝官方 `pk-` API 密钥 — 3 评论
  [链接](https://github.com/agentscope-ai/QwenPaw/issues/9253)
  *诉求*：`api_key_prefix` 硬编码为 `sk-`，导致 SiliconFlow 控制台签发的 `pk-` 密钥无法在表单填写，**内置 provider 配置校验过于刚性**，反映 provider 适配层需从“字符串前缀校验”升级为“提供方能力声明”。

- **#9285 [未关闭]** [`bug`] 文件多次更新后不再显示修改链接 — 3 评论
  [链接](https://github.com/agentscope-ai/QwenPaw/issues/9285)
  *诉求*：长时间对话中文件版本演进不可追溯，用户需回滚翻阅历史，是**创作型长会话可审计性**的典型诉求。


## 5. Bug 与稳定性

按严重程度排列（🔴 = 高 / 🟠 = 中 / 🟡 = 低）：

**🔴 高优先级**

| Issue | 描述 | Fix PR |
|---|---|---|
| [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) | **安全治理失效**：cron 任务绕过治理、`denied_tools` 未生效、`agent.json security`、`policy.yaml` 损坏 —— 四项安全设置形同虚设 | ❌ 暂无 |
| [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) | **Tool Guard 与治理规则失效**：HIGH findings 被覆盖、自定义规则漏检 `append_file`、保存的规则路径漂移 | ❌ 暂无 |
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | **Compact 触发严重低估 CJK 上下文（5–7×）**，导致 42 条消息会话累积 349 万 token、连续 68 次请求失败；#7965 的媒体回收被触发判据废掉 | ❌ 暂无 |
| [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) | 会话在 100 次迭代上限后**永久不可用**：持久化 hint block 使后续请求 `Msg` 校验失败（`UNKNOWN_AGENT_ERROR`） | ❌ 暂无 |
| [#9302](https://github.com/agentscope-ai/QwenPaw/issues/9302) | 旧版迁移把保留期前历史**追加到近回合之后**，Console 会话“倒退到几周前”（无数据丢失） | ✅ [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308) |
| [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | 出站路由 `OUTBOUND_TARGET_UNKNOWN` 被 RPC 层降级为 `INTERNAL_ERROR`，永久失败被当可重试、parked 消息不可重放下发 | ✅ [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306)、[#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309) |

**🟠 中优先级**

| Issue | 描述 | Fix PR |
|---|---|---|
| [#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303) | 在 turn-startup 窗口内发送消息被原始 `no_active_turn` 拒绝，steer 通道无回退 | ❌ 暂无 |
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | ReMeLight 记忆写入模型选择器每 ~100ms 循环 `/api/models` + `/api/models/active`，永不加载完成 | ❌ 暂无 |
| [#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249) | 同一 chunk 被两种 URL 加载导致重复执行，打开历史会话整页崩溃 | ❌ 暂无 |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 容器重建清空 `qwenpaw-creator` 插件依赖，插件永久 `failed` | ❌ 暂无 |
| [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) | Desktop composer 发送后残留文本（beta.3 回归） | ❌ 暂无 |
| [#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841) | Desktop 2.2.1 控制台早于后端就绪加载，模型列表/插件面板空白需手动刷新 | ✅ [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305) |
| [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) | SiliconFlow `pk-` 密钥被 `api_key_prefix="sk-"` 硬校验拒绝 | ❌ 暂无 |

**🟡 低优先级 / 体验**

| Issue | 描述 | Fix PR |
|---|---|---|
| [#9285](https://github.com/agentscope-ai/QwenPaw/issues/9285) | 文件多次更新后不再展示最新链接 | ❌ 暂无 |
| [#9290](https://github.com/agentscope-ai/QwenPaw/issues/9290) | MCP 页面页头原生按钮样式、裸 `<div>` 版本行、左边缘不齐 | ❌ 暂无 |

> **稳定性结论**：安全与上下文计量两类缺陷今日**均无对应 fix PR**，是当前健康度的最大风险点。相比之下，前端 composer 状态、迁移顺序、启动时序、出站路由已有明确修复路径，回归面收窄趋势良好。


## 6. 功能请求与路线图信号

结合今日 Issue 与在途 PR，以下需求具备较高纳入下一版本的概率：

1. **可插拔会话存储** — [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)（`size/XXXL`，处于 Under Review）通过现有插件扩展系统实现 workspace 级会话存储 backend，SQLite 保持默认。这是**架构级能力**，是今日最大的待合入变更。
2. **反向代理 base path 部署** — [#8714](https://github.com/agentscope-ai/QwenPaw/issues/8714) 已关闭，说明 Console/API 在 `/app` 等前缀下挂载能力已具备落地条件，配合 [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224)（IPv6 host 加括号）反映**自托管/边缘部署场景正在被持续打磨**。
3. **llama.cpp 升级至 v1.1.1** — [#9307](https://github.com/agentscope-ai/QwenPaw/pull/9307)，为 Flash / Piccolo 修复 Metal 后端问题，说明本地模型方向仍有投入。
4. **备份性能优化** — #9294 已合入，后续可能引申至增量备份 / 并行化（原 issue #4678 中提到 Agent Workspace 并行备份机会）。
5. **CJK 上下文估算器** — #9295 提出的量纲偏差很可能倒逼上下文记账层重构，属于**隐性但高价值**的路线图信号。
6. **Provider 能力声明取代前缀硬校验** — #9253 提示 provider catalog 应从“硬编码校验”迁移到“能力/前缀声明”，与 #7794 新增 DeepSeek V4 Flash capabilities 方向一致。


## 7. 用户反馈摘要

从今日 Issue 评论与摘要中提炼的真实信号：

- **可观测性焦虑**：多起“静默失败”型反馈（#9172 附件下载静默、#9216 出站失败被误分类、#9257 会话永久锁死）指向同一类痛点——**故障没有留下可诊断的痕迹**，用户从“现象”到“根因”的路径过长。建议在通道层、RPC 层、会话层补齐结构化日志与错误码。
- **桌面端启动体验仍是首要抱怨**：#8115（11s 挂起）、#7841（面板空白）、#9272（Windows 启动停顿）三线并行，用户对“打开就能用”的期待与 v2.2.x/2.3.x 现状差距明显，但 #8398/#9305/#9272 已形成修复链，值得肯定。
- **升级/迁移的安全感**：#9302 明确说明“无数据丢失”但仍引发“内容像丢失”的恐慌，#9283 容器重建导致插件失效，反映**用户对状态持久化的信任度较低**，文档侧建议强化“升级前检查清单”。
- **长会话可审计性**：#9285（文件版本链接）与 #9295（349 万 token 会话）共同表明，**深度创作/长任务用户**对“会话内可回溯、上下文可控”的需求强烈，是值得专门产品化的方向。
- **第三方 Provider 兼容性**：#9253 说明 SiliconFlow 用户在 QwenPaw 中的占比不可忽视，硬编码校验已造成实际阻塞。
- **低质量 Issue 噪声**：#9297 / #9298 / #9299 由同一账号在短时间内提交的三条空模板 Issue（已关闭），建议启用 issue 模板必填校验减少维护者噪声。


## 8. 待处理积压

以下 Issue / PR 已存在较长时间或缺乏 fix PR，建议维护者重点关注：

| 条目 | 创建时间 | 状态 | 说明 |
|---|---|---|---|
| [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) | 2026-12-13 | OPEN，无 PR | **安全治理失效**，3 天无 fix，风险最高 |
| [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) | 2026-12-13 | OPEN，无 PR | **Tool Guard 失效**，同为安全类 |
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | 2026-12-15 | OPEN，无 PR | Compact 计量缺陷导致 349 万 token 会话，影响生产部署 |
| [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) | 2026-12-14 | OPEN，无 PR | 100 次迭代后会话永久不可用，属**数据可达性**问题 |
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | 2026-12-14 | OPEN，无 PR | ReMeLight 选择器 100ms 轮询死循环，疑似易复现的前端 bug |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 2026-12-15 | OPEN，无 PR | 容器重建插件依赖丢失，影响 Docker 部署稳定性 |
| [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) | 2026-12-14 | OPEN，无 PR | Provider 前缀硬校验，改动量小但阻塞用户 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | 2026-12-08 | OPEN (XXXL, Under Review) | 可插拔会话存储，8 天未合入，建议明确 review 排期 |
| [#9197](https://github.com/agentscope-ai/QwenPaw/pull/9197) | 2026-12-11 | OPEN (XL) | Windows verbatim path / 特殊文件名 / 历史 URL，直接影响 Windows 用户附件链路 |
| [#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272) | 2026-12-15 | OPEN (XL) | Windows 插件启动停顿，与 #7841/#9305 同属桌面启动体验链 |

> **给维护者的建议**：① 安全类 #9243/#9244 应优先分配 triage 资源；② #9295 的上下文计量缺陷建议与 #7965 媒体回收协同修复，避免“回收依赖触发、触发依赖估算”的死锁；③ #9154 与 #9197 两笔 XL 变更已 open 5 天以上，建议在下次版本规划会明确合入或拆分决策，避免长期悬置。

---

*数据来源：QwenPaw GitHub 仓库公开数据 · 生成时间 2026-12-16*

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报（2026-12-16）

> 数据口径：过去 24 小时。说明：Release Notes 在提供数据中截断；PR 评论数缺失；已合并/关闭 PR 的明细未提供。因此，PR 合并进展以总量和可见样本分析，具体 fix 关联以标题判断，避免过度归因。

## 1. 今日速览

- Issues 更新 **364** 条：新开/活跃 **332** 条，已关闭 **32** 条；关闭率约 **8.8%**，活跃讨论仍处高位。
- PR 更新 **500** 条：待合并 **385** 条，已合并/关闭 **115** 条；合并/关闭流转率约 **23%**，待合并占比 **77%**，评审与合并积压明显。
- 发布 **1** 个 canary 版本：`canary.20261216T064443Z-v1.0.4`。
- 活跃度评估：**高**；项目健康度：**中高**。主要风险是 PR 待合并量较大，以及 Desktop 重设计、会话状态一致性、gateway/更新流程相关 P1/P2 问题持续占用注意力。

## 2. 版本发布

### canary.20261216T064443Z-v1.0.4

- Release：[canary.20261216T064443Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T064443Z-v1.0.4)
- 发布日期：2026-12-16
- 可见内容：Release Notes 仅展示 canary 标识、日期及 Hermes Desktop 下载表开头；可见 macOS Apple Silicon（M-series）DMG 下载项。详细 changelog、commit 列表、破坏性变更和迁移说明未在提供数据中展示。
- 破坏性变更：**未披露**。作为 canary 构建，不应假定与 stable 行为一致。
- 迁移注意事项：生产环境建议等待 stable 发布说明；测试 canary 时重点回归 Desktop 安装、gateway 版本一致性、profile/插件凭据配置。

## 3. 项目进展

过去 24 小时有 **115** 条 PR 完成合并/关闭、**32** 条 Issue 关闭，说明维护流转仍在持续。但已合并 PR 明细未提供，以下以可见关闭 Issue 和重点 OPEN PR 观察推进方向。

### 近 24 小时可见关闭样本

- [#147756](https://github.com/NousResearch/hermes-agent/issues/147756) **[CLOSED] Desktop Bot relay 遗留已结算回复、重启无法恢复 claim**：桌面 Bot relay 的出站推送可靠性问题得到关闭处理。
- [#143222](https://github.com/NousResearch/hermes-agent/issues/143222) **[CLOSED] Kanban `/dispatch` 绕过 `max_in_progress` 与 per-profile 上限**：调度并发上限执行问题关闭，利好 Kanban/cron 工作负载治理。
- [#165394](https://github.com/NousResearch/hermes-agent/issues/165394) **[CLOSED] 增加禁用 Desktop 侧边栏边缘悬停唤出的设置**：Desktop 重设计下的可配置性请求关闭，反映桌面 UX 反馈正在被吸收。

### 推进中的高价值 PR

- [#170863](https://github.com/NousResearch/hermes-agent/pull/170863) gateway：在批处理 process/delegation 重试前检查原始会话，减少重试导致的结果丢失/重复。
- [#168847](https://github.com/NousResearch/hermes-agent/pull/168847) cron：加载外部 worker 插件前注册内置工具，修复插件包装 `web_search` 时注册表为空的问题。
- [#170953](https://github.com/NousResearch/hermes-agent/pull/170953) skills：修复超过 2,048 个技能时解析 memo 被反复清空的问题。
- [#170716](https://github.com/NousResearch/hermes-agent/pull/170716) compression：处理 pre-API 压缩失去锁后的超窗口请求，降低压缩失败与超长请求风险。
- [#170638](https://github.com/NousResearch/hermes-agent/pull/170638) gateway：修复 follow-up 与 turn claim 的竞态，避免消息被丢弃或空结算。
- [#169127](https://github.com/NousResearch/hermes-agent/pull/169127) ACP：处理 profile authority 原地退休后的重连问题。
- [#170962](https://github.com/NousResearch/hermes-agent/pull/170962) Desktop：新增 Fish Audio Realtime 实时语音聊天能力。

**整体判断**：项目仍保持较高迭代速度，关闭 Issue 覆盖 relay、Kanban 调度和 Desktop 设置；但可见高评论 PR 多为 OPEN，385 条待合并 PR 对评审吞吐形成压力。向前推进幅度为**中等偏上**，短期健康度取决于高优先级修复能否尽快合入 canary。

## 4. 社区热点

### Issues 讨论热度 Top

1. [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) **Plugin credentials: Google Workspace tokens 的文档化路由**  
   评论 **30**，2026-10-13 创建，12-15 更新。围绕 catalog rule 11：插件凭据必须通过 Hermes 的 `agent.secret_scope.get_secret`，禁止直接读 `.env` 或凭据文件。背后诉求是插件生态的安全边界与合规接入，尤其 Google Workspace/Gmail 类桌面插件。

2. [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) **Proactivity in Hermes**  
   评论 **29**，由 @teknium1 提出。目标是让 Hermes 在用户提到航班、预约、截止日期、待回复事项时主动创建任务，并通过卡片先审批。这是最明确的“个人 AI 助手主动化”路线图信号。

3. [#10421](https://github.com/NousResearch/hermes-agent/issues/10421) **Turn-level live time context**  
   评论 **29**、👍 **10**，创建于 2026-04-15，标签含 `needs-decision`。用户希望助手稳定感知“现在/今天/星期几/本地日期”，减少对工具调用的依赖。高赞说明这是基础体验痛点。

4. [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) **Desktop redesign 回归与 UX 问题 tracker**  
   评论 **18**、👍 **4**。追踪 #152168 后经典 Desktop shell 被替换为默认重设计后的 bug、UX 问题和回归，说明 Desktop 改版仍是社区焦点。

5. [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) **取消 pin 的会话在另一客户端启动后又被 pin，陈旧本地 pin 列表被推送到服务端**  
   评论 **17**、👍 **4**。多客户端/多 profile 场景下会话状态同步可信度问题，影响重度用户。

### PR 侧可见重点

PR 评论数在数据中缺失，无法按评论排序。可见重点包括：

- [#170873](https://github.com/NousResearch/hermes-agent/pull/170873) Desktop：可选通话提醒与安静录音停止前倒计时，因敏感会议元数据广播问题处于 review hold。
- [#170735](https://github.com/NousResearch/hermes-agent/pull/170735) Desktop：恢复每台机器未发送的新聊天草稿，处于 draft ownership review hold。
- [#170878](https://github.com/NousResearch/hermes-agent/pull/170878) Usage：按分钟检查支出尖峰并追踪工具结果费用，涉及本地用量归因元数据，处于 hold。
- [#170962](https://github.com/NousResearch/hermes-agent/pull/170962) Desktop：Fish Audio Realtime 实时语音聊天。

**热点背后的诉求**：插件凭据安全、主动式个人助手、可靠时间上下文、跨客户端会话一致性、Desktop 重设计可用性。安全与状态一致性是当前最需要维护者决策的两条主线。

## 5. Bug 与稳定性

### P1

- [#143653](https://github.com/NousResearch/hermes-agent/issues/143653) **从 Kanban/cron worker 环境执行 `hermes chat -q` 时 `session.create` 失败**，继承的 `HERMES_SESSION_SOURCE=kanban` 被 canonical contract Literal 拒绝。P1，影响自动化工作流启动。**今日样本未见明确 fix PR**；PR [#168847](https://github.com/NousResearch/hermes-agent/pull/168847) 涉及 cron worker 工具注册，方向接近但未声明修复此 Issue。

### P2：Desktop 与会话状态

- [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) Desktop redesign 回归 tracker，评论 18。**未见单一 fix PR，属多人多问题追踪**。
- [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) 取消 pin 后被其他客户端重新 pin，陈旧本地 pin 列表推送到服务端。**未见明确 fix PR**。
- [#162911](https://github.com/NousResearch/hermes-agent/issues/162911) 重设计 portal 侧边栏丢失分组/排序控件，每 agent 仅显示 3 个会话。**未见明确 fix PR**。
- [#148923](https://github.com/NousResearch/hermes-agent/issues/148923) 群组头像忽略迁移后的 bot avatar key。**未见明确 fix PR**。
- [#148846](https://github.com/NousResearch/hermes-agent/issues/148846) Desktop 排队提示丢失 Edit 和 Steer，仅能删除或等待。**未见明确 fix PR**。
- [#166424](https://github.com/NousResearch/hermes-agent/issues/166424) Desktop v1.0.0 “New chat”替换主标签而非新开标签。**未见明确 fix PR**。
- [#168326](https://github.com/NousResearch/hermes-agent/issues/168326) 长工具轮次结束时已渲染回复从 transcript 消失，hydrate sync 与 gateway 注入轮次竞态。**未见明确 fix PR**。
- [#139377](https://github.com/NousResearch/hermes-agent/issues/139377) 后台进程 watch/heartbeat 通知被拒绝进入 Desktop GUI session，报 `permission_denied`。**未见明确 fix PR**。

### P2：gateway、工具、更新与压缩

- [#144754](https://github.com/NousResearch/hermes-agent/issues/144754) launchd 主机上更新-重启义务无法解除，同一 PID 同时记录为 mapped 与 stopped_unmapped。**未见明确 fix PR**。
- [#119261](https://github.com/NousResearch/hermes-agent/issues/119261) Deepseek 经 OpenRouter 时持续把 DSML 泄漏到 Desktop。**未见明确 fix PR**。
- [#109215](https://github.com/NousResearch/hermes-agent/issues/109215) Native memory 将已无效 proposal 入队，导致重复审批失败。**未见明确 fix PR**。
- [#152673](https://github.com/NousResearch/hermes-agent/issues/152673) 导入的本地会话带陈旧 `session_key/chat_id` 且无 receipt，无法恢复，`sessions adopt` 跳过。**未见明确 fix PR**。
- [#54523](https://github.com/NousResearch/hermes-agent/issues/54523) Tailscale 远程 Desktop 下异步路由阻塞 asyncio loop 10–25 秒，饿死 WebSocket。**可能相关 PR [#144701](https://github.com/NousResearch/hermes-agent/pull/144701) 将 bounded control reads 移出串行队列，但未覆盖全部客户端问题**。
- [#161152](https://github.com/NousResearch/hermes-agent/issues/161152) ACP 编辑器在 `display.show_reasoning: true` 时重复显示最终回复。**未见明确 fix PR**。
- [#143502](https://github.com/NousResearch/hermes-agent/issues/143502) 配置声明的 MCP server 在 ACP 会话中报 “not connected”，0.00s 无连接尝试。**未见明确 fix PR**。
- [#62605](https://github.com/NousResearch/hermes-agent/issues/62605) 自动压缩因 token 估算偏低，3 次重试后仍超上下文。**可能相关方向 PR [#170716](https://github.com/NousResearch/hermes-agent/pull/170716)，但未声明直接修复**。
- [#139210](https://github.com/NousResearch/hermes-agent/issues/139210) 压缩后把早期用户消息副本写成 state.db 新行。**未见明确 fix PR**。

**稳定性判断**：P0 未在样本中出现；P1 为自动化 worker 启动失败。P2 集中在 Desktop 会话状态、gateway 通知/队列、压缩与更新流程。多数具体 Issue 在今日可见 PR 中**没有明确 fix 关联**，修复闭环仍需加强。

## 6. 功能请求与路线图信号

| 需求 | 信号 | 路线图判断 |
|---|---|---|
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) 主动式 Hermes，自动创建任务并先审批 | 29 评论，维护者提出 | 强路线图信号，但涉及调度、权限、审批卡与误触发控制，适合较大版本而非短补丁 |
| [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) 插件凭据必须走 Hermes secret scope | 30 评论，catalog rule 11 | 安全合规强需求，可能以插件 catalog/凭据路由修复进入 canary |
| [#10421](https://github.com/NousResearch/hermes-agent/issues/10421) turn-level 实时时间上下文 | 29 评论、10 👍，`needs-decision` | 基础体验高需求，但需产品决策；若实现，影响 agent prompt 与工具调用策略 |
| [#81159](https://github.com/NousResearch/hermes-agent/issues/81159) Desktop 预览 Office 文档 xlsx/docx/pptx | 9 评论、5 👍 | 桌面文件预览增强，适合 Desktop 迭代 |
| [#96759](https://github.com/NousResearch/hermes-agent/issues/96759) Desktop live-turn steering 支持截图/图片附件 | 7 评论、1 👍 | 与视觉工具和 Desktop 交互结合，属于中短期可落地方向 |
| [#152998](https://github.com/NousResearch/hermes-agent/issues/152998) Kanban 卡片依赖边绘制 | 7 评论，已有 rebase/PR 链线索 | 若 PR 链 CI 通过，可能进入 Kanban 增强 |
| [#165394](https://github.com/NousResearch/hermes-agent/issues/165394) 禁用侧边栏边缘悬停唤出 | 已关闭 | 已吸收的 Desktop 可配置性需求 |

**PR 侧功能信号**：实时语音 [#170962](https://github.com/NousResearch/hermes-agent/pull/170962)、通话提醒 [#170873](https://github.com/NousResearch/hermes-agent/pull/170873)、插件文件夹访问排除预览 [#170891](https://github.com/NousResearch/hermes-agent/pull/170891)、用量尖峰归因 [#170878](https://github.com/NousResearch/hermes-agent/pull/170878)、学习提案审阅 [#170941](https://github.com/NousResearch/hermes-agent/pull/170941)、worktree 初始化检查 [#170958](https://github.com/NousResearch/hermes-agent/pull/170958)。其中多项带 `hold`，短期更可能先进入 canary 的是低风险工具链、可观测性和桌面设置类改动；主动式调度与凭据隔离涉及权限模型，周期更长。

## 7. 用户反馈摘要

- **多客户端与多 profile 状态一致性是高频痛点**：取消 pin 被重新 pin、草稿跨机器恢复、导入会话不可恢复、queue 中提示无法编辑/转向，均指向“跨客户端状态可信同步”需求。
- **Desktop 重设计带来明显 UX 回归**：侧边栏分组/排序丢失、每 agent 仅 3 个会话、New chat 替换标签、边缘悬停误触、回复在轮次结束时消失。用户并非排斥改版，而是要求保留高密度工作流控制。
- **安全与凭据边界受到关注**：Google Workspace 插件 token 必须通过 Hermes secret scope，说明企业/生产力插件用户对“可审计、非直读凭据文件”的要求在上升。
- **自动化场景稳定性影响真实工作流**：Kanban/cron worker 中 `chat -q` 启动失败、后台进程通知无法进入 GUI session、MCP server 在 ACP 会话中未连接，均影响“后台任务 + 桌面审阅”的核心使用方式。
- **远程与平台细节问题仍多**：Tailscale 远程 Desktop 卡顿、launchd 更新重启、Linux TTS 爆音、Windows 长轮次回复消失、Deepseek DSML 泄漏。用户使用环境多样，跨平台回归成本较高。
- **正面信号**：主动式助手、实时时间上下文、Office 预览、截图 steering 等请求获得持续评论/点赞，表明用户对 Hermes 从“被动聊天”走向“主动个人助手”有明确期待；canary 高频发布也维持了社区参与度。

## 8. 待处理积压

### 长期重要 Issue

- [#10421](https://github.com/NousResearch/hermes-agent/issues/10421) turn-level live time context：2026-04-15 创建，约 **8 个月**，29 评论、10 👍，`needs-decision`，建议优先给出产品决策。
- [#54523](https://github.com/NousResearch/hermes-agent/issues/54523) Tailscale 远程 Desktop 阻塞事件循环：2026-06-29 创建，约 **5.5 个月**，影响远程使用稳定性。
- [#62605](https://github.com/NousResearch/hermes-agent/issues/62605) 自动压缩估算偏低导致超上下文：2026-07-11 创建，约 **5 个月**，与 #170716 方向相关但需确认是否完整修复。
- [#81159](https://github.com/NousResearch/hermes-agent/issues/81159) Office 文档预览：2026-08-07 创建，约 **4 个月**，5 👍，Desktop 文件体验缺口明确。
- [#96759](https://github.com/NousResearch/hermes-agent/issues/96759) steering 截图附件：2026-08-28 创建，约 **3.5 个月**，与视觉能力结合价值高。
- [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) 插件凭据路由：2026-10-13 创建，30 评论，安全合规优先级应高于普通功能请求。
- [#143653](https://github.com/NousResearch/hermes-agent/issues/143653) Kanban/cron worker `session.create` 失败：P1，2026-10-23 创建，已约 **54 天**，建议优先排期。
- [#144754](https://github.com/NousResearch/hermes-agent/issues/144754) launchd 更新重启义务：2026-10-26 创建，影响 macOS 更新闭环。
- [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) 多客户端 pin 状态同步：2026-11-10 创建，评论 17、👍 4，重度多客户端用户痛点。

### 长期 OPEN PR 与整体积压

- [#144701](https://github.com/NousResearch/hermes-agent/pull/144701) gateway bounded control reads off serial queue：2026-10-25 创建，已约 **52 天** OPEN；与远程/网关响应卡顿相关，建议评审推进。
- 整体待合并 PR **385** 条，占今日 PR 更新量 **77%**。建议维护者按 `P1/P2 + security + regression` 分诊，避免高优先级修复被低风险功能 PR 淹没。

**维护者关注建议**：优先处理 P1 #143653、Desktop 重设计 tracker #163051、多客户端会话状态 #152798、插件凭据 #137924；同时对长期 `needs-decision` 的 #10421 给出明确取舍，以降低社区反复讨论成本。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*