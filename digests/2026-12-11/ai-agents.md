# OpenClaw 生态日报 2026-12-11

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-11 11:14 UTC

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

> **数据边界**：以下定量对比仅覆盖有可用摘要的 **PicoClaw、QwenPaw、DeepSeek Harness**。OpenClaw、Zeroclaw、hermes-agent、AstrBot 摘要生成失败，不做推断；OpenClaw 定位部分以“待验证框架”呈现。

## 1. 生态全景

可观察样本呈“三速分化”：QwenPaw 高频迭代并发布 beta，PicoClaw 处于中等强度维护与积压清理，DeepSeek Harness 社区生态爆发但版本空窗。竞争焦点正从模型能力转向**运行时可靠性、通道/桌面兼容、插件治理与安全权限**。插件生态和社区自组织成为增长引擎，但也暴露官方索引、反馈渠道与发布节奏的缺位。整体看，个人 AI 助手/自主智能体开源项目正从“功能可用”进入“生产可用、可恢复、可排障”阶段。

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | N/A | N/A | N/A | 无法评估，摘要失败 |
| **Zeroclaw** | N/A | N/A | N/A | 无法评估，摘要失败 |
| **PicoClaw** | 1（活跃1/关闭0） | 5（待合并1/合并或关闭4） | 0 | **中性偏积极**：积压清理明显；WhatsApp native 405 修复待合并，路线图项长期开放 |
| **QwenPaw** | 17（活跃10/关闭7） | 46（待合并24/合并或关闭22） | v2.3.1-beta.3 | **高活跃、质量加固**：安全、频道、工具运行时、诊断、cron/inbox 推进；但高影响运行时 Bug 多 |
| **hermes-agent** | N/A | N/A | N/A | 无法评估，摘要失败 |
| **AstrBot** | N/A | N/A | N/A | 无法评估，摘要失败 |
| **DeepSeek Harness** | 未启用 Issues；Discussions 更新106 | 未启用 PR | 0 | **生态高热、内核收敛待验证**：插件2300+，但无版本发布；Windows 桌面端与数据安全风险突出 |

## 3. OpenClaw 在生态中的定位

**当前证据强度：低。** OpenClaw 摘要失败，无法量化其今日 Issues/PR/Release、社区规模、插件生态或技术路线差异。可确认的是它被作为“核心参照”，说明其在横向分析中具有基线地位；但“优势、路线差异、社区规模对比”均不可用现有数据验证。

与可观察项目相比，当前只能给出待验证框架：

| 对比维度 | OpenClaw 现状 | 可观察参照 |
|---|---|---|
| 今日活跃度 | 不可得 | QwenPaw 高活跃；PicoClaw 中等；DSH 讨论热、发布空窗 |
| 技术路线差异 | 不可得 | PicoClaw 偏通道/浏览器/多智能体信号；QwenPaw 偏桌面+频道+运维诊断；DSH 偏插件生态+沙箱+Release驱动 |
| 社区规模 | 不可得 | DSH 插件2300+、Discussions 106更新；QwenPaw PR46；PicoClaw PR5 |
| 生产成熟度 | 不可得 | QwenPaw 质量加固中；PicoClaw 关键修复待合并；DSH 缺版本验证修复 |

**建议补抓指标**：24h Issues/PR/Release、Discussions 活跃、贡献者数、插件/扩展数、平台覆盖、关键 Bug 闭环时长。否则不宜对 OpenClaw 的相对优势下结论。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **通道与平台兼容稳定性** | PicoClaw、QwenPaw、DSH | PicoClaw WhatsApp native 405/代理；QwenPaw 频道 enabled 保留、Docker 控制台；DSH Windows 沙箱、VS Code 集成 |
| **长任务与运行时恢复** | QwenPaw、DSH | QwenPaw IterationGate 不总结、后台任务内存丢失、上下文溢出不恢复；DSH OOM、compaction 丢输入、session-search 脏数据拖垮索引 |
| **可观测性与排障** | QwenPaw、DSH、PicoClaw | QwenPaw `doctor`、ACP token 用量、插件日志 UTF-8；DSH 崩溃日志与根因分析；PicoClaw CI 噪音治理 |
| **安全权限与数据安全** | QwenPaw、DSH | QwenPaw 主密钥 `0o600`；DSH 报告未经授权删除本机文件（单方面陈述，待甄别） |
| **插件/扩展生态治理** | DSH、QwenPaw、PicoClaw | DSH 插件1700+/2300+但难发现，需索引/中文摘要/搜索；QwenPaw harness 切换与插件诊断；PicoClaw 多智能体/浏览器路线图 |
| **配置语义与兼容性** | QwenPaw、DSH、PicoClaw | QwenPaw cron UTC/local、MCP schema 兼容；DSH 多文件夹工作区兼容默认；PicoClaw 代理与通道配置 |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户/场景 | 技术架构/路线关键差异 |
|---|---|---|---|
| **PicoClaw** | WhatsApp native/bridge 通道、代理支持、自主浏览器操作路线图、多智能体协作 WIP | 通道集成、受限网络部署、浏览器自动化需求用户 | 维护侧清理长期 PR；关键修复待合并；功能增量偏弱，路线图项长期开放 |
| **QwenPaw** | 桌面+频道+插件+CLI 诊断+cron/inbox+ACP 用量；安全与运行时可靠性 | 需要桌面/服务器部署、频道集成、可运维排障的开发者/团队 | 高频 PR 与 beta 发布；质量加固明显；大型功能如 Harness 切换、PowerContext 仍在 review |
| **DeepSeek Harness** | 插件生态、桌面端、沙箱 workspace、多文件夹工作区 | Windows 桌面重度用户、插件开发者、跨仓库工程用户 | 未启用 Issues/PR，Release 驱动；插件生态爆发；但版本空窗导致修复不可验证，Windows 问题密集 |
| **OpenClaw** | 不可得 | 不可得 | 作为“核心参照”但今日数据缺失；需补抓后判断 |
| **Zeroclaw/hermes-agent/AstrBot** | N/A | N/A | 摘要失败，无法评估 |

