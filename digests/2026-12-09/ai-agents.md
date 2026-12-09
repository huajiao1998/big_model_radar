# OpenClaw 生态日报 2026-12-09

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-09 06:15 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报｜2026-12-09

## 1. 今日速览

过去 24 小时 OpenClaw 保持高强度维护节奏：Issues 更新 500 条（新开/活跃 347、关闭 153），PR 更新 500 条（待合并 290、合并/关闭 210），并出现 3 个 release 记录。交付吞吐较高，单日 210 个 PR 合并/关闭、153 个 Issue 关闭，说明维护者仍在快速推进修复与集成。  
但积压压力同样明显：待合并 PR 仍达 290，活跃 Issue 多于关闭 Issue；P0 问题集中在 SQLite/WAL 状态一致性、更新/Doctor 验证、发布校验超时、Windows/Android 升级与启动等发布链路。整体健康度判断为：**活跃度很高、交付吞吐中高、稳定性风险偏高、发布工程与数据库可靠性是当前首要矛盾**。  
版本侧出现 v2026.12.6 稳定版、v2026.12.6-beta.3 和 v2026.12.5；会话可靠性与 Gateway 证书续期是近期明确改进方向。

---

## 2. 版本发布

### v2026.12.6 稳定版
- 发布说明：`openclaw 2026.12.6`，包含 5,134 commits、3,422 PRs、217 contributors。提供的数据中发布正文被截断，未完整展示逐项 changelog。
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.6
- 破坏性变更：**提供数据未明确列出破坏性变更**。但该版本提交量巨大，升级前仍建议重点验证 SQLite 状态库迁移、外部插件兼容性和 Gateway 证书链。
- 迁移注意事项：建议在 managed/npm 升级前备份 `state/openclaw.sqlite` 及其 WAL/SHM 文件，并对关键插件做灰度验证。今日多个 P0 Issue 与升级后 Doctor/WAL 校验、SQLite 架构不一致相关，升级窗口应预留回滚与恢复方案。

### v2026.12.6-beta.3
- 重点改进会话可靠性：新云会话保留首个排队 turn；requester 完成后子等待保持关闭；大会话列表返回完整分页（#214186、#213880、#212095）。由 @steipete 提交，感谢 @daniel-lxs、@vincent。
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3
- 破坏性变更：**未见明确披露**。该 beta 主要面向会话生命周期与分页可靠性，不建议在生产环境无验证直接替换。
- 迁移注意事项：重点回归云会话首轮排队、父子会话等待关闭、大会话历史分页。

### v2026.12.5
- 重点改进 Gateway 证书续期：当替换证书链尚未生效、已过期或不适合服务器认证时，Gateway 继续使用上一张可用证书，以保持客户端连接（#212733、#212837、#212941、#213287、#213851、#213953 等）。
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.5
- 破坏性变更：**未见明确披露**。该行为变更提高了证书轮换期间的可用性，但运维侧应监控证书链有效性与客户端重连情况。
- 迁移注意事项：证书轮换场景建议验证“旧证书继续服务 + 新链未就绪”的过渡窗口，避免误判为证书异常。

---

## 3. 项目进展

今日 PR 侧合并/关闭 210 条，安全策略、会话状态、iOS 性能、UI 文案与 CI 校验均有明确推进。

### 已关闭/合并的重要 PR
- **#213041** 已关闭：修复已接受 session model patch 后误报 live model switch 的问题，关闭 #184733。  
  https://github.com/openclaw/openclaw/pull/213041
- **#215656** 已关闭：安全相关修复，禁止通过被拒绝的 `write` 条目隐式允许 `apply_patch`。  
  https://github.com/openclaw/openclaw/pull/215656
- **#215666** 已关闭：安全相关修复，强制落实迁移后的 legacy default agent policy 字段。  
  https://github.com/openclaw/openclaw/pull/215666
- **#215992** 已关闭：iOS 跳过未使用的 Share enrollment transport 初始化，减少重连时无效工作。  
  https://github.com/openclaw/openclaw/pull/215992
- **#216001** 已关闭：iOS session progress 更新避免临时集合构造，降低空闲更新开销。  
  https://github.com/openclaw/openclaw/pull/216001
- **#216321** 已关闭：Control UI 知识/记忆状态文案更清晰，属于 approved error-copy rollout。  
  https://github.com/openclaw/openclaw/pull/216321
- **#216607** 已关闭：CI 修复，尊重 Agents API 与 Comfy 的显式 live opt-in，避免整文件跳过导致误报失败。  
  https://github.com/openclaw/openclaw/pull/216607
- **#216577** 已关闭：Git 重装时保留本地提交，但已被 #216574 取代并在 2026-12-09 05:26 UTC 合并。  
  https://github.com/openclaw/openclaw/pull/216577

### 值得关注的在途 PR
- **#215381** OPEN，XL 级重构：从 stock OpenClaw 移除 Dreaming 的后台合成、调度、命令与界面，但保留普通 memory 能力，关闭 #213463。  
  https://github.com/openclaw/openclaw/pull/215381
- **#213011** OPEN，ready for maintainer look：让 Claude CLI 后端的大 `sessions_history` 结果保持在行内，避免落入 MCP spill 限制。  
  https://github.com/openclaw/openclaw/pull/213011
- **#216614** OPEN：让 `sessions_yield` 返回已退出后台命令的结果，带 `security-boundary` 合并风险标签。  
  https://github.com/openclaw/openclaw/pull/216614
- **#215320** OPEN，XL：Knowledge → Scribes → Learn from Memory 导入所选 agent 的 LanceDB rows 与 `MEMORY.md`。  
  https://github.com/openclaw/openclaw/pull/215320
- **#216511** OPEN，security-sensitive：支持从聊天中对可写 PR 分支执行 rebase。  
  https://github.com/openclaw/openclaw/pull/216511
- **#215143** OPEN：为合格本地模型引入 draft companions，以 speculative decoding 加速本地回答。  
  https://github.com/openclaw/openclaw/pull/215143

**进展评估**：项目在安全策略、会话状态、iOS 性能、UI 文案和 CI 上有实质推进；但待合并 PR 仍为 290，且多个 P0 稳定性问题尚未看到明确 fix PR。今日“向前迈进”主要体现在周边修复与发布节奏，核心更新/数据库可靠性债务仍未出清。

---

## 4. 社区热点

> 以下基于 Issues 评论数最多的前 50 条与 PR 标签/体量筛选；PR 评论数在提供数据中未给出，按风险标签与规模作代理判断。

| 热点 | 数据 | 诉求分析 |
|---|---:|---|
| **#197083** [OPEN] P0：Post-install Doctor WAL publication verification 导致 11.3 更新部分完成 | 42 评论 | 用户要求升级过程可验证、可回滚；当前 `state-migrated-no-rollback` 与 WAL 发布校验失败会留下半完成状态。https://github.com/openclaw/openclaw/issues/197083 |
| **#207162** [OPEN] P0：运行中 Gateway 的 SQLite WAL sidecar inode 被替换，导致 B-tree 损坏和 SIGKILL | 26 评论 | 数据损坏/崩溃循环是最强痛点；用户需要 WAL 文件生命周期与 Gateway 写锁的强一致保护。https://github.com/openclaw/openclaw/issues/207162 |
| **#200224** [OPEN] P0：beta 更新拒绝已退役的 `agents.defaults.heartbeat`，但稳定版移除后又重新启用 heartbeat | 21 评论 | 升级迁移语义不清：禁用配置在 beta 被拒绝，移除后又产生副作用，用户要求迁移策略可预测。https://github.com/openclaw/openclaw/issues/200224 |
| **#143387** [OPEN] P2：Android 通知 QoL，会话感知提醒、来源标签、跨设备抑制 | 15 评论 | 移动端多设备体验需求明确，但作者已声明不再推进实现，路线图信号弱。https://github.com/openclaw/openclaw/issues/143387 |
| **#187264** [OPEN] P2：非 owner 频道请求的 caller-scoped、同会话调度 | 13 评论 | 共享 Slack 场景下，非 owner 用户需要持久化后续 CI/review checkpoint，涉及安全边界与产品决策。https://github.com/openclaw/openclaw/issues/187264 |
| **#101793** [OPEN] P1：Signal 频道同一 turn 中工具调用前的 assistant 文本被静默丢弃 | 13 评论 | 消息丢失类问题长期未闭合，影响非流式 Signal 渠道的回复完整性。https://github.com/openclaw/openclaw/issues/101793 |
| **#179698** [OPEN] P2：isolated cron rollovers 被 `usageFamilySessionIds` 钉住，`maxDiskBytes` 无法回收 cron 历史 | 10 评论 | 磁盘预算与 cron 历史回收失效，属于长期运行成本问题。https://github.com/openclaw/openclaw/issues/179698 |
| **#90840** [OPEN] P1：subagent 完成结果以原始 worker 输出直接投递到聊天，而非父/主摘要 | 10 评论 | 多 agent 场景下结果封装与路由不正确，影响 QQBot 等渠道体验。https://github.com/openclaw/openclaw/issues/90840 |

