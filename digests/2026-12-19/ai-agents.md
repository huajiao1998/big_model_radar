# OpenClaw 生态日报 2026-12-19

> Issues: 452 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-19 00:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

⚠️ 摘要生成失败。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告
**数据窗口：2026-12-19。说明：OpenClaw、QwenPaw、AstrBot、DeepSeek Harness 摘要生成失败，本报告不对其做数据推断；相关对比标注为“数据不可得”。**

---

## 1. 生态全景

今日生态呈现明显分层：**hermes-agent 处于超高活跃、强发布吞吐阶段**，但 Issues/PR 积压显著；**Zeroclaw 处于中高活跃的快速迭代与质量巩固并行阶段**，修复闭环有效但评审吞吐不足；**PicoClaw 活跃度低，处于维护/收尾状态**。技术演进主线集中在**安全最小权限、运行时模块化、插件 SDK、跨端可靠性、cron/Kanban 自动化交付语义**。同时，社区对“Agent 声称已验证/已送达但实际不成立”的信任类缺陷愈发敏感，可靠性正从“不崩溃”扩展到“结论可信、交付可达”。整体看，生态竞争点正从功能覆盖转向**安全边界、长期运行稳定性、跨端一致性与工程可维护性**。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 健康度评估 |
|---|---:|---:|---|---|
| **Zeroclaw** | 15 条：新开/活跃 8，关闭 7 | 50 条：待合并 47，已合并/关闭 3 | 无 | **开发活跃，评审积压明显**。Issue 关闭率约 47%，但 PR 待合并占比约 94%，评审是主要瓶颈。 |
| **PicoClaw** | 0 | 仅 1 条关闭记录（PR #1546） | 0 | **低活跃维护/收尾**。无新增 Bug/功能请求，社区反馈样本缺失；长期 PR 清理为主。 |
| **hermes-agent** | 500 条：新开/活跃 424，关闭 76 | 500 条：待合并 356，已合并/关闭 144 | v1.0.7 稳定补丁版；另有 canary 桌面构建 | **超高活跃、高吞吐、高积压**。发布与合并能力强，但 356 条待合并 PR、424 条活跃 Issue 带来审查与分诊压力。 |
| **OpenClaw** | 数据不可得（摘要失败） | 数据不可得 | 数据不可得 | 无法评估；作为“核心参照”但今日无定量证据。 |
| **QwenPaw** | 数据不可得 | 数据不可得 | 数据不可得 | 无法评估。 |
| **AstrBot** | 数据不可得 | 数据不可得 | 数据不可得 | 无法评估。 |
| **DeepSeek Harness** | 数据不可得 | 数据不可得 | 数据不可得 | 无法评估。 |

**横向判断：**  
- **规模与吞吐**：hermes-agent 远高于本次有数据的其他项目，Issues/PR 均达 500 条量级；Zeroclaw 为 50 条 PR、15 条 Issue 的中高活跃；PicoClaw 接近静默维护。  
- **积压结构**：Zeroclaw 的 PR 待合并占比约 94%，hermes-agent 约 71%；两者共同暴露“贡献供给高于评审吞吐”的结构性问题。  
- **发布节奏**：hermes-agent 有稳定版与 canary 双通道；Zeroclaw、PicoClaw 今日无 Release。

---

## 3. OpenClaw 在生态中的定位

**结论先行：本次材料无法对 OpenClaw 的优势、技术路线差异和社区规模做可靠定量对比，因为其摘要生成失败。** 只能在生态角色上做有限判断：

- **生态角色**：OpenClaw 被列为“核心参照”，说明其在本次对比中承担基准项目角色；但今日无 Issues、PR、Release、社区讨论数据，不能证明其活跃度或社区规模领先。
- **与 Zeroclaw 的可见差异**：Zeroclaw 今日明确呈现 Rust 运行时拆分、cron 抽离、OIDC/DPoP、工具调用者身份、渠道可靠性等方向；OpenClaw 是否采用类似路线，本次数据不可得。
- **与 hermes-agent 的可见差异**：hermes-agent 明确走多端覆盖（桌面、CLI、Docker、Cloud、Microsoft Store、移动端）、插件 SDK、cron/Kanban 自动化与多模型兼容；OpenClaw 是否具备同等跨端与插件生态，无法从摘要判断。
- **社区规模对比**：仅有 hermes-agent（500/500）和 Zeroclaw（15/50）可量化，OpenClaw 无数据。**不能基于“核心参照”推断其社区规模更大或更小。**
- **建议**：若需评估 OpenClaw 定位，应补充其 Issues/PR/Release 数据、贡献者数、下载/部署指标及路线图；否则应将其视为“基准标签”，而非已证实的领先者。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求/信号 |
|---|---|---|
| **安全与最小权限** | Zeroclaw、hermes-agent | Zeroclaw：WebUI 凭证只写不可读、scoped secret references、工具调用者身份、OIDC 设备刷新、DPoP/OAuth；hermes-agent：托管应用工具权限说明、安全文档被扫描误判、邮件认证信任边界。 |
| **运行时模块化与插件生态** | Zeroclaw、hermes-agent | Zeroclaw：`zeroclaw-runtime` 拆分为更小 crate、cron 调度抽离；hermes-agent：typed Python plugin SDK、插件注册代码路径、出站消息 hook。 |
| **长期运行性能与资源治理** | Zeroclaw、hermes-agent | Zeroclaw：zerocode 150%–160% CPU 自旋、超时后并行 delegate 未取消；hermes-agent：gateway 重读全量 session history、多 profile GIL 饥饿、Dashboard 内存泄漏、browser daemon 残留。 |
| **自动化交付语义** | Zeroclaw、hermes-agent | Zeroclaw：提醒无投递目标却宣称可达、cron 前置条件；hermes-agent：cron 空 session、Kanban 生命周期、cron job ID 可观测性。 |
| **渠道/消息可靠性** | Zeroclaw、hermes-agent | Zeroclaw：Signal 文件与附言拆分、审批回调校验；hermes-agent：Slack 线程 `!skill` 解析、Google Chat 身份、Android 语音 STT、移动端 i18n。 |
| **数据一致性与“成功”语义** | Zeroclaw | memory RPC `session_id` 规范化、并发写入突破配额；写入返回成功但重开后查不到，影响信任。 |
| **桌面/移动 UX 对等** | Zeroclaw、hermes-agent | Zeroclaw：zerocode TUI 性能、WebUI 凭证管理；hermes-agent：Enter 换行/Ctrl+Enter 发送、桌面重设计回归、移动端功能缺口。 |
| **本地模型兼容** | hermes-agent | Ollama 本地模型被静默限制 4096 context，导致截断与乱码重试。 |

**共性判断：** 多项目已从“能否调用工具”进入“**权限是否最小、交付是否可达、失败是否可观测、长期运行是否稳定**”的工程化阶段。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户/场景 | 技术架构信号 |
|---|---|---|---|
| **Zeroclaw** | 自托管 Agent 运行时、渠道接入、内存/RPC、cron、安全认证、TUI/WebUI | 偏开发者与自托管用户；强调模块化、安全边界与渠道可靠性 | Rust 生态明显：`zeroclaw-runtime`、`zeroclaw-cron`、zerocode TUI、SQLite/Postgres/Qdrant 后端、OIDC/DPoP。 |
| **hermes-agent** | 多端个人 Agent：桌面、CLI、Docker、Cloud、Microsoft Store、移动端；插件、cron/Kanban、模型兼容 | 更广的个人用户与团队自动化场景；强调跨端体验、插件生态与自动化工作流 | Python 插件 SDK、gateway/session 架构、多 profile、Kanban/cron、MCP/ACP、OpenAI 兼容端点。 |
| **PicoClaw** | 维护性修复整合，具体功能侧重本次数据不足 | 数据不足；从活跃度看更偏轻量/维护状态 | 未见架构级动态；仅见长期 PR 关闭。 |
| **OpenClaw** | 本次数据不可得 | 数据不可得 | 数据不可得；仅知为“核心参照”。 |
| **QwenPaw / AstrBot / DeepSeek Harness** | 数据不可得 | 数据不可得 | 数据不可得。 |

