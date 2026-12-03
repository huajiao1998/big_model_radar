# OpenClaw 生态日报 2026-12-04

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-03 21:15 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-04

> 数据窗口：过去 24 小时 ｜ 数据源：GitHub Issues / PR / Releases 快照
> 说明：PR 列表的评论数字段在本次数据中缺失（显示为 `undefined`），因此 PR 热度以标签、影响面和变更规模综合判断；Release 正文在数据中被截断。

---

## 1. 今日速览

- **活跃度处于高位**：24 小时内 Issues 与 PR 各更新 500 条，属于典型的"高吞吐日"；Issues 侧新开/活跃 420 条、关闭 80 条，PR 侧合并/关闭 215 条、待合并 285 条。
- **发布节奏正常**：发布补丁版 `v2026.12.2`，主题集中在"更新流程的健壮性"（磁盘紧张场景、插件通告阻塞、服务账号所有权），与长期设计议题 #204775（110 条评论，今日讨论量第一）形成"设计—落地"闭环。
- **合并侧以小型修复为主**：今日活跃 PR 中大量为 XS/S/M 规模的定点修复（Web UI、WearOS、iOS 测试、cron、模型路由），由 `roboclaw-bot` 与核心维护者 `obviyus` 推动，评审链路自动化（ClawSweeper 标签）运转良好。
- **隐忧在积压侧**：285 条 PR 待合并，说明合并队列压力大于产出速度；50 条高热 Issue 中仅 5 条今日关闭（10%），且多条 7—9 月创建的 Issue 仍带 `stale` 标签处于开放状态。
- **健康度判断**：**交付健康、清理偏慢**。修复供给充足，但"更新可靠性"与"Gateway 主线程阻塞"两类架构级问题已连续数月占据高优先级席位，属于需要专项投入的系统性风险。

---

## 2. 版本发布

### v2026.12.2（补丁版本）

- 发布页：https://github.com/openclaw/openclaw/releases
- 配套发布说明 PR：[#211024 docs: add 2026.12.2 patch release notes](https://github.com/openclaw/openclaw/pull/211024)（仍为 Draft，基于 `release/2026.12.2` @ `8c9b2cb02e`，基线 `v2026.12.1` @ `6a27c358fd`，含 113 个 canonical units）

**更新内容（Highlights）**

| 方向 | 变化 | 关联 PR |
|---|---|---|
| 就地更新 | 更新不再要求对 state 做完整副本，磁盘紧张环境下可完成升级 | #207448、#207563 |
| 更新收尾 | 插件通告（plugin advisories）不再阻塞更新最终化 | #207640 |
| 服务安装 | 服务账号安装时给出安全的所有权（ownership）指引 | #21025x（数据截断） |

**破坏性变更**：发布说明与配套 PR 均将其定性为 **patch release**，未声明破坏性变更或强制迁移步骤。

**迁移注意事项（基于变更语义的运维建议）**

1. **以服务账号运行的实例**：本次引入"所有权指引"，建议升级后核对 `~/.openclaw` 及其子目录（`state/`、`plugins/`）的属主与权限，避免 Gateway 与 CLI 以不同用户运行时出现权限/租约争用（相关历史问题见 #159094）。
2. **磁盘余量紧张的节点**：不再需要全量 state 副本，升级前的磁盘余量要求下降，但仍建议保留一份基线备份；备份/主线合并 PR [#211743](https://github.com/openclaw/openclaw/pull/211743) 正在推进中。
3. **存在未收敛插件迁移的实例**：更新收尾不再被插件通告阻塞，但这意味着"插件迁移未完成"可能不再阻断激活流程，升级后应主动检查插件 schema 版本（对照 #167557、#194655 的症状）。

---

## 3. 项目进展

今日合并/关闭的 215 条 PR 以"减小摩擦 + 收敛状态机"为主线。按主题归纳：

**更新与状态机（承接发布主题）**
- [#211653 fix(state): give the agent reader floor one owner](https://github.com/openclaw/openclaw/pull/211653) — 将 `schema_meta.min_reader` 的多处独立写入收敛为单一所有者，直接针对 SQLite/PostgreSQL 迁移期间读版本下限错乱的根因。
- [#209992 fix: apply Gateway log level changes to SQLite workers](https://github.com/openclaw/openclaw/pull/209992) — 关闭 #209610，日志级别热更新可下发到保留的 SQLite worker。
- [#211024](https://github.com/openclaw/openclaw/pull/211024) — 发布说明文档化。

**安全与权限边界（今日最值得关注的一类）**
- [#211740 fix: only open granted private repositories for people with GitHub access](https://github.com/openclaw/openclaw/pull/211740) — **P1 / security-sensitive**：修复"角色 `projects` 授权即等于可读私有仓库"的越权路径，原先无 `operator.write` 的被邀用户可读取私有代码库。
- [#211667 feat: set session-tool visibility per agent](https://github.com/openclaw/openclaw/pull/211667) — 会话工具可见性从全局下沉到按 agent 配置（需安全评审，标记 compatibility 风险）。
- [#211746 fix(mcp): trust openWorldHint:false only from local stdio servers](https://github.com/openclaw/openclaw/pull/211746) — 修正 MCP 的"外部内容污染"判定，本地 stdio 服务器结果不再一律污染整轮。
- [#211728 fix(voice-call): decide restored inbound calls with the first-webhook admission](https://github.com/openclaw/openclaw/pull/211728) — 网关重启后恢复的来电补上入站准入校验（此前只校验 owner/呼叫 ID/时长）。

**模型与路由正确性**
- [#211734 fix(models): use the configured provider for bare model IDs](https://github.com/openclaw/openclaw/pull/211734) — 修复裸模型 ID（如 `qwen3:8b`）被错误写入 OpenAI 路由导致下一轮 unknown-model。
- [#211742](https://github.com/openclaw/openclaw/pull/211742) / [#211730](https://github.com/openclaw/openclaw/pull/211730) / [#211732](https://github.com/openclaw/openclaw/pull/211732) — 将 prepared model profile 的默认值贯通到 catalog 行、Muse Spark 1.3、MiniMax M3.1 Flash（关联 openclaw/rfcs#18）。
- [#211727 fix(agents): bound harness tool error text once, like results](https://github.com/openclaw/openclaw/pull/211727) — 统一 Codex / Agents API 的工具错误文本截断策略。

**多端体验**
- [#211745](https://github.com/openclaw/openclaw/pull/211745)（Web UI 队列消息编辑不跳位）、[#211744](https://github.com/openclaw/openclaw/pull/211744)（插件/技能目录滚动加载）、[#211733](https://github.com/openclaw/openclaw/pull/211733)（WearOS 重试后无法再发消息）、[#211736](https://github.com/openclaw/openclaw/pull/211736)（大段粘贴后 ACP 会话无法重开）、[#211690](https://github.com/openclaw/openclaw/pull/211690)（侧栏运行徽标计数）。

**进度评估**：本轮推进集中在"正确性与边角摩擦"，没有大型能力上线；架构级问题（见 §5）仍以 Issue 形式存在，尚未出现对应的大 PR，因此**项目整体向前迈进约 0.3 个版本当量**——稳健但非跃迁。

---

## 4. 社区热点

| 排名 | 议题 | 热度 | 诉求分析 |
|---|---|---|---|
| 1 | [#204775 Design: prepared-release updates (state, ownership and plan)](https://github.com/openclaw/openclaw/issues/204775) | 110 评论，P2 | 更新路径的"总设计文档"。它把更新拆成 state / ownership / plan 三层，今日发布的 v2026.12.2 正是该设计的第一批落地。**诉求：用户要的是"点了 Update 就一定能回来"的确定性**，而不是一堆边界条件说明。 |
| 2 | [#160959 [Bug][P0] Gateway blocks for minutes while capturing large external plugins](https://github.com/openclaw/openclaw/issues/160959) | 88 评论，P0 / crash-loop | 2026.9.6 引入插件生成捕获后的回归：大依赖树的插件会让 Gateway 事件循环停摆数分钟，且每次 prepared runtime 重新发布都会复发。**诉求：插件系统与主线程必须解耦**，这是当前最贵的架构债。 |
| 3 | [#164294 Gateway state DB WAL auto-checkpoint never completes](https://github.com/openclaw/openclaw/issues/164294) | 45 评论，P2 | 进程内 reader 长期钉住 WAL，`consecutiveBlocked` 持续增长，`logFrames` 已达 17091。**诉求：可观测的存储健康度**——用户能看见"堵了"，但没有任何自愈手段。 |
| 4 | [#150635 short-term recall retention evicts recalled entries nightly](https://github.com/openclaw/openclaw/issues/150635) | 33 评论，P2 / data-loss | 512 条上限的短期记忆每晚被零召回条目挤占，dreaming 深度阶段永远无法 promote。**诉求：记忆系统的容量策略需要按价值而非按时间淘汰。** |
| 5 | [#192547 Reduce Gateway startup memory on constrained ARM64 hosts](https://github.com/openclaw/openclaw/issues/192547) | 31 评论，P2 | 1 GiB cgroup 下能 ready、却在首个真实模型响应前 OOM。**诉求：边缘/家用设备（NAS、树莓派级）是真实部署场景，不是实验室配置。** |

**趋势观察**：今日热度榜前五全部是"运行时可靠性"议题（更新、启动、存储、记忆、内存），而非功能诉求。这说明核心用户群已从"试用者"转为"生产部署者"，其评价标准正从"能不能做"转向"会不会在我睡觉时挂掉"。

---

## 5. Bug 与稳定性

### P0（需当日关注）

| 议题 | 症状 | Fix PR 状态 |
|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway 捕获大型外部插件时阻塞数分钟（2026.9.6 回归） | 无（`no-new-fix-pr`），需产品/架构决策 |
| [#126821](https://github.com/openclaw/openclaw/issues/126821) | WSL2 下全新重建的 SQLite 15–24 小时内出现 freelist 计数错误，5 天 5 次，含"瘫痪但不退出"模式 | 无 |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) | Codex protected continuation 在存在 OAuth device-login 等待进程时永久阻断后续消息（2026.11.1） | 有 linked PR（开放中） |
| [#157177 → #137177](https://github.com/openclaw/openclaw/issues/137177) | 内置 `@wecom/wecom-openclaw-plugin@2026.7.2` 无法安装 | 无，`needs-info` |
| [#167406](https://github.com/openclaw/openclaw/issues/167406) | Windows MSIX 下启用 Codex 插件导致 Gateway 启动反复就绪超时、主线程饥饿 | 无 |

### P1（近一周内需排期）

- [#154812](https://github.com/openclaw/openclaw/issues/154812) — V8 堆外 RSS 失控至 9.32 GiB 触发宿主 OOM 且关停超时（2026.9.5，Linux x64）。
- [#205402](https://github.com/openclaw/openclaw/issues/205402) — Docker 2026.11.8→2026.11.10 升级后 entrypoint doctor 卡在 "Database engines"，网关永不监听。
- [#194655](https://github.com/openclaw/openclaw/issues/194655) — 更新以 `state-migrated-no-rollback` 结束且网关停机（workboard 插件预期 schema 38、实际 0）。**与今日发布主题直接相关，建议优先验证。**
- [#166641](https://github.com/openclaw/openclaw/issues/166641) — `web_fetch` 冷回退在主线程同步捕获无关插件，造成存活探测延迟（已有 linked PR）。
- [#196199](https://github.com/openclaw/openclaw/issues/196199) — 2026.10.10 起原生 Codex helper 完成回调约每次失败一次，导致父会话暂停、用户被锁在助手外。
- [#167557](https://github.com/openclaw/openclaw/issues/167557) — 延迟插件数据/设置迁移永不收敛（"managed handoff lease database identity changed"）。
- [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm 全局安装更新时网关停机约 19 分钟，且每次发布恶化。
- [#134993](https://github.com/openclaw/openclaw/issues/134993) — 大型 skill/agent fleet 下文件系统发现进入忙循环，吃满一核（macOS arm64）。
- [#131768](https://github.com/openclaw/openclaw/issues/131768) — Android Talk 在 agent 使用工具或长等待后掉线。
- [#135704](https://github.com/openclaw/openclaw/issues/135704) — iMessage `reply_to_guid` 反射绕过回声缓存，可能被当作新入站消息处理。

### 今日关闭（正向信号）

[#201468](https://github.com/openclaw/openclaw/issues/201468)（P0，macOS 启动告警给出通用凭据恢复步骤）、[#160719](https://github.com/openclaw/openclaw/issues/160719)（`sessions.delete` 假成功、僵尸 `session_windows` 行）、[#164065](https://github.com/openclaw/openclaw/issues/164065)（Telegram `requireMention` 未拦截裸斜杠命令）、[#162026](https://github.com/openclaw/openclaw/issues/162026)（Dia 标签页共享挂起）、[#143206](https://github.com/openclaw/openclaw/issues/143206)（dreaming 失败仍记为 OK 且不重试）。

**小结**：今日无新增 P0 议题（榜单上的 P0 均为存量），关闭了 1 个 P0，说明**回归防线尚可，但存量高危项消化缓慢**。

---

## 6. 功能请求与路线图信号

| 需求 | 议题 | 相关 PR | 纳入下一版概率 |
|---|---|---|---|
| 按 agent 配置会话工具可见性 | 关联 #59149 → PR [#211667](https://github.com/openclaw/openclaw/pull/211667) | 已有实现 | **高**（需通过安全评审；`merge-risk: compatibility`） |
| 模型 profile 默认值贯通（Muse / MiniMax / catalog 行） | RFC openclaw/rfcs#18 | [#211742](https://github.com/openclaw/openclaw/pull/211742)、[#211730](https://github.com/openclaw/openclaw/pull/211730)、[#211732](https://github.com/openclaw/openclaw/pull/211732) | **高**（系列 PR 已就位，前置 #211655 已合） |
| cron 结果标注来源作业 | #199588 | [#211616](https://github.com/openclaw/openclaw/pull/211616) | **高**（proof sufficient，等待作者回应） |
| MCP 服务器使用预注册 OAuth client | #116052 | [#203443](https://github.com/openclaw/openclaw/pull/203443) | **中**（XL 规模，`needs proof` + 安全评审，跨版本） |
| Skill Workshop 超大会话的上下文预算/跳过策略 | [#150238](https://github.com/openclaw/openclaw/issues/150238) | 无 | 中（`needs-product-decision`，18 评论） |
| 运维可覆盖模型请求失败的展示文案 | [#167341](https://github.com/openclaw/openclaw/issues/167341) | 无 | 中低（`fix-shape-clear` 但无 PR） |
| 统一会话命名 + 子代理会话生命周期模型 | [#103067](https://github.com/openclaw/openclaw/issues/103067) | 无 | 低（7 月提出，13 次更新仍无方案） |
| msteams 动态解析 SharePoint 站点 | [#136271](https://github.com/openclaw/openclaw/issues/136271) | 无 | 低 |
| Android 通知 QoL（会话感知/来源标签/跨设备抑制） | [#143387](https://github.com/openclaw/openclaw/issues/143387) | 无（作者已声明放弃推进） | 低 |
| Telegram `sendDice` 支持 | [#137110](https://github.com/openclaw/openclaw/issues/137110) | 无 | 低（P3） |

**路线图解读**：可预见的下一版（2026.12.x）将围绕**"模型 profile 体系收敛" + "权限粒度细化" + "cron/定时任务可解释性"**三条线。而用户呼声最高的记忆与上下文管理（#150635、#150238）仍缺少可执行方案，是路线图上的空白区。

---

## 7. 用户反馈摘要

**真实痛点**

1. **更新是最大的信任缺口。** #204775（110 评论）、#181662（停机 19 分钟且逐版恶化）、#194655（更新后 `state-migrated-no-rollback`、网关停机）、#167557（插件迁移永不收敛）指向同一件事：**用户不敢随手升级**。今日 v2026.12.2 正面回应了这一点（不再需要全量 state 副本、通告不阻塞收尾），但"回滚"能力仍缺位。
2. **"静默丢失"比崩溃更伤。** #125764（Telegram 出站单次失败即进死信、无重试无告警）、#155119（子代理最终答案被 retention 截断、`deliveryStatus` 卡 pending）、#198050（恢复成功的 cron 反被记为失败并重复报告）、#194662（通知唤醒虚构发件人并让主会话延续该虚构线程）。用户能接受报错，不能接受"看起来成功其实没送到"。
3. **可观测性缺口。** #127195（16 个调用点抛出字节完全相同的 `Session "..." changed while starting work. Retry.`，无 reason code）、#167609（Code Mode 把 guest TypeError 报成 `internal_error`，只能靠 `failurePhase` 区分）。**用户在生产里看到错误，却无法判断是谁的问题。**

**使用场景画像**

- 长期驻留的家庭/边缘服务器（ARM64 + 1 GiB cgroup，#192547；systemd user service，#154812），对启动内存与 CPU 空转极敏感（#154104：Matrix 4 个 E2EE 账号空转即占 50% CPU、52 MB/min 写盘）。
- 多智能体、显式 ownership 的工作区（#126360：`agents.ownership: "explicit"` 下 `AgentSelectionRequiredError` 刷屏），说明"多 agent 协作"已进入实际部署而非演示。
- 跨渠道客服/助理（Telegram、Discord、iMessage、msteams、语音通话），且普遍经过代理或网关（#125764 通过 HTTP 代理，导致瞬时网络失败）。
- 成本敏感的重度会话（#143017：实测 21.3M cache-write token，五种前缀重写路径），prompt cache 命中率已是**直接的成本议题**。

**满意/不满意**

- 满意：修复响应速度与小步快跑的发版节奏；自动化分诊（ClawSweeper）让问题状态透明。
- 不满意：高优先级问题"标签齐全但久悬不决"（#160959 自 9 月 29 日、#126821 自 8 月 20 日）；`stale` 标签被大量用于仍然有效的严重问题（#164294、#159094、#141172），容易被误读为"已不重要"。

**数据质量提示**：Issue #205007 内容为无关的安全恐慌叙述与外部链接，建议按垃圾信息/安全报告分流处理，避免占用安全评审资源。

---

## 8. 待处理积压

**长期未响应的高优先级 Issue**

| 议题 | 首次提出 | 滞留 | 风险 |
|---|---|---|---|
| [#126821 P0 SQLite 反复损坏](https://github.com/openclaw/openclaw/issues/126821) | 2026-08-20 | ~3.5 个月 | 数据丢失 + 网关"瘫痪不退出"，无 fix PR |
| [#160959 P0 插件捕获阻塞主线程](https://github.com/openclaw/openclaw/issues/160959) | 2026-09-29 | ~2 个月 | 88 条评论、无 fix PR，需架构决策 |
| [#143017 prompt-cache 前缀重写](https://github.com/openclaw/openclaw/issues/143017) | 2026-09-09 | ~3 个月 | 直接成本影响，23 条评论仍无 PR |
| [#103067 会话命名与子代理生命周期](https://github.com/openclaw/openclaw/issues/103067) | 2026-07-09 | ~5 个月 | 多端一致性地基，长期无方案 |
| [#113159 用量限制冷却忽略真实重置时间](https://github.com/openclaw/openclaw/issues/113159) | 2026-07-23 | ~4.5 个月 | 除 OpenAI/Codex 外全部退化为 30s→5min，UX 摩擦持续 |
| [#164294 WAL checkpoint 永不完成](https://github.com/openclaw/openclaw/issues/164294) | 2026-10-03 | ~2 个月 | 无自愈路径，被标 `stale` |

**PR 侧积压**

- 待合并 285 条，其中 `needs proof` / `waiting on author` 状态的 PR（如 [#211667](https://github.com/openclaw/openclaw/pull/211667)、[#203443](https://github.com/openclaw/openclaw/pull/203443)、[#211728](https://github.com/openclaw/openclaw/pull/211728)、[#211679](https://github.com/openclaw/openclaw/pull/211679)）占相当比例，说明瓶颈已从"写代码"转向"补证据与评审带宽"。
- [#211743 Backup/main before stable 2026.12.1](https://github.com/openclaw/openclaw/pull/211743) 为 XL 规模、`triage: blank-template` 且缺少 PR 上下文，建议尽快要求补充说明或关闭，避免阻塞合并队列。
- [#211024 发布说明 PR](https://github.com/openclaw/openclaw/pull/211024) 在 `v2026.12.2` 已发布后仍为 Draft，建议今日内定稿合并，否则版本历史会出现文档缺口。

**给维护者的三条建议**

1. **建立"更新可靠性"专项看板**，把 #204775 / #181662 / #194655 / #167557 与今日发布的 PR 串成一条可验证的验收链（含回滚演练）。
2. **清理 `stale` 标签语义**，对 P0/P1 且仍有复现证据的议题禁用自动 stale，避免高危项被淹没。
3. **为 #160959 指定架构 owner**，它与 #166641、#167406、#134993、#192547 共享同一根因族（主线程同步捕获 / 插件加载），一次性解决比五处打补丁更划算。

---

*报告生成时间：2026-12-04 ｜ 数据快照：OpenClaw GitHub 公共数据 ｜ 注：PR 评论数、Release 正文与部分 PR 编号在源数据中缺失或截断，相关结论已按可得证据限定范围。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告  
**数据窗口：2026-12-04 ｜ 样本：OpenClaw、Zeroclaw、PicoClaw、QwenPaw、hermes-agent、AstrBot、DeepSeek Harness**

> 说明：各项目数据口径不完全一致；PR 评论数在部分数据中缺失，DeepSeek Harness 未启用 Issues/PR，改用 Discussions 观察。以下结论以给定日报为边界。

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态已从“功能演示期”进入“生产可用性竞争期”：高频迭代项目普遍在 24 小时内产生数十至数百条 Issue/PR 更新，但合并队列、CI 与评审带宽成为共同瓶颈。竞争焦点正从“能否接入更多模型/渠道”转向**更新可靠性、长会话数据完整性、多 agent 安全边界、资源占用与可观测性**。插件生态和 MCP/多 provider 兼容仍是扩张主线，但插件治理、权限隔离与成本核算开始成为平台级门槛。整体呈现“头部项目高吞吐、长尾项目维护化、社区生态快于官方交付”的分层格局。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/活跃/关闭） | PR 更新（待合并/合并关闭） | Release | 活跃度 | 健康度评估 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 500（420/80） | 500（285/215） | v2026.12.2 补丁版 | 极高 | **交付健康、清理偏慢**：修复供给充足，但架构级问题与 285 条待合并 PR 构成压力 |
| **Zeroclaw** | 29（25/4 关闭） | 50（45/5） | 无 | 高 | **高活跃、低吞吐**：RUSTSEC/CI 阻塞导致 45:5 待合并比，风险中偏高 |
| **PicoClaw** | 0 | 4（2/2） | 无 | 低—中 | **维护/积压清理期**：长期 PR 关闭是正向信号，但依赖 PR 带 `stale` |
| **QwenPaw** | 26（—/5 关闭） | 50（38/12） | v2.3.1-beta.2 | 高 | **高迭代、review 瓶颈**：5 组 issue↔PR 配对良好，但 38 条待合并、8 条挂起 >4 周 |
| **hermes-agent** | 425（337/88） | 500（338/162） | 无 | 极高 | **高吞吐但积压明显**：会话/压缩/网关 P2 缺陷簇集中，338 条待合并 |
| **AstrBot** | 13（6/7） | 39（26/13） | v4.30.3 补丁版 | 高 | **补丁稳定、review 有压力**：Telegram 稳定性与升级体验为焦点 |
| **DeepSeek Harness** | Discussions 更新 124；无 Issues/PR | 无 Issues/PR | 无 | 高讨论、低发布 | **生态活跃、官方交付静默、稳定性承压**：OOM/压缩/格式错误集中 |

**规模判断**：OpenClaw 与 hermes-agent 同处第一梯队（合计日更新约 1,000/925 条），显著高于 Zeroclaw（79）、QwenPaw（76）、AstrBot（52）。PicoClaw 处于低活跃维护态；DeepSeek Harness 因仓库机制不同，不能与 Issue/PR 数直接横比，但 124 条 Discussions 更新说明社区讨论热度不低。

---

## 3. OpenClaw 在生态中的定位

**优势：全栈平台化与高频交付能力最完整。** OpenClaw 同时覆盖 Gateway、状态库、插件系统、模型路由、多端体验与多渠道接入，且保持补丁版发布节奏；今日 500 Issue + 500 PR 更新、215 条合并/关闭，说明其工程吞吐和自动化分诊链路已较成熟。与 Zeroclaw、QwenPaw、AstrBot 相比，OpenClaw 的问题面更“平台级”：更新状态机、WAL、插件主线程阻塞、私有仓库权限等，反映其部署规模和系统复杂度更高。

**技术路线差异：以“Gateway + State + Plugin + Multi-end”为核心参照。** 对比来看：Zeroclaw 更强调 Rust/安全边界、Provider 结构化观测与语音宿主；QwenPaw 偏向 Creator/video_memory、Console/Desktop 与多 provider；hermes-agent 侧重 Desktop/Gateway、MCP 现代化与长会话压缩；AstrBot 聚焦 IM 机器人框架与 ChatUI；PicoClaw 呈现边缘/上游同步与下游定制维护特征；DeepSeek Harness 更偏插件生态与桌面端。OpenClaw 的差异化在于**把个人 AI 助手当作可持续运维的本地/边缘平台来建设**，而非单一聊天前端或垂直场景工具。

**社区规模对比：第一梯队，但清理速度是短板。** OpenClaw 单日 Issues/PR 各 500，最高热 Issue #204775 达 110 评论；hermes-agent 虽同为高吞吐，但 338 条待合并、P2 缺陷簇更分散。OpenClaw 的优势是修复供给和发布闭环更稳定，隐忧是 285 条待合并、`stale` 标签滥用及 #160959 等架构债长期悬置。结论：**OpenClaw 是生态中平台完整度和社区规模最强的参照项之一，但“更新可靠性 + Gateway 主线程/插件隔离”决定其能否从高吞吐走向高可信。**

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **更新/升级/迁移可靠性** | OpenClaw、Zeroclaw、QwenPaw、AstrBot | OpenClaw 要“点 Update 一定能回来”与回滚；Zeroclaw `config migrate` 双根/前缀错配；QwenPaw beta 安装验证与迁移；AstrBot 降级后 WebChat 500、V2/V3 迁移冲突 |
| **长会话、记忆与压缩** | OpenClaw、hermes-agent、DeepSeek Harness、QwenPaw、Zeroclaw | OpenClaw 短期记忆淘汰与 WAL；Hermes transcript 重复/错序、compaction 静默丢弃；DeepSeek 1GB 会话 OOM、zstd 重解码、压缩不收敛；QwenPaw PowerContext/offloader 清理；Zeroclaw 跨 agent 记忆泄漏 |
| **权限与安全边界** | OpenClaw、Zeroclaw、QwenPaw、AstrBot、hermes-agent、DeepSeek Harness | OpenClaw 私有仓库越权、会话工具可见性；Zeroclaw shell 逃逸、只写凭证、记忆隔离；QwenPaw PPT Skill 越界；AstrBot 沙箱权限复用错误；Hermes 自发 turn 不得合并 PR/推 main；DeepSeek 插件治理/防火墙 |
| **多 Provider / MCP / 模型路由正确性** | OpenClaw、Zeroclaw、QwenPaw、AstrBot、hermes-agent | OpenClaw 裸模型 ID 路由、模型 profile 默认值；Zeroclaw Provider 结构化观测；QwenPaw `max_input_tokens`、zleap 接入；AstrBot Vertex/MiniMax/FishAudio；Hermes MCP `server/discover` 与 OAuth 统一 |
| **可观测性与成本可信度** | OpenClaw、Zeroclaw、hermes-agent、QwenPaw | OpenClaw 错误 reason code/Code Mode internal_error；Zeroclaw 中止时用量丢失、Provider Observability；Hermes Anthropic OAuth 0–1% 显示 100%；QwenPaw 工具调用解析静默失败 |
| **边缘/NAS/低配资源约束** | OpenClaw、QwenPaw、DeepSeek Harness、AstrBot | OpenClaw ARM64 1GiB OOM；QwenPaw NAS 卡顿；DeepSeek 桌面分栏 11.8fps；AstrBot 沙箱进程泄漏导致 PID 耗尽 |
| **插件生态治理与评审/CI 带宽** | 全部项目 | Zeroclaw CI 阻塞 45 条 PR；QwenPaw 38 条待合并；Hermes 338 条待合并；AstrBot 26 条待合并；OpenClaw 285 条待合并；DeepSeek 1700+ 插件发现困难；共同问题是“写代码快于补证据与评审” |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手平台：Gateway、状态库、插件、模型路由、多端多渠道 | 生产部署者、家庭/边缘服务器、多 agent 工作区 | 平台化程度最高，更新状态机、SQLite/WAL、插件系统与多端体验耦合深 |
| **Zeroclaw** | 安全边界、Provider 抽象、语音宿主、配置迁移 | 自托管、多租户/多 agent、安全敏感用户 | Rust 技术栈信号明显；强调 S1/S2 安全、Provider 观测与 Gateway 加固 |
| **PicoClaw** | 轻量维护、上游同步、下游定制 forward-port | 硬件/边缘/下游定制方 | Go 依赖更新为主；关注 upstream 同步与定制前移，社区讨论静默 |
| **QwenPaw** | Creator/video_memory、Console/Desktop、多 provider、记忆后端 | 内容创作、中文用户、NAS/低配部署 | 插件与 Creator 解析链活跃；Beta 发布 + 自动安装验证，review 带宽瓶颈突出 |
| **hermes-agent** | Desktop/TUI、Gateway、MCP、Kanban、Proactivity、长会话 | 重度个人用户、研究与自动化工作流 | MCP 协议/认证重构、会话 DB/compaction、桌面端跨设备同步 |
| **AstrBot** | IM 机器人框架、ChatUI、插件生态、模型配置 UI | QQ/Telegram 等社区/客服机器人运营者 | Dashboard + 平台适配器 + 插件 + 沙箱；Telegram 轮询与升级体验是当前焦点 |
| **DeepSeek Harness** | 插件生态、桌面端、会话持久化/压缩 | 早期采用者、插件开发者、桌面重度用户 | Discussions 驱动、插件社区活跃；官方 Release 静默，长会话持久化与压缩链路风险高 |

---

## 6. 社区热度与成熟度

**第一层：高吞吐快速迭代**  
- **OpenClaw、hermes-agent**：日更新约 1,000 条，处于生态头部；前者交付健康但清理慢，后者吞吐高但积压与 P2 缺陷簇更重。  
- **QwenPaw、AstrBot、Zeroclaw**：日 PR 更新 39–50 条，处于密集迭代期。QwenPaw 围绕 Beta 回归收敛；AstrBot 以补丁稳定 Telegram/升级体验；Zeroclaw 做 Provider/安全重构，但被 CI 阻塞压制吞吐。

**第二层：质量巩固与维护治理**  
- **OpenClaw**：虽高吞吐，但 #160959、#164294、#126821 等架构/稳定性问题长期未决，属于“边交付边还债”的质量巩固期。  
- **AstrBot**：补丁发布与升级提示改善明显，但 Telegram 消息丢失、沙箱 PID 耗尽、迁移冲突仍需回归验证。  
- **PicoClaw**：低活跃维护态，长期 PR 关闭和依赖升级是主要动作，适合视为边缘/定制分支的维护型项目。

**第三层：生态扩张但官方交付静默**  
- **DeepSeek Harness**：Discussions 124 条、插件生态快速增长，但 0 Release、无 Issues/PR；长会话 OOM、压缩格式错误、Windows 崩溃等高风险问题缺少官方修复信号，成熟度落后于讨论热度。

---

## 7. 值得关注的趋势信号

1. **“更新可靠性”正在成为个人 AI 助手的第一信任指标。** OpenClaw #204775（110 评论）、AstrBot 降级迁移冲突、Zeroclaw 配置迁移双根、QwenPaw Beta 安装验证都指向同一件事：用户不再满足于“能升级”，而是要求**可回滚、幂等迁移、失败可解释**。开发者应把更新状态机与回滚演练作为核心模块，而非发布附属品。

2. **长会话数据完整性比崩溃更伤用户。** Hermes transcript 重复/错序/丢失、compaction 静默丢弃；DeepSeek 1GB 会话 OOM 与 `SessionFormatError`；OpenClaw 记忆淘汰与 WAL 阻塞。趋势是：**会话持久化、压缩、记忆召回需要统一生命周期与可观测状态**，否则长驻 agent 的价值会被数据不可信抵消。

3. **多 agent/多租户把安全边界推到台前。** Zeroclaw shell 逃逸与跨 agent 记忆泄漏、OpenClaw 私有仓库越权、QwenPaw Skill 越界、AstrBot 沙箱权限复用、Hermes 自发 turn 权限限制，说明“单用户假设”已不适用。建议默认采用**按 agent/按会话的最小权限、只写凭证、工具可见性下沉、审批上下文完整展示**。

4. **资源预算与边缘部署是真实场景，不是实验室配置。** OpenClaw ARM64 1GiB OOM、QwenPaw NAS 卡顿、DeepSeek 桌面低帧率、AstrBot PID 耗尽，表明功能扩张必须配套**轻量模式、内存/句柄预算、背压与自动降级**。

5. **插件生态从“数量扩张”进入“发现与治理”。** DeepSeek 1700+ 插件发现困难、OpenClaw 插件通告阻塞更新、Zeroclaw 插件迁移不收敛、AstrBot 插件文档缺口，说明下一阶段竞争点是**插件索引、兼容性元数据、权限声明、隔离执行与迁移治理**。

6. **评审带宽与 CI 稳定性已成为交付瓶颈。** Zeroclaw 因 RUSTSEC 导致全队列停滞，QwenPaw/Hermes/AstrBot/OpenClaw 均有数十至数百条待合并 PR。对开发者的参考是：**自动化分诊、证据模板、安全门禁缓存、按风险分层合并队列**，可能比继续增加功能更能提升项目健康度。

---

**总体结论**：OpenClaw 仍是生态中平台完整度与社区规模最强的参照项，但“更新可靠性、Gateway/插件隔离、长会话状态一致性”是头部项目共同面临的生产化门槛。Zeroclaw、QwenPaw、AstrBot、Hermes 分别在安全、创作、IM、桌面/MCP 方向形成差异化；PicoClaw 进入维护治理期；DeepSeek Harness 社区生态热但官方交付与稳定性信号偏弱。下一阶段值得优先投入的不是更多渠道/模型，而是**可回滚更新、可信会话状态、最小权限隔离、资源预算与可观测性**。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报 · 2026-12-04

> 数据来源：github.com/zeroclaw-labs/zeroclaw｜统计窗口：2026-12-03 至 2026-12-04

---

## 1. 今日速览

- 项目保持**高活跃度**：24 小时内 29 条 Issue 更新（其中 25 条新开或活跃）、50 条 PR 更新，整体开发节奏处于高位。
- 但 **PR 吞吐处于瓶颈**：待合并 PR 达 **45 条**，合并或关闭仅 5 条，比例约为 9:1，合并队列明显积压。
- 积压的核心原因已明确定位：**#12320（RUSTSEC-2026-0459）导致 Security 与 CI Required Gate 任务在每次构建中失败**，PR 无法合并、合并队列也无法落地。
- 今日无新版本发布，工作集中在 **Provider 抽象层重构**（@NiuBlibing 的 5 连发堆叠 PR）、**配置迁移健壮性** 与 **网关安全加固**。
- 风险侧存在两条 **S1 级未解决安全问题**（#12138 shell 逃逸、#12320 CI 阻塞），其中仅 #12320 有对应修复 PR。

---

## 2. 版本发布

**过去 24 小时无新版本发布。** 当前主线仍指向 `release:v0.9.1` 里程碑（#12320 已挂该标签），预计修复 CI 阻塞后进入发布流程。

---

## 3. 项目进展

今日合并或关闭的 PR 数量有限，但方向明确：

| PR | 状态 | 内容 | 链接 |
|---|---|---|---|
| #12792 | **CLOSED** | 网关安全加固：管理接口本地性校验、Gmail webhook 空密钥 fail-closed、限流器容量、WebAuthn 隔离与原子性 | [#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792) |

同期 4 条 Issue 关闭，均属清扫类修复，推进了对配置加载与运行时边界模糊问题的清理：

- **#11658** [CLOSED] Web 聊天回复后输入框不恢复焦点 → 已修复（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11658)）
- **#12350** [CLOSED] Telegram 通道测试在 CI Parallel Runtime Test 中挂起直至 30 分钟超时 → 已修复（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12350)）
- **#12941** [CLOSED] 无 `schema_version` 且仅含 IRC/Twitch/WATI 别名时被误读为 V1（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12941)）
- **#12889** [CLOSED] `resolve_peer_set` 未对 `ignore` 条目做 trim 导致通配符/名称失配（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12889)）

**结构性进展信号**：@NiuBlibing 在同日连发 5 条**堆叠 PR**（#12978 → #12980 → #12982 → #12983 → #12985 → #12987），系统性打通 Provider 响应解析中的「结构化观测」链路——涵盖 OpenAI Responses/Codex、Anthropic、Gemini 与 OpenAI 兼容端的 reasoning、媒体、tool identity、用量与 finish 状态保真，并把解析器工作从构造期推迟到首次 poll。这是本日**最大的一块架构推进**，若整条链合并，将显著提升多 Provider 场景下的可观测性与成本核算准确性。

---

## 4. 社区热点

按评论数排序，讨论集中在**语音通道**与**凭证与身份安全**两条主线：

**① 实时语音宿主通道（评论数最高：7 条）**
[#7943 [Feature] Realtime voice-host channel](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) — 作者 @metalmon，自 2026-06-18 创建至今仍在 `status:parking-lot`，`priority:p2`、`risk:medium`。诉求是把音频处理（mic/VAD/ASR/TTS/playback）外置到独立 voice host，ZeroClaw 只保留 LLM/agent/RAG/MCP 的「文本 + 控制事件」契约。配套的 [#7944 语音卫星（ESP32/手机/浏览器 PWA + 审批按钮）](https://github.com/zeroclaw-labs/zeroclaw/issues/7944)（3 条评论，`p3`）与 [#10406 Gemini speech-to-speech broker tracker](https://github.com/zeroclaw-labs/zeroclaw/issues/10406)（2 条评论）构成完整语音版图。
> **背后诉求**：社区希望 ZeroClaw 在语音场景中做「大脑」而非「音频管道」，与后端解耦以复用 CrispASR、sherpa-onnx 等现成方案。值得注意的是 [#12939 提议退役旧的 gateway voice duplex 协议与 VAD trait](https://github.com/zeroclaw-labs/zeroclaw/issues/12939)，说明架构正在向新的 voice-host 契约收敛——这是一次方向性投票。

**② 只写凭证管理（5 条评论）**
[#12373 [Feature] Write-only WebUI credential management and scoped secret references](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) — 要求 Storage → Secrets 下提供仅操作员可见的凭证目录：元数据可列、凭证只写不可读、支持禁用/删除、并对已批准任务发放受控引用。已有草案 PR #12402 与今日开放的 [#12408 受作用域 HTTP 凭证管理](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) 承接。

**③ 跨智能体内存泄漏（4 条评论）**
[#11912 [bug/security] Memory recall bypasses per-agent scoping](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) — `zeroclaw-memory` 中已实现 `agent_scoped.rs` 的按 agent 过滤，但**运行时注入路径绕过了该隔离**，导致一个主体的记忆可被注入到无关 agent 的 provider 上下文中。多租户/多 agent 部署下的信任边界问题，尚无可见修复 PR。

**④ CI 阻塞引关注（3 条评论）**
[#12320 [Bug] Security job fails on every build: RUSTSEC-2026-0459](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) — 三个评论者参与的讨论确认了「没有任何 PR 可以合并」的项目级瘫痪状态，对应修复 PR [#12322 升级 bundled SQLite](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) 已开放但未合并。

---

## 5. Bug 与稳定性

### S1 — 阻塞级

| Issue | 问题 | 是否有 Fix PR |
|---|---|---|
| [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | `libsqlite3-sys 0.38.2` / bundled SQLite 3.53.2 触发 RUSTSEC-2026-0459，**Security 任务每次构建必失败**，`CI Required Gate` 连带失败，整个合并队列停滞 | ✅ [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322)（升级至 rusqlite 0.41.1 / libsqlite3-sys 0.39.1 / SQLite 3.54.1，并移除审计豁免） |
| [#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138) | 原生运行时以登录 shell 执行 `zsh -c`，每次命令前 source `~/.zshenv`；在 `workspace_only=false` 或任何 `level="full"` profile 下，可写的 `~/.zshenv` 构成**命令白名单绕过 + 持久化执行钩子**（作者自评「S0 亦成立」） | ❌ 无可见 PR，仅 1 条评论，风险敞口大 |

### S2 — 功能降级

| Issue | 问题 | Fix 状态 |
|---|---|---|
| [#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045) | 用户/LLM 可控 URL 的响应体**先整块读入内存再比对大小上限**（link_enricher、WeChat、多模态远程图片三处路径），上限形同虚设，存在内存耗尽风险 | ❌ 无 |
| [#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815) | 通道轮次被外部中止时，tool loop 中正在进行的模型调用**用量永久丢失**（成本核算缺口） | ❌ 无 |
| [#12606](https://github.com/zeroclaw-labs/zeroclaw/issues/12606) | `a2a.client.peers` 无法通过 `config set/patch` 配置，因 `A2aClientConfig` 前缀误用为 `a2a_client` | ❌ 无 |
| [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) | Telegram 审批卡片将工具参数**硬截断至 80 字符**且无配置开关（运行时 `truncate_for_summarization`） | ❌ 无 |
| [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | `config migrate` 同时保留 `channels` 与 `channels_config` 两个根，迁移产物**无法加载** | ✅ [#12981](https://github.com/zeroclaw-labs/zeroclaw/pull/12981)（同日提出） |
| [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | 跨智能体内存注入绕过 per-agent 隔离（安全） | ❌ 无 |

### S3 — 次要

- [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) Live Logs 首页请求失败后列表持续空白，需手动刷新
- [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) 技能创建中断留下的空目录会**永久占用该技能名**
- [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) 无 `schema_version` 且通道段为空表时被读作 V1，进而生成错误的默认别名
- [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) 通道不存在的路由工具仍被注册并纳入审批门控
- [#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) Telegram `callback_query` 中 `callback_data` 非 `approval:` 前缀时被**静默丢弃**，不传递到 agent

**小结**：今日 Bug 报告以配置迁移与通道边界为主，重尾在于两条 S1。除 #12320 外，**其余高危项均无对应 fix PR**，其中 #12138 与 #11912 属安全边界问题，建议提升为发布阻断项。

---

## 6. 功能请求与路线图信号

结合今日新开 PR 判断，「可能被纳入下一版本」的功能优先级如下：

**高概率（已有在途 PR 承接）**
1. **Provider 结构化观测** — 堆叠链 #12978 / #12980 / #12982 / #12983 / #12985 / #12987 是一整块可合入的能力，涉及 OpenAI Responses、Anthropic、Gemini 的 reasoning/媒体/工具/用量保真。
2. **Scoped 凭证管理** — #12373 诉求已由 [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)（HTTP Basic / API-Key、写入加密、绑定单一 HTTPS origin）与草案 #12402 承接。
3. **OIDC 刷新授权托管** — Tracker [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)（ADR-017 修订）今日由 [#12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986) 落下第一块地基（过期 pending grant 清扫 + device-code 时限内存映射，`risk:high`）。
4. **配置体系收敛** — #12939 退役旧 voice duplex 协议/VAD trait；#12981 拒绝写出双通道根；一批 V1→V3→V4 推断边界修复正在收敛，说明配置迁移的「长尾」正被系统性清理。

**中概率（有方向、无代码）**
5. **语音通道重构** — #7943 / #7944 / #10406 三线并行，但均处 parking-lot 或 tracker 状态，落地取决于维护者对 voice-host 契约的定调。
6. **内存控制权下放** — [#12891 按 agent 关闭自动记忆召回](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) 与 [#12969 澄清惰性 per-agent memory 选择器标签](https://github.com/zeroclaw-labs/zeroclaw/issues/12969)，配合 #11912 的隔离缺陷，可能被合并为一次「记忆域治理」迭代。

**低概率（体验微调）**
7. [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) `/agent/<alias>/new` 链接直达新会话；[#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) 会话选择器展示主题摘要；[#12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960) CLI 保留插件名与 tool factory 拒绝名单的一致性测试。

---

## 7. 用户反馈摘要

**痛点一：审批体验过于简陋，操作员缺乏决策信息。**
#12924 指出 Telegram 审批卡片把工具参数硬截到 80 字符，操作员在「受监督（supervised）」模式下实际上看不到 `file_write` 要写什么；#12685 进一步显示自定义 inline keyboard 按钮的回调被静默吞掉。用户诉求很具体：**在审批点位上获得完整的参数上下文与可扩展的交互控件**，而非仅一个二元开关。

**痛点二：多 agent / 多主体部署的信任边界不清。**
#11912（记忆跨 agent 泄漏）、#12373（凭证只能由操作员写入、不得被通用配置写入器改写）、#12138（`~/.zshenv` 成为执行钩子）三条并行，反映用户正在把 ZeroClaw 推向**多用户、多 agent、共享宿主机**的生产形态，而当前的隔离模型仍以单用户假设为基础。

**痛点三：配置迁移是日常摩擦的主要来源。**
#12941、#12943、#12944、#12606 四条全部指向同一处：`schema_version` 缺失时的布局推断、双根并存、前缀错配。用户的使用场景是「从旧版本升级并手改 TOML」，期望迁移是**幂等且可解释**的，而非产出无法加载的文件。

**痛点四：CI 稳定性直接影响贡献者体验。**
#12350 记录 Telegram 通道测试偶发挂死直到 30 分钟 job 超时，作者 @JordanTheJet 同时是当日多条 Issue 的提交者，说明**核心贡献者正在承担大量测试稳定性维护工作**——这既是健康的信号（有专人治理），也是负担的信号（人工成本高）。

**满意度侧**：Web 端小问题（#11658 输入框焦点、#12941 配置误判、#12889 peer 匹配）在报告当日或次日即关闭，**响应速度快**，短周期修复闭环良好。

---

## 8. 待处理积压

以下条目停留时间较长或风险与关注度不匹配，建议维护者优先排期：

**长期挂起的架构级 Issue**
| 条目 | 创建时间 | 停留 | 状态 | 备注 |
|---|---|---|---|---|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) 实时语音宿主通道 | 2026-06-18 | ≈169 天 | `parking-lot` / `p2` | 评论最多（7 条）却无实现路径，#12939 的退役提案已与之产生方向冲突 |
| [#7944](https://github.com/zeroclaw-labs/zeroclaw/issues/7944) 语音卫星 | 2026-06-18 | ≈169 天 | `parking-lot` / `p3` | 依赖 #7943 定调 |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode 路线图 tracker | 2026-08-25 | ≈101 天 | `accepted` / `p2` | 跨 #8303/#9702/#9703 的批量实施跟踪，长期无实质推进信号 |
| [#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406) Gemini S2S broker tracker | 2026-08-27 | ≈99 天 | `parking-lot` / `p2` | 同上 |

**高优先级但缺乏 Fix 的安全项**
- [#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138)（S1，shell 白名单绕过 + 持久化，仅 1 条评论）
- [#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045)（S2，无上限缓冲，仅 1 条评论）
- [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)（安全隔离缺陷，创建 45 天）

**长期未响应的 PR（按停留时长）**
| PR | 创建 | 停留 | 状态 |
|---|---|---|---|
| [#11584](https://github.com/zeroclaw-labs/zeroclaw/pull/11584) 新增 Opper provider | 2026-10-06 | ≈59 天 | OPEN，零评论，一个完整 provider 接入被搁置 |
| [#11601](https://github.com/zeroclaw-labs/zeroclaw/pull/11601) Telegram 转写失败分类与重试上界 | 2026-10-07 | ≈58 天 | `needs-maintainer-review` / `risk:high` / `XL` |
| [#11651](https://github.com/zeroclaw-labs/zeroclaw/pull/11651) Telegram 429 `retry_after` 共享限流闸 | 2026-10-10 | ≈55 天 | OPEN / `XL` |
| [#11701](https://github.com/zeroclaw-labs/zeroclaw/pull/11701) 有限期 agent 重命名恢复例外（文档） | 2026-10-13 | ≈52 天 | OPEN / `XS` |
| [#12135](https://github.com/zeroclaw-labs/zeroclaw/pull/12135) Windows shell 子进程转发 APPDATA/LOCALAPPDATA | 2026-10-30 | ≈35 天 | `needs-author-action` / `size:S` |
| [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) 升级 bundled SQLite 解除 RUSTSEC 豁免 | 2026-11-09 | ≈25 天 | **合并队列解锁的关键**，建议 P0 |

> 特别提示：#11584（Opper provider）与 #11701（仅一行文档的例外登记）停留近两个月仍无评论，属「低成本高信号」的清理对象；而 #12322 直接决定 45 条待合并 PR 能否流动，是当前最高杠杆的单点。

---

## 健康度小结

**活跃度：高**（29 Issue / 50 PR 更新，6 条新 PR 同日提交）。**吞吐：低**（45:5 的待合并比，合并队列被单一依赖漏洞阻断）。**风险：中偏高**（2 条 S1，其中 1 条无 fix；3 条安全类 Issue 缺响应）。**社区信号：中性偏积极**（语音与凭证两条主线讨论持续，短周期修复闭环稳定；但架构级 tracker 长期 parking-lot，存在决策悬空）。核心动作建议：合并 #12322 解锁队列 → 为 #12138 / #11912 指派负责人 → 对 #7943 vs #12939 的语音架构方向给出明确裁决。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-04）

## 1. 今日速览

- 过去24小时项目无 Issue 更新、无新版本发布；PR 更新 4 条，其中待合并 2 条、已合并/关闭 2 条。
- 活跃度评估为**低—中**：社区讨论侧静默，维护侧以依赖升级和历史 PR 清理为主。
- 两个 Dependabot Go 依赖 PR 仍为 OPEN 且带 `stale` 标签，建议维护者尽快审查，避免依赖更新长期滞留。
- 两个长期 PR 于 12-03 关闭：#1558（汇总多个修复 PR）与 #2810（同步上游 1095 commits 并前移定制），对降低开放 PR 积压是正向信号。
- 今日无新增 Bug、功能请求或用户反馈数据，短期项目健康度平稳，但依赖维护与 stale PR 需关注。

## 2. 版本发布

过去24小时无新版本发布，故无更新内容、破坏性变更或迁移注意事项。

## 3. 项目进展

- **#1558 [CLOSED] fix: merge PR #1344 #1342 #1341 #1331**  
  作者：@xuwei-xy｜创建：2026-03-14｜更新/关闭：2026-12-03  
  摘要：合并来自开放 PR #1344、#1342、#1341、#1331 的修复。该 PR 从 3 月挂起至关闭约 264 天，今日关闭属于积压清理；但摘要未列具体修复清单，无法量化功能影响。  
  链接：https://github.com/sipeed/picoclaw/pull/1558

- **#2810 [CLOSED] Sync with upstream/main (1095 commits) + forward-port magicform customizations**  
  作者：@nuestraai｜创建：2026-05-07｜更新/关闭：2026-12-03  
  摘要：合并约 1095 个来自 `sipeed/picoclaw` `upstream/main` 的提交（上次同步为 `7ea7bb0`），并将 6 个定制提交前移到上游重构后的布局，包括 agent loop 拆分、tools 重组、channel config 移动等。该 PR 开放约 210 天后关闭，显示大规模上游同步与下游定制维护需求较强；数据仅标记为 CLOSED，是否实际合并需以仓库状态为准。  
  链接：https://github.com/sipeed/picoclaw/pull/2810

- **整体推进判断**：今日进展主要体现为**积压治理**，而非新功能交付。开放待合并 PR 仍有 2 条，均为依赖升级；两个长期 PR 关闭减少了历史积压，但因关闭原因与合并状态未在数据中说明，代码层面的推进幅度暂无法量化。

## 4. 社区热点

- 今日无 Issue 更新；PR 评论数为 `undefined`、点赞均为 0，无法按评论量或反应数形成可量化的社区讨论热点。以下为今日有更新的 PR，供观察：
  - **#3474 [OPEN][dependencies, go, stale] build(deps): bump github.com/aws/aws-sdk-go-v2 from 1.42.0 to 1.48.0**  
    Dependabot 提交｜创建：2026-11-26｜更新：2026-12-03  
    诉求：保持 AWS Go SDK 版本更新，涉及 1.42.0 到 1.48.0 的依赖升级，可能包含兼容性或安全相关修复。  
    链接：https://github.com/sipeed/picoclaw/pull/3474

  - **#3473 [OPEN][dependencies, go, stale] build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore from 1.22.0 to 1.24.0**  
    Dependabot 提交｜创建：2026-11-26｜更新：2026-12-03  
    诉求：升级 Azure Go SDK `azcore` 依赖，保持云 SDK 依赖链更新。  
    链接：https://github.com/sipeed/picoclaw/pull/3473

- **分析**：今日“热点”并不体现为用户讨论，而是自动化依赖更新；两个依赖 PR 均被标记 `stale`，说明维护者响应队列存在压力，建议优先处理以降低依赖陈旧风险。

## 5. Bug 与稳定性

- 今日无新 Issue，无明确 Bug、崩溃或回归问题报告；亦无对应 fix PR 可关联。
- 稳定性相关信号主要来自依赖升级：
  - **#3474**：`aws-sdk-go-v2` 从 1.42.0 升至 1.48.0，若合并可降低 AWS SDK 陈旧带来的潜在兼容/安全问题。  
    https://github.com/sipeed/picoclaw/pull/3474
  - **#3473**：`azcore` 从 1.22.0 升至 1.24.0，同理属于依赖健康度维护，不属于已报告 Bug。  
    https://github.com/sipeed/picoclaw/pull/3473
- **风险评级**：就今日数据看为**低**；但两个依赖 PR 处于 `stale` 状态，长期不处理可能积累维护风险。

## 6. 功能请求与路线图信号

- 今日无新 Issues，因此无直接用户功能请求。
- 路线图信号主要来自 PR：
  - **#2810** 反映“上游同步 + 下游定制 forward-port”是重要维护场景。上游对 agent loop、tools、channel config 的布局重构会增加下游定制适配成本，若项目长期支持下游定制，可能需要明确上游同步策略与定制前移规范。  
    https://github.com/sipeed/picoclaw/pull/2810
  - **#1558** 汇总多个修复 PR，说明存在多 PR 修复积压；但摘要未展开具体修复内容，功能路线图信号不足，需查看被汇总 PR 才能判断。  
    https://github.com/sipeed/picoclaw/pull/1558
- 两个 Dependabot PR 属于依赖维护，不构成功能路线图信号。

## 7. 用户反馈摘要

- 过去24小时 Issues 更新为 0，且无 Issues 评论数据，无法从今日数据提炼真实用户痛点、使用场景或满意度。
- 可观察到的反馈主要来自贡献者/维护流程：
  - Dependabot 持续提交依赖升级，但相关 PR 被标记 `stale`，说明自动化依赖更新存在待处理队列。  
    https://github.com/sipeed/picoclaw/pull/3474  
    https://github.com/sipeed/picoclaw/pull/3473
  - #2810 的描述体现下游定制与上游重构之间的适配成本，属于贡献者维护反馈，而非普通用户反馈。  
    https://github.com/sipeed/picoclaw/pull/2810
- 今日数据不足以形成用户满意度结论。

## 8. 待处理积压

- **#3474 [OPEN][stale] aws-sdk-go-v2 1.42.0 → 1.48.0**  
  创建：2026-11-26｜更新：2026-12-03｜已开放约 8 天并标记 `stale`。建议维护者检查 CI 与兼容性后合并或关闭。  
  https://github.com/sipeed/picoclaw/pull/3474

- **#3473 [OPEN][stale] azcore 1.22.0 → 1.24.0**  
  创建：2026-11-26｜更新：2026-12-03｜同样已开放约 8 天并标记 `stale`。建议与 #3474 一并审查。  
  https://github.com/sipeed/picoclaw/pull/3473

- **历史积压观察**：#1558 从 2026-03-14 挂起至 2026-12-03 关闭，约 264 天；#2810 从 2026-05-07 至 2026-12-03 关闭，约 210 天。两者关闭是积压清理的正向信号，建议后续对长期 PR 建立定期同步、关闭或迁移策略。  
  https://github.com/sipeed/picoclaw/pull/1558  
  https://github.com/sipeed/picoclaw/pull/2810

- 今日数据未提供历史 Issue 列表，无法评估长期 Issue 积压；仅能确认过去24小时无 Issue 更新。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报 · 2026-12-04

> 数据窗口：2026-12-03 至 2026-12-04（UTC）｜数据源：GitHub Issues / PRs / Releases

---

## 1. 今日速览

- **活跃度：高。** 过去 24 小时 Issues 更新 26 条、PR 更新 50 条，另有 1 个 Beta 版本发布，属于典型的发布后高频迭代状态。
- **方向清晰。** 主线是 v2.3.1-beta.2 发布后的安装验证与回归收敛，同时围绕 `qwenpaw-creator` 插件 / `video_memory` 的 JSON 解析健壮性问题形成了一批"issue + fix PR"配对修复。
- **积压需警惕。** 50 条 PR 中 **38 条仍在待合并**（占比 76%），其中 8 条已挂起超过 8 天，3 条可追溯到 9 月，大型 feature PR（如 `#8376`、`#7880`）长期停留在 OPEN 状态。
- **回归与稳定性。** 今日 5 条 Issue 关闭，包括 Creator App 测试红屏（`#8956`）、Console 键盘可访问性（`#8844`）、桌面端外链失效（`#8978`）等，回归收敛节奏正常。
- **待关注风险。** 飞书通道断连（`#8991`）、仅含工具调用的回复被当纯文本投递（`#9004`）、PPT Skill 误杀正在编辑的 PPT（`#9043`）是今日三个可能对生产使用产生实质影响的问题，均尚无可见修复 PR。

---

## 2. 版本发布

### v2.3.1-beta.2（Beta）

发布页：https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2

**更新内容（可见部分）：**

| 类型 | 变更 | PR |
|---|---|---|
| fix(plugins) | RPC 请求处理器中记录未处理错误 | [#8818](https://github.com/agentscope-ai/QwenPaw/pull/8818) |
| fix(console) | 修复工具配置刷新循环 | [#8862](https://github.com/agentscope-ai/QwenPaw/pull/8862) |
| test | 阻止测试资源泄漏（日志截断，细节不可见） | — |

**破坏性变更：** 从可见变更集判断，本版本为纯 bugfix 级 Beta，不涉及配置格式、API 签名或数据迁移变更。

**迁移注意事项：**
- 本版本仍为 **Beta**，建议仅在预发布环境验证，不建议直接替换生产通道。
- 发布后自动生成安装验证 Issue [`#9045`](https://github.com/agentscope-ai/QwenPaw/issues/9045)，截止时间 **2026-12-03 12:36 UTC**（发布后 4 小时），要求四平台四项检查全绿才算通过，当前 Issue 状态为 OPEN 且尚无评论，说明验证仍在进行中或未收敛。
- 用户 [`#9035`](https://github.com/agentscope-ai/QwenPaw/issues/9035) 已在 `2.3.1b2` 上报告一个 **明文 HTTP 场景回归**：在非 loopback 主机通过 `http://<host>:8088` 打开 Console，并且在上一轮对话尚未结束时发送消息，会因 `crypto.randomUUID is not a function` 报错无法发送。该问题已在当日关闭，升级前建议确认其修复是否已进入下一个 beta。

---

## 3. 项目进展

过去 24 小时 PR 侧合计 **12 条合并/关闭**，另有 2 条被包含进 v2.3.1-beta.2 的修复进入主干。主要推进方向如下：

**① Creator / video_memory 解析健壮性修复链（已形成完整闭环）**

这是今日最系统的一组推进——一批同源 Bug 已配齐对应 fix PR，全部为 `size/XS ~ S` 的小颗粒改动，合并风险低：

| Issue | Fix PR | 内容 |
|---|---|---|
| [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890) | [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) | OpenAI 兼容模型发现支持 `max_input_tokens`，修正上下文窗口误判为 128k |
| [#8914](https://github.com/agentscope-ai/QwenPaw/issues/8914) | [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915) | `_find_balanced_json()` 校验括号平衡有效性，避免前置散文括号导致解析失败 |
| [#8916](https://github.com/agentscope-ai/QwenPaw/issues/8916) | [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917) | `extract_json()` 改为扫描最长合法 JSON，容忍前后散文中的杂散括号 |
| [#8930](https://github.com/agentscope-ai/QwenPaw/issues/8930) | [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932) | `plan_segments()` 将折叠后的短尾段限制在 `max_scene_sec` 内 |
| [#8931](https://github.com/agentscope-ai/QwenPaw/issues/8931) | [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933) | `merged_graph_payload()` 对 null / 非字符串的 root themes 做类型转换与空值防护 |

> 分析：这 5 组全部由同一贡献者 [@passionworkeer](https://github.com/passionworkeer) 自提自修，共同根因是"LLM 输出内容 + 前后夹带散文"时的解析容错不足，属于典型的长尾健壮性债务清理。**建议维护者打包优先 review，这是当前投入产出比最高的一批合并项。**

**② 通道协议层稳定性（贡献者 @sdxwmlyl 连发 3 条）**

| PR | 内容 |
|---|---|
| [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) | 在触发容量错误前回收泄漏的 ACTIVE 路由——长驻 channel worker 在回复失败（平台错误 / worker 重启 / WebSocket 断开）后路由永不释放，累积后导致 worker 停止接收消息 |
| [#9055](https://github.com/agentscope-ai/QwenPaw/pull/9055) | 微信通道超长行改为在**句子边界**切分，避免一句话被从中间劈开 |
| [#9054](https://github.com/agentscope-ai/QwenPaw/pull/9054) | 修复 `QWENPAW_CORS_ORIGINS` 经 Web UI / CLI 持久化后不生效的问题（对应 [#8374](https://github.com/agentscope-ai/QwenPaw/issues/8374)） |

> 其中 **#9027 与 #8991（飞书通道 14 分钟失联）根因高度吻合**，是今日最值得优先 review 的一条 PR。

**③ Console 体验修复**

- [#9033](https://github.com/agentscope-ai/QwenPaw/pull/9033)：为侧边栏会话切换与过期提交加保护，修复预加载阶段绕开过渡态导致的状态错乱（关联 [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) 第一阶段）。
- [#8608](https://github.com/agentscope-ai/QwenPaw/pull/8608)：允许编辑默认 agent（PUT API 本已支持，仅前端入口被错误禁用），让单 agent 安装场景可用。**该 PR 自 2026-11-06 挂起至今，已近 4 周，建议本周内处理。**

**④ 本地模型栈（大特性，长期未合）**

[@LXD-8](https://github.com/LXD-8) 的三段式联合 PR `#8649 → #8647 → #8648`（llama.cpp GPU 控制 + 托管 MLX 引擎 + Console 本地引擎/GPU/自动更新面板）今日全部有新活动，但**自 2026-11-09 起仍全部 OPEN**，累计规模达 XXL。这是路线图中最重的一块，建议维护者给出明确的 review 排期或拆分合并路径。

**整体推进评估：** 今日属于"修复密度高、合并产出中等"的一天。12 条合并/关闭主要来自 Bug 收敛，无重大 feature 落地；下一阶段增益取决于 #9027 与 Creator 修复链的合并速度。

---

## 4. 社区热点

按评论数与讨论密度排序：

**① [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) — "当前版本越来越卡了，在 NAS 运行操作非常不顺畅"（2 评论，OPEN）**
用户反馈新版本在 NAS 环境响应明显劣化，怀疑是"功能太多占用内存"。这是今日**最贴近真实部署场景的抱怨**，背后诉求是：功能扩张期需要给低配 / ARM / NAS 场景留下可裁剪的配置或官方资源基线，而不是单纯堆功能。建议维护者要求提供内存 / CPU 采样数据，同时评估是否需要引入"轻量模式"。

**② [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) — chats.json 没有注册任何聊天，会话文件被遗弃（3 评论，OPEN）**
`chats.json` 注册表为空，但磁盘上残留 1 个未被处理的 session 文件。这类**元数据与落盘状态不一致**的问题修复成本低但影响面广（会话丢失 / 僵尸数据累积），是今日 Open 状态中讨论最热的稳定性 Issue。

**③ [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) — 能否接入国产决策模型 zleap（3 评论，OPEN）**
需求非常直接：希望 QwenPaw 支持更多国产推理 / 决策模型后端。结合 #8890、#8615 这两条 provider 层的修复可看出，**多 provider 兼容性正是当前用户扩张的主要瓶颈之一**。

**④ [#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) — PPT SKILL 缺少限制，导致正在编辑的其他 PPT 退出（1 评论，OPEN）**
中文用户报告：AI 在无 LibreOffice 环境下会自行生成 PowerShell 脚本来操作 PPT，进而影响用户正在编辑的其他文档。这是一个**具有数据丢失风险的 Skill 权限边界问题**，虽然是 1 评论，但严重度高于其热度。

**⑤ PR [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) — PowerContext 记忆后端（XXXL，首次贡献者，OPEN 超 6 周）**
体量最大的记忆层特性 PR，今日再次有新活动。长期 OPEN 本身正在成为社区关注的隐性信号。

---

## 5. Bug 与稳定性

按严重程度排列（P0 数据/服务中断 → P3 边缘情况）：

### 🔴 高

**1. [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) 飞书通道在服务端轮换长连接后彻底失联**
2026-11-30 03:32 UTC 飞书轮换长连接后，通道**再未恢复**：主进程健康、Console 正常、agent 正常执行任务，但所有飞书回复返回 `CHANNEL_NOT_CONNECTED`，worker 侧无任何重连日志或告警，持续约 14 分钟需人工介入。当晚此前已轮换三次且均在 2–8 秒内自动重连成功，说明是**特定竞态路径缺失**。
→ **Fix 状态：** 无直接关联 PR，但 [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)（回收泄漏 ACTIVE 路由）大概率命中同一根因，建议串起来看。

**2. [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) 仅含工具调用块的助手回复被当纯文本投递，工具从未执行**
当模型回复只包含 tool-call 块、不含任何文本内容时，原始 tool-call 标记被当作普通文本发到聊天通道，工具完全未执行。这是**核心 agent 执行链路的解析缺陷**，会直接导致自动化任务静默失败。
→ **Fix 状态：** 暂无可见 PR，建议提升优先级。

**3. [#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) PPT SKILL 缺少限制，导致正在编辑的其他 PPT 退出**
用户环境普遍没有 LibreOffice，AI 会自行编写 PowerShell 脚本操作 PPT，缺乏对用户已打开文档的保护约束，存在**未保存数据丢失风险**。
→ **Fix 状态：** 暂无 PR。

### 🟠 中

| Issue | 问题 | Fix PR |
|---|---|---|
| [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) | skill-pool 文件 mtime 早于 1980 时，ZIP 写入抛 `ValueError`，整个备份任务失败（原数据本身可存储，只需 clamp 时间戳） | ❌ 无 |
| [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) | 项目名含 glob 模式字符（`[lang]` / `#docs` / `!notes`）时，Mission 误报 Git 排除规则"已就绪"，但 `git check-ignore` 实际退出码为 1 | ❌ 无 |
| [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) | `chats.json` 注册表为空，残留 session 文件未被处理 | ❌ 无 |
| [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) | Windows 下 `pre-commit run mypy` 失败：`local_sandbox.py:232` 跨 `create_subprocess` 重载解包产生 10 个 `arg-type` 错误。Linux CI 全绿，导致 CONTRIBUTING.md 描述的 Windows 贡献流程对所有 Windows 贡献者失效 | ❌ 无 |
| [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890) | OpenAI 兼容 provider 忽略 `/v1/models` 返回的 `max_input_tokens`，上下文窗口在两个方向上都判错 | ✅ [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) |

### 🟡 低（解析器边缘情况，均为同源问题，已配齐修复）

[#8906](https://github.com/agentscope-ai/QwenPaw/issues/8906)（`_first_text_in_list()` 遇到前导空文本块返回空串，丢弃真实回答）、[#8910](https://github.com/agentscope-ai/QwenPaw/issues/8910)（`_schema_permits_string()` 忽略 `allOf`）、[#8914](https://github.com/agentscope-ai/QwenPaw/issues/8914)、[#8916](https://github.com/agentscope-ai/QwenPaw/issues/8916)、[#8930](https://github.com/agentscope-ai/QwenPaw/issues/8930)、[#8931](https://github.com/agentscope-ai/QwenPaw/issues/8931)、[#8904](https://github.com/agentscope-ai/QwenPaw/issues/8904)（`json_pointer` 负索引静默写入错误元素）、[#8908](https://github.com/agentscope-ai/QwenPaw/issues/8908)（null keyword 被变成字符串 `"None"`）。

其中 #8906 / #8910 / #8904 / #8908 **四条仍无对应 PR**，是这一批修复链中的缺口。

### ✅ 今日已关闭

[#8956](https://github.com/agentscope-ai/QwenPaw/issues/8956)（Creator App 测试红屏：共享 recovery budget 重复触发终态强制步骤）、[#8844](https://github.com/agentscope-ai/QwenPaw/issues/8844)（Console 消息列表不可键盘聚焦，方向键 / PageUp/PageDown 无法滚动对话）、[#9030](https://github.com/agentscope-ai/QwenPaw/issues/9030)（聊天框排版异常）、[#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978)（Desktop 外链按钮 `window.open` 未迁移到 `openExternalLink`）、[#9035](https://github.com/agentscope-ai/QwenPaw/issues/9035)（明文 HTTP 下 `crypto.randomUUID` 报错）。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 关联 PR / 判断 |
|---|---|---|
| **接入国产决策模型 zleap** | [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) | 当前无对应 PR，但 provider 层正在活跃修复（#8974 / #8615），说明多 provider 扩展是被认可的方向。纳入下一版本的概率**中等**——取决于是否走通用 OpenAI 兼容适配而非定制集成。 |
| **tool_results offloader 缓存定期清理** | [#9039](https://github.com/agentscope-ai/QwenPaw/issues/9039) | 问题描述精准：`cleanup_expired()` 目前仅在 `QwenPawAgent.close()` 调用，长驻 agent 数周不关闭会让 `offload_retention_days` 形同虚设。改动面小、价值明确，**高概率进入下一版本**。建议直接关联到 #9038 一起做。 |
| **浏览器截图输出目录可配置 + TTL 清理** | [#9038](https://github.com/agentscope-ai/QwenPaw/issues/9038) | 当前 `persist_screenshot_async()` 无条件写入 `get_tool_base_dir()`，UI 验证类部署会产生大量堆积。与 #9039 同作者、同主题，**很可能合并为一组"资源生命周期管理"改动**。 |
| **本地模型完整栈**（llama.cpp GPU / 托管 MLX / Console 控制面板） | [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) → [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) → [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 代码已就绪且声明了合并顺序，是**规模最大的下一版本候选特性**，卡在 review 带宽而非设计。 |
| **PowerContext 记忆后端与 Artifact API** | [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | 记忆层是 agent 长期价值的核心，但 PR 体量 XXXL 且为首次贡献者提交，review 成本高。 |
| **per-channel 工具调用紧凑展示** | [#8610](https://github.com/agentscope-ai/QwenPaw/pull/8610) | 解决 IM 场景中 tool call 占多行的体验问题，提供 `full` / `name_only` / `compact` 三档。改动局部、向后兼容（默认 `full`），**具备较快合入条件**。 |

---

## 7. 用户反馈摘要

**痛点一：性能与资源占用（NAS / 低配场景）**
> "当前版本越来越卡了，在 nas 运行操作非常不顺畅，没有之前的版本那么流畅了，是不是因为功能太多占据太大内存的原因？" —— [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056)

功能快速扩张期，轻量部署场景开始承压。这是**"功能丰富度"与"可运行门槛"之间张力的典型信号**，长期看需要官方的资源基线或裁剪方案。

**痛点二：Windows 贡献者体验断裂**
> `pre-commit run mypy` 在 Windows 上对每个贡献者都是坏的，而 Linux CI 是绿的。 —— [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)

CONTRIBUTING.md 承诺的流程与实际不符，这类"文档与现实的落差"对新贡献者劝退效应很强，修复成本却很低（类型注解收敛）。

**痛点三：Skill 权限边界不清**
> 使用 QwenPaw 编辑 PPT 时，一般用户电脑不会有 LibreOffice，所以 AI 经常会写一段 PowerShell 脚本……导致正在编辑的其他 PPT 退出。 —— [#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043)

用户接受 AI 自主寻找替代方案（写脚本），但**不能接受它影响用户当前的文档状态**。诉求是 Skill 层面的资源独占 / 只读保护声明。

**痛点四：跨平台桌面端细节**
[#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978)（"发布插件"按钮点击无反应）与 [#8844](https://github.com/agentscope-ai/QwenPaw/issues/8844)（无鼠标环境下无法滚动对话）反映了同类问题：**Web 实现与 Electron/Desktop 打包环境之间的行为差异，以及可访问性覆盖不足**。两者今日均已关闭，属于正向信号。

**满意度侧写：** 今日可见的用户反馈以缺陷报告为主，无正面评价样本；但从多条 Issue 被快速关闭（5/26）、以及 #9045 自动安装验证流程的存在来看，**发布质量门禁与响应速度是项目的确定性优势**。

---

## 8. 待处理积压（需维护者关注）

### 长期 OPEN 的重要 PR

| PR | 创建距今 | 规模 | 状态说明 | 建议 |
|---|---|---|---|---|
| [#7880](https://github.com/agentscope-ai/QwenPaw/pull/7880) feat(plugins): escalation-only 工具策略钩子 | **约 11 周**（2026-09-19） | XL | 描述中已声明"ready for maintainer review，实现 / 回归 / 单测均已完成" | 这是积压时间最长的 ready 状态 PR，**应给出明确结论（合入或说明阻碍）**，否则对贡献者是负向信号 |
| [#7973](https://github.com/agentscope-ai/QwenPaw/pull/7973) fix(agents): 从被拒媒体 URL 恢复 | **约 10 周**（2026-09-24） | M | 修复 provider 返回 HTTP 400 媒体 URL 无效后，整个会话每轮都失败的死循环 | 属于真实用户阻塞场景，应优先于新特性排期 |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) feat(memory): PowerContext | **约 6 周**（2026-10-22） | XXXL | 首次贡献者提交，长期 OPEN | 建议主动拆分或指定 reviewer 对接，避免大型特性因体量被无限搁置 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | **约 4 周**（2026-11-09） | L~XXL | 三段式依赖链，需按序合并 | 建议先 review 链头的 #8649 并给出结论，否则后两个无法推进 |
| [#8608](https://github.com/agentscope-ai/QwenPaw/pull/8608) fix(console): 允许编辑默认 agent | **约 4 周**（2026-11-06） | S | 小改动、后端 API 已支持，仅放开前端入口 | **低成本高收益，建议本周内合入** |
| [#8610](https://github.com/agentscope-ai/QwenPaw/pull/8610) feat(channels): 紧凑工具调用展示 | **约 4 周**（2026-11-06） | L | 向后兼容，默认行为不变 | 可直接进入下一轮 review |
| [#8615](https://github.com/agentscope-ai/QwenPaw/pull/8615) fix(providers): 识别网关 context-overflow 400 | **约 4 周**（2026-11-07） | XS | 极小改动，与 #8890 同类问题 | 建议与 #8974 同批处理 |

### 无对应修复 PR 的开放 Bug（优先级缺口）

- [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) 飞书通道失联 —— **P0，无直接 fix**
- [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) 工具调用被当纯文本 —— **P0，无 fix**
- [#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) PPT Skill 越界 —— **P0/P1，无 fix**
- [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) / [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) / [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) / [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) —— P1/P2，均无 fix
- [#8906](https://github.com/agentscope-ai/QwenPaw/issues/8906) / [#8910](https://github.com/agentscope-ai/QwenPaw/issues/8910) / [#8904](https://github.com/agentscope-ai/QwenPaw/issues/8904) / [#8908](https://github.com/agentscope-ai/QwenPaw/issues/8908) —— P3，作者已修复同批其他问题，这四条是遗留缺口

### 发布验证跟踪

- [#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045) **v2.3.1-beta.2 安装验证（Release Duty）** —— 截止时间为 2026-12-03 12:36 UTC，当前 **0 评论、状态 OPEN**。应确认该 Issue 是否已逾期未完成四平台验证；若超时未收口，建议在下一版本发布前补齐流程并记录原因。

---

## 附：项目健康度速评

| 维度 | 今日读数 | 评估 |
|---|---|---|
| Issue 周转 | 更新 26 / 关闭 5（19%） | 正常 |
| PR 周转 | 更新 50 / 合并关闭 12（24%） | 偏低，**待合并 38 条构成压力** |
| 回归修复速度 | 5 条回归类 Issue 当日关闭 | 良好 |
| 高质量配对的修复 | 5 组 issue↔PR 精准对应 | 良好 |
| 长期停滞风险 | 8 条 PR 挂起 > 4 周，最长 11 周 | **需干预** |
| 发布流程 | Beta 发布 + 自动安装验证 Issue | 规范，但 #9045 尚未收口 |

**一句话结论：** QwenPaw 处于高频迭代与广泛兼容性打磨并行的阶段，Bug 收敛机制运转良好；当前最主要的风险不是问题发现能力，而是 **PR review 带宽**——38 条待合并、8 条长期停滞，正在成为特性和修复落地的实际瓶颈。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报（2026-12-04）

> 数据窗口：截至 2026-12-03 的过去 24 小时；样本为评论数最多的 30 条 Issue 与 20 条 PR。PR 评论数在给定数据中缺失，因此 PR 侧主要按变更范围和潜在影响分析，无法精确按讨论热度排序。

## 1. 今日速览

项目今日维持高强度运转：24 小时内 **425 条 Issue、500 条 PR 更新**，但 **0 个新版本发布**。Issue 侧新开/活跃 337 条、关闭 88 条，关闭率约 **20.7%**；PR 侧待合并 338 条、已合并/关闭 162 条，处理率约 **32.4%**，评审队列压力明显。讨论高度集中在**会话状态、上下文压缩与网关性能**，最高热 Issue [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) 有 112 条评论，约为第二名的 4.9 倍。Top30 Issue 中仅 4 条已关闭，说明高讨论条目多为长期未决的架构或稳定性问题。整体健康度：**活跃度和工程吞吐高，但 P2 级会话/网关缺陷与 338 条待合并 PR 是当前主要风险**。

## 2. 版本发布

今日 Releases 为 **0**，无新版本、破坏性变更或迁移注意事项。

## 3. 项目进展

今日样本中明确关闭的高影响项集中在平台兼容、MCP 认证、cron 多 profile 和桌面端状态展示：

- [#157356](https://github.com/NousResearch/hermes-agent/issues/157356) **[CLOSED, P1]** Windows gateway 因 `whoami.exe` 解析到捆绑 Git 的 coreutils 而报 `service_identity_unverified`。这是今日样本中唯一 P1，已关闭，具体修复 PR 未在样本中展示。
- [#89412](https://github.com/NousResearch/hermes-agent/issues/89412) **[CLOSED, P2]** MCP OAuth 流程对不主动返回 401 的服务器（如 Google Gmail MCP）不触发的问题已关闭。
- [#146428](https://github.com/NousResearch/hermes-agent/issues/146428) **[CLOSED, P2]** 多 profile 下 cron 投递因 `UnscopedSecretError` 永久静默卡死的问题已关闭。
- [#142925](https://github.com/NousResearch/hermes-agent/issues/142925) **[CLOSED, P2]** Desktop Context-usage 弹层在无常驻 agent 的会话中永久为空的问题已关闭。
- [#147033](https://github.com/NousResearch/hermes-agent/pull/147033) **[CLOSED, P2]** `fix(kanban): reject incompatible PR review handoffs`，避免 `local-only` 任务携带 PR handoff 元数据时被错误推进到 review。

PR 侧今日共有 **162 条合并/关闭更新**，但 Top20 样本中仅 [#147033](https://github.com/NousResearch/hermes-agent/pull/147033) 明确标记为 CLOSED，其余高影响 PR 仍在待合并状态。正在推进的重点包括：

- **MCP 现代化**：[#163702](https://github.com/NousResearch/hermes-agent/pull/163702) 将 `protocol: auto` 切换为 MCP 2026-07-28 `server/discover` 优先，并抽取 `policy.py`；[#163698](https://github.com/NousResearch/hermes-agent/pull/163698) 统一 MCP OAuth 到 `tools/mcp/auth/`，删除 7 个遗留模块。
- **安全边界**：[#163681](https://github.com/NousResearch/hermes-agent/pull/163681) 阻止 Hermes 自发 turn 通过 `hermes chat -q` 合并 PR 或推送 `main`，强化“自动 turn 不能获得人类权限”的边界。
- **桌面端与项目会话**：[#163208](https://github.com/NousResearch/hermes-agent/pull/163208) 持久化并跨设备同步项目聊天归属；[#163623](https://github.com/NousResearch/hermes-agent/pull/163623)、[#163635](https://github.com/NousResearch/hermes-agent/pull/163635) 改进工具标签、模型名和工具抽屉交互。
- **工程效率**：[#163570](https://github.com/NousResearch/hermes-agent/pull/163570) 用 `tsrs` 替换 JS typecheck；[#163587](https://github.com/NousResearch/hermes-agent/pull/163587) 用 Oxlint 替换 ESLint；[#163576](https://github.com/NousResearch/hermes-agent/pull/163576) 将 `tests-js` 从 231s 降到 23–28s；[#163691](https://github.com/NousResearch/hermes-agent/pull/163691)、[#163660](https://github.com/NousResearch/hermes-agent/pull/163660) 清理测试 mock 与死代码。
- **插件生态**：[#163055](https://github.com/NousResearch/hermes-agent/pull/163055) 新增 `hermes-mesh` v1.8.0；[#163154](https://github.com/NousResearch/hermes-agent/pull/163154) 升级 Cadence 1.2.0；[#163097](https://github.com/NousResearch/hermes-agent/pull/163097) 升级 aether 0.2.0；[#163697](https://github.com/NousResearch/hermes-agent/pull/163697) 新增 infer provider。

整体看，项目今日在 **MCP 协议/认证重构、安全边界、桌面端体验和 CI 效率** 上推进明显，但核心会话/压缩类缺陷仍多处于讨论或待修状态。

## 4. 社区热点

- [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) **[OPEN, P4, 112 评论]** RFC：DOC-CHAIN SUBSTRATE'S NETWORK——围绕持久记录、来源保留、压缩后可重读、治理与 compaction。虽然标签为 P4，但讨论量远超其他 Issue，说明**长会话记忆与压缩架构**是当前最大的设计共识瓶颈。
- [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) **[OPEN, P2, 23 评论]** Gateway 每次变更都重读整个 session history，数千会话时占用 1.5–2.5 个 CPU 核，Desktop 请求 30s 超时。诉求是**网关横向扩展与增量读取**。
- [#137287](https://github.com/NousResearch/hermes-agent/issues/137287) **[OPEN, P2, 21 评论, 👍1]** Desktop transcript 随机重复、错序或丢失消息。用户核心诉求是**会话数据可信度**。
- [#123985](https://github.com/NousResearch/hermes-agent/issues/123985) **[OPEN, P2, 20 评论]** 原地 compaction 后 Desktop 重复渲染会话最早消息，且 DB 中存在两份 display 行。与 #137287 同属会话/压缩状态一致性主题。
- [#138836](https://github.com/NousResearch/hermes-agent/issues/138836) **[OPEN, P2, 18 评论]** Desktop/TUI Kanban 通知策略与生命周期缺口，涉及 notify/wake、compaction 连续性和持久投递。
- [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) **[OPEN, P2, 18 评论, 👍9]** Anthropic OAuth 用量把 0–1% 利用率错误显示为 100% used。点赞数最高之一，属于**计费/配额展示可信度**问题。
- [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) **[OPEN, P3, 15 评论]** Proactivity：Hermes 主动为用户安排提醒/任务，但需审批卡、安静低成本、易停止。由 `teknium1` 提出，路线图信号较强。
- PR 侧虽无评论数，但 [#163702](https://github.com/NousResearch/hermes-agent/pull/163702)、[#163698](https://github.com/NousResearch/hermes-agent/pull/163698) 的 MCP 协议/认证重构，以及 [#163681](https://github.com/NousResearch/hermes-agent/pull/163681) 的权限边界加固，是今日最具结构影响的变更。

社区诉求可归纳为两点：**长会话数据必须可信，网关必须可扩展**；其次是 Windows/Desktop 跨平台体验与 cron/Kanban 自动化可靠性。

## 5. Bug 与稳定性

### P1

- [#157356](https://github.com/NousResearch/hermes-agent/issues/157356) **[CLOSED]** Windows gateway 启动失败：`whoami.exe` 解析到捆绑 Git 的 coreutils，导致 `service_identity_unverified`。已关闭；样本中未见对应 fix PR，具体修复方式未展示。

### P2：会话/压缩数据完整性

- [#137287](https://github.com/NousResearch/hermes-agent/issues/137287) Desktop transcript 重复、错序、丢失消息；`needs-repro`，**未见 fix PR**。
- [#123985](https://github.com/NousResearch/hermes-agent/issues/123985) compaction 后首消息重复渲染，DB 存在重复 display 行；**未见 fix PR**。
- [#143402](https://github.com/NousResearch/hermes-agent/issues/143402) compaction 写回因 `int(None)` 失败，压缩结果被静默丢弃；**未见 fix PR**。
- [#139959](https://github.com/NousResearch/hermes-agent/issues/139959) Turn-lease 续约被进程级 SessionDB 写锁饿死，长 turn 被硬中断；**未见 fix PR**。
- [#158976](https://github.com/NousResearch/hermes-agent/issues/158976) `state_meta` 中已结算 admission 结果从不删除，`state.db` 增长约 1GB；**未见 fix PR**。

### P2：网关/性能/多 profile

- [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) Gateway 全量重读 session history，CPU 与 Desktop 超时随存储增长；**未见 fix PR**。
- [#145259](https://github.com/NousResearch/hermes-agent/issues/145259) 多 profile gateway 只刷新 launch home 的 channel directory，命名 profile 文件冻结；**未见 fix PR**。
- [#46276](https://github.com/NousResearch/hermes-agent/issues/46276) per-profile systemd user gateway 单元更新后仍报 outdated，PATH 不匹配；**未见 fix PR**。

### P2：Windows/桌面端

- [#151351](https://github.com/NousResearch/hermes-agent/issues/151351) Windows TicketBridge 在 10s/30s 定时器下杀死 python helper，一次慢 ticket 触发完整 boot 重跑。已有修复 PR [#152567](https://github.com/NousResearch/hermes-agent/pull/152567) **OPEN（draft，依赖 #147624）**。
- [#127261](https://github.com/NousResearch/hermes-agent/issues/127261) git-bash `/etc/profile` 覆盖 `TMPDIR`，系统提示“TMPDIR points here”与实际不符；**未见 fix PR**。
- [#151619](https://github.com/NousResearch/hermes-agent/issues/151619) Safari webapp 长 prompt 在发送前因 Web Lock 名称超过 1024 字符而挂起；**未见 fix PR**。

### P2：计费、工具校验与自动化

- [#58226](https://github.com/NousResearch/hermes-agent/issues/58226) Anthropic OAuth 低用量窗口显示为 100% used；👍9，**未见 fix PR**。
- [#123345](https://github.com/NousResearch/hermes-agent/issues/123345) `terminal(notify=true)` 布尔值被校验器拒绝；**未见 fix PR**。
- [#93592](https://github.com/NousResearch/hermes-agent/issues/93592) `background_review` 在主 provider 失败时忽略 `fallback_chain`；`needs-repro`，**未见 fix PR**。
- [#140222](https://github.com/NousResearch/hermes-agent/issues/140222) 带 monitor 的 agent cron 每次未变化 tick 都创建空 session；**未见 fix PR**。
- [#156311](https://github.com/NousResearch/hermes-agent/issues/156311) sealed Docker 镜像中 `check_runtime` 误报 install out of sync；**未见 fix PR**。
- [#134029](https://github.com/NousResearch/hermes-agent/issues/134029) `hermes pm update node` 因 pin 解析 404 失败；**未见 fix PR**。
- [#135344](https://github.com/NousResearch/hermes-agent/issues/135344) macOS 上 Kanban dispatcher 的 `_pid_recycled` 精确比较导致活跃 worker 被判回收并重复；**未见 fix PR**。

### 安全加固

- [#163681](https://github.com/NousResearch/hermes-agent/pull/163681) **[OPEN]** 阻止 Hermes 自发 turn 通过 `hermes chat -q` 合并 PR 或推送 `main`。这是重要的权限边界修复，建议优先评审。

## 6. 功能请求与路线图信号

- [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) **Proactivity**：Hermes 主动安排帮助、审批卡、安静低成本、易停止。由 `teknium1` 提出，设计完整，路线图信号强；但样本中**尚无实现 PR**，短期更可能进入设计/评审而非下一补丁版本。
- [#96532](https://github.com/NousResearch/hermes-agent/issues/96532) 允许隐藏 app-managed “This device” gateway，👍14，为样本中点赞最高的功能请求之一。改动范围相对局部，**较可能进入桌面端后续版本**。
- [#96704](https://github.com/NousResearch/hermes-agent/issues/96704) 新增 `evals/skills/` 配对实验，衡量 agent 自写 skills 是否真正有效；`needs-decision`。与“self-improving agent”定位高度相关，但需设计决策，**短期不确定性较高**。
- [#64890](https://github.com/NousResearch/hermes-agent/issues/64890) 将 `POST /v1/runs` 的 per-run metadata 传递到 MCP `tools/call`。与 [#163702](https://github.com/NousResearch/hermes-agent/pull/163702)、[#163698](https://github.com/NousResearch/hermes-agent/pull/163698) 的 MCP 现代化方向一致，**可能随后续 MCP 重构推进**。
- [#63651](https://github.com/NousResearch/hermes-agent/issues/63651) 在 Telegram/gateway 上为 memory/skills 写审批提供按钮和回复意图。方向明确，但涉及多平台交互，优先级 P3，**短期落地概率中等**。
- 已有实现 PR 中，[#163208](https://github.com/NousResearch/hermes-agent/pull/163208) 项目聊天跨设备同步、[#163635](https://github.com/NousResearch/hermes-agent/pull/163635) 工具抽屉自动收起、[#163623](https://github.com/NousResearch/hermes-agent/pull/163623) 工具标签宽度修复，均属于低风险桌面体验改进，**较可能进入下一版本**。
- 插件目录类 PR（[#163055](https://github.com/NousResearch/hermes-agent/pull/163055)、[#163154](https://github.com/NousResearch/hermes-agent/pull/163154)、[#163097](https://github.com/NousResearch/hermes-agent/pull/163097)、[#163697](https://github.com/NousResearch/hermes-agent/pull/163697)）风险低，通常可较快合入。

## 7. 用户反馈摘要

> 未提供评论原文，以下从 Issue 摘要、评论量与点赞数推断。

- **长会话信任是最大痛点**：transcript 重复/错序/丢失、compaction 后重复渲染、压缩结果静默丢弃，说明用户在高频长会话中直接感知到数据不一致。相关 Issue 讨论量高且多为 P2。
- **规模化使用遇到网关瓶颈**：数千 session 时 gateway CPU 高、Desktop 30s 超时、`state.db` 膨胀到约 1GB、turn-lease 被写锁饿死。反馈来自重度多会话/多 worker 用户，属于“用得更深才暴露”的扩展性问题。
- **Windows 桌面端体验仍是短板**：非正常关机后 gateway 启动失败、TicketBridge 定时杀死 helper、git-bash 覆盖 TMPDIR。问题跨越启动、连接和终端环境，说明 Windows 路径仍有系统性摩擦。
- **计费展示错误影响信任**：Anthropic OAuth 低用量显示 100% used，获 9 个 👍，属于用户会立即注意到并影响配额判断的问题。
- **工具与 MCP 易用性问题**：`notify=true` 布尔值被拒、MCP OAuth 不触发、插件发现不跳过 `.muse-plugin` 并产生警告。用户期望更宽松的入参校验和更主动的认证流程。
- **多 profile/多路复用配置复杂**：gateway 单元 outdated、channel directory 冻结、cron 投递 secret 作用域错误，说明多 profile 场景的配置一致性仍需加强。
- **正向信号**：架构 RFC 获得 112 条评论，说明核心社区愿意深度参与设计；隐藏本地 gateway 获 14 👍，插件目录持续有社区提交，生态活跃度良好。但当前样本以问题报告为主，满意度数据有限。

## 8. 待处理积压

以下为创建时间较早、仍 OPEN 且影响较大的条目，建议维护者按主题集中 triage：

- **会话/压缩/状态一致性集群**：[#137287](https://github.com/NousResearch/hermes-agent/issues/137287)（2026-10-12）、[#123985](https://github.com/NousResearch/hermes-agent/issues/123985)（2026-09-26）、[#143402](https://github.com/NousResearch/hermes-agent/issues/143402)（2026-10-23）、[#139959](https://github.com/NousResearch/hermes-agent/issues/139959)（2026-10-16）、[#158976](https://github.com/NousResearch/hermes-agent/issues/158976)（2026-11-22）。这是当前最值得组成专项的缺陷簇。
- **网关/多 profile 集群**：[#146643](https://github.com/NousResearch/hermes-agent/issues/146643)（2026-10-29）、[#145259](https://github.com/NousResearch/hermes-agent/issues/145259)（2026-10-26）、[#46276](https://github.com/NousResearch/hermes-agent/issues/46276)（2026-06-14，已约 5.7 个月）。其中 #46276 长期未决，影响 Linux systemd 多 profile 用户。
- **Windows/桌面集群**：[#151351](https://github.com/NousResearch/hermes-agent/issues/151351)（2026-11-08，已有 draft PR [#152567](https://github.com/NousResearch/hermes-agent/pull/152567) 等待 #147624）、[#127261](https://github.com/NousResearch/hermes-agent/issues/127261)（2026-09-29）。
- **计费与工具校验**：[#58226](https://github.com/NousResearch/hermes-agent/issues/58226)（2026-07-04，👍9，已约 5 个月）、[#123345](https://github.com/NousResearch/hermes-agent/issues/123345)（2026-09-26）、[#93592](https://github.com/NousResearch/hermes-agent/issues/93592)（2026-08-24，`needs-repro`）。
- **功能/设计待决策**：[#96704](https://github.com/NousResearch/hermes-agent/issues/96704)（2026-08-27，`needs-decision`）、[#64890](https://github.com/NousResearch/hermes-agent/issues/64890)（2026-07-15）、[#63651](https://github.com/NousResearch/hermes-agent/issues/63651)（2026-07-13）。
- **长期 PR**：[#124210](https://github.com/NousResearch/hermes-agent/pull/124210)（2026-09-26，`needs-decision`）提供 persisted-row/MCP transform hooks 等 embedder 能力，已开放约 2.3 个月，建议明确取舍。
- **架构瓶颈而非简单积压**：[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)（2026-10-23）虽创建较早，但 112 条评论显示仍在高强度讨论，应视为设计共识问题而非“无人处理”。

**健康度结论**：项目今日活跃度高、工程清理和 MCP 现代化推进明显，但 **338 条待合并 PR** 与 **会话/压缩/网关 P2 缺陷簇** 是主要风险。建议下一阶段优先集中处理 session-state/compression 与 gateway scale 两类问题，并对长期 `needs-repro`/`needs-decision` 条目给出明确结论，以降低积压不确定性。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报 | 2026-12-04

## 1. 今日速览

过去 24 小时 AstrBot 保持高活跃：Issues 更新 13 条（新开/活跃 6、关闭 7），PR 更新 39 条（待合并 26、已合并/关闭 13），并发布补丁版本 v4.30.3。整体看，今日工作集中在 **Telegram 轮询稳定性、版本切换/升级体验、模型配置 UI 与 ChatUI 迭代**。项目响应速度尚可，但 PR 待合并占比约 66.7%（26/39），review 队列压力较明显。风险点主要是 Telegram 消息丢失、沙箱进程回收失败、升级/降级迁移冲突，以及长期未决的插件/本体隔离 RFC。

---

## 2. 版本发布

### v4.30.3（2026-12-03）

- Release：[v4.30.3](https://github.com/AstrBotDevs/AstrBot/releases/tag/v4.30.3)
- 发布准备 PR：[#11634 chore: bump version to 4.30.3](https://github.com/AstrBotDevs/AstrBot/pull/11634)

**更新内容与注意事项：**

- v4.30.3 为补丁版本。发布说明提示：v4.30.0 包含大量更新，若从 v4.30.0 之前版本升级，建议先阅读 [v4.30.0 更新日志](https://github.com/AstrBotDevs/AstrBot/releases/tag/v4.30.0)。
- 根据 #11634，本次发布同步项目与包版本至 `4.30.3`，补充中英文发布说明，并包含对 v4.30.0/v4.30.2 中间歇性桌面启动失败的修复说明。
- 提供数据中**未展示明确的破坏性变更清单**；但存在迁移相关风险反馈：[#11527 降级到 4.29 后 WebChat 500，重新升级到 4.30 因 V2/V3 迁移冲突无法启动](https://github.com/AstrBotDevs/AstrBot/issues/11527)。跨 v4.30.0 升级仍建议备份数据库、查看 v4.30.0 说明，并避免跨迁移版本直接降级后再升级。
- 对 `uv tool` / CLI 安装用户，WebUI 更新失败问题已有修复 PR：[#11621 fix: show CLI upgrade instructions in the WebUI](https://github.com/AstrBotDevs/AstrBot/pull/11621)，建议优先使用对应包管理器命令升级。

---

## 3. 项目进展

今日 PR 更新中 13 条为已合并/关闭状态。按影响面看，主要推进了补丁发布、版本切换安全提示、更新提示修复、模型配置 UI 简化等。

| PR | 状态 | 推进内容 |
|---|---|---|
| [#11634 chore: bump version to 4.30.3](https://github.com/AstrBotDevs/AstrBot/pull/11634) | CLOSED | 准备 v4.30.3 补丁发布，同步版本与中英文 release notes。 |
| [#11491 feat(dashboard): confirm version switches with backup and breaking-change warnings](https://github.com/AstrBotDevs/AstrBot/pull/11491) | CLOSED | 版本切换时要求确认备份，标记含兼容性/升级说明的 release，并提示跨迁移降级风险。直接改善升级/降级体验。 |
| [#11621 fix: show CLI upgrade instructions in the WebUI](https://github.com/AstrBotDevs/AstrBot/pull/11621) | CLOSED | 针对 CLI/uv/pip 安装场景，在 WebUI 更新失败时展示包管理器升级命令，回应 [#11620](https://github.com/AstrBotDevs/AstrBot/issues/11620)。 |
| [#11187 perf: simplify model config panel](https://github.com/AstrBotDevs/AstrBot/pull/11187) | CLOSED | 简化模型配置面板，支持直接编辑 reasoning effort、temperature、top-p、输出限制等，空字段保存时省略，关闭 [#11175](https://github.com/AstrBotDevs/AstrBot/issues/11175)。 |
| [#11502 fix(dashboard): decouple platform logo_token and resolve plugin adapter logos globally](https://github.com/AstrBotDevs/AstrBot/pull/11502) | CLOSED | 修复插件注册平台适配器的 `logo_token` 伪配置字段与 logo 解析问题。 |
| [#11082 大肥鱼鱼咖](https://github.com/AstrBotDevs/AstrBot/pull/11082) | CLOSED | 商业 fork/托管 QQ 官方机器人 SaaS 产品化提案，已关闭；非核心主线进展，需谨慎解读。 |

**整体判断：** 今日进展以补丁级稳定性和 Dashboard/更新体验为主，属于“维护性前进”；架构级插件隔离仍停留在 RFC 阶段，尚未进入实现推进。

---

## 4. 社区热点

> 注：PR 数据中评论数字段缺失，以下热点主要依据 Issues 评论/👍、影响面及同日关联 PR 判断。

1. **[#3210 RFC: AstrBot Plugin and Core Isolation Architecture](https://github.com/AstrBotDevs/AstrBot/issues/3210)**  
   13 条评论、16 👍，为今日最高讨论热度。议题自 2025-10-31 持续更新，聚焦插件数量增长后的依赖冲突、安全隐患、可维护性与数据安全，提出插件与本体隔离架构。背后诉求是：**插件生态快速扩张后，核心系统需要更强的隔离与依赖治理能力**。

2. **[#8940 合并转发消息中，bot 发送的内容不可见](https://github.com/AstrBotDevs/AstrBot/issues/8940)**  
   4 条评论，长期开放。QQ 个人号部署场景下，bot 无法看到合并转发中自己发送的消息。反映平台适配层对 bot 自身消息识别与合并转发解析仍有边界问题。

3. **Telegram 稳定性集群：[#11636](https://github.com/AstrBotDevs/AstrBot/issues/11636) + [#11637](https://github.com/AstrBotDevs/AstrBot/pull/11637) + [#11639](https://github.com/AstrBotDevs/AstrBot/pull/11639)**  
   #11636 报告 4.30.2 在代理抖动时反复重建 client，`mark-all-fetched-updates` 导致消息丢失。同日出现两个修复 PR：#11637 防止轮询恢复期间 update loss/rebuild loop，#11639 使用活跃 Telegram client 处理 in-flight replies。属于今日工程响应最集中的稳定性问题。

4. **升级/更新体验集群：[#11527](https://github.com/AstrBotDevs/AstrBot/issues/11527)、[#11620](https://github.com/AstrBotDevs/AstrBot/issues/11620)、[#11491](https://github.com/AstrBotDevs/AstrBot/pull/11491)、[#11621](https://github.com/AstrBotDevs/AstrBot/pull/11621)**  
   用户痛点集中在降级后 WebChat 500、V2/V3 迁移冲突、`uv tool` 安装下 WebUI 更新误导。相关 PR 已关闭/合并，说明维护者正在补齐版本切换与 CLI 更新提示。

5. **ChatUI 迭代 PR 集群**  
   [#11630 管理 subagents](https://github.com/AstrBotDevs/AstrBot/pull/11630)、[#11551 侧边栏上下文菜单与置顶](https://github.com/AstrBotDevs/AstrBot/pull/11551)、[#11487 暗色主题层次](https://github.com/AstrBotDevs/AstrBot/pull/11487)、[#11454 回复中 logo 动画](https://github.com/AstrBotDevs/AstrBot/pull/11454)、[#11453 消息操作悬浮提示](https://github.com/AstrBotDevs/AstrBot/pull/11453)、[#11443 工作台打开时固定顶栏](https://github.com/AstrBotDevs/AstrBot/pull/11443) 等集中开放，显示 ChatUI 正在经历一轮密集体验优化。

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | Fix PR / 备注 |
|---|---|---|---|
| 高 | [#11635 4.30 本地 shell 会话未回收沙箱包装进程，僵尸累积耗尽 PID 配额](https://github.com/AstrBotDevs/AstrBot/issues/11635) | OPEN | 容器内出现 `Cannot fork`，但内存充足、服务部分可用。提供数据中未见 fix PR，需优先 triage。 |
| 高 | [#11636 Telegram 长轮询在代理抖动时反复重建 client，重建期间 mark-all-fetched-updates 导致消息丢失（4.30.2）](https://github.com/AstrBotDevs/AstrBot/issues/11636) | OPEN | 已有 [#11637](https://github.com/AstrBotDevs/AstrBot/pull/11637)、[#11639](https://github.com/AstrBotDevs/AstrBot/pull/11639) 两个 open fix PR。 |
| 高 | [#11602 关闭“沙箱能力需要 AstrBot 管理员权限”后，普通用户又能让 send_message_to_user 发到任意会话](https://github.com/AstrBotDevs/AstrBot/issues/11602) | CLOSED | 安全问题，涉及权限检查复用错误。提供数据未关联 fix PR，建议回归验证关闭原因。 |
| 高 | [#11527 降级到 4.29 后 WebChat 500，重新升级到 4.30 因 V2/V3 迁移冲突无法启动](https://github.com/AstrBotDevs/AstrBot/issues/11527) | CLOSED | 升级/降级迁移兼容问题；未见关联 fix PR，需确认是否已文档化或由 #11491 类改动缓解。 |
| 中 | [#8940 合并转发消息中，bot 发送的内容不可见](https://github.com/AstrBotDevs/AstrBot/issues/8940) | OPEN | 平台适配问题，长期开放，未见 fix PR。 |
| 中 | [#11628 知识库 WebUI 文件上传和 URL 导入会丢失显式设置的零分块重叠](https://github.com/AstrBotDevs/AstrBot/issues/11628) | OPEN | 设 `chunk_overlap=0` 时字段被省略，服务端回退到 50；未见 fix PR。 |
| 中 | [#11383 QQ 官方机器人平台下 At(qq="all")（@全体成员）被静默丢弃](https://github.com/AstrBotDevs/AstrBot/issues/11383) | CLOSED | QQ 官方适配器解析问题，已关闭；未见关联 fix PR。 |
| 中 | [#11632 插件 builtin_commands_extension 调用 llm 异常：Save session changes through the session override API](https://github.com/AstrBotDevs/AstrBot/issues/11632) | CLOSED | 插件/会话覆盖 API 异常，已关闭；需关注是否与协议端切换相关。 |
| 低/体验 | [#11620 使用 uv 安装的 AstrBot 无法通过 WebUI 更新，当前实现具有显著误导性](https://github.com/AstrBotDevs/AstrBot/issues/11620) | CLOSED | 已由 [#11621](https://github.com/AstrBotDevs/AstrBot/pull/11621) 处理，改为展示 CLI 升级指令。 |
| 低/文档 | [#11608 metadata 文档没有 views 字段，按规范示例写元数据的插件 WebUI 入口名会静默变成目录名](https://github.com/AstrBotDevs/AstrBot/issues/11608) | CLOSED | 文档缺口导致静默错误，已关闭。 |
| 低/UI | [#11175 明确区分未设置的采样参数和界面预设值，防止用户误解](https://github.com/AstrBotDevs/AstrBot/issues/11175) | CLOSED | 已由 [#11187](https://github.com/AstrBotDevs/AstrBot/pull/11187) 关闭，模型参数编辑体验改善。 |

---

## 6. 功能请求与路线图信号

| 需求/方向 | 相关链接 | 判断 |
|---|---|---|
| 插件与核心隔离架构 | [#3210](https://github.com/AstrBotDevs/AstrBot/issues/3210) | 架构级 RFC，13 评论/16 👍，讨论周期已超一年。涉及依赖隔离、安全、可维护性，短期不太可能进入 patch，但属于中长期核心路线图信号。 |
| 群聊 @ 处理策略：共享上下文时可选“补充当前任务”或“独立排队” | [#11591](https://github.com/AstrBotDevs/AstrBot/issues/11591) | 需求明确，源于群聊并发导致头像串单。尚无对应 PR，需要调度/配置设计，短期落地不确定。 |
| ChatUI 功能合集：subagents 管理、侧边栏置顶、暗色主题、动画、悬浮提示、固定顶栏 | [#11630](https://github.com/AstrBotDevs/AstrBot/pull/11630)、[#11551](https://github.com/AstrBotDevs/AstrBot/pull/11551)、[#11487](https://github.com/AstrBotDevs/AstrBot/pull/11487)、[#11454](https://github.com/AstrBotDevs/AstrBot/pull/11454)、[#11453](https://github.com/AstrBotDevs/AstrBot/pull/11453)、[#11443](https://github.com/AstrBotDevs/AstrBot/pull/11443) | 多个 open PR 集中出现，较可能进入后续 ChatUI 迭代批次。 |
| WebChat 按模型选择 reasoning effort | [#11324](https://github.com/AstrBotDevs/AstrBot/pull/11324) | 已有 open PR，关联 #9731/#9483，若 review 通过可进入近期版本。 |
| Google Vertex AI Provider | [#10891](https://github.com/AstrBotDevs/AstrBot/pull/10891) | 长期 open PR，增加 Gemini adapter 的 Vertex AI preset，属于 provider 扩展；需维护者 review。 |
| MiniMax Token Plan 默认模型更新到 M4 | [#11638](https://github.com/AstrBotDevs/AstrBot/pull/11638) | open PR，更新默认模型与模型发现，属于增量集成。 |
| FishAudio TTS 默认模型改为 s3-pro | [#11633](https://github.com/AstrBotDevs/AstrBot/pull/11633) | open PR，供应商默认值更新，低风险。 |
| 模型采样参数 UI 明确化 | [#11175](https://github.com/AstrBotDevs/AstrBot/issues/11175) → [#11187](https://github.com/AstrBotDevs/AstrBot/pull/11187) | 已关闭并有关联 PR，较可能已进入近期发布队列。 |

---

## 7. 用户反馈摘要

- **Telegram 国内用户痛点突出**：用户认可 4.30.2 尝试修复轮询问题，但实际出现严重“吞信息”，回退到 4.29.4 后明显减轻。说明代理抖动场景下的稳定性仍是 Telegram 用户核心诉求。[#11636](https://github.com/AstrBotDevs/AstrBot/issues/11636)
- **升级/降级与更新流程容易误导**：`uv tool` 安装用户通过 WebUI 更新失败，进度停在 45%；降级后 WebChat 500、再升级触发 V2/V3 迁移冲突。用户需要更明确的安装方式识别、备份提示和迁移说明。[#11620](https://github.com/AstrBotDevs/AstrBot/issues/11620)、[#11527](https://github.com/AstrBotDevs/AstrBot/issues/11527)
- **群聊共享上下文存在并发串扰**：群内 A、B 同时 @ 机器人时，任务可能互相污染；用户希望保留群聊记忆，但每个新 @ 能独立排队处理。[#11591](https://github.com/AstrBotDevs/AstrBot/issues/11591)
- **QQ 个人号合并转发场景仍有盲区**：bot 看不到合并转发中自己发送的内容，影响引用上下文和连续对话。[#8940](https://github.com/AstrBotDevs/AstrBot/issues/8940)
- **配置 UI 的“默认值”容易误解**：temperature/top-p 显示默认值但未修改不生效，用户曾误以为系统默认已设置。相关反馈已通过 #11187 改善。[#11175](https://github.com/AstrBotDevs/AstrBot/issues/11175)
- **插件文档缺口造成静默错误**：`metadata.yaml` 的 `views` 字段未在文档中说明，导致 WebUI 入口名变成目录名，且无报错提示，增加插件作者调试成本。[#11608](https://github.com/AstrBotDevs/AstrBot/issues/11608)
- **安全边界仍受关注**：普通用户在特定配置下可通过 `send_message_to_user` 向任意会话发消息，说明权限检查复用逻辑需要更严格的回归测试。[#11602](https://github.com/AstrBotDevs/AstrBot/issues/11602)

---

## 8. 待处理积压

| 积压项 | 创建/更新时间 | 状态 | 关注理由 |
|---|---|---|---|
| [#3210 插件与核心隔离 RFC](https://github.com/AstrBotDevs/AstrBot/issues/3210) | 创建 2025-10-31，更新 2026-12-03 | OPEN | 长期架构 RFC，13 评论/16 👍。影响插件生态依赖冲突与安全，建议明确阶段目标与决策时间点。 |
| [#8940 合并转发中 bot 消息不可见](https://github.com/AstrBotDevs/AstrBot/issues/8940) | 创建 2026-06-21，更新 2026-12-03 | OPEN | 已开放约 5.5 个月，平台适配类问题，影响 QQ 个人号连续对话体验。 |
| [#10891 Google Vertex AI Provider](https://github.com/AstrBotDevs/AstrBot/pull/10891) | 创建 2026-10-31，更新 2026-12-03 | OPEN | Provider 扩展 PR 已开放约 1 个月，涉及依赖版本下限，建议给出 review 结论或拆分。 |
| [#10567 fix: report plugin reload failures and restore empty backup directories](https://github.com/AstrBotDevs/AstrBot/pull/10567) | 创建 2026-10-15，更新 2026-12-03 | OPEN | 插件更新失败上报与空备份目录恢复，开放约 1.5 个月，影响插件更新可靠性。 |
| [#11635 沙箱包装进程未回收导致 PID 耗尽](https://github.com/AstrBotDevs/AstrBot/issues/11635) | 创建 2026-12-03 | OPEN | 新近高危稳定性问题，容器内 `Cannot fork`，建议优先定位。 |
| [#11636 Telegram 消息丢失](https://github.com/AstrBotDevs/AstrBot/issues/11636) | 创建 2026-12-03 | OPEN | 已有关联 fix PR，但影响消息可达性，建议尽快验证并回落补丁。 |
| ChatUI 开放 PR 批次 | 2026-11-28 至 2026-12-03 | OPEN | [#11443](https://github.com/AstrBotDevs/AstrBot/pull/11443)、[#11453](https://github.com/AstrBotDevs/AstrBot/pull/11453)、[#11454](https://github.com/AstrBotDevs/AstrBot/pull/11454)、[#11487](https://github.com/AstrBotDevs/AstrBot/pull/11487)、[#11551](https://github.com/AstrBotDevs/AstrBot/pull/11551)、[#11630](https://github.com/AstrBotDevs/AstrBot/pull/11630) 集中待审，review 负载较高。 |
| [#11591 群聊 @ 处理策略](https://github.com/AstrBotDevs/AstrBot/issues/11591) | 创建 2026-12-02 | OPEN | 需求清晰但暂无 PR，涉及会话调度与共享上下文语义，建议先形成设计结论。 |
| [#11628 知识库零分块重叠丢失](https://github.com/AstrBotDevs/AstrBot/issues/11628) | 创建 2026-12-03 | OPEN | 影响知识库分块参数准确性，暂无 fix PR，建议纳入近期修复。 |

**数据说明：** PR 评论数字段在提供数据中为 `undefined`，热点排序主要依据 Issues 评论/反应与同日关联 PR；Release 摘要为截断内容，版本说明以 GitHub Release 与 #11634 可确认信息为准。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报（2026-12-04）

> 数据范围：过去 24 小时 GitHub Discussions 更新 124 条；新版本发布 0 个；最新 Releases 为空。该仓库未启用 GitHub Issues/PR，社区讨论集中于 Discussions。

## 1. 今日速览

今日项目呈“高讨论、低发布”状态：过去 24 小时 Discussions 更新 124 条，Top15 讨论中最高评论数达 28 条，但新版本发布为 0、Releases 为空，官方交付侧缺乏可核验增量。社区热度主要集中在插件生态、插件发现、长会话稳定性、桌面端崩溃与 UI 性能。稳定性讨论中 OOM、会话日志格式错误、自动压缩不收敛、Windows 启动崩溃等问题影响面较大。整体健康度判断：生态活跃度高，但稳定性风险与维护响应节奏需重点关注；展示的 Top15 讨论点赞均为 0，互动以评论、求助和争议型讨论为主。

## 2. 版本发布

本日无新版本发布（0 个），最新 Releases 无。

- 无版本号可列。
- 无更新内容、破坏性变更或迁移注意事项可述。
- 按仓库机制，代码合并经 Releases 落地；本次无 Release，因此无法从 changelog 核验官方合并功能与修复清单。

## 3. 项目进展

给定数据未提供 PR（仓库未启用 Issues/PR），且本日 Releases 为空，因此**无法给出官方合并功能/修复的版本号与清单**，也不应以 Discussions 推断上游代码已合并。本日可量化的官方交付增量为 0。

社区生态层仍有明显进展，但不等同于上游官方发版：

- [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530)：`dsh-berrycode v0.1.1`，面向进程内工程自治控制平面，涉及 T0–T3、SQLite FSM、R1–R4 Firewall 与 UltraCode。
- [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600)：社区插件 `dsh-schedule-tasks`，为 DSH 增加 cron 定时任务与侧边栏任务面板。
- [#1712](https://github.com/deepseek-ai/deepseek-harness/discussions/1712)：侧边任务面板预发布与兼容状态更新。
- [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773)、[#1563](https://github.com/deepseek-ai/deepseek-harness/discussions/1563)：mydsh.dev 插件生态目录与增长图表，反映社区侧生态治理尝试。

**结论**：官方发布侧本日静默；社区插件生态持续扩张，项目整体呈“社区热、官方交付静默、稳定性承压”的结构。

## 4. 社区热点

| 讨论 | 评论 | 热度主题 | 背后诉求 |
|---|---:|---|---|
| [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) `dsh-berrycode v0.1.1` | 28 | 高级插件/自治控制平面 | 插件从“功能扩展”走向工程化、状态机、权限与防火墙治理 |
| [#8634](https://github.com/deepseek-ai/deepseek-harness/discussions/8634) 使用 DSH 一小时糟糕体验 | 23 | 新手体验/文档与插件编排 | 用户希望更直白的上手说明、预设捆绑插件和插件收尾指导 |
| [#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) 1700+ 插件如何找到适合的 | 22 | 插件发现/生态治理 | 插件数量增长后，英文名与 README 质量参差，需要中文总结、搜索与推荐 |
| [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) 插件生态 3 天翻 3.5 倍 | 18 | 生态增长数据 | 社区希望用数据透明呈现生态增速，并推动目录化运营 |
| [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 超大会话崩溃 | 14 | 长会话 OOM/崩溃恢复 | 长期项目会话体积膨胀后，装载无保护且崩溃恢复形成死循环 |
| [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600) 定时任务插件 | 13 | 自动化调度 | Agent 能力已强，但定时执行、巡检、提醒仍依赖外部 cron 或人工 |

**分析**：热点正从“插件展示”转向“插件发现、治理与新手路径”，同时稳定性帖热度高。评论多而点赞为 0，说明讨论以求助、经验分享和争议反馈为主，而非简单点赞型传播。

## 5. Bug 与稳定性

> 仓库未启用 PR；以下“修复状态”以给定数据中是否出现 fix PR/Release 信号为准。今日无修复版本。

| 严重度 | 讨论 | 问题 | 状态/修复信号 |
|---|---|---|---|
| 高 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) | 约 1GB 超大会话启动恢复后组装上下文 OOM；崩溃后恢复助手又自动重开同一会话，形成死循环 | 给定数据未见 fix PR/Release |
| 高 | [#14320](https://github.com/deepseek-ai/deepseek-harness/discussions/14320) | `dsh-session-persistence-jsonl` 每次访问重读并重解码整个 zstd 日志，长会话堆 OOM | 标记 critical；未见修复版本 |
| 高 | [#14472](https://github.com/deepseek-ai/deepseek-harness/discussions/14472) | 自动压缩偶然选中受保护系统头，`compaction/summary` 永久写入 durable log，重载报 `SessionFormatError`，历史无法加载且反复产生 | 未见 fix PR/Release |
| 高 | [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) | `dsh-desktop 0.2.2-rc.5` Windows 启动因内部 fetch 未捕获 `ECONNRESET` 崩溃；退出后残留进程导致复发 | 未见 fix PR/Release |
| 中高 | [#7212](https://github.com/deepseek-ai/deepseek-harness/discussions/7212) | 自动压缩把上一次 checkpoint 当作整个 shadowed span，长会话不收敛；59/79 次尝试被拒，消耗 44.6 分钟 | 未见 fix PR/Release |
| 中 | [#14666](https://github.com/deepseek-ai/deepseek-harness/discussions/14666) | 拖动分栏降至 11.8 fps、最差单帧 611 ms；同会话静止 144 fps | 未见 fix PR/Release |
| 中 | [#13364](https://github.com/deepseek-ai/deepseek-harness/discussions/13364) | 第三方工具结果压缩插件的 `cd` 正则指数回溯导致宿主长时间无响应 | 已定位为第三方插件问题；未见上游修复版本 |

**稳定性判断**：高严重问题集中在**长会话持久化/压缩链路**与**Windows 桌面端启动**。其中 #12708、#14320、#14472、#7212 都指向会话生命周期与压缩/持久化设计，可能相互关联，建议维护者优先给出状态同步与复现收敛。

## 6. 功能请求与路线图信号

由于无 PR/Release 可对照，以下仅按需求可操作性与社区实现程度判断，不作版本纳入承诺。

| 需求 | 讨论 | 信号判断 |
|---|---|---|
| 禁用单 `$` 行内数学公式，避免普通美元符号被 KaTeX 解析 | [#5684](https://github.com/deepseek-ai/deepseek-harness/discussions/5684) | 目标路径明确到 `packages/client/ui-primitives/src/markdown/`，属于低风险配置/解析选项，最像可直接评估的小型修复 |
| 插件发现：AI 中文总结 + 智能搜索 | [#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) | 1700+ 插件、2300+ 仓库规模下需求真实；社区已用 mydsh.dev 实现，官方短期可能先观察社区方案 |
| 定时任务/调度能力 | [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600) | 社区插件已补齐 cron 解析与侧边栏面板，说明存在明确场景缺口 |
| 侧边任务面板与兼容状态 | [#1712](https://github.com/deepseek-ai/deepseek-harness/discussions/1712) | 社区插件迭代中，偏生态层需求 |
| 工程自治控制平面/插件治理 | [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 高级插件工程化信号，涉及 FSM、权限防火墙，偏长期生态方向 |
| 插件生态目录与增长数据 | [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773)、[#1563](https://github.com/deepseek-ai/deepseek-harness/discussions/1563) | 生态治理与透明度需求；官方可考虑插件索引/推荐机制，但当前由社区主导 |

## 7. 用户反馈摘要

- **上手与文档痛点**：[#8634](https://github.com/deepseek-ai/deepseek-harness/discussions/8634) 用户自述“不会用、很多功能看不懂、没翻文档”，核心卡在插件编排的“最后收官细节”；情绪较激烈，诉求是用大白话说明预设捆绑插件与编排路径。
- **插件发现困难**：[#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) 指出插件名全英文、README 良莠不齐，想找“管理 MCP 的插件”“界面美化”只能逐仓翻；需要 AI 中文总结与智能搜索。
- **长会话是高风险场景**：[#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 来自约 3 个月长期项目，会话解压后约 1GB、assistant 消息占 176MB，OOM 后恢复死循环；[#14320](https://github.com/deepseek-ai/deepseek-harness/discussions/14320) 进一步指出每次访问重解码 zstd 日志导致堆 OOM。
- **压缩/持久化可靠性影响历史加载**：[#14472](https://github.com/deepseek-ai/deepseek-harness/discussions/14472) 导致 `SessionFormatError` 且反复产生；[#7212](https://github.com/deepseek-ai/deepseek-harness/discussions/7212) 显示压缩不收敛并大量重试，用户明确量化“44.6 分钟被消耗”。
- **Windows 桌面端稳定性**：[#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) 涉及非 ASCII 中文用户名、Electron/Node 环境、启动 `ECONNRESET` 与残留进程，属于高频桌面使用阻断。
- **性能与细节体验**：[#14666](https://github.com/deepseek-ai/deepseek-harness/discussions/14666) 在 144Hz 屏幕上拖动分栏仅 11.8 fps、最差单帧 611 ms；[#5684](https://github.com/deepseek-ai/deepseek-harness/discussions/5684) 则反映 Markdown 数学解析对普通美元符号过于激进。
- **正向信号**：插件生态增长快，[#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) 称 3 天翻 3.5 倍，[#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) 称 `dsh-plugin` topic 仓库 2300+；社区目录、定时任务、侧边任务面板等插件持续迭代，说明生态创造力强。但官方稳定性与文档体验仍是主要不满意来源。

## 8. 待处理积压

以下为长期开放、今日仍有更新或影响面较大的讨论，建议维护者给出状态标签、复现进展或官方边界说明：

| 讨论 | 创建时间 | 评论 | 积压原因 |
|---|---|---:|---|
| [#7212](https://github.com/deepseek-ai/deepseek-harness/discussions/7212) 压缩不收敛 | 2026-09-20 | 6 | 长会话自动压缩反复失败，高影响且已持续较久 |
| [#5684](https://github.com/deepseek-ai/deepseek-harness/discussions/5684) 单 `$` 数学解析 | 2026-09-05 | 8 | 目标明确、修复面小，适合作为低风险配置项推进 |
| [#8634](https://github.com/deepseek-ai/deepseek-harness/discussions/8634) 一小时糟糕体验 | 2026-10-02 | 23 | 高互动情绪帖，反映文档/新手路径长期痛点 |
| [#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) 插件发现 | 2026-08-14 | 22 | 生态规模扩大后的结构性问题，需官方或社区长期治理 |
| [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) 插件增长图表 | 2026-08-17 | 18 | 社区生态数据运营，长期开放 |
| [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600) 定时任务插件 | 2026-08-14 | 13 | 自动化调度需求明确，社区插件持续维护 |
| [#1563](https://github.com/deepseek-ai/deepseek-harness/discussions/1563) 生态大全共建 | 2026-08-14 | 10 | 社区目录长期共建帖；摘要与 #1600 有重复，建议数据源复核 |
| [#1712](https://github.com/deepseek-ai/deepseek-harness/discussions/1712) 侧边任务面板 | 2026-08-15 | 7 | 社区插件兼容状态长期更新 |

**维护建议**：优先对 #12708、#14320、#14472、#7212 四条会话生命周期相关问题做合并归因与状态同步；对 #5684 可快速评估；对插件发现/生态目录类长期帖明确官方与社区分工，减少重复投入。

---

**数据备注**：本报告仅基于给定 GitHub 数据；Top15 讨论点赞均为 0，故以评论数作为热度代理指标。#1563 摘要与 #1600 高度重复，若用于决策需回源复核。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*