**PR 侧热点**：  
- #215381 移除 Dreaming 的 XL 重构，涉及面广，需关注功能边界。https://github.com/openclaw/openclaw/pull/215381  
- #216614 `sessions_yield` 后台命令结果返回，带 security-boundary 风险。https://github.com/openclaw/openclaw/pull/216614  
- #216511 聊天内 rebase 可写 PR 分支，security-sensitive。https://github.com/openclaw/openclaw/pull/216511  
- #216592 P1 修复：插件注册 `before_agent_run` hook 时 Claude CLI 回复被丢弃。https://github.com/openclaw/openclaw/pull/216592  

**背后诉求**：社区讨论重心明显偏向“升级可靠性、状态数据库一致性、消息不丢失”，而非新功能。用户对半完成升级、静默错误和通用失败提示容忍度低，要求更强的可观测性、回滚安全与迁移确定性。

---

## 5. Bug 与稳定性

### P0 / 发布阻塞
| 问题 | 影响 | Fix PR 状态 |
|---|---|---|
| **#197083** Post-install Doctor WAL publication verification 失败，11.3 更新部分完成 | 升级半完成、外部插件状态不一致 | 未见明确 fix PR，标签 `needs-info`。https://github.com/openclaw/openclaw/issues/197083 |
| **#207162** WAL sidecar inode 在活跃 Gateway 下被替换，B-tree 损坏并 SIGKILL | 数据丢失、崩溃循环 | 标签 `no-new-fix-pr`、`needs-maintainer-review`，未见 fix PR。https://github.com/openclaw/openclaw/issues/207162 |
| **#215330** 发布校验在大 SQLite inspection copies 上超时（固定 180s deadline） | 2026.12.3 → 2026.12.4 managed stable 更新反复失败 | 未见 fix PR。https://github.com/openclaw/openclaw/issues/215330 |
| **#213334** Windows 上 npm global 迁移到 managed release 后更新归属检测失败 | Windows 更新链路回归 | 未见 fix PR，`fix-shape-clear`。https://github.com/openclaw/openclaw/issues/213334 |
| **#184773** 首次安装残留 onboarding Gateway 持有 plugin-lifecycle lease，阻塞 service gateway 约 4.5 分钟 | 首次安装不可用/启动失败 | 未见 fix PR。https://github.com/openclaw/openclaw/issues/184773 |
| **#191010** 畸形共享 SQLite state DB 与保留 session archive 阻塞恢复 | 恢复失败、数据不可读 | 未见 fix PR，`fix-shape-clear`。https://github.com/openclaw/openclaw/issues/191010 |
| **#216472** Doctor 拒绝 FTS 表，`SqliteSchemaMismatchError` 将隐藏 FTS5 列视为额外列 | Doctor 误判、Gateway 中断 | `needs-info`，未见 fix PR。https://github.com/openclaw/openclaw/issues/216472 |
| **#200224** beta 更新拒绝 retired heartbeat，稳定版移除后重新启用 heartbeat | 升级副作用、行为不一致 | 未见 fix PR。https://github.com/openclaw/openclaw/issues/200224 |
| **#211005** Setup 接受上下文窗口过小的本地模型，首轮聊天失败 | 本地模型首次使用失败 | 未见 fix PR，`needs-live-repro`。https://github.com/openclaw/openclaw/issues/211005 |
| **#214065** Control UI 连接模型/服务时未提供匹配的已保存 secrets | P0 发布阻塞体验，用户需重新找 token | **已有 linked PR open**。https://github.com/openclaw/openclaw/issues/214065 |

### P1 / 消息丢失与会话状态
- **#213920** acpx native harness 触发 360s reply watchdog，缺 transcript recorder，破坏非 ACP fallback。  
  https://github.com/openclaw/openclaw/issues/213920
- **#196219** `transcript_events` UNIQUE 约束失败，导致已完成 turn 显示 “couldn't finish this reply”。  
  https://github.com/openclaw/openclaw/issues/196219
- **#194024** 已完成的 `sessions_spawn` 子会话保持 pending，`subagent_settle` 报父 session 不存在。  
  https://github.com/openclaw/openclaw/issues/194024
- **#197338** Microsoft Teams 成员在 `sessions_send` 委派中丢失角色权限，涉及 security。  
  https://github.com/openclaw/openclaw/issues/197338
- **#101793** Signal 渠道同一 turn 工具调用前文本被静默丢弃。  
  https://github.com/openclaw/openclaw/issues/101793
- **#90840** subagent 原始 worker 输出直达聊天用户，而非父/主摘要。  
  https://github.com/openclaw/openclaw/issues/90840
- **#193115** Configurator 在推理验证成功后仍拒绝隐式 Codex owner。  
  https://github.com/openclaw/openclaw/issues/193115
- **#187972** Codex native replay 需要 preservation-safe 的预中继图片预算，避免超过 33,554,432-byte relay 限制。  
  https://github.com/openclaw/openclaw/issues/187972

### 已有 fix PR 的稳定性项
- **#216592** OPEN，P1：插件使用 `before_agent_run` hook 时，Claude CLI 回复被丢弃；PR 修复消息投递。  
  https://github.com/openclaw/openclaw/pull/216592
- **#216614** OPEN：`sessions_yield` 返回已退出后台命令结果，带 security-boundary 风险。  
  https://github.com/openclaw/openclaw/pull/216614
- **#213011** OPEN，ready：Claude CLI 大 `sessions_history` 结果保持行内。  
  https://github.com/openclaw/openclaw/pull/213011
- **#216621** OPEN：UI 点击 “Scroll to latest” 时取消 pending reply navigation。  
  https://github.com/openclaw/openclaw/pull/216621
- **#216620** OPEN：浏览器 existing-session dialog hooks 覆盖同源 iframe。  
  https://github.com/openclaw/openclaw/pull/216620
- **#216619** OPEN：Knowledge Scribe 向前翻 `chat.history` 页以恢复写窗口起点。  
  https://github.com/openclaw/openclaw/pull/216619

**已关闭的稳定性项**：  
- #215546 Android/Termux 状态数据库锁未释放，已关闭。https://github.com/openclaw/openclaw/issues/215546  
- #198386 2026.11.3 completion replies 再次拒绝媒体，已关闭。https://github.com/openclaw/openclaw/issues/198386  
- #211992 Mattermost 按钮点击 `CommandAuthorized: false`，已关闭。https://github.com/openclaw/openclaw/issues/211992  

**稳定性判断**：P0 仍高度集中在更新/Doctor/SQLite/WAL 与 Windows 升级链路；消息丢失和会话生命周期问题多为 P1 且长期 OPEN。今日有修复 PR 覆盖 Claude CLI 回复丢失和 `sessions_yield` 结果返回，但数据库与升级链路的根因修复仍不足。

---

## 6. 功能请求与路线图信号

- **#214065 匹配已保存 secrets 到 Control UI 连接流程**：P0、`linked-pr-open`，最可能进入近期版本。用户不应在连接 provider 时重新查找原始 token。  
  https://github.com/openclaw/openclaw/issues/214065
- **#187972 Codex native replay 图片预算**：P1，面向含图片 tool result 的超大 `/responses` 请求，需 preservation-safe 预中继预算。若后续有 PR，可能进入下一稳定版。  
  https://github.com/openclaw/openclaw/issues/187972
- **#187264 非 owner 频道的 caller-scoped 同会话调度**：P2，涉及 security 与 product decision。共享 Slack 场景诉求强，但短期落地概率取决于权限模型。  
  https://github.com/openclaw/openclaw/issues/187264
- **#202199 延迟远程 MCP discovery 到真正需要工具时**：P2，`needs-product-decision`、`source-repro`。可降低新 Codex 会话准备延迟，属于性能优化候选。  
  https://github.com/openclaw/openclaw/issues/202199
- **#138614 iOS 硬件键盘 Return/Cmd+Return 发送消息**：P2，小范围高感知 UX 改进。  
  https://github.com/openclaw/openclaw/issues/138614
