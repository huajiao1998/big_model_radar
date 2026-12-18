# OpenClaw 生态日报 2026-12-18

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-18 01:05 UTC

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

# 个人 AI 助手 / 自主智能体开源生态横向对比分析  
**数据窗口：2026-12-18（过去 24 小时）**  
**数据口径说明**：本次 7 个项目中仅 Zeroclaw、hermes-agent 有可用日报；OpenClaw、PicoClaw、QwenPaw、AstrBot、DeepSeek Harness 摘要生成失败，相关定量结论缺失。以下分析对数据缺口显式标注，避免过度外推。

---

## 1. 生态全景

在可观测样本中，个人 AI 助手/自主智能体生态仍处于高活跃开发期，但竞争焦点正从“功能有无”转向**可靠交付、可观测性、成本控制与安全边界**。项目分化明显：Hermes 处于功能扩张与多端体验快速迭代阶段，Zeroclaw 更偏向自托管多代理运行时与架构治理。共同瓶颈集中在 MCP 连接生命周期、跨端/多代理会话一致性、插件治理、发布/CI 韧性。工程化议题（canary 交付、自动合并、健康检查、发布重试）已成为项目成熟度的重要指标。但本次 5 个项目数据缺失，整体生态判断存在样本偏差，尤其无法量化 OpenClaw 的当日表现。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（24h） | PR 更新（24h） | Release（24h） | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 数据缺失 | 数据缺失 | 数据缺失 | 核心参照，但本次摘要失败，无法评估 |
| **Zeroclaw** | 23 条（活跃/新开 15，关闭 8） | 50 条（待合并 41，合并/关闭 9） | 0 | 高活跃；关闭多条 S1/S2，稳定性收窄，但 41 条待合并 PR 显示评审吞吐瓶颈 |
| **PicoClaw** | 数据缺失 | 数据缺失 | 数据缺失 | 摘要失败，无法评估 |
| **QwenPaw** | 数据缺失 | 数据缺失 | 数据缺失 | 摘要失败，无法评估 |
| **hermes-agent** | 492 条（活跃/新开 470，关闭 22） | 500 条（待合并 407，合并/关闭 93） | 1 个 canary（v1.0.6） | 极活跃；修复节奏健康，但积压快速膨胀，Issue 关闭率仅约 4.5% |
| **AstrBot** | 数据缺失 | 数据缺失 | 数据缺失 | 摘要失败，无法评估 |
| **DeepSeek Harness** | 数据缺失 | 数据缺失 | 数据缺失 | 摘要失败，无法评估 |

**关键量化对比**：可观测样本中，Hermes 的 Issue/PR 更新量约为 Zeroclaw 的 21 倍/10 倍；两者待合并 PR 占比均约 82%，说明**评审与合并吞吐是共性瓶颈**。但 OpenClaw 数据缺失，不能据此判断其社区规模落后或领先。

---

## 3. OpenClaw 在生态中的定位

**数据约束**：OpenClaw 本次摘要失败，无法取得当日 Issues、PR、Release、贡献者与社区讨论数据。因此不能对其社区规模、技术路线或健康度做量化结论。

**可确认的生态位判断**：
- **优势预期**：作为“核心参照”，OpenClaw 更可能承担生态锚点/基线实现角色；其价值在于为其他项目提供对照标准，而非仅由当日活跃度体现。
- **与同类差异**：可观测项目中，Zeroclaw 明显向**自托管多代理运行时、WebUI/ZeroCode、多代理热切换、发布/CI 韧性**分化；Hermes 向**桌面+多平台个人助理、主动式 Agent、插件 hook 治理、移动端与 ACP 集成**分化。OpenClaw 的具体路线本日不可验证。
- **社区规模对比**：可观测流量为 Hermes 492 Issues / 500 PR、Zeroclaw 23 / 50；OpenClaw 无数据，无法比较。决策者若需判断 OpenClaw 生态位，应补采其 Issues/PR 更新、release 频率、贡献者数、渠道覆盖与插件生态数据。

