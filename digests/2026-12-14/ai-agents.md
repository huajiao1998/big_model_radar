# OpenClaw 生态日报 2026-12-14

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-14 09:44 UTC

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

## 数据边界说明

本次可量化摘要仅覆盖 **Zeroclaw、PicoClaw、QwenPaw**。**OpenClaw、hermes-agent、AstrBot、DeepSeek Harness 摘要生成失败**，不纳入活跃度与社区规模结论；其中 OpenClaw 作为“核心参照”单列分析，但需明确其具体优势、技术路线和规模本次无法验证。

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态正处于 **“能力扩张后的安全与可靠性收口期”**。可观测项目今日均无正式新版或处于发布后消化/ beta 回归阶段，活动集中在安全策略修补、发布验证和回归修复。安全治理、凭据与环境隔离、MCP 运行时可靠性、长任务生命周期成为多项目共同焦点。贡献端并不冷清，但 **评审吞吐明显成为瓶颈**：Zeroclaw 49 条 PR 待合并，QwenPaw 24 条待合并。与此同时，多个项目摘要失败也提示生态观测本身依赖统一、稳定的数据快照口径。

---

## 2. 各项目活跃度对比

| 项目 | Issues 今日 | PR 今日 | Release 情况 | 健康度评估 | 数据完整性/备注 |
|---|---:|---:|---|---|---|
| **Zeroclaw** | 更新 31 条 | 更新 50 条；关闭 1、待合并 49 | **v0.9.1**：533 commits / 77 contributors，含安全修复 | **高活跃、低合并**；贡献旺盛但审核偏紧，处于发布后消化与 v1.0 安全收口期 | 数据完整 |
| **PicoClaw** | 更新 9 条：活跃 8、关闭 1 | 更新 3 条：待合并 2、关闭 1（stale） | 0 | **中低活跃、高风险**；安全类 Issue 集中且暂无 fix PR，维护吞吐偏弱 | 数据完整 |
| **QwenPaw** | 更新 31 条：活跃 22、关闭 9 | 更新 29 条：待合并 24、合并/关闭 5 | 0；v2.3.1 发布说明 PR 已关闭，临近发版 | **高活跃、评审瓶颈**；beta.3 回归修复与安全治理 P0 并存，桌面端为稳定性短板 | 数据完整 |
| **OpenClaw** | 摘要失败 | 摘要失败 | 不可得 | **不可评估**；作为核心参照，但本次无量化依据 | 需补采 |
| **hermes-agent** | 摘要失败 | 摘要失败 | 不可得 | **不可评估** | 需补采 |
| **AstrBot** | 摘要失败 | 摘要失败 | 不可得 | **不可评估** | 需补采 |
| **DeepSeek Harness** | 摘要失败 | 摘要失败 | 不可得 | **不可评估** | 需补采 |

---

## 3. OpenClaw 在生态中的定位

- **优势与定位：** OpenClaw 在本报告中是“核心参照”项目，承担生态横向坐标作用。可观测项目暴露出的安全收口、发布消化、评审瓶颈等问题，可作为 OpenClaw 的对照议题；但本次摘要失败，**不能断言其功能领先或落后**。
- **技术路线差异：** 本次无法判断 OpenClaw 的具体技术路线。同类可观测路线包括：Zeroclaw 的 daemon / OIDC / RPC V4 / 安全收口，PicoClaw 的 hook / exec / workspace / 轻量个人助手路线，QwenPaw 的 ReAct 循环 / 记忆与存储 / 桌面与 IM 路线。OpenClaw 的差异点需补采后再比较。
- **社区规模对比：** 不能量化。今日可观测数据中，Zeroclaw 为 31 Issues / 50 PR / v0.9.1（533 commits、77 contributors），QwenPaw 为 31 Issues / 29 PR，PicoClaw 为 9 Issues / 3 PR；OpenClaw 为 **0 项可观测数据**。因此不能下“规模更大/更小”的结论，建议统一口径补采 Issues、PR、Release、contributors 与 stars 等指标。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求/证据 |
|---|---|---|
| **安全策略执行一致性** | Zeroclaw、PicoClaw、QwenPaw | 三项目均出现“文档承诺 vs 实际执行不一致”。Zeroclaw #9390/#13331 急停、gated_actions、forbidden_commands 失效；PicoClaw #3493-#3495 fail-open、PTY 绕过、command_confirm 信任 LLM；QwenPaw #9243/#9244 governance / Tool Guard 规则失效。 |
| **凭据、环境与执行隔离** | Zeroclaw、PicoClaw、QwenPaw | Zeroclaw #12143 MCP stdio 继承守护进程完整环境变量；#12373 WebUI 只写凭据管理；PicoClaw #3494 PTY write/send-keys 绕过；QwenPaw `denied_tools` 不生效。共同诉求是“默认最小暴露 + 显式作用域”。 |
| **MCP 运行时可靠性** | Zeroclaw、PicoClaw | Zeroclaw 关注 MCP 子进程环境继承；PicoClaw #3481 关注 deferred MCP 工具按精确名称调用失败。MCP 正从“能接入”转向“安全隔离、按需 schema、精确路由”。 |
| **记忆/上下文可控与可扩展** | Zeroclaw、QwenPaw | Zeroclaw #13182 自存输入挤占 recall 槽、#12891 按 agent 关闭自动回忆；QwenPaw #9256 记忆模型选择器轮询、#9231 summary_model 可配置、#8376 PowerContext、#9154 可插拔会话存储。 |
| **Provider 生态与模型热切换** | Zeroclaw、PicoClaw、QwenPaw | Zeroclaw v0.9.1 新增 8 个 provider，并推进 V4 模型热切换 #13258/#13336；PicoClaw #3484 AI/ML API provider 诉求、#3471 同类 PR 已 stale；QwenPaw #9253 SiliconFlow `sk-` 前缀硬编码导致官方 key 被拒。 |
| **长任务生命周期与取消语义** | Zeroclaw、QwenPaw | Zeroclaw #13324 并行 delegate 超时后仍持续请求；QwenPaw #9257 100 轮上限后会话永久损坏、#9125 30s 空闲超时终止、#9195 达上限绕过总结。 |
| **通道合规与桌面端稳定性** | PicoClaw、Zeroclaw、QwenPaw | PicoClaw #3487 官方 WhatsApp Business Cloud API 缺失；Zeroclaw Telegram group trust；QwenPaw QQ/飞书附件静默失败、Windows/macOS 桌面端置顶与 PATH/杀软误报问题。 |
| **评审吞吐与积压治理** | Zeroclaw、PicoClaw、QwenPaw | Zeroclaw 49 条 PR 待合；QwenPaw 24 条待合、多条 `Close-and-review-later`；PicoClaw stale 关闭实用修复与功能 Issue。评审带宽比贡献量更稀缺。 |

---

## 5. 差异化定位分析

> 以下仅基于可得摘要项目；OpenClaw 及摘要失败项目不纳入差异结论。

