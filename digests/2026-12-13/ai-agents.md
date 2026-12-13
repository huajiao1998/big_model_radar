# OpenClaw 生态日报 2026-12-13

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-13 09:20 UTC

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
**日期：2026-12-13**  
**数据口径提醒：** 本文 Issue/PR 数为“今日更新数”而非仓库总量；Hermes Agent 为样本 + 聚合口径。OpenClaw、Zeroclaw、DeepSeek Harness 摘要生成失败，相关项目不做定量推断，也不能将“无摘要”等同于“低活跃”。

---

## 1. 生态全景

今日可观测样本显示，个人 AI 助手/自主智能体开源生态正从“功能扩张”转向“生产可用性”竞争：代理一致性、重启稳定性、上下文压缩正确性、权限与多租户、Provider 兼容层成为共同焦点。项目活跃度分层明显：Hermes Agent 属于超高频交付，AstrBot/QwenPaw 处于高活跃迭代，PicoClaw 更偏稳健修复与积压清理。修复供给总体较快，但**评审吞吐、Issue 关闭节奏、发布/安装链路稳定性**正在成为项目健康度的关键瓶颈。生态仍呈碎片化，OpenAI-compatible provider、统一代理透传、跨端状态同步等尚未形成事实标准。OpenClaw/Zeroclaw/DeepSeek Harness 数据缺失，使全生态定量对比存在明显盲区。

---

## 2. 各项目活跃度对比

| 项目 | 今日 Issues 更新 | 今日 PR 更新 | Release | 健康度评估（基于当日动态） |
|---|---:|---:|---|---|
| **OpenClaw** | 摘要失败 | 摘要失败 | 未知 | **不可评估**；材料称其为核心参照，但缺今日指标 |
| **Zeroclaw** | 摘要失败 | 摘要失败 | 未知 | **不可评估** |
| **PicoClaw** | 2（1 开 / 1 关） | 7（4 待合并 / 3 关闭） | 0 | **良好**：积压清理 + 4 个 Bug 均有 Fix PR；历史 PR 关闭透明度待提升 |
| **QwenPaw** | 7（7 新开/活跃，0 关闭） | 13（10 待合并 / 3 关闭） | 0 | **高活跃，修复供给足**；但 Issue 零关闭、review 吞吐是压力点 |
| **Hermes Agent** | 437（352 新开/活跃，85 关闭） | 500（347 待合并，153 合并/关闭） | 3（1 stable + 2 canary；1 canary 失败） | **高强度交付 + 质量收敛**；评审与发布链路为短板，P1 compaction 问题待解 |
| **AstrBot** | 9 条更新 | 48（32 待合并 / 16 合并或关闭） | 0 | **高活跃、闭环较快**；但新增高影响稳定性/安全 Bug，32 条待合并 PR 形成评审压力 |
| **DeepSeek Harness** | 摘要失败 | 摘要失败 | 未知 | **不可评估** |

**要点：**  
- Hermes Agent 单日 Issue/PR 更新量级远高于其他有数据项目，但 347 条待合并 PR 与 352 条新开/活跃 Issue 叠加，积压风险最高。  
- AstrBot 与 QwenPaw 均处于高活跃区间，前者 PR 更新 48 条，后者 13 条；两者都面临“修复快、评审慢”的结构性问题。  
- PicoClaw 当日量级最小，但缺陷闭环质量较好，4 个已定位 Bug 全部有对应 Fix PR。

---

## 3. OpenClaw 在生态中的定位

**可验证事实：** 材料将 OpenClaw 标注为“核心参照”，但今日摘要失败，无法获得 Issues、PR、Release、评论热度、贡献者规模等指标。因此，**不能对其优势、技术路线差异和社区规模做事实性对比**。

- **优势判断：数据不足，暂不能下结论。**  
  不能将“摘要失败”解读为低活跃；同样也不能仅凭“核心参照”推断其技术领先。需要补齐 stars/forks、contributors、30 日 Issue 关闭时长、PR merge time、release cadence、支持的 channel/provider 数量、文档与集成生态等指标。

- **技术路线差异：无法与同类做可靠比较。**  
  今日有数据的项目已呈现不同路线：PicoClaw 偏单点缺陷修复与集成稳定性；QwenPaw 偏 CLI/standalone/自托管部署；Hermes 偏全渠道平台化、RBAC、插件与 Workflows；AstrBot 偏聊天机器人运营、WebUI、知识库与多平台能力。OpenClaw 是否在多 channel、技能体系、代理抽象或 Provider 兼容层上更完整，需补数据后判断。

- **社区规模对比：不可与 Hermes 等直接比较。**  
  今日可观测活跃量级为：Hermes 437 Issues / 500 PR 更新；AstrBot 9 / 48；QwenPaw 7 / 13；PicoClaw 2 / 7。OpenClaw 缺数据，无法判断其处于哪一层。  
  **建议：** 后续单独补采 OpenClaw 的仓库级指标，并将其与 Hermes、AstrBot、QwenPaw 做 30 日趋势对比，而非只看单日快照。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目与代表性诉求 | 对开发者的参考价值 |
|---|---|---|
| **Provider / 模型兼容层标准化** | PicoClaw #3484 请求 AI/ML API 作为命名化 OpenAI-compatible provider；QwenPaw #9231 希望 `summary_model` 可配置；AstrBot #11873 迁移 OpenAI Realtime TTS、#11876 保留输入音频；Hermes #169115 新增 provider、#68876 provider/model 切换状态不同步 | 需要统一的 provider registry、能力矩阵、配置 schema 与切换一致性校验 |
| **代理与受限网络一致性** | PicoClaw #3477/#3489 Telegram 附件下载未透传 `settings.proxy`；AstrBot #11854 代理诊断误报、#11858 反向代理下限流器退化为全局桶；Hermes #144701/#169000/#78007 网关超时与 A2A 超时 | 应将代理/超时/HTTP 客户端抽象为统一传输层，避免各 channel 重复踩坑 |
| **上下文与压缩正确性** | AstrBot #11674 assistant text-parts 导致模型读不到自己上一轮回复；Hermes #155151/#156992 compaction 重复写入/时间戳错乱、#167700/#167701 压缩与 413 处理；QwenPaw #9231 摘要模型配置化 | transcript 需事务化、压缩需幂等，`display_order` 与 `timestamp` 必须一致 |
| **重启、并发与通道稳定性** | PicoClaw #3491 并发写临时文件冲突；QwenPaw #9219 WebSocket 握手 500、#9220 `--port 0`、#9222 CLI 422；AstrBot #11877 aiocqhttp 关闭导致重启永久阻塞 | 超时、取消、幂等、并发测试应成为通道与部署路径的默认要求 |
| **权限、安全与多租户** | Hermes #527 Gateway RBAC、#137924 插件凭据规范、#166350 secret scope；AstrBot #11858 真实 IP 限流、#11874 密钥脱敏 | RBAC、secret scope、真实客户端 IP、密钥脱敏应前置设计，而非后补 |
| **多客户端 / 移动端 / 桌面体验** | QwenPaw #7976 官方移动端；Hermes #127647 桌面空闲资源燃烧、#152798 多 profile 状态不一致；AstrBot #11753 WebChat 工具调用展示回归 | 需要统一会话状态协议、跨端同步机制与性能预算 |
| **国际化与 Unicode 处理** | PicoClaw #3490 技能描述按 rune 而非 byte 计数，修复中文截断 | 多语言场景应统一 Unicode 计数、截断与校验逻辑 |
| **CI / 发布 / 安装链路** | Hermes #163973 canary 5 个 job 红；AstrBot #11848 CI 因 CPython 构建失败；QwenPaw #9235 Console 测试超时 | 安装 E2E 门禁、flake 治理与 canary 红灯响应应纳入日常工程治理 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 / 场景（从动态推断） | 技术架构线索与风险 |
|---|---|---|---|
| **PicoClaw** | 单点缺陷修复、Telegram 代理、技能描述、文件并发、DuckDuckGo 解析 | 从动态看偏集成细节与稳定性维护，功能扩张较谨慎；目标用户需更多数据确认 | skills、fileutil、Telegram、`settings.proxy`；风险在历史 PR 关闭方式不透明、代理配置仅修一处 |
| **QwenPaw** | CLI、standalone、channels、SDK WebSocket、Console runtime base-path、llama.cpp | 自托管用户、本地模型用户、部署与运维场景 | 通道/端口/IPv6/反向代理子路径问题集中；大型 PR review 周期偏长 |
| **Hermes Agent** | 全渠道桌面/CLI/Docker/Cloud、RBAC、插件凭据、Workflows、Proactivity、Kanban | 团队化、生产化、多用户与多客户端部署 | 平台化程度最高；但 347 待合并 PR、canary 红灯、P1 compaction 问题显示评审与发布链路承压 |
| **AstrBot** | WebChat、群聊图片转述、知识库、MCP、persona、TTS、反向代理 | 多平台聊天机器人运营者、社区/企业部署 | WebUI 与聊天运营功能丰富；高影响 Bug 新增、32 条待合并 PR 是风险 |
| **OpenClaw** | 摘要失败，无法判断 | 无法判断 | 材料称其为核心参照，但缺技术路线与规模数据 |
| **Zeroclaw / DeepSeek Harness** | 摘要失败，无法判断 | 无法判断 | 不纳入差异化推断 |

