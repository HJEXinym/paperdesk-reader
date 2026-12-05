# 安装与卸载

1. 在 [最新发布页](https://github.com/HJEXinym/paperdesk-reader/releases/latest) 下载 Windows x64 安装包与 `SHA256SUMS.txt`。
2. 在下载目录打开 PowerShell，运行下列命令，将结果与 `SHA256SUMS.txt` 对照。下载其他版本时，将命令中的文件名换成实际名称。

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\PaperDesk-B-Setup-v1.5.0.exe'
   ```

3. 如已打开论文阅读器，先退出应用。双击安装包，完成后从开始菜单打开「论文阅读器」。

应用默认安装到 `%LOCALAPPDATA%\Programs\PaperDesk`，通常无需管理员权限。安装包未签名，Windows 可能显示未知发行者提示。可在 Windows「设置 → 应用 → 已安装的应用」中卸载。

## 配置离线翻译

打开阅读器的「设置 → 划词翻译 → 管理离线模型」。首次下载模型需要联网。页面会显示下载大小、磁盘需求和运行条件。

- **OPUS-MT 英译中或 M2M100 多语翻译**可直接用内置运行组件。下载完成后，在列表里选择模型。使用 M2M100 时，请在设置中选择原文语言。
- **混元 Hy-MT3 或 Index 系列 GGUF 模型**需要先安装支持对应模型的 Windows x64 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases)，再在模型管理里选择 `llama-server.exe`。
- **TranslateGemma** 通过官方页面获取。接入阅读器时需要自行配置支持英译中的本机 OpenAI 兼容服务。