- **#216151 owner 批准的任务在后续 follow-up 中检查浏览器状态，但不授予整个 session 权限**：P2，涉及 security，反映自动化任务的最小权限诉求。  
  https://github.com/openclaw/openclaw/issues/216151

**结合已有 PR 的路线图信号**：  
- **Knowledge/Memory**：#215320 导入 LanceDB memories。https://github.com/openclaw/openclaw/pull/215320  
- **本地模型性能**：#215143 draft companions 加速本地模型。https://github.com/openclaw/openclaw/pull/215143  
- **聊天内 PR 工作流**：#216511 从聊天 rebase 可写 PR 分支。https://github.com/openclaw/openclaw/pull/216511  
- **功能收敛/清理**：#215381 从 stock OpenClaw 移除 Dreaming。https://github.com/openclaw/openclaw/pull/215381  

---

## 7. 用户反馈摘要

- **升级与更新可靠性是最大不满来源**：WAL 发布校验、180s 发布校验超时、Windows 更新归属检测、首次安装 lease 阻塞，均直接影响“能否顺利升级/启动”。用户提供了详细现场日志与复现路径，但多个 P0 仍无 fix PR。  
  https://github.com/openclaw/openclaw/issues/197083  
  https://github.com/openclaw/openclaw/issues/215330  
  https://github.com/openclaw/openclaw/issues/213334  
  https://github.com/openclaw/openclaw/issues/184773
- **数据完整性与消息丢失最敏感**：SQLite WAL inode 替换导致 B-tree 损坏和 SIGKILL；transcript UNIQUE 约束导致 turn 失败；Signal 文本被丢弃；subagent 原始输出误投递。用户期望“静默失败”改为可观测错误和可恢复路径。  
  https://github.com/openclaw/openclaw/issues/207162  
  https://github.com/openclaw/openclaw/issues/196219  
  https://github.com/openclaw/openclaw/issues/101793  
  https://github.com/openclaw/openclaw/issues/90840
- **跨平台体验仍有碎片化**：Android 通知 QoL、模型刷新 banner 无 Refresh 动作、Termux 状态库锁；iOS 第三方键盘收起后自动弹回；Windows 普通聊天本地 turn 准备可达数分钟。  
  https://github.com/openclaw/openclaw/issues/143387  
  https://github.com/openclaw/openclaw/issues/213419  
  https://github.com/openclaw/openclaw/issues/216520  
  https://github.com/openclaw/openclaw/issues/208720
- **本地模型可用性痛点明确**：Setup 接受上下文过小的本地模型导致首轮失败；session observer digest 使用裸 JSON state object 作为 user prompt，缺少任务框架；Skill Workshop fork preparation 读无界上下文导致 OOM。  
  https://github.com/openclaw/openclaw/issues/211005  
  https://github.com/openclaw/openclaw/issues/211199  
  https://github.com/openclaw/openclaw/issues/210705
- **安全与权限边界关注度上升**：Teams 成员委派丢角色、Mattermost 按钮点击降权、浏览器 follow-up 缺 scope、共享 Slack 调度需求，均指向“最小权限 + 可审计授权”。  
  https://github.com/openclaw/openclaw/issues/197338  
  https://github.com/openclaw/openclaw/issues/211992  
  https://github.com/openclaw/openclaw/issues/216151  
  https://github.com/openclaw/openclaw/issues/187264
- **正面反馈**：用户提交的现场报告质量高，包含版本、OS、日志、复现步骤和临时规避方案；维护者通过 release 与安全 PR 回应了部分会话可靠性、证书续期和工具策略问题。负面感受主要来自“重复回归”和“通用错误提示掩盖真实原因”。

---

## 8. 待处理积压

以下为创建时间较早、仍 OPEN 且对稳定性/安全/体验影响较大的条目，建议维护者优先排期。

| 条目 | 创建时间 | 级别 | 积压原因/风险 |
|---|---:|---|---|
| **#90840** subagent 原始输出误投递到聊天用户 | 2026-06-06 | P1 | 长期 OPEN，10 评论，未见 fix PR；多 agent 路由正确性问题。https://github.com/openclaw/openclaw/issues/90840 |
| **#101793** Signal 同 turn 工具调用前文本被丢弃 | 2026-07-07 | P1 | 长期 OPEN，13 评论，消息丢失类，未见 fix PR。https://github.com/openclaw/openclaw/issues/101793 |
| **#143387** Android 通知 QoL | 2026-09-09 | P2 | 15 评论，但作者已声明不再推进实现；路线图信号弱。https://github.com/openclaw/openclaw/issues/143387 |
| **#167862** `before_agent_finalize` “revise” 在工具调用后被忽略 | 2026-10-09 | P2 | `stale`，9 评论，插件最终稿被错误 finalize。https://github.com/openclaw/openclaw/issues/167862 |
| **#179698** cron rollover 被 `usageFamilySessionIds` 钉住，磁盘无法回收 | 2026-10-21 | P2 | 10 评论，长期运行成本问题，未见 fix PR。https://github.com/openclaw/openclaw/issues/179698 |
| **#184773** 首次安装残留 onboarding gateway 持有 lease | 2026-10-26 | P0 | 安装阻塞约 4.5 分钟，5 评论，未见 fix PR。https://github.com/openclaw/openclaw/issues/184773 |
| **#187264** 非 owner 频道同会话调度 | 2026-10-29 | P2 | 13 评论，security/product decision 未决。https://github.com/openclaw/openclaw/issues/187264 |
| **#187972** Codex native replay 图片预算 | 2026-10-30 | P1 | `stale`，8 评论，大图片 tool result 可触发 relay 限制。https://github.com/openclaw/openclaw/issues/187972 |
| **#191010** 畸形 SQLite state DB 阻塞恢复 | 2026-11-02 | P0 | 4 评论，`fix-shape-clear`，未见 fix PR；恢复路径关键。https://github.com/openclaw/openclaw/issues/191010 |
| **#197083** WAL publication 校验导致 11.3 半完成更新 | 2026-11-11 | P0 | 42 评论，今日最热，仍 `needs-info`，未见 fix PR。https://github.com/openclaw/openclaw/issues/197083 |
| **#197338** Teams 成员在 `sessions_send` 委派中丢失角色权限 | 2026-11-11 | P1 | 5 评论，security 相关，未见 fix PR。https://github.com/openclaw/openclaw/issues/197338 |
| **#207162** WAL sidecar inode 替换导致 B-tree 损坏/SIGKILL | 2026-11-28 | P0 | 26 评论，data-loss/crash-loop，未见 fix PR。https://github.com/openclaw/openclaw/issues/207162 |

**PR 侧待排期重点**：  
- #215381 XL 移除 Dreaming，影响面大，需明确产品决策与回归范围。https://github.com/openclaw/openclaw/pull/215381  
- #216614 `sessions_yield` 结果返回，security-boundary。https://github.com/openclaw/openclaw/pull/216614  
- #216592 P1 Claude CLI 回复丢失修复，建议优先进入下个修复版。https://github.com/openclaw/openclaw/pull/216592  
- #213011 ready for maintainer look，Claude CLI 大会话历史行内化。https://github.com/openclaw/openclaw/pull/213011  

**维护者关注优先级建议**：P0 更新/Doctor/SQLite-WAL 可靠性 > P1 消息丢失与子会话生命周期 > Windows/Android/iOS 跨平台回归 > 安全边界 PR > 功能型 XL PR。当前项目活跃度健康，但发布链路与状态数据库的稳定性债务已成为影响用户信任的关键瓶颈。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比报告  
**统计窗口：2026-12-08 ~ 2026-12-09**  
**数据口径说明**：PicoClaw、hermes-agent、AstrBot、DeepSeek Harness 摘要生成失败，缺少 Issues/PR/Release 数据，不纳入活跃度评分与定位结论；以下横向判断主要基于 OpenClaw、Zeroclaw、QwenPaw。

---

## 1. 生态全景

