# OpenClaw 生态日报 2026-12-06

> Issues: 444 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-06 02:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-06

---

## 1. 今日速览

项目今日维持**极高活跃度**：过去 24 小时 Issues 更新 444 条（新开/活跃 257、关闭 187，关闭率约 42%），PR 更新 500 条（待合并 212、已合并/关闭 288，吞吐率约 58%），并发布 1 个 extended-stable 版本与 1 个 beta 版本。协作式会话（session sharing）进入 beta，社区热度集中在**升级/发布路径可靠性**（#204775 评论 111 条）与**受限主机内存问题**（#192547、#181432、#169797）两大主题。同时今日可见 3 个 P0 级发布阻塞问题（#211931、#210913、#203343），是当前最需关注的风险点。

整体健康度评价：**开发吞吐强劲、维护者响应积极，但安装/升级与资源占用两类问题长期化，构成稳定的用户摩擦来源。**

---

## 2. 版本发布

### v2026.10.35 — extended-stable（LTS 等价）
- **定位**：gateway-only 的 `extended-stable` 发布，项目称其等价于 LTS。
- **内容**：基于 2026 年 10 月底的 OpenClaw 代码，叠加关键安全更新、可靠性与性能修复，以及新模型支持等特性。
- **迁移提示**：面向生产环境用户的稳定通道版本，建议优先评估该通道而非 beta 通道。
- 链接：https://github.com/openclaw/openclaw/releases

### v2026.12.6-beta.1
- **核心亮点**：
  - **不共享全部内容的单会话分享**：可邀请他人按角色限制在单个会话内阅读、建议或发送消息，并可在 Control UI 或 iPhone 上管理访问权限（#204899、#204920、#210195、#210552、#210571）。
  - **重新设计的 iPhone 客户端**（发布说明正文在抓取时被截断，其余条目未完整呈现，建议以完整 Release 页面为准）。
- **破坏性变更**：可见说明中未明确列出；但结合今日 PR #213579（退役内置 Dreaming 功能但保留既有记忆与自动化），beta 系列可能涉及记忆功能的默认行为调整，升级前建议关注该 PR 的合并状态。
- 链接：https://github.com/openclaw/openclaw/releases

---

## 3. 项目进展

今日已合并/关闭的重要 PR，重点推进方向如下：

