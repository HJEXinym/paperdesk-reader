# 第三方组件声明

论文阅读器使用下列组件，组件目录包含对应的许可或声明文件。

Electron 45.6.1（MIT，及 Chromium 等组件的许可）
PDF.js 6.5.438（Apache-2.0）
caj2pdf-rust 0.8.1（MIT，字体授权见 FONT-NOTICES.txt）
Tesseract.js 7.0.0、Tesseract Core 7.0.0、Tesseract tessdata_fast（Apache-2.0）
CPython 3.12.10（PSF License）
CTranslate2 4.9.1、SentencePiece 0.2.3、NumPy、PyYAML（发行包内附许可）

英译中模型源自 Helsinki-NLP / OPUS-MT。
https://huggingface.co/Helsinki-NLP/opus-mt-en-zh
权重由 Second-Dawn-Lab 转换为 CTranslate2 INT8 格式，按 Apache-2.0 分发。
https://huggingface.co/Second-Dawn-Lab/owll-language-packs

多语模型源自 Meta AI / M2M100 418M。
https://huggingface.co/facebook/m2m100_418M
权重由 myDubber 转换为 CTranslate2 INT8 格式，按 MIT 分发。
https://huggingface.co/mydubber-org/m2m100-418M-ct2-int8
