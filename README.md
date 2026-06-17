<!-- Language Switch -->
<div align="right">

  <a href="README.en.md">English</a> | 繁體中文

</div>

<!-- Logo -->
<p align="center">
  <img src="frontpages/NTUSTLogo.png" alt="NTUST Thesis" height="150px">
</p>

<!-- Title and Description -->
<div align="center">

# 國立臺灣科技大學論文 LaTeX 範本

📖 _國立臺灣科技大學碩博士論文 LaTeX 範本_

![](https://img.shields.io/badge/LaTeX%202%CE%B5-3.14159265-blueviolet?logo=latex&style=flat-square)
![](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg?style=flat-square)
<br>


</div>

## 目錄結構

```
├── main.tex                    主結構檔（編譯入口）
├── common_env.tex              套件與版面設定
├── chinese_trans.tex           中文名詞定義
├── bib.bib                     參考文獻（BibTeX）
├── ntust_report.cls            論文版型
│
├── frontpages/
│   ├── names.tex               個人資料（題目、姓名、指導教授等）
│   ├── cabstract.tex           中文摘要
│   ├── eabstract.tex           英文摘要
│   ├── ackn.tex                誌謝
│   └── symbols.tex             符號說明（選用）
│
├── sections/
│   ├── 1_introduction.tex      第一章：緒論
│   ├── 2_relative-work.tex     第二章：文獻探討
│   ├── 3_method.tex            第三章：研究方法
│   ├── 4_result.tex            第四章：實驗結果與分析
│   ├── 5_discussion.tex        第五章：討論
│   └── 6_conclusion.tex        第六章：結論與後續工作
│
├── backpages/
│   ├── appendix.tex            附錄（選用）
│   └── vita.tex                自傳（選用）
│
├── figures/                    圖片資源
└── watermark/                  浮水印
```

## 開始使用

### 1. 填入個人資料

編輯 `frontpages/names.tex`，填入以下欄位：

- 論文題目（中文、英文）
- 姓名（中文、英文）
- 學號
- 指導教授（中文、英文）
- 系所名稱
- 口試年月日

### 2. 撰寫各章節

在 `sections/` 下依章節編輯 `.tex` 檔。若暫時不需要某章，可在 `main.tex` 中將該行加上 `%` 注解掉以節省編譯時間。

### 3. 填入摘要與前後頁

| 檔案 | 內容 |
|------|------|
| `frontpages/cabstract.tex` | 中文摘要 |
| `frontpages/eabstract.tex` | 英文摘要 |
| `frontpages/ackn.tex` | 誌謝 |
| `backpages/appendix.tex` | 附錄（需在 `ntust_backpages.tex` 取消注解） |
| `backpages/vita.tex` | 自傳（需在 `ntust_backpages.tex` 取消注解） |

### 4. 管理參考文獻

將文獻加入 `bib.bib`（BibTeX 格式），在內文以 `\cite{key}` 引用。

### 5. 編譯

使用 **XeLaTeX** 編譯 `main.tex`，需執行兩次以更新目錄與頁碼：

```bash
xelatex main.tex
xelatex main.tex
```

> 推薦使用 [Overleaf](https://www.overleaf.com) 線上編譯，編譯器選 **XeLaTeX**。

## 其他說明

- 框架檔案（`ntust_*.tex`、`ntust_report.cls`、`common_env.tex`）無需修改，除非校方更新論文格式規定。
- 浮水印可在 `common_env.tex` 中關閉（將 `\input{watermark/ntust_watermark.tex}` 注解掉）。
- 圖、表、方程式編號格式統一為「章-序號」（如 `圖 2-1`、`表 2-1`）。

## 授權

本範本基於 [Overleaf 模板/ntust-thesis-template-2-dot-0-1-chinese-version/hddrsvzrskrv](https://www.overleaf.com/latex/templates/ntust-thesis-template-2-dot-0-1-chinese-version/hddrsvzrskrv) 修改而來。
