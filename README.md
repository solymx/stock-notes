# 股票筆記

這是公開的個人股票筆記網站，用來紀錄看盤與研究個股時的想法。網站以 Jekyll 建立，透過 GitHub Actions 部署到 GitHub Pages。

線上網站：[https://solymx.github.io/stock-notes/](https://solymx.github.io/stock-notes/)

本站內容為個人筆記，不構成投資建議。

## 分類

筆記分成三種分類，寫文章時請擇一使用，名稱請完全一致：

| 分類 | 說明 |
| --- | --- |
| 個股筆記 | 單一標的的觀察與紀錄 |
| 盤面筆記 | 大盤、類股或整體市場的紀錄 |
| 雜想／臨時想法 | 還不成篇、或暫時放這裡的想法 |

對應網頁路徑分別是 `/categories/stocks/`、`/categories/market/`、`/categories/thoughts/`。

## 個股標籤慣例

個股筆記請**同時加上兩個標籤**：

1. **股票代號**
   - 台股：四位數代號，例如 `2330`、`2317`
   - 其他市場：交易所常用大寫代號，例如 `AAPL`
2. **公司簡稱**：市場慣用名稱，例如 `台積電`、`鴻海`、`蘋果`

同一個標籤前後務必一致，不要混用 `2330` 與 `2330.TW`，也不要只用 `2330-台積電` 這種合併寫法。

之後可在 [標籤頁](https://solymx.github.io/stock-notes/tags/) 或 `/tags/2330/` 這類專頁，一次找出同一標的的全部筆記。

盤面筆記與雜想可視需要加上主題標籤，例如 `半導體`、`升息`，不必勉強加代號。

## 文章 front matter

每篇筆記需包含以下欄位：

```yaml
---
title: 筆記標題
date: 2026-11-29 18:00:00 +0800
# last_modified_at: 2026-12-01 21:00:00 +0800
categories:
  - 個股筆記
tags:
  - "2330"
  - 台積電
summary: 用一兩句話寫這篇筆記在記什麼。
---
```

- `title`：標題
- `date`：發表時間，請帶 `+0800`（台北時間）
- `categories`：上列三種分類之一
- `tags`：標籤列表；個股筆記請依慣例同時加上代號與簡稱。代號若為純數字，請加引號，例如 `"2330"`，以免被讀成數字
- `summary`：摘要，會顯示在首頁列表與文章開頭
- `last_modified_at`：選填。有寫的話，文章頁會另外顯示「更新日期」

文章版面結尾會自動加上：「本文為個人筆記，不構成投資建議」。

## 如何新增一篇筆記

1. 複製 [`_drafts/TEMPLATE.md`](_drafts/TEMPLATE.md) 作為草稿，或直接在 `_posts/` 新增檔案。
2. 檔名格式：`_posts/YYYY-MM-DD-短檔名.md`。短檔名建議用英文或拼音，例如 `2026-11-29-welcome.md`。
3. 填好 front matter 與正文。若只是草稿，可先放在 `_drafts/`，定稿後再移到 `_posts/`。
4. 在本機預覽（選用）：

   ```bash
   bundle install
   bundle exec jekyll serve
   ```

   瀏覽器開啟 `http://127.0.0.1:4000/stock-notes/`。
5. 提交並推到 `main` 分支。GitHub Actions 會自動建置並發布。

## 資料夾結構

```
_posts/                 已發布的筆記
_drafts/TEMPLATE.md     新筆記範本
_layouts/               頁面版型
_includes/              共用片段
_data/categories.yml    分類名稱與網址對照
assets/css/             樣式
.github/workflows/      GitHub Pages 部署流程
```

RSS 訂閱網址：[https://solymx.github.io/stock-notes/feed.xml](https://solymx.github.io/stock-notes/feed.xml)

## 授權

本專案程式與網站原始檔以 [MIT License](LICENSE) 授權。筆記本文仍為個人紀錄，不構成投資建議。
