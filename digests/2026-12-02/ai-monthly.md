# AI 工具生态月报 2026-11

> 数据来源: 5 份周报 | 生成时间: 2026-12-01 18:47 UTC

---

# 《AI 工具生态月报》2026-11

> **覆盖区间**：2026-10-27 ~ 2026-11-30，综合 W45–W49 五份周报。  
> **数据边界**：输入以 **OpenClaw 深度日报**为主；Zeroclaw、PicoClaw、QwenPaw、hermes-agent、AstrBot、DeepSeek Harness 多为覆盖名单或定性描述；**未包含 Claude Code / Codex / Gemini CLI 官方仓库、GitHub Trending、Hacker News、Anthropic/OpenAI 官方发布数据**。以下对缺失部分明确标注，不做编造。PR 每日“500”多次出现，按上限口径理解。

## 本月核心判断

1. **OpenClaw 是本月绝对主线**：可核验的 Issue 更新、PR 更新、版本发布和 P0/P1 议题均高度集中在 OpenClaw。W48 单周 Issue 更新约 **2,880 条**，W49 约 **2,794 条**；W49 PR 更新约 **3,500 条**（500/日上限口径），版本发布约 **10 个**。
2. **主线从“功能扩张”转向“运行时可靠性与升级体验”**：prepared releases、resident launcher、更新恢复、Doctor 校验、SQLite WAL、Gateway 内存泄漏、prompt cache 复用成为高频主题。
3. **最大风险集中在“更新/存储”两条基础设施链路**：升级失败、Doctor 失败、macOS/Windows 更新异常、SQLite WAL 损坏、Gateway 停机与内存泄漏持续产生 P0/P1。
4. **维护瓶颈显性化**：多日待合并 PR 高于当日合并量，P0/P1 release-blocker 出现“已定位但 fix PR 供给不足”；社区供给速度大于评审消化速度。
5. **同赛道普遍“活跃不等于成熟”**：hermes-agent、AstrBot、QwenPaw 等高活跃项目均暴露评审瓶颈、安全 PR 悬置或发布阻塞风险。

---

## 1. 月度要闻

1. **10/27–10/30｜OpenClaw 触及 P0 级性能与安全临界点**  
   SQLite WAL 文件无界增长至约 **2.8GB**，Gateway 因插件捕获导致事件循环冻结分钟级；10/30 发布 **v2026.10.9 安全补丁**与 **v2026.9.36 LTS**，修复 `fast-uri`、`Zod` 校验、`nodemailer` IMAP 解析等漏洞。10/28 密集发布 **v2026.10.8 Stable、v2026.9.35 LTS、v2026.10.10-beta.4**，修复 Doctor 启动挂起、Windows ACL 更新中断、自动化权限边界。

2. **10/31｜v2026.10.10-beta.5 放宽 Node 硬性要求**  
   将 Node 24.22.1/26.12.1 从硬性阻断调整为安全推荐，缓解大量安装失败；同时修复 Windows Gateway 稳定性与本地工作区初始化问题。

3. **11/01–11/02｜UI 性能优化与 500 条 PR 冲刺**  
   开发重心短暂转向 Control UI：热重载 CPU 消耗、144px UI 重排、大型对话 DOM 积压。11/02 单日处理 **500 条 PR 更新、280 条待合并**；修复 Windows `npm` 路径、Agent 会话启动策略拒绝提示、记忆同步诊断隐藏底层错误。#42475 社区要求 Gateway 层成本预算护栏。

4. **11/08｜横向生态对比：个人 AI 助手进入工程化与安全边界竞赛**  
   Zeroclaw 走 RBAC/OIDC 企业多租户；QwenPaw 出现 **2.3.0-beta.1 Windows 启动回归**；hermes-agent 的 gateway/session/Kanban 高风险成簇；AstrBot 安全 PR 悬置；DeepSeek Harness rc 稳定性承压。OpenClaw 当日摘要失败，说明日报链路本身也存在稳定性缺口。

5. **11/09｜OpenClaw v2026.11.2 收紧隐私与信任边界**  
   诊断日志脱敏、锁定 Provider/导航信任边界、warm CLI 轮次后回收 MCP grants。同日仍有 **3 个未关闭 P0**，待合并 PR **346/500（69%）**，维护带宽承压。

6. **11/11–11/16｜v2026.11.3 stable 与长会话可靠性修复**  
   v2026.11.3 降低私有子代理内容混入流式回复的风险，支持父代理取消子任务后的交接。v2026.11.5-beta.2/.3 推进长对话双向分页、可见历史边界、有界归档读取，降低 transcript indexing/trimming/compaction 内存压力。#193962 P0 升级路径问题闭环；#199863 修复未设置 `gateway.roles.default` 时 message action 可绕过 OpenClaw ID 成员限制的安全问题。

7. **11/17–11/23｜版本密集发布与 P0 回归并存**  
   v2026.11.4 含 **220 commits / 125 PR / 90 contributors**；v2026.11.5 引入重启安全会话与更新失败回滚；v2026.10.33 extended-stable 定位 LTS 等价版本；v2026.11.10-beta.1 引入 ClawHub Agent 模板、单一 `CLAW.md` manifest 与 OpenClaw ID；v2026.11.6 改善升级体验与 Windows 插件依赖校验；v2026.11.7 聚焦 Gateway 重启后的对话恢复。  
   同时，#160959 大插件阻塞事件循环持续约 **8 周、85 评论仍无 fix PR**；#177506 暴露 prompt-cache 前缀被破坏，单晚约 **1,670 万 tokens** 被丢弃。

8. **11/24–11/26｜更新恢复与大版本累计发布**  
   v2026.11.10-beta.3/beta.2 主打包更新/源码更新被中断后的可恢复性；v2026.11.8 规模达 **314 commits / 210 PR / 86 contributors**；v2026.11.9 为 **13 commits / 15 PR / 14 contributors**。v2026.11.10 累计式发行说明规模信号极大：**8,309 commits / 7,671 PRs / 349 contributors**；v2026.10.34 定位 gateway-only 的 extended-stable/LTS 型通道。

9. **11/27–11/29｜prepared releases 与 release-blocker 集中**  
   v2026.12.1-beta.1 引入 **prepared releases + resident launcher**，包更新改为“先准备、不停服”，并让 compaction 复用暖 prompt cache；对自定义部署脚本、systemd/launchd 单元和监控假设可能产生行为差异。v2026.11.11 含 **134 commits / 100 PR / 40 contributors**，P0/P1 release-blocker 高度集中在 update、doctor、schema migration，多数标记 `clawsweeper:no-new-fix-pr`；待合并 PR **316**，当日合并/关闭 **184**。

10. **11/30｜v2026.11.12 稳定版与 Email trigger 安全行为变更**  
    v2026.11.12 含 **122 commits / 89 PR / 38 contributors**；v2026.12.1-beta.2 引入 Email trigger 认证发件邮箱与 allowlist 匹配的安全行为变更，并修复超长 tool result 被截断丢弃的问题，改为恢复尾部细节。同日仍出现激活期 Doctor 失败、macOS bundle 服务版本漂移、Gateway 停机约 **19 分钟**、claude-cli 会话不关闭、SQLite WAL 损坏等 P0/P1 证据。

---

## 2. CLI 工具月度进展

> **数据缺口**：本月输入未提供 Claude Code、Codex、Gemini CLI 官方仓库与发布说明，无法确认其官方版本、功能与社区规模变化。以下以 OpenClaw CLI/更新器及其对 Claude/Codex/Gemini 的集成信号为主。

| 工具/方向 | 本月发展轨迹 | 关键版本/事件 | 判断 |
|---|---|---|---|
| **OpenClaw CLI / Updater** | 从“装得上、更新得动”转向“更新基础设施产品化” | v2026.10.8/10.9/10.10-beta.5；v2026.11.2/11.3/11.4/11.5/11.6/11.7/11.8/11.9/11.10/11.11/11.12；v2026.10.33/10.34 extended-stable；v2026.12.1-beta.1/beta.2 | 更新器已成为 Agent 基础设施核心组件；prepared releases、resident launcher、Doctor 校验、preparation lock 所有权修复是月内主线 |
| **Claude Code / claude-cli** | 社区感知集中在长会话生命周期与状态一致性 | 11/12 claude-cli 会话丢失被列为稳定性主线；11/13 关联 P1 回归仍 OPEN；11/30 会话不关闭纳入 P0/P1 证据 | 官方版本动态缺失；第三方集成暴露“长会话生命周期管理”仍是痛点 |
| **Codex** | 作为子代理/worker 集成，连续性与工具钩子成为焦点 | 10/31–11/01 Codex 扩展 `before_tool_call` 重写失效；11/12 受保护续接阻塞后续对话；11/15 `nativeSubagentAssignments` 完成后未移除关闭；11/29 PR #207617 计划恢复 Gateway 重启后托管 Codex worker 的最终回复，31 文件、XL 规模 | Codex 生态竞争点正从模型调用转向 agent runtime 集成契约：续接、子代理、崩溃后恢复 |
| **Gemini CLI** | 仅出现间接健康检查缺口 | 11/09 OpenClaw 侧发现 Gemini CLI 账户“显示就绪但不可用”的校验缺口，标记 `security-sensitive-changed` | 官方数据缺失；集成侧提示第三方 CLI 健康检查需安全评审 |
| **DeepSeek Harness** | 仅在覆盖名单/定性描述中出现 | W46 提及 rc 稳定性承压：认证 Cookie、启动崩溃、安装失败、会话毒化跨版本未闭环 | 本月缺少项目级明细，不能做版本级判断 |

**月度轨迹总结**：  
CLI 侧的竞争点已从“命令数量、参数解析”升级为 **授权生命周期、诊断可观测、跨平台路径、插件 hook 正确性、会话生命周期、中断恢复、子代理交接、错误可诊断性**。OpenClaw 月内修复了 `openclaw.cmd` 多行参数截断、`npx openclaw@…` onboarding 下一步命令不可执行、Git 检出被 updater 半切换、Ctrl+C 后仍落地 gateway call reads 等问题；但 Windows 托管更新、macOS 启动凭据、插件迁移校验仍是“装不上/起不来”级别风险。  
开发者参与度方面，OpenClaw 单版本贡献者数在 **38–90** 区间，v2026.11.10 累计口径达 **349 contributors**；PR 更新长期顶在 500/日上限，说明社区供给强，但评审出口偏窄。

---

## 3. AI Agent 生态月报

### 生态格局变化

本月输入未出现全新项目，生态格局仍是 **OpenClaw 为基准参照，多项目分化**。共同主题从“能力展示”转向“生产级运行时”：会话状态一致性、插件/MCP 集成、跨平台部署、重启恢复、安全边界、成本治理。

| 项目 | 本月可观测信号 | 风险/判断 |
|---|---|---|
| **OpenClaw** | 版本密集、Issue/PR 高吞吐；v2026.11.2 隐私边界；v2026.11.3 子代理隔离；v2026.11.5 重启安全会话与回滚；v2026.10.33/10.34 extended-stable；v2026.12.1-beta.1 prepared releases + resident launcher | 高活跃、高积压；P0/P1 集中在 update/doctor/schema migration、SQLite WAL、Gateway 内存泄漏；维护评审是瓶颈 |
| **Zeroclaw** | 企业多租户、RBAC、会话所有权、OIDC 主线清晰 | 大型 PR 多 blocked，合并通道偏紧；企业安全方向明确 |
| **PicoClaw** | 低活跃、短期平稳；provider catalog 扩展 PR 积压 | stale 策略可能误伤小需求；低风险但低速度 |
| **QwenPaw** | 输入高位、输出停滞；2.3.0-beta.1 Windows 启动回归 | 0 合并、审查瓶颈；发布阻塞级风险 |
| **hermes-agent** | 极高活跃，500 Issues/500 PR；gateway/session/Kanban 高风险成簇；待合 327 | 发布节奏停滞；高活跃但稳定性承压 |
| **AstrBot** | 高活跃、低吞吐；新 Bug 24h 内出 PR 比例高 | 安全类 PR 悬置超 3 个月；响应快但安全评审缺口明显 |
| **DeepSeek Harness** | Discussions 高活跃；rc 稳定性承压 | 认证 Cookie、启动崩溃、安装失败、会话毒化跨版本未闭环；早期稳定性风险 |

### 值得关注的信号

- **多 Agent 编排正确性**：子任务失败导致兄弟结果丢失、Goal authority、准入策略对齐、已完成子代理结果在 Gateway 重启后保留与补偿投递，均说明多 Agent 从 demo 走向生产。
- **升级/迁移体验产品化**：extended-stable、Doctor/WAL/插件迁移校验、失败回滚、prepared releases 已是一等公民。
- **成本护栏缺失**：#42475 成本预算强制讨论持续，多 Agent 并行运行下的费用失控风险被社区反复提及。
- **记忆系统与上下文一致性**：`MEMORY.md` injection missing、provenance ratchet 静默失效、prompt-cache 前缀破坏导致大量 token 丢弃，暴露长程记忆与上下文管理的结构性缺陷。
- **平台可靠性**：Windows 服务生命周期、macOS bundle/凭据、systemd/launchd 行为差异，是跨平台部署的共性短板。

---

## 4. 技术趋势总结

1. **运行时可靠性成为主战场**  
   SQLite WAL 无界增长（最高约 2.8GB）、WAL auto-checkpoint 失效、Gateway 内存泄漏、事件循环阻塞 #160959 持续 8 周、Gateway 停机 19 分钟、`transcript_events` UNIQUE 冲突，说明 Agent 框架进入“可靠性工程”阶段。

2. **升级/发布基础设施一等公民化**  
   v2026.11.5 失败回滚、v2026.11.6 平滑升级、v2026.10.33/10.34 extended-stable、Doctor/WAL/插件迁移校验、v2026.12.1-beta.1 prepared releases + resident launcher，表明更新链路已成为 Agent 基础设施核心组件。

3. **会话状态一致性与子代理连续性**  
   重启安全会话、长对话双向分页、有界归档读取、compaction 内存压力降低、已完成子代理结果重启后保留与补偿投递、Codex worker 最终回复恢复、claude-cli 会话不关闭，均指向长会话生命周期管理。

4. **安全边界与授权生命周期**  
   诊断日志脱敏、Provider/导航信任边界、warm CLI 后回收 MCP grants、`gateway.roles.default` 绕过修复、Email trigger 发件邮箱认证与 allowlist、LM Studio/Ollama SSRF 防护、Gemini CLI 账户校验缺口，显示安全从“漏洞修补”转向“授权回收与边界治理”。

5. **多 Agent 与工具调用协议结构化**  
   A2A 单向 dispatch handoff、`after_tool_call` 结构化 ToolResult、MCP Events 输入校验、Codex `before_tool_call` 重写、超长 tool result 尾部细节恢复、长对话工具参数静默丢失，说明工具调用协议需要更强的结构化与可观测性。

6. **成本治理与 prompt cache 复用**  
   #42475 成本预算强制、prompt cache 复用、单晚 1,670 万 tokens 被丢弃，表明成本治理将从外部监控脚本走向 Gateway 原生护栏。

7. **插件/MCP 集成与热重载**  
   大型插件同步捕获阻塞事件循环、插件迁移校验阻断升级、ClawHub Agent 模板、单一 `CLAW.md` manifest、OpenClaw ID，说明插件生态在扩张同时需要异步预加载、隔离与迁移治理。

8. **记忆系统工程化**  
   memory-core dreaming/index 收尾、学习技能日常瘦身、`MEMORY.md` 注入缺失与 provenance ratchet 静默失效，记忆系统正从“功能”变成需要可观测、可修复、可迁移的基础设施。

---

## 5. 社区生态健康度

> 除 OpenClaw 外，本月输入对多数项目仅提供定性/抽样信号，无法做精确月度排名。以下评级为“可观测健康度”，非全量统计。

| 项目 | 月度活跃度 | 关键指标/积压 | 发布与合并 | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 极高 | W48 Issue 更新约 2,880；W49 约 2,794；PR 待合并多在 226–349；W49 11/27 待合 288 > 合并/关闭 212，11/29 待合 316 > 184；Issues 关闭率曾低至 14.2%–23.7% | 版本极密集；单版本贡献者 38–90；v2026.11.10 累计 349 contributors | **高吞吐、高积压**；响应强但评审瓶颈明显；release-blocker fix PR 供给不足 |
| **Zeroclaw** | 中 | 大型 PR 多 blocked | 企业多租户/RBAC/OIDC 主线清晰 | 方向清晰，合并通道偏紧 |
| **PicoClaw** | 低 | provider catalog PR 积压；stale 策略风险 | 短期平稳 | 低风险、低速度；需防误伤小需求 |
| **QwenPaw** | 高输入、低输出 | 2.3.0-beta.1 Windows 启动回归；0 合并 | 审查瓶颈 | **发布阻塞级风险** |
| **hermes-agent** | 极高 | 500 Issues/500 PR；待合 327；gateway/session/Kanban 高风险成簇 | 发布节奏停滞 | 高活跃但稳定性承压 |
| **AstrBot** | 高活跃、低吞吐 | 安全 PR 悬置 >3 个月；新 Bug 24h 内出 PR 比例高 | 安全评审缺口 | Bug 响应快，安全治理弱 |
| **DeepSeek Harness** | Discussions 高 | 认证 Cookie、启动崩溃、安装失败、会话毒化跨版本未闭环 | rc 稳定性承压 | 早期稳定性风险 |

**开发者参与度评估**：OpenClaw 的社区供给能力最强，但“500 PR/日上限 + 300 左右待合并 + 低关闭率窗口”说明 **review 带宽是核心约束**。同赛道普遍呈现“供给 > 消化”：社区提交与问题发现快于维护者评审、合并和发布。活跃不等于成熟，**合并/关闭率与发布节奏更能反映工程健康度**。

---

## 6. 官方动态回顾

> **重要边界**：本月输入明确未包含 Anthropic / OpenAI 官方独立发布公告，也未覆盖 Claude Code、Codex 官方仓库。以下不能视为官方发布总结，只能基于 OpenClaw 集成侧信号做有限战略推断。

### 可确认的间接信号

- **Codex 侧**：OpenClaw 修复 Codex 扩展插件调用原生工具时 `before_tool_call` 重写失效；关注 Codex 受保护续接阻塞后续对话、`nativeSubagentAssignments` 完成后未移除；11/29 PR #207617 计划恢复 Gateway 重启后托管 Codex worker 的最终回复。另修复 Amazon Bedrock 下 GPT-6/Kimi K3 模型处理工具返回图像失败。
- **Claude Code / claude-cli 侧**：claude-cli 会话丢失被列为稳定性主线，11/30 会话不关闭被纳入 P0/P1 会话状态与存储一致性证据。
- **Gemini CLI 侧**：仅出现账户“显示就绪但不可用”的校验缺口，标记安全敏感。
- **官方发布数据**：缺失，无法确认 Anthropic/OpenAI 本月具体版本、功能与战略动作。

### 战略意义分析（推断）

1. **模型厂商的竞争边界正在向 Agent Runtime 延伸**  
   Codex 在第三方 Agent 中作为 worker/subagent 被集成，其续接、工具钩子、子代理分配、崩溃后最终回复恢复成为实际体验的一部分。这说明模型厂商的竞争力不仅取决于模型能力，还取决于 **CLI/Agent Runtime 的工程契约**：工具调用协议、会话恢复、权限边界、可观测性。

2. **长会话生命周期是 Claude Code 类工具的企业采用门槛**  
   claude-cli 会话丢失/不关闭若长期由第三方 Gateway 打补丁，会削弱官方 CLI 在生产环境的可信度。官方若不能提供稳定的会话状态管理、授权回收、诊断脱敏与错误可恢复性，第三方 harness 可能成为事实上的兼容层与锁定点。

3. **多模型/多工具协议适配成为官方生态的隐性战场**  
   Bedrock 下 GPT-6/Kimi K3 工具返回图像失败、超长 tool result 截断、长对话工具参数丢失，说明异构模型与工具协议之间的适配仍是脆弱点。官方模型生态需要更强的结构化 ToolResult、错误语义与可观测链路。

4. **官方数据缺口本身是战略信号**  
   本月社区讨论大量集中在 OpenClaw 的更新/存储/会话可靠性，而官方发布数据缺失，意味着第三方 Agent 框架正在承担大量“生产化补丁”的角色。对战略决策而言，需补齐官方 CLI Release、Issue 与 HN/Trending 数据，才能判断官方是在主动补齐工程能力，还是把可靠性成本外溢给社区。

---

## 7. 下月展望

1. **OpenClaw 12.1 beta 的 prepared releases / resident launcher 落地风险**  
   重点关注 systemd/launchd 单元、自定义部署脚本、监控假设的行为差异；验证“先准备、不停服”在包更新、schema 迁移、机器重启场景下的恢复能力。Doctor、WAL、schema migration 仍是 release-blocker 高发区。

2. **升级/迁移与 LTS 通道成为生产采用关键**  
   v2026.10.34 extended-stable 的 adoption 值得跟踪；v2026.11.3→11.5 插件迁移校验阻断、更新失败回滚、prepared release 的兼容性将决定稳定性敏感用户是否升级。

3. **维护评审瓶颈可能继续放大**  
   待合并 PR 长期在 300 左右，部分日合并/关闭量低于待合并量；P0/P1 `clawsweeper:no-new-fix-pr` 若不能改善，release-blocker 会继续堆积。下月需观察 maintainer triage、fix PR 供给与关闭率是否回升。

4. **成本治理护栏有望进入实质开发**  
   #42475 成本预算强制、prompt cache 复用、token 丢弃问题将持续推动 Gateway 原生费用拦截器。多 Agent 并行运行下的每日/每月 API 成本上限可能成为下一个产品化能力。

5. **多 Agent / 子代理连续性与协议结构化**  
   Codex worker 最终回复恢复 PR #207617、子代理结果重启后保留与补偿投递、A2A/MCP 结构化 ToolResult、超长 tool result 尾部恢复，将是下月重点验证方向。

6. **安全治理从漏洞修补转向边界治理**  
   Email trigger allowlist、`gateway.roles.default` 绕过、MCP grants 回收、SSRF 防护、Gemini CLI 账户校验、AstrBot 安全 PR 积压，均需持续跟踪。安全类 PR 的评审吞吐可能成为生态信任变量。

7. **同赛道项目分化可能加剧**  
   QwenPaw 需解决 Windows 启动回归与 0 合并；hermes-agent 需恢复发布节奏；Zeroclaw 的企业 RBAC/OIDC 路线值得关注；DeepSeek Harness 的 rc 稳定性、认证 Cookie、启动崩溃与会话毒化是否闭环，将决定其能否从讨论热度转为可用性；PicoClaw 需防 stale 策略误伤；AstrBot 需补安全评审。

8. **数据补全建议**  
   下月月报应补充 Claude Code、Codex、Gemini CLI 官方 Release/Issue 数据，以及 GitHub Trending、HN、Anthropic/OpenAI 官方公告。否则“CLI 横向对比”和“官方战略分析”仍只能依赖第三方集成信号，结论置信度有限。

---

**总体结论**：2026-11 的 AI 开源生态关键词是 **“生产化补丁”**。OpenClaw 以极高迭代密度暴露并修复了大量运行时、升级、存储、安全与子代理连续性问题；同赛道项目则普遍面临评审瓶颈与发布阻塞。下月的核心观察点不是“又发布了多少功能”，而是 **更新链路能否稳定、P0/P1 能否收敛、成本与安全护栏能否产品化、多 Agent 会话状态能否真正可恢复**。

---
*本日报由 [Big Model Radar](https://github.com/huajiao1998/big_model_radar) 自动生成。*