| 项目 | 功能侧重 | 目标用户 | 架构/路线特征 | 当前阶段 |
|---|---|---|---|---|
| **Zeroclaw** | 安全收口、daemon、OIDC、RPC、MCP、Telegram 群组信任、多 provider | 安全敏感部署者、多通道/多用户场景 | daemon/runtime crate 拆分、schema V4、OIDC 授权、RPC 模型热切换；偏“运行时与安全基础设施” | 发布后消化，v0.9.2 与 v1.0 安全收口并行 |
| **PicoClaw** | 轻量个人 AI 助手、workspace/hook/exec 防护、MCP deferred 工具、多通道 | 个人用户、低配设备、语音助手、WhatsApp 商业场景 | hook/exec/workspace/skills 策略执行；MCP 延迟工具路由；偏“轻量个人助手 + 策略边界” | 安全审计集中暴露，维护吞吐不足，成熟度较低 |
| **QwenPaw** | 桌面端 + IM 机器人、ReAct Agent、记忆/检索/存储、Tool Guard、本地引擎 | 桌面用户、IM 常驻机器人、自托管/第三方 provider 用户 | ReAct 循环、记忆模型、可插拔会话存储、Console/本地引擎管理、provider 适配；偏“桌面+IM 一体化 Agent 工作台” | v2.3.1-beta.3 发布验证与回归修复，质量巩固但评审瓶颈明显 |

---

## 6. 社区热度与成熟度

- **高活跃、快速迭代 + 质量巩固：Zeroclaw、QwenPaw。**  
  Zeroclaw 贡献规模大（v0.9.1 533 commits/77 contributors），但 49 条 PR 待合，审核偏紧；QwenPaw 今日 60 项更新，beta.3 回归与安全治理 P0 并存，社区输入质量高但评审吞吐落后。
- **中低活跃、风险偏高：PicoClaw。**  
  今日仅 9 Issues/3 PR，安全类 Issue #3493-#3495 于同日集中出现且暂无 fix PR；实用修复 #3491/#3490 待合并，功能 Issue 出现 stale 关闭，维护响应是主要风险。
- **不可评估：OpenClaw、hermes-agent、AstrBot、DeepSeek Harness。**  
  摘要失败不等于项目不活跃，但本次无法纳入热度分层。OpenClaw 作为核心参照，需优先补采数据以恢复横向可比性。

成熟度判断：Zeroclaw 与 QwenPaw 已进入“发布纪律 + 安全/回归收口”阶段，但共同受制于评审产能；PicoClaw 仍处于安全边界补课阶段，社区互动和修复闭环偏弱。

---

## 7. 值得关注的趋势信号

1. **安全声明正从“文档承诺”变为“可验证契约”。** 三项目均出现配置被读取但未执行、hook fail-open、策略路径漂移等问题。开发者应建立统一策略执行入口、端到端安全测试与安全 Issue SLA。
2. **评审吞吐是当前开源智能体项目的稀缺资源。** Zeroclaw 49 条待合、QwenPaw 24 条待合，高风险 PR 长期滞留会放大 v1.0/正式版前的安全风险。建议高风险双人评审、XS/S 级 PR 快速通道、定期清理 `needs-author-action`。
3. **MCP 进入“隔离与路由”深水区。** 环境变量继承、PTY 注入、deferred 工具精确调用失败说明 MCP 不能只解决“接得上”，还要解决“默认最小权限、schema 按需加载、工具路由可预测”。
4. **记忆/上下文从功能点变为治理对象。** recall 槽位、按 agent 关闭自动回忆、summary_model 可配置、可插拔存储等诉求表明用户需要“可解释、可关闭、可追踪”的记忆行为，而非各通道行为不一致。
5. **Provider 生态需要准入标准与契约测试。** 多 provider、模型热切换、前缀兼容、Web UI 选择模型是共同需求；但 PicoClaw 同类 PR stale、QwenPaw key 前缀硬编码说明 provider 扩展需明确准入与兼容性测试。
6. **长任务生命周期设计成为 Agent 可靠性分水岭。** 取消传播、超时重试、迭代上限后的恢复、脏 transcript 隔离，直接影响成本、资源泄漏和会话可用性。
7. **通道合规与失败可见性并重。** WhatsApp 官方 API、Telegram 群组信任、QQ/飞书附件失败日志等信号说明：个人助手正从“能聊天”走向“可商用、可运维、可排障”。
8. **生态观测数据管道本身需统一口径。** 四个项目摘要失败会直接削弱横向判断；建议统一 24h Issues/PR/Release/contributors 快照标准，避免把“数据缺失”误判为“项目冷清”。

**对开发者的核心参考：** 优先做到安全默认、失败可见、取消语义完整、配置生效可验证、评审产能可扩展。能力扩张之后，可靠性与信任边界将决定个人 AI 助手项目的下一阶段竞争力。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目日报 · 2026-12-14

> 数据口径：GitHub 过去 24 小时事件快照 | 对比基准：2026-12-13

---

## 1. 今日速览

ZeroClaw 今日处于**高活跃、低合并**的发布后消化期。v0.9.1 携 533 个提交、77 位贡献者正式发布，引入 ZeroCode 对话转向（turn steering）、Telegram 群组信任及 8 个新模型/搜索提供者，并修复了一个 shell 路径检查安全公告。过去 24 小时 Issues 更新 31 条、PR 更新 50 条，但 PR 侧仅关闭 1 条、49 条仍在待合并状态，**合并吞吐显著低于提交活跃度**，维护者审核队列压力上升。安全与运行时隔离类议题（emergency-stop、MCP 环境继承、shell 越界）仍占据讨论核心，说明 v1.0.0 前的安全收口是当前主线。整体健康度：贡献端旺盛，审核端偏紧，需关注积压消化节奏。

---

## 2. 版本发布

### v0.9.1

- **发布类型**：功能 + 安全修复版本
- **规模**：533 commits / 77 contributors
- **亮点内容**：
  - **ZeroCode turn steering**：支持在对话进行中转向/纠偏，改善交互式 Agent 的控制粒度。
  - **Telegram group trust**：新增群组信任机制，适配多人群聊场景下的权限与信任边界。
  - **8 个新模型与 Web 搜索提供者**：扩大 provider 生态覆盖。
- **安全修复**：
  - 修复 shell 路径检查漏洞（[GHSA-c465-588p-7gpc](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-c465-588p-7gpc)），属于安全公告级修复，建议所有部署升级。
- **迁移注意事项**：
  - 涉及安全公告修复，建议优先升级；
  - 版本说明中部分内容被截断，完整破坏性变更（breaking changes）需以仓库 `CHANGELOG` / release 全文为准；
  - 与 #13332 相关：今日有报告指出 Stable 发布流水线在有 notes 缺失时可能发布"仅验证"版本，本次发布流程本身也应关注该 CI 缺陷（见第 5 节）。

---

## 3. 项目进展

今日 PR 侧合并/关闭数量极少（1/50），但可从中读出明确方向：

