# OpenClaw 生态日报 2026-12-17

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-17 01:58 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报（2026-12-17）

## 1. 今日速览

过去 24 小时 OpenClaw 维持高强度维护节奏：Issues 更新 500 条（新开/活跃 252、关闭 248），PR 更新 500 条（待合并 274、已合并/关闭 226），并发布 2 个新版本。发布侧延续快节奏，`v2026.12.15-beta.2` 聚焦消息投递去重与定时任务回传，`v2026.12.13` 汇总了 162 commits、121 PRs、49 contributors。整体健康度可概括为“高活跃、高吞吐，但稳定性债务和待合并积压仍重”：P0/P1 开放问题仍存在，长期 stale 的高价值 Issue 不少，维护者分诊与产品决策是当前主要瓶颈。  
发布页：https://github.com/openclaw/openclaw/releases

## 2. 版本发布

### v2026.12.15-beta.2

- 投递检查仍在重试时，OpenClaw 等待结果，而不是向用户发送第二份回复副本（#201525，感谢 @etzelm）：https://github.com/openclaw/openclaw/issues/201525
- 命名会话中运行的定时任务，会把结果和失败告警回传到创建该任务的聊天。给定摘要在此处被截断，完整说明需查看 Release 页面。
- 破坏性变更/迁移注意事项：给定数据未列出明确破坏性变更或迁移步骤，无法确认；升级前建议重点回归消息投递、定时任务回传与命名会话行为。  
Release 入口：https://github.com/openclaw/openclaw/releases

### v2026.12.13

- 该版本包含 162 commits、121 PRs、49 contributors；Release notes 与 changelog 内容相同、以两种格式呈现。
- 给定摘要未提供逐项变更列表，也未列出破坏性变更/迁移步骤，需以完整 Release notes 为准。  
Release 入口：https://github.com/openclaw/openclaw/releases

## 3. 项目进展

过去 24 小时已合并/关闭 226 个 PR、关闭 248 个 Issue，说明维护吞吐很高。可见的已关闭 PR 以稳定性、插件索引、测试与 CI 清理为主，尚未看到大型功能合并落地。