| PR | 领域 | 说明 |
|---|---|---|
| [#213624](https://github.com/openclaw/openclaw/pull/213624) (CLOSED) | 性能 | 代理版本更新后跳过未变更会话的全量完整性扫描，减少启动扫描开销 |
| [#211163](https://github.com/openclaw/openclaw/pull/211163) (CLOSED, P1) | Cron/认证 | 自动化任务尊重目标聊天的 CLI 绑定，修复旧聊天每次运行被清空重建的问题 |
| [#213683](https://github.com/openclaw/openclaw/pull/213683) (CLOSED) | 模型 | 量化 DeepSeek V4.1 Flash 在工具调用间保留推理内容 |
| [#213548](https://github.com/openclaw/openclaw/pull/213548) (CLOSED) | 安全 | 精确状态回收时拒绝非法 Git 元数据写入对象库 |
| [#210696](https://github.com/openclaw/openclaw/pull/210696) (CLOSED) | 升级 | 修复 npm 全局安装转换为 prepared-release 布局后更新被跳过 |
| [#213530](https://github.com/openclaw/openclaw/pull/213530) (CLOSED) | WebChat | 修复 Codex 工具输出图片与显式附件重复展示 |
| [#164425](https://github.com/openclaw/openclaw/issues/164425)、[#147997](https://github.com/openclaw/openclaw/issues/147997) (CLOSED) | 插件生命周期 | 修复插件固定 5 秒强制回收与延迟嵌入式运行继承已释放 ALS 上下文的问题 |

**进行中、值得关注的重量级 PR：**
- [#213523](https://github.com/openclaw/openclaw/pull/213523) — 运行时上下文改为 append-only，修复 Google 前缀缓存丢失与 Native Interactions 的角色漂移（XL 规模）。
- [#213579](https://github.com/openclaw/openclaw/pull/213579) — 退役内置 Dreaming 并保留既有记忆/自动化（XL 规模，涉及多端与安全敏感改动）。
- [#159478](https://github.com/openclaw/openclaw/pull/159478) — 代理在群聊中“选择性参与”，已开放两月余，仍在评审中。

**结论**：项目向前推进的主要动力来自**升级路径可靠性**与**会话/内存状态一致性**两条主线；功能层面以 beta 通道的会话协作能力为代表。

---

## 4. 社区热点

按评论数排序的讨论焦点：

1. **[#204775](https://github.com/openclaw/openclaw/issues/204775) — 预发布更新设计（111 条评论，P2）**
   跟踪 `main` 分支更新路径的现状与规划。背后诉求：用户希望“点一下更新、几分钟内 Gateway 就绪，否则保持旧版本继续服务”，这已成为升级体验的核心契约。

2. **[#192547](https://github.com/openclaw/openclaw/issues/192547) — 降低受限 ARM64 主机的 Gateway 启动内存（31 条评论）**
   在 1 GiB cgroup 限制下，Gateway 能就绪但首次真实模型响应前即 OOM。

3. **[#203442](https://github.com/openclaw/openclaw/issues/203442) — 更新激活时 Doctor 报 “Plugin deepseek Doctor source must be prepared”（26 条评论，P1）**
   升级验证通过，却在 activation 阶段 doctor 失败，属典型“更新卡死”类问题。

4. **[#196199](https://github.com/openclaw/openclaw/issues/196199) — 原生 Codex helper 无法恢复父会话（24 条评论，P1）**
   回归问题，约每启动一次 helper 就失败一次，导致目标被暂停、用户被锁在助手之外。

5. **[#50093](https://github.com/openclaw/openclaw/issues/50093) — WhatsApp 重连后回填遗漏消息（22 条评论，P1，自 3 月持续）**
   断线窗口内的群消息静默丢失。

6. **[#205456](https://github.com/openclaw/openclaw/issues/205456) — 记忆来源标记后如何重新信任 MEMORY.md/USER.md（20 条评论）**
   升级到 2026.11.10 后根级记忆文件被排除出自动上下文，缺乏恢复入口。

**分析**：热点高度集中于三类诉求——**(a) 升级/发布的确定性与可回滚性**、**(b) 低资源主机上的可用性**、**(c) 会话状态与消息不丢失的硬保证**。值得注意的是 #205007 虽评论达 23 条，但内容更像用户遇到账号安全问题后的非结构化反馈，已被打上 `needs-security-review`，对产品决策参考价值有限。

---

## 5. Bug 与稳定性

按严重程度排列（“无 fix PR”指当前仅有 `clawsweeper:no-new-fix-pr` 等标签、尚无新增修复 PR）：

### P0 — 发布阻塞
- **[#211931](https://github.com/openclaw/openclaw/issues/211931)** — Control UI 发起的更新在 npm 安装下报 `no-target`，CLI 路径正常（无 fix PR）。
- **[#210913](https://github.com/openclaw/openclaw/issues/210913)** — Google AI Ultra 计划 OAuth 登录被 Google 以 403 `access_denied` 拒绝（无 fix PR）。
- **[#203343](https://github.com/openclaw/openclaw/issues/203343)** — macOS 应用每次启动陷入 “client credentials need recovery” 循环，且要求安装“匹配的 CLI”却无法安装（无 fix PR）。

### P1 — 高影响
- **[#196199](https://github.com/openclaw/openclaw/issues/196199)** — Codex helper 回归 / 目标暂停（无 fix PR）。
- **[#203442](https://github.com/openclaw/openclaw/issues/203442)** — 更新激活期 Doctor 失败（无 fix PR）。
- **[#181432](https://github.com/openclaw/openclaw/issues/181432)** — 基线 RSS ~1.9 GB 与 SQLite 事务超时（无 fix PR）。
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — 大会话上下文读取在应用模型上下文限制前扫描完整转录（16 条评论，无 fix PR）。
- **[#169797](https://github.com/openclaw/openclaw/issues/169797)** — 单 CPU 主机上内存为 2026.9.4 的约 2.5 倍、启动与首响应慢 3–5 倍（无 fix PR）。
- **[#185085](https://github.com/openclaw/openclaw/issues/185085)** — exec 完成唤醒丢失 `SESSION_DELIVERY_GENERATION_UNAVAILABLE`，且错误从不重试（无 fix PR）。
- **[#196512](https://github.com/openclaw/openclaw/issues/196512)** — Matrix 账户启动期重载/停止导致 E2EE 加密存储被拒（无 fix PR）。
- **[#205566](https://github.com/openclaw/openclaw/issues/205566)** — Control UI 回复永不完成，360 秒 watchdog 打断预检自动压缩（无 fix PR）。
- **[#208686](https://github.com/openclaw/openclaw/issues/208686)** — 调度任务关闭 async work scope 后会话永久 `AsyncWorkScopeClosedError`（无 fix PR）。
- **[#168456](https://github.com/openclaw/openclaw/issues/168456)** — cron `agentTurn` 模型回退死于会话转录 turn-key 断言（无 fix PR）。
- **[#156705](https://github.com/openclaw/openclaw/issues/156705)** — 配置 `gateway.roles` 后，从聊天创建的 cron agentTurn 报 “user profile not found”（**已有 linked PR**）。
- **[#157173](https://github.com/openclaw/openclaw/issues/157173)** — `sessions.reset` 后会话永久不可投递（无 fix PR）。

### P2 — 中影响（择要）
- **[#192547](https://github.com/openclaw/openclaw/issues/192547)** 受限 ARM64 内存；**[#50093](https://github.com/openclaw/openclaw/issues/50093)** WhatsApp 消息回填；**[#181662](https://github.com/openclaw/openclaw/issues/181662)** 更新期间 Gateway 停机约 19 分钟；**[#92473](https://github.com/openclaw/openclaw/issues/92473)** 模型回退提示泄漏到外部渠道；**[#205202](https://github.com/openclaw/openclaw/issues/205202)** 2026.11.9→11.10 更新被 Doctor 旧主迁移阻断（`queueable-fix`）；**[#213148](https://github.com/openclaw/openclaw/issues/213148)** 工具表面固定误拒工具。
- 已关闭的 P2：**[#210696](https://github.com/openclaw/openclaw/issues/210696)**、**[#213530](https://github.com/openclaw/openclaw/issues/213530)**、**[#164425](https://github.com/openclaw/openclaw/issues/164425)**、**[#147997](https://github.com/openclaw/openclaw/issues/147997)**。

**稳定性判断**：今日 Bugs 中**无 fix PR 的比例偏高**，尤其集中在内存/会话状态类 P1；升级路径相关 bug（#203442、#205202、#211931）反复出现，显示 2026.11 系列的迁移逻辑仍不稳定。

---

## 6. 功能请求与路线图信号

### 已进入 beta（v2026.12.6-beta.1）
- **会话分享**：按角色限制的单会话协作访问，已在 Control UI 与 iPhone 落地（#204899 等）。

### 高概率纳入近期版本（已有明确 PR）
- **退役内置 Dreaming**：[#213579](https://github.com/openclaw/openclaw/pull/213579)（XL，退役功能但保留记忆数据与自动化），路线图信号最强。
- **运行时上下文 append-only**：[#213523](https://github.com/openclaw/openclaw/pull/213523)，直接改善 Google 前缀缓存与多轮一致性。
- **DeepSeek V4 Flash 默认值走 profile**：[#213634](https://github.com/openclaw/openclaw/pull/213634)。
- **群聊选择性参与**：[#159478](https://github.com/openclaw/openclaw/pull/159478)（长期开放，仍在评审）。
- **K8s 私有状态修复**：[#196706](https://github.com/openclaw/openclaw/pull/196706)（P1，fsGroup 重挂载后凭据/GitHub 身份修复）。

### 用户提出、尚待产品决策
- **不可绕过的出站消息策略**：[#56349](https://github.com/openclaw/openclaw/issues/56349)（自 3 月持续，需求明确但实现复杂）。
- **macOS 深链打开指定会话**：[#204020](https://github.com/openclaw/openclaw/issues/204020)。
- **IMAP 持久化处理交接**：[#179685](https://github.com/openclaw/openclaw/issues/179685)。
- **可覆盖的模型请求失败文案**：[#167341](https://github.com/openclaw/openclaw/issues/167341)。
- **上下文化的表情回应反馈（RFC）**：[#191203](https://github.com/openclaw/openclaw/issues/191203)。
- **仅会话级的自动账户选择恢复**：[#187037](https://github.com/openclaw/openclaw/issues/187037)。
- **Workboard 会话菜单恢复**：[#183966](https://github.com/openclaw/openclaw/issues/183966)。

---

## 7. 用户反馈摘要

从高评论 Issue 中提炼的真实痛点：

- **升级体验是最大不满来源**：从 #204775 的 111 条讨论、#181662 的“停机 19 分钟”、#203442#205202 的 Doctor 失败，到 #211931 的 `no-target`，用户反复表达同一诉求——**更新必须原子化、可回滚、不长时间中断服务**。
- **低配/边缘主机承载力不足**：#192547（1 GiB ARM64 OOM）、#181432（~1.9 GB RSS）、#169797（内存 2.5 倍）共同指向 Gateway 内存占用已成为部署门槛，用户常运行在 ARM64、单 CPU、无 swap 的受限环境。
- **消息与会话“静默丢失”最伤信任**：WhatsApp 断线补漏（#50093）、子代理最终答案丢失（#155119）、exec 完成唤醒丢失（#185085）、`sessions.reset` 后不可投递（#157173）——共同特征是**失败时不报错**。
- **长会话可用性**：#185111 单会话 23 万事件导致上下文读取 19–25 秒；#205566 360 秒 watchdog 打断压缩。资深用户的长生命周期会话正触及性能与超时的设计边界。
- **认证/账号场景摩擦**：Google AI Ultra OAuth 403（#210913）、Claude 登录过期后无重新登录入口（PR #213685）、DeepSeek Doctor 插件失败（#203442）。
- **满意点**：社区对快速迭代节奏与维护者响应度认可度较高（大量 issue 得到 `review`/`queueable-fix` 标签），PR 合并吞吐维持在 ~58%。

---

## 8. 待处理积压

以下长期未闭环、且影响面较大的条目，建议维护者优先排期：

| 条目 | 起始 | 现状 | 风险 |
|---|---|---|---|
| [#56349](https://github.com/openclaw/openclaw/issues/56349) 不可绕过出站策略 | 2026-03-28 | OPEN，10 条评论，待安全评审 | 安全类基础能力长期缺失 |
| [#50093](https://github.com/openclaw/openclaw/issues/50093) WhatsApp 断线回填 | 2026-03-19 | OPEN，22 条评论，P1 | 消息静默丢失，无 fix PR |
| [#92473](https://github.com/openclaw/openclaw/issues/92473) 回退提示泄漏到外部渠道 | 2026-06-12 | OPEN，已 stale | 内部信息外泄 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) / [#130247](https://github.com/openclaw/openclaw/issues/130247) ACP 成本归因 / cron 无终止条件 | 2026-08-26 | OPEN，已 stale | 成本不可审计、任务无法收口 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) Active Memory 升级决策委托插件 | 2026-09-17 | OPEN，已有 linked PR | 记忆架构扩展性 |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) 子代理最终答案丢失 | 2026-09-21 | OPEN，16 条评论 | 数据完整性 |
| [#157173](https://github.com/openclaw/openclaw/issues/157173) reset 后不可投递 | 2026-09-24 | OPEN，P1 | 会话永久损坏 |
| [#168456](https://github.com/openclaw/openclaw/issues/168456) cron 模型回退断言失败 | 2026-10-10 | OPEN，P1 | cron 容错失效 |
| [#159478](https://github.com/openclaw/openclaw/pull/159478) 群聊选择性参与 PR | 2026-09-27 | OPEN，XL | 社区期待的功能长期挂起 |
| [#196706](https://github.com/openclaw/openclaw/pull/196706) K8s 状态修复 PR | 2026-11-10 | OPEN，P1 | 云原生部署路径阻塞 |

---

**数据来源**：openclaw/openclaw GitHub 活动（截至 2026-12-06）。统计口径为过去 24 小时 Issues/PR 更新与当日 Release 列表；评论数为展示样本，非全量。

**编辑备注**：今日 3 个 P0（#211931、#210913、#203343）均无 fix PR，且直接影响 beta 通道的可升级性，建议作为下一工作日排查的最高优先级；内存类 P1（#192547、#181432、#169797）建议合并为统一的内存预算专项处理。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告
**数据日期：2026-12-06 ｜ 样本：OpenClaw、Zeroclaw、PicoClaw、QwenPaw、hermes-agent、AstrBot、DeepSeek Harness**

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态已明显分化为三个方向：**通用多端助手平台**（OpenClaw、hermes-agent）、**IM/机器人框架**（AstrBot、PicoClaw）、**面向开发者的 agent 运行时**（DeepSeek Harness、Zeroclaw、QwenPaw）。整体处于**功能扩张快于稳定性收敛**的阶段——头部项目日更 PR 达 200–300 条量级，但所有 7 个项目的最高热度议题几乎都不是新功能，而是**升级破坏、内存/会话膨胀、静默失败**三类工程债。同时，生态的安全性、多租户、Provider 兼容与插件隔离正在从“后期优化”变成“部署前置条件”。一个清晰的拐点信号是：社区已不再为功能数量欢呼，而是把“更新是否原子、失败是否可观测、资源是否有护栏”当作项目可托付性的核心契约。

---

## 2. 各项目活跃度对比

> 口径说明：Issues/PR 为过去 24 小时**更新数**（非存量），含评论、标签、状态变更；括号内为活跃或关闭拆分。DSH 未启用 Issues/PR，以 Discussions 计。

| 项目 | Issues（活跃/关闭） | PR（待合并/已合并或关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 444（257/187，关闭率 42%） | 500（212/288，吞吐 58%） | **2 个**（extended-stable LTS + beta.1） | ⭐⭐⭐⭐⭐ 吞吐最强；升级路径与内存问题长期化，3 个 P0 无 fix PR |
| **hermes-agent** | 500（459/41，**关闭率 8.2%**） | 500（261/239，47.8%） | 0（canary 111 job 失败） | ⭐⭐⭐⭐ 交付快、桌面端产品化加速；Issue 流出严重不足 |
| **AstrBot** | 16（12/4，25%） | 32（21/11，34%） | 0（上版 v4.30.3） | ⭐⭐⭐⭐ 稳定迭代期；高严重度问题当日闭环，长尾 Bug 缺响应 |
| **Zeroclaw** | 50（46/4，8%） | 50（34/16，32%） | 0 | ⭐⭐⭐ 安全架构推进中；评审积压为待合并的 2 倍，RFC 长期不收敛 |
| **QwenPaw** | 2（2/0） | 14（13/1 CLOSED 非合并） | 0 | ⭐⭐⭐ 贡献活跃但**今日零合并**；出现重复 PR 与阻断性 Bug 无修复 |
| **PicoClaw** | 2（1/1） | 4（0/4，全为 235–266 天历史积压） | 0 | ⭐⭐ 低位维护；**清理速度快于修复速度**，根因明确的 Bug 被 stale 关闭 |
| **DeepSeek Harness** | 无（Discussions 103 更新） | 无（Release-driven） | **1 个**（alpha.4，26 项变更） | ⭐⭐⭐⭐ 功能扩张期；P0 崩溃类积压 2 个月，仅间接缓解 |

**关键读数**：
- **规模断层**：OpenClaw（444/500）与 hermes-agent（500/500）构成第一梯队，日流量是第二梯队（Zeroclaw 50/50）的 5–10 倍，是 PicoClaw、QwenPaw 的百倍量级。
- **产出质量分层**：OpenClaw 与 AstrBot 的“关闭/合并率”健康（42%/58%、25%/34%）；hermes 呈现 **PR 合并率 47.8% 对 Issue 关闭率 8.2% 的剪刀差**；Zeroclaw 待合并 PR 是已合并的 2.1 倍，评审带宽是明确瓶颈。
- **发布纪律**：仅 OpenClaw 提供 **LTS 等价通道**，DSH 保持高频 alpha；其余 5 个项目当日零发布，处于版本间蓄水期。

---

## 3. OpenClaw 在生态中的定位

**规模定位：生态的“事实参照系”。** 单日 Issues+PR 更新量近千条，是唯一同时具备 **LTS 通道 + beta 通道 + 多端客户端（Control UI / iPhone / macOS）** 的项目；其他项目的路线图讨论普遍以“对标 OpenClaw 的会话共享 / 插件生命周期 / 升级体验”为隐含基准。

**优势**
1. **发布工程最成熟**：`extended-stable` 等价 LTS 的定位，在 7 个项目中独一无二；beta 中已落地**按角色限制的单会话分享**，协作能力领先所有同类。
2. **维护响应密度**：单日 288 条 PR 合并/关闭，且大量 Issue 被打上 `review` / `queueable-fix` 标签，响应链路短。
3. **子系统覆盖最全**：Cron/自动化、记忆（Dreaming/Active Memory）、多 Provider、K8s 部署、原生 Codex helper 等，广度远超单一场景项目。

**技术路线差异**
- 以 **Gateway 为会话权威中心**，多端（Web/iPhone/macOS）作为客户端，会话与记忆状态集中在服务端 —— 这与 hermes-agent 正在做的“入口统一切换到 gateway 会话权威”（#145171）方向一致，说明 OpenClaw 的架构选择正被同行验证。
- 走 **插件化 + 增量演进** 路线（运行时上下文改 append-only、退役内置 Dreaming 但保留数据），而非 Zeroclaw 的 crate 级拆分重构。

**劣势与风险**
- **复杂度反噬**：升级路径相关 P0/P1（`no-target`、Doctor 失败、旧主迁移阻断）反复出现，说明 2026.11 系列迁移逻辑不稳定；这是规模带来的必然代价，也是最大用户不满来源。
- **资源占用**：~1.9 GB 基线 RSS、1 GiB ARM64 OOM、单 CPU 内存 2.5 倍——在边缘/低配主机场景**明显弱于 PicoClaw、AstrBot** 这类轻量项目。
- **无 fix PR 比例偏高**：今日 3 个 P0 全部缺乏修复方案，与 AstrBot“当日发现、当日修复”的节奏形成对比。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **升级/迁移的原子性与可回滚** | OpenClaw（#204775 111 评论、#203442、#211931）、hermes（#86027 FTS 升级损坏、#23717 热更新死螺旋）、QwenPaw（安装器误报成功 #12847）、PicoClaw（#2363 安装修复挂起） | “点一下更新，几分钟就绪，否则保持旧版继续服务”；预检、回滚、迁移文档成为硬需求 |
| **资源护栏与会话体积上限** | OpenClaw（#192547/#181432/#169797）、hermes（#87697/#158941）、DSH（#12708 1GB 会话 OOM 死循环、#11300 heap OOM）、AstrBot（#4907 工具循环） | 缺少会话体积阈值、崩溃后抑制自动恢复、host 堆监控与降级 |
| **会话状态持久化与一致性** | Zeroclaw（#13084/#13083 持久会话）、OpenClaw（#213523 append-only 上下文）、hermes（#23717 可插拔 SessionDB）、DSH（会话续跑插件） | 跨入口一致、多客户端不互相覆盖（hermes #152798）、reset 后仍可投递（OpenClaw #157173） |
| **Provider 能力协商与兼容性** | OpenClaw（DeepSeek V4.1 推理内容）、QwenPaw（#9077 usage 为 null 阻断全部调用）、AstrBot（#11151 DeepSeek DSML 融毁）、hermes（#164122 llama.cpp 无条件发送 reasoning_effort）、Zeroclaw（#8396 wire protocol 一等化） | 需要一个统一的能力协商层，而非把现代推理参数无条件套用到所有后端 |
| **安全默认与权限最小化** | Zeroclaw（#6996 文件系统沙箱 29 评论、#5982 per-sender RBAC、#10968 无人值守审批缺失）、OpenClaw（#56349 不可绕过出站策略）、AstrBot（#11283 工具审批）、hermes（#137924 secret_scope） | 沙箱、审批、RBAC 从“可选”变为“部署前置” |
| **插件隔离与供应链** | DSH（#11143 装一个插件损坏整个 profile）、Zeroclaw（#11817 strict 模式误报、#11360 锁文件权限）、OpenClaw（插件 5 秒强制回收修复）、AstrBot（#11554 依赖安装） | 破坏半径可控、可恢复、可验证签名 |
| **平台适配一致性** | PicoClaw（#3477 Telegram 下载绕过 proxy、#3338 Slack 上传硬失败）、AstrBot（#11650 weixin_oc）、hermes（#110374 Slack 状态静默失效，21 👍）、OpenClaw（#50093 WhatsApp 断线丢消息） | “配置了就必须全链路生效”，部分生效比不支持更伤信任 |
| **多端/多实例一致性** | hermes（#149560 重复渲染、#148318 标签替换）、OpenClaw（多端会话分享权限） | 多客户端读写同一状态时的一致性保证 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全能个人助手：会话协作、记忆、自动化、多端 | 生产部署的个人/团队重度用户 | Gateway 权威 + 插件化，Go/多语言混合，提供 LTS 通道 |
| **hermes-agent** | 桌面端（HADESK 流水线）+ 本地模型 + MCP 传输 | 桌面重度用户、本地/自托管模型玩家 | SQLite 单文件 `state.db` + 网关会话权威迁移中；canary 发布 |
| **AstrBot** | IM 机器人框架（QQ/微信/Line/KOOK）+ 插件市场 | 社群运营者、Bot 开发者 | Python 异步 + Dashboard；稳定版本线（4.30.x），修复优先 |
| **Zeroclaw** | 安全与多租户：沙箱、RBAC、runtime 拆分 | 企业/多租户部署 | Rust，crate 级拆分（observability 提取）、risk-profile 模型 |
| **QwenPaw** | AgentScope 生态的 Web Console 与 provider 扩展 | 研究者、AgentScope 用户 | Python，Console 首屏性能敏感（JS bundle 2MB），设置中心路线 |
| **PicoClaw** | 轻量边缘/嵌入式（Sipeed 硬件生态） | 硬件爱好者、受限网络部署 | Go 轻量实现，channel 层缺乏统一 transport 注入 |
| **DeepSeek Harness** | 开发者 agent 运行时/IDE 式 harness，实验性插件 | 专业开发者、可编程集成方（HTTP API + MCP） | Release-driven 无 Issue 流；实验性 Environment（SSH 沙箱）与会话续跑插件 |

**三条清晰的分野**：
1. **“服务端权威 + 多端”**（OpenClaw、hermes）vs **“单机客户端”**（PicoClaw、DSH 桌面）；
2. **语言与部署重量**：Rust（Zeroclaw）> Go/Node（OpenClaw、PicoClaw、DSH）> Python（AstrBot、QwenPaw），直接对应内存基线与边缘可用性；
3. **治理模式**：AstrBot/OpenClaw 走公开 Issue/PR 流，DSH 走 **Discussions + Release changelog** 的准闭源式治理——社区反馈进入路线的路径更短但透明度更低。

---

## 6. 社区热度与成熟度

**分层结论：**

- **第一层｜高吞吐快速迭代（OpenClaw、hermes-agent）**
  日更新量近千条，功能与债同时高速累积。特征是“新能力上线快、旧 Bug 沉淀也快”——hermes 有 9 个 90 天以上未闭环条目，OpenClaw 升级类 Bug 跨版本复发。**处于“扩张期”，尚未进入质量巩固期。**

- **第二层｜稳定迭代/质量巩固（AstrBot）**
  版本线明确（4.30.x），合并以“止血”为主，当日闭环 2 个高严重度问题，PR 吞吐健康。是 7 个项目中**工程纪律与响应速度平衡最好**的样本。

- **第三层｜架构重构期（Zeroclaw、QwenPaw、DSH）**
  Zeroclaw 在做 crate 拆分 + 安全模型收敛，QwenPaw 在补 Console 基建与 provider 健壮性，DSH 在扩插件与 IM 矩阵。三者共同特征是**架构决策未完全落地，评审/合并能力成为瓶颈**（Zeroclaw 待合并 34、QwenPaw 今日零合并、DSH 积压 2 个月）。

- **第四层｜低位维护（PicoClaw）**
  仅 6 条协作记录，PR 队列归零来自历史清理，**根因明确的硬 Bug 被 `stale` 关闭**。风险不在活跃度，而在“缺陷识别速度 ≫ 缺陷修复速度”。

**成熟度排序（综合发布纪律、响应链路、积压治理）**：
OpenClaw ≈ AstrBot > hermes-agent > DSH > Zeroclaw > QwenPaw > PicoClaw

---

## 7. 值得关注的趋势信号

**① “升级即破坏”正在取代“功能缺失”成为首要信任杀手。**
证据横跨全样本：OpenClaw 111 条评论的更新设计讨论、hermes `git pull` 与运行中实例共享 SQLite 的死螺旋、PicoClaw `stale` 关闭已定位 Bug。**对开发者的启示**：版本迁移预检、原子切换、回滚路径的设计优先级应不低于新功能；`extended-stable/LTS` 通道将从加分项变为标配。

**② 资源上限正在成为 agent 的“第一性设计约束”。**
1 GiB ARM64 OOM、1.9 GB 基线 RSS、1 GB 单会话、1100+ 会话全量渲染、V8 heap 无界增长——五个项目、五种表现、同一根因。**启示**：会话体积软/硬阈值、上下文分层加载、崩溃后抑制自动恢复，应作为运行时的一等公民，而非事后补丁。

**③ “静默失败”是社区情绪最强的触发点。**
Slack 状态因 SDK 升级静默消失（21 👍，全场最高）、Tool 参数非法直接结束回合、proxy 只作用于一半链路、exec 唤醒丢失从不重试。用户能接受缺失，不能接受“看起来正常、实际已坏”。**启示**：错误必须浮到可观测层，debug 级日志吞掉异常是设计缺陷。

**④ Provider “能力协商层” 成为多模型时代的必需品。**
llama.cpp 拒绝默认 `reasoning_effort`、DeepSeek 返回 DSML、usage 字段为 null 导致每轮失败、OpenAI 兼容网关 200 + 无状态码过载错误。**启示**：把模型参数、流式格式、错误语义做成显式协商契约，比逐个打补丁更可持续。

**⑤ Agent 运行时正在被当作“可编程平台”使用。**
DSH 用户通过 HTTP API + 5 个 MCP client 桥接外部系统；OpenClaw 的 cron/自动化与群聊选择性参与；Zeroclaw 的 Goal Mode 与无人值守 turn 审批。**启示**：API 稳定性、MCP 会话语义（Session-Id、双时代兼容）、无人值守场景的审计与审批，将决定项目能否进入生产。

**⑥ 插件生态进入“双向奔赴”，但隔离不足正在反噬。**
社区 WSL 插件领先于官方 Environment 插件、`dsh-btw-sidecar` 等细分工具出现；同时“装一个插件损坏整个 profile”（DSH）、锁文件权限与 migrate 竞态（Zeroclaw）、依赖缺失（AstrBot）。**启示**：插件安装的破坏半径、可恢复性与签名验证，是生态规模化的前置门槛。

**⑦ 治理模式本身开始影响健康度。**
DSH 的 Discussions-only 模式让高价值报告在 100+ 条/日流量中沉淀（9 条 Top 热帖创建于 11 月前未闭环）；PicoClaw 的 `stale` 机制未与“是否已定位根因”解耦。**启示**：自动标记、状态回帖（已确认/已排期/已修复）、同一 Issue 只保留一条活跃 PR，这些流程规则对社区信心的影响，已不亚于代码质量。

---

**一句话总结**：生态已从“功能竞赛”转入 **“可托付性竞赛”** —— 谁能率先在升级原子性、资源护栏、失败可观测性、Provider 协商与插件隔离上建立默认契约，谁就能把当前的功能领先转化为长期留存。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-06）

## 1. 今日速览

过去 24 小时共记录 **50 条 Issue 更新**（新开/活跃 46、关闭 4）和 **50 条 PR 更新**（待合并 34、已合并/关闭 16），**无新版本发布**。整体活跃度较高，但待合并 PR 数量约为已合并/关闭数量的两倍，评审与合并吞吐是当前主要瓶颈。讨论焦点集中在**沙箱与文件系统隔离、多租户 RBAC、Provider 架构统一、运行时拆分**等安全与架构议题。S0 级安全 Issue [#10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968) 已关闭，是今日稳定性方面最重要的正向信号；但大量高影响 RFC 仍处于长期未收敛状态。

---

## 2. 版本发布

今日无新版本发布（0 个），无破坏性变更或迁移事项。

---

## 3. 项目进展

### 3.1 已合并/关闭的重要 PR

数据概览显示今日共有 **16 个 PR 已合并/关闭**，但 Top20 样本中仅展示 3 个 CLOSED 条目，其余未列明。

- [#12841](https://github.com/zeroclaw-labs/zeroclaw/pull/12841) **fix(gateway): persist conversation history for webhook channels**  
  修复 webhook 渠道会话历史未持久化的问题，提升网关渠道的上下文连续性。属于渠道/网关稳定性修复。

- [#12847](https://github.com/zeroclaw-labs/zeroclaw/pull/12847) **fix(install): fail when a prebuilt release cannot be installed**  
  修复预构建安装在解压或写入失败时仍可能显示成功的问题，提升安装器可靠性。

- [#13093](https://github.com/zeroclaw-labs/zeroclaw/pull/13093) **refactor(runtime): extract zeroclaw-observability crate**  
  该 PR 已关闭，同内容的 [#13096](https://github.com/zeroclaw-labs/zeroclaw/pull/13096) 仍处于开放状态，说明 `zeroclaw-runtime` 拆分仍在迭代推进，尚未完全落地。

**整体推进评估：** 今日确认的关闭项覆盖网关历史持久化、安装器可靠性和运行时拆分迭代；叠加 S0 Issue 关闭，项目在安全与基础稳定性上有所前进。但 34 个待合并 PR 表明交付积压仍然明显，短期进展取决于 XL PR 的评审与 CI 收敛速度。

### 3.2 开放 PR 中的推进信号

- [#13096](https://github.com/zeroclaw-labs/zeroclaw/pull/13096) 提取 `zeroclaw-observability` crate，属于 [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 运行时拆分 Phase 1。
- [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084) 在 CLI、RPC、ACP、Gateway、Channel 等入口激活持久会话历史。
- [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) 组合执行作用域并捕获审批回复，是持久会话能力的前置层。
- [#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995)、[#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092) 推进 Goal Mode 的目标编辑、暂停启动与发布后修复。
- [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) 为 skills 增加不经 shell 的字面量 `argv` 传参，属于技能执行安全加固。
- [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) 支持 OpenAI runtime-profile thinking；[#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) 支持 Qwen MP4 视频输入。
- [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) 推进 WebChat 的 ACP 启动切换与 Dashboard 传输迁移。
- [#13097](https://github.com/zeroclaw-labs/zeroclaw/pull/13097) 修复 Windows ACL 加固对 `TOKEN_OWNER` 的判断；[#13020](https://github.com/zeroclaw-labs/zeroclaw/pull/13020) 修复 Web 重连后输入框焦点；[#13095](https://github.com/zeroclaw-labs/zeroclaw/pull/13095) 修复 schema 组合约束保留问题。

---

## 4. 社区热点

今日社区讨论以长期 RFC 和架构类 Issue 为主，PR 评论数字段在样本中未返回，以下以 Issue 评论数排序。

| 排名 | Issue | 评论 | 状态 | 核心诉求 |
|---|---|---:|---|---|
| 1 | [#6996](https://github.com/zeroclaw-labs/zeroclaw/issues/6996) RFC: Granular sandbox policy - filesystem restrictions | 29 | OPEN / in-progress / accepted / risk:high | 统一应用层路径准入与 OS 沙箱后端，提供可执行的细粒度文件系统隔离 |
| 2 | [#8396](https://github.com/zeroclaw-labs/zeroclaw/issues/8396) RFC: Make wire protocol first-class in provider construction and onboarding | 19 | OPEN / needs-author-action / risk:high | 将 wire protocol 纳入 Provider 构造与接入的一等概念，降低 Provider 接入复杂度 |
| 3 | [#5937](https://github.com/zeroclaw-labs/zeroclaw/issues/5937) refactor: Unify providers architecture and reqwest client management | 12 | OPEN / accepted / risk:high | 消除 Provider 模块中 `reqwest` 与模型构造参数的不一致和重复 |
| 4 | [#5982](https://github.com/zeroclaw-labs/zeroclaw/issues/5982) Per-sender RBAC for multi-tenant agent deployments | 12 | OPEN / in-progress / accepted / risk:high | 基于现有 agent/risk-profile 模型实现发送者级 RBAC |
| 5 | [#6489](https://github.com/zeroclaw-labs/zeroclaw/issues/6489) Unified capability catalog and plugin migration roadmap | 9 | OPEN / tracker | 统一内置、安装包、配置实例与运行时观测的能力目录 |
| 6 | [#5601](https://github.com/zeroclaw-labs/zeroclaw/issues/5601) subscription-native provider authentication | 8 | OPEN / tracker / 👍1 | 为 Ollama Cloud、Z.AI、Kimi Code、MiniMax 增加订阅制 OAuth/登录 |

**分析：** 最高热度集中在“安全隔离”和“Provider 架构一致性”。[#6996](https://github.com/zeroclaw-labs/zeroclaw/issues/6996) 的 29 条评论说明文件系统沙箱是当前最具争议、也最影响生产部署的议题；[#8396](https://github.com/zeroclaw-labs/zeroclaw/issues/8396) 带有 `needs-author-action`，表明设计尚未收敛。整体反应数偏低（仅个别 Issue 有 1 个 👍），社区更偏向设计评审型讨论，而非大众投票型反馈。

---

## 5. Bug 与稳定性

按严重程度排列今日更新/关闭的 Bug：

| 严重度 | Issue | 状态 | 问题与影响 | Fix PR 情况 |
|---|---|---|---|---|
| **S0** | [#10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968) | **CLOSED** | 无人值守 agent turn（cron、heartbeat、headless SOP、spawn_subagent）未构建 `ApprovalManager`，导致 risk-profile 工具审批静默失效，属于数据丢失/安全风险 | 已关闭；本次样本未展示直接关联 fix PR，建议确认修复随关闭合并 |
| **S2** | [#6105](https://github.com/zeroclaw-labs/zeroclaw/issues/6105) | OPEN / in-progress / accepted | Agent 执行 cron job 时缺少该 job 的上下文，无法引用自己发送过的消息，行为降级 | 样本中未见直接 fix PR |
| **S3** | [#11360](https://github.com/zeroclaw-labs/zeroclaw/issues/11360) | OPEN / accepted / follow-up | 插件包锁文件可被其他本地账户读取，可能导致 install/remove 失败（仅可用性问题） | 未见直接 fix PR |
| **S3** | [#9198](https://github.com/zeroclaw-labs/zeroclaw/issues/9198) | OPEN / in-progress / accepted | Discord 在 Dashboard 重载 daemon 后“正在输入”指示器永久卡住 | 未见直接 fix PR |
| **S3** | [#11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675) | **CLOSED** | ACP session store 在替换裁剪后的 transcript 时重写所有 `acp_messages` / `acp_tool_calls` 的 `created_at`，数据已错误但暂无可见症状 | 已关闭 |
| **S3** | [#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358) | OPEN / accepted / follow-up | `plugin migrate` 未持包锁移动包，可能与期间创建的目标目录合并 | 未见直接 fix PR |
| **S3** | [#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817) | OPEN | `signature_mode = strict` 下，`plugin info` / `plugin list --verify` 将已安装的未签名包报告为未安装，误导运维 | 未见直接 fix PR |

**PR 层稳定性修复：** [#13097](https://github.com/zeroclaw-labs/zeroclaw/pull/13097) 修复 Windows ACL 加固使用 `TOKEN_USER` 而非 `TOKEN_OWNER` 的问题；[#13020](https://github.com/zeroclaw-labs/zeroclaw/pull/13020) 修复 Web 重连后聊天输入焦点丢失；[#13095](https://github.com/zeroclaw-labs/zeroclaw/pull/13095) 修复 schema 组合约束被错误清理的问题；[#12847](https://github.com/zeroclaw-labs/zeroclaw/pull/12847) 已关闭，修复安装器失败误报成功。

---

## 6. 功能请求与路线图信号

### 6.1 安全与多租户

- [#6996](https://github.com/zeroclaw-labs/zeroclaw/issues/6996) 细粒度文件系统沙箱策略：已 accepted、in-progress，但尚无对应 PR，短期落地难度较高。
- [#5982](https://github.com/zeroclaw-labs/zeroclaw/issues/5982) 发送者级 RBAC：已 accepted、in-progress，是多租户部署的关键前置。
- [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775) 按 skill 配置安全权限，避免全局 `allow_scripts` / `allowed_commands` 放大权限；与 [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) 的技能执行安全加固方向一致。
- [#6729](https://github.com/zeroclaw-labs/zeroclaw/issues/6729) 为 agent 增加 `shared/` 访问与 workspace escape 能力标志，当前行为硬编码。
- [#7130](https://github.com/zeroclaw-labs/zeroclaw/issues/7130) workspace 级 `forbid(unsafe_code)`，仅保留 `aardvark-sys` 例外。

### 6.2 运行时与架构

- [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 拆分 `zeroclaw-runtime` 为更小 crate；[#13096](https://github.com/zeroclaw-labs/zeroclaw/pull/13096) 已推进 observability 提取，属于较明确的下一阶段架构工作。
- [#8310](https://github.com/zeroclaw-labs/zeroclaw/issues/8310) Schema V4 破坏性清理，移除 dead/inert/SaaS/CLI-wrapper 配置面，需协调迁移。
- [#6489](https://github.com/zeroclaw-labs/zeroclaw/issues/6489) 统一能力目录与插件迁移路线图，是插件体系长期方向。

### 6.3 会话、Goal Mode 与 Web

- [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode 路线图；[#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995)、[#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092) 已在 PR 层推进目标编辑与发布后修复。
- [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084)、[#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) 持久会话历史与执行作用域，可能成为跨入口一致性的关键能力。
- [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) Dashboard 从 `/ws/chat` 切换到 ACP，属于 WebChat 传输层迁移。

### 6.4 Provider 与 Cron

- [#5937](https://github.com/zeroclaw-labs/zeroclaw/issues/5937)、[#8396](https://github.com/zeroclaw-labs/zeroclaw/issues/8396) 分别处理 Provider 架构统一和 wire protocol 一等化。
- [#5601](https://github.com/zeroclaw-labs/zeroclaw/issues/5601) 订阅制 Provider 认证仍为 tracker，短期更可能以增量 Provider 支持推进。
- [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) cron 确定性前置门禁；[#8409](https://github.com/zeroclaw-labs/zeroclaw/issues/8409) cron shell job 原始 stdout 输出，均属于运维可用性改进。

**下一版本候选判断：** 较明确的信号是 **运行时拆分（#12697/#13096）**、**持久会话（#13084/#13083）**、**Goal Mode（#10341/#12995/#13092）** 和 **ACP WebChat 切换（#12654）**；Provider thinking/video 与沙箱/RBAC 仍偏中长期。v0.9.0 的 ZeroRelay  readiness 由 [#8358](https://github.com/zeroclaw-labs/zeroclaw/issues/8358) 跟踪，但今日未见直接 release 动作。

---

## 7. 用户反馈摘要

- **权限配置过宽：** 用户指出为一个 Python skill 开启 `allow_scripts` 会同时放开所有 skill 和 agent 的权限，真实场景需要按 skill 隔离（[#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775)）。
- **无人值守场景的安全焦虑：** cron、heartbeat、SOP、subagent 等无人值守 turn 的审批管理器缺失，直接削弱 risk-profile 的可信度（[#10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968)）。
- **多租户身份与隔离不足：** 需要 per-sender RBAC、per-agent git identity，以及 shared/workspace escape 的显式能力标志（[#5982](https://github.com/zeroclaw-labs/zeroclaw/issues/5982)、[#8226](https://github.com/zeroclaw-labs/zeroclaw/issues/8226)、[#6729](https://github.com/zeroclaw-labs/zeroclaw/issues/6729)）。
- **Provider 接入与配置成本高：** `reqwest` 使用不一致、模型构造参数重复、wire protocol 未一等化，导致接入和 onboarding 碎片化（[#5937](https://github.com/zeroclaw-labs/zeroclaw/issues/5937)、[#8396](https://github.com/zeroclaw-labs/zeroclaw/issues/8396)）。
- **Cron 运维体验不足：** 缺少 job 上下文、缺少前置门禁、shell 输出被固定包装，影响提醒类和自动化类场景（[#6105](https://github.com/zeroclaw-labs/zeroclaw/issues/6105)、[#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607)、[#8409](https://github.com/zeroclaw-labs/zeroclaw/issues/8409)）。
- **插件运维细节问题集中：** 锁文件权限、migrate 竞态、strict 模式下未签名包被误报为未安装，均影响本地多账户和插件管理体验（[#11360](https://github.com/zeroclaw-labs/zeroclaw/issues/11360)、[#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358)、[#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817)）。
- **跨平台与 Web UX：** CI 仅覆盖 Linux 被指出为测试盲区（[#7461](https://github.com/zeroclaw-labs/zeroclaw/issues/7461)）；Windows ACL、Web 重连焦点、Discord typing 卡死属于具体可用性痛点。
- **审计与可回滚诉求：** workspace 文件与 memory 变更历史缺失，与 agent 自修改设计形成张力（[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)）。

**满意度信号：** 多数高影响 Issue 已被标记为 `accepted` 或 `in-progress`，说明维护者对安全与架构诉求有明确响应。**不满意信号：** 高评论 RFC 生命周期长、部分条目进入 `needs-author-action` 或 `blocked`，用户可能感知为“讨论充分但落地缓慢”。

---

## 8. 待处理积压

以下为创建时间较早、仍开放且影响较大的 Issue/PR，建议维护者优先分配评审或作者响应。

| 类型 | 条目 | 创建时间 | 状态/信号 | 提醒 |
|---|---|---|---|---|
| Issue | [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) Workspace file and memory change history | 2026-03-16 | OPEN / accepted / 3 评论 | 最老的高价值功能请求之一，涉及 agent 自修改审计 |
| Issue | [#5601](https://github.com/zeroclaw-labs/zeroclaw/issues/5601) subscription-native provider auth | 2026-04-10 | OPEN / tracker / 8 评论 / 👍1 | 覆盖多个 Provider，适合拆分子任务推进 |
| Issue | [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775) per-skill security permissions | 2026-04-15 | OPEN / accepted / 4 评论 | 与技能执行安全直接相关，建议与 #12744 联动 |
| Issue | [#5937](https://github.com/zeroclaw-labs/zeroclaw/issues/5937) Unify providers architecture | 2026-04-20 | OPEN / accepted / 12 评论 | 高评论但长期开放，需明确拆分路径 |
| Issue | [#5982](https://github.com/zeroclaw-labs/zeroclaw/issues/5982) Per-sender RBAC | 2026-04-22 | OPEN / in-progress / 12 评论 | 多租户核心能力，已有 narrowed scope |
| Issue | [#6293](https://github.com/zeroclaw-labs/zeroclaw/issues/6293) Air-gapped execution mode | 2026-05-03 | OPEN / **blocked** / 6 评论 | 架构复杂，需明确阻塞条件与解锁路径 |
| Issue | [#6489](https://github.com/zeroclaw-labs/zeroclaw/issues/6489) Unified capability catalog | 2026-05-06 | OPEN / tracker / 9 评论 | 插件迁移路线图，影响面广 |
| Issue | [#6996](https://github.com/zeroclaw-labs/zeroclaw/issues/6996) Granular sandbox policy | 2026-05-28 | OPEN / in-progress / 29 评论 | 今日最高热度，建议给出阶段性实现计划 |
| Issue | [#8396](https://github.com/zeroclaw-labs/zeroclaw/issues/8396) Wire protocol first-class | 2026-06-27 | OPEN / **needs-author-action** / 19 评论 | 需作者回应以继续推进 |
| PR | [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322)、[#11320](https://github.com/zeroclaw-labs/zeroclaw/pull/11320) Plugin webhooks over core RPC | 2026-10-01 | OPEN / **needs-author-action** / XL / release-gate | 依赖链较长，建议明确合并顺序 |
| PR | [#12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) Browser voice for OIDC sessions | 2026-11-15 | OPEN / **blocked** / **do-not-merge** / M | 需解除阻塞并补齐 CI 证据 |
| PR | [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) OpenAI runtime-profile thinking | 2026-10-27 | OPEN / XL | 跨 Provider 行为，评审周期较长 |
| PR | [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) ACP WebChat cutover | 2026-11-22 | OPEN / XL | 传输层切换，需重点回归 |
| PR | [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) Skills literal argv without shell | 2026-11-26 | OPEN / XL | 安全收益明确，建议优先评审 |

---

**数据说明：** 本报告仅依据给定 GitHub 快照生成。Issues 仅展示评论最多的 Top30，PR 仅展示 Top20，PR 评论数字段为 `undefined`；因此“16 个已合并/关闭 PR”与样本中可识别的 3 个 CLOSED 条目存在差异，剩余条目未在样本中列明。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**报告日期：2026-12-06** ｜ 数据窗口：2026-12-05 → 2026-12-06（24h）
**仓库：** [sipeed/picoclaw](https://github.com/sipeed/picoclaw)

---

## 1. 今日速览

- 过去 24 小时共 **6 条协作记录**（2 Issues + 4 PRs），**0 个新版本**，未见新增代码提交或功能分支动向，整体活跃度评估为 **低位 / 以维护清理为主**。
- PR 侧呈现"**队列一次性排空**"特征：4 条 PR 全部关闭，待合并数为 0，但这 4 条均为 2026 年 3–4 月创建的历史 PR（存续 235–266 天），属于积压清理而非新功能推进。
- Issue 侧呈现"**一关一留**"：Slack 媒体上传硬性失败（[#3338](https://github.com/sipeed/picoclaw/issues/3338)）以 `stale` 状态关闭，Telegram 附件下载绕过代理（[#3477](https://github.com/sipeed/picoclaw/issues/3477)）仍处于 OPEN + `stale`。
- **健康度提示**：两个 `stale` 标记与"Bug 类 Issue 未经 fix PR 即关闭"的组合，是本期最需要关注的风险信号——项目清理节奏快于修复节奏。

> 数据说明：本次输入未包含 commit、Star/Fork、CI 状态与 Release 详情，相关判断仅基于 Issues/PR 元数据，结论以"可观测信号"为限。

---

## 2. 版本发布

**本周期无新版本发布**（新版本发布：0 个；最新 Releases 列表为空）。

结合"0 个 Release + 4 条历史 PR 被关闭 + 2 条 Issue 挂 `stale`"判断，项目当前处于 **版本间静默期**，尚无迹象表明下一版本正在集结发布内容。

---

## 3. 项目进展

今日关闭的 4 条 PR 全部为历史积压，**净推进幅度有限**，按价值排序如下：

| PR | 类型 | 内容 | 存续时长 | 实际推进价值 |
|---|---|---|---|---|
| [#2363](https://github.com/sipeed/picoclaw/pull/2363) | Bug fix（channel） | 修复 WebSocket 认证 + 统一 header 大小写规范，关联 #2354 等 Issue | ~244 天 | ⭐⭐⭐ 唯一涉及真实缺陷修复的 PR，若为合并则对 channel 层稳定性有正向作用 |
| [#2516](https://github.com/sipeed/picoclaw/pull/2516) | CI/Chore | 移除 sync-rebase workflow 的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动触发 | ~235 天 | ⭐⭐ 降低 CI 资源占用与无效 rebase 噪音，工程卫生改善 |
| [#1555](https://github.com/sipeed/picoclaw/pull/1555) | 聚合 PR | 合并 #1390 / #1389 / #1383 / #1381 的修复 | ~266 天 | ⭐ 聚合式 PR，无法据此判断具体修复内容 |
| [#1560](https://github.com/sipeed/picoclaw/pull/1560) | 聚合 PR | 合并 #1312 / #1311 / #1308 的修复 | ~266 天 | ⭐ 同上 |

**结构性观察：** #1555 与 #1560 由同一作者（@xuwei-xy）在同一天创建，均以"merge PR #A #B #C"形式打包多个上游 PR。这通常意味着**上游 PR 长期无法合入、贡献者被迫采用批量转交的方式推动**，是评审带宽不足的典型表征。两条 PR 存续 266 天后才被关闭，进一步印证积压问题的长期性。

**结论：** 今日的进展更接近"**债务核销**"而非"**功能交付**"。若 #2363 确为 merge 而非 close，则可视为本期唯一实质代码收益。

---

## 4. 社区热点

今日整体讨论量偏低，热度排序如下：

**① [#3338](https://github.com/sipeed/picoclaw/issues/3338) — Slack 媒体上传始终失败（6 条评论，今日最高）**
- 技术根因清晰：`SendMedia` 构造 `slack.UploadFileParameters` 时未设置 `FileSize`，导致 slack-go SDK 在发起任何网络请求前就以 `file.upload.v2: file size cannot be 0` 拒绝上传。
- **诉求分析：** 6 条评论 + 明确的根因定位（含代码路径与 SDK 报错原文），说明这是一个**已被社区诊断清楚、只差一行修复**的问题。此类 Issue 被 `stale` 关闭，容易挫伤提交者的积极性——用户已经完成了 80% 的定位工作。

**② [#3477](https://github.com/sipeed/picoclaw/issues/3477) — Telegram 附件下载绕过 `settings.proxy`（2 条评论）**
- 技术根因：仅 Bot API 客户端（telego）走代理，实际的 `getFile` 文件下载走直连，导致"API 可达但文件下载挂起"的半可用状态。
- **诉求分析：** 典型的企业内网 / 受限网络场景。用户配置了代理，即形成**显式契约**，任何绕过该配置的出网行为都会被视作缺陷（兼具功能性与隐私预期双重属性）。

---

## 5. Bug 与稳定性

按严重程度排列：

### 🔴 中高｜[#3477](https://github.com/sipeed/picoclaw/issues/3477) Telegram 附件下载绕过代理（OPEN，`stale`，**无 fix PR**）
- **影响面：** Telegram channel 的全部附件能力（图片、文件）在代理受限网络中**完全不可用**，且表现为"卡住"而非明确报错，排障成本高。
- **附加风险：** 用户显式配置的 `settings.proxy` 被绕过，意味着实际流量以直连方式出网，与用户的隐私/合规预期冲突。这在企业部署场景中可能升级为合规问题。
- **状态：** 创建 9 天即被标记 `stale`，**响应速度与标记速度不匹配**，建议优先摘掉 `stale` 标签。

### 🟡 中｜[#3338](https://github.com/sipeed/picoclaw/issues/3338) Slack 媒体上传 100% 失败（CLOSED，`stale`，**无 fix PR**）
- **影响面：** Slack channel 的媒体/图片发送能力**完全失效**（非偶发，非特定文件，是所有上传）。属于功能性硬缺陷。
- **状态风险：** 关闭原因为 `stale` 而非 `fixed`。结合根因已明确（缺 `FileSize` 字段），该缺陷**极可能在当前代码中继续存在**，建议维护者确认是否已在其他提交中顺带修复，否则应重新开启。
- **修复成本评估：** 极低（构造参数时补一个字段），是典型的"低成本高收益"修复项。

### 稳定性小结
今日**无新增崩溃/回归报告**，这是正面信号；但**两条已知 Bug 均无对应 fix PR**，"已知缺陷存量"未下降。

---

## 6. 功能请求与路线图信号

今日数据中无明确的功能请求（Feature Request）类 Issue，但从缺陷分布可提炼出两条可纳入路线图的**一致性信号**：

**信号一：网络层（代理）配置的一致性治理 — 较高概率被纳入**
- 证据：[#3477](https://github.com/sipeed/picoclaw/issues/3477) 暴露"配置项只作用于部分代码路径"的模式化问题。
- 判断：这不是单点 Bug，而是**通道层缺乏统一 HTTP Client 注入机制**的架构表征。修复它需要把 proxy 配置下沉到统一的 transport 层——这类重构通常会连同 Slack/其他 channel 一并处理，因此有较大概率作为一项横向改进进入下一版本。
- 关联：[#2363](https://github.com/sipeed/picoclaw/pull/2363) 的"标准化 header 大小写"同属 channel 层规范化主题，二者可归并为同一批"通道层健壮性"工作。

**信号二：媒体（Media）发送/接收链路的系统性排查 — 中等概率**
- 证据：本期两个 Issue **全部与附件/媒体相关**（Slack 上传、Telegram 下载）。
- 判断：媒体链路是当前 Bug 密度最高的区域。建议将"媒体收发"作为独立测试维度补齐集成测试，否则同类缺陷会以不同 channel 的形式反复出现。

---

## 7. 用户反馈摘要

基于 Issue 标题、摘要与评论数量（受数据限制，为推断性提炼）：

**痛点 1｜"配置了却不生效"是最伤信任的失败模式**
[#3477](https://github.com/sipeed/picoclaw/issues/3477) 的用户不是在抱怨"功能缺失"，而是在抱怨"我按文档配置了 `settings.proxy`，但它只管了一半"。这类**部分生效**的行为比完全不支持更难诊断，也更容易被判定为 Bug 而非限制。

**痛点 2｜诊断成本被转嫁给用户**
[#3338](https://github.com/sipeed/picoclaw/issues/3338) 的提交者已经给出了 SDK 原始报错、失败代码路径与缺失字段的完整定位。用户的隐性诉求是"**我做到了这一步，希望得到一次确认或一行修复**"，而不是沉默后被 `stale` 关闭。6 条评论说明期间有其他用户参与确认——即**多人复现**，这应提升其优先级而非降低。

**满意/不满意分布：**
- 不满意侧：缺陷长期滞留（110 天 / 9 天即 stale）、贡献流程摩擦（聚合 PR 现象）。
- 满意侧（正面信号）：用户仍愿意提交高质量的根因分析，说明**社区技术投入度尚存**，项目并未失去核心用户群。这是当前最应被保护的资产。

---

## 8. 待处理积压

| 项目 | 类型 | 存续时长 | 状态 | 提醒 |
|---|---|---|---|---|
| [#3477](https://github.com/sipeed/picoclaw/issues/3477) | Bug（OPEN） | 9 天 | `stale` + OPEN | **唯一在办事项**。建议立即移出 stale，并拆出"代理配置统一化"子任务。 |
| [#3338](https://github.com/sipeed/picoclaw/issues/3338) | Bug（CLOSED） | 110 天 | `stale` 关闭，无 fix | **需复核**：确认 `FileSize` 是否已设置，否则应重开。低成本高影响。 |
| [#2363](https://github.com/sipeed/picoclaw/pull/2363) | Bug fix PR | 244 天 | CLOSED | 需确认是 merge 还是 close。若为 close 且未合入，说明修复流失，关联 Issue #2354 可能仍开放。 |
| [#1555](https://github.com/sipeed/picoclaw/pull/1555) / [#1560](https://github.com/sipeed/picoclaw/pull/1560) | 聚合 PR | 266 天 | CLOSED | 关闭后需回溯：其打包的 7 个上游 PR（#1390/#1389/#1383/#1381/#1312/#1311/#1308）**去向如何**？若一并关闭而未合入，则存在批量修复流失风险。 |

**积压治理建议（按 ROI 排序）：**
1. **复核 #3338**：一行修复，且根因已明确，投入产出比最高。
2. **抢救 #3477**：涉及隐私预期与受限网络可用性，且已 OPEN，是最应保留在视野内的条目。
3. **审计 #1555/#1560 的上游链**：7 个被聚合的 PR 若随母 PR 一同关闭，需确认其中是否有未被替代的修复。
4. **流程改进**：`stale` 自动标记机制应与"是否已有 fix PR""是否有明确根因"解耦，避免"已定位的 Bug"与"无人问津的 Bug"被同等处理。

---

**一句话总结：** 今日 PicoClaw 完成了 4 条历史 PR 的债务核销，PR 队列归零是正面信号；但**以 `stale` 关闭一个根因明确、多人复现的 Slack 媒体上传硬缺陷**，以及**Telegram 代理配置绕过问题仅 9 天即被标记 stale**，构成了本期最主要的健康度隐忧——当前项目的主要矛盾**不在于代码活跃度，而在于"缺陷识别速度"与"缺陷修复速度"之间的落差**。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报（2026-12-06）

## 1. 今日速览

过去24小时，QwenPaw 共更新 2 条 Issue（均为新开/活跃，0 关闭）和 14 条 PR（13 条待合并，1 条关闭），无新版本发布。PR 侧活跃度中高，Issue 侧偏低，整体呈“社区贡献活跃、合并吞吐偏慢”的状态。今日唯一关闭的 PR 是 [#9079](https://github.com/agentscope-ai/QwenPaw/pull/9079)，但状态为 CLOSED 而非 MERGED，因此今日未见明确合并落地。重点信号是 Console 资源压缩出现重复 PR、[#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) 报告了阻断性 provider 兼容 Bug，且暂无 fix PR。项目健康度：贡献热度尚可，但 13 条待合并 PR 形成审查积压，需优先处理阻断性问题和重复提案。

## 2. 版本发布

无新版本发布，无更新内容、破坏性变更或迁移注意事项。

## 3. 项目进展

今日无合并 PR，代码实际落地幅度有限；进展主要体现在待审 PR 覆盖了性能、兼容性、可靠性和文档多个方向。

- **Console 资源压缩进入重复推进阶段**：[#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 关闭 [#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)，扩展 `ResponseCompressionMiddleware` 压缩 `application/javascript` 与 `text/css`；[#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 提出同类实现。该优化可将最大 JS bundle 从 2,020,026 B 降至 615,816 B，首屏减少 69.5%，但两条 PR 需维护者去重取舍。
- **Console 设置中心继续扩展**：[#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082) 新增欢迎页外观设置的第一部分，支持欢迎语和描述覆盖及恢复默认，属于 Console UX 的增量功能。
- **Linux 浏览器启动兼容修复待审**：[#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078) 修复 Linux 默认 URL handler 被误判为浏览器的问题，避免将浏览器参数传给 `kfmclient` 等非浏览器程序。
- **Provider 稳定性修复待审**：[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) 针对 OpenAI 兼容网关返回 HTTP 200 后经 SSE 发送无状态码过载错误的情况，改进重试分类。
- **Windows 测试兼容性改进**：[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074) 使用原生命令替代 POSIX 命令；[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068) 放宽 Windows 旧版插件生命周期探针超时。
- **文档与配置说明补强**：[#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072) 说明如何复现 pre-commit CI；[#9069](https://github.com/agentscope-ai/QwenPaw/pull/9069) 澄清 `PUT` 替换与 `PATCH` 合并在 envs API 中的差异。

整体看，今日项目“待审推进”多于“合并落地”；若维护者集中审查，Console 首屏性能、Linux 浏览器启动和 Provider 错误恢复可较快形成可见进展。

## 4. 社区热点

今日无高评论、高反应条目：两条 Issue 各 1 条评论、0 👍，PR 侧未见明显讨论热度。相对热点如下：

- [#9080 Console 资源压缩](https://github.com/agentscope-ai/QwenPaw/issues/9080)：用户给出精确体积测量和 69.5% 压缩收益，诉求明确，且已引出 [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)、[#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 两条实现，说明社区响应快，但也产生重复协作成本。
- [#9077 agent2api provider ValidationError](https://github.com/agentscope-ai/QwenPaw/issues/9077)：问题描述包含版本、provider 和错误事件，属于“每一轮模型调用都失败”的阻断性 Bug，重要性高于当前讨论热度。

背后诉求集中在两点：一是生产部署下的首屏性能与带宽优化；二是第三方/兼容 provider 的健壮性，尤其是 `usage` 字段为空时的容错处理。

## 5. Bug 与稳定性

- **高严重度：[#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)**  
  使用 `agent2api:deepseek-web` / `deepseek-web-flash` 时，`input_tokens` / `output_tokens` 的 usage 字段为 null 会触发 `ModelCallEndEvent` 的 `ValidationError`，导致每一轮模型调用失败，甚至简单“你好”也无法完成。影响 QwenPaw 2.3.0.post1（agentscope 2.0.10）。**当前未见 fix PR**，建议优先处理。

- **中严重度：[#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)**  
  Linux 下默认 HTTP handler 可能是 URL dispatcher 而非浏览器，Playwright 启动时误传浏览器参数导致启动失败。**已有 fix PR #9078 待合并**。

- **中严重度：[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)**  
  OpenAI 兼容网关在流式请求中返回 HTTP 200 后发送无状态码的过载 SSE 错误，现有逻辑归类为 unknown，未触发重试。**已有 fix PR #9073 待合并**。

- **低严重度/测试稳定性：[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074)、[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)**  
  Windows 下 POSIX 命令与 PowerShell 不兼容、旧版插件生命周期测试超时，影响贡献者 CI 体验，非直接产品故障。**均已有 fix PR 待合并**。

## 6. 功能请求与路线图信号

| 功能信号 | 关联 PR/Issue | 判断 |
|---|---|---|
| Console JS/CSS 压缩 | [#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)、[#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)、[#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) | 收益明确、实现已有，若去重顺利，较可能进入下一版本或近期补丁。 |
| 欢迎页外观设置 | [#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082) | Console UX 增量功能，已有首切片 PR，可能按设置中心路线逐步纳入。 |
| Cron 任务级 `thinking_level` 覆盖 | [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) | 面向成本和延迟优化，需求合理但已开放约 28 天，需维护者评估调度模型复杂度。 |
| 浏览器启动参数可裁剪 | [#8029](https://github.com/agentscope-ai/QwenPaw/pull/8029) | 解决持久化 profile 中扩展无法加载的问题，开放约 68 天，属于长尾功能。 |
| 自定义网关声明 OpenAI prompt cache 参数 | [#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061) | 处于 Under Review，关系 provider 生态与缓存能力，可能在中版本纳入。 |
| 回收满容量下的陈旧响应路由 | [#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834) | 提升 channel 可靠性，带 first-time-contributor 标签，建议维护者给予审查反馈。 |

## 7. 用户反馈摘要

基于 Issue 摘要与关联 PR 描述提炼，今日反馈以技术型、可复现问题为主，未见明显点赞或正向反馈：

- **性能敏感**：Console 首屏最大 JS bundle 约 2 MB，用户希望中间件覆盖 `application/javascript` 与 `text/css`，并给出 69.5% 压缩收益，说明生产部署对首屏体积和带宽有真实诉求。[#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)
- **Provider 兼容性痛点突出**：`agent2api` 场景下 usage 字段为空会导致每轮模型调用失败，用户明确给出 QwenPaw 与 agentscope 版本，问题定位清晰，但当前无 fix PR，属于不满意的高阻断点。[#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)
- **桌面平台兼容性**：Linux KDE 等环境下默认 URL handler 非浏览器时，Playwright 启动失败，影响本地浏览器工具使用。[#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)
- **网关错误恢复**：OpenAI 兼容网关的流式过载错误缺少状态码时未被正确重试，用户希望提升弱网/过载场景下的成功率。[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)
- **贡献者体验**：Windows 下 POSIX 命令、PowerShell 差异和测试超时增加 CI 成本；文档中 envs API 与 pre-commit CI 说明存在不一致。[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074)、[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)、[#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072)、[#9069](https://github.com/agentscope-ai/QwenPaw/pull/9069)
- **长尾功能诉求**：持久化浏览器 profile 扩展加载、Cron 推理成本、channel 容量回收、自定义网关缓存参数等，说明高级用户正在把 QwenPaw 用于更复杂的自动化和 provider 组合场景。

## 8. 待处理积压

当前 13 条 PR 待合并，维护者审查压力偏高。建议优先关注：

- **阻断性 Bug 无 fix PR**：[#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) 影响 `agent2api` 用户全部模型轮次，建议尽快确认根因并安排修复。
- **重复 PR 需去重**：[#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 与 [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 解决同一 Console 压缩问题，建议维护者明确采用方案，避免重复审查。
- **长期开放 PR**：
  - [#8029](https://github.com/agentscope-ai/QwenPaw/pull/8029)：2026-09-29 创建，约 68 天，浏览器默认启动参数裁剪。
  - [#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061)：2026-09-30 创建，约 67 天，自定义网关 prompt cache 参数，已 Under Review。
  - [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626)：2026-11-08 创建，约 28 天，Cron 任务级 thinking_level 覆盖。
  - [#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)：2026-11-20 创建，约 16 天，channel 容量回收，带 first-time-contributor 标签，建议给予明确审查反馈。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报
**日期：2026-12-06** ｜ 数据窗口：过去 24 小时

> 数据说明：本报告基于过去 24 小时内更新的 500 条 Issue 与 500 条 PR 样本；深度分析取自评论数 Top 30 的 Issues 与 Top 20 的 PRs（PR 评论区数据未返回，故按类型与时间排序）。GitHub 的 "updated" 包含评论、标签与状态变更。

---

## 1. 今日速览

- **PR 侧吞吐强劲**：500 条更新 PR 中 239 条已合并/关闭（约 47.8%），261 条待合并，单日合并量处于高位，桌面端（Desktop/Portal）与 MCP 传输层是主要推进方向。
- **Issue 侧呈"高流入、低流出"**：459 条新开/活跃、仅 41 条关闭（约 8.2%），且 Top 30 中超过半数创建于 8 月及更早，积压压力明显大于清理速度。
- **零版本发布**，但大量改动以 PR 形式堆积，说明当前处于"合并窗口前的蓄水期"；同时 canary 构建 `canary.20261205T064525Z-v0.23.6` 报 111 个 job 失败（#163973），发布通道存在阻塞风险。
- **社区热度集中在架构级 RFC**：#143379（文档链/压缩基底网络）以 134 条评论遥遥领先，第二名仅 29 条，讨论呈极端长尾分布，说明核心贡献者的注意力被少数深层设计议题占据。
- **健康度判断**：代码推进速度快、维护者响应积极（当日多条 `ci-reviewed` PR 由核心维护者提交），但**升级兼容性、本地模型支持、Slack 集成回归**三类问题反复出现且长期未闭环，是当前稳定性的主要短板。

---

## 2. 版本发布

无新版本发布（0 个）。 Releases 页面为空。

⚠️ 风险提示：#163973 显示 v0.23.6 canary 构建 111 个 job 失败（涉及 `tool/mcp`、`comp/desktop`、`area/webapp`、`area/install-update`），若该红灯持续，将直接影响下一个 stable 版本的产出节奏。建议优先确认是否为 flaky 还是真实回归。

---

## 3. 项目进展

今日关闭/合并的 PR 主要集中在三条主线：

**（1）MCP 传输层稳定性修复（已闭环）**
- [#164775](https://github.com/NousResearch/hermes-agent/pull/164775) `fix(mcp): fix streamable HTTP crash-reconnect races and parked-tool revival` — 修复崩溃后阻塞 15s、8s 盲等退避、重连撕裂会话、parked 工具消失四类问题；引入 mid-connect fence 与按需唤醒。
- [#103213](https://github.com/NousResearch/hermes-agent/pull/103213) `fix(mcp): consume in-dial reconnect request so it cannot tear down the session it produced` — 修复"拨号进行中被重连请求拆掉自己"的去重缺陷。

这两条共同收敛了 MCP HTTP 传输的一类竞态族，与长期开放的 [#88698](https://github.com/NousResearch/hermes-agent/issues/88698)（双时代协议一致性）形成互补，但后者仍未关闭。

**（2）Desktop / Portal 界面重构批量落地**
- [#164739](https://github.com/NousResearch/hermes-agent/pull/164739) HADESK-435：统一侧栏设备行状态与右侧设备下拉
- [#164763](https://github.com/NousResearch/hermes-agent/pull/164763) HADESK-436：Portal 侧栏展开动画与聊天选中交叉淡入
- [#164762](https://github.com/NousResearch/hermes-agent/pull/164762) HADESK-440：Settings 弹层改为全页 `/settings` 钻取 + 面包屑

一条清晰的 HADESK 设计单流水线正在推进，说明桌面端正从"功能补齐"转向"交互规范化"。

**（3）平台适配修复**
- [#93876](https://github.com/NousResearch/hermes-agent/pull/93876) `fix(telegram): cache SVG attachments as documents, not bitmaps` — 修正 `image/svg+xml` 被误判为位图导致缓存失败。
- [#164771](https://github.com/NousResearch/hermes-agent/pull/164771) 自动格式化 PR（`pnpm run fix`），CI 通过后自动 squash 合入，属常规卫生维护。

**整体推进幅度**：架构层面（会话权威、MCP 传输）与体验层面（桌面端）双线并进，但当日关闭的 Issue 中仅 [#145171](https://github.com/NousResearch/hermes-agent/issues/145171)（入口统一切换到 gateway 会话权威）属结构性节点，其余多为局部修复。

---

## 4. 社区热点

| 排名 | 条目 | 评论 | 👍 | 诉求本质 |
|---|---|---|---|---|
| 1 | [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) RFC: 文档链基底的网络——读取、治理、压缩 | 134 | 0 | 压缩后持久记录的可溯源与可重读 |
| 2 | [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) RFC: 可插拔 SessionDB Provider | 29 | 11 | 摆脱单机 SQLite 的部署瓶颈 |
| 3 | [#122609](https://github.com/NousResearch/hermes-agent/issues/122609) Skills 索引陈旧（degraded） | 28 | 0 | 自动化探针长期告警未修 |
| 4 | [#110374](https://github.com/NousResearch/hermes-agent/issues/110374) Slack 状态指示器因 slack-sdk ≥3.44 静默失效 | 19 | **21** | 升级即回归，影响可见性 |
| 5 | [#87697](https://github.com/NousResearch/hermes-agent/issues/87697) Ollama 本地流在 ~1.5s 被客户端取消 | 15 | 0 | 本地模型可用性 |

**分析：**

- **#143379 是当前项目的"思想中心"**。134 条评论、跨 `type/security`、`comp/agent`、`tool/file`、`tool/memory`、`area/compression` 五个域，讨论的是"会话压缩后如何保住 provenance 并让 agent 重读而非让用户复述"。这直接关联到 #45535（压缩成本翻倍）、#97321（压缩摘要重复插入）两个未修 bug——**架构 RFC 与线上缺陷指向同一个薄弱环节：压缩子系统**。建议维护者将该 RFC 拆分为可执行的里程碑，否则讨论将持续吸走 reviewer 带宽。

- **#23717 是呼声最高的可落地需求**（11 👍，`needs-decision`）。其问题陈述直指"热更新死亡螺旋"：`git pull` / `hermes update` 与运行中实例共享 `state.db`，SQLite 锁竞争导致状态损坏。这解释了为何 #86027（升级后 FTS 索引被判损坏）、#86512（跨 profile 连接泄漏）等升级类 bug 反复出现——**根因是单文件 SQLite 架构与"边跑边升级"的使用方式不匹配**。

- **#110374 是社区情绪最强的条目**（21 👍，Top 30 中最高）。用户对"升级 SDK 后功能静默消失、且仅 debug 日志可见"的模式明显不满，且已有两个重复 Issue（#112866）与两个待合并 fix PR（#144582、#143027），属于"修得动但还没修完"的状态。

- **#122609 值得注意**：由 bot 自动创建、已积累 28 条评论仍未关闭，说明 Skills 索引重建的定时任务（cron 6/18 UTC）存在持续性偏差（28.1h vs 26h 上限）。这类自维护告警长期挂起会稀释 Issue 列表的信噪比。

---

## 5. Bug 与稳定性

按严重程度排序（P 级来自标签，括号内为是否存在 fix PR）：

### 🔴 阻断级

**1. [#164122](https://github.com/NousResearch/hermes-agent/issues/164122) — llama.cpp 自定义 provider 无条件发送 `reasoning_effort`（标注 P2，报告者请求 P1）**
Qwen4-35B-A3B 等模板拒绝默认 `"medium"`，导致**开箱即用的每一个请求都失败**；且配置与桌面菜单均无 per-model 推理档位。属于本地模型路径的完全阻断。（无 fix PR）

**2. [#81793](https://github.com/NousResearch/hermes-agent/issues/81793) — MCP Client 不保留 `Mcp-Session-Id`**
initialize 后所有 `tools/list`、`tools/call` 均返回 400 / -32603。对依赖远程 MCP 的用户是 100% 失败。已挂起约 120 天。（无 fix PR，但与今日合并的 #164775 同域，建议一并处理）

**3. [#86027](https://github.com/NousResearch/hermes-agent/issues/86027) — 旧版 `messages_fts_trigram` 在 SQLite 3.53.4 下被判 malformed**
v0.18.2 → v0.20.1 升级路径直接卡死，同一 `state.db` 仅因 SQLite 版本不同表现不同。升级阻断 + `cause/upstream`。（无 fix PR）

### 🟠 高影响

**4. [#110374](https://github.com/NousResearch/hermes-agent/issues/110374) / [#112866](https://github.com/NousResearch/hermes-agent/issues/112866) — Slack 状态指示器失效**
`agents.sessions.setStatus` 只接受 `active/processing/suspended/closed`，适配器却传自由文本，返回 `invalid_arguments` 后被 debug 级日志吞掉。**已有 fix PR**：[#144582](https://github.com/NousResearch/hermes-agent/pull/144582)（同时修 flat mode）、[#143027](https://github.com/NousResearch/hermes-agent/pull/143027)。两条 PR 均自 10 月下旬悬置，建议尽快二选一合并。

**5. [#87697](https://github.com/NousResearch/hermes-agent/issues/87697) — Ollama 本地流在 ~1.5s 被客户端取消**
触发 `<unused49>` token 循环，本地推理基本不可用。（无 fix PR）

**6. [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) — Linux AMD APU iGPU 预算按全系统 RAM 计算（1.87x 高估）**
Vulkan 探测结果被 discrete-only 类型门丢弃，加载时 `ErrorDeviceLost`。（无 fix PR）

**7. [#144503](https://github.com/NousResearch/hermes-agent/issues/144503) — 主机休眠导致 turn lease 过期并硬中断**
租约按 wall clock 计时，笔记本休眠 >~298s 后唤醒即报 "stayed locked through its lifetime"。（无 fix PR）

### 🟡 中等 / 体验类

- [#97321](https://github.com/NousResearch/hermes-agent/issues/97321) — 压缩摘要行在同一周期被插入两次（preflight 与 tool-loop 尾部竞态）
- [#45535](https://github.com/NousResearch/hermes-agent/issues/45535) — 中断污染压缩状态，导致**双倍压缩成本**
- [#86512](https://github.com/NousResearch/hermes-agent/issues/86512) — `session_search` 跨 profile 读取泄漏 SQLite 连接，profile 连接数永久膨胀
- [#149560](https://github.com/NousResearch/hermes-agent/issues/149560) — Desktop 把上一轮回复重复渲染到新回复下方（仅显示层，`state.db` 无重复）
- [#148318](https://github.com/NousResearch/hermes-agent/issues/148318) — 点击会话替换 main 标签页而非在聚焦标签打开
- [#152798](https://github.com/NousResearch/hermes-agent/issues/152798) — 未固定会话被其他客户端重新固定，本地陈旧 pin 列表被推送到服务端
- [#85117](https://github.com/NousResearch/hermes-agent/issues/85117) / [#126362](https://github.com/NousResearch/hermes-agent/issues/126362) — systemd 检测误报（`--user` scope 无条件查询、drop-in 中的 `RestartPreventExitStatus` 不被识别）
- [#91144](https://github.com/NousResearch/hermes-agent/issues/91144) — `hermes doctor` 对聚合型 provider 的 vendor-prefix 误报
- [#99284](https://github.com/NousResearch/hermes-agent/issues/99284) — `hermes kanban assign` 不校验 assignee，拼错即产生永久不可领取的卡片
- [#100282](https://github.com/NousResearch/hermes-agent/issues/100282) — 手动 `hermes cron run` 被"监控输出未变化"抑制，无法用于调试
- [#72269](https://github.com/NousResearch/hermes-agent/issues/72269) — 自我改进 review 会把未解决的失败写成"已验证"的技能（**知识污染风险**）
- [#120263](https://github.com/NousResearch/hermes-agent/issues/120263) — Azure Foundry `gpt-6-luna` 在 function tools + reasoning 下要求 Responses API

**稳定性小结**：今日 Top 30 中仅 2 条有明确 fix PR（Slack 双 PR）。**"有诊断、无修复"的比例偏高**，尤其本地模型（#87697 / #158941 / #164122）与升级路径（#86027 / #23717）两条线，反映维护资源当前倾斜于桌面端与 MCP。

---

## 6. 功能请求与路线图信号

| 需求 | 条目 | 落地可能性 | 判断依据 |
|---|---|---|---|
| 可插拔 SessionDB（PG/MySQL） | [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | 中期（非下个小版本） | 29 评论 + 11 👍 + `needs-decision`，但涉及 schema 与并发模型，且打上 `sweeper:risk-session-state` / `risk-compatibility` 双风险标签 |
| 跨 profile 共享 MCP OAuth 授权 | [#89830](https://github.com/NousResearch/hermes-agent/pull/89830) | **较高** | PR 已成型（opt-in、精确身份匹配），仅缺 review；同类"存量 PR 待合并"是当前主要瓶颈 |
| 插件凭据统一走 `secret_scope` | [#137924](https://github.com/NousResearch/hermes-agent/issues/137924) | 高 | 属 catalog rule 11 合规项，已有明确规范约束，只差实现 |
| `inject_message(origin=...)` 支持开启新会话 | [#148065](https://github.com/NousResearch/hermes-agent/issues/148065) | 中 | 是 #145171 会话权威切换后的直接缺口（"插件只能续聊、不能开聊"） |
| 插件目录新增条目 | [#162075](https://github.com/NousResearch/hermes-agent/pull/162075)、[#163243](https://github.com/NousResearch/hermes-agent/pull/163243) | **高（低风险快车道）** | 纯 YAML 目录新增，仓库所有者自提交，符合既有布局 |
| 桌面端交互修正 | [#164809](https://github.com/NousResearch/hermes-agent/pull/164809)、[#164808](https://github.com/NousResearch/hermes-agent/pull/164808)、[#164795](https://github.com/NousResearch/hermes-agent/pull/164795)、[#164800](https://github.com/NousResearch/hermes-agent/pull/164800) | **很高（近期合入）** | 核心维护者 @teknium1 当日提交，均带 `ci-reviewed`；含 Stop 语义收敛、危险操作二次确认、群聊成员增删、clarify 卡片 "Other" 转主输入框 |

**路线图信号解读：**

1. **Portal 重设计是当前最高优先级的产品线**。HADESK-435/436/440 连续三日成串合入，且维护者亲自补交互细节（确认弹窗、停止语义、成员管理），说明桌面端正在为一次较大的体验发布做收尾。
2. **"会话权威"迁移已实质完成**（#145171 关闭），后续需求将从"统一入口"转向"统一入口后的能力补齐"（如 #148065）。
3. **可观测性在补课**：[#164815](https://github.com/NousResearch/hermes-agent/pull/164815) 在同意门控下新增登录、首个结果、首次技能/例程、更新等埋点，说明团队开始系统化度量首次体验转化。
4. **性能治理进入细节层**：[#164611](https://github.com/NousResearch/hermes-agent/pull/164611) 把 sessions/projects 变更通知按 profile + chat 收敛（从"15 次全量 RPC"降到"0 次树重建"），[#164822](https://github.com/NousResearch/hermes-agent/pull/164822) 优化压缩会话的 lineage 分页读取。两者都指向同一瓶颈：**大会话/多 profile 下的网关开销**。

---

## 7. 用户反馈摘要

**痛点一：升级即破坏，"静默失败"最伤信任**
Slack 状态在 SDK 升级后消失且只写 debug 日志（#110374，21 👍 为全场最高）；`hermes update` 打印虚假 systemd 修复警告（#126362）；`hermes doctor` 对 `commandcode` 误报 vendor-prefix（#91144）。用户能接受功能缺失，但难以接受**"看起来正常、实际已坏"**。有用户明确写道 "status failures are debug-logged by design"，语气是无奈的而非愤怒的——这类反馈最容易被忽视，也最容易累积成流失。

**痛点二：本地/自托管模型是被反复踩到的坑**
三个独立 Issue 指向同一体验断层：Ollama 流出 1.5s 被取消（#87697）、AMD APU 显存预算高估 1.87 倍导致 `ErrorDeviceLost`（#158941）、llama.cpp 模板拒绝默认 `reasoning_effort` 使每个请求开箱即挂（#164122，用户自评"urgent (P1)"却无权限打标签）。**共同模式是"现代推理参数被无条件套用到不支持它的后端"**，建议做一次统一的 provider 能力协商层。

**痛点三：多客户端 / 多实例的一致性**
Desktop 的 pin 状态在不同客户端间互相覆盖（#152798）、点击会话替换错标签（#148318）、上一轮回复重复渲染（#149560）。用户描述场景很具体："服务端与三个 Desktop 应用来自同一 checkout，浏览器客户端算第四个，单 profile"——**典型的重度多端用户**，正是最该被留住的人群。

**痛点四：成本敏感度上升**
#45535 指出用户中途打断会污染 `last_prompt_tokens` 与 `_ineffective_compression_count`，导致后续要么跳过必要压缩、要么重复压缩，**直接翻倍计费**。这是少数把"用户体验"翻译成"账单金额"的 Issue，商业影响高于技术影响。

**满意度侧写**：正面信号主要来自维护者的高频响应——当日多条 `ci-reviewed` 桌面修复由核心成员提交，且 PR 描述写得极为用户化（"Pressing Stop now does one thing everywhere"），说明团队在用产品语言而非工程语言沟通，这在开源项目中是加分项。

---

## 8. 待处理积压

以下条目**均超过 90 天未闭环**，且今日仍有更新（即仍在被讨论/被复现），建议维护者排定优先级或明确"wontfix"：

| 条目 | 创建 | 挂起时长 | 阻塞原因 / 建议动作 |
|---|---|---|---|
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) 可插拔 SessionDB | 2026-05-11 | ~209 天 | `needs-decision`。建议先给出"接受/拒绝/推迟到 vX"的明确结论，否则 11 位点赞者会持续追问 |
| [#45535](https://github.com/NousResearch/hermes-agent/issues/45535) 压缩放大导致双倍成本 | 2026-06-13 | ~176 天 | 与 #143379 RFC、#97321 同源，建议合并为一个"压缩子系统"专项 |
| [#72269](https://github.com/NousResearch/hermes-agent/issues/72269) 自我改进写入未验证技能 | 2026-07-26 | ~133 天 | **知识污染类缺陷**，风险高于其 P2 标签，建议提级 |
| [#81793](https://github.com/NousResearch/hermes-agent/issues/81793) MCP Session-Id 丢失 | 2026-08-08 | ~120 天 | 100% 失败率；今日已合并两条 MCP 传输修复，正是顺手处理的最佳时机 |
| [#85117](https://github.com/NousResearch/hermes-agent/issues/85117) systemd `--user` 无条件查询 | 2026-08-13 | ~115 天 | 与 #126362 同族，可一次性收敛 |
| [#86027](https://github.com/NousResearch/hermes-agent/issues/86027) FTS trigram 升级损坏 | 2026-08-14 | ~114 天 | 升级阻断 + `cause/upstream`，至少应补迁移文档或预检 |
| [#86512](https://github.com/NousResearch/hermes-agent/issues/86512) 跨 profile 连接泄漏 | 2026-08-14 | ~114 天 | 资源泄漏，长时间运行必然暴露 |
| [#87697](https://github.com/NousResearch/hermes-agent/issues/87697) Ollama 流被取消 | 2026-08-16 | ~112 天 | 与 #158941、#164122 组成"本地模型三连"，建议合并跟踪 |
| [#88698](https://github.com/NousResearch/hermes-agent/issues/88698) MCP 双时代协议一致性 | 2026-08-17 | ~111 天 | `needs-decision`，涉及 MCP 2.0 / 1.x 兼容承诺 |
| [#89830](https://github.com/NousResearch/hermes-agent/pull/89830) MCP OAuth 跨 profile 共享 | 2026-08-19 | ~109 天 | **PR 已成型待 review**，属"低成本高感知"改动 |
| [#144582](https://github.com/NousResearch/hermes-agent/pull/144582) / [#143027](https://github.com/NousResearch/hermes-agent/pull/143027) Slack 状态修复 | 2026-10-22 / 10-25 | ~42–45 天 | 两条重复方案并存，需裁决；对应 Issue 有 21 👍 |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) 文档链基底 RFC | 2026-10-23 | ~44 天 | 134 评论、0 👍——讨论极热但无共识信号，建议收敛为 ADR 或拆分为多个可执行子任务 |

**流程层面的两点观察：**

1. **重复方案未裁决**：Slack 状态同时存在 #144582 与 #143027 两条 fix PR，MCP 重连同时存在 #103213（已关）与 #164775（已关）两条路径。建议建立"同一 Issue 只保留一条活跃 PR"的规则，降低 reviewer 负担。
2. **机器人 Issue 拉低信噪比**：#122609（Skills 索引探针，28 评论）与 #163973（canary 红灯，9 评论）都是自动创建、原地重写、长期不关的类型。它们确实反映真实问题，但应转入独立看板而非与人类 Issue 混排。

---

### 一句话总结

**代码交付节奏健康、桌面端产品化明显加速；但 Issue 关闭率（8.2%）与 PR 合并率（47.8%）之间的剪刀差正在扩大，且"本地模型支持"与"升级兼容性"两条老旧战线合计沉淀了 9 个 90 天以上的未闭环条目——建议在下一个版本窗口前安排一次专项清理，否则 canary 红灯（#163973）叠加积压会同时拖慢发布与社区信心。**

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报 · 2026-12-06

> 数据窗口：2026-12-05 ~ 2026-12-06 ｜ 数据来源：GitHub `AstrBotDevs/AstrBot`

---

## 1. 今日速览

今日项目维持高频迭代节奏：**32 条 PR 更新**（合并/关闭 11 条、待合并 21 条），**16 条 Issue 更新**（新开/活跃 12 条、关闭 4 条），无新版本发布。合并侧以稳定性修复为主——Docker 容器僵尸进程、Gemini 工具 Schema 转换、QQ 官方 @everyone、插件依赖安装等问题集中落地，显示维护者正系统性清理“平台适配器 + 部署形态”两类长尾问题。新开侧则集中在 **Agent 工具调用循环、Provider 请求体格式、平台适配边缘场景** 三个方向，其中 #11674 同日即出现对应修复 PR #11675，响应速度值得肯定。整体健康度评估：**PR 流动性良好（合并/关闭率约 34%），Issue 关闭率 25%，积压压力集中在少数长期未决的核心 Bug 上**。

---

## 2. 版本发布

今日无新版本发布（0 个 Release）。上一次版本仍为 `v4.30.3`（据 #11655 描述）。下一版本预计将围绕 4.30.x 的稳定性修复累积发布，详见第 3 节。

---

## 3. 项目进展（今日合并/关闭的重要 PR）

| PR | 标题 | 类型 | 关联 | 影响 |
|---|---|---|---|---|
| [#11671](https://github.com/AstrBotDevs/AstrBot/pull/11671) | fix(docker): use tini as container init to reap zombie processes | 部署稳定性 | Fixes #11635 | 官方 Dockerfile 引入 `tini` 作为 PID1，根治容器内僵尸进程累积导致 `Cannot fork` 的严重问题 |
| [#11030](https://github.com/AstrBotDevs/AstrBot/pull/11030) | fix(agent): keep object type and properties when Gemini schema has anyOf | Agent 兼容性 | Fixes #11029 | 修复 `ToolSet.google_schema()` 在 `anyOf` 对象节点上丢失 `type`/`properties`、导致 Gemini/Vertex 400 报错 |
| [#11387](https://github.com/AstrBotDevs/AstrBot/pull/11387) | fix(qqofficial): support @everyone mentions | 平台适配 | Close #11383 | QQ 官方机器人 `At(qq="all")` 不再被静默丢弃，群内 `@全体成员` 恢复 |
| [#11554](https://github.com/AstrBotDevs/AstrBot/pull/11554) | fix: install missing plugin requirements before import | 插件生态 | — | 解决懒加载/捕获 ImportError 的插件在容器重建后依赖缺失问题，提升插件部署鲁棒性 |
| [#11648](https://github.com/AstrBotDevs/AstrBot/pull/11648) | ci: report the 25 slowest pytest durations | 工程效能 | Refs #11446 | CI 日志输出最慢 25 个测试耗时，为测试优化 RFC 提供数据基础 |
| [#11667](https://github.com/AstrBotDevs/AstrBot/pull/11667) | docs: align agent instructions and dedupe contributing guide | 文档治理 | — | 精简 AGENTS.md（140→78 行），修正 copilot-instructions 中过时事实，贡献指南去重 |

**进展评估**：今日合并项偏向“止血”而非“拓新”。其中 #11671 与 #11030 分别对应容器稳定性与多模型兼容性两条高优先级故障线，属于实质性质量增益；#11554 与 #11648 则分别从运行时依赖与 CI 可观测性两侧补强工程基建。**项目整体向前推进约 1 个“稳定性小版本”的量级**，但尚无面向用户的显性新功能落地。

---

## 4. 社区热点

| 条目 | 标题 | 评论 | 👍 | 状态 |
|---|---|---|---|---|
| [#4907](https://github.com/AstrBotDevs/AstrBot/issues/4907) | 短回复反复调用 `send_message_to_user` 导致重复回答 | **9** | 0 | OPEN（2026-02-06 创建） |
| [#11151](https://github.com/AstrBotDevs/AstrBot/issues/11151) | subagent 使用 DeepSeek-V4.1 出现 DSML 融毁 | **6** | 0 | OPEN |
| [#11635](https://github.com/AstrBotDevs/AstrBot/issues/11635) | 容器 PID1 未加 init，僵尸进程耗尽 PID 配额 | 3 | 0 | CLOSED（已由 #11671 修复） |
| [#11661](https://github.com/AstrBotDevs/AstrBot/issues/11661) | 统一各界面 Markdown 渲染格式 | 1 | **3** | OPEN（已有 PR #11665） |
| [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) | RFC：精简/调整/优化仓库测试计划 | 1 | **1** | OPEN，`open-for-contribution` |

**诉求分析**：

- **#4907 是全社区最持久的痛点**——创建至今近 10 个月、9 条评论仍未关闭，核心 Agent 工具循环在“短回复 + 切换模型”场景下反复触发 `send_message_to_user`。这类问题直接影响基础对话体验，且随模型切换行为不稳定，维护者应优先给出根因结论或 Workaround。
- **#11151 反映“第三方模型 + subagent”组合的兼容性风险**：DeepSeek-V4.1 返回 DSML 标记导致工具调用失效，说明 subagent 链路对非 OpenAI 官方 Provider 的流式解析仍不够健壮。
- **#11661 获得 3 个 👍**，用户对 WebUI 各界面 Markdown 表现不一致（`<details>` 渲染差异、HTML 注释外泄）的容忍度已到临界点，PR #11665 已提交统一方案，预计较易进入下一版本。
- **#11446 的 RFC 数值化程度高**（3199 个测试函数、267 个文件、66.49% async），并获得 `open-for-contribution` 标签，说明维护者希望借助社区力量解决 CI 时长问题。

---

## 5. Bug 与稳定性

按严重程度排序（P0 阻塞基础体验 → P2 边缘场景）：

| 严重度 | Issue | 问题 | 是否有 Fix PR | 备注 |
|---|---|---|---|---|
| **P0** | [#4907](https://github.com/AstrBotDevs/AstrBot/issues/4907) | 短回复场景下 `send_message_to_user` 工具循环，重复回答 | ❌ 未见 | 核心对话链路，9 条评论，创建近 10 个月 |
| **P1** | [#11151](https://github.com/AstrBotDevs/AstrBot/issues/11151) | subagent + DeepSeek-V4.1 返回 DSML，工具调用失败 | ❌ 未见 | 影响多模型生态与 subagent 场景 |
| **P1** | [#11674](https://github.com/AstrBotDevs/AstrBot/issues/11674) | assistant `content` 用 text-parts 数组时模型读不到自己历史回复 | ✅ [#11675](https://github.com/AstrBotDevs/AstrBot/pull/11675)（同日提交） | 中转站/OpenAI 兼容路径，影响多轮上下文连续性 |
| **P2** | [#11655](https://github.com/AstrBotDevs/AstrBot/issues/11655) | `openai_whisper_api` 忽略 proxy、timeout 无默认、空 `api_base` 不回退 | ❌ 未见 | STT 连接超时，0 条评论 |
| **P2** | [#11657](https://github.com/AstrBotDevs/AstrBot/issues/11657) | `empty_mention` 等待期间只发引用语音被静默丢弃 | ❌ 未见 | STT 成功但 `message_str` 为空，0 条评论 |
| **P2** | [#11650](https://github.com/AstrBotDevs/AstrBot/issues/11650) | weixin_oc 扫码报版本过低，改请求头后卡「等待扫码确认」 | ❌ 未见 | 仅 weixin_oc 平台，2 条评论 |
| **P2** | [#11668](https://github.com/AstrBotDevs/AstrBot/issues/11668) | 未来任务投递地点 UI 标注“可选”但执行时强制必填 | ❌ 未见 | 行为与文案不一致，4.29 与 4.30 行为回归 |
| ✅ 已修 | [#11635](https://github.com/AstrBotDevs/AstrBot/issues/11635) | 容器 PID1 僵尸进程耗尽 PID | ✅ [#11671](https://github.com/AstrBotDevs/AstrBot/pull/11671) 已关闭 | 高严重度，已闭环 |
| ✅ 已修 | [#11029](https://github.com/AstrBotDevs/AstrBot/issues/11029) | Gemini Schema `anyOf` 丢失 type/properties | ✅ [#11030](https://github.com/AstrBotDevs/AstrBot/pull/11030) 已关闭 | 高严重度，已闭环 |
| ✅ 已修 | [#10937](https://github.com/AstrBotDevs/AstrBot/issues/10937) | QQ 官方单独 @ 无法进入等待 | — | 已关闭 |

> **稳定性信号**：今日新报的 7 个 P0~P2 Bug 中，仅 #11674 有同日 Fix PR，其余 6 个仍在等待响应，其中 #11655、#11657、#11668 均为 **0 条评论**，存在被新 Issue 淹没的风险。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 现有 PR | 纳入下一版本概率 | 判断依据 |
|---|---|---|---|---|
| 统一 WebUI Markdown 渲染（GFM） | [#11661](https://github.com/AstrBotDevs/AstrBot/issues/11661) | [#11665](https://github.com/AstrBotDevs/AstrBot/pull/11665) | **高** | 已有完整 PR、3 👍、纯前端改动、风险低 |
| Dashboard ESLint 9 配置与 CI 门禁 | [#11669](https://github.com/AstrBotDevs/AstrBot/issues/11669) | [#11679](https://github.com/AstrBotDevs/AstrBot/pull/11679) | **高** | 同日提交配套 PR，属工程基建、无运行时影响 |
| 火山引擎 Seed TTS 3.0 Provider | [#11595](https://github.com/AstrBotDevs/AstrBot/issues/11595) | [#11596](https://github.com/AstrBotDevs/AstrBot/pull/11596)（提及） | **中高** | 新 Provider、保留 V1 兼容、有明确实现路径 |
| 插件模板条目独立还原 | — | [#11607](https://github.com/AstrBotDevs/AstrBot/pull/11607) | **中高** | Closes #11534，Dashboard 交互优化 |
| 跨会话发送（列会话 + 标管理员） | [#11603](https://github.com/AstrBotDevs/AstrBot/issues/11603) | ❌ 未见 | **中** | 涉及权限模型，需先明确管理员判定，0 评论 |
| 群聊图片 Caption 决策模型（CSAM 过滤） | — | [#11245](https://github.com/AstrBotDevs/AstrBot/pull/11245) | **中** | 已有 PR 但涉及合规风控，需安全评审 |
| ChatUI 工具审批 + 会话级权限模式 | — | [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) | **中** | 功能完整但改动面大，依赖链已清理 |
| 测试计划精简 RFC | [#11446](https://github.com/AstrBotDevs/AstrBot/issues/11446) | 部分（#11648 已合并） | **中** | 长期工程议题，已有配套可观测性改进 |

> **路线图信号**：下一版本很可能以 **Dashboard 质量基建 + WebUI 一致性 + 新 TTS Provider** 为三条主线，Agent 运行时层面的 subagent/工具审批则在更晚的 minor 版本中兑现。

---

## 7. 用户反馈摘要

**核心痛点（按提及频次与严重度）**

1. **Agent 工具循环与上下文感知失效**：#4907（重复回答）+ #11674（读不到自己历史回复）两件事合起来看，用户对“机器人记忆/上下文连续性”的信任正在被侵蚀——#11674 用户甚至自建对照实验（字符串 vs text-parts 数组）定位到请求体格式，说明一线用户排查能力很强，但需要更快的官方确认。
2. **多模型/多平台兼容碎片化**：#11151（DeepSeek-V4.1 DSML）、#11650（weixin_oc 版本头）、#11677/#11676（Line/KOOK 适配细节）表明生态扩张速度快于适配器打磨速度。
3. **部署形态差异带来的隐性故障**：#11635 的僵尸进程问题在“容器 running、消息可收发”的假象下极难定位，用户明确说明“草稿由 AI 协助整理但实测复现”，体现社区对可复现报告的重视。
4. **UI 与后端契约不一致**：#11668 “投递地点可选”但执行必填，属于典型的 UX 回归，用户对比 4.29 与 4.30 行为差异，提示版本升级需做好 breaking-change 沟通。

**满意侧信号**
- 同日提交 Fix PR（#11674 → #11675）、当日响应并关闭（#11635 → #11671）体现了维护者对高严重度问题的响应效率。
- 用户自发提交带对照实验、带日志、带复现步骤的高质量 Issue（#11674、#11655、#11657）比例上升，社区协作成熟度良好。

**不满意侧信号**
- 多个新 Issue（#11655、#11657、#11668、#11603、#11595）**0 条评论**，用户可能在等待首次响应。
- #4907 长期悬挂，是当前最可能引发“维护节奏质疑”的单一 Issue。

---

## 8. 待处理积压（建议维护者关注）

| 类型 | 条目 | 创建时间 | 滞留时长 | 关注理由 |
|---|---|---|---|---|
| 🔴 Issue | [#4907](https://github.com/AstrBotDevs/AstrBot/issues/4907) | 2026-02-06 | **~10 个月** | 核心对话 Bug，9 评论仍未闭环，建议给出里程碑或明确 Workaround |
| 🟠 Issue | [#11151](https://github.com/AstrBotDevs/AstrBot/issues/11151) | 2026-11-15 | ~3 周 | subagent + 第三方模型兼容性，影响面扩散中 |
| 🟠 PR | [#10842](https://github.com/AstrBotDevs/AstrBot/pull/10842) | 2026-10-28 | **~5.5 周** | QQ 官方引用回复误判，长时间待合并，建议 review 或标注阻塞原因 |
| 🟠 PR | [#11245](https://github.com/AstrBotDevs/AstrBot/pull/11245) | 2026-11-18 | ~2.5 周 | 涉及 CSAM 过滤的合规敏感改动，需安全评审排期 |
| 🟠 PR | [#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) | 2026-11-20 | ~2.3 周 | ChatUI 工具审批大 PR，依赖已清理，建议分批 review |
| 🟡 PR | [#11303](https://github.com/AstrBotDevs/AstrBot/pull/11303) | 2026-11-21 | ~2.1 周 | OpenAI 工具回退/上下文核算/音频输入综合修复，23 文件 +641/−25，review 成本高 |
| 🟡 PR | [#11550](https://github.com/AstrBotDevs/AstrBot/pull/11550) | 2026-12-01 | ~5 天 | 消息入口限流，属稳定性基建，建议优先 review |
| 🟡 Issue | [#11603](https://github.com/AstrBotDevs/AstrBot/issues/11603) | 2026-12-02 | ~4 天 | 跨会话发送权限模型，**0 评论**，需求明确但缺官方表态 |
| 🟡 Issue | [#11655](https://github.com/AstrBotDevs/AstrBot/issues/11655) / [#11657](https://github.com/AstrBotDevs/AstrBot/issues/11657) | 2026-12-04 | ~2 天 | 同一作者连续提交的高质量 STT Bug 报告，**均 0 评论**，建议合并答复 |

---

### 今日结论

AstrBot 处于**高频修复、基建补强**的稳定迭代期，而非功能爆发期。合并侧当日闭环了两个高严重度问题（Docker 僵尸进程、Gemini Schema），PR 吞吐健康；但新报 Bug 中出现 3 个零评论条目，且 #4907 持续 10 个月未解，是当前项目健康度上最值得警惕的两个信号。建议维护者在下个工作日**优先回应 #11655/#11657/#11668 与 #4907**，并在 #11661、#11669 两条低风险 PR 上快速合入，以维持社区正反馈节奏。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目动态日报
**日期：2026-12-06** ｜ 仓库：github.com/deepseek-ai/deepseek-harness ｜ 数据口径：过去 24 小时（2026-12-05 → 2026-12-06）

> 说明：该仓库未启用 GitHub Issues / Pull Requests，代码变更统一经 Releases 落地。本日报中的"合并"指 Release changelog 中记录的上线条目，社区动态以 GitHub Discussions 为素材。

---

## 1. 今日速览

- **发版节奏稳定**：发布 `dsh-v0.2.3-alpha.4`，一次性落地 **26 项变更**（2 项实验性新功能、12 项体验优化、12 项问题修复），是 alpha 线上一次体量可观的功能性迭代。
- **社区活跃度处于高位**：过去 24 小时 Discussions 更新 **103 条**，热门帖覆盖崩溃/OOM、性能卡顿、插件生态、模型能力扩展等多个方向，讨论深度（单帖最高 21 条评论）显著高于日常水平。
- **主线方向清晰**：本版新增的 **Environment 插件（SSH 远端沙箱）** 与社区长期热帖的 **WSL 环境插件**（#11251/#8644）方向高度吻合；**IM 适配器矩阵**（QQ / Telegram / 飞书 Lark）继续扩张。
- **风险点仍在稳定性**：评论数最高的三条帖子（#12708、#14019、#11300）全部指向 **OOM 与启动崩溃**，其中 #12708 的"超大会话 → OOM → 自动重开 → 死循环"是当前最具破坏性的用户场景，本版仅有间接缓解，未见针对性修复。
- **整体健康度评估：良好偏积极**。功能迭代与社区反馈形成闭环（性能类反馈在本版有明确响应），但崩溃类积压需提升优先级。

---

## 2. 版本发布

### `dsh-v0.2.3-alpha.4`（预发布 / alpha 通道）

#### 2.1 新增功能（2 项，均为实验性）

| 功能 | 说明 | 贡献者 |
|---|---|---|
| **Environment 插件（实验性）** | 通过 SSH 让工具（文件读写、搜索、Shell、程序化调用）在**远端主机**上遵循沙箱策略运行，为远程开发场景提供原生支持 | @turtle2099, @turtle1999 |
| **会话续跑插件（实验性）** | 重启后可**自动或显式确认**被中断、仍需继续的会话，降低长任务中断后的恢复成本 | @turtle2099, @CreatixChu, @LegGasai, @imccyu, @tianyicui |

#### 2.2 体验优化（12 项，摘要）

- **会话管理**：工作区菜单新增「归档所有会话」，可批量归档未归档会话（@std4453）。
- **性能**：改善会话量大、重试记录多、历史图片多场景下的**启动与会话加载速度**，以及插件页加载速度（@turtle2099, @imccyu）；改善切换右侧栏标签、开合会话面板、调整输入区时的交互响应（@imccyu）；降低桌面端 Office 原生预览的纹理同步开销（@yudshj）；提升 LiveShare 读者打开分享的速度（@mektpoy）。
- **IM 能力扩展**：QQ 适配器支持合并转发与附件解析、改进媒体消息发送与拒发提示（@std-microblock）；**新增 Telegram 适配器**，支持机器人与用户账号收发文本/富文本/媒体并支持流式回复（@std-microblock）；新增机器人管理，可扫码创建或绑定飞书 / Lark、QQ 机器人（@shigma）。
- **交互与展示**：PTC 工具行统一布局、折叠程序调用在标题行概括子调用活动与次数（@Tuyixiang）；回复中的目录 Markdown 链接可在侧栏打开目录（@shigma）；会话面板收起时以图标/名称/数量在胶囊处显示进行中的工作（@Tuyixiang）；模型选择器不再为 DeepSeek 账号与 API 列出 Off 推理等级（@LegGasai）；优化 Forge 文件增删与评审页状态栏视觉布局（@LegGasai）。

#### 2.3 问题修复（12 项，摘要）

- **请求健壮性**：DeepSeek Messages 收到无效工具参数时，由"直接结束回合"改为"重试请求"（@turtle2099, @LegGasai）。
- **渲染正确性**：修复 `$` 金额被误排为公式、未闭合 `$$` 导致后续正文异常（@Tuyixiang）；修复 Web 提问卡片提交带「推荐」标记选项时把推荐后缀写入答案（@tur）。
- **网络与连接**：修复 Web 客户端弱网断线后长期停在重连状态（@turtle2099, @imccyu）。
- **错误诊断**：修复遗漏嵌套错误堆栈，并明确标记无堆栈错误（@turtle2099）。
- **PTC 运行时**：修复未处理异步异常导致进程退出、保留变量丢失（@kermanx）；恢复或派生会话、PTC 持久程序环境失效时，先重建变量与对象句柄再继续执行（@kermanx）。
- **输入法 / 移动端**：修复移动端侧栏终端中部分中文输入法提交的空格与标点未送达终端（@turtle2099, @LegGasai, @mektpoy）。
- **UI 缺陷**：修复窄屏下侧栏抽屉打开后插件浮层被抽屉边缘截断（@yudshj）；修复插件安装详情展开后「立即启用」按钮被挤出可视区（@turtle2099）。
- **数据一致性**：修复导入对话续聊后，轨迹页与时间条把续聊轮次排在早先轮次之前（@LegGasai）。

#### 2.4 破坏性变更 / 迁移注意事项

- **无显式破坏性变更声明**。本次为 alpha 预发布，变更以增量为主。
- **迁移建议**：
  1. **实验性插件需显式启用**：Environment 插件与会话续跑插件均为实验性能力，生产工作流建议先在隔离 profile 验证；SSH 远端沙箱涉及凭据与主机信任配置，需确认沙箱策略边界。
  2. **Telegram 适配器为新增能力**：使用用户账号（非 bot）收发消息存在平台合规限制，企业环境应优先使用机器人账号。
  3. **模型选择器变更**：依赖 "Off 推理等级" 作为默认选项的自动化配置需重新校验。
  4. **会话续跑插件**：自动续跑可能与 #12708 描述的"崩溃后自动重开同一会话"形成叠加效应，建议在超大历史会话上关闭自动续跑。

---

## 3. 项目进展

本次 `v0.2.3-alpha.4` 共合并上线 **26 项变更**（2 新功能 + 12 优化 + 12 修复），推进方向可归为四条主线：

| 主线 | 本版推进内容 | 推进程度 |
|---|---|---|
| **远程与沙箱执行** | Environment 插件（实验性）支持 SSH 远端工具调用并遵循沙箱策略 | ⭐⭐⭐⭐ 打开新能力面，补齐"本地 IDE 之外"的执行场景 |
| **会话生命周期治理** | 会话续跑插件、归档所有会话、启动/加载性能优化、轨迹排序修复 | ⭐⭐⭐⭐ 直接回应当前社区最高频的会话膨胀与大数量会话痛点 |
| **IM 接入矩阵** | QQ（合并转发/附件）、Telegram（流式回复）、飞书/Lark 扫码机器人管理 | ⭐⭐⭐⭐ 一次性补齐三平台，IM 侧能力接近完整 |
| **稳定性与正确性** | 工具参数重试、弱网重连、PTC 异步异常与句柄重建、公式误排、输入法空格 | ⭐⭐⭐ 修复面广，但多为单点问题，未见系统性根因改造 |

**整体判断**：项目仍处于 **功能扩张期**，alpha 迭代频率高、单版承载量大。值得肯定的是，本版对社区反馈的响应链路清晰——#11145（1,100+ 会话卡顿）所指向的渲染与加载开销，在本版"启动与会话加载速度"和"归档所有会话"两项中得到了直接对症的处理。

---

## 4. 社区热点

过去 24 小时 Discussions 更新 103 条，以下为评论数 Top 15 的结构化解读。

### Top 5 热点

**① #12708 [General] 超大会话导致整体崩溃（21 评论）— 今日最热**
作者 @skyformat99 ｜ 创建 2026-11-09 ｜ 更新 2026-12-06
https://github.com/deepseek-ai/deepseek-harness/discussions/12708
- **核心事实**：约 3 个月的长期项目会话解压后约 **1GB**（已解码 308MB / 8.3 万行，assistant 消息占 176MB）。桌面版启动自动恢复该会话后，一旦提问，host 子进程（Node，堆上限约 4GB）在组装上下文时直接 OOM；崩溃后恢复助手又自动重开同一会话，形成**死循环**。
- **诉求本质**：缺少**会话体积保护机制**与**崩溃后的负反馈抑制**——"最近使用"排序在崩溃场景下反而放大了故障。

**② #11251 [Show Your Plugins!] dsh-plugin-wsl-env（10 评论）**
作者 @Big-Dao ｜ 创建 2026-10-28
https://github.com/deepseek-ai/deepseek-harness/discussions/11251
- 通过三个 seam provider（`ctx.shell` / `ctx.fs` 等）把模型的 bash/read/write/edit/glob/grep 重定向到 WSL 发行版内，由内核级沙箱兜底，并提供六发行版兼容矩阵。与本次官方 **Environment 插件**形成"社区先行、官方收敛"的典型信号。

**③ #14019 [Q&A] dsh-desktop 0.2.2-rc.5 Windows 启动崩溃（8 评论）**
作者 @fengxiforcy ｜ 创建 2026-11-21
https://github.com/deepseek-ai/deepseek-harness/discussions/14019
- 内部 fetch 抛出未捕获 `ECONNRESET` 导致启动崩溃；**退出后残留进程**使问题反复出现。环境为 Windows 11 + 非 ASCII（中文）用户名，提示路径编码可能参与触发。

**④ #8644 [Show Your Plugins!] dsh-plugin-wsl-env（5 评论）**
作者 @Big-Dao ｜ 创建 2026-10-02
https://github.com/deepseek-ai/deepseek-harness/discussions/8644
- 与 #11251 为同一插件的早期/并行讨论帖，说明该方案在社区有持续关注度；两份帖子并存也反映出 Discussions 分类治理有优化空间。

**⑤ #14226 [General] Windows 缺失 `dsh-cua-windows.exe`（4 评论）**
作者 @Qincheng-1 ｜ 创建 2026-11-24
https://github.com/deepseek-ai/deepseek-harness/discussions/14226
- Computer Use 在 Windows 上无法加载：桌面构建未打包、npm 包未包含、也无可下载的独立 ZIP。属于**发布产物完整性**问题。

### 其余 10 条热点（按评论数）

| # | 类型 | 标题要点 | 评论 | 链接 |
|---|---|---|---|---|
| #8725 | Ideas | 在独立桌面窗口打开会话（已提交 Windows 原型） | 4 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/8725) |
| #5673 | General | 供应商静默 prefill >5min 时，LLM 请求在 ~302s 被 `terminated` 且重试无效 | 4 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/5673) |
| #11143 | General | 插件安装把 `@deepseek-ai` 运行时 hoist 进 profile 的 node_modules，下次冷启动所有 agent preset 挂载失败 | 3 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/11143) |
| #14842 | General | 重启后经 HTTP API 新建的 agent 会话拿不到 MCP 工具（unknown tool） | 3 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14842) |
| #9729 | Ideas | 请求新增 video content blocks（video/\*），以支持视频模型 | 3 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/9729) |
| #11145 | General | 单列表模式全量渲染 1,100+ 会话导致 Web UI 卡顿；归档后立即恢复 | 3 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/11145) |
| #14922 | General | `compaction-basic` 混合 provider 估价失准，每步反复压缩且压不到阈值（实测 102 次压缩，消耗 220 万输入 token） | 3 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14922) |
| #14992 | Show Plugins | `dsh-btw-sidecar`：长回合中发起 /btw 旁问，不写会话、不打断 | 2 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14992) |
| #11300 | General | Windows Host 进程在 17–37 小时 uptime 后 V8 heap OOM（exit 134） | 2 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/11300) |
| #14851 | Q&A | `profile/package.json` 带 UTF-8 BOM 时 `readProfileManifest` 抛 SyntaxError，桌面端无法启动 | 2 | [链接](https://github.com/deepseek-ai/deepseek-harness/discussions/14851) |

**热点背后三条诉求线**：
1. **"记忆/上下文"是当前最大结构性瓶颈**——会话 1GB、1,100+ 会话、compaction 反复失败、host heap OOM，四条不同表现的帖子指向同一根因：**缺少体积与规模的硬性护栏**。
2. **插件生态进入"双向奔赴"阶段**——社区 WSL 插件与官方 Environment 插件同向，`dsh-btw-sidecar` 等细分工具出现，说明扩展点设计被真实使用；但 #11143 的 hoist 污染暴露了插件隔离不足。
3. **Windows 平台体验是短板集中区**——#14019、#14226、#11300、#14851 四条均与 Windows/非 ASCII 环境相关。

---

## 5. Bug 与稳定性

按严重程度排列（P0 = 数据/进程不可用；P1 = 功能不可用但可绕过；P2 = 体验受损）。

| 级别 | 问题 | 影响 | 本次发版是否已修 |
|---|---|---|---|
| **P0** | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 1GB 级超大会话组装上下文 OOM + 崩溃后自动重开形成死循环 | 会话完全不可用，用户被锁死 | ❌ 未直接修复。本版"改善会话加载速度"与"归档所有会话"仅为**间接缓解**；缺少会话体积上限、崩溃后抑制自动恢复两项根因修复 |
| **P0** | [#11300](https://github.com/deepseek-ai/deepseek-harness/discussions/11300) Windows Host 进程 17–37h uptime 后 V8 heap OOM（exit 134） | 长时间运行后应用不可启动 | ❌ 未修复，与 #12708 同源（堆增长无上限） |
| **P1** | [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) 桌面端启动因未捕获 `ECONNRESET` 崩溃；退出残留进程导致复发 | Windows 用户无法启动 | ❌ changelog 未提及；本版"弱网断线后一直停在重连状态"修复与该问题**相关但非同一缺陷** |
| **P1** | [#14851](https://github.com/deepseek-ai/deepseek-harness/discussions/14851) `package.json` 带 UTF-8 BOM 时 `readProfileManifest` 抛 SyntaxError | 桌面端完全无法启动，用户侧仅见 `Unexpected token` | ❌ 未修复（BOM 剥离缺失） |
| **P1** | [#14226](https://github.com/deepseek-ai/deepseek-harness/discussions/14226) Windows 构建缺失 `dsh-cua-windows.exe`，npm 包与 release 资产均无 | Computer Use 在 Windows 上完全不可用 | ❌ 未修复（发布产物问题） |
| **P1** | [#14842](https://github.com/deepseek-ai/deepseek-harness/discussions/14842) 重启后 HTTP API 新建 agent 会话拿不到 MCP 工具（unknown tool） | 外部桥接集成不可用 | ❌ 未修复 |
| **P1** | [#14922](https://github.com/deepseek-ai/deepseek-harness/discussions/14922) `compaction-basic` 混合 provider 估价失准，每步反复压缩、永不达阈 | **成本爆炸**（实测 220 万输入 token）+ 会话不可用 | ❌ 未修复 |
| **P1** | [#11143](https://github.com/deepseek-ai/deepseek-harness/discussions/11143) 插件安装 hoist 整个运行时到 profile node_modules，冷启动 agent preset 全线挂载失败 | 装一个插件即损坏整个 profile | ❌ 未修复 |
| **P2** | [#5673](https://github.com/deepseek-ai/deepseek-harness/discussions/5673) 供应商静默 prefill >5min 时请求在 ~302s 被 `terminated`，重试无效 | 自托管/慢推理供应商不可用 | ❌ 未修复 |
| **P2** | [#11145](https://github.com/deepseek-ai/deepseek-harness/discussions/11145) 单列表模式全量渲染 1,100+ 会话卡顿（415MB 日志） | 交互卡顿，服务端非瓶颈 | ✅ **已缓解**：本版"改善会话数量多时的启动与会话加载速度" + "归档所有会话" |
| **P2** | [修复项] 移动端侧栏终端中文输入法空格与标点丢失 | 中文用户输入不可用 | ✅ 已修复（@turtle2099 等） |
| **P2** | [修复项] Web 弱网断线后长期停在重连状态 | 需刷新页面 | ✅ 已修复（@turtle2099, @imccyu） |
| **P2** | [修复项] PTC 未处理异步异常导致进程退出、保留变量丢失 | 程序化调用中断 | ✅ 已修复，并补充了环境失效时的句柄重建（@kermanx） |

**稳定性小结**：本版 12 项修复集中在"单点正确性"，而社区 Top 问题集中在"资源无上限"这一**系统性缺陷**。**P0 两项（#12708、#11300）建议列为下一 alpha 的首要目标**，最小可行方案包括：会话体积软/硬阈值提示、崩溃日志落盘后抑制自动恢复、host 堆占用监控与降级。

---

## 6. 功能请求与路线图信号

| 需求 | 社区热度 | 与本版/路线的关联 | 纳入下一版本的可能性 |
|---|---|---|---|
| **在独立窗口打开会话**（[#8725](https://github.com/deepseek-ai/deepseek-harness/discussions/8725)） | 4 评论，**已有可运行的 Windows 原型** | 本版仅做「归档所有会话」与「胶囊态工作指示」，未触及多窗口架构 | **中高**。原型已就绪，属于桌面端架构改动，成本可控 |
| **视频内容块 video/\***（[#9729](https://github.com/deepseek-ai/deepseek-harness/discussions/9729)） | 3 评论，指出 `ImageBlock` 契约硬编码为图片 | 本版无相关改动；需改 `@deepseek-ai/dsh-llm` 的类型契约，影响 289+ 包 | **中**。属于跨包契约变更，通常随大版本推进 |
| **WSL 环境原生支持**（[#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) / [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644)） | 合计 15 评论，含六发行版兼容矩阵 | **本版 Environment 插件（SSH 远端沙箱）方向完全一致** | **高**。官方能力已落地，社区插件可能转为补充或收敛；建议官方明确 SSH 与本地 WSL 的关系 |
| **/btw 旁问 sidecar**（[#14992](https://github.com/deepseek-ai/deepseek-harness/discussions/14992)） | 2 评论，新发布（12-05） | 本版无对应；与"会话续跑插件"同属**会话控制**域 | **低—中**。观察期，但方向与官方插件化战略契合 |
| **Compaction 策略改进**（[#14922](https://github.com/deepseek-ai/deepseek-harness/discussions/14922)） | 3 评论，附精确 token 实测数据 | 本版无 | **中高**。属成本与可用性双重问题，数据充分，容易被采纳为 bug 修复而非新功能 |

**路线图信号解读**：本版两个实验性插件（Environment、会话续跑）共同指向 **"执行环境解耦" + "会话状态可恢复"** 两个架构方向。若延续该节奏，下一版可预期在 **插件隔离（对应 #11143）** 与 **资源护栏（对应 #12708/#11300）** 上补课，否则功能扩张会持续放大稳定性债务。

---

## 7. 用户反馈摘要

**真实使用场景**
- **长期项目型重度用户**：#12708 作者单会话连续开发约 **3 个月**，说明 DSH 已进入"长周期工程项目"的真实生产场景，而非短会话试用。这类用户的会话规模（1GB / 8.3 万行）远超当前设计的隐含假设。
- **Windows + 中文环境是主力人群之一**：#14019（中文用户名）、#14851（BOM）、移动端中文输入法问题，共同印证非 ASCII 环境下的编码/路径处理是高频失分区。
- **外部系统集成需求明确**：#14842 通过 HTTP API 桥接外部进程并配置 5 个 MCP client，说明 DSH 正被当作**可编程的 agent 运行时**而非纯 GUI 工具使用。
- **自托管模型用户存在**：#5673 明确指向自托管供应商的静默 prefill 场景，暗示用户群中存在对长首 token 延迟的容忍型部署。

**满意点（从修复响应推断）**
- 性能类反馈被快速吸收：#11145 提出的"归档即恢复"结论，在本版直接转化为「归档所有会话」功能 + 加载速度优化，响应路径短。
- PTC 相关连续修复（异步异常 + 句柄重建）显示程序化调用路径在被持续打磨。
- IM 侧一次性补齐 QQ / Telegram / 飞书，对多渠道接入诉求的响应力度较大。

**不满意点（集中在三类）**
1. **"崩溃即雪崩"**：#12708 的愤怒点不在 OOM 本身，而在**崩溃后系统自动重开同一会话**——用户认为这是设计缺陷而非偶发 bug。
2. **成本不可控**：#14922 的 220 万输入 token 消耗，对按量计费用户是直接的金钱损失；`compactionRetries: 2` 的放大效应被用户精确量化。
3. **插件安装的破坏半径过大**：#11143 中装一个 `dsh-subagent-codex` 就导致所有 agent preset 挂载失败，用户对 profile 的**可恢复性**提出质疑。

**社区氛围**：讨论整体理性、附带复现步骤与量化数据（体积、行数、token 数、uptime、exit code），属于高质量的 issue 报告文化；但多条高热度帖子创建于 9–10 月，长期停留在"已确认未修复"，存在**维护者响应滞后引发的挫败感积累**风险。

---

## 8. 待处理积压

以下条目创建时间较早、评论数不低，但截至 2026-12-06 **仍未在 release 中体现修复**，建议维护者评估优先级并至少在讨论区给出状态同步。

| 积压时长 | 条目 | 评论 | 风险 | 建议动作 |
|---|---|---|---|---|
| **~3 个月** | [#5673](https://github.com/deepseek-ai/deepseek-harness/discussions/5673) LLM 请求 ~302s `terminated`（创建 2026-09-04） | 4 | 自托管供应商完全不可用；数字"302s"暗示存在硬编码超时 | 明确超时来源，提供可配置项 |
| **~2 个月** | [#8644](https://github.com/deepseek-ai/deepseek-harness/discussions/8644) dsh-plugin-wsl-env（创建 2026-10-02） | 5 | 与官方 Environment 插件功能重叠，社区方向需被明确 | 官方声明与 #11251 的关系（合并/并行/替代） |
| **~2 个月** | [#8725](https://github.com/deepseek-ai/deepseek-harness/discussions/8725) 独立窗口打开会话（创建 2026-10-03） | 4 | 已有原型，长期无官方回应 | 给出是否纳入路线的结论 |
| **~52 天** | [#9729](https://github.com/deepseek-ai/deepseek-harness/discussions/9729) video content blocks（创建 2026-10-15） | 3 | 影响多模态能力面 | 说明类型契约扩展计划 |
| **~41 天** | [#11143](https://github.com/deepseek-ai/deepseek-harness/discussions/11143) 插件 hoist 污染 profile（创建 2026-10-26） | 3 | **装插件即损坏 profile**，生态健康度风险最高 | 优先处理，考虑 `nodeLinker` 策略或安装校验 |
| **~40 天** | [#11145](https://github.com/deepseek-ai/deepseek-harness/discussions/11145) 1,100+ 会话卡顿（创建 2026-10-27） | 3 | ✅ 本版已缓解 | 在帖内同步"已修复"，形成正反馈 |
| **~39 天** | [#11300](https://github.com/deepseek-ai/deepseek-harness/discussions/11300) Windows Host heap OOM（创建 2026-10-28） | 2 | **P0**，与 #12708 同源 | 与 #12708 合并跟踪 |
| **~39 天** | [#11251](https://github.com/deepseek-ai/deepseek-harness/discussions/11251) dsh-plugin-wsl-env（创建 2026-10-28） | 10 | 评论数第二高，但长期无官方表态 | 同 #8644 |
| **~27 天** | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 1GB 会话 OOM 死循环（创建 2026-11-09） | 21 | **今日最热 + 最高严重度** | 建议单独立项，公开修复计划 |

**积压健康度提示**：Top 15 热帖中，**9 条创建于 2026-11 之前且仍未闭环**，其中 2 条属于 P0 崩溃类。维护者在 Discussions 侧的响应目前以"社区互助 + 版本间接缓解"为主，缺少**逐条状态标注（已确认 / 已排期 / 已修复）**。建议引入讨论标签与状态回帖机制，避免高价值报告在 100+/日的讨论流量中被淹没。

---

*本日报基于 2026-12-06 抓取的 GitHub 公开数据生成。项目未启用 Issues/PR，所有"合并"信息均取自 Release changelog；讨论以 GitHub Discussions 为唯一社区信号源。*

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*