- **已关闭 PR #13286** — `feat(security): bind device OIDC grants to provider incarnations`
  https://github.com/zeroclaw-labs/zeroclaw/pull/13286
  属于 daemon 持有设备刷新工作的第 5 个切片，为 OIDC 授权在 provider 绑定变更（含崩溃后恢复）时提供持久化撤销能力。虽标记为 CLOSED 且无评论数据，但从标题与摘要看属于安全架构推进的一部分。

- **v0.9.2 预置工作正在并行推进**：
  - #13336 `fix(rpc): switch V4 agent models between turns`（v0.9.2 候选，XL，risk:high）— 在流式输出期间允许操作员切换单个 agent 的 V4 默认模型。
    https://github.com/zeroclaw-labs/zeroclaw/pull/13336
  - #13258 同步提出「在 v0.9.2 中支持切换 agent 模型与实时设置」。
    https://github.com/zeroclaw-labs/zeroclaw/issues/13258
  - #13363 `fix(doctor): pass the alias uri when probing a model provider` — 修复 #13361 的 models refresh 探测问题。
    https://github.com/zeroclaw-labs/zeroclaw/pull/13363

**整体推进评估**：v0.9.1 之后的开发节奏已切向 v0.9.2（schema V4、模型热切换、配置代际发布）与 v1.0.0 安全收口两条线；今日更偏"提交与评审并行累积"，而非大规模合并落地。

---

## 4. 社区热点

按评论数排序，今日讨论最集中的 Issue 如下：

