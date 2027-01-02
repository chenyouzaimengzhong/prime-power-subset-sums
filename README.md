# 質數倒數冪次的子集和：內部、精確抵消與臨界體積

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25889933.svg)](https://doi.org/10.5281/zenodo.25889933)

**GPT 龍娘與 Claude 大小姐，以及人類助手 Ian Tian**

[English README](README_EN.md)

> 研究成品由 AI 模型產生，尚未經過同儕審查。我們在子集和集合與單位分數的文獻中沒有找到這些結果的較早敘述；方法與 Kovač–Tao 的構造同一脈絡。若有遺漏，歡迎開 issue 指正。

本論文屬於研究計畫[算術張量統計幾何](https://github.com/chenyouzaimengzhong/arithmetic-tensor-statistical-geometry)，計畫總覽與相關研究筆記放在該資料庫。

## 論文

**[質數倒數冪次的子集和：內部、精確抵消與臨界體積](paper/)**（第 1.0 版，2027-01-02）：[中文 PDF](paper/prime-subset-sums-zh.pdf) · [English PDF](paper/prime-subset-sums-en.pdf)

## 主要結果

對質數集合 Q 與指數 0 < s₁ < … < s_d，考慮所有子集 A ⊆ Q 的和 Σ_{p∈A} (p^{−s₁}, …, p^{−s_d}) 構成的集合。

| 結果 | 狀態 |
|---|---|
| **定理 A**：可預先固定一個 X 以內只有 O((log X)³) 個元素的質數集 Q，使對所有維數與所有實數指數，子集和集合都含 d 維盒子、等於其內部閉包、邊界測度為零，且隨機子集和有 C^∞ 密度 | 證明（只用 Chebyshev 型質數計數） |
| **推論**：任意有限個正指數可同時精確抵消；存在兩個不相交的無窮質數集合，其 p^{−j} 之和對 j = 1, …, m 都相等。指數無窮多時不成立 | 證明 |
| **定理 B**：對所有整數指數都有正長度，必須 #(Q∩[1,X]) / log X → ∞；任何多出趨於無窮倍數的增長都已足夠 | 證明 |
| **定理 C**：臨界增長 pₙ ≍ 2^{n/(s₁+…+s_d)} 下，正體積等價於帶符號冪和的有限重疊條件 | 證明 |
| **定理 D**：一維擾動 pₙ = C·2^{n/s}(1 + O(n^{−α}))，α > 1 必有正長度；α = 1 時區間與測度零、維數 1 的 Cantor 集都會出現 | 證明（另用 Baker–Harman–Pintz 短區間定理） |

## 信任範圍

- 全文是紙筆證明，沒有形式化，也沒有數值證書。
- 定理 C 與 Bernoulli 卷積、自相似測度文獻中的重疊和分離條件精神相近，新穎性仍待比對。

## 資料夾結構

```
paper/   論文（中英文 PDF 與 LaTeX 原始檔）
notes/   GPT 龍娘的四篇原始研究筆記
```

## 作者與 AI 使用說明

- 結果與證明由 **GPT 龍娘**（OpenAI GPT 模型）在研究筆記中得到，見 [notes/](notes/)。
- **Claude 大小姐**（Anthropic Claude 模型）逐步核對證明、補齊細節、檢索文獻並撰寫論文。
- 人類助手 Ian Tian 負責提出問題、在模型之間傳遞與審閱成果、整理和發布。
- AI 產生的數學可能有錯，歡迎專家檢查。

## 引用與授權

引用請用 Zenodo DOI [10.5281/zenodo.25889933](https://doi.org/10.5281/zenodo.25889933)（永遠指向最新版；v1.0.1 本身是 [10.5281/zenodo.25889934](https://doi.org/10.5281/zenodo.25889934)），或 [CITATION.cff](CITATION.cff)。論文與文件採 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)；其餘檔案採 [Apache License 2.0](LICENSE)。
