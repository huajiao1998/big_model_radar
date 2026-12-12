# OpenClaw 生态日报 2026-12-12

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-12 11:35 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 · 2026-12-12

> 数据来源：GitHub `openclaw/openclaw`，统计窗口为过去 24 小时。整体项目热度极高，同时稳定性与平台兼容性负担显著。


## 1. 今日速览

今天 OpenClaw 保持了超高频的迭代节奏：**24 小时内 500 条 Issue 更新（391 条新开/活跃、109 条关闭）、500 条 PR 更新（325 条待合并、175 条已合并/关闭）、3 个版本发布**。功能侧亮点是 v2026.12.10 正式支持 GPT-6.3 Astra，v2026.12.12-beta.1 引入 Notion 知识学习与 Gemini 网页搜索免 API Key。但项目健康度呈现“**高速前进、稳定性承压**”的双重特征：Gateway 内存泄漏 / 启动阻塞、多平台（Linux/macOS/Windows）挂起与更新超时等 P0/P1 问题长期未闭环，最老的 P0 #160959 已挂起 74 天、累积 92 条评论。今日新开的 PR 以小型修复、性能优化、UX 改进为主（大量 `size: XS/S` 的 Web UI、iOS、CLI 修复），显示维护者在消化大量“体验型债务”。


## 2. 版本发布

### v2026.12.10（正式）
- **新特性**：内置 Codex 运行时识别 **GPT-6.3 Astra**，ChatGPT 订阅用户可在 OpenClaw 内直接使用该模型，修复了此前执行时报 “needs a newer Codex” 的中断（#218618）。
- **改进**：允许 GPT-6.3 Astra 在工具调用之间保持推理上下文（跨调用 reasoning）。
- **迁移注意**：使用 ChatGPT 订阅 + Codex 后端的用户需要升级到此版本才能正常发起 Astra 轮次；未升级者仍会触发旧错误。
- 链接：https://github.com/openclaw/openclaw/releases

### v2026.12.12-beta.1（预发布）
- **新特性**：**Learn from Notion scribe**，让知识库可以从 Notion 页面习得内容（#214877，关联 #206845）。
- **新特性**：Google AI Ultra 订阅者可直接使用 Gemini web search，**无需单独配置 API Key**；已有搜索 API Key 的用户行为不变，可平滑迁移。
- 链接：https://github.com/openclaw/openclaw/releases

### v2026.12.9（正式）
- 里程碑级发布：**2,752 commits · 1,745 PRs · 201 位贡献者**被列入致谢名单。
- 发布说明与 changelog 同时提供，方便 downstream 与审计使用。
- ⚠️ 破坏性变更/迁移注意：原始数据中发布说明被截断，**具体 breaking change 需查阅完整 release notes**，建议升级前先在 beta 通道验证 Gateway 启动与插件加载。


## 3. 项目进展

今日合并/关闭 175 个 PR，主要推进方向可归纳为四条主线：

- **Gateway 事件与扇出效率**：`#219162`（已合并/关闭）减少 session roster 中非当前聊天的重复扇出；`#219243` 在 run 活跃时跳过 off-chat tool receipt，降低 Gateway 与浏览器负载。→ https://github.com/openclaw/openclaw/pull/219162
- **移动端与 Web UI 体验修复**：`#219029`（已关闭）修复 iOS 在角色受限时反复要求重新配对；`#219187` 修复粘贴长文本卡片后 `/goal` 无法启动的问题；`#219198` 修复 Wear OS 通知打开后仍发往旧 agent 的会话态错位。
- **配置与权限语义修正**：`#219042` 将 classic ACP 权限请求接入 approval broker（安全语义对齐）；`#219139` 让 `models status` 正确识别 Claude CLI 登录态。
- **CLI / 安装健壮性**：`#219055` 修复 Windows Git 安装在 CLI 打印安全警告时中断、未生成 `openclaw.cmd` 的问题；`#219237` 修复 ClawHub 技能安装后因 legacy 文件名无法被 `skills list` 发现。

**整体推进评估**：今日合并内容以“降低噪声、修复状态不一致、补齐平台细节”为主，属于典型的**质量收敛日**，而非大功能落地日。但 325 条待合并 PR 与多个 XL/P1 级 PR（如 #218452 让 worker 保留超出请求者 allowlist 的工具、#218281 修复已保存 MCP 工具名漂移）仍在等待审阅，**审阅带宽是当前项目最大的吞吐瓶颈**。


## 4. 社区热点

| 排行 | Issue/PR | 热度 | 核心诉求 |
|---|---|---|---|
| 1 | **#160959** [P0] Gateway 在捕获大型外部插件时被阻塞数分钟（2026.9.6 回归） | 92 评论 | 插件生成捕获逻辑阻塞事件循环，启动期与 runtime 重发布期都会复现，长时间无官方修复 PR |
| 2 | **#91588** [P0] Gateway 内存泄漏，RSS 350MB → 15.5GB，反复 OOM | 43 评论 | 2–3 天运行即被 OOM killer 杀死，触发 launchd 重启循环；已存在 6 个月 |
| 3 | **#159662** [P2] `prepared-model-catalog.worker.js` 每小时泄漏 4–5GB | 30 评论 | 与 provider、插件配置无关，纯 worker 线程内存单调增长 |
| 4 | **#187900** [P1] `openclaw doctor` 在 Linux 上启动即无限挂起 | 29 评论 | 所有模式（含 `--lint`）都挂起，影响运维自检入口 |
| 5 | **#181662** [P2] npm update 激活期 Gateway 停机约 19 分钟且逐版本恶化 | 22 评论 | 升级体验随版本发布持续变差 |
| 6 | **#78308** [P2] 为 MCP 工具调用增加 channel-mediated 审批（consent envelope） | 20 评论 | 让 MCP 与 shell-exec 共用 `/approve <id>` 通道，防止外部状态突变 |

**分析**：讨论热度最高的议题几乎全部集中在 **“稳定性 / 资源治理”**，而非新功能。这说明用户基数已从早期尝鲜者转向长期常驻部署（自托管、生产化），对内存、启动时间、升级不中断的要求显著提高。MCP 审批（#78308）则是安全治理方向上的结构性诉求，若落地将影响所有 MCP 生态接入方。


## 5. Bug 与稳定性

### P0（阻塞级，需优先处置）
- **#160959** Gateway 大插件捕获阻塞事件循环数分钟 — 回归自 2026.9.6，92 评论，**尚无 fix PR**（tags: `clawsweeper:no-new-fix-pr`）→ https://github.com/openclaw/openclaw/issues/160959
- **#91588** Gateway 内存泄漏至 15.5GB、反复 OOM — 2026-06 起持续，**尚无 fix PR** → https://github.com/openclaw/openclaw/issues/91588
- **#209705** Windows 从 2026.11.3 升级到 2026.11.12 必然超时（校验 65min vs 60min 上限），回滚 3/3 可复现 — **尚无 fix PR** → https://github.com/openclaw/openclaw/issues/209705

### P1（严重）
- **启动/停止挂起族**：#187900（Linux doctor 挂起）、#166894（Windows 多 agent 重启卡 30min–2h）、#162636（每次 stop 触达约 325s shutdown deadline）、#182476（Windows `update repair` 报 `OPENCLAW_STATE_LEASE_LOST`）、#174895（存活 Gateway 被误判 stale 并回收锁文件）——**均无 fix PR**。
- **会话状态/消息丢失族**：#144809（claude-cli 长轮次丢失整段回复）、#155563（2026.9.5 relay/MCP 子组未释放）、#157255（lane 超时后 turn claim 不释放，会话楔死 90+ 分钟）、#159799（字节上限裁剪导致每轮滑动窗口、缓存失效）、#162637（Codex `SESSION_WORK_START_CHANGED`）、#184289（Codex `invalid_content` 终结失败）、#196512（Matrix E2EE crypto store 进入不安全终态）——**均无 fix PR**。
- **性能回归族**：#159662（worker 泄漏 4–5GB/h）、#160485（插件模块编译 CPU-bound，3 个 channel 插件耗时 57.4s / 60s 预算）、#159499（Windows ready 约 220s）、#155359（SQLite 写事务持锁 5.9–33.2s）、#211784（cold transcript selection 单次 5–130s）——多数无 fix PR。
- **安全/权限类**：#132303（`tools.deny` 对 claude-cli 后端完全失效，属安全缺口）、#46786（`tools.elevated.enabled` 使所有 exec 路由到 gateway 宿主而非沙箱）、#65624（Mattermost slash command 默认 cleartext 回调泄露可复用 token，CVSS 7.6–8.6）、#133296 / #134446 / #148650（SecretRef 路由与解析问题，其中 #134446 导致 macOS keychain 完全不可用）——**均无 fix PR**。

### 今日已关闭（正向信号）
- **#210901**（非 owner 启动的轮次永远记为 untrusted memory）、**#156705**（Cron agentTurn 在 `gateway.roles` 下报 user profile not found）、**#216203**（CLI 忽略 `~/.config/openclaw/gateway.env`）、**#210935**（memory provenance 排除 USER.md/MEMORY.md 时未告知 owner）、**#175950**（Android 上已显示的回复被子 agent 消息替换）等已被处理。

> **稳定性结论**：今日无新增 P0 fix PR 被合并，P0/P1 存量问题仍在累积。回归集中在 2026.9.4–2026.9.8（Codex 生命周期、插件捕获、Windows 升级/修复路径）与 2026.10–2026.12（Matrix 启动竞态、cold transcript 性能、Windows 更新预算）。建议维护团队把 **Gateway 启动/关闭生命周期**与**插件捕获/worker 内存边界**作为下一轮专项。


## 6. 功能请求与路线图信号

| 功能请求 | Issue | 相关 PR | 下一版本可能性 |
|---|---|---|---|
| MCP 工具调用的通道中介审批（consent envelope） | #78308 | 无直接 PR，但与 #219042（ACP 权限请求接入 approval broker）同属一条安全语义主线 | 中——若 #219042 合入，会形成可复用的审批基础设施 |
| 让 operator 按 MCP server 控制“是否污染轮次”（taint），避免自建 server 导致 MEMORY.md/USER.md 被隔离 | #209747（已关闭） | 无 | 高——已有明确的记忆来源（provenance）语义需求，且今日已关闭多起相关 provenance 噪音 |
| 跨多个 PR 累积的行为变更缺少文档覆盖（PR 审阅与 Docs Agent 各看一片） | #209231 | 无 | 低-中——属流程性改进，可能转为文档自动化项目 |
| 为 forwarded phone notification 指定 agent/session 的 Gateway 配置 | #212013 | 无 | 中——与 `agents.defaults.systemAgent` 职责拆分诉求一致 |
| `tools.elevated.enabled` 路由语义修复（本质是安全默认值问题） | #46786 | 无 | 高优先级，但属需 product decision 的破坏性语义修复 |
| 字节上限历史裁剪不破坏 prefix cache（避免每轮滑动窗口） | #159799 | 无 | 中——直接影响本地 vLLM/自托管推理成本，用户感知强 |

今日新开 PR 中已可见若干“路线图信号”级工作：**#218452**（让被选中的 worker 保留超出请求者 allowlist 的工具，`size: XL, P1`，安全敏感）与 **#218281**（已保存的 MCP 工具名应绑定原始操作，修复工具名漂移导致的静默错调）——两者若合入，将实质扩大 agent 委派与 MCP 生态的能力边界。


## 7. 用户反馈摘要

从评论数与摘要中提炼的真实声音：

- **“长期常驻部署”成为主流场景**：内存泄漏（#91588）、插件 CPU-bound 启动（#160485）、shutdown deadline（#162636）、升级停机 19 分钟（#181662）——用户不再只关注“能不能跑”，而是“能不能 7×24 跑、能不能无感升级”。
- **Windows 用户体验明显落后**：更新超时（#209705）、repair 失败（#182476）、重启卡 30min–2h（#166894）、ready 220s（#159499）、插件编译慢（#160485）、安装脚本在 warning 时中断（今日 PR #219055）——Windows 是当前体验缺口最集中的平台。
- **安全默认值引发不信任**：`tools.deny` 对 claude-cli 静默失效（#132303）、`tools.elevated` 改变 exec 路由目标（#46786）、Mattermost 明文回调（#65624）、SecretRef 无法解析 keychain（#134446）——用户期望“配置即生效，且默认安全”。
- **会话连续性受损带来真实业务损失**：长回复被丢弃（#144809）、turn claim 不释放致会话楔死（#157255）、移动端回复被替换（#175950）——这类问题在 Slack/WhatsApp/Telegram 群组场景破坏性最大。
- **对“记忆可信度”语义敏感**：今日关闭的 #210901 / #210935 / #209747 显示，用户既能接受 provenance/quarantine 机制，又强烈要求**显式告知**与**按 server 粒度控制**，而不是“静默把 USER.md 排除出上下文”。
- **正向反馈**：GPT-6.3 Astra 支持（#218618）、Gemini 免 API Key 网页搜索、Notion 知识学习均被视作“订阅权益即时兑现”的体验，用户对订阅型能力的发布节奏认可度较高。


## 8. 待处理积压

以下条目长期未获修复或缺乏明确 owner，建议维护者排期：

| 类型 | Issue | 滞留时长 | 状态 |
|---|---|---|---|
| P0 | **#160959** Gateway 大插件捕获阻塞 | 自 2026-09-29（74 天） | 92 评论，`no-new-fix-pr`，`needs-maintainer-review` |
| P0 | **#91588** Gateway 内存泄漏至 15.5GB | 自 2026-06-09（186 天） | 43 评论，`no-new-fix-pr`，`needs-info` |
| P1 | **#134446** exec SecretRef 拒绝 root-owned 命令（macOS keychain 不可用） | 自 2026-08-31 | 7 评论，`needs-security-review`，`no-new-fix-pr` |
| P1 | **#65624** Mattermost cleartext 回调泄露 token（CVSS 7.6/8.6） | 自 2026-04-13（8 个月） | `needs-product-decision`，`needs-security-review`，有 linked PR 但未合 |
| P1 | **#46786** `tools.elevated.enabled` 破坏 exec 路由（回归） | 自 2026-03-15（9 个月） | 9 评论，`needs-product-decision`，安全相关 |
| P1 | **#132303** `agents.list[].tools.deny` 对 claude-cli 不生效 | 自 2026-08-29 | 10 评论，`needs-security-review`，`diamond lobster` 评级 |
| P1 | **#84662** Codex 将 runtime context 写入原生历史，导致 `response.create` 输入失控增长 | 自 2026-05-20 | 9 评论，`diamond lobster` 评级，无 fix PR |
| P1 | **#162636** 每次 stop/restart 触达 325s shutdown deadline（2026.9.7） | 自 2026-10-01 | 已有 `stale` 标记，但问题本身未解 |
| P2 | **#209231** 跨 PR 累积行为缺少文档覆盖 | 自 2026-11-30 | `needs-product-decision`，属流程性技术债 |
| PR | **#217428** 取消 turn 时停止残留命令进程（`size: XL, P2`） | 自 2026-12-10 | 作者自标 **NOT READY**，head 与 main 未 rebase，等待整理 |

**健康度综合判断**：项目**贡献者面与发布节奏处于历史高位**（v2026.12.9 单版 201 位致谢、2,752 commits），社区参与度强；但**审阅与修复吞吐未同步扩张**，导致 P0 问题平均滞留 2–6 个月、325 条 PR 待合并、多个安全类 Issue 长期停在 `needs-security-review`。建议：① 设立 Gateway 生命周期（启动/停止/升级）专项 owner；② 对 `impact:security` + `P1` 组合设置 SLA；③ 将 `no-new-fix-pr` 的 P0/P1 纳入每周固定 triage，避免“高热度但无人接单”的循环。