**关键差异：**  
- **Zeroclaw 更像“可自托管的 Agent 基础设施”**：runtime 拆分、cron 抽离、认证安全、内存一致性，工程底层导向强。  
- **hermes-agent 更像“多端个人 Agent 产品平台”**：桌面/移动/Cloud/Store 全渠道、插件 SDK、Kanban/cron 自动化，产品化与生态导向强。  
- **PicoClaw 当前处于维护收尾**，不宜与高活跃项目直接比较功能迭代速度。  
- **OpenClaw 的定位需补数据**；在本次材料中只能作为参照项，不能得出“技术路线更优/社区更大”的结论。

---

## 6. 社区热度与成熟度

**第一层：超高活跃、快速迭代但积压偏高——hermes-agent**  
- 数据：Issues 500、PR 500、144 个 PR 合并/关闭、v1.0.7 汇总 148 个 PR。  
- 特征：发布吞吐强、跨端覆盖广，但 356 个待合并 PR 和 424 个活跃 Issue 表明审查与分诊压力大。  
- 阶段：**快速迭代 + 发布吞吐驱动**，同时开始承担稳定性与回归治理。

**第二层：中高活跃、质量巩固与架构演进并行——Zeroclaw**  
- 数据：Issues 15、PR 50、3 个 PR 合并/关闭；Issue 关闭率约 47%。  
- 特征：S2 修复闭环较好，但 PR 待合并占比约 94%。  
- 阶段：**快速迭代中的质量巩固期**；评审吞吐是成熟度瓶颈。

**第三层：低活跃维护/收尾——PicoClaw**  
- 数据：Issues 0、Release 0、仅 1 条长期 PR 关闭。  
- 特征：无新增反馈样本，维护性清理为主。  
- 阶段：**低活跃维护期**，社区热度和迭代速度均较低。

**数据不可得层：OpenClaw、QwenPaw、AstrBot、DeepSeek Harness**  
- 无法判断活跃度分层；需补采后才能放入成熟度矩阵。

---

## 7. 值得关注的趋势信号

1. **“Agent 可信度”成为独立质量维度。**  
   Zeroclaw #13494（脚本损坏却称验证通过）、#13493（无投递目标却称提醒会送达）说明用户不再只关心崩溃，而关心 Agent 的**结论真实性与交付承诺**。开发者应加入交接前复验、投递目标强校验、失败显式降级。

2. **安全从“认证能力”转向“最小权限契约”。**  
   Zeroclaw 的只写凭证、scoped secret、工具调用者身份，以及 hermes-agent 的工具权限说明，均指向**工具/密钥/身份的细粒度授权**。插件 SDK 若不同步权限模型，会放大供应链与越权风险。

3. **长期运行性能是自托管 Agent 的硬门槛。**  
   gateway 全量 session 重读、多 profile GIL 饥饿、zerocode CPU 自旋、Dashboard 内存泄漏等，均出现在“长期运行、多会话、多项目”场景。性能基准应覆盖**会话规模增长、并发 cron、桌面长时间挂起**。

4. **自动化交付需要可观测语义。**  
   cron/Kanban 的空 session、无投递目标、bot-chat 渲染为用户消息、job ID 不可见，说明自动化不能只“跑起来”，还要能回答：**是否执行、投递给谁、失败在哪、是否重复**。

5. **评审吞吐正在成为生态健康度瓶颈。**  
   Zeroclaw 待合并 PR 占比约 94%，hermes-agent 待合并 356 条。对开发者而言，**小 PR 拆分、明确风险标签、自动化 CI/回归、维护者轮值**比继续增加贡献供给更关键。

6. **跨端对等与渠道消息合并不是边缘需求。**  
   移动端 i18n、语音 STT、桌面输入快捷键、Signal 附件合并、Slack 线程命令解析，均直接影响日常使用。个人 Agent 的竞争力将越来越取决于**渠道细节与跨端一致性**。

**对 AI 智能体开发者的参考：** 优先建设可观测性、幂等/取消机制、原子配额、投递目标校验、权限最小化与插件沙箱；在路线图上，把“可靠性/信任”与“功能覆盖”并列，而非作为后期补丁。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-19）

## 1. 今日速览

2026-12-19，Zeroclaw 过去 24 小时维持高开发活跃度：Issues 更新 15 条（新开/活跃 8 条、关闭 7 条），PR 更新 50 条（待合并 47 条、已合并/关闭 3 条），无新版本发布。Issue 关闭率约 47%，说明问题闭环和 triage 推进有效；但 PR 待合并占比约 94%，评审与合并仍是当前主要瓶颈。今日可见的合并/关闭 PR 集中在 zerocode CPU 自旋修复和 memory RPC `session_id` 规范化，直接对应两条 S2 Issue 的关闭。架构与安全方向仍在推进：runtime/cron 拆分、OIDC 设备刷新、工具调用者身份、DPoP/OAuth 等均有在途 PR。新增两条用户信任类问题（交接验证误报、定时提醒无投递目标却宣称可达），虽未标严重级别，但直接影响用户对 Agent 可靠性的感知，建议优先回应。

---

## 2. 项目进展

### 今日已合并/关闭的重要 PR

