# OpenClaw 生态日报 2026-12-10

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-10 10:03 UTC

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

# 个人 AI 助手/自主智能体开源生态横向对比报告  
**数据窗口：2026-12-10 过去 24 小时**  
**数据口径说明**：仅 PicoClaw、QwenPaw、DeepSeek Harness 有可用摘要；OpenClaw、Zeroclaw、hermes-agent、AstrBot 摘要生成失败，相关指标记为 N/A，不做推断。

---

## 1. 生态全景

2026-12-10 的样本显示，个人 AI 助手/自主智能体生态明显分化：少数项目处于高频 Issue/PR 迭代，部分项目进入维护收口，另有多个核心项目因摘要失败形成观测缺口。需求重心正从“功能可用”转向“生产级可靠”：跨平台稳定性、渠道热更新、长任务治理、安全默认策略、成本可观测性成为共同议题。插件生态、消息渠道和桌面端是三条并行竞争线，发布工程与生态治理能力开始直接影响口碑。整体看，社区热度不低，但“活跃度”与“发版/修复落地能力”并不等价，横向比较受数据透明度限制。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 健康度评估 |
|---|---:|---:|---:|---|
| **OpenClaw** | N/A（摘要失败） | N/A | N/A | **未知**；作为核心参照，本次无数据，无法评估 |
| **Zeroclaw** | N/A | N/A | N/A | **未知**；摘要失败 |
| **PicoClaw** | 更新 1；活跃 0；关闭 1 | 更新 2；待合并 0；关闭/合并 2 | 0 | **低活跃、维护收口**；积压表面清零，但关键 QQ 渠道回归以 `[stale]` 关闭，存在复核风险 |
| **QwenPaw** | 更新 34；活跃 23；关闭 11 | 更新 44；待合并 29；处理 15 | 0 | **高活跃、评审瓶颈**；Issue 关闭率约 32%，PR 处理率约 34%，待合并占 66%，质量压力集中在 Windows、长会话、渠道热更新 |
| **hermes-agent** | N/A | N/A | N/A | **未知**；摘要失败 |
| **AstrBot** | N/A | N/A | N/A | **未知**；摘要失败 |
| **DeepSeek Harness** | Issues/PR 未启用；Discussions 更新 115，Top15 累计评论 168 | 不适用 | 0 | **社区生态强、核心发版静默**；缺陷响应偏弱，Windows 沙箱问题存续 60 天无 fix，Intel macOS 断供约 30 天 |

**简评**：QwenPaw 是今日唯一呈现“高吞吐迭代”的项目；DeepSeek Harness 呈现“高讨论、低发版”的割裂状态；PicoClaw 处于低活跃维护态；其余项目因摘要失败无法纳入量化对比。

---

## 3. OpenClaw 在生态中的定位

**数据边界**：OpenClaw 本次摘要失败，无法获得 Issues、PR、Release、渠道、插件、跨平台等动态。因此不能量化其优势、技术路线差异或社区规模，只能给出定位判断。

