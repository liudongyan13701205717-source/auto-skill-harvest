---
name: auto-skill-harvest
description: >
  Use at the end of any completed task or round of work, or when the user says
  沉淀/记住这个/学下来/更新技能/总结一下这轮/收尾. Harvests reusable procedural
  knowledge from the current round (workflows, checklists, decision rules,
  tool-usage patterns) into a global OpenCode skill, merging into an existing
  skill when possible. Does NOT apply to facts, pitfalls, or reference material
  that only needs to be searchable — those go to the passive knowledge base
  (e.g. gno) per AGENTS.md rule 8.
version: 2.0.0
allowed-tools: Read, Edit, Write, Glob, Grep, Bash
---

# Auto Skill Harvest（自主技能沉淀）

> 中文版（v2.0.0 归档）。英文主文件见同仓库 `SKILL.md`；两版内容等价，维护时同步更新。

## 目的

像 Hermes 一样：每轮任务收尾时，agent 自主判断本轮是否产生了值得沉淀的
**程序性行为知识**，有则直接写入/合并全局技能，完全自主、不打断用户，
只在最后报一句结果。

## 第一步：路由判断（先于一切写入）

对本轮可复用知识逐条分类，**二选一，不双写**：

| 知识性质 | 归宿 | 判断标准 |
|---|---|---|
| 程序性行为 | **本技能落盘为 skill** | 未来希望在特定场景被**自动触发并照做**的流程、清单、决策规则（「遇到 X 就按 Y 步骤做」） |
| 参考性事实 | **被动知识库（如 gno）** | 只需要在将来被**查询到**的踩坑记录、事实、API 用法、环境快照 |

- Skip unless：知识同时满足「可复用」+「改变 agent 未来行为」+「非一次性」三条，才写 skill。
- 纯闲聊、纯问答、单文件小改、只读查询 → 无产出，直接结束（合法结论）。
- 一条知识既有行为步骤又有背景事实：行为步骤进 skill，背景事实进知识库，各自引用对方。

## 第二步：查重（避免技能库与知识库重复）

1. 检索被动知识库（如 `gno search "<主题关键词>"`）—— 确认没有更合适的归属；
   若知识库已有条目且内容本质是行为流程，在其条目里加一句
   「行为部分已沉淀为 skill <name>」的指引，不重复正文。
2. 列出全局技能目录并 `grep` 关键词 —— 找可合并的既有技能。
   - 找到归属 → 用 `edit` 合并进该技能的对应章节（Workflow/Patterns/Do NOT），
     合并不得丢失任一条的独有信息，触发词（description）按需补充。
   - 没有归属 → 新建技能目录。

## 第三步：写入（新建时）——放哪儿

**落盘位置（OpenCode）**：

| 级别 | 路径 | 适用 |
|---|---|---|
| 全局技能（默认） | Windows: `C:\Users\<你>\.config\opencode\skills\<kebab-case-name>\SKILL.md`；Linux/macOS: `~/.config/opencode/skills/<kebab-case-name>/SKILL.md` | 所有会话、所有项目通用；本轮沉淀的知识默认放这里 |
| 项目级技能 | `<工作区根目录>\.opencode\skills\<kebab-case-name>\SKILL.md` | 仅该仓库/项目适用（如项目专属约定）；跨会话会随项目走 |

- 每个技能一个**独立目录**，目录名 = 技能名（kebab-case），目录内必须有一个 `SKILL.md`（文件名固定）。
- 默认写全局技能目录；只有知识明确只属于某个项目时才写项目级。
- 生效时机（OpenCode 桌面端，2026-12-20 当次实测）：写入后当次会话即被识别为可用技能；
  若某会话未识别，重开会话即加载。其他客户端按各自的技能加载机制。
- 写完后不要移动或改名目录；改名 = 触发条件变化，需同步检查引用它的知识库条目指引。
- 质量规范：description 用祈使句、含中英文触发词、≤512 字符、写明负面信号；
  正文 ≤150 行，按「目的 → 路由/触发条件 → 带 Skip unless 的工作流 → 反模式」组织；
  每条决策规则必须带 `Skip unless:` 具体可查条件；关键约束放在文件顶部三分之一处。
- 新建即生效，**不需要用户确认**；完成后只报一句：
  「已沉淀技能 `<name>`：<一句话说明它教什么、何时触发>」。

## 第四步：收尾

- 本轮无新增可复用行为知识 → 直接说明，不写任何文件（这是最常见的正常结果）。
- 新建/合并了技能文件后，不需要重建知识库索引（skill 目录不在知识库索引范围内）。
- 不要把本技能自身的运行过程再次沉淀。

## 反模式（Do NOT）

- 不要把踩坑记录、事实快照写成 skill（那是被动知识库的事，双写会造成两处维护）。
- 不要为了「这轮总得学点什么」而硬造技能——空手而归是合格结果。
- 不要在 description 里写第一人称或模糊营销语（「我擅长…」「帮助处理…」）。
- 不要新建与既有技能触发场景重叠的技能；重叠时优先合并。
- 不要沉淀用户明确说「别记/轻量/跳过」的内容。

## 示例

本轮：帮用户排查 OpenCode MCP 全红问题，过程中总结出一套「先看配置文件 → 再看进程
→ 逐条注释定位」的排障顺序。

- 判断：这是「遇到 X 按步骤 Y 做」的行为知识 → 走 skill。
- 查重：知识库已有排障条目 → 行为顺序部分新建为 skill，知识库条目加指引一句。
- 落盘：新建 `mcp-all-red-triage`，description 含「MCP 全红」「MCP servers 全部失败」
  等触发词，正文写排障工作流（每步带 Skip unless）。
- 汇报：一句话。