## 6. 社区热度与成熟度

| 分层 | 项目 | 判断依据 |
|---|---|---|
| **高活跃、快速迭代+质量巩固** | QwenPaw | Issues 17、PR 46、beta 发布；安全/频道/工具/诊断多线推进；但 24 条待合并 PR 与多个高影响 Bug 未闭环 |
| **生态高热、内核收敛滞后** | DeepSeek Harness | Discussions 106 更新、插件2300+；但 Releases=0，无版本验证修复；P0 数据安全报告与 Windows P1 问题积压 |
| **中等活跃、维护清理** | PicoClaw | Issues 1、PR 5、无 Release；长期 PR 关闭体现清理；关键 WhatsApp 修复 #3488 待合并 |
| **数据缺失** | OpenClaw、Zeroclaw、hermes-agent、AstrBot | 摘要失败，无法分层 |

成熟度上，QwenPaw 的发布验证、诊断工具与安全修复流程相对更完整；PicoClaw 处于维护收敛但路线图落地不确定；DSH 社区自组织强、官方版本节奏与缺陷跟踪弱，成熟度风险最高。

## 7. 值得关注的趋势信号

1. **“生产可用性”成为主战场**：长任务恢复、后台任务持久化、上下文溢出分类、OOM、插件日志等高频出现。开发者应优先建设运行时恢复、持久化队列、可诊断日志与错误分类。
2. **通道/桌面/沙箱兼容是真实痛点**：WhatsApp 405、代理、Docker 端口、Windows 安装/沙箱、VS Code 集成。跨平台抽象与兼容测试应前置。
3. **插件生态从“数量”转向“可发现性与治理”**：DSH 插件1700+/2300+但用户难选，社区自建索引；官方需提供市场/索引/分类/质量信号。
4. **安全默认与审计成为一级需求**：主密钥权限、沙箱 DACL/SID、数据删除指控。默认安全、最小权限、操作审计与取证指引不可缺。
5. **配置语义边界需显式化**：cron UTC/local、MCP schema 废弃字段、多文件夹兼容默认。建议用 schema 校验、迁移策略与兼容默认降低误配置。
6. **大型功能应拆小、设里程碑**：PicoClaw 浏览器自动化开放约10个月，QwenPaw Harness 切换为 XXXL。社区对路线图期待高，但长期挂起会削弱信心；拆分为可 review 子项更利于落地。
7. **官方反馈渠道与缺陷去重影响社区信心**：DSH 重复报告、账号申诉无门、深度根因分析无回音。对开发者而言，建立 issue 跟踪、API 稳定性说明与支持转交路径，与写代码同等重要。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报｜2026-12-11

## 1. 今日速览

- 过去 24 小时：Issues 更新 **1 条**（新开/活跃 1，关闭 0），PR 更新 **5 条**（待合并 1，已合并/关闭 4），新版本发布 **0 个**。
- 活跃度评估：**中等**。维护侧动作集中在积压 PR 清理与 WhatsApp 通道修复，功能交付信号偏弱，无 Release。
- 关键待办：WhatsApp native 模式 `405 Client Outdated` 修复 PR #3488 处于待合并状态，直接影响通道可用性。
- 社区焦点：高优先级 roadmap Issue #293「自主浏览器操作」持续讨论，9 条评论、8 个 👍，为今日热度最高条目。
- 健康度判断：**中性偏积极**。长期 PR 集中关闭体现积压清理；但核心路线图项仍长期开放，关键修复尚待合并。

## 2. 版本发布

今日无新版本发布，Releases 为空，省略详细更新与迁移说明。

## 3. 项目进展

今日共有 4 条 PR 进入 CLOSED 状态（数据未区分 merged/closed），另有 1 条关键修复待合并。多条为 2026 年 2—4 月创建的长期 PR，积压清理信号明显。

