# Anchor

Anchor 是面向 Windows 64 位系统发布的 Unreal Engine 游戏成品。

## 下载与运行

1. 打开仓库右侧的 **Releases** 页面。
2. 下载最新版本的 `Anchor-Windows-<版本>.zip`。
3. 将压缩包完整解压到本地目录，不要单独移动其中的文件。
4. 运行解压目录根部的 `Anchor.exe`。

首个公开版本为 `v1.0.0`。

## 完整性校验

每个 Release 同时提供 `.sha256` 文件。可以在 PowerShell 中运行以下命令验证下载包：

```powershell
Get-FileHash .\Anchor-Windows-v1.0.0.zip -Algorithm SHA256
```

命令输出应与 `Anchor-Windows-v1.0.0.zip.sha256` 中的哈希值一致。

## 许可

本仓库未提供开源许可证。除 GitHub 服务条款允许的使用外，游戏程序和资产的其他权利均予保留。
