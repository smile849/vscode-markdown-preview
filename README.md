# VS Code Markdown 预览排查 Skill

AI 或外部工具改了 `.md` 文件，VS Code 的预览还显示旧内容？这个 Codex Skill 会核对磁盘文件、源码标签和预览，找出修改在哪一环没有同步，并按情况恢复。

## 适用场景

| 你看到的情况 | Skill 会怎么处理 |
| --- | --- |
| 源码已经更新，预览还显示旧内容 | 核对预览对应的文件，尝试刷新或重新打开预览。 |
| 磁盘上的文件已更新，源码标签仍显示旧版本 | 检查未保存的编辑，先保留或比较修改，再重新加载文件。 |
| 重新打开后，刚加的内容仍然不见了 | 核对完整路径和磁盘内容，在得知要补回的文字并获得授权后恢复修改。 |
| 想配置 Markdown 自动保存或保存冲突提醒 | 按需要应用到当前工作区或 VS Code 用户设置。 |

## 安装

需要 VS Code 和支持本地 Skills 的 Codex。把包含 `SKILL.md` 的整个技能目录放到下列位置之一。 [Codex 本地 Skill 目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

| 使用范围 | 安装后的 `SKILL.md` 位置 |
| --- | --- |
| 当前项目 | `<项目根目录>/.agents/skills/vscode-markdown-preview/SKILL.md` |
| 当前用户的所有项目 | `~/.agents/skills/vscode-markdown-preview/SKILL.md` |

- **通过 ZIP 安装**。在本仓库首页选择 **Code → Download ZIP**，解压后将整个文件夹重命名为 `vscode-markdown-preview`，放入上表对应的 `.agents/skills/` 目录。 [GitHub 下载 ZIP 说明](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives#downloading-source-code-archives-from-the-repository-view)
- **通过 Git 安装到当前项目**。在目标项目根目录运行以下命令。

  ```bash
  git clone https://github.com/smile849/vscode-markdown-preview.git .agents/skills/vscode-markdown-preview
  ```

安装后，在 Codex 输入 `$` 查看技能列表。如果没有出现 `vscode-markdown-preview`，核对 `SKILL.md` 的路径并重新启动 Codex。 [Codex Skill 使用说明](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

## 使用示例

在 Codex 中输入 `$vscode-markdown-preview`，并提供目标文件、预期出现的内容和当前看到的现象。如果项目中有多个同名文件，附上项目相对路径。

```text
$vscode-markdown-preview 刚才在 docs/notes.md 末尾新增了「实验结果」，
但 VS Code 预览里还是看不到。请帮我核对文件并修复。
```

如需调整配置，可以明确设置范围。

```text
$vscode-markdown-preview 请为当前 VS Code 用户配置启用 Markdown 切离编辑器时自动保存，
并在保存冲突时提示我比较版本。
```

Codex 可以访问 VS Code 界面时，会尽可能在预览中核对结果。只能访问文件时，它会报告磁盘上的检查结果，并告诉你对应的界面操作。保存设置控制文件写入行为。若源码已更新而预览仍旧，可在 VS Code 命令面板运行 `Markdown: Refresh Preview`。 [VS Code 预览问题记录](https://github.com/microsoft/vscode/issues/265277)

## 仓库文档

- [SKILL.md](SKILL.md) 定义触发场景、排查步骤和恢复操作。
- [DESIGN.md](DESIGN.md) 介绍设计依据和手动验证场景。
- [Markdown 保存设置](references/save-settings.md) 说明配置项、应用范围及 JSONC 示例。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
