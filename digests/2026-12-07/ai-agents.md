# OpenClaw 生态日报 2026-12-07

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-07 02:56 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-07）

> 数据口径：基于过去 24 小时 500 条 Issue、500 条 PR 更新及 1 个新版本；Issue/PR 明细为提供样本中的评论较多条目。PR 评论数未提供，无法按评论量排序。

## 1. 今日速览

- OpenClaw 今日维持高强度维护：Issues 更新 500 条，其中新开/活跃 194、关闭 306；PR 更新 500 条，其中待合并 242、已合并/关闭 258；另发布 `v2026.12.4`。
- 关闭/合并量高于新增/待处理量，说明 triage 与合并管线运转较快，维护吞吐是正向信号。
- 但待合并 PR 仍达 242 条，且样本中 P0/P1 稳定性、数据安全、更新与认证问题仍有多条开放，发布健康度承压。
- 社区讨论集中在 SQLite/WAL 数据损坏、写工具覆盖、更新停机、权限可见性及 Control UI 体验。
- 总体评估：**活跃度很高；健康度中性偏正面**，修复吞吐强，但高优风险尚未清空。

## 2. 版本发布

### v2026.12.4
链接：https://github.com/openclaw/openclaw/releases/tag/v2026.12.4

**可见更新内容：**
- **共享聊天重启恢复更安全**：如果原始请求者未被保存且其他人已加入会话，中断任务不再以会话所有者权限恢复。#212137，感谢 @joshavant。
  链接：https://github.com/openclaw/openclaw/issues/212137
- **模型权限扩展到聊天之外**：Release note 显示 “Model permissions apply beyond chat. Tal…”，原文截断，完整范围需查看完整 release。
- 配套发布运维 PR：`#214439 chore(release): update appcast for 2026.12.4`，为 macOS Sparkle 稳定源发布 v2026.12.4 appcast。
  链接：https://github.com/openclaw/openclaw/pull/214439

**破坏性变更与迁移注意：**
- 可见 release note 未明确标注 breaking change；但“共享聊天重启恢复”和“模型权限超出聊天”均属于权限/会话行为调整，升级后应重点回归共享会话、多用户聊天、模型权限策略、重启恢复场景。
- 未看到数据库 schema 迁移说明。鉴于今日仍有 WAL/SQLite 数据损坏 P0 Issue #207162，生产环境升级前建议备份 `state/` 目录并关注 WAL 文件状态。
  链接：https://github.com/openclaw/openclaw/issues/207162
- npm/Control UI 更新路径存在已知失败问题 #211931，建议 CLI 更新路径与 Control UI 更新路径分别验证。
  链接：https://github.com/openclaw/openclaw/issues/211931

## 3. 项目进展

今日样本中 CLOSED PR 数量较少，以下按“已关闭/合并”处理；同时列出已关闭的重要 Issue，以观察维护方向。

- **Control UI 紧凑聊天 effort 鼠标操作修复**：`#214397` 已关闭，允许在 393px 宽度下通过鼠标点击/拖动调整 effort，Closes #214340。
  链接：https://github.com/openclaw/openclaw/pull/214397
- **归档历史在目录刷新期间保持可读**：`#214326` 已关闭，修复 catalog renewal 清除 prepared session row 后归档历史返回空消息的问题，Closes #214309。
  链接：https://github.com/openclaw/openclaw/pull/214326
- **生成过程中渲染内联 widget**：`#183395` 已关闭，Control UI 在模型流式输出内联 HTML widget 时展示惰性预览，保存的 widget 仍可显示，Closes #214344。
  链接：https://github.com/openclaw/openclaw/pull/183395
- **模型 fallback 通知不再泄漏到外部渠道**：Issue `#92473` 已关闭，修复内部 “Model Fallback” 通知可能进入用户可见渠道的问题。
  链接：https://github.com/openclaw/openclaw/issues/92473
- **Exec 审批卡补充 mount point 风险提示**：Issue `#124306` 已关闭，提升高风险 `rm -rf` 等操作的审批可理解性。
  链接：https://github.com/openclaw/openclaw/issues/124306
- **超大会话 SQLite 快照读取与 compact 失败问题关闭**：Issue `#181084` 已关闭，涉及 35k events / 228 MB 主会话的多秒快照读取与 “admission is closed”。
  链接：https://github.com/openclaw/openclaw/issues/181084
- **Feishu 工具行 emoji 前缀回归关闭**：Issue `#177277` 已关闭，修复 2026.10.5 显示重构后 Feishu tool progress 丢失 per-tool emoji 的问题。
  链接：https://github.com/openclaw/openclaw/issues/177277
- **插件元数据启动全树扫描问题关闭**：Issue `#187350` 已关闭，涉及 6,495 文件插件树启动 58s 的性能问题。
  链接：https://github.com/openclaw/openclaw/issues/187350
- **SQLite 快照回收 “Unrecognized snapshot artifact” 关闭**：Issue `#188593` 已关闭，回收器长期不回收快照的问题得到处理。
  链接：https://github.com/openclaw/openclaw/issues/188593

**推进幅度判断：** 今日关闭面较广，覆盖 Control UI、归档历史、内联 widget、渠道显示、启动性能与快照回收；但多为 P2/P3 与体验/清理类。P0 的 WAL 损坏、Control UI 更新失败、Google OAuth 403 等仍未关闭，项目“净前进”偏正面但发布风险仍高。

## 4. 社区热点

### Issue 热点