从可观测样本看，生态整体处于“高活跃、强分化、可靠性补课”阶段。OpenClaw 以平台化全栈能力和发布节奏领先，但 SQLite/WAL、升级/Doctor 等稳定性债务突出。Zeroclaw 与 QwenPaw 分别围绕安全治理、多 Provider/企业场景推进稳定化，均暴露迁移、存储、权限和失败路径问题。社区诉求正从“新功能”转向“可恢复升级、数据不丢、凭证不外泄、错误可诊断、成本可控”。部分项目摘要失败，说明生态透明度和可观测性本身仍是横向评估的短板。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 健康度评估 | 数据完整度 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 500（活跃/新开 347，关闭 153） | 500（待合并 290，合并/关闭 210） | **3**：v2026.12.6 稳定版、beta.3、v2026.12.5 | 活跃度很高、交付吞吐中高；但稳定性风险偏高，发布工程与 SQLite/WAL 是首要矛盾 | 完整 |
| **Zeroclaw** | 33（关闭 10） | 50（合并/关闭 21） | 0；v0.9.1 补丁回迁中 | 中高活跃，处于安全修复与稳定化阶段；响应较快，但哑配置、迁移缺陷和单点维护者负载需关注 | 部分字段缺失 |
| **QwenPaw** | 25（活跃 15，关闭 10，关闭率 40%） | 50（待合并 38，合并/关闭 12） | 0 | 高活跃、稳定性修复日；审查积压明显，核心并发/失败路径仍有多项高严重度 OPEN | 完整 |
| **PicoClaw** | 摘要失败 | 摘要失败 | 未知 | 无法评估 | 失败 |
| **hermes-agent** | 摘要失败 | 摘要失败 | 未知 | 无法评估 | 失败 |
| **AstrBot** | 摘要失败 | 摘要失败 | 未知 | 无法评估 | 失败 |
| **DeepSeek Harness** | 摘要失败 | 摘要失败 | 未知 | 无法评估 | 失败 |

**数据解读**：OpenClaw 单日 Issue+PR 更新约 1000 条，是 Zeroclaw（83 条）和 QwenPaw（75 条）的十倍以上；且单日 3 个 Release、210 个 PR 合并/关闭、153 个 Issue 关闭，维护与交付强度显著领先。但 OpenClaw 待合并 PR 达 290，QwenPaw 达 38，说明“高活跃”同时伴随审查带宽和积压压力。

---

## 3. OpenClaw 在生态中的定位

**优势：平台化、发布节奏与社区规模领先。**  
OpenClaw 稳定版披露 5,134 commits、3,422 PRs、217 contributors，单日 3 个 Release，覆盖 Gateway、Control UI、iOS/Android、插件、会话、云会话、证书续期、知识/记忆等完整栈。与 Zeroclaw、QwenPaw 相比，OpenClaw 更接近“个人 AI 助手操作系统/平台”，而非单一能力项目。

**技术路线差异：一体化全栈 + 复杂发布工程。**  
OpenClaw 深度依赖 SQLite/WAL 状态库、Gateway 证书链、插件生命周期、多端客户端与多渠道会话；这带来功能完整性和集成优势，也导致升级、Doctor 校验、WAL 一致性成为 P0 集中区。Zeroclaw 更偏安全治理与运维托管，QwenPaw 更偏 Qwen/多 Provider 生态与 Console/渠道体验。

**社区规模对比：数量级领先，但稳定性信任成本更高。**  
以今日更新量看，OpenClaw 约 1000 条 Issue/PR 更新，Zeroclaw 83 条，QwenPaw 75 条；Release 数 3:0:0。其社区规模和维护强度明显更大，但用户对半完成升级、数据损坏、消息丢失的容忍度更低，稳定性债务会直接侵蚀平台优势。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与证据 |
|---|---|---|
| **状态数据库与迁移可靠性** | OpenClaw、Zeroclaw、QwenPaw | OpenClaw 的 Doctor/WAL 校验、SQLite inode 替换、B-tree 损坏；Zeroclaw 的 `migrate openclaw` 记忆落到错误 agent、`config migrate` 丢频道；QwenPaw 的 transcript store 膨胀约 30×、历史/用量被临时读失败覆盖。核心诉求是可回滚、可验证、不丢数据。 |
| **安全边界与最小权限** | OpenClaw、Zeroclaw | OpenClaw 禁止被拒绝的 `write` 隐式允许 `apply_patch`、强制 legacy policy、聊天内 rebase 带 `security-sensitive`；Zeroclaw 的 RFC #12422 要求模型/聊天/skill 文本不可见原始凭证，以及 shell 沙箱、SOP 审批绕过修复。方向从“工具权限”细化到“凭证作用域 + 审批门 + 可审计授权”。 |
| **消息与会话不丢失** | OpenClaw、QwenPaw、Zeroclaw | OpenClaw 的 Signal 文本静默丢弃、subagent 原始输出误投递、Claude CLI 回复丢失；QwenPaw 的渠道交付失败取消整个 turn、后续同 session 请求被丢弃；Zeroclaw 的 reply pacing 超时导致收件人卡在 `in_flight`。失败隔离和重试语义成为共性需求。 |
| **可观测性与可诊断错误** | OpenClaw、Zeroclaw、QwenPaw | OpenClaw 的 Doctor 误判、通用错误提示掩盖根因；Zeroclaw 的 shell 策略拒绝只返回 `bool`、容量拒绝不说明全局上限；QwenPaw 的临时读失败被当作空历史。用户要求规则 ID、恢复建议、明确错误码，而非静默失败。 |
| **上下文/成本治理与本地模型可用性** | OpenClaw、Zeroclaw、QwenPaw | OpenClaw 的本地模型小上下文导致首轮失败、draft companions 加速；Zeroclaw 的哑配置让用户以为能省 token、cron 指定便宜模型、上下文压缩 PR；QwenPaw 的大图重发成本、存储膨胀。成本控制正从“配置项”变为产品能力。 |
| **跨平台与容器化部署体验** | OpenClaw、QwenPaw | OpenClaw 的 Windows 更新归属、Android 通知、iOS 键盘/性能；QwenPaw 的 Docker 内 Hub readiness 硬编码 `127.0.0.1`、Windows mypy。部署与多端一致性仍是影响可用性的高频问题。 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手：多端、多渠道、插件、Gateway、会话/云会话、证书、知识/记忆 | 高级个人用户、插件开发者、需要多端多渠道一体化体验的团队 | 一体化 Gateway + Control UI + 多端客户端 + 插件/会话体系 + SQLite/WAL 状态库；发布工程复杂，强调发布节奏与平台集成 |
| **Zeroclaw** | 安全治理、SOP 审批、Shell 策略、OIDC 网关、运维托管凭据、记忆后端治理 | 安全敏感的自托管用户、运维/平台团队 | 网关 + 安全策略 + SOP + Shell 沙箱 + 身份访问；通过 v0.9.1 补丁分支回迁安全/破坏性变更，强调最小权限与审计 |
| **QwenPaw** | Qwen/多 Provider 接入、Console、渠道渲染、transcript/记忆、团队共享与企业能力上游化 | Qwen 生态用户、多 Provider/BYOK 用户、团队共享与企业场景 | Runtime/Core/Console/渠道分层，per-chat transcript DB，OpenAI-compatible provider 抽象；功能扩展快，但存储与失败路径承压 |
| **PicoClaw / hermes-agent / AstrBot / DeepSeek Harness** | 摘要失败，无法判断 | 无法判断 | 无法判断；不纳入差异化结论 |

---

## 6. 社区热度与成熟度

- **超高活跃/平台级：OpenClaw。** 单日约 1000 条 Issue/PR 更新、3 个 Release、210 个 PR 合并/关闭，社区规模和维护强度领先。成熟度表现为发布节奏和集成广度，但稳定性风险高，属于“规模成熟、工程质量承压”的平台型项目。
- **中高活跃/稳定化阶段：Zeroclaw。** 83 条更新、v0.9.1 补丁回迁、S0 SOP 审批绕过已关闭，安全修复响应良好。项目正处于“发布前稳定化 + 安全加固”阶段，哑配置和迁移缺陷是主要体验债务。
- **高活跃/质量巩固阶段：QwenPaw。** 75 条更新、38 条待合并 PR，稳定性修复与 Provider/模型目录扩展并行。其成熟度受审查带宽和核心失败路径修复进度制约，属于“功能迭代快、数据层仍需补课”的阶段。
- **不可评估：PicoClaw、hermes-agent、AstrBot、DeepSeek Harness。** 摘要失败导致无法判断活跃度与成熟度，生态全景存在数据盲区。

---

## 7. 值得关注的趋势信号

