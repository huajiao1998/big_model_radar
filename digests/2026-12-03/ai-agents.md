# OpenClaw 生态日报 2026-12-03

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-02 17:06 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目日报 · 2026-12-03

---

## 1. 今日速览

OpenClaw 今日处于**高强度迭代期**：24 小时内 500 条 Issues 更新（新开/活跃 396，关闭 104）、500 条 PR 更新（待合并 287，已合并/关闭 213），并同时推进正式版与 beta 发布两条轨道。项目刚度过的 v2026.12.1 是一个体量极大的里程碑（3,466 commits、3,184 PR、180 位贡献者），但 beta.4 的高频修补说明网关重启/重连路径仍在密集打磨。当前主要隐患在于**升级链路的健壮性**与**记忆来源（memory provenance）机制**——前者多个版本间反复出现 update/Doctor 阻断，后者作为 P0 关键问题虽已关闭，但衍生诉求仍在持续发酵。整体来看，项目健康度评级为 **🟢 活跃但积压偏高**：PR 吞吐健康（约 43% 已完成），但 Issue 新开/关闭比约 3.8:1，待合并 PR 接近 290 条，维护者评审带宽是当前最大瓶颈。

---

## 2. 版本发布

### 🚀 v2026.12.1（正式版）
- 链接：*[Release notes](https://docs.openclaw.ai/release)*
- 规模：**3,466 commits · 3,184 PR · 180 contributors**
- 发布说明与 changelog 同源，提供两种格式，并附带 `openclaw-release-publication:docs-v1` 发布流水线标记。数据中未列出破坏性变更明细，正式升级前建议以官方 Release notes 的 migration 章节为准。

### 🧪 v2026.12.1-beta.4
- 重点：**Gateway 重启与重连语义**
  - 优雅重启期间，已接收消息**保持排队**，不再丢失；
  - 当先前工作可能已经执行时，新增**重试提示（retry notices）**，避免重复副作用；
  - 计划内账户重连后，**渠道轮次可继续**（#204848、#208406、#208736），致谢 @obviy。
- 影响面：这一组合直接回应了今日热度最高的 Issue #191944（macOS 上 `gateway stop` 失败与进程检查）以及 #190307（重启后 agent 长期 degraded），属于**稳定性补强型 beta**，无明显 API 破坏性变更。

---

## 3. 项目进展

今日已合并/关闭 213 条 PR，其中可见的推进方向包括：

| 方向 | 代表事项 | 状态 |
|---|---|---|
| 记忆来源安全门控 | [#153426](https://github.com/openclaw/openclaw/issues/153426)（P0，P0 关键问题）已关闭 | ✅ 已关闭 |
| Code Mode / 工具目录 | [#120385](https://github.com/openclaw/openclaw/issues/120385)（cron/MCP 工具缺失） | ✅ 已关闭 |
| 存储膨胀治理 | [#143973](https://github.com/openclaw/openclaw/issues/143973)（base64 图片占 80% 存储） | ✅ 已关闭 |
| Cron 调度可靠性 | [#139215](https://github.com/openclaw/openclaw/issues/139215)（调度 tick 被静默吞掉） | ✅ 已关闭 |
| 升级修复链路 | [#183479](https://github.com/openclaw/openclaw/issues/183479) | ✅ 已关闭 |
| 插件替换与索引 | [#186981](https://github.com/openclaw/openclaw/issues/186981)（memory-core-index 超时） | ✅ 已关闭 |
| 渠道显示一致性 | [#177277](https://github.com/openclaw/openclaw/issues/177277)（飞书 emoji 前缀回归） | ✅ 已关闭 |

**整体推进幅度**：v2026.12.1 的大版本合并意味着核心架构与网关语义一次性前进了相当可观的一步；同时 104 条 Issue 关闭，说明分诊流程在运转。但需要注意，不少关闭项被标记 `stale` 或 `no-new-fix-pr`，属于**超时失效而非修复关闭**，实际净修复量需打折扣。

---

## 4. 社区热点

### 🔥 评论数 Top Issues

1. **[#191944](https://github.com/openclaw/openclaw/issues/191944) — 40 条评论**（今日最高）
   macOS Intel 上 `gateway stop` / `--force` 均失败，报 `ServiceInspectionError: Process ancestry could not be fully inspected`。用户被迫寻找"独立终端重试"或改用 update 动作，属于直接影响运维的基础设施问题。**与今日 beta.4 的重启语义修复直接相关**，社区诉求集中在"进程树检查失败时应降级为可用的兜底路径"。
2. **[#150635](https://github.com/openclaw/openclaw/issues/150635) — 33 条评论**
   短期召回存储在 512 上限被触顶后，dreaming deep 阶段永不晋升，形成长期记忆的"死循环"。
3. **[#153426](https://github.com/openclaw/openclaw/issues/153426) — 30 条评论 / 👍3（P0）**
   `MEMORY.md` / `USER.md` 被 provenance ratchet 静默且永久排除出 bootstrap 注入；普通 web-search 行为即可触发，且无诊断信息、无 CLI、无恢复路径。
4. **[#120385](https://github.com/openclaw/openclaw/issues/120385) — 28 条评论**
   Code Mode 工具目录在 cron/memory-flush 轮次构建不完整，MCP 工具报"Unknown tool id"，仅暴露为 `⚠️ 🛠️ Exec failed`。
5. **[#203442](https://github.com/openclaw/openclaw/issues/203442) — 25 条评论**
   升级后 Doctor 失败：`Plugin deepseek Doctor source must be prepared before loading`。

### 💬 评论数领先的 PR

- **[#210871](https://github.com/openclaw/openclaw/pull/210871)** `fix(cron)`：账户登出/移除/重新登录后，自动化任务常被永久自动禁用（`autoDisabled.reason: "account-unavailable"`），本 PR 让其恢复。**解决的是"手动复建"这一真实痛点**，但涉及 compatibility/auth-provider 双重合并风险。
- **[#210598](https://github.com/openclaw/openclaw/pull/210598)**（P1，安全敏感）：恢复中的工作保留 requester/permission/physical-session 事实，防止权限漂移。
- **[#207552](https://github.com/openclaw/openclaw/pull/207552)**（P1）：修复 provider 产出超 256 字符 tool-call ID（如 `github-copilot/gpt-6.1-terra` 的 458 字符 ID）导致 worker 轮次校验失败。

**诉求分析**：评论热度明显集中在**"静默失败"**类问题上——错误不报、状态不可见、恢复无路径。用户对"不崩溃但状态被永久改写"的容忍度远低于显式报错。

---

## 5. Bug 与稳定性

### 🔴 P0（影响发布/数据安全）

| Issue | 摘要 | Fix PR |
|---|---|---|
| [#153426](https://github.com/openclaw/openclaw/issues/153426) | MEMORY.md/USER.md 被 provenance 永久排除 | ✅ 已关闭；衍生 [#209328](https://github.com/openclaw/openclaw/pull/209328) 仍在审（防止 untrusted 笔记被写回受信记忆） |
| [#203065](https://github.com/openclaw/openclaw/issues/203065) | macOS app 内建 Gateway 卡在 2026.11.4，凭据恢复死循环 | ❌ 未见 fix PR |
| [#141443](https://github.com/openclaw/openclaw/issues/141443) | Linux AppImage 在 CachyOS Wayland 下白屏/黑窗 | ❌ 未见 fix PR |

### 🟠 P1（会话/消息丢失、崩溃循环）

| Issue | 摘要 | Fix PR |
|---|---|---|
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | 重启后大量 agent 长期 degraded（admission timeout） | 🔶 beta.4 部分覆盖（#208406 等） |
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI 在 `Element.getAnimations()` 中 100% CPU 死循环（2026.10.10→2026.11.2 回归） | ❌ 未见 |
| [#192524](https://github.com/openclaw/openclaw/issues/192524) | 2026.10.10 起，`auth: "aws-sdk"`（Bedrock 实例角色）被所有定时 agentTurn 拒绝 | 🔶 有 linked PR open |
| [#206032](https://github.com/openclaw/openclaw/issues/206032) | 无效后台结果放置标记阻塞会话回复，重启 Gateway 无效 | ✅ [#210822](https://github.com/openclaw/openclaw/pull/210822) 已开 |
| [#204283](https://github.com/openclaw/openclaw/issues/204283) | 2026.11.7 后 Discord provider 静默卡在初始化 + 健康监控重启循环 | ❌ 未见 |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix E2EE crypto store 因启动期 reload/stop 落入 unsafe final state | ❌ 需 `matrix doctor recover` 手工修复 |

### 🟡 升级链路（今日高频共性）

- [#203442](https://github.com/openclaw/openclaw/issues/203442)（P1）：11.4→11.10-beta.1 Doctor 失败
- [#205202](https://github.com/openclaw/openclaw/issues/205202)：11.9→11.10 candidate-Doctor 读 legacy session store 失败 —— **已标记 `clawsweeper:queueable-fix`，可排队修复**
- [#183479](https://github.com/openclaw/openclaw/issues/183479)：extended-stable 2026.9.34 的 update repair 被保留包恢复阻塞（已关闭）

> **稳定性判断**：升级路径在 11.x 系列中反复出现 Doctor 阻断，已成为**仅次于记忆机制的第二大用户痛点**。建议维护者将 update/Doctor 的组合测试纳入 release gate。

---

## 6. 功能请求与路线图信号

| 需求 | Issue/PR | 纳入下一版本可能性 |
|---|---|---|
| **MCP 事件驱动**：订阅 MCP server 的 Events draft，按事件启动 agent run | [#166586](https://github.com/openclaw/openclaw/issues/166586) | 🟡 中（架构价值高，但依赖 MCP 草案成熟度） |
| **账户级命令所有者**：`commands.ownerAllowFrom` 支持 `account:<...>` | [#210600](https://github.com/openclaw/openclaw/pull/210600)（P2，XL） | 🟢 高（PR 已就绪，等待 maintainer） |
| **Google Antigravity 直连**：跳过 100MB `agy_acp_server.par`，走 agy CLI 自带 ACP server | [#210897](https://github.com/openclaw/openclaw/pull/210897) | 🟢 高（已开 PR，减小下载体积） |
| **WhatsApp 进度草稿**：对齐 Discord/Telegram/Slack 的 edit 能力 | [#189815](https://github.com/openclaw/openclaw/issues/189815) | 🟡 中（渠道能力补齐，优先级待排期） |
| **voice-call 通话语言设置**：经典通话目前硬编码 en-US | [#164965](https://github.com/openclaw/openclaw/issues/164965) | 🟡 中 |
| **msteams 动态解析 SharePoint 站点** | [#136271](https://github.com/openclaw/openclaw/issues/136271) | 🔴 低（长期 stale） |
| **离线时保留首个排队消息可见** | [#210476](https://github.com/openclaw/openclaw/pull/210476)（XS，ready for maintainer） | 🟢 高 |

**路线图信号**：本轮 PR 重心明显偏向**"多账户/多租户语境下的权限与状态正确性"**（#210600、#210598、#210871），以及**客户端离线恢复**（#210820 iOS、#210476 Web）。可判断下一版本主线是 **"恢复语义 + 账户生命周期"**，而非新增大功能。

---

## 7. 用户反馈摘要

**主要痛点（按声量排序）**

1. **静默失败不可接受**：memory provenance（#153426、#205456、#209164）三处独立报告指向同一体验——文件被永久排除却不告知，`doctor` 也不给恢复指引。用户 @kitiyeung 在 #209164 中的表述极具代表性：*"标记外部内容为不可信是合理的，问题出在标签之后发生的事。"*
2. **升级即断线**：多个用户在 11.x 各小版本跃迁中卡在 candidate-Doctor，且失败后回滚路径不清晰（#203442、#205202）。
3. **运维脚本不可用**：macOS 用户对 `gateway stop` 完全失效感到挫败（#191944，40 条评论），社区自行探索"独立终端"或"update 动作"绕行。
4. **多 agent 场景日志噪音**：显式 multi-agent ownership 下 `AgentSelectionRequiredError` 刷屏（#126360）。
5. **成本与存储失控**：#143017 用 21.3M cache-write tokens 的实测数据指出持久会话前缀重写的五种路径；#143973 指出 1.3% 的事件占据 80% 存储字节（均已有关闭动作，但后者暴露的存储策略问题值得复检）。

**使用场景画像**：macOS + npm 全局安装 + launchd/LaunchAgent 托管是主流形态；重度用户普遍配置 6–35 个 agent、SQLite 会话库从数百 MB 到 1.3 GiB；企业侧出现 Bedrock 实例角色 / ACP 委派等生产部署。

**满意度正面信号**：beta.4 的"重启不丢消息 + 重试提示"获得认可；#210871 解决"账户回来但自动化不复建"的设计被普遍视为正确方向。

**需注意**：Issue [#205007](https://github.com/openclaw/openclaw/issues/205007) 内容为账户接管指控混杂 Go 源码粘贴与登录链接，**高度疑似误报/垃圾内容**，建议按安全流程单独处置而非走常规分诊。

---

## 8. 待处理积压（建议维护者优先关注）

| 事项 | 创建时间 | 停滞原因 | 建议动作 |
|---|---|---|---|
| [#112638](https://github.com/openclaw/openclaw/issues/112638) `session.maintenance` 无法约束存储（thread/channel 条目豁免回收） | 2026-07-22 | `needs-maintainer-review` + `needs-product-decision` | **超 4 个月未决，涉及无界磁盘增长，建议提级** |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) 多 agent 下 `AgentSelectionRequiredError` 刷屏 | 2026-08-19 | `source-repro` 已具备 | 有复现即可排期 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) prompt-cache 五种前缀重写路径 | 2026-09-09 | `bulk-filed` + 缺 live repro | 数据完整度高，建议指定 owner |
| [#136271](https://github.com/openclaw/openclaw/issues/136271) msteams 动态 SharePoint 解析 | 2026-09-02 | 长期 stale | 若无意支持应显式关闭 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) `gateway restart` 成功却报失败且 exit 0 | 2026-09-29 | 60s 就绪预算硬编码 | 与今日 #191944 / beta.4 重启议题合并处理 |
| [#143375](https://github.com/openclaw/openclaw/issues/143375) 扫描版 PDF 在无视觉模型时完全不可用 | 2026-09-09 | `needs-product-decision` | 产品语义问题，需明确降级策略 |
| [#165615](https://github.com/openclaw/openclaw/issues/165615) Discord Components V2 无法编辑 | 2026-10-05 | 有 linked PR open | 推动已开 PR 收口 |
| [#210871](https://github.com/openclaw/openclaw/pull/210871) 自动化账户恢复（XL，双 merge-risk） | 2026-12-02 | `waiting on author` | 高价值但风险高，建议拆分为兼容层 + 行为层两步合入 |

**积压健康度提示**：待合并 PR 287 条、其中多份为 `size: XL` 且带 `merge-risk: 🚨 compatibility` / `auth-provider` 标签。**评审带宽而非开发产能是当前约束**——建议考虑按影响面给 P1/安全敏感 PR 设专用评审通道，否则 XL PR 将持续堆积并加剧合并冲突成本。

---

> **数据口径说明**：本报告基于 2026-12-03 提供的 OpenClaw GitHub 数据快照生成。Issues/PR 各取评论数最多的前 50/30 条用于热点与积压分析，未覆盖全量 500 条明细；v2026.12.1 的破坏性变更与迁移细节因数据截断未能完整评估，请以官方 Release notes 为准。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告  
*数据口径：2026-12-03 各项目公开动态快照；DeepSeek Harness 无 Issues/PR，采用 Discussions 数据。*

## 1. 生态全景

本批样本呈现明显的“头部高强度迭代、腰部分化、尾部维护”格局：OpenClaw 与 Hermes 均达到单日 500 条 Issues/PR 更新量级，已进入平台化竞争；Zeroclaw、QwenPaw、AstrBot 处于架构重构与安全/稳定性巩固期；PicoClaw 偏维护型。  
生态重心正从“功能扩张”转向“可靠性、恢复语义、权限边界与升级链路”：静默失败、记忆来源、多 agent 隔离、MCP 安全、渠道回归成为跨项目高频痛点。  
插件生态仍是社区贡献主入口，但插件隔离、热重载、依赖兼容和评审吞吐正在成为新的平台能力门槛。  
发布节奏分化明显：OpenClaw 高频正式版+beta 修补，Hermes 以补丁汇总稳定版，多个项目长期无 Release，导致社区修复难以转化为可验证交付。

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/活跃 · 关闭） | PR 更新（待合并 · 合并/关闭） | Release 情况 | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500（396 · 104） | 500（287 · 213） | v2026.12.1 正式版 + beta.4 | 🟢 活跃但积压偏高；Issue 新开/关闭约 3.8:1，PR 完成约 43% |
| **Hermes-agent** | 500（386 · 114） | 500（368 · 132） | v0.23.6 补丁（12-01，汇总约 586 PR） | 🟢 高活跃、发布稳；待合并 PR 与高影响 P1/P2 积压偏高 |
| **Zeroclaw** | 39（24 · 15） | 50（47 · 3） | 无 | 🟡 高活跃/评审瓶颈；PR 合并或关闭仅约 6% |
| **QwenPaw** | 16（13 · 3） | 37（33 · 4） | 无 | 🟡 高活跃但待审 89.2%；核心功能合并有限 |
| **AstrBot** | 17（15 · 2） | 53（32 · 21） | 无；v4.30.2 准备中 | 🟢 修复响应快；Issue 关闭率约 11.8%，安全/回归需优先 |
| **PicoClaw** | 2（2 · 0） | 6（1 · 5） | 无 | 🟠 中等偏弱；关键 QQ 回归 OPEN/stale，社区互动弱 |
| **DeepSeek Harness** | 无 Issues/PR；Discussions 109 | 不适用 | 无 | 🟠 社区高热、官方交付不可观测；Windows 与长会话风险突出 |

> 注：OpenClaw、Hermes 的关闭项中含 stale/无修复关闭，实际净修复量需打折；PicoClaw 的 5 条 PR 关闭含历史积压清理。

## 3. OpenClaw 在生态中的定位

**优势：平台完整度与发布规模领先。** OpenClaw v2026.12.1 达 3,466 commits、3,184 PR、180 contributors，单日 Issues/PR 各 500 条，在本批样本中属于最大规模梯队。其优势不在单点功能，而在 Gateway、渠道、记忆、Cron/MCP、插件、多账户与升级/Doctor 链路的系统性覆盖。

**技术路线差异：以 Gateway 为中心，强调运行语义与记忆来源。** 与 Hermes 的插件目录/Desktop/Cloud 路线、Zeroclaw 的 session/kernel 重构、QwenPaw 的 Code Mode 多代理、AstrBot 的 IM 插件平台相比，OpenClaw 更强调“重启不丢消息、重试提示、渠道轮次继续、memory provenance、Doctor/update 修复链路”。这使其更接近生产级个人 AI 助手运行时。

**社区规模对比：第一梯队，但评审带宽是约束。** OpenClaw 与 Hermes 同为 500 更新量级；Zeroclaw 39/50、AstrBot 17/53、QwenPaw 16/37、PicoClaw 2/6，规模明显更小。OpenClaw 待合并 PR 287 条、Issue 新开/关闭约 3.8:1，说明开发产能强于评审吞吐，XL/安全敏感 PR 需专用评审通道。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **静默失败与可恢复性** | OpenClaw、Zeroclaw、Hermes、AstrBot、QwenPaw、DeepSeek | OpenClaw 记忆被 provenance 永久排除却不告知；Zeroclaw SOP 错误静默丢弃且 validate 报成功；Hermes 更新“半应用安装”无恢复路径；AstrBot 工具集为空静默退化；DeepSeek 仅 reasoning 响应被判成功造成空回复 |
| **升级/迁移/依赖兼容** | OpenClaw、Hermes、AstrBot、PicoClaw、QwenPaw、DeepSeek | OpenClaw 多版本 Doctor 阻断；Hermes update 丢插件依赖；AstrBot V2/V3 迁移冲突无法启动、回退 faiss 依赖；PicoClaw resty 回归破坏 QQ auth；QwenPaw 旧 chats 时间戳兼容；DeepSeek Windows 更新失败 |
| **权限、安全隔离与来源信任** | OpenClaw、Zeroclaw、QwenPaw、AstrBot、Hermes、DeepSeek | OpenClaw memory provenance；Zeroclaw MCP 继承 daemon 全环境、跨 agent 记忆泄露、审批参数 markup；QwenPaw zip 前缀校验；AstrBot 普通用户可向任意会话发消息、插件 token 权限扩大；DeepSeek 沙箱模式冲突 |
| **多 agent / 上下文 / 长会话一致性** | OpenClaw、QwenPaw、Hermes、AstrBot、DeepSeek、Zeroclaw | OpenClaw 短期召回触顶后长期记忆不晋升；QwenPaw 子代理泄漏父级 toolkit、MCP 连续调用上下文超限；Hermes 压缩后消息重复、多 profile 错乱；AstrBot 子代理 owner 错乱；DeepSeek 1GB 会话 OOM 死循环 |
| **IM/渠道可靠性与通知可控** | OpenClaw、PicoClaw、QwenPaw、AstrBot、Hermes | OpenClaw gateway stop/restart、Discord/Matrix/飞书回归；PicoClaw QQ 11241 启动失败；QwenPaw Feishu @all 噪声；AstrBot QQ 群消息不回复；Hermes Telegram/WhatsApp 连接失败 |
| **插件生态与隔离/热重载** | OpenClaw、Zeroclaw、QwenPaw、AstrBot、Hermes | OpenClaw 插件替换与索引超时；Zeroclaw 插件与内置工具名冲突“假加载”；QwenPaw 热重载后当前轮工具失效；AstrBot 插件与核心隔离 RFC；Hermes 插件目录扩容 |
| **性能、存储与成本** | OpenClaw、Hermes、AstrBot、DeepSeek、QwenPaw、Zeroclaw | OpenClaw base64 图片占 80% 存储、prompt-cache 前缀重写；Hermes state.db 写锁与高 CPU；AstrBot 重型依赖顶层导入占内存峰值 62.6%；DeepSeek 投影缓存/流式 UI 卡顿；QwenPaw MCP 上下文膨胀 |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键词 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手与 Gateway 平台；多账户、多渠道、记忆来源、Cron/MCP、升级/Doctor | 重度个人用户、企业生产部署、多 agent 运维者 | Gateway 中心、渠道轮次、memory provenance、beta 快速修补 |
| **Hermes-agent** | 插件目录、Desktop/CLI/Gateway/Cloud/Microsoft Store；主动助理、A2A、审批式外发 | 个人用户、插件开发者、多平台自动化用户 | 插件目录生态、Desktop+Cloud、补丁汇总发布 |
| **Zeroclaw** | Web 仪表盘、Channel、SOP、审批、来源信任；v1.0 前基础设施 | 工作流自动化、安全敏感部署、v1.0 跟踪者 | session event/SQLite 存储、kernel/API 重构、scoped credentials |
| **QwenPaw** | Code Mode 多代理、企业版 Platform-Worker、Feishu 集成、Web UI/UX | 多代理编排用户、企业集成、中文 IM 场景 | 子代理执行上下文、插件热重载、企业扩展接口 |
| **AstrBot** | IM 机器人平台、插件市场、ChatUI、工具审批、QQ/官方机器人 | IM 社区运营者、插件开发者、自托管用户 | 插件与核心隔离、权限模式、发布回归修复 |
| **PicoClaw** | 轻量渠道桥接、QQ 附件/富媒体、Web 搜索、WebSocket 认证 | 小型部署、QQ 频道用户、轻量维护场景 | 渠道适配、附件解析、依赖兼容 |
| **DeepSeek Harness** | 沙箱、工作区、插件、桌面 Harness；Windows 兼容与长会话 | 开发者、桌面端重度用户、插件生态参与者 | 无公开 Issues/PR；Release-only 交付；沙箱/工作区/Windows ACL |

## 6. 社区热度与成熟度

**T0 超大规模快速迭代：OpenClaw、Hermes。**  
两者单日 500 条 Issues/PR 更新，均具备发布节奏和平台化特征；但共同问题是待合并 PR 高、评审带宽不足。OpenClaw 更偏运行时语义与升级链路，Hermes 更偏插件目录与多平台个人助手。

**T1 高活跃、处于架构/安全巩固期：Zeroclaw、QwenPaw、AstrBot。**  
Zeroclaw 的 50 条 PR 中 47 条待合并，session/API/kernel 重构明显，但合并率仅约 6%；QwenPaw 待审 PR 占 89.2%，Code Mode 与企业扩展是主线；AstrBot PR 完成率约 40%，修复响应快，但权限绕过、迁移冲突与 QQ 回归暴露发布质量风险。

**T2 维护/小规模：PicoClaw。**  
今日仅 2 条 Issue、6 条 PR，5 条 PR 为历史积压关闭；关键 QQ 依赖回归仍 OPEN/stale，健康度中等偏弱，需优先发布 patch。

**特殊形态：DeepSeek Harness。**  
109 条 Discussions、无 Issues/PR、无 Release，社区热度高但官方交付不可观测；Windows 更新/时区/ACL、长会话 OOM、静默空回复构成主要成熟度风险，属于“社区驱动强、交付透明度低”的阶段。

## 7. 值得关注的趋势信号

1. **“静默失败”正在成为信任分水岭。** 用户对“不崩溃但状态被永久改写”的容忍度显著低于显式报错。Agent 运行时需要错误分类、状态可见性、诊断 CLI 与恢复路径，尤其是记忆、SOP、工具注册和升级链路。

2. **升级/Doctor/迁移应纳入 release gate。** OpenClaw、Hermes、AstrBot、PicoClaw 均出现升级或依赖回归。建议将 update/Doctor、旧数据迁移、依赖锁定、回滚路径纳入发布准入测试。

3. **权限边界前移到多账户、多 agent、MCP 与插件层。** per-agent memory、MCP 环境隔离、工具审批、secret 脱敏、插件 token 作用域正在成为平台必需能力，而非高级选项。

4. **插件生态是增长入口，也是稳定性债务源。** Hermes 插件目录、AstrBot 插件隔离 RFC、QwenPaw 热重载、Zeroclaw 插件冲突均说明：需要插件沙箱、依赖管理、热重载一致性和审核 SLA。

5. **长会话与多工具编排需要资源治理。** 上下文压缩、MCP 连续调用膨胀、1GB 会话 OOM、prompt-cache 重写、存储膨胀是下一阶段核心工程问题；仅靠模型上下文扩容无法解决。

6. **IM 渠道进入“可控通知”阶段。** QwenPaw @all 过滤、Zeroclaw “有意不回复”、AstrBot 群聊排队、Hermes Telegram/WhatsApp 连接可靠性，表明渠道能力从“能收发”转向“可抑制、可排队、可审计”。

7. **评审带宽成为开源 Agent 平台的新瓶颈。** OpenClaw 287 条待合并、Hermes 368 条、QwenPaw 33 条、Zeroclaw 47 条，说明社区贡献意愿强于维护吞吐。按风险/影响面分队列、设立安全与 P1 快速通道、拆分 XL PR，将直接影响版本交付速度。

**对开发者的参考：** 设计 Agent 时应优先实现幂等重试、状态恢复、来源标注、作用域记忆、工具审批、依赖锁定、更新回滚与可观测诊断；功能扩张应让位于“失败可解释、状态可恢复、权限可约束”。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-03）

**数据范围**：过去24小时（截至2026-12-02更新）。Issues 更新39条（新开/活跃24，关闭15）；PR 更新50条（待合并47，已合并/关闭3）；新版本发布0个。

## 1. 今日速览

过去24小时项目保持高活跃：39条 Issue 更新、50条 PR 更新，说明开发与讨论都很密集。关闭15条 Issue、仅3条 PR 合并/关闭，PR 合并率约6%，评审吞吐是当前主要瓶颈。讨论焦点集中在 Web 搜索可靠性、Channel 条件回复语义、SOP 校验、来源信任与安全隔离，以及 v1.0 路线图。NiuBlibing 集中提交一组 session 事件/API/kernel 重构 PR，显示持久化与内核边界正在为后续版本铺路。整体健康度可概括为“活跃但积压”：高优安全/工作流问题仍有多个开放，需优先分流。

## 2. 版本发布

本期无新版本发布，Releases 为空。版本节奏仍由 v1.0.0 路线图跟踪：[#12712 Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)。

## 3. 项目进展

数据中可见2条已关闭 PR（总关闭/合并3条），主要集中在 Web 仪表盘正确性修复：

- [#12639 fix(web): show no spend as $0.00 on agent cards](https://github.com/zeroclaw-labs/zeroclaw/pull/12639)：修复零花费 agent 显示 “<$0.01” 的格式化问题，关闭对应 Issue [#12638](https://github.com/zeroclaw-labs/zeroclaw/issues/12638)。
- [#12515 fix(web): show the typed prompt and stored times in a reloaded chat](https://github.com/zeroclaw-labs/zeroclaw/pull/12515)：修复聊天重载后用户消息显示运行时 `[CURRENT DATE & TIME: …]` 前缀和合成时间的问题，关闭 [#12507](https://github.com/zeroclaw-labs/zeroclaw/issues/12507)。

重要 Issue 关闭还包括：

- [#12104 OpenAI Responses drops tool-result image attachments](https://github.com/zeroclaw-labs/zeroclaw/issues/12104)：修复/关闭原生工具结果图片附件被序列化为纯文本的问题，涉及多模态工具结果兼容性。
- [#9492 `auth refresh` dead-ends when an external client rotated the shared OpenAI-Codex refresh token](https://github.com/zeroclaw-labs/zeroclaw/issues/9492)：关闭共享 OAuth 刷新令牌轮换导致的 CLI 死路问题。
- [#12655 Autonomous skill creation never fires](https://github.com/zeroclaw-labs/zeroclaw/issues/12655)：关闭技能创建配置无效、提取器格式不匹配的问题。
- [#12569 `plugin install` and `plugin list --verify` report a tool plugin as loading when a built-in tool name reserves it](https://github.com/zeroclaw-labs/zeroclaw/issues/12569)：关闭插件与内置工具名冲突导致的“假加载”问题。
- [#12283 resolve_peer_set applies peer-group `ignore` per group](https://github.com/zeroclaw-labs/zeroclaw/issues/12283)：关闭出站发送可绕过 peer-group ignore 的问题；后续修整 PR [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921) 仍开放。
- [#12686 Retire the unreachable hardware tool registry](https://github.com/zeroclaw-labs/zeroclaw/issues/12686)：关闭不可达硬件工具注册表清理任务。
- 仪表盘小问题 [#12638](https://github.com/zeroclaw-labs/zeroclaw/issues/12638)、[#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660)、[#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661) 等已关闭。

整体看，今日推进以 Web 仪表盘正确性、Provider 兼容性、插件/运行时缺陷清理为主；核心架构重构仍集中在 PR 队列，尚未进入发布阶段。

## 4. 社区热点

按评论数看，今日最活跃 Issue 为：

- [#5316 complete SearXNG configuration and web-search failure recovery](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)（7评论）：希望支持 SearXNG 隐私搜索，并为 DuckDuckGo 增加 CAPTCHA 检测和失败恢复。诉求是提升自主 agent 的搜索可靠性和隐私性。
- [#8410 channel tasks need a first-class intentional no-reply outcome](https://github.com/zeroclaw-labs/zeroclaw/issues/8410)（6评论）：条件型 Channel 任务在“无新邮件”时仍发送可见回复，用户需要一等公民的“有意不回复”结果。
- [#12712 Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)（5评论，1👍）：v1.0.0 发布顺序、目标日期和版本用途的路线图 tracker，反映社区对稳定版节奏的关注。
- [#9786 malformed SOP.toml is silently dropped — `sop list` omits it and `sop validate` reports success](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)（5评论）：SOP 配置错误被静默丢弃，`validate` 仍报成功，属于高风险管理工具可信度问题。
- [#10891 Carry channel provenance through runtime admission and steering](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)（5评论）：将可信 Channel 来源贯穿运行时准入和中途 steering，是 #6971/#8583 架构工作的首个切片。
- [#11912 Memory recall injected into agent context bypasses per-agent scoping](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)（3评论）：记忆召回绕过 per-agent 隔离，可能造成跨 agent 内容泄露。
- [#7776 Support free-form `ask_user` over the gateway WebSocket channel](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)（3评论，1👍）：网关 Web 仪表盘 WS 通道仍不支持真正的自由形式 `ask_user`。

PR 侧评论数据在本次数据中为 `undefined`，难以按评论数排名；但从规模和标签看，热点集中在大型架构/安全 PR，如 [#12408 scoped HTTP credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)、[#12928 native SQLite session event storage](https://github.com/zeroclaw-labs/zeroclaw/pull/12928) 以及 NiuBlibing 的 session/API/kernel 重构系列。背后诉求是：在 v1.0 前补齐持久化契约、权限边界和审批/来源安全模型。

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态/影响 | Fix PR |
|---|---|---|---|
| S0（报告者标注，待确认） | [#12922 approval prompts on Slack, Discord, Lark and other channels render model-written arguments as markup](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | 审批提示把模型生成的参数作为 markup 渲染，存在数据丢失/安全风险；需先读入不可信内容才可利用，但仍应优先处理。 | 未见完整 fix PR；相关 [#12554](https://github.com/zeroclaw-labs/zeroclaw/pull/12554) 仅覆盖 Matrix。 |
| S1 | [#12773 Quickstart cannot configure Lark/Feishu credentials; writes an invalid channel block dropped on reload](https://github.com/zeroclaw-labs/zeroclaw/issues/12773) | Quickstart 未询问 `app_id`/`app_secret`，写入的 channel block 重载后被丢弃，工作流阻塞。 | 未见 fix PR。 |
| S1 | [#12143 MCP stdio servers inherit the daemon's entire environment](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP stdio 子进程继承 provider key、channel token、审计签名密钥等，存在凭据泄露风险。 | 未见 fix PR。 |
| S1 | [#9901 unknown SOP step bullets are silently treated as prose, and validate still reports the SOP valid](https://github.com/zeroclaw-labs/zeroclaw/issues/9901) | 未知 SOP 步骤被静默当正文，`validate` 仍报有效，工作流可能按错误步骤执行。 | 未见 fix PR。 |
| P1 | [#9786 malformed SOP.toml is silently dropped](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) | 格式错误的 SOP 被静默丢弃，`sop list`/`validate` 无法区分“写错”和“不存在”。 | 未见 fix PR。 |
| P1 | [#9492 `auth refresh` dead-ends when an external client rotated the shared OpenAI-Codex refresh token](https://github.com/zeroclaw-labs/zeroclaw/issues/9492) | 外部客户端轮换共享 refresh token 后 CLI 死路；已关闭。 | 已关闭/已处理。 |
| 安全 | [#11912 Memory recall injected into agent context bypasses per-agent scoping](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | 共享记忆内容可被注入无关 agent 的 provider context，跨 agent 泄露。 | 未见 fix PR。 |
| S2 | [#12685 Telegram callback_query with arbitrary callback_data is silently dropped](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) | 非 `approval:` 前缀的 callback_data 不传递给 agent，内联键盘交互失效。 | 未见 fix PR。 |
| P3/高风险 | [#10316 SOP step-budget exhaustion can overwrite an accepted cancellation as Failed](https://github.com/zeroclaw-labs/zeroclaw/issues/10316) | 步骤预算耗尽可能把已接受取消终态化为 Failed，丢失取消事件。 | 未见 fix PR。 |
| S3 | [#12601 PR risk test-only proof reads base-side source at `base.sha` instead of merge-base](https://github.com/zeroclaw-labs/zeroclaw/issues/12601) | CI 风险标签脚本读取基线错误，影响 PR 风险判断准确性。 | 未见 fix PR。 |

已关闭的稳定性改进还包括 [#12638](https://github.com/zeroclaw-labs/zeroclaw/issues/12638)、[#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660)、[#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661)、[#12507](https://github.com/zeroclaw-labs/zeroclaw/issues/12507)、[#12283](https://github.com/zeroclaw-labs/zeroclaw/issues/12283) 等。总体看，今日 Bug 修复有进展，但开放中的 S0/S1 安全与工作流阻塞问题仍偏多。

## 6. 功能请求与路线图信号

- [#5316 SearXNG 配置与 Web 搜索失败恢复](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)：已接受但处于 parking-lot，涉及隐私搜索和 CAPTCHA 检测；短期是否进入下一版本取决于维护者排期。
- [#7776 Gateway WebSocket 支持自由形式 `ask_user`](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)：已接受、parking-lot，属于网关交互体验补全，优先级 p2。
- [#7890 Signal 出站 Markdown 渲染为原生文本样式](https://github.com/zeroclaw-labs/zeroclaw/issues/7890)：p3 体验项，当前 Signal 仍发送字面 Markdown 分隔符。
- [#10891 Channel provenance 贯穿运行时准入与 steering](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)：in-progress，是 #6971/#8583 的首个实现切片，较可能进入后续架构版本。
- [#12842 RFC: Untrusted-content guardrail（turn taint、sink rules、egress filtering）](https://github.com/zeroclaw-labs/zeroclaw/issues/12842)：安全模型级 RFC，若被接受，可能成为 v1.0 前的重要安全层。
- [#12818 RFC: Verified approvals for the maintenance fast lane](https://github.com/zeroclaw-labs/zeroclaw/issues/12818)：针对评审瓶颈提出维护快速通道，反映 PR 等待问题已进入流程治理议程。
- NiuBlibing 的 session/API/kernel 重构系列：[#12915](https://github.com/zeroclaw-labs/zeroclaw/pull/12915)、[#12916](https://github.com/zeroclaw-labs/zeroclaw/pull/12916)、[#12917](https://github.com/zeroclaw-labs/zeroclaw/pull/12917)、[#12918](https://github.com/zeroclaw-labs/zeroclaw/pull/12918)、[#12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919)、[#12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920)、[#12923](https://github.com/zeroclaw-labs/zeroclaw/pull/12923)、[#12926](https://github.com/zeroclaw-labs/zeroclaw/pull/12926)、[#12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928)：覆盖持久 session 事件契约、SQLite 存储、读模型、审批策略抽取，明显是下一阶段基础设施重点。
- [#12408 管理 scoped HTTP credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)：write-only、本地加密的 HTTP Basic/API-key 别名，绑定 HTTPS origin 和显式 HTTP Request 授权；安全相关但规模 XL，仍需作者处理。
- [#12316 增加 SimpleX 消息、语音笔记和加密通话](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)：Draft，属于更长周期的 Channel 扩展。

判断：下一版本更可能优先吸收 session/API 重构、安全边界与审批流程改进；SearXNG、`ask_user`、Signal Markdown 等体验项仍取决于维护者排期。

## 7. 用户反馈摘要

从 Issue 摘要与评论看，真实痛点主要集中在以下方面：

- **搜索可靠性**：DuckDuckGo 能力有限且可能触发 CAPTCHA，自主 agent 需要 SearXNG 和失败恢复机制（[#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)）。
- **条件自动化缺少“静默”语义**：用户希望“无新邮件就不回复”，但当前仍发送可见响应（[#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410)）。
- **SOP 工具可信度不足**：格式错误被静默丢弃、未知步骤被当正文、`validate` 误报成功，导致运维人员无法信任校验结果（[#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)、[#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901)）。
- **安全隔离与来源信任**：跨 agent 记忆注入、MCP 环境继承密钥、审批提示渲染模型参数等，用户担心泄露和提示注入（[#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)、[#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143)、[#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)）。
- **仪表盘与 Channel 细节**：零花费显示、月度统计标签、配对码 403、聊天重载前缀等小问题影响体验；Lark Quickstart 缺凭证、Signal Markdown 原样发送、Telegram callback 被丢弃、WS `ask_user` 失败等渠道问题仍待补齐。
- **路线图与评审等待**：社区希望 v1.0 发布日期和顺序明确，同时反映 PR 评审等待长、机械性 PR 需要快速通道（[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)、[#12818](https://github.com/zeroclaw-labs/zeroclaw/issues/12818)）。

满意度方面，部分问题被接受并关闭，说明维护者有响应；但 parking-lot 和高风险开放项较多，用户等待成本仍高。

## 8. 待处理积压

以下为长期开放或等待作者/评审的高重要项，建议维护者优先关注：

| 类型 | 条目 | 等待情况 | 风险/备注 |
|---|---|---|---|
| Issue | [#5316 SearXNG 配置与 Web 搜索失败恢复](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | 创建于2026-04-05，7评论 | parking-lot，risk:high，搜索可靠性核心诉求 |
| Issue | [#8410 Channel 任务需要一等公民的“有意不回复”](https://github.com/zeroclaw-labs/zeroclaw/issues/8410) | 创建于2026-06-28，6评论 | 条件自动化语义缺失 |
| Issue | [#7776 Gateway WebSocket 自由形式 `ask_user`](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) | 创建于2026-06-16，3评论，1👍 | parking-lot，p2 |
| Issue | [#7890 Signal 出站 Markdown 原生样式](https://github.com/zeroclaw-labs/zeroclaw/issues/7890) | 创建于2026-06-17，2评论 | p3，渠道体验 |
| Issue | [#9786 格式错误 SOP.toml 被静默丢弃](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) | 创建于2026-08-06，5评论 | P1，risk:high |
| Issue | [#9901 未知 SOP 步骤被当正文且 validate 报有效](https://github.com/zeroclaw-labs/zeroclaw/issues/9901) | 创建于2026-08-10，2评论 | S1，工作流阻塞 |
| Issue | [#10891 Channel provenance 贯穿运行时准入](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) | 创建于2026-09-15，5评论 | in-progress，架构切片 |
| Issue | [#11912 记忆召回绕过 per-agent 隔离](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | 创建于2026-10-20，3评论 | 安全，跨 agent 泄露 |
| Issue | [#12143 MCP stdio 继承 daemon 全环境](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | 创建于2026-10-31，1评论 | S1，凭据泄露 |
| PR | [#12408 scoped HTTP credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) | 创建于2026-11-13，needs-author-action | size:XL，risk:high |
| PR | [#12322 升级 bundled SQLite 而不豁免 advisory](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) | 创建于2026-11-09，needs-author-action | risk:high，依赖安全 |
| PR | [#11572 ACP plan persistence failures](https://github.com/zeroclaw-labs/zeroclaw/pull/11572) | 创建于2026-10-06，needs-author-action | size:L，channel:acp |
| PR | [#12039 Web 配置表单 Save all 后刷新](https://github.com/zeroclaw-labs/zeroclaw/pull/12039) | 创建于2026-10-26 | risk:medium，size:L |
| PR | [#12316 SimpleX 消息/语音/加密通话](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | 创建于2026-11-09，Draft | size:XL，长期 Channel 扩展 |

**维护建议**：优先处理 S0/S1 安全与工作流阻塞项（#12922、#12773、#12143、#9901），同时为 `needs-author-action` 的大型 PR 明确作者响应时限；PR 评审容量和机械性变更快速通道应结合 [#12818](https://github.com/zeroclaw-labs/zeroclaw/issues/12818) 推进，否则待合并队列可能继续膨胀。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-03）

## 1. 今日速览

过去24小时 PicoClaw 共更新 Issues 2 条（新开/活跃 2，关闭 0）、PR 6 条（待合并 1，已合并/关闭 5），无新版本发布。整体活跃度**中等偏低**，呈现“历史 PR 清理 + 少量新提交”的维护型特征。主要推进集中在 QQ 频道能力与 WebSocket 认证修复，但关键 QQ 频道回归问题仍处于 OPEN/stale 状态。社区互动较弱，最高讨论量为 4 条评论，全部条目点赞数为 0，项目健康度暂评为**中等偏弱：有维护动作，但发布与关键修复闭环不足**。

## 2. 版本发布

今日无新版本发布，因此无新增破坏性变更或迁移注意事项。

## 3. 项目进展

| PR | 状态 | 进展与影响 |
|---|---|---|
| [#1555](https://github.com/sipeed/picoclaw/pull/1555)、[#1558](https://github.com/sipeed/picoclaw/pull/1558)、[#1559](https://github.com/sipeed/picoclaw/pull/1559) | CLOSED | 批量打包合并/关闭历史修复 PR，主要用于清理积压。具体修复是否已落地需追踪被引用 PR；从日报数据看，更多是积压治理动作。 |
| [#2363](https://github.com/sipeed/picoclaw/pull/2363) | CLOSED | 修复 WebSocket 认证并统一 header 大小写，属于频道认证稳定性修复。已关闭，但尚无 Release，用户侧需等待下一版本验证。 |
| [#1349](https://github.com/sipeed/picoclaw/pull/1349) | CLOSED | 增强 QQ 频道附件能力：支持 emoji 结构解析，支持语音、图片、视频、文件消息解析与回复，并优先使用 Markdown 回复。提升 QQ 频道功能完整性。 |
| [#3483](https://github.com/sipeed/picoclaw/pull/3483) | OPEN | 修复 DuckDuckGo 搜索结果中 snippet 与链接错位的问题，属于 Web 搜索质量修复，当前待审核合并。 |

**净进展判断**：QQ 频道附件能力和 WebSocket 认证稳定性有推进信号；Web 搜索 snippet 修复已有 PR 但未合并；历史 PR 关闭更多体现积压清理。由于今日无 Release，上述进展尚未转化为可下载版本，项目整体向前推进幅度有限。

## 4. 社区热点

- [#3472 QQ channel error 11241: resty v2.17.1 regression breaks botgo auth header](https://github.com/sipeed/picoclaw/issues/3472)  
  今日讨论最高：4 条评论、0 👍，状态 OPEN 且标记 stale。核心诉求是解决 `botgo v0.2.1 + resty v2.17.1` 兼容性回归导致 QQ 频道无法启动的问题。用户需要明确的依赖兼容矩阵、版本锁定方案或 botgo 升级路径，并建议增加依赖回归测试。

- [#3484 [Feature] Add AI/ML API as a named OpenAI-compatible provider](https://github.com/sipeed/picoclaw/issues/3484)  
  新开功能请求，0 评论。来自 AI/ML API 团队，希望将 aimlapi.com 作为命名 OpenAI-compatible provider 接入，让用户在 Web UI 中直接配置和选择模型。背后诉求是降低多模型聚合平台与 MCP 工具的接入成本。

- [#3483 fix(web): keep DuckDuckGo snippets with their results](https://github.com/sipeed/picoclaw/pull/3483)  
  新提交修复 PR，评论数据未展示。问题聚焦搜索结果 snippet 与 URL 错配，影响搜索问答准确性。

**社区观察**：无高赞或高反应条目，最高评论仅 4 条，全部 👍 为 0，说明当前社区投票与讨论信号偏弱。

## 5. Bug 与稳定性

| 问题 | 严重程度 | 状态 | 说明 |
|---|---|---|---|
| [#3472](https://github.com/sipeed/picoclaw/issues/3472) QQ 频道 error 11241 | **高** | OPEN / stale | `resty v2.17.1` 回归破坏 `botgo v0.2.1` 的 auth header，导致 QQ 频道启动失败。属于直接影响频道可用性的回归问题。当前数据中未见直接 fix PR；#2363 虽涉及认证/header，但根因不同，不能视为已修复。 |
| [#3483](https://github.com/sipeed/picoclaw/pull/3483) DuckDuckGo snippet 错位 | **中** | OPEN PR | 当首个结果无 snippet 时，后续结果文本可能挂到前一个 URL 下，影响搜索结果可信度与问答准确性。已有修复 PR，待审核。 |
| [#2363](https://github.com/sipeed/picoclaw/pull/2363) WebSocket 认证与 header 大小写 | 已关闭待验证 | CLOSED | 修复频道 WebSocket 认证和 header casing 问题，有助于认证稳定性；但无 Release，需下一版本验证。 |

## 6. 功能请求与路线图信号

- [#3484](https://github.com/sipeed/picoclaw/issues/3484) **AI/ML API 命名 Provider**：请求将 AI/ML API 作为 OpenAI-compatible provider 内置。该需求实现成本可能为中低，但涉及供应商中立性、维护责任和文档策略；当前无实现 PR，属于需 triage 的路线图候选。
- [#1349](https://github.com/sipeed/picoclaw/pull/1349) **QQ 附件能力增强**：已关闭，若相关代码进入主分支，可能随下一版本成为 QQ 渠道亮点。
- [#3483](https://github.com/sipeed/picoclaw/pull/3483) **Web 搜索 snippet 修复**：适合作为 patch 级修复纳入下一维护版本。
- [#3472](https://github.com/sipeed/picoclaw/issues/3472) **依赖兼容性修复**：虽为 Bug，但应作为下一版本优先级最高的稳定性事项处理。

**综合判断**：下一版本更可能是维护/patch 版本，优先包含 #3472 的依赖兼容修复与 #3483 的搜索修复；#3484 是否纳入取决于维护者对第三方命名 Provider 的接受标准；QQ 附件增强若已合入，则可能成为渠道功能增量。

## 7. 用户反馈摘要

基于 Issue/PR 摘要，未获取完整评论全文，可提炼如下：

- **QQ 频道用户痛点**：[#3472](https://github.com/sipeed/picoclaw/issues/3472) 反映依赖升级导致频道启动失败，错误为 `11241 Authorization header format error`。真实场景是 QQ 机器人生产使用受依赖回归直接影响，用户需要快速修复和兼容性保障。
- **多模型聚合接入诉求**：[#3484](https://github.com/sipeed/picoclaw/issues/3484) 提出 AI/ML API 用户希望直接在 Web UI 中选择命名 Provider，使用 10,000+ 模型与 MCP 工具。诉求偏向配置体验和生态接入。
- **Web 搜索准确性**：[#3483](https://github.com/sipeed/picoclaw/pull/3483) 显示 DuckDuckGo 结果 snippet 与链接错位会影响搜索结果展示，用户侧表现为信息错配。
- **QQ 附件场景需求**：[#1349](https://github.com/sipeed/picoclaw/pull/1349) 支持 emoji、语音、图片、视频、文件等附件，说明 QQ 频道用户对富媒体消息处理有明确需求。
- **满意度信号**：今日条目点赞均为 0，无正向反馈数据，无法判断满意度；不满意点主要集中在依赖回归导致频道不可用、搜索结果错位。

## 8. 待处理积压

| 条目 | 状态与积压情况 | 维护建议 |
|---|---|---|
| [#3472](https://github.com/sipeed/picoclaw/issues/3472) | OPEN / stale；创建于 2026-11-23，更新于 2026-12-01，4 条评论，影响 QQ 频道启动 | **优先处理**：确认锁定 `resty v2.6.0`、升级 botgo 或调整依赖约束，并补充回归测试。 |
| [#3483](https://github.com/sipeed/picoclaw/pull/3483) | OPEN；2026-12-02 新提交，待 review | 明确 review SLA，若验证通过可作为 patch 合并。 |
| [#3484](https://github.com/sipeed/picoclaw/issues/3484) | OPEN；2026-12-02 新开，0 评论 | 尽快 triage，给出第三方命名 Provider 的接受/拒绝标准，避免供应商请求长期悬置。 |

**历史积压信号**：[#1555](https://github.com/sipeed/picoclaw/pull/1555)、[#1558](https://github.com/sipeed/picoclaw/pull/1558)、[#1559](https://github.com/sipeed/picoclaw/pull/1559)、[#2363](https://github.com/sipeed/picoclaw/pull/2363)、[#1349](https://github.com/sipeed/picoclaw/pull/1349) 均创建于 2026-03/04，至 2026-12-02 才关闭，积压约 8–9 个月。虽然今日完成清理，但反映 PR review 吞吐与长期积压治理仍需加强。

**健康度结论**：项目今日有维护清理和功能修复推进，但无 Release、关键回归未闭环、社区互动弱，健康度中等偏弱。若 #3472 快速修复并发布 patch，同时推动 #3483 合并，项目健康度可明显改善。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报（2026-12-03）

> 数据口径：过去 24 小时。PR 评论数字段在数据中为 `undefined`，PR 侧热点主要参考展示顺序、`size/*` 标签与关联 Issue 判断。

## 1. 今日速览

- 过去 24 小时 Issues 更新 **16 条**（新开/活跃 13，关闭 3），PR 更新 **37 条**（待合并 33，合并/关闭 4），**无新版本发布**。
- 社区活跃度评估为 **高**：新开/活跃 Issue 占比 81.3%，但 PR 待合并占比 **89.2%**，合并/关闭仅 **10.8%**，审查与合并吞吐是当前主要瓶颈。
- 今日讨论集中在 **Code Mode 子代理上下文隔离、插件热重载、企业版上游整合、Feishu @all 过滤、Web UI/UX**。
- 可确认的关闭进展以 **#7937 workspace zip 上传安全修复** 和若干 UI 缺陷闭环为主；核心功能推进有限，33 条 PR 仍待审查。
- 整体健康度：社区参与和贡献意愿活跃，但运行时稳定性、兼容性边界与长期 PR 积压需优先关注。

## 2. 版本发布

今日无新版本发布；无破坏性变更与迁移注意事项可报告。

## 3. 项目进展

| 条目 | 状态 | 进展与影响 |
|---|---|---|
| [#7937](https://github.com/agentscope-ai/QwenPaw/pull/7937) `fix(workspace): stop prefix-matching the workspace root when validating zip uploads` | CLOSED | 修复 zip 上传校验中使用字符串前缀匹配导致的工作区根目录校验绕过风险，属于安全向修复；该 PR 从创建到关闭周期约 71 天。 |
| [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017) / [#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) 会话区重合 | CLOSED | 同一问题的重复反馈已关闭，属于 Web UI 布局缺陷闭环。 |
| [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) 长文本/表格右侧文字遮挡 | CLOSED | 模型输出超长文本或表格时的显示遮挡问题已关闭；相关 Markdown 表格渲染修复 PR [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) 仍在待审。 |

数据概览显示今日 PR 合并/关闭共 4 条，但明细中仅展示 #7937 一条，其余 3 条无法逐条评估。整体看，今日项目推进以 **安全修复与 UI 缺陷闭环** 为主，核心功能合并有限；待审 PR 中 [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)（决策模型 provider 修复）、[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)（Feishu @all 过滤）、[#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023)（Markdown 表格渲染）若合并，将补强配置、IM 集成与前端渲染。

## 4. 社区热点

| 热点 | 数据 | 背后诉求 |
|---|---|---|
| [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) Code Mode 子代理泄漏父级 `_execution_toolkit`，`run_code` 报 `ToolNotFoundError` | 8 评论，0 👍 | 多代理/子代理场景下的上下文隔离与执行工具链正确性，属于高影响运行时缺陷。 |
| [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 企业版 Platform-Worker 实现及上游整合建议 | 4 评论，1 👍 | 企业用户已有可运行实现并部署，希望明确扩展接口、上游贡献路径与 PR 拆分方式，路线图信号强。 |
| [#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) 希望增加 @所有人或 @ALL 过滤能力 | 3 评论，0 👍 | Feishu/钉钉等 IM 群通知噪声问题；已有 PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) 尝试默认忽略 @all。 |
| [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) 插件热重载后当前轮工具不可用 | 3 评论，0 👍 | 插件生命周期与工具注册一致性，影响热更新场景下的连续任务执行。 |
| PR 体量热点：[#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935)、[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) 均为 `size/XXL`，[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 为 `size/XL` | PR 评论数缺失 | 本地 llama-server、媒体处理、控制台 GPU/自动更新等大功能进入审查队列，合并周期可能较长。 |

社区讨论集中在“多代理/插件运行时正确性”和“企业/IM 集成扩展性”。相比新功能，用户更关注 **稳定性、可扩展接口与群机器人可控性**。

## 5. Bug 与稳定性

| 严重程度 | 问题 | 影响 | 是否已有 fix PR |
|---|---|---|---|
| 高 | [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) 子代理继承父级 `_execution_toolkit`，`run_code` 失败 | Code Mode 子代理任务不可执行，破坏多代理编排 | 未发现直接 fix PR |
| 高 | [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) 插件热重载后当前轮工具全部失效 | 热更新后当前对话轮次工具不可用，下一轮才恢复 | 未发现直接 fix PR |
| 高 | [#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) 同一轮连续 MCP 调用后上下文超限，任务中断 | 大数据量工具结果连续返回时触发 `MODEL_CONTEXT_LENGTH_EXCEEDED` | 未发现直接 fix PR |
| 高 | [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) decision-model 槽位 UI 接受任意 provider，但 resolver 硬编码白名单 | 决策模型配置被运行时拒绝，JEV 静默退化为 fail-closed 审批 | 已有 [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)，声明 Fixes #9002 |
| 中 | [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) pre-1980 skill 文件导致备份失败 | ZIP 写入器不支持 1980 年前时间戳，备份任务删除临时归档 | 未发现直接 fix PR |
| 中 | [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) 项目名含 `[lang]`、`#docs`、`!notes` 等模式字符时 Git 排除失效 | Mission 报告排除就绪，但 `git check-ignore` 失败 | 未发现直接 fix PR |
| 中 | [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) 旧版 `chats.json` 无时区时间戳破坏会话查找与补全 | offset-naive 与 offset-aware 时间比较抛 `TypeError` | 未发现直接 fix PR |
| 中 | [#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015) Browser waits 将显式 `timeout=0` 替换为 30 秒默认值 | 零超时语义被破坏，等待行为不符合调用方预期 | 未发现直接 fix PR |
| 低/已关闭 | [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017) / [#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) 会话区重合 | 重复 UI 布局问题，已关闭 | 已关闭 |
| 低/已关闭 | [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) 长文本/表格右侧遮挡 | 已关闭；相关渲染修复 PR [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) 待审 | 已关闭，相关 PR 待审 |

稳定性风险最高的是 **子代理执行上下文隔离、插件热重载生命周期、MCP 连续调用上下文膨胀**；配置与历史数据兼容性 Bug 多为中低严重度，但会持续消耗用户信任。

## 6. 功能请求与路线图信号

- **Feishu @all 过滤**：[#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) 已有对应 PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)，在 Advanced Settings 中默认开启 `Ignore @all`。该需求明确、实现范围小，**较可能进入下一版本**。
- **决策模型 provider 扩展**：[#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) 请求接入国产决策模型 zleap；[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) 暴露 provider 白名单问题。现有 PR [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021) 先支持阿里云 Token Plan，zleap 尚无 PR，短期可能先完善 provider 能力校验与白名单机制。
- **WebRouter 作为 `web_search` provider**：[#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947) 由 WebRouter 维护者主动提案。当前无可见 PR，属于生态扩展型需求，需评估搜索路由抽象与依赖引入，处于早期讨论阶段。
- **Web UI/UX 专项优化**：[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) 提出系统性 UI/UX 重构诉求。近期 Console 相关 PR 密集，如 [#9011](https://github.com/agentscope-ai/QwenPaw/pull/9011) Android 键盘 Enter、[#9010](https://github.com/agentscope-ai/QwenPaw/pull/9010) 代码只读高亮、[#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008) 每小时记忆调度、[#9012](https://github.com/agentscope-ai/QwenPaw/pull/9012) Hub 管理员备注、[#8982](https://github.com/agentscope-ai/QwenPaw/pull/8982) 插件发布链接修复。短期更像小步优化，系统性重构尚未立项。
- **企业版 Platform-Worker 上游整合**：[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 是路线图级信号，涉及通用扩展接口、模块边界与 PR 拆分；当前无可见 PR，周期预计较长。
- **已开 PR 的功能信号**：[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 控制台本地引擎/GPU/自动更新、[#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) 接管运行中的 llama-server、[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) 媒体省略与高截图保留、[#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009) 中文受保护执行契约。这些 PR 体量较大或影响面较广，需排期审查。

## 7. 用户反馈摘要

- **UI/UX 是最大负面反馈**：[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) 集中吐槽组件风格不统一、小屏适配差、会话切换无响应/无加载动画、记忆/向量/重排模型配置分散。叠加 [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017)/[#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018)/[#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) 等布局与遮挡问题，说明前端体验已成为用户留存痛点。
- **IM 群机器人噪声治理需求明确**：[#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) 反映 Feishu/钉钉群中 @all 通知会误触发 agent，用户希望默认可过滤；PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) 已响应。
- **复杂任务连续性仍不稳**：[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) 子代理执行失败、[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) 插件热重载当前轮失效、[#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) MCP 连续调用上下文超限，均直接影响长任务与多工具编排。
- **企业用户认可项目但需要扩展边界**：[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 用户基于 `v2.2.2.post1` 构建企业版并已实际部署，希望维护团队 Review 上游整合方案。这是正向采用信号，也暴露通用扩展接口不足。
- **配置 UI 与运行时校验不一致、历史兼容性不足**：[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) 决策模型白名单、[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) 旧时间戳、[#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) pre-1980 备份、[#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) 模式字符项目名、[#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015) `timeout=0` 被覆盖，均属于边界条件处理不完整。
- **正向社区信号**：WebRouter 维护者主动提案 [#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947)；[#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007)、[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) 等 first-time-contributor PR 出现，说明外部贡献意愿活跃。

## 8. 待处理积压

| 条目 | 类型/状态 | 周期 | 关注理由 |
|---|---|---|---|
| [#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) @all 过滤 | Issue OPEN，3 评论 | 创建 2026-09-23，约 71 天 | 需求明确且已有 PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)，建议推动审查合并。 |
| [#8445](https://github.com/agentscope-ai/QwenPaw/pull/8445) MCP discover 404/-32601 回退 | PR OPEN，`size/S` | 创建 2026-10-27，约 37 天 | 影响旧版 streamable-HTTP MCP 服务兼容性，长期未合并。 |
| [#8501](https://github.com/agentscope-ai/QwenPaw/pull/8501) CLI 环境变量默认脱敏 | PR OPEN，`size/S` | 创建 2026-10-29，约 35 天 | 涉及 `env list`/`env set` 明文泄露风险，安全/隐私优先级应提高。 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 控制台本地引擎/GPU/自动更新 | PR OPEN，`size/XL` | 创建 2026-11-09，约 24 天 | 功能块较大，依赖 #8649/#8647，审查排期需明确。 |
| [#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) MCP 连续调用上下文超限 | Issue OPEN，2 评论 | 创建 2026-11-18，约 15 天 | 高影响稳定性问题，复杂任务中断，目前未见 fix PR。 |
| [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) Web UI/UX 专项优化 | Issue OPEN，2 评论 | 创建 2026-11-19，约 14 天 | 用户反馈强烈，涉及系统性体验问题，需产品/前端排期响应。 |
| [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 企业版 Platform-Worker 上游整合 | Issue OPEN，4 评论，1 👍 | 创建 2026-11-27，约 6 天 | 路线图级技术评审，建议维护团队尽快给出接口边界与 PR 拆分意见。 |
| [#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) / [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) | PR OPEN，`size/XXL` | 创建 2026-11-26，约 7 天 | 体量大、影响面广，需提前安排审查资源，避免长期悬挂。 |
| [#7937](https://github.com/agentscope-ai/QwenPaw/pull/7937) | PR CLOSED | 创建 2026-09-22，关闭 2026-12-02，约 71 天 | 已闭环，但长周期说明安全类小 PR 也可能审查滞后，建议优化 review SLA。 |

**维护建议优先级**：优先处理高影响运行时缺陷 #8954、#9005、#8802；推动已有明确修复的 #9002/#9021 与 #7945/#9022 合并；对 UI/UX #8817 和企业版 #8959 给出阶段性响应，以降低社区对“反馈多、闭环慢”的感知。

</details>

<details>
<summary><strong>hermes-agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# hermes-agent 项目动态日报｜2026-12-03

> 数据口径：基于给定过去 24 小时 Issues/PR 各 500 条更新中的 Top 30 Issues 与 Top 20 PRs，以及最新 Release 信息。PR 评论数未提供，PR 热度按可见列表与主题归纳；部分 Issue 的 fix PR 关联可能未被样本覆盖。  
> 仓库：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

## 1. 今日速览

- 过去 24 小时 Issues 与 PR 均更新 **500 条**，项目活跃度极高；但 Issues 新开/活跃 **386**、关闭 **114**，PR 待合并 **368**、已合并/关闭 **132**，评审与 triage 压力明显。
- 最新发布 **v0.23.6** 为补丁稳定版，汇总 v0.23.5 以来约 **586 个 PR**，覆盖 GitHub Release/CLI/安装器、Microsoft Store、Docker 与 Hermes Cloud；完整整理版说明推迟至 v0.24.0。
- 今日可见的已关闭 PR 主要集中在**插件目录生态扩容**，而核心稳定性问题仍集中在更新失败、上下文压缩、多 profile、网关性能与平台连接可靠性。
- 社区讨论热度最高的是文档链/压缩架构 RFC、更新失败“半应用安装”痛点簇、Desktop 压缩后消息重复等，反映用户对**可恢复性、数据一致性与长期会话稳定性**高度关注。
- 整体健康度评估：**社区活跃、发布节奏稳定，但待合并 PR 与高影响 P1/P2 积压偏多，维护者评审吞吐是当前主要瓶颈**。

## 2. 版本发布

### v0.23.6｜[Release 链接](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

- **发布日期**：2026-12-01。
- **版本类型**：Patch release。
- **更新内容**：将 v0.23.5 以来约 **586 个已合并 PR** 汇总为稳定发布，面向 GitHub Release（CLI 与安装器）、Microsoft Store 应用、Docker 和 Hermes Cloud。完整 curated notes 将随 **v0.24.0** 提供。
- **破坏性变更**：官方 Release note **未披露**破坏性变更。
- **迁移注意事项**：官方未给出特殊迁移步骤；按补丁版处理。但结合今日仍活跃的更新失败痛点簇 [#125437](https://github.com/NousResearch/hermes-agent/issues/125437)，建议多 profile、Windows Store、Docker/Cloud 用户在升级前备份配置与 `state.db`，并重点验证更新后插件依赖、Desktop/Gateway 启动与连接恢复路径。

## 3. 项目进展

今日 PR 侧共 **132 条合并/关闭**，Issue 侧 **114 条关闭**。可见关闭 PR 以插件目录与集成为主，核心稳定性修复仍有较多待合并项。

### 今日可见的重要已关闭/合并 PR

| PR | 状态 | 推进内容 | 影响 |
|---|---|---|---|
| [#161119](https://github.com/NousResearch/hermes-agent/pull/161119) | CLOSED | 插件目录 Twring 0.2.0，新增手机审批等能力 | 增强插件生态与移动端审批场景 |
| [#160939](https://github.com/NousResearch/hermes-agent/pull/160939) | CLOSED | 新增 SourceBook：来源 grounded 研究笔记与 8 格式 Studio | 扩展 Desktop 研究与内容工作流 |
| [#160891](https://github.com/NousResearch/hermes-agent/pull/160891) | CLOSED | 新增 Hermes Media Carry 插件 | 补齐媒体消息输出可靠性 |
| [#160825](https://github.com/NousResearch/hermes-agent/pull/160825) | CLOSED | 新增 Passbolt secret source | 强化密钥源与 `passbolt://` 解析 |
| [#160612](https://github.com/NousResearch/hermes-agent/pull/160612) | CLOSED | 新增 hunk-consent-guard | 面向代码修改的同意/防护能力 |
| [#160596](https://github.com/NousResearch/hermes-agent/pull/160596) | CLOSED | 新增 hermes-linear | 接入 Linear 工作流 |
| [#160233](https://github.com/NousResearch/hermes-agent/pull/160233) | CLOSED | 新增 proactive-hermes | 主动式个人助理/邮件日历等场景 |
| [#159865](https://github.com/NousResearch/hermes-agent/pull/159865) | CLOSED | grounder 升级至 0.11.1 | 插件依赖与能力更新 |

### 今日关闭的高影响 Issue

- [#156978](https://github.com/NousResearch/hermes-agent/issues/156978) P1：Gateway 路由重写持有 `state.db` 写锁 20–35 秒，已关闭。
- [#134469](https://github.com/NousResearch/hermes-agent/issues/134469) P1：`hermes update` 重建运行时 venv 时丢失插件依赖，已关闭。
- [#160281](https://github.com/NousResearch/hermes-agent/issues/160281) P1：空闲 Gateway 高 CPU、高磁盘读取，已关闭。
- [#157356](https://github.com/NousResearch/hermes-agent/issues/157356) P1：Windows 下 `whoami.exe` 解析错误导致 Gateway 启动失败，已关闭。
- [#151485](https://github.com/NousResearch/hermes-agent/issues/151485) P2：Dashboard `/api/profiles` 重复解析导致 CPU 占用过高，已关闭。

**进展判断**：项目在插件生态与集成覆盖面上明显前进，v0.23.6 也完成了大规模稳定汇总；但今日可见的核心功能合并有限，Desktop 修复与性能修复多处于待合并状态，如 [#162988](https://github.com/NousResearch/hermes-agent/pull/162988)、[#162976](https://github.com/NousResearch/hermes-agent/pull/162976)、[#135507](https://github.com/NousResearch/hermes-agent/pull/135507)。

## 4. 社区热点

### Issue 讨论热点

| Issue | 评论/点赞 | 主题与诉求 |
|---|---:|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | 109 / 0 | RFC：文档链基质的网络、读取、治理与压缩。长篇架构讨论，关注持久记录在会话压缩后仍可恢复与重读。 |
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) | 23 / 1 | 更新失败导致“半应用安装”，无产品内恢复路径；提到 5 种机制、15 个 Discord 线程，属于高痛感运维问题。 |
| [#123985](https://github.com/NousResearch/hermes-agent/issues/123985) | 19 / 0 | Desktop 在就地压缩后重复渲染会话最早消息，涉及显示层与数据一致性。 |
| [#89412](https://github.com/NousResearch/hermes-agent/issues/89412) | 14 / 1 | MCP OAuth 对不主动返回 401 的服务器不触发，如 Gmail MCP，影响远程工具接入。 |
| [#21587](https://github.com/NousResearch/hermes-agent/issues/21587) | 13 / 5 | Telegram Guest Bots、Bot-to-Bot、贴纸与聊天自动化，点赞最高，反映平台级多代理协作诉求。 |
| [#146428](https://github.com/NousResearch/hermes-agent/issues/146428) | 13 / 0 | cron 在 multiplexed profiles 下解析 home-target 失败后永久静默卡住。 |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) | 12 / 0 | WhatsApp Baileys bridge 因过期 Web 版本 HTTP 405，配对失败。 |
| [#96692](https://github.com/NousResearch/hermes-agent/issues/96692) | 12 / 0 | 统一 slash-command 注册表与执行契约，跨 CLI/Gateway/TUI/Desktop 一致化。 |

### PR 侧活跃主题

PR 评论数未提供，但可见开放 PR 以插件目录提交为主：[#161573](https://github.com/NousResearch/hermes-agent/pull/161573) Librarian 记忆提供方、[#161503](https://github.com/NousResearch/hermes-agent/pull/161503) A2A UI、[#161436](https://github.com/NousResearch/hermes-agent/pull/161436) palate 0.6.0、[#162671](https://github.com/NousResearch/hermes-agent/pull/162671) approved-send、[#162689](https://github.com/NousResearch/hermes-agent/pull/162689) Telegram 语音 Mini App、[#160578](https://github.com/NousResearch/hermes-agent/pull/160578) QuantSet MCP/金融技能。  
**分析**：插件目录正在成为社区贡献主入口；但核心平台诉求（统一命令、MCP OAuth、Telegram 平台能力）仍缺少明确实现 PR。

## 5. Bug 与稳定性

按严重程度与影响面整理今日活跃/更新 Bug。以下 P1/P2 项在提供数据中多数**未见明确直接关联 fix PR**；Desktop 相关候选修复见 [#162988](https://github.com/NousResearch/hermes-agent/pull/162988)、[#162976](https://github.com/NousResearch/hermes-agent/pull/162976)。

| 严重度 | Issue | 状态 | 问题 | 关联修复信号 |
|---|---|---|---|---|
| P1 | [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) | OPEN | 更新失败后半应用安装，打印原始错误且无产品内恢复 | 未见明确 fix PR；v0.23.6 更新路径仍需重点验证 |
| P1 | [#149057](https://github.com/NousResearch/hermes-agent/issues/149057) | OPEN | `context_compression_timeout` 自动重置后，长期 bot 会话被搁浅，UI 持续显示旧内容 | 未见明确 fix PR |
| P2 | [#123985](https://github.com/NousResearch/hermes-agent/issues/123985) | OPEN | Desktop 压缩后重复渲染最早消息，`messages` 中存在两条显示行 | 未见直接 fix PR |
| P2 | [#89412](https://github.com/NousResearch/hermes-agent/issues/89412) | OPEN | MCP OAuth 仅被动触发，部分服务器永不发起挑战 | 未见直接 fix PR |
| P2 | [#146428](https://github.com/NousResearch/hermes-agent/issues/146428) | OPEN | cron 投递 lane 抛 `UnscopedSecretError` 后永久静默卡住 | 未见直接 fix PR |
| P2 | [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) | OPEN | WhatsApp bridge HTTP 405，QR 配对无法完成 | 未见直接 fix PR |
| P2 | [#156504](https://github.com/NousResearch/hermes-agent/issues/156504) | OPEN | Telegram `getFile/send_voice` 在 stale pooled connection 上重试超时 | 未见直接 fix PR |
| P2 | [#143333](https://github.com/NousResearch/hermes-agent/issues/143333) | OPEN | `profile rename` 后本地聊天 `profile_mismatch`，`migrate-identity` 不修复 | 未见直接 fix PR |
| P2 | [#155028](https://github.com/NousResearch/hermes-agent/issues/155028) | OPEN | heartbeat poller 每 5 秒全扫 `state_meta`，gated cron 留下空会话与策略回执 | 未见直接 fix PR |
| P2 | [#138105](https://github.com/NousResearch/hermes-agent/issues/138105) | OPEN | multiplex cron ticker 每 60 秒 O(profiles) 重解析配置，饿死 Discord heartbeat | 未见直接 fix PR |
| P2 | [#148389](https://github.com/NousResearch/hermes-agent/issues/148389) | OPEN | Windows 上 kanban worker 启动即挂起，不发起模型请求 | 未见直接 fix PR |
| P2 | [#93592](https://github.com/NousResearch/hermes-agent/issues/93592) | OPEN | `background_review` 忽略 auxiliary `fallback_chain`，主 provider 失败后静默失败 | 未见直接 fix PR |

**已关闭稳定性项**：今日关闭了多个 P1/P2 性能与更新问题，包括 [#156978](https://github.com/NousResearch/hermes-agent/issues/156978)、[#134469](https://github.com/NousResearch/hermes-agent/issues/134469)、[#160281](https://github.com/NousResearch/hermes-agent/issues/160281)、[#157356](https://github.com/NousResearch/hermes-agent/issues/157356)、[#142144](https://github.com/NousResearch/hermes-agent/issues/142144)、[#151485](https://github.com/NousResearch/hermes-agent/issues/151485)、[#80280](https://github.com/NousResearch/hermes-agent/issues/80280)。这是积极信号，但具体修复版本在样本中未完全展开。

## 6. 功能请求与路线图信号

### 较可能进入近期插件目录/版本的能力

| 方向 | 信号 | 判断 |
|---|---|---|
| 记忆提供方扩展 | [#161573](https://github.com/NousResearch/hermes-agent/pull/161573) 新增 Librarian memory provider | 已有 PR，若审核通过可较快进入插件目录 |
| A2A 控制台 | [#161503](https://github.com/NousResearch/hermes-agent/pull/161503) hermes-a2a-ui | 已有 PR，指向多代理可视化运维 |
| 主动式个人助理 | [#160233](https://github.com/NousResearch/hermes-agent/pull/160233) proactive-hermes 已关闭 | 邮件、日历、Slack、Linear 等主动提醒场景 |
| 审批式外发消息 | [#162671](https://github.com/NousResearch/hermes-agent/pull/162671) approved-send | 已有 PR，强调 owner-approved outbound |
| Telegram 语音入口 | [#162689](https://github.com/NousResearch/hermes-agent/pull/162689) hermes-telegram-talk | 已有 PR，面向 owner-only Mini App |
| 密钥源/安全集成 | [#160825](https://github.com/NousResearch/hermes-agent/pull/160825) Passbolt 已关闭；[#107700](https://github.com/NousResearch/hermes-agent/issues/107700) 讨论 broker-neutral 密钥权威 | 安全集成持续升温，但核心契约仍需决策 |

### 路线图级但短期落地概率较低的请求

- [#96692](https://github.com/NousResearch/hermes-agent/issues/96692) 统一 slash-command 注册表：跨所有产品面的一致执行契约，标注 `needs-decision`，未见实现 PR。
- [#64890](https://github.com/NousResearch/hermes-agent/issues/64890) 将 `POST /v1/runs` 的 per-run metadata 传播到 MCP `tools/call`：对多租户/审计很重要，但未见实现 PR。
- [#33638](https://github.com/NousResearch/hermes-agent/issues/33638) 项目级 MEMORY.md 过滤：长期记忆与 cwd/project 上下文隔离，未见实现 PR。
- [#91057](https://github.com/NousResearch/hermes-agent/issues/91057) 导入 Chrome/Arc/Brave/Edge/Firefox 浏览器 profile/cookies：认证浏览器工作流需求强，但涉及安全边界，未见实现 PR。
- [#21587](https://github.com/NousResearch/hermes-agent/issues/21587) Telegram Guest Bots/Bot-to-Bot/贴纸/自动化：点赞最高，但属于平台级核心能力，未见实现 PR。

**下一版本信号**：v0.24.0 将承载 v0.23.5→v0.23.6 窗口的完整 curated notes；短期更可能看到**插件目录扩容、Desktop 可观测性修复、安全依赖升级**，而统一命令、MCP 元数据、项目级记忆等仍需产品决策。

## 7. 用户反馈摘要

- **更新与恢复体验是最大不满点**：用户不是只遇到单点失败，而是更新后半应用、Desktop 启动即关闭、venv 缺依赖、git partial-clone 等组合故障；错误原始暴露且无产品内恢复路径，导致 Discord 中反复手工救火。[#125437](https://github.com/NousResearch/hermes-agent/issues/125437)
- **长期会话与压缩一致性受质疑**：Desktop 压缩后重复显示最早消息、自动重置后旧会话内容持续显示，用户会怀疑数据是否重复写入或状态是否损坏。[#123985](https://github.com/NousResearch/hermes-agent/issues/123985)、[#149057](https://github.com/NousResearch/hermes-agent/issues/149057)
- **多 profile / 多实例是高频使用场景，也是高频故障源**：profile rename 后聊天 `profile_mismatch`、Group Chat 在非创建 profile 视图消失、cron 在 multiplexed profiles 下静默卡住、Dashboard 与 Gateway 在 10+ profile 下 CPU/IO 飙高。[#143333](https://github.com/NousResearch/hermes-agent/issues/143333)、[#150690](https://github.com/NousResearch/hermes-agent/issues/150690)、[#146428](https://github.com/NousResearch/hermes-agent/issues/146428)、[#138105](https://github.com/NousResearch/hermes-agent/issues/138105)
- **平台连接可靠性仍是跨平台痛点**：Telegram stale pooled connection 导致语音/图片丢失，WhatsApp Baileys 版本过期导致 405，MCP OAuth 对 Gmail 类服务器不触发，Windows 下 `whoami`/kanban worker 启动异常。[#156504](https://github.com/NousResearch/hermes-agent/issues/156504)、[#73700](https://github.com/NousResearch/hermes-agent/issues/73700)、[#89412](https://github.com/NousResearch/hermes-agent/issues/89412)、[#157356](https://github.com/NousResearch/hermes-agent/issues/157356)、[#148389](https://github.com/NousResearch/hermes-agent/issues/148389)
- **插件生态贡献意愿强**：大量 catalog PR 由仓库所有者自行提交并披露 pin/权限/网络行为，说明社区愿意把 Hermes 当作可扩展个人 AI 助手平台；但插件依赖在 `hermes update` 后丢失等问题会削弱信任。[#161573](https://github.com/NousResearch/hermes-agent/pull/161573)、[#160825](https://github.com/NousResearch/hermes-agent/pull/160825)、[#134469](https://github.com/NousResearch/hermes-agent/issues/134469)

## 8. 待处理积压

当前待合并 PR **368**、新开/活跃 Issue **386**，积压压力较大。以下为长期未关闭且影响面较大的条目，建议维护者优先 triage/分级：

| 条目 | 创建时间 | 状态/标签 | 积压原因与提醒 |
|---|---|---|---|
| [#21587](https://github.com/NousResearch/hermes-agent/issues/21587) Telegram Guest Bots 等 | 2026-05-08 | OPEN，P3，13 评论，5👍 | 社区高赞平台能力，长期未落地；需明确是否进入核心路线图 |
| [#33638](https://github.com/NousResearch/hermes-agent/issues/33638) 项目级记忆过滤 | 2026-05-28 | OPEN，P3 | 与记忆/隐私/多项目场景相关，缺少实现 PR |
| [#64890](https://github.com/NousResearch/hermes-agent/issues/64890) MCP per-run metadata | 2026-07-15 | OPEN，P3 | 多租户与审计关键，长期无实现信号 |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) WhatsApp bridge 405 | 2026-07-29 | OPEN，P2 | 平台配对不可用，影响实际消息通道 |
| [#89412](https://github.com/NousResearch/hermes-agent/issues/89412) MCP OAuth 不触发 | 2026-08-18 | OPEN，P2 | Gmail MCP 等真实场景受阻，需协议层修复 |
| [#91057](https://github.com/NousResearch/hermes-agent/issues/91057) 导入浏览器 profile/cookies | 2026-08-20 | OPEN，P2 | 安全边界复杂，缺少设计结论 |
| [#93592](https://github.com/NousResearch/hermes-agent/issues/93592) background_review fallback 失效 | 2026-08-24 | OPEN，P2，needs-repro | 静默失败影响后台审查可靠性 |
| [#96692](https://github.com/NousResearch/hermes-agent/issues/96692) 统一 slash-command 契约 | 2026-08-27 | OPEN，P3，needs-decision | 跨产品面一致性关键，但需架构决策 |
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) 更新失败半应用安装 | 2026-09-27 | OPEN，P1 | 高痛感、多机制、跨平台，建议作为稳定性专项 |
| [#135507](https://github.com/NousResearch/hermes-agent/pull/135507) Chrome 隐藏标签保活 | 2026-10-09 | OPEN，P2 | 浏览器自动化重要修复，PR 已开放较久 |

**维护建议**：优先处理 P1 更新恢复与压缩会话一致性；对 368 条待合并 PR 建立插件目录与核心代码的分流评审队列；对长期高赞功能请求给出“纳入/不纳入/需 RFC”的明确状态，降低社区不确定性。

</details>

<details>
<summary><strong>AstrBot</strong> — <a href="https://github.com/AstrBotDevs/AstrBot">AstrBotDevs/AstrBot</a></summary>

# AstrBot 项目动态日报（2026-12-03）

## 1. 今日速览

过去 24 小时 AstrBot 保持高活跃：Issues 更新 17 条（新开/活跃 15、关闭 2），PR 更新 53 条（待合并 32、已合并/关闭 21），无新 Release。维护吞吐较强，但待合并 PR 占比约 60.4%，积压压力仍高。今日工作重心是 v4.30.2 补丁准备、v4.30 回归修复与安全加固；社区焦点集中在插件/核心隔离 RFC、Agent 工具可靠性和权限边界。健康度评估：**活跃度高、修复响应快，但 Issue 关闭率仅约 11.8%，启动迁移冲突与权限绕过需优先处理**。

## 2. 版本发布

今日无新 Release。发布准备方面，[#11606](https://github.com/AstrBotDevs/AstrBot/pull/11606) 已准备 v4.30.2 以替换撤回的 v4.30.1，并回退 `faiss-cpu>=1.12.0` 相关依赖升级，避免影响旧自更新流程；[#11605](https://github.com/AstrBotDevs/AstrBot/pull/11605) 的 v4.30.1 版本 bump 已关闭/被替换。正式版本尚未出现在 Releases，迁移注意事项以最终发布说明为准。

## 3. 项目进展

今日 21 条 PR 合并/关闭，整体属于“稳定性修复周”而非功能推进周，重点推进如下：

- **发布与版本控制**：[#11606](https://github.com/AstrBotDevs/AstrBot/pull/11606) 准备 v4.30.2，回退依赖升级并同步版本；[#11605](https://github.com/AstrBotDevs/AstrBot/pull/11605) v4.30.1 bump 被替换，反映发布流程在主动纠偏。
- **安全加固**：[#11600](https://github.com/AstrBotDevs/AstrBot/pull/11600) 完整脱敏 Provider 错误中的 Bearer token；[#11011](https://github.com/AstrBotDevs/AstrBot/pull/11011) 拒绝插件资产 token 用于 API 认证，修复权限扩大风险。
- **插件管理**：[#11598](https://github.com/AstrBotDevs/AstrBot/pull/11598) 让加载失败的插件保持可见、可更新；[#11592](https://github.com/AstrBotDevs/AstrBot/pull/11592) 修复市场搜索后的分类计数。
- **配置与路由**：[#11597](https://github.com/AstrBotDevs/AstrBot/pull/11597) 修复删除会话 profile 后仍指向已删除配置的问题；[#11571](https://github.com/AstrBotDevs/AstrBot/pull/11571) 保留 legacy persona resolver 调用兼容。
- **检索与数据**：[#11552](https://github.com/AstrBotDevs/AstrBot/pull/11552) 修复 FAISS 检索结果被存储默认 `limit=100` 截断的问题；[#11604](https://github.com/AstrBotDevs/AstrBot/pull/11604) 提出 v4.32 历史 Provider 用量迁移。
- **体验与清理**：[#11599](https://github.com/AstrBotDevs/AstrBot/pull/11599) 修复 Desktop 升级后陈旧密码弹窗；[#11586](https://github.com/AstrBotDevs/AstrBot/pull/11586) 本地化硬编码中文 LLM prompts；[#11573](https://github.com/AstrBotDevs/AstrBot/pull/11573) 移除重复测试。

整体看，补丁发布准备与安全/回归修复实质推进；但 32 条待合并 PR 中包含工具审批、模型配置简化、动态工具发现等重要功能，功能管线尚未落地。

## 4. 社区热点

- [#3210 [RFC] AstrBot Plugin and Core Isolation Architecture](https://github.com/AstrBotDevs/AstrBot/issues/3210)：13 条评论、16 个赞，今日最热。插件数量增长带来依赖冲突、重装依赖报错与安全隐患，社区在讨论插件与核心隔离的架构级方案。
- [#1948 [RFC] 关于将 pipeline 重构为 workflow 的草案](https://github.com/AstrBotDevs/AstrBot/issues/1948)：10 个赞。诉求是更顶层的会话级隔离，覆盖主动回复、MCP、function tools 等通用能力。
- [#11576 spawn_agent 的 config_id 缺少候选约束](https://github.com/AstrBotDevs/AstrBot/issues/11576)：3 条评论。模型需手抄 36 位 UUID，易错且一次错误消耗完整工具往返；已有 [#11584](https://github.com/AstrBotDevs/AstrBot/pull/11584) 尝试在拒绝时列出可选 ID。
- [#11587 v4.30.0 QQ 官方机器人不对群消息回复](https://github.com/AstrBotDevs/AstrBot/issues/11587)：用户通过 v4.29.4/v4.30.0 多容器对比定位为版本回归，Issue 已关闭，但反映发布质量风险。
- PR 侧展示数据未给出评论数，按重要性看：[#11283](https://github.com/AstrBotDevs/AstrBot/pull/11283) ChatUI 工具运行前审批与按会话权限模式、[#11187](https://github.com/AstrBotDevs/AstrBot/pull/11187) 简化模型配置面板、[#11398](https://github.com/AstrBotDevs/AstrBot/pull/11398) 动态工具发现值得关注。

背后诉求清晰：**插件生态治理、Agent 工具调用可靠性、发布回归控制、配置易用性**是当前社区最关心的四条主线。

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态与 fix | 影响 |
|---|---|---|---|
| 高 | [#11527 降级到 4.29 后 WebChat 500，重新升级 4.30 因 V2/V3 迁移冲突无法启动](https://github.com/AstrBotDevs/AstrBot/issues/11527) | OPEN，0 评论，未见直接 fix PR | 阻断启动/升级，影响自托管用户信心 |
| 高 | [#11602 关闭“沙箱能力需要管理员权限”后，普通用户可让 send_message_to_user 发到任意会话](https://github.com/AstrBotDevs/AstrBot/issues/11602) | OPEN，未见直接 fix PR；与 #11283 权限模式相关 | 权限绕过，安全高危 |
| 高 | [#11587 v4.30.0 QQ 官方机器人不对群消息回复](https://github.com/AstrBotDevs/AstrBot/issues/11587) | CLOSED，已关闭；展示数据未见关联 PR | 核心渠道回归，私聊正常、群聊不可用 |
| 高 | [#11578 PipInstaller 进程内调用 pip 26.x 触发 _prevent_import_hook，并发加载插件抛 BlockedImportError 并污染 import 钩子](https://github.com/AstrBotDevs/AstrBot/issues/11578) | OPEN，未见 fix PR | 插件安装/并发加载失败，可能需重启恢复 |
| 中高 | [#11580 子代理结果唤醒在重启后可能使用错误 owner](https://github.com/AstrBotDevs/AstrBot/issues/11580) | OPEN，未见 fix PR | 可能以错误 sender/管理员身份唤醒，权限与归属错误 |
| 中高 | [#11574 子代理工具解析被父代理人格裁剪，工具集为空时静默退化为无 tools 请求](https://github.com/AstrBotDevs/AstrBot/issues/11574) | OPEN，未见 fix PR | Agent 复杂任务能力退化且难以察觉 |
| 中 | [#11567 从 Anthropic 兼容模型切换/回退回 Gemini 报 400 Corrupted thought signature](https://github.com/AstrBotDevs/AstrBot/issues/11567) | OPEN，未见 fix PR | 多 Provider 切换会话中断 |
| 中 | [#11576 spawn_agent 的 config_id 缺少候选约束](https://github.com/AstrBotDevs/AstrBot/issues/11576) | OPEN；[#11584](https://github.com/AstrBotDevs/AstrBot/pull/11584) 提供错误提示缓解，未做动态 enum | 工具调用易错、额外往返成本 |
| 中 | [#11548 重置单个 T2I 模板却恢复整个集合](https://github.com/AstrBotDevs/AstrBot/issues/11548) | OPEN，未见 fix PR；#11534 为同类需求 | 配置被误清空，影响模板编辑体验 |
| 已修复 | [#11536 FaissVecDB.retrieve 在 DocumentStorage 默认 limit 处截断排序 ID](https://github.com/AstrBotDevs/AstrBot/issues/11536) | CLOSED，由 [#11552](https://github.com/AstrBotDevs/AstrBot/pull/11552) 修复 | 检索结果错失高排名文档 |

另有性能风险 [#11370](https://github.com/AstrBotDevs/AstrBot/issues/11370)：启动期重型可选依赖顶层导入合计约 46.5 MiB，导入链路占内存峰值 62.6%，虽非崩溃 Bug，但影响启动内存与插件隔离容器表现。

## 6. 功能请求与路线图信号

- **短期可能落地**：[#11595 火山引擎 Seed TTS 3.0 Provider](https://github.com/AstrBotDevs/AstrBot/issues/11595) 已有 [#11596](https://github.com/AstrBotDevs/AstrBot/pull/11596) OPEN，可能进入下一 minor；[#11534 插件模板单独还原](https://github.com/AstrBotDevs/AstrBot/issues/11534) 与 #11548 绑定，适合快速修复；[#11601 Desktop 首次设置 WebUI 密码](https://github.com/AstrBotDevs/AstrBot/pull/11601) 场景明确。
- **与权限治理绑定**：[#11603 让模型跨会话发送时列出会话并标明管理员](https://github.com/AstrBotDevs/AstrBot/issues/11603) 需与 #11602 权限绕过一起设计，短期不宜单独放开。
- **会话体验**：[#11591 群聊共享上下文时每次新 @ 独立排队](https://github.com/AstrBotDevs/AstrBot/issues/11591) 针对 v4.30 共享会话串任务问题，可能以配置项形式进入后续版本。
- **中期功能管线**：[#11283 ChatUI 工具审批/按会话权限模式](https://github.com/AstrBotDevs/AstrBot/pull/11283)、[#11187 简化模型配置面板](https://github.com/AstrBotDevs/AstrBot/pull/11187)、[#11398 动态工具发现](https://github.com/AstrBotDevs/AstrBot/pull/11398)、[#11593 防止插件配置未加载即保存](https://github.com/AstrBotDevs/AstrBot/pull/11593) 均在待合并队列。
- **长期架构**：[#3210 插件与核心隔离](https://github.com/AstrBotDevs/AstrBot/issues/3210)、[#1948 pipeline 重构为 workflow](https://github.com/AstrBotDevs/AstrBot/issues/1948)、[#11370 重型依赖懒加载](https://github.com/AstrBotDevs/AstrBot/issues/11370) 属路线图级议题。
- **明确版本信号**：[#11604 v4.32 迁移历史 Provider 用量](https://github.com/AstrBotDevs/AstrBot/pull/11604) 显示数据迁移已排到 v4.32；v4.30.2 作为稳定性补丁，短期不太可能纳入大功能。

## 7. 用户反馈摘要

- **升级回归痛点**：QQ 官方机器人群聊 @ 不回复、私聊正常，用户通过 v4.29.4 与 v4.30.0 容器对比定位，对 v4.30.0 回归明显不满（[#11587](https://github.com/AstrBotDevs/AstrBot/issues/11587)）。
- **迁移/降级风险**：Windows + SQLite 用户降级后 WebChat 500，再升级遇 V2/V3 迁移冲突无法启动，直接影响自托管升级信心（[#11527](https://github.com/AstrBotDevs/AstrBot/issues/11527)）。
- **插件生态痛点**：插件数量增长导致依赖冲突、重装依赖版本报错和安全隐忧；加载失败插件曾不可见/不可更新，已由 #11598 改善（[#3210](https://github.com/AstrBotDevs/AstrBot/issues/3210)、[#11598](https://github.com/AstrBotDevs/AstrBot/pull/11598)）。
- **Agent 可靠性**：手抄 UUID 易错、子代理 owner 错乱、工具集被父代理人格裁剪后静默无 tools，复杂多 Agent 场景下失败成本高（[#11576](https://github.com/AstrBotDevs/AstrBot/issues/11576)、[#11580](https://github.com/AstrBotDevs/AstrBot/issues/11580)、[#11574](https://github.com/AstrBotDevs/AstrBot/issues/11574)）。
- **权限安全担忧**：普通用户可通过 `send_message_to_user` 向任意会话发消息，检查复用 `computer_use_require_admin` 配置，用户认为权限边界不清晰（[#11602](https://github.com/AstrBotDevs/AstrBot/issues/11602)）。
- **性能关注**：用户用 Memray 采样指出启动期未使用功能的重型依赖被顶层导入，导入链路占峰值 62.6%，希望按模块懒加载（[#11370](https://github.com/AstrBotDevs/AstrBot/issues/11370)）。
- **配置体验**：模板还原误清空全部模板；Desktop 无控制台看不到随机初始密码，首次设置 WebUI 密码困难（[#11548](https://github.com/AstrBotDevs/AstrBot/issues/11548)、[#11601](https://github.com/AstrBotDevs/AstrBot/pull/11601)）。
- **群聊场景**：共享上下文下 A 的任务未完成时 B 的新 @ 串入，用户希望保留共享历史但按 @ 独立排队（[#11591](https://github.com/AstrBotDevs/AstrBot/issues/11591)）。
- **满意点**：插件隔离 RFC 获 16 赞、workflow RFC 获 10 赞，说明社区认可架构演进方向；维护者今日快速关闭 #11587、修复 #11536，PR 吞吐量高。

## 8. 待处理积压

- [#3210 插件与核心隔离 RFC](https://github.com/AstrBotDevs/AstrBot/issues/3210)：2025-10-31 创建，13 评论、16 赞，仍处修订阶段。长期高关注，建议拆分里程碑与可落地子任务。
- [#1948 pipeline 重构为 workflow RFC](https://github.com/AstrBotDevs/AstrBot/issues/1948)：2025-06-27 创建，10 赞，长期未完结，需明确是否纳入主线架构。
- [#11527 迁移冲突导致无法启动](https://github.com/AstrBotDevs/AstrBot/issues/11527)：OPEN、0 评论、无直接 fix PR，属启动阻断级问题，建议优先响应。
- [#11602 权限绕过](https://github.com/AstrBotDevs/AstrBot/issues/11602)：OPEN、0 评论、安全高危，建议与 #11603/#11283 统一权限模型。
- [#11283 ChatUI 工具审批与按会话权限模式](https://github.com/AstrBotDevs/AstrBot/pull/11283)：2026-11-20 创建，重要功能 PR，已滞留约 13 天，建议明确 review 排期。
- [#11187 简化模型配置面板](https://github.com/AstrBotDevs/AstrBot/pull/11187)：2026-11-16 创建，约 17 天，影响配置体验，建议推进合并或拆分。
- [#11398 动态工具发现](https://github.com/AstrBotDevs/AstrBot/pull/11398)：2026-11-27 创建，涉及大型工具目录优化，建议评估与 #11283 的权限/审批交互。
- [#11370 启动期重型依赖懒加载](https://github.com/AstrBotDevs/AstrBot/issues/11370)：OPEN、1 评论，性能优化价值高但方案待定，建议纳入性能专项。

</details>

<details>
<summary><strong>DeepSeek Harness</strong> — <a href="https://github.com/deepseek-ai/deepseek-harness">deepseek-ai/deepseek-harness</a></summary>

# DeepSeek Harness 项目日报（2026-12-03）

> 数据口径：过去 24 小时 GitHub Discussions 更新 109 条；项目未启用 GitHub Issues/PR；代码合并经 Releases 落地。本期新版本发布 0 个，无 Release changelog。以下社区分析以 Discussions 为依据。

## 1. 今日速览

2026-12-03 的 DeepSeek Harness 呈现“发布静默、社区高热”：过去 24 小时 Discussions 更新 109 条，新版本发布 0 个，且项目未启用 Issues/PR。讨论热度集中在支付可达性（#12755，76 评论）、沙箱/Windows 稳定性（#201、#9963、#423、#9718）以及插件和工作区模型。Top15 讨论均为 OPEN，展示点赞均为 0，说明当日以问题反馈、方案倡议和插件展示为主，正向反应指标有限。整体社区活跃度高，但官方交付可观测性低，Windows 兼容性与长会话稳定性是当前主要健康度风险。

## 2. 版本发布

本期无新版本发布（0 个），Releases 页无 changelog 可读。因此无合并上线功能/修复摘要、无破坏性变更、无迁移注意事项可报。  
链接：https://github.com/deepseek-ai/deepseek-harness/releases

## 3. 项目进展

项目未启用 PR，代码合并经 Releases 落地；过去 24 小时 0 Release，故可核验的官方合并摘要为 0 条，无法量化本期代码推进。第三方插件 #14530 `dsh-berrycode v0.1.1` 属于生态项目更新，不是 DeepSeek Harness 官方发版。社区侧 #10615 设计工作台、#5505 多文件夹工作区、#14483 skills/MCP 管理仍在持续讨论，但无 Release 无法确认其进入官方版本。结论：本期官方代码交付不可观测，社区生态与需求输入保持活跃。

## 4. 社区热点

项目无 Issues/PR，以下以 Discussions 评论数排序。展示的 Top15 点赞均为 0，反应维度不提供额外排序信息。

| 讨论 | 评论 | 热点与诉求 |
|---|---:|---|
| [#12755](https://github.com/deepseek-ai/deepseek-harness/discussions/12755) MIR 卡支付 | 76 | 俄罗斯用户无法用本地卡充值 API，支付可达性成为采用障碍；属产品国际化与支付渠道问题 |
| [#201](https://github.com/deepseek-ai/deepseek-harness/discussions/201) 沙箱升级报错刷屏 | 28 | `workspace-write` 与 `danger-full-access` 模式语义冲突，影响工具调用可靠性/安全体验 |
| [#10615](https://github.com/deepseek-ai/deepseek-harness/discussions/10615) dsh-design-studio | 20 | 模型生成界面可视化编辑，覆盖网页/App/小程序/桌面/海报/幻灯片；插件生态活跃 |
| [#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) dsh-berrycode | 16 | 工程自治控制平面、SQLite FSM、R1–R4 防火墙；高级插件与可控自动化诉求 |
| [#5505](https://github.com/deepseek-ai/deepseek-harness/discussions/5505) 多文件夹工作区 | 15 | 单工作区绑定单目录不符合跨前端/后端/共享库的真实项目；对齐 Codex 项目模型 |

次热 Bug 讨论包括 [#9963](https://github.com/deepseek-ai/deepseek-harness/discussions/9963)（Windows 更新失败，12 评论）与 [#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423)（Windows 子目录不可写，11 评论）。

## 5. Bug 与稳定性

项目未启用 PR；以下条目均未见已合并修复确认。“候选修复”仅指讨论内方案，不代表已上线。

| 严重程度 | 问题 | 状态 |
|---|---|---|
| 严重 | [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 超大会话约 1GB 导致 Host OOM，崩溃后自动恢复形成死循环 | OPEN；未见 fix |
| 高 | [#9963](https://github.com/deepseek-ai/deepseek-harness/discussions/9963) Windows 桌面更新总失败，Host 不退出，koffi 保持事件循环 | OPEN；未见 fix |
| 高 | [#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423) Windows 工作区外部创建/移入子目录永久不可写，capability ACE 不补授 | OPEN；未见 fix |
| 高 | [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) Windows `British Columbia Standard Time` 导致 “browser time zone is unavailable”，阻断聊天 | OPEN；未见 fix |
| 高 | [#201](https://github.com/deepseek-ai/deepseek-harness/discussions/201) 沙箱升级报错刷屏，模式宽度判断异常 | OPEN；未见 fix |
| 中高 | [#11835](https://github.com/deepseek-ai/deepseek-harness/discussions/11835) Windows Low 完整性标签影响工具链；讨论内含 MXC/进程隔离候选修复 | OPEN；候选方案未合并 |
| 中 | [#7123](https://github.com/deepseek-ai/deepseek-harness/discussions/7123) 仅含 reasoning、无正文/工具调用的响应被判成功，造成静默空回复 | OPEN；未见 fix |
| 中 | [#11608](https://github.com/deepseek-ai/deepseek-harness/discussions/11608) `dsh web` 启动时投影缓存急加载：969 条/209MB，5.3s 校验，占 26% | OPEN；未见 fix |
| 中 | [#5014](https://github.com/deepseek-ai/deepseek-harness/discussions/5014) token 流式输出/多后台子代理时 UI 卡顿，根因为逐 token fan-out 无批处理 | OPEN；未见 fix |
| 中 | [#4361](https://github.com/deepseek-ai/deepseek-harness/discussions/4361) `finish_reason: "network_error"` 被归类为 `PI_AI_ERROR`，绕过默认重试 | OPEN；未见 fix |

## 6. 功能请求与路线图信号

无 Release/changelog，无法判断官方下一版本排期。按社区声量与影响面观察：

| 需求信号 | 证据 | 路线图判断 |
|---|---|---|
| MIR 卡支付/支付可达性 | [#12755](https://github.com/deepseek-ai/deepseek-harness/discussions/12755)，76 评论 | 高用户影响，但依赖支付渠道与合规，非纯工程排期 |
| 多文件夹工作区与 primary 文件夹 | [#5505](https://github.com/deepseek-ai/deepseek-harness/discussions/5505)，15 评论 | 产品架构级需求，价值高、成本高，需官方路线图确认 |
| skills/MCP 管理入口 | [#14483](https://github.com/deepseek-ai/deepseek-harness/discussions/14483)，4 评论 | 易用性缺口，较适合作为后续管理/配置能力候选 |
| 插件生态与可视化设计工作流 | [#10615](https://github.com/deepseek-ai/deepseek-harness/discussions/10615)、[#14530](https://github.com/deepseek-ai/deepseek-harness/discussions/14530) | 生态侧先行信号强，核心版本不必然直接吸收 |
| Windows 沙箱/ACL/完整性修复 | [#11835](https://github.com/deepseek-ai/deepseek-harness/discussions/11835)、[#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423) | 应作为平台稳定性优先项，讨论中已有候选方案但未合并 |

## 7. 用户反馈摘要

- **支付可达性是采用门槛**：俄罗斯用户因本地卡无法支付 API，直接影响 DeepSeek API 及 Harness 的使用。
- **Windows 平台问题集中**：更新失败、时区不可用、ACL 子目录不可写、Low 完整性标签影响工具链，反映跨平台一致性仍是痛点。
- **长会话与性能压力突出**：3 个月项目、约 1GB 会话触发 OOM 死循环；968 个会话目录使 `dsh web` 启动变慢；流式输出与多子代理导致 UI 卡顿。
- **错误处理语义影响信任**：仅 reasoning 的响应被当成功、`network_error` 绕过重试，都会造成“看似完成但实际失败”的体验。
- **扩展性获生态验证**：设计工作台、工程自治控制平面等插件活跃，说明插件机制被社区积极使用；但展示点赞均为 0，尚无强正向量化信号。

## 8. 待处理积压

以下长期 OPEN 且仍在更新，建议维护者优先检查闭环状态。项目未启用 PR，无法从 PR 队列判断修复进度。

| 讨论 | 创建时间 | 评论 | 积压风险 |
|---|---|---:|---|
| [#201](https://github.com/deepseek-ai/deepseek-harness/discussions/201) 沙箱升级报错 | 2026-08-13 | 28 | 高：工具调用可靠性/安全语义 |
| [#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423) Windows 子目录不可写 | 2026-08-13 | 11 | 高：Windows 沙箱核心可用性 |
| [#4361](https://github.com/deepseek-ai/deepseek-harness/discussions/4361) network_error 绕过重试 | 2026-08-24 | 5 | 中：网络失败恢复 |
| [#5014](https://github.com/deepseek-ai/deepseek-harness/discussions/5014) 流式输出 UI 卡顿 | 2026-08-29 | 5 | 中：高频使用体验 |
| [#5505](https://github.com/deepseek-ai/deepseek-harness/discussions/5505) 多文件夹工作区 | 2026-09-03 | 15 | 中高：产品模型竞争力 |
| [#7123](https://github.com/deepseek-ai/deepseek-harness/discussions/7123) 静默空回复 | 2026-09-19 | 5 | 中：正确性与信任 |
| [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) Windows 时区阻断聊天 | 2026-10-14 | 10 | 高：特定时区用户完全阻塞 |
| [#9963](https://github.com/deepseek-ai/deepseek-harness/discussions/9963) Windows 更新失败 | 2026-10-17 | 12 | 高：升级链路不可用 |
| [#12708](https://github.com/deepseek-ai/deepseek-harness/discussions/12708) 超大会话 OOM 死循环 | 2026-11-09 | 10 | 严重：崩溃与恢复死循环，需快速闭环 |

**健康度结论**：社区活跃度高、生态输入充足，但本期官方交付可见度为 0；Windows 平台稳定性、长会话资源保护、静默失败与重试语义是最需要优先处理的稳定性债务。

</details>

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*