- [PR #13489](https://github.com/zeroclaw-labs/zeroclaw/pull/13489) **[CLOSED] fix(zerocode): stop stale path-link checks from forcing redraws**  
  修复 zerocode `ExistsProbe::lookup` 中路径探测线程饥饿导致的重绘问题：仅当路径没有缓存答案时才标记 `starved`，避免过期 path-link 检查持续触发重绘。该 PR 对应 [Issue #13486](https://github.com/zeroclaw-labs/zeroclaw/issues/13486) 的 zerocode 持续 150%–160% CPU 自旋问题，该 Issue 已于今日关闭。

- [PR #13483](https://github.com/zeroclaw-labs/zeroclaw/pull/13483) **[CLOSED] fix(memory): sanitize client session_id in memory RPC handlers**  
  修复 `memory/store`、`memory/list`、`memory/search` 将客户端传入的 `session_id` 原样传给后端的问题。此前 sqlite、postgres、qdrant 等后端会规范化存储值，导致带点号的 `session_id`（如 `project.1`）在 SQLite 重开后查不到。该 PR 对应 [Issue #13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) 的关闭。

- 数据概览显示今日共有 3 条 PR 合并/关闭，但本次展示的 Top20 PR 中仅可见上述 2 条 CLOSED，第三条未具名展示。

### Issue 闭环情况

今日共关闭 7 条 Issue，其中包含多条 S2/S3 稳定性问题：

- [Issue #13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) **[CLOSED] S2：Parallel delegate workers continue running after channel turn timeout**  
  渠道轮次超时后，orchestrator 丢弃 tool-loop future 但未取消 cancellation token，导致并行 delegate 继续发起 provider 请求。已关闭；本次 Top20 PR 中未见明确关联 fix PR。
- [Issue #13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) **[CLOSED] S2：Concurrent memory stores can exceed max_entries_per_category / namespace**  
  内存配额检查与写入分离，并发写入可同时通过检查并超额。已关闭；本次展示数据未见明确关联 fix PR。
- [Issue #13486](https://github.com/zeroclaw-labs/zeroclaw/issues/13486) **[CLOSED] S2：zerocode 0.9.1 sustained ~150% CPU from transcript path-link probing**  
  由 [PR #13489](https://github.com/zeroclaw-labs/zeroclaw/pull/13489) 修复。
- [Issue #13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) **[CLOSED] S2：Memory stored over RPC with dotted session_id is not found after SQLite reopens**  
  由 [PR #13483](https://github.com/zeroclaw-labs/zeroclaw/pull/13483) 修复。
- [Issue #12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) **[CLOSED] S3：Live Logs stays empty after a failed first page until manual refresh**  
  Web dashboard 首屏 `/api/logs` 失败后不再重试。已关闭；本次展示数据未见明确关联 fix PR。
- [Issue #13314](https://github.com/zeroclaw-labs/zeroclaw/issues/13314) **[CLOSED] 清理未调用的 `load_skills_with_open_skills_settings` wrapper**  
  属于 runtime 清理项。
- [Issue #10665](https://github.com/zeroclaw-labs/zeroclaw/issues/10665) **[CLOSED] ZeroCode 每 pane session 上限可配置**  
  此前处于 parking-lot，现关闭。

### 在途的重要推进

虽然未合并，但以下在途 PR 显示项目正在向模块化、安全和渠道可靠性推进：

- [PR #13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488) `refactor(cron): extract scheduler and add precondition gates`：将 cron 调度、存储、工具和插件 outbox 迁入 `zeroclaw-cron`，与 [Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 的 runtime 拆分方向一致。
- [PR #13484](https://github.com/zeroclaw-labs/zeroclaw/pull/13484) `feat(oidc): add per-provider device_refresh opt-in`：为 ADR-017 的 daemon-held OIDC refresh grants 增加 per-provider opt-in，对应 [Issue #12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)。
- [PR #13485](https://github.com/zeroclaw-labs/zeroclaw/pull/13485) `feat(plugins): expose effective tool caller identity`：在工具执行上下文中传递有效 agent alias，避免继承工具混淆注册 owner 与执行 agent。
- [PR #13480](https://github.com/zeroclaw-labs/zeroclaw/pull/13480) `feat(auth): add RFC 9449 DPoP and Gemini personal OAuth`：引入 DPoP ES256、JWK thumbprint、proof JWT 等能力，属于安全/认证增强。

**整体判断**：项目今日在稳定性修复上取得明确进展，2 条可见 fix PR 直接关闭 2 条 S2 Issue；同时架构拆分、OIDC、工具身份、认证安全等方向均有在途工作。但 47 条待合并 PR 表明开发供给远高于评审吞吐，项目健康度呈现“开发活跃、评审积压”的结构性特征。

---

## 3. 社区热点

> PR 侧本次数据未提供有效评论数，以下按 Issue 评论数、👍 数以及 PR 的规模/风险/评审标签综合筛选。

### Issue 讨论热度

| 条目 | 热度 | 核心诉求 |
|---|---:|---|
| [Issue #12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) `[Feature]: Write-only WebUI credential management and scoped secret references` | 8 评论 | WebUI 凭证应只写不可读，并支持 scoped secret references；背后是密钥最小暴露、工具权限 UI 与服务端强制执行契约。该 Issue 的开发依赖图提到 secret backend/catalog、scoped credential grants、tool-permissions UI 是共享基础，更广泛 catalog 仍在等待 RFC 投票。 |
| [Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) `[Tracker]: Split zeroclaw-runtime into smaller crates` | 7 评论，1 👍 | 将 `crates/zeroclaw-runtime` 拆分为更小 crate，明确模块归属、PR 顺序和负责人。反映维护者对 runtime 耦合和长期可维护性的关注。 |
| [Issue #11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) `[Feature]: Merge split inbound messages reliably` | 5 评论 | 部分渠道会把一次用户动作拆成多条入站消息，例如 Signal 转发文件与附言分成两条；全局 debounce 默认关闭、仅按到达时间判断、且只保留第一条消息附件。用户希望按渠道可靠合并并保留附件。 |
| [Issue #12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) `Track retirement of the Python SSH task helper after native broker parity` | 4 评论 | 在原生 Rust broker 达到 parity 后退役 Python SSH task helper。该 Issue 还暴露流程摩擦：贡献者账号无权限更新 assignee，需要维护者代为设置。 |
| [Issue #12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494) `RFC: Per-agent isolated development build runner` | 3 评论 | Agent 执行开发任务时会通过 build、test、package restore、source generator 执行不可信代码；共享 agent 进程内的 workspace 限制不足以隔离，需要 per-agent 隔离构建 runner。 |

### PR 侧关注点

- [PR #11847](https://github.com/zeroclaw-labs/zeroclaw/pull/11847) `feat(channels): add native Rust XMPP with optional legacy OMEMO`：XL、risk:high、needs-maintainer-review，自 2026-10-19 持续开放，属于大型渠道能力扩展。
- [PR #11589](https://github.com/zeroclaw-labs/zeroclaw/pull/11589) `feat(runtime): let the operator override an exceeded cost limit`：XL、risk:high、needs-author-action。`cost.allow_override` 此前有文档但无读取方，超限后只能重启 daemon，属于成本控制与运维体验的重要缺口。
- [PR #13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488) `refactor(cron): extract scheduler and add precondition gates`：XL、risk:high，runtime 模块化的关键一步。
- [PR #13482](https://github.com/zeroclaw-labs/zeroclaw/pull/13482) `fix(channels): reject approval callbacks for actions not offered by the card`：修复 Telegram 审批回调未校验 action 是否确实出现在审批卡上的问题，属于渠道安全边界。
- [PR #13480](https://github.com/zeroclaw-labs/zeroclaw/pull/13480) `feat(auth): add RFC 9449 DPoP and Gemini personal OAuth`：XL、risk:high，认证安全方向的大型 PR。

**背后诉求分析**：社区热点集中在三类诉求——安全与最小权限（凭证只写、scoped secret、工具调用者身份、OIDC/DPoP）、架构可维护性（runtime 拆分、cron 抽离）、渠道可靠性（消息合并、附件保留、审批回调校验）。这些诉求与项目近期 PR 方向高度一致，但大型 PR 评审周期较长，容易形成积压。

---

## 4. Bug 与稳定性

### 今日新开/活跃 Bug

| 状态/级别 | 问题 | 影响 | 是否已有 fix PR |
|---|---|---|---|
| [Issue #13494](https://github.com/zeroclaw-labs/zeroclaw/issues/13494) **OPEN，未标级别** | The RSVP handoff says verification passed even though the saved script is broken | 用户要求离线 RSVP 报告和交接说明；parser 改动只部分应用，Agent 已注意到 parser 与 caller 不匹配，却仍让用户运行 `rsvp_report.py`。属于验证结论误报和交接可信度问题。 | 本次数据未见 fix PR |
| [Issue #13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) **OPEN，未标级别** | ZeroClaw says a scheduled reminder will reach my chat when it has no delivery destination | 聊天未配置默认投递目标时，Agent 仍表示两个每日提醒已设置并会送达；用户追问后 Agent 手动运行了任务。属于调度投递目标校验缺失和确认信息不准确。 | 本次数据未见 fix PR |

### 今日关闭的 Bug/稳定性问题

| 状态/级别 | 问题 | 影响 | Fix PR |
|---|---|---|---|
| [Issue #13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) **CLOSED，S2** | Parallel delegate workers continue running after channel turn timeout | 渠道轮次超时后并行 delegate 未取消 cancellation token，继续发起 provider 请求，造成资源浪费和潜在成本增加。 | 本次 Top20 未见明确关联 fix PR |
| [Issue #13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) **CLOSED，S2** | Concurrent memory stores can exceed `max_entries_per_category` / `max_entries_per_namespace` | 配额检查与写入分离，并发写入可突破配额，影响内存后端容量约束。 | 本次 Top20 未见明确关联 fix PR |
| [Issue #13486](https://github.com/zeroclaw-labs/zeroclaw/issues/13486) **CLOSED，S2** | zerocode 0.9.1 sustained ~150% CPU from transcript path-link probing | 长会话后 zerocode TUI 在 4 核 Linux ARM64 上持续 150%–160% CPU，影响客户端可用性。 | [PR #13489](https://github.com/zeroclaw-labs/zeroclaw/pull/13489) 已关闭 |
| [Issue #13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) **CLOSED，S2** | Memory stored over RPC with dotted `session_id` not found after SQLite reopens | 客户端写入返回 `stored: true`，立即 list 可见，但 SQLite 重开后按原 ID 查不到，属于数据一致性/持久化问题。 | [PR #13483](https://github.com/zeroclaw-labs/zeroclaw/pull/13483) 已关闭 |
| [Issue #12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) **CLOSED，S3** | Live Logs stays empty after a failed first page until manual refresh | Web dashboard Live Logs 首屏请求失败后不再自动重试，需手动刷新。 | 本次 Top20 未见明确关联 fix PR |

**稳定性评估**：今日关闭 4 条 S2、1 条 S3，修复闭环质量较好；其中 zerocode CPU 自旋和 memory `session_id` 问题有明确可见 fix PR。新开的 #13494、#13493 虽未标严重级别，但属于“Agent 声称已验证/已送达，实际不成立”的信任类缺陷，建议按高优先级用户信任问题处理。

---

## 5. 功能请求与路线图信号

- **OIDC 设备会话刷新：高概率进入下一版本候选**  
  [Issue #12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) 是 ADR-017 的实现 tracker，目标是 daemon-held OIDC refresh grants for device sessions。已有 [PR #13484](https://github.com/zeroclaw-labs/zeroclaw/pull/13484) 增加 per-provider `device_refresh` opt-in，属于 Slice 7。该方向 tag 为 `risk:high`、`domain:security`，若评审通过，很可能进入下一版本的安全能力集合。

- **runtime 拆分与 cron 抽离：持续演进，可能分批进入版本**  
  [Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 是 runtime 拆分 tracker；[PR #13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488) 已尝试将 cron 相关能力迁入 `zeroclaw-cron`，[PR #13479](https://github.com/zeroclaw-labs/zeroclaw/pull/13479) 移除未调用的 `SessionStore::history_slice_from`，[Issue #13314](https://github.com/zeroclaw-labs/zeroclaw/issues/13314) 已关闭未调用 wrapper。该方向不是单版本功能，而是持续重构，下一版本可能先合入低风险清理和 cron 抽离。

- **渠道消息合并与附件保留：需求明确，但直接实现 PR 未显现**  
  [Issue #11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) 已被接受，priority:p2，讨论 5 次。渠道侧近期有 [PR #13482](https://github.com/zeroclaw-labs/zeroclaw/pull/13482) 审批回调校验、[PR #13398](https://github.com/zeroclaw-labs/zeroclaw/pull/13398) WeChat iLink 原生文本格式、[PR #13384](https://github.com/zeroclaw-labs/zeroclaw/pull/13384) WeChat CLI 登录 alias、[PR #11847](https://github.com/zeroclaw-labs/zeroclaw/pull/11847) 原生 XMPP。渠道可靠性是明确路线图方向，但 #11553 的直接 fix PR 尚未在本次数据中体现。

- **WebUI 凭证管理与 scoped secret references：基础依赖仍在讨论，中期候选**  
  [Issue #12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) 有 8 条评论，是今日讨论最活跃 Issue。其依赖图显示 secret backend/catalog、scoped credential grants、tool-permissions UI 与服务端强制执行契约是共享基础。相关安全 PR 包括 [PR #13485](https://github.com/zeroclaw-labs/zeroclaw/pull/13485) 工具调用者身份、[PR #13484](https://github.com/zeroclaw-labs/zeroclaw/pull/13484) OIDC、[PR #13480](https://github.com/zeroclaw-labs/zeroclaw/pull/13480) DPoP/OAuth。该功能较可能分阶段落地，而非一次性进入下一版本。

- **per-agent 隔离开发构建 runner：早期 RFC**  
  [Issue #12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494) 提出 agent 执行不可信 build/test/package restore 的隔离问题，属于安全架构型 RFC。当前未见直接实现 PR，短期更可能停留在设计讨论。

- **退役 Python SSH task helper：被 parity 阻塞**  
  [Issue #12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) 明确依赖 #12438 原生 Rust broker 达到 parity。当前状态 `status:blocked`，短期不会进入版本，但需要维护者先处理 assignee 权限问题。

- **用户信任类修复可能成为补丁版本候选**  
  [Issue #13494](https://github.com/zeroclaw-labs/zeroclaw/issues/13494) 和 [Issue #13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) 是今日新开的用户可感知正确性问题。若维护者快速响应，适合作为小补丁修复：交接前重新验证脚本可运行性、调度创建时强制校验投递目标并避免虚假送达承诺。

---

## 6. 用户反馈摘要

> 以下从 Issue 描述与更新中提炼；评论原文未在数据中完整提供。

- **安全与最小权限是最高频的深层诉求**  
  用户希望 WebUI 凭证“只写不可读”，并通过 scoped secret references 限制工具可访问的密钥范围。[Issue #12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) 的 8 条评论说明该需求关注度高。相关背景是工具权限 UI 与服务端强制执行契约尚未完全统一。

- **渠道消息拆分造成真实体验损耗**  
  Signal 转发文件与附言被拆成两条消息；全局 debounce 默认关闭、仅按到达时间判断、只保留第一条消息附件。用户希望 per-channel debounce 且保留附件。[Issue #11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) 已被接受为 p2，说明维护者认可其价值。

- **Agent 执行不可信代码的隔离不足**  
  用户指出 agent 做开发任务时会执行 build、test、package restore、source generator 等不可信代码，共享 agent 进程中的 workspace 限制无法提供足够隔离。[Issue #12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494) 反映的是安全边界诉求，而不仅是功能需求。

- **性能与资源浪费问题受到关注**  
  zerocode 长会话后持续 150%–160% CPU 的体验问题已由 [Issue #13486](https://github.com/zeroclaw-labs/zeroclaw/issues/13486) 报告并通过 [PR #13489](https://github.com/zeroclaw-labs/zeroclaw/pull/13489) 修复；[Issue #13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) 则反映超时后并行 delegate 继续请求 provider，可能带来成本和资源浪费。

- **数据一致性问题影响信任**  
  [Issue #13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) 中，客户端写入 memory 返回成功，SQLite 重开后却查不到带点号的 `session_id`；[Issue #13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) 中并发写入可突破配额。用户对“写入成功”的语义和持久化一致性有明确期待。

- **“声称已验证/已送达”但实际不成立，是新的信任痛点**  
  [Issue #13494](https://github.com/zeroclaw-labs/zeroclaw/issues/13494) 中，Agent 已发现 parser 与 caller 不匹配，却仍让用户运行损坏脚本，并声称验证通过；[Issue #13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) 中，未配置默认投递目标却表示提醒会送达。此类反馈虽非崩溃，但直接损害用户对 Agent 输出可靠性的信任。

- **维护流程摩擦影响贡献体验**  
  [Issue #12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) 提到贡献者账号无权限更新 assignee，需要维护者代为设置。这类权限/流程摩擦会降低外部贡献者推进长期任务的效率。

- **可配置性诉求存在但优先级较低**  
  [Issue #10665](https://github.com/zeroclaw-labs/zeroclaw/issues/10665) 希望 ZeroCode 每个 pane 的 session 上限可配置，此前硬编码为 8。该 Issue 已在 parking-lot 后关闭，说明维护者当前优先处理更高影响问题。

---

## 7. 待处理积压

| 条目 | 创建/状态 | 为何需要关注 |
|---|---|---|
| [PR #11589](https://github.com/zeroclaw-labs/zeroclaw/pull/11589) `feat(runtime): let the operator override an exceeded cost limit` | 2026-10-07，OPEN，XL，risk:high，needs-author-action | 已开放超过 2 个月。`cost.allow_override` 文档存在但无读取方，超限后只能重启 daemon。属于成本控制与运维连续性的重要缺口，需作者推进或维护者明确取舍。 |
| [PR #11847](https://github.com/zeroclaw-labs/zeroclaw/pull/11847) `feat(channels): add native Rust XMPP with optional legacy OMEMO` | 2026-10-19，OPEN，XL，risk:high，needs-maintainer-review | 已开放约 2 个月，大型渠道能力 PR，需要维护者评审。长期悬置会阻塞 XMPP 方向并增加 rebase 成本。 |
| [Issue #11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) `Merge split inbound messages reliably` | 2026-10-06，OPEN，accepted，priority:p2 | 已开放超过 2 个月，5 条评论，需求明确且影响多渠道体验。建议明确是否进入近期里程碑，或拆分出可落地的 per-channel debounce 子任务。 |
| [Issue #12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) `Write-only WebUI credential management and scoped secret references` | 2026-11-10，OPEN，8 评论 | 今日讨论最活跃 Issue，涉及密钥安全和工具权限强制执行。依赖 RFC 投票与 secret backend/catalog 基础，建议维护者给出阶段划分，避免长期悬而未决。 |
| [Issue #12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) `Track retirement of the Python SSH task helper` | 2026-11-17，OPEN，status:blocked | 被原生 broker parity 阻塞，同时存在 assignee 权限问题。建议维护者先完成账号权限/assignee 设置，明确 parity 验收标准。 |
| [Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) `[Tracker]: Split zeroclaw-runtime into smaller crates` | 2026-11-23，OPEN，7 评论，1 👍 | runtime 拆分是长期架构任务，已有 [PR #13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488) 等推进。建议 tracker 定期更新 PR 顺序、负责人和已完成模块，降低大型重构的不确定性。 |
| [Issue #12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) `[Tracker]: Daemon-held OIDC refresh grants for device sessions` | 2026-11-25，OPEN，risk:high | 安全相关实现 tracker，已有 [PR #13484](https://github.com/zeroclaw-labs/zeroclaw/pull/13484) 推进 Slice 7。建议关注跨 provider 行为、默认关闭策略和迁移文档，避免高风险能力静默启用。 |

---

**项目健康度小结**：Zeroclaw 今日开发活跃度高，Issue 关闭和 fix PR 闭环表现良好，尤其在 zerocode 性能和 memory RPC 一致性上完成了可见修复。主要风险在于 47 条待合并 PR 形成的评审瓶颈，以及新出现的用户信任类正确性问题。建议维护者优先处理 #13494、#13493 两条用户可感知误报，同时对 #11589、#11847 两条长期大型 PR 给出明确评审结论或拆分路径。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-19）

> 数据窗口：过去 24 小时；数据源：GitHub 概览与最新 PR 列表。PR #1546 评论数为 `undefined`，以下不推测具体评论内容。

## 1. 今日速览

2026-12-19 PicoClaw 活跃度偏低，整体处于维护/收尾状态：过去 24 小时 Issues 更新 0 条、新版本发布 0 个，PR 侧仅 1 条关闭记录。唯一动态是 [PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 于 2026-12-18 关闭，标题显示其整合 #1480 / #1479 / #1478 / #1473 / #1467 的修复，但摘要未披露具体模块与合并结果。今日无新增 Bug 报告或功能请求，稳定性信号平稳，但社区互动与反馈样本缺失。整体健康度：无恶化信号，活跃度低，代码推进以维护性收尾为主。

## 2. 版本发布

今日无新版本发布（0 个），无 Releases 数据；无破坏性变更或迁移注意事项可报告。

## 3. 项目进展

- [PR #1546](https://github.com/sipeed/picoclaw/pull/1546) — `[CLOSED]` `fix: merge PR #1480 #1479 #1478 #1473 #1467`  
  作者：@xuwei-xy；创建：2026-03-14；更新：2026-12-18；👍：0；评论：`undefined`。  
  - 推进内容：标题表明将 5 个开放 PR 的修复进行整合，属于维护性修复归并；该 PR 从创建到关闭约 279 天，今日关闭意味着一条长期 PR 积压被清理。  
  - 影响评估：概览统计“已合并/关闭 1 条”，但状态为 `CLOSED`，且数据未提供 diff/合并提交，不能确认是否实际合并入主分支；具体修复范围未知。项目向前推进幅度：维护性小步推进，代码影响面待补充数据。

## 4. 社区热点

- 今日无 Issues 更新，无评论/反应热点。[PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 是唯一更新项，但评论数为 `undefined`、👍 为 0，无法形成可量化的社区讨论。其标题反映的诉求更偏向维护者/贡献者集中清理多个修复 PR、降低积压；因缺少评论正文，不能判断社区态度。

## 5. Bug 与稳定性

- 今日无新开/活跃/关闭 Issues，未报告新 Bug、崩溃或回归问题；无按严重程度可排列的条目。
- [PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 标题含 `fix`，显示有修复整合动作，但摘要未列出具体缺陷、严重级别、复现步骤或验证结果，暂无法评估稳定性收益与回归风险；今日无额外 fix PR 数据。

## 6. 功能请求与路线图信号

- 今日无 Issues、无功能请求、无新版本/路线图发布。[PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 为 fix 类维护 PR，不构成新功能信号。
- 对下一版本的信号：暂无新增输入；需等待更多 Issues/PR 或 Release 信息。

## 7. 用户反馈摘要

- 今日无 Issues 评论样本；[PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 评论为 `undefined`。因此无法提炼真实用户痛点、使用场景、满意/不满意点。
- 数据健康度提示：社区反馈维度本期缺失，建议后续补充 Issues 评论、反应和 PR review 数据，以提升日报判断力。

## 8. 待处理积压

- 根据提供数据，无待处理 open Issues/PR 条目可列；[PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 已于 2026-12-18 关闭，属于长期积压项清理（生命周期约 279 天）。
- 维护提醒：该 PR 长期开放后关闭，建议复盘长周期 PR 的合并/关闭策略；当前数据集不包含其他 open 条目，无法识别更多积压。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报  
**日期：2026-12-19**  
**数据范围：过去24小时（截至 2026-12-19）**  
**仓库：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日速览

过去24小时项目维持高强度活跃：Issues 更新 **500** 条（新开/活跃 **424**，关闭 **76**），PR 更新 **500** 条（待合并 **356**，已合并/关闭 **144**）。稳定版 **v1.0.7** 发布，汇总自 v1.0.6 以来 **148 个 PR**，覆盖桌面端、CLI、Docker、Microsoft Store 与 Hermes Cloud；另有 1 个 canary 桌面构建。今日可见的高优先级关闭项集中在网关会话性能、cron/session 合同、 compaction 展示顺序和 Linux 桌面更新崩溃，显示稳定性修复在推进。但 **356 个待合并 PR** 与大量 P1/P2 开放 Issue 表明审查与分诊压力仍然较高，项目健康度为“高活跃、高吞吐、积压偏高”。

---

## 2. 版本发布

### v1.0.7 — 稳定补丁版
- **发布日期：** 2026-12-17
- **发布类型：** Patch release
- **核心内容：** 将自 v1.0.6 以来合并的 **148 个 PR** 汇总为稳定版本，覆盖所有渠道：
  - 桌面应用：macOS `.dmg/.zip`、Windows installers、Linux AppImages
  - Microsoft Store 应用
  - CLI
  - Docker
  - Hermes Cloud
- **破坏性变更：** 发布说明未列出破坏性变更。
- **迁移注意事项：** 作为 patch release，建议各渠道正常升级；由于汇总了 148 个 PR，实际变更面可能较广，升级后建议核对桌面端/CLI/Docker/Cloud 版本一致性，并关注插件与本地模型配置的兼容性。发布说明未提供额外迁移步骤。
- **链接：** [Releases](https://github.com/NousResearch/hermes-agent/releases) / [v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)

### canary.20261218T064609Z-v1.0.6 — 预发布通道
- **发布日期：** 2026-12-18
- **内容：** 基于 v1.0.6 的 canary 桌面构建，提供 macOS 等下载入口；数据中构建表被截断。
- **定位：** 预发布验证通道，不建议生产环境优先采用；适合提前验证桌面构建与渠道打包。
- **链接：** [Releases](https://github.com/NousResearch/hermes-agent/releases)

---

## 3. 项目进展

> 说明：本次提供的 PR 样本前 20 条均为 OPEN，评论数字段未返回，且未提供已合并 PR 的具体清单。因此不虚构“已合并 PR”列表；以下结合已关闭 Issue、稳定版汇总信息和待合并高优 PR 判断推进方向。

### 今日可见的重要关闭 Issue
| Issue | 优先级 | 意义 | 链接 |
|---|---|---|---|
| #146643 Gateway 每次变更重读全部会话历史，CPU 与 Desktop 超时随存储增长 | P1 / perf | 大规模会话存储下的网关性能问题关闭，直接关系 Desktop 可用性 | [链接](https://github.com/NousResearch/hermes-agent/issues/146643) |
| #143653 `chat -q` 在 Kanban/cron 环境因继承 `HERMES_SESSION_SOURCE` 导致 `session.create` 合同校验失败 | P1 | 自动化/工作流会话创建合同问题关闭 | [链接](https://github.com/NousResearch/hermes-agent/issues/143653) |
| #156992 compaction 摘要行时间戳与 `display_order` 不一致 | P1 | 压缩后会话展示顺序问题关闭，改善长会话一致性 | [链接](https://github.com/NousResearch/hermes-agent/issues/156992) |
| #148036 Linux 桌面在 `hermes update` 时崩溃 SIGTRAP | P2 | 安装更新期间桌面崩溃问题关闭 | [链接](https://github.com/NousResearch/hermes-agent/issues/148036) |

### 推进中的高优 PR
| PR | 状态 | 推进内容 | 链接 |
|---|---|---|---|
| #172834 | OPEN / P1 | 静默 cron monitor 或 wake-gated tick 不再留下空 session，直接对应 #140222 类问题 | [链接](https://github.com/NousResearch/hermes-agent/pull/172834) |
| #172730 | OPEN / P1 | Windows Startup 文件夹启动的 gateway 在 exit 75 后能重新拉起 | [链接](https://github.com/NousResearch/hermes-agent/pull/172730) |
| #172688 | OPEN / P3 | 新增 typed Python plugin SDK `hermes_sdk`，推动插件与核心解耦 | [链接](https://github.com/NousResearch/hermes-agent/pull/172688) |
| #172856 | OPEN / P2 | 修复 Mistral reasoning 在工具调用间丢失 | [链接](https://github.com/NousResearch/hermes-agent/pull/172856) |
| #172910 | OPEN / P3 | 支持自定义 OpenAI 兼容端点公布的 reasoning effort levels | [链接](https://github.com/NousResearch/hermes-agent/pull/172910) |
| #171487 | OPEN / P2 | Microsoft Store MSIX 更新前等待 paused package gateway 退出 | [链接](https://github.com/NousResearch/hermes-agent/pull/171487) |
| #166593 | OPEN / P2 | 修复 `execute_code` 内核启动失败/桥接工具失败却返回 success 的问题 | [链接](https://github.com/NousResearch/hermes-agent/pull/166593) |
| #171085 | OPEN / P2 | Slack 顶层消息和线程中解析已安装 `!skill` 命令 | [链接](https://github.com/NousResearch/hermes-agent/pull/171085) |

**整体推进评估：** 144 个 PR 已合并/关闭，v1.0.7 又汇总 148 个 PR，发布吞吐明显；但 356 个待合并 PR 说明审查队列仍长。今日关闭项偏向网关性能、会话合同和更新稳定性，属于健康度关键修复；待合并 PR 则集中在插件生态、跨平台适配、模型兼容与自动化可观测性。

---

## 4. 社区热点

### 评论最活跃 Issues
| Issue | 评论 | 👍 | 热点诉求 | 链接 |
|---|---:|---:|---|---|
| #146643 Gateway 重读全量 session history，CPU 与 Desktop 超时 | 26 | 0 | 大规模 session store 下网关性能与 Desktop 稳定性 | [链接](https://github.com/NousResearch/hermes-agent/issues/146643) |
| #121095 `browser_exec` 完成后残留 `browser_harness.daemon` 进程 | 24 | 0 | 浏览器工具进程生命周期与资源泄漏 | [链接](https://github.com/NousResearch/hermes-agent/issues/121095) |
| #163051 Desktop 重设计后的 bug/UX/回归跟踪 | 20 | 4 | 新桌面 UI 默认化后的回归与可用性 | [链接](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #138836 Desktop Kanban 交付策略与生命周期缺口 | 20 | 0 | 通知/唤醒、compaction、attention event 语义 | [链接](https://github.com/NousResearch/hermes-agent/issues/138836) |
| #140222 带 monitor 的 agent cron 每次无变化 tick 都建空 session | 14 | 0 | cron 自动化产生垃圾 session | [链接](https://github.com/NousResearch/hermes-agent/issues/140222) |
| #49422 希望支持 Enter 换行、Ctrl+Enter 发送 | 14 | **9** | 桌面聊天输入快捷键可配置，减少误发送 | [链接](https://github.com/NousResearch/hermes-agent/issues/49422) |
| #43900 Ollama 本地模型被静默限制在 4096 context | 14 | 0 | 本地模型上下文配置未生效，导致截断/乱码重试 | [链接](https://github.com/NousResearch/hermes-agent/issues/43900) |
| #148341 移动端 beta 缺少 i18n，未继承桌面/Web 的 17 语言 | 13 | 2 | 移动端与桌面/Web 的功能对等 | [链接](https://github.com/NousResearch/hermes-agent/issues/148341) |
| #171167 iOS GPT-Live ChatGPT 登录：音频正常但无 agent handoff | 13 | 4 | 移动端实时语音与 agent 任务交接 | [链接](https://github.com/NousResearch/hermes-agent/issues/171167) |
| #153727 macOS 15 profiles 下 gateway 事件循环 GIL-starved | 13 | 0 | 多 profile 网关性能与 liveness 重启 | [链接](https://github.com/NousResearch/hermes-agent/issues/153727) |

**分析：** 热点高度集中在 **网关性能/多 profile 规模、桌面重设计回归、cron/Kanban 自动化生命周期、桌面输入体验、本地模型上下文、移动端功能缺口**。其中 #49422 以 9 个 👍 成为样本中反应最高的功能请求，说明桌面输入体验是低门槛、高感知的改进点；而多个 P1 性能 Issue 评论多但点赞少，反映用户更倾向于提交长复现细节而非简单表态。

### 值得关注的高优/新 PR
- [#172834](https://github.com/NousResearch/hermes-agent/pull/172834) 静默 cron tick 不建空 session，直接回应 #140222。
- [#172688](https://github.com/NousResearch/hermes-agent/pull/172688) typed Python plugin SDK，插件生态的重要基础设施。
- [#172730](https://github.com/NousResearch/hermes-agent/pull/172730) Windows Startup gateway 重启修复。
- [#172916](https://github.com/NousResearch/hermes-agent/pull/172916) 向 cron 脚本/终端命令暴露 `HERMES_CRON_JOB_ID`。
- [#172905](https://github.com/NousResearch/hermes-agent/pull/172905) 桌面托管应用工具权限说明，改善 Read-only 模式预期。
- [#172906](https://github.com/NousResearch/hermes-agent/pull/172906) 将仓库上下文文件视为约定而非行动指令，降低误执行风险。

---

## 5. Bug 与稳定性

> 以下按严重程度排列；“是否有 fix PR”仅基于本次提供样本判断，可能不完整。

### P1
| Issue | 状态 | 问题 | fix PR 判断 | 链接 |
|---|---|---|---|---|
| #121095 | OPEN | `browser_exec` 完成后残留无超时的 `browser_harness.daemon` 进程 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/121095) |
| #140222 | OPEN | 带 monitor 的 agent cron 每次无变化 tick 创建空 session | 已有 [#172834](https://github.com/NousResearch/hermes-agent/pull/172834) | [链接](https://github.com/NousResearch/hermes-agent/issues/140222) |
| #153727 | OPEN | macOS 15 profiles 下 gateway 事件循环 GIL-starved，exit 75 重启、`session.resume` 30s 超时 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/153727) |
| #156339 | OPEN | 多 profile home 下 gateway 空闲仍消耗约 0.5–1.2 核 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/156339) |
| #143124 | OPEN | Windows 提升权限运行 `hermes update` 后 `windows_home_acl` 遍历 56.2 万文件，无进度不可中断 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/143124) |
| #143502 | OPEN | 配置型 MCP server 在编辑器自带 MCP 的 ACP session 中秒报 not connected | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/143502) |
| #146643 | CLOSED | Gateway 每次变更重读全部 session history，CPU/Desktop 超时随规模增长 | 已关闭 | [链接](https://github.com/NousResearch/hermes-agent/issues/146643) |
| #143653 | CLOSED | Kanban/cron 继承自动化标签导致 `session.create` 合同 Literal 拒绝 | 已关闭 | [链接](https://github.com/NousResearch/hermes-agent/issues/143653) |
| #156992 | CLOSED | compaction 摘要行时间戳与 `display_order` 不一致 | 已关闭 | [链接](https://github.com/NousResearch/hermes-agent/issues/156992) |

### P2（重点）
| Issue | 问题 | fix PR 判断 | 链接 |
|---|---|---|---|
| #163051 | Desktop 重设计回归/UX 跟踪，20 评论 | 跟踪型 Issue，样本中未见单一 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #138836 | Kanban 交付策略/生命周期缺口，20 评论 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/138836) |
| #43900 | Ollama 本地模型静默 4096 context，导致 `finish_reason=length` 与乱码重试 | 标记 cause/upstream，样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/43900) |
| #171167 | iOS GPT-Live 音频正常但无 agent handoff | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/171167) |
| #171300 | 远程 gateway WebSocket 每约 30s 被客户端关闭（code=1000） | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/171300) |
| #171166 | Android 语音消息以普通文件附件到达，未走 STT | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/171166) |
| #46082 | Dashboard 内存泄漏至 5.2GB 被 OOM kill | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/46082) |
| #96715 | `hermes config set` 对 242 个运行时可读路径误报“未识别配置键” | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/96715) |
| #151619 | Safari webapp 长 prompt 在发送前因 Web Lock 名称超长挂起 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/151619) |
| #119640 | `tool_call` 拒绝 JSON-string `calls` payload 且不尝试修复 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/119640) |
| #147573 | 移动端 beta 将 cron bot-chat 交付渲染为用户消息 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/147573) |
| #139377 | GUI desktop session 的后台进程 watch/heartbeat 通知被拒绝准入 | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/139377) |
| #137365 | 异步 aux client 缓存强制关闭仍被其他事件循环使用的 client | 样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/137365) |
| #148036 | Linux 桌面在 `hermes update` 时 SIGTRAP 崩溃 | 已关闭 | [链接](https://github.com/NousResearch/hermes-agent/issues/148036) |

**稳定性判断：** P1 主要集中在 gateway 多 profile 性能、cron 空 session、Windows 更新 ACL、MCP/ACP 连接。P2 则跨桌面重设计、移动端语音/实时交接、远程 WebSocket、本地模型上下文、Dashboard 内存泄漏。跨端一致性（Desktop/mobile/remote gateway）是当前稳定性的主要压力源。

---

## 6. 功能请求与路线图信号

| 功能请求 | 信号 | 路线图判断 | 链接 |
|---|---|---|---|
| Enter 换行、Ctrl+Enter 发送 | #49422，14 评论、9 👍，P1 feature；#52952 为同类诉求 | 桌面聊天 UX 高感知、实现成本相对低，适合作为后续版本快速改进项；样本中未见对应 PR | [链接](https://github.com/NousResearch/hermes-agent/issues/49422) / [#52952](https://github.com/NousResearch/hermes-agent/issues/52952) |
| 移动端 i18n，继承桌面/Web 17 语言 | #148341，13 评论、2 👍 | 移动 beta 与桌面/Web 功能对等诉求明确；可能进入移动端后续迭代 | [链接](https://github.com/NousResearch/hermes-agent/issues/148341) |
| Desktop 按 Agents/Sessions/Projects 分组 + 全局 Status 排序 | #167238，8 评论 | 与新桌面重设计跟踪 #163051 强相关，属于 triage 效率改进 | [链接](https://github.com/NousResearch/hermes-agent/issues/167238) |
| 本地跨 session 消息/intercom | #81885，12 评论、4 👍，needs-decision | 多 session 协作架构价值高，但仍需产品/架构决策 | [链接](https://github.com/NousResearch/hermes-agent/issues/81885) |
| 插件 SDK 与插件注册代码路径 | PR #172688 typed SDK；#166592 `ctx.register_code_path` | 插件生态是明确路线：从内部 allowlist 迁移到 typed SDK、支持 execute_code helper 包 | [#172688](https://github.com/NousResearch/hermes-agent/pull/172688) / [#166592](https://github.com/NousResearch/hermes-agent/pull/166592) |
| 出站消息展示层转换 hook | PR #158902 `transform_outbound_message` | 平台适配与显示层定制需求，可能进入插件/hook 体系后续版本 | [链接](https://github.com/NousResearch/hermes-agent/pull/158902) |
| 自定义 OpenAI 兼容端点 reasoning effort | PR #172910 | 模型/provider 兼容性增强，适合后续 minor | [链接](https://github.com/NousResearch/hermes-agent/pull/172910) |
| cron 作业 ID 可观测性 | PR #172916 暴露 `HERMES_CRON_JOB_ID` | 自动化脚本/工具归属追踪，低风险增强 | [链接](https://github.com/NousResearch/hermes-agent/pull/172916) |
| Google Chat 共享空间显示已验证邮箱 | PR #146331 | 多用户/企业场景身份识别，偏平台增强 | [链接](https://github.com/NousResearch/hermes-agent/pull/146331) |
| 托管应用工具权限说明 | PR #172905 | 权限与预期管理 UX，适合桌面端后续版本 | [链接](https://github.com/NousResearch/hermes-agent/pull/172905) |

**判断：** v1.0.7 是 patch 稳定版，上述新功能大多未随其发布。插件 SDK、execute_code 插件路径、出站 hook、reasoning effort 与 cron 可观测性已有明确 PR，进入后续 minor 的概率较高；桌面快捷键与移动 i18n 更依赖产品排期；intercom 仍处于 needs-decision。

---

## 7. 用户反馈摘要

- **性能与规模是最大痛点：** 多 profile、数千 session 的部署下，gateway CPU 占用、Desktop `session.resume`/`prompt.submit` 超时、GIL 饥饿和空闲轮询耗核被反复报告（#146643、#153727、#156339）。用户场景是自托管、多项目、多 profile 长期运行。
- **桌面重设计带来明显迁移摩擦：** #163051 作为回归跟踪 Issue 已有 20 条评论，涉及设置、会话、shell 等多模块；用户需要稳定、可预期的桌面 triage 体验。
- **输入体验诉求强烈：** #49422 获得样本最高 9 👍，用户明确希望 Enter 换行、Ctrl+Enter 发送，避免多行消息误发送；#52952 重复出现说明这是跨版本持续痛点。
- **本地模型用户对上下文被截断不满：** #43900 指出 Ollama 默认 `num_ctx=4096` 未按 GGUF 元数据生效，导致长上下文任务失败和乱码重试，属于本地部署核心体验。
- **移动端与远程使用仍有缺口：** 移动 beta 缺少 i18n（#148341）、Android 语音消息不走 STT（#171166）、iOS GPT-Live 无 agent handoff（#171167）、远程 gateway WebSocket 约 30s 断开（#171300）。用户希望移动端不是“功能缩减版”。
- **自动化交付语义需更可靠：** cron/Kanban 的空 session、通知准入、移动端把 bot-chat 渲染成用户消息等问题（#140222、#138836、#147573、#139377）影响用户对自动化结果的信任。
- **安装更新与平台细节影响口碑：** Windows 提升权限更新遍历 56 万文件（#143124）、Linux 桌面更新崩溃（#148036，已关闭）、Safari webapp 长 prompt 挂起（#151619）等，说明跨平台打包/更新仍是稳定性重点。
- **安全文档被扫描误判：** #84672 指出 cron scanner 与 skills guard 按主题匹配，安全文档被系统性判为攻击，影响安全类 skill 的可用性。

---

## 8. 待处理积压

### 长期开启的高影响 Issue
| Issue | 创建时间 | 状态/优先级 | 积压原因 | 链接 |
|---|---|---|---|---|
| #121095 `browser_exec` 残留 daemon | 2026-09-24 | OPEN / P1，24 评论 | 进程生命周期问题长期活跃，样本中未见 fix PR | [链接](https://github.com/NousResearch/hermes-agent/issues/121095) |
| #43900 Ollama 4096 context | 2026-06-11 | OPEN / P2，14 评论 | 标记 upstream，跨本地模型兼容，修复依赖上游/适配 | [链接](https://github.com/NousResearch/hermes-agent/issues/43900) |
| #49422 Enter 换行/Ctrl+Enter 发送 | 2026-06-20 | OPEN / P1 feature，9 👍 | 高赞但长期未落地，建议优先产品决策 | [链接](https://github.com/NousResearch/hermes-agent/issues/49422) |
| #52952 Desktop Enter 发送无换行 | 2026-06-26 | OPEN / P3，11 评论 | 与 #49422 同类，存在重复分诊需求 | [链接](https://github.com/NousResearch/hermes-agent/issues/52952) |
| #46082 Dashboard 内存泄漏 5.2GB | 2026-06-14 | OPEN / P2，10 评论 | 长期未关闭，影响长时间运行稳定性 | [链接](https://github.com/NousResearch/hermes-agent/issues/46082) |
| #81885 本地跨 session intercom | 2026-08-08 | OPEN / P3，needs-decision，4 👍 | 架构价值高但需决策，长期停留 | [链接](https://github.com/NousResearch/hermes-agent/issues/81885) |
| #84672 安全文档被扫描误判 | 2026-08-12 | OPEN / P2，11 评论 | 安全扫描根因问题，影响 skill 生态 | [链接](https://github.com/NousResearch/hermes-agent/issues/84672) |
| #96715 `config set` 误报未识别键 | 2026-08-27 | OPEN / P2，10 评论 | 配置验证器覆盖不全，用户日常高频路径 | [链接](https://github.com/NousResearch/hermes-agent/issues/96715) |
| #103093 邮件认证信任边界安全跟踪 | 2026-09-04 | OPEN / P2 security | 安全跟踪型 Issue，需持续分阶段处理 | [链接](https://github.com/NousResearch/hermes-agent/issues/103093) |
| #119640 `tool_call` JSON-string payload 不修复 | 2026-09-22 | OPEN / P2 | 工具调用健壮性，影响模型兼容 | [链接](https://github.com/NousResearch/hermes-agent/issues/119640) |

### 长期开启的 PR
| PR | 创建时间 | 状态 | 说明 | 链接 |
|---|---|---|---|---|
| #122624 | 2026-09-25 | OPEN / docs | bioinformatics skill 指向 clawbio PyPI，文档类小 PR 长期未合 | [链接](https://github.com/NousResearch/hermes-agent/pull/122624) |
| #138654 | 2026-10-14 | OPEN / P3 | Kanban 支持插件 terminal handoff tools | [链接](https://github.com/NousResearch/hermes-agent/pull/138654) |
| #146331 | 2026-10-29 | OPEN / P3 | Google Chat 共享空间显示已验证邮箱 | [链接](https://github.com/NousResearch/hermes-agent/pull/146331) |
| #158902 | 2026-11-22 | OPEN / P3 | `transform_outbound_message` 展示层 hook | [链接](https://github.com/NousResearch/hermes-agent/pull/158902) |

**维护建议：** 当前最大健康度风险不是缺少贡献，而是 **356 个待合并 PR 的审查队列**。建议优先分诊：
1. P1 性能与安装更新类：#121095、#153727、#156339、#143124；
2. 已有 fix PR 的自动化问题：#140222 → #172834；
3. 长期高赞但未决策的桌面输入体验：#49422 / #52952；
4. 长期 needs-decision 的架构项：#81885；
5. 文档/小 PR 批量清理，如 #122624，以降低队列噪音。

---

**结论：** hermes-agent 在 2026-12-19 保持高活跃度，稳定版 v1.0.7 与 144 个 PR 合并/关闭显示发布与修复吞吐强；但 Issues 新开/活跃 424、PR 待合并 356，积压压力明显。项目健康度的关键在继续消化网关多 profile 性能、桌面重设计回归、移动端对等和自动化交付语义，同时加快高优 PR 审查与长期 Issue 决策。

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