- **优势定位**：OpenClaw 被作为“核心参照”，说明其在生态中具有基准地位；但本次无法验证其发版节奏、缺陷响应、插件/渠道生态等具体优势。
- **技术路线差异**：从同类可观测信号看，PicoClaw 偏渠道接入与 CI 维护，QwenPaw 偏桌面+渠道+企业 Runtime，DeepSeek Harness 偏插件市场+桌面分发。OpenClaw 与这些路线的具体差异因数据缺失**不可比较**。
- **社区规模对比**：QwenPaw 今日 Issues 34、PR 44；DeepSeek Harness Discussions 115；PicoClaw Issues 1、PR 2；OpenClaw 为 N/A。**无法进行有效规模对比**。
- **结论**：OpenClaw 当前是“参照系”而非“可量化样本”。若要保持核心参照地位，建议补齐同类指标：Release 节奏、Issue/PR 吞吐、跨平台缺陷闭环时长、渠道/插件生态规模与安全策略。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求/证据 |
|---|---|---|
| **跨平台稳定性** | QwenPaw、DeepSeek Harness、PicoClaw | QwenPaw 出现 Windows 路径 `\\?\` 损坏、粘贴图片截断、测试需符号链接权限；DSH 出现 Windows 沙箱 `workspace-write` 全线失败、安装器 exit code 2、Intel macOS x64 断供；PicoClaw 存在 QQ 渠道依赖兼容回归 |
| **渠道配置热更新与投递一致性** | QwenPaw、PicoClaw | QwenPaw #9099 渠道配置热重载失败、#9137 投递失败丢弃同 session 后续请求；PicoClaw #3472 QQ channel 因 `resty`/`botgo` 版本组合启动失败 |
| **长任务/流式/工具调用可靠性** | QwenPaw、DeepSeek Harness | QwenPaw 流式 30 秒空闲超时终止、steer 与工具调用共用迭代预算、工具调用 ID 重复；DSH 8 个并行子任务挂起约 3.5 小时后全部失败且额度持续消耗 |
| **数据治理与备份完整性** | QwenPaw | transcript store 膨胀约 30 倍（203 MB → 6.0 GB）；备份 staging worker 写失败后归档仍报成功 |
| **安全默认与供应链** | QwenPaw、PicoClaw、DeepSeek Harness | QwenPaw skill scanner 默认 `warn`、CRITICAL 不阻断、超时 fail open，出站 shell 审批修复；PicoClaw 依赖版本回归；DSH 插件生命周期与安全启用被强调 |
| **插件/MCP 生态治理** | DeepSeek Harness、QwenPaw | DSH 插件安装/启用/停用/卸载拆分、插件市场与发现；QwenPaw MCP Tools & Permissions 面板批量配置痛点 |
| **成本与可观测性** | QwenPaw、DeepSeek Harness | QwenPaw per-turn token usage、模型 fallback 元数据；DSH 任务失败但额度被消耗，计费信任问题突出 |
| **发布工程与贡献者体验** | DeepSeek Harness、QwenPaw、PicoClaw | DSH Intel macOS 构建/下载、`--unsigned` 打包；QwenPaw 批量 XS/S PR 评审队列偏长；PicoClaw 关闭每日 sync-rebase 降 CI 噪音 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构/路线关键差异 | 数据置信度 |
|---|---|---|---|---|
| **PicoClaw** | 消息渠道接入、CI 维护、历史修复聚合 | 需要 QQ 等渠道接入的开发者/轻量部署用户 | 从动态看偏渠道集成与 CI 工作流维护；依赖兼容性是关键风险点 | 中 |
| **QwenPaw** | 桌面端、渠道、企业 Runtime、MCP、安全扫描、备份、cron、可插拔存储 | 企业用户、长期运行实例、桌面自动化与渠道运维用户 | Agent Runtime/Hub、渠道配置热重载、可插拔 session storage、安全审批与备份链路 | 中 |
| **DeepSeek Harness** | 桌面端、插件市场、插件生命周期、模型目录、定时任务生态 | 插件生态用户、桌面文档批处理、自动化任务用户 | 以插件市场与生命周期治理形成生态自循环；Releases 是主要落地通道 | 中 |
| **OpenClaw** | 核心参照 | N/A | N/A（摘要失败） | 低/不可评估 |
| **Zeroclaw / hermes-agent / AstrBot** | N/A | N/A | N/A（摘要失败） | 不可评估 |

**判断**：可观测项目已形成差异化：PicoClaw 偏“渠道接入与维护”，QwenPaw 偏“生产级桌面+渠道+企业能力”，DSH 偏“插件生态+桌面分发”。OpenClaw 的定位需补充数据后才能与上述路线做实质比较。

---

## 6. 社区热度与成熟度

**活跃度分层：**

1. **高活跃快速迭代：QwenPaw**  
   Issues 34、PR 44、活跃 Issue 23、待合并 PR 29。社区提案和修复管线充足，但评审带宽是瓶颈；Windows 跨平台、长会话状态一致性、渠道热更新是质量短板。

2. **高社区热度、核心发版静默：DeepSeek Harness**  
   Discussions 24h 更新 115 条，Top15 评论 168 条，插件生态帖形成自循环流量；但 Releases 为 0，5 条故障类讨论中最长存续 60 天且无 fix。属于“生态热、核心响应冷”。

3. **低活跃维护收口：PicoClaw**  
   Issues 更新 1、PR 更新 2，待合并 PR 为 0，无新版本。表面积压清零，但关键 QQ 渠道回归以 stale 关闭，质量巩固中仍有复核风险。

4. **未知层：OpenClaw、Zeroclaw、hermes-agent、AstrBot**  
   摘要失败，无法判断处于快速迭代还是质量巩固阶段。建议将“摘要可用性”本身纳入生态观测健康度。

**成熟度判断**：QwenPaw 处于“快速迭代但生产可靠性补课”阶段；DSH 处于“生态扩张强、核心发布与缺陷响应弱”的阶段；PicoClaw 处于“维护收口/质量巩固”阶段。活跃不等于健康，发版与缺陷闭环才是成熟度关键。

---

## 7. 值得关注的趋势信号

1. **生产级可靠性成为分水岭**  
   证据：QwenPaw 的渠道投递丢请求、备份误成功、文件发送误成功；DSH 的任务挂起仍扣额度。  
   参考：开发者应优先设计“失败不误报成功”、幂等重试、状态一致性校验和失败任务计费兜底。

2. **跨平台是桌面 AI 助手的硬门槛**  
   证据：QwenPaw 集中出现 Windows 路径/权限/测试问题；DSH Windows 沙箱 60 天未修、Intel macOS 断供。  
   参考：建立 Windows/macOS x64/arm64 测试矩阵，将路径规范化、沙箱、安装器、签名/unsigned 构建纳入发布门禁。

3. **渠道热更新需要“原子生效+可回退”**  
   证据：QwenPaw 配置保存后热重载失败需重启、投递失败丢弃后续请求；PicoClaw QQ 渠道依赖回归。  
   参考：渠道配置应采用版本化、原子切换、健康检查与回滚机制，避免“HTTP 200 但运行配置未变”。

4. **长任务治理从超时控制升级为预算与恢复机制**  
   证据：QwenPaw 流式空闲超时终止、steer 消耗迭代预算；DSH 并行任务挂起与额度异常。  
   参考：区分工具调用预算与用户 steer 预算，提供断点恢复、错误分类和失败可重试策略。

5. **安全默认策略趋严，插件生态需治理**  
   证据：QwenPaw skill scanner 超时 fail open、CRITICAL 不阻断；DSH 强调插件安全启用与生命周期。  
   参考：安全扫描默认 fail closed、出站命令审批、插件权限最小化与可观测审计将成标配。

6. **成本可观测性与发布工程影响社区信任**  
   证据：QwenPaw token usage/fallback 元数据需求；DSH 额度消耗争议、Intel macOS 分发缺口、批量小 PR 评审积压。  
   参考：将 per-turn token、模型 fallback、失败任务计费透明化；同时把构建分发、贡献者 PR 响应纳入生态健康指标。

**总体结论**：生态机会仍在，但竞争焦点已从“能不能做”转向“能不能稳定、安全、可运维地长期用”。对 AI 智能体开发者而言，跨平台矩阵、配置原子性、长任务恢复、安全默认和成本可观测性，是下一阶段最值得优先投入的工程能力。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报｜2026-12-10

## 1. 今日速览

- 过去24小时项目活跃度**低**：Issues 更新 1 条、PR 更新 2 条、新版本 0 个；新开/活跃 Issue 为 0，待合并 PR 为 0。
- 今日动作以**积压清理与维护收口**为主：1 个 Issue 关闭、2 个 PR 关闭/合并，无新增功能输入。
- 项目健康度表面稳定，但 [#3472](https://github.com/sipeed/picoclaw/issues/3472) 涉及 QQ 渠道启动失败的依赖回归，以 `[stale]` 状态关闭，需维护者复核是否真正修复。
- 整体前进幅度有限：无版本发布，主要收益来自 CI 降噪和历史 PR 收口。

## 2. 版本发布

本期无新版本发布，无版本更新、破坏性变更或迁移注意事项。

## 3. 项目进展

- [#1558](https://github.com/sipeed/picoclaw/pull/1558) `[CLOSED] fix: merge PR #1344 #1342 #1341 #1331`  
  该 PR 用于汇总合并 #1344、#1342、#1341、#1331 的修复内容，属于多项历史修复的聚合收口。数据未提供具体 diff，无法量化代码变更范围；概览统计将其计入“已合并/关闭”PR。

