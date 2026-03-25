# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

 PowerShell 脚本集合仓库，当前包含：

- `ps1/FixEdgeRegion.ps1` - 修复 Microsoft Edge 浏览器区域设置的脚本

## 运行脚本

```powershell
pwsh -File .\ps1\FixEdgeRegion.ps1
```

## 注意事项

- 使用 PowerShell 7 (pwsh) 作为默认 shell
- 脚本会修改 `%LOCALAPPDATA%\Microsoft\Edge\User Data\Local State` 文件
- 运行前会自动关闭所有 Edge 进程