**总体差异：** Hermes 走“平台化 + 团队生产环境”路线；AstrBot 走“聊天机器人运营 + WebUI 功能面”路线；QwenPaw 走“自托管 + CLI/部署边界”路线；PicoClaw 当前更偏“稳定性修复与集成细节”路线。OpenClaw 的定位需补数据后确认。

---

## 6. 社区热度与成熟度

- **超高频 / 大型项目：Hermes Agent**  
  437 条 Issue 更新、500 条 PR 更新、3 个 Release，属于高强度交付。其成熟度体现在全渠道发布与平台能力，但 347 条待合并 PR、canary 失败、P1 compaction 问题说明它同时处于**质量收敛期**，评审与发布链路是主要短板。

- **高活跃 / 快速迭代：AstrBot、QwenPaw**  
  AstrBot 9 条 Issue、48 条 PR 更新，闭环较快，但高影响稳定性/安全 Bug 仍在进入队列；QwenPaw 7 条 Issue、13 条 PR 更新，修复供给充足，但 Issue 零关闭、10 条 PR 待合并，review 吞吐承压。两者均处于**快速迭代 + 质量巩固并行**阶段。

- **中等活跃 / 稳健修复：PicoClaw**  
  2 条 Issue、7 条 PR 更新，量级较小但 4 个 Bug 均有 Fix PR，且集中清理历史积压。项目健康度良好，更接近**质量巩固/维护型迭代**。

- **不可评估：OpenClaw、Zeroclaw、DeepSeek Harness**  
  摘要失败导致无法判断其热度与成熟度；不应将其排除在生态之外，但本次不能给出定量分层。

**判断原则：** Issue/PR 数高不等于成熟度高。Hermes 规模最大但积压最重；PicoClaw 规模小但闭环质量较好。成熟度应结合关闭率、review 时长、release 稳定性与长期 Issue 停留时间综合判断。

---

## 7. 值得关注的趋势信号

1. **生产可用性成为主战场。**  
   代理透传、反向代理真实 IP、重启阻塞、限流、RBAC、安装 E2E 等“运维型问题”密集出现。对开发者的启示：部署、升级、网络与权限不能再作为边缘功能，应作为一等公民设计。

2. **Provider/模型抽象层需要标准化。**  
   PicoClaw 的命名化 OpenAI-compatible provider、QwenPaw 的 `summary_model` 配置、AstrBot 的 Realtime TTS/Responses 音频保留、Hermes 的 provider 切换同步，均指向同一问题：模型接入层需要能力矩阵、配置校验和统一路由。

3. **上下文可靠性是核心资产。**  
   AstrBot 的多轮“失忆”与 Hermes 的 compaction 重复行/时间戳错乱说明，长会话 transcript 的可读性、搜索质量与记忆体积直接影响用户信任。压缩必须幂等、可审计，显示顺序与时间戳必须一致。

4. **多客户端与跨端状态同步将成为差异化能力。**  
   QwenPaw 的官方移动端诉求、Hermes 的桌面能效与多 profile 状态不一致、AstrBot 的 WebChat 信息密度问题，表明用户已同时使用 CLI、Web、桌面、移动端。统一会话状态协议与性能预算将决定体验上限。

5. **安全与多租户需求前置。**  
   Hermes 的 Gateway RBAC 与插件凭据规范、AstrBot 的反向代理限流与密钥脱敏，说明个人助手正在进入团队/生产环境。权限模型、secret scope、真实 IP 限流应提前设计。

6. **国际化与平台差异仍是隐性债务。**  
   PicoClaw 的 UTF-8 rune 计数问题、Hermes 的 Windows/macOS 平台摩擦、AstrBot 的 CI 工具链失败，说明跨平台与多语言测试覆盖不足。

7. **评审吞吐正在成为开源项目健康度瓶颈。**  
   Hermes 347 条待合并 PR、AstrBot 32 条、QwenPaw 10 条、PicoClaw 4 条，均显示“修复供给”不慢，但“合并与关闭”能力决定实际交付。对维护者的建议是：小 PR 优先分流、明确 `needs-decision` 结论、为大型 PR 设定 reviewer 与时间预期。

---

**总体结论：** 今日有数据项目整体处于健康迭代区间，但生态的共同瓶颈已从“功能缺失”转向“生产级稳定性、配置一致性与评审吞吐”。Hermes 代表高强度平台化交付，AstrBot/QwenPaw 代表高活跃快速迭代，PicoClaw 代表稳健修复与积压清理。OpenClaw 作为材料中的核心参照，因摘要失败暂无法量化定位，建议后续单独补齐仓库级指标后再做全生态排名。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-13**

---

## 1. 今日速览

- 过去 24 小时共发生 **2 条 Issue 更新**（1 开 1 关）与 **7 条 PR 更新**（4 待合并 / 3 已关闭），无新版本发布，整体活跃度**中等偏上**。
- 今日的亮点是**历史积压集中清理**：3 个自 2026 年 3–5 月挂起的 PR（#1551、#1560、#2810）被关闭，释放了维护带宽信号。
- 新建 PR 全部围绕**具体、可复现的 bug**（Telegram 代理、技能描述字符计数、并发写文件冲突、DuckDuckGo 结果解析），说明社区贡献者正在从细节处提升稳定性。
- 功能侧今日无落地，但 **AI/ML API provider 接入请求（#3484）** 持续获得讨论，是值得跟踪的路线图信号。
- 综合评估：项目健康度**良好**，修复向心力强，但长期 PR 的关闭方式（合并还是放弃）未明确，需结合后续提交进一步确认。

---

## 2. 版本发布

今日**无新版本发布**（0 个 Release），略过。

---

## 3. 项目进展

今日 **3 个历史 PR 被关闭**，是本周期最重要的推进信号：

| PR | 状态 | 关键信息 |
|---|---|---|
| [#1551](https://github.com/sipeed/picoclaw/pull/1551) | CLOSED | 合并 #1428 / #1422 / #1417 的修复，2026-03-14 创建，挂起约 9 个月 |
| [#1560](https://github.com/sipeed/picoclaw/pull/1560) | CLOSED | 合并 #1312 / #1311 / #1308 的修复，2026-03-14 创建，挂起约 9 个月 |
| [#2810](https://github.com/sipeed/picoclaw/pull/2810) | CLOSED | 同步 upstream/main 约 1095 个提交，并前向移植 6 个 magicform 定制提交，2026-05-07 创建，挂起约 7 个月 |

**推进评估：**
- #1551、#1560 属于“PR 合并包”，将多个零散修复打包处理，若成功合入可一次性解决多条遗留问题。
- #2810 是来自下游 fork（nuestraai/magicform）的大规模同步 PR，涉及 agent 循环拆分、工具目录重构（`pkg/tools/{fs,integration}/`）、channel 配置迁移等结构性变更，其关闭很可能意味着与上游主干分叉已过大、难以直接合入，转而由贡献者在 fork 内自行维护。
- 建议维护者在后续提交或标签中明确标注这三个 PR 的最终状态（`merged` / `superseded` / `abandoned`），以提升发布透明度。

**今日新增修复 PR（4 条，均待合并）：**

| PR | 作者 | 修复内容 |
|---|---|---|
| [#3489](https://github.com/sipeed/picoclaw/pull/3489) | @AxtonJi | Telegram 附件下载透传 `settings.proxy`，与 Bot API 请求走同一出口 |
| [#3490](https://github.com/sipeed/picoclaw/pull/3490) | @hyofeng | 技能描述按字符（rune）而非字节计数，修复中文描述被截断/丢失 |
| [#3491](https://github.com/sipeed/picoclaw/pull/3491) | @hyofeng | `fileutil` 并发写同一目录时的临时文件命名冲突 |
| [#3483](https://github.com/sipeed/picoclaw/pull/3483) | @yogev-nimble | DuckDuckGo 结果中标题/URL 与 snippet 错位（无 snippet 时串位） |

---

## 4. 社区热点

今日两条 Issue 各获 **3 条评论**，是讨论最集中的位置：

**① [#3484](https://github.com/sipeed/picoclaw/pull/3484) [OPEN] [stale] [Feature] Add AI/ML API as a named OpenAI-compatible provider**
- 作者：@Lookoff-AIMLAPI（AI/ML API 官方团队）
- 诉求：让 AI/ML API 作为**命名化的 OpenAI 兼容 provider** 接入，使用户在 Web UI 中即可选择模型，而非手工拼 base URL。
- 背景：AI/ML API 自称聚合 10,000+ 模型与 MCP 工具，已有 40 万+ 用户。这是一条**厂商主动贡献型需求**，若被接纳，通常会附带官方维护的 provider 定义与文档。
- 分析：PicoClaw 已支持 OpenAI 兼容端，理论上新增一个命名的 provider 条目成本较低，主要工作是配置项、文档与 UI 下拉项。**被纳入下一版本的概率中等偏高**，但目前已被标记 `stale`，维护者尚未给出明确态度。

**② [#3477](https://github.com/sipeed/picoclaw/pull/3477) [CLOSED] Telegram 附件下载绕过 `settings.proxy`**
- 作者：@vervolk
- 现象：Bot API 客户端（telego）使用代理，但附件下载直连，导致在“仅能通过代理访问 api.telegram.org”的网络中，`getFile` 成功而实际文件下载挂起。
- 今日修复 PR [#3489](https://github.com/sipeed/picoclaw/pull/3489) 已提交，Issue 随即关闭——这是**当日报告、当日修复**的高效闭环，社区反馈链路畅通。
- 背后诉求：**企业内网 / 受限网络场景下的代理一致性**，是一个真实且高频的使用场景。

---

## 5. Bug 与稳定性

按影响面从高到低排列：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高** | Telegram 附件下载不遵循 `settings.proxy`，受限网络下文件下载挂起（功能不可用） | #3477 已关闭 | ✅ [#3489](https://github.com/sipeed/picoclaw/pull/3489)（已提交，待合并） |
| **中** | 技能描述按字节计数，中文等多字节字符被误判超限/截断（功能异常 + 数据损坏） | 已定位 | ✅ [#3490](https://github.com/sipeed/picoclaw/pull/3490)（待合并） |
| **中** | 并发写同一目录时临时文件命名冲突，出现 `file exists` 且无数据写入（偶发失败） | 已定位（macOS 上复现） | ✅ [#3491](https://github.com/sipeed/picoclaw/pull/3491)（待合并） |
| **中低** | DuckDuckGo 搜索结果中标题/URL 与摘要错位，返回错误内容（数据质量问题） | 已定位 | ✅ [#3483](https://github.com/sipeed/picoclaw/pull/3483)（待合并） |

**小结：** 今日报告的 4 个问题**全部已有对应 Fix PR**，其中 1 条已当日闭环（#3477→#3489），说明“反馈—定位—修复”链路健康。风险点在于这些 PR 尚处 OPEN，需关注合并进度；并发写冲突（#3491）涉及多进程/多协程场景，建议补充压力测试用例以防回归。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 可行性判断 | 可能纳入下版本？ |
|---|---|---|---|
| **AI/ML API 作为命名化 OpenAI 兼容 provider** | [#3484](https://github.com/sipeed/picoclaw/pull/3484) | 实现成本低（配置 + UI 下拉 + 文档），社区有厂商背书与明确使用场景 | **中高**（需维护者解除 stale 并推进） |
| 更稳健的 UTF-8 处理（技能导入/发现一致计数） | [#3490](https://github.com/sipeed/picoclaw/pull/3490) | 已有 PR，属于 bug 修复而非新功能 | **高**（作为修复合入） |
| 统一代理透传（附件、文件、外部请求复用 channel 配置） | [#3489](https://github.com/sipeed/picoclaw/pull/3489) 反映的更大模式 | 当前只修 Telegram 一处，存在其他 channel/下载路径复发的可能 | **中**（建议抽象为统一 HTTP 客户端工厂） |

**路线图建议：** 以 #3489 为契机，将“channel 代理配置”抽象为可复用的传输层注入点，避免未来在 Slack/Discord 等集成上重复踩坑。

---

## 7. 用户反馈摘要

- **受限网络中的 Telegram 用户（#3477）：** “代理设置了但附件下载还是直连”——真实痛点在于**配置语义不一致**，用户预期“设置代理 = 所有出站流量走代理”，实际只有 Bot API 走代理。此类反馈具有显著的不满情绪，但因修复迅速而得到缓和。
- **中文/多语言用户（#3490）：** 342 个汉字的描述在 `picoclaw skills list` 中“消失”，Web 导入又按字节 1024 截断产生半截 UTF-8——反映出**国际化字符处理**是长期隐性债务，原生用户不易察觉，但会直接影响非英文用户的可用性。
- **AI 聚合服务方（#3484）：** 希望以“官方团队”身份贡献 provider 适配，并强调 40 万+ 用户基数——这是**生态合作信号**，若响应及时可能带来外部流量与文档贡献；当前 `stale` 标记可能让贡献方感到被忽视。
- **开发者并发场景（#3491）：** 在 macOS 上跑项目自带的并发写测试即复现——说明**测试覆盖与真实平台行为存在缺口**，属于内部质量信号。
- **搜索集成用户（#3483）：** DuckDuckGo 抓取结果错位，属于结果**可信度**问题，对依赖搜索做 Agent 决策的场景影响较大。

---

## 8. 待处理积压

**🚩 需维护者优先关注：**

1. **[#3484](https://github.com/sipeed/picoclaw/pull/3484) — AI/ML API provider（OPEN，已 stale）**
   - 厂商主动贡献，需求清晰、实现成本低；`stale` 标记叠加 3 条评论未获官方明确答复，存在贡献方流失风险。**建议尽快给出 accept/reject 表态或 roadmap 位置。**

2. **[#3483](https://github.com/sipeed/picoclaw/pull/3483) — DuckDuckGo 结果错位（OPEN，自 2026-12-02 起约 11 天）**
   - 已定位、已有 PR，但至今未合并；属数据正确性问题，建议排入近期合并窗口。

3. **历史 PR 关闭的透明度问题**
   - #1551、#1560、#2810 今日以 CLOSED 收尾，但未在公开信息中区分“合并 / 被取代 / 放弃”。#2810 涉及的 1095 提交同步与小规模定制前向移植，对其他 fork 维护者也具有参考价值，**建议在 PR 中留下关闭说明**，降低下游重复劳动。

4. **代理配置一致性（跨 channel 隐患）**
   - #3489 仅修复 Telegram 一处。建议维护者排查其他 channel 的下载/文件传输路径是否存在同类问题，避免“修一个、冒一个”的积压循环。

---

**总体结论：** PicoClaw 今日在**积压清理**与**稳定性修复**两条线上均有实质推进，反馈闭环（Issue 当日关闭 + Fix PR 当日提交）表现健康。主要改进空间在于：**明确历史 PR 的最终状态**、**及时回应厂商型功能请求**、**将代理/UTF-8 问题从个案上升为通用能力**。项目整体处于稳健迭代状态，无重大阻塞项。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报（2026-12-13）

## 1. 今日速览

2026-12-13，QwenPaw 保持较高活跃度：过去 24 小时 7 条 Issue 全部为新开/活跃、0 条关闭；13 条 PR 有状态更新，其中 10 条待合并、3 条已关闭；无新版本发布。今日变化主要集中在 CLI、通道、启动参数与测试稳定性修复，多个 Bug 已出现对应 fix PR，响应链路较清晰。但 Issue 关闭数为 0、待合并 PR 仍达 10 条，且大型 PR #8649、#8719 长期处于 Under Review，review 吞吐是当前项目健康度的主要压力点。整体评估：**活跃度高、修复供给充足，积压消化能力需持续关注**。

---

## 2. 版本发布

今日无新版本发布（0 个），无更新内容、破坏性变更或迁移注意事项。

---

## 3. 项目进展

今日共有 3 条 PR 状态变为关闭/合并，均带有 `Close-and-review-later` 标签，最终是否已合并需以仓库状态为准：

| PR | 内容 | 推进意义 |
|---|---|---|
| [#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235) | test(console): stabilize ToolsPage load-recovery dialog-close specs | 针对 Console 单元测试中间歇性超时问题，提升测试稳定性，对应 #9232 |
| [#9227](https://github.com/agentscope-ai/QwenPaw/pull/9227) | fix(chats): tolerate a missing per-session transcript database at startup | 修复启动时 per-session transcript DB 缺失导致 workspace 启动中止的问题，提升启动韧性 |
| [#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226) | fix(channels): stop replaying Date/Server on SDK WebSocket upgrade | 修复 SDK WebSocket upgrade 中重复回放 Date/Server 导致握手失败的问题，与 #9219 同源 |

**整体推进幅度**：3/13 条 PR 有状态推进，其中 2 条为运行时稳定性修复、1 条为测试稳定性修复。开放 PR 中已形成一组针对 CLI、通道、端口、IPv6 的修复队列（#9223、#9224、#9228、#9230），若后续合并，将集中改善 standalone 部署和通道边界场景。但今日关闭 PR 均标记 `Close-and-review-later`，实际代码收益需结合最终合并状态确认。

---

## 4. 社区热点

按评论数与反应数，今日讨论较集中的条目如下：

| 条目 | 评论/反应 | 链接 | 诉求分析 |
|---|---:|---|---|
| #9231 Feature: Make scroll continuation-summary model configurable | 2 评论 | [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | 用户希望将 continuation-summary 模型从对话模型硬编码中解耦，支持 `summary_model` 或复用 `decision_model`，以优化成本与摘要质量。属于配置灵活性和后台任务一致性诉求。 |
| #7976 Feature: Official QwenPaw mobile app | 2 评论，1 👍 | [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | 自托管用户希望官方推出并维护移动端应用，安全连接自己的 QwenPaw 服务，完成对话和管理操作。用户已自行制作非官方 Android 客户端，但认为不能替代官方长期维护。该 Issue 自 2026-09-24 持续开放，是长期产品诉求。 |
| #9220 `app --port 0` 端口发布问题 | 2 评论 | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | 动态端口启动时 Relay target 仍为 0、channel ingress 无 host port，影响 standalone 动态端口使用。已有 #9230 开放 fix PR。 |
| #9222 Inline `qwenpaw chats create` 返回 HTTP 422 | 2 评论 | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | CLI 内联形式发送空 chat ID，导致文档中的创建路径失败。已有 #9223 开放 fix PR。 |
| #9219 SDK channel WebSocket upgrade 返回 HTTP 500 | 2 评论 | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | worker 与 Uvicorn 同时提供 Date 导致握手失败，影响 SDK channel WebSocket。已有 #9228 开放 fix PR，#9226 也已关闭。 |

**热点背后**：今日讨论主要由两类诉求驱动——一是自托管用户对官方移动端和更细粒度模型配置的长期需求；二是 standalone/CLI/通道边界场景中的真实部署问题，且多由同一报告者集中发现，说明相关测试覆盖仍有提升空间。

---

## 5. Bug 与稳定性

今日报告的 Bug 按严重程度排列如下：

| 严重度 | 问题 | 影响 | Fix PR 状态 |
|---|---|---|---|
| 高 | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) SDK channel WebSocket upgrade 返回 HTTP 500，worker 与 Uvicorn 同时提供 Date | 阻断 SDK channel WebSocket 握手，影响通道可用性 | 已有 [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) 开放修复；[#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226) 已关闭（Close-and-review-later） |
| 高 | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) `app --port 0` 后 Relay target 仍为 port 0，channel ingress 无 host port | 动态端口启动场景下服务发现/入口配置错误 | 已有 [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) 开放修复 |
| 中 | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) Inline `qwenpaw chats create` 发送空 chat ID，返回 HTTP 422 | 文档中的 CLI 创建路径在 fresh standalone 实例失败 | 已有 [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) 开放修复 |
| 中 | [#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234) AI Code Review 在 push 和 PR 关闭后遗留旧审批，30 天后触发失败通知 | CI/自动化治理问题，造成延迟失败通知和噪声 | 暂无明确 fix PR |
| 中低 | [#9232](https://github.com/agentscope-ai/QwenPaw/issues/9232) ToolsPage load-recovery 两个测试等待 dialog 关闭超时 | Console CI 测试不稳定，影响贡献者反馈速度 | [#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235) 已关闭（Close-and-review-later） |

**稳定性判断**：高严重度问题均有对应开放修复 PR，响应较快；但 #9219 同时存在开放修复 #9228 与已关闭的 #9226，需维护者确认最终采用路径，避免重复或遗漏。 #9234 涉及 AI Code Review 工作流自身可靠性，暂无 fix PR，建议纳入 CI 治理优先级。

---

## 6. 功能请求与路线图信号

| 需求 | 当前状态 | 纳入下一版本可能性判断 |
|---|---|---|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) 将 scroll continuation-summary 模型配置化（`summary_model` / 复用 `decision_model`） | 新开 Feature，2 评论，无 PR | **短期较可能**。属于配置项扩展，可复用现有 `decision_model` 机制，改动面相对可控。 |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) 官方移动端应用 | 长期开放，2 评论、1 👍，无 PR | **短期可能性低**。涉及官方产品投入与长期维护，更适合作为路线图级需求回应。 |
| [#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233) 备份时将会话历史设为可选 | 已开 PR，size/L，默认开启 | **下一版本候选**。若 review 通过，可降低大历史实例备份/压缩/解压开销，且默认开启保证兼容性。 |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) llama.cpp GPU 控制与运行时自动更新 | Under Review，size/L，三 PR 系列第一项 | **中期候选**。功能价值明确，但体量大且依赖 #8647/#8648，merge 节奏取决于 review。 |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) Console runtime base-path 部署 | Under Review，size/XXXL | **重要但周期较长**。影响反向代理子路径部署，适合作为部署能力增强纳入后续版本。 |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) 并行前台委派文档/提示词引导 | 开放，first-time-contributor，size/S | **较易快速合并**。文档与提示词变更，风险低，可改善多智能体并行协作体验。 |

---

## 7. 用户反馈摘要

> 数据未展开评论正文，以下从 Issue/PR 摘要、评论数与反应数提炼。

- **移动端与自托管体验**：用户希望官方移动端能安全连接自有 QwenPaw 服务，完成对话和常用管理；当前非官方 Android 客户端只是临时方案，用户担心长期维护与安全问题。  
- **配置灵活性**：continuation-summary 模型硬编码为对话模型，用户希望像 decision compaction 一样可配置，说明高级用户对成本、摘要质量和后台任务模型分工有明确调优需求。  
- **CLI/部署边界痛点**：`--port 0`、IPv6 host、内联 `chats create`、反向代理子路径等 standalone 场景暴露问题，反映真实部署路径与测试覆盖之间仍有差距。  
- **备份迁移效率**：大历史实例备份总是包含会话历史，用户希望只迁移设置、skills 和 workspace 文件，避免不必要的快照、压缩和解压开销。  
- **本地模型控制**：llama.cpp GPU 控制和运行时自动更新需求表明本地模型用户希望更强的硬件资源控制与版本管理。  
- **CI/测试稳定性**：Console 测试超时、AI Code Review 旧审批导致 30 天后失败通知，影响贡献者体验和维护自动化信任度。  
- **满意度信号**：多个 Bug 在报告后快速出现 fix PR，说明维护响应积极；负向信号主要是官方移动端长期未满足、待合并 PR 较多、部分大型 PR review 周期偏长。

---

## 8. 待处理积压

| 条目 | 开放时长 | 状态 | 提醒 |
|---|---:|---|---|
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) 官方移动端应用 | 约 80 天 | OPEN，2 评论，1 👍，无 PR | 长期产品诉求，建议维护者给出路线图层面的明确回应或阶段性说明。 |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) llama.cpp GPU 控制与自动更新 | 约 34 天 | OPEN，Under Review，size/L | 三 PR 系列的第一项，长期 review 会阻塞 #8647/#8648，建议优先分配 reviewer。 |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) Console runtime base-path 部署 | 约 30 天 | OPEN，Under Review，size/XXXL | 体量大、影响部署能力，需明确 review 排期，避免超大 PR 长期悬空。 |
| 待合并 PR 队列 | 今日 10 条 | 待合并 | 其中包含多个 size/L 及以上 PR，建议关注 review 吞吐与 Issue 关闭节奏，避免修复队列堆积。 |

**维护建议**：今日 7 条 Issue 全部开放、0 关闭，而 fix PR 已覆盖多个高优先级 Bug。建议优先推进 #9228、#9230、#9223 等小型修复合并，并同步关闭对应 Issue；对 #8649、#8719 两个大型 Under Review PR 明确 reviewer 与时间预期，以改善项目健康度指标。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-13

> 数据口径：Issues 展示按评论数排序的前 30 条（共 437 条更新），PR 展示最新 20 条（共 500 条更新）。因此下文对"合并了什么"的判断以样本特征 + 聚合数字为准，不逐条枚举 153 个已合并 PR。

---

## 1. 今日速览

| 指标 | 数值 | 解读 |
|---|---|---|
| Issues 更新 | 437（新开/活跃 352，关闭 85） | 关闭率约 19.4%，净增压力明显 |
| PR 更新 | 500（待合并 347，已合并/关闭 153） | 合并吞吐处于高位，但在途量为合并量的 2.3 倍 |
| 版本发布 | 3（1 stable + 2 canary） | 发布节奏快，但 canary 出现红灯 |

**整体判断：高强度交付 + 质量收敛期，但评审与发布链路是短板。**

1. v1.0.3 稳定版将 v1.0.2 以来约 **372 个 PR** 一次性汇总发布到全渠道，是本周期最重要的交付节点。
2. 同日 canary 构建失败（5 个 job 红），由机器人自动开单跟踪，说明端到端安装/发布流水线仍不稳定。
3. 可见 PR 样本中 bug 修复占 55%（11/20），功能新增仅 5 条，说明团队当前重心是**收敛质量而非扩张功能**。
4. 社区热度集中在四条主线：桌面端能效、网关权限模型（RBAC）、Agent 主动性、compaction 正确性。

---

## 2. 版本发布

### 2.1 v1.0.3（稳定版，2026-12-12）

- **性质**：Patch release，把 v1.0.2 之后合并的 **约 372 个 PR** 汇总为稳定版本。
- **覆盖渠道**：macOS（.dmg / .zip）、Windows 安装包、Linux AppImage、Microsoft Store 应用、CLI、Docker、Hermes Cloud —— 全渠道同步。
- **破坏性变更**：Release 说明中**未声明**破坏性变更（符合 patch 定位）。但由于单版汇聚 372 个 PR，实际行为差异面较大。
- **迁移注意事项**：
  - 升级前建议 `hermes update --backup`；但需注意 [#75724](https://github.com/NousResearch/hermes-agent/issues/75724)：`HERMES_HOME` 下存在非 SQLite 的 `.db` 文件时全量备份会中断（Windows 尤为常见）。
  - 多 profile / 多租户部署：secret scope 相关修复仍在评审（[#166350](https://github.com/NousResearch/hermes-agent/pull/166350)），升级后建议复查 OAuth 绑定状态。
  - 桌面端升级后注意 provider/model 切换后的状态同步问题（[#68876](https://github.com/NousResearch/hermes-agent/issues/68876)）。

### 2.2 canary.20261213T065224Z-v1.0.3（2026-12-13）

- **该 canary 构建失败**：5 个 job 红，由 [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) 原地重写跟踪（标签 `install-e2e-red`）。
- 不建议生产使用；该 issue 是排查安装链路回归的第一入口。

### 2.3 canary.20261212T203744Z-v1.0.3（2026-12-12）

- 常规 canary 快照，提供桌面端各平台构建产物，用于验证次日 stable 的构建面。

> 注：数据源中 Release 正文的构建产物表（`HERMES_BUILDS_TABLE`）被截断，具体资产与校验和无法核对。

---

## 3. 项目进展

今日 **153 个 PR 被合并/关闭**，叠加 v1.0.3 的 372 PR 汇总，单周期推进量处于项目高位。可见 20 条最新 PR 的类型分布：**bug 修复 11 条、新功能 5 条、重构/杂务 4 条**。

| 方向 | 代表 PR | 状态 | 推进意义 |
|---|---|---|---|
| 压缩与 413 处理（W0a/W0b） | [#167700](https://github.com/NousResearch/hermes-agent/pull/167700)、[#167701](https://github.com/NousResearch/hermes-agent/pull/167701) | OPEN | 非溢出失败保留会话、压缩期间 Stop 生效、413 三分类 + 本地裁剪上传；直指 P1 压缩问题簇 |
| 网关并发与超时 | [#169000](https://github.com/NousResearch/hermes-agent/pull/169000)、[#144701](https://github.com/NousResearch/hermes-agent/pull/144701)、[#169137](https://github.com/NousResearch/hermes-agent/pull/169137) | OPEN | 侧边栏 tree 60s 超时、`session.resume` 30s 卡顿、控制读被串行队列阻塞、launch authority 异常被掩盖 |
| 桌面端稳定性 | [#167359](https://github.com/NousResearch/hermes-agent/pull/167359)、[#168868](https://github.com/NousResearch/hermes-agent/pull/168868) | OPEN | ErrorBoundary 补齐 keyed lookup 的 transient 处理；Windows 本地 ensure 与子进程超时对齐 |
| Kanban 调度并发 | [#169087](https://github.com/NousResearch/hermes-agent/pull/169087)、[#168947](https://github.com/NousResearch/hermes-agent/pull/168947) | OPEN | 按实际写入的 checkout 串行化 + repo lease；GitHub Free 私有库 403 不再被误判为身份拒绝 |
| 扩展生态 | [#149251](https://github.com/NousResearch/hermes-agent/pull/149251)、[#169115](https://github.com/NousResearch/hermes-agent/pull/169115)、[#169135](https://github.com/NousResearch/hermes-agent/pull/169135)、[#164561](https://github.com/NousResearch/hermes-agent/pull/164561) | OPEN | Multi Chat 插件（评审意见已处理，疑似等待 #164561 的 PTY status 路由）、新增 Aesoteric provider、Skills 锁定筛选 |
| 大型功能 | [#161313](https://github.com/NousResearch/hermes-agent/pull/161313) | OPEN | 可视化 Workflows 编辑器（Desktop/Webapp/Dashboard），仍在评审 |
| 工程治理 | [#169108](https://github.com/NousResearch/hermes-agent/pull/169108)、[#167763](https://github.com/NousResearch/hermes-agent/pull/167763)、[#169132](https://github.com/NousResearch/hermes-agent/pull/169132) | OPEN | SQLite helper 去重与只读 URI 修复（路径含 `?`/`#` 会失效）、LSP install_strategy 默认改 manual、自动格式化 |

**推进度评估**：质量收敛类工作占主导；架构级新能力（Workflows、主动式 Agent）尚未进入主干。项目在小步快跑，未出现方向性调整。

---

## 4. 社区热点

| 排名 | 条目 | 互动量 | 主题 | 背后诉求 |
|---|---|---|---|---|
| 1 | [#127647](https://github.com/NousResearch/hermes-agent/issues/127647) | 47 评论 | Tracker：桌面端空闲资源燃烧（renderer CPU/GPU、backend serve CPU、内存） | 开于 2026-09-29，跨 2.5 个月仍在更新，正在做"哪次改动引入哪条路径"的机制溯源。**桌面能效是最大长期痛点** |
| 2 | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | 46 评论 | canary 红灯（5 jobs） | 发布健康度；机器人原地重写导致评论累积，反映反复失败 |
| 3 | [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | 27 评论 | Proactivity in Hermes（核心维护者 @teknium1 提出） | 从"被动响应"转向"主动建 job + 卡片审批"，跨 agent/tools/cron/config 四层 |
| 4 | [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | 24 评论 | 插件凭据规范（Catalog rule 11，Google Workspace token 走 `agent.secret_scope`） | 安全合规与插件生态治理，已在 v1.0.18/1.0.19 评审中反复提及 |
| 5 | [#527](https://github.com/NousResearch/hermes-agent/issues/527) | 22 评论 / **16 👍** | Gateway 权限分层 RBAC（Owner/Admin/User/Guest） | **今日反应最高**；真实团队/多用户部署刚需，卡在 `needs-decision` |
| 6 | [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | 13 评论 / 9 👍 | Enter 发送 vs Ctrl+Enter 换行可配置（中文用户提出） | 本地化与输入习惯，低成本高满意度 |
| 7 | [#45935](https://github.com/NousResearch/hermes-agent/issues/45935) | 11 评论 / 9 👍 | WhatsApp Cloud API 模板消息（24h 窗口外再触达） | 商业场景驱动，已有真实生产用例 |

**分析**：热度清晰分成两类。
- **平台化/团队化**（RBAC、插件凭据、WhatsApp、A2A）——Hermes 正被推向生产环境，用户开始要求权限、合规与 SLA 级能力。
- **客户端质量**（#127647、#152798、#146852）——重度日常用户对桌面端能效与响应速度敏感，且愿意提供 trace 级证据。

---

## 5. Bug 与稳定性

### P1（需本周内响应）

| Issue | 摘要 | 状态 | 是否已有 fix PR |
|---|---|---|---|
| [#155151](https://github.com/NousResearch/hermes-agent/issues/155151) | Compaction 重复写入 transcript 行（相同 `message_uid` + timestamp，桌面端双份渲染） | OPEN，10 评论 | 未见直接 fix；#167700 属同一压缩子系统 |
| [#156992](https://github.com/NousResearch/hermes-agent/issues/156992) | Compaction 摘要行按压缩时刻打戳，`display_order` 与 `timestamp` 不一致 | OPEN，10 评论 | 同上 |
| [#167160](https://github.com/NousResearch/hermes-agent/issues/167160) | macOS 桌面端 `computer_use` 失败：Nous 自签的 cua-driver 被 signer allowlist 拒绝 | OPEN，12-10 新开 | 未见 |

### P2（按子系统归并）

- **Windows 平台**：[#126622](https://github.com/NousResearch/hermes-agent/issues/126622) `write_file` 永久拒绝（`stat()`/`fstat()` 的 `st_ctime_ns` 源不一致）；[#75724](https://github.com/NousResearch/hermes-agent/issues/75724) 备份因非 SQLite `.db` 中断。
- **会话与配置状态**：[#152798](https://github.com/NousResearch/hermes-agent/issues/152798) 未固定会话被重新固定、过期本地 pin 列表推给服务器；[#150690](https://github.com/NousResearch/hermes-agent/issues/150690) v0.22.6 回归，gateway Group Chat 在非创建 profile 视图消失；[#68876](https://github.com/NousResearch/hermes-agent/issues/68876) provider/model 切换后菜单、pill、session 绑定与实际请求不同步。
- **网关与调度**：[#134092](https://github.com/NousResearch/hermes-agent/issues/134092) cron job 在投递结算后仍停在 `delivery_queued`；[#122813](https://github.com/NousResearch/hermes-agent/issues/122813) `gateway_state.json` 的 `active_agents` 对 cron/API 运行不持久化；[#78007](https://github.com/NousResearch/hermes-agent/issues/78007) A2A 长任务必失败（客户端 120s < 服务端 300s，原始 URL 无法调整）。
- **工具与模型**：[#127942](https://github.com/NousResearch/hermes-agent/issues/127942) MCP `lazy: true` 永不生效（SDK 默认 `ttlMs=0`）；[#139568](https://github.com/NousResearch/hermes-agent/issues/139568) MoA reference 模型无视系统提示伪造 tool-call/tool-result 块。
- **性能**：[#146852](https://github.com/NousResearch/hermes-agent/issues/146852) 会话切换阻塞 renderer 主线程 0.4–1.7s（强制同步布局），已附 trace。
- **输出正确性**：[#141919](https://github.com/NousResearch/hermes-agent/issues/141919) ACP 在流式消息 id 下重复输出完整最终回复。
- **CLI**：[#96715](https://github.com/NousResearch/hermes-agent/issues/96715) `hermes config set` 对 242 条运行时可读路径误报"未识别 key"。

### P3
[#125702](https://github.com/NousResearch/hermes-agent/issues/125702) `.muse-plugin` 未跳过导致 schema 警告；[#126612](https://github.com/NousResearch/hermes-agent/issues/126612) `repair-official --restore` 的备份被识别为重复 skill；[#62418](https://github.com/NousResearch/hermes-agent/issues/62418) Kanban 的 `active_pr` respawn guard 阻塞合法返工。

### 已关闭
[#156504](https://github.com/NousResearch/hermes-agent/issues/156504)（12 评论）：Telegram `getFile`/`send_voice` 在陈旧连接池连接上全部超时，独立客户端 50ms 可达 —— 今日样本中唯一可见的关闭项，属网关网络层修复。

**结论**：compaction 子系统出现 **2 条 P1**，且均涉及数据/显示正确性，建议列为下周最高优先级；平台差异问题集中在 Windows（4 条）与 macOS（2 条）；多数 P2 尚未见对应 fix PR，**修复供给落后于报告速度**。

---

## 6. 功能请求与路线图信号

| 需求 | 信号强度 | 落地判断 |
|---|---|---|
| [Proactivity](https://github.com/NousResearch/hermes-agent/issues/158538)（主动建 job + 审批卡片） | 强（维护者亲提、跨四层、27 评论） | 高概率成为下一阶段主线，但当前仍是 P3 设计讨论，未见实现 PR |
| [Gateway RBAC](https://github.com/NousResearch/hermes-agent/issues/527) | 强（16 👍 全场最高、P2、needs-decision） | 一旦决策落定即解锁团队部署；本周期无对应 PR，**决策是唯一瓶颈** |
| [插件凭据规范](https://github.com/NousResearch/hermes-agent/issues/137924) | 中强（已成 catalog 评审规则） | 以"逐插件整改"渐进落地，如 #166350 的 secret scope 绑定 |
| [Enter 键可配置](https://github.com/NousResearch/hermes-agent/issues/49422)、[Office 预览](https://github.com/NousResearch/hermes-agent/issues/81159)、[Skills 锁定筛选](https://github.com/NousResearch/hermes-agent/pull/169135)、[cron 空列表提示](https://github.com/NousResearch/hermes-agent/pull/160440) | 中（小颗粒、9 👍/4 👍、已有 PR） | **最可能进入下一个 patch 版本** |
| [WhatsApp 模板消息](https://github.com/NousResearch/hermes-agent/issues/45935)、[A2A 超时](https://github.com/NousResearch/hermes-agent/issues/78007)、[规范跨平台会话](https://github.com/NousResearch/hermes-agent/issues/62780) | 中（生产刚需，但涉架构） | 短期难落地，需先定协议 |
| [可视化 Workflows](https://github.com/NousResearch/hermes-agent/pull/161313)、[Kanban per-repo lease](https://github.com/NousResearch/hermes-agent/pull/169087) | 中（PR 已在队列） | 若评审通过，属 v1.1 量级 |
| [Aesoteric provider](https://github.com/NousResearch/hermes-agent/pull/169115) | 弱但低风险（纯目录新增） | 合并成本极低，可能快速进版 |

---

## 7. 用户反馈摘要

**核心痛点**

1. **桌面端能效与流畅度**：#127647（空闲 CPU/GPU/内存）、#146852（切会话 0.4–1.7s 主线程阻塞）。用户提交了 trace.zip 与 md 附件，属高质量反馈，说明痛点真实且被认真对待。
2. **多客户端 / 多 profile 状态不一致**：#152798（pin 同步）、#150690（Group Chat 消失）、#68876（模型切换不同步）、#166350（OAuth 未绑定 secret scope）。典型场景被用户明确描述为"同一 checkout 跑 server + 三个桌面端 + 浏览器客户端"。
3. **长会话可靠性**：compaction 重复行与时间戳错乱直接影响 transcript 可读性、搜索质量与记忆体积 —— 这是重度用户的核心资产。
4. **Windows 平台摩擦**：写入、备份、安装更新三处均有用例（#126622、#75724、#168868）。
5. **发布与安装链路脆弱**：#163973 的 `install-e2e-red` 标签是直接证据。

**正向信号**

- 用户普遍愿意提供 commit、OS 版本、复现步骤与 trace，说明对项目有信心、愿意共建。
- Issue 由 Hermes Agent 自身自动提交（如 #125702 标注 auto-submitted），dogfooding 在持续运转。
- 顽固网络层问题（#156504）被关闭，长期反馈得到闭环。

**不满意集中点**：修复周期长（多条 issue 自 6–9 月挂至今）、`needs-decision` 议题长期无结论、P1 级 compaction 问题重复出现。

---

## 8. 待处理积压

### 高优先级长期 Issue

| 条目 | 首次提出 | 停留 | 阻塞原因 |
|---|---|---|---|
| [#527](https://github.com/NousResearch/hermes-agent/issues/527) Gateway RBAC | 2026-03-06 | **约 9 个月** | `needs-decision`，缺设计定论 |
| [#45935](https://github.com/NousResearch/hermes-agent/issues/45935) WhatsApp 模板 | 2026-06-14 | 约 6 个月 | 等需求信号（已有 9 👍，信号已足够） |
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) Enter 键可配置 | 2026-06-20 | 约 6 个月 | 无 PR，低实现成本但未排期 |
| [#62780](https://github.com/NousResearch/hermes-agent/issues/62780) 规范跨平台会话 | 2026-07-11 | 约 5 个月 | 架构级，需先定协议 |
| [#68876](https://github.com/NousResearch/hermes-agent/issues/68876) / [#75724](https://github.com/NousResearch/hermes-agent/issues/75724) / [#78007](https://github.com/NousResearch/hermes-agent/issues/78007) | 2026-07-21 ~ 08-03 | 约 5 个月 | 平台/协议细节，无 fix PR |
| [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) `config set` 误报 | 2026-08-27 | 约 3.5 个月 | 需遍历运行时可读路径 |

### 长期在途 PR

| 条目 | 起始 | 停留 | 备注 |
|---|---|---|---|
| [#144701](https://github.com/NousResearch/hermes-agent/pull/144701) 网关控制读脱离串行队列 | 2026-10-25 | **约 7 周** | 触及 30s deadline 的真实超时 |
| [#149251](https://github.com/NousResearch/hermes-agent/pull/149251) Multi Chat 插件 | 2026-11-05 | 约 5 周 | 评审意见已处理，疑似卡在上游 PTY status 路由（#164561） |
| [#160440](https://github.com/NousResearch/hermes-agent/pull/160440) cron 空列表提示 | 2026-11-26 | 约 2.5 周 | 单文件级修复，可由新人 review |
| [#161313](https://github.com/NousResearch/hermes-agent/pull/161313) 可视化 Workflows | 2026-11-29 | 约 2 周 | 大型 feature，需专门评审窗口 |

**给维护者的提醒**

- **347 条待合并 PR** + **352 条新开/活跃 Issue** 叠加，若不同步扩容评审带宽，修复周期将进一步拉长，P1/P2 的堆积会直接反噬 v1.x 的口碑。
- 建议按"P1 优先 + 子系统分批"收口：① compaction 簇（#155151、#156992、#167700、#167701）；② gateway 超时簇（#144701、#169000、#169137）；③ Windows 平台簇（#126622、#75724、#168868）。
- `needs-decision` 标签（#527 等）建议在下次路线图会议给出"做/不做/延后"的明确结论 —— 长期悬置比拒绝更消耗社区耐心。

---

*报告基于 2026-12-13 的 GitHub 公开数据生成，样本量为 Issues 前 30 / PR 前 20，聚合数字来自项目概览。*

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报（2026-12-13）

> 数据口径：过去 24 小时 GitHub Issues/PR 更新；PR 评论数在给定数据中未提供，👍 数据均为 0。

## 1. 今日速览

AstrBot 今日保持高活跃：Issues 更新 9 条、PR 更新 48 条，其中待合并 PR 32 条、合并/关闭 16 条，但无新版本发布。项目推进主要集中在 Provider 多轮记忆修复、群聊图片转述配置、知识库分块修复、平台重启关闭等待和代理诊断修正。  
风险面同样明显：新开的 [#11877](https://github.com/AstrBotDevs/AstrBot/issues/11877) 涉及更新/重启可能永久阻塞，[#11858](https://github.com/AstrBotDevs/AstrBot/issues/11858) 涉及反向代理下限流器退化为全局桶，均可能影响生产可用性与安全性。整体看，项目响应和闭环速度较好，但 12-13 仍有高影响 Bug 进入队列，发布质量与回归测试需持续关注。

## 2. 版本发布

今日无新版本发布（Releases 0），不涉及破坏性变更或迁移注意事项。

## 3. 项目进展

今日 PR 更新 48 条，待合并 32 条、合并/关闭 16 条。虽无版本发布，但多个关键修复/功能已进入关闭状态，项目在“多轮对话一致性、群聊图片理解配置、知识库分块、重启稳定性、代理诊断”上有所推进。

- **多轮对话记忆修复推进明显**：[#11675](https://github.com/AstrBotDevs/AstrBot/pull/11675) 已关闭，修复 [#11674](https://github.com/AstrBotDevs/AstrBot/issues/11674)：当 assistant `content` 为纯 text-parts 数组时，经中转站后模型无法读取自己上一轮回复。该问题直接影响多轮连续性和用户信任，是今日最重要的闭环之一。
- **群聊图片转述提示词可独立配置**：[#11853](https://github.com/AstrBotDevs/AstrBot/pull/11853) 已关闭，关联关闭 [#8214](https://github.com/AstrBotDevs/AstrBot/issues/8214)。该改动允许群聊历史图片转述使用更简洁提示词，而普通图片理解保留详细描述，提升上下文感知的粒度控制。
- **知识库分块边界修复**：[#11857](https://github.com/AstrBotDevs/AstrBot/pull/11857) 已关闭，修复固定长度分块在最后字符后继续处理的问题，属于知识库检索质量的基础修复。
- **平台关闭等待问题部分推进**：[#11878](https://github.com/AstrBotDevs/AstrBot/pull/11878) 已关闭，尝试为 adapter 清理设置 5 秒期限，避免重启卡住；但对应 Issue [#11877](https://github.com/AstrBotDevs/AstrBot/issues/11877) 仍为 OPEN，且替代性 PR [#11879](https://github.com/AstrBotDevs/AstrBot/pull/11879) 仍待合并，说明该稳定性问题尚未完全闭环。
- **代理诊断误报修复**：[#11855](https://github.com/AstrBotDevs/AstrBot/pull/11855)、[#11856](https://github.com/AstrBotDevs/AstrBot/pull/11856) 已关闭，关联关闭 [#11854](https://github.com/AstrBotDevs/AstrBot/issues/11854)。修复直连失败时仍显示环境代理的问题，降低本地模型端点排障成本。
- **后台任务取消健壮性修复**：[#11871](https://github.com/AstrBotDevs/AstrBot/pull/11871) 已关闭，避免 agent stop 回调失败时中断后台任务取消流程。

整体判断：今日项目在核心对话一致性和若干小规模稳定性问题上“向前一步”，但重启阻塞类问题仍未最终关闭，不宜视为完全恢复。

## 4. 社区热点

给定数据中所有 Issue 👍 均为 0，PR 评论数未提供，因此热点主要按可见评论数与影响面判断。

- **#11753 WebChat 工具调用展示回归，评论数最高（3 条）**  
  [Issue #11753](https://github.com/AstrBotDevs/AstrBot/issues/11753)｜`OPEN`｜`enhancement`、`open-for-contribution`  
  用户反馈 4.30.3 版本 WebChat 中工具调用改为非侧边栏展开，占用主聊天界面空间，回看折叠内容困难，希望恢复右侧侧边栏样式。背后诉求是 WebChat 信息密度与可回读性，属于高频交互体验问题。
- **#11674 assistant text-parts 导致模型读不到自己上一轮回复**  
  [Issue #11674](https://github.com/AstrBotDevs/AstrBot/issues/11674)｜`CLOSED`｜关联修复 [#11675](https://github.com/AstrBotDevs/AstrBot/pull/11675)  
  该问题表现为机器人“不接自己的话头”、反复问同一问题，用户已排查记忆库、历史压缩和会话存储，最终定位到请求体格式。虽然评论数仅 1，但影响多轮对话可信度，是今日高价值闭环。
- **#8007 人格级内置工具配置，长期功能诉求**  
  [Issue #8007](https://github.com/AstrBotDevs/AstrBot/issues/8007)｜`OPEN`｜`area:core`、`feature:persona`  
  用户希望在人格中配置可使用的内置工具，并让不同 SubAgent 使用不同人格/工具集，以精确编排子代理、精简主 Agent 提示词。该诉求涉及人格、工具权限与 SubAgent 架构，属于中长期设计议题。
- **PR 侧重点影响面而非讨论量**：今日新开/更新的大 PR 包括 [#11873 OpenAI Realtime TTS Provider](https://github.com/AstrBotDevs/AstrBot/pull/11873)（XXL）、[#11883 Dashboard loading skeletons](https://github.com/AstrBotDevs/AstrBot/pull/11883)（XL）、[#11879 重启时限制平台关闭等待](https://github.com/AstrBotDevs/AstrBot/pull/11879)（L）、[#11876 OpenAI Responses 保留输入音频](https://github.com/AstrBotDevs/AstrBot/pull/11876)（L）。这些 PR 覆盖 TTS 迁移、WebUI 体验、重启稳定性和多模态输入，是后续版本的重要信号。

## 5. Bug 与稳定性

按用户影响面、停机风险和安全风险排序：

| 严重度 | 问题 | 状态 | 修复 PR / 备注 |
|---|---|---|---|
| 高 | **#11877 aiocqhttp 反向 WebSocket 未正常关闭时，AstrBot 重启/更新可能永久阻塞**：[Issue](https://github.com/AstrBotDevs/AstrBot/issues/11877) | `OPEN` | 相关修复 [#11878](https://github.com/AstrBotDevs/AstrBot/pull/11878) 已关闭，但替代 PR [#11879](https://github.com/AstrBotDevs/AstrBot/pull/11879) 仍 `OPEN`，Issue 未闭环。表现为更新后机器人长时间离线，WebUI 仍可访问。 |
| 高 | **#11858 反向代理下登录限流器退化为全局桶，可能导致未认证锁死**：[Issue](https://github.com/AstrBotDevs/AstrBot/issues/11858) | `OPEN` | 给定数据中未见对应 fix PR。影响 nginx/Caddy/Traefik/Cloudflare Tunnel/Ingress 等部署，安全与可用性风险高。 |
| 中高 | **#11875 OpenAI Responses 启用 audio 后仍将用户音频替换为 `[Audio]`**：[Issue](https://github.com/AstrBotDevs/AstrBot/issues/11875) | `OPEN` | 修复 PR [#11876](https://github.com/AstrBotDevs/AstrBot/pull/11876) 已提交且 `OPEN`。QQ 引用语音场景下模型只能看到路径/占位符，无法听到声音。 |
| 中高 | **#11674 assistant text-parts 导致模型无法复述自己上一轮回复**：[Issue](https://github.com/AstrBotDevs/AstrBot/issues/11674) | `CLOSED` | 修复 PR [#11675](https://github.com/AstrBotDevs/AstrBot/pull/11675) 已关闭。高影响多轮记忆问题，已闭环。 |
| 中 | **#11854 直连失败日志仍显示环境代理，误导排障**：[Issue](https://github.com/AstrBotDevs/AstrBot/issues/11854) | `CLOSED` | 修复 PR [#11855](https://github.com/AstrBotDevs/AstrBot/pull/11855)、[#11856](https://github.com/AstrBotDevs/AstrBot/pull/11856) 已关闭。 |
| 中 | **#11848 master CI 连续失败：uv 0.13.15 CPython 构建导致 4 个用例无法导入 math**：[Issue](https://github.com/AstrBotDevs/AstrBot/issues/11848) | `CLOSED` | 属于 CI/工具链回归，已关闭；给定数据未展示对应 fix PR。 |

另： [#11753](https://github.com/AstrBotDevs/AstrBot/issues/11753) 标签为 enhancement，但描述的是 4.30.3 WebChat 工具调用展示体验回归，建议在 UI 回归测试中一并关注。

## 6. 功能请求与路线图信号

- **WebChat 工具调用恢复侧边栏/可折叠展示**：[#11753](https://github.com/AstrBotDevs/AstrBot/issues/11753)  
  标签含 `open-for-contribution`，实现范围可能集中在 WebUI；若维护者确认设计方向，较适合作为社区贡献 PR 推进。
- **人格级内置工具与 SubAgent 工具粒度控制**：[#8007](https://github.com/AstrBotDevs/AstrBot/issues/8007)  
  涉及 `area:core`、`feature:persona`，需要工具权限模型和 SubAgent 编排设计，短期落地难度较高，但长期路线图价值大。
- **群聊图片转述提示词独立配置**：[#8214](https://github.com/AstrBotDevs/AstrBot/issues/8214) 已关闭，对应 [#11853](https://github.com/AstrBotDevs/AstrBot/pull/11853) 已关闭。若进入下一版本，将改善“主动看图要详细、群聊记录要简洁”的双场景需求。
- **OpenAI Realtime TTS Provider 迁移**：[#11873](https://github.com/AstrBotDevs/AstrBot/pull/11873)  
  PR 说明 OpenAI 已弃用 `tts-1`、`tts-1-hd`、`gpt-4o-mini-tts`，并建议迁移至 Realtime API。该 PR 规模 XXL，属于明确的外部依赖驱动路线图事项。
- **WebUI 质量与可访问性**：[#11883](https://github.com/AstrBotDevs/AstrBot/pull/11883) 加载骨架、[#11882](https://github.com/AstrBotDevs/AstrBot/pull/11882) 隐藏装饰性 emoji。两者均指向 Dashboard 体验优化，可能作为 WebUI 迭代批次进入后续版本。
- **核心健壮性与安全加固**：[#11874](https://github.com/AstrBotDevs/AstrBot/pull/11874) 扩展 `sk-proj`/`sk-ant` 密钥脱敏；[#11870](https://github.com/AstrBotDevs/AstrBot/pull/11870) 规范化 MCP 工具 schema 时保留字面值；[#11868](https://github.com/AstrBotDevs/AstrBot/pull/11868) 防止中转站低报 token 导致上下文膨胀。这些 PR 体量不一，但均属于平台可靠性信号。

## 7. 用户反馈摘要

从 Issue 描述及可见摘要提炼：

- **WebChat 工具调用空间占用引发明显不满**：用户希望恢复右侧侧边栏展开，避免主聊天区被大块工具调用内容挤占，并减少回翻成本。[#11753](https://github.com/AstrBotDevs/AstrBot/issues/11753)
- **多轮对话“失忆”是强痛点**：用户已排查记忆库、历史压缩和会话存储，最终发现是 assistant content 格式导致模型读不到自己上一轮回复；表现为不接话头、不认承诺、重复提问。[#11674](https://github.com/AstrBotDevs/AstrBot/issues/11674)
- **SubAgent/人格工具权限不够精细**：用户希望每个人格或子代理能启用不同内置工具，以精确分流任务并精简主 Agent 提示词；当前只能配置插件/MCP 外部工具，内置工具需改配置文件。[#8007](https://github.com/AstrBotDevs/AstrBot/issues/8007)
- **图片理解提示词需要场景化**：用户希望“主动引用图片理解”和“群聊上下文自动转述”使用不同提示词，前者详细、后者简洁。[#8214](https://github.com/AstrBotDevs/AstrBot/issues/8214)
- **更新/重启稳定性影响生产运维**：用户更新至 4.30.4 时，aiocqhttp 适配器关闭后重启流程停滞，主进程存活、WebUI 可访问，但机器人长时间离线。[#11877](https://github.com/AstrBotDevs/AstrBot/issues/11877)
- **多模态音频链路仍不完整**：QQ 群引用语音后，数据库已有 `audio_url` 和 base64 音频数据，但 OpenAI Responses 路径仍把音频替换为 `[Audio]`，模型无法评价声音。[#11875](https://github.com/AstrBotDevs/AstrBot/issues/11875)
- **反向代理部署下的安全/可用性反馈**：控制面板认证限流器以客户端 IP 为键，代理后所有客户端共享同一令牌桶，可能造成未认证锁死。[#11858](https://github.com/AstrBotDevs/AstrBot/issues/11858)
- **正向信号**：多个高影响问题在较短时间内关闭/修复，包括 #11674、#8214、#11854、#11857、#11871 等，说明维护者与贡献者对核心反馈响应较快；负向信号是 12-13 仍有新的高严重度稳定性与安全问题进入队列。

## 8. 待处理积压

- **#8007 人格中配置内置工具（长期未闭环）**：[Issue #8007](https://github.com/AstrBotDevs/AstrBot/issues/8007)  
  自 2026-05-05 创建，至 2026-12-13 仍 `OPEN`，仅 1 条评论，约 7 个月未形成明确路线图结论。涉及人格、SubAgent 与工具权限模型，建议维护者给出设计取舍或拆分子任务。
- **#11753 WebChat 工具调用展示回归需设计定论**：[Issue #11753](https://github.com/AstrBotDevs/AstrBot/issues/11753)  
  虽创建仅 5 天，但已有 3 条评论且标记 `open-for-contribution`。建议明确是恢复旧侧边栏、提供可配置项，还是优化折叠交互，避免社区贡献重复实现。
- **待合并 PR 存量 32 条，评审压力偏高**：其中大体量 PR 包括 [#11873](https://github.com/AstrBotDevs/AstrBot/pull/11873)（XXL）、[#11883](https://github.com/AstrBotDevs/AstrBot/pull/11883)（XL）、[#11868](https://github.com/AstrBotDevs/AstrBot/pull/11868)（XL）、[#11881](https://github.com/AstrBotDevs/AstrBot/pull/11881)（XXL）。建议优先分流小型 Bugfix 与大功能 PR，避免核心修复被大 PR 阻塞。
- **中小型修复待评审**：[#11832](https://github.com/AstrBotDevs/AstrBot/pull/11832) 日志清理按字面文件名处理、`OPEN`；[#11870](https://github.com/AstrBotDevs/AstrBot/pull/11870) MCP schema 字面值保留、`OPEN`；[#11876](https://github.com/AstrBotDevs/AstrBot/pull/11876) OpenAI Responses 音频保留、`OPEN`。这些与近期 Bug 直接相关，建议优先 review。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*