1. **可靠性成为智能体平台的第一竞争力。** 半完成升级、WAL 损坏、静默丢消息、临时读失败覆盖历史，均直接损害信任。开发者应内置迁移校验、备份回滚、失败隔离和恢复提示，而非仅提供通用错误。
2. **安全模型从“工具授权”走向“凭证作用域 + 审批门 + 审计”。** OpenClaw 与 Zeroclaw 均出现 security-sensitive PR、SOP 审批绕过、凭证不可见诉求。建议采用 capability/scoped credential 设计，避免模型接触原始密钥。
3. **会话与存储层是智能体基础设施的核心战场。** transcript store、per-chat DB、memory、token usage 正在成为故障高发区。需要容量评估、压缩/归档、事务性清理和迁移基准测试。
4. **成本与上下文治理正在产品化。** 上下文压缩、模型路由、cron 指定便宜模型、本地 speculative decoding、媒体去重，说明“省 token/省算力”从配置项变成用户可感知能力。
5. **可诊断性是可观测性的下一层。** 用户不再满足于“失败了”，而要知道“哪条规则拒绝、是否可重试、如何恢复”。错误码、规则 ID、恢复建议应成为智能体运行时的标准输出。
6. **开源项目的审查带宽和单点维护者负载成为生态风险。** OpenClaw 290 条待合并 PR、QwenPaw 38 条待合并 PR、Zeroclaw 单日 8 个 PR/Issue 的主力贡献者，均提示社区治理需要分层分诊与批量审查机制。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目日报 · 2026-12-09

---

## 1. 今日速览

- **活跃度：中高。** 过去 24 小时共有 83 条 Issue/PR 更新（33 条 Issue + 50 条 PR），其中 Issue 关闭 10 条、PR 合并/关闭 21 条，净流入以「新开 PR 为 v0.9.1 打补丁」为主。
- **无新版本发布**，但作者 @JordanTheJet 集中提交了 4 个指向 `codex/v0.9.1-patch-preflight` 分支的回迁（backport）PR，**v0.9.1 补丁版正在打包前夜**。
- 安全侧动作显著：#13158 回迁 GHSA-c465-588p-7gpc 的 shell 路径修复，同时 #12514（S0 级监督式 SOP 审批绕过）已关闭，表明安全议题是本周期主线之一。
- 社区讨论高度集中于 RFC #12422（19 条评论，运维托管的服务凭据作用域化），反映「模型不得接触原始凭证」的强需求。
- 隐忧：大量配置项处于「存在但无实现」的哑配置状态（context_compression.*、history_pruning.* 等），用户设置后无效果，属体验层面的实质伤害。

---

## 2. 版本发布

**今日无新版本发布。** 但值得注意的版本信号：

