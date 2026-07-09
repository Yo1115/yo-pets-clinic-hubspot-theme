# Yo Pets Clinic — HubSpot CMS 雙語主題

一個用 HubSpot CMS（Theme）打造的寵物診所網站主題，繁體中文（`zh-tw`）為主要語言、英文（`en`）為語言變體，整站可用右上角切換器切換語言。主題包含完整的頁面模板、12 個可重用模組、主題層級設定、全站共用的 Header / Footer，以及一個集中管理連結與整合 ID 的設定檔。

## 特色一覽

- **雙語（zh-TW / EN）**：所有可見文字採「中文 + 英文」成對欄位，由 `t()` macro 依當前語言輸出；英文頁走 `/en/` 前綴。
- **12 個自訂模組**：涵蓋 Repeater、HubDB 串接、Style Fields、自刻表單等不同技術。
- **拖放式頁面**：頁面模板皆為 DND（drag-and-drop）版面，內容編輯者可自由排版。
- **全站 Header / Footer**：以 Global Partial 實作，改一次全站生效，含語言切換器。
- **集中設定檔**：導覽連結與 Portal / Form ID 全部集中在 `partials/site-config.html`，改一處全站同步。
- **主題設定**：顏色、字型、間距、元件樣式等在 HubSpot Theme Editor 可視覺化調整。

## 資料夾結構

```
yo-pets-clinic-theme/
├── theme.json              主題基本資訊
├── fields.json             主題層級設定（顏色 / 字型 / 間距 / 元件樣式…）
├── templates/              頁面模板
│   ├── layouts/base.html   母模板（<head>、Header/Footer、block body 骨架）
│   ├── home.html           首頁
│   ├── services.html       服務項目
│   ├── our-doctors.html    醫療團隊
│   ├── contact.html        聯絡我們
│   ├── campaign.html       活動頁
│   ├── landing-page.html   Landing Page 模板（templateType: landing-page）
│   ├── about / pricing / blog-* / hubdb …  其他頁面模板
│   ├── partials/           模板內部用的小片段
│   └── system/             404 / 密碼 / 訂閱等系統頁
├── modules/                12 個自訂模組（見下表）
├── partials/
│   ├── global-header.html  全站 Header（Logo / 導覽 / CTA / 語言切換器）
│   ├── global-footer.html  全站 Footer（診所資訊 / 快速連結 / 營業時間）
│   └── site-config.html    ★ 集中設定檔：導覽連結 + Portal / Form ID
├── sections/               可重用的版面區塊（hero / cards / CTA…）
├── css/                    樣式（ITCSS 分層：generic / elements / components…）
├── js/                     全站 JavaScript
└── images/                 圖片與模組 / 模板預覽圖
```

## 模組一覽（`modules/`）

| 模組 | 功能 | 技術重點 |
|---|---|---|
| Carousel Banner | 首頁 Hero 輪播 | Repeater、Style Fields、雙語 |
| Home Service | 信任數據徽章列 | Repeater、雙語 |
| Services Cards | 服務項目卡 | **HubDB** 串接、雙語 |
| Doctors Team | 醫療團隊卡 | Repeater、Style Fields（欄數 / 顏色）、雙語 |
| Testimonials | 顧客評價牆 | Repeater、評分、雙語（含日期格式化） |
| Opening Hours | 營業時間表 | Repeater、雙語 |
| Appointment Form | 兩步驟預約表單 | 自刻 HTML + Forms API、雙語 |
| card / pricing-card / button | 通用內容 / 價目 / 按鈕元件 | Style Fields |
| menu | 多層導覽選單 | HubSpot menu 欄位 |
| social-follow | 社群連結 | Repeater |

## 全站設定與內容

- **Theme Settings（`fields.json`）**：品牌主色 / 輔助色、標題色、Footer 配色、按鈕圓角，以及字型、間距、按鈕 / 表單 / 表格 / Header / Footer 等元件樣式群組。模組會讀取 `theme.*`（如 `theme.primary_color`），讓樣式跨模組一致，並可在 Theme Editor 即時調整。
- **Global Header / Footer（`partials/`）**：`templateType: global_partial`，全站共用、編輯一次即全站更新。Header 內含依 `content.translated_content` 動態產生的語言切換器（連到實際變體網址、加 `hs-skip-lang-url-rewrite` 避免被改寫）。
- **集中設定檔（`partials/site-config.html`）**：導覽 / CTA 連結與 HubSpot Portal ID、Form ID 都以 macro 集中在此。Header、Footer、預約表單皆 `{% import %}` 它取值，**要改連結或 ID 只需動這一個檔案**。連結一律填中文（主語言）路徑，英文頁由 `loc()` macro 自動加 `/en` 前綴。

## 使用方式

### 需求

- Node.js（建議 LTS）
- HubSpot CLI：`npm install -g @hubspot/cli`，並以 `hs init` 完成帳號授權

### 上傳主題

在主題資料夾的上一層執行：

```bash
hs cms upload yo-pets-clinic-theme yo-pets-clinic-theme --account=<account-id>
```

### 上傳後必要步驟

1. **發布頁面**：上傳只是把檔案送到 Design Manager，還要到各頁面按 Publish。
2. **發布全域內容**：Header / Footer 是 Global Content，需另外執行「發布全域內容」變更才會生效。
3. **設定連結與 ID**：確認 `partials/site-config.html` 內的導覽連結對應實際頁面網址、Portal / Form ID 正確，預約表單才能正常送出。
4. **HubDB**：Services Cards 需在後台建立服務資料表並於模組選取；如需中文欄位，在資料表加 `name_zh` / `description_zh` 等欄（未填會自動回退英文）。

## 雙語架構

1. **欄位**：可見文字欄成對命名 `xxx_zh`（中文）+ `xxx`（英文，作為回退）。
2. **輸出**：模組用共用 macro
   `{% macro t(zh, en) %}{% if html_lang == "zh-tw" and zh %}{{ zh }}{% else %}{{ en }}{% endif %}{% endmacro %}`，
   一律 `{{ t(item.xxx_zh, item.xxx) }}` 輸出。
3. **網址**：中文為主語言，英文變體加 `/en/` 前綴（實際路徑集中於 `site-config.html`）。
4. **語言變體**：對中文頁使用 HubSpot 的 **Create variation** 建立英文頁，模組雙語欄位資料會一併複製。

> 本 README 與程式碼皆不含機密資訊；帳號 ID 以 `<account-id>` 表示。實際的 Portal / Form ID 設定於 `partials/site-config.html`，非機密（前台渲染結果本就可見）。
