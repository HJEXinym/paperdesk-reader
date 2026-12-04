# 安装与卸载

1. 在 [v1.3.0 发布页](https://github.com/HJEXinym/paperdesk-reader/releases/tag/v1.3.0) 下载 `PaperDesk-B-Setup-v1.3.0.exe` 与 `SHA256SUMS.txt`。
2. 在下载目录打开 PowerShell，用下列命令检查安装包。将结果与 `SHA256SUMS.txt` 对照。

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\PaperDesk-B-Setup-v1.3.0.exe'
   ```

3. 双击安装包，完成后从开始菜单打开「论文阅读器」。安装在当前用户目录，通常无需管理员权限。

此版本适用于 Windows x64。安装包未做数字签名，Windows 可能显示未知发行者提示。默认安装目录为 `%LOCALAPPDATA%\Programs\PaperDesk`。可在 Windows「设置 → 应用 → 已安装的应用」中卸载。

内置本地翻译可用于英译中。下载多语模型、配置云翻译或使用论文问答时需要联网。
