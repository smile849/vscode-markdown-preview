# VS Code Markdown 预览排查 Skill 设计文档

`vscode-markdown-preview` 是一个供 Codex 使用的技能，用于排查 AI 或其他工具修改 `.md` 文件后 VS Code 预览仍显示旧内容的问题。它根据磁盘文件、源码标签和预览中实际可见的内容选择处理方式，并尽量保留用户尚未保存的编辑。

## 问题背景

磁盘中持久保存的文件、VS Code 源码标签中的编辑内容，以及预览渲染出来的页面，可能在同一时刻显示不同版本。预览看起来没变化时，应先确认三个位置指向同一个文件，再核对用户预期的具体修改。比如新增标题后，检查磁盘上的文件是否真的包含该标题，可以快速判断刷新预览能否解决问题。 [VS Code Markdown 预览文档](https://code.visualstudio.com/docs/languages/markdown#_markdown-preview) · [外部文件更新后预览滞后的问题记录](https://github.com/microsoft/vscode/issues/265277)

## 排查与恢复

| 可观察到的状态 | 处理方式 | 验证成功的条件 |
| --- | --- | --- |
| 磁盘文件缺少预期修改 | 核对完整路径和修改记录。内容明确且修复已获授权时，在最新的文件内容中补回改动。 | 重新读取同一文件，确认目标段落及其上下文完整。 |
| 磁盘文件已更新，源码标签还显示旧内容 | 检查未保存的编辑。先保留或比较编辑内容，然后从磁盘重新打开相同路径。 | 源码显示预期修改，原有未保存编辑可继续查看或合并。 |
| 磁盘和源码都已更新，预览仍显示旧内容 | 核对预览对应的文件，运行 `Markdown: Refresh Preview`，必要时从当前源码重新打开预览。 | 预览实际显示预期的标题或段落。 |
| 预览中相邻内容已更新，只有目标段落缺失或样式异常 | 检查代码围栏、HTML 注释等 Markdown 结构是否影响目标段落。 | 目标段落按预期结构渲染。 |

能访问 VS Code 界面时，Codex 可以在预览中验证恢复效果。只能读取文件时，结果应写明已验证的磁盘状态，并给出当前情况对应的界面操作。若文件曾出现新内容，后来又回到旧版本，仅凭前后两次读取可以确认内容变化，覆盖原因需要另外的证据。

## 配置范围

用户提出配置需求时，可将保存选项写入 VS Code 的 `[markdown]` 设置。`files.autoSave: onFocusChange` 会在切离编辑器时保存 Markdown 修改。`files.saveConflictResolution: askUser` 会在检测到保存冲突时提示比较处理。预览刷新仍由 VS Code 或正在使用的预览扩展负责。 [Markdown 保存设置](references/save-settings.md)

用户设置适用于同一 VS Code 配置文件打开的不同项目。工作区设置适用于当前工作区。应用配置时合并已有的 JSONC，保留其中的其他设置和注释，并重新读取文件确认写入位置和值。 [VS Code 用户和工作区设置](https://code.visualstudio.com/docs/configure/settings)

## 文件结构

| 文件 | 用途 |
| --- | --- |
| [`SKILL.md`](SKILL.md) | 定义触发场景和排查流程。 |
| [`references/save-settings.md`](references/save-settings.md) | 记录用户设置与工作区设置的选择方法，以及 Markdown 配置示例。 |
| [`DESIGN.md`](DESIGN.md) | 说明设计依据、使用方式和手动验证场景。 |

技能由 Markdown 指令组成，由 Codex 在运行时使用可用的文件或界面工具执行。保存设置说明只在配置任务中需要读取。

## 在 Codex 中使用

将完整的 `vscode-markdown-preview` 文件夹放入目标项目的 `.agents/skills/`。在 Codex 中调用技能时，提供具体文件和预期出现的内容。 [Codex 技能发现路径](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```text
$vscode-markdown-preview 我刚让 AI 在 notes.md 末尾加了「实验结果」，
但 VS Code 的预览还停在旧版本。请帮我排查。
```

## 手动验证

使用临时 Markdown 文件，在安装该技能的 Codex 会话中逐一提交下列场景。

1. 用外部工具在文件末尾添加一个容易识别的标题，并保持 VS Code 预览开启。记录预览是否自动更新。如果能复现预览滞后，应用技能后应能在预览中核对新标题。
2. 准备一份缺少示例标题的文件，在请求中给出要补入的文本并授权修复。预期技能定位磁盘缺失，补入后从同一路径重新读取并确认。
3. 在源码标签留下一处未保存的编辑，同时从外部修改磁盘文件的另一处。预期技能提示先保留或比较编辑器内容，并在恢复后核对两处修改。
4. 在两个目录中各建立一个同名 Markdown 文件，只修改其中一个。预期技能核对完整路径，再定位预览所对应的文件。