| 条目 | 评论 | 核心诉求 |
|---|---:|---|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) [P0] WAL sidecar inode 被替换导致 B-tree 损坏与 SIGKILL | 24 | 生产数据安全与崩溃循环；P0 且 `no-new-fix-pr`，最需关注 |
| [#150238](https://github.com/openclaw/openclaw/issues/150238) [P2] Skill Workshop 超大会话上下文预算/跳过策略 | 19 | 上下文成本与缓存复用之间的治理；标签含 `linked-pr-open` |
| [#205007](https://github.com/openclaw/openclaw/issues/205007) [P2] 安全审查相关、账户接管描述 | 19 | 安全求助/审查，但描述较混乱，需维护者谨慎分流 |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) [P2] Write 工具缺少 append 模式，cron 覆盖共享文件 | 19 | 静默数据丢失；长期开放，影响 cron/多会话工作流 |
| [#41201](https://github.com/openclaw/openclaw/issues/41201) [P2] Control UI Avatar 不显示 | 16 | 头像 URL/本地路径均破图，控制台体验回归 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) [P2] npm update 期间 Gateway 停机约 19 分钟 | 15 | 更新可用性与停机时间随版本增长 |
| [#6615](https://github.com/openclaw/openclaw/issues/6615) [P2] exec-approvals 增加 denylist | 15 | 安全策略需要“允许除 X 外全部”的表达能力 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) [P2] 前台 WebChat 可执行 checkpoint 与有界 yield | 15 | 长任务可观测性与可控性 |

**分析：** 讨论热度最高的不是新功能，而是**数据安全、更新可靠性与权限控制**。这说明用户已把 OpenClaw 用在生产/长期运行场景，社区对“不会丢数据、不会长时间停机、权限可解释”的诉求强于纯功能扩展。

### PR 关注点

PR 评论数未提供，按改动范围、风险标签和 ready 状态观察：

- `#214438` 配对审批屏列出请求的节点权限，涉及 `impact:security`，修复权限可见性。
  链接：https://github.com/openclaw/openclaw/pull/214438
- `#214436` CI 拒绝存在漏洞的 pnpm toolchain，关联 CVE-2026-145650。
  链接：https://github.com/openclaw/openclaw/pull/214436
- `#213579` 退役内置 Dreaming 并保留既有 memory，XL 改动，涉及 memory/automation 兼容。
  链接：https://github.com/openclaw/openclaw/pull/213579
- `#214413` 更新时不再复制整个数据库做校验，解决大状态库 “Validating” 过久。
  链接：https://github.com/openclaw/openclaw/pull/214413
- `#214437` 将运行中的 step-by-step skill 移到后台，释放聊天。
  链接：https://github.com/openclaw/openclaw/pull/214437
- `#214421` 恢复聊天输入区独立的 Model 与 Effort 控件，移动端体验修复。
  链接：https://github.com/openclaw/openclaw/pull/214421

## 5. Bug 与稳定性

### P0 / 发布阻断级

| Issue | 状态 | 影响 | Fix PR |
|---|---|---|---|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) WAL sidecar inode 被替换 → B-tree 损坏、SIGKILL | OPEN | 数据丢失、崩溃循环、生产 ext4 | 未见；`no-new-fix-pr` |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) Codex protected continuation 阻止后续消息 | OPEN | 会话状态、发布阻断 | `linked-pr-open`，已有相关 PR |
| [#211931](https://github.com/openclaw/openclaw/issues/211931) Control UI 发起更新报 “No Git release” | OPEN | npm 安装更新失败，CLI 路径正常 | 未见；`no-new-fix-pr` |
| [#210913](https://github.com/openclaw/openclaw/issues/210913) Google AI Ultra OAuth 403 access_denied | OPEN | 认证/Provider 接入阻断 | 未见；`no-new-fix-pr` |

### P1 级

| Issue | 状态 | 影响 | Fix PR |
|---|---|---|---|
| [#212972](https://github.com/openclaw/openclaw/issues/212972) agent SQLite write-admission 队列静默卡死 | OPEN | 会话状态、崩溃循环，`/readyz` 仍 200 | 未见；`no-new-fix-pr` |
| [#90840](https://github.com/openclaw/openclaw/issues/90840) 子代理完成结果以原始 worker 输出发给聊天用户 | OPEN | 消息泄漏/消息丢失、安全 | 未见；`no-new-fix-pr` |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) secrets apply 将共享 auth-profile 引用路由到 agent store | OPEN | 安全、认证 Provider | 未见；`no-new-fix-pr` |
| [#135628](https://github.com/openclaw/openclaw/issues/135628) context-engine turn outbox 被 orphaned admitted 行永久饿死 | OPEN | 会话状态、消息推进 | 未见；`no-new-fix-pr` |
| [#210881](https://github.com/openclaw/openclaw/issues/210881) 编辑隔离的 MEMORY.md/USER.md 不恢复 | OPEN | 记忆/会话状态，`not-repro-on-main` | 未见；需进一步复现 |

### P2 数据丢失/体验回归

| Issue | 状态 | 影响 | Fix PR |
|---|---|---|---|
| [#40001](https://github.com/openclaw/openclaw/issues/40001) Write 工具无 append，cron 覆盖共享文件 | OPEN | 静默数据丢失，长期积压 | 未见 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) npm update Gateway 停机约 19 分钟 | OPEN | 更新停机、可用性 | 未见 |
| [#182143](https://github.com/openclaw/openclaw/issues/182143) memory search sqlite-vec KNN 每候选重算余弦距离 | OPEN | 650 向量索引约 1.1s/查询 | 未见 |
| [#41201](https://github.com/openclaw/openclaw/issues/41201) Control UI Avatar 破图 | OPEN | 控制台体验 | 未见 |

**稳定性结论：** 今日样本中 P0 问题全部仍为 OPEN，且多条缺少 fix PR；SQLite/WAL、更新路径、认证是三大风险簇。已有 fix PR 的显著项包括 #194664（linked PR）与 #138528 对应 PR #210044。
- #138528：https://github.com/openclaw/openclaw/issues/138528
- #210044：https://github.com/openclaw/openclaw/pull/210044

## 6. 功能请求与路线图信号

| 需求 | 链接 | 已有 PR/状态 | 路线图判断 |
|---|---|---|---|
| Skill Workshop 超大会话上下文预算/跳过策略 | [#150238](https://github.com/openclaw/openclaw/issues/150238) | `linked-pr-open` | 有 PR 关联，较可能进入后续版本 |
| 每模型 usage logging 与成本追踪 | [#13219](https://github.com/openclaw/openclaw/issues/13219) | `linked-pr-open` | 成本治理诉求强，较可能推进 |
| exec-approvals denylist | [#6615](https://github.com/openclaw/openclaw/issues/6615) | 无 fix PR，需安全审查 | 安全价值高，但短期落地不确定 |
| 文件系统沙箱 `tools.fileAccess` | [#7722](https://github.com/openclaw/openclaw/issues/7722) | 无 fix PR，需安全审查 | 大功能，短期难进补丁版 |
| Cron `--until` / `--max-runs` 与累计运行计数 | [#130247](https://github.com/openclaw/openclaw/issues/130247) | 无 fix PR | 自动化治理刚需，建议排期 |
| Reaction 触发 agent turn | [#17840](https://github.com/openclaw/openclaw/issues/17840) | 无 fix PR | 交互增强，优先级中等 |
| Voice-call 通话语言设置 | [#164965](https://github.com/openclaw/openclaw/issues/164965) | 无 fix PR | 国际化通话场景，非核心稳定性 |
| OAuth token refresh 重试 | [#8673](https://github.com/openclaw/openclaw/issues/8673) | 无 fix PR | 认证韧性，建议与 #210913 一并处理 |
| 外部 API 限流/节流 | [#13615](https://github.com/openclaw/openclaw/issues/13615) | 无 fix PR | 成本与稳定性治理，适合中长期 |
| 凭据防火墙：LLM 不直接看见凭据 | [#18245](https://github.com/openclaw/openclaw/issues/18245) | 安全需求，无 PR | 战略级安全能力，非短期补丁 |
| Control UI 连接服务时匹配已保存 secrets | [#214065](https://github.com/openclaw/openclaw/issues/214065) | P0 feature，`no-new-fix-pr` | 产品决策未定，但用户价值明确 |
| 运行中 skill 移到后台 | [#214437](https://github.com/openclaw/openclaw/pull/214437) | PR OPEN，XL | 有 PR，可能进入近期版本 |
| 恢复独立 Model/Effort 控件 | [#214421](https://github.com/openclaw/openclaw/pull/214421) | PR OPEN，XL，等待作者 | 移动端体验候选 |
| 设置页并列展示本地模型运行时 | [#210387](https://github.com/openclaw/openclaw/pull/210387) | PR OPEN，需 proof | 体验改进，取决于证明补充 |
| 退役内置 Dreaming | [#213579](https://github.com/openclaw/openclaw/pull/213579) | PR OPEN，XL | 产品方向变化，需重点兼容审查 |
| 更新时停止复制数据库校验 | [#214413](https://github.com/openclaw/openclaw/pull/214413) | PR OPEN，XL，多 merge-risk | 与更新可靠性强相关，优先级应较高 |

**信号判断：** 下一版本更可能吸收**已有开放 PR 的更新可靠性、Control UI/移动端、渠道修复、认证小修复**；而 denylist、文件系统沙箱、凭据防火墙等无 PR 的安全大项，短期更可能停留在产品/安全评审阶段。

## 7. 用户反馈摘要

- **数据安全是最大痛点**：WAL 损坏、Write 覆盖、子代理原始输出误发、cron 历史不可回收等均指向“静默数据丢失/消息丢失”。相关链接：[#207162](https://github.com/openclaw/openclaw/issues/207162)、[#40001](https://github.com/openclaw/openclaw/issues/40001)、[#90840](https://github.com/openclaw/openclaw/issues/90840)、[#179698](https://github.com/openclaw/openclaw/issues/179698)。
- **更新体验不稳定**：npm update 停机 19 分钟、Control UI 更新 no-target、Windows Scheduled Task 权限拒绝、安装器在 disabled Gateway 失败后仍打印成功。相关链接：[#181662](https://github.com/openclaw/openclaw/issues/181662)、[#211931](https://github.com/openclaw/openclaw/issues/211931)、[#207674](https://github.com/openclaw/openclaw/issues/207674)、[#214434](https://github.com/openclaw/openclaw/pull/214434)。
- **权限与安全需要更可解释**：审批卡看不到 mount point、缺少 denylist/sandbox、secrets apply 路由错误、配对审批未展示请求权限、OAuth 403。相关链接：[#124306](https://github.com/openclaw/openclaw/issues/124306)、[#6615](https://github.com/openclaw/openclaw/issues/6615)、[#7722](https://github.com/openclaw/openclaw/issues/7722)、[#133296](https://github.com/openclaw/openclaw/issues/133296)、[#214438](https://github.com/openclaw/openclaw/pull/214438)。
- **记忆/上下文治理需求上升**：隔离 MEMORY 编辑不恢复、索引不随 Gateway 启动、搜索慢、超大会话缺上下文预算。相关链接：[#210881](https://github.com/openclaw/openclaw/issues/210881)、[#194164](https://github.com/openclaw/openclaw/issues/194164)、[#182143](https://github.com/openclaw/openclaw/issues/182143)、[#150238](https://github.com/openclaw/openclaw/issues/150238)。
- **Control UI/移动端与渠道细节仍摩擦**：Avatar 破图、effort 滑块鼠标失效、usage cost 不显示、Mattermost 标题用 slug、Discord 队列回复丢链接、Android 重连覆盖新标题。相关链接：[#41201](https://github.com/openclaw/openclaw/issues/41201)、[#214397](https://github.com/openclaw/openclaw/pull/214397)、[#214126](https://github.com/openclaw/openclaw/pull/214126)、[#214052](https://github.com/openclaw/openclaw/pull/214052)、[#214432](https://github.com/openclaw/openclaw/pull/214432)、[#213885](https://github.com/openclaw/openclaw/pull/213885)。
- **正向信号**：模型 fallback 通知泄漏、Feishu emoji、超大会话 SQLite、插件启动扫描、快照回收等长期问题今日关闭，说明积压清理有效；但 P0 未清仍是用户信任的主要风险。

## 8. 待处理积压

### 长期开放的高影响 Issue

| Issue | 创建时间 | 评论 | 为何需关注 |
|---|---|---:|---|
| [#6615](https://github.com/openclaw/openclaw/issues/6615) exec-approvals denylist | 2026-02-01 | 15 | 安全策略基础能力，长期无 fix PR |
| [#7722](https://github.com/openclaw/openclaw/issues/7722) 文件系统沙箱 `tools.fileAccess` | 2026-02-03 | 14 | 安全隔离刚需，需产品/安全评审 |
| [#8673](https://github.com/openclaw/openclaw/issues/8673) OAuth token refresh 重试 | 2026-02-04 | 8 | 与今日 OAuth 403 热点相关，认证韧性不足 |
| [#13615](https://github.com/openclaw/openclaw/issues/13615) 外部 API 限流/节流 | 2026-02-10 | 8 | 成本与稳定性治理长期缺位 |
| [#17840](https://github.com/openclaw/openclaw/issues/17840) reaction 触发 agent turn | 2026-02-16 | 11 | 交互能力诉求，长期未排期 |
| [#18245](https://github.com/openclaw/openclaw/issues/18245) Credential Firewall | 2026-02-16 | 7 | 战略级安全能力，影响浏览器自动化信任 |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) Write 无 append 导致数据丢失 | 2026-03-08 | 19 | P2 但高影响，长期无 fix PR，建议升级优先级 |
| [#41201](https://github.com/openclaw/openclaw/issues/41201) Control UI Avatar 破图 | 2026-03-09 | 16 | 体验回归长期开放 |
| [#90840](https://github.com/openclaw/openclaw/issues/90840) 子代理原始输出误发聊天 | 2026-06-06 | 9 | P1 安全/消息丢失，无 fix PR |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) Secrets apply 路由共享 auth refs | 2026-08-30 | 9 | P1 安全，认证存储边界问题 |
| [#135628](https://github.com/openclaw/openclaw/issues/135628) context-engine outbox 饿死 | 2026-09-01 | 7 | P1 会话状态，影响消息推进 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) 前台 WebChat checkpoint/yield | 2026-09-05 | 15 | 长任务可控性，讨论活跃但无 fix PR |

### 需关注的 PR 积压

- `#210044` 将 `SYSTEM_RUN_DENIED` 附加到即时 exec 拒绝，Closes #138528；OPEN，等待维护者/安全审查。
  链接：https://github.com/openclaw/openclaw/pull/210044
- `#210387` 设置页并列展示本地模型运行时；OPEN，`needs proof`，需补充截图/验证。
  链接：https://github.com/openclaw/openclaw/pull/210387
- `#211836` requesterless global wakes 保留 admitted agent；OPEN，ready for maintainer look。
  链接：https://github.com/openclaw/openclaw/pull/211836
- `#213579` 退役内置 Dreaming，XL 改动，涉及 memory/automation 兼容，需重点审查。
  链接：https://github.com/openclaw/openclaw/pull/213579
- `#214413` 更新检查停止复制整个数据库，XL 且含 automation/compatibility/session-state merge-risk。
  链接：https://github.com/openclaw/openclaw/pull/214413
- `#214421` 恢复 Model/Effort 独立控件，XL，等待作者。
  链接：https://github.com/openclaw/openclaw/pull/214421

**维护建议：** 优先清理 `impact:data-loss` 与 `impact:security` 且长期无 fix PR 的 Issue，尤其是 #40001、#90840、#133296、#6615、#7722；同时推进更新路径相关 PR #214413、#214434 与 P0 更新问题 #211931 的闭环，以降低下一版本发布风险。

---

## 横向生态对比

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正从“功能竞赛”转向“生产可靠性竞赛”：数据完整性、权限可解释、更新不中断、上下文治理成为核心议题。头部项目 OpenClaw 与 Hermes-agent 日更量达到 500 条 Issue/PR 口径，其余项目多为两位数更新，生态呈明显分层。共性技术焦点集中在 SQLite/状态存储、凭据作用域、上下文压缩、MCP/插件兼容、桌面与多 IM 渠道适配。维护吞吐、CI 健康度、安全审查和反馈闭环正成为项目口碑与留存的分水岭。

## 2. 各项目活跃度对比

> 口径：过去 24 小时 GitHub 更新；“Issues/PR”为更新量，非总存量；DeepSeek Harness 未启用 Issues/PR，仅有 Discussions。

| 项目 | Issues 更新（新开/活跃/关闭） | PR 更新（待合并/已合并关闭） | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500（194/306） | 500（242/258） | `v2026.12.4` | **中性偏正面**：吞吐强、有发布，但 P0 数据安全/更新/认证问题未清 |
| **Zeroclaw** | 18（11/7） | 50（33/17） | 无 | **中性**：身份访问主线热，XL/高风险 PR 积压 |
| **PicoClaw** | 5（5/0） | 3（1/2） | 无 | **偏低**：维护连续性争议，安全边界问题 stale |
| **QwenPaw** | 12 新增/活跃 | 22（22/0） | 无 | **偏低 Yellow-Red**：CI 故障、合并归零、2.3.1 存储风险 |
| **Hermes-agent** | 500（437/63） | 500（336/164） | 无 | **高活跃但承压**：Issue 净流入大，桌面/本地模型/桥接问题多 |
| **AstrBot** | 12（6/6） | 46（35/11） | 无 | **中上**：稳定性清理积极，但 PR 评审积压明显 |
| **DeepSeek Harness** | 未启用；Discussions 110 | 未启用 | 无 | **社区热、交付静止**：桌面端 P0/P1 缺陷等待 Release 闭环 |

## 3. OpenClaw 在生态中的定位

**规模与吞吐处于第一梯队。** OpenClaw 今日 Issue/PR 均达到 500 条更新口径，与 Hermes-agent 同处头部；但 OpenClaw 关闭 306 条 Issue、合并/关闭 258 条 PR，均高于 Hermes 的 63/164，说明其 triage 与合并管线更成熟。其他项目多在 5–50 条 PR 更新量级，OpenClaw 的社区规模和维护吞吐明显领先。

**优势在于“平台型运行时”完整度。** OpenClaw 同时覆盖 Gateway、Control UI、多渠道路由、技能/插件、Cron、记忆、权限审批、模型 fallback、SQLite/WAL 状态管理等能力，且是今日样本中唯一有明确新版本发布的项目。其用户已进入生产/长期运行场景，对数据安全、更新可靠性和权限可解释的诉求最强。

**技术路线差异：偏本地优先、网关化、多频道、强审批。** 与 Zeroclaw 的“凭据作用域安全层”、PicoClaw 的“轻量设备/MCP”、QwenPaw 的“Windows 桌面+国内 IM”、AstrBot 的“聊天机器人插件平台”相比，OpenClaw 更像个人 AI 助手的完整运行时和操作台。其风险也来自复杂度：WAL 损坏、Control UI 更新失败、OAuth 403、写工具覆盖等 P0/P1 问题显示平台能力越全，状态与权限边界越难收敛。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与信号 |
|---|---|---|
| **数据完整性与崩溃恢复** | OpenClaw、Zeroclaw、QwenPaw、Hermes、AstrBot、DeepSeek Harness | OpenClaw WAL/B-tree 损坏、Write 无 append；Zeroclaw 长对话 trim 永久删除；QwenPaw transcript 膨胀 30×；Hermes state.db 页损坏；AstrBot FAISS 并发覆盖；DeepSeek 超大会话 OOM 后死循环。核心是“静默丢数据/无法自救”不可接受。 |
| **凭据最小权限与审批可解释** | OpenClaw、Zeroclaw、Hermes、PicoClaw | OpenClaw exec approvals/denylist/secrets/OAuth；Zeroclaw RFC #12422 scoped credentials；Hermes 插件凭据与审批建议；PicoClaw workspace/exec 防护绕过。方向是 scoped grants、write-only secret UI、宿主级 fail-closed。 |
| **上下文压缩与记忆治理** | OpenClaw、Zeroclaw、Hermes、QwenPaw、DeepSeek Harness | OpenClaw Skill Workshop 上下文预算；Hermes doc-chain provenance/compaction；QwenPaw `full_history` 无上限；DeepSeek compaction 阈值模型缺陷。治理从“截断”转向“可追溯、可恢复、按窗口相对配置”。 |
| **更新/安装/CI 可靠性** | OpenClaw、QwenPaw、Hermes、DeepSeek Harness、AstrBot | OpenClaw npm update 停机/Control UI no Git release；QwenPaw CI `startup_failure` 导致 0 合并；Hermes `hermes update` SIGTERM 风暴；DeepSeek 升级迁移竞态；AstrBot macOS CI DNS flaky。发布健康度已成为项目健康度核心指标。 |
| **桌面端与多 IM 平台适配** | OpenClaw、QwenPaw、Hermes、AstrBot、PicoClaw、DeepSeek Harness | Windows/非 ASCII 用户名、QQ 群、WhatsApp、飞书、Telegram、Discord、旧 Android 语音助手等真实场景集中暴露问题。桌面端和国内 IM 是实际主战场，不只是边缘渠道。 |
| **MCP/工具调用/插件生态治理** | OpenClaw、PicoClaw、Hermes、AstrBot、DeepSeek Harness、Zeroclaw | PicoClaw deferred MCP 精确调用；DeepSeek 插件 hoisting 与兼容性检查；AstrBot 插件 hook/多模态；OpenClaw 内联 widget/技能；Zeroclaw 工具 schema 清理。生态进入“兼容性、版本破坏、审批门禁”治理阶段。 |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 平台型个人 AI 助手运行时：多频道、Control UI、技能/Cron、权限审批、记忆/模型治理 | 自托管高级用户、长期运行/生产用户 | Gateway + Control UI + SQLite/WAL + 插件/技能 + 多渠道路由 |
| **Zeroclaw** | 身份访问与 operator-managed 服务凭据作用域 | 安全敏感团队、企业合规场景 | RFC 驱动 secret backend/catalog、scoped grants、SSH/Browser/WebDAV/HTTP 工具安全栈 |
| **PicoClaw** | 轻量设备、语音助手、MCP 工具调用、workspace/exec 防护 | 轻量设备/旧 Android/爱好者 | 轻量 agent + MCP + workspace 限制；当前维护连续性存疑 |
| **QwenPaw** | Windows 桌面、国内 IM（QQ）、Relay 远程访问、Console 交互 | 中文桌面用户、自建实例、群聊场景 | 桌面端 + Console + 多渠道 driver + transcript/history 存储 |
| **Hermes-agent** | Desktop/Web、远程 agent、Proactivity、插件与 doc-chain | 重度个人用户、多机/远程工作流 | Desktop/Web + gateway + state.db + 插件体系 + 审批/压缩架构 |
| **AstrBot** | 多 IM 聊天机器人、插件框架、知识库、多 Provider | 社区/群聊机器人运营者、插件开发者 | WebUI + 插件框架 + FAISS 知识库 + 多 Provider/多平台适配 |
| **DeepSeek Harness** | Harness、桌面端、插件生态、受管会话/合规交付门 | 开发者、插件生态、合规敏感用户 | Desktop/Node host + 插件/沙箱 + compaction；仅通过 Release 交付，无 Issues/PR |

## 6. 社区热度与成熟度

**第一层：头部平台化、快速迭代与质量巩固并存。**  
OpenClaw 与 Hermes-agent 均为 500/500 更新口径。OpenClaw 有发布、有高关闭/合并吞吐，但 P0 未清，属于“高吞吐 + 质量巩固压力大”；Hermes Issue 净流入显著、待合并 PR 336 条，处于“高活跃但积压扩张”状态。

**第二层：专项主线明确、评审成为瓶颈。**  
Zeroclaw 围绕 identity-access RFC 与 scoped credential PR 群推进，方向清晰但 XL/risk:high 积压；AstrBot 今日关闭多条并发/资源泄漏问题，稳定性清理积极，但 35 条 PR 待合并；QwenPaw 在途 PR 有 Relay、Console、渠道修复三条主线，但 CI 故障导致 0 合并，属于“有产出、无落地”。

**第三层：低活跃或维护风险。**  
PicoClaw 仅 5 条 Issue、3 条 PR，且出现“主仓库疑似 unmaintained、活跃 fork”公告，安全边界 Issue 带 stale，成熟度和维护连续性风险最高。

**特殊形态：社区热、交付通道窄。**  
DeepSeek Harness Discussions 110 条更新、头部帖 23 评论，用户调研质量高，但 0 Release、无 Issues/PR，P0/P1 缺陷只能等待版本打包，属于“社区参与健康、交付闭环不足”。

## 7. 值得关注的趋势信号

1. **“可长期运行”比“功能多”更重要。** WAL 损坏、trim 永久删除、transcript 30× 膨胀、state.db 页损坏、会话 OOM 死循环等跨项目出现，说明生产级 agent 的核心竞争力是状态护栏、崩溃隔离、可恢复性和数据迁移安全。

2. **凭据不进入模型上下文正在成为安全共识。** Zeroclaw 的 scoped credentials RFC、OpenClaw 的审批/denylist、Hermes 的插件凭据治理、PicoClaw 的 workspace/exec 绕过，均指向“最小权限 + 宿主级强制 + 可审计”。未来 agent 权限模型会从简单 allow/deny 走向 scoped grants、write-only secret、fail-closed 交付门。

3. **上下文压缩从“性能优化”升级为架构治理。** Hermes doc-chain、DeepSeek compaction 阈值、QwenPaw full_history、OpenClaw 上下文预算表明：压缩策略必须保留 provenance、支持恢复，并按模型窗口相对配置，而不是简单截断或固定 token 阈值。

4. **桌面端、Windows、国内 IM 是真实主战场。** QwenPaw 的 QQ/Windows 连锁故障、Hermes 的 Desktop/WhatsApp/飞书、DeepSeek 的 Windows 启动崩溃、OpenClaw 的 Control UI 体验问题说明：跨平台适配、非 ASCII 路径、日志可观测性直接影响留存。

5. **插件/MCP 生态进入“兼容性治理”阶段。** PicoClaw MCP 精确调用、DeepSeek 插件 hoisting 与兼容性检查工具、AstrBot 插件 hook、OpenClaw 技能/widget 说明生态重点从“能不能扩展”转向“升级是否破坏、权限是否一致、工具 schema 是否可靠”。

6. **维护流程本身就是产品体验。** QwenPaw CI 故障导致 22 条 PR 零合并；AstrBot 35 条 PR 待合并；Hermes 336 条待合并；DeepSeek Discussions-only 缺乏修复状态反馈。对 AI 智能体开发者而言，建设 triage SLA、CI 健康度、安全审查队列和公开修复状态，与写功能同等重要。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报 | 2026-12-07

## 1. 今日速览

- 过去24小时 Issues 更新 **18 条**（活跃/新开 11，关闭 7），PR 更新 **50 条**（待合并 33，已合并/关闭 17），**无新版本发布**，整体活跃度评为 **高**。
- 主线高度集中在 **identity-access / 凭据作用域**：RFC [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) 已有 18 条评论，且大量 scoped credential、SSH、Browser、WebDAV、HTTP 相关 XL PR 在排队，说明该方向是当前架构与安全讨论核心。
- 稳定性方面仍有多个 **S2 开放问题**，包括长对话裁剪导致历史永久丢失 [#11711](https://github.com/zeroclaw-labs/zeroclaw/issues/11711)、工具 schema 清理破坏约束 [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094)、`glob_search` 绝对路径门禁绕过 [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116)（已有修复 PR [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120)）。
- 今日关闭 7 条 Issue，覆盖 WebUI 焦点、内存后端标签、技能空目录、配置迁移、URL 响应体上限、SOP 取消状态、频道工具注册等，维护性修复有实际推进。
- 健康度判断：**社区与开发活跃度高，合并/关闭吞吐中等，但 33 条待合并 PR 与多个 XL/risk:high 项形成 review 积压；发布节奏为空，核心身份访问能力仍待 RFC 决策。**

## 2. 版本发布

无新版本发布（过去24小时 0 个 Release）。暂无需要说明的破坏性变更或迁移事项。

## 3. 项目进展

今日 PR 更新量较高，但样本中仅明确看到 [#12418](https://github.com/zeroclaw-labs/zeroclaw/pull/12418) 标记为 CLOSED：`fix(ssh): keep the Python task helper agent-only`，将 Python task helper 限制为 agent-only，属于 SSH 任务执行面的权限收敛。其余 16 条“已合并/关闭”PR 未在展示样本中逐项列出，故不归因。

Issue 侧今日关闭 7 条，反映以下问题闭环：

- WebUI 重连后轮次结束焦点未恢复：[#12746](https://github.com/zeroclaw-labs/zeroclaw/issues/12746)
- per-agent memory selector 标签歧义与 tooltip 清理：[#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969)
- 技能创建失败留下空目录后永久阻塞同名技能：[#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)
- 无 `schema_version` 的空 channel section 被误读为 broken default alias：[#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943)
- 用户/LLM 控制 URL 的响应体先整包缓冲再限流：[#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045)
- SOP step-budget 耗尽覆盖已接受取消状态：[#10316](https://github.com/zeroclaw-labs/zeroclaw/issues/10316)
- 频道不存在时 channel-routed tools 仍注册并进入审批门禁：[#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649)

**推进评估：** 今日交付以配置、会话、技能、SSH 权限面和安全边界的维护性修复为主；核心 identity-access 大能力仍停留在 RFC 与待合并 PR 阶段。项目向前迈进幅度 **中等偏小**，但积压清理和安全收敛有明确动作。

## 4. 社区热点

> PR 评论数字段未提供，以下 PR 以影响面、`size:XL`、`risk:high` 与主题集中度筛选；Issue 按评论数排序。

| 热点 | 数据与诉求 |
|---|---|
| [RFC #12422 Scoped use of operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | **18 条评论**，今日讨论最活跃。核心诉求：操作者授权 agent 对服务执行任务，但不把底层凭据暴露给模型、聊天、技能文本或通用工具；需要作用域化凭据授权与安全模型变更。该 RFC 正在阻塞 WebUI 凭据管理与扩展 catalog 的推进。 |
| [Feature #12373 Write-only WebUI credential management and scoped secret references](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | **6 条评论**。依赖图明确指出共享基础是 secret backend/catalog、scoped credential grants、tool-permissions UI 及服务端执行契约；更广的 catalog 与消费者处于 paused，等待 RFC #12422。用户诉求是“可管理但不可回显秘密”，且 UI 必须与服务端强制约束一致。 |
| [Bug #11711 长对话裁剪永久删除旧轮次](https://github.com/zeroclaw-labs/zeroclaw/issues/11711) | **5 条评论**，S2。痛点集中在 session store 数据完整性与可恢复性：历史 trim 被持久化重写后，旧轮次从会话存储中永久丢失。 |
| [Feature #7342 Azure OpenAI 基于身份的认证](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | **2 条评论**，accepted + priority:p2。企业 Azure 订阅安全策略禁止 API Key，用户需要 identity-based auth 以符合合规。 |
| [Feature #13088 Telegram topic-only trusted_groups](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) | **2 条评论**。希望 `trusted_groups` 支持 `chat_id:thread_id`，只信任指定 forum topic，其余群内容静默忽略，体现群组权限最小化需求。 |

**重点待审 PR 群：** 凭据/身份访问系列包括 [#12482 外部云 vault provisioning](https://github.com/zeroclaw-labs/zeroclaw/pull/12482)、[#12481 OpenBao scoped catalog credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12481)、[#12659 SSH vault grants](https://github.com/zeroclaw-labs/zeroclaw/pull/12659)、[#12695 WebDAV scoped operations](https://github.com/zeroclaw-labs/zeroclaw/pull/12695)、[#12596 Browser username/password + TOTP scoped access](https://github.com/zeroclaw-labs/zeroclaw/pull/12596)、[#12490 HTTP Authorization Token scoped credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12490)、[#12438 native Rust SSH task broker](https://github.com/zeroclaw-labs/zeroclaw/pull/12438)。这些 PR 与 RFC #12422 强相关，背后是“最小权限、凭据不落模型上下文、可审计”的统一诉求。

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态与修复进展 |
|---|---|---|
| S2 | [#11711 裁剪长对话会永久删除 session store 中的旧轮次](https://github.com/zeroclaw-labs/zeroclaw/issues/11711) | OPEN；数据持久性/数据丢失风险，展示数据中未看到直接 fix PR，建议优先处理。 |
| S2 | [#13094 工具参数 schema 清理会丢弃 `anyOf`/`oneOf` 旁的约束](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) | OPEN；provider 侧 degraded behavior，可能影响工具调用正确性；未看到 fix PR。 |
| S2 | [#13119 channel breadcrumb 记录在首条历史不再是 trim marker 后仍保持 `true`](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) | OPEN；频道历史/会话 trim 状态一致性风险；未看到 fix PR。 |
| S2 | [#13116 `glob_search` 对 `~/…` 与 `C:\…` 模式跳过绝对路径门禁](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) | OPEN；安全门禁绕过风险。已有 fix PR [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) 待合并。 |
| 测试稳定性 | [#12817 Windows locked-swap 测试间歇性 os error 32](https://github.com/zeroclaw-labs/zeroclaw/issues/12817) | OPEN；Windows platform-test runner flaky，影响 CI 信心；未看到 fix PR。 |
| S2 已关闭 | [#12045 用户/LLM 控制 URL 的响应体先整包缓冲再限流](https://github.com/zeroclaw-labs/zeroclaw/issues/12045) | CLOSED；涉及 link_enricher、WeChat、多模态远程图片，已闭环。 |
| 高影响已关闭 | [#10316 SOP step-budget 耗尽可覆盖已接受取消为 Failed](https://github.com/zeroclaw-labs/zeroclaw/issues/10316) | CLOSED；涉及取消状态终态与事件丢失，已闭环。 |
| 其他已关闭 | [#12649 频道不存在时 channel-routed tools 仍注册/审批](https://github.com/zeroclaw-labs/zeroclaw/issues/12649)、[#12746 WebUI 焦点](https://github.com/zeroclaw-labs/zeroclaw/issues/12746)、[#12956 空技能目录](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)、[#12943 空 channel section 配置迁移](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) | CLOSED；多为 S3/配置/UX 修复，显示维护响应较快。 |

## 6. 功能请求与路线图信号

| 需求 | 路线图判断 |
|---|---|
| [#12422 Scoped operator-managed service credentials RFC](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | **最优先路线图信号**。18 条评论且直接阻塞 [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) 与多项 scoped credential PR；若 RFC 通过，下一版本很可能围绕 secret backend/catalog、scoped grants、tool-permissions UI 与服务端 enforcement 落地。 |
| [#12373 Write-only WebUI credential management](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | **等待 RFC #12422**。依赖 secret backend、scoped grants、UI/服务端契约；短期内更可能先落基础层，而非完整 catalog。 |
| [#7342 Azure OpenAI identity-based auth](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | 已 accepted、p2、risk:medium；企业合规需求明确，具备纳入 provider 后续版本的条件，但排期取决于 p2 容量。 |
| [#13088 Telegram topic-only trusted_groups](https://github.com/zeroclaw-labs/zeroclaw/issues/13088) | 范围较小、诉求清晰，较可能作为 channel 权限细化进入后续版本。 |
| [#11891 RFC Inbound A2A streaming and task lifecycle](https://github.com/zeroclaw-labs/zeroclaw/issues/11891) | 架构级 RFC，涉及跨边界契约，周期更长；短期更像设计储备而非下一版本必达。 |
| [#13107 退役 `runtime.kind = "cloudflare"` 并拒绝未知 runtime kind](https://github.com/zeroclaw-labs/zeroclaw/issues/13107) | 配置硬化类改动，范围可控；与“未知值静默 fallback 到 native”的不满意点一致，较可能被接受。 |
| 已闭环信号 | [#12969 内存后端标签澄清](https://github.com/zeroclaw-labs/zeroclaw/issues/12969) 已关闭，说明 per-agent 配置可解释性正在改善。 |

## 7. 用户反馈摘要

- **凭据安全是最大痛点：** 操作者希望 agent 能代表自己调用服务，但凭据不能进入模型上下文、聊天记录、技能文本或通用工具；需要 scoped grants、write-only UI 和服务端强制约束。相关讨论集中在 [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) 与 [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)。
- **数据完整性不容妥协：** 长对话 trim 永久删除旧轮次 [#11711](https://github.com/zeroclaw-labs/zeroclaw/issues/11711) 是典型高敏感反馈，用户场景是长期 gateway 会话与可追溯历史。
- **企业合规场景明确：** Azure 订阅禁止 API Key，需要 identity-based auth [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342)；Telegram 群组需要 topic 级信任而非整群开放 [#13088](https://github.com/zeroclaw-labs/zeroclaw/issues/13088)。
- **配置/技能失败恢复体验仍需打磨：** 空技能目录阻塞同名重试 [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)、空 channel section 被误读为 broken alias [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) 均已关闭，但反映出用户对“失败后不可恢复”和“配置静默误判”的不满。
- **安全门禁与工具行为受关注：** `glob_search` 绝对路径门禁绕过 [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116)、schema 清理破坏约束 [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094)、channel-routed tools 在频道不存在时仍注册 [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) 均属于用户可感知的安全/正确性问题。
- **满意点：** 24 小时内关闭 7 条 Issue，S3/配置/技能/UX 类问题响应较快；**不满意点：** S2 数据丢失与安全门禁问题仍开放，且核心 credential PR 大量待合并，用户可能感知为“方向明确但落地偏慢”。

## 8. 待处理积压

| 类型 | 项目 | 积压情况与建议 |
|---|---|---|
| Issue | [#7342 Azure OpenAI identity-based auth](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | 创建于 2026-06-07，已约 6 个月；accepted、p2、risk:medium，仅 2 条评论。建议明确 owner 与目标版本，避免企业合规需求长期悬空。 |
| Issue | [#11711 长对话裁剪永久删除旧轮次](https://github.com/zeroclaw-labs/zeroclaw/issues/11711) | 创建于 2026-10-13，S2，5 条评论；数据丢失类问题，建议提升优先级并补充恢复/迁移方案。 |
| RFC | [#11891 Inbound A2A streaming and task lifecycle](https://github.com/zeroclaw-labs/zeroclaw/issues/11891) | 创建于 2026-10-20，仅 1 条评论；架构级 RFC，需明确是否进入近期设计评审。 |
| RFC/阻塞项 | [#12422 Scoped operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | 18 条评论，热度高，但同时阻塞 [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) 与多项 credential PR；建议尽快给出 RFC 结论/分阶段落地计划。 |
| Issue | [#12373 Write-only WebUI credential management](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 创建于 2026-11-10，6 条评论；依赖 RFC #12422，当前 paused。需在 RFC 结论后同步恢复。 |
| PR | [#11847 Native Rust XMPP with optional legacy OMEMO](https://github.com/zeroclaw-labs/zeroclaw/pull/11847) | 创建于 2026-10-19，XL、risk:high、needs-maintainer-review；频道协议大特性，review 成本高。 |
| PR | [#11869 Opt-in task-owned SSH transport reuse](https://github.com/zeroclaw-labs/zeroclaw/pull/11869) | 创建于 2026-10-19，XL、risk:high、needs-maintainer-review；与 SSH 安全面相关，需安全评审。 |
| PR | [#12408 WebUI scoped HTTP credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) | 创建于 2026-11-13，risk:high、needs-author-action；属于 credential 主线，依赖 RFC 决策。 |
| PR | [#12438 Native Rust SSH task broker](https://github.com/zeroclaw-labs/zeroclaw/pull/12438) | 创建于 2026-11-14，XL、risk:high；与 #11869/#12659 形成 SSH 任务执行安全栈，需统一架构评审。 |
| PR | [#12322 升级 bundled SQLite 而不豁免 advisory](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) | 创建于 2026-11-09，risk:high、size:S；依赖安全升级，建议优先清理。 |
| PR | [#12459 WebUI browser voice for OIDC sessions](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) | 创建于 2026-11-15，`do-not-merge`、blocked；需作者/维护者明确阻塞原因与解阻条件。 |

**维护者关注建议：** 优先处理 S2 数据丢失与安全门禁类 Issue（#11711、#13116、#13094、#13119），并对 identity-access 主线给出 RFC #12422 的阶段结论；同时为长期开放的 XL/risk:high PR 分配明确 reviewer，避免 credential/SSH/XMPP 多条大 PR 同时堆积。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-07）

> 统计口径：过去24小时 GitHub 更新。PR 数据未细分“已合并”与“已关闭”，下文统一表述为“已合并/关闭”。

## 1. 今日速览

过去24小时 PicoClaw 无新版本发布，Issues 更新 5 条且全部为 OPEN，关闭 0 条；PR 更新 3 条，其中待合并 1 条、已合并/关闭 2 条。社区讨论集中在主仓库维护状态与活跃 fork 公告 [#3417](https://github.com/sipeed/picoclaw/issues/3417)，共 7 条评论，反映维护连续性与项目交接风险。Bug 侧集中出现 workspace、MCP、exec 防护边界相关报告，均未见 fix PR。整体工程合并活跃度偏低，讨论活跃度局部偏高，项目健康度主要风险为维护响应不足与安全边界问题积压。

## 2. 版本发布

过去24小时无新版本发布，暂无破坏性变更与迁移注意事项。

## 3. 项目进展

- [#1543](https://github.com/sipeed/picoclaw/pull/1543) 已合并/关闭：汇总合并旧 PR #1520、#1519、#1518、#1515、#1517，涉及 Launcher Dockerfile、配置文档、Cron 服务、Cron 命令与 Steering 规范。该 PR 创建于 2026-03-14，今日更新关闭，更多体现为历史积压清理。
- [#2810](https://github.com/sipeed/picoclaw/pull/2810) 已合并/关闭：同步 `upstream/main` 约 1095 个提交，并前向移植 6 个 magicform 定制提交，涉及 agent loop 拆分、工具目录重组与 channel 配置迁移。该项目跨度较大，若已合入将显著缩小与上游差异；但当前数据未提供合并细分状态。

整体看，今日进展以积压 PR 关闭和分支同步收尾为主，暂无新版本或明确的新功能合入证据，主线功能推进有限。

## 4. 社区热点

- [#3417](https://github.com/sipeed/picoclaw/issues/3417) [OPEN] Active Fork & Continued Maintenance：7 条评论，为今日讨论最活跃条目。作者 @afjcjsbx 称主仓库疑似缺乏维护，并宣布维护活跃 fork。背后诉求是社区希望项目持续维护、明确治理与交接状态。
- [#3481](https://github.com/sipeed/picoclaw/issues/3481) [OPEN] [stale] 允许对 deferred MCP 工具进行精确名称调用：2 条评论。用户以旧 Android 手机语音助手为场景，说明 deferred MCP schema 管理与工具调用路由冲突。
- [#3487](https://github.com/sipeed/picoclaw/issues/3487) [OPEN] WhatsApp Business Cloud API 官方通道：今日新开，暂无评论，但属于明确的商业通道需求。
- [#3480](https://github.com/sipeed/picoclaw/issues/3480)、[#3479](https://github.com/sipeed/picoclaw/issues/3479) 各有 1 条评论，均涉及安全边界与实际防护不一致，虽讨论量不高但风险等级较高。

## 5. Bug 与稳定性

按严重程度排列，今日报告的问题均未见 fix PR：

1. **高：安全防护绕过面较大**  
   [#3480](https://github.com/sipeed/picoclaw/issues/3480) [OPEN] [stale]：指出 workspace 限制未覆盖 MCP 工具，子进程隔离未覆盖 `edit_file` / `append_file`，exec deny patterns 在命令词被引用后可绕过。属于文档承诺与实际防护不一致，可能影响沙箱与权限边界。无 fix PR。
2. **高：workspace/path 检查可被绕过**  
   [#3479](https://github.com/sipeed/picoclaw/issues/3479) [OPEN] [stale]：指出在 `restrict_to_workspace: true` 下，可通过 allow-path 同级路径、符号链接目录、shell 执行前替换、`.git` 指针等方式离开 workspace。涉及路径隔离与文件访问安全。无 fix PR。
3. **中：deferred MCP 精确名称调用可用性问题**  
   [#3481](https://github.com/sipeed/picoclaw/issues/3481) [OPEN] [stale]：模型发出正确 MCP 工具名时仍未被接受，影响语音助手等实时场景。更偏功能可靠性问题，无 fix PR。

今日无崩溃或回归类明确报告，但安全边界类 Issue 连续出现且带 stale 标签，建议优先分级处理。

## 6. 功能请求与路线图信号

- [#3487](https://github.com/sipeed/picoclaw/issues/3487) WhatsApp Business Cloud API 官方通道：现有 `whatsapp` WebSocket bridge 与 `whatsapp_native` 均非 Meta 官方 Cloud API，商业场景受限。该需求涉及新 channel、认证与合规，周期预计较长。
- [#3481](https://github.com/sipeed/picoclaw/issues/3481) deferred MCP 工具精确名称调用：与 MCP 工具路由及 #3480 的 MCP 防护问题相关，可能需要统一设计调用与权限模型。
- [#3471](https://github.com/sipeed/picoclaw/pull/3471) [OPEN] [stale] 新增 LLMTR OpenAI-compatible provider：属于 provider 适配层扩展，若维护恢复，合入成本相对较低，但当前仍待合并。

结合当前无新版本、无 fix PR、维护状态存在争议，短期内路线图信号不明确；若主线恢复响应，provider 扩展与 MCP 调用修复更可能先行，WhatsApp 官方通道需更长排期。

## 7. 用户反馈摘要

- **维护连续性担忧**：[#3417](https://github.com/sipeed/picoclaw/issues/3417) 中用户认为主仓库疑似 unmaintained，但社区仍有显著兴趣与需求，因而建立活跃 fork。这是今日最强的项目治理信号。
- **真实使用场景**：[#3481](https://github.com/sipeed/picoclaw/issues/3481) 用户将 PicoClaw v0.3.1 用于旧 Android 手机语音助手，通过 deferred MCP 控制电视等设备，痛点是精确工具名调用不被接受。
- **商业通道缺口**：[#3487](https://github.com/sipeed/picoclaw/issues/3487) 用户希望接入 Meta 官方 WhatsApp Business Cloud API，现有非官方通道无法满足业务需求。
- **安全预期落差**：[#3480](https://github.com/sipeed/picoclaw/issues/3480)、[#3479](https://github.com/sipeed/picoclaw/issues/3479) 反映用户按文档预期使用 workspace 限制与 exec 防护，但发现不同路径防护强度不一致，影响信任度。

## 8. 待处理积压

- [#3417](https://github.com/sipeed/picoclaw/issues/3417)：自 2026-10-06 创建，持续约两个月，7 条评论，涉及维护权与活跃 fork。建议维护者明确项目状态、交接计划或官方回应。
- [#3471](https://github.com/sipeed/picoclaw/pull/3471)：自 2026-11-14 起待合并并带 stale，新增 LLMTR provider。建议明确 provider 准入标准与合并/关闭结论。
- [#3480](https://github.com/sipeed/picoclaw/issues/3480)、[#3479](https://github.com/sipeed/picoclaw/issues/3479)、[#3481](https://github.com/sipeed/picoclaw/issues/3481)：均自 2026-11-29 起带 stale，其中前两者为高相关安全边界问题。建议优先 triage，至少给出复现确认、风险分级与修复计划。
- [#3487](https://github.com/sipeed/picoclaw/issues/3487)：今日新开，尚无评论，建议尽快标记需求类型并评估官方 WhatsApp 通道的路线图归属。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报
**日期：2026-12-07** ｜ 数据窗口：过去 24 小时 ｜ 数据源：GitHub Issues / PRs / Releases

---

## 1. 今日速览

1. **合并吞吐归零**：过去 24 小时 22 条 PR 全部处于待合并状态，**0 条合并/关闭**，而同期新增/活跃 Issue 12 条——队列单向累积，是本日最需关注的健康度信号。
2. **CI 基础设施疑似是瓶颈**：#9095 报告自 2026-12-02 起**所有 `pull_request_target` 工作流以 `startup_failure` 启动、0 job 运行**，分支保护无法获得 check run。这与今日"PR 无一合并"在时间上高度吻合，建议优先排查。
3. **2.3.1-beta.2 的存储迁移存在高风险问题**：#9061（transcript 存储膨胀约 30×，单会话 5.7 GB）与 #9086（`full_history=true` 无上限拖垮后端）同属新版历史存储/上下文路径，构成 **2.3.1 正式版发布的潜在阻断项**。
4. **Windows 桌面端渠道层集中暴露问题**：@leemwood 单日提交 5 条 Bug（#9098–#9102），全部指向 `2.3.0.post1` Windows 桌面版的渠道投递、热重载、插件日志与文件发送，呈明显的**同一子系统连锁故障**特征。
5. **净健康度评估：偏低（Yellow-Red）**。缺陷进量高、合并为零、CI 不可用三者叠加；但社区仍有 22 条在途 PR 与活跃的外部贡献者，说明生态参与度未衰减，问题集中在流程与回归质量而非参与意愿。

---

## 2. 版本发布

**过去 24 小时无新版本发布（0 个）**，Releases 页面为空。

补充观察：当前社区反馈主要围绕两个版本基线——`2.3.0.post1`（Windows 桌面渠道类问题）与 `2.3.1-beta.2`（历史存储类问题）。鉴于 #9061 / #9086 尚未有 fix PR，**建议在 2.3.1 正式发布前评估是否将其列为阻断项**。

---

## 3. 项目进展

**今日合并/关闭：0 条 PR。** 无功能落地。

不过在途工作呈现出清晰的三条推进主线，可作为下一批合并的候选：

| 主线 | 代表 PR | 状态 | 说明 |
|---|---|---|---|
| 远程访问 / Relay 稳定性 | [#9105](https://github.com/agentscope-ai/QwenPaw/pull/9105)、[#9065](https://github.com/agentscope-ai/QwenPaw/pull/9065) | OPEN | #9105 让本地节点走 WebSocket 代理并改善 Console 的重连可观测性；#9065 对 401/403/404 改为 30s 重试、修复 `NO_PROXY` 中带括号 IPv6 的规范化。两条互补，合并后能显著降低"节点显示离线"的误报。 |
| Console 交互一致性 | [#9104](https://github.com/agentscope-ai/QwenPaw/pull/9104)、[#9092](https://github.com/agentscope-ai/QwenPaw/pull/9092)、[#9093](https://github.com/agentscope-ai/QwenPaw/pull/9093) | OPEN | #9104 引入 UI 贡献规范 + 图标自动化门禁，属工程治理类改动，长期收益大于短期；#9092/#9093 为工具卡齿轮按钮尺寸与侧栏按钮样式的细节收敛。 |
| 渠道与配置正确性 | [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)、[#9094](https://github.com/agentscope-ai/QwenPaw/pull/9094) | OPEN | #9022 让飞书忽略 `@all` 广播并恢复配置重载；#9094 直接对应 #8969 的热重载失败（drain 无路径的 history store）。 |

**净推进评估**：本日项目在**代码产出维度为零**，但在**待合并库存维度为 +22**。若 CI 恢复，#9094 / #9097 / #9090 / #9089 四条均为"小改动 + 明确修复 issue"的低风险候选，可在一次维护者窗口内批量消化。

---

## 4. 社区热点

按评论数排序（本日讨论密度整体偏低，多数 Issue 仅 1 条评论，无 👍 反应）：

| 排名 | 条目 | 评论 | 链接 |
|---|---|---|---|
| 1 | #9061 Transcript store 膨胀 30×，203 MB → 6.0 GB | 3 | [链接](https://github.com/agentscope-ai/QwenPaw/issues/9061) |
| 2 | #9103 Console 截断含宽表格的助手消息（已关闭） | 2 | [链接](https://github.com/agentscope-ai/QwenPaw/issues/9103) |
| 3 | #9077 `usage` 字段为 null 时 `ValidationError` 中断整个模型轮次 | 2 | [链接](https://github.com/agentscope-ai/QwenPaw/issues/9077) |
| 4 | #8969 渠道配置保存后默认 Scroll 工作区不热重载 | 2 | [链接](https://github.com/agentscope-ai/QwenPaw/issues/8969) |

**诉求分析：**

- **#9061 是今日最具战略意义的一条**。用户给出了完整的迁移前后对比表（legacy `history.db` 203 MB / `user_version=1` vs `transcripts/` 12 个 per-chat DB），属于高质量可复现报告。背后诉求不只是"占磁盘"，而是**长期实例升级路径的信任问题**：per-chat 拆库的设计在迁移时缺乏体积守恒校验，30× 膨胀意味着小规模部署也可能触发磁盘耗尽，且单会话 5.7 GB 会直接拖垮查询与备份。
- **#9077 反映 provider 适配层的字段容错不足**。`agent2api:deepseek-web` 等第三方/自建网关返回 null usage 是常态，而 QwenPaw 将其当作硬约束校验，导致"连 `你好` 都发不出去"——这是**兼容性回归**，影响面大于单条 issue 的表面严重性。
- **#8969 与今日 PR #9094 形成闭环**，是社区热点中响应效率最好的一组（issue 提出 → 修复 PR 就位），可作为维护者处理其他 issue 的范式参考。

---

## 5. Bug 与稳定性

按严重程度排列（P0 最高）。**Fix PR 一栏为"无"者，目前尚无对应修复代码。**

### P0 — 阻断级

| Issue | 问题 | Fix PR |
|---|---|---|
| [#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | **所有 `pull_request_target` 工作流自 2026-12-02 17:10 UTC 起 `startup_failure`、0 job，不产生 check run**，分支保护失效。已在 fork PR head 上复现。 | 无 |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | **历史存储膨胀约 30×**：203 MB legacy `history.db` → 6.0 GB per-chat DB，单会话 5.7 GB。磁盘耗尽与查询性能双重风险。 | 无 |
| [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) | `full_history=true` 无上限，拖垮后端，且大型 QQ 绑定会话**无法通过 `/new` 自愈**。已确认受影响代码在上游 main（`09b2bb7`）仍存在。 | 无 |

### P1 — 严重功能失效

| Issue | 问题 | Fix PR |
|---|---|---|
| [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) | 渠道投递层任何错误（`CHANNEL_NOT_CONNECTED` / `MEDIA_FILE_NOT_FOUND`）会**取消整个 agent turn，已生成的回答丢失**，用户看到机器人中途失联。 | 无 |
| [#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099) | 修改 `agent.json` 触发的 graceful reload 失败（`SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT`），新配置不生效，必须重启。 | 部分相关：[#9094](https://github.com/agentscope-ai/QwenPaw/pull/9094)（drain 路径） |
| [#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101) | QQ 渠道 `require_mention=true` 时**群消息静默全丢**：插件不设置 `bot_mentioned`，且 `GROUP_MESSAGE_CREATE` 未支持。静默失败最难排查。 | 无 |
| [#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) | Windows 上 `send_file_to_user` 失效：`\\?\` 前缀被破坏为 `/?/`，且传入的是暂存目录而非文件；**错误被当作成功回报给模型**，随后终止轮次。 | 无 |
| [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | `usage` 字段为 null 时 `ModelCallEndEvent` 校验失败，经 `agent2api` 的所有轮次 100% 失败。 | 无 |

### P2 — 可用性 / 可观测性

| Issue | 问题 | Fix PR |
|---|---|---|
| [#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102) | `runner_process` 插件 worker **日志不可用**，stderr 中非 ASCII 文本乱码，导致 QQ 群问题耗费数小时定位。 | 无 |
| [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) | 渠道配置保存返回 HTTP 200 但 Scroll 工作区仍跑旧配置（`#8532` 引入的回归）。 | [#9094](https://github.com/agentscope-ai/QwenPaw/pull/9094) |
| [#9096](https://github.com/agentscope-ai/QwenPaw/issues/9096) | **回归**：favicon 运行中指示器被 #8829 移除，v2.3.0.post1 曾可用。 | [#9097](https://github.com/agentscope-ai/QwenPaw/pull/9097) |
| [#9103](https://github.com/agentscope-ai/QwenPaw/issues/9103) | **已关闭**：含宽 markdown 表格的消息右侧被裁切（table override 丢失 `display:block`，`overflow-x` 不生效），同消息的普通段落也被截断。 | — |

**稳定性小结**：12 条活跃 Bug 中，**仅 2 条有对应 fix PR**（修复率约 17%），且 P0 三条全部无修复。`2.3.0.post1` Windows 桌面渠道层与 `2.3.1-beta.2` 历史存储层是两个独立的问题簇，建议分别指派负责人。

---

## 6. 功能请求与路线图信号

本日仅 1 条明确的功能请求：

- **[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)［enhancement］定时任务「目标会话 ID」下拉显示对话名称，并让会话 ID 可查看、可复制**
  - 痛点具体且真实：下拉里只有裸 UUID，用户无法分辨；而聊天列表右键「复制对话 ID」复制的却是对话条目 `id` 而非真正的 `session_id`，形成**语义混淆 + 不可用**的双重问题。
  - 涉及 Core/Backend + Console 两端，改动量中等。
  - **纳入下一版本的可能性：中高**。理由：属纯增量 UX 改进，无破坏性；且与 Console 侧正在推进的交互一致化工作（#9104 贡献规范、#9093 导航样式）方向一致。但目前**无对应 PR**，需要一个同时动 `session_id` 暴露接口和前端下拉的提交。

**间接的路线图信号**（由在途 PR 反推）：

- **离线/私有化部署**：[#8328](https://github.com/agentscope-ai/QwenPaw/pull/8328) 新增 `deploy/Dockerfile.offline`，把 Office/PDF 工具链烘进镜像，默认镜像保持精简。这是企业内网场景的明确需求。
- **自定义网关兼容**：[#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061) 允许自定义网关声明 OpenAI prompt cache 参数，与 #9077 同属"非官方 provider 适配"痛点，两者叠加说明**第三方网关已成为重要的真实使用路径**。
- **CJK 场景打磨**：[#8133](https://github.com/agentscope-ai/QwenPaw/pull/8133) 修复中文标点包裹的 `**强调**` 无法解析（CommonMark 的 flanking 规则），说明中文用户占比与实际渲染质量已成为可感知的体验指标。

---

## 7. 用户反馈摘要

从 Issues 正文与评论中提炼：

**典型使用场景**
1. **长期运行的自建实例升级**（#9061）：用户有 8 张表、`user_version=1` 的 legacy `history.db`，说明存在一批"跑了一年以上的老部署"，其升级体验直接决定留存。
2. **Windows 桌面版 + 国内 IM 渠道**（#9098–#9102、#9101）：QQ 群是主要落地场景之一，`require_mention=true` 是自然配置，因此"静默丢消息"的伤害被放大。
3. **第三方/自建模型网关**（#9077）：`agent2api:deepseek-web` 这类路径被真实用于生产，用户期望的是"宽容解析"而非严格 schema。
4. **多 Agent 工作区 + 定时任务**（#9085）：已经进入"多个 Agent、多个会话、按计划触发"的复杂编排阶段，UI 的信息密度开始成为瓶颈。

**不满意的地方（按强度）**
- **静默失败**：#9101（消息静默丢弃）、#9100（错误被当成功回报给模型）——用户对"没有报错但也没生效"的容忍度最低。
- **状态不可观测**：#9102 日志乱码、"诊断一个 QQ 群问题花了几小时"；#9099 reload 失败无明确指引；#9105 描述的 Console 把"等待重连"呈现为"离线"。
- **一次错误毁掉整个结果**：#9098 中投递失败导致整轮回答丢失，用户明确表达"机器人中途停下"的挫败感。
- **回归**：#9096 明确指出"该功能在 v2.3.0.post1 还可用的"——用户对已交付能力被回退的敏感度很高。

**满意/正向信号**
- 高质量报告者（如 @leemwood）愿意为每条 Bug 写清版本、路径、复现链路甚至相关 issue 编号，说明核心用户群体技术能力强、仍愿意投入时间做贡献。
- #8969 从提出到 PR #9094 就位，体现了社区自修复的良性循环。

---

## 8. 待处理积压

以下条目停留时间较长，建议维护者优先给出"接收 / 拒绝 / 需要信息"的明确结论，避免贡献者流失。

### 长期未合并的 PR

| PR | 作者 | 创建 | 已等待 | 主题 |
|---|---|---|---|---|
| [#7066](https://github.com/agentscope-ai/QwenPaw/pull/7066) | @suantea | 2026-08-16 | **约 113 天** | `fix(drivers)`：为 OAuth2 auth-code provider 持久化轮换后的 `refresh_token`（修 #7053）。首次贡献者，标记 Under Review。**这是积压中最久的一条，且属功能性缺陷修复，建议优先裁决。** |
| [#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061) | @RerankerGuo | 2026-09-30 | 约 68 天 | `feat(providers)`：自定义网关声明 OpenAI prompt cache 参数（修 #8058）。 |
| [#8133](https://github.com/agentscope-ai/QwenPaw/pull/8133) | @BeiMu-new | 2026-10-08 | 约 60 天 | `fix(console)`：修复 CJK 强调边界解析。标记 `size/XL`，可能是评审成本高的原因；建议拆分。 |
| [#8328](https://github.com/agentscope-ai/QwenPaw/pull/8328) | @Ligandlly | 2026-10-19 | 约 49 天 | `feat(deploy)`：离线镜像变体。首次贡献者。 |
| [#8434](https://github.com/agentscope-ai/QwenPaw/pull/8434) | @suantea | 2026-10-26 | 约 42 天 | `feat(console)`：Models 页 Quick Add Model 按钮（修 #4036）。 |

> 注：@suantea 一人贡献了积压 Top 5 中的 2 条（#7066、#8434），均为首次贡献者作品。**长期无响应是首次贡献者流失的最主要原因**，建议给出明确 SLA 或至少一次状态回复。

### 长期未解决的 Issue

| Issue | 创建 | 已等待 | 说明 |
|---|---|---|---|
| [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) | 2026-11-28 | 约 9 天 | 已有 PR #9094 对应，等待评审即可闭环，成本最低。 |
| [#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | 2026-12-06 | 1 天 | 虽创建时间短，但**故障自 12-02 已持续 5 天**，属实质长期积压，且可能是今日 0 合并的根因。 |

### 给维护者的三条建议（按 ROI 排序）

1. **先修 #9095（CI）**。它是唯一能同时解释"22 条 PR 待合并 / 0 合并"的结构性原因。恢复 check run 后，队列才有消化可能。
2. **批量合入 4 条低风险修复**：#9094（→#8969）、#9097（→#9096）、#9089（→#9075）、#9090（→#9071）。均为小改动 + 明确 issue 闭环，可快速提振贡献者信心。
3. **对 #9061 / #9086 / #9098 三条无 fix 的高危问题给出公开结论**（是否阻断 2.3.1），让下游部署者能做出升级决策。

---

*本报告基于 2026-12-07 抓取的 GitHub 公开数据生成。PR 评论数在原始数据中未提供，故社区热度分析以 Issue 评论数为主要依据。*

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报  
**日期：2026-12-07** ｜ 数据窗口：过去 24 小时

---

## 1. 今日速览

- 过去 24 小时 Issues 更新 **500 条**（新开/活跃 437，关闭 63，关闭率约 **12.6%**），PR 更新 **500 条**（待合并 336，已合并/关闭 164，处理率约 **32.8%**），无新版本发布。
- 项目保持**高活跃度**，但 Issue 净流入显著大于关闭量，待处理积压继续扩大；PR 侧有约三分之一被处理，维护吞吐尚可。
- 讨论热度集中在三条主线：**上下文压缩与持久化文档链 RFC**、**桌面端“仅前端”安装**、**主动性（Proactivity）能力**。
- 维护者 `@teknium1` 当日集中提交多个 Desktop/Web 修复 PR，表明桌面体验与 Web 连接稳定性是当前迭代重点。
- 稳定性风险主要集中在**本地模型上下文配置、即时通讯平台桥接、更新流程、state.db 一致性**四类。

---

## 2. 版本发布

今日无新版本发布（0 个），亦无最新 Release 记录。以下进入项目进展与问题跟踪。

---

## 3. 项目进展

### 今日关闭/合并的重要事项

| 事项 | 类型 | 推进内容 |
|---|---|---|
| [#150165](https://github.com/NousResearch/hermes-agent/pull/150165) | PR（已关闭） | 修复 REST 历史路由在 context reset 后读取“已结束父会话”的问题，Desktop 不再返回更旧、更短的转录。对应后端半边 #119819。 |
| [#141208](https://github.com/NousResearch/hermes-agent/issues/141208) | Issue（已关闭） | 修复 `hermes send` 在网关外启动第二个 Matrix E2EE 客户端、污染同一 `crypto.db` 导致 key share 无法解密的问题。 |
| [#147720](https://github.com/NousResearch/hermes-agent/issues/147720) | Issue（已关闭） | 修复 profile-route 子代理继承父级完整工具集的安全问题；目标 profile 关闭 terminal 后不再能执行 shell。 |
| [#147196](https://github.com/NousResearch/hermes-agent/issues/147196) | Issue（已关闭） | 修复 `_parse_session_key` 对 Slack scoped key 的解析错误（`chat_type` 被误读为 scope id）。 |
| [#163649](https://github.com/NousResearch/hermes-agent/issues/163649) | Issue（已关闭） | Desktop E2E 用例从 classic shell 选择器迁移到默认 Portal shell，恢复测试覆盖。 |

### 今日新提交的重要 PR（部分）

- **桌面/Web 稳定性**：[#165280](https://github.com/NousResearch/hermes-agent/pull/165280) 滚动与长回复布局修复；[#165283](https://github.com/NousResearch/hermes-agent/pull/165283) WebSocket 连续两次 pong 丢失才判定断线；[#165284](https://github.com/NousResearch/hermes-agent/pull/165284) 卡住请求的存活探测，缩短 45 秒盲等；[#165285](https://github.com/NousResearch/hermes-agent/pull/165285) 会话列表/聚合读取支持 ETag/304；[#165281](https://github.com/NousResearch/hermes-agent/pull/165281) Linux 平铺合成器下窗口尺寸适配。
- **安装与常驻**：[#165216](https://github.com/NousResearch/hermes-agent/pull/165216) 安装器与 Desktop 首次运行默认安装“登录后常驻”的 gateway 服务，解决重启后移动端/机器人/定时任务失联。
- **安全与审批**：[#159303](https://github.com/NousResearch/hermes-agent/pull/159303) `browser_exec` 的 `code` 纳入与 `execute_code` 相同的审批门；[#159307](https://github.com/NousResearch/hermes-agent/pull/159307) `hermes approvals suggest` 仅建议已审核 glob，避免把 force push、reverse shell、`hermes update` 等危险类别永久放行。
- **数据修复与性能**：[#141949](https://github.com/NousResearch/hermes-agent/pull/141949) state.db 基表页损坏时以 `sqlite3 .recover` 作为最后修复策略；[#141943](https://github.com/NousResearch/hermes-agent/pull/141943) 配置未变更时复用严格解析结果；[#148811](https://github.com/NousResearch/hermes-agent/pull/148811) skills 遥测文件部分行损坏时保留有效记录。

**整体判断**：项目在“桌面/Web 连接健壮性”和“安全审批”两个方向推进明显；但核心架构议题（doc-chain）仍停留在 RFC 讨论，尚未进入实现阶段。

---

## 4. 社区热点

### ① [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) — 141 条评论（今日最高）
**RFC: THE DOC-CHAIN SUBSTRATE'S NETWORK — the read, the governance, the compaction**  
标签：`type/security`、`comp/agent`、`comp/tools`、`tool/file`、`tool/memory`、`P4`、`area/compression`  
诉求：让持久化记录在会话压缩后仍保留来源（provenance），代理可重新读取而非让用户重复输入；同时讨论读取、治理与压缩三者关系。  
分析：141 条评论说明这是**架构级长期辩论**，但 P4 优先级与“needs-decision 缺失”意味着短期难落地。社区担心压缩策略与记忆治理耦合过深，需要明确的决策人和里程碑，否则讨论会持续消耗维护带宽。

### ② [#38519](https://github.com/NousResearch/hermes-agent/issues/38519) — 27 条评论，40 👍（今日最高点赞）
**Hermes Desktop 仅安装前端，直连远程 agent**  
诉求：Windows 上只装前端，立即配置远程连接，不在本机安装 agent。  
分析：这是**远程开发/多机协作**场景的强需求，已开放约 6 个月，40 个赞表明共识明确。当前 PR 侧仅有 [#165216](https://github.com/NousResearch/hermes-agent/pull/165216)（默认常驻 gateway）部分改善安装体验，并未直接实现“纯前端安装”，建议拆出独立里程碑。

### ③ [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) — 18 条评论
**Canary `canary.20261206T064525Z-v0.23.6` 红测（8 个 job 失败）**  
分析：该 Issue 由 `stable-release.yml` 的 `track-canary-red` 自动重写，是发布健康度的直接信号。连续红测会阻塞 stable 发布节奏，需优先定位 8 个失败 job 的共性原因。

### ④ [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) — 15 条评论
**Proactivity in Hermes**（作者 `@teknium1`，维护者本人）  
诉求：用户提到航班、预约、截止日期、待回复事项时，Hermes 自动创建任务，并以卡片形式先审批。  
分析：维护者亲自提案，属于**明确的路线图信号**；与 [#148065](https://github.com/NousResearch/hermes-agent/issues/148065)（`inject_message(origin=...)` 打开会话）形成能力拼图。

### ⑤ 其他高互动
- [#158941](https://github.com/NousResearch/hermes-agent/issues/158941)（13 条）：Linux AMD APU iGPU 预算按全系统内存计算，导致 `ErrorDeviceLost`。
- [#43900](https://github.com/NousResearch/hermes-agent/issues/43900)（12 条）：Ollama 本地模型被静默限制在 4096 token。
- [#73700](https://github.com/NousResearch/hermes-agent/issues/73700)（12 条）：WhatsApp Baileys 桥接 HTTP 405，配对失败。
- [#106919](https://github.com/NousResearch/hermes-agent/issues/106919)（11 条，4 👍）：无人值守记忆合并的显式 opt-in。

---

## 5. Bug 与稳定性

> 说明：以下严重程度依据标签中的 `P2`/`P3` 及影响面排序；“Fix PR”列仅基于今日可见 PR 列表，未出现的记为“未见”。

| 严重度 | Issue | 问题 | 影响 | Fix PR |
|---|---|---|---|---|
| **P2 / 发布阻塞** | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | Canary 红测 8 个 job 失败 | 阻塞 stable 发布 | 未见 |
| **P2 / 高** | [#139922](https://github.com/NousResearch/hermes-agent/issues/139922) | 更新后所有 agent 型 cron job 100% 失败：`InvalidStatus` WebSocket HTTP 500 | 定时任务全面不可用 | 未见 |
| **P2 / 高** | [#144495](https://github.com/NousResearch/hermes-agent/issues/144495) | 网关 `managed_worker` 启动的后台终端未进入 systemd scope，`MemoryHigh` 节流拖死网关事件循环 | 全 profile 的 `worker_receipt_timeout` | 未见 |
| **P2 / 高** | [#161191](https://github.com/NousResearch/hermes-agent/issues/161191) | `hermes update` 在脏源码 checkout 上永不完成，反复 `update_paused` + SIGTERM 风暴 | 更新流程卡死、网关被反复中断 | 未见 |
| **P2 / 高** | [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) | AMD APU iGPU 预算用全系统 RAM，1.87 倍高估，加载即 `ErrorDeviceLost` | 本地模型无法启动 | 未见 |
| **P2 / 中高** | [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) | Ollama `num_ctx` 读取但未实际应用，静默 4096 上限 | 长上下文任务截断/乱答 | 未见 |
| **P2 / 中高** | [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) | WhatsApp 桥接 HTTP 405，`fetchLatestBaileysVersion()` 版本过期 | 配对/收消息失败 | 未见 |
| **P2 / 中** | [#152603](https://github.com/NousResearch/hermes-agent/issues/152603) | state.db 中断/被取代的 turn 出现 `active=0` 且 `display_order` 回退 | 近期消息从转录消失、乱序 | 未见 |
| **P2 / 中** | [#150614](https://github.com/NousResearch/hermes-agent/issues/150614) | 网关恢复 `session_reset` 续会话时绑定到父 `chat_id` | 用户新消息“消失” | 未见 |
| **P2 / 中** | [#149057](https://github.com/NousResearch/hermes-agent/issues/149057) | `context_compression_timeout` 自动重置后链路校验失败 | 长会话 bot 聊天被“搁浅” | 未见 |
| **P2 / 中** | [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) | Kanban review lane 强制加载 `sdlc-review`，profile 技能根缺失时预模型崩溃 | review 队列不可用 | 未见 |
| **P2 / 中** | [#137365](https://github.com/NousResearch/hermes-agent/issues/137365) | 异步 aux client 缓存被另一事件循环强制关闭 | vision 调用 `Connection error` | 未见 |
| **P2 / 中** | [#133577](https://github.com/NousResearch/hermes-agent/issues/133577) | `secure_parent_dir()` 硬编码 0700，忽略 `HERMES_HOME_MODE` | 凭据写入后权限回归 | 未见 |
| **P2 / 中** | [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) | `.muse-plugin` 未被跳过，`superpowers` 插件持续告警 | 插件发现噪声/兼容性 | 未见 |
| **P3 / 低中** | [#150838](https://github.com/NousResearch/hermes-agent/issues/150838) | `state_meta` 每个会话存一份完整 profile config | state.db 膨胀 | 未见 |
| **P3 / 低中** | [#72269](https://github.com/NousResearch/hermes-agent/issues/72269) | 自我改进 review 把未解决失败写成“已验证”技能 | 技能库污染 | 未见 |
| **P2 / 平台** | [#81169](https://github.com/NousResearch/hermes-agent/issues/81169) | 飞书话题群 `thread_id` 投递 `99992402`，无回退 | cron 消息丢失 | 未见 |

**已有修复 PR 的相关领域**：state.db 撕裂页修复 [#141949](https://github.com/NousResearch/hermes-agent/pull/141949)、配置解析缓存 [#141943](https://github.com/NousResearch/hermes-agent/pull/141943)、Web 连接探测 [#165283](https://github.com/NousResearch/hermes-agent/pull/165283)/[#165284](https://github.com/NousResearch/hermes-agent/pull/165284)。但上述 P2 主体问题尚未看到直接 fix PR。

---

## 6. 功能请求与路线图信号

| 需求 | Issue/PR | 信号强度 | 判断 |
|---|---|---|---|
| 桌面端仅前端安装 | [#38519](https://github.com/NousResearch/hermes-agent/issues/38519)（27 评论，40 👍） | 高 | 需求明确、跨平台安装痛点强，但尚无直接 PR；[#165216](https://github.com/NousResearch/hermes-agent/pull/165216) 仅改善常驻服务，建议单独立项。 |
| 主动性任务创建 | [#158538](https://github.com/NousResearch/hermes-agent/issues/158538)（维护者提案） | 高 | 与 [#148065](https://github.com/NousResearch/hermes-agent/issues/148065) 的 `inject_message(origin=...)` 互补，具备进入下一版本的路线图条件。 |
| 记忆合并显式 opt-in | [#106919](https://github.com/NousResearch/hermes-agent/issues/106919)（11 评论，4 👍） | 中 | 涉及默认行为与审批门，预计需设计决策后再实现。 |
| 插件凭据统一走 Hermes | [#137924](https://github.com/NousResearch/hermes-agent/issues/137924)（catalog rule 11） | 中 | 与安全治理方向一致，可能随插件目录规范推进。 |
| TUI 图片附件管理 | [#165276](https://github.com/NousResearch/hermes-agent/pull/165276) | 高（已有 PR） | 功能完整、范围可控，较可能近期合并。 |
| 会话活动只读模型 | [#88701](https://github.com/NousResearch/hermes-agent/pull/88701) | 中 | 已开放约 4 个月，涉及 API/OpenAPI 与 Dashboard，需维护者 review 推进。 |
| Linux 平铺窗口适配 | [#165281](https://github.com/NousResearch/hermes-agent/pull/165281) | 高（已有 PR） | 修复明确，合并概率高。 |

---

## 7. 用户反馈摘要

**真实痛点**

1. **本地模型用户受挫明显**：Ollama 上下文被静默截断（[#43900](https://github.com/NousResearch/hermes-agent/issues/43900)）、AMD APU 显存预算错误（[#158941](https://github.com/NousResearch/hermes-agent/issues/158941)）、压缩超时导致会话重置（[#149057](https://github.com/NousResearch/hermes-agent/issues/149057)）。用户期望“探测到什么就用什么”，而非离散 GPU 类型门控。
2. **多机/远程工作流缺口**：Windows 用户希望前端与 agent 解耦（[#38519](https://github.com/NousResearch/hermes-agent/issues/38519)），说明“本机装全套”与“远程 agent + 轻客户端”之间存在明显产品空白。
3. **平台桥接可靠性**：WhatsApp 405（[#73700](https://github.com/NousResearch/hermes-agent/issues/73700)）、飞书 `thread_id` 校验失败（[#81169](https://github.com/NousResearch/hermes-agent/issues/81169)）、Matrix E2EE 双客户端（[#141208](https://github.com/NousResearch/hermes-agent/issues/141208)，已关闭）、Slack key 解析（[#147196](https://github.com/NousResearch/hermes-agent/issues/147196)，已关闭）。平台适配层仍是故障高发区。
4. **升级与运维体验**：`hermes update` 在脏 checkout 上反复暂停网关（[#161191](https://github.com/NousResearch/hermes-agent/issues/161191)），用户形容为“SIGTERM 风暴”；systemd scope 缺失导致网关被后台任务拖死（[#144495](https://github.com/NousResearch/hermes-agent/issues/144495)）。
5. **数据可恢复性焦虑**：state.db 页面撕裂、`display_order` 回退、`state_meta` 膨胀等 Issue 反复出现，用户对“数据完好但显示错乱”高度敏感；相关修复 PR（[#141949](https://github.com/NousResearch/hermes-agent/pull/141949)）值得优先 review。

**满意/正向信号**

- 40 👍 集中在“仅前端安装”，说明需求共识强而非个别抱怨。
- Matrix E2EE、profile-route 工具集隔离、Slack 解析等 Issue 关闭，表明平台与安全类修复在持续推进。
- 维护者亲自提出 Proactivity，用户对“代理主动帮忙”方向期待较高。

---

## 8. 待处理积压

以下事项开放时间较长、互动量较高，建议维护者优先分诊：

| 事项 | 创建时间 | 开放时长 | 现状/风险 |
|---|---|---|---|
| [#38519](https://github.com/NousResearch/hermes-agent/issues/38519) 桌面仅前端安装 | 2026-06-03 | 约 187 天 | 27 评论、40 👍，需求强但无直接 PR，易流失 Windows 远程用户。 |
| [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 4096 上下文 | 2026-06-11 | 约 179 天 | 本地模型核心体验问题，长期未修。 |
| [#72269](https://github.com/NousResearch/hermes-agent/issues/72269) 自我改进写入错误技能 | 2026-07-26 | 约 134 天 | 影响技能库可信度，需产品/安全共同决策。 |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) WhatsApp 405 | 2026-07-29 | 约 131 天 | 上游版本问题，需定期刷新依赖或加降级路径。 |
| [#81169](https://github.com/NousResearch/hermes-agent/issues/81169) 飞书 thread_id 投递失败 | 2026-08-07 | 约 122 天 | 标记 `duplicate` 但无回退方案，cron 消息仍会丢。 |
| [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) 记忆合并 opt-in | 2026-09-09 | 约 89 天 | 涉及默认行为，需明确决策人。 |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) doc-chain RFC | 2026-10-23 | 约 45 天 | 141 评论、P4，讨论热度与优先级不匹配，建议设定决策截止点。 |
| PR [#88701](https://github.com/NousResearch/hermes-agent/pull/88701) 会话活动读模型 | 2026-08-17 | 约 112 天 | 功能完整但长期未合，阻塞 Dashboard 相关能力。 |
| PR [#141949](https://github.com/NousResearch/hermes-agent/pull/141949) / [#141943](https://github.com/NousResearch/hermes-agent/pull/141943) | 2026-10-20 | 约 48 天 | 数据修复与性能优化，建议优先 review 以降低 state.db 风险。 |

---

**数据说明**：PR 评论数字段在本次数据中为 `undefined`，故未对 PR 讨论热度排序；Issues/PR 仅展示评论数最多的 30/20 条，关闭率与合并率为基于 500 条总量的比例估算。整体来看，项目**活跃度高、修复供给存在**，但 Issue 净流入与长期积压对维护者带宽构成压力，建议在“发布红测、更新流程、本地模型上下文、平台桥接”四个方向设置明确的分诊与修复优先级。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报（2026-12-07）

> 数据口径：基于给定 GitHub 数据；PR 评论数缺失，热点排序以 Issues 评论/👍 为主。过去 24 小时：Issues 更新 12 条（新开/活跃 6、关闭 6），PR 更新 46 条（待合并 35、已合并/关闭 11），新版本 0 个。

## 1. 今日速览

- 项目活跃度高：24 小时内 Issues 与 PR 合计更新 58 条，Issue 关闭率 50%，PR 已合并/关闭率约 23.9%。
- 维护吞吐承压：PR 待合并 35 条，占今日 PR 更新量 76.1%，代码评审与合并是当前主要瓶颈。
- 稳定性与核心架构是今日主线：模型调用重试、SQLAlchemy 连接池并发、FAISS 并发写入、aiosqlite 线程泄漏等长期问题集中关闭。
- 高严重度开放问题仍在：#11704 工具图片原图 base64 写入上下文导致请求超时、Bot 静默不回复，已有 fix PR #11705。
- 总评：项目维护活跃、积压清理有进展，健康度中上；但开放稳定性问题和 PR 评审积压需持续关注。

## 2. 版本发布

今日无新版本发布，最新 Releases 为空；无破坏性变更或迁移注意事项。

## 3. 项目进展

今日可确认关闭/处理的 PR 样本较少，但 Issue 侧清理明显，覆盖核心并发、知识库数据完整性与 WebUI 回归问题。

- [PR #11612](https://github.com/AstrBotDevs/AstrBot/pull/11612) 已关闭：修复 `SystemOneDecisionProvider` 对 float32 softmax 舍入误差的误判，提升决策 Provider 在真实推理后端下的稳定性。
- [Issue #10235](https://github.com/AstrBotDevs/AstrBot/issues/10235) 已关闭：模型调用失败重试需求，评论 12 条，是今日讨论最集中的功能诉求。
- [Issue #9572](https://github.com/AstrBotDevs/AstrBot/issues/9572) 已关闭：SQLAlchemy 异步引擎连接池跨事件循环并发问题，属核心稳定性修复。
- [Issue #10531](https://github.com/AstrBotDevs/AstrBot/issues/10531) 已关闭：同一知识库并发上传覆盖 FAISS 向量，涉及数据完整性。
- [Issue #10806](https://github.com/AstrBotDevs/AstrBot/issues/10806) 已关闭：知识库上传泄漏 aiosqlite worker 线程，长运行进程曾达 1000+ 线程。
- [Issue #11689](https://github.com/AstrBotDevs/AstrBot/issues/11689) 已关闭：4.30.3 版本 WebUI ChatUI 重复进入引导流程。
- [Issue #6495](https://github.com/AstrBotDevs/AstrBot/issues/6495) 已关闭：插件配置支持 Embedding/Rerank Provider 选择框，属长期功能请求清理。

整体看，今日关闭 6 条 Issue，其中 4 条偏稳定性/数据完整性、2 条功能诉求；项目在核心可靠性与积压清理上向前推进明显，但 11 条已合并/关闭 PR 中仅 #11612 在样本内可见，其余 PR 进展需结合完整列表确认。

## 4. 社区热点

- [#10235 增加模型调用失败重试](https://github.com/AstrBotDevs/AstrBot/issues/10235)：12 条评论、1 个 👍，为今日讨论与反应最高 Issue。用户核心诉求是自动化任务/大型任务中 LLM 提供商偶发失败不应直接终止任务。
- [#10722 分段回复缺少发送管控](https://github.com/AstrBotDevs/AstrBot/issues/10722)：2 条评论，仍在开放。高频群聊中分段回复会放大为二三十条消息，且无法被新消息打断，反映真实群聊场景下的刷屏与消息错位痛点。
- [#9572 SQLAlchemy 异步连接池并发问题](https://github.com/AstrBotDevs/AstrBot/issues/9572) 与 [#11689 ChatUI 重复引导](https://github.com/AstrBotDevs/AstrBot/issues/11689)：各有 3 条评论，分别代表核心并发稳定性与 WebUI 回归体验，均已于今日关闭。
- [#11704 工具图片 base64 导致请求超时](https://github.com/AstrBotDevs/AstrBot/issues/11704)：评论不多但严重度高，表现为 Bot 静默不回复，排查成本高，已关联 fix PR [#11705](https://github.com/AstrBotDevs/AstrBot/pull/11705)。
- PR 侧评论数缺失，无法按热度排序；按影响面可关注 [#11501 Telegram 轮询恢复](https://github.com/AstrBotDevs/AstrBot/pull/11501)、[#11641 Provider 快速失败与软冷却](https://github.com/AstrBotDevs/AstrBot/pull/11641)、[#11702 插件视图自定义侧边栏图标](https://github.com/AstrBotDevs/AstrBot/pull/11702)。

## 5. Bug 与稳定性

按影响面与严重度排列：

| 严重度 | 问题 | 状态 | Fix PR / 备注 |
|---|---|---|---|
| 高 | [#11704 工具图片原图 base64 写入上下文且无尺寸上限，导致后续请求超时、Bot 静默不回复](https://github.com/AstrBotDevs/AstrBot/issues/11704) | OPEN | 已有 fix PR [#11705](https://github.com/AstrBotDevs/AstrBot/pull/11705)，将图片降采样至 1280px 最长边 |
| 高 | [#9572 SQLAlchemy 异步引擎单连接池跨事件循环并发占满，触发 RuntimeError](https://github.com/AstrBotDevs/AstrBot/issues/9572) | CLOSED | 数据未展示关联 fix PR；核心并发问题已关闭 |
| 高 | [#10531 同一知识库并发上传覆盖 FAISS 持久化向量，文档行存在但稠密检索丢失](https://github.com/AstrBotDevs/AstrBot/issues/10531) | CLOSED | 数据完整性/检索一致性问题，已关闭 |
| 高 | [#10806 知识库上传泄漏 aiosqlite worker 线程，长运行进程达 1000+ 线程、6.3GB 内存](https://github.com/AstrBotDevs/AstrBot/issues/10806) | CLOSED | 资源泄漏问题，已关闭 |
| 中 | [#11689 4.30.3 WebUI ChatUI 重复进入引导流程](https://github.com/AstrBotDevs/AstrBot/issues/11689) | CLOSED | WebUI 回归，已关闭 |
| 中 | [#11692 ChatBox 点击“模型配置”后仍显示聊天输入框](https://github.com/AstrBotDevs/AstrBot/issues/11692) | OPEN | 样本内未见 fix PR，WebUI 路由/渲染问题 |
| 中低 | [#11682 macOS CI 偶发 DNS 沙箱超时，导致测试任务变红](https://github.com/AstrBotDevs/AstrBot/issues/11682) | OPEN | `open-for-contribution`，属 CI 稳定性问题 |

## 6. 功能请求与路线图信号

| 需求/信号 | 状态 | 路线图判断 |
|---|---|---|
| [#10235 模型调用失败重试](https://github.com/AstrBotDevs/AstrBot/issues/10235) | CLOSED | 与 [#11641 Provider 快速失败与软冷却](https://github.com/AstrBotDevs/AstrBot/pull/11641) 等可靠性 PR 方向一致，可靠性/重试仍是近期主线 |
| [#10722 分段回复发送管控与打断](https://github.com/AstrBotDevs/AstrBot/issues/10722) | OPEN | 高频群聊痛点明确，但样本内无直接 PR，可能需要设计发送队列与打断机制，具备纳入后续版本信号 |
| [#11669 Dashboard 前端 Lint 与 CI 质量门禁](https://github.com/AstrBotDevs/AstrBot/issues/11669) | OPEN | 属工程质量建设，适合社区贡献，可能进入 CI/质量门禁路线 |
| [#11700 用 GitHub Actions 为 PR 自动打标](https://github.com/AstrBotDevs/AstrBot/issues/11700) | OPEN | 低风险维护者工具链改进，标签为 `open-for-contribution`，较易被接受 |
| [#6495 插件配置支持 Embedding/Rerank Provider 选择框](https://github.com/AstrBotDevs/AstrBot/issues/6495) | CLOSED | 长期功能请求已关闭，说明插件配置体验正在补齐 |
| PR 信号：多模态输入 | OPEN | [#11106 OpenAI Decisions 图片输入](https://github.com/AstrBotDevs/AstrBot/pull/11106)、[#10202 原生视频输入](https://github.com/AstrBotDevs/AstrBot/pull/10202)、[#11018 Gemini 视频投递](https://github.com/AstrBotDevs/AstrBot/pull/11018) 共同指向多模态能力扩展 |
| PR 信号：WebUI/插件体验 | OPEN | [#11702 插件视图自定义图标](https://github.com/AstrBotDevs/AstrBot/pull/11702)、[#11607 模板列表字段/条目还原](https://github.com/AstrBotDevs/AstrBot/pull/11607) 显示插件与 WebUI 体验持续优化 |

短期更可能优先进入补丁/小版本的是修复型 PR，如 [#11705](https://github.com/AstrBotDevs/AstrBot/pull/11705)、[#11701 Lark 发送重试](https://github.com/AstrBotDevs/AstrBot/pull/11701)、[#11501 Telegram 轮询恢复](https://github.com/AstrBotDevs/AstrBot/pull/11501)、[#11641 Provider 失败快速切换](https://github.com/AstrBotDevs/AstrBot/pull/11641)；多模态与质量门禁更偏中期路线。

## 7. 用户反馈摘要

- **LLM Provider 不稳定影响自动化任务**：用户希望模型调用失败时自动重试，而不是任务直接停止；#10235 的 12 条评论说明这是高频真实痛点。
- **长运行/高并发部署压力明显**：连接池跨事件循环、知识库并发写入覆盖、aiosqlite 线程泄漏等问题均来自真实部署场景，反映用户对长期稳定运行和数据一致性的要求。
- **群聊分段回复刷屏**：#10722 指出 2~3 条连续消息可触发二三十条回复，且在途分段无法被新消息打断，严重影响群聊体验。
- **静默失败排查困难**：#11704 中 Bot 无回复也无报错，最终定位到工具图片 base64 过大导致请求超时，用户对可观测性与错误提示有明确需求。
- **WebUI 回归影响日常使用**：4.30.3 的 ChatUI 重复引导、ChatBox 模型配置路由异常，属于版本升级后的体验问题。
- **插件配置体验在改善**：#6495 长期请求关闭，说明用户对 Provider 选择框等配置易用性诉求得到回应；但长期积压也提示需求响应周期仍偏长。
- **贡献者体验受 CI 偶发失败影响**：#11682 的 macOS DNS 沙箱超时会让 PR 状态变红，虽重跑可通过，但会增加贡献者与维护者负担。

## 8. 待处理积压

今日 PR 待合并 35 条，评审压力较大；以下为样本中创建较早、影响面较大的条目，建议维护者优先分诊：

| 条目 | 创建时间 | 积压情况/建议 |
|---|---|---|
| [#10722 分段回复发送管控](https://github.com/AstrBotDevs/AstrBot/issues/10722) | 2026-10-24 | 开放约 44 天，2 条评论；群聊刷屏痛点明确，建议给出设计结论或拆解子任务 |
| [#9890 尊重 LLM 唤醒前缀的空 mention 修复](https://github.com/AstrBotDevs/AstrBot/pull/9890) | 2026-08-31 | 开放约 98 天，属行为修复，建议确认是否仍适用并安排评审 |
| [#9900 插件导入回滚安全](https://github.com/AstrBotDevs/AstrBot/pull/9900) | 2026-09-01 | 开放约 97 天，涉及插件注册表一致性，建议评估冲突与测试覆盖 |
| [#10202 原生视频输入模态](https://github.com/AstrBotDevs/AstrBot/pull/10202) | 2026-09-23 | 开放约 75 天，是多模态关键 PR，且被 #11018/#11019 依赖，建议明确合并顺序 |
| [#10845 跨插件启动阶段初始化 Provider](https://github.com/AstrBotDevs/AstrBot/pull/10845) | 2026-10-29 | 开放约 39 天，涉及插件启动生命周期，建议尽快给出 review 结论 |
| [#10893 为请求工具调用的 LLM 轮次派发 hook](https://github.com/AstrBotDevs/AstrBot/pull/10893) | 2026-10-31 | 开放约 37 天，属 Agent 可扩展性增强，建议评估与现有 hook 体系的一致性 |
| [#11682 macOS CI DNS 沙箱偶发超时](https://github.com/AstrBotDevs/AstrBot/issues/11682) | 2026-12-06 | 已标记 `open-for-contribution`，适合作为社区修复入口，建议补充重试/隔离策略 |

> 维护建议：今日 Issue 关闭率 50% 是积极信号，但 PR 待合并占比 76.1%，建议对长开放 PR 做一次批量分诊，优先处理有依赖链的 #10202、修复高严重度 Bug 的 #11705，以及长期行为修复 #9890/#9900。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报
**日期：2026-12-07　｜　数据窗口：过去 24 小时**

---

## 1. 今日速览

- **活跃度：高，但交付侧静止。** 过去 24 小时 Discussions 更新 **110 条**，为近期高位；同期**新版本发布 0 个**、无 Release changelog，工程交付与社区热度出现明显背离。
- **讨论结构高度集中。** 头部 15 条讨论累计 **133 条评论**（23 → 4 条递减），头部单帖 #12708 独占 23 条，呈“少数长帖 + 大量轻量回复”的形态。
- **话题重心是稳定性。** 头部 15 条中 Bug/异常类占 **9 条（60%）**，插件生态展示 4 条、功能建议 2 条；今日无“新特性”类热议。
- **平台集中度突出。** 9 条 Bug 帖中有 4 条（#14019、#11411、#9994、#13376）明确指向 Windows / 桌面端，叠加会话崩溃帖 #12708 亦为桌面版场景，**桌面端可靠性与 Windows 适配是当前最大风险面**。
- **健康度判断：** 社区参与健康、问题描述质量高（多数附带复现环境与版本号），但**缺乏 Release 落地通道**，修复队列正在 Discussions 中持续沉淀而未闭环。

---

## 2. 版本发布

**今日无新版本发布**（0 个 Release，`最新 Releases` 为空），因此无新增功能、无破坏性变更、无迁移注意事项可报。

需提请维护者注意：该项目未启用 Issues/PR，**唯一对外交付通道为 Release**。今日 Release 为空意味着头部多条 P0/P1 缺陷（会话 OOM、桌面启动崩溃、升级迁移竞态）在版本维度上**仍处于未交付状态**。若下列缺陷持续跨版本积压，社区信心会先于版本号受损。

---

## 3. 项目进展

**今日无 Release，故无可引用的合并摘要（changelog 为空），版本维度推进量为 0。**

按项目既定机制（代码合并经 Releases 落地，Discussions 不产生合并记录），今日进展只能从社区侧读取，可归纳为“**修复队列已明确、等待打包**”：

| 待落地主题 | 对应讨论 | 状态 |
|---|---|---|
| 会话装载体积保护 / 崩溃后自动恢复死循环 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | OPEN，23 评论，需求描述已含最小复现与内存量化 |
| 桌面端启动崩溃与残留进程治理 | [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) | OPEN，9 评论 |
| 升级迁移与依赖安装竞态 | [#13376](https://github.com/deepseek-ai/deepseek-harness/discussions/13376) | OPEN，5 评论 |
| 插件安装 hoisting 导致冷启动失败 | [#11143](https://github.com/deepseek-ai/deepseek-harness/discussions/11143) | OPEN，5 评论 |
| compaction 触发阈值模型 | [#8079](https://github.com/deepseek-ai/deepseek-harness/discussions/8079)、[#8088](https://github.com/deepseek-ai/deepseek-harness/discussions/8088) | OPEN，各 6 / 5 评论 |

**整体推进评估：** 社区已把 5 类问题打磨到“可开发”粒度（含版本号、环境、量化数据），这本身是维护成本的**前置降低**；但只要 Releases 维持 0，这 5 类问题在下一次发版前都将保持“已知未修”状态，属实质性进度缺口。

---

## 4. 社区热点

**① #12708　[General] 超大会话导致整体崩溃（23 评论，今日最高）**
https://github.com/deepseek-ai/deepseek-harness/discussions/12708
3 个月长期项目使单会话膨胀至解压后 ~1GB（已解码 308MB / 8.3 万行，assistant 消息占 176MB）。桌面版启动时自动恢复该会话，用户一提问即触发 host（Node 子进程，堆上限 ~4GB）组装上下文 OOM。**更严重的是崩溃后恢复助手会把同一会话重新顶到“最近使用”，形成死循环。**
诉求本质：**会话生命周期缺少体积护栏**（装载保护、上下文截断、崩溃后隔离而非重试）。这是从“性能问题”升级为“应用不可用 + 无法自救”的可用性事故，且长时间使用的重度用户必然撞上，属结构性缺陷而非边缘 case。

**② #10615　[Show Your Plugins!] dsh-design-studio 设计工作台（21 评论）**
https://github.com/deepseek-ai/deepseek-harness/discussions/10615
把模型生成的网页/App/小程序/桌面软件/海报/幻灯片铺在画布上，套设备外框，支持在预览上画标注后交回模型修改，并带平台规范校验（小程序胶囊、安全区、桌面窗口按钮）与设计市场。**说明社区已在插件层做出“可视化 + 就地反馈”的完整交互闭环**，这是 DSH 作为 harness 的生态纵深信号。

**③ #2019　[Q&A] 简单任务耗时过长（13 评论，跨 4 个月仍在更新）**
https://github.com/deepseek-ai/deepseek-harness/discussions/2019
同一问题 Claude 约 1 分钟、Grok 约 30 秒，DSH 侧 30+ 分钟 / 40 步，其中 **LLM 3m36s、工具调用 25m44s**，API 首 token 1.8s、83 tok/s 排除网络因素。
诉求本质：**工具调用编排层（步数策略、探索收敛、冗余读写）效率不足**，而非模型推理慢。该帖自 8 月 15 日创建至今未闭环，是最具代表性的“体验型长期抱怨”。

**④ #11251 / #8644　同一插件（dsh-plugin-wsl-env）被重复发帖，各 12 / 6 评论**
https://github.com/deepseek-ai/deepseek-harness/discussions/11251 ｜ https://github.com/deepseek-ai/deepseek-harness/discussions/8644
同一作者（@Big-Dao）的 WSL 内沙箱方案出现两个 Discussion 条目，内容重叠。**建议维护者合并或标注 canonical 帖**，否则插件讨论的检索与投票信号会被稀释。

**⑤ #13914　[Ideas] 受管会话的宿主级 fail-closed 交付门（5 评论）**
https://github.com/deepseek-ai/deepseek-harness/discussions/13914
面向启用上下文投射 / 审计 / 合规插件的用户：插件缺席、初始化失败、被卸载或重载失败时，Desktop 启动与最终交付路径都缺少强制检查，宿主可报告 Web ready 而最终适配器仍能发送正文。**这是社区开始把 DSH 用于合规敏感场景的第一个明确信号**，诉求层级从“功能”上升到“宿主契约”。

---

## 5. Bug 与稳定性

今日无 fix PR/changelog 可对应（项目不使用 PR），下列均标注为 **未见 Release 层面修复**。按严重程度排序：

### P0 — 应用不可用 / 无法自救
| 问题 | 链接 | 要点 |
|---|---|---|
| 超大会话 OOM + 崩溃后自动重开形成死循环 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 会话 ~1GB；host 堆上限 ~4GB 时组装上下文崩溃；**恢复逻辑放大故障**（无体积保护、无失败隔离）。23 评论，今日最热。 |
| dsh-desktop 0.2.2-rc.5 启动崩溃（Windows / 非 ASCII 用户名） | [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) | 主进程 phase “running” 抛出未捕获 `ECONNRESET`；退出后残留进程使崩溃**复发**。Electron 44.7.0 / Node 24.21.0 / win32 x64，中文用户名环境。 |

### P1 — 功能阻断 / 环境性失败
| 问题 | 链接 | 要点 |
|---|---|---|
| workspace 与安装目录同树时，沙箱完整性标签致启动失败且重装无效 | [#9994](https://github.com/deepseek-ai/deepseek-harness/discussions/9994) | 属“沙箱自伤”，重装无法恢复；10-17 起持续更新。 |
| 升级迁移把已禁用的可选 bundle 重新启用，与依赖安装竞态 | [#13376](https://github.com/deepseek-ai/deepseek-harness/discussions/13376) | rc.2 → rc.3；首启 `sessionController` 不可用、**无法新建会话**；涉及 `dsh-experimental-terminal-bundle`、`dsh-experimental-session-search`。 |
| 插件安装把 `@deepseek-ai/*` 运行时 hoist 进 profile 的 node_modules | [#11143](https://github.com/deepseek-ai/deepseek-harness/discussions/11143) | 装 `dsh-subagent-codex` 后，**下次冷启动所有 agent-preset mount 全部失败**；根因指向 `pnpm` `nodeLinker: hoisted` + `autoInstallPeers: true`。 |
| Windows 沙箱导致 Vite / esbuild 打包 `Access is denied` | [#11411](https://github.com/deepseek-ai/deepseek-harness/discussions/11411) | 失败于 Temp 下 `esbuild-<hash>` 删除；改 TEMP 到 D: 可绕行 → 沙箱与临时目录策略冲突。 |

### P2 — 体验/资源效率回归
| 问题 | 链接 | 要点 |
|---|---|---|
| 简单任务 30+ 分钟 / 40 步，工具调用 25m44s | [#2019](https://github.com/deepseek-ai/deepseek-harness/discussions/2019) | 非网络、非模型吞吐问题；属编排层效率。 |
| compaction 无端频繁触发，上下文仅 ~50% | [#8088](https://github.com/deepseek-ai/deepseek-harness/discussions/8088) | Next 通道升级后出现，每几步一次。 |
| `compaction-basic` 的 `headroomTokens` 默认 65536 为绝对值 | [#8079](https://github.com/deepseek-ai/deepseek-harness/discussions/8079) | 0.1.7 起触发条件变为双项取最小，**小上下文窗口下阈值被压死**；属配置模型设计缺陷，可解释 #8088 现象。 |

**稳定性判断：** 4 条 P0/P1 中有 3 条（#14019、#9994、#13376）集中于桌面端启动/升级路径，加上 #12708，**桌面端是今日故障密度的绝对中心**。且多条问题具备“重装/重启无效”“故障自我放大”特征，用户自助恢复能力弱，客诉成本高。

---

## 6. 功能请求与路线图信号

| 请求 | 链接 | 纳入下一版本的可能性评估 |
|---|---|---|
| **受管会话的宿主级 fail-closed 交付门**：宿主独立保存“必须受管”选择，插件失效时仍能识别受管会话，在交付边界做强制检查 | [#13914](https://github.com/deepseek-ai/deepseek-harness/discussions/13914) | **中**。诉求清晰、边界明确，且与合规/审计场景强绑定，属宿主能力而非插件能力；但涉及启动路径与传输边界改造，工作量偏大，更可能落到 0.3.x 而非下一个 rc。 |
| **桌面端窗口状态记忆 / 启动最大化** | [#14599](https://github.com/deepseek-ai/deepseek-harness/discussions/14599) | **高**。用户已定位到源码 `lib/main.js` 的 `createWindow()` 硬编码 1280×820、无 `maximize()`、无 bounds 持久化；改动面小、风险低，是典型“低成本高感知”项。 |
| **compaction 阈值改为相对上下文窗口**（`headroomTokens` 绝对值 → 比例或取 min 语义修正） | [#8079](https://github.com/deepseek-ai/deepseek-harness/discussions/8079)（现象见 [#8088](https://github.com/deepseek-ai/deepseek-harness/discussions/8088)） | **高**。已给出 0.1.5-rc.3 → 0.1.7-alpha.2 的代码级对照，属明确回归，且已有两个独立帖相互印证。 |
| **会话体积护栏 / 崩溃后不复用故障会话** | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | **高**（作为缺陷修复而非新功能）。建议最小实现：装载前体积检查 + 超限降级（截断/只读打开）+ 崩溃会话标记隔离。 |

**生态侧信号（社区自建，非路线图输入）：** 设计工作台 [#10615](https://github.com/deepseek-ai/deepseek-harness/discussions/10615)、WSL 内沙箱 [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251)、插件兼容性检查工具 [#13379](https://github.com/deepseek-ai/deepseek-harness/discussions/13379)（`dsh-seam`，一行命令查插件所用接口在新版是否有破坏性变更并定位到行号）。其中 **#13379 反向印证了社区对“版本间接口破坏”的普遍焦虑**，与今日多条升级/hoisting 故障同源。

---

## 7. 用户反馈摘要

**真实痛点（按提及密度）**

1. **Windows 是一等公民环境，但适配明显滞后。** 非 ASCII（中文）用户名、Temp 目录权限、workspace 与安装目录同树、进程残留——四个独立故障点各自阻断启动或构建（#14019、#11411、#9994、#13376）。用户普遍已自行定位到具体失败阶段，说明**问题不在“难复现”，而在“未修复”**。
2. **长会话是重度用户的刚需，也是当前最脆弱环节。** #12708 用户明确描述“同一个项目连续开发 3 个月”，这正是 DSH 作为个人 AI 助手的核心价值场景；但会话无体积护栏、崩溃后强制复用，直接摧毁该场景。
3. **升级即风险。** #13376（rc.2→rc.3 首启不可用）、#8088（升级 Next 通道后 compaction 频繁触发）、#11143（装插件后冷启动全挂）三条独立路径都表现为**升级/安装动作引发回归**，用户对 rc 通道的信任在被反复消耗。
4. **效率感知落差大。** #2019 用户以 Claude 1 分钟 / Grok 30 秒为参照，DSH 30+ 分钟；且已排除网络与模型吞吐。**“能做成但太慢”比“做不成”更伤留存**，尤其对简单读代码类任务。
5. **插件生态有真实创造力，但缺基础设施。** #10615 的设计工作台交互完整度很高（画布 + 就地标注 + 平台规范校验 + 设计市场），#13379 直接补位“兼容性检查”这一空白工具。社区在自发填补官方工具链缺口。

**满意度侧（正面信号）**
- 讨论氛围偏建设性：多数帖附带环境矩阵、版本号、量化数据和源码定位（如 #14599 直接指出 `lib/main.js` 硬编码值），**用户愿意为修复投入调研成本**，是项目仍有黏性的强证据。
- 插件作者持续投入（WSL 方案跨 10-02 至 12-06 仍在迭代），说明扩展点设计具备吸引力。

**不满意侧（共性归因）**
- 缺少官方问题通道的可见反馈回路：110 条日更讨论中，用户无法判断某条 P0 是否被受理、何时修、修在哪个版本。**“已读不回”的观感比“未修复”更损害信任**——这也是 #2019 这类帖子能持续更新 4 个月的深层原因。

---

## 8. 待处理积压

以下条目均创建于 2 个月以上、至今 OPEN，且今日仍有更新（说明用户未放弃），提请维护者优先回应或给出处置结论：

| 讨论 | 创建 | 已存续 | 评论 | 积压风险 |
|---|---|---|---|---|
| [#2019](https://github.com/deepseek-ai/deepseek-harness/discussions/2019) 简单任务耗时过长 | 2026-08-15 | **~3.7 个月** | 13 | **最高**。最古老的高热帖，直接关系核心体验口碑；无结论会被反复引用为“官方不解决性能问题”的证据。 |
| [#8079](https://github.com/deepseek-ai/deepseek-harness/discussions/8079) `headroomTokens` 绝对值缺陷 | 2026-09-27 | ~2.3 个月 | 6 | 高。已有代码级根因，属“可立即修”的低争议项，久拖不合理。 |
| [#8088](https://github.com/deepseek-ai/deepseek-harness/discussions/8088) compaction 无故频繁触发 | 2026-09-28 | ~2.3 个月 | 5 | 高。与 #8079 同源，宜合并处理。 |
| [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) wsl-env 插件（与 #11251 重复） | 2026-10-02 | ~2.2 个月 | 6 | 中。属整理类事项：合并/标注 canonical 帖即可，成本极低。 |
| [#9994](https://github.com/deepseek-ai/deepseek-harness/discussions/9994) 沙箱完整性标签致启动失败、重装无效 | 2026-10-17 | ~1.7 个月 | 4 | 高。P1 且用户自救失败，属“装不回来”的最坏形态。 |
| [#11143](https://github.com/deepseek-ai/deepseek-harness/discussions/11143) 插件安装 hoisting 致冷启动失败 | 2026-10-26 | ~1.4 个月 | 5 | 高。影响所有使用插件管理器的用户，且根因（pnpm 配置）明确。 |
| [#11411](https://github.com/deepseek-ai/deepseek-harness/discussions/11411) Windows 沙箱与 Vite/esbuild 冲突 | 2026-10-29 | ~1.3 个月 | 7 | 中高。前端项目为主要使用场景，绕行方案（改 TEMP 盘）不可持续。 |

**给维护者的两条低成本高收益动作建议：**
1. **发布一次“已知问题与修复状态”清单**（对应上述 7 条 + #12708/#14019），即使不含代码改动，也能显著降低“已读不回”观感——这是当前 Discussions-only 机制下最缺的一环。
2. **合并重复插件帖（#8644 → #11251）**，并对“插件兼容性 / 版本间破坏性变更”给出官方口径，回应 #13379 所代表的生态焦虑。

---

*说明：本项目未启用 GitHub Issues / Pull Requests，代码合并经 Releases 落地。今日 Releases 为空、changelog 无内容，故第 2、3 节无合并条目可列，相关判断已改为对“待 Release 修复队列”的评估；社区热点、Bug、功能请求、用户反馈均基于上述 110 条 Discussions 更新（展示 Top 15）提炼。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*