**结论**：本次数据不足以证明 OpenClaw 领先或落后；只能确认生态中已出现“基础设施型”（Zeroclaw）与“多端个人助手型”（Hermes）两条清晰分化路线。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目与证据 | 具体诉求 |
|---|---|---|
| **MCP 可靠性与连接生命周期** | Zeroclaw #12767、#13426；Hermes #127942、#143502、#108215 | 瞬态失败后健康检查应准确、通知/响应解析正确、lazy 加载生效、daemon 重启后自动重连 |
| **多代理/跨端会话上下文** | Zeroclaw #13258、#12258/#12259；Hermes #4335、#152798、#172211 | 热切换模型不返回 `SESSION_BUSY`、跨代理 prompt/message、CLI/Telegram 共享会话、pin 状态一致、支持进行中回合分支 |
| **发布/CI 与评审吞吐** | Zeroclaw #13333、#11839、#13453、#11943；Hermes canary 日更、#172111 | 跨平台构建重试可靠、macOS 构建不超时、防止 Scoop 降级/误推、低风险 PR 自动合并 |
| **可观测性、性能与成本** | Zeroclaw #13248、#12767；Hermes #153727、#167992、#169875、#170347 | trace 不丢、`/health` 不误绿、GIL/IME 延迟治理、压缩摘要膨胀可控、prompt cache TTL 正确 |
| **插件/运行时架构治理** | Zeroclaw #12697；Hermes #64231 | 运行时拆分为更小 crate、统一 hook 分类学、减少一次性补丁与长期 XL PR |
| **安全与身份边界** | Zeroclaw #12707、#13458；Hermes #172116、#172053、#172050 | OIDC refresh、Gemini 工具参数不丢、Authorization 大小写覆盖、AppleScript 注入加固、Slack sender 归属正确 |
| **渠道体验一致性与多模态** | Zeroclaw #11743、#13421；Hermes #171166、#148341 | Telegram/Slack 对齐 Matrix reasoning 流式展示、图片进入视觉上下文、移动端语音 STT、i18n |
| **操作者/桌面 UX** | Zeroclaw #13414/#13415/#13418、#13467/#13468；Hermes #163051、#152798、#167992 | 多代理 Mission Control、自然语言生成代理人格、ZeroCode 编辑效率、Desktop 回归与输入延迟治理 |

---

## 5. 差异化定位分析

> 仅基于可用日报分析；OpenClaw 及其余 4 项目数据缺失，不能做功能/架构差异判断。

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **Zeroclaw** | 自托管多代理运行时、渠道插件、WebUI/ZeroCode、发布/CI 韧性、OIDC、MCP 韧性 | 平台/运维团队、自托管多代理用户、K8s/容器运行场景 | 推进 runtime crate 拆分、多代理热切换、跨代理 session prompting/message、渠道插件轮询优化；偏基础设施化 |
| **Hermes** | 桌面+多平台个人助理、主动式 Agent、插件 hook、移动端、ACP、多 profile 网关 | 个人多端用户、插件开发者、多 profile 自托管用户 | Desktop/gateway/多平台 session stores 并行；canary 日更；重视安全修复与低风险自动合并；偏消费级多端体验 |
| **OpenClaw** | 本日数据缺失；仅能定位为核心参照 | 不可由本日数据判断 | 不可由本日数据判断 |
| **其余 4 项目** | 数据缺失 | 数据缺失 | 数据缺失 |

**核心差异**：Zeroclaw 更像“多代理运行时 + 运维平台”，Hermes 更像“跨端个人助理 + 插件生态”。两者都在补 MCP、会话状态和安全边界，但 Zeroclaw 的痛点在评审吞吐与运行时拆分，Hermes 的痛点在积压清理与桌面/移动端体验。

---

## 6. 社区热度与成熟度

| 分层 | 项目 | 判断依据 |
|---|---|---|
| **极活跃 / 快速迭代** | Hermes | 492 Issues、500 PR、407 待合并、1 个 canary；93 条 PR 合并/关闭，修复集中在安全与配置正确性；但 Issue 关闭率约 4.5%，积压膨胀明显 |
| **高活跃 / 质量巩固与架构治理** | Zeroclaw | 23 Issues、50 PR、0 release；关闭 8 条 Issue（含 S1/S2），稳定性补强；41 条待合并 PR，评审吞吐是主要瓶颈 |
| **核心参照但不可评估** | OpenClaw | 摘要失败，无法分层 |
| **数据不足** | PicoClaw、QwenPaw、AstrBot、DeepSeek Harness | 摘要失败，无法判断 |

**成熟度判断**：
- **Hermes**：功能扩张期 + 安全收敛并行，交付节奏快，但维护带宽承压，长期 P2 积压需专项清理。
- **Zeroclaw**：处于质量巩固/架构治理阶段，S1/S2 关闭是积极信号，但 XL PR 与架构 tracker 占用评审带宽。
- **共性**：两者待合并 PR 占比均约 82%，说明“提交快于评审”是当前生态的普遍工程瓶颈。

---

## 7. 值得关注的趋势信号

1. **从响应式助手转向主动式 Agent**  
   Hermes #158538 获 31 评论，核心维护者发起，要求识别航班/预约/截止日期并自动建任务，且任务卡需用户批准。开发者应提前设计“主动建议—用户审批—执行”的状态机与权限边界。

2. **MCP 正从“能接”进入“可靠运维”阶段**  
   Zeroclaw #12767/#13426 与 Hermes #127942/#143502/#108215 均暴露连接生命周期问题。建议将 MCP 连接建模为可观测状态机，覆盖 lazy 加载、瞬态失败、健康检查、重连与通知/响应区分。

3. **跨端会话统一成为个人助手核心诉求**  
   Hermes #4335 获 22 评论/7👍，Zeroclaw 推进跨代理 session prompting/message 与热切换。开发者应抽象统一 session store，避免 CLI、桌面、Telegram/Slack 各自为政。

4. **成本与性能可观测性成为长会话刚需**  
   Hermes #169875 压缩摘要雪球、#153727 GIL 饥饿、#170347 prompt cache TTL；Zeroclaw #13248 trace 丢失。建议内置 token/延迟/缓存命中遥测，避免“不可观测的性能退化”。

5. **发布工程与评审吞吐决定项目成熟度**  
   Zeroclaw 的 CI/发布类 S1/S2 与 Hermes 的 canary 日更、bot 自动合并形成对照。低风险 PR 自动合并、跨平台构建重试、发布防降级应成为智能体项目的基础设施。

6. **插件/hook 治理与安全边界同步紧迫**  
   Hermes #64231 的 hook 分类学讨论达 33 评论，同时 #172116/#172053/#172050 显示 Authorization、AppleScript、Slack sender 等安全修复在收敛；Zeroclaw #12697 推进 runtime 拆分。插件生态扩张必须先定生命周期与权限模型。

7. **渠道体验一致性与多模态是下一阶段竞争点**  
   Zeroclaw #11743 要求 Telegram/Slack 对齐 Matrix reasoning 流式展示，Hermes #171166 要求 Android 语音走 STT、#148341 要求移动端 i18n。多端体验一致性、语音/图片输入将直接影响个人助手可用性。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-18）

## 1. 今日速览
过去 24 小时项目保持高活跃：Issues 更新 23 条（新开/活跃 15、关闭 8），PR 更新 50 条（待合并 41、已合并/关闭 9），但无新版本发布。社区讨论集中在运行时拆分、发布/CI 稳定性、多代理热切换与 MCP 韧性。今日关闭了多条 S1/S2 问题，稳定性面有所收窄；但 41 条待合并 PR 显示评审与合并吞吐仍是主要瓶颈。路线图信号集中在 WebUI/ZeroCode 操作体验、Gemini 原生工具调用、OIDC 刷新和内存召回控制。

## 2. 版本发布
今日无新版本发布（0 个），Latest Releases 为空，故省略详细发布说明。

## 3. 项目进展
- **PR 侧**：过去 24 小时 50 条 PR 更新，其中 41 条待合并、9 条已合并/关闭。明细中可见的关闭 PR 为 [#13421](https://github.com/zeroclaw-labs/zeroclaw/pull/13421) `feat(tools): add read_image to enter an image into visual context`，主题是让本地图片进入模型视觉上下文；若最终合并，将补强多模态工具链。
- **Issue 侧**：今日关闭 8 条，覆盖 CI/发布、MCP 协议、Gemini 工具参数、运行时清理和渠道插件轮询等。

| 已关闭 Issue | 意义 |
|---|---|
| [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) Gemini 顶层工具参数被静默丢弃 | S1 工作流阻塞问题关闭，Gemini prompt-based tool calling 正确性改善 |
| [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) Cross-Platform Build 重试误拒兄弟目标归档 | S1 CI 阻塞问题关闭，跨平台构建重试可靠性提升 |
| [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) 日志写入落后时 trace 事件被静默丢弃 | S2 可观测性丢失问题关闭 |
| [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) 重试旧 release 可能降级 Scoop bucket | 发布重试安全性改善 |
| [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) Streamable HTTP MCP 将通知误当响应 | MCP 传输协议正确性修复 |
| [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) Docker Publish 拒绝非 release tag 推送 | 发布流程防误操作增强 |
| [#13321](https://github.com/zeroclaw-labs/zeroclaw/issues/13321) 删除未调用的 `SessionStore::insert_for_prompt` | 运行时 API 清理 |
| [#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284) 渠道插件 HTTP 请求完成后立即轮询 | 渠道插件消息时延改善 |

整体看，项目今日主要向前推进“稳定性补强 + 架构治理”：S1/S2 问题关闭较多，但大型功能 PR 仍大量待评审，合并吞吐低于更新量。

## 4. 社区热点
PR 评论数字段在提供数据中缺失，以下以 Issues 讨论热度排序。

| 热度条目 | 评论/反应 | 诉求分析 |
|---|---:|---|
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) `[Tracker]: Split zeroclaw-runtime into smaller crates` | 7 评论 / 👍1 | 运行时拆分是当前架构主线，涉及模块归属、PR 顺序和负责人协调，讨论最热 |
| [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) 移除 Stable workflow 整文件 digest 测试 | 3 评论 | 减少脆弱测试，保留语义断言，反映发布测试维护成本 |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) V4 热切换模型与实时设置 | 2 评论 | 多代理场景下避免 `SESSION_BUSY` 和 daemon 重载中断 |
| [#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743) Telegram/Slack 流式草稿展示 reasoning | 2 评论 | 对齐 Matrix 已有能力，提升渠道体验一致性 |
| [#11839](https://github.com/zeroclaw-labs/zeroclaw/issues/11839) macOS universal 构建接近 180 分钟超时 | 2 评论 | 发布门禁过慢，可能阻塞 GitHub Release |
| [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) MCP 启动瞬态失败后无工具且 `/health` 仍绿 | 2 评论 | 运维可观测性与启动韧性不足 |

背后共同诉求是“可运维性、发布韧性、多代理热操作和渠道体验一致性”。

## 5. Bug 与稳定性
按严重程度排列；提供数据未显示直接关联的 fix PR 时，标注为“未见直接 fix PR”。

| 严重度 | 条目 | 状态 | 影响 | Fix PR 情况 |
|---|---|---|---|---|
| S1 | [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) Gemini 顶层工具参数被静默丢弃 | CLOSED | prompt-based tool calling 工作流阻塞 | 未见直接 fix PR；相关方向 PR [#13279](https://github.com/zeroclaw-labs/zeroclaw/pull/13279) 在开，但未标注关闭该 Issue |
| S1 | [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) Cross-Platform Build 重试误拒兄弟目标归档 | CLOSED | CI 工作流阻塞 | 未见直接 fix PR |
| S2 | [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) MCP 启动瞬态失败导致无工具且 `/health` 绿 | OPEN | 降级行为，影响 K8s/容器运行 | 未见直接 fix PR |
| S2 | [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) `piper` TTS 向 Piper HTTP server 发送 OpenAI 风格请求 | OPEN | Piper TTS 无法对接自身 HTTP 服务 | 未见直接 fix PR |
| S2 | [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) UTF-16LE 日日志导致 Markdown memory list 失败 | OPEN | Windows 编辑器保存场景下记忆列表不可用 | 未见直接 fix PR |
| S2 | [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) 日志写入落后时 trace 事件被丢弃 | CLOSED | 可观测性数据丢失 | 未见直接 fix PR |
| S2 | [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) 重试旧 release 可能降级 Scoop bucket | CLOSED | 发布产物回退风险 | 未见直接 fix PR |
| 未标 | [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) Streamable HTTP MCP 将通知误当响应 | CLOSED | MCP 传输解析错误 | 未见直接 fix PR |

稳定性判断：今日关闭多条 S1/S2，阻塞面收窄；但 MCP 启动韧性、Piper TTS 协议兼容、UTF-16LE 记忆读取仍是开放风险。

## 6. 功能请求与路线图信号
- **WebUI / Operator UX 信号较强**：[#13414](https://github.com/zeroclaw-labs/zeroclaw/issues/13414) 四代理 Mission Control 布局、[#13415](https://github.com/zeroclaw-labs/zeroclaw/issues/13415) 自然语言生成可编辑代理人格、[#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) agent-first WebUI 工作区，均标注为 #13413 子项，可独立启动；另有 [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) 聊天代码块复制按钮。该方向可能进入后续版本。
- **ZeroCode 可用性**：[#13467](https://github.com/zeroclaw-labs/zeroclaw/issues/13467) 外部编辑器打开 prompt composer、[#13468](https://github.com/zeroclaw-labs/zeroclaw/issues/13468) 可展开 Config 字段解释；与在开 PR [#13380](https://github.com/zeroclaw-labs/zeroclaw/pull/13380) ZeroCode TUI 响应式布局优化相呼应，是候选落地项。
- **多代理实时设置**：[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) 提出在 v0.9.2 支持 V4 热切换模型和 live settings；但无 release 说明，无法确认版本纳入。
- **渠道体验一致性**：[#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743) 处于 `status:in-progress`，要求 Telegram/Slack 对齐 Matrix 的 reasoning 流式展示。
- **安全身份与 OIDC**：[#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) 是 OIDC refresh grants 实施 tracker；对应 PR [#13462](https://github.com/zeroclaw-labs/zeroclaw/pull/13462) 已开，安全与设备会话续期是明确路线。
- **模型/工具能力**：PR [#13279](https://github.com/zeroclaw-labs/zeroclaw/pull/13279) Gemini 原生工具调用、[#13318](https://github.com/zeroclaw-labs/zeroclaw/pull/13318) 按 agent 关闭自动记忆召回、[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313) 私有 webapp 聊天渠道、[#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258)/[#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) 跨代理 session prompting/message，均在开；成熟度较高者更可能进入下一版本。

## 7. 用户反馈摘要
- **多代理热操作痛点**：切换某 agent 模型时可能返回 `SESSION_BUSY`，重载 daemon 又会中断等待工具审批的其他 agent（[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)）。
- **可观测性不足**：MCP 启动瞬态失败后 agent 失去全部 MCP 工具，但 `/health` 仍为绿，运维难以及时发现（[#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767)）。
- **协议兼容问题**：Piper TTS 默认按 OpenAI 语音协议请求 `/v1/audio/speech`，无法对接 Piper 自身 HTTP server（[#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)）。
- **跨平台使用场景**：Windows 编辑器将日日志保存为 UTF-16LE 后，Markdown memory list 失败（[#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389)）。
- **编辑效率诉求**：Config 字段解释常被截断，prompt composer 较小，长 prompt 编辑不便（[#13468](https://github.com/zeroclaw-labs/zeroclaw/issues/13468)、[#13467](https://github.com/zeroclaw-labs/zeroclaw/issues/13467)）。
- **发布/CI 可靠性敏感**：macOS 通用构建接近超时、Cross-Platform 重试误拒、Scoop 降级、Docker dispatch 误推等均被用户明确指出（[#11839](https://github.com/zeroclaw-labs/zeroclaw/issues/11839)、[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333)、[#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453)、[#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943)）。
- **认可点**：Matrix `single_message` 已能流式展示模型 reasoning，用户希望 Telegram/Slack 对齐，说明该能力被认可（[#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743)）。
- **典型场景**：多 agent 构建/审查/支持同屏监控（[#13414](https://github.com/zeroclaw-labs/zeroclaw/issues/13414)）、自托管 webapp 聊天（[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)）、K8s 容器运行 daemon（[#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767)）。

## 8. 待处理积压
| 类型 | 条目 | 创建时间 | 状态/关注理由 |
|---|---|---:|---|
| PR | [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) persistent session prompt attachments | 2026-08-27 | OPEN、size:XL，跨多模块，长期评审 |
| PR | [#11589](https://github.com/zeroclaw-labs/zeroclaw/pull/11589) operator override exceeded cost limit | 2026-10-07 | OPEN，文档字段 `cost.allow_override` 长期未被实现 |
| Issue | [#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743) Telegram/Slack reasoning streaming | 2026-10-14 | OPEN、in-progress，渠道体验一致性 |
| Issue | [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) 移除 Stable workflow digest 测试 | 2026-10-17 | OPEN，发布测试脆弱性，3 评论 |
| Issue | [#11839](https://github.com/zeroclaw-labs/zeroclaw/issues/11839) macOS Universal 构建超时 | 2026-10-18 | OPEN，直接阻塞发布门禁 |
| PR | [#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258) / [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) 跨代理 session prompt/message | 2026-11-06 | OPEN、size:XL，需设计评审 |
| Issue | [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) runtime 拆分 tracker | 2026-11-23 | OPEN，7 评论，架构主线 |
| Issue | [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) OIDC refresh grants tracker | 2026-11-25 | OPEN、risk:high，安全身份能力 |
| PR | [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) literal argv 无 shell 执行 | 2026-11-26 | OPEN、size:XL、安全相关 |

积压信号：41 条待合并 PR 中多个为 `size:XL`、`risk:high`、`needs-author-action`。建议维护者优先分流可直接合并的 CI/测试小 PR，并对长期 XL PR 明确设计决策与负责人，避免评审带宽被热点 tracker 长期占用。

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

# Hermes Agent 项目动态日报
**日期：2026-12-18** | 数据窗口：过去 24 小时

---

## 1. 今日速览

- **活跃度极高，但积压快速膨胀**：过去 24 小时 Issues 更新 492 条（新开/活跃 470、关闭仅 22），PR 更新 500 条（待合并 407、已合并/关闭 93），净增约 448 条活跃 Issue 和 314 条待处理 PR，维护带宽明显承压。
- **Canary 持续交付**：发布 `canary.20261217T064500Z-v1.0.6`，延续每日 canary 节奏，生产稳定性信号积极。
- **修复节奏健康但以 P2 为主**：今日关闭/合并的 PR 集中在安全与配置正确性（Authorization header、Slack sender、macOS AppleScript、Docker 附件），说明团队正在系统性收敛高风险面。
- **社区讨论聚焦三大主线**：插件生命周期治理（#64231，33 评论）、主动式 Agent 能力（#158538，31 评论）、跨平台会话上下文共享（#4335，22 评论 / 7 👍）。
- **健康度判断**：开发动能强、修复持续落地，但 Issue 关闭率仅 4.5%，长期 P2 积压（最早可追溯至 2026-03）需要专项清理，否则将稀释维护者对高价值回归问题的响应能力。

---

## 2. 版本发布

### `canary.20261217T064500Z-v1.0.6`（Canary 构建）
- **发布日期**：2026-12-17
- **发布链接**：https://github.com/NousResearch/hermes-agent/releases
- **可获取信息**：Release 标题为 `Hermes Agent v1.0.6+canary.20261217T064500Z`，提供 Hermes Desktop 下载表（macOS Apple Silicon 提供 DMG）。
- **更新内容**：数据源中 `HERMES_BUILDS_TABLE` 及后续正文被截断，**无法确认具体变更集、破坏性变更与迁移注意事项**。
- **建议**：作为 canary 通道版本，不建议生产环境直接采用；需等待正式 v1.0.6 release notes 补全后评估是否包含 schema/配置迁移。

> ⚠️ 数据完整性说明：本次 release 正文不完整，无法提供破坏性变更清单。维护者若需面向用户的迁移指引，建议在正式版发布时补齐 `HERMES_BUILDS_TABLE` 与变更摘要。

---

## 3. 项目进展

今日已合并/关闭的关键 PR（共展示 5 条 CLOSED，对应总量 93 条合并/关闭）：

| PR | 类型 | 推进内容 | 链接 |
|---|---|---|---|
| #172116 | bug / P2 | **Authorization header 大小写不敏感覆盖**：修复配置的 Authorization 头在任意大小写下都替换 OpenAI SDK 默认 bearer，避免双 header 并发现象 | [链接](https://github.com/NousResearch/hermes-agent/pull/172116) |
| #172053 | security / P3 | **macOS open 阶梯 AppleScript 注入加固**：应用名改为参数传入，消除 `tell application "<name>"` 的脚本注入面 | [链接](https://github.com/NousResearch/hermes-agent/pull/172053) |
| #172050 | security / P3 | **Slack 消息发送者归属修正**：Assistant 生命周期事件缓存的 opener 不再被误用为后续消息 sender，避免共享频道身份错配 | [链接](https://github.com/NousResearch/hermes-agent/pull/172050) |
| #172126 | P3 | **PM 原生二进制版本检查环境收敛**：限定 PATH、临时目录与 locale，减少环境污染与不确定性 | [链接](https://github.com/NousResearch/hermes-agent/pull/172126) |
| #172111 | P3 (bot) | **JS 格式化自动修复**：`pnpm run fix` 机器人流水线，CI 通过后自动 squash 合并 | [链接](https://github.com/NousResearch/hermes-agent/pull/172111) |

**同日关闭的 Issue（3 条可见）**：
- #163323 — Prompt cache 时钟对 `process://` 子进程传输的误分类（P2）→ 已修复关闭
- #121880 — `bound_model_input_without_hygiene` 在 assistant tool_call 处切片导致 Gemini HTTP 400（P2）→ 已修复关闭
- #164194 — Desktop workspace pill 命名错误（P2）→ 已修复关闭

**推进评估**：今日合并以**安全加固 + 配置正确性**为主，属于"降低尾部风险"型推进；功能性推进（如 #172211 会话分支、#170347 prompt cache TTL、#148214 reasoning replay opt-out）仍处于 OPEN 状态，尚未落地。整体前进了约 1 个 canary 周期的量级，但相对 500 条 PR 流量，合并吞吐（~18.6%）偏低。

---

## 4. 社区热点

按讨论热度排序：

| 排名 | Issue/PR | 热度 | 核心诉求 | 链接 |
|---|---|---|---|---|
| 1 | #64231 插件生命周期事件目录与 hook 批量处置 | 33 评论 | 需要**统一的 hook 分类学**，避免十几个一次性 `VALID_HOOKS` 补丁腐化；带 `needs-decision` 标签，等待架构决策 | [链接](https://github.com/NousResearch/hermes-agent/issues/64231) |
| 2 | #158538 Proactivity in Hermes | 31 评论 | 从"被动响应"转向**主动式 Agent**：识别用户提到的航班/预约/截止日期并自动建任务，且每张任务卡需用户先批准 | [链接](https://github.com/NousResearch/hermes-agent/issues/158538) |
| 3 | #4335 跨平台会话上下文共享（CLI ↔ Telegram） | 22 评论 / **7 👍** | 各平台 session store 隔离，用户希望 CLI 与 Telegram 共享同一会话上下文；今日获赞最高 | [链接](https://github.com/NousResearch/hermes-agent/issues/4335) |
| 4 | #163051 Desktop 重设计回归追踪器 | 19 评论 / 4 👍 | #152168 重设计成为默认后的 bug/UX 回归集中追踪，逐行对照 `main` 验证 | [链接](https://github.com/NousResearch/hermes-agent/issues/163051) |
| 5 | #152798 Desktop 会话 pin 状态回写错误 | 19 评论 / 4 👍 | 多客户端下 unpin 后被另一客户端重新 pin，本地 stale pin 列表被推送到服务端 | [链接](https://github.com/NousResearch/hermes-agent/issues/152798) |
| 6 | #112639 RFC：基于语义状态的脚本级 computer use | 17 评论 | 追求"编译脚本级"的计算机交互速度，引入 runahead 执行与自动研究 | [链接](https://github.com/NousResearch/hermes-agent/issues/112639) |

**分析**：社区诉求呈"三层结构"——**基础设施层**（#64231 插件治理、#4335 会话共享）决定生态可扩展性；**能力层**（#158538 主动性、#112639 computer use）决定产品差异化；**体验层**（#163051、#152798）反映重设计后的回归阵痛。值得注意的是，#64231 与 #158538 均由核心维护者 @teknium1 发起，说明主动性能力与插件治理已进入官方路线图讨论阶段。

---

## 5. Bug 与稳定性

### P2（高优先级）

| Issue | 问题 | 影响面 | 是否有 fix PR |
|---|---|---|---|
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | macOS 15 profile 多路复用网关 GIL 饥饿，69–84% 循环时间耗在 `take_gil`，触发 exit 75 重启与 `session.resume` 30s 超时 | 性能 / 多 profile 用户 | 未见 |
| [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) | Desktop unpin 后被另一客户端重新 pin，stale 本地 pin 列表推送服务端 | 会话状态一致性 | 未见 |
| [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) | MCP `lazy: true` 永不生效：SDK 默认 `ttlMs=0` 致 schema 缓存立即过期，stdio server 仍急切拉起 | MCP / 启动性能 | 未见 |
| [#131433](https://github.com/NousResearch/hermes-agent/issues/131433) | 已正确关闭的 cron run 在 Desktop 中首次回复后变只读 | Cron / Desktop | 关联 #124945 但未修复 |
| [#108215](https://github.com/NousResearch/hermes-agent/issues/108215) | macOS cua-driver daemon 重启后 `computer_use` 永久卡死，`MCPError(CONNECTION_CLOSED)` 未归类为 closed session 且不重连 | computer use | 未见 |
| [#169875](https://github.com/NousResearch/hermes-agent/issues/169875) | 迭代压缩摘要雪球：旧摘要（含锚点索引/逐字消息/恢复脚注）以 "PRESERVE all" 重注入最多 160K 字符，首条用户消息被截到 4K，无输出遥测 | 长会话 / 成本 | 未见 |
| [#167992](https://github.com/NousResearch/hermes-agent/issues/167992) | Desktop 长会话（3.3M 字符）输入延迟：真实 CJK IME 90–360ms vs 合成 insertText 0–11ms | Desktop 输入体验 | 未见 |
| [#143502](https://github.com/NousResearch/hermes-agent/issues/143502) | ACP 会话中 config 声明的 MCP server 报 "not connected"（0.00s，无连接尝试） | 编辑器集成 | 未见 |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | Android 语音消息作为普通文件附件到达，gateway 从不执行 STT | 移动端 / 语音 | 未见 |
| [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) | GPT-Live（ChatGPT 订阅）拒绝 `session.thinking.append`，只接受 `session.update` / `output_audio` | 语音 / 订阅用户 | 未见 |
| [#139795](https://github.com/NousResearch/hermes-agent/issues/139795) | `/model` picker 在 auth.json 任何写入后丢失 live-only 模型（凭据指纹含 auth.json mtime） | 模型切换 | 未见 |
| [#146237](https://github.com/NousResearch/hermes-agent/issues/146237) | Desktop Kanban 跨 profile 重分配卡片 403 `profile_scope_mismatch` | Kanban / 多 profile | 未见 |
| [#98789](https://github.com/NousResearch/hermes-agent/issues/98789) | `hermes chat --query-file` 文本含 Rich 未闭合标签导致启动崩溃 | CLI 启动 | 未见 |

### P3（中低优先级）
- [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) — `.muse-plugin` 未跳过，`obra/superpowers` 持续误报 schema 警告（#101962 的不完整修复）
- [#85117](https://github.com/NousResearch/hermes-agent/issues/85117) — `check_systemd_timing_alignment()` 无条件查询 `--user` scope，系统级安装误报 stale unit
- [#63395](https://github.com/NousResearch/hermes-agent/issues/63395) — Matrix 加密房间 cron 投递成功后日志洪泛 `database pool has been stopped` 并断连
- [#122119](https://github.com/NousResearch/hermes-agent/issues/122119) — anti-stall 守卫漏判中英文续写，工具调用后丢失 ack fallback
- [#153927](https://github.com/NousResearch/hermes-agent/issues/153927) — CLI 附加到消息平台会话时，转发 slash 命令一律 `permission_denied`（2 👍）

**今日已修复关闭**：#163323、#121880、#164194（见第 3 节）。

**稳定性结论**：桌面端与多 profile 网关是当前故障密度最高的两个面；性能类问题（#153727 GIL、#167992 IME、#169875 压缩膨胀）尚无 fix PR，建议优先排期。

---

## 6. 功能请求与路线图信号

| 功能请求 | 热度/信号 | 相关已有 PR | 纳入下一版本可能性 |
|---|---|---|---|
| **主动式 Agent**（#158538） | 31 评论，由核心维护者发起，明确要求"任务卡需用户批准" | 未见直接 PR | **高** — 官方路线图讨论，符合 Agent 产品演进方向 |
| **跨平台会话上下文共享**（#4335） | 22 评论 / 7 👍，社区呼声最高 | 未见直接 PR | **中高** — 与 gateway 架构强相关，需 session store 改造 |
| **插件生命周期目录 / hook 分类学**（#64231） | 33 评论，带 `needs-decision` | 涉及批量 pending hook PR | **中** — 架构决策未定，可能延后 |
| **脚本级 computer use RFC**（#112639） | 17 评论，属于探索性 RFC | 未见 | **低** — 长期研究型 |
| **移动端 i18n 17 语言**（#148341） | 9 评论 / 2 👍 | 未见 | **中** — Desktop/Web 已有现成词表，移植成本可控 |
| **Reasoning replay 模型级 opt-out**（#148214） | PR 已开（2026-11-03） | 自身即 PR | **中高** — 已有实现，待 review |
| **Prompt cache implicit_ttl 解析**（#170347） | PR 已开（2026-12-15） | 自身即 PR | **高** — 针对 DeepSeek 72h 缓存的实际收益，review 后可合 |
| **会话分支支持进行中回合**（#172211） | 今日新开 PR，HADESK-1042 | 自身即 PR | **高** — 带 tracker ID，属既定工作项 |

**信号解读**：功能面正从"响应式助手"向"主动式 Agent + 跨端一致体验"迁移；基础设施侧则在补插件治理与 prompt-cache 语义正确性。移动端 i18n 与语音 STT（#171166）是移动 beta 用户最直接的体验缺口。

---

## 7. 用户反馈摘要

**真实痛点（按频次与情绪强度）**：
1. **跨端割裂感强**：CLI、Telegram、Desktop、移动端各自为政，用户反复要求会话上下文共享（#4335）与跨端 pin 状态一致（#152798）。
2. **Desktop 重设计回归阵痛**：追踪器 #163051 逐行列出回归，社区以 4 👍 表达共鸣；工作区命名（#164194）、输入延迟（#167992）、cron 只读（#131433）是高频抱怨点。
3. **性能与成本焦虑**：GIL 饥饿（#153727）导致服务自愈重启、压缩摘要雪球（#169875）推高 token 成本且无遥测，用户对"不可观测的性能退化"敏感。
4. **MCP 连接可靠性**：`lazy` 失效（#127942）、ACP 下 "not connected"（#143502）、daemon 重启后不重连（#108215）——MCP 生态扩张带来连接生命周期管理债。
5. **移动端功能缺口**：语音消息不走 STT（#171166，2 👍）、无 i18n（#148341，2 👍）、iOS GPT-Live 无 agent handoff（#171167，1 👍）。

**满意信号**：P2 修复（#163323、#121880、#164194）在 24h 内关闭，说明高优先级问题响应及时；canary 日更也给了尝鲜用户快速验证通道。

**不满意信号**：部分 P2（#152798 创建 2026-11-10、#153727 创建 2026-11-11）逾一个月无 fix PR；`needs-decision` 标签的 #64231 自 7 月以来悬而未决，社区对"决策延迟"有隐性不满。

**典型使用场景**：多 profile 网关（15 profiles）、自托管 + 三端 Desktop + 浏览器客户端、Telegram/Matrix/Slack/Google Chat 多平台接入、Cron 定时任务、Kanban 任务管理、编辑器 ACP 集成。

---

## 8. 待处理积压（提醒维护者关注）

### 长期未关闭的高讨论 Issue

| Issue | 创建时间 | 积压时长 | 优先级 | 风险点 |
|---|---|---|---|---|
| [#4335](https://github.com/NousResearch/hermes-agent/issues/4335) 跨平台会话上下文 | 2026-03-31 | ~8.5 个月 | P2 / needs-decision | 社区最高赞（7👍），架构级诉求 |
| [#64231](https://github.com/NousResearch/hermes-agent/issues/64231) 插件 hook 目录 | 2026-07-14 | ~5 个月 | P3 / needs-decision | 33 评论，阻塞一批 pending hook PR |
| [#63395](https://github.com/NousResearch/hermes-agent/issues/63395) Matrix cron 日志洪泛 | 2026-07-12 | ~5 个月 | P2 | E2EE + 连接池生命周期 |
| [#85117](https://github.com/NousResearch/hermes-agent/issues/85117) systemd 误报 | 2026-08-13 | ~4 个月 | P3 | 系统级安装用户误报 |
| [#98789](https://github.com/NousResearch/hermes-agent/issues/98789) Rich markup 崩溃 | 2026-08-30 | ~3.5 个月 | P2 | CLI 启动崩溃，修复面小 |
| [#103093](https://github.com/NousResearch/hermes-agent/issues/103093) 邮件认证信任边界 | 2026-09-04 | ~3.5 个月 | P2 / security | GHSA 残留硬化 |
| [#108215](https://github.com/NousResearch/hermes-agent/issues/108215) computer_use 卡死 | 2026-09-11 | ~3 个月 | P2 | 需连接重试状态机 |
| [#112639](https://github.com/NousResearch/hermes-agent/issues/112639) computer use RFC | 2026-09-16 | ~3 个月 | P3 | 长期研究型，可明确标记 `future` |
| [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) `.muse-plugin` 警告 | 2026-09-27 | ~2.7 个月 | P3 | 修复不完整 |
| [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) MCP lazy 失效 | 2026-09-29 | ~2.7 个月 | P2 / duplicate | 启动性能 |
| [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) Desktop pin 回写 | 2026-11-10 | ~1.2 个月 | P2 | 会话状态一致性 |
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) GIL 饥饿 | 2026-11-11 | ~1.2 个月 | P2 / perf | 服务自愈重启 |

### 长期 OPEN 的 PR

| PR | 创建时间 | 状态 | 关注点 |
|---|---|---|---|
| [#68957](https://github.com/NousResearch/hermes-agent/pull/68957) CLI `--env` 被 REMAINDER 吞掉 | 2026-07-21 | OPEN / needs-decision | 约 5 个月，属易修的小 bug，建议尽快裁决 |
| [#148214](https://github.com/NousResearch/hermes-agent/pull/148214) reasoning replay opt-out | 2026-11-03 | OPEN | 约 1.5 个月，解决反复推理循环的实际收益 |
| [#170347](https://github.com/NousResearch/hermes-agent/pull/170347) prompt cache implicit_ttl | 2026-12-15 | OPEN | 近 3 天，处于 review 黄金窗口 |

### 维护者行动建议
1. **专项清理 `needs-decision` 队列**（#64231、#4335、#68957）：这三项合计 77 条评论，是社区注意力黑洞，建议指定 owner 在两周内给出裁决或降级为 `future`。
2. **P2 性能三件套排期**（#153727、#167992、#169875）：均无 fix PR，且均影响长会话核心体验。
3. **PR 吞吐优化**：#172111 等 bot PR 自动合并机制可复制到更多低风险类别（docs、fmt），以缓解 407 条待合并队列。

---

*日报生成依据：GitHub 公开数据快照（2026-12-18）。数据源中 Release 正文与 PR 评论数字段存在截断/缺失，相关结论已标注不确定性。*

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