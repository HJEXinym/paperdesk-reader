# 论文阅读器 PaperDesk

一款 Windows 桌面论文阅读器，支持打开 CAJ 和 PDF。可以在同一处管理论文、做批注、划词翻译和收集术语。

## 下载

在 [最新发布页](https://github.com/HJEXinym/paperdesk-reader/releases/latest) 下载适用于 **Windows x64** 的 `PaperDesk-B-Setup-版本号.exe`。安装、升级和文件校验方法见 [安装说明](INSTALL.md)。

## 主要功能

- 导入 CAJ 和 PDF，在文献库中管理论文并恢复阅读进度。
- 为论文添加高亮和批注，把词或短语收入词袋。
- 对扫描页面运行中英文 OCR。在「管理离线模型」中可下载 OPUS-MT 英译中和 M2M100 多语模型，下载完成后可离线翻译。
- 混元 Hy-MT3 和 Index 系列 GGUF 翻译模型可按需下载，运行时需要单独配置 `llama-server.exe`。
- 可使用自己的 API 地址、密钥和模型做云翻译或论文问答。云端请求会把所需内容发送给所选服务商，应用内显示的费用为估算值。

遇到问题可在 [Issues](https://github.com/HJEXinym/paperdesk-reader/issues) 提交 Windows 版本、阅读器版本和复现步骤。请先移除密钥和论文中的敏感内容。

[第三方组件声明](THIRD-PARTY-NOTICES.md)