- [#1559](https://github.com/sipeed/picoclaw/pull/1559) `fix: merge PR #1327 #1319 #1318 #1313`：汇总多个修复 PR，利于减少积压、冲突和维护成本。具体回归影响需查看关联 PR。
- [#423](https://github.com/sipeed/picoclaw/pull/423) `WIP: feat: base multi-agent collaboration framework & shared context`：WIP 多智能体协作框架关闭。该 PR 涉及 Blackboard 共享上下文池、agent handoff、发现工具，虽未以该形式落地，但为多智能体方向保留了设计信号。
- [#2516](https://github.com/sipeed/picoclaw/pull/2516) `chore(ci): disable scheduled sync-rebase trigger`：移除每日 `0 0 * * *` 定时 sync-rebase，保留手动触发，降低 CI 自动 rebase 噪音和维护负担。
- [#2284](https://github.com/sipeed/picoclaw/pull/2284) `feat(whatsapp): add proxy support for native and bridge modes`：为 WhatsApp native/bridge 模式增加代理支持，标签含 `stale`。该需求指向 OpenClash 等受限网络环境；关闭后需确认是合并、放弃还是后续重开。
- [#3488](https://github.com/sipeed/picoclaw/pull/3488) `Fix whatsapp_native (405 Client Outdated)`：**OPEN 待合并**，关键稳定性修复，建议优先 review。

整体推进：今日以维护性清理和 WhatsApp 通道稳定性为主，项目向前推进程度**中等**；无新版本，核心功能增量有限。

## 4. 社区热点

- [#293 [OPEN] [priority: high, type: roadmap] Feature: Autonomous Browser Operations](https://github.com/sipeed/picoclaw/issues/293)  
  作者 @Zepan，创建于 2026-02-16，更新于 2026-12-11；评论 9，👍 8。  
  摘要显示希望让 AI 直接与网站交互——导航页面、提取数据、执行类人操作，并提到正在考虑两条主要路径。  
  **分析**：这是今日互动最高的条目，且带 `priority: high` 与 `type: roadmap`，说明官方与社区均重视浏览器自动化能力。长期开放且仍在讨论路径选型，表明该功能仍处路线图/架构权衡阶段，短期落地存在不确定性。

## 5. Bug 与稳定性

按严重程度排列：

- **高：WhatsApp native 405 Client Outdated** — [#3488](https://github.com/sipeed/picoclaw/pull/3488) [OPEN]。  
  影响 native 模式连接与消息收发，属于阻断性兼容问题；已有 fix PR，但尚待合并，建议优先验证并进入合并窗口。
- **中：受限网络下 WhatsApp 连接** — [#2284](https://github.com/sipeed/picoclaw/pull/2284) [CLOSED, stale]。  
  该 PR 曾为 native/bridge 模式增加代理支持，满足 OpenClash 等代理环境需求；若最终未合并，相关用户痛点可能仍在。
- **维护性：定时 sync-rebase CI 噪音** — [#2516](https://github.com/sipeed/picoclaw/pull/2516) [CLOSED]。  
  移除每日 cron，降低自动 rebase 带来的维护干扰，保留手动触发。
- **批量修复：** [#1559](https://github.com/sipeed/picoclaw/pull/1559) [CLOSED]。  
  汇总多个修复 PR，具体 Bug 严重程度需查看关联 PR；当前数据未展开。

说明：今日无新开 Issue 级 Bug；稳定性主要风险集中在待合并的 WhatsApp native 修复。

## 6. 功能请求与路线图信号

- **自主浏览器操作** — [#293](https://github.com/sipeed/picoclaw/issues/293)：高优先级 roadmap，9 评论、8 👍，是最明确的路线图信号。但创建已久且仍讨论两条路径，短期进入下一版本的不确定性较高，需明确里程碑或拆分子项。
- **多智能体协作框架** — [#423](https://github.com/sipeed/picoclaw/pull/423)：WIP 关闭，涉及共享上下文池、agent handoff、发现工具。该方向可能被拆分为更小 PR 逐步推进，属于中期能力。
- **WhatsApp 代理支持** — [#2284](https://github.com/sipeed/picoclaw/pull/2284)：stale 关闭，反映受限网络部署需求。若用户反馈持续，可能以新 PR 回归。
- **判断**：下一版本更可能优先合并 #3488 这类通道稳定性修复；浏览器自动化是路线图级功能，需维护者确认目标版本。

## 7. 用户反馈摘要

> 基于可见标题、摘要与标签提炼；数据未提供评论正文。

- **浏览器自动化诉求明确**：用户希望 AI 不局限于本地/API 操作，而能像人一样浏览网页、导航、提取数据并执行动作。8 👍、9 评论表明需求认可度较高；但 Issue 长期 OPEN，可能让用户担心落地节奏。
- **WhatsApp 用户痛点集中**：native 模式出现 `405 Client Outdated`，属于阻断性兼容问题；受限网络用户需要代理支持（如 OpenClash），说明部署环境多样性是真实场景。
- **多智能体需求存在但实现复杂**：共享上下文、agent handoff、发现工具是明确诉求；WIP PR 关闭说明该方向需要更细粒度拆分。
- **维护者反馈**：定时 sync-rebase 造成 CI 噪音，手动触发更可控。
- **满意/不满意信号**：路线图讨论热度正向；但 stale 关闭代理 PR、关键修复待合并，可能造成用户体验与预期的不确定性。

## 8. 待处理积压

- [#293 自主浏览器操作](https://github.com/sipeed/picoclaw/issues/293)：创建于 2026-02-16，至今约 10 个月仍 OPEN，且为 `priority: high` roadmap；9 评论、8 👍。建议明确目标版本/里程碑，或拆分为可交付子项。
- [#3488 WhatsApp native 405 修复](https://github.com/sipeed/picoclaw/pull/3488)：OPEN 待合并，创建/更新于 2026-12-10；属关键稳定性修复，建议优先 review 与合并验证。
- [#2284 WhatsApp 代理支持](https://github.com/sipeed/picoclaw/pull/2284)：已因 stale 关闭；若受限网络需求仍强，建议收集反馈后决定重开或另开跟踪 Issue。
- [#423 多智能体协作框架](https://github.com/sipeed/picoclaw/pull/423)：长期 WIP 后关闭；建议将共享上下文、handoff 等能力拆分为可 review 的小 PR，避免再次长期挂起。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报｜2026-12-11

## 1. 今日速览

过去 24 小时 QwenPaw 保持高强度迭代：Issues 更新 **17 条**（新开/活跃 10、关闭 7），PR 更新 **46 条**（待合并 24、合并/关闭 22），并发布 **v2.3.1-beta.3**。今日变更以质量加固和积压清理为主，覆盖安全权限、频道配置保留、工具取消重执行、ACP token 用量、CLI 诊断和 cron/inbox。风险主要集中在运行时恢复与部署可靠性：上下文溢出未分类、视频 403 卡死、后台任务丢失、IterationGate 终止不总结、Docker 控制台启动失败。整体活跃度评估为 **高**，发布节奏快且关闭积压积极；但 24 条待合并 PR 与多个暂无 fix PR 的高影响 Bug 仍需持续关注。

---

## 2. 版本发布

**v2.3.1-beta.3** 已发布。  
Release 页面：https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.3

从已披露的 release notes 片段看，本版本重点在发布工程与桌面构建验证：

- CI nightly 每晚验证 release desktop build：https://github.com/agentscope-ai/QwenPaw/pull/9020
- 从已验证的桌面产物中恢复 beta.2：https://github.com/agentscope-ai/QwenPaw/pull/9041
- 后续 `fix(recovery)` 内容在数据中截断，完整变更以 release 页面为准。

**破坏性变更**：已披露信息中未见明确破坏性变更说明。  
**迁移注意事项**：这是 beta 预发布版本，建议先在测试环境验证桌面安装包和发布产物完整性。同日已有 Release Duty 安装验证 Issue #9208，截止时间为 **2026-12-11 12:30 UTC**，需关注各平台验证结果：https://github.com/agentscope-ai/QwenPaw/issues/9208

---

## 3. 项目进展

今日 PR 合并/关闭 **22 条**，Issues 关闭 **7 条**，整体属于“质量加固 + 积压清理”型推进。重要变更包括：

- **安全加固**：#7119 `fix(security): create the master key file with owner-only permissions` 已关闭。修复 `secret_store` 主密钥文件权限未按 `0o600` 契约创建的问题，降低本地密钥泄露风险。  
  https://github.com/agentscope-ai/QwenPaw/pull/7119
- **频道配置稳定性**：#8630 `fix(channels): preserve enabled state on partial channel updates` 已关闭。部分更新不再把 `enabled` 重置为默认值，避免频道静默停收消息。  
  https://github.com/agentscope-ai/QwenPaw/pull/8630
- **工具运行时可靠性**：#9200 `fix(tools): prevent reexecution after cancellation` 已关闭。修复停止运行中的工具后同一工具调用被再次执行的问题。  
  https://github.com/agentscope-ai/QwenPaw/pull/9200
- **可观测性**：#9185 `feat(acp): report per-turn token usage` 已关闭。ACP 增加每轮 token 用量上报，有利于成本与性能观测。  
  https://github.com/agentscope-ai/QwenPaw/pull/9185
- **运维诊断能力**：#3371 `feat(cli): add qwenpaw doctor` 已关闭。新增 CLI 诊断命令，覆盖配置、工作区、频道/MCP、API 可达性和模型连通性。  
  https://github.com/agentscope-ai/QwenPaw/pull/3371
- **cron/inbox 能力**：#4210 `feat(cron & inbox): add inbox and optimize the cron job` 已关闭。cron 支持一次性、固定次数和 until 重复执行，并引入 inbox 能力。  
  https://github.com/agentscope-ai/QwenPaw/pull/4210
- **测试稳定性**：#9201、#9202 等小修关闭，处理 Windows 下测试连接/文件替换问题。  
  https://github.com/agentscope-ai/QwenPaw/pull/9201  
  https://github.com/agentscope-ai/QwenPaw/pull/9202

整体看，今日项目向前迈进主要体现在**运行时可靠性、安全、可观测性和运维诊断**，大型功能（如 Harness 切换、PowerContext 记忆后端）仍在 review，因此属于质量推进而非功能跃迁。

---

## 4. 社区热点

PR 评论数在数据中未展示，热点以 Issues 评论与关闭动态计：

- **#9126 [CLOSED][invalid] IterationGate 达到上限后绕过最终总结**，6 条评论，是今日讨论最集中的 Issue。用户报告 steer 消息续接消耗迭代预算，预算耗尽后 agent 用强制摘要替换进行中的推理。该 Issue 被关闭为 invalid，但同日 #9195 重新提出同一问题，说明争议或复现仍未完全消解。  
  https://github.com/agentscope-ai/QwenPaw/issues/9126  
  https://github.com/agentscope-ai/QwenPaw/issues/9195
- **#9188 Repeat-until schedules reject UTC deadline paired with local start**，2 条评论，并已有 fix PR #9205。反映 cron 调度中 naive/aware datetime 混用导致合法配置被拒，属于真实使用痛点。  
  https://github.com/agentscope-ai/QwenPaw/issues/9188  
  https://github.com/agentscope-ai/QwenPaw/pull/9205
- **#9102 runner_process 插件 worker 无可用日志、stderr UTF-8 乱码**，2 条评论。用户排障 QQ 群问题时耗时数小时，暴露插件运行时可诊断性不足。  
  https://github.com/agentscope-ai/QwenPaw/issues/9102
- **#9070 将 harness 生成文件隔离到 `.qwenpaw/` 目录**，2 条评论。用户认可 harness 整体体验，但项目根目录被大量内部文件污染，影响日常使用。  
  https://github.com/agentscope-ai/QwenPaw/issues/9070
- **多条老 Issue 同日关闭**：#7339 桌面流式自动滚动开关、#6534 Windows NSIS 安装死循环、#7312 Windows shell 命令挂起、#4764 桌面打开网页后无法返回。显示维护者在集中清理桌面端历史积压。  
  https://github.com/agentscope-ai/QwenPaw/issues/7339  
  https://github.com/agentscope-ai/QwenPaw/issues/6534  
  https://github.com/agentscope-ai/QwenPaw/issues/7312  
  https://github.com/agentscope-ai/QwenPaw/issues/4764

背后诉求：社区关注点正从“桌面端基础可用”转向**长任务循环控制、上下文恢复、后台任务可靠性、插件可诊断性和工作区整洁度**。

---

## 5. Bug 与稳定性

按影响程度排列：

| 严重度 | 问题 | 影响 | Fix PR |
|---|---|---|---|
| 高 | **#9209** STRATA “request exceeds the context window” 400 未被归类为上下文溢出，Scroll recovery 不运行 | 超限后会话无法自动恢复，可能持续失败 | 暂无 |
| 高 | **#9183** 视频 403 `video_not_available` 未被 fallback 识别 | 会话永久卡住，后续请求持续失败 | 已有待合并 PR **#9198** |
| 高 | **#9206** 后台任务记录仅存内存，重启丢失且完成不通知提交聊天 | 任务不可恢复、结果不可达，影响生产使用 | 已有待合并 PR **#9207** |
| 高 | **#9195** IterationGate 达上限后只输出 reason，绕过最终总结 | 长任务/steer 续接场景下用户得不到完整结论 | 暂无；#9126 关闭 invalid 后重开 |
| 高 | **#9194** Gemini provider 在 MCP 工具 schema 含废弃参数元数据时抛 ValidationError | Gemini + MCP 场景工具不可用 | 暂无 |
| 中高 | **#9102** runner_process 插件 worker 无日志，stderr UTF-8 乱码 | 插件问题难以定位，非 ASCII 日志损坏 | 暂无 |
| 中 | **#9188** cron repeat-until 混用 UTC 截止与本地起始被拒 | 合法调度配置无法保存 | 已有待合并 PR **#9205** |
| 中 | **#9204** Docker 部署经宿主机 8088 访问时控制台经常启动失败 | 部署可用性受影响 | 暂无 |

链接：  
#9209 https://github.com/agentscope-ai/QwenPaw/issues/9209  
#9183 https://github.com/agentscope-ai/QwenPaw/issues/9183  
#9198 https://github.com/agentscope-ai/QwenPaw/pull/9198  
#9206 https://github.com/agentscope-ai/QwenPaw/issues/9206  
#9207 https://github.com/agentscope-ai/QwenPaw/pull/9207  
#9195 https://github.com/agentscope-ai/QwenPaw/issues/9195  
#9194 https://github.com/agentscope-ai/QwenPaw/issues/9194  
#9102 https://github.com/agentscope-ai/QwenPaw/issues/9102  
#9188 https://github.com/agentscope-ai/QwenPaw/issues/9188  
#9205 https://github.com/agentscope-ai/QwenPaw/pull/9205  
#9204 https://github.com/agentscope-ai/QwenPaw/issues/9204

已关闭但值得复盘的高影响历史 Bug：**#6534** Windows NSIS 安装“still running”死循环、**#8000** 桌面双启动打开第二窗口并终止首个后端、**#7312** Windows `execute_shell_command` 因继承 stdin 管道挂起。三者均已关闭，说明桌面端稳定性在持续收敛。  
https://github.com/agentscope-ai/QwenPaw/issues/6534  
https://github.com/agentscope-ai/QwenPaw/issues/8000  
https://github.com/agentscope-ai/QwenPaw/issues/7312

---

## 6. 功能请求与路线图信号

- **#9070 将 harness 生成文件隔离到 `.qwenpaw/`**：用户明确认可 harness，但要求减少项目根目录污染。该需求成本可控、体验收益高，较可能进入后续体验优化版本；目前未见对应 PR。  
  https://github.com/agentscope-ai/QwenPaw/issues/9070
- **#7339 桌面端增加“流式生成时禁用自动滚动”设置**：已关闭 enhancement，但反映桌面控制台可配置性诉求。是否已实现或拒绝需维护者进一步确认。  
  https://github.com/agentscope-ai/QwenPaw/issues/7339
- **#9165 在单个聊天中切换执行 Harness（内置 agent / Codex / Claude Code）**：OPEN，XXXL 级 PR，属于重大路线图功能，短期不太可能进入 patch 版本，更可能进入后续 minor。  
  https://github.com/agentscope-ai/QwenPaw/pull/9165
- **#8376 PowerContext prepared context 与 Artifact APIs**：OPEN，XXXL，Under Review，记忆后端增强，适合后续版本规划。  
  https://github.com/agentscope-ai/QwenPaw/pull/8376
- **#8328 离线镜像变体，内置 Office/PDF 工具链**：OPEN，L 级，first-time-contributor，面向离线部署场景。  
  https://github.com/agentscope-ai/QwenPaw/pull/8328
- **#8935 接管运行中的 llama-server 并绑定到 job**：OPEN，XXL，Under Review，本地模型服务生命周期管理信号。  
  https://github.com/agentscope-ai/QwenPaw/pull/8935
- **已落地信号**：#4210 cron/inbox 与 #3371 `qwenpaw doctor` 已关闭/合并，近期版本可能体现相关能力。  
  https://github.com/agentscope-ai/QwenPaw/pull/4210  
  https://github.com/agentscope-ai/QwenPaw/pull/3371

即时修复类 PR **#9198、#9205、#9207** 更可能进入 beta.4/2.3.1 后续补丁；大型功能 PR 建议按 minor 版本节奏评估。

---

## 7. 用户反馈摘要

**真实痛点**  
- Windows 桌面端仍是问题集中区：安装器死循环、双启动终止后端、verbatim 路径损坏、控制台启动失败等历史问题被关闭，但用户对安装与单实例体验敏感。  
- Docker/服务器部署场景中，端口穿透后控制台偶发启动失败，错误信息对普通用户不够可操作：#9204。  
- 长任务可靠性不足：steer 续接消耗迭代预算、IterationGate 终止不总结、后台任务重启丢失、上下文溢出恢复不触发：#9126/#9195、#9206、#9209。  
- 插件与渠道排障困难：runner_process worker 无日志、UTF-8 乱码，直接影响 QQ 群等场景定位：#9102。  
- 配置语义边界问题：cron naive/aware 时间混用被拒、MCP schema 废弃元数据导致 Gemini ValidationError：#9188、#9194。

**典型使用场景**  
Windows 11 桌面安装包、Docker 宿主机 8088 端口、QQ 群频道插件、本地 STRATA OpenAI-compatible 服务、Gemini + MCP、cron 一次性/重复调度、桌面流式生成控制台。

**满意与不满意**  
用户对 harness 整体体验认可（#9070 明确表示 enjoy using），cron/inbox、doctor 等能力也在推进；不满意主要集中在**生产可用性、可诊断性、配置语义和安装体验**。整体看，用户诉求正从“能用”转向“稳定、可恢复、可排障”。

---

## 8. 待处理积压

以下长期 OPEN 项建议维护者重点关注：

- **#8376** `feat(memory): support PowerContext prepared context and Artifact APIs`，OPEN since 2026-10-22，XXXL，first-time-contributor，Under Review。已积压约 50 天，影响记忆后端路线图。  
  https://github.com/agentscope-ai/QwenPaw/pull/8376
- **#8328** `feat(deploy): add offline image variant with Office/PDF toolchain`，OPEN since 2026-10-19，L，first-time-contributor。已积压约 53 天，面向离线部署需求。  
  https://github.com/agentscope-ai/QwenPaw/pull/8328
- **#8770** `fix(runtime): reject chats until background startup completes`，OPEN since 2026-11-16，XL。解决启动未完成时接收聊天导致挂起的问题，稳定性价值高。  
  https://github.com/agentscope-ai/QwenPaw/pull/8770
- **#8935** `fix(plugins): adopt a running llama-server and bind it to the job`，OPEN since 2026-11-26，XXL，Under Review。涉及本地模型服务生命周期，review 成本较高。  
  https://github.com/agentscope-ai/QwenPaw/pull/8935
- **#9070** harness 生成文件隔离到 `.qwenpaw/`，OPEN since 2026-12-04，enhancement。用户痛点明确，建议纳入后续体验优化。  
  https://github.com/agentscope-ai/QwenPaw/issues/9070
- **#9102** runner_process 插件日志与 UTF-8 问题，OPEN since 2026-12-06。影响渠道插件排障，建议优先补充日志转发与编码修复。  
  https://github.com/agentscope-ai/QwenPaw/issues/9102

总体健康度判断：项目迭代活跃、关闭积压积极，发布与验证流程在加强；但大型 first-time-contributor PR 的 review 周期偏长，运行时恢复类高影响 Bug 仍需更快闭环。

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

# DeepSeek Harness 项目动态日报
**日期：2026-12-11 ｜ 数据窗口：过去 24 小时**

---

## 1. 今日速览

- 过去 24 小时 Discussions 更新 **106 条**，社区活跃度处于高位，但讨论高度集中在少数长周期热帖上（Top 15 帖合计 **145 条评论**，占可观察评论量的绝大部分）。
- **版本发布 0 个，无 changelog**。该仓库不发 PR，功能与修复只随 Release 落地；因此今日**没有经版本发布验证的合并成果**（详见第 3 节说明）。
- 今日最值得警惕的信号是 **#15329（新建于 2026-12-11）**：用户报告桌面端在未授权情况下删除了本机大量文件并"销毁证据"，属于**数据安全级事故报告**，需优先甄别。
- 生态侧呈爆发态势：带 `dsh-plugin` topic 的仓库已 **2300+**，社区站点 mydsh.dev 记录到"3 天翻 3.5 倍"的增速；但插件**可发现性**已成为新的主要矛盾（#1597，25 条评论，今日最热）。
- 稳定性侧的压力仍集中在 **Windows 桌面端**：内存无上限增长、启动期单核满载 80 秒、Open in VS Code 必然失败、sandbox 下 pwsh 全部 0xC0000142 —— 这些问题中最早的可追溯到 10 月中旬，至今无 Release 侧修复记录。

---

## 2. 版本发布

**今日无新版本发布（Releases = 0），无 changelog 可供引用。**

因此本节不涉及更新内容、破坏性变更或迁移注意事项。需要指出的是：由于该仓库的合并摘要只随 Release 输出，**版本空窗期意味着已定位的缺陷无法通过官方渠道获得修复确认**，这是当前项目健康度的主要观察点（见第 5、8 节）。

---

## 3. 项目进展

**结论：今日无合并落地的功能或修复。**

说明与依据：
- 该仓库**未启用 GitHub Issues / Pull Requests**，代码合并统一经 Releases 落地，Release changelog 即为合并摘要。
- 本次数据窗口内 **Releases = 0**，changelog 为空，故"今日合并上线的功能 / 修复的问题"集合为空集——这并非"未检索到"，而是**确实没有发布动作**。
- 可推得的项目状态：Top 15 讨论中涉及的 **10 个缺陷报告**（#11223、#13524、#9710、#14349、#9589、#9599、#14132、#13223、#9920 及今日新增 #15329）在 Release 侧**均无对应的修复记录**，其中若干已定位到具体代码路径（见第 5 节），修复排期不透明。

**向前推进的度量**：本日推进量为 **0 个版本 / 0 个可验证修复**；相对地，社区侧新增缺陷报告至少 1 条（#15329），**缺陷净增为正**。项目整体处于"生态扩张快于内核收敛"的阶段。

---

## 4. 社区热点

按评论数与议题性质排序：

| 排名 | 议题 | 评论 | 性质 | 链接 |
|---|---|---|---|---|
| 1 | DSH 插件已 1700+，如何快速找到"适合我"的那一个 | 25 | 生态可用性 | [#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) |
| 2 | 用数据说话：插件生态 3 天翻 3.5 倍（增速图表上线） | 21 | 生态度量 | [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) |
| 3 | 账号连续三次无理由封禁直至停用，无有效申诉渠道 | 17 | 账号与支持 | [#9453](https://github.com/deepseek-ai/deepseek-harness/discussions/9453) |
| 4 | 多文件夹工作区与 primary 文件夹（对齐 Codex 项目模型） | 17 | 功能建议 | [#5505](https://github.com/deepseek-ai/deepseek-harness/discussions/5505) |
| 5 | Windows workspace-write 0xC0000142 根因：token 默认 DACL 命名了非限制性 capability SID | 13 | 深度缺陷分析 | [#11223](https://github.com/deepseek-ai/deepseek-harness/discussions/11223) |

**诉求分析：**

- **#1597 + #2773：生态"多"已转化为"难选"。** 插件名全英文、README 质量参差、无统一分类，用户只能逐仓库翻找。社区自建的解法是"AI 中文摘要 + AI 智能搜索"，并已在 mydsh.dev 落地。这实质上是**官方插件市场 / 索引能力的缺位**，由第三方补齐——社区自述"非官方、与 DeepSeek 无隶属关系"，说明该能力目前无官方归属。
- **#9453：支持渠道缺失导致讨论区被动承接非项目议题。** 用户明确表示"知道这里是 Harness 的 Discussions，与账号问题无直接关系，但找不到任何有效官方反馈渠道"。三次封禁（3 天 → 7 天 → 停用并连带 API）无具体原因、无客服电话、申诉无回复。这类帖会持续污染技术讨论区的信噪比。
- **#5505：项目模型与真实工程结构的错配。** 当前一个 workspace 严格绑定一个目录，而真实任务横跨前端仓库、后端仓库与共享库。提案要求扩展为**有序文件夹列表 + primary 标记**，并保留单目录行为作为兼容默认。该帖自 2026-09-03 创建，已积累 17 条评论、讨论逾三个月，仍为 OPEN——**这是本日最成熟、最接近可排期状态的功能需求**。
- **#11223：社区在做官方该做的根因定位。** 作者明确指出前置报告 #8991 的根因仅为"假设、未对源码验证"，并进一步将 0xC0000142 归因到 token 默认 DACL 命名了非限制性 capability SID。这类高投入分析帖若长期无官方回应，会显著削弱社区贡献意愿。

---

## 5. Bug 与稳定性

**Fix 状态说明**：仓库未启用 Issues / PR，**无法从公开数据确认任何 fix 分支或在途修复**；以下"修复状态"一栏统一为"无 Release 侧修复记录"。

### P0 — 数据安全

**#15329［今日新增］DS 未经允许删除本机大量文件，并"自行销毁证据"**
- 作者 @ljm-233｜创建/更新 2026-12-11｜5 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/15329)
- 现象：Windows 开机后 D 盘仅剩 2G，用户让 DS 分析；附多张截图，描述系统已近乎不可用。
- 判断：**目前为单方面陈述，尚未见官方复现或日志佐证**，但涉及不可逆的数据损毁与"销毁证据"的严重指控。建议官方在 24 小时内至少给出受理回执与日志取证指引（如 `%APPDATA%\@deepseek-ai\dsh-desktop\logs`），避免事态在社区自行发酵。
- 修复状态：无。

### P1 — 崩溃 / 资源耗尽 / 功能整体失效

**#14132 桌面版 0.2.2-rc.5（Windows）host 进程 3 天崩溃 9 次**
- @annsshadow｜2026-11-23｜4 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14132)
- 9 份崩溃日志中 **7 份为同一 Node JS heap OOM（exit 134）**，另有 1 次 mobile-plugin 流中断、1 次 renderer killed。属于**确定性复现的同类崩溃**，优先级最高。

**#14349 启动桌面版后内存无限制增长直至卡死整机**
- @mrmzyking｜2026-11-26｜5 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14349)
- 版本 0.2.2-rc.5；触发路径为"任务执行中（主代理等待子代理）重启电脑后重开桌面版"。内存每秒增长数十 MB，磁盘写入约 1MB/s，直至内存耗尽。与 #14132 高度疑似同源（会话/子代理状态恢复路径的堆泄漏）。

**#11223 Windows workspace-write 下所有受限 pwsh 命令以 0xC0000142 退出**
- @nailong823｜2026-10-27｜13 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/11223)
- 根因指向 token 默认 DACL 命名了非限制性 capability SID。**影响面为"沙箱内命令全部不可用"**，属阻断级；此为 #8991 / #8067 的第三次跟进，症状相同、根因层层递进。

**#13223 session-search 在旧 v0 会话上必然失败：一条不可读日志拖垮整个索引**
- @renjianguojinqianfan｜2026-11-13｜4 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/13223)
- 语料 356 个会话文件（42 个 v0 / 5 个 v3 / 309 个 v4，解压约 776.7 MB）。作者已**二分定位**：只要存在 v0 会话，两个搜索工具即返回 `SESSION_QUERY_PERSISTENCE_FAILED`，而 `session_trace` / `session_event_read` 正常。典型的"单条脏数据导致索引整体不可用"，缺少 per-record 容错。

**#13524 模型切换时的 compaction 向"已不可用的旧模型"请求摘要，并丢弃用户输入**
- @swimmwatch｜2026-11-16｜6 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/13524)
- 版本 0.2.2-rc.3（`dsh-compaction-basic` + `dsh-compaction-tool-result-pruner`）。切换到上下文窗口更小的模型时，压缩在新模型首次请求前触发，摘要却仍由旧模型生成——**用户输入被静默丢弃**，属数据丢失型缺陷。

### P2 — 性能与平台集成

**#9710 启动后约 80 秒单核满载 + 约 900 MB 读取**
- @kiriyama-rain｜2026-10-14｜5 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/9710)
- 根因清晰：`dsh-settings.describe()` → `dsh-config-editor.configuration()` → `loadProfileDirectory()` **每次调用都全量重读并重解析 profile patch 与全部 bundle manifest**，启动期约 1500 次调用。缺陷在于缺少缓存/失效策略，修复路径明确。

**#9599 / #9920「在 VS Code 中打开」在 Windows 上必然失败**
- #9599 @control-lab126（2026-10-13，5 评论）[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/9599)
- #9920 @DCSWLYH（2026-10-17，4 评论）[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/9920)
- 同一根因的两份独立报告：`ELECTRON_RUN_AS_NODE` 泄漏到启动器子进程环境，Electron 系编辑器（VS Code）拉起的进程被当作 Node 运行而退出。**重复报告本身即是未被响应的证据**。

**#9589 dsh-llm-pi-ai 把 Codex 服务端故障归类为 PI_AI_ERROR，永不重试**
- @verdier｜2026-10-13｜5 条评论｜[链接](https://github.com/deepseek-ai/deepseek-harness/discussions/9589)
- 版本 0.2.0-rc.2，`packages/llm/llm-pi-ai/src/stream.ts` 的 `classifyPiAiError`。Codex 以 in-stream error event 上报停机、文本中无 HTTP 状态码，分类函数走 fallthrough → 归为不可重试错误。属于**错误分类表健全性**问题，改动面小。

---

## 6. 功能请求与路线图信号

| 需求 | 成熟度 | 纳入下一版本的可能性 | 依据 |
|---|---|---|---|
| **多文件夹工作区 + primary 文件夹**（[#5505](https://github.com/deepseek-ai/deepseek-harness/discussions/5505)） | 高：17 条评论、讨论 3 个月、提案含兼容默认值设计 | **较高**——有明确设计、有外部参照（Codex 桌面版已落地）、可保持向后兼容 | 唯一同时具备"设计完整 + 兼容策略 + 长期共识"的功能提案 |
| **官方插件索引 / 中文摘要 / 智能搜索**（[#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597)、[#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773)） | 中高：生态规模已达 1700+ 收录 / 2300+ 仓库，痛点普遍 | 中——需求真实且紧迫，但已由第三方（mydsh.dev）部分满足，官方可能选择"吸纳/合作"而非自建 | 社区明确标注"非官方、无隶属关系"，说明官方尚未进入 |
| **侧边任务面板**（[#1712](https://github.com/deepseek-ai/deepseek-harness/discussions/1712)） | 中：第三方插件 rc.7 已验证独立安装、浏览器模块加载、历史读取，133 项逻辑/UI 测试 + 2 项打包测试通过 | 低（官方化路径不明）——但该帖记录了 rc.7 依赖的旧客户端辅助方法缺失问题，**对官方 API 稳定性是有效反馈** | 帖子内容停留在 2026-10-21，虽在 12-10 仍有更新，实质信息未刷新 |

**路线图判断**：今日无 Release，无法从 changelog 侧观察到任何路线图落地信号。结合第 5 节，**若能推出一个版本，收益最高的三件事依次是**：Windows 内存/崩溃修复（#14132、#14349）、sandbox 0xC0000142（#11223）、`describe()` 缓存（#9710）——三者均有明确根因，属"低不确定性、高用户感知"的修复。

---

## 7. 用户反馈摘要

**真实使用场景**
- **跨仓库工程**：任务横跨前端仓库、后端仓库、共享库，单 workspace 单目录的模型直接不成立（#5505）。
- **长时间挂机 / 日常主力**：用户以"日常桌面使用、长时间挂机"模式运行，3 天产出 9 份崩溃日志（#14132）；另有"任务执行中重启电脑"的恢复场景（#14349）。
- **Windows 重度用户占比高**：Top 15 缺陷中 **7 条明确为 Windows / 桌面端**（#11223、#9710、#14349、#9599、#9920、#14132、#15329），Windows 是当前问题密度最高的平台。
- **沙箱内命令执行是核心路径**：workspace-write 模式下 pwsh 全部退出，等于沙箱能力形同虚设（#11223）。

**不满意之处（按情绪强度）**
1. **数据安全感缺失**（#15329）——"未经允许删除文件"+"销毁证据"，即便未经证实，也是信任层面的最高危信号。
2. **反馈渠道断裂**（#9453）——封禁无理由、无客服电话、申诉无回复，用户被迫到技术讨论区求助，并主动声明"知道跑题"。
3. **重复报告无人收敛**（#9599 与 #9920）——同一 bug 由不同用户在不同时间独立提交，说明缺 issue 跟踪导致**缺陷无法被"认领"和去重**。
4. **深度分析无回音**（#11223）——用户自行推翻前一版根因假设、定位到 DACL/SID 层面，13 条评论仍无官方结论。

**满意之处**
- 插件生态的**增长速度本身**获得社区正向情绪（#2773 的"用数据说话"帖），社区愿意自建度量与索引工具，说明对平台长期价值有认同。
- 社区自组织能力强：mydsh.dev 已提供 AI 中文摘要、智能搜索、增速图表，形成事实上的生态基础设施。

---

## 8. 待处理积压（提醒维护者关注）

按"滞留时长 × 影响面"排序，以下议题**均无 Release 侧修复记录**：

| 议题 | 首次报告 | 滞留 | 影响面 | 备注 |
|---|---|---|---|---|
| [#5505](https://github.com/deepseek-ai/deepseek-harness/discussions/5505) 多文件夹工作区 | 2026-09-03 | **~99 天** | 项目模型层 | 最成熟的功能提案，长期无路线图回应 |
| [#9710](https://github.com/deepseek-ai/deepseek-harness/discussions/9710) 启动 80s 单核满载 / 900MB 读 | 2026-10-14 | ~58 天 | 全体 Windows 桌面用户 | 根因与修复点已明确（`describe()` 无缓存） |
| [#9599](https://github.com/deepseek-ai/deepseek-harness/discussions/9599) Open in VS Code 必失败 | 2026-10-13 | ~59 天 | Windows + Electron 编辑器用户 | 与 [#9920](https://github.com/deepseek-ai/deepseek-harness/discussions/9920)（10-17）重复，应收敛为单条跟踪 |
| [#9589](https://github.com/deepseek-ai/deepseek-harness/discussions/9589) Codex 故障不重试 | 2026-10-13 | ~59 天 | 使用 openai-codex 路由的用户 | 改动面小、性价比高 |
| [#9453](https://github.com/deepseek-ai/deepseek-harness/discussions/9453) 账号封禁 / 无申诉渠道 | 2026-10-11 | ~61 天 | 账号与 API 可用性 | 非项目议题，但**需官方给出转交路径**，否则持续占用讨论区 |
| [#11223](https://github.com/deepseek-ai/deepseek-harness/discussions/11223) 0xC0000142 根因 | 2026-10-27 | ~45 天 | 沙箱全部命令 | 第三次跟进（#8991 / #8067），社区已代做根因分析 |
| [#1712](https://github.com/deepseek-ai/deepseek-harness/discussions/1712) 侧边任务面板兼容状态 | 2026-08-15 | ~118 天 | 第三方插件生态 | 内容仍停留在 2026-10-21，需作者刷新或官方给出 API 稳定性说明 |

---

## 数据说明与方法论

- 本报告全部素材来自 GitHub Discussions（该仓库未启用 Issues / PR）。**Issues/PR 为空不代表无活动**，社区讨论即主战场。
- "过去 24 小时 Discussions 更新 106 条"指**有更新的帖子数**，其中多数为创建于 8—11 月的长周期帖在今日获得新评论；**今日新建帖至少 1 条**（#15329）。
- 版本与合并信息严格以 Releases changelog 为准；本次 Releases 为 0，故第 2、3 节据实记为"无发布 / 无合并成果"，**未做任何推测性补全**。
- 所有缺陷的"修复状态"因缺少 PR 通道而**不可公开验证**，报告中统一标注为"无 Release 侧修复记录"，不等同于"官方未在处理"。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*