- [#2516](https://github.com/sipeed/picoclaw/pull/2516) `[CLOSED] chore(ci): disable scheduled sync-rebase trigger`  
  移除了 sync-rebase workflow 的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动运行。该变更有助于降低自动化同步/变基带来的 CI 噪音和维护负担。

- **推进评估**：今日无新版本、无待合并 PR，2 个 PR 关闭/合并，1 个 Issue 关闭。项目进展以维护清理为主，功能向前推进信号较弱。

## 4. 社区热点

- [#3472](https://github.com/sipeed/picoclaw/issues/3472) `[CLOSED] [stale] QQ channel error 11241: resty v2.17.1 regression breaks botgo auth header`  
  这是今日唯一有明确讨论量的条目：5 条评论、0 👍，作者 @redbrotherchen，创建于 2026-11-23，更新于 2026-12-09。  
  热点诉求集中在 **QQ 渠道可用性**：`botgo v0.2.1` 与 `resty v2.17.1` 组合导致 Authorization header 格式错误，QQ channel 无法获取 websocket 并启动失败。背后反映的是依赖版本兼容性、回归测试覆盖和关键渠道稳定性问题。  
  链接：https://github.com/sipeed/picoclaw/issues/3472

- 今日 PR 评论数据未提供，未形成可量化的讨论热点；社区讨论热度主要集中在上述 Issue。

## 5. Bug 与稳定性

- **高严重度｜QQ 渠道启动失败回归**：[#3472](https://github.com/sipeed/picoclaw/issues/3472)  
  现象：QQ channel 报错 `error 11241`，提示 Authorization header format error。  
  根因指向：`botgo v0.2.1` 期望 `resty v2.6.0`，但实际使用 `resty v2.17.1` 后出现认证头回归。  
  影响：QQ 渠道无法获取 websocket，机器人 QQ 接入不可用。  
  当前状态：Issue 已 `[stale]` 关闭；数据中**未显示关联 fix PR**。建议维护者确认是已通过其他方式修复，还是因 stale 策略关闭。  
  链接：https://github.com/sipeed/picoclaw/issues/3472

- 今日无其他新增 Bug、崩溃或回归报告。稳定性风险主要集中在关键渠道的依赖兼容性。

## 6. 功能请求与路线图信号

- 今日无新增功能请求。
- 路线图信号较弱，未见明确新功能候选进入下一版本。结合已有 PR 判断，下一阶段更可能体现为**维护型改进**：
  - 依赖兼容治理：针对 [#3472](https://github.com/sipeed/picoclaw/issues/3472) 的 `resty`/`botgo` 版本兼容问题，可能需要版本锁定、依赖升级或兼容性测试。
  - CI 降噪：[#2516](https://github.com/sipeed/picoclaw/pull/2516) 已关闭每日定时 sync-rebase，减少自动化维护负担。
  - 历史修复聚合：[#1558](https://github.com/sipeed/picoclaw/pull/1558) 汇总多个修复 PR，若能确认合并内容，可能影响后续补丁版本质量。

## 7. 用户反馈摘要

- 受限于数据仅提供评论数量、未提供评论正文，以下基于 Issue 标题、摘要和讨论量提炼。
- 真实痛点：QQ 渠道在特定依赖组合下直接启动失败，错误为 `Authorization header format error`，影响 QQ 机器人接入场景。
- 使用场景：用户通过 `botgo` 接入 QQ 渠道，升级或使用 `resty v2.17.1` 后触发认证头格式异常。
- 满意度信号：该 Issue 有 5 条评论，说明有用户跟进讨论；但 👍 为 0，且以 stale 关闭，正面反馈和最终解决确认不足。
- 链接：https://github.com/sipeed/picoclaw/issues/3472

## 8. 待处理积压

- [#3472](https://github.com/sipeed/picoclaw/issues/3472)：创建于 2026-11-23，2026-12-09 以 `[stale]` 关闭。虽已关闭，但属于关键渠道回归问题，建议复核关闭原因、补充修复说明或重新打开跟踪。  
  链接：https://github.com/sipeed/picoclaw/issues/3472

- [#1558](https://github.com/sipeed/picoclaw/pull/1558)：创建于 2026-03-14，至 2026-12-09 关闭，生命周期较长。已收口，但反映聚合型 PR 的评审周期偏长，建议关注类似 PR 的拆分与评审效率。  
  链接：https://github.com/sipeed/picoclaw/pull/1558

- [#2516](https://github.com/sipeed/picoclaw/pull/2516)：创建于 2026-04-14，至 2026-12-09 关闭，属于长期开放的 CI 维护项。现已收口，后续可观察定时同步移除后的 CI 稳定性。  
  链接：https://github.com/sipeed/picoclaw/pull/2516

- 当前数据中**无仍开放待合并 PR、无新开/活跃 Issue**，积压表面清零；但需警惕 stale 策略将关键回归问题静默关闭。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报（2026-12-10）

## 1. 今日速览

- 过去 24 小时 Issues 更新 **34 条**：新开/活跃 **23**、已关闭 **11**；PR 更新 **44 条**：待合并 **29**、已合并/关闭 **15**；**无新版本发布**。
- 项目活跃度处于高位，Issue 关闭率约 **32%**（11/34），PR 已处理率约 **34%**（15/44），但待合并 PR 占比约 **66%**，评审与合入是当前主要瓶颈。
- 今日讨论集中在 Windows 路径/权限、长回合流式超时与迭代预算、transcript 存储膨胀、备份完整性、渠道配置热重载与投递一致性。
- 安全与成本可见性升温：skill scanner 默认策略、出站 shell 审批、token usage 上报、模型 fallback 元数据均有 Issue/PR 信号。
- 整体健康度：社区贡献和企业用户提案活跃，修复 PR 管线充足；但 Windows 桌面稳定性、长会话数据治理和渠道热更新可靠性是当前质量短板，且无新版本承接这些修复。

## 2. 版本发布

今日无新版本发布（0 releases）。

## 3. 项目进展

今日已合并/关闭 PR **15 条**、关闭 Issue **11 条**，处理量较高，但推进以修复和小型重构为主，尚无大型功能合入。重点进展如下：

- **[PR #9110] [CLOSED] 官网从 Vite SPA 迁移到 Next.js static export**  
  构建输出由 `website/dist` 改为 `website/out`，仍部署在 GitHub Pages。  
  https://github.com/agentscope-ai/QwenPaw/pull/9110

- **[PR #9189] Windows 上传附件返回标准路径**，关闭 #8967 的粘贴图片路径问题（Bug 2）。  
  https://github.com/agentscope-ai/QwenPaw/pull/9189

- **[PR #9186] 将 `video_not_available` 403 识别为视频回退错误**，修复 #9183 视频会话永久卡死问题。  
  https://github.com/agentscope-ai/QwenPaw/pull/9186

- **[PR #9171] 限定渠道配置重载范围并放宽运行时 SHA 校验**，修复 #9099 的渠道热重载失败/停滞问题。  
  https://github.com/agentscope-ai/QwenPaw/pull/9171

- **[PR #9052] 修复流式工具调用跨 delta 丢失**，解决 `<tool_call>` 分片无法解析的问题。  
  https://github.com/agentscope-ai/QwenPaw/pull/9052

- **[PR #9190] 修复出站 shell 脚本审批**，属于安全专项修复。  
  https://github.com/agentscope-ai/QwenPaw/pull/9190

- **[PR #9187] 稳定消息导航与 steer 时间戳**，改善发送/流式过程中的 Previous/Next 导航和 pending steer 展示。  
  https://github.com/agentscope-ai/QwenPaw/pull/9187

- **[PR #9154] 可插拔会话存储**（Under Review，XXL），SQLite 仍为默认，提供 workspace 级存储扩展点。  
  https://github.com/agentscope-ai/QwenPaw/pull/9154

**评估**：修复管线覆盖了 Windows 附件、视频回退、渠道重载、流式工具调用、安全审批等高频问题；若这些 PR 近期合入，将显著改善稳定性和桌面体验。但当前“待合并 29 > 已处理 15”，项目整体推进幅度中等，合入速度决定下一版本质量。

## 4. 社区热点

| 条目 | 状态/热度 | 核心诉求 |
|---|---|---|
| [#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) steer 续接与工具调用共用 `cur_iter` | CLOSED，5 评论 | 长任务中 steer 续接消耗迭代预算，达到上限后强制摘要收尾并覆盖进行中工作；用户希望 steer 不应与普通工具调用共用预算，长任务可恢复。 |
| [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) `chats.json` 无注册 chats，session 文件未处理 | CLOSED，5 评论 | 会话迁移/诊断一致性问题，用户需要更明确的会话注册与修复路径。 |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) transcript store 膨胀约 30 倍 | CLOSED，4 评论 | 203 MB 历史迁移后变 6.0 GB，单聊 5.7 GB；长期实例的磁盘容量和迁移策略亟需治理。 |
| [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) 保存渠道配置后默认 Scroll workspace 未热重载 | CLOSED，3 评论 | HTTP 200 但运行配置仍旧；配置热更新可靠性影响运维。 |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) Agent 先探索后执行、不遵守 AGENTS.md，烧光免费模型额度 | OPEN，2 评论 | 简单命令先探索约 25 步，触发 429；用户要求官方“直接执行”模式或禁止预探索的 Agent Mode。 |
| [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) 备份 staging worker 写文件失败后仍可成功 | OPEN，2 评论 | 备份完整性可信度问题：worker 报成功但源文件缺失，归档仍继续。 |
| [#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880) skill-scan 默认 `warn` 遇 CRITICAL 仍继续，超时 fail open | OPEN，2 评论 | 安全默认策略应更严格，至少 CRITICAL 应阻断；扫描超时不应默认放行。 |
| [#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) Windows `send_file_to_user` 路径损坏且误报成功 | OPEN，2 评论 | `\\?\` 被破坏为 `/?/`，staging 目录被当作文件传入；错误被报告为 success 后终止回合。 |

**热点分析**：评论最多的问题集中在“长任务被预算/超时强制终止”“长期实例数据膨胀”“配置热更新不一致”“Windows 路径与权限”。背后是用户将 QwenPaw 用于长期运行、渠道集成和桌面自动化后的生产级可靠性诉求，而非单纯功能缺失。

## 5. Bug 与稳定性

### 高影响

| 问题 | 影响 | Fix PR |
|---|---|---|
| [#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137) 渠道投递失败会丢弃同 session 后续已出队请求 | 消息丢失、会话一致性受损 | 未见直接 fix PR |
| [#9183](https://github.com/agentscope-ai/QwenPaw/issues/9183) video-only fallback 未识别 provider 403 `video_not_available`，会话永久卡死 | 会话不可继续，后续每轮重放 | [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) OPEN |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) 已输出部分内容后 `StreamIdleTimeoutError` 终止回合，30 秒空闲 watchdog 不重试 | 长流式任务中断，用户需重试 | 未见 fix PR |
| [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) 备份 staging worker 写失败后归档仍成功 | 备份完整性风险 | 未见 fix PR |
| [#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880) skill scanner 默认 `warn` 遇 CRITICAL 继续，扫描超时 fail open | 安全默认策略风险 | 无直接 fix PR；#9179 为加固需求 |
| [#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) Windows `send_file_to_user` 路径损坏、误报成功并终止回合 | 渠道文件交付失败 | 未见直接 fix PR；#9189 仅覆盖 #8967 粘贴图片子问题 |
| [#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099) `agent.json` 渠道配置变更后 graceful reload 失败，需重启 | 配置不生效，运维中断 | [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) OPEN |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) transcript store 膨胀约 30 倍，203 MB → 6.0 GB | 长期实例磁盘耗尽 | 已 CLOSED，未见关联 PR |

### 中低影响

| 问题 | 影响 | Fix PR |
|---|---|---|
| [#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148) 旧工具结果重截断可让 `read_file` 跳过未读行尾 | 模型漏读内容 | 未见 fix PR |
| [#9180](https://github.com/agentscope-ai/QwenPaw/issues/9180) 从 `<tool_call>` 文本恢复的调用 ID 全为 `text_call_0`，首个之后被丢弃 | 工具调用丢失 | #9052 处理流式分片，非直接修复 ID 重复 |
| [#9181](https://github.com/agentscope-ai/QwenPaw/issues/9181) 本地服务 OOM 拒绝被报为“context length exceeded”且不重试 | 误判错误类型，任务失败 | 未见 fix PR |
| [#9135](https://github.com/agentscope-ai/QwenPaw/issues/9135) 取消 cron 注册可能使 scheduler 与 `jobs.json` 不同步 | 定时任务状态不一致 | 未见 fix PR |
| [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188) repeat-until 计划拒绝 UTC deadline + 本地 start 组合 | 定时调度配置受限 | 未见 fix PR |
| [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) Windows Desktop：中文日期硬编码、粘贴图片截断到 `C:\`、宽表格无滚动条 | 桌面 UX 受损 | [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) 仅修 Bug 2 |
| [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) 两个 app 单测在 Windows 需符号链接权限 | 本地测试失败，贡献门槛 | 未见 fix PR |
| [#9176](https://github.com/agentscope-ai/QwenPaw/issues/9176) Windows all-files mypy 在 shutdown PID narrowing 报错 | CI/开发体验 | 未见 fix PR |
| [#9175](https://github.com/agentscope-ai/QwenPaw/issues/9175) idle chat 键盘 smoke 可能在 history mount 前断言 | 前端测试 flaky | 未见 fix PR |

**稳定性判断**：高影响问题多集中在“状态一致性”和“错误被误报为成功”：渠道投递丢请求、备份误成功、文件发送误成功、视频回退未触发。这类问题比单纯崩溃更损害生产信任。Windows 路径/权限问题呈批出现，说明跨平台边缘路径测试仍不足。

## 6. 功能请求与路线图信号

- **[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) 官方“直接执行”模式 / 禁止预探索的 Agent Mode**  
  免费模型按请求数计费，Agent 预探索 25 步即可打满额度。该需求成本敏感、复现明确，建议优先考虑纳入近期版本或作为 Agent Modes 模板能力。

- **[#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) 为 Runtime 提供通用远程工具执行能力**  
  企业版已实现 Platform-Worker，维护团队建议分离 Agent Runtime 与工具执行环境，普通 Runtime 与 Hub 管理 Runtime 共用。属于架构级方向，需设计评审，短期不一定进入下一版本。

- **[#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) 将共享空间能力迁移为 Hub 团队 Runtime**  
  企业版 `SHARED OwnerSpace` 已支持多成员共用 Agent、会话和项目文件。信号：团队协作/企业部署是重要路线图方向。

- **[#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) MCP Tools & Permissions 面板 UX 优化**  
  当前切换单个开关即关闭面板，批量配置痛苦。改动面小、收益直接，较可能被纳入近期 UX 修复。

- **[#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880) + [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) 安全扫描默认策略与伪装 prompt injection 加固**  
  与 #9190 出站 shell 审批同向，安全专项可能成为下一版本重点。

- **[#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) 可插拔 session storage**  
  与 #9061 transcript 膨胀问题呼应。PR 已 Under Review，若合入可为企业/大规模部署提供存储扩展点。

- **[#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) 模型 fallback 元数据、[#9185](https://github.com/agentscope-ai/QwenPaw/pull/9185) per-turn token usage**  
  成本与可观测性信号明确，可能进入后续 minor 版本。

**下一版本判断**：Patch/minor 优先可能合入 #9189、#9186、#9171、#9190、#9187、#9052 等明确修复；#9154 存储扩展、#8628/#9185 成本可观测性可能进入后续版本；#9143/#9130 企业架构提案需要更长时间路线图回应。

## 7. 用户反馈摘要

- **成本敏感与执行纪律**：免费模型额度按请求数计费，Agent 自发探索约 25 步即可触发 429；用户追加 `AGENTS.md` 执行纪律后仍出现无视纪律的情况。用户希望官方提供“直接执行/禁止预探索”模式，而不是依赖提示词约束。  
  https://github.com/agentscope-ai/QwenPaw/issues/9119

- **Windows 桌面体验是主要痛点**：`\\?\` 路径被破坏为 `/?/`、粘贴图片被截断到 `C:\`、中文日期硬编码、宽 Markdown 表格无滚动条、符号链接权限导致测试失败。说明 Windows 是重要使用环境，但边缘路径和 CI 覆盖不足。  
  https://github.com/agentscope-ai/QwenPaw/issues/8967  
  https://github.com/agentscope-ai/QwenPaw/issues/9100  
  https://github.com/agentscope-ai/QwenPaw/issues/9178

- **长期实例的数据治理与备份可信度**：transcript 迁移膨胀约 30 倍、查询异常反复生成完整 JSON 快照占临时目录、pre-1980 时间戳导致备份失败、staging worker 失败仍报成功。用户关注磁盘容量、迁移成本和备份可验证性。  
  https://github.com/agentscope-ai/QwenPaw/issues/9061  
  https://github.com/agentscope-ai/QwenPaw/issues/8674  
  https://github.com/agentscope-ai/QwenPaw/issues/9026  
  https://github.com/agentscope-ai/QwenPaw/issues/9184

- **长回合稳定性影响信任**：流式 30 秒空闲超时终止已输出内容的回合、迭代预算耗尽强制摘要收尾、工具调用 ID 重复导致后续调用被丢弃。用户任务正在进行却被系统终止，比直接报错更影响使用信心。  
  https://github.com/agentscope-ai/QwenPaw/issues/9125  
  https://github.com/agentscope-ai/QwenPaw/issues/9126  
  https://github.com/agentscope-ai/QwenPaw/issues/9180

- **渠道与配置运维希望“热更新可用、失败可降级”**：禁用 provider 后旧 run-config 仍引用、渠道配置保存后热重载失败需重启、投递失败丢弃同 session 后续请求。用户希望配置变更原子生效、失败可回退/重试。  
  https://github.com/agentscope-ai/QwenPaw/issues/8579  
  https://github.com/agentscope-ai/QwenPaw/issues/9099  
  https://github.com/agentscope-ai/QwenPaw/issues/9137

- **企业/协作需求开始上浮**：远程工具执行、共享空间/团队 Runtime 已有企业版实现，用户希望上游整合。  
  https://github.com/agentscope-ai/QwenPaw/issues/9143  
  https://github.com/agentscope-ai/QwenPaw/issues/9130

- **正面信号**：今日 11 条 Issue 关闭，多个 first-time-contributor PR（如 #8628、#9186）和持续小修复 PR 表明社区参与度较高；问题反馈颗粒度细、复现步骤完整，有利于维护者定位。

## 8. 待处理积压

- **[#8880] [OPEN] 安全扫描默认 `warn` 与超时 fail open**  
  创建于 2026-11-24，已开放约 16 天，2 评论。涉及安全默认策略，建议维护者明确是否接受“CRITICAL 阻断 + 超时 fail closed”。  
  https://github.com/agentscope-ai/QwenPaw/issues/8880

- **[PR #8628] [OPEN] 模型 fallback 元数据**  
  创建于 2026-11-08，first-time-contributor，今日仍有更新但已开放约 32 天。改动为响应元数据增加 `model_used` 等字段，有助于可观测性，建议优先评审。  
  https://github.com/agentscope-ai/QwenPaw/pull/8628

- **批量小修复 PR 评审队列偏长**  
  以下 PR 多创建于 2026-11-25/26，均为 XS/S 尺寸，今日仍有更新但尚未合入，反映评审带宽瓶颈：  
  [#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)、[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)、[#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909)、[#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)、[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)。建议批量 review 或给出统一反馈，避免贡献者流失。

- **[#8967] [OPEN] Windows Desktop UX 三连问题**  
  创建于 2026-11-28，1 评论；#9189 仅修复粘贴图片路径子问题，中文日期硬编码和宽表格滚动仍未覆盖。建议拆分子任务跟踪。  
  https://github.com/agentscope-ai/QwenPaw/issues/8967

- **[#9100] [OPEN] Windows `send_file_to_user` 路径损坏且误报成功**  
  创建于 2026-12-06，2 评论，暂无直接 fix PR。影响渠道文件交付，建议与 #9189 的 Windows 路径修复一并处理。  
  https://github.com/agentscope-ai/QwenPaw/issues/9100

- **[#9143] / [#9130] 企业架构提案需路线图回应**  
  虽创建仅 2 天，但属于 Runtime 分离与 Hub 团队 Runtime 的架构级提案，已有企业实现。建议维护者明确“接受上游 / 需设计文档 / 暂不纳入”，避免长期悬置。  
  https://github.com/agentscope-ai/QwenPaw/issues/9143  
  https://github.com/agentscope-ai/QwenPaw/issues/9130

**总体建议**：当前项目活跃但质量压力集中在 Windows 跨平台、长会话状态一致性和渠道热更新。建议优先合入已有明确 fix PR 的高影响问题（#9186、#9171、#9189、#9190、#9052），同时对安全默认策略（#8880）和企业架构提案（#9143/#9130）给出路线图级回应，以降低积压不确定性。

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

# DeepSeek Harness 项目日报
**日期：2026-12-10** ｜ 数据窗口：过去 24 小时

---

## 1. 今日速览

- **讨论区高度活跃，但热度结构明显不均衡**：24 小时内 Discussions 更新 115 条，榜单前 15 条累计评论 168 条；其中 6 条是同一作者 (@uluckystar) 的插件生态系列帖，属于集中顶帖，因而自然讨论的热度被一定程度高估。
- **发版通道今日为 0**：Releases 为空，没有 changelog 输出，因此今天没有可验证的核心代码合并或修复上线。
- **社区情绪集中在“能不能用得下去”**：今日最热的 #8634（27 条评论）是体验批评帖；同时 #15174（额度异常消耗）与两条 Windows 阻断性故障持续发酵。
- **Intel macOS (x64) 诉求已形成清晰集群**：#12808、#7777、#14139、#7554 四条独立讨论指向同一缺口——x64 构建落后、官网无下载、unsigned 打包路径缺失。
- 整体健康度判断：**社区侧与生态侧极旺，核心发版侧静默**；响应速度与平台覆盖是当前最容易被用户扣分的两项。

---

## 2. 版本发布

**本日新版本发布：0 个，无 Releases 记录。**

项目以 Releases 作为唯一代码合并落地通道，本期该通道没有任何输出，因此不存在可汇报的版本号、更新内容、破坏性变更或迁移注意事项。

---

## 3. 项目进展

> 说明：该仓库未启用 Issues/PR，合并情况只能通过 Releases changelog 观测。本期 Releases 为空，**核心仓库今日无法从数据中确认任何功能合并或缺陷修复**——这是“发版通道无输出”的事实陈述，不应当等同为“社区无进展”或“项目停滞”。

今日可确认的推进主要发生在**生态与社区工具侧**：

| 进展项 | 内容 | 来源 |
|---|---|---|
| 插件生命周期管理成型 | 插件“安装 / 启用 / 停用 / 卸载”拆为四个独立动作，每步可见状态；支持在 DSH 设置页内一键自动重启生效 | [#2687](https://github.com/deepseek-ai/deepseek-harness/discussions/2687) |
| 生态规模持续扩张 | mydsh.dev 收录“已核验可直接启用”插件 3650+；GitHub 带 `dsh-plugin` topic 仓库 2300+ | [#2687](https://github.com/deepseek-ai/deepseek-harness/discussions/2687)、[#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) |
| 生态可观测性 | 首页上线插件增长曲线，每次自动同步记录一个数据点 | [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) |
| 能力外延至调度域 | 社区插件 `dsh-schedule-tasks` 提供 5 段式 cron 解析 + 侧边栏任务面板，不依赖系统 cron | [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600) |

⚠️ **数据质量提示**：#1563 的摘要正文与 #1600 完全重复（均为定时任务插件内容），推测为发布时复制错误，引用时需回源核对。

**“项目向前迈进了多少”的客观结论**：核心版本进度今日不可量化；生态进度可量化且增速显著。

---

## 4. 社区热点

| # | 主题 | 作者 | 评论 | 状态 | 链接 |
|---|---|---|---|---|---|
| 1 | 使用 DSH 一小时糟糕的体验 | @kkaporn | 27 | OPEN | [#8634](https://github.com/deepseek-ai/deepseek-harness/discussions/8634) |
| 2 | DSH 插件市场：生命周期管理、安全启用、一键重启 | @uluckystar | 24 | OPEN | [#2687](https://github.com/deepseek-ai/deepseek-harness/discussions/2687) |
| 3 | 插件已 1700+，怎么快速找到“适合我”的那一个 | @uluckystar | 24 | OPEN | [#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597) |
| 4 | 插件生态 3 天翻 3.5 倍（增速图表上线） | @uluckystar | 20 | OPEN | [#2773](https://github.com/deepseek-ai/deepseek-harness/discussions/2773) |
| 5 | 给 DSH 加“定时任务”能力 | @uluckystar | 15 | OPEN | [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600) |
| 6 | 生态大全 mydsh.dev 诚邀共建 | @uluckystar | 12 | OPEN | [#1563](https://github.com/deepseek-ai/deepseek-harness/discussions/1563) |
| 7 | 任务未执行、额度被消耗 | @nishirena111 | 8 | OPEN | [#15174](https://github.com/deepseek-ai/deepseek-harness/discussions/15174) |
| 8 | 模型列表过时，建议实时拉取 OpenRouter | @hoistmoistto | 8 | OPEN | [#6307](https://github.com/deepseek-ai/deepseek-harness/discussions/6307) |

**诉求分析：**

- **#8634 是最值得官方读的一条。** 27 条评论为今日之最，且该帖自 2026-10-02 创建、12-09 仍有更新，属于**持续发酵型**。用户诉求并不在于“功能缺失”，而在于**编排插件的“收官细节”无路可走**——能做出来，但无法通过预设把插件捆绑成可用形态；同时明确抱怨回复“不能用大白话”讲清。这是**文档与引导体系**的问题，而非能力问题。
- **插件生态已形成自循环流量。** 5 条帖子来自同一维护者、覆盖“发现 → 安装 → 治理 → 观测 → 扩展能力”全链路，说明生态侧有人在做长期投入；但也说明当前**热榜被单点占据**，官方侧缺乏同等量级的发声。
- **#15174 是信任层面的事件。** 用户将给客服的邮件原样贴到讨论区（含【请填写】占位符），8 个并行子任务挂起约 3.5 小时后全部失败、额度持续消耗且零产出。**把工单贴到公共讨论区这一行为本身，即是官方支持路径缺乏回执/透明度的侧证。**

---

## 5. Bug 与稳定性

按严重程度排序：

| 严重度 | 编号 | 平台/版本 | 现象 | 已持续 | 修复状态 |
|---|---|---|---|---|---|
| 🔴 高 | [#15174](https://github.com/deepseek-ai/deepseek-harness/discussions/15174) | Desktop / V4.1-Flash | 8 个并行子任务挂起约 3.5h 后全部失败，期间额度持续扣除、零产出 | 2 天 | 无 fix，未见官方人员回复 |
| 🔴 高 | [#9460](https://github.com/deepseek-ai/deepseek-harness/discussions/9460) | Windows / Desktop 0.2.0-rc.2 | `workspace-write` 模式下**所有** pwsh 命令立即失败：`sandbox-local windows-acl temp grant materialization failed` —— 沙箱机制在 Windows 上不可用 | **60 天** | 无 fix |
| 🟠 中高 | [#15110](https://github.com/deepseek-ai/deepseek-harness/discussions/15110) | Windows 11 26H2 | 安装器在提权状态下仍以 exit code 2 中止，环境内无既有安装 | 2 天 | 无 fix，已附日志附件 |
| 🟠 中 | [#12098](https://github.com/deepseek-ai/deepseek-harness/discussions/12098) | Desktop 0.2.1-rc.5 | 启动致命错误 “bad port”：宿主以 `--port 0` 交由 OS 分配，动态端口可能落入 WHATWG Fetch 禁用端口表 | 36 天 | 无 fix |
| 🟡 低 | [#12808](https://github.com/deepseek-ai/deepseek-harness/discussions/12808) | macOS Intel (x64) | 桌面包停留 0.2.1-rc.4（最后修改 2026-10-27），而 arm64 / win-x64 已于 2026-11-04 发至 0.2.2-rc.1 | 30 天 | 无 fix |

**稳定性研判：**
- **Windows 是当前故障密度最高的平台**，且 #9460 属于**核心能力不可用**级（沙箱降级直接导致 agent 无法执行命令），已挂 60 天，是本期最应优先清理的积压。
- #12098 属于**概率性启动失败**，影响面取决于用户机器动态端口范围，排查成本低、修复收益高，是典型的“低成本高性价比”项。
- 今日（12-08 起）新进两条故障报告（#15174、#15110），说明**近两日故障流入速率未见收敛**。
- 所有条目均无 fix PR —— 与 Releases 今日为 0 的事实一致，无任何修复进入发布。

---

## 6. 功能请求与路线图信号

| 需求 | 信号强度 | 纳入下一版本的可能性判断 |
|---|---|---|
| **Intel macOS (x64) 官方构建与下载** | ★★★★★ 四条独立讨论（[#12808](https://github.com/deepseek-ai/deepseek-harness/discussions/12808)、[#7777](https://github.com/deepseek-ai/deepseek-harness/discussions/7777)、[#14139](https://github.com/deepseek-ai/deepseek-harness/discussions/14139)、[#7554](https://github.com/deepseek-ai/deepseek-harness/discussions/7554)） | **高**。关键证据：#14139 用户已用源码成功编译出 Intel 版，说明**构建本身可行，缺的是分发流程与官网链接**——属发布工程问题，非研发阻塞 |
| **macOS `--unsigned` 本地打包路径** | ★★★★ [#7554](https://github.com/deepseek-ai/deepseek-harness/discussions/7554) | **高**。Windows x64 已有对等路径；提议者已在本地分支维护约一组可用改动，属于**低成本贡献者体验改进**，最易被合并 |
| **模型列表实时拉取（OpenRouter）** | ★★★★ [#6307](https://github.com/deepseek-ai/deepseek-harness/discussions/6307)，且帖子串联了 #5691 / #4685 / #3957 / #4038 等多个历史同题讨论 | **中高**。属长期重复诉求，说明内置模型目录已明显滞后 |
| **插件发现 / 检索（AI 中文摘要 + 智能搜索）** | ★★★ [#1597](https://github.com/deepseek-ai/deepseek-harness/discussions/1597)、[#2687](https://github.com/deepseek-ai/deepseek-harness/discussions/2687) | **中**。生态已达 2300+ 仓库规模，“名字全英文、README 良莠不齐”是真实摩擦点；但当前已有社区方案覆盖，官方优先级可能后置 |
| **原生定时任务 / Cron 调度** | ★★★ [#1600](https://github.com/deepseek-ai/deepseek-harness/discussions/1600) | **中低**。社区插件已完整实现，官方短期内补充原生的动力有限 |

> 数据口径提醒：生态规模在三处表述不一致（1700+ 插件 / 2300+ topic 仓库 / 3650+ 已核验可启用），系统计范围与时间点不同，**不可直接比较或做增速折算**。

---

## 7. 用户反馈摘要

**真实痛点**

1. **文档与错误引导不足（最高频）**：#8634 中用户自嘲“文化水平太低、没翻文档”，但核心诉求非常具体——**如何通过预设把插件捆绑生效**。用户要的是“用大白话告诉我怎么做”，而不是 API 说明。回复被评价为“坏人多”，反映**社区答疑的友好度存在缺口**。
2. **额度消耗缺乏兜底**：#15174 的“挂起 3.5 小时 → 全部失败 → 额度照扣 → 零产出”，是**计费信任**问题。用户不仅要求退款，更隐含要求“失败任务不应计费”的机制。
3. **平台覆盖的不公平感**：Intel Mac 用户连续 30 天收不到更新、官网无下载链接，已在多条讨论中形成“被放弃”的集体感知。
4. **Windows 沙箱不可用**：`workspace-write` 默认模式下 shell 全线失败，用户被迫关闭沙箱或放弃 Windows，属**安全与可用性的二选一困境**。

**使用场景**

- 桌面端文档批处理（#15174，V4.1-Flash，并行子任务）
- 定时/周期性自动化：凌晨整理工作区、定期巡检脚本（#1600）
- 插件编排：将多个插件通过预设捆绑为一体化工作流（#8634）
- 本地无签名构建测试（#7554，贡献者场景）

**满意度分布**

- **满意**：插件生态侧。社区工具持续迭代（生命周期拆分、自动重启、增长看板），说明有一批高投入维护者在正向建设。
- **不满意**：桌面端安装与运行稳定性（Windows 双故障、macOS Intel 断供）、计费透明度、入门引导。
- **值得注意**：Top 15 讨论的 👍 全部为 0 —— 该社区**通过评论而非点赞表达立场**，反应数据不具备参考价值，不能据此判断议题支持度。

---

## 8. 待处理积压（提醒维护者关注）

按“存续时长 × 影响面”排序：

| 优先级 | 编号 | 存续 | 问题 | 为何必须处理 |
|---|---|---|---|---|
| ⏫ 最高 | [#9460](https://github.com/deepseek-ai/deepseek-harness/discussions/9460) | **60 天** | Windows `workspace-write` 下所有 shell 命令失败 | 核心沙箱能力在主流平台整体失效，且 60 天无回应；同类新故障 (#15110) 正在叠加，易形成“Windows 不可用”的整体口碑 |
| ⏫ 高 | [#6307](https://github.com/deepseek-ai/deepseek-harness/discussions/6307) | **90 天** | 模型列表过时，建议实时拉取 OpenRouter | 存续最久且已累积多个重复帖（#5691 / #4685 / #3957 / #4038），重复发帖本身即说明官方未给出结论 |
| ⏫ 高 | [#12098](https://github.com/deepseek-ai/deepseek-harness/discussions/12098) | 36 天 | 启动 “bad port” 致命错误 | 根因清晰（`--port 0` + 禁用端口表），修复面小、收益明确 |
| 🔼 中 | [#12808](https://github.com/deepseek-ai/deepseek-harness/discussions/12808) | 30 天 | Intel macOS 包停滞 0.2.1-rc.4 | 已有 4 条同向讨论，属可一次性闭环的发布工程问题 |
| 🔼 中 | [#7554](https://github.com/deepseek-ai/deepseek-harness/discussions/7554) | 78 天 | `--unsigned` 打包未覆盖 macOS | 提议者已备好改动，长期无人对接等于**劝退潜在贡献者** |
| 🔼 中 | [#7777](https://github.com/deepseek-ai/deepseek-harness/discussions/7777) | 77 天 | 希望有 mac Intel 桌面端 | 需求极简、表述明确，77 天零回应 |
| ▶ 一般 | [#14139](https://github.com/deepseek-ai/deepseek-harness/discussions/14139) | 17 天 | 已自行编译成功，只求官网下载链接 | 用户已完成官方未做的工作，回应成本几乎为零 |
| ▶ 一般 | [#8634](https://github.com/deepseek-ai/deepseek-harness/discussions/8634) | 69 天 | 入门体验与答疑质量问题 | 27 条评论为今日最热，是**官方补一份“大白话插件编排指南”即可显著改善口碑**的低成本项 |

---

## 健康度小结

| 维度 | 评级 | 依据 |
|---|---|---|
| 社区活跃度 | 🟢 高 | 24h 115 条更新；Top15 累计 168 条评论；生态侧持续产出 |
| 发版节奏 | 🔴 静默 | 0 新版本，无 changelog，修复无法落地到用户 |
| 缺陷响应 | 🔴 偏弱 | 5 条故障类讨论中，最长存续 60 天，均无 fix 迹象 |
| 平台覆盖 | 🟠 不均衡 | Windows 故障密集、Intel macOS 断供 30 天 |
| 生态健康 | 🟢 强 | 3650+ 可启用插件、生命周期治理与可观测性均由社区补齐 |

**一句话结论**：项目的社区与生态能量充足，但**发版通道静默叠加缺陷响应滞后**，正在把活跃度转化为积压；建议本期优先闭环「Windows 沙箱」与「Intel macOS 分发」两条线，二者均属根因清晰、成本可控的高杠杆项。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*