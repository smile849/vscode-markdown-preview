# Markdown 保存设置

根据用户要应用的范围选择设置文件。一个项目使用工作区的 `.vscode/settings.json`，配置为多根工作区时使用对应的工作区设置。希望换文件夹后也生效时，使用当前 VS Code 配置文件的用户设置，可通过命令面板的 `Preferences: Open User Settings (JSON)` 定位。 [VS Code 用户和工作区设置](https://code.visualstudio.com/docs/configure/settings)

以下示例将设置限定在 Markdown。按用户要求选择相应键值，合并到现有的 `[markdown]` 对象，保留其他设置和 JSONC 注释。已有相关设置时，先核对实际生效的值。写入后重新读取文件，确认保存在预期层级。

```jsonc
{
  "[markdown]": {
    "files.autoSave": "onFocusChange",
    "files.saveConflictResolution": "askUser"
  }
}
```

- `files.autoSave` 设为 `onFocusChange` 后，切离 Markdown 编辑器时会保存缓冲区里的修改。适合希望减少未保存内容的用户。 [VS Code 自动保存](https://code.visualstudio.com/docs/editing/codebasics#_save-auto-save)
- `files.saveConflictResolution` 设为 `askUser` 后，保存遇到检测到的磁盘版本冲突时会提示比较处理。它也是 VS Code 的默认值。 [VS Code 保存冲突设置定义](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/files/browser/files.contribution.ts#:~:text=files.saveConflictResolution)

这两项控制的是编辑器如何保存文件。预览会根据编辑器内容更新，外部写入后仍可能遇到预览滞后，此时应回到技能中的排查流程。 [VS Code 的 Markdown 预览](https://code.visualstudio.com/docs/languages/markdown#_markdown-preview) · [外部修改后预览滞后的问题记录](https://github.com/microsoft/vscode/issues/265277)