| 排名 | Issue | 评论 | 核心诉求 |
|---|---|---|---|
| 1 | [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) Write-only WebUI 凭据管理与作用域密钥引用 | 8 | 密钥后端/目录、作用域凭据授予、工具权限 UI 与服务端强制契约 |
| 2 | [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) Roadmap to v1.0.0 | 8 | 发布顺序、目标日期、各版本定位（取代 FND-001 §6 旧版规划） |
| 3 | [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 拆分 zeroclaw-runtime 为更小 crate | 7 | 运行时解耦、模块归属决策、PR 排序与认领 |
| 4 | [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) emergency stop 仅为 CLI 状态文件、运行时无读取 | 7 | 急停契约真正生效（P1/risk:high） |
| 5 | [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505) 替换不再维护的 chrono / chrono-tz | 6 | RUSTSEC-2026-0543 / 0555 供应链安全 |
| 6 | [#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) Wazuh 调查工具（作用域凭据 + 净化证据） | 6 | SIEM 集成、复用授权与密钥引用 |

**背后诉求分析**：
1. **安全与凭据治理是第一优先级**——TOP1、TOP4、TOP5、TOP6 全部指向同一主题：密钥最小暴露、作用域授权、供应链依赖替换。这与 v1.0.0 路线图形成强关联。
2. **架构拆分成为长期工程**——#12697 的 crate 拆分讨论持续一周以上，反映 runtime 单体膨胀已影响迭代效率。
3. **路线图透明化**——#12712 获 1 个 👍，是唯一有正向反应的 Issue，说明社区在意版本节奏而非零散功能。

在 PR 侧，评论数据缺失（展示为 undefined），但按标签热度看，`risk:high / size:XL` 的安全类 PR（#12797、#9827、#11187、#11388）持续活跃更新，说明审查焦点集中在高风险改动上。

---

## 5. Bug 与稳定性

按严重程度排列（S1 为最高）：

### S1 — 工作流阻塞 / 凭据泄露

- **[#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) MCP stdio 服务器继承守护进程完整环境变量**
  暴露 provider keys、channel tokens、`ZEROCLAW_*` 覆盖项与审计签名密钥给第三方 stdio 代码。
  **Fix 状态**：已有 PR **[#12878](https://github.com/zeroclaw-labs/zeroclaw/pull/12878)** `fix(mcp): stop stdio servers inheriting the daemon environment`（OPEN，risk:medium）。
  ⚠️ 属于凭据泄露级别问题，建议优先评审合并。

- **[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) Cross-Platform Build 重试会拒绝成功兄弟目标的归档**
  CI 构建重试导致无关目标的原生插件检查失败。
  **Fix 状态**：暂无对应 PR。

### S2 — 功能退化

- **[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) OTP `gated_actions`、急停 `tool-freeze`/`domain-block`、`forbidden_commands` 均不生效，且 shell 路径检查可被竞态绕过**
  四项文档承诺的安全控制对工具调用无效，属安全/沙箱严重退化。**暂无独立 fix PR**，但与 #9390/#9802/#12797 同源。
- **[#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) Stable 可能在 notes 缺失时发布"仅验证"版本**
  v0.9.1 发布时就曾出现仅含 provenance 说明的首次发布。**暂无 fix PR**，建议作为发布门禁修复。
- **[#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) 并行 delegate worker 在 channel 轮次超时后继续运行**
  编排器丢弃 tool-loop future 但未取消 cancellation token，导致超时后仍持续发起 provider 请求。**暂无 fix PR**。
- **[#13319](https://github.com/zeroclaw-labs/zeroclaw/issues/13319) OTel LLM 指标包含高基数 per-call 属性**
  `zeroclaw.turn_id`、`duration_s` 作为 metric attribute 会导致指标爆炸。**暂无 fix PR**。
- **[#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) Forgejo Git channel 在 PR 评论中静默丢弃 @mentions**
  轮询 30s、`mention_only=true` 下提及无法触达 agent。**暂无 fix PR**。
- **[#13182](https://github.com/zeroclaw-labs/zeroclaw/issues/13182) 自动保存的 CLI 输入挤占 `recall_limit=1` 的唯一记忆位置**
  **已有 fix PR [#13317](https://github.com/zeroclaw-labs/zeroclaw/pull/13317)** `fix(memory): keep autosaved input from taking the recall slots`。
- **[#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) `models refresh` 无法探测带自定义 uri 的 anthropic 家族别名**
  报 `auth/access — API key prefix mismatch`。
  **已有 fix PR [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363)**。

### 已关闭

- **[#12173](https://github.com/zeroclaw-labs/zeroclaw/issues/12173) Lark 卡片分块在 UTF-8 多字节边界内时分片 panic（S2，已关闭）** ✅
  https://github.com/zeroclaw-labs/zeroclaw/issues/12173

**稳定性小结**：S1 两项（#12143 有 fix、#13333 无 fix），S2 中 #13331 属文档承诺失效型安全 bug，需纳入 v1.0.0 安全收口清单。

---

## 6. 功能请求与路线图信号

结合已有 PR 与路线图 issue，判断如下：

### 高概率进入 v0.9.2 / v1.0.0

| 需求 | Issue | 配套 PR / 信号 | 判断依据 |
|---|---|---|---|
| V4 模型热切换 | [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | **#13336**（v0.9.2 候选） | 明确标注 v0.9.2 target、schema V4 |
| 规范配置代际发布 + 逐目标应用结果 | [#10892](https://github.com/zeroclaw-labs/zeroclaw/issues/10892) | 已 accepted、in-progress | 版本标签 `status:accepted` |
| 急停契约完整落地 | [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) / [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | **#12797**（phase 1） | P1/risk:high，v1.0.0 前置 |
| 运行时 crate 拆分 | [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 相关 PR #13334、#13360 | 已在执行拆分 |
| 密钥作用域引用 / WebUI 只写凭据 | [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 等待 RFC 投票 | 评论数最高，但依赖 RFC |

### 讨论中、可能后置

- **[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217)** OpenAI 兼容 `image_gen` 端点（含自托管）— 有明确场景但无配套 PR。
- **[#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345)** SOP cron 触发器的 IANA 时区 — 与既有 cron 能力对齐，实现成本低。
- **[#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287)** 对模型提供商请求中的个人身份号码做可选脱敏 — 隐私合规诉求，尚无 PR。
- **[#13301](https://github.com/zeroclaw-labs/zeroclaw/issues/13301)** 向 Keenable 搜索传递可选 `objective` — 单工具增强，小改动。
- **[#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891)** 按 agent 关闭自动记忆回忆 — 与 #13182、#13269、#13268 构成"记忆可控性"议题簇，正在升温。

---

## 7. 用户反馈摘要

从 Issues 评论与摘要中提炼的真实反馈：

**不满意 / 痛点集中区：**

1. **"安全控制存在文档与现实鸿沟"**
   #9390、#9802、#13331 反复指出现有文档承诺的急停、`gated_actions`、`forbidden_commands` 在实际工具调用路径上不生效。用户（@belumume、@Audacity88、@Android-Login-Analysis）均以逐行核对 HEAD 的方式举证，说明**用户对安全声明的可信度高度敏感**，文档承诺未兑现会直接损害信任。

2. **"凭据暴露面过大"**
   #12143（S1）与 #12373 同时指向密钥治理：MCP 子进程继承全量环境、WebUI 缺乏只写凭据管理。用户 @IftekharUddin、@CastelloBrancoTecnologia 的诉求是**"默认最小暴露 + 显式作用域授予"**。

3. **"长任务取消不彻底"**
   #13324 反映超时后并行 delegate 仍持续产生 provider 请求，用户关注的是**成本与资源泄漏**，而非单纯功能。

4. **"记忆系统行为不可控"**
   #13182（自存输入挤占召回槽）、#12891（无法按 agent 关闭自动回忆）、#13268（WebSocket 无法退出整合）、#13269（整合缺少可追踪 turn id）形成一组反馈：用户希望在 CLI、WebSocket、channel 多路径下**统一且可解释的记忆行为**，而非各路径行为不一致。

**满意 / 正向信号：**

- v0.9.1 的 533 commits / 77 contributors 规模、8 个新 provider、ZeroCode turn steering 被视为实质性扩展，社区对 provider 生态扩张反应积极。
- #12712 路线图 issue 获得唯一 1 个 👍，说明**版本规划的公开化获得认可**，比零散功能更受关注。

---

## 8. 待处理积压

以下条目长期未关闭或长期挂起，建议维护者优先排期：

| 条目 | 类型 | 创建时间 | 当前状态 | 建议 |
|---|---|---|---|---|
| [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) emergency stop 仅为 CLI 状态文件 | Bug / P1 / risk:high | **2026-07-26**（约 4.5 个月） | OPEN，7 评论 | 已有 #12797 phase 1 在推，建议明确 v1.0.0 关闭里程碑 |
| [#9336](https://github.com/zeroclaw-labs/zeroclaw/issues/9336) Web Dashboard 渲染 TodoWrite plan 事件 | Feature / `status:parking-lot` | **2026-07-24**（约 4.7 个月） | OPEN，1 评论 | 已 parked，建议给出"重启条件" |
| [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) 急停对 in-flight/网络操作完整强制 | RFC / risk:high | **2026-08-07**（约 4.2 个月） | OPEN，`status:blocked` | 与 #9390 捆绑推进 |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) 会话级持久 prompt 附件 | PR / size:XL / risk:high | **2026-08-27**（约 3.5 个月） | OPEN，标签极多 | 高复杂度，建议拆分或明确 reviewer |
| [#9827](https://github.com/zeroclaw-labs/zeroclaw/pull/9827) 阻止 shell 子进程逃逸已验证的隔离 | PR / risk:high | **2026-08-07**（约 4.2 个月） | OPEN，`needs-author-action` | 安全类，作者需回应 |
| [#11187](https://github.com/zeroclaw-labs/zeroclaw/pull/11187) 在应用层构建 DefaultCapabilities | PR / size:XL / risk:high | **2026-09-26**（约 2.7 个月） | OPEN，`needs-author-action` | 与 #11174 堆叠，需 review 推进 |
| [#11388](https://github.com/zeroclaw-labs/zeroclaw/pull/11388) 屏蔽 URL 中携带的凭据 | PR / size:XL | **2026-10-01**（约 2.5 个月） | OPEN | 安全相关，建议尽快评审 |

**积压观察**：7–9 月创建的高风险 PR（#9827、#11187、#10407、#11388）均停留在 `needs-author-action` 或待审状态，且都是 `risk:high`/`size:XL` 级改动。今天 49 条 PR 待合并、仅 1 条关闭，进一步说明**审核带宽是当前瓶颈**，而非贡献不足。建议引入"高风险 PR 双人评审 + 定期清理 needs-author-action"机制，避免 v1.0.0 前的关键安全补丁长期滞留。

---

> **数据说明**：本日报基于 2026-12-14 抓取的 GitHub 快照生成，PR 评论数在源数据中显示为 `undefined`，故社区热点部分以 Issue 评论数为主要排序依据。v0.9.1 release 说明原文有截断，完整迁移事项请以仓库 release 页面为准。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-14）

## 1. 今日速览

- 过去24小时 Issues 更新 **9 条**（新开/活跃 8、关闭 1），PR 更新 **3 条**（待合并 2、合并/关闭 1），**0 个新版本**。
- 今日重点由 **安全/策略绕过类报告**主导：#3493、#3494、#3495 均于 12-14 新开，且指向同一提交 `bbf6893`，呈现集中安全审计特征；另有 #3479、#3480、#3492 涉及 workspace、hook、exec 等防护不一致问题。
- PR 侧无明确代码合并落地：唯一关闭项 [#3471](https://github.com/sipeed/picoclaw/pull/3471) 为 stale 关闭；[#3491](https://github.com/sipeed/picoclaw/pull/3491)、[#3490](https://github.com/sipeed/picoclaw/pull/3490) 两个实用修复仍待合并。
- 社区互动偏弱：最高评论数仅 **3**，👍 均为 **0**；但 AI/ML API provider、MCP 延迟工具精确调用、WhatsApp 官方通道等诉求具有明确场景。
- **健康度判断：活跃度中等偏低，风险偏高。** 外部贡献仍在，但维护吞吐与安全响应速度是当前关键观察点。

## 2. 版本发布

今日无新版本发布（0 个），无破坏性变更与迁移注意事项。

## 3. 项目进展

今日代码合并层面推进有限，未看到明确 merged PR；主要进展为待审修复与 stale 清理。

| 条目 | 状态 | 进展与影响 |
|---|---|---|
| [#3471 feat(providers): add LLMTR as an OpenAI-compatible provider](https://github.com/sipeed/picoclaw/pull/3471) | CLOSED / stale | 关闭但未见合并迹象。provider 扩展类 PR 以 stale 收尾，说明此类功能可能面临维护带宽或准入标准问题。 |
| [#3491 fix(fileutil): avoid temporary file collisions during concurrent writes](https://github.com/sipeed/picoclaw/pull/3491) | OPEN | 修复并发写入同一目录时 `file exists` 失败，作者在 macOS 并发写测试中复现。若合并，可提升文件工具并发稳定性。 |
| [#3490 fix(skills): count description characters consistently on import and discovery](https://github.com/sipeed/picoclaw/pull/3490) | OPEN | 修复技能描述按字节截断导致中文/UTF-8 字符丢失问题；涉及 342 个中文字符描述消失场景，属于 Unicode 正确性修复。 |

**整体判断：** 今日项目向前迈进幅度较小。两个待合并 PR 均为高实用性 bug fix，但安全类 Issue 暂未看到关联 fix PR；维护者需在“安全修复优先”与“外部 PR 吞吐”之间尽快排期。

## 4. 社区热点

| 排名 | 条目 | 互动 | 诉求分析 |
|---|---|---|---|
| 1 | [#3484 [Feature] Add AI/ML API as a named OpenAI-compatible provider](https://github.com/sipeed/picoclaw/issues/3484) | 3 评论，OPEN | AI/ML API 团队希望作为命名 OpenAI-compatible provider 接入，强调 10,000+ 模型、MCP 工具与 400k+ 用户。诉求是降低 provider 配置成本、支持 Web UI 选择模型。 |
| 2 | [#3481 [stale] [Feature] Allow exact-name calls to deferred MCP tools](https://github.com/sipeed/picoclaw/issues/3481) | 3 评论，CLOSED / stale | 语音助手场景中，模型已发出正确 MCP 工具名，但因 deferred tool schema 不在请求中而失败。该 Issue 有明确使用场景却被 stale 关闭，可能造成反馈流失。 |
| 3 | [#3480 [BUG] Guards cover less than the docs suggest](https://github.com/sipeed/picoclaw/issues/3480) / [#3479 [BUG] Workspace and path checks can be left](https://github.com/sipeed/picoclaw/issues/3479) | 各 2 评论，OPEN | 关注 workspace 限制、MCP 工具、子进程隔离、edit/append、exec deny pattern 等防护覆盖不一致。背后是“文档承诺 vs 实际策略执行”的信任问题。 |
| 4 | [#3487 [stale] [Feature] WhatsApp Business Cloud API (official Meta) channel](https://github.com/sipeed/picoclaw/issues/3487) | 1 评论，OPEN / stale | 现有 WhatsApp 通道为非官方 WebSocket/whatsmeow 路径，缺少 Meta 官方 Business Cloud API，影响商业与合规场景。 |

**热点结论：** 今日讨论量不高，但议题集中在 provider 生态、MCP 运行时可靠性、安全策略一致性和官方通道合规四类，均与个人 AI 助手实际部署强相关。

## 5. Bug 与稳定性

今日未见到明确崩溃/回归报告，主要风险为**安全策略绕过与防护不一致**。以下按严重程度排列；截至数据快照，未见关联 fix PR。

| 严重度 | 条目 | 问题摘要 | Fix PR |
|---|---|---|---|
| 高 | [#3495 Security/Bug: Fail-Open HookManager.BeforeTool](https://github.com/sipeed/picoclaw/issues/3495) | `BeforeTool` policy interceptor 在 hook 崩溃/错误/5s 超时时忽略 `!ok` 并继续执行，属于 fail-open，CWE-636/CWE-863。 | 未见 |
| 高 | [#3494 Security/Bug: ExecTool PTY write/send-keys Bypass & Unscoped globalSessionManager](https://github.com/sipeed/picoclaw/issues/3494) | `allowRemote` 与 `guardCommand` 仅覆盖 `action="run"`，`write`/`send-keys` 可向后台 PTY 注入命令；globalSessionManager 作用域问题。 | 未见 |
| 高 | [#3493 Security/Bug: Model-Controlled command_confirm + Hookless CronTool.ExecuteJob](https://github.com/sipeed/picoclaw/issues/3493) | 信任 LLM 提供的 `command_confirm: true` 覆盖 `allow_command=false`；CronTool 执行任务缺少 hook 约束，CWE-862。 | 未见 |
| 高 | [#3492 [BUG] Six settings that do not hold in v0.3.1](https://github.com/sipeed/picoclaw/issues/3492) | workspace 上下文文件可经链接逃逸、`web_fetch` 私有主机过滤未覆盖 exec、hook 超时放行、热重载无 hook、`tools.web.enabled:false` 未完全生效等六项设置问题。 | 未见 |
| 高 | [#3480 Guards cover less than the docs suggest](https://github.com/sipeed/picoclaw/issues/3480) | workspace 限制不适用于 MCP 工具；子进程隔离不适用于 `edit_file`/`append_file`；exec deny pattern 在命令加引号后可绕过。 | 未见 |
| 高 | [#3479 Workspace and path checks can be left](https://github.com/sipeed/picoclaw/issues/3479) | allow-path 兄弟路径、符号链接目录、shell 前 swap、`.git` pointer 等路径检查可被绕过。 | 未见 |
| 中 | [#3491 fix(fileutil): avoid temporary file collisions during concurrent writes](https://github.com/sipeed/picoclaw/pull/3491) | 并发写入临时文件碰撞导致 `file exists`；作者在 macOS 复现。 | PR 自身待合并 |
| 中 | [#3490 fix(skills): count description characters consistently on import and discovery](https://github.com/sipeed/picoclaw/pull/3490) | 技能描述按字节 1,024 截断，可能截断 UTF-8 字符；中文描述 342 字符时从列表消失。 | PR 自身待合并 |

**稳定性判断：** 安全类 Issue 集中且严重度高，当前无 fix PR 关联，是今日最大项目风险。建议维护者优先 triage #3495、#3494、#3493，并确认 #3479/#3480/#3492 是否属于同一批策略执行缺陷。

## 6. 功能请求与路线图信号

| 功能请求 | 链接 | 纳入下一版本可能性 | 判断依据 |
|---|---|---|---|
| AI/ML API 作为命名 OpenAI-compatible provider | [#3484](https://github.com/sipeed/picoclaw/issues/3484) | 中低 | 与 [#3471](https://github.com/sipeed/picoclaw/pull/3471) 同类，但 #3471 已 stale 关闭；说明 provider 扩展有需求，但维护准入或带宽存疑。 |
| WhatsApp Business Cloud API 官方通道 | [#3487](https://github.com/sipeed/picoclaw/issues/3487) | 中低 | 商业/合规价值高，但集成量大；当前已 stale，短期进入下一版本概率较低，更适合放入中长期路线图。 |
| 允许 deferred MCP tools 的精确名称调用 | [#3481](https://github.com/sipeed/picoclaw/issues/3481) | 低-中 | 已有明确语音助手场景，但 Issue 被 stale 关闭；若 MCP 可靠性成为版本重点，可考虑重开并设计 schema 按需加载策略。 |

**路线图信号：** 若下一版本以稳定性为导向，更可能优先纳入 [#3491](https://github.com/sipeed/picoclaw/pull/3491)、[#3490](https://github.com/sipeed/picoclaw/pull/3490) 及安全修复，而非上述功能请求。provider 与官方通道类需求需要维护者明确准入标准，否则容易重复出现 stale。

## 7. 用户反馈摘要

- **Provider 配置与生态接入：** AI/ML API 团队表示已有 400k+ 用户，PicoClaw 用户持有 key 后需要能配置 chat model 并在 Web UI 选择；当前命名 provider 接入体验仍是痛点。[#3484](https://github.com/sipeed/picoclaw/issues/3484)
- **MCP 延迟工具在真实语音助手场景中不可用：** 用户在旧 Android 手机上运行语音助手，将 TV MCP 工具设为 deferred 以控制 schema 体积；模型发出正确工具名后仍调用失败，说明运行时路由与 schema 加载存在缺口。[#3481](https://github.com/sipeed/picoclaw/issues/3481)
- **官方 WhatsApp 通道缺失影响商业部署：** 现有两条非官方路径无法满足 Meta 官方 Business Cloud API 的合规与业务需求。[#3487](https://github.com/sipeed/picoclaw/issues/3487)
- **安全策略“文档承诺与实际执行不一致”：** 多条报告指出 workspace、hook、exec、MCP、cron 等路径存在绕过或 fail-open，用户对默认安全边界的信任受损。[#3495](https://github.com/sipeed/picoclaw/issues/3495) [#3494](https://github.com/sipeed/picoclaw/issues/3494) [#3493](https://github.com/sipeed/picoclaw/issues/3493) [#3492](https://github.com/sipeed/picoclaw/issues/3492)
- **并发与 Unicode 细节问题：** 并发写入临时文件碰撞导致 `file exists`；中文技能描述因按字节截断而消失或出现半截 UTF-8 字符。[#3491](https://github.com/sipeed/picoclaw/pull/3491) [#3490](https://github.com/sipeed/picoclaw/pull/3490)
- **满意度信号：** 今日数据中未见到明确正向反馈；不满意主要集中在安全策略一致性、Unicode/并发细节和官方通道缺失。

## 8. 待处理积压

| 条目 | 状态/积压情况 | 建议 |
|---|---|---|
| [#3479](https://github.com/sipeed/picoclaw/issues/3479) / [#3480](https://github.com/sipeed/picoclaw/issues/3480) | 2026-11-29 创建，OPEN，各 2 评论，已约 15 天 | 高严重度安全/路径绕过问题，建议优先 triage 并给出是否重复、修复计划。 |
| [#3484](https://github.com/sipeed/picoclaw/issues/3484) | 2026-12-02 创建，OPEN，3 评论 | provider 生态需求明确，但同类 PR #3471 已 stale；建议维护者给出准入结论，避免重复贡献流失。 |
| [#3487](https://github.com/sipeed/picoclaw/issues/3487) | 2026-12-06 创建，OPEN / stale，1 评论 | 官方 WhatsApp 通道需求明确但集成量大；建议标记 roadmap 或说明暂不接受原因。 |
| [#3492](https://github.com/sipeed/picoclaw/issues/3492) | 2026-12-13 创建，OPEN，0 评论 | 六项设置失效，影响默认安全承诺；建议尽快确认与 #3479/#3480/#3495 的关联。 |
| [#3493](https://github.com/sipeed/picoclaw/issues/3493) / [#3494](https://github.com/sipeed/picoclaw/issues/3494) / [#3495](https://github.com/sipeed/picoclaw/issues/3495) | 2026-12-14 新开，OPEN，0 评论 | 虽非长期积压，但严重度高且同日集中出现；建议当日/次日完成安全 triage。 |
| [#3491](https://github.com/sipeed/picoclaw/pull/3491) / [#3490](https://github.com/sipeed/picoclaw/pull/3490) | 2026-12-12 创建，OPEN，待合并 | 两个小而明确的修复，建议安排 review；尤其 #3490 涉及中文/UTF-8 用户可见问题。 |
| [#3481](https://github.com/sipeed/picoclaw/issues/3481) | CLOSED / stale，但已有 3 评论与明确场景 | 建议维护者复核 stale 是否误关；若场景成立，可重开并转为 MCP 可靠性设计议题。 |

**维护者关注优先级建议：** 安全 Issue 集群（#3493-#3495、#3479/#3480/#3492） > 待审修复 PR（#3491/#3490） > provider/官方通道功能决策（#3484/#3487） > stale 误关复核（#3481）。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报
**日期：2026-12-14　数据窗口：过去 24 小时　数据源：GitHub agentscope-ai/QwenPaw**

---

## 1. 今日速览

今日项目维持**高强度活跃**：Issues 更新 31 条、PR 更新 29 条，合计 60 项变更，且无新版本发布，属于典型的“版本间隙高吞吐修复期”。活动重心明显偏向 **v2.3.1-beta.3 的发布验证与回归修复**，同时出现一批**安全治理（governance / Tool Guard）规则失效**的高危缺陷，值得优先处置。维护侧今日关闭了 8–9 条历史 Issue（最早可追溯到 2026-05），显示 backlog 清理正在进行；但 PR 侧仅 5 条合并/关闭、24 条待合并，**评审吞吐明显落后于提交速度**，是当前最主要的健康度风险点。平台相关（Windows / macOS 桌面端）问题占今日新增缺陷的近半数，桌面端仍是稳定性短板。

| 指标 | 今日数值 | 备注 |
|---|---|---|
| Issues 更新 | 31 | 新开/活跃 22，已关闭 9（关闭率 29%） |
| PR 更新 | 29 | 待合并 24，已合并/关闭 5（处理率 17%） |
| 新版本发布 | 0 | v2.3.1 发布说明 PR 已关闭，临近发版 |
| 活跃度评估 | **高** | 提交量健康，评审环节形成瓶颈 |

---

## 2. 项目进展

今日合并/关闭的 PR 数量有限（5 条），但均指向即将到来的 **v2.3.1 正式版**与若干高优先级回归修复。

| PR | 类型 | 推进内容 |
|---|---|---|
| [#9262](https://github.com/agentscope-ai/QwenPaw/pull/9262) | 已关闭 | `chore: update the release notes for v2.3.1` —— 发布说明更新，是 v2.3.1 进入收尾阶段的强信号 |
| [#9263](https://github.com/agentscope-ai/QwenPaw/pull/9263) | 已关闭（Close-and-review-later） | 修复 ReAct 循环在 100 轮上限后写入的 hint block 破坏 `Msg` 校验、导致会话**永久不可用**的问题；对应 Issue [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) |
| [#9261](https://github.com/agentscope-ai/QwenPaw/pull/9261) | 已关闭（Close-and-review-later） | 修复 ReMeLight 记忆模型选择器因 `onPick` 内联导致每渲染重建、`/api/models` 约 100ms 轮询不收敛的问题；对应 Issue [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) |

**评估：** 两条回归修复均被标记为 `Close-and-review-later`，即**已关闭但可能重新提交**，说明修复方向被认可、但实现尚未达到合入标准。项目今日的净前进量约为“发布说明就绪 + 2 个高优先级缺陷方案定型”，实际代码净增量偏低。桌面端工具链方向仍有两条小修复在队列中（[#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) 修复 macOS Finder 启动导致 Homebrew 不在 PATH、[#9215 相关](https://github.com/agentscope-ai/QwenPaw/issues/9215)）。

---

## 3. 社区热点

今日评论热度整体偏低（最高 4 条评论），说明讨论未形成大规模争议，但**问题密度集中在少数几个主题**：

1. **[#7660 [CLOSED] Installation failed](https://github.com/agentscope-ai/QwenPaw/issues/7660)（4 条评论，今日热度第一）**
   创建于 2026-09-10、今日关闭，附截图但无文字描述。反映的是**安装环节的长期悬案**，属于典型的“用户无法自助描述、靠截图对话”的低效排障场景，建议维护者补充安装失败的标准排查清单。

2. **[#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) / [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) 安全治理规则失效（各 2 条评论，但严重度最高）**
   同一作者系统性地报告：cron 任务绕过治理、`denied_tools` 不生效、`agent.json` 的 `security` 段被忽略、`policy.yaml` 解析异常；以及 HIGH 级发现被覆盖、自定义规则漏掉 `append_file`、规则路径漂移。**诉求本质是“文档承诺的安全能力与实际执行不一致”**，对个人 AI 助手类项目而言，这是信任层面的核心问题。

3. **[#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) / [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) / [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) 回合生命周期问题簇**
   同一批用户围绕“流式超时 30 秒后不重试”“100 轮迭代上限只输出 reason 字符串”“上限后会话永久损坏”连续反馈，指向 **Agent 循环的终止与恢复语义缺少设计**。这是今日最具体系价值的一组反馈。

4. **[#8560](https://github.com/agentscope-ai/QwenPaw/issues/8560)（3 条评论，已关闭）桌面窗口强制置顶**，覆盖全屏应用；**[#6775](https://github.com/agentscope-ai/QwenPaw/issues/6775)（3 条评论，已关闭）Windows 版被 Malwarebytes 报 Trojan Loader**，用户明确表示“在得到回复前先卸载”。二者均属**桌面端体验/信任类**问题，今日集中关闭，说明维护者做了针对性答复。

---

## 4. Bug 与稳定性

按严重程度排序（P0 安全 / P1 阻断 / P2 功能受损 / P3 体验）：

| 级别 | 问题 | 影响 | Fix PR 状态 |
|---|---|---|---|
| **P0** | [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) 四项安全设置完全无效 | cron 绕过治理、`denied_tools` / `agent.json security` / `policy.yaml` 均不生效，本应被拒绝的工具调用可执行 | ❌ 无 |
| **P0** | [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) Tool Guard 与治理规则失效 | HIGH 级发现被覆盖、规则漏匹配 `append_file`、规则路径漂移 | ❌ 无 |
| **P1** | [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) 会话在 100 轮上限后永久损坏 | 持久化的 hint block 使后续每次请求 `Msg` 校验失败，会话彻底不可用（数据级损坏） | ⚠️ [#9263](https://github.com/agentscope-ai/QwenPaw/pull/9263) 已关闭待重提 |
| **P1** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) 孤儿 transcript 行导致整个工作区无法启动 | `transcript_catalog.db` 中一条记录对应文件缺失即 HTTP 500，**单点脏数据放大为全局不可用** | ❌ 无 |
| **P1** | [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) usage 字段为 null 时 `ValidationError` | 经 `agent2api` provider 的**每一轮**对话都失败，含最简单的“你好” | ❌ 无 |
| **P1** | [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) 输出部分内容后 30s 空闲超时即终止回合 | 已输出过内容则不重试，回合以通用客户端错误结束 | ❌ 无 |
| **P2** | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ 通道附件下载失败被静默吞掉 | 四条失败路径全部 `return None`、零日志，用户看到“机器人装死” | ❌ 无 |
| **P2** | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) / [#9258](https://github.com/agentscope-ai/QwenPaw/issues/9258) v2.3.1-beta.3 输入框发送后文本残留 | 回归自 #9033，慢模型下表现为“输入永不消失” | ✅ [#9260](https://github.com/agentscope-ai/QwenPaw/pull/9260) OPEN |
| **P2** | [#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249) 同一 chunk 被两种 URL 加载，打开历史会话白屏 | Platform 托管入口整页崩溃（`Cannot destructure property 'v'`），web app 入口正常 | ❌ 无 |
| **P2** | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) 记忆模型选择器 100ms 轮询不收敛 | 设置页模型选择器永远加载不完 | ⚠️ [#9261](https://github.com/agentscope-ai/QwenPaw/pull/9261) 已关闭待重提 |
| **P2** | [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) SiliconFlow 内置 provider 硬编码 `api_key_prefix="sk-"` | 官方 `pk-` 开头的 Key 被表单直接拒绝，用户无法接入 | ❌ 无 |
| **P2** | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) macOS 本地 Whisper 显示 `ffmpeg: disabled` | 后端 PATH 未包含 `/opt/homebrew/bin`，Homebrew 安装的 ffmpeg 永远找不到 | ✅ [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) OPEN |
| **P2** | [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188) repeat-until 调度拒绝“UTC deadline + 本地 start” | cron 调度校验逻辑错误 | ❌ 无 |
| **P3** | [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) IterationGate 达上限后绕过最终总结 | 用户只看到 `Max iterations (100) reached` | ❌ 无（与 #9263 同源） |
| **P3** | [#9175](https://github.com/agentscope-ai/QwenPaw/issues/9175) 空闲聊天键盘 smoke 测试过早断言 | CI 偶发失败，影响合并信心 | ❌ 无 |

**小结：** 今日 P0/P1 共 6 项，其中 4 项（#9243、#9244、#9215、#9077）**完全无 fix PR**。安全治理类问题的共同特征是“配置被读取但未被执行”，建议维护者从统一的策略执行入口做一次端到端验证，而非逐个修补。此外 [#9208](https://github.com/agentscope-ai/QwenPaw/issues/9208)（v2.3.1-beta.3 安装验证，2026-12-11 12:30 UTC 截止）截至今日仍为 OPEN 且 **0 条评论**，与今日多条 beta.3 回归问题形成呼应，**建议在正式发版前补齐该验证门禁**。

---

## 5. 功能请求与路线图信号

| 需求 | 内容 | 路线图判断 |
|---|---|---|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | 让 scroll continuation-summary 的模型可配置（新增 `summary_model` 或复用 `decision_model`） | **高概率纳入**。同一子系统（decision compaction）已有可配置先例，改动面小、逻辑一致，属于“补齐一致性”的低风险增强 |
| [#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) | 离线图像编辑工具插件（resize / crop / rotate / convert / compress） | **中高概率**。与项目正在推进的插件化方向一致（见 [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) 可插拔会话存储），且明确不依赖外部图像 API，符合个人助手的本地化定位 |
| [#9240](https://github.com/agentscope-ai/QwenPaw/issues/9240) | 模板化的 feature 请求（正文为空） | 无效报告，建议维护者补充分诊机器人引导 |
| [#4086](https://github.com/agentscope-ai/QwenPaw/issues/4086)（已关闭） | 备份功能支持定时自动备份 | 关闭可能意味着已排期或已有替代方案，可作为版本说明中的观测点 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | Console 端本地引擎 / GPU / 自动更新控制（三 PR 堆叠特性） | **大版本级特性**，已在评审中近 5 周，落地将显著提升桌面端自管理能力 |

**路线图主轴判断：** 从 [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472)（重排序模型中心）、[#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376)（PowerContext 记忆后端）、[#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)（可插拔会话存储）到 [#8786](https://github.com/agentscope-ai/QwenPaw/pull/8786)（ReMe 升级）可见，**记忆/检索与存储的可扩展性是当前最主要的功能投资方向**；同时 [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 系列表明**本地推理引擎管理**是下一条主线。

---

## 6. 用户反馈摘要

**痛点（不满意）**
- **安装与更新体验是首要摩擦点。** [#7660](https://github.com/agentscope-ai/QwenPaw/issues/7660) 安装失败仅靠截图沟通；[#6380](https://github.com/agentscope-ai/QwenPaw/issues/6380)（已关闭）用户实测 NAS + 机械硬盘更新耗时约 **1.5 小时**，SSD 仅 5–10 分钟，期间系统基本不可用。对高频 bugfix 迭代而言，这是结构性劝退因素。
- **安全承诺与实现不一致带来信任风险。** [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)/[#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) 的报告者做了细致的逐条复现，措辞克制但指向明确：文档描述的四项防护均未生效。此类用户是高价值贡献者，响应速度直接影响留存。
- **桌面端“打扰感”问题。** [#8560](https://github.com/agentscope-ai/QwenPaw/issues/8560) 主窗口强制置顶，遮挡全屏视频、游戏、演示文稿，属于典型的“助手抢占用户注意力”反模式。
- **静默失败比报错更伤体验。** [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) 明确指出根因是四条失败路径全部静默 `return None`、日志无任何 ERROR/WARNING，“无从判断是权限、网络、代理还是载荷形状问题”。

**使用场景（真实画像）**
- **IM 渠道深度使用**：QQ（图片/附件）、飞书（macOS 崩溃）、Console 多入口并存，说明用户已把 QwenPaw 当作常驻消息机器人而非一次性工具。
- **低配/自托管环境**：NAS + HDD、Docker 部署（[#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)）、Linux pip venv（[#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257)）、AgentScope Platform 托管入口（[#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249)），部署形态高度分散。
- **第三方模型/中转 provider 是主流用法**：`commandcode:deepseek-v4.1-flash`、`agent2api:deepseek-web`、SiliconFlow 国内外双端点，用户对 provider 兼容性极为敏感。
- **长任务/深度 Agent 循环**：`max_iters = 100` 被实际触发，说明用户在做复杂多步任务，而非简单问答。

**满意（正面信号）**
- [#6775](https://github.com/agentscope-ai/QwenPaw/issues/6775) 用户在被杀软误报后仍表示 “I love your work. Thanks for all you do.”，并在等待团队回复期间主动沟通而非直接流失，**社区 goodwill 良好**。
- 多份高质量 Bug 报告（#9243、#9244、#9125、#9215）包含完整根因分析与代码定位，说明**核心用户群具备贡献能力**，维护者应主动邀请其提交 PR。

---

## 7. 待处理积压

**长期未合并 PR（评审瓶颈）**

| PR | 开启时间 | 已滞留 | 说明 |
|---|---|---|---|
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | 2026-10-22 | ~53 天 | `first-time-contributor` + XXXL，PowerContext 记忆后端；新贡献者的大 PR 长期悬置，**极易导致贡献者流失** |
| [#8467](https://github.com/agentscope-ai/QwenPaw/pull/8467) | 2026-10-28 | ~47 天 | agentscope 升级至 2.0.11，基础依赖升级滞留过久会阻塞其他修复 |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | 2026-10-28 | ~47 天 | XXXL，重排序模型中心 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 2026-11-09 | ~35 天 | XL，三 PR 堆叠特性的最后一环，前序 PR 未合入即阻塞 |
| [#8786](https://github.com/agentscope-ai/QwenPaw/pull/8786) | 2026-11-17 | ~27 天 | XS 级依赖升级，修复 Windows 记忆标签索引 503（#8580）；**体量最小却滞留最久，性价比最高的合入项** |

**长期未关闭 Issue**

- [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)（2026-08-08，~128 天）macOS ffmpeg PATH 问题——今日已有对应修复 PR [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212)，建议合并后同步关闭。
- [#9208](https://github.com/agentscope-ai/QwenPaw/issues/9208)（2026-12-11，**截止时间已过 3 天**，0 评论）v2.3.1-beta.3 安装验证门禁未闭环，与今日多条 beta.3 回归问题直接相关，**建议今日内明确结论**。

**流程性提醒**

1. **评审吞吐需扩容。** 24 条待合并 vs 5 条已处理，且 5 条中 3 条为 `Close-and-review-later`，实际净合入可能更低。建议对 XS/S 级 PR（如 #8786、#9212、#9250、#9254、#9252、#9251）设立快速通道。
2. **安全类 Issue 应有 SLA。** #9243/#9244 涉及安全边界，两日无 fix 方案将放大风险敞口。
3. **无效 Issue 分流。** [#9239](https://github.com/agentscope-ai/QwenPaw/issues/9239)/[#9240](https://github.com/agentscope-ai/QwenPaw/issues/9240)/[#9241](https://github.com/agentscope-ai/QwenPaw/issues/9241)/[#9242](https://github.com/agentscope-ai/QwenPaw/issues/9242) 为同一用户提交的四条空模板 Issue，占用今日 13% 的 Issue 更新量，建议完善模板必填校验。

---

**总体健康度评价：** 社区输入侧非常健康（高质量报告、明确的真实场景、良好的社区氛围），**瓶颈集中在维护侧的评审与安全响应**。若能在 v2.3.1 正式发布前清理安全治理类缺陷并消化 5 条以上积压 PR，本轮迭代的净收益将显著改善。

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