- **v0.9.1 补丁分支正在集中回迁**，四个 PR 均以 `codex/v0.9.1-patch-preflight`（`88f7be353`）为基础，说明该版本并非 master 主线，而是一个指定的发布候选源：
  - [#13158](https://github.com/zeroclaw-labs/zeroclaw/pull/13158) 安全：回迁 GHSA-c465-588p-7gpc 的 shell 路径修复（risk:high）
  - [#13160](https://github.com/zeroclaw-labs/zeroclaw/pull/13160) 破坏性变更：回迁 Lucid 记忆后端退役（呼应 Issue #9644 中「v0.9.1 退役 Lucid」的计划）
  - [#13157](https://github.com/zeroclaw-labs/zeroclaw/pull/13157) 依赖：wasmtime 48.0.10→48.0.11、serde/serde_json、pin-project-lite、tauri 修复
- **迁移注意（预告）**：Lucid 退役属于破坏性变更（`feat(memory)!`），现有 `memory: lucid` 配置将迁移到 SQLite 后端。若 v0.9.1 发布，运维需提前确认 `--memory lucid` 及网关存储选择器相关流程的替代方案。

---

## 3. 项目进展

### 今日合并/关闭的重要 PR

| PR | 主题 | 意义 |
|---|---|---|
| [#12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986) | feat(gateway)：OIDC refresh-grant 交接地基（risk:high，size:L） | 为网关身份联邦铺路：新增过期 pending grant 清扫、设备码截止时间的有界内存映射 |
| [#12838](https://github.com/zeroclaw-labs/zeroclaw/pull/12838) | test(runtime)：固定各入口的 turn 组装行为（size:L） | RFC #9487 / #11012 的 **Phase 0「表征化」** 落地——在统一 turn 路径前先锁定现状，属典型的大重构前置安全网 |

### 整体推进度评估

- **架构演进**：单 turn 路径统一（#9487）完成 Phase 0 表征，进入可安全改动阶段。
- **身份与访问**：OIDC 交接地基落地，与开放式 RFC #12422（服务凭据作用域化）形成呼应，说明 identity-access 是当前架构重心。
- **发布工程**：v0.9.1 补丁回迁成组推进，项目从「功能推进」短暂转向「稳定化 + 安全修复」。
- **文档补齐**：@JordanTheJet 同一日提交 #13143（补 cron/SOP 上限/哑配置章节）、#13144（history_pruning 哑键注释）、#13173（刷新功能矩阵对齐），直接回应 #7762、#10781、#12396、#6810 四条长期 Issue。

---

## 4. 社区热点

### 🥇 [#12422 RFC: Scoped use of operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) — 19 条评论
**诉求**：运维需要授权 agent 对某服务执行任务，但**不得把底层凭据暴露给模型、聊天内容、skill 文本或通用目的上下文**。这是当前安全模型的一次实质性扩展（RFC 自述触发条件为 "Security: new security layer or material change"）。19 条评论为今日全站最高，且横跨 11-14 至 12-08 的长周期讨论，说明社区对「凭证托管 + 作用域授权」的设计分歧较大。**预判：该 RFC 是 v0.10 量级的能力，短期以设计文档收敛为主。**

### 🥈 [#10781 移除或实现哑配置键](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) — 7 条评论
`context_compression.*`、`history_pruning.keep_recent`、`collapse_tool_results`、`keep_tool_context_turns` 在 v0.8.5 中**完全不生效**，用户以为能省 token，实际无任何变化。这是一个「静默失败」型体验缺陷，比崩溃更伤信任。已在今日被 PR #13144 / #13143 部分以「文档标注」方式缓解。

### 🥉 [#9644 在 v0.9.1 退役 Lucid 记忆后端](https://github.com/zeroclaw-labs/zeroclaw/issues/9644) — 6 条评论
Lucid 只是 SQLite 的包装，但每次存取都会调用外部 `lucid` 命令（来自第三方仓库），属不必要的供应链与运行时耦合。该 Issue 已被 #12521（master）与 #13160（v0.9.1 回迁）双线实现。

### 其他高热
- [#7762 Cron 文档缺失 + 指定模型跑 cron](https://github.com/zeroclaw-labs/zeroclaw/issues/7762)（5 条评论，自 6 月积压至今）— 用户场景非常具体：「低优先级任务想跑在最便宜的 agent 上（如 gemma）」，属典型的成本优化诉求。
- [#11799 Shell 策略拒绝应说明原因](https://github.com/zeroclaw-labs/zeroclaw/issues/11799)（3 条评论）— `is_command_allowed_for_shell` 返回 `bool`，无法告知用户「哪条规则拒绝了你」，可观测性缺口。

> 注：PR 侧的评论数在数据源中为 `undefined`，无法按评论量排序，故本节以 Issue 为主。

---

## 5. Bug 与稳定性

### 今日新报（2026-12-09，共 5 条，全部为 S2/S3）

| Issue | 严重度 | 概要 | Fix PR |
|---|---|---|---|
| [#13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) | S2 | 设置 `gateway.path_prefix="/zero"` 后，仪表盘懒加载资源与设备请求仍打源站根路径 | ✅ [#13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176) |
| [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) | S2 | `zeroclaw migrate openclaw` 以未作用域的 memory handle 导入，记忆落到名为 `default` 的 agent，用户自己的 agent 读不到 | ❌ 暂无 |
| [#13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) | S3 | `sop_workshop` 的 reject/quarantine 不校验当前状态，可覆盖已 applied 的 SOP 提案 | ✅ [#13171](https://github.com/zeroclaw-labs/zeroclaw/pull/13171) |
| [#13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) | S3 | SOP 审批超时取消被归类为「已完成运行动作」 | ❌ 暂无 |
| [#13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168) | S3 | 开启 reply pacing 后，通知发送超时会使收件人永远卡在 `in_flight` | ❌ 暂无 |

### 存量 Bug（今日更新）

**P1 / 高优先级（未修复）**
- [#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114) `max_tool_result_chars` 硬编码 50,000 默认值，与模型上下文窗口**完全无关** — S2，accepted，risk:high。
- [#9902](https://github.com/zeroclaw-labs/zeroclaw/issues/9902) `sop.max_concurrent_total`（默认 4）静默覆盖每个 SOP 的 `max_concurrent`，**文档中完全不存在**，且容量拒绝信息从不提它 — S2。
- [#11823](https://github.com/zeroclaw-labs/zeroclaw/issues/11823) Shell 扫描器跳过**未加引号分隔符** heredoc 体内的命令替换 → 沙箱逃逸面 — S2，安全类。

**S2 存量**
- [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) 频道历史 `history_crumb_flags` 在首行不再是 trim 标记后仍保持 `true`。
- [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) V2 配置用 `[channels_config]` 拼写，`config migrate` 后**丢光所有频道**（同族问题 #12944 今日已关闭，但该变体仍开放）。

**S3 存量**
- [#12396](https://github.com/zeroclaw-labs/zeroclaw/issues/12396) `history_pruning.keep_recent` / `collapse_tool_results` 自 #8196 后已无读者。

### ✅ 今日关闭的 Bug（10 条 Issue 中的高价值项）
- [#12514](https://github.com/zeroclaw-labs/zeroclaw/issues/12514) **S0** — supervised SOP 中，若第 1 步的 decide 问题答「否」，引擎会**在审批门之前跳过该步**，等于绕过 SOP 级审批。这是本批次最严重的问题，已修复。
- [#12139](https://github.com/zeroclaw-labs/zeroclaw/issues/12139) — 默认 forbidden_paths 漏掉 macOS 用户机密（`~/Library/Keychains` 等）及 `~/.netrc`、`~/.git-credentials`、`~/.npmrc`、`~/.docker/config.json`、`~/.kube/config`、shell history。
- [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) — 工具参数 schema 清理会在 `anyOf`/`oneOf` 存活时误删同级显式 `type`。
- [#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817) / [#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358) — 插件签名严格模式下误报「未安装」；`plugin migrate` 无包锁导致并发合并。
- [#13153](https://github.com/zeroclaw-labs/zeroclaw/issues/13153) — Cargo.lock 锁定的 serde 1.0.229 已被 crates.io yank，`cargo deny check` 报错、Security job 红灯（已升至 1.0.230）。

> **稳定性小结**：今日关闭 10 条中 6 条是 bug，且包含 1 条 S0 安全级；新开 5 条中有 2 条已同步有 fix PR。**修复响应速度良好（当日 PR 覆盖率 40%）**，但 S2 存量（尤其安全类 #11823）需要提级处理。

---

## 6. 功能请求与路线图信号

### 可能进入 v0.9.1（已有配套 PR，且被明确挂到发布分支）
| 需求 | Issue | 落地 PR | 判断 |
|---|---|---|---|
| 退役 Lucid 记忆后端 | [#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644) | [#13160](https://github.com/zeroclaw-labs/zeroclaw/pull/13160)（v0.9.1 回迁） | **高置信** |
| 文档补齐（cron / SOP 上限 / 哑键） | [#7762](https://github.com/zeroclaw-labs/zeroclaw/issues/7762)、#10781 | [#13143](https://github.com/zeroclaw-labs/zeroclaw/pull/13143)、[#13144](https://github.com/zeroclaw-labs/zeroclaw/pull/13144) | **高置信**（文档层） |

### 可能进入 v0.10（已有 PR，但风险高/体量大）
- **上下文摘要替代纯裁剪**：[#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038)（XL）——当前超预算时直接丢弃最老整轮，内容永久丢失。该 PR 让 `context_compression` 从哑配置变为真实压缩，直接闭合 #10781 的核心诉求。
- **Goal Mode 系列**：[#11878](https://github.com/zeroclaw-labs/zeroclaw/pull/11878)（1/12 持久任务生命周期地基）、[#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879)（2/12 休眠配置与命令语法）——12 个切片的第一、二块，属长期大工程。
- **会话主题标题**：#12968 需求 → [#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174) 实现（`[gateway] session_titles = true`，每会话向模型请求一次标题）。形态为**开关式可选功能**，说明团队对「额外模型调用成本」保持克制。
- **web_fetch 安全增强**：[#12882](https://github.com/zeroclaw-labs/zeroclaw/pull/12882) 来源（provenance）规则 + [#13135](https://github.com/zeroclaw-labs/zeroclaw/pull/13135) 逐跳校验的跨主机重定向——解决 `allowed_domains=["*"]` 时可被模型构造成数据外带通道的问题。

### 尚在设计阶段
- **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) 运维托管凭据的作用域化使用**（19 评论，无 PR）——今日最热，但设计复杂度高。
- [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) Azure OpenAI 基于身份的认证（受 Azure 订阅策略限制 API Key 的用户刚需，accepted 但无 PR）。
- [#12816](https://github.com/zeroclaw-labs/zeroclaw/issues/12816) 仅在设置 vision 时才包装 `VisionOverrideProvider`——#9720 引入的性能回归。

---

## 7. 用户反馈摘要

**痛点 1：哑配置造成「我以为它在工作」的静默失望（最高频）**
#10781 与 #12396 从两个角度描述同一件事——多个 `accepted` 配置键在运行时无读者。用户原话逻辑是「Users reasonably set them expecting reduced context/token usage, and nothing happens」。这类问题不报错、不告警，用户只能自己去翻源码，代价极高。

**痛点 2：错误信息不可诊断**
#11799 指出策略拒绝只返回 `bool`，用户无法知道是哪条规则、也不知道该重试还是申请豁免。同类还有 #9902「容量拒绝从不提及真正起作用的全局上限」。

**痛点 3：迁移路径不可靠**
#13172（OpenClaw 迁移后记忆落到 `default` agent，用户自己的 agent 读不到）、#13152 与已关闭的 #12944（`config migrate` 后频道丢失）——**迁移类功能是本周期的缺陷密集区**，建议列为专项回归测试项。

**可用性诉求（正向）**
- #12968：会话选择器需要主题摘要，否则「找一个旧会话要挨个点开」（配图说明用户规模已到会话数量痛点）。
- #7762：cron 需要能指定模型，场景明确——"低优先级任务跑在最便宜的 agent 上"。

**安全与信任（强诉求）**
- #12422：模型、聊天、skill 文本都不应见到原始凭证。
- #12139（已关闭）：默认禁区没覆盖 macOS 上真实存放密钥的路径，用户对"默认安全"的期待高于实现。

---

## 8. 待处理积压

### ⚠️ 需优先关注的长期 Issue

| Issue | 滞留时长 | 问题 |
|---|---|---|
| [#6810](https://github.com/zeroclaw-labs/zeroclaw/issues/6810) 功能与支持矩阵 | **约 7 个月**（2026-05-20 创建） | `status:no-stale` 已接受，今日由 PR #13173 部分推进（刷新 OpenClaw/Hermes 对齐数据，230 条），但 Issue 本身仍未关 |
| [#7762](https://github.com/zeroclaw-labs/zeroclaw/issues/7762) Cron 文档缺失 + 指定模型 | **约 6 个月**（2026-06-16，`status:icebox`） | 文档部分由 #13143 解决；但「cron 指定模型」这一功能诉求无 PR，且被置于 icebox |
| [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) Azure OpenAI 身份认证 | **约 6 个月**（2026-06-07，accepted） | 企业场景刚需，长期无实现 PR |
| [#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644) Lucid 退役 | **约 4 个月**（2026-08-01） | 已有双线 PR，但 v0.9.1 回迁仍 OPEN，属"即将完成" |

### ⚠️ 长期未合入的高风险 PR

| PR | 滞留时长 | 状态 |
|---|---|---|
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) 持久化会话 prompt 附件 | **约 3.5 个月**（2026-08-27，size:XL，risk:high） | 标签多达 30+，涉及全栈；SQLite 集合 + 事务性清理设计 |
| [#11634](https://github.com/zeroclaw-labs/zeroclaw/pull/11634) CI 工具链 1.98.0→1.100.1 | **约 2 个月**（2026-10-09） | 低风险但影响 CI 全线，`risk:manual` 需人工验证 |
| [#11572](https://github.com/zeroclaw-labs/zeroclaw/pull/11572) ACP 计划持久化失败可见性 | **约 2 个月**（2026-10-06，size:L） | 修复「存储失败看起来像空计划」的静默问题 |
| [#11878](https://github.com/zeroclaw-labs/zeroclaw/pull/11878) / [#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879) Goal V1 1/12、2/12 | **约 1.7 个月**（2026-10-19） | 12 切片系列的前两块，需整体节奏把控 |

### 提醒维护者
1. **#11823（shell 扫描器 heredoc 绕过）** 是安全类 S2 却无 fix PR、无 `status:in-progress`，建议提级。
2. **@JordanTheJet 单日提交 8 个 PR/Issue**，是当前绝对主力，存在单点负载风险，建议关注评审带宽。
3. **「哑配置」问题已有系统性模式**（#10781、#12396、#9902、#12816 均属"配置存在但行为不符"），建议增加「配置键必须被 grep 到读者」的 CI 守护，而非逐条修。

---

*数据来源：Zeroclaw GitHub 仓库，统计窗口 2026-12-08 ~ 2026-12-09。PR 评论区评论数原始数据缺失（显示为 `undefined`），热点分析以 Issue 为主。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报（2026-12-09）

## 1. 今日速览

- 过去24小时项目保持高活跃：Issues 更新 **25 条**（新开/活跃 15，关闭 10，关闭率 40%）；PR 更新 **50 条**（待合并 38，已合并/关闭 12）。
- PR 待合并/已处理比为 **38:12（约 3.2:1）**，审查与合并积压压力较明显；Issues 活跃/关闭比为 **15:10**，社区反馈仍在持续进入。
- 今日无新版本发布，Release 窗口为空窗；进展以缺陷修复、错误隔离和体验修复为主。
- 已关闭/合并的重要 PR 集中在：渠道交付错误隔离、媒体省略与高截图处理、工具卡片抖动修复，属于稳定性与可用性改进。
- 风险点仍在核心后端的失败路径与并发一致性：包括策略写覆盖、历史/用量数据在临时读失败时被覆盖、取消操作后的配额与调度状态不同步等。

---

## 2. 版本发布

今日无新版本发布（Releases 为空），无破坏性变更或迁移注意事项可报告。

---

## 3. 项目进展

今日已合并/关闭 12 条 PR，占过去24小时 PR 更新的 **24%**；推进方向以“隔离故障、减少用户可见回归、改善 Console 体验”为主。整体属于稳定性修复日，而非版本级功能推进。

| PR | 状态 | 推进内容 | 链接 |
|---|---|---|---|
| #9109 | CLOSED | 隔离渠道出站交付、流式、准备与清理失败，避免 `CHANNEL_NOT_CONNECTED` / `MEDIA_FILE_NOT_FOUND` 等错误取消整个 agent turn；对应 #9098 | https://github.com/agentscope-ai/QwenPaw/pull/9109 |
| #8934 | CLOSED | 修复媒体被省略时仍保留误导性 “Image loaded” 文案，并处理高截图保留问题；对应 #8629 | https://github.com/agentscope-ai/QwenPaw/pull/8934 |
| #9092 | CLOSED | 修复工具卡片完成时标题行抖动，原因是管理按钮撑高运行态标题行 | https://github.com/agentscope-ai/QwenPaw/pull/9092 |
| #9155 | CLOSED | 稳定工具卡片标题高度，将摘要最小高度设为 28px 并调整管理按钮尺寸，与 #9092 同类修复 | https://github.com/agentscope-ai/QwenPaw/pull/9155 |

仍在待合并队列中的重要 PR：

- **#9159 [size/XXL]**：恢复遗留迁移并统一离线清理，涉及不完整旧导入阻塞会话请求的问题，审查规模较大：https://github.com/agentscope-ai/QwenPaw/pull/9159
- **#9157 [size/XL]**：新增 IteraCompute OpenAI-compatible provider：https://github.com/agentscope-ai/QwenPaw/pull/9157
- **#9158 [size/S]**：在打包的 DashScope 目录中新增 `qwen4-max`：https://github.com/agentscope-ai/QwenPaw/pull/9158
- **#9149 / #9151**：分别修复历史重截断跳过行、`read_file` 尾随换行多计一行：https://github.com/agentscope-ai/QwenPaw/pull/9149 、https://github.com/agentscope-ai/QwenPaw/pull/9151
- **#9131 [size/M]**：处理 Nightly 203 回归：https://github.com/agentscope-ai/QwenPaw/pull/9131

**评估**：项目今日向前推进主要体现在用户可见故障收敛；但 38 条待合并 PR 中包含多个 XXL/XL 变更，维护者审查带宽仍是瓶颈。

---

## 4. 社区热点

PR 评论数未在数据中披露，以下 Issues 按评论数排序；PR 热度按关联 Issue、变更规模和类型筛选。

| 热点 | 数据 | 核心诉求 | 链接 |
|---|---|---|---|
| #7850 Driver card policy lost update | 6 评论，OPEN，09-18 创建 | 后台 `reload_driver` 读改写跨越慢 handler 构建，可能用旧卡片覆盖并发策略写入；诉求是并发写一致性与 lost update 防护 | https://github.com/agentscope-ai/QwenPaw/issues/7850 |
| #9061 Transcript store bloats legacy history ~30x | 4 评论，OPEN，12-04 创建 | 升级到 2.3.1b2 后 203MB `history.db` 迁移为 6.0GB per-chat DB，单 chat 5.7GB；诉求是迁移存储效率与长生命周期实例可维护性 | https://github.com/agentscope-ai/QwenPaw/issues/9061 |
| #8629 Oversized historical image re-sent | 4 评论，CLOSED，11-08 创建 | 超大历史图片每次模型调用重发，重试剥离后仍保留误导性 “Image loaded” 文案；诉求是请求级媒体拒绝的正确处理与成本控制 | https://github.com/agentscope-ai/QwenPaw/issues/8629 |
| #8359 Docker 内 Hub readiness 硬编码 127.0.0.1 | 3 评论，OPEN，10-21 创建 | Hub 运行在容器内时 Docker runtime 启动失败，readiness 探测硬编码 `127.0.0.1` 导致 Errno 111；诉求是容器化部署可用性 | https://github.com/agentscope-ai/QwenPaw/issues/8359 |
| #8893 Console 模型设置缺少 agent scope | 3 评论，CLOSED，11-25 创建 | 全局模型页无法配置单个 agent，chat picker 仅 session 级，已配置 agent 模型可能显示 “no model”；诉求是多 agent 配置隔离 | https://github.com/agentscope-ai/QwenPaw/issues/8893 |

值得关注的 PR 热点：

- **#9159** 遗留迁移恢复与离线清理，XXL 规模，直接关联历史数据可用性：https://github.com/agentscope-ai/QwenPaw/pull/9159
- **#9157** 新增 IteraCompute provider，XL 规模，社区对 BYOK/多供应商接入有持续需求：https://github.com/agentscope-ai/QwenPaw/pull/9157
- **#9158** `qwen4-max` 进入 DashScope 目录，属于模型目录快速扩展：https://github.com/agentscope-ai/QwenPaw/pull/9158
- **#9109** 渠道错误隔离已关闭，回应了 #9098 的高影响问题：https://github.com/agentscope-ai/QwenPaw/pull/9109

---

## 5. Bug 与稳定性

今日 Bug 报告集中在核心/后端的并发、取消、失败恢复、持久化与渠道交付路径。以下按影响严重度排列。

| 严重度 | Issue | 状态 | 问题摘要 | Fix PR / 备注 |
|---|---|---|---|---|
| 高：数据覆盖/丢失 | #7850 | OPEN | `reload_driver` 读改写期间可能用 stale card 覆盖并发策略写入，造成策略 lost update | 未见关联 fix PR |
| 高：存储膨胀 | #9061 | OPEN | 2.3.1b2 per-chat transcript store 比 legacy history 大约 30×，203MB 变 6.0GB，单 chat 5.7GB | 未见关联 fix PR |
| 高：历史可能被丢弃 | #9156 | OPEN | 临时读失败被当作空历史，inbox append 可替换原内容；mark-read 还抑制读错误 | 报告明确“No PR accompanies” |
| 高：用量历史被擦除 | #9139 | OPEN | 关闭时临时读错误可能擦除已保存 token-usage history | 未见关联 fix PR |
| 高：后续记忆写入被搁置 | #9138 | OPEN | 取消第一个 queued auto-memory task 的后端 future，会搁置后续 auto-memory writes | 未见关联 fix PR |
| 高：同 session 后续请求丢失 | #9137 | OPEN | 失败渠道交付会丢弃同一 session 后续已出队请求 | 相关 #9109 已关闭，但本 issue 仍 OPEN；未见直接 fix PR |
| 高：整轮回答丢失 | #9098 | CLOSED | 渠道交付错误会取消整个 agent turn，生成答案丢失 | 已有 #9109 关闭 |
| 中：SQLite 连接泄漏 | #9136 | CLOSED | 恢复 orphan turn 失败后 transcript SQLite 连接保持打开 | 已关闭；未见关联 PR |
| 中：配额误耗 | #9140 | OPEN | 派发前取消的调用仍消耗模型每分钟配额 | 未见关联 fix PR |
| 中：调度器与 jobs.json 不同步 | #9135 | OPEN | 取消 cron 注册后 scheduler 可能与 `jobs.json` 不一致 | 未见关联 fix PR |
| 中：工具输出行数错误 | #9150 | OPEN | `read_file` 将尾随换行计为额外空行，比 `wc -l` 多一行 | Fix PR #9151 OPEN |
| 中：工具续读跳过内容 | #9148 | OPEN | 历史重截断后 continuation hint 可能让 `read_file` 跳过被截断行剩余部分 | Fix PR #9149 OPEN |
| 中：媒体重发与误导文案 | #8629 | CLOSED | 超大历史图片每次模型调用重发，剥离重试保留 “Image loaded” 文案 | Fix PR #8934 CLOSED |
| 低：UI 抖动 | #9063 | CLOSED | 工具卡片执行中标题行被管理按钮撑高，完成后回落导致聊天内容跳动 | Fix PR #9092 / #9155 CLOSED |
| 低：Linux 浏览器误判 | #9076 | CLOSED | 默认浏览器探测把非浏览器程序误判为 Chromium，browser 工具不可用 | 已关闭；未见关联 PR |
| 低：Windows 开发体验 | #9044 | CLOSED | `pre-commit run mypy` 在 Windows 上因 `local_sandbox.py:232` 10 个 arg-type 错误失败 | 已关闭；未见关联 PR |
| 低：custom provider 参数拒绝 | #8058 | CLOSED | `prompt_cache_key` 对自定义 OpenAI-compatible Responses provider 被拒绝 | 已关闭；未见关联 PR |

另有 #9126、#9127 被标记为 invalid 并关闭，属于噪声/无效报告。

**稳定性判断**：今日高严重度问题多与“临时读失败/取消/并发写”相关，说明失败路径和并发边界仍是核心稳定性重点。已关闭问题带来正向信号，但多个 OPEN 高严重度 Issue 尚未见直接 fix PR。

---

## 6. 功能请求与路线图信号

| 需求 | 类型 | 判断 | 链接 |
|---|---|---|---|
| #9143 为 QwenPaw Runtime 提供通用远程工具执行能力 | Proposal / question | 企业版已实现 Platform-Worker 架构，建议 Runtime 与工具执行环境分离；属于架构级能力，可能需维护者设计后中长期推进 | https://github.com/agentscope-ai/QwenPaw/issues/9143 |
| #9130 将现有共享空间能力迁移为 Hub 团队 Runtime | Proposal / question | 企业版 `SHARED OwnerSpace` 已运行，支持多成员共用 Agent/会话/项目文件；与 #9143 同属上游整合建议，路线图信号强但落地周期长 | https://github.com/agentscope-ai/QwenPaw/issues/9130 |
| #9134 Multiple Chat Agents | enhancement | 希望一个 agent 在一次请求中并行多次调用 `chat_agents`，无需等待首个完成；涉及 Core/Console，可能进入后续版本讨论 | https://github.com/agentscope-ai/QwenPaw/issues/9134 |
| #9157 新增 IteraCompute provider | PR / provider | OpenAI-compatible BYOK 多供应商接入，改动 XL 但模式成熟，较可能被纳入后续版本 | https://github.com/agentscope-ai/QwenPaw/pull/9157 |
| #9158 新增 `qwen4-max` | PR / catalog | 模型目录扩展，改动小、模式与 `qwen3.8-max` 一致，纳入概率较高 | https://github.com/agentscope-ai/QwenPaw/pull/9158 |
| #8974 识别 `max_input_tokens` | PR / provider discovery | 对齐 OpenAI-compatible 模型发现字段，修复 #8890，属于兼容性改进，较易合并 | https://github.com/agentscope-ai/QwenPaw/pull/8974 |
| #8012 Telegram fenced code block 渲染 | PR / channel | first-time-contributor，size/S，修复常见模型输出形态，若审查通过可进入近期版本 | https://github.com/agentscope-ai/QwenPaw/pull/8012 |

**路线图信号**：短期更可能落地的是 provider/model catalog 扩展与渠道渲染修复；远程工具执行、Hub 团队 Runtime 属于企业能力上游化，需架构与权限模型配套，偏中长期。

---

## 7. 用户反馈摘要

**真实痛点：**

- **长生命周期实例的迁移与存储效率**：#9061 显示升级后 transcript store 可膨胀约 30×，203MB 变 6.0GB，单 chat 5.7GB，直接影响磁盘与备份成本：https://github.com/agentscope-ai/QwenPaw/issues/9061
- **失败路径会放大影响**：渠道交付失败会取消整个 turn（#9098），失败交付还会丢弃同 session 后续请求（#9137）；取消操作还会影响配额、用量历史和 auto-memory（#9140/#9139/#9138）：https://github.com/agentscope-ai/QwenPaw/issues/9098
- **容器化部署可用性**：Hub 在 Docker 内运行时 readiness 硬编码 `127.0.0.1`，导致 Docker runtime 启动失败（#8359）：https://github.com/agentscope-ai/QwenPaw/issues/8359
- **多 agent 配置作用域不清**：Console 模型设置无 agent scope，已配置 agent 模型可能显示 “no model”（#8893）：https://github.com/agentscope-ai/QwenPaw/issues/8893
- **工具输出正确性影响 agent 行为**：`read_file` 多计尾随换行（#9150）、重截断后跳过未读行（#9148）会误导模型续读：https://github.com/agentscope-ai/QwenPaw/issues/9150
- **平台与开发体验问题**：Linux 浏览器探测误判导致 browser 工具不可用（#9076）；Windows pre-commit mypy 失败（#9044）：https://github.com/agentscope-ai/QwenPaw/issues/9076

**使用场景**：长生命周期实例升级迁移、Windows Desktop、Docker 容器化 Hub、Debian/KDE 桌面、Telegram 渠道、自定义 OpenAI-compatible provider、多 agent/团队共享空间。

**满意/正向信号**：社区企业版已实际运行远程工具执行与共享空间能力，并主动提出上游整合建议（#9143/#9130），说明项目在真实生产场景中有落地基础；多项 Bug 在今日关闭，显示维护响应仍在推进。

**不满意集中点**：数据一致性、临时故障后的恢复语义、配置作用域、UI 稳定性，以及长历史/大媒体场景下的成本控制。

---

## 8. 待处理积压

| 积压项 | 时长/数据 | 风险与提醒 | 链接 |
|---|---|---|---|
| #7850 Driver card policy lost update | 2026-09-18 创建，OPEN，6 评论 | 高严重度并发覆盖问题，已近 3 个月，未见直接 fix PR；建议优先安排并发写保护或乐观锁方案 | https://github.com/agentscope-ai/QwenPaw/issues/7850 |
| #8012 Telegram fenced code block 渲染 | 2026-09-29 创建，OPEN，first-time-contributor | 已超过 2 个月未合入；小改动但影响 Telegram 渠道常见输出，建议给出审查反馈避免贡献者流失 | https://github.com/agentscope-ai/QwenPaw/pull/8012 |
| #8359 Docker 内 Hub readiness 硬编码 | 2026-10-21 创建，OPEN，3 评论 | 容器化部署关键路径问题，影响维护者建议的部署方式；建议明确 readiness 地址注入策略 | https://github.com/agentscope-ai/QwenPaw/issues/8359 |
| #9061 transcript store 30× 膨胀 | 2026-12-04 创建，OPEN，4 评论 | 新开但影响极大，涉及迁移与 per-chat DB 设计；建议尽快给出复现确认与容量评估 | https://github.com/agentscope-ai/QwenPaw/issues/9061 |
| #8974 / #8933 / #8932 / #8917 / #8915 / #8911 / #8909 / #8907 / #8905 | 多为 2026-11-25/26 创建，OPEN | 同一贡献者提交的多条 size/XS-S 修复长期待审，涉及 provider discovery、video_memory、JSON 解析、schema 处理等；建议批量分诊，降低 PR 积压 | https://github.com/agentscope-ai/QwenPaw/pull/8974 |
| #9159 遗留迁移恢复与离线清理 | 2026-12-09 创建，OPEN，size/XXL | 新提交但审查规模大，且关联历史数据可用性；建议安排熟悉迁移链路的 reviewer | https://github.com/agentscope-ai/QwenPaw/pull/9159 |

**积压提示**：当前 38 条待合并 PR 是今日最需要关注的健康度指标；其中既有长期未反馈的 first-time-contributor 小修复，也有 XXL 迁移类高风险变更。建议维护者按“高严重度 Issue 关联 PR → 长期社区 PR → 新 XXL/XL 变更”分层处理。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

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