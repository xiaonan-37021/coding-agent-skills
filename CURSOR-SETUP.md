# Cursor 新电脑配置：用户级技能与规则

适用于本机 Cursor 用户环境。仓库保存技能和规则正文，Cursor 设置中的用户规则仍需在新环境启用；克隆仓库不等于已配置规则。远程开发、不同 Profile 或云端 Agent 需另行确认实际加载环境。

## 1. 安装技能

确认 GitHub 账号及当前 Git 客户端可以访问私有仓库 `xiaonan-37021/coding-agent-skills`。认证使用 GitHub 支持的登录方式，不把访问令牌写入克隆地址或仓库文件。

Windows PowerShell，目标目录不存在时运行：

```powershell
git clone https://github.com/xiaonan-37021/coding-agent-skills.git "$env:USERPROFILE/.cursor/skills"
```

macOS／Linux，目标目录不存在时运行：

```sh
git clone https://github.com/xiaonan-37021/coding-agent-skills.git "$HOME/.cursor/skills"
```

如果目标目录已存在，在另外的目录克隆、比较并合并需要的技能；不要覆盖已有内容。若该目录已经是本仓库的克隆，检查工作区后更新，不重复克隆。

## 2. 新建用户规则

1. 打开 Cursor Settings／Customize。不同版本入口可能名为 Rules 或 Rules & Commands。
2. 在支持范围选择的界面，选择 **User**，然后选择 **Rules**。避免误选当前项目范围。
3. 点击 **+ New**。如果出现名称字段，填写 `development-workflow`；没有名称字段则直接填写正文。
4. 打开仓库内 [development-workflow/USER-RULES.txt](development-workflow/USER-RULES.txt)，复制完整正文粘贴到规则编辑器。无需复制 Skill 的 YAML frontmatter。
5. 如果界面提供应用模式，选择 **Always Apply／始终应用**；保存并确保规则启用。已有其他用户规则保持不变。
6. 保存后规则列表可能显示正文开头作为标题、下方标记 `User Rule`，这是用户规则条目；具体阶段技能在 **Skills** 标签下查看。

如果列表已有相同调度规则，更新原条目，不重复新增。仓库中的规则文本是配置来源，不会自行同步到设置；后续更新该文件后需要核对并更新 UI 中的正文。

## 3. 路径如何填写

规则正文使用 `~/.cursor/skills/development-workflow/SKILL.md`，其中 `~` 指当前运行环境的用户主目录，不是业务项目目录。

Windows 通常对应 `C:/Users/<用户名>/.cursor/skills/development-workflow/SKILL.md`；macOS／Linux 通常对应当前用户主目录下的同一路径。若工具不展开 `~`，应按当前用户主目录展开，不能照抄其他电脑的用户名。

在 Cursor 的 Ctrl+P 或资源管理器定位时，可粘贴本机实际绝对路径。跨机器保存规则优先使用主目录表达，不把原电脑的 `C:/Users/111` 当作通用路径。

## 4. 验证是否加载

安装并保存后新建 Agent 会话，先发一个只读请求：

> 请核对当前上下文是否包含“开发工作流（所有项目适用）”用户规则，是否能找到 development-workflow 和六个 workflow-* 技能，并读取 development-workflow/SKILL.md。只验证配置，不修改业务文件。请分别说明规则是否加载、技能是否被发现，以及文件是否可读。

这些检查各自证明的范围不同：规则出现在上下文才说明该会话收到规则；技能被列出才说明发现成功；读取文件才说明内容可访问。以上均不等于复杂开发流程已经实测。

如果未加载，检查 User 范围、启用状态、当前 Profile／远程环境和文件路径，必要时重新打开 Cursor 或新建会话。不要仅因硬盘上存在文件就声称规则已启用。

## 5. 迁移范围

本指南配置 Cursor 的开发流程调度规则，不是 Cursor 全部个人设置的导出；其他用户偏好需另外迁移。业务项目专属规则仍由对应项目维护。

`ub-mode` 需要额外质量工具，其本机说明包含原电脑路径与历史验证结果。仅克隆技能不会安装这些工具；新机器使用前需重新配置并验证。Codex 本地版或云端的加载方式需按对应产品文档单独适配。
