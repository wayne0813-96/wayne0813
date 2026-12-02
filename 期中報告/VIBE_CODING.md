# 《時光膠卷：個人影展專題介紹》Vibe Coding 開發與 Prompt 說明文件

## 一、專案概述
本專案為大二網頁設計課程專題，主題為 **「您自己的影展專題介紹」**（策展名稱：《時光膠卷》個人影展專題）。網站採用純淨語意化 HTML5 與模組化 CSS3 建構，具備頂部導覽列、側邊欄、多分頁切換、完整 SEO Meta 設定、CSS Grid System 以及跨裝置 RWD 響應式排版。

---

## 二、專案資料夾結構
```text
film-festival-project/
├── index.html          # 首頁（影展總覽、主視覺、三大單元亮點）
├── films.html          # 分頁：精選參展片單與策展推薦語
├── schedule.html       # 分頁：放映場次時刻表與觀影須知
├── curator.html        # 分頁：策展人手記與網頁架構說明
├── css/
│   ├── reset.css       # 基礎樣式重設、色彩變數與字體設定
│   ├── grid.css        # CSS Grid System（12 欄網格、雙欄骨架與 RWD 斷點）
│   └── layout.css      # 導覽列、側邊欄、Hero 主視覺、卡片與頁尾樣式
├── images/
│   ├── hero-banner.jpg # 首頁主視覺海報
│   ├── film-01.jpg     # 開幕片《1917 號月台》海報
│   ├── film-02.jpg     # 文學片《墨與影的詩行》海報
│   ├── film-03.jpg     # 紀錄片《午夜末班車》海報
│   └── curator-profile.jpg # 策展人手記主視覺
└── VIBE_CODING.md      # 本專案 Vibe Coding 指令與提示詞說明文件
```

---

## 三、Vibe Coding 核心指令（Prompt）紀錄

### 1. 整體架構與視覺風格建立
> **Prompt 1：**
> 「請幫我以『個人影展專題介紹』為主題，設計一個具備頂部導覽列、側邊欄與 4 個分頁（首頁總覽、精選片單、放映場次、策展手記）的完整靜態網站。整體視覺請採用深色劇院質感搭配暖金色點綴，營造文藝影展氛圍。」

### 2. CSS 檔案切割與 Grid System 設計
> **Prompt 2：**
> 「請依照模組化原則，將所有 CSS 切割為三個獨立檔案並放入 `css/` 資料夾：`reset.css` 負責變數與基礎重設、`grid.css` 負責 CSS Grid 雙欄骨架與 12 欄響應式網格、`layout.css` 負責導覽列、側邊欄、卡片與表格樣式。」

### 3. RWD 手持裝置完整資訊優化
> **Prompt 3：**
> 「請檢查手機版（768px 以下）的 RWD 表現，確保側邊欄在手機螢幕上會自然堆疊顯示而不被隱藏，所有片單卡片轉為單欄呈現，放映場次表格加上水平捲動容器，讓手持裝置也能完整閱讀所有資訊。」

### 4. SEO 與社群分享標記補全
> **Prompt 4：**
> 「請為每個 HTML 分頁加上獨立且完整的 SEO 標籤，包含 `<title>`、`<meta name="description">`、`<meta name="keywords">`、`<meta name="robots">` 以及 Open Graph（`og:title`、`og:description`、`og:image`）設定，並全面使用 `<header>`、`<nav>`、`<aside>`、`<main>`、`<section>`、`<article>`、`<footer>` 等語意化標籤。」

---

## 四、多平台部署流程摘要
1. **GitHub 託管：** 將整個專案資料夾（含 `index.html`、`css/`、`images/` 與 `VIBE_CODING.md`）推送至 GitHub 公開儲存庫，取得 `VIBE_CODING.md` 的線上連結。
2. **InfinityFree 首頁替換：** 透過 InfinityFree 檔案管理員（Online File Manager），將本專案所有檔案上傳至 `htdocs/` 目錄並覆蓋原本的首頁檔案，使主網址直接呈現《時光膠卷》影展首頁。
3. **Vercel 自動部署：** 在 Vercel 匯入上述 GitHub 儲存庫，設定根目錄為專案資料夾並執行部署，取得 Vercel 線上公開網址。