| 类型 | 条目 | 推进内容 |
|---|---|---|
| 已关闭 PR | [#225444](https://github.com/openclaw/openclaw/pull/225444) `fix(agents): retire incompatible tool pins when model support changes` | 模型工具支持变化后，避免会话继续通告旧工具列表，影响 memory flush、provider-backed fork 等路径。 |
| 已关闭 PR | [#208323](https://github.com/openclaw/openclaw/pull/208323) `fix(plugins): keep run-scoped capture receipts out of the shared installed index` | 防止 run-scoped capture 的临时路径污染共享插件安装索引。 |
| 已关闭 PR | [#225465](https://github.com/openclaw/openclaw/pull/225465) `fix: align chat notice tests with visible content` | 修正 Control UI 聊天通知测试与当前渲染逻辑不一致。 |
| 已关闭 PR | [#208282](https://github.com/openclaw/openclaw/pull/208282) `test(skills): simplify publisher identity fixture` | 测试夹具清理，降低维护成本。 |
| 已关闭 Issue | [#41201](https://github.com/openclaw/openclaw/issues/41201) Control UI Avatar 不显示 | 17 条评论的长期 UX 问题关闭，涉及 agent avatar 外部 URL/本地路径显示。 |
| 已关闭 Issue | [#182467](https://github.com/openclaw/openclaw/issues/182467) project-parent `sessions_spawn` 模型校验失败 | 多代理/项目会话模型选择问题关闭。 |
| 已关闭 Issue | [#189206](https://github.com/openclaw/openclaw/issues/189206) 陈旧 CLI device token 无法清除 | 设备令牌轮换与撤销路径问题关闭。 |
| 已关闭 Issue | [#192496](https://github.com/openclaw/openclaw/issues/192496) 空闲 skills refresh 在 19-20 agents 下仍高 CPU | Windows 多 agent 空闲 CPU 问题关闭。 |
| 已关闭 Issue | [#188377](https://github.com/openclaw/openclaw/issues/188377) 孤儿 `running` 会话窗口持续数周 | 会话状态清理/归档问题关闭。 |

**整体判断**：项目向前推进程度中等偏上，主要体现在维护性修复、测试稳定性和会话/插件边缘问题清理；但 274 个待合并 PR 表明审查吞吐仍是瓶颈，且大型功能候选多处于 open/ready for review 状态。

## 4. 社区热点

PR 侧评论数在给定数据中为 `undefined`，无法按评论热度排序；以下以 Issues 评论数为主，并结合 PR 规模与 `ready for maintainer look` 标签补充观察。

| 热点 | 评论/状态 | 核心诉求 |
|---|---:|---|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) Gateway state DB WAL auto-checkpoint 从未完成 | 47 评论，OPEN，P2 | `state/openclaw.sqlite` 的 WAL checkpoint 被进程内 reader 长期阻塞，涉及状态库可靠性与可观测性。 |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) macOS `gateway stop` / `stop --force` 失败 | 41 评论，OPEN，P2 | macOS 上进程 ancestry 无法完整检查，导致 Gateway 停止失败；平台差异与安全审查是焦点。 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) 短期回忆淘汰导致 dreaming deep phase 无法晋升 | 36 评论，OPEN，P2，data-loss | 512 条目上限下，夜间 transcript ingestion 挤占召回条目，影响长期记忆晋升。 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) 降低受限 ARM64 主机上的 Gateway 启动内存 | 33 评论，OPEN，P2 | 1 GiB 内存限制下 Gateway 可 ready 但在首次真实模型响应前 OOM。 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) npm 更新期间 Gateway 停机约 19 分钟 | 23 评论，OPEN，P2 | 每次 release 更新停机增长，host 空闲时仍卡在 `activating`。 |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) 出站队列 `unknown_after_send` 无 CLI 检查/结算 | 19 评论，OPEN，P2 | Slack 投递不确定状态缺少 durable marker 与运维入口。 |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) Gateway RSS 每小时增长约 0.1 GiB | 18 评论，OPEN，P1 | off-heap 增长直至重启，内部 `rss_threshold` 监控不触发。 |

**分析**：热点高度集中在长期运行稳定性、资源受限部署、更新停机、消息投递可观测性和记忆系统可靠性。高评论数说明复现与诊断讨论较充分，但多个 Issue 带有 `needs-maintainer-review`、`needs-product-decision`，决策瓶颈明显。

PR 侧值得关注的审查热点包括：[#221329](https://github.com/openclaw/openclaw/pull/221329) 短聊天仍触发重复 compaction 的 XL 修复、[#221541](https://github.com/openclaw/openclaw/pull/221541) Linux profile 服务更新兼容、[#223912](https://github.com/openclaw/openclaw/pull/223912) Memory 切换 Knowledge 并全 agent 导入、[#223843](https://github.com/openclaw/openclaw/pull/223843) 受信 agent 以用户身份联系 worker、[#216197](https://github.com/openclaw/openclaw/pull/216197) Headscale HTTPS 文档。

## 5. Bug 与稳定性

### P0 / 发布阻塞级

| Issue | 状态 | 问题 | Fix PR 情况 |
|---|---|---|---|
| [#169844](https://github.com/openclaw/openclaw/issues/169844) | OPEN，P0，crash/hang | Windows Control UI 执行 Gateway update 卡在 “Activating”，Scheduled Task 被禁用且 Gateway 停止，包未更新。 | 数据中未见 linked fix PR。 |
| [#180508](https://github.com/openclaw/openclaw/issues/180508) | OPEN，P0，ux-release-blocker | 入站 AVIF 图片未像 HEIC 一样在模型调用前规范化。 | 有 linked PR open。 |

### P1 / 高严重度

| Issue | 状态 | 问题 | Fix PR 情况 |
|---|---|---|---|
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | OPEN，P1 | Gateway RSS 每小时增长约 0.1 GiB，内部监控不触发。 | 数据中未见 linked fix PR。 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | OPEN，P1 | agent run 期间加载插件会在 Gateway 主线程重拷所有包与依赖，造成 2.5–11.7 秒停顿。 | 数据中未见 linked fix PR。 |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) | OPEN，P1 | 自 2026.10.1 起 isolated cron rollover 被 `usageFamilySessionIds` 固定，`maxDiskBytes` 无法回收 cron 历史。 | 数据中未见 linked fix PR。 |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | OPEN，P1 | 2026.12.10 lean profile 下，后台 usage-refresh 失败会替换共享 worker host，导致无关 turn 失败并报 “The database connection was lost”。 | 数据中未见 linked fix PR。 |

### P2 / 重要稳定性与体验问题

| Issue | 状态 | 问题 | Fix PR 情况 |
|---|---|---|---|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | OPEN，P2 | WAL auto-checkpoint 被 reader 长期阻塞，从未完成。 | 未见 linked fix PR；需 maintainer review/info。 |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) | OPEN，P2 | macOS Gateway stop 因进程 ancestry 检查失败。 | 未见 linked fix PR；需 security review。 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | OPEN，P2，data-loss | 短期回忆夜间淘汰已召回条目，dreaming deep phase 无法晋升。 | 有 linked PR open。 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | OPEN，P2 | ARM64 1 GiB 限制下启动后首次模型响应前 OOM。 | 无直接 fix；相关 PR [#225464](https://github.com/openclaw/openclaw/pull/225464) 尝试延后 lean Gateway 插件更新。 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | OPEN，P2 | npm update 期间 Gateway 停机约 19 分钟且逐版本增长。 | 未见 linked fix PR。 |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) | OPEN，P2 | 出站队列 `unknown_after_send` 无 CLI 检查/结算，Slack `channel_not_found` 场景缺 durable marker。 | 未见 linked fix PR。 |
| [#167609](https://github.com/openclaw/openclaw/issues/167609) | OPEN，P2 | Code Mode 将 guest-script TypeError 报为 `internal_error`，与 host 失败难区分。 | 未见 linked fix PR。 |
| [#171831](https://github.com/openclaw/openclaw/issues/171831) | OPEN，P2 | Windows 2026.10.2 相对 2026.9.4 性能回归：启动 320s vs 55s，事件循环每 turn 阻塞 112s。 | 未见 linked fix PR。 |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | OPEN，P2 | 升级到 2026.12.1 后 GitHub publication 因缺 `verified_email_json` 列失败。 | 未见 linked fix PR。 |
| [#197374](https://github.com/openclaw/openclaw/issues/197374) | OPEN，P2 | 长会话 compaction 受 120s idle timeout 限制，质量守卫不说明原因。 | 未见 linked fix PR。 |
| [#192688](https://github.com/openclaw/openclaw/issues/192688) | OPEN，P2 | 群聊 turn 空 final 时发送 “OpenClaw couldn't finish this request”，而非保持静默。 | 未见 linked fix PR。 |
| [#184894](https://github.com/openclaw/openclaw/issues/184894) | OPEN，P2，security/data-loss | 代码审计低严重度发现汇总，涉及安全与数据丢失。 | 未见 linked fix PR。 |

**稳定性判断**：P0 两项仍开放，其中 #180508 已有 linked PR；P1 多项缺少明确 fix PR，且集中在资源增长、插件加载、cron 磁盘回收和 lean profile worker host 可靠性。今日关闭了若干历史 UX/会话/认证问题，但“已关闭”不等于已修复，建议对 #41201、#182467、#189206、#192496、#188377 做回归确认。

## 6. 功能请求与路线图信号

用户需求主要集中在记忆/检索、多代理权限、更新体验、长任务可控性和消息平台可观测性。

| 需求 | 信号 | 已有 PR / 判断 |
|---|---|---|
| [#170997](https://github.com/openclaw/openclaw/issues/170997) memory FTS 增加 CJK bigram tokenizer | trigram 对 2 字中文查询 0 匹配，中文场景明确 | 有 linked PR open；较可能进入后续版本。 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) Active Memory 将升级决策委托给插件 provider | 记忆系统插件化、单 owner 升级策略 | 有 linked PR open；记忆架构候选。 |
| [#59149](https://github.com/openclaw/openclaw/issues/59149) 按 agent 限定 agentToAgent 与 session visibility | 多 agent 部署下全局开关过于粗放，涉及安全 | 有 linked PR open；需 security/product 决策。 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) 前台 WebChat 长任务强制 checkpoint 与 bounded yield | 长前台 agent run 需要状态更新与让出 | 未见明确 PR；UX/运行时策略候选。 |
| [#183966](https://github.com/openclaw/openclaw/issues/183966) Workboard 恢复 “Add to Workboard” 与会话 chip 打开卡片 | Control UI 工作流回归 | 未见明确 PR。 |
| [#191203](https://github.com/openclaw/openclaw/issues/191203) agent 上下文 reaction feedback，而非 emoji 命令表 | Telegram 等平台反馈闭环 | RFC 阶段，未见明确 PR。 |
| [#164965](https://github.com/openclaw/openclaw/issues/164965) voice-call 支持非 en-US 通话语言 | 国际化语音场景 | 未见明确 PR。 |
| [#181784](https://github.com/openclaw/openclaw/issues/181784) 跨重启复用已验证插件源码捕获 | 启动性能与内容寻址存储 | 未见明确 PR。 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) durable owner-native execution provenance | 长任务中断恢复与安全审计 | 未见明确 PR。 |

**已有 PR 路线图信号**：

- 记忆/知识库：[#223912](https://github.com/openclaw/openclaw/pull/223912) 切换 Knowledge 并为每个 agent 导入记忆；[#225459](https://github.com/openclaw/openclaw/pull/225459) Knowledge 按 store opt-in 语义检索。
- 多代理协作与权限：[#223843](https://github.com/openclaw/openclaw/pull/223843) 受信 agent 以用户身份联系 worker；与 #59149 的权限治理方向一致但安全敏感。
- 语音/Talk：[#225476](https://github.com/openclaw/openclaw/pull/225476) 跨 provider 设置保留显式 transcription model。
- Compaction：[#221329](https://github.com/openclaw/openclaw/pull/221329) 短聊天在工具定义已占满阈值时停止重复 compaction。
- 更新体验：[#221541](https://github.com/openclaw/openclaw/pull/221541) 保持旧 Linux profile service 跨更新可用。
- 移动端：[#220017](https://github.com/openclaw/openclaw/pull/220017) iOS Active sessions 按项目分组。
- 技能加载：[#212372](https://github.com/openclaw/openclaw/pull/212372) 读取所有适用 skill，而非只选最具体一个；[#212373](https://github.com/openclaw/openclaw/pull/212373) 让受管 Claude CLI turn 加载 `skills_read`/`skills_search`。

**判断**：短期更可能落地的候选集中在记忆/知识库整合、compaction 策略、Linux 更新兼容、Talk 模型保真和多代理协作/权限。CJK tokenizer 与 Active Memory escalation 已有 linked PR，值得重点跟踪，但仍需 maintainer/product/security 决策。

## 7. 用户反馈摘要

基于 Issue 标题、摘要与标签提炼，真实痛点与使用场景如下：

- **长期运行稳定性是最大痛点**：self-hosted Gateway、systemd/launchd/Windows Scheduled Task、Kubernetes、50 个 cron、10-20 个 agent 的部署场景频繁出现 RSS 增长、WAL checkpoint 阻塞、worker 清理不及时、SQLite 锁竞争和 DB 连接丢失。
- **更新/安装体验不满意**：Windows 更新卡在 Activating、macOS 误报 EACCES 与 stop 失败、Linux profile service 更新兼容、npm 更新停机约 19 分钟。用户需要更少停机、可回滚、可诊断的更新路径。
- **消息投递可靠性要求高**：重复回复、`unknown_after_send` 无法检查/结算、Slack thread debounce 丢失频道上下文、失败告警迁移频道后仍用旧账号。用户需要幂等投递、durable marker 和运维 CLI。
- **记忆与检索场景明显**：短期回忆容量淘汰影响 dreaming 晋升；中文 2 字查询在 trigram 下 0 匹配；sqlite-vec KNN 在 650 向量索引上约 1 秒/查询；compaction 超时与质量守卫不可解释。中文用户和长会话用户反馈集中。
- **多代理与安全诉求上升**：per-agent session visibility、agentToAgent 作用域、受信 agent 代发消息、执行 provenance、安全审计。企业/多 agent 部署不再满足于全局开关。
- **可观测性与 UX 仍有缺口**：Code Mode guest 错误与 host 错误难区分、出站队列无 CLI、doctor 误判 legacy service、Control UI avatar 显示问题。  
- **满意点**：发布节奏快、单版本 49 contributors、24 小时关闭 248 Issues/226 PRs，说明社区参与和维护吞吐较强。  
- **不满意点**：高严重度问题长期 stale，多个高评论 Issue 停在 `needs-maintainer-review` / `needs-product-decision`，用户对“讨论充分但决策慢”感受明显。

## 8. 待处理积压

以下为长期未闭环或高严重度、需要维护者优先分诊的条目。

| 条目 | 创建时间 | 状态/原因 |
|---|---|---|
| [#59149](https://github.com/openclaw/openclaw/issues/59149) 按 agent 限定 agentToAgent 与 session visibility | 2026-04-01 | P2，security，linked PR open；已开放 8 个多月，涉及多 agent 安全模型。 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) Tasks ledger 不记录 delegated ACP run 的 token/cost | 2026-08-26 | P2，cost attribution；child run 花费不可归因。 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) 前台 WebChat 强制 checkpoint 与 bounded yield | 2026-09-05 | P2，needs-product-decision；长任务可控性。 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) 短期回忆淘汰阻碍 dreaming 晋升 | 2026-09-17 | P2，data-loss，linked PR open；记忆系统关键问题。 |
| [#164294](https://github.com/openclaw/openclaw/issues/164294) WAL auto-checkpoint 从未完成 | 2026-10-03 | P2，47 评论，needs-maintainer-review/needs-info；高讨论但缺决策。 |
| [#169844](https://github.com/openclaw/openclaw/issues/169844) Windows Control UI 更新挂起并禁用 Scheduled Task | 2026-10-12 | P0，crash/hang；发布阻塞级，数据中未见 linked fix PR。 |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) cron rollover 固定导致磁盘无法回收 | 2026-10-21 | P1，regression，crash-loop/session-state；需优先处理。 |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) Gateway RSS 每小时增长约 0.1 GiB | 2026-10-24 | P1，message-loss/crash-loop；长期运行部署高风险。 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件加载在主线程重拷依赖造成秒级停顿 | 2026-12-03 | P1，crash-loop；较新但严重度高。 |

**PR 积压提醒**：

- [#216197](https://github.com/openclaw/openclaw/pull/216197) Headscale 私有 HTTPS 文档，`ready for maintainer look`，自 2026-12-08 等待审查。
- [#212373](https://github.com/openclaw/openclaw/pull/212373) 受管 Claude CLI turn 加载 `skills_read`/`skills_search`，自 2026-12-04 `waiting on author`。
- [#212372](https://github.com/openclaw/openclaw/pull/212372) 读取所有适用 skill，自 2026-12-04 `needs proof`。
- [#220017](https://github.com/openclaw/openclaw/pull/220017) iOS 按项目分组 Active sessions，自 2026-12-13 `waiting on maintainer`。
- [#221329](https://github.com/openclaw/openclaw/pull/221329) 与 [#221541](https://github.com/openclaw/openclaw/pull/221541) 均为 `ready for maintainer look` 的 P2/XL 或兼容性相关 PR，建议安排审查以避免继续堆积。

**维护者优先建议**：先分诊 P0 [#169844](https://github.com/openclaw/openclaw/issues/169844)、[#180508](https://github.com/openclaw/openclaw/issues/180508)，再处理 P1 [#182369](https://github.com/openclaw/openclaw/issues/182369)、[#179698](https://github.com/openclaw/openclaw/issues/179698)、[#211588](https://github.com/openclaw/openclaw/issues/211588)、[#219387](https://github.com/openclaw/openclaw/issues/219387)；安全/数据丢失相关 #59149、#150635、#184894 需明确 owner；高评论 #164294、#191944 应给出 maintainer 结论或拆分后续工作。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比（2026-12-17）

> 数据口径：以下“Issues/PR 数”均为过去 24 小时更新量，不等同于项目总存量。除 OpenClaw、Zeroclaw 外，其余 5 个项目摘要生成失败，无法纳入定量对比；相关结论仅基于可观测样本。

## 1. 生态全景

可观测样本显示，个人 AI 助手/自主智能体开源生态仍处高活跃扩张期，但竞争焦点正从“功能覆盖”转向“可靠性、数据正确性与可运维性”。OpenClaw 以 24h 500 条 Issue/500 条 PR 更新、2 个版本和单版本 49 contributors 维持生态核心地位，呈现平台型项目“高吞吐与高债务并存”。Zeroclaw 开发输入充足（23 条 Issue/50 条 PR 更新）但 PR 合并率仅约 8%，S0 memory 数据丢失与 P1 上下文一致性问题暴露基础设施补课压力。两个可观测项目共同暴露 memory/检索、长会话上下文、通道投递、更新部署、多 agent 权限等系统性痛点，说明智能体平台进入“稳定性决定采用”的阶段。其余 5 个项目数据不可得，整体成熟度呈“头部质量巩固、中小项目快速迭代”的分层态势。

## 2. 各项目活跃度对比

| 项目 | 24h Issues 更新（活跃/新开、关闭） | 24h PR 更新（待合并、合并/关闭） | Release 情况 | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500（252、248） | 500（274、226） | 2 个：`v2026.12.15-beta.2`、`v2026.12.13` | 高活跃、高吞吐；稳定性债务与待合并积压仍重，P0/P1 未闭环 |
| **Zeroclaw** | 23（22、1） | 50（46、4） | 0 个 | 开发活跃但合并吞吐低（合并/关闭率约 8%）；S0/S1 风险集中 |
| **PicoClaw** | 摘要失败，不可得 | 摘要失败，不可得 | 不可得 | 无法评估 |
| **QwenPaw** | 摘要失败，不可得 | 摘要失败，不可得 | 不可得 | 无法评估 |
| **hermes-agent** | 摘要失败，不可得 | 摘要失败，不可得 | 不可得 | 无法评估 |
| **AstrBot** | 摘要失败，不可得 | 摘要失败，不可得 | 不可得 | 无法评估 |
| **DeepSeek Harness** | 摘要失败，不可得 | 摘要失败，不可得 | 不可得 | 无法评估 |

**对比要点**：可观测样本中，OpenClaw 的 24h Issue/PR 更新量约为 Zeroclaw 的 21.7 倍/10 倍；OpenClaw PR 合并/关闭率约 45.2%，Zeroclaw 约 8%。OpenClaw 发布节奏明显更快，Zeroclaw 则表现为“贡献输入充足、评审合并瓶颈突出”。

## 3. OpenClaw 在生态中的定位

**优势**：OpenClaw 是当前可观测样本中的平台型核心参照。其 24h 完成 248 个 Issue 关闭、226 个 PR 合并/关闭，并发布 2 个版本；`v2026.12.13` 汇总 162 commits、121 PRs、49 contributors，社区规模与维护吞吐显著领先。功能面覆盖 Gateway、Control UI、多通道、cron、memory、plugins/skills、multi-agent、mobile、Talk 等，属于“全栈个人 AI 助手/网关平台”。

**技术路线差异**：OpenClaw 以 Gateway 为中心，强调消息投递去重、定时任务回传、命名会话、SQLite 状态库/WAL、插件/技能生态和多 agent 协作；Zeroclaw 更偏自托管纵深，围绕 SOP run、Goal V1、memory 后端（Qdrant/SQLite/Markdown/Hindsight）、MCP transport、webapp chat channel 和审批安全展开。简言之，OpenClaw 胜在“平台宽度与社区规模”，Zeroclaw 更聚焦“自托管通道与 memory/工作流纵深”。

**社区规模对比**：OpenClaw 单版本 49 contributors、24h 500/500 的 Issue/PR 更新量，远超 Zeroclaw 的 23/50；其余项目数据不可得。OpenClaw 已形成较完整的分诊标签和发布节奏，但 274 个待合并 PR、P0/P1 长期开放、`needs-product-decision` 堆积表明其治理瓶颈从“缺贡献”转为“缺决策与审查吞吐”。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 / 证据 |
|---|---|---|
| **Memory 与检索可靠性** | OpenClaw、Zeroclaw | OpenClaw：#150635 短期回忆淘汰阻碍 dreaming 晋升、#170997 CJK bigram、#223912 Knowledge 整合；Zeroclaw：#13377 Qdrant 更新丢数据 S0、#13379 reindex 恢复旧数据、#13412 并发配额突破、#13390/#13389 Markdown 路径/编码问题、#13369 Hindsight 后端 |
| **长会话上下文压缩** | OpenClaw、Zeroclaw | OpenClaw：#221329 短聊天重复 compaction、#197374 compaction 超时与质量守卫不可解释；Zeroclaw：#10780 token-budget 主动压缩缺失、#13123 相关 PR 关闭 |
| **消息投递与通道可靠性** | OpenClaw、Zeroclaw | OpenClaw：beta 版投递去重、#183048 `unknown_after_send` 无 CLI、#192688 群聊空 final 误发；Zeroclaw：#11553 Signal 消息拆分/附件丢失、webapp channel 系列 #13313 等 |
| **更新/部署稳定性** | OpenClaw、Zeroclaw | OpenClaw：#169844 Windows 更新卡 Activating P0、#181662 npm 更新停机约 19 分钟、#221541 Linux profile service 兼容；Zeroclaw：#13453 Scoop 降级、#11943 Docker tag 防护、#11829 macOS 公证插件可用性 |
| **多 Agent 权限与安全审计** | OpenClaw、Zeroclaw | OpenClaw：#59149 per-agent session visibility、#223843 受信 agent 代发、#184894 安全/数据丢失审计；Zeroclaw：#13427 Telegram approval callback 执行未展示 action、#8794 运行时上下文需可审计 |
| **自托管资源约束与可运维性** | OpenClaw、Zeroclaw | OpenClaw：#192547 ARM64 1 GiB OOM、#182369 RSS 每小时增长、#164294 WAL checkpoint 阻塞；Zeroclaw：#12767 MCP 瞬时失败但 `/health` 仍绿、#13259 `--config-dir` 被忽略、#13217 自托管图像端点 |
| **插件/技能加载性能与隔离** | OpenClaw、Zeroclaw | OpenClaw：#211588 插件加载主线程停顿 2.5–11.7 秒、#212372/#212373 技能加载；Zeroclaw：#13422 skills 与 core tools 解耦、插件可用性议题 |
| **可观测性与错误语义** | OpenClaw、Zeroclaw | OpenClaw：#167609 Code Mode guest TypeError 报为 `internal_error`、#183048 出站队列无 CLI；Zeroclaw：#12767 健康检查失真、#8794 上下文不可见/不可恢复 |

**判断**：两个可观测项目的共同信号是“基础可靠性优先于功能扩张”。memory 正确性、上下文预算、通道幂等、更新回滚、多 agent 权限和可观测性，正在从边缘问题上升为平台采用门槛。

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手/网关平台：多通道、Control UI、cron、memory、plugins/skills、multi-agent、mobile、Talk | 自托管个人/团队、多 agent 与多通道部署者、插件/技能贡献者 | Gateway 中心 + Control UI + SQLite 状态库/WAL + 定时任务回传 + 命名会话 + 插件/技能 + 多通道 |
| **Zeroclaw** | 自托管通道与工作流纵深：SOP、Goal V1、多 memory 后端、MCP、webapp chat channel、审批安全 | 自托管多通道用户、SOP/Goal 工作流与多 memory 后端需求者、审批安全敏感场景 | SOP run revisions + Goal V1 依赖链 + memory backends（Qdrant/SQLite/Markdown/Hindsight）+ MCP transport + webapp channel + 审批 callback |
| **PicoClaw / QwenPaw / hermes-agent / AstrBot / DeepSeek Harness** | 摘要失败，无法评估 | 无法评估 | 无法评估 |

**关键差异**：OpenClaw 走“平台宽度 + 社区规模 + 生态整合”路线，功能覆盖广、发布节奏快，但稳定性债务和审查积压更重；Zeroclaw 走“自托管纵深 + memory/工作流/审批”路线，问题更集中在数据正确性、运行时上下文一致性和 XL PR 评审链。其他项目因数据缺失，暂不能做可靠差异化判断。

## 6. 社区热度与成熟度

**热度分层**：
- **第一层：OpenClaw**——极高热度。24h 500 条 Issue/500 条 PR 更新、2 个 Release、单版本 49 contributors，属于生态头部。
- **第二层：Zeroclaw**——中高热度。23 条 Issue/50 条 PR 更新，但 46 条待合并、0 Release，贡献输入与合并吞吐不匹配。
- **第三层：其余 5 个项目**——摘要失败，无法分层。

**成熟度判断**：
- **OpenClaw**：社区规模与治理标签较成熟，发布和分诊体系运转中，处于“平台化成熟 + 质量巩固未完成”阶段。今日 45.2% 的 PR 合并/关闭率说明吞吐强，但 274 条待合并和 P0/P1 开放问题仍构成稳定性风险。
- **Zeroclaw**：更接近“快速迭代 + 基础设施补课”阶段。今日 PR 合并/关闭率仅 8%，S0 memory 数据丢失、S1 上下文一致性、S0/S1 未闭环，说明质量门槛尚未稳定。
- **其他项目**：无法判断。

## 7. 值得关注的趋势信号

1. **可靠性成为智能体平台的核心竞争力**：memory 事务性、幂等投递、WAL/DB 锁、状态恢复正取代单纯功能数量成为采用关键。开发者应优先建设持久化队列、事务写入、迁移/回滚和故障注入测试。
2. **长会话上下文管理进入“可预测预算”阶段**：token budget、compaction timeout、质量守卫、短聊天重复压缩等诉求表明，用户需要可解释、可配置的上下文保留策略，而非黑盒压缩。
3. **通道生态从“接通”走向“消息语义可靠”**：去重、附件保留、debounce、`unknown_after_send` durable marker、审批 callback 可信展示，说明多通道竞争已进入幂等与审计层面。
4. **多 agent 权限与执行 provenance 上升**：per-agent session visibility、受信 agent 代发、执行来源审计、审批展示一致性，表明企业/多 agent 部署不再满足于全局开关，最小权限与审计日志将成为标配。
5. **自托管运维门槛是采用阻力**：ARM64 1 GiB OOM、RSS 增长、更新停机 19 分钟、Windows/macOS 更新失败等信号说明，资源限额、健康检查、低停机更新和回滚能力是自托管产品化的必答题。
6. **Memory 后端多元化但正确性优先**：Qdrant/SQLite/Markdown/Hindsight 并行探索，但 clear/reindex 一致性、并发配额、编码/路径兼容、写入失败丢数据等问题提示“后端可插拔”必须建立在事务语义和一致性测试之上。
7. **社区治理瓶颈从“贡献不足”转向“审查与决策吞吐”**：OpenClaw 274 条待合并、Zeroclaw 46 条待合并、XL PR 依赖链和 `needs-product-decision` 堆积，建议维护者拆分 PR、明确 owner、建立分诊 SLA，否则积压会放大稳定性风险。
8. **国际化与检索仍是被低估的增量需求**：CJK bigram、非 en-US 语音等诉求表明，多语言 tokenizer、语音配置和区域化体验将影响个人 AI 助手的实际可用性。

**对开发者的参考价值**：2026-12-17 的信号很明确——智能体平台竞争已进入“基础可靠性 + 可运维性 + 安全审计”阶段。功能广度不再是唯一护城河；优先投资状态一致性、可观测性、权限模型、更新体验和 memory 正确性，才能承接多 agent 与自托管规模化。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-17）

## 1. 今日速览

过去24小时 Zeroclaw 无新版本发布；Issue 更新 23 条（活跃/新开 22，关闭 1），PR 更新 50 条（待合并 46，合并/关闭 4），开发活跃度维持高位，但合并吞吐偏低（已合并/关闭仅占 PR 更新的 8%）。高优先级风险集中在 agent 运行时上下文一致性（[#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)、[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)）与 memory 数据正确性（[#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) S0、[#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379)、[#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412)、[#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390)、[#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389)）。今日已知关闭项为 Issue [#11944](https://github.com/zeroclaw-labs/zeroclaw/issues/11944) 与 PR [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123)，增量有限；PR 侧大型 webapp channel 系列与 Goal V1 依赖链仍在排队。整体健康度：开发活跃、评审/合并瓶颈明显，稳定性与数据安全问题需优先处理。

## 2. 版本发布

过去24小时无新版本（0 个），Releases 无更新，无破坏性变更或迁移注意事项。参考：[Releases](https://github.com/zeroclaw-labs/zeroclaw/releases)

## 3. 项目进展

今日可确认的关闭/合并增量较少，项目整体推进有限：

- **Issue [#11944](https://github.com/zeroclaw-labs/zeroclaw/issues/11944) 已关闭**：在 SOP run 的 start 回滚时清理 `SopEngine::run_revisions` 条目，减少陈旧 revision 状态残留。该问题为 #11861 的后续，属于运行时一致性清理。
- **PR [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) 显示 CLOSED**：`feat(runtime): opt-in turn-end summary compaction`，尝试增加可选的回合末摘要压缩。该 PR 与 [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 的上下文压缩诉求相关，但状态为关闭而非明确合并，不能视为该功能已落地；更可能意味着方案仍需收敛。
- **待合并中的重要修复/功能 PR**：memory reindex 修复 [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399)、SQLite memory 配额边界修复 [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393)、skills 与 agent/core tools 解耦 [#13422](https://github.com/zeroclaw-labs/zeroclaw/pull/13422)、私有 webapp chat channel MVP [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)、Hindsight memory backend [#13369](https://github.com/zeroclaw-labs/zeroclaw/pull/13369)、出站媒体 caption 合并 [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)。
- **健康度判断**：50 条 PR 更新中 46 条待合并，说明贡献输入充足，但 review/merge 吞吐是当前主要瓶颈；在无新版本发布的情况下，项目向前推进主要依赖这些待合并 PR 的后续收敛。

## 4. 社区热点

Issue 侧讨论最活跃的仍是长期高优问题；PR 侧评论数据未提供，以下按更新活跃度、体量与影响面选取。

- **[#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)（10 条评论，P1，risk:high）**：web dashboard 中停止 agent 工作会抹掉已发生的 tool calls 与 thinking，下一次消息看不到该步骤。诉求是运行时状态与上下文记录必须可审计、可恢复，属于 S1 workflow blocked。该问题自 2026-07-07 持续至今，是社区最集中的稳定性痛点。
- **[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)（6 条评论，P1，status:in-progress）**：恢复基于 token budget 的主动上下文压缩；`context_compression` 被移除后，`keep_recent`/`collapse_tool_results` 处于无效状态。背后是长会话成本、上下文溢出与历史保留策略的诉求。
- **[#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)（4 条评论，P2）**：Signal 等通道会把一次用户动作拆成多条入站消息，现有全局 debounce 默认关闭、只保留首条附件。诉求是按通道可靠合并消息并保留附件。
- **[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217)（3 条评论）**：为 `image_gen` 增加 OpenAI-compatible images endpoint，支持自托管图像服务器及生成/编辑。反映自托管与多 provider 灵活性的需求。
- **[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)（2 条评论）**：v0.9.2 / schema V4 下切换 agent 模型并更新实时设置；提到两个模型 PR 与部分配置变更已在 review，额外 listener stack 仍为 draft。这是下一版本路线图的重要信号。
- **PR 侧热点**：私有 webapp chat channel 系列 [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)、[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)、[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316)、[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315) 均为 XL，今日持续更新；Goal V1 依赖链 [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886)、[#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885)、[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) 等仍以 draft/依赖形式存在，体量大、评审周期长。

## 5. Bug 与稳定性

按严重程度排列今日更新/活跃的 Bug：

| 严重度 | Issue | 问题摘要 | 修复 PR 状态 |
|---|---|---|---|
| S0 数据丢失/安全风险 | [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) | Qdrant memory 更新先删旧 note 再写新 note，写入失败会丢数据 | 未见直接 fix PR |
| S1 workflow blocked | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 停止 agent 中途工作会从上下文抹掉 tool calls 与 thinking | 未见 fix PR；P1 长期未收敛 |
| S1 workflow blocked | [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) | Gemini prompt-based tool calling 顶层 tool arguments 被静默丢弃 | 新报，未见 fix PR |
| S2 degraded | [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) | shell tool 中运行的 `zeroclaw` 命令忽略 `--config-dir`，回退到 `~/.zeroclaw` | 未见 fix PR |
| S2 degraded | [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) | 通道启动时 MCP 瞬时失败（429/503/连接拒绝）导致 agent 直到重启前无 MCP 工具，`/health` 仍绿 | 未见 fix PR |
| S2 degraded | [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) | PairingDialog 仍限制 6 位，而默认 PairingCodePolicy 为 32 位 | 未见 fix PR |
| S2 degraded | [#13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) | shell policy 拒绝 body 含括号、glob 或 `$VAR` 的 quoted heredoc | 未见 fix PR |
| S2 degraded | [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) | 并发 memory store 可突破 `max_entries_per_category`/`namespace` 配额 | 相关 PR [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393) 处理配额满时就地更新，但非并发竞态直接修复 |
| S2 degraded | [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) | SQLite memory clear 后 `memory reindex` 从旧 snapshot 恢复已清除条目 | 已有直接修复 PR [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) |
| S2 degraded | [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) | 重试旧 release 可能把 Scoop bucket 降级 | 新报，未见 fix PR |
| S2 degraded | [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) | Markdown memory backend 的 `memory list` 读取 `data_dir`，不显示 agent workspace 中的存储 | 未见 fix PR |
| S2 degraded | [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) | 日日志保存为 UTF-16LE 会使 Markdown memory list 失败，即使只列 Core | 未见 fix PR |
| 未标注（审批/安全风险） | [#13427](https://github.com/zeroclaw-labs/zeroclaw/issues/13427) | Telegram approval callback 会执行卡片上从未展示过的 action | 新报，未见 fix PR |
| 未标注 | [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) | Streamable HTTP MCP transport 把 notification 当作 response 解析 | 新报，未见 fix PR |

稳定性判断：memory 后端问题密集，涵盖 Qdrant 数据丢失、SQLite snapshot 回滚、Markdown 路径/编码、并发配额；其中 [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) 为 S0，应优先于普通功能 PR。运行时上下文问题 [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) 与 [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) 均为 S1，影响工作流连续性。

## 6. 功能请求与路线图信号

- **v0.9.2 明确目标：[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)**。支持切换 agent 模型、更新实时设置，schema V4；Issue 明确“v0.9.2 target”，且模型 PR 与部分配置变更已在 review。最可能进入下一版本。
- **上下文压缩：[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)**。P1、accepted、in-progress，但相关 PR [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) 已关闭。诉求强，方案仍在收敛；是否进入下一版本取决于替代 PR 是否出现。
- **通道消息合并：[#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)**。P2 accepted，针对 Signal 文件+评论拆分、附件保留。若维护者排期，可能进入 v0.9.x 的通道可靠性改进。
- **图像生成 OpenAI-compatible endpoint：[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217)**。自托管图像服务器诉求清晰，但暂无可见 PR，短期落地概率低于 v0.9.2 明确项。
- **Dashboard 代码块复制按钮：[#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452)**。小体量 UX 改进，适合作为 quick win。
- **私有 webapp chat channel 系列 PR**：[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313) MVP、[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330) PWA、[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316) 历史保留、[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315) Markdown。若合并，将显著扩展自托管通道能力，但均为 XL，评审周期可能较长。
- **Hindsight memory backend：[#13369](https://github.com/zeroclaw-labs/zeroclaw/pull/13369)**。可选后端、独立/定时 retention，属于 memory 架构扩展，短期更可能作为实验性能力。
- **Goal V1 大型依赖链**：[#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886)、[#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885)、[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) 等。多数为 draft 且相互依赖，属于中长期架构路线，不宜期待下一版本完成。

## 7. 用户反馈摘要

从 Issue 描述与标签提炼，真实痛点集中在“正确性、可恢复性与自托管边界”：

- **上下文一致性不可接受**：[#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) 中用户明确表示停止 agent 后，工具调用和思考“像从未发生”，直接影响后续消息与工作流信任；[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 反映长会话缺少 token budget 驱动的主动压缩，用户需要可预测的上下文保留策略。
- **Memory 后端可靠性是最大不满意来源**：[#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) 的 Qdrant 更新丢数据为 S0；[#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) 的 clear 后 reindex 恢复旧数据、[#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) 的并发配额突破、[#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) 的 workspace/data_dir 不一致、[#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) 的 UTF-16LE 编码失败，均说明用户在多后端、多平台编辑场景下对“写入即正确”有强需求。
- **通道体验与审批安全**：[#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) 的 Signal 消息拆分与附件丢失影响真实沟通；[#13427](https://github.com/zeroclaw-labs/zeroclaw/issues/13427) 的 Telegram 审批 callback 执行未展示 action，涉及审批可信度；[#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) 的 6 位/32 位配对码不一致是明显的 UI 与策略脱节。
- **自托管与本地配置细节**：[#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) 中 shell tool 忽略 `--config-dir`，[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) 希望接入自托管图像服务，[#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) 出现在 Kubernetes 多 daemon 场景，说明自托管用户对配置隔离、健康检查和启动韧性要求高。
- **满意度信号**：数据中无明显正向点赞或满意反馈；Top Issue 点赞均为 0，评论集中在缺陷复现与边界条件。功能广度（通道、memory 后端、插件、自托管）被使用，但用户对静默失败、数据丢失和 UI/策略不一致的不满意度较高。

## 8. 待处理积压

以下为长期未收敛或影响面较大的条目，建议维护者优先分配 review/排期：

| 条目 | 持续时间/状态 | 关注理由 |
|---|---|---|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 2026-07-07 创建，P1，10 条评论 | 最长期的高优运行时上下文问题，S1 workflow blocked，至今无 fix PR |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | 2026-09-11 创建，P1，in-progress，6 条评论 | token-budget compaction 缺失；相关 PR 关闭，需明确替代方案 |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | 2026-10-06 创建，P2 accepted，4 条评论 | Signal 消息合并与附件保留，影响通道可靠性 |
| [#11829](https://github.com/zeroclaw-labs/zeroclaw/issues/11829) | 2026-10-17 创建，release:v0.9.1 | macOS 公证桌面应用中插件是否可用、是否需要 JIT entitlement；影响插件承诺 |
| [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) | 2026-10-22 创建，0 评论 | Docker Publish 手动 dispatch 可能推送非 release tag，CI 防护缺口 |
| Goal V1 依赖链 [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886)、[#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885)、[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) 等 | 2026-10-19 起，draft/依赖 | 大量 XL PR 相互依赖，评审链路长，容易形成合并瓶颈 |
| webapp channel 系列 [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)、[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)、[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316)、[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315) | 2026-12-13 起，XL | 功能完整但体量大，需尽快明确合并顺序与拆分策略 |
| Hindsight memory [#13369](https://github.com/zeroclaw-labs/zeroclaw/pull/13369) | 2026-12-14 起，XL | 新 memory 后端，影响面大，需架构与安全评审 |

**维护建议**：优先处理 S0/S1 与 memory 正确性修复（[#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377)、[#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379)、[#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)、[#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458)），同时为长期 P1 [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)/[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 指定明确 owner 与里程碑；对 XL PR 链建立拆分/合并顺序，否则 46 条待合并 PR 将继续放大评审积压。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

⚠️ 摘要生成失败。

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