# OpenClaw 生态日报 2026-11-30

> Issues: 403 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-11-30 03:01 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报
**报告日期：2026-11-30**

---

## 1. 今日速览

OpenClaw 今日维持高活跃度：过去 24 小时 Issues 更新 403 条（新开/活跃 213、关闭 190），PR 更新 500 条（待合并 214、已合并/关闭 286），并连续发布 **v2026.11.12** 正式版与 **v2026.12.1-beta.2** 预发布版。开发侧以「更新链路可靠性」和「Web UI 细节打磨」为两条主线，合并了 286 个 PR，但**更新/升级流程相关的高优先级 Bug 依然密集**（激活期 Doctor 失败、macOS bundle 服务版本漂移、Gateway 停机约 19 分钟等），是当前最大的稳定性短板。同时 P0/P1 级会话状态与存储一致性问题（claude-cli 会话不关闭、SQLite WAL 损坏）持续有高质量现场证据补充，维护者压力较大。整体判断：**功能迭代速度快，但更新与存储两条基础设施链路存在明显的债务积累。**

---

## 2. 版本发布

### v2026.11.12（稳定版）
- 规模：**122 commits · 89 PRs · 38 contributors**
- 发布说明与 changelog 同源，双格式提供：[Release notes](https://docs.openclaw.ai/releases/)

### v2026.12.1-beta.2（预发布）
| 类别 | 内容 | 关联 |
|---|---|---|
| **安全加固（行为变更）** | Email trigger 现要求**认证发件邮箱与 allowlist 地址匹配**，否则拒绝触发 | [#206758](https://github.com/openclaw/openclaw/pull/206758)（@daniel-lxs） |
| **数据完整性修复** | 超长 tool result 不再被截断丢弃，改为**恢复被截断结果的尾部细节** | [#206880](https://github.com/openclaw/openclaw/pull/206880)、[#201795](https://github.com/openclaw/openclaw/pull/201795) |

**迁移注意（beta.1 → beta.2）**
- 依赖 Email trigger 且发件人未在 allowlist 中的自动化流程**会静默停止触发**，升级前须核对 `allowlist` 配置。
- 工具结果恢复逻辑改变了上下文拼装长度，长会话模型的 token 预算可能轻微上升，建议关注 compaction 触发频率。

---

## 3. 项目进展

今日 **286 个 PR 被合并/关闭**，方向可归纳为四条：

### 3.1 自动化/调度的正确性
- **[#208696](https://github.com/openclaw/openclaw/pull/208696)（已合并）** — 修复 interval 自动化在命令执行中被编辑、随后 Gateway 崩溃时**丢失首个新 slot** 的问题，并保留 #145828/#180677/#197484/#208667 的既有修复。这是调度一致性的一处重要补完。

### 3.2 可信度与配置一致性
- **[#208710](https://github.com/openclaw/openclaw/pull/208710)（待合并，@daniel-lxs）** — 修复 macOS 上 LaunchAgent plist 中**多行变量会掩盖其他变量编辑**、导致 `gateway restart --preserve-definition` 谎报成功的问题。关联 [#37101](https://github.com/openclaw/openclaw/issues/37101)。
- **[#208734](https://github.com/openclaw/openclaw/pull/208734)（@obviyus）** — 将参数错误 launcher 修复保持在 format 4，避免 launcher format 从 4→5 的破坏性提升，保护已安装的 format 5+。

### 3.3 Web UI 体验
- **[#204987](https://github.com/openclaw/openclaw/pull/204987)（已关闭/合并）** — Settings 深链（如 `/settings/infrastructure#gateway.publicOrigin`）现在会**自动展开分组并高亮目标行**，解决长设置页"跳过去还要自己找"的痛点。
- **[#201934](https://github.com/openclaw/openclaw/pull/201934)** — roster 模式下新增可折叠 **Sessions** 区，跨 agent 列出会话并带 owner 头像。
- **[#208740](https://github.com/openclaw/openclaw/pull/208740) / [#208706](https://github.com/openclaw/openclaw/pull/208706) / [#208738](https://github.com/openclaw/openclaw/pull/208738)** — 多 agent 场景下 Inbox provider 告警指向错误 agent、提示召回时丢失未发送草稿、关闭设置误丢 channel 编辑，三项均已在 PR 中修复。

### 3.4 文档与测试基建
- **[#208732](https://github.com/openclaw/openclaw/pull/208732)（已合并）** — 修正三个 contributor skill 中已失效的文件路径（Code Mode worker / Docker E2E / Vitest worker 内存）。
- **[#208230](https://github.com/openclaw/openclaw/pull/208230)、[#208735](https://github.com/openclaw/openclaw/pull/208735)** — 清理 requester-model 与 avatar fixture 中未使用的默认参数，纯测试维护。

> **整体推进度评估**：单日 89 PR 随版本发布、286 PR 合并，工程吞吐量处于高位；但改动集中在"单点修复 + UI 微调"，尚无大型架构级变更落地——这与 [#204775](https://github.com/openclaw/openclaw/issues/204775) 更新体系设计仍在讨论中直接相关。

---

## 4. 社区热点

> 说明：本期 PR 数据的 `comments` 字段为空，故 PR 侧按标签风险/作者权重选取；Issue 侧按评论数排序。

| 排名 | 条目 | 评论 | 核心诉求 |
|---|---|---|---|
| 1 | **[#204775](https://github.com/openclaw/openclaw/issues/204775)** Design: prepared-release updates（P2，OPEN） | **100** | 定义 Update 全链路：点击 Update 后"数分钟内 Gateway 服务新构建，否则优雅保持旧版"。**这是社区最热议题**，反映更新体验已是项目最受关注的产品面。 |
| 2 | **[#178359](https://github.com/openclaw/openclaw/issues/178359)** `doctor --fix --non-interactive` 静默挂起 15+ 分钟（P1，crash-loop，OPEN） | **35** | 诊断工具自身成为故障点，阻塞用户自助修复路径，且**长达 40 天未收敛**。 |
| 3 | **[#191476](https://github.com/openclaw/openclaw/issues/191476)** Matrix room 卡在 "Plugin matrix consumer is closed"（P1，CLOSED） | 18 | 已关闭，但暴露 image_generate 完成态与新入站消息的**竞态**。 |
| 4 | **[#203442](https://github.com/openclaw/openclaw/issues/203442)** 升级激活期 Doctor 报 "Plugin deepseek Doctor source must be prepared before loading"（P1，OPEN） | 17 | 更新后置校验失败，与 #201468/#201472 同属"更新激活链条"集群。 |
| 5 | **[#190307](https://github.com/openclaw/openclaw/issues/190307)** Gateway 重启后大量 agent 永久 "degraded"（P1，OPEN） | 15 | 35 agent / 284MB 单库的真实规模场景下，**admission timeout 无自愈**。 |

**背后诉求分析**
1. **"更新即事故"是当前第一痛点**。前 5 名中有 3 条直接指向升级/激活路径，且 #204775 的 100 条设计讨论说明团队也认可这是结构性缺口——目前仍是"用户点 Update → Gateway 停 19 分钟 → Doctor 失败 → 回滚"的负面链路（#181662、#203442、#201472）。
2. **自愈能力不足**。doctor / degraded / stale token 三类问题反复出现，用户期望的是"可自助恢复"，而现状是 doctor 本身会挂起（#178359）、repair 提示指向的又是一次完整 `doctor --fix`（#190307）。

---

## 5. Bug 与稳定性

### 🔴 P0（发布阻断 / 数据丢失）

| 条目 | 状态 | 说明 | Fix PR |
|---|---|---|---|
| **[#207162](https://github.com/openclaw/openclaw/issues/207162)** state/openclaw.sqlite **WAL sidecar inode 被替换** → B-tree 损坏 + SIGKILL（2026.11.10，Linux ext4） | OPEN | 生产现场事故，尚无最小复现；为**最高危的数据完整性风险** | ❌ 无 |
| **[#202518](https://github.com/openclaw/openclaw/issues/202518)** claude-cli 在 `sessions_spawn + sessions_yield` 后**永不关闭**，后续轮次复用已死 live session | OPEN | 长会话下会话状态与消息丢失；关联 #200475/#195864/#179486 | ❌ 无 |
| **[#203065](https://github.com/openclaw/openclaw/issues/203065)** macOS app 自带的 Gateway 服务**停留在 2026.11.4**，陈旧服务替换被跳过 → 凭证恢复死循环 | OPEN | `fix-shape-clear` / `queueable-fix`，可排期 | ⚠️ 相关： [#200910](https://github.com/openclaw/openclaw/pull/200910)（UI 侧引导） |
| **[#201468](https://github.com/openclaw/openclaw/issues/201468)** launch 告警在 schema 迁移被拒时给出**通用凭证恢复步骤**，误导用户 | OPEN | | ⚠️ 同上 |
| **[#201472](https://github.com/openclaw/openclaw/issues/201472)** 死的 Gateway lock（无 `processNamespace`）阻塞维护并回滚 2026.11.5 更新 | OPEN | | ⚠️ 相关：[#208734](https://github.com/openclaw/openclaw/pull/208734) |

### 🟠 P1（崩溃循环 / 更新失败 / 内存）

| 条目 | 状态 | 说明 | Fix PR |
|---|---|---|---|
| **[#178359](https://github.com/openclaw/openclaw/issues/178359)** doctor 静默挂起 15+ 分钟（macOS，2026.10.3） | OPEN · 35 评论 | 40 天+ 积压，P1 crash-loop | ❌ |
| **[#203442](https://github.com/openclaw/openclaw/issues/203442)** 更新激活 Doctor 失败（2026.11.4 → beta.1） | OPEN | 与 #201472 同集群 | ❌ |
| **[#190307](https://github.com/openclaw/openclaw/issues/190307)** 重启后 agent 永久 degraded | OPEN | 规模场景 | ❌ |
| **[#166641](https://github.com/openclaw/openclaw/issues/166641)** web_fetch 冷回退发现**同步捕获无关插件**，阻塞主线程 | OPEN · `linked-pr-open` | 有 V8 CPU profile 证据 | ✅ 有联动 PR |
| **[#169797](https://github.com/openclaw/openclaw/issues/169797)** Gateway 2026.9.9/10.1 **内存约 2.5×**、启动与首答慢 3–5× | OPEN | 单 CPU 主机 | ❌ |
| **[#181662](https://github.com/openclaw/openclaw/issues/181662)** npm 更新期间 Gateway **停机约 19 分钟**（且逐版本变长） | OPEN | 直接对手方是 #204775 设计 | ❌ |
| **[#185111](https://github.com/openclaw/openclaw/issues/185111)** 大会话（231,865 events）上下文快照读取**扫描全量 transcript**，19–25s | OPEN | | ❌ |
| **[#137710](https://github.com/openclaw/openclaw/issues/137710)** 原生 Codex 完成**已记录但不唤醒** sessions_yield 父级 | OPEN · `linked-pr-open` | 有联动 PR | ✅ 部分 |

### 🟡 P2（值得关注）
- **[#207086](https://github.com/openclaw/openclaw/issues/207086)** Discord 在 2,000 字符处**先切原始 markdown 再转表格**，长表格以裸 `| … |` 到达（`queueable-fix`，可排期）。
- **[#194334](https://github.com/openclaw/openclaw/issues/194334)** MCP stdio runtime 因 run context 不清空而**永久不可驱逐**，`mcp.sessionIdleTtlMs` 失效。
- **[#160719](https://github.com/openclaw/openclaw/issues/160719)** `sessions.delete` 返回 `ok:true / deleted:false`，残留非法 `session_windows` 行，**无任何 CLI/doctor/reaper 可回收**。
- **[#163107](https://github.com/openclaw/openclaw/issues/163107)** `view_image` 处理 HEIC 失败后**每次泄漏 250–400 MB RSS**。
- **[#189206](https://github.com/openclaw/openclaw/issues/189206)** CLI 陈旧 device token **无法清除**（rotate/revoke/doctor --fix 均失败）。
- **[#205456](https://github.com/openclaw/openclaw/issues/205456)** 升级 2026.11.10 后 MEMORY.md/USER.md 被标记为 untrusted、**无从重新信任**（`needs-security-review`）。

### ✅ 今日已关闭的稳定性问题
[#191476](https://github.com/openclaw/openclaw/issues/191476)（Matrix 竞态）、[#159512](https://github.com/openclaw/openclaw/issues/159512)（claude-cli 会话重复失效）、[#136405](https://github.com/openclaw/openclaw/issues/136405)（memory_search 15s 挂起）、[#185578](https://github.com/openclaw/openclaw/issues/185578)（heap floor 单向棘轮，~25 MiB/h）、[#166964](https://github.com/openclaw/openclaw/issues/166964)（权限撤销后 completion 永久失败）、[#186973](https://github.com/openclaw/openclaw/issues/186973)（/clear 陈旧横幅）、[#197810](https://github.com/openclaw/openclaw/issues/197810)（MCP loopback 工具缺失）、[#201855](https://github.com/openclaw/openclaw/issues/201855)（5 小时限额分类为 unknown）。**内存与会话状态类清理今日明显推进。**

---

## 6. 功能请求与路线图信号

### 高可能性纳入下一版本（已有 PR 或标签就绪）
| 功能 | Issue | 信号 |
|---|---|---|
| **显式 Browser tab 交接** | [#208697](https://github.com/openclaw/openclaw/pull/208697) 原型 + [#208747](https://github.com/openclaw/openclaw/pull/208747) 反馈回传 | 一对配套 PR 已同时提交，`openclaw browser handoff <targetId> --session <key>` |
| **同频道 thread recall** | [#163267](https://github.com/openclaw/openclaw/pull/163267)（XL，P2，`merge-risk: compatibility`） | `tools.sessions.visibility: "channel"` 可选开启，跨 agent 可见性仍是默认关闭 |
| **模型路由账户类型提示** | [#208739](https://github.com/openclaw/openclaw/pull/208739)、[#208731](https://github.com/openclaw/openclaw/pull/208731) | 解决"订阅账户被要求重新登录但登录也没用"的误导 |
| **ChatGPT 订阅 Codex 工具任务** | [#208733](https://github.com/openclaw/openclaw/pull/208733) | 修复 `appServer.command` 显式配置下 session observer/recap 全部失败 |
| **Workboard 卡片 archive/move 动词** | [#182463](https://github.com/openclaw/openclaw/issues/182463)（已关闭） | 待实现落地 |

### 值得关注但尚未有实现
- **[#170997](https://github.com/openclaw/openclaw/issues/170997)** memory FTS **CJK bigram tokenizer** —— 当前 `trigram` 对 2 字中文查询**命中率为 0**，`unicode61` 不分词。对中文用户是硬伤，已有 `linked-pr-open`，建议优先。
- **[#138990](https://github.com/openclaw/openclaw/issues/138990)** WebChat 前台长任务的**可强制检查点与有界 yield**（14 评论，`needs-product-decision`）。
- **[#130247](https://github.com/openclaw/openclaw/issues/130247)** Cron **无 `--until` / `--max-runs` / 累计计数器**，任务无法自然终止。
- **[#184803](https://github.com/openclaw/openclaw/issues/184803)** Talk 实时通话中**关闭/替换语音任务回执**（P3，12 评论）。
- **[#157614](https://github.com/openclaw/openclaw/issues/157614)** 进度流式的**命令文本独立长度上限**。
- **[#168624](https://github.com/openclaw/openclaw/issues/168624)** Android Auto 安全优先支持 —— **已明确放弃实现**（11/16 状态更新），可考虑关闭或转入 backlog。

---

## 7. 用户反馈摘要

**真实使用场景（从 Issue 正文提炼）**
- **多 agent 规模化部署**：35 agents、每 agent 独立 SQLite（最大 284 MB、单 session 113 MB / 19.8k events）——[#190307](https://github.com/openclaw/openclaw/issues/190307)
- **长期运行的 NAS/Docker 自托管**：启动 157–245 秒，其中**插件元数据快照单阶段 58.1 秒（占 workspaceFacts 96%）**——[#187350](https://github.com/openclaw/openclaw/issues/187350)
- **Windows 上长期驻留状态目录**，被迫回滚到 2026.7.35 LTS——[#161378](https://github.com/openclaw/openclaw/issues/161378)
- **macOS 混合安装**（app bundle + npm Gateway 版本不一致）——#203065 / #201468
- **claude-cli 订阅账户多 profile 轮转**——[#201855](https://github.com/openclaw/openclaw/issues/201855)、#202518

**不满意集中点**
1. **更新是"高风险操作"**：停机时间长（~19 min 且逐版本恶化）、激活期 Doctor 失败、失败后需回滚。
2. **诊断工具不可靠**：`doctor --fix` 自身挂起（#178359）、失败提示给出的是"再跑一次 doctor"这类循环建议（#190307）。
3. **错误分类不准**：订阅限额被判为 `unknown`、路由需要 API key 却提示"重新登录"（#201855 / #208739）。
4. **中文/ CJK 检索不可用**（#170997）——少数但有代表性。

**正面信号**
- 用户愿意提供 V8 CPU profile、`VACUUM INTO` 复制的库、schema 校验结果等**高质量证据**（#166641、#160719、#207162），说明社区与维护者的协作通道是健康的。
- ClawSweeper 自动分类与 clawtributor-review 机制在多个 Issue 上有效缩短了 triage 时间。

**数据质量提示**
- **[#205007](https://github.com/openclaw/openclaw/issues/205007)**（12 评论，正文混入 Google 登录链接与 Go 源码片段）疑似滥用/误提交，建议维护者标记并关闭，避免占用 P2 安全评审资源。

---

## 8. 待处理积压

### 长期未收敛的高价值 Issue（按年龄排序）

| Issue | 优先级 | 创建 | 已挂起 | 备注 |
|---|---|---|---|---|
| [#60398](https://github.com/openclaw/openclaw/issues/60398) gateway install 在外部 APFS 卷上 error 5 | P2 | 2026-04-03 | **~8 个月** | 已 CLOSED，确认收敛 |
| [#114067](https://github.com/openclaw/openclaw/issues/114067) `--help` 在 config 含 `plugins` 键时**慢 35×**（36ms → 1274ms） | P2 | 2026-07-26 | **~4 个月** | 有 `linked-pr-open`，是最廉价的体验改善之一 |
| [#124306](https://github.com/openclaw/openclaw/issues/124306) exec 批准卡**不提示目标是 mount point** | P2 / data-loss | 2026-08-15 | ~3.5 个月 | 安全相关，13 评论 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) Cron 无终止条件 | P3 | 2026-08-26 | ~3 个月 | |
| [#136405](https://github.com/openclaw/openclaw/issues/136405) memory_search 15s 挂起 | P2 | 2026-09-02 | ~3 个月 | ✅ 今日 CLOSED |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) WebChat 检查点/有界 yield | P2 | 2026-09-05 | ~3 个月 | `needs-product-decision` |
| [#157614](https://github.com/openclaw/openclaw/issues/157614) 进度流式命令文本独立上限 | P2 | 2026-09-24 | ~2 个月 | |
| [#161378](https://github.com/openclaw/openclaw/issues/161378) 2026.8→9 Gateway/SQLite 严重回归，用户回滚 LTS | P2 | 2026-09-29 | ~2 个月 | 有 `👍1`，反映真实群体 |
| [#170997](https://github.com/openclaw/openclaw/issues/170997) memory FTS CJK bigram | P2 | 2026-10-13 | ~1.5 个月 | **中文用户刚需** |
| [#178359](https://github.com/openclaw/openclaw/issues/178359) doctor 静默挂起 | **P1** | 2026-10-20 | **~40 天** | ⚠️ 最高优先级的"老"问题 |

### 待合并的长期 PR
| PR | 规模/风险 | 创建 | 状态 |
|---|---|---|---|
| [#163267](https://github.com/openclaw/openclaw/pull/163267) 同频道 thread recall | **XL**，`merge-risk: compatibility` | 2026-10-02 | `⏳ waiting on author`，近 2 个月 |
| [#201934](https://github.com/openclaw/openclaw/pull/201934) roster 下 Sessions 区 | M，`merge-risk: 🚨 other` | 2026-11-19 | `ready for maintainer look` |
| [#200910](https://github.com/openclaw/openclaw/pull/200910) app-managed Mac 上隐藏无效 Update 按钮 | XL | 2026-11-18 | OPEN，与 P0 #203065 直接相关 |
| [#208697](https://github.com/openclaw/openclaw/pull/208697) browser tab 交接原型 | M，`needs proof` | 2026-11-30 | 原型阶段，需补证明 |

### ⚠️ 需特别提醒
1. **[#207162](https://github.com/openclaw/openclaw/issues/207162)（P0，WAL inode 替换 → 数据损坏）** 目前**无 fix PR、无最小复现**，且是生产事故。建议指定 owner 优先隔离复现环境。
2. **[#178359](https://github.com/openclaw/openclaw/issues/178359)（P1，doctor 挂起）** 已 40 天、35 评论，仍未进入 fix 轨道——它与 #190307、#201472 共同构成"自愈链路失效"三角，建议合并处理。
3. **PR 评论数据缺失**：本期 PR 列表所有条目 `comments` 均为空，无法做评论热度排序，建议数据管道侧补齐该字段。

---

## 附：数据质量说明
- Issue 侧数据完整（评论数、标签、状态齐备），样本为评论数 Top 50。
- PR 侧 `comments` 字段全量缺失，本报告的 PR 选取基于**标签风险（P0/P1、`merge-risk`、`security-review-required`）、规模（XL）与作者身份**，非热度排序。
- Release 条目中 v2026.11.12 的正文被截断（仅保留文档链接前缀），无法评估该版本的破坏性变更范围，建议下一期补齐 release body。

---

## 横向生态对比

# 横向对比分析报告：个人 AI 助手 / 自主智能体开源生态（2026-11-30）

> 数据口径说明：以下均按各项目日报口径汇总。多数项目 PR 状态仅区分“待合并/已合并或关闭”，未严格区分 merged 与 closed；部分项目 PR 评论数缺失。DeepSeek Harness 未启用 Issues/PR，仅统计 Discussions。

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态已进入“功能广度之后拼系统可靠性”的阶段：头部项目单日 Issue/PR 更新达到数百级，但更新升级、会话持久化、长上下文内存和安全权限成为共同瓶颈。生态分化明显——OpenClaw、hermes-agent 走全栈平台路线，AstrBot、QwenPaw、Zeroclaw 等更垂直地聚焦聊天机器人、企业工作台或安全契约，PicoClaw 代表低资源/嵌入式场景。插件、MCP、多 agent、自托管和跨平台部署快速扩张，但工具执行治理仍普遍停留在字符串/配置层，尚未下沉到统一执行入口。整体看，社区贡献意愿强、缺陷证据质量高，但维护者评审吞吐和安全闭环能力正成为下一阶段分水岭。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 403（活跃 213 / 关闭 190） | 500（待 214 / 处理 286，57.2%） | 2：v2026.11.12 稳定版 + v2026.12.1-beta.2 | 超高活跃、高吞吐；功能全但更新链路与 SQLite 存储债务突出，P0/P1 无 fix 项需警惕 |
| **hermes-agent** | 327（活跃 284 / 关闭 43） | 500（待 381 / 处理 119，23.8%） | 2：v0.23.5 canary | 极高活跃；评审吞吐明显不足，Windows、kanban、gateway/session 稳定性风险集中 |
| **AstrBot** | 17（活跃 10 / 关闭 7） | 44（待 23 / 处理 21，47.7%） | 0 | 高位运行且方向明确；性能优化与权限响应快，评审带宽和长尾 Issue 决策是短板 |
| **QwenPaw** | 12 | 22（8 个合并/关闭） | 0 | 高活跃、收敛中；长会话体验推进明显，但治理绕过 #8972/#8973 属 P0 安全风险且无 fix |
| **Zeroclaw** | 11（活跃 10 / 关闭 1） | 50（待 44 / 处理 6，12%） | 0 | 高提交、低合并；安全契约执行与生产可靠性问题积压，44 条待合并 PR 是审查瓶颈 |
| **PicoClaw** | 3（活跃 2 / 关闭 1） | 4（待 0 / 关闭 4） | 0 | 低-中活跃；以历史积压清理为主，功能增量与发布信号弱 |
| **DeepSeek Harness** | Discussions 96 条更新（Issues 未启用） | PR 未启用 | 0 | 社区热度高、交付冷；会话 OOM/压缩一致性、安全边界失效、认证死锁均无 Release 承载修复 |

**关键观察**：OpenClaw 与 hermes-agent 同处单日 500 PR 更新量级，但 OpenClaw 处理率 57.2%，hermes 仅 23.8%；AstrBot 体量小但 PR 处理率 47.7%，治理效率较好；Zeroclaw 处理率 12%，安全修复易被大型 PR 挤压。

---

## 3. OpenClaw 在生态中的定位

**定位：通用个人 AI 助手/多 agent 网关的核心参照项目。**  
OpenClaw 是当前样本中基础设施最完整、社区规模最大的项目之一：单日 Issues 更新 403、PR 更新 500、双通道发布稳定版与 beta，均显著高于 AstrBot（17/44）、QwenPaw（12/22）、Zeroclaw（11/50）、PicoClaw（3/4）。与 hermes-agent 同属第一梯队，但 OpenClaw 的 PR 处理率和版本发布稳定性更好。

**优势**：
- **全栈覆盖**：Gateway、CLI、Web UI、Doctor、插件/MCP、多 agent、自动化调度、Email trigger 等链路齐全。
- **规模化证据充分**：真实场景出现 35 agents、单库 284MB、单 session 113MB/19.8k events，说明已进入重度自托管使用。
- **社区证据质量高**：用户提供 V8 CPU profile、`VACUUM INTO` 库副本、schema 校验结果，协作通道健康。
- **发布节奏稳定**：稳定版 + beta 双线，迁移注意事项明确。

**技术路线差异**：
OpenClaw 以 **Gateway 为中心 + SQLite 会话状态 + Web UI/CLI 双入口 + 插件/MCP 扩展**，强调“本地/自托管个人助手平台”。相比：
- Zeroclaw 更偏 **安全契约与紧急停止**；
- PicoClaw 更偏 **低资源终端/语音助手**；
- QwenPaw 更偏 **桌面/企业工作台与长会话体验**；
- hermes-agent 更偏 **桌面 + canary + 自动化调度/插件生态**；
- AstrBot 更偏 **QQ/Telegram 聊天机器人运营**；
- DeepSeek Harness 更偏 **Discussions 驱动的插件生态试验场**。

**主要短板**：更新即事故（Gateway 停机约 19 分钟、Doctor 激活失败）、SQLite WAL 损坏 P0 无 fix、doctor 自愈链路失效。其“平台最全”也意味着债务面最广。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **更新/升级可靠性** | OpenClaw、hermes-agent、AstrBot、QwenPaw | OpenClaw 要求“数分钟内完成更新否则优雅保持旧版”；hermes 修复版本探测 lazy fetch、Windows update ACL；AstrBot 推进升级前备份与破坏性变更提醒；QwenPaw 关注版本切换安全 |
| **长会话/持久化/压缩** | OpenClaw、QwenPaw、hermes-agent、DeepSeek Harness | OpenClaw SQLite WAL 损坏、transcript 全量扫描；QwenPaw 1GB+ Chrome 内存、分页虚拟化；hermes state.db 无界增长、turn fence；DeepSeek 会话 zstd 全量重解码 OOM、压缩破坏会话格式 |
| **安全权限/沙箱/工具治理** | Zeroclaw、QwenPaw、AstrBot、DeepSeek Harness、OpenClaw | Zeroclaw 紧急停止仅 CLI 状态、MCP 绕过 `forbidden_paths`；QwenPaw 治理规则按文本匹配可绕过；AstrBot 文件范围未作用于 MCP/插件工具；DeepSeek MCP 忽略只读模式、hook fail-open；OpenClaw Email trigger allowlist 行为变更 |
| **MCP/工具调用可靠性** | PicoClaw、Zeroclaw、AstrBot、QwenPaw、DeepSeek Harness | PicoClaw deferred MCP 按精确名称调用失败；Zeroclaw MCP 参数绕过路径限制；AstrBot MCP 文件范围与 structuredContent 空内容；QwenPaw MCP 工具跳过治理；DeepSeek MCP 只读模式失效 |
| **插件生态与扩展契约** | hermes-agent、AstrBot、DeepSeek Harness、QwenPaw | hermes secrets 栈、插件后台复盘目的地；AstrBot SDK 插件桥、插件市场 changelog；DeepSeek vault/WSL/design 插件；QwenPaw 企查查 MCP OAuth、企业版上游化 |
| **可观测性与资源泄漏** | OpenClaw、Zeroclaw、hermes-agent、AstrBot | OpenClaw doctor 挂起、degraded 无自愈；Zeroclaw daemon 临时文件泄漏、Dashboard 显示错误后端；hermes 桌面 idle 资源燃烧、fd 泄漏；AstrBot 启动导入内存 62.6% |
| **跨平台/本地部署体验** | OpenClaw、hermes-agent、PicoClaw、DeepSeek Harness、QwenPaw | macOS 混合安装版本漂移；Windows ACL/kanban 挂起；Android 低资源语音助手；Linux 桌面缺失、nssm 认证死锁；反向代理子路径部署 |
| **本地化/CJK 检索** | OpenClaw | memory FTS trigram 对 2 字中文命中率为 0，CJK bigram 是中文用户刚需 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 通用个人助手、多 agent 网关、自动化调度、Web UI、更新诊断 | 自托管重度用户、多 agent 规模化部署者 | Gateway 中心 + SQLite 状态 + 插件/MCP + CLI/Web 双入口 |
| **Zeroclaw** | 安全契约、紧急停止、OIDC 设备会话、MCP 路径限制、Cron 收件人校验 | 安全审计、生产运维、高安全要求团队 | Rust 生态痕迹明显（curve25519-dalek/RUSTSEC），强调安全执行与 daemon |
| **PicoClaw** | 轻量运行时、低资源 Android 语音助手、deferred MCP、provider 兼容 | 嵌入式/低资源设备用户、个人语音助手 | 轻量部署 + 延迟 MCP 工具加载 + provider 会话映射 |
| **QwenPaw** | 桌面/企业工作台、长聊天历史、会话 fork、治理审批、MCP OAuth | 重度工作台用户、企业版共建方 | 前后端分离式控制台 + 会话持久化 + 审批/治理模块 |
| **hermes-agent** | 桌面 + 网关 + canary、插件生态、secrets、kanban/cron 自动化 | 长期自动化平台用户、桌面/多 profile 用户 | 高频 canary 发布 + 插件目录 + secrets 栈 + kanban 调度状态机 |
| **AstrBot** | QQ/Telegram 聊天机器人、插件市场、多 provider、Dashboard | 社区机器人运营者、插件开发者 | 聊天机器人框架 + 插件市场 + 性能优化/轻量化 |
| **DeepSeek Harness** | 插件生态、设计工作台、WSL 沙箱、凭据保险库、会话压缩 | 开发者、插件作者、Linux/Windows 混合开发者 | Discussions 驱动、无 Issues/PR、插件 seam provider、本地部署认证 |

**结论**：OpenClaw 走“平台最全”路线，风险是债务面广；Zeroclaw 走“安全契约优先”，但闭环慢；PicoClaw 走“轻量终端”，发布弱；QwenPaw/hermes/AstrBot 分别占住企业工作台、自动化平台、聊天机器人运营；DeepSeek Harness 是社区热度高但治理机制最不完整的特殊样本。

---

## 6. 社区热度与成熟度

**第一层：超大规模快速迭代**
- **OpenClaw**：403 Issues / 500 PR / 2 Release，功能迭代最快，但处于“功能迭代 + 质量巩固并行”阶段，更新与存储是最大债务。
- **hermes-agent**：327 Issues / 500 PR / 2 canary，迭代极快，但 381 条待合并 PR 说明评审吞吐严重受限，处于“高速扩张但质量巩固不足”阶段。

**第二层：中高活跃、方向收敛**
- **AstrBot**：17 Issues / 44 PR，性能优化与权限修复响应快，成熟度较好，处于“质量巩固 + 体验优化”阶段。
- **QwenPaw**：12 Issues / 22 PR，长会话分页/虚拟化落地，处于“体验收敛期”，但 P0 治理绕过是明显风险。
- **Zeroclaw**：11 Issues / 50 PR，提交活跃但处理率仅 12%，处于“安全债积压 + 审查瓶颈”阶段。

**第三层：低活跃/清理期**
- **PicoClaw**：3 Issues / 4 PR 关闭 / 0 Release，以历史清理为主，功能增量弱。

**特殊层：社区热、交付冷**
- **DeepSeek Harness**：Discussions 96 条更新、高互动帖 15 条，但 0 Release、无 Issues/PR、缺安全披露通道。社区活跃度五星，交付与治理成熟度偏低，整体风险中等偏高。

---

## 7. 值得关注的趋势信号

1. **“更新即事故”成为平台型项目的第一痛点。** OpenClaw、hermes、AstrBot 均出现更新/升级链路问题。未来竞争点不是“能否更新”，而是“更新能否幂等、可回滚、可观测、分钟级完成”。
2. **长会话从体验问题升级为架构问题。** QwenPaw 1GB+ 内存、hermes state.db 无界增长、DeepSeek 会话 OOM/压缩破坏格式、OpenClaw transcript 全量扫描，说明分页/虚拟化只是表层，存储格式、压缩边界和读取路径需系统性重构。
3. **工具治理必须下沉到执行层。** QwenPaw 规则按模型文本匹配可绕过、AstrBot MCP/插件绕过文件范围、Zeroclaw MCP 绕过路径限制、DeepSeek MCP 忽略只读模式——共同指向“字符串层校验不足”，需统一执行入口 + 规范化命令/路径/URL 校验。
4. **插件生态进入“契约治理”阶段。** AstrBot 要求更新前看 changelog，hermes 推进 secrets 栈，DeepSeek 社区自建 vault/WSL/design 插件，QwenPaw 讨论企业版上游化。下一步需要官方 seam、权限模型、版本兼容策略和安全披露通道。
5. **本地优先/自托管体验决定留存。** macOS 版本漂移、Windows ACL/kanban 挂起、Linux 桌面缺失、nssm 认证死锁、Android 低资源运行，说明跨平台打包、认证恢复和分发完整性是真实采用门槛。
6. **社区协作质量高，但维护者治理能力成为瓶颈。** OpenClaw/hermes 的 PR 积压、Zeroclaw 安全 PR 被大型功能 PR 挤压、DeepSeek 缺安全私密通道，说明下一阶段需要 review triage、stale 策略、安全 owner 和公开路线图。

**对 AI 智能体开发者的参考**：优先投资会话存储与压缩链路、统一工具执行网关、更新/回滚/健康检查、插件权限契约和跨平台打包；功能广度已不是唯一壁垒，可靠性与安全闭环将决定项目能否从“可用”走向“可长期托管”。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-11-30）

> 数据窗口：过去 24 小时。PR 列表仅展示评论数最多的 20 条，且评论数字段缺失；数据中的“已关闭”未区分合并与关闭。

## 1. 今日速览

- 过去 24 小时 Issues 更新 11 条：新开/活跃 10 条、关闭 1 条；PR 更新 50 条：待合并 44 条、已合并/关闭 6 条；无新版本发布。
- 活跃度评估：**高活跃、低合并吞吐**。待合并 PR 占今日 PR 更新的 88%，说明提交与审查活动密集，但实际合并/关闭率仅 12%。
- 今日主题集中在**安全契约执行、运行时可靠性和漏洞修复**：紧急停止、未修复漏洞、Daemon 启动挂起、MCP 路径限制、Cron 收件人校验等。
- 项目健康度判断：社区专业度高、修复意愿强，但高优先级安全 Issue 存在长期未闭环现象，发布节奏暂停，维护者审查压力较大。

## 2. 版本发布

今日无新版本发布（0 个），最新 Releases 为空。无更新内容、破坏性变更或迁移注意事项。

## 3. 项目进展

今日 PR 更新 50 条，其中待合并 44 条、已合并/关闭 6 条。展示列表中已关闭的重点条目包括：

- [PR #12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811) **fix(deps): patch curve25519-dalek for RUSTSEC-2026-0620**：将锁定依赖从 `5.0.0` 升级到 `5.1.0`，修复安全公告，属于供应链安全补丁。
- [PR #12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) **feat(oidc): redeem refresh grants through a versioned state machine (#12707 slice 2b)**：推进 ADR-017 设备会话保活，包含单飞刷新、版本 CAS 删除优先、轮换 refresh token 先落盘再释放 access token 等可靠性设计。
- [PR #12028](https://github.com/zeroclaw-labs/zeroclaw/pull/12028) **test(session): cover multiline Unicode JSONL framing**：补充多行 Unicode、嵌入 JSON、CRLF 等 JSONL 持久化回归测试，提升会话存储可靠性。
- [Issue #12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719) 已关闭：macOS 上 tunnel 测试的 200ms 时序窗口导致 flaky，CI 稳定性问题得到处理。

**整体推进评价**：今日净交付量偏低，6/50 的关闭率低于提交活跃度；但依赖安全补丁和 OIDC 状态机属于实质性基础设施进展。若待合并队列中的安全加固 PR 能尽快审查合并，项目安全面会在短期内明显改善。

## 4. 社区热点

按 Issues 评论数排序，讨论集中在安全承诺与生产可靠性：

| 条目 | 评论数 | 讨论焦点 |
|---|---:|---|
| [Issue #9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | 6 | 紧急停止仅是 CLI 状态文件，运行时路径不读取；P1、高风险、安全域 |
| [Issue #9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | 4 | RFC：补全对在途工具调用和网络操作的紧急停止执行；`status:blocked` |
| [Issue #12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) | 3 | Daemon 启动因数百万泄漏的 `runtime-trace.tmp.*` 文件而挂起；S1 |
| [Issue #12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) | 2 | 安全扫描发现 10 个上游未修复漏洞，报告者已有参考实现 |
| [Issue #12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | 2 | `untrusted_guard_sensitivity` 使 prompt guard 与泄漏检测器方向相反 |

PR 侧评论数未提供，无法量化热度；从体量和标签看，[@tidux](https://github.com/tidux) 提交的多个安全加固 PR 是今日审查重点：[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792)、[#12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794)、[#12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798)、[#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776)。

**诉求分析**：社区核心诉求不是新功能，而是“安全契约必须可执行、生产环境必须可用、漏洞必须及时修复”。紧急停止相关讨论已持续约 4 个月，说明用户对文档承诺与运行时行为不一致高度敏感。

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态 / fix PR | 影响 |
|---|---|---|---|
| **S1** | [Issue #12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570)：Daemon 启动时因日志滚动 trim 失败泄漏大量临时文件而挂起 | OPEN；今日列表未见直接 fix PR | 工作流阻塞，生产可用性风险高 |
| **P1 / 高风险** | [Issue #9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)：紧急停止是 CLI-only 状态文件，运行时路径不读取 | OPEN；[#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) 提及已有首个运行时执行切片，但完整修复未落地 | 安全保证存在实质性缺口 |
| **P1 / 高风险** | [Issue #9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)：紧急停止未覆盖在途工具与网络操作，`network-kill` / `domain-block` 未在共享出口强制执行 | OPEN，`status:blocked`；无今日直接 PR | 安全契约不完整，需架构决策 |
| **高** | [Issue #12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158)：10 个上游未修复漏洞，报告者已有参考实现 | OPEN；无直接 fix PR | 安全债集中，可能影响下游部署 |
| **S2** | [Issue #12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799)：`forbidden_paths` 与 `workspace_only` 不作用于 MCP 工具参数 | OPEN；新报，无 fix PR | 沙箱路径限制可被 MCP 工具绕过 |
| **S2** | [Issue #12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)：状态接口和 Dashboard 报告 per-agent memory selector，而非实际生效后端 | OPEN；无 fix PR | 可观测性失真，误导运维判断 |
| **安全访问控制** | [Issue #12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810)：Cron `delivery.to` 接受任意收件人，可向 peer group 外地址发消息 | OPEN；新报，无 fix PR | 消息越权风险 |
| **S3** | [Issue #12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067)：`untrusted_guard_sensitivity` 使 prompt guard 与泄漏检测器方向相反 | OPEN；相关修复见 [#12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794) 待合并 | 配置语义错误，安全策略可能反向生效 |
| **已解决** | [Issue #12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719)：macOS tunnel 测试 200ms 时序窗口 flaky | CLOSED | CI 稳定性恢复 |

**相关待合并修复 PR**：[#12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794)（代理环境变量 UB、0600 密钥/配置/审计写入、OTP 重放、审计降级、敏感度公式）、[#12809](https://github.com/zeroclaw-labs/zeroclaw/pull/12809)（无人值守 agent run 强制执行风险配置审批）、[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792)（网关管理面本地性、Gmail webhook fail-closed、限流器容量、WebAuthn 隔离）、[#12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798)（UI shell 注入、私有剪贴板临时文件、Canvas CSP）、[#12701](https://github.com/zeroclaw-labs/zeroclaw/pull/12701)（通道 route API key 与路由选择绑定）、[#12813](https://github.com/zeroclaw-labs/zeroclaw/pull/12813)（Codex workspace 选择与 device-code 过期处理）。

## 6. 功能请求与路线图信号

- [Issue #12709](https://github.com/zeroclaw-labs/zeroclaw/issues/12709) **原生本地 Turso 作为可选 memory backend**：与 [PR #12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) 草案对应。PR 明确标注为设计反馈草案，且依赖策略存在问题，短期更可能停留在实验/opt-in 讨论阶段。
- [PR #12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) **opt-in MariaDB memory backend + keyword recall**：与 Turso 提案共同释放“多记忆后端”信号；但 PR 为 XL，审查成本高，短期落地概率中等。
- [Issue #12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) **Daemon-held OIDC refresh grants for device sessions（ADR-017）**：[PR #12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) 已关闭 slice 2b，属于已进入分片落地的路线图项，下一版本继续推进的概率较高。
- [PR #12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776) **feature-flagged macOS `computer_use` 工具与 OpenRouter 工具结果图片投递**：默认关闭、配置默认关闭，风险控制明确；若审查通过，可能作为 opt-in 预览特性进入后续版本。
- [PR #12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) **scoped HTTP credentials**：写入型本地加密 HTTP Basic/API-key 别名，绑定 HTTPS origin；当前 `needs-author-action`，短期不确定。
- [PR #12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691) **Web Chat 展示 Codex 订阅用量**：依赖前置 PR #12641，属于体验增强，落地节奏受堆叠 PR 影响。
- [Issue #9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) **完整紧急停止执行**：虽是 RFC/安全项，但直接决定下一版本的安全可信度，优先级应高于普通功能请求。

## 7. 用户反馈摘要

- **反馈者画像偏专业运维与安全审计**：问题描述精确到文件行号、HEAD 校验、专业安全扫描结果，并能提供 fork 修复或参考实现。
- **主要痛点一：安全承诺与运行时行为不一致**。紧急停止、MCP 路径限制、Cron 收件人校验、prompt guard 敏感度等均指向“配置/文档说已保护，但实际路径未覆盖”。
- **主要痛点二：生产可靠性**。#12570 的 Daemon 启动挂起属于 S1，日志滚动临时文件泄漏会直接阻塞工作流；用户对长期运行、日志轮转和启动鲁棒性敏感。
- **主要痛点三：安全债与可观测性**。#12158 的 10 个未修复漏洞、#12802 的 Dashboard 后端显示错误，都会降低运维对系统状态的信任。
- **积极信号**：社区能提交高质量复现、参考实现和回归测试；macOS flaky 测试 Issue 快速关闭，说明维护者对 CI 稳定性问题有响应。当前不满主要集中在高优先级安全项长期未闭环，以及 44 条待合并 PR 带来的审查积压。

## 8. 待处理积压

| 条目 | 类型 / 优先级 | 停留时间 | 风险与建议 |
|---|---|---:|---|
| [Issue #9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | Bug / P1 / 高风险 | 约 127 天 | 紧急停止运行时执行缺口，建议指定 owner 与版本里程碑 |
| [Issue #9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | RFC / P1 / blocked | 约 115 天 | 完整紧急停止契约，需维护者解除阻塞并明确设计边界 |
| [Issue #12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) | 安全漏洞汇总 | 约 30 天 | 10 个未修复漏洞且有参考实现，建议优先 triage 和分配 |
| [Issue #12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) | Bug / S1 | 约 11 天 | Daemon 启动挂起，S1 应优先 hotfix 或提供清理/防护方案 |
| [Issue #12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | Bug / S3 | 约 34 天 | 已有相关 PR #12794，建议随该 PR 一并验证关闭 |
| [PR #12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) | PR / XL / 高风险 / needs-author-action | 约 17 天 | 需作者推进；否则建议转 draft 或明确关闭条件 |

**系统性积压提示**：44 条待合并 PR 占今日 PR 更新的 88%，安全修复与功能 PR 混在队列中。建议维护者进行 review triage，优先处理 P1/S1 安全与稳定性修复，避免高优先级补丁被大型功能 PR 挤压。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-11-30）

> 数据口径：过去24小时 Issues 更新 3 条（新开/活跃 2、已关闭 1），PR 更新 4 条（待合并 0、已合并/关闭 4），新版本 0 个。PR 快照仅显示 `CLOSED` 且评论数为 `undefined`，无法区分“已合并”与“直接关闭”；以下按“已合并/关闭”口径分析，实际落地需以仓库合并记录为准。

## 1. 今日速览

- 过去24小时项目活跃度评估为**低-中等**：3 条 Issue 更新、4 条 PR 关闭、0 个新版本，维护动作以历史积压清理为主。[Issues](https://github.com/sipeed/picoclaw/issues) / [PRs](https://github.com/sipeed/picoclaw/pulls)
- 新增讨论集中在 **deferred MCP 工具按精确名称调用**，来自老旧 Android 语音助手真实场景，当日即产生评论，值得优先分诊。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- 高赞需求 #3369 以 `stale` 状态关闭，虽有 4 个 👍 和 3 条评论，但未见对应实现 PR，存在“stale 机制关闭用户需求”的社区体验风险。[#3369](https://github.com/sipeed/picoclaw/issues/3369)
- PR 侧 4 条全部关闭、待合并为 0，说明当日以清理/收口为主；其中 #2363 涉及 WebSocket 认证修复，但快照未提供合并状态。[#2363](https://github.com/sipeed/picoclaw/pull/2363)
- 项目健康度：**流程清理有推进，但功能增量与发布信号偏弱**；无新版本，下一版本内容仍需观察维护者分诊结果。[Releases](https://github.com/sipeed/picoclaw/releases)

## 2. 版本发布

- 今日无新版本发布；无破坏性变更、迁移注意事项或发布说明可披露。[Releases](https://github.com/sipeed/picoclaw/releases)

## 3. 项目进展

- **PR #2363 已关闭**：修复 WebSocket 认证并标准化 header 大小写，关联 issue #2354；属于 channel 稳定性修复，若已合并将提升 WebSocket 通道兼容性与安全性。[PR #2363](https://github.com/sipeed/picoclaw/pull/2363) / [Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)
- **PR #423 已关闭**：WIP 多智能体协作框架，包含共享上下文池、agent handoff 与发现工具；创建于 2026-02，长期未收口，关闭更偏向积压清理，不能直接视为多智能体能力落地。[PR #423](https://github.com/sipeed/picoclaw/pull/423)
- **PR #1555、#1542 已关闭**：均为批量合并旧 PR 的清理型 PR，涉及多个修复/功能子项；有助于降低历史 PR 积压，但实际功能增量需核对子 PR 是否真正合并。[PR #1555](https://github.com/sipeed/picoclaw/pull/1555) / [PR #1542](https://github.com/sipeed/picoclaw/pull/1542)
- **整体推进判断**：当日完成 4 条 PR 的关闭处理、待合并 PR 归零，积压治理有进展；但缺少新版本与明确合并功能清单，功能交付量暂不可量化。[PR 列表](https://github.com/sipeed/picoclaw/pulls)

## 4. 社区热点

- **#3369 今日讨论/反应最高**：3 条评论、4 个 👍，主题为 OpenCode Go 请求需要 `x-opencode-session` header 并关联当前会话；诉求是补齐 provider 专属会话映射能力，但该 Issue 已被 `stale` 关闭。[#3369](https://github.com/sipeed/picoclaw/issues/3369)
- **#3470 持续讨论中**：2 条评论、0 👍，用户希望将 LLMTR 作为 OpenAI-compatible 命名 provider 纳入模型目录；当前可手配自定义 endpoint，但缺少内置 provider 的便利性。[#3470](https://github.com/sipeed/picoclaw/issues/3470)
- **#3481 当日新开并活跃**：1 条评论，用户在使用 PicoClaw v0.3.1 的老旧 Android 语音助手中延迟加载 TV MCP 工具，模型已发出正确工具名但调用未按预期工作；核心诉求是允许 deferred MCP 工具按精确名称调用。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- PR 侧评论数据缺失，无法做热度排序；从状态看 4 条均为历史 PR 关闭，社区讨论热度主要集中在 Issue 侧。[PRs](https://github.com/sipeed/picoclaw/pulls)

## 5. Bug 与稳定性

- **今日无新开 Bug 标签 Issue、崩溃或回归报告**；快照中的 3 条 Issue 均为 Feature 类型。[Issues](https://github.com/sipeed/picoclaw/issues)
- **中高关注：WebSocket 认证与 header 大小写问题**。PR #2363 已关闭，关联 #2354，属于 channel 安全/兼容性修复；若尚未合并，相关认证风险仍需确认。[PR #2363](https://github.com/sipeed/picoclaw/pull/2363) / [Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)
- **中等关注：deferred MCP 工具精确名称调用可靠性**。#3481 虽归类为 Feature，但描述的是实际调用未成功，可能影响工具调用稳定性；当前未见 fix PR。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- **低-中关注：OpenCode Go 会话 header 兼容性**。#3369 已被 stale 关闭，未见实现 PR；若用户仍依赖 OpenCode Go，可能存在 provider 兼容缺口。[#3369](https://github.com/sipeed/picoclaw/issues/3369)

## 6. 功能请求与路线图信号

- **#3481 deferred MCP 精确名称调用：中等概率进入近期处理**。理由是新开、当日有评论、场景具体且涉及工具调用核心链路；但暂无对应 PR，需维护者先分诊。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- **#3470 内置 LLMTR provider：低-中概率**。OpenAI-compatible provider 目录扩展通常改动相对局部，但该 Issue 已 `stale` 且无 PR，短期落地信号不强。[#3470](https://github.com/sipeed/picoclaw/issues/3470)
- **#3369 OpenCode Go session header：低概率，除非重新打开**。4 个 👍 表明有需求，但 Issue 已 stale 关闭且无实现 PR，当前路线图信号弱。[#3369](https://github.com/sipeed/picoclaw/issues/3369)
- **多智能体协作框架：路线图信号存在但未落地**。PR #423 为 WIP 且已关闭，说明相关探索未完成收口；短期不宜视为下一版本确定内容。[PR #423](https://github.com/sipeed/picoclaw/pull/423)

## 7. 用户反馈摘要

- **Provider 会话上下文映射是真实痛点**：OpenCode Go 用户需要将 PicoClaw 已有 session ID 映射到 `x-opencode-session` header，且仅适用于 OpenCode Go 而非标准 OpenCode Zen，反映 provider 兼容层需要更细粒度适配。[#3369](https://github.com/sipeed/picoclaw/issues/3369)
- **用户希望减少自定义配置成本**：LLMTR 用户已能手动指向 OpenAI-compatible endpoint，但希望内置命名 provider，说明模型目录完整度影响开箱即用体验。[#3470](https://github.com/sipeed/picoclaw/issues/3470)
- **低资源设备与语音助手是重要使用场景**：用户在老旧 Android 手机上运行 PicoClaw 作为语音助手 runtime，并通过延迟加载 TV MCP 工具避免 schema 污染无关请求；其不满点集中在 deferred 工具按精确名称调用失败。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- **社区支持信号与关闭状态存在落差**：#3369 获得 4 个 👍 但被 stale 关闭，可能让用户误以为需求被忽略；建议维护者补充关闭原因或迁移到路线图讨论。评论正文未提供，以上从摘要与反应数据提炼。[#3369](https://github.com/sipeed/picoclaw/issues/3369)

## 8. 待处理积压

- **#3470 为当前最明确的开放积压**：创建于 2026-11-14，至 11-30 约 16 天，仍为 OPEN + stale，2 条评论、0 👍；建议维护者给出“接受/拒绝/需 PR”的明确结论。[#3470](https://github.com/sipeed/picoclaw/issues/3470)
- **#3369 虽已关闭，但高赞需求需复核**：3 条评论、4 个 👍，stale 关闭后若无替代方案，建议标记 duplicate/roadmap 或允许重新打开，避免社区需求流失。[#3369](https://github.com/sipeed/picoclaw/issues/3369)
- **#423 长期 WIP PR 已关闭**：从 2026-02 持续至 11-29，涉及多智能体协作框架；建议在关闭说明中明确“放弃/拆分/后续计划”，便于贡献者判断是否复用。[PR #423](https://github.com/sipeed/picoclaw/pull/423)
- **#1555、#1542 批量合并型 PR 已关闭**：均为 2026-03 创建、11-29 关闭，涉及多个子修复；建议确认被合并子 PR 无遗漏，避免历史修复在清理中丢失。[PR #1555](https://github.com/sipeed/picoclaw/pull/1555) / [PR #1542](https://github.com/sipeed/picoclaw/pull/1542)
- **#3481 为新增待分诊项**：当日新开且有真实场景，尚未形成长期积压，但建议尽快标记优先级与是否接受贡献。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- **PR 待合并积压为 0**：当前无开放待合并 PR 更新，积压压力主要在 Issue 分诊与历史 PR 关闭透明度。[PRs](https://github.com/sipeed/picoclaw/pulls)

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报｜2026-11-30

---

## 一、今日速览

今日项目更新频繁但尚未发布：过去 24 小时 PR 更新 22 条、Issue 更新 12 条，合计 34 次协作事件，活跃度高。节奏上以**积压清理与稳定性收敛**为主：8 个 PR 完成合并/关闭，其中包括自 2026 年 3 月起搁置的 #1489、#1481，以及长期讨论的聊天历史分页与虚拟化方案 #7361，同期 #3915、#3923 等 5 个 Issue 关闭。与此同时，安全治理层出现两个高优先级问题（#8972、#8973：治理规则可被绕过），以及一个会话数据不可见的相关 bug（#8979），都尚无修复 PR，是当前最需要关注的风险点。整体来看，项目在“长会话体验”方向明显推进，但在“工具调用安全边界”上暴露出结构性缺陷。

---

## 二、版本发布

本周期无新版本发布（0 个 Release）。社区反馈中出现的版本号集中在 v2.3.0 / v2.3.0.post1（#8980、#8978、#8977），说明当前最新版本仍有若干待修问题。

---

## 三、项目进展

今日 8 个 PR 合并/关闭，主题高度集中在**聊天历史渲染、会话持久化与流式状态保活**三条主线。

**1. 长会话性能与历史分页（今日最大进展）**

- [#7361 feat(chats): paginate long chat history and virtualize the transcript](https://github.com/agentscope-ai/QwenPaw/pull/7361) — 为转写文本加入分页与虚拟化渲染。该 PR 承接了此前 #7049 被“只做后端接口不解决问题”关闭的教训，是前端配合的完整方案。
- [#8858 fix(console): paginate restored conversation history](https://github.com/agentscope-ai/QwenPaw/pull/8858) — 修复重连/交接会话后恢复消息未标记为历史、导致一次性全量渲染的问题。
- 连带关闭 Issue：[#3915 虚拟滚动请求](https://github.com/agentscope-ai/QwenPaw/issues/3915)、[#3923 长会话导致 1GB+ Chrome 内存](https://github.com/agentscope-ai/QwenPaw/issues/3923)。两个 Issue 均为 2026-04-28 创建，积压约 7 个月，今日一并关闭。

> 判断：这是本月对用户感知影响最大的修复方向。但需注意 #8977 指出冻结另有根因（`@agentscope-ai/chat` 中别名闭包在每条消息更新时全量重算），分页/虚拟化未必完全覆盖。

**2. 会话状态与消息丢失修复**

- [#1489 fix(chat): cancel button not stopping agent and session messages lost on page switch](https://github.com/agentscope-ai/QwenPaw/pull/1489)（2026-03-14 创建，积压约 8.5 个月）
- [#1481 fix(console): preserve chat messages when updateSession is called](https://github.com/agentscope-ai/QwenPaw/pull/1481)（同期创建）
- 二者与 #8858 属同一问题域，推测被 #8858 取代或被其修复覆盖，建议维护者核实关闭原因并在 Issue 中同步说明。

**3. 流式与跨端一致性**

- [#8203 fix(console): echo the user's own message as the first frame of a new run stream](https://github.com/agentscope-ai/QwenPaw/pull/8203) — 从移动端或其它标签页发起对话时，Web 控制台在回合结束前不显示用户气泡的问题。
- [#7413 fix(runtime): preserve state when stream generator closes](https://github.com/agentscope-ai/QwenPaw/pull/7413) — 对应 Issue [#7410](https://github.com/agentscope-ai/QwenPaw/issues/7410)，修复 `GeneratorExit` 路径跳过取消状态持久化、导致部分助手输出与工具状态丢失的问题。

**4. 新功能与测试**

- [#6704 feat(chat): session fork — snapshot conversation context to new session](https://github.com/agentscope-ai/QwenPaw/pull/6704) — 会话右键派生为新独立会话（检查点式快照），首度贡献者提交，关闭后意味着该能力可能进入近期版本。
- [#8958 fix(e2e): match each prompt to its reply in paginated chat history](https://github.com/agentscope-ai/QwenPaw/pull/8958) — 分页历史场景下的 e2e 用例修正，为上述改动提供回归保障。

此外，贡献者 @passionworkeer 单日提交 9 个小型修复 PR（[#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)、[#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909)、[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)、[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)、[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)、[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)），集中在 `allOf` schema 处理、JSON 指针 RFC 6901 校验、`null` 值落库、视频记忆分片等边界正确性问题，都是典型的低风险、高确定性修复，建议批量评审合入。

---

## 四、社区热点

按讨论量与反应排序：

1. **[#8134 聊天记录和大模型上下文窗口关联（CLOSED）](https://github.com/agentscope-ai/QwenPaw/issues/8134)** — 11 条评论，全场最高。用户原话情绪强烈（“聊天记录说没就没了！！”“咱们什么时候能修理好？？？？？？？？？”），并明确否定“上下文窗口导致丢失”的解释。这是一个典型的**用户预期管理失败**案例：技术解释未化解焦虑，最终以关闭收尾，但用户情绪未被正面回应，建议后续在 Release Notes 中显式说明根因与修复版本。

2. **[#8959 [技术评审] 企业版 Platform-Worker 实现及上游整合建议（OPEN）](https://github.com/agentscope-ai/QwenPaw/issues/8959)** — 3 条评论，1 👍。基于 `v2.2.2.post1` 的完整企业版实现，已在真实项目部署，主动询问“哪些改动适合贡献上游、是否需要补充通用扩展接口、后续 PR 如何拆分”。这是**高质量上游共建信号**，涉及开放边界与贡献流程设计，建议维护团队优先响应。

3. **[#3915 虚拟滚动性能请求（CLOSED）](https://github.com/agentscope-ai/QwenPaw/issues/3915)** — 4 条评论、1 👍，与 #3923 形成同一诉求的两条线（用户体感 + 资源占用），今日随 #7361 一并关闭。

4. **[#8977 Console 流式期间冻结数十秒（OPEN）](https://github.com/agentscope-ai/QwenPaw/issues/8977)** — 2 条评论，但定位精准：`@agentscope-ai/chat` 1.2.0-beta 中别名闭包在每次消息更新时从头重算，且开销随累积会话数线性增长。这提示分页修复之外，SDK 层仍有独立性能债。

5. **[#8975 企查查 MCP 连接器（原生 OAuth + 按需工具发现）（OPEN）](https://github.com/agentscope-ai/QwenPaw/issues/8975)** — 2 条评论，提出“选择卡片 → 系统浏览器授权 → 发现可用工具 → 按需加载”的完整用户旅程，复用现有原生 OAuth 流程，属于低改造成本的生态扩展。

> 反应数据整体偏低（全场最高 1 👍），说明社区参与以“提 bug / 提需求”为主，点赞互动较少，维护者不宜以 👍 数判断优先级。

---

## 五、Bug 与稳定性

按严重程度排列：

**P0 — 安全策略可被绕过（无 fix PR）**

- **[#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)**：`run_tool_batch` 包裹调用的工具不经过任何检查（内部工具先于规则放行）、MCP 工具、STRICT 模式下的 `spawn_subagent`、沙箱内的文件工具均跳过治理；自定义规则存在缺陷。
- **[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)**：治理规则按“模型写出的文本”而非“实际执行的命令/路径/URL”匹配，`Bash(touch *)` 等规则可被同义写法绕过；且在检查后、使用前路径可能被替换（典型 TOCTOU）。
- 两条均由同一安全审查者 @Android-Login-Analysis 提交，指向同一个架构问题：**策略校验发生在字符串层而非语义/执行层**。建议提级处理。

**P1 — 会话数据不可达（无 fix PR）**

- **[#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979)**：`chats.json` 中无已注册会话、单会话文件未被触碰，用户侧表现为会话“存在但打不开”。与今日关闭的 #8134 描述高度相似，若为同一问题，需确认 #8134 的修复是否真正覆盖。

**P2 — 性能退化（部分收敛，无独立 fix PR）**

- **[#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)**：流式期间 UI 冻结数十秒，随累积会话数线性恶化。今日 #7361/#3915 已关闭，但根因指向 SDK 闭包重算，建议另行立项。

**P2 — 功能回归（无 fix PR）**

- **[#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978)**：Desktop 下“发布插件”等外链按钮点击无反应，根因为 #4239/#4270 的 `window.open → openExternalLink` 迁移不完整，属遗留回归，影响面小但用户可感知。

**今日已关闭问题**

- [#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980)：v2.3.0 定时任务勾选 stream 模式后仍为一次性输出（功能不符预期）。
- [#8134](https://github.com/agentscope-ai/QwenPaw/issues/8134)、[#7410](https://github.com/agentscope-ai/QwenPaw/issues/7410)：聊天记录丢失、异步生成器关闭时部分状态丢失。

---

## 六、功能请求与路线图信号

| 需求 | 关联 Issue/PR | 纳入下一版本的可能性 |
|---|---|---|
| 长会话虚拟滚动 / 分页 | [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915)、[#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923) → [#7361](https://github.com/agentscope-ai/QwenPaw/pull/7361)、[#8858](https://github.com/agentscope-ai/QwenPaw/pull/8858) | **高**，代码已合入/关闭，等待随版本放出 |
| 会话 fork / 上下文快照 | [#6704](https://github.com/agentscope-ai/QwenPaw/pull/6704)（关联 #6560） | **中高**，PR 已关闭，需确认是否合入 |
| 企查查 MCP 连接器（OAuth + 按需工具发现） | [#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) | **中**，复用现有 OAuth，可插件化，适合作为生态扩展先落地 |
| 企业版通用扩展接口 | [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) | **中**，是上游 API 设计议题，非单版本功能 |
| 确认/审批交互语义区分 | [#8859](https://github.com/agentscope-ai/QwenPaw/pull/8859)（XXXL，OPEN） | **中**，解决“单次批准 / 保存会话规则 / 持久授权 / 永久删除”四类动作外观雷同的问题，与 P0 治理问题形成配套 |
| 反向代理子路径部署 | [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719)（XXXL，Under Review） | **中**，自托管场景刚需，但体积大、评审周期长 |

路线图隐性信号：**#8972/#8973 与 #8859 共同指向“治理/审批”这一模块需要一次系统性重构**——从字符串匹配改为规范化后的命令/路径/URL 校验，并把检查下沉到统一执行入口。若下一版本只做 UI 层澄清而不做校验层修正，安全缺口不会被关闭。

---

## 七、用户反馈摘要

**核心痛点（按出现频次）**

1. **会话数据丢失与不可达**——#8134、#8979、#1489、#1481 四条线索交叉印证。用户对“技术上有解释”的说法并不接受（#8134 直接反驳上下文窗口解释），说明**沟通成本已经高于修复成本**。
2. **长会话不可用**——#3923 记录 635 条消息即吃满 1GB+ Chrome 内存，#8977 观测到冻结时长随历史累积线性增长。使用场景明确：重度用户把 QwenPaw 当作长期驻留的工作台，而非一次性问答。
3. **流式体验不一致**——#8980（定时任务 stream 不生效）、#8203（跨端发起时看不到自己的气泡）说明“流式”在不同入口的行为尚未统一。
4. **安全边界**——来自 @Android-Login-Analysis 的两份报告显然是**生产部署前的审查产物**，措辞专业、复现路径完整，属于高价值用户，其结论应被当作准入门槛处理。

**满意/正面信号**

- #8134 类问题在 11 条评论后关闭，说明维护者对高热度问题的响应通道是通的。
- @wenjunlong 基于 QwenPaw 做出完整企业版并部署于真实项目，主动寻求上游化路径（#8959），是项目生态健康度最有力的外部证据。
- @passionworkeer 以单日 9 个 PR 的密度做边界正确性扫尾，说明代码可读性与贡献门槛对新贡献者是友好的。

**不满意信号**

- 情绪化表达集中在“什么时候修好”，反映**缺乏公开的修复进度反馈机制**（如里程碑、roadmap 看板），用户被迫用追问获取信息。
- Desktop 端 #8978 暴露打包产物与主仓修复不同步的问题，用户会误认为是新 bug。

---

## 八、待处理积压

**需优先响应的新问题（尚无维护者表态）**

- [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)、[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) — 安全治理绕过，创建于 11-29，仅 1 条评论，已过 24 小时无定性。建议至少先给出“确认复现 / 定级 / 预计处理窗口”的公开回应。
- [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) — 会话文件不可达，涉及数据完整性，建议与 #8134 的修复结论做交叉验证。
- [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) — 企业版上游化评审请求，已 3 天，涉及外部团队排期，延迟响应会直接影响共建意愿。

**长期在审的大 PR（评审阻力风险）**

- [#8588 fix(memory): OpenViking follow-up cleanup（XXL，2026-11-05 起）](https://github.com/agentscope-ai/QwenPaw/pull/8588) — 已挂 25 天，含兼容性与关闭时序修复，长期悬置会增加分支漂移成本。
- [#8719 feat(console): support runtime base-path deployment（XXXL，Under Review，2026-11-13 起）](https://github.com/agentscope-ai/QwenPaw/pull/8719) — 17 天，自托管刚需，建议拆分或明确接受/拒绝。
- [#8859 fix(console): clarify confirmation and approval interactions（XXXL，2026-11-23 起）](https://github.com/agentscope-ai/QwenPaw/pull/8859) — 与 P0 治理问题同域，建议优先评审以避免两者设计冲突。

**批量小 PR 队列**

- @passionworkeer 的 9 个 `size/XS~S` PR 全部处于 OPEN 且创建 1–5 天，`allOf` 支持（#8911）、`max_input_tokens` 识别（#8974）等均为明确正确性修复，**建议集中一轮批量评审**，否则同一贡献者的后续投入意愿会快速衰减。

**数据说明**：本次提供的 PR 列表中评论字段多为 `undefined`，无法评估评审互动强度；建议维护侧补齐 review 数据以便后续健康度跟踪。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报

**日期：2026-11-30（UTC）**  
**数据窗口：过去 24 小时**  
**仓库：NousResearch/hermes-agent**

## 数据概览

| 指标 | 数值 | 备注 |
|---|---:|---|
| Issues 更新 | 327 | 新开/活跃 284，已关闭 43，关闭率约 13.1% |
| PR 更新 | 500 | 待合并 381，已合并/关闭 119，处理率约 23.8% |
| 新版本发布 | 2 | 均为 v0.23.5 canary 构建 |

> 注：Issues 热点与 Bug 分析基于展示的 30 条 Issue 样本和 20 条 PR 样本；PR 数据未提供评论数，相关热点按更新时间和影响面筛选。PR 状态仅标注 CLOSED，未区分 merged/closed，以下按“关闭/合并队列”处理。

## 1. 今日速览

2026-11-30，hermes-agent 保持极高强度迭代：过去 24 小时 Issues 更新 327 条、PR 更新 500 条，并发布 2 个 v0.23.5 canary 构建。开发动能强，但评审吞吐是明显瓶颈——待合并 PR 达 381 条，按今日 119 条合并/关闭吞吐静态估算，清空需约 3.2 天（忽略新增）。稳定性风险集中在 Windows、gateway/session、cron/kanban 调度和 state.db 增长，多个 P1 问题仍开放。社区讨论聚焦文档链/压缩治理、桌面空闲资源消耗和 kanban 调度阻塞，长期 RFC 与高赞功能请求需要产品决策。总体健康度：迭代快、生态扩展活跃，但需平衡 canary 发布节奏与 P1 修复、PR 分诊积压。

## 2. 版本发布

今日发布 2 个 canary 版本，均为 v0.23.5 的构建，发布时间相隔约 9.5 小时，说明发布流水线高频。

| 版本 | 发布时间 | 通道 | 链接 |
|---|---|---|---|
| canary.20261129T161541Z-v0.23.5 | 2026-11-29 | canary | [Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T161541Z-v0.23.5) |
| canary.20261129T064533Z-v0.23.5 | 2026-11-29 | canary | [Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5) |

**可确认的更新内容**：Release note 可见 Hermes Desktop 下载表（含 macOS Apple Silicon DMG 等），但 `HERMES_BUILDS_TABLE` 内容被截断，未展示完整变更列表。  
**破坏性变更**：所给数据未展示破坏性变更说明，不能据此认定“无破坏性变更”。  
**迁移注意事项**：两个版本均为 canary 通道，不建议生产环境直接采用；升级前建议备份 `~/.hermes/state.db` 与配置，stable 用户应等待 stable 标签。完整变更与迁移说明需以 Release 页面为准。

## 3. 项目进展

今日 PR 更新 500 条，其中 119 条合并/关闭、381 条待合并。展示样本中状态为 CLOSED 的代表性 PR 包括：

| PR | 状态 | 推进内容 | 链接 |
|---|---|---|---|
| #160232 | CLOSED | 修复 gateway 启动时 `webapp.host` 晚分配问题；等待有界窗口（默认 20s），Fixes #159606，替代 #159609。若已合入，将提升自托管/多宿主网关启动可靠性。 | [PR #160232](https://github.com/NousResearch/hermes-agent/pull/160232) |
| #21000 | CLOSED | Feishu 消息从 Post `{tag:"md"}` 切换到 Interactive Card JSON 2.0，支持标题、表格、引用和代码块完整渲染；若已合入，将显著改善 Feishu 输出质量。 | [PR #21000](https://github.com/NousResearch/hermes-agent/pull/21000) |

开放但高影响、值得关注的推进方向：

- **密钥管理栈**：#152354 秘密存储端口 → #156503 统一读写入口 → #156779 远程 secret store 并在进程启动时应用，三连 stacked PR 持续更新，是近期最接近落地的安全能力。[#152354](https://github.com/NousResearch/hermes-agent/pull/152354) / [#156503](https://github.com/NousResearch/hermes-agent/pull/156503) / [#156779](https://github.com/NousResearch/hermes-agent/pull/156779)
- **安装/版本健壮性**：#161673 停止版本探测触发 promisor lazy fetch，并避免 canary tag 被误链为 release；#161672 升级 browser-harness 以解决 Python 3.14 依赖解析。[#161673](https://github.com/NousResearch/hermes-agent/pull/161673) / [#161672](https://github.com/NousResearch/hermes-agent/pull/161672)
- **平台与插件生态**：#161670 支持签名 webhook 会话在 Discord 私有线程中续接；#161668 让脱敏密钥标记携带变量名；#144836 让插件注册 memory/skills 之外的后台复盘目的地。[#161670](https://github.com/NousResearch/hermes-agent/pull/161670) / [#161668](https://github.com/NousResearch/hermes-agent/pull/161668) / [#144836](https://github.com/NousResearch/hermes-agent/pull/144836)

整体看，今日合并/关闭量是实质吞吐，但相对 500 条更新仍偏低；样本显示修复集中在网关启动、版本探测、依赖解析，稳定性修复占比不低。

## 4. 社区热点

### 讨论最活跃的 Issues

| Issue | 评论 | 状态 | 核心诉求 | 链接 |
|---|---:|---|---|---|
| #143379 RFC: doc-chain substrate 的 read/governance/compaction | 87 | OPEN | 持久记录在会话压缩后保留 provenance，agent 应重读记录而非让用户重复；涉及压缩、治理与读取链路 | [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) |
| #127647 Desktop 空闲资源燃烧 tracker | 39 | OPEN | 追踪桌面 renderer CPU/GPU、backend serve CPU 与内存消耗，是桌面采用的关键性能问题 | [#127647](https://github.com/NousResearch/hermes-agent/issues/127647) |
| #105758 生命周期守卫误报阻塞 Node.js CLI | 33 | OPEN | 安全守卫把 benign 的 Node CLI 调用误判为网关重启/卸载命令，安全策略与工具兼容性冲突 | [#105758](https://github.com/NousResearch/hermes-agent/issues/105758) |
| #119070 kanban rate-limited 后成功仍永久 parked | 31 | OPEN | worker 一次 rate-limit 后重试成功，但 `check_respawn_guard` 持续返回 `blocker_auth`，reviewer 永不 spawn | [#119070](https://github.com/NousResearch/hermes-agent/issues/119070) |
| #146955 Windows 多 profile kanban worker prompt 未送达 | 16 | OPEN | v0.22.5 Windows 上 worker 被 admit+bound 但 prompt 未交付，idle 到超时 | [#146955](https://github.com/NousResearch/hermes-agent/issues/146955) |

### 近期活跃/高影响 PR

PR 侧未提供评论数，以下按更新时间和影响面筛选：

- #161673 版本探测修复，直接回应 macOS/git 老版本下 `hermes --version` 慢与 lazy fetch 问题。[PR](https://github.com/NousResearch/hermes-agent/pull/161673)
- #156779 secrets 远程存储栈最新一层，安全与 profile 配置方向讨论热度高。[PR](https://github.com/NousResearch/hermes-agent/pull/156779)
- #161668 脱敏密钥标记变量名，提升 agent 可操作性与安全审计体验。[PR](https://github.com/NousResearch/hermes-agent/pull/161668)
- #161670 Discord 签名会话线程续接，平台集成向“可继续会话”演进。[PR](https://github.com/NousResearch/hermes-agent/pull/161670)
- #144836 插件后台复盘目的地，落地 RFC #143428，扩展插件生态边界。[PR](https://github.com/NousResearch/hermes-agent/pull/144836)

**背后诉求**：社区不再只关注单点 bug，而是在压缩/持久记忆、桌面资源效率、安全策略兼容性、kanban 调度状态机等“系统级可靠性”上持续投入。高评论 Issue 多为长期架构或 tracker，说明讨论深入但收敛速度慢。

## 5. Bug 与稳定性

以下为过去 24 小时活跃的 Bug/回归问题（含长期开放），按严重程度排列。fix PR 标注基于所给数据，未见对应 PR 不等于仓库中一定不存在。

| 严重度 | 问题 | 平台/组件 | 状态 | 相关 fix PR |
|---|---|---|---|---|
| P0 | #147938 state.db verify 把 live lock 当 corruption，恢复数月前快照并误报恢复失败 | Windows / CLI / sessions | CLOSED | 未展示；已关闭是积极信号 |
| P1 | #119070 kanban rate-limit 后成功仍永久 `blocker_auth`，reviewer 不 spawn | cron / plugins / kanban | OPEN | 未见 |
| P1 | #146955 Windows 多 profile kanban worker prompt 未送达，idle 到超时 | Windows / gateway / cron | OPEN | 未见 |
| P1 | #122935 Windows `hermes update` 留下硬化 DACL，非提权进程无法执行 managed python/node | Windows / install-update | OPEN | 未见 |
| P1 | #135487 restart-safe cron worker 在 `adopt_claimed_execution()` 遇 `database is locked` 后退出，occurrence 丢失 | cron / backend | OPEN | 未见 |
| P1 | #147839 单次 20s `worker_receipt_timeout` 毒化 session store，整轮 turn 被销毁并显示 “No reply” | agent / sessions | OPEN | 未见 |
| P1 | #148759 git <2.44 下更新检查 lazy fetch，`hermes --version` 耗时约 40s | macOS / CLI | OPEN | 疑似 [#161673](https://github.com/NousResearch/hermes-agent/pull/161673) |
| P1 | #156899 并发首次 lookup provider plugin 后长期 “Unknown provider”，需重启 | plugins / profiles | OPEN | 未见 |
| P1 | #156978 gateway 路由重写持有 state.db writer mutex 20–35s；ended session 本地路由不清理 | gateway / sessions | OPEN | 未见 |
| P1 | #152551 Windows kanban managed worker 在首次模型调用前挂起，git 子进程继承 stdin 控制管道 | Windows / agent / CLI | OPEN | 未见 |
| P2 | #158976 settled admission results 在 `state_meta` 永不删除，state.db 增长约 1GB | gateway / sessions | OPEN | 未见 |
| P2 | #139532 gateway 中途重启将 turn fence 为 unknown，静默阻塞整个 session FIFO | gateway / desktop / sessions | OPEN | 未见 |
| P2 | #133421 Desktop browser session guard 拒绝真正聚焦的 chat tile | desktop / browser / sessions | OPEN | 未见 |
| P2 | #145156 Windows kanban worker 使用 `holographic` memory provider 时 import numpy 永久挂起 | Windows / memory / kanban | OPEN | 未见 |

**稳定性判断**：P0 #147938 已关闭是明确改善；#145215（owner forward 超过 1 MiB 丢 prompt）也已关闭。但开放的 P1 仍集中在 Windows 兼容性、kanban 调度、cron DB 锁、session 持久化和 gateway 写锁，且多数未见对应 fix PR，是当前项目健康度的主要风险。

## 6. 功能请求与路线图信号

| 需求/方向 | 信号 | 相关 PR/Issue | 纳入下一版本判断 |
|---|---|---|---|
| 密钥统一存储与远程 secret store | 三连 stacked PR 持续更新，安全/profile 方向活跃 | [#152354](https://github.com/NousResearch/hermes-agent/pull/152354) / [#156503](https://github.com/NousResearch/hermes-agent/pull/156503) / [#156779](https://github.com/NousResearch/hermes-agent/pull/156779) | **高概率进入 canary**；需 review 资源 |
| 插件注册后台复盘目的地 | PR 已实现 RFC #143428，扩展 memory/skills 之外的去处 | [#144836](https://github.com/NousResearch/hermes-agent/pull/144836) | **中高概率**；取决于 review |
| 脱敏密钥标记变量名 | 新 PR，安全可用性增强 | [#161668](https://github.com/NousResearch/hermes-agent/pull/161668) | **高概率进入 canary** |
| Discord 签名 webhook 会话续接 | 新 PR，平台集成增量 | [#161670](https://github.com/NousResearch/hermes-agent/pull/161670) | **中高概率** |
| 插件目录持续扩展 | Listen Notes、mediarag、agentchat 等目录 PR 频繁 | [#161663](https://github.com/NousResearch/hermes-agent/pull/161663) / [#159595](https://github.com/NousResearch/hermes-agent/pull/159595) / [#159374](https://github.com/NousResearch/hermes-agent/pull/159374) | **高概率常规进入** |
| 内置自动备份与版本控制 `~/.hermes/` | 29👍，长期高赞功能请求，无实现 PR | [#12238](https://github.com/NousResearch/hermes-agent/issues/12238) | **低概率短期落地**；需产品决策 |
| Tool Search 可配置 always-eager 白名单 | 9 评论、1👍，需决策，无 PR | [#86620](https://github.com/NousResearch/hermes-agent/issues/86620) | **需决策**；可能延后 |
| 记忆压缩/skill 再注入/自改进质量 | 多个长期 Issue 与 RFC，讨论深但未收敛 | [#86421](https://github.com/NousResearch/hermes-agent/issues/86421) / [#136931](https://github.com/NousResearch/hermes-agent/issues/136931) / [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | **中长期**；优先 RFC 收敛 |

## 7. 用户反馈摘要

基于 Issue 摘要与讨论热度，可提炼以下真实反馈：

- **Windows 是最大痛点**：升级后 ACL 破坏导致非提权进程无法运行 managed python/node（[#122935](https://github.com/NousResearch/hermes-agent/issues/122935)）；kanban worker 在 Windows 上因 git stdin、numpy import、prompt 未送达等问题挂起（[#152551](https://github.com/NousResearch/hermes-agent/issues/152551)、[#145156](https://github.com/NousResearch/hermes-agent/issues/145156)、[#146955](https://github.com/NousResearch/hermes-agent/issues/146955)）。用户场景多为 Windows 11 + 多 profile + 桌面/网关混合部署。
- **长会话与持久化可靠性敏感**：20s receipt timeout 可销毁整轮 turn（[#147839](https://github.com/NousResearch/hermes-agent/issues/147839)）；gateway 重启会把 turn fence 为 unknown 并阻塞后续消息（[#139532](https://github.com/NousResearch/hermes-agent/issues/139532)）；state.db 无界增长（[#158976](https://github.com/NousResearch/hermes-agent/issues/158976)）。用户需要“可恢复、可解释、不丢消息”的长会话。
- **资源消耗影响桌面采用**：桌面 idle CPU/GPU/内存燃烧 tracker 持续更新（[#127647](https://github.com/NousResearch/hermes-agent/issues/127647)），另有 gateway fd 泄漏观测（[#148768](https://github.com/NousResearch/hermes-agent/pull/148768)）。自托管和长期在线用户对资源泄漏敏感。
- **自动化调度状态机需要更稳**：kanban 一次 rate-limit 后永久 parked（[#119070](https://github.com/NousResearch/hermes-agent/issues/119070)）、cron DB 锁丢 occurrence（[#135487](https://github.com/NousResearch/hermes-agent/issues/135487)）、closed cron run 只可回复一次（[#131433](https://github.com/NousResearch/hermes-agent/issues/131433)）。用户把 Hermes 当长期自动化平台使用，状态一致性比单次成功更重要。
- **工具/模型配置存在兼容性摩擦**：生命周期守卫误报阻塞 Node CLI（[#105758](https://github.com/NousResearch/hermes-agent/issues/105758)）；provider plugin 并发首次 lookup 后失效（[#156899](https://github.com/NousResearch/hermes-agent/issues/156899)）；external_process 缓存指纹未纳入账号身份（[#161671](https://github.com/NousResearch/hermes-agent/pull/161671)）。
- **满意点**：用户明确认可 skill 自改进是“best feature”，但要求区分 durable lessons 与临时 workaround（[#136931](https://github.com/NousResearch/hermes-agent/issues/136931)）；社区愿意投入长 RFC 讨论（[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)），说明高粘性。不满意点主要是 P1 长期开放、Windows 升级破坏、资源燃烧和评审积压。

## 8. 待处理积压

| 条目 | 类型 | 创建时间 | 信号 | 建议 |
|---|---|---|---:|---|
| #12238 内置自动备份与版本控制 `~/.hermes/` | 功能请求 | 2026-04-18 | 29👍 / 9 评论，长期开放 | 高赞但无 PR，建议产品评估并给出路线图答复。[链接](https://github.com/NousResearch/hermes-agent/issues/12238) |
| #143379 doc-chain substrate RFC | RFC | 2026-10-23 | 87 评论，高讨论 | 需维护者收敛范围，避免长期悬置。[链接](https://github.com/NousResearch/hermes-agent/issues/143379) |
| #127647 Desktop idle resource burn tracker | Tracker | 2026-09-29 | 39 评论 | 影响桌面体验，建议拆分可执行子任务。[链接](https://github.com/NousResearch/hermes-agent/issues/127647) |
| #105758 生命周期守卫误报 Node CLI | Bug | 2026-09-08 | 33 评论 | 安全策略与兼容性冲突，需明确 allowlist/豁免设计。[链接](https://github.com/NousResearch/hermes-agent/issues/105758) |
| #119070 kanban rate-limit 后永久 parked | P1 Bug | 2026-09-22 | 31 评论 | 调度状态机问题，建议优先修复。[链接](https://github.com/NousResearch/hermes-agent/issues/119070) |
| #146955 Windows kanban worker prompt 未送达 | P1 Bug | 2026-10-30 | 16 评论 | Windows 多 profile 场景，建议纳入稳定性专项。[链接](https://github.com/NousResearch/hermes-agent/issues/146955) |
| #156503 / #156779 secrets store 栈 | PR Stack | 2026-11-16/17 | Stacked，持续更新 | 需要集中 review 资源，避免长期 stack 腐化。[#156503](https://github.com/NousResearch/hermes-agent/pull/156503) / [#156779](https://github.com/NousResearch/hermes-agent/pull/156779) |
| #144836 插件后台复盘目的地 | PR | 2026-10-26 | 实现 RFC #143428 | 建议安排 review，明确插件 API 稳定性。[链接](https://github.com/NousResearch/hermes-agent/pull/144836) |
| 待合并 PR 总量 | 积压 | — | 381 条 | 建议按 P1 稳定性、安全、平台集成、目录更新分诊，设置 stale 策略。 |

**维护者关注优先级建议**：先处理 P1 Windows/kanban/session/gateway 稳定性；对 381 条待合并 PR 做分诊；对高赞 #12238 和长期 RFC #143379 给出明确产品答复；集中 review secrets 栈，避免关键安全能力长期滞留。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报 · 2026-11-30

> 数据窗口：过去 24 小时｜数据源：GitHub Issues / PR / Releases

---

## 1. 今日速览

- **活跃度：高位运行。** 24 小时内 Issues 更新 17 条（新开/活跃 10、关闭 7）、PR 更新 44 条（待合并 23、已合并/关闭 21），是本周期内典型的"高频迭代日"。
- **合并侧以性能与内存优化为主轴**：`whatevertogo` 一口气关闭 5 个 perf/refactor PR（#11496–#11500），覆盖消息管道、Dashboard 缓存、SQLite 启动检查、SharedPreferences 后台调度器，与 open 状态的 #11370（启动期重型依赖顶层导入）形成呼应。
- **权限边界问题成为今日最值得关注的风险点**：#11479 报告"工作区文件访问范围"未作用于 MCP 与插件函数工具，当日即有修复 PR #11494 跟进，响应速度良好。
- **插件生态体验集中收敛**：围绕"更新前查看更新日志"的 #11337 / #11444 双双关闭，配套 PR #11486（待更新插件置顶）已合并，用户诉求在 2 天内完成闭环。
- **无新版本发布**，代码处于持续积累状态；PR 合并率 47.7%、Issue 关闭率 41.2%，项目健康度良好。

---

## 2. 版本发布

过去 24 小时**无新版本发布**（Releases: 0）。鉴于已合并的性能优化 PR 数量较多，建议关注下一个 nightly/beta 构建是否包含本批改动。

---

## 3. 项目进展

### 3.1 性能与资源占用专项（今日最大推进）

| PR | 内容 | 收益 |
|---|---|---|
| [#11496](https://github.com/AstrBotDevs/AstrBot/pull/11496) | provider entities 中重型 SDK 类型改为 `TYPE_CHECKING` 延迟导入 | 直接削减启动期 `anthropic` / `google.genai` / `openai` 的类型导入开销 |
| [#11500](https://github.com/AstrBotDevs/AstrBot/pull/11500) | 白名单 `list`→`set`（O(N)→O(1)）、会话状态集合复用、日志与稀疏检索热路径减配 | 每条消息/每次查询的小额开销被消除，净减少生产代码行数 |
| [#11499](https://github.com/AstrBotDevs/AstrBot/pull/11499) | SQLite 启动 schema 检查中重复的 `PRAGMA table_info` 去重 | 启动期 I/O 减少（personas/platforms 表各被重复查询 3 次以上） |
| [#11498](https://github.com/AstrBotDevs/AstrBot/pull/11498) | 插件市场缓存校验不再重复读取并 `json.load()` 数 MB 的 `plugins.json` | Dashboard 首屏与缓存检查延迟下降 |
| [#11497](https://github.com/AstrBotDevs/AstrBot/pull/11497) | 移除 `SharedPreferences` 为"24 小时清缓存"而常驻的 apscheduler 后台线程，改为惰性过期 | 少一个常驻 OS 线程，降低空转与退出复杂度 |

> 这 5 个 PR 与 #11370 提出的"启动期 Python 导入占内存峰值 62.6%"诊断方向一致，属于同一优化战役的落地批次，**项目整体在"轻量化 + 冷启动速度"上向前迈进了一步实质性距离**。

### 3.2 功能与生态

- [#11503](https://github.com/AstrBotDevs/AstrBot/pull/11503)（已关闭）：新增 AssetFeed Embedding / Rerank Provider，扩充知识库的向量化与重排选型。
- [#11486](https://github.com/AstrBotDevs/AstrBot/pull/11486)（已合并）：已安装插件列表中「有可用更新」的插件优先展示，解决 #11437。
- [#11495](https://github.com/AstrBotDevs/AstrBot/pull/11495)（OPEN，Soulter）：插件详情页展示多作者、邮箱、主页与项目链接，为插件市场补全"可信来源"信息。
- [#11490](https://github.com/AstrBotDevs/AstrBot/pull/11490)（OPEN，Soulter）：**SDK 插件桥**——`astrbot_sdk` 插件获得独立 Runner 进程，支持外部部署 Runner 通过 WebSocket 接入。这是插件运行模型上较有分量的架构演进，建议重点评审。
- [#11455](https://github.com/AstrBotDevs/AstrBot/pull/11455)（OPEN）：为 AI 编码代理统一 `AGENTS.md` / copilot-instructions 的测试策略，是 #11446 测试治理 RFC 的第 1 步。

---

## 4. 社区热点

1. **[#10377 [enhancement] 拆分数据和日志](https://github.com/AstrBotDevs/AstrBot/issues/10377)** — 2 评论 / 1 👍，**今日讨论最活跃且创建最早（2026-10-04）**。用户明确抱怨新版 UI 把「对话数据」与「日志」并入同一入口，调试时"改完配置要看日志需点击多步"，请求恢复旧布局或允许拆分。这是**一次 UI 改版引发的可用性回归**，背后是重度调试用户的高频工作流被打断，值得优先级上调。
2. **[#9299 [bug] QQ 官方机器人群聊回复前几个字消失](https://github.com/AstrBotDevs/AstrBot/issues/9299)** — 2 评论，历经 2026-07-16 → 11-29 终于关闭。追踪与对话数据完整、单聊正常，仅群聊截断，属于典型的**平台侧分片/编码问题**，长期悬置后闭环对平台适配口碑是正面信号。
3. **插件更新体验三连（[#11337](https://github.com/AstrBotDevs/AstrBot/issues/11337)、[#11444](https://github.com/AstrBotDevs/AstrBot/issues/11444)、[#11437](https://github.com/AstrBotDevs/AstrBot/issues/11437)）** — 全部于 11-29 关闭，累计 2 👍，且 #11437 当日即有对应 PR #11486 合并。诉求高度一致：**"更新前"就要能看到 changelog 与版本差异，而不是更新完弹一次**，反映出插件市场已进入"重更新治理"的阶段。
4. **[#11446 [RFC] 精简/调整/优化测试计划](https://github.com/AstrBotDevs/AstrBot/issues/11446)** — 标注 `open-for-contribution`：3264 个测试函数 / 265 个文件 / 2090 个 async / 681 处 `parametrize`，PR CI 平均 13 分钟（最长 16 分钟），且无路径过滤。这是**维护者主动抛出的可协作议题**，对社区贡献者是明确的入场信号。

---

## 5. Bug 与稳定性

### 🔴 高危

| Issue | 问题 | Fix PR |
|---|---|---|
| [#11479](https://github.com/AstrBotDevs/AstrBot/issues/11479) | **权限绕过**：成员 `filesystem_scope=Workspace` 时，内置文件工具受限，但 MCP 工具与 `@filter.llm_tool` 插件函数工具未应用同一范围，可读写 `/outside/...` | ✅ [#11494](https://github.com/AstrBotDevs/AstrBot/pull/11494)（OPEN，已当日响应） |
| [#11470](https://github.com/AstrBotDevs/AstrBot/issues/11470) | Core/WebUI 任务启动后抛异常时，`InitialLoader.start()` 直接抛出，未调用 `core_lifecycle.stop()`、未通知 WebUI 关闭，且跳过数据库 dispose | ❌ 无 |
| [#11405](https://github.com/AstrBotDevs/AstrBot/issues/11405) | `.mark_as_temp()` 标记的临时上下文在 `add_message_pair()` 后于下一轮被重新注入历史，存在**上下文/隐私泄漏**风险 | ❌ 无 |

### 🟠 中危

| Issue | 问题 | Fix PR |
|---|---|---|
| [#11447](https://github.com/AstrBotDevs/AstrBot/issues/11447) | 流式回复已输出部分内容后报错，tool loop 会对同一轮发起第二次请求；断连触发 fallback provider，`EmptyModelOutputError` 也被重试 → **用户可能收到重复/割裂回复** | ❌ 无 |
| [#11458](https://github.com/AstrBotDevs/AstrBot/issues/11458) | System One 决策适配层要求 probabilities 之和在 `rel_tol=1e-9` 内精确等于 1.0，真实服务商 0.90–1.03 的合法分布被全部判为 invalid 并抛 `DecisionError` | ✅ [#11459](https://github.com/AstrBotDevs/AstrBot/pull/11459)（OPEN，改为归一化） |
| [#11501](https://github.com/AstrBotDevs/AstrBot/pull/11501) | Telegram 适配器在网络波动/代理切换后"静默假活"：进程正常但轮询停止，`pending_update_count` 积压，需手动重启（关联 #8314、#10396） | 🟡 PR 自身即修复 |

### 🟢 已关闭

- [#9299](https://github.com/AstrBotDevs/AstrBot/issues/9299) QQ 官方机器人群聊首字丢失（长期挂起后关闭）。
- [#11432](https://github.com/AstrBotDevs/AstrBot/issues/11432) MCP 仅返回 `structuredContent`（`content=[]`）时，模型侧收到空工具消息 `The tool returned no content.`。
- [#11466](https://github.com/AstrBotDevs/AstrBot/issues/11466) Gemini Provider 多次切换 API Key 时 `_stale_http_clients` 被覆盖，早期 `httpx.AsyncClient` 无法在 `terminate()` 中关闭，造成连接泄漏。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 纳入下一版本的判断 |
|---|---|---|
| 插件市场为未安装插件展示 README | [#11477](https://github.com/AstrBotDevs/AstrBot/issues/11477) | **较高**。改动面小、与已合并的 #11495（插件作者/链接展示）同属插件详情页增强，具备成组落地条件 |
| 明确区分未设置的采样参数与 UI 预设值 | [#11175](https://github.com/AstrBotDevs/AstrBot/issues/11175) | **较高**。用户误以为 `temperature=0.6` 默认生效，实际不修改则不发送该字段；属纯前端提示层修复，成本低、误解成本高 |
| 恢复"数据/日志"分离或提供拆分视图 | [#10377](https://github.com/AstrBotDevs/AstrBot/issues/10377) | **中等但建议提前**。UI 回归型诉求，已悬挂近 8 周，且作者提到"若不推荐可直接 close"，需要维护者明确表态 |
| 测试体系精简与 CI 路径过滤 | [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) | **进行中**。#11455 已完成策略文档（part 1），路径过滤与用例瘦身尚未见 PR |
| 启动期重型可选依赖懒加载 / 导入门禁 | [#11370](https://github.com/AstrBotDevs/AstrBot/issues/11370) | **部分落地**。#11496 已解决 provider entities 一处；#11497/#11498 消除了额外常驻线程与重复解析；统一的"导入门禁"机制仍未建立 |
| AI 自主调用工具与主动行为 | [#11139](https://github.com/AstrBotDevs/AstrBot/issues/11139) | **低（已关闭）**。诉求偏产品哲学（"自主唤醒做自己的事"），与当前显式工具调用模型差异较大，短期难有对应 PR |

**路线图信号**：今日合并批次与 Open PR（#11490 SDK 插件桥、#11491 版本切换前强制备份与破坏性变更提醒、#11352 Dashboard 用 stream-diffs 替换 Monaco）共同指向三条主线——**插件运行隔离化、版本升级安全化、Dashboard 编辑器轻量化**。

---

## 7. 用户反馈摘要

- **调试工作流被打断（不满）**：#10377 作者描述"常在配置文件修改后需要进入日志查看，需要点击多步"，说明新版 UI 的信息架构对**高频调参用户**不够友好；此类用户是 AstrBot 的核心贡献与反馈群体。
- **权限语义不一致引发不信任（不满）**：#11479 的表述非常具体——UI 上写明"Filesystem tools are limited to the current user session's workspace"，但 MCP/插件工具实际不受限。**配置项承诺与实际行为不符**，比单纯的功能缺失更伤信任。
- **模型参数"看起来生效其实没生效"（困惑）**：#11175 作者坦言"我写这个 issue 时就以为 AstrBot 默认 Temperature=0.6，看了代码才发现不改就不发送该字段"。这是**默认值展示语义**问题，容易反复引发同类提问。
- **插件更新的信息焦虑（明确诉求）**：#11337 / #11444 提出"想在点更新前就知道改了什么、有无破坏性变更"，并给出可落地方案（拉取 `CHANGELOG.md`，没有则回退到提交记录）。该诉求已获产品侧响应，用户满意度预计回升。
- **对主动性的期待（期望偏高）**：#11139 希望 AI 能自主规划、写日记、设小目标。虽被关闭，但反映出部分用户把 AstrBot 当作"长期陪伴型 Agent"而非"命令式机器人"，可作为长期产品方向参考。
- **平台适配满意度**：#9299（QQ 群聊首字丢失）关闭，QQ 官方机器人用户的核心体验问题得到解决；但该 issue 从 7 月挂到 11 月，**长尾平台 Bug 的响应周期**仍是口碑风险点。

---

## 8. 待处理积压（提醒维护者关注）

| 条目 | 类型 | 悬挂时长 | 备注 |
|---|---|---|---|
| [#10377](https://github.com/AstrBotDevs/AstrBot/issues/10377) 拆分数据和日志 | enhancement | **约 57 天**（2026-10-04 起） | 今日仍有更新，是**最久的活跃 Issue**；作者已表态"不推荐可直接 close"，需给出明确结论而非继续悬挂 |
| [#11370](https://github.com/AstrBotDevs/AstrBot/issues/11370) 启动期重型依赖懒加载 | enhancement | 5 天 | 技术论证充分（Memray 火焰图 + 62.6% 占比数据），今日被 #11496 部分消化，建议在其中回复进展并拆分可执行子任务 |
| [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) 测试体系 RFC | RFC / open-for-contribution | 2 天 | 已有 #11455 落地 part 1，建议在 Issue 内维护任务清单，避免贡献者重复劳动 |
| [#11055](https://github.com/AstrBotDevs/AstrBot/pull/11055) 说话人网络策略移出共享 system prompt | PR | **22 天**（2026-11-08 起） | 涉及 provider 前缀缓存命中率，属性能敏感改动，需给出评审结论 |
| [#11248](https://github.com/AstrBotDevs/AstrBot/pull/11248) Anthropic 工具调用 ID 截断至 64 字符 | PR | 11 天 | 修复跨 provider 迁移后历史回放失败的明确 Bug，建议优先合并 |
| [#11352](https://github.com/AstrBotDevs/AstrBot/pull/11352) Monaco → stream-diffs（draft） | PR | 6 天 | 因上游 `@pierre/diffs` 1.7.2 的 Markdown 实时编辑样式缺陷而阻塞，属**外部依赖阻塞**，建议标注 blocked 并跟踪上游 |
| [#11175](https://github.com/AstrBotDevs/AstrBot/issues/11175) 采样参数生效状态区分 | enhancement | 14 天 | 仅 1 条评论，低成本高收益，适合作为新人首个 PR |

---

### 健康度小结

| 指标 | 数值 | 评价 |
|---|---|---|
| Issue 关闭率（24h） | 7 / 17 = 41.2% | 良好，进出基本平衡 |
| PR 处理率（24h） | 21 / 44 = 47.7% | 良好，但**待合并 23 条**已接近合并量，评审带宽是当前瓶颈 |
| 新增版本 | 0 | 正常（处于迭代积累期） |
| 安全/权限类缺陷响应 | 当日提出 → 当日出 PR（#11479 → #11494） | 优秀 |
| 长尾 Issue 悬挂 | #10377 约 57 天 | **需改进**，建议设置 stale 提醒机制 |

**总体判断**：项目处于**高强度、方向明确的优化期**——性能与启动开销被系统性削减，插件生态体验快速收敛，权限缺陷响应及时。主要风险不在开发速度，而在**评审吞吐（23 条待合并）**与**少数长期悬挂 Issue 的决策滞后**。建议维护者本周优先消化 #11248、#11055 两条已成熟的功能性修复，并对 #10377 给出明确的 accept / close 结论。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报
**日期：2026-11-30** ｜ 数据源：GitHub Discussions（仓库未启用 Issues / Pull Requests）｜ 统计窗口：2026-11-29 → 2026-11-30

---

## 1. 今日速览

1. 社区活跃度处于**高位**：过去 24 小时 Discussions 更新 **96 条**（约 4 条/小时），15 条高互动帖覆盖插件分享、缺陷报告与架构级需求三类议题。
2. **交付节奏与讨论热度明显背离**：窗口内 **新版本 0 个**，最新 Releases 为空，社区反馈的缺陷（含 4 例内存/会话持久化问题、1 组安全边界问题）暂无 Release 承载修复。
3. 插件生态仍是社区自发扩展的主要方向：凭据保险库 `dsh-vault`（#1457，255 评论）持续 3.5 个月高热，设计工作台、WSL 沙箱、工程自治控制面等新插件在窗口内均有更新。
4. **稳定性风险集中爆发在 `0.2.2-rc.5`**：长会话堆溢出崩溃、会话日志重解码导致 OOM、压缩逻辑破坏会话格式三条独立报告指向同一版本线，rc 分支的会话层健壮性需优先处理。
5. 综合评估：**社区健康度高（贡献意愿强、报告质量高），交付健康度偏低（零发版、关键缺陷无闭环）**，整体风险等级：**中等偏高**。

---

## 2. 版本发布

**窗口内无新版本发布（0 个）**，Latest Releases 为空，因此本次日报无版本更新内容、破坏性变更或迁移注意事项可供说明。当前社区反馈中出现的在野版本为 `0.2.2-rc.5`（build `3f85d888`）、`0.2.2-rc.3`、`0.2.3-alpha.2`（Desktop）及 `dsh-session-persistence-jsonl@0.2.2-rc.1`。

---

## 3. 项目进展

**说明：该仓库未启用 PR，代码合并经 Releases 落地，Releases changelog 即合并摘要。本统计窗口内 Releases 数量为 0，故无新增合并摘要可供引用——此结论基于「无发版」这一事实，而非基于 PR 计数为 0。**

可观测到的推进信号来自社区侧而非主干：

| 方向 | 进展信号 | 性质 |
|---|---|---|
| 插件生态（凭据安全） | [#1457 dsh-vault](https://github.com/deepseek-ai/deepseek-harness/discussions/1457) 持续迭代，基于 `node:crypto` 实现零外部依赖加密、TOTP 生成与设置页 UI | 第三方插件 |
| 插件生态（设计协作） | [#10615 dsh-design-studio](https://github.com/deepseek-ai/deepseek-harness/discussions/10615) 已具备画布标注、平台规范校验（小程序胶囊/安全区、桌面窗口按钮）、设计市场 | 第三方插件 |
| 插件生态（沙箱隔离） | [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) / [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) `dsh-plugin-wsl-env` 通过 `ctx.shell` + `ctx.fs` seam provider 将沙箱下沉至 WSL 内核，附六发行版兼容矩阵 | 第三方插件 |
| 插件生态（流程控制） | [#14530 dsh-berrycode v0.1.1](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) 进程内自治控制面（T0–T3 分级、SQLite FSM、R1–R4 防火墙） | 第三方插件 |

**结论**：主干向前推进量在本窗口内**不可测量（0 发版）**；生态侧处于扩张状态，但四项均为外部插件，不构成产品缺陷收敛。

---

## 4. 社区热点

### 4.1 [#1457 dsh-vault — 加密凭据保险库插件](https://github.com/deepseek-ai/deepseek-harness/discussions/1457) ｜ 255 评论
窗口内讨论量断层第一（创建于 2026-08-14，跨 108 天，约 2.4 评论/天，热度长期不衰减）。诉求已从"要不要做"转向"边界怎么定"：加密凭据（密码、TOTP、SSH、OAuth token）交由模型工具访问，实质上把 **Agent 权限模型**推到台前——工具可见范围、密钥解锁时机、设置页的本地信任域，都是社区在长贴中反复拉锯的点。

### 4.2 [#10615 dsh-design-studio — 设计工作台](https://github.com/deepseek-ai/deepseek-harness/discussions/10615) ｜ 18 评论
「模型产出一屏屏摆在画布上、点元素即改」的交互被验证为高频场景，且已覆盖小程序/桌面端平台规范。属于**可视化反馈闭环**类需求，代表用户不再满足于纯文本 diff。

### 4.3 [#11251 dsh-plugin-wsl-env](https://github.com/deepseek-ai/deepseek-harness/discussions/11251)（9 评论）+ [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644)（4 评论）
同一插件的两个讨论帖并存，暴露 **Discussions 分类治理缺位**：重复帖分散了讨论与反馈，建议合并或加索引。

### 4.4 [#8735 官方 Linux 桌面支持](https://github.com/deepseek-ai/deepseek-harness/discussions/8735) ｜ 7 评论
用户引用社区 Linux 构建 #8411 主动提出承担 x64 构建（CI job + AppImage/.deb），并直接质疑 `CONTRIBUTING.md` 中"暂不接受外部 PR"的政策是否仍然有效。**这是一条低成本、高意愿的外部贡献线索**，无回应即等于流失。

### 4.5 [#14494 认证流程体验](https://github.com/deepseek-ai/deepseek-harness/discussions/14494) ｜ 4 评论
情绪强烈但指向具体：`dsh web` 经 nssm 常驻后，访问 `127.0.0.1:3080` 得到 `authentication required; reopen the URL printed by dsh web`，而该 URL 只在启动时打印、token 每日轮换，形成「锁在屋里的钥匙」死锁。关联 #5162。属**可快速修复的体验缺陷**，长期未解决正在消耗用户耐心。

---

## 5. Bug 与稳定性

按严重度排序。**仓库无 PR 机制，所有条目均无 fix PR 可关联；修复只能经 Release 落地，而窗口内发版为 0，故全部处于未闭环状态。**

| # | 严重度 | 问题 | 版本 | 状态 |
|---|---|---|---|---|
| [#14320](https://github.com/deepseek-ai/deepseek-harness/discussions/14320) | 🔴 严重 | `dsh-session-persistence-jsonl` 每次访问都重新读取并解码整份 zstd 日志，长生命周期会话堆 OOM（报告者自评 critical） | 0.2.2-rc.1 | 无 fix（5 评论） |
| [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) | 🔴 严重 | 长会话约 2 小时后 host 进程 SIGABRT / exit 134，`MarkCompactCollector: young object promotion failed`；物理内存 47.6 GB、崩溃时 free 17.7 GB，排除系统内存不足 | 0.2.2-rc.5 | 无 fix（6 评论） |
| [#14517](https://github.com/deepseek-ai/deepseek-harness/discussions/14517) | 🔴 严重（安全） | 四处安全边界失效：Claude Code hook 桥接从未加载（启动即 fail-open）；MCP 工具忽略只读模式；SDK 审批请求缺失待批准命令内容；文件写入存在符号链接竞争 | 0.2.2-rc.5（npm latest） | 无 fix（3 评论）；报告者指出仓库无安全联系渠道，只能发 Discussions |
| [#14472](https://github.com/deepseek-ai/deepseek-harness/discussions/14472) | 🟠 高 | `dsh-compaction-basic` 偶发把受保护系统头（surface 节点 0）纳入压缩范围；替换在运行时正确失败，但已追加的 `compaction/summary` 行永久写入 durable log，下次重载经 `session-format-v3-to-v4` 校验时报 `SessionFormatError`，历史无法加载且会反复复发 | 0.2.2 线 | 无 fix（4 评论） |
| [#13524](https://github.com/deepseek-ai/deepseek-harness/discussions/13524) | 🟠 高 | 切换到上下文窗口更小的模型时，压缩摘要仍向"已不可用的前一个模型"请求，并丢失用户输入 | 0.2.2-rc.3 | 无 fix（5 评论） |
| [#14553](https://github.com/deepseek-ai/deepseek-harness/discussions/14553) | 🟠 高 | 升级至 0.2.2-rc.5 后启动报错，附 crash log | 0.2.2-rc.5 | 无 fix（3 评论，11-30 仍在更新） |
| [#14226](https://github.com/deepseek-ai/deepseek-harness/discussions/14226) | 🟡 中 | Windows 桌面端 Computer Use 不可用：`dsh-cua-windows.exe` 未随桌面构建、npm 包与 Release 资产分发，且无独立 ZIP | Desktop 0.2.3-alpha.2 | 无 fix（3 评论） |

**模式识别**：#14320、#14512、#14472、#13524 四条问题共同指向**会话持久化 + 压缩子系统的内存与一致性设计**——zstd 全量重解码、压缩范围选择、跨模型压缩上下文，构成一条清晰的缺陷聚类。这是当前阻碍长时间会话（真实主力使用场景）的**单项最大风险**。

---

## 6. 功能请求与路线图信号

| 需求 | 讨论 | 纳入可能性判断 |
|---|---|---|
| **客户端/服务端分离，Windows 客户端直连局域网 Linux 上的 dsh 服务** | [#12110](https://github.com/deepseek-ai/deepseek-harness/discussions/12110) | 架构级改造（对标 opencode 的 remote server + 凭据配置）。诉求真实且典型（Linux 开发机常驻、Windows 只作前端），但成本高，短期更可能以插件形式出现 |
| **官方 Linux 桌面支持（x64 / AppImage / .deb）** | [#8735](https://github.com/deepseek-ai/deepseek-harness/discussions/8735) | 已有社区构建（#8411）+ 用户主动提供 CI 方案，属"意愿就绪、只差批准"。若外部贡献政策松动，**最可能被纳入** |
| **本地回环访问的认证流程简化 / token 恢复通道** | [#14494](https://github.com/deepseek-ai/deepseek-harness/discussions/14494)（关联 #5162） | 改动面小、痛点明确、反复被提。**建议优先纳入下一个 rc** |
| **Windows CUA helper 打包补齐** | [#14226](https://github.com/deepseek-ai/deepseek-harness/discussions/14226) | 属构建/分发配置缺陷而非新功能，修复成本低，**预期在下一 alpha/rc 修复** |
| **凭据保险库与沙箱 seam 的官方抽象** | [#1457](https://github.com/deepseek-ai/deepseek-harness/discussions/1457)、[#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) | 两个高价值插件分别扩展了 `ctx` 的凭据与 shell/fs 能力，暗示官方 seam / 权限模型需要标准化，否则生态将碎片化 |
| **设计反馈闭环（预览即编辑）** | [#10615](https://github.com/deepseek-ai/deepseek-harness/discussions/10615) | 插件已自给自足，官方吸纳优先级较低 |

---

## 7. 用户反馈摘要

**真实痛点（按出现频次）**
- **长会话不可靠**：多位用户描述了"连续使用约 2 小时即崩溃"（#14512）、"历史记录无法加载且反复复发"（#14472）——这是把 DSH 当主力工具而非玩具的直接后果，杀伤力最大。
- **本地部署的认证摩擦**：常驻服务（nssm）+ 每日轮换 token + 只在启动时打印 URL = 每次重启都要人工挖日志（#14494）。用户明确感到"被当成不可信方"，情绪化表达背后是合理的可用性缺口。
- **分发不完整**：Windows 桌面版功能宣称与交付物不一致（#14226），npm 包与 Release 资产三处缺同一文件。
- **流程治理**：用户在 #14517 中明确写道"仓库没有 issue tracker 也没有安全联系方式，所以只能发在这里"。这是**结构性反馈**——安全报告缺乏私密通道，会抑制负责任的披露。

**使用场景画像**
- Linux 开发机/NAS 常驻 + Windows 前端的混合拓扑（#12110、#11251）
- 长时间开发会话（2 小时以上）为主要工作形态（#14512、#14320）
- 多模型切换（大窗口 → 小窗口）为常规操作（#13524）
- 设计/前端产出需要可视化校对（#10615）

**满意度**
- 正面：插件扩展点（seam provider、模型工具）被认为足够灵活，社区能自行补齐 WSL、设计、凭据、流程自治等能力，[#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) 等插件作者投入度很高。
- 负面：核心会话层的稳定性与本地部署体验，是当前不满的主要来源。

---

## 8. 待处理积压

**提醒维护者关注以下长期未闭环项：**

| 项 | 搁置时长 | 为何重要 |
|---|---|---|
| [#1457 dsh-vault](https://github.com/deepseek-ai/deepseek-harness/discussions/1457) | 创建 2026-08-14，**已 108 天**，255 评论仍 OPEN | 全仓最高互动帖。涉及凭据托管的信任模型，长期无官方表态会让生态在权限边界上各自为政 |
| [#8735 官方 Linux 桌面支持](https://github.com/deepseek-ai/deepseek-harness/discussions/8735) | 创建 2026-10-03，**已 58 天** | 用户主动提出承担 CI/打包工作，并等待"外部 PR 政策是否变更"的答复。沉默即流失贡献者 |
| [#14494 认证流程](https://github.com/deepseek-ai/deepseek-harness/discussions/14494)（关联 #5162） | 关联帖 #5162 更早，问题跨版本复发 | 低成本高收益修复，却已横跨多个 rc |
| [#14320](https://github.com/deepseek-ai/deepseek-harness/discussions/14320) / [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) 会话 OOM | 5–6 天，无回应迹象 | 严重度最高且相互印证，建议合并为单一 issue 统一排查 |
| [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) / [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) 重复帖 | 并存 | 建议合并讨论，减少反馈分散 |
| [#14517 安全边界失效](https://github.com/deepseek-ai/deepseek-harness/discussions/14517) | 1 天，但**缺私密通道** | 建议补充 SECURITY.md 与私密披露路径，避免后续安全报告继续公开化 |

---

## 附：健康度评估

| 维度 | 评分 | 依据 |
|---|---|---|
| 社区活跃度 | ⭐⭐⭐⭐⭐ | 24h 内 96 条更新；15 条高互动帖；插件作者持续交付新版本 |
| 反馈质量 | ⭐⭐⭐⭐⭐ | 报告普遍含版本号、build、环境、复现路径与日志（#14320、#14512、#14472 质量尤高） |
| 交付节奏 | ⭐⭐ | 窗口内 0 发版；多条高危缺陷无 Release 承载修复 |
| 稳定性 | ⭐⭐ | 会话/压缩子系统 4 条关联缺陷；1 组安全边界失效 |
| 治理完备度 | ⭐⭐ | 无 Issues、无 PR、缺安全披露通道；重复讨论帖未合并；外部贡献政策待澄清 |

**给维护者的三条优先建议**
1. **以 `0.2.2` 正式版为目标，优先收口会话持久化与压缩链路**（#14320 / #14512 / #14472 / #13524），这四项是同一子系统的不同切面，一并修复的边际成本远低于分次修。
2. **补一个 rc 级小版本**，解决 #14553 启动崩溃、#14226 打包缺失、#14494 认证死锁——均为低改动、高感知的项。
3. **明确外部贡献与安全披露政策**（回应 #8735、增设 SECURITY.md），把当前高意愿的社区能量转化为可控输入。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*