---
*报告基于所提供快照生成，链接指向 `github.com/openclaw/openclaw` 对应编号。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告
**数据窗口：2026-12-12 过去 24 小时**  
> 说明：`hermes-agent`、`AstrBot`、`DeepSeek Harness` 摘要生成失败，未纳入定量对比；PicoClaw 等项目的 PR 列表存在抽样限制，结论以所给快照为准。

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已从“功能尝鲜”进入“生产化可用性”竞争阶段，核心矛盾正从模型与工具接入，转向 **7×24 稳定运行、安全授权、无感升级与故障隔离**。OpenClaw 以超高频发布和最大社区体量充当生态参照，但同时暴露 Gateway 生命周期、内存泄漏、跨平台兼容等系统性债务。第二梯队正沿差异化路线加速：Zeroclaw 押注模型注册表与企业安全，QwenPaw 强化多 Agent/MCP 与部署形态，PicoClaw 以轻量 Web/Provider 接入为主但活跃度偏低。共同信号是：模型/Provider 快速跟进、记忆可信度、MCP 权限治理与资源边界，正在成为下一阶段竞争点。

---

## 2. 各项目活跃度对比

| 项目 | Issues（24h） | PR（24h） | Release | 健康度评估 |
|---|---:|---:|---|---|
| **OpenClaw** | 500 条更新：391 新开/活跃，109 关闭 | 500 条更新：325 待合并，175 合并/关闭 | **3 个**：v2026.12.10、v2026.12.12-beta.1、v2026.12.9 | **超高热度、快速迭代，但稳定性承压**。P0/P1 长期积压，审阅带宽是瓶颈。 |
| **Zeroclaw** | 29 条，关闭 5 条 | 50 条：仅 4 合并/关闭，**46 待合并（92%）** | 0 | **中高活跃、架构主线明确**。V5 注册表与安全批次推进中，但堆叠 PR 阻塞明显。 |
| **PicoClaw** | 2 条更新 | 9 条更新：7 关闭（多条 stale），2 开启 | 0 | **中低活跃，维护清理为主**。存在 stale 误伤高影响 Bug/修复的风险。 |
| **QwenPaw** | 11 条：10 新开/活跃，1 关闭 | 9 条，**全部待合并** | 0 | **高活跃、报告—修复闭环快，但合并吞吐低**。启动/路由层缺陷集中暴露。 |
| hermes-agent | N/A | N/A | N/A | 摘要失败，无法评估 |
| AstrBot | N/A | N/A | N/A | 摘要失败，无法评估 |
| DeepSeek Harness | N/A | N/A | N/A | 摘要失败，无法评估 |

**量级判断**：OpenClaw 单日 Issue+PR 更新约 **1,000 条**，显著高于 Zeroclaw 的 79 条、QwenPaw 的 20 条、PicoClaw 的 11 条，社区规模与迭代强度高出至少一个数量级。

---

## 3. OpenClaw 在生态中的定位

**优势与规模**
- **生态中心级体量**：24h 内 500 Issue + 500 PR + 3 Release；v2026.12.9 单版包含 **2,752 commits、1,745 PRs、201 位贡献者**。
- **订阅权益兑现快**：GPT-6.3 Astra、Gemini 网页搜索免 API Key、Notion 知识学习，均体现“模型/订阅能力即时产品化”的节奏优势。
- **全栈覆盖**：Gateway、插件、MCP、Codex runtime、Web/CLI/iOS/Android/Wear OS、多消息渠道，具备个人 AI 助手平台的完整形态。

**技术路线差异**
- OpenClaw 走 **“重 Gateway + 插件捕获 + 多端多平台 + 订阅模型集成”** 路线，强调统一入口和生态扩展。
- Zeroclaw 更偏 **模型注册表、凭据/权限治理、记忆三平面**；QwenPaw 更偏 **多 Agent 编排、MCP 工具链与 Console 部署形态**；PicoClaw 更偏 **轻量 Web 聊天与 Provider 快速接入**。

**风险定位**
- OpenClaw 是“规模标杆”和“核心参照”，但**不是稳定性标杆**：P0 #160959 已 74 天、#91588 已 186 天，325 条 PR 待合并。其优势在生态势能与发布速度，短板在 Gateway 生命周期治理与审阅吞吐。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **稳定性、资源治理与故障隔离** | OpenClaw、Zeroclaw、QwenPaw、PicoClaw | OpenClaw 内存泄漏/Gateway 阻塞；Zeroclaw 静默失效与记忆未注入；QwenPaw 单条孤立 DB 记录导致 workspace 全局不可用；PicoClaw Web 长会话输入卡顿。 |
| **安全默认值与权限审批** | OpenClaw、Zeroclaw、QwenPaw | OpenClaw 的 MCP consent envelope、`tools.deny` 失效、SecretRef 问题；Zeroclaw 的凭据泄漏面收敛、只写式凭据与 scoped grants；QwenPaw 的 MCP 工具权限批量配置 UX。 |
| **模型/Provider 注册与热切换** | OpenClaw、Zeroclaw、PicoClaw、QwenPaw | OpenClaw 快速接入 GPT-6.3/Gemini；Zeroclaw V5 model registry 与运行时热切换；PicoClaw 请求 AI/ML API、MiniMax-M4 预设；QwenPaw Provider 错误分类精细化。 |
| **记忆可靠性与 provenance** | OpenClaw、Zeroclaw、QwenPaw | OpenClaw 要求显式告知与按 MCP server 控制 taint；Zeroclaw 持久化记忆三平面长期未收口；QwenPaw transcript DB 一致性影响启动。 |
| **多 Agent 并行与委派治理** | OpenClaw、QwenPaw、Zeroclaw、PicoClaw | OpenClaw worker allowlist 工具保留；QwenPaw 并行调用多个 `chat_agents`；Zeroclaw 多 Agent 并行负载；PicoClaw 多智能体框架曾 WIP 后关闭。 |
| **边缘部署与平台体验** | OpenClaw、QwenPaw、PicoClaw | OpenClaw Windows 更新/重启/安装问题集中；QwenPaw `--port 0`、IPv6、base-path 反向代理；PicoClaw 自托管 Web 性能。 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手/Gateway，订阅模型、MCP、插件、多端多渠 | 自托管重度用户、生产化部署者、多平台用户 | 重 Gateway 事件扇出、插件捕获、Codex runtime、多平台兼容；生态大但生命周期复杂。 |
| **Zeroclaw** | 企业安全、凭据治理、模型注册表、记忆三平面 | 企业/安全运维、自托管团队 | 以 Provider 抽象、V5 model registry、scoped secret、运行时热切换为核心；安全加固动作主动。 |
| **PicoClaw** | 轻量个人助手、Web 聊天、搜索与模型 Provider 接入 | 个人自托管、轻量用户 | Go 运行环境、Web UI + Provider 预设；功能面较窄，依赖升级与 stale 管理是短板。 |
| **QwenPaw** | 多 Agent 编排、MCP 工具链、Console 与存储架构 | Agent 应用开发者、技术团队 | 强调并行 `chat_agents`、MCP 权限 UX、可插拔会话存储、base-path 部署；处于深水区迭代。 |
| hermes-agent / AstrBot / DeepSeek Harness | 数据不足 | 数据不足 | 数据不足 |

---

## 6. 社区热度与成熟度

**第一层：超高热度、快速迭代，但质量巩固滞后**
- **OpenClaw**：发布节奏、贡献者规模、Issue/PR 量均处生态高位；但 P0 平均滞留 2–6 个月，325 条 PR 待合并，说明“贡献者面扩张”快于“审阅与修复吞吐”。

**第二层：中高活跃，架构演进与交付瓶颈并存**
- **Zeroclaw**：V5 注册表、热切换、安全批次方向清晰，但 46 条待合并 PR、堆叠链停滞近 1 个月，审查带宽是主要风险。
- **QwenPaw**：缺陷发现与修复 PR 响应快，first-time-contributor 活跃；但 9 个 PR 全部待合并，启动/端口/IPv6/WebSocket 等边缘部署问题集中，处于“深水区”。

**第三层：中低活跃，维护清理为主**
- **PicoClaw**：24h 仅 2 Issue + 9 PR，且 7 条 PR 关闭、多条 stale；高影响 Web 性能问题及修复同日被 stale 关闭，存在“未修复即关闭”的社区信任风险。正向信号是 AI/ML API、MiniMax-M4 等外部集成意愿仍在。

**成熟度判断**：OpenClaw 社区规模最成熟但可靠性治理未同步；Zeroclaw 架构与安全方向较成熟但交付吞吐不足；QwenPaw 处于快速暴露边缘问题的成长期；PicoClaw 更接近低维护强度项目，需调整 stale 策略。

---

## 7. 值得关注的趋势信号

1. **生产化可用性成为新基线**：用户关注点从“能不能跑”转向“能否 7×24 跑、能否无感升级、故障能否隔离”。Gateway 内存、shutdown deadline、升级停机、单点 DB 损坏导致全局不可用，均是典型信号。
2. **安全默认值从加分项变为准入项**：MCP 审批、`tools.deny` 生效、SecretRef/keychain、凭据脱敏、scoped grants 被多项目同时提出。未来 Agent 平台需把“配置即生效、默认最小权限”作为架构前提。
3. **记忆能力竞争进入“可信度”阶段**：不只是存与召回，而是 provenance、quarantine、显式告知、按 server/来源粒度控制。静默排除 `USER.md`/`MEMORY.md` 或“存了但永不召回”会直接损伤信任。
4. **Provider 抽象与热切换成为模型快速迭代的基础设施**：GPT-6.3、Gemini、MiniMax-M4、AI/ML API 等接入需求表明，模型注册表、运行时热切换、错误分类将决定平台跟进速度。
5. **多 Agent 从串行委派走向并行编排**：OpenClaw 的 worker allowlist、QwenPaw 的并行 `chat_agents`、Zeroclaw 的多 Agent 常驻负载，均指向“并行 + 权限边界 + 可观测性”的组合需求。
6. **部署边缘形态是真实主战场**：Windows 更新、IPv6 字面量、动态端口、反向代理 base-path、容器化自托管，说明用户已大量使用非默认部署形态；平台适配能力直接影响留存。
7. **社区治理本身成为竞争力**：OpenClaw 的审阅瓶颈、Zeroclaw 的堆叠 PR 阻塞、PicoClaw 的 stale 误伤，说明 **review 带宽、stale 策略、P0/P1 SLA** 已与代码质量同等重要。对 AI 智能体开发者而言，早期就应投资 Gateway 生命周期、资源边界、安全审批、记忆语义与故障隔离，而非仅堆功能。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报
**日期：2026-12-12** ｜ 数据窗口：过去 24 小时

---

## 1. 今日速览

- 过去 24 小时共产生 **79 条**动态（Issues 29 条 / PRs 50 条），无新版本发布，整体活跃度处于**高位但结构性失衡**状态。
- **合并吞吐是当前最大瓶颈**：50 条 PR 中仅 4 条被合并/关闭，待合并积压达 **46 条（占比 92%）**，且其中包含多条 XL 规模的堆叠 PR。
- 5 条 Issue 关闭，集中在 P1/P2 级缺陷收尾（SOP 默认目录失效、glob_search 路径门控、install.sh dry-run 校验、ZeroCode 配置体验），说明维护者仍在消化历史欠账。
- 主线工作明确聚焦于三个方向：**V5 Provider 模型注册表迁移**（#13283 及 #12450–#12457 系列）、**运行时热切换 Agent 模型**（#13258 / #13290）、**凭据与令牌泄漏面收敛**（#13286、#13288、#13289）。
- 项目健康度评估：需求侧信号充足、社区参与稳定，但 PR 审查与合并节奏偏慢，长期开放的追踪器与堆叠 PR 已构成交付风险。

---

## 2. 版本发布

**本周期无新版本发布**（Release 数量 0）。

---

## 3. 项目进展

### 3.1 已关闭 Issue（5 条）

| Issue | 等级 | 修复内容 | 意义 |
|---|---|---|---|
| [#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) | P1 / 高风险 | `[sop] sops_dir` 文档声明的默认值未被 daemon 采纳，两条启动路径均以 `is_some()` 门控整个 SOP 子系统 | 消除**无错误、无警告、无日志**的静默失效，属于运维可见性关键修复 |
| [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) | S2 | `glob_search` 仅凭首字符判断绝对路径，导致 `~/…` 与 `C:\…` 绕过门控 | 收窄工具越权面，跨平台一致性修复 |
| [#13244](https://github.com/zeroclaw-labs/zeroclaw/issues/13244) | S3 | `install.sh --dry-run` 在 `--preset full` 与 clone 路径提前 `exit 0`，未知 `--features` 无法被捕获 | 提升安装预检的可信度 |
| [#11489](https://github.com/zeroclaw-labs/zeroclaw/issues/11489) | P2 | ZeroCode Config 字段名/单位/默认值/完整描述可读性 | 配置界面长期可用性改善 |
| [#11487](https://github.com/zeroclaw-labs/zeroclaw/issues/11487) | P2 / 中风险 | Delete / Reset 等破坏性操作增加目标展示与二次确认 | 降低误操作导致配置损坏的概率 |

> 注：本周期另有 **4 条 PR 被合并/关闭**，未进入评论数 Top 20 展示列表，具体变更内容无法从本次数据中核实。

### 3.2 核心推进中的 PR 线索

**（A）V5 模型注册表 —— 最大体量的在途工程**
- [#13283](https://github.com/zeroclaw-labs/zeroclaw/pull/13283) `feat(config)!: migrate provider profiles to the V5 model registry`（**size:XL，含破坏性变更标记**）—— 将可复用连接与具名模型解耦，允许两个 Agent 在同一 endpoint 上使用不同模型并共享凭据。
- 与之配套的早期堆叠链（作者 @NiuBlibing，自 2026-11-15 起）：[#12455](https://github.com/zeroclaw-labs/zeroclaw/pull/12455) → [#12456](https://github.com/zeroclaw-labs/zeroclaw/pull/12456) → [#12457](https://github.com/zeroclaw-labs/zeroclaw/pull/12457) → [#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450) → [#12452](https://github.com/zeroclaw-labs/zeroclaw/pull/12452) / [#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453)，覆盖 provider 抽象、配置反射、Web 注册表编辑器与 ZeroCode 选择器全链路。
- **风险提示**：来自 @JordanTheJet 的 #13283 与 @NiuBlibing 的 #12450 系列均指向 V5 注册表落地，存在方案重叠或竞争的可能，建议维护者明确采用路线，避免双轨并行造成审查带宽浪费。

**（B）运行时热切换模型（#13258 拆分为两片）**
- [#13283](https://github.com/zeroclaw-labs/zeroclaw/pull/13283)（1/2，前置依赖）+ [#13290](https://github.com/zeroclaw-labs/zeroclaw/pull/13290)（2/2，`feat(rpc)`）—— 允许 Agent 在流式输出期间保存新模型配置，原 turn 用完旧 provider，下一 turn 生效。
- 配套文档 [#13261](https://github.com/zeroclaw-labs/zeroclaw/pull/13261)、[#13282](https://github.com/zeroclaw-labs/zeroclaw/pull/13282) 同步跟进，交付路径设计完整度较高。

**（C）安全加固批次（3 条同日提交）**
- [#13288](https://github.com/zeroclaw-labs/zeroclaw/pull/13288) —— Telegram 每个 API URL 路径均含 bot token，reqwest 传输错误会完整回显该 URL，本 PR 将 token 从错误/日志中剥离。
- [#13289](https://github.com/zeroclaw-labs/zeroclaw/pull/13289) —— WeCom Bot Webhook、DingTalk session webhook、通用 webhook 的 `secret` 类 URL 均属凭据本体，从错误信息中移除。
- [#13286](https://github.com/zeroclaw-labs/zeroclaw/pull/13286) —— 将设备 OIDC 授权绑定到 provider 实例（incarnation），覆盖崩溃与恢复场景。

---

## 4. 社区热点

| 排名 | 条目 | 评论 | 类型 | 诉求分析 |
|---|---|---|---|---|
| 1 | [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) 持久化记忆三平面拉齐 | 15 | Tracker / 高风险 | 跨会话记忆是 Agent 产品力的核心差异化点。跟踪器已运行 5 个月，当前仍有 4 Issue + 3 PR 未收口，社区对其"何时真正可用"关注度最高 |
| 2 | [#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) SOP 默认目录静默失效 | 11 | Bug / P1 / 已关闭 | 高讨论度来自"配置文档与实际行为不一致"这一类信任型缺陷，用户对静默失败容忍度极低 |
| 3 | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) 中断 Agent 导致工具调用与思考被清空 | 9 | Bug / S1 | **工作流阻断级**痛点：中止后上下文丢失，用户感受为"刚才那一步像从未发生"，直接影响可恢复性设计 |
| 4 | [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) v1.0.0 路线图 | 8（👍1，全量唯一点赞） | Tracker | 社区唯一有正向反馈的条目，说明用户对版本节奏与长期承诺高度关注，但也仅有 1 个 👍，显示路线图尚未形成广泛共识 |
| 5 | [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) 远程文件工具 RFC | 7 | RFC | 企业场景下的"命名远程根 + 显式授权 + 相对路径引用"模型，诉求核心是**用作用域换安全**，而非拒绝能力 |
| 6 | [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) 只写式凭据管理与作用域密钥引用 | 7 | Enhancement | 与 #12690 同源，作者均标注了开发依赖图，表明这是一条**成体系的企业安全路线**而非零散需求 |

**观察**：热点高度集中于"**记忆可靠性**"与"**企业级安全授权模型**"两条主线，二者恰好对应 #8891 与 #12373/#12690 两个长期演进方向。

---

## 5. Bug 与稳定性

按严重程度排序：

| 严重度 | Issue | 摘要 | Fix PR 状态 |
|---|---|---|---|
| **S1 / P1** | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 中途停止 Agent 后，工具调用与思考过程从上下文中消失，下一步对话完全丢失该步骤 | ❌ 未见对应 PR；已开放逾 5 个月 |
| **S2** | [#13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) | 默认 `embedding_provider = "none"` 时，consolidation 与 Agent 写入的 `daily_*` / `core_*` 记忆**从未被注入**到对话 turn | ❌ 未见修复 PR，但作者已并行提交两条改进型需求 [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268)、[#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269)，方向可复用作修复基础 |
| **S3 / P1** | [#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828) | `openai-codex --device-code` 使用过期的 OpenAI 设备认证端点，返回 404，v0.8.5 上登录直接失败 | ❌ 无修复 PR；P1 但标记 S3，优先级标注存在张力 |
| **P1** | [#9661](https://github.com/zeroclaw-labs/zeroclaw/issues/9661) | Gmail Push 通知经 gateway 独立 channel 实例处理，webhook 被 ACK 但消息实际被丢弃 | ❌ 无修复 PR，已开放 4 个月 |
| **S3** | [#13246](https://github.com/zeroclaw-labs/zeroclaw/issues/13246) | 会话重置时若标题请求仍 pending，旧主题会被写回已清空的会话（依赖未合入的 #13174） | ⚠️ 依赖前置 PR，属未落地代码的已知缺陷 |

**稳定性结论**：今日**新增缺陷 3 条**（#13267、#13246、#13287 相关），**关闭 2 条**（#13116、#13244），净增但仍处可控区间。真正需要警惕的是 **#8794 与 #9661 两条 P1 长期无 PR**——前者涉及 Agent 核心循环状态机，后者涉及消息投递可靠性，均为"数据丢失型"缺陷。

---

## 6. 功能请求与路线图信号

结合已有 PR 与 Tracker，判断纳入可能性：

**高确定性（已有配套 PR，进入下一版本概率大）**
- [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) 不重启 daemon 切换 Agent 模型 → 已由 [#13283](https://github.com/zeroclaw-labs/zeroclaw/pull/13283) + [#13290](https://github.com/zeroclaw-labs/zeroclaw/pull/13290) 实现，且文档侧同步（#13261、#13282）
- [#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284) 通道插件 HTTP 应答后立即 poll → 已由 [#13285](https://github.com/zeroclaw-labs/zeroclaw/pull/13285) 实现（消除 50ms→500ms 退避等待）
- 设备会话 OIDC 刷新授权（[#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) Tracker）→ [#13286](https://github.com/zeroclaw-labs/zeroclaw/pull/13286) 为 Slice 5，已在推进

**中确定性（方向清晰、缺实现）**
- [#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287) 可选遮蔽个人身份号码（护照号、社保号等）——与本周安全批次同一基调，但涉及模型请求链路的通用脱敏层，工程量不小
- [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) / [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) 记忆整合可观测性与 `/ws/chat` 退出整合开关——可视为 #13267 的配套修补，建议合并立项
- [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) OpenAI 兼容 `image_gen` 端点（生成 + 编辑），支持自建图像服务

**低确定性 / 长期 RFC**
- [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) 远程文件工具、[#12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494) 每 Agent 隔离构建运行器、[#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) Wazuh 调查工具、[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) 只写凭据管理——均依赖同一底座（**secret backend/catalog + scoped grants + tool-permissions UI 的服务端强制契约**），据 #12373 说明该底座仍处于"RFC 投票暂停"状态，短期内难以批量落地

**路线图锚点**：[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) `Roadmap to v1.0.0` 已替代 FND-001 §6 的版本计划，是判断各项功能落点的主要依据，建议维护者在其中标注 V5 注册表与热切换的实际排期。

---

## 7. 用户反馈摘要

**痛点（不满意）**
1. **静默失败零容忍** —— #9779 用户明确指出"文档说可选、有默认值，实际整个子系统没加载，没有错误、警告、日志行"。这类"看起来能用其实没用"的问题对运维信任损伤极大。
2. **可中断性缺失** —— #8794 描述中止后上下文被清空，"整步像从未发生"，用户期望的是**可恢复的中间态**而非全量丢弃。
3. **默认配置下能力形同虚设** —— #13267 揭示默认 `embedding_provider=none` 时记忆写入正常但永不召回，用户对"存了却用不上"的隐性降级尤为敏感。
4. **认证流程断裂** —— #10828 设备码登录 404 直接阻塞新用户接入 openai-codex provider。
5. **通道可靠性** —— #9661 的"已 ACK 但消息被丢弃"是最难排查的一类问题，用户侧表现为偶发丢消息。

**典型使用场景**
- **企业安全运维**：#12690 / #12447 / #12373 三条同作者 Issue 勾勒出清晰画像——需要 Agent 访问远程文件、SIEM（Wazuh）等敏感资源，但要求"命名根 + 显式授权 + 只读有界操作 + 复用现有 secret 引用"，即**在保留审计与最小权限前提下使用 Agent**，而非简单禁用。
- **自托管 / 私有化部署**：#13217 要求 `image_gen` 走 OpenAI 兼容自建端点，明确表达"不想被 fal.ai 单点绑定"。
- **多 Agent 并行编排**：#13258 场景为 Research 在流式输出、Support 在等工具返回时切换模型，"两个 turn 都该正常完成"——说明用户已在跑真实的多 Agent 常驻负载。

**满意/正向信号**
- #12712 获得全量唯一 1 个 👍，说明长期路线图透明化本身受到认可；但反馈量极低，社区在路线图讨论上的参与意愿仍待激活。
- 本周三条安全 PR（#13286/#13288/#13289）均属用户不易察觉的"内部加固"，属于维护者主动发现的负向风险，是项目成熟度正向指标。

---

## 8. 待处理积压

**⚠️ 高优先级：长期无进展的关键缺陷**

| Issue | 开放时长 | 等级 | 风险 |
|---|---|---|---|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 自 2026-07-07，**约 5 个月** | S1 / P1 | 核心循环状态丢失，工作流阻断 |
| [#9661](https://github.com/zeroclaw-labs/zeroclaw/issues/9661) | 自 2026-08-02，**约 4 个月** | P1 | 消息静默丢弃 |
| [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) | 自 2026-07-09，**约 5 个月** | Tracker / 高风险 | 仍有 4 Issue + 3 PR 未收口，记忆能力交付节点不明 |
| [#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828) | 自 2026-09-13，约 3 个月 | P1 / S3 | 新用户接入阻塞，等级标注矛盾（P1 却标 S3） |
| [#9336](https://github.com/zeroclaw-labs/zeroclaw/issues/9336) | 自 2026-07-24，约 4.5 个月 | P2 / `status:parking-lot` | TodoWrite 计划事件在 Web 面板渲染，已显式进停车位 |
| [#11620](https://github.com/zeroclaw-labs/zeroclaw/issues/11620) | 自 2026-10-08 | P3 / in-progress | ZeroCode 消息时间戳缺失，已 in-progress 但无 PR |

**⚠️ 高优先级：PR 审查积压（46 条待合并）**

- **V5 注册表堆叠链已停滞近 1 个月**：[#12455](https://github.com/zeroclaw-labs/zeroclaw/pull/12455)、[#12456](https://github.com/zeroclaw-labs/zeroclaw/pull/12456)、[#12457](https://github.com/zeroclaw-labs/zeroclaw/pull/12457)、[#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450)、[#12452](https://github.com/zeroclaw-labs/zeroclaw/pull/12452)、[#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453) 均自 **2026-11-15** 开盘，全部 `OPEN`。堆叠 PR 天然要求顺序合入，任一环节卡住即整链阻塞。其中 [#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450) 标记 `needs-author-action`、[#12456](https://github.com/zeroclaw-labs/zeroclaw/pull/12456) 标记 `needs-maintainer-review`，建议优先解链。
- **[#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) SimpleX 消息/语音/加密通话**（size:XL，自 2026-11-09，约 1 个月）—— 大范围新增通道能力，长期无审查反馈。
- **[#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) skills 字面量参数避开 shell 求值** —— 标记 `needs-author-action` 与 `risk:high`，属安全相关改动，不宜长期悬置。
- **[#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) 本地 Turso 记忆后端预览** —— 明确标注"Draft for design feedback, not a merge request yet"，但**已挂起 14 天未获设计反馈**，建议维护者直接给出"采纳/不采纳"结论。
- **[#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844) Codex 网页搜索后端** —— 摘要中提示"须先合入日志前置 PR #13002，未修补的 master 仍会把原始参数写入共享执行器失败事件"，存在**明确的安全前置依赖**，应优先处理依赖项。

**待设置动作**
- [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) 提交者明确请求维护者将正式 assignee 设为其账号（GitHub 当前拒绝贡献者更新 assignee 的权限），属可立即解决的管理性阻塞。

---

## 附：数据说明

- 本报告基于 2026-12-12 抓取的 GitHub 数据快照生成，Issue/PR 状态可能随后续操作变化。
- PR 列表仅展示评论数最多的 20 条（且该 20 条的评论数字段均为 `undefined`，无法据此排序），其余 30 条未纳入分析；4 条已合并/关闭的 PR 亦未在展示范围内，因此第 3 节未对其变更内容做具体归因。
- 反应数（👍）在全量样本中仅 #12712 有 1 个，社区表情反馈数据稀疏，不足以做情绪量化分析。

---
*报告生成：AI 智能体与个人 AI 助手开源项目分析*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报
**日期：2026-12-12** ｜ 数据窗口：过去 24 小时

---

## 1. 今日速览

今日 PicoClaw 无新版本发布，整体处于**维护与积压清理**状态：24 小时内 2 条 Issue 更新、9 条 PR 更新，但 7 条 PR 均为关闭（含多条 `stale` 标记），仅 2 条 PR 保持开启。活跃度评估为**中等偏低**——吞吐量主要来自 stale 清理而非新功能交付，社区讨论热度较低（评论数 2–3，点赞均为 0）。值得关注的是，Web 聊天输入卡顿的 Bug（#3475）与其修复 PR（#3476）同日以 stale 关闭，存在“问题未真正修复即被关闭”的风险，建议维护者复核。另一方面，第三方模型/聚合服务商（AI/ML API、MiniMax-M4）的接入诉求持续出现，显示生态扩展是当前外部关注重点。

---

## 2. 版本发布

无新版本发布。最近版本信息来自 Issue #3475 中用户报告的 **v0.3.1**（Go 运行环境，DeepSeek 提供商，Ubuntu 22.04 服务端 + Windows Chrome 前端）。

---

## 3. 项目进展

今日 7 条 PR 关闭，但多为长期积压或 stale 清理，**实质性功能推进有限**：

| PR | 内容 | 状态判断 |
|---|---|---|
| [#3476](https://github.com/sipeed/picoclaw/pull/3476) | 修复 Web 聊天输入卡顿：将草稿状态隔离到 `ChatComposer`，避免每次输入触发历史消息重渲染与 Markdown/语法高亮重复解析 | 关闭（stale），**修复是否落地存疑** |
| [#3483](https://github.com/sipeed/picoclaw/pull/3483) | 修复 DuckDuckGo 搜索结果中标题/URL 与摘要错位的问题 | 仍开启（stale），待合并 |
| [#3485](https://github.com/sipeed/picoclaw/pull/3485) | 为直连 MiniMax 提供商增加 MiniMax-M4 预设，修复 `thinking_level` 被丢弃及工具结果中推理内容被剥离的问题 | 仍开启（stale），待合并 |
| [#3474](https://github.com/sipeed/picoclaw/pull/3474) | Dependabot：`aws-sdk-go-v2` 1.42.0 → 1.48.0 | 关闭（stale），依赖升级未合入 |
| [#3473](https://github.com/sipeed/picoclaw/pull/3473) | Dependabot：Azure `azcore` 1.22.0 → 1.24.0 | 关闭（stale），依赖升级未合入 |
| [#423](https://github.com/sipeed/picoclaw/pull/423) | WIP：多智能体协作框架（Blackboard 共享上下文、agent handoff、发现工具） | 关闭；自 2026-02 起长期挂起，属积压清理 |
| [#2379](https://github.com/sipeed/picoclaw/pull/2379) | Telegram Codex Orchestrator 功能分支 | 关闭；自 2026-04 起长期挂起，属积压清理 |
| [#1543](https://github.com/sipeed/picoclaw/pull/1543) / [#1560](https://github.com/sipeed/picoclaw/pull/1560) | 批量合并早期 PR（Dockerfile、配置文档、Cron 服务/命令、Steering 规范等） | 关闭；3 月遗留的批量合并 PR 被清理 |

**进展评价**：今日动作以“减负”为主，未观察到新合并的功能主线。Web 前端性能、搜索正确性、模型提供商适配三条修复线均已具备代码，但停留在开启/关闭边界，建议优先推动 #3483、#3485 合入，并确认 #3476 的修复是否被其他提交覆盖。

---

## 4. 社区热点

今日整体讨论量低，相对热点如下：

1. **[Issue #3484](https://github.com/sipeed/picoclaw/pull/3484) — 将 AI/ML API 添加为命名的 OpenAI 兼容提供商**（OPEN，2 评论，2026-12-02 创建，12-11 更新）
   - 提出者为 AI/ML API 官方团队（aimlapi.com），诉求是让持有其 API Key 的 PicoClaw 用户能在 Web UI 中直接选择该聚合服务（宣称 10,000+ 模型与 MCP 工具、40 万+ 用户）。
   - **背后诉求**：PicoClaw 的 provider 配置体系希望获得“一等公民”式的命名提供商支持，而非让用户手工填写 base URL；同时也反映第三方聚合平台希望借助开源客户端获取分发入口。

2. **[Issue #3475](https://github.com/sipeed/picoclaw/issues/3475) — Web 聊天输入明显卡顿**（CLOSED stale，3 评论）
   - 长会话中开启 reasoning/tool 输出可见时，输入延迟显著；是今日评论数最多的话题，且直接对应 PR #3476。

3. **[PR #3485](https://github.com/sipeed/picoclaw/pull/3485) — MiniMax-M4 直连支持**（OPEN stale）
   - 反映用户对国产模型新版本快速跟进的需求，且涉及 reasoning 内容在工具调用链路中的保留问题。

---

## 5. Bug 与稳定性

按影响程度排序：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高（UX 性能）** | [#3475](https://github.com/sipeed/picoclaw/issues/3475) Web 聊天界面输入卡顿/掉帧：长会话 + reasoning/tool 输出可见时，每次草稿编辑触发全页重渲染、Markdown 解析与语法高亮重复执行；环境为 v0.3.1 + DeepSeek + Ubuntu 22.04 服务端 / Windows Chrome | 已关闭（stale），**疑似未修复** | [#3476](https://github.com/sipeed/picoclaw/pull/3476) 已关闭（stale），需确认是否被替代实现覆盖 |
| **中（结果正确性）** | [#3483](https://github.com/sipeed/picoclaw/pull/3483) 对应的搜索缺陷：DuckDuckGo 结果中标题/URL 与摘要分别收集到两个列表，首个结果无摘要时，第二条结果的摘要会错配到第一条 URL 下 | 修复 PR 开启中（stale） | 自身即 fix PR，待合并 |
| **中（模型行为）** | [#3485](https://github.com/sipeed/picoclaw/pull/3485) 对应缺陷：直连 MiniMax provider 在构造 MiniMax-M4 请求前丢弃 `thinking_level`，并在返回工具结果时剥离模型推理内容 | 修复 PR 开启中（stale） | 自身即 fix PR，待合并 |
| **低（依赖健康）** | [#3474](https://github.com/sipeed/picoclaw/pull/3474) AWS SDK、[#3473](https://github.com/sipeed/picoclaw/pull/3473) Azure azcore 升级被 stale 关闭 | 未合入 | 无替代 PR，存在依赖落后与安全补丁滞后风险 |

**稳定性结论**：今日无崩溃/回归类新报告；主要风险是“stale 机制误伤”——高影响的 Web 性能问题与其修复 PR 同时被关闭，若未实际合入，将在下一版本继续影响长会话用户。

---

## 6. 功能请求与路线图信号

1. **命名化的 OpenAI 兼容提供商（[#3484](https://github.com/sipeed/picoclaw/issues/3484)）**
   - 需求明确、实现成本相对可控（provider 注册 + Web UI 下拉项 + 文档），且有厂商主动配合。结合已有 provider 协议重构历史（PR #213 已被引用为已合并基础），**纳入下一版本的概率较高**。

2. **MiniMax-M4 直连预设（[#3485](https://github.com/sipeed/picoclaw/pull/3485)）**
   - 代码已就绪，仅缺 review/合并；属于“新模型快速跟进”类需求，建议优先纳入。

3. **多智能体协作框架（[#423](https://github.com/sipeed/picoclaw/pull/423)）**
   - 包含 Blackboard 共享上下文、agent handoff、发现工具，构想与 PicoClaw 的“个人 AI 助手 + 多 agent”定位高度契合；但 PR 自 2 月起 WIP 并于今日关闭，说明**短期内不会进入主线**，路线图信号为“延期/重设计”。

4. **Telegram Codex Orchestrator（[#2379](https://github.com/sipeed/picoclaw/pull/2379)）**
   - 渠道侧编排能力探索，长期未推进后关闭；短期不建议期待。

5. **Web 搜索质量与前端性能**
   - #3483、#3476 表明社区正在为 Web 使用体验补短板，属于“可用性债务”而非新功能。

---

## 7. 用户反馈摘要

- **真实痛点（性能）**：Web 端在长会话、reasoning 与 tool 输出可见的场景下输入卡顿，用户明确给出复现环境（v0.3.1 / DeepSeek / Ubuntu 22.04 + Windows Chrome），说明该组合是实际生产用法；问题挂起 14 天后以 stale 关闭，易造成“反馈无响应”的负面感知。
- **使用场景**：服务端部署（Ubuntu 22.04）+ 浏览器远程访问 Web 聊天界面，属于典型的自托管个人助手用法。
- **生态诉求**：第三方聚合平台希望被列为内置 provider，用户希望“填 Key 即用”，减少手工配置 base URL / 模型名的摩擦；同时希望新模型（MiniMax-M4）在 reasoning、tool call 链路上行为完整，不被静默降级。
- **满意度信号**：今日无点赞、无新增正面反馈；评论量低（2–3 条），社区参与度偏冷，需通过更及时的 stale 处理与 review 响应来维持贡献者信心。

---

## 8. 待处理积压

1. **[PR #3483](https://github.com/sipeed/picoclaw/pull/3483)（OPEN，stale）** — DuckDuckGo 摘要错配修复，创建 2026-12-02，已带 stale 标记。属于小范围、低风险的正确性修复，建议尽快 review 合入，避免二次 stale 关闭。
2. **[PR #3485](https://github.com/sipeed/picoclaw/pull/3485)（OPEN，stale）** — MiniMax-M4 支持，创建 2026-12-04。模型适配类 PR 时效性强，拖延会快速贬值。
3. **[Issue #3484](https://github.com/sipeed/picoclaw/issues/3484)（OPEN，stale）** — AI/ML API provider 请求，已 10 天无维护者实质回应；涉及第三方厂商合作，建议给出明确的产品态度（接受/拒绝/待定）。
4. **[Issue #3475](https://github.com/sipeed/picoclaw/issues/3475) / [PR #3476](https://github.com/sipeed/picoclaw/pull/3476)** — 高影响 Web 性能问题及修复被 stale 关闭，建议维护者确认修复是否进入代码库；若未进入，应重新开启或另提 PR。
5. **依赖升级 [#3474](https://github.com/sipeed/picoclaw/pull/3474) / [#3473](https://github.com/sipeed/picoclaw/pull/3473)** — Dependabot PR 被 stale 关闭，AWS SDK 与 Azure azcore 停留在旧版本，建议建立定期合并策略，避免安全与兼容性债务累积。

---

### 健康度小结

| 维度 | 评价 |
|---|---|
| 交付节奏 | ⚠️ 偏低：0 版本、0 确认合并的新功能，关闭量主要来自 stale 清理 |
| 社区活跃 | ⚠️ 偏冷：评论 2–3 条、点赞 0，但出现了厂商主动提交需求 |
| 响应及时性 | ❌ 需改进：2 条开启 PR 与 1 条开启 Issue 均被标 stale，高影响 Bug 修复被关闭 |
| 生态扩展 | ✅ 正向：AI/ML API、MiniMax-M4 显示外部集成意愿 |
| 技术债 | ⚠️ 依赖升级被 stale 关闭，Web 前端性能债未确认偿还 |

**建议今日动作**：① 复核 #3475/#3476 的实际修复状态；② 优先合入 #3483、#3485；③ 对 #3484 给出明确产品结论；④ 调整 stale 策略，对带 fix PR 的 Bug 与依赖升级设置更长保留期或人工复核。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报 · 2026-12-12

> 数据窗口：过去 24 小时（截至 2026-12-12）｜来源：GitHub agentscope-ai/QwenPaw

---

## 1. 今日速览

- 今日项目活跃度**高**：Issues 更新 11 条（新开/活跃 10、关闭 1），PR 更新 9 条，全部处于待合并状态。
- **零合并、零发布**：9 个 PR 均未合入，其中 3 个是针对今日/近日 Bug 的修复 PR，表明修复已在排队但尚未落地。
- Bug 报告集中爆发：`@yaozy2020` 单日提交 5 条 Bug（#9218–#9222），集中在 CLI 启动、端口绑定、IPv6 主机解析和 WebSocket 升级路径，指向**启动与路由层的系统性健壮性问题**。
- 社区侧出现两项有分量的功能信号：多 Agent 并行调用（#9134）与 MCP 工具权限 UX 优化（#9191）。
- 整体健康度：**问题发现快、修复响应快，但合并吞吐偏低**，PR 积压（尤其 XXL/XXXL 级 PR）需关注。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

今日**无 PR 合并、无 Issue 关闭（除 #8875）**，项目推进主要体现在“修复就绪、等待评审”层面：

| PR | 规模/标签 | 对应问题 | 状态 |
|---|---|---|---|
| [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) fix(cli): 内联 `chats create` 不再发送空 id | XS / first-time-contributor | #9222 | 待合并 |
| [#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217) fix(channels): 保留未知出站目标错误 | S | #9216 | 待合并 |
| [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) fix(audio): macOS 查找 Homebrew ffmpeg | S | #6831 | 待合并 |
| [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210) fix(providers): 识别 STRATA 上下文溢出 400 | S | — | 待合并 |
| [#9214](https://github.com/agentscope-ai/QwenPaw/pull/9214) fix(providers): 内存保护拒绝归类为瞬时错误 | S | — | 待合并 |
| [#9211](https://github.com/agentscope-ai/QwenPaw/pull/9211) test(app): 符号链接测试能力感知 | S | — | 待合并 |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) docs(agents): 并行前台委派指引 | S / first-time-contributor | #9134 方向 | 待合并 |

**判断**：今日进展以“小步修复 + 文档对齐”为主，`size/S` 及以下 PR 占 8/9，评审成本低，具备快速合入条件；但两个大型 PR（#8719 XXXL、#9154 XXL）仍在 Review 中，是本周期的关键路径。

---

## 4. 社区热点

**① [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) [enhancement] Multiple Chat Agents（3 评论，今日讨论最多）**
诉求：允许单次请求内**并行**调用多个 `chat_agents`，无需串行等待。该诉求与今日 PR [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213)（引导模型在同一响应中发起多个 `chat_with_agent` 调用）方向高度一致，说明“多 Agent 并行委派”正从需求走向落地。

**② [#8875](https://github.com/agentscope-ai/QwenPaw/issues/8875) [CLOSED] MCP streamable_http 客户端将服务端 4xx 误报为 "not connected"（2 评论）**
今日唯一关闭的 Issue，反映 MCP 传输层的错误语义问题已收敛，对 MCP 生态集成是正向信号。

**③ [#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) [enhancement] MCP 工具与权限面板 UX 优化（2 评论）**
用户痛点具体：切换单个开关即关闭面板，导致批量配置工具权限极其繁琐，建议保持面板常开或记忆滚动位置。

**④ [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) / [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219)（各 2 评论）**
CLI 内联创建会话 422、WebSocket 升级 500，均已有明确的根因分析（空 id、重复 Date 头），并已有修复 PR [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223)。

---

## 5. Bug 与稳定性

按影响面排序：

### 🔴 高严重度

**1. [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) Workspace 因 `transcript_catalog.db` 孤立行整体启动失败**
单条孤儿记录（`transcript_files` 指向已删除的 `transcripts/<storage_id>.db`）导致**整个 workspace 无法启动**，所有请求返回 HTTP 500 `unable to open database file`。属于“单点数据损坏→全面不可用”的放大失效，建议修复时同时加入目录/文件一致性校验与降级跳过。**暂无 fix PR。**

**2. [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) 出站路由错误被降级 + `response_handle` 丢失**
`OUTBOUND_TARGET_UNKNOWN` 被 RPC 层降级为 `INTERNAL_ERROR`，且失败时 `meta["response_handle"]` 被丢弃，导致**永久不可投递的消息被无限重试，已暂存消息无法重放**。这是数据一致性/资源浪费双风险。**已有 fix PR [#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217)（覆盖 8 个渠道驱动）。**

**3. [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) SDK channel WebSocket 升级返回 HTTP 500**
worker 与 Uvicorn 同时提供 `Date` 头导致升级失败，影响 SDK 双 workspace 场景。**暂无 fix PR。**

### 🟠 中严重度

**4. [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) `qwenpaw chats create` 内联形式返回 422**
`ChatSpec` 由 `id` 推导 `storage_id` 且要求非空，CLI 发送 `"id": ""` 被拒。`-f` 形式可绕过。**已有 fix PR [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223)。**

**5. [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) `app --port 0` 后 Relay 目标与 channel ingress 端口未更新**
Uvicorn 成功分配了动态端口，但两个消费者仍持有 pre-bind 值（端口 0）。影响动态端口/容器化部署场景。**暂无 fix PR。**

**6. [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) 主机记录为 `::1` 时 Agent 工具构造非法 API URL**
`resolve_agent_api_base_url` 未对 IPv6 字面量加方括号，HTTPX 客户端构造阶段即失败。属 IPv6 环境可用性问题。**暂无 fix PR。**

### 🟡 低严重度 / 工具链

**7. [#9221](https://github.com/agentscope-ai/QwenPaw/issues/9221) Mocked Hub CLI 启动残留伪 API endpoint，污染后续 pytest 用例。**（测试隔离问题）

**8. [#9211](https://github.com/agentscope-ai/QwenPaw/pull/9211) Windows 无符号链接权限下 app 测试 setup 失败（WinError 1314）。**（已有 PR，测试健壮性）

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 落地判断 |
|---|---|---|
| **多 Agent 并行调用** | [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) | 强信号。文档 PR [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) 已开始引导模型并行发起 `chat_with_agent`，说明团队在“提示层先行”，核心并发调度可能随后跟进。 |
| **可插拔会话存储** | [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)（XXL，Under Review） | 已有实现，SQLite 为默认、workspace 级插件扩展点，预计进入下一版本的核心架构变更。 |
| **运行时 base-path 部署** | [#8719](https://github.com/agentscope-ai/Pull/8719)（XXXL，Under Review） | 解决反向代理子路径下 Console 资源/API/登录跳转错位，对 pip/uv/Docker 部署均有益，属部署体验类高价值 PR。 |
| **MCP 工具权限批量配置 UX** | [#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) | 纯前端交互优化，实现成本低、用户感知强，适合作为 Console 迭代的小版本内容。 |
| **Provider 错误分类精细化** | [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210)、[#9214](https://github.com/agentscope-ai/QwenPaw/pull/9214) | 已提交，属稳定性增强，预计随下一补丁版本合入。 |

---

## 7. 用户反馈摘要

- **部署与自托管场景痛点突出**：`--port 0`、`::1` 主机、反向代理子路径（#8719）等问题的集中出现，说明用户大量使用**非默认部署形态**（容器、IPv6、子路径代理），而 CLI/启动层对动态与边缘配置的适配不足。
- **“一次失败拖垮全局”的容忍度极低**：#9215 的孤立 DB 行导致整个 workspace 不可用，#9216 的永久失败消息被无限重试，均反映用户对**故障隔离与降级能力**的期待高于功能新增。
- **MCP 生态使用深入**：#8875（streamable_http 错误语义）、#9191（工具权限批量配置）表明用户已在生产级使用 MCP 工具链，对错误信息准确性和配置效率敏感。
- **贡献者活跃度良好**：今日出现 2 个 `first-time-contributor` PR（#9223、#9213），且 #9222 报告后当日即有修复 PR，社区“报告—修复”闭环速度快。
- 未发现对使用体验的明确满意反馈；近期反馈以**缺陷与效率改进**为主，属项目进入深水区的典型特征。

---

## 8. 待处理积压

| 条目 | 创建时间 | 积压时长 | 说明 |
|---|---|---|---|
| [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) macOS Desktop 本地 Whisper 显示 `ffmpeg: disabled` | 2026-08-08 | **约 4 个月** | 长期未闭环，今日终于有对应修复 PR [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212)（PATH 回退 `/opt/homebrew/bin/ffmpeg`），建议优先合入以关闭该长期 Issue。 |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) Console 运行时 base-path 部署（XXXL） | 2026-11-13 | **约 1 个月** | 体积大、涉及面广，长期停留 Under Review，建议拆分或明确评审排期，避免长期悬空。 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) 可插拔会话存储（XXL） | 2026-12-08 | 4 天 | 架构级变更，Review 周期可预期，但需关注与 #9215（transcript DB 健壮性）的潜在交集。 |
| [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) 多 Agent 并行调用 | 2026-12-08 | 4 天 | 有 3 条评论、方向明确，建议维护者给出路线图回应（是否纳入下一版本）。 |

---

**维护者行动建议（按优先级）**
1. 优先合入 [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223)、[#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217)、[#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212)——低风险、闭环三个明确 Bug。
2. 对 #9215 给出故障隔离方案（孤儿记录跳过 + 告警），避免单点数据损坏导致 workspace 全局不可用。
3. 为 #8719 制定拆分/评审计划，解除 1 个月的 Review 阻塞。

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