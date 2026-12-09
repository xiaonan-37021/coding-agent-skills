# Coding Agent Skills

个人维护的 Cursor 用户级编程技能，覆盖开发流程、业务完整性、界面设计与按需质量检查。此仓库直接对应本机 `~/.cursor/skills/`，用于跨项目复用、备份与同步。

## 技能

- `development-workflow`：按任务意图与风险选择必要阶段，协调其他技能。
- `workflow-grilling`：澄清影响实现的业务歧义和重要取舍。
- `workflow-spec`：整理目标、规则、边界和验收依据。
- `workflow-tickets`：拆分可验证的任务并记录依赖。
- `workflow-implement`：小步实施、及时反馈和验证。
- `workflow-review`：分别检查需求符合程度与工程质量。
- `workflow-handoff`：跨会话进度、证据和下一步交接。
- `verification-before-completion`：在声明完成、修复或检查通过，以及提交或创建 PR 前，运行验证并核对输出，以实际证据支持结论。
- `feature-integrity`：业务链路、数据模型、根因调查、边界及回归检查。
- `professional-business-ui`：业务页面的信息层级、视觉设计、交互状态和实际界面验收。
- `ub-mode`：用户显式调用的工程与质量工具流程。

技能按任务采用，不要求每次执行完整六阶段。已有授权持续有效，技能本身不额外授权提交、推送、部署或发布工单。

## 在新电脑使用

先安装 Git 和 Cursor，确认当前账号可以访问这个私有仓库。

若目标目录不存在，可将本仓库克隆到 Cursor 用户技能目录（将命令中的账户和仓库替换为实际远端）：

```powershell
git clone https://github.com/xiaonan-37021/coding-agent-skills.git "$env:USERPROFILE/.cursor/skills"
```

若已有 `~/.cursor/skills/`，先在其他目录克隆并逐项比较、合并，避免覆盖已有技能。不要直接覆盖整个用户目录。

技能安装后，按 [Cursor 用户规则配置指南](CURSOR-SETUP.md) 在 `Customize → User → Rules → + New` 新建用户规则，正文使用 [全局调度规则](development-workflow/USER-RULES.txt)，保留已有规则。规则文件不会因克隆而自动写入 Cursor 设置。新建会话后分别核对规则是否进入上下文、技能是否被识别。

## 同步修改

在本机 `~/.cursor/skills/` 内修改文件后，先检查差异，再提交推送：

```powershell
Set-Location "$env:USERPROFILE/.cursor/skills"
git status --short
git diff
# 明确选择本次需要同步的文件后再暂存
git add README.md
git commit -m "docs: update skill usage"
git push origin main
```

换设备更新前检查工作区；干净时使用 `git pull --ff-only`，有本地修改时先妥善保存或合并。Git 同步需要用户授权，不是技能运行时的自动动作。

## 范围与依赖

- 只保存 Cursor 用户级技能和配套文本，不包含 Cursor 内置 `skills-cursor`、项目专属技能、Codex 宠物技能或业务仓库内容。
- 不保存账号凭据、聊天记录、工具二进制、虚拟环境或本机测试输出。`.gitignore` 不能替代上传前审查。
- `ub-mode` 的工具和 Windows 适配位于原电脑的 `~/.cursor/tools/ub-mode/`，此仓库不包含它们；安装技能不等于已安装质量工具。其说明保留了原电脑路径、版本与历史验证记录，换设备需重新配置并验证。
- `development-workflow/README.md` 中的安装和验证状态记录的是初版落地时的情况，不代表每台设备已经启用 User Rules 或完成实际任务验证。
- 六阶段适配技能的 TDD 方法自包含，不需要另外安装上游技能或插件。

## 来源与许可

六阶段方法参考 [Matt Pocock skills](https://github.com/mattpocock/skills)，本地适配说明与 MIT 许可位于 [development-workflow](development-workflow/README.md) 和 [LICENSE](development-workflow/LICENSE)。上游源码参考快照未包含在此仓库中。

`ub-mode` 参考 [Robert C. Martin 的 ub-mode](https://github.com/unclebob/ub-mode)，保留 [MIT 许可](ub-mode/LICENSE)。其余技能的参考来源见各自文件；本仓库不将第三方许可统一替换为其他许可。

`verification-before-completion` 引入自 [obra/superpowers](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/verification-before-completion)，保留原始技能内容及 [MIT 许可](verification-before-completion/LICENSE)。
