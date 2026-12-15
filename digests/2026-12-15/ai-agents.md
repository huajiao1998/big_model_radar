# OpenClaw 生态日报 2026-12-15

> Issues: 500 | PRs: 500 | 覆盖项目: 7 个 | 生成时间: 2026-12-15 15:50 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [QwenPaw](https://github.com/agentscope-ai/qwenpaw)
- [hermes-agent](https://github.com/NousResearch/hermes-agent)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报｜2026-12-15

> 数据说明：Issues/PR 样本均以过去 24 小时更新的 500 条为上限；PR 评论数字段未提供，热点 PR 按优先级、规模、标签与合并就绪度筛选。以下分析基于给定 GitHub 数据。

---

## 1. 今日速览

- **开发活跃度维持高位**：过去 24 小时 Issues 更新 500 条，其中新开/活跃 302 条、关闭 198 条；PR 更新 500 条，其中待合并 311 条、已合并/关闭 189 条。
- **发布节奏密集**：24 小时内发布 2 个版本，包括 `v2026.12.15-beta.1` 与聚合型稳定版 `v2026.12.12`。后者包含 **2,017 commits、1,278 PRs、200 contributors**，是一次大规模版本交付。
- **稳定性仍是主要矛盾**：P0 插件激活失败 [#152275](https://github.com/openclaw/openclaw/issues/152275)、P1 内存/上下文性能回归 [#185111](https://github.com/openclaw/openclaw/issues/185111)、[#169797](https://github.com/openclaw/openclaw/issues/169797) 等问题仍开放，且多数未标注 fix PR。
- **社区讨论集中在“静默失败”与资源占用**：评论最多的问题为子代理完成结果静默丢失 [#44925](https://github.com/openclaw/openclaw/issues/44925)（33 条评论）、ARM64 启动内存 [#192547](https://github.com/openclaw/openclaw/issues/192547)（32 条）、大会话上下文读取性能 [#185111](https://github.com/openclaw/openclaw/issues/185111)（28 条）。
- **项目健康度评估**：交付吞吐高、版本迭代快；但 311 个待合并 PR 与大量 `stale` 高优 Issue 表明审查与分诊带宽是当前瓶颈，需警惕长期积压削弱社区信任。

---

## 2. 版本发布

### `v2026.12.15-beta.1`

**发布链接**：[GitHub Releases](https://github.com/openclaw/openclaw/releases)

**更新亮点**：
- **iPhone Side Chat**：可从已保存对话中打开 Side Chat，就当前对话提问，而不打断 agent 正在执行的工作。[#220405](https://github.com/openclaw/openclaw/issues/220405)，相关 [#220404](https://github.com/openclaw/openclaw/issues/220404)。
- **ACP agent 运行中修正**：当 ACP agent 正在工作时发送修正消息，agent 可在执行中响应该消息（摘要在此处截断，完整说明需查阅 Release Notes）。
- **破坏性变更**：给定摘要未列出破坏性变更。
- **迁移建议**：这是 beta 版本，建议先在测试环境验证；生产环境升级前阅读完整 Release Notes，并重点回归 iPhone Side Chat、ACP 长任务中断/修正路径。

### `v2026.12.12`

**发布链接**：[GitHub Releases](https://github.com/openclaw/openclaw/releases) ｜ [Release Notes](https://docs.openclaw.ai/releases)

**版本规模**：
- 2,017 commits
- 1,278 pull requests
- 200 contributors

**说明**：该版本为聚合型稳定版，Release Notes 与 Changelog 内容一致。给定摘要未列出具体破坏性变更或迁移步骤；鉴于版本规模较大，建议升级前备份状态库与配置，分阶段灰度，并重点验证插件兼容性、Gateway 启动、模型目录与消息投递链路。

---

## 3. 项目进展

### 3.1 整体推进量

- **PR 侧**：过去 24 小时 189 个 PR 完成合并/关闭，311 个仍待处理。合并/关闭占比约 **37.8%**。
- **Issue 侧**：198 个 Issue 关闭，302 个新开/活跃，关闭占比约 **39.6%**。
- **版本侧**：`v2026.12.12` 以 2,017 commits、1,278 PRs 的规模落地，是今日最大的项目推进信号。

> 注：给定 PR 样本仅列出 OPEN 状态 PR，未提供已合并 PR 明细，因此无法逐条核验“今日合并的重要 PR”。以下从“已关闭 Issue”和“接近合并的高优先级 PR”两个维度观察进展。

### 3.2 今日关闭的重要 Issue

| Issue | 类型 | 关闭意义 |
|---|---|---|
| [#143752](https://github.com/openclaw/openclaw/issues/143752) | P0 包激活中断 | 修复“中断的包激活可能使 canonical CLI  stranded”的高危稳定性问题，降低升级回滚风险。 |
| [#211982](https://github.com/openclaw/openclaw/issues/211982) | P2 安全边界 | Android 通知标题/正文进入 agent 时缺少外部内容边界，关闭有助于降低提示注入风险。 |
| [#144830](https://github.com/openclaw/openclaw/issues/144830) | P2 安全/代理 | Secret egress proxy 无法连接私有信任/自签名 HTTPS 上游，影响企业内网集成。 |
| [#58289](https://github.com/openclaw/openclaw/issues/58289) | P2 认证/模型 | 非主 agent 缺失 `models.json` 导致 “Unknown model”，关闭改善多 agent 配置可靠性。 |
| [#193736](https://github.com/openclaw/openclaw/issues/193736) | P2 稳定性 | Gateway 启动时插件源 materialization 触发大量 FD 警告，关闭减少启动噪声。 |
| [#212259](https://github.com/openclaw/openclaw/issues/212259) | P2 多 agent | `agents.ownership: "explicit"` 下 activity-recap WARN 风暴，关闭改善多 agent 日志健康度。 |
| [#222495](https://github.com/openclaw/openclaw/issues/222495) | P3 CLI | `openclaw update` 经 Gateway 分发时被错误记录为 `trigger: "api"` / `webchat`，关闭提升审计准确性。 |
| [#188953](https://github.com/openclaw/openclaw/issues/188953) | P2 CLI | `openclaw wiki` 在 explicit ownership 多 agent 配置下忽略默认 systemAgent，关闭改善 CLI 一致性。 |

### 3.3 接近合并的高价值 PR

| PR | 优先级/规模 | 推进内容 |
|---|---|---|
| [#200938](https://github.com/openclaw/openclaw/pull/200938) | P2 / XL / ready for maintainer look | 长对话中按 ↑ 可回溯更早 prompt，而无需加载完整聊天历史。 |
| [#217775](https://github.com/openclaw/openclaw/pull/217775) | P1 / security | 保留 chat `/approve` 的 reviewer custody 与 owner 校验，修复外部聊天审批身份缺失风险。 |
| [#218353](https://github.com/openclaw/openclaw/pull/218353) | P1 / security | 允许 session 创建者一次性授权受邀参与者调用某工具，细化多人会话权限。 |
| [#222718](https://github.com/openclaw/openclaw/pull/222718) | P2 / XL | 将 profile cache 默认值应用到 Responses 请求路径。 |
| [#223327](https://github.com/openclaw/openclaw/pull/223327) | P2 / ready for maintainer look | 保留 Google Interactions 返回的模型确认信息，修复模型校验误判。 |
| [#223276](https://github.com/openclaw/openclaw/pull/223276) | P1 / crash-loop | 修复 Codex 插件原地更新后对话不可用、需重启 Gateway 的问题。 |

**推进判断**：今日项目在“包激活可靠性、安全边界、认证/模型解析、CLI 一致性”上取得实质进展；但 PR 审查积压仍高，若 #217775、#218353、#223276 等 P1 PR 能尽快合并，将显著改善安全与稳定性指标。

---

## 4. 社区热点

### 4.1 评论最多的 Issues

| Issue | 评论 | 标签/严重度 | 核心诉求 |
|---|---:|---|---|
| [#44925](https://github.com/openclaw/openclaw/issues/44925) 子代理完成静默丢失 | 33 | P2 / message-loss / stale | 子代理任务完成结果丢失，无重试、无通知、超时无自动重启；用户要求可靠投递与可观测性。 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) ARM64 启动内存过高 | 32 | P2 / crash-loop | 1 GiB 内存限制下 Gateway 可启动但首个模型响应前 OOM；边缘/ARM 部署诉求强烈。 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取全量扫描 | 28 | P1 / diamond lobster / ux-friction | 23 万事件会话每次 context snapshot 读取 19–25 秒；需要先应用模型上下文限制再扫描。 |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) write 工具缺少 append 模式 | 20 | P2 / data-loss / stale | 隔离 cron session 覆盖共享文件，造成静默数据丢失；需要 append 语义与并发保护。 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) gateway restart 误报失败 | 17 | P2 / stale | 重启成功却报告失败且退出码 0；60 秒 readiness 预算硬编码不可配置。 |
| [#152275](https://github.com/openclaw/openclaw/issues/152275) 插件激活失败导致模型目录/回复不可用 | 14 | P0 / message-loss / crash-loop | 插件替换提交后激活失败，Gateway 停止服务模型元数据与回复分发，直至重启。 |
| [#169797](https://github.com/openclaw/openclaw/issues/169797) Gateway 内存回归 | 13 | P1 / crash-loop | 单 CPU 主机上 2026.9.9/10.1 内存约为 2026.9.4 的 2.5 倍，启动与首回复慢 3–5 倍。 |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) 沙箱 agent 开放 skill_workshop | 12 | P2 / security | 希望提供 opt-in 配置，让沙箱 agent 使用 `skill_workshop` 工具，当前硬禁用无覆盖。 |

### 4.2 高关注 PR

> PR 评论数字段缺失，以下按优先级、规模、安全敏感度与合并就绪度筛选。

| PR | 关注点 |
|---|---|
| [#219019](https://github.com/openclaw/openclaw/pull/219019) | 自定义 LAN OpenAI-compatible server 的上下文窗口在 refresh 时被错误降为 128k，可能导致过早压缩；XL 规模、兼容性风险。 |
| [#223283](https://github.com/openclaw/openclaw/pull/223283) | 定时 agent 写入成功后因 provider overload 被整体重跑，覆盖第一次写入；数据丢失风险。 |
| [#221857](https://github.com/openclaw/openclaw/pull/221857) | 定时 reader 在 connector/skill 替换后仍可能读取未授权源；安全边界与 session-state 风险。 |
| [#217775](https://github.com/openclaw/openclaw/pull/217775) | P1 安全：chat `/approve` 的 reviewer 身份与 owner 校验。 |
| [#218353](https://github.com/openclaw/openclaw/pull/218353) | P1 安全：受邀参与者工具调用的一次性授权。 |
| [#223276](https://github.com/openclaw/openclaw/pull/223276) | P1 可用性：Codex 插件原地更新后对话不可用。 |
| [#136179](https://github.com/openclaw/openclaw/pull/136179) | P0 iOS 输入焦点保护，但长期 `stale`、`needs proof`，需维护者推进或关闭。 |

**热点分析**：社区关注点高度集中在 **“静默失败”**——子代理完成丢失、写文件覆盖、消息发送权限丢失、插件更新后对话中断。这类问题比单纯崩溃更伤害信任，因为用户无法感知失败，也无法恢复。其次是 **资源约束部署**（ARM64、单 CPU、69 agent 安装）与 **Gateway 生命周期**（重启、监听空窗、插件热更新）。

---

## 5. Bug 与稳定性

### 5.1 P0 / 高危

| Issue | 状态 | 影响与修复进展 |
|---|---|---|
| [#152275](https://github.com/openclaw/openclaw/issues/152275) 插件激活失败后模型目录与回复分发不可用 | OPEN / P0 | 插件替换提交后激活失败，Gateway 停止服务模型元数据与回复分发，直至受控重启。未标注 fix PR，属今日最高风险。 |
| [#143752](https://github.com/openclaw/openclaw/issues/143752) 包激活中断使 CLI  stranded | CLOSED / P0 | 今日关闭，降低升级/回滚过程中的 CLI 不可用风险。 |
| [#136179](https://github.com/openclaw/openclaw/pull/136179) iOS 受保护输入焦点丢失 | OPEN PR / P0 / stale | 已有 PR，但长期未推进且 `needs proof`；影响安全凭据输入与卡片自由文本。 |

### 5.2 P1 稳定性/数据/安全问题

| Issue | 状态/修复进展 | 影响 |
|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取全量扫描 | OPEN / 未标注 fix PR | 23 万事件会话读取 19–25 秒，严重影响大 session 可用性。 |
| [#169797](https://github.com/openclaw/openclaw/issues/169797) Gateway 内存回归 | OPEN / no-new-fix-pr | 单 CPU 主机内存 2.5×、启动/首回复慢 3–5×。 |
| [#135704](https://github.com/openclaw/openclaw/issues/135704) iMessage reflection 绕过 echo cache | OPEN / linked-pr-open | 出站 reflection 可能被当作新入站文本，造成重复/错乱消息。 |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) lean profile 后台 usage-refresh 失败替换共享 worker host | OPEN / no-new-fix-pr | 单次后台失败导致无关 turn 失败：“database connection was lost”。 |
| [#212504](https://github.com/openclaw/openclaw/issues/212504) system event 在 channel-bound session 丢失发送权限 | OPEN / no-new-fix-pr / security | 变更工具被拒绝，但被拒绝的发送仍可能投递，产生重复消息。 |
| [#176067](https://github.com/openclaw/openclaw/issues/176067) Windows 事件循环停顿 76–163 秒 | OPEN / no-new-fix-pr | 交互 turn 中 worker task timeout，SQLite reclamation 报错。 |
| [#217697](https://github.com/openclaw/openclaw/issues/217697) models.list RPC 与 session-row projection 阻塞主线程 | OPEN / no-new-fix-pr | 50 分钟内 1,094 次停顿、累计 1,048 秒，约三分之一墙钟时间。 |
| [#152846](https://github.com/openclaw/openclaw/issues/152846) Windows 同步 FS 系统调用阻塞主线程 60–68 秒 | OPEN / no-new-fix-pr | 端口仍监听但事件循环卡死，外部探针可复现。 |
| [#159373](https://github.com/openclaw/openclaw/issues/159373) 主线程堆每小时增长约 0.35 GiB | OPEN / fix-shape-clear | 13 agents、111 cron jobs 场景需每 12–15 小时重启。 |
| [#161190](https://github.com/openclaw/openclaw/issues/161190) Codex bridge 截断动态工具结果 | OPEN / no-new-fix-pr / data-loss | 大 JSON 结果在 Code Mode 中变为非法，导致数据丢失。 |
| [#216397](https://github.com/openclaw/openclaw/issues/216397) claude-cli turn 被 “Terminal accounting session changed” 拒绝 | OPEN / linked-pr-open | CLI 路径未报告其声明的 session writer，turn 成功率受影响。 |
| [#223144](https://github.com/openclaw/openclaw/issues/223144) turn 中插件安装/重载使重试与 fallback 全部失败 | OPEN / queueable-fix | 插件 generation 替换后，同模型重试与 fallback 均报 “operation was aborted”。 |
| [#222853](https://github.com/openclaw/openclaw/issues/222853) 69-agent 安装启动时 SQLite worker store 容量耗尽 | OPEN / needs-info | Gateway 启动即退出，升级回滚；需限制启动期 usage refresh。 |
| [#213522](https://github.com/openclaw/openclaw/issues/213522) WhatsApp 每约 10 分钟断连 | OPEN / needs-info | 精确 600/1200/1800 秒节奏，status=500，影响通道稳定性。 |

### 5.3 P2 值得关注

| Issue | 状态 | 影响 |
|---|---|---|
| [#44925](https://github.com/openclaw/openclaw/issues/44925) 子代理完成静默丢失 | OPEN / stale / no-new-fix-pr | 无重试、无通知、无自动重启；33 条评论，社区呼声高。 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) ARM64 启动内存 | OPEN / P2 / crash-loop | 1 GiB 限制下首个模型响应前 OOM。 |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) write 缺少 append | OPEN / stale / data-loss | cron session 覆盖共享 memory 文件。 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) gateway restart 误报失败 | OPEN / stale / no-new-fix-pr | 60 秒 readiness 硬编码，CLI 退出码错误。 |
| [#192688](https://github.com/openclaw/openclaw/issues/192688) 群聊空 final 发出错误提示 | OPEN / stale / no-new-fix-pr | 本应静默却向群组发送 “couldn't finish this request”。 |
| [#167862](https://github.com/openclaw/openclaw/issues/167862) `before_agent_finalize` revise 被忽略 | OPEN / fix-shape-clear | 插件拒绝的草稿仍被 finalize。 |
| [#168743](https://github.com/openclaw/openclaw/issues/168743) macOS Control UI 每 12–16 秒重连 | OPEN / stale / no-new-fix-pr | 4008 native auth 拒绝后无重试上限，日志告警刷屏。 |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) Gateway 子进程未清理 | OPEN / stale / no-new-fix-pr | 高 CPU/RSS、SQLite 锁竞争、WhatsApp pending-delivery。 |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) GitHub publication 缺列 | OPEN / source-repro | 升级后 `verified_email_json` 列缺失，发布失败。 |
| [#211410](https://github.com/openclaw/openclaw/issues/211410) 运维无法解除 automation blocker | OPEN / no-new-fix-pr | `blocked`/`needs_attention` 需等下一轮运行才可能恢复。 |
| [#208896](https://github.com/openclaw/openclaw/issues/208896) 3 GB agent DB 写锁 6–12 秒 | OPEN / no-new-fix-pr | 定时任务后 `database.domain.publish` 长时间持锁。 |
| [#217604](https://github.com/openclaw/openclaw/issues/217604) 图片缩放提示进入回复正文 | OPEN / fix-shape-clear | 用户看到 `[Image warning]` 文本块而非系统提示。 |

**稳定性判断**：今日关闭了 P0 #143752 与多个安全/认证 Issue，是积极信号；但 **P0 #152275 仍无 fix PR**，P1 中大量内存、事件循环、消息丢失问题集中在 Windows、ARM64、大 session、多 agent 场景，说明资源边界与平台差异仍是系统性风险。

---

## 6. 功能请求与路线图信号

| 需求 | 信号 | 可能节奏 |
|---|---|---|
| [#91676](https://github.com/openclaw/openclaw/issues/91676) 沙箱 agent 可选开放 `skill_workshop` | P2 / security / needs-product-decision | 需安全评审，短期难默认开放；可能以 opt-in 实验配置进入后续版本。 |
| [#63990](https://github.com/openclaw/openclaw/issues/63990) 多索引 embedding memory + 模型感知 failover | P3 / needs-product-decision | 涉及向量空间语义，属于中长期路线图。 |
| [#222195](https://github.com/openclaw/openclaw/issues/222195) 更新/重启期间保持 Gateway listener | P2 / UX / no-new-fix-pr | 运维价值高，可能优先于普通功能请求。 |
| [#197730](https://github.com/openclaw/openclaw/issues/197730) Telegram 与 WebUI 同一人显示为同一身份 | P2 / linked-pr-open | 多通道身份统一诉求明确，已有相关 PR，可能进入近期版本。 |
| [#51860](https://github.com/openclaw/openclaw/issues/51860) macOS 支持不登录启动 Gateway | P2 / security / stale | 家庭服务器/always-on 场景强需求，但涉及 LaunchAgents 权限模型。 |
| [#130251](https://github.com/openclaw/openclaw/issues/130251) allow-always 支持作用域化、过期授权 | P2 / security | 解释器脚本频繁重提示，安全与体验平衡问题；需产品决策。 |
| [#124987](https://github.com/openclaw/openclaw/issues/124987) CLI/Gateway turn 创建 standing intents | P2 / security / maintainer | 需 owner-principal scoping，安全设计优先。 |
| [#222639](https://github.com/openclaw/openclaw/issues/222639) 隐藏 Control UI 聊天停止无意义绘制/计时 | P2 / queueable-fix | 前端性能优化，修复形态较清晰，可能较快落地。 |
| [#223338](https://github.com/openclaw/openclaw/pull/223338) New Session 选择 Crabbox backend 与机器规格 | P2 / feature / XL | 云开发环境体验增强，已开 PR。 |
| [#200938](https://github.com/openclaw/openclaw/pull/200938) 不加载完整历史回溯旧 prompt | P2 / ready for maintainer look | 改动成熟，可能进入下一 beta。 |
| [#218353](https://github.com/openclaw/openclaw/pull/218353) 受邀参与者工具调用一次性授权 | P1 / security | 安全与协作场景关键，接近合并。 |
| [#223294](https://github.com/openclaw/openclaw/pull/223294) API-key profile 复用模型 provider 的 SecretRef | P2 / security / auth | 减少重复录入密钥，安全评审中。 |

**路线图信号**：下一阶段最可能落地的方向是 **安全权限细化**（审批、SecretRef、一次性工具授权）、**Gateway 可用性**（保持 listener、插件热更新）、**上下文/内存效率**（大 session、cache 默认值）以及 **多通道身份统一**。沙箱 skill、多索引 memory 等更偏中长期。

---

## 7. 用户反馈摘要

基于 Issue 摘要与评论热度，真实用户痛点集中在以下方面：

1. **静默失败最伤信任**
   - 子代理完成结果丢失且无通知 [#44925](https://github.com/openclaw/openclaw/issues/44925)。
   - `write` 工具覆盖共享文件 [#40001](https://github.com/openclaw/openclaw/issues/40001)。
   - system event 丢失发送权限但拒绝发送仍可能投递 [#212504](https://github.com/openclaw/openclaw/issues/212504)。
   - 插件重载使 turn 重试与 fallback 全部失败 [#223144](https://github.com/openclaw/openclaw/issues/223144)。
   - 用户诉求：**至少一次可靠投递、幂等、失败可见、可手动恢复**。

2. **资源受限环境部署困难**
   - ARM64 1 GiB 内存 OOM [#192547](https://github.com/openclaw/openclaw/issues/192547)。
   - 单 CPU 主机内存回归 [#169797](https://github.com/openclaw/openclaw/issues/169797)。
   - 69-agent 安装启动 SQLite 容量耗尽 [#222853](https://github.com/openclaw/openclaw/issues/222853)。
   - 3 GB agent DB 写锁 6–12 秒 [#208896](https://github.com/openclaw/openclaw/issues/208896)。
   - 用户场景：家庭服务器、Kubernetes 单 Pod、边缘 ARM、多 agent 常驻。

3. **Gateway 生命周期与升级体验**
   - `gateway restart` 成功却误报失败 [#161158](https://github.com/openclaw/openclaw/issues/161158)。
   - 更新/重启期间 6–7 秒无监听，请求被拒绝 [#222195](https://github.com/openclaw/openclaw/issues/222195)。
   - Codex 插件原地更新后对话不可用 [#223276](https://github.com/openclaw/openclaw/pull/223276)。
   - 用户诉求：**零停机升级、原子插件激活、可配置 readiness、明确退出码**。

4. **跨平台一致性不足**
   - Windows 事件循环长时间停顿 [#176067](https://github.com/openclaw/openclaw/issues/176067)、[#152846](https://github.com/openclaw/openclaw/issues/152846)。
   - macOS LaunchAgents 要求登录 [#51860](https://github.com/openclaw/openclaw/issues/51860)、Control UI 频繁重连 [#168743](https://github.com/openclaw/openclaw/issues/168743)。
   - iOS 输入焦点 [#136179](https://github.com/openclaw/openclaw/pull/136179)、Android 通知边界 [#211982](https://github.com/openclaw/openclaw/issues/211982)。
   - 用户诉求：平台行为可预期，移动端安全输入不被中断。

5. **多 agent / 多通道身份与权限复杂**
   - explicit ownership 下 CLI 忽略默认 systemAgent [#188953](https://github.com/openclaw/openclaw/issues/188953)。
   - Telegram 与 WebUI 同一人显示为不同身份 [#197730](https://github.com/openclaw/openclaw/issues/197730)。
   - iMessage echo cache 绕过 [#135704](https://github.com/openclaw/openclaw/issues/135704)。
   - WhatsApp 固定节奏断连 [#213522](https://github.com/openclaw/openclaw/issues/213522)。
   - 用户诉求：统一身份、清晰权限边界、通道级可观测性。

6. **正向反馈**
   - `v2026.12.15-beta.1` 的 iPhone Side Chat 与 ACP 运行中修正，体现对 **human-in-the-loop** 的持续投入。
   - `v2026.12.12` 的 200 contributors 说明社区参与度高，生态仍在扩张。

---

## 8. 待处理积压

以下 Issue/PR 创建时间较早、讨论量高或严重度高，但仍未关闭，建议维护者优先分诊：

| 项目 | 创建时间 | 评论 | 标签/风险 | 建议 |
|---|---|---:|---|---|
| [#44925](https://github.com/openclaw/openclaw/issues/44925) 子代理完成静默丢失 | 2026-03-13 | 33 | P2 / message-loss / stale | 社区呼声最高；建议明确重试/通知/自动重启的设计归属，避免长期 stale。 |
| [#40001](https://github.com/openclaw/openclaw/issues/40001) write 缺少 append | 2026-03-08 | 20 | P2 / data-loss / stale | 数据丢失风险明确；建议至少给出 append 模式或 cron 隔离写入方案。 |
| [#51860](https://github.com/openclaw/openclaw/issues/51860) macOS 不登录启动 Gateway | 2026-03-21 | 7 | P2 / security / stale | always-on 场景关键；需安全与产品共同决策。 |
| [#63990](https://github.com/openclaw/openclaw/issues/63990) 多索引 embedding memory | 2026-04-10 | 7 | P3 / needs-product-decision | 中长期能力；建议标记 roadmap 或明确不排期。 |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) 沙箱 skill_workshop opt-in | 2026-06-09 | 12 | P2 / security | 安全敏感；建议给出明确的安全评审结论。 |
| [#124987](https://github.com/openclaw/openclaw/issues/124987) CLI/Gateway 创建 standing intents | 2026-08-17 | 6 | P2 / security / maintainer | 涉及 owner-principal scoping，建议维护者给出设计方向。 |
| [#130251](https://github.com/openclaw/openclaw/issues/130251) allow-always 作用域化授权 | 2026-08-26 | 4 | P2 / security | 解释器脚本频繁重提示；建议纳入权限模型重构。 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) gateway restart 误报失败 | 2026-09-29 | 17 | P2 / stale / no-new-fix-pr | 修复形态较清晰；建议优先处理，影响升级体验。 |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) Gateway 子进程未清理 | 2026-10-05 | 10 | P2 / stale / no-new-fix-pr | 长运行 Gateway 高 CPU/RSS；建议加进程生命周期审计。 |
| [#167280](https://github.com/openclaw/openclaw/issues/167280) Stop 后下一 turn 卡 6 分钟 | 2026-10-08 | 5 | P1 / source-repro | 交互体验严重退化；建议优先复现与修复。 |
| [#169797](https://github.com/openclaw/openclaw/issues/169797) Gateway 内存回归 | 2026-10-12 | 13 | P1 / no-new-fix-pr | 单 CPU 主机 2.5× 内存；建议纳入性能回归门禁。 |
| [#136179](https://github.com/openclaw/openclaw/pull/136179) iOS 输入焦点保护 | 2026-09-02 | — | P0 / stale / needs proof | P0 PR 长期停滞；建议维护者补齐验证或明确关闭。 |

**积压判断**：`stale` 标签下仍有大量高评论、高影响 Issue，说明自动 stale 机制与真实社区关注度存在错位。建议维护者对 **P0/P1 + 高评论 + 数据/消息丢失** 的组合做一次专项 triage，明确“修复、降级、关闭并说明原因”三种去向，以降低社区挫败感并提升项目健康度。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告  
**数据日期：2026-12-15**  
> 说明：OpenClaw 的 Issues/PR 样本上限为 500 条；Zeroclaw、QwenPaw 为 50 条更新样本；PicoClaw 为全量 2/4 条。绝对数不宜直接等同真实规模。`hermes-agent`、`AstrBot`、`DeepSeek Harness` 摘要生成失败，未纳入定量对比。

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态正处于“**高活跃、强分化、从功能扩张转向可靠性工程**”的阶段。头部项目 OpenClaw 以大规模版本交付和多 agent/多通道能力维持生态标杆地位，但审查与分诊带宽成为瓶颈。中型项目 QwenPaw、Zeroclaw 分别在移动端入口、实时配置和 Memory/Provider 兼容上快速推进，同时暴露出发布回归、数据一致性和评审积压问题。轻量项目 PicoClaw 则进入维护连续性风险区，社区开始通过 fork 表达延续诉求。跨项目最强信号是：**静默失败、权限边界、资源受限部署、零停机升级**正取代单纯功能数量，成为下一阶段竞争焦点。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（活跃/关闭） | PR 更新（待合并/合并关闭） | Release | 关键信号 | 健康度评估 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 500（302/198，关闭率 39.6%） | 500（311/189，完成率 37.8%） | **2 个**：v2026.12.15-beta.1；v2026.12.12（2,017 commits / 1,278 PRs / 200 contributors） | 高吞吐交付；P0 插件激活失败 #152275 无 fix PR；311 待合并 PR；stale 高优 Issue 多 | **高活跃、高吞吐，但审查/分诊瓶颈明显** |
| **QwenPaw** | 50（38/12，关闭率 24%） | 50（33/17，完成率 34%） | **1 个**：v2.3.1 Mobile Web App | 发布后回归密度高；P0 上下文记账 #9295 无 fix PR；XXXL PR 积压；2.3.2b1 已起跳 | **高吞吐、强补丁节奏，发布质量待巩固** |
| **Zeroclaw** | 26（25/1，关闭率 3.8%） | 50（45/5，完成率 10%） | 0 | Memory 两个 S0 数据风险；V4 live settings 密集 draft；runtime 拆分 tracker 热度最高 | **高活跃、低清空率，质量与评审压力大** |
| **PicoClaw** | 2（1/1，关闭率 50%） | 4（0/4，merged 未标） | 0 | 维护连续性风险 #3417（8 评论、开放约 70 天）；PR 以积压清理为主；dispatcher 阻塞问题关闭质量待确认 | **低活跃，维护连续性风险偏高** |
| hermes-agent | 数据缺失 | 数据缺失 | 数据缺失 | 摘要生成失败 | 无法评估 |
| AstrBot | 数据缺失 | 数据缺失 | 数据缺失 | 摘要生成失败 | 无法评估 |
| DeepSeek Harness | 数据缺失 | 数据缺失 | 数据缺失 | 摘要生成失败 | 无法评估 |

**活跃度分层判断**：OpenClaw 为第一梯队规模标杆；QwenPaw、Zeroclaw 为第二梯队高频迭代/质量巩固；PicoClaw 为第三梯队低吞吐、维护风险型。PicoClaw 样本过小，关闭率不具统计代表性。

---

## 3. OpenClaw 在生态中的定位

**优势：生态标杆与规模壁垒。**  
OpenClaw 单日 500 条 Issue + 500 条 PR 更新，且 v2026.12.12 聚合版包含 **2,017 commits、1,278 PRs、200 contributors**，在给定项目中是唯一具备大规模版本列车和 contributor 规模效应的项目。其能力覆盖 Gateway、插件、多 agent ownership、多通道、ACP、iPhone Side Chat，功能完整度和生态厚度显著领先。

**技术路线差异：Gateway 中心化 + 插件化 + 多 agent 权限模型。**  
与 QwenPaw 更偏“桌面/Console/移动 Web 个人助手入口”、Zeroclaw 更偏“runtime 拆分 + Memory 后端 + Provider 兼容 + V4 live settings”、PicoClaw 更偏轻量多频道分发相比，OpenClaw 的核心路线是**以 Gateway 为运行中枢，以插件和多 agent 配置扩展能力边界**。这也导致其稳定性问题集中在插件热更新、Gateway 生命周期、多 agent 权限和大 session 资源消耗。

**社区规模对比：绝对领先，但审查带宽承压。**  
OpenClaw 的 200 contributors 和 1,000 条 24h Issue/PR 样本量远高于 QwenPaw 的 100 条、Zeroclaw 的 76 条、PicoClaw 的 6 条。但 311 个待合并 PR、P0 #152275 无 fix PR、以及 #44925/#40001 等高评论 stale Issue，说明其社区规模优势正在转化为**分诊与评审治理挑战**。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 / 证据 |
|---|---|---|
| **静默失败与可观测性** | OpenClaw、QwenPaw、Zeroclaw、PicoClaw | OpenClaw 子代理完成丢失 #44925、write 覆盖 #40001、发送权限丢失 #212504；QwenPaw QQ 附件下载静默吞掉 #9172、备份失败仍报成功 #9184、Inbox 覆盖 #9156；Zeroclaw Memory clear/reindex 复活/误删；PicoClaw dispatcher 慢目的地址阻塞无关频道 #3498。共同诉求：失败必须可见、可重试、可恢复。 |
| **数据一致性与幂等** | OpenClaw、Zeroclaw、QwenPaw | Zeroclaw S0：Qdrant 先删后写丢数据 #13377、memory clear 跨 agent 误删 #13308；OpenClaw cron 重跑覆盖写入 #223283、3GB DB 写锁 #208896；QwenPaw 孤儿记录致 workspace 不可启动 #9215。 |
| **权限与安全边界细化** | OpenClaw、QwenPaw、Zeroclaw | OpenClaw P1 安全 PR #217775、#218353，SecretRef #223294；QwenPaw outbound shell approval #9190、通道配置热重载 #9171；Zeroclaw OIDC introspection #13115、shell heredoc 策略 #13407。 |
| **资源受限 / 容器化 / 边缘部署** | OpenClaw、QwenPaw、Zeroclaw | OpenClaw ARM64 1GiB OOM #192547、单 CPU 内存回归 #169797、69-agent SQLite 容量耗尽 #222853；QwenPaw Docker `/app/venv` 重建丢依赖 #9283、base-path 部署 #8719；Zeroclaw Podman launcher #13397。 |
| **零停机升级与热更新** | OpenClaw、QwenPaw、Zeroclaw | OpenClaw 更新/重启期间 listener 空窗 #222195、restart 误报失败 #161158、Codex 插件原地更新后不可用 #223276；QwenPaw 通道配置热重载 #9171；Zeroclaw v0.9.2/V4 live settings #13258。 |
| **上下文 / 内存效率** | OpenClaw、QwenPaw、Zeroclaw | OpenClaw 23 万事件 session 读取 19–25 秒 #185111、内存回归 #169797；QwenPaw CJK 密集上下文 token 低估 5–7 倍 #9295，实测 349 万 prompt token、68 次连续失败；Zeroclaw Memory 后端一致性。 |
| **多通道身份统一与通道可靠性** | OpenClaw、QwenPaw、Zeroclaw、PicoClaw | OpenClaw Telegram/WebUI 身份不统一 #197730、WhatsApp 固定断连 #213522；QwenPaw QQ 通道；Zeroclaw Forgejo mention 丢弃 #13305、微信 iLink 格式；PicoClaw 多频道 dispatcher 隔离。 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全栈个人 AI 助手/自主智能体平台：Gateway、插件、多 agent、多通道、ACP、iPhone Side Chat | 高级自托管用户、企业内网、多 agent 常驻、开发者生态 | Gateway 中心化；插件化扩展；多 agent ownership；强调移动端人类在环与 ACP 运行中修正 |
| **QwenPaw** | 桌面 + Console + Mobile Web App；移动审批、云/本地工作区切换、MCP、插件、备份 | 个人用户、移动审批场景、Docker 自建用户 | React Console/Desktop 前端；平台连接与本地工作区；插件生态；Harness 切换与统一调度在规划中 |
| **Zeroclaw** | runtime 可维护性、Provider 兼容、Memory 多后端、V4 live settings、Goal Mode、ACP dashboard | 架构敏感开发者、自托管/代理端点用户、多 Memory 后端用户 | `zeroclaw-runtime` 拆分；SQLite/Qdrant/Markdown Memory；OIDC/安全策略；发布签名与安装链路 |
| **PicoClaw** | 轻量多频道消息分发、Web UI、i18n、设备码登录、CI 维护 | 轻量部署/多频道接入用户 | 单 dispatcher 出站模型；通道管理器；维护连续性依赖官方响应 |
| **hermes-agent / AstrBot / DeepSeek Harness** | 数据缺失 | 数据缺失 | 数据缺失，暂不判断 |

**核心判断**：OpenClaw 走“平台化 + 生态规模”路线；QwenPaw 走“个人助手 + 移动入口 + 插件”路线；Zeroclaw 走“架构可维护性 + Provider/Memory 兼容”路线；PicoClaw 走“轻量多频道 + 低成本部署”路线，但当前维护治理是最大变量。

---

## 6. 社区热度与成熟度

**第一层：大规模交付与质量巩固并行——OpenClaw。**  
24h 1,000 条 Issue/PR 样本、2 个 Release、200 contributors，处于生态头部。成熟度较高，但 311 待合并 PR、P0 #152275 无 fix PR、大量 stale 高优 Issue 表明其进入“规模治理期”。关键词：**高吞吐、审查瓶颈、稳定性巩固**。

**第二层：快速迭代但发布质量波动——QwenPaw。**  
单日 100 条 Issue/PR 变更、v2.3.1 移动端上线、同日 2.3.2b1 起跳，补丁节奏健康。但 2.3.1 后至少 4 条回归报告、P0 #9295 无 fix PR、4 条 XXXL PR 积压，说明处于“快速迭代 + 质量回撤”并行阶段。关键词：**高吞吐、强补丁、评审带宽不足**。

**第二层：架构演进与质量风险并存——Zeroclaw。**  
26 Issue + 50 PR 更新，但 Issue 关闭率 3.8%、PR 完成率 10%，Memory 两个 S0 数据风险未直接修复，V4 live settings 大量 draft。处于“架构升级 + 质量巩固”阶段，但清空率偏低。关键词：**高活跃、低清空、数据安全优先**。

**第三层：低活跃与维护连续性风险——PicoClaw。**  
2 Issue + 4 PR 更新，无 Release，PR 以积压清理为主。#3417 开放约 70 天、8 条评论，社区已建立活跃 fork。当前核心短板不是用户兴趣，而是官方维护响应与合并吞吐。关键词：**维护治理、分叉风险、低吞吐**。

> hermes-agent、AstrBot、DeepSeek Harness 因摘要失败，无法纳入成熟度分层。

---

## 7. 值得关注的趋势信号

1. **“静默失败”成为信任分水岭。**  
   OpenClaw、QwenPaw、Zeroclaw 均出现“操作返回成功但数据丢失/消息未投递/日志空白”类问题。对开发者而言，**至少一次投递、幂等键、失败可见、可手动恢复**应作为默认工程要求，而非后期补丁。

2. **安全边界从“是否鉴权”转向“细粒度授权与作用域”。**  
   OpenClaw 的 reviewer custody、一次性工具授权、SecretRef；QwenPaw 的 outbound shell approval；Zeroclaw 的 OIDC/shell 策略，均说明权限模型正在细化到“谁、在哪个会话、对哪个工具、授权多久”。

3. **资源受限部署是真实主流场景。**  
   ARM64 1GiB OOM、单 CPU 内存回归、69-agent SQLite 耗尽、Docker 重建丢插件依赖、Podman 支持等信号表明：家庭服务器、K8s 单 Pod、边缘 ARM、rootless 容器已是核心部署形态。内存预算、启动期限流、持久化路径应前置设计。

4. **零停机升级与热更新成为运维刚需。**  
   Gateway listener 空窗、restart 误报、插件原地更新后断对话、live settings/config set 等需求集中出现。下一阶段竞争点包括：**原子插件激活、可配置 readiness、配置热重载、升级回滚**。

5. **上下文与 token 记账进入“语言感知”阶段。**  
   OpenClaw 大 session 全量扫描、QwenPaw CJK token 低估 5–7 倍，说明通用 token 估算对中文/多语言用户不够。CJK 感知估算、增量上下文快照、模型上下文限制前置应用将影响长会话可用性。

6. **评审带宽成为开源项目规模化瓶颈。**  
   OpenClaw 311 待合并 PR、QwenPaw 多条 XXXL PR 排队 20–32 天、Zeroclaw 45 待合并 PR，说明“提交多、合入少”会削弱社区信任。对维护者而言，拆分大 PR、设立 triage SLA、对 P0/P1+高评论+数据丢失组合专项处理，比单纯增加功能更重要。

7. **维护治理透明化影响生态流向。**  
   PicoClaw #3417 的活跃 fork 信号说明，当官方响应不足时，社区会以 fork 延续项目。对技术决策者而言，选型时除功能与活跃度外，应评估**维护者响应、发布节奏、积压清理 SLA、fork 治理关系**。

**一句话结论**：OpenClaw 仍是生态规模与能力标杆，但已进入审查治理期；QwenPaw 和 Zeroclaw 代表高频迭代与架构演进的两条中线；PicoClaw 提醒生态维护连续性的底线风险。下一阶段真正拉开差距的，不是功能清单长度，而是**可靠性、可观测性、权限边界和受限环境下的工程确定性**。

---

## 同赛道项目详细报告

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Zeroclaw 项目动态日报（2026-12-15）

> 数据窗口：过去 24 小时。Issues 更新 26 条（新开/活跃 25，已关闭 1）；PR 更新 50 条（待合并 45，已合并/关闭 5）；新版本 0 个。PR 列表仅展示评论数最多的 20 条，且评论数显示为 `undefined`，因此 PR 热度以规模、风险标签和更新状态综合判断。  
> 仓库：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

## 1. 今日速览

- **整体高活跃，但清空率偏低**：24 小时内 Issues 更新 26 条、PR 更新 50 条；Issue 关闭率约 3.8%（1/26），PR 合并/关闭率约 10%（5/50），待合并 PR 达 45 条，评审与合并压力明显。
- **讨论焦点集中在架构、Provider 稳定性与 V4 实时配置**：`runtime` 拆分 tracker、流式超时配置、Goal Mode、v0.9.2/V4 live settings 是今日主要讨论方向。
- **Memory 子系统集中暴露数据一致性问题**：出现 2 个 S0 级数据丢失/安全风险问题，以及多个 S2 级 Markdown/SQLite/Qdrant 一致性问题，是当前最需要关注的质量风险。
- **项目仍在向前推进**：可见关闭 PR 为 `agy_cli` 集成，另有 4 条已合并/关闭 PR 未在展示列表中；V4 live settings 相关 PR 密集更新，但多处于 OPEN/draft 阶段。
- **健康度判断**：社区贡献活跃、路线图信号明确，但高优先级 Bug、Memory 数据安全和发布流水线问题并存，建议优先清理 S0/S1 与高风险积压。

## 2. 版本发布

无新版本发布，Releases 为空，略。

## 3. 项目进展

- **可见关闭 PR：[#11076](https://github.com/zeroclaw-labs/zeroclaw/pull/11076)**  
  标题为 `feat(tools): add agy_cli coding-CLI tool for Antigravity CLI`，状态为 CLOSED。该 PR 涉及为 Antigravity CLI 增加 coding-CLI 工具，属于工具集成方向；但数据未说明是否为合并关闭。
- **可见关闭 Issue：[#11620](https://github.com/zeroclaw-labs/zeroclaw/issues/11620)**  
  `Show message times in the ZeroCode transcript` 已关闭，改善 ZeroCode 会话记录中消息时间不可见的问题。
- **今日可见的推进中 PR 较多，但尚未合入**：  
  - Memory 修复：[#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) 防止 `memory reindex` 恢复已清空的 SQLite 记忆；[#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) 防止 SQLite 静默覆盖已 superseded 的记忆。  
  - V4/live config 集群：[#13401](https://github.com/zeroclaw-labs/zeroclaw/pull/13401)、[#13400](https://github.com/zeroclaw-labs/zeroclaw/pull/13400)、[#13406](https://github.com/zeroclaw-labs/zeroclaw/pull/13406)、[#13404](https://github.com/zeroclaw-labs/zeroclaw/pull/13404)、[#13346](https://github.com/zeroclaw-labs/zeroclaw/pull/13346)。  
  - 发布与安装链路：[#13408](https://github.com/zeroclaw-labs/zeroclaw/pull/13408) 签名/公证 macOS CLI 归档；[#13409](https://github.com/zeroclaw-labs/zeroclaw/pull/13409) 预构建下载失败时停止安装。  
  - 安全与通道：[#13407](https://github.com/zeroclaw-labs/zeroclaw/pull/13407) shell heredoc 策略；[#13115](https://github.com/zeroclaw-labs/zeroclaw/pull/13115) OIDC introspection 兼容；[#13398](https://github.com/zeroclaw-labs/zeroclaw/pull/13398) 微信 iLink 原生文本格式。
- **推进幅度评估**：本窗口可见关闭 PR 仅 1 条，V4 相关 PR 多为 OPEN 且风险标签较高，实际合入增量有限；项目方向明确，但“提交多、合入少”的特征突出。

## 4. 社区热点

- **#12697 [Tracker]: Split zeroclaw-runtime into smaller crates** — 7 条评论，今日最高讨论热度。  
  链接：[issues/12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)  
  诉求：`zeroclaw-runtime` 体积过大，需要拆分 crate、明确模块归属与 PR 顺序。这反映核心架构可维护性已成为社区关注重点。
- **#10884 Streaming clients hard-code 300s idle timeout** — 3 条评论，P1、in-progress。  
  链接：[issues/10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)  
  诉求：OpenAI-compatible/Responses/Codex 流式客户端硬编码 300 秒空闲超时，`timeout_secs` 无法提高，慢首 token 场景会被误判为 provider timeout。
- **#10341 [Tracker]: Goal Mode implementation roadmap** — 3 条评论。  
  链接：[issues/10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341)  
  诉求：协调 Goal Mode V1/V2 已接受决策与 V3 未来 RFC，属于中长期路线图信号。
- **#13258 Switch agent models and update live settings on V4 in v0.9.2** — 2 条评论，明确指向 v0.9.2/V4。  
  链接：[issues/13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)  
  诉求：在 daemon 采用受支持变更时，保持无关 agent 继续工作，并通过 `zeroclaw config set` 进行受监督编辑。
- **Memory 相关热点**：[#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) 与 [#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) 均有 2 条评论。前者为 Qdrant 更新先删旧再写新导致失败丢数据，后者为 Anthropic-family alias 自定义 URI 无法被 `models refresh` 探测。
- **PR 侧高关注度条目**：  
  - [#11463](https://github.com/zeroclaw-labs/zeroclaw/pull/11463) `fix(zerocode): show temporary local file-write diffs`，XL、high risk、distinguished contributor，自 2026-10-02 持续 OPEN。  
  - [#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258) `feat(tools): add sync sessions_prompt tool`，XL、high risk。  
  - [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084) `feat(session): activate durable history across application entrances`，XL，涉及 CLI/RPC/ACP/gateway/channel 多入口。  
  - [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) ACP dashboard cutover；[#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844) Codex web search backend。  
  这些 PR 规模大、风险高，是评审瓶颈的重要来源。

## 5. Bug 与稳定性

### S0 — 数据丢失/安全风险

- **[#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) Qdrant memory update 先删除旧 note 再写入新 note，写入失败会丢失旧数据**  
  影响：memory 后端；严重级别 S0。可见数据中未见直接 fix PR。
- **[#13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) `memory clear` 会删除另一个 agent 同 key 的 memory**  
  影响：SQLite 后端按 key 删除，可能跨 agent 误删；严重级别 S0。未见直接 fix PR。

### S1 — 工作流阻塞/核心行为退化

- **[#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) Cross-Platform Build 重试会拒绝成功 sibling target 的归档**  
  影响：tooling/CI；严重级别 S1，workflow blocked。未见直接 fix PR。
- **[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) 流式客户端 300s idle timeout 硬编码，慢首 token 被判 provider timeout**  
  影响：provider；P1、in-progress。未见直接 fix PR，但已有 3 条讨论。

### S2 — 降级行为与数据一致性问题

- **[#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) Stable 在 notes 输出缺失时可能发布 verification-only release**  
  发布流水线问题；可见 [#13408](https://github.com/zeroclaw-labs/zeroclaw/pull/13408)、[#13409](https://github.com/zeroclaw-labs/zeroclaw/pull/13409) 在改进发布链路，但未确认直接修复该 issue。
- **[#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) Forgejo Git channel 静默丢弃 PR conversation comments 中的 mention**  
  通道能力降级；未见直接 fix PR。
- **[#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) PairingDialog 仍限制 6 位，而 PairingCodePolicy 默认 32 位**  
  Web dashboard 配对流程不一致；未见直接 fix PR。
- **[#12361](https://github.com/zeroclaw-labs/zeroclaw/issues/12361) 需要 `reasoning_content` 的 provider 多轮对话失败**  
  影响 Reflection AI / Beam 等 provider；未见直接 fix PR。
- **[#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) 带点号的 `session_id` 经 RPC 存储后，SQLite 重开无法按该 ID 找到**  
  memory/SQLite 一致性；未见直接 fix PR。
- **[#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) Markdown memory backend 下 `memory list` 读取 `data_dir`，不显示 agent workspace 内容**  
  可见性与路径语义问题；未见直接 fix PR。
- **[#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) UTF-16LE 每日日志导致 Markdown memory list 失败**  
  Windows 编辑器保存场景；未见直接 fix PR。
- **[#13309](https://github.com/zeroclaw-labs/zeroclaw/issues/13309) note body 含 snapshot key heading 行时会被拆成两个 memory**  
  Markdown snapshot 恢复解析问题；未见直接 fix PR。
- **[#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) `memory clear` 后 `memory reindex` 会从旧 snapshot 恢复已清空条目**  
  **已有 fix PR：[#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399)**。
- **[#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) `models refresh` 无法探测自定义 URI 的 Anthropic-family alias**  
  key-prefix guard 误触发并回退 `api.anthropic.com`；未见直接 fix PR。

## 6. 功能请求与路线图信号

- **v0.9.2 / V4 live settings 是最强下一版本信号**：[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) 明确 v0.9.2 目标、schema V4，并提到 19 个 draft PR。配套可见 PR 包括 [#13401](https://github.com/zeroclaw-labs/zeroclaw/pull/13401)、[#13400](https://github.com/zeroclaw-labs/zeroclaw/pull/13400)、[#13406](https://github.com/zeroclaw-labs/zeroclaw/pull/13406)、[#13404](https://github.com/zeroclaw-labs/zeroclaw/pull/13404)、[#13346](https://github.com/zeroclaw-labs/zeroclaw/pull/13346)。判断：若评审通过，最可能进入下一版本。
- **[#13383](https://github.com/zeroclaw-labs/zeroclaw/issues/13383) 新增 `@reboot` cron job type**  
  诉求：服务启动时一次性执行任务。实现面较小，若被接受，较可能进入后续小版本。
- **[#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) SOP cron trigger 支持可选 IANA 时区**  
  当前 SOP cron 始终按 UTC 评估；用户希望跨 DST 固定本地时间运行。属于中等价值配置增强。
- **[#13397](https://github.com/zeroclaw-labs/zeroclaw/issues/13397) Docker runtime 支持 Podman launcher（remote + pod + storage volume）**  
  面向 rootless/remote-container 主机，平台适配诉求明确，但涉及运行时抽象与测试矩阵，可能需要设计评审。
- **架构路线图信号**：[#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) runtime 拆分；[#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode；[#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) daemon-held OIDC refresh grants。短期不一定进入版本，但会影响后续架构。
- **低风险清理类 issue 密集出现**：[#13314](https://github.com/zeroclaw-labs/zeroclaw/issues/13314)、[#13321](https://github.com/zeroclaw-labs/zeroclaw/issues/13321)、[#13372](https://github.com/zeroclaw-labs/zeroclaw/issues/13372)、[#13410](https://github.com/zeroclaw-labs/zeroclaw/issues/13410) 均要求删除未调用的 wrapper/setter，适合作为低风险清理批次合入。

## 7. 用户反馈摘要

- **Memory 可靠性是最大痛点**：多个 issue 集中在多 agent 同 key、SQLite/Qdrant/Markdown 后端、snapshot/reindex、跨平台文件编码等场景。用户期望 `memory clear` 后不会被 reindex 复活、不会误删其他 agent 数据，S0 问题直接影响信任。
- **Provider 可配置性不足**：慢首 token 的流式请求被硬编码 300 秒空闲超时打断；自定义 Anthropic-family alias 在运行时可工作，但 `models refresh` 探测失败。说明自托管、代理和兼容端点用户需要更细粒度配置。
- **发布与安装链路需要更高确定性**：用户反馈 stable 发布可能只剩 provenance 说明、跨平台构建重试互相影响、安装脚本下载失败后应停止。维护者已有 [#13408](https://github.com/zeroclaw-labs/zeroclaw/pull/13408)、[#13409](https://github.com/zeroclaw-labs/zeroclaw/pull/13409) 等 PR 在补齐。
- **通道集成仍有细节缺口**：Forgejo PR 评论 mention 被静默丢弃；微信 iLink 希望保留 Markdown 链接与格式；Telegram 需要 token 轮换时不丢 poll。说明多通道场景已进入真实使用阶段。
- **未见明确正面满意度数据**；从标签看，部分问题已有 `status:accepted`、`status:in-progress`，但用户不满主要集中在数据安全、配置可调性与发布可靠性。

## 8. 待处理积压

- **[#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)**：自 2026-11-23 开启，7 条评论，runtime 拆分 tracker，是当前架构类最高热度积压。
- **[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)**：自 2026-09-15 开启，P1/in-progress，已约 3 个月，影响流式 provider 稳定性，建议优先给出修复或明确超时策略。
- **[#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341)**：自 2026-08-25 开启的 Goal Mode tracker，周期长、影响面大，需要持续同步阶段结论。
- **[#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)**：OIDC refresh grants tracker，自 2026-11-25 开启，涉及设备会话与安全。
- **[#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783)**：PairingDialog 6 位/32 位不一致，自 2026-11-28 开启，属于用户可感知的入门体验问题。
- **[#11463](https://github.com/zeroclaw-labs/zeroclaw/pull/11463)**：自 2026-10-02 开启，XL/high risk，涉及 ZeroCode 文件写入 diff 展示，评审周期已较长。
- **[#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258)**：自 2026-11-06 开启，XL/high risk，新增 `sessions_prompt` 工具，安全与 provenance 设计需重点评审。
- **[#11999](https://github.com/zeroclaw-labs/zeroclaw/pull/11999)**：Dependabot 依赖更新，自 2026-10-23 开启，涉及 9 个 actions 更新，建议尽快处理以降低供应链维护压力。
- **[#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084)**：自 2026-12-05 开启，XL，跨 CLI/RPC/ACP/gateway/channel 的 durable history，影响面广，需明确拆分与合入节奏。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-15）

## 1. 今日速览

- 过去24小时：Issues 更新 **2** 条（开放/活跃 **1**、关闭 **1**），PR 更新 **4** 条（待合并 **0**、关闭 **4**），新版本 **0** 个。
- 4 条 PR 均显示为 **CLOSED**，数据未提供 merged 标记；若均为未合并关闭，则今日代码净合入有限，主要体现为积压清理。
- 社区讨论集中在 [#3417 Active Fork & Continued Maintenance](https://github.com/sipeed/picoclaw/issues/3417)（8 条评论），官方维护连续性与项目分叉风险是今日最突出信号。
- 稳定性方面，[#3498](https://github.com/sipeed/picoclaw/issues/3498) 报告单一 dispatcher 被慢目的地址阻塞并延迟无关频道，已关闭但 0 评论、无明确 fix PR，需确认修复状态。
- 健康度评估：短期活跃度偏低；清理动作存在，但合并吞吐、维护归属与关闭质量是主要风险点，项目健康度风险偏高。

## 2. 版本发布

今日无新版本发布，Releases 为空，不展开。

## 3. 项目进展

今日 PR 更新 4 条，待合并 0，关闭/合并 4。GitHub 数据仅标注为 **CLOSED**，未显示 merged 状态，以下不将“关闭”直接等同于“已合并”。整体净推进幅度评估：**低**，主题集中在 CI、i18n 与历史积压清理。

| PR | 状态与内容 | 推进评估 |
|---|---|---|
| [#3501 Passive notice ingest](https://github.com/sipeed/picoclaw/pull/3501) | 创建与关闭均在 2026-12-15，描述为空模板，评论数据未显示。 | 当天提出当天关闭，未形成可审查变更；路线图信号弱。 |
| [#2516 chore(ci): disable scheduled sync-rebase trigger](https://github.com/sipeed/picoclaw/pull/2516) | 2026-04-14 创建，2026-12-14 更新并关闭；移除每日 `0 0 * * *` 定时 sync-rebase，保留手动触发。 | 属于 CI 维护，可降低自动同步 rebase 噪音；但积压约 245 天。 |
| [#3478 [stale] fix(i18n): translate device code labels into Brazilian Portuguese](https://github.com/sipeed/picoclaw/pull/3478) | 2026-11-29 创建，2026-12-14 关闭；修复巴西葡语 Web UI 中 OpenAI 登录设备码标签的中英混杂问题。 | 小范围 i18n 修复，标记 stale 后关闭；若已合并则改善本地化一致性。 |
| [#1555 fix: merge PR #1390 #1389 #1383 #1381](https://github.com/sipeed/picoclaw/pull/1555) | 2026-03-14 创建，2026-12-14 关闭；整合 4 个旧 PR 的修复。 | 长期积压约 276 天后关闭；是否包含有效修复需看合并状态，清理意义大于功能增量。 |

**结论**：今日项目“向前迈进”的主要表现是积压清理和 CI 维护，而非显著功能合入。若 4 条 PR 均为未合并关闭，则代码层面净推进接近于零；若部分已合并，增量也偏维护性。

## 4. 社区热点

| 条目 | 热度 | 分析 |
|---|---|---|
| [#3417 [Notice] Active Fork & Continued Maintenance: afjcjsbx/picoclaw](https://github.com/sipeed/picoclaw/issues/3417) | OPEN；创建 2026-10-06；更新 2026-12-14；评论 **8**；👍 **0**；开放约 **70 天** | 今日评论最多、讨论最活跃的条目。作者称官方仓库当前似乎无人维护，但社区仍有显著兴趣和需求，因此建立并积极维护 fork。背后诉求是项目延续性、维护者归属、上游与 fork 关系、路线图透明化。 |
| [#3498 [BUG] channels/manager: single dispatcher blocks inline on a slow destination](https://github.com/sipeed/picoclaw/issues/3498) | CLOSED；评论 **0**；👍 **0** | 虽非讨论热点，但属于高价值稳定性反馈。反映多频道出站分发隔离不足。 |

**热点判断**：社区关注点已从单一功能转向“项目是否继续维护”。#3417 的 8 条评论和开放 70 天状态，是维护连续性风险的核心信号；官方若持续沉默，可能加速贡献者与用户向 fork 分流。

## 5. Bug 与稳定性

今日无新崩溃或回归报告；主要稳定性问题为已关闭的 #3498。

| 严重程度 | 条目 | 状态 | 影响与 fix 情况 |
|---|---|---|---|
| **中高** | [#3498 channels/manager: single dispatcher blocks inline on a slow destination, delaying unrelated channels](https://github.com/sipeed/picoclaw/issues/3498) | CLOSED；0 评论；无明确 fix PR | 每个出站流使用单一 dispatcher goroutine，通过阻塞 `select` 发送，缺少 per-destination timeout 或 backpressure；当某目的地队列满时，会阻塞同一 dispatcher 上的其他频道，造成无关频道延迟。建议确认关闭原因（已修复/重复/失效），并补充超时、背压与跨频道隔离的回归测试。 |
| 低 | [#3478 i18n 修复](https://github.com/sipeed/picoclaw/pull/3478) | CLOSED | 巴西葡语设备码标签一致性问题，非稳定性主路径。 |
| 信息不足 | [#3501 Passive notice ingest](https://github.com/sipeed/picoclaw/pull/3501) | CLOSED | 标题涉及通知摄入，但描述为空，不能确认与 #3498 或通知链路修复相关。 |

## 6. 功能请求与路线图信号

今日无明确“新功能请求”Issue；以下从 Issue/PR 中提取路线图信号：

- **维护治理与项目延续**：[#3417](https://github.com/sipeed/picoclaw/issues/3417) 是最强信号。短期不一定进入版本功能，但需要官方明确维护计划、合并策略及与活跃 fork 的关系。
- **分发器超时/背压/隔离**：[#3498](https://github.com/sipeed/picoclaw/issues/3498) 隐含对 per-destination timeout、队列背压、慢消费者隔离的需求。若项目继续维护，应优先纳入下一稳定性版本。
- **国际化一致性**：[#3478](https://github.com/sipeed/picoclaw/pull/3478) 表明巴西葡语等本地化仍有小范围缺口，适合小版本或日常修复。
- **CI 自动化收敛**：[#2516](https://github.com/sipeed/picoclaw/pull/2516) 将定时 sync-rebase 改为手动触发，属于维护流程优化。
- **被动通知接入**：[#3501](https://github.com/sipeed/picoclaw/pull/3501) 标题有相关信号，但描述为空且当天关闭，暂不能判断是否会进入路线图。

**判断**：由于无新版本且维护连续性存疑，下一版本窗口不确定；短期优先级应是“维护治理 + 分发器可靠性”，而非扩展新功能。

## 7. 用户反馈摘要

> 评论正文未提供，以下基于 Issue/PR 摘要与元数据提炼，不虚构具体评论内容。

- [#3417](https://github.com/sipeed/picoclaw/issues/3417)：用户认为官方仓库当前似乎无人维护，但社区仍有显著兴趣和需求，因此建立活跃 fork。痛点是维护停滞与项目存续风险；正面信号是社区贡献意愿仍强。
- [#3498](https://github.com/sipeed/picoclaw/issues/3498)：多频道出站消息管理场景下，单个慢目的地队列满会阻塞同一 dispatcher，导致无关频道延迟。用户痛点是缺少 per-destination timeout 与 backpressure。
- [#3478](https://github.com/sipeed/picoclaw/pull/3478)：巴西葡语 Web UI 中 OpenAI 登录设备码标签中英混杂，用户希望术语一致翻译。痛点是本地化不完整。
- [#1555](https://github.com/sipeed/picoclaw/pull/1555)、[#2516](https://github.com/sipeed/picoclaw/pull/2516)：旧 PR 与定时 CI 长期滞留，增加维护负担；今日关闭是积压清理的积极动作。
- 满意度：现有数据不足以判断整体满意度；可判断社区对维护连续性和消息分发可靠性关注度高。

## 8. 待处理积压

| 事项 | 状态 | 持续时间/数据 | 风险与建议 |
|---|---|---|---|
| [#3417 Active Fork & Continued Maintenance](https://github.com/sipeed/picoclaw/issues/3417) | **OPEN** | 创建 2026-10-06，开放约 70 天；8 评论；👍0 | **高优先级**。维护连续性/社区分叉风险。建议官方回应维护状态、路线图、fork 与上游关系，避免贡献者继续分流。 |
| [#3498 dispatcher 阻塞问题](https://github.com/sipeed/picoclaw/issues/3498) | CLOSED | 0 评论；无明确 fix PR | 关闭质量需跟进。建议补充关闭原因；若未修复，应重新评估并补回归测试。 |
| [#1555 整合旧 PR](https://github.com/sipeed/picoclaw/pull/1555) | CLOSED | 积压约 276 天后关闭 | 历史积压严重；虽已清理，但需确认其中修复是否已进入主线。 |
| [#2516 CI sync-rebase](https://github.com/sipeed/picoclaw/pull/2516) | CLOSED | 积压约 245 天后关闭 | CI 维护类变更长期滞留；建议为自动化维护 PR 设定更短处理周期。 |
| [#3478 i18n 修复](https://github.com/sipeed/picoclaw/pull/3478) | CLOSED | 约 16 天后关闭 | 小修复及时清理，但标记 stale 后关闭需确认是否合并。 |

**维护建议**：优先回应 #3417，明确项目维护计划；对 #3498 给出修复或关闭说明；评估是否吸收活跃 fork 中的修复；建立积压 PR 的清理 SLA，避免仅依赖 stale 关闭。当前数据下，项目健康度的核心短板不是用户兴趣，而是维护连续性与合并吞吐。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/qwenpaw">agentscope-ai/qwenpaw</a></summary>

# QwenPaw 项目动态日报 · 2026-12-15

> **数据口径**：过去 24 小时 Issues 更新 50 条（新开/活跃 38 · 已关闭 12），PR 更新 50 条（待合并 33 · 已合并/关闭 17），新版本 1 个。
> **说明**：PR 评论数在数据源中为 `undefined`，因此 PR 侧以标签（size/Under Review/first-time-contributor）和状态变化作为活跃度代理指标；Release Notes 原文被截断，破坏性变更与迁移说明部分依据"未列出即无"处理。

---

## 一、今日速览

1. **v2.3.1 正式发布**，核心增量是 Mobile Web App（手机浏览器内切换云/本地工作区、续聊、审批），产品形态从"桌面 + 控制台"扩展到"随身审批入口"。
2. **活跃度处于高位**：单日 100 条 Issue/PR 变更、17 条 PR 合并关闭、12 条 Issue 关闭，对个人 AI 助手类项目属于头部水平。
3. **但发布质量出现明显回撤**：24 小时内新增至少 4 条直接针对 2.3.1 / 2.3.1-beta.3 的回归报告（输入框不复位 ×2、MCP 页头样式、附件路径），属"发版即爆雷"型信号。
4. **补丁节奏健康**：同日已合并 `chore: bump the version to 2.3.2b1`（[#9284](https://github.com/agentscope-ai/QwenPaw/pull/9284)），说明维护者有快速止血意识。
5. **主要风险在两处**：一是上下文记账缺陷 [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)（实测 349 万 token、连续 68 次请求失败）尚无 fix PR；二是 4 条 XXXL 级 PR（#9165/#8719/#9171/#9286）积压在评审环节，构成带宽瓶颈。

**健康度评估**：吞吐量 ★★★★☆｜发布质量 ★★☆☆☆｜评审带宽 ★★☆☆☆｜长尾清理 ★★★★☆

---

## 二、版本发布：v2.3.1

**更新内容**

| 类型 | 内容 |
|---|---|
| ✨ Added | **Mobile Web App**（`platform.agentscope.io/m`）：在手机浏览器中于云端工作区与已连接的本地工作区之间切换、继续历史会话、处理审批请求。本地工作区需有一个在线主机连接到 Plat[form]（原文截断） |

**破坏性变更**：本次 Release Notes 未列出任何 Breaking Change，也未标注 API/配置项废弃。

**迁移注意事项**

- 使用**本地工作区**的用户需保证宿主在线并完成平台侧连接，否则移动端仅能看到云端工作区——这是能力的**前置条件**而非缺陷，需在文档中显式提示。
- Docker 自建用户建议**暂不跟进** 2.3.1，等待 2.3.2 修复输入框与上传路径问题（见第五节）；当前 2.2.x 系列在 [#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888) 修复后已趋于稳定。
- 移动端引入新的审批入口，涉及权限面扩大，建议企业部署方复核 `channel auth / env-config` 相关配置（参考同日合并的 [#9190 fix(security): fix outbound shell script approval](https://github.com/agentscope-ai/QwenPaw/pull/9190)）。

---

## 三、项目进展

今日合并/关闭的 10 条 PR（展示样本内）呈现清晰的三条推进线：

**1）桌面端长尾顽疾集中清账（含三笔"陈年旧账"）**

| PR | 关闭的 Issue | 存续时长 | 价值 |
|---|---|---|---|
| [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) fix(desktop): find locally installed tools missing from launcher PATH | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) macOS Whisper "ffmpeg: disabled" | 129 天 | 从 Finder 启动时 Homebrew 不在 PATH，本地语音转写长期不可用 |
| [#9264](https://github.com/agentscope-ai/QwenPaw/pull/9264) fix(desktop): align macOS app icon | [#4412](https://github.com/agentscope-ai/QwenPaw/issues/4412) macOS 15 图标异常 | **214 天** | 自 v1.1.7 起遗留，属观感层面的"信任度工程" |
| [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) fix(console): return standard Windows paths for attachments | [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) `\\?\C:\` 前缀导致粘贴图片被截断 | 17 天 | 修复 `?` 被当作 query string 的经典 Windows 路径陷阱 |

**2）Windows 正确性专项推进**：[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074) 将集成测试中的 POSIX `printf/true` 换成原生命令，关闭 [#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)；配合上面的 #9189，Windows 平台可信度实质提升一档。

**3）Agent 运行时鲁棒性**：[#9198](https://github.com/agentscope-ai/QwenPaw/pull/9198) 修复 provider 返回 `403 video_not_available` 后**整个会话后续请求全部失败**的问题（错误信息里的 "Send text or images instead" 误导了分类器）；[#9205](https://github.com/agentscope-ai/QwenPaw/pull/9205) 修复 cron `repeat_until` 的 naive/aware 时间混用拒绝（关闭 [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188)）。

**整体推进幅度评价**：本日属于"**质量还债日**"而非"功能日"——10 条合并 PR 中 8 条为 fix/test/chore。考虑到 2.3.1 刚发且 2.3.2b1 已起跳，这是正确的取舍；但同时也意味着 #9165（Harness 切换）、#9286（统一会话调度）两条战略级特性仍无推进。

---

## 四、社区热点

**Issue 侧（按评论数）**

| 排名 | Issue | 评论 | 状态 | 诉求本质 |
|---|---|---|---|---|
| 1 | [#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888) Chat 页卡死，`insertBefore NotFoundError`（React commitPlacement） | 5 | ✅ 已关闭 | 第三方浏览器层（注入 `<font>` 包裹）篡改 React 托管的文本节点；仅 `/#/chat` 路由受影响，Settings/Files/Models 均正常 |
| 2 | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) Desktop 输入框发送后文本残留（beta.3 回归） | 4 | 🔴 待处理 | 路由切换到新会话时从 localStorage 恢复旧文本 |
| 3 | [#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) 离线图片编辑工具（resize/crop/rotate/convert/compress） | 3 | 🔴 待处理 | 不愿为图片处理调用外部 API |
| 4 | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) `transcript_catalog.db` 单条孤儿记录导致整个工作区启动失败 | 3 | 🔴 待处理 | 单点故障 + 无降级路径 |
| 5 | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ 通道附件下载失败被静默吞掉 | 3 | 🔴 待处理 | `_download()` 四条失败路径全部 `return None`，零日志 |

**分析**：热点明显分裂为两簇——

- **前端渲染生命周期稳定性**：#7888（DOM 被外部改写）、#9259/#9293（composer 状态未复位）、#9169（折叠 reasoning 块导致视口跳数屏）。共性是对 React 受控节点与滚动锚点的边界处理不足。
- **"静默失败"与可观测性**：#9172、#9184、#9156、#9215 四条高度同构——**没有 ERROR/WARNING、没有异常、用户只看到"机器人装死不回"**。这是今日最强的产品信号：*失败必须作响*。

**PR 侧热度**：[#9294 perf(backup)](https://github.com/agentscope-ai/QwenPaw/pull/9294) 直接解决积压 203 天的 [#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678)（800MB 数据备份耗时数分钟），是今日"用户呼声兑现度"最高的一条。

---

## 五、Bug 与稳定性

> 排序依据：影响面 × 数据/成本损失 × 是否有绕行方案。

| 级别 | Issue | 症状 | Fix PR |
|---|---|---|---|
| **P0 数据/成本** | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | Compact 触发判据对 CJK 密集上下文**低估 5–7 倍**，使 #7965 的媒体回收机制形同虚设；实测 42 条消息累积 **349 万 prompt token**（窗口 262K 的 13 倍），连续 **68 次请求失败**、首 token 120s 超时 | ❌ 无 |
| **P1 可用性** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | `transcript_catalog.db` 中一条 per-session DB 文件丢失的孤儿行 → **整个 workspace 无法启动**，该 agent 所有请求返回 HTTP 500 `unable to open database file` | ❌ 无 |
| **P1 可用性** | [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 容器每次重建后 `/app/venv` 回滚到镜像态，`qwenpaw-creator` 插件依赖全部丢失，插件永久处于 `failed` | ❌ 无 |
| **P1 静默丢数据** | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) | QQ 入站图片下载失败被静默吞掉，`<workspace>/media` 无落盘、会话出现空正文消息、日志无任何记录 | ❌ 无 |
| **P2 数据完整性** | [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156) | Inbox 更新把"读取失败"当作"历史为空"，**成功覆盖并丢弃原内容**；mark-read 同时吞掉读错误 | ❌ 无 |
| **P2 数据完整性** | [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) | staging worker 写 workspace 文件失败仍上报成功，备份归档在源文件缺失的情况下照常生成 | ❌ 无（#9292/#9294 触及备份但非此问题） |
| **P2 回归** | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) · [#9293](https://github.com/agentscope-ai/QwenPaw/issues/9293) | Desktop beta.3 与 Console 2.3.1 **同一症状**：发送后输入框文本不复位，存在重复发送风险 | ❌ 无 |
| **P2 回归** | [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | 父目录含 `#`、`?` 或字面 `%20` 时，Console 上传丢失附件路径（#9189 只修了 Windows `\\?\` 前缀，未覆盖此类） | ❌ 无 |
| **P2 CLI/协议** | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) · [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) · [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | 内联 `chats create` 发送空 chat id → 422；`--port 0` 后 Relay target 仍为 0；worker 与 Uvicorn 同时写 `Date` 头 → WS 升级 500 | ❌ 无 |
| **P3 UI** | [#9290](https://github.com/agentscope-ai/QwenPaw/issues/9290) · [#9270](https://github.com/agentscope-ai/QwenPaw/issues/9270) · [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169) | MCP 页头原生按钮样式/左边缘不齐；任务右键重命名被自动取消；折叠 reasoning 块导致历史重载后视口失控跳动 | ✅ [#9291](https://github.com/agentscope-ai/QwenPaw/pull/9291) 仅覆盖 #9290 |
| **P3 工程卫生** | [#9279](https://github.com/agentscope-ai/QwenPaw/issues/9279) · [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) · [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) · [#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234) | `main` 上 `pre-commit --all-files` mypy `arg-type` 报错；两个单测需 Windows 符号链接权限（WinError 1314）；Win11 版本识别错误（build ≥ 22000）；AI Code Review 遗留审批致 30 天后误报失败 | ❌ 无 |

**今日明确标记为"回归（regression）"的条目**：#9259、#9169，另有 #9290/#9293/#9289 均针对 2.3.1 首发版本，**发版后回归密度偏高**，建议在 2.3.2 发布前补一轮 Console/Desktop 的 composer 与上传路径冒烟用例。

---

## 六、功能请求与路线图信号

| 需求 | 来源 | 已有 PR / 判断 |
|---|---|---|
| **单会话内切换执行 Harness**（内置 Agent / Codex / Claude Code，按 chat 存 Harness 与模型选择，可选插件提供连接与模型配置） | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) `size/XXXL` OPEN | 战略级特性，已开 6 天无合并迹象；若落地将显著拉开与同类个人助手的差距。**判断：2.4 主线候选** |
| **统一"忙碌时新任务到达"的调度语义**（把 steering 扩展到原生消息通道、恢复 Console 可操作队列、协调 chat/cron/插件执行） | [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) `size/XXXL` WIP | 与 #9195（IterationGate 达上限后仍应输出最终总结）属同一语义层问题，**建议合并设计** |
| **运行时 base-path 部署**（反向代理挂在 `/app/qwenpaw/web/` 时不需重新构建 Console） | [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) `size/XXXL` Under Review，关闭 #8714 | 企业/内网部署刚需，**已 Under Review 32 天，是最该被推动的一条** |
| **离线图片编辑工具插件** | [#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) | 插件化、无外部依赖，与项目"离线优先"取向一致。**判断：适合作为 good-first-issue，2.3.x 内小版本可期** |
| **内存标签索引健康度说明 + 重建入口**（Windows 下标签面板为空） | [#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) `size/L` Under Review，20 天 | 低风险恢复类改动，**建议 2.3.2/2.3.3 吸收** |
| **备份性能与准确性** | [#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678) → [#9294](https://github.com/agentscope-ai/QwenPaw/pull/9294)；[#9287](https://github.com/agentscope-ai/QwenPaw/issues/9287) → [#9292](https://github.com/agentscope-ai/QwenPaw/pull/9292) | 数据入口已就绪，**2.3.2 高概率合入** |
| **CJK 感知的 token 估算器** | 由 [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) 隐含 | 目前既无 issue 也无 PR 承接，**建议维护者主动立项**——这是中文用户群的核心体验底线 |

---

## 七、用户反馈摘要

**痛点（按出现频次排序）**

1. **"没有日志"比"有 Bug"更让人绝望**。三位不同用户（[#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)、[#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)、[#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)）独立描述了同一模式：**操作"成功"返回，数据却静默丢失，日志一片空白**。QQ 通道用户的原话是"无从判断是权限、网络、代理还是载荷形状问题"。
2. **容器化部署脆弱**。[#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)（重建即丢插件依赖）+ [#9204](https://github.com/agentscope-ai/QwenPaw/issues/9204)（Docker 端口映射后"经常提示控制台启动失败"）+ [#7088 类反向代理诉求](https://github.com/agentscope-ai/QwenPaw/pull/8719) 构成完整画像：自建用户正踩在没有持久化 `/app/venv`、没有 base-path 支持的坑上。
3. **规模化的成本与延迟**。[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) 的 349 万 token 与 68 次连续失败，对长会话重度用户是**不可用级**问题；配合 [#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678) 的 800MB 备份需数分钟，可见"数据越多越难用"的规模拐点已经出现。
4. **修复等待期偏长**。今日关闭的 #4412 等了 214 天、#6831 等了 129 天、#7888 等了 87 天。用户未激烈抱怨，但"提了半年才修"会抑制后续高质量 report 的意愿。

**满意/正向信号**

- 自建 Docker 用户在 2.2.1 上仍能稳定使用，且愿意自行构建镜像并提交结构化 issue（#7888 的环境表与路由对照写得很规范）。
- 插件生态已被真实使用到会"因为依赖丢失而 failed"的程度（#9283），说明扩展点设计生效。
- 桌面端本地 Whisper、macOS Dock 图标这类细节被用户逐一指出并最终修复，社区与维护者的协作通道是通的。

---

## 八、待处理积压（维护者关注清单）

**A. 高优先级 · 无 fix PR 的严重缺陷**
- [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) 上下文记账（12-15，1 评论）— **建议今日内至少给出 triage 回应**
- [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) 孤儿记录致 workspace 不可启动（12-12，3 评论）
- [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ 通道静默丢附件（12-09，3 评论）
- [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) 容器重建破坏插件（12-15，2 评论）

**B. 评审瓶颈 · XXXL 级 PR 排队**
| PR | 存续 | 卡点 |
|---|---|---|
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) console 运行时 base-path | **32 天**（Under Review） | 最长在审，影响企业部署 |
| [#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) memory 标签索引健康度 | 20 天（Under Review） | 范围可控，建议尽快裁决 |
| [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) 通道配置热重载 + 放宽 runtime SHA 校验 | 6 天 | 关闭 #9099，涉及安全语义需谨慎 |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) 会话内 Harness 切换 | 6 天 | 需架构层评审，建议指定 owner |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) 统一会话调度（WIP） | 当日 | WIP，建议先出设计文档 |

**C. 长尾但低成本的"开发者体验"项**（投入产出比最高）
- [#9279](https://github.com/agentscope-ai/QwenPaw/issues/9279) `main` 分支 mypy 红 → **任何新贡献者第一次跑 `pre-commit` 就失败**，建议当日修复
- [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) Windows 下两个单测需符号链接权限 → 加 `skipif` 即可，直接改善 Windows 贡献者留存
- [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) Windows 版本识别（build ≥ 22000）→ 十行内改动
- [#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234) AI Code Review 遗留审批 → 会造成 30 天后的噪音告警
- [#9204](https://github.com/agentscope-ai/QwenPaw/issues/9204) 控制台启动失败（question 类，12-11 至今无结论）

**D. 已兑现的积压（正向记录）**
[#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678)（203 天，备份过慢）今日获 [#9294](https://github.com/agentscope-ai/QwenPaw/pull/9294)；[#4412](https://github.com/agentscope-ai/QwenPaw/issues/4412)（214 天）、[#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)（129 天）、[#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888)（87 天）同日关闭——建议在 release note 或讨论区显式致谢报告者，这对长尾 issue 的回报率有正向激励作用。

---

### 一句话结论

QwenPaw 今日交出了**高吞吐、强补丁节奏**的成绩单（移动端上线 + 三笔陈年旧账清偿 + 2.3.2b1 起跳），但 **2.3.1 的回归密度**与 **#9295 这类无 fix PR 的规模级缺陷**同时亮起黄灯。若本周内能把"静默失败必须作响"作为一条工程原则落地（QQ 通道、备份、Inbox 三处最少各加一行日志），并推进 #8719 出审，项目健康度将从"活跃"回到"可靠"。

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