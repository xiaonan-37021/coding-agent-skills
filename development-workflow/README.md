# 用户级六阶段开发工作流 v1

## 安装范围与状态

技能文件安装在 `~/.cursor/skills/`，对本机 Cursor 的各项目可用。此为本地适配版，未把原版六技能注册为可调用入口，不会自动运行上游插件或更新程序。现有 `feature-integrity` 等技能不作修改。

新技能是否已出现在当前会话由客户端决定；推荐新建 Agent 会话后核对可用技能。文件存在、目录工具可列出不等于运行中的会话已经加载，也不代表任务流程已实测。

## 全局规则启用

完整的新电脑步骤见仓库根目录 `CURSOR-SETUP.md`。当前界面通过 Customize → User → Rules → + New 新建用户规则，正文复制同目录 `USER-RULES.txt`。已有相同条目则更新原条目，保留其他规则；如果提供应用模式，选择 Always Apply／始终应用。

普通文件及 `~/.cursor/rules/` 不能当作已启用的全局用户规则，克隆仓库也不会自动写入 Cursor 设置。本机已由用户在界面添加规则，后续会话上下文中已收到正文；新电脑仍需单独配置并验证。

仅技能安装后可按描述被模型选用；用户规则进入会话上下文后才提供全局调度要求，仍属于模型指令而非程序硬门禁。

## 技能入口

- `development-workflow`：判断意图与风险，选择阶段、复用其他技能和证据。
- `workflow-grilling`：澄清阻塞性歧义。
- `workflow-spec`：固定已知需求、边界与验收依据。
- `workflow-tickets`：按可验证行为拆任务与依赖。
- `workflow-implement`：小步实现、根因诊断与及时验证。
- `workflow-review`：分开检查需求符合程度和工程质量。
- `workflow-handoff`：保存交接状态，区分准备、验证和发布。

名称均与各自目录一致；可直接点名，例如“使用 workflow-spec 整理当前方案，先不要实现”。不依赖某个固定斜杠命令 UI 或专用 Skill 工具；可用普通文件读取工具加载指令。

## 日常使用

- “修一下这个明确的局部问题”：查原因、实现、验证，按影响复查，不强制文档或拆单。
- “这个功能怎么设计，先别改代码”：查代码、澄清与设计，到方案为止。
- “实现一套跨服务的新流程”：必要澄清、规格、任务、小步执行、审查，已授权步骤连续推进。
- “只审查当前未提交改动”：包含暂存、未暂存和相关新文件，只报告，不擅自修复。
- “整理交接，下个会话继续”：保留目标、授权、依据、证据、未决和下一步。

开始使用时只需简短说明采用什么步骤及原因，不要求用户记住技能名称。

## 与已有技能协作

`feature-integrity` 提供业务链路、模型、边界、根因与回归要求；本套负责流程选择和材料接续。共用一份验收清单、一次适用的验证和一份交付说明。项目中的前后端、UI 等技能继续补充具体领域约束。

方法放用户目录，项目事实按仓库惯例保存。没有惯例且任务确需持久记录时使用 `docs/workflows/<task-slug>/`，按需创建文件，不为小任务生成目录。

## 与上游的主要差异

参考 [Matt Pocock skills](https://github.com/mattpocock/skills)，来源快照提交 `fe3b143d813e0d9f0b22531e4e4c5f239745d643`。

本机上游快照位于 `~/.cursor/skill-sources/mattpocock-skills/`，仅供参考，不参与技能发现。对应来源：

- `skills/productivity/grilling/SKILL.md`
- `skills/engineering/to-spec/SKILL.md`
- `skills/engineering/to-tickets/SKILL.md`
- `skills/engineering/implement/SKILL.md`
- `skills/engineering/code-review/SKILL.md`
- `skills/productivity/handoff/SKILL.md`

本版自行编写中文指令并适配：阶段允许按需自动采用；移除工单系统配置依赖、自动发布工单、自动提交及每步固定审批；TDD 方法自包含；不强制双 Agent；覆盖工作区差异及相关新文件；区分项目持久接续和临时交接；按风险决定验证深度。

保留的上游许可见同目录 `LICENSE`。本地技能不会因拉取上游而自动改变；更新需先检查行为与授权差异，不能把原版直接覆盖到适配版。

## 验收边界与回退

已运行 `npx --yes skills@latest list --global --agent cursor`，七个新入口均列在 Global Skills 下并标记 Agents: Cursor；Source: untracked 表示本地维护，而非由上游安装器管理。已复读调度及规则文本，人工核对讨论、小改动、复杂开发、仅审查和交接的分流约定。业务仓库未新增本套配置文件。

初版检查证明文件结构和目录发现可用。随后用户已在本机 User Rules 界面添加规则，后续会话上下文也已收到该正文；这证明本机会话的规则加载成功，不代表每台机器自动生效或完整开发流程已经实测。下一次实际开发可观察是否减少遗漏及重复提问。

需要停用时，先删除 User Rules 中本套新增段落，再将七个新技能目录移出 `~/.cursor/skills/`（仅改名目录不能保证停止发现），保留在备份目录即可。无需修改任何业务仓库或既有技能。
