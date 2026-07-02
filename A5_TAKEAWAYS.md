# A5 心得報告：Base Template + Header / Footer Partials

> 作業範圍：建立 `base.html` 母模板、`global-header.html` / `global-footer.html` 兩個全域 Partial，
> 以及 5 個繼承母模板的頁面模板（Home / Services / Our Doctors / Contact / Campaign）。
>
> Repo：<https://github.com/Yo1115/yo-pets-clinic-hubspot-theme>（分支 `feature/a5-base-template`）

---

## 一、我做了什麼（成果總覽）

<!-- TODO: 貼上 5 個頁面的 Preview 截圖 -->

| 檔案 | 位置 | 角色 |
|------|------|------|
| `base.html` | `templates/` | 母模板：全站共用骨架（head、header、main、footer） |
| `home.html` 等 5 個頁面 | `templates/` | 子模板：`{% extends %}` 繼承母模板，只覆寫主內容區 |
| `global-header.html` | `partials/` | 全域 Header：logo、導覽列、CTA 按鈕 |
| `global-footer.html` | `partials/` | 全域 Footer：診所資訊、快速連結、版權列 |

架構圖：

```
base.html（骨架）
 ├── {% global_partial %} → global-header.html   ← 改一次，全站更新
 ├── {% block body %}                             ← 各頁面自己的內容
 │     └── {% dnd_area %}（編輯者可拖拉模組）
 └── {% global_partial %} → global-footer.html   ← 改一次，全站更新
```

## 二、核心概念學習

### 1. Base Template（母模板）
- 全站的「建築藍圖」：`<html>`、`<head>`、header、footer、必要的 `standard_header_includes` / `standard_footer_includes` 都只寫一次
- `isAvailableForNewContent: false` → 建頁面時選不到母模板本身，只能選子模板
- <!-- TODO: 用自己的話補一段「如果沒有母模板會怎樣」的體會 -->

### 2. `{% extends %}` / `{% block %}` 繼承機制
- 子模板第一行（註解後）就是 `{% extends "./base.html" %}`
- 母模板挖好 `{% block body %}` 的洞，子模板只填這個洞
- 改 header 從「改 5 個檔案」變成「改 1 個檔案」
- <!-- TODO: 補一個你實際遇到的例子（例如 home.html 從舊的 layouts/base.html 改接到新 base.html） -->

### 3. Global Partial（全域 Partial）
- `templateType: global_partial` + `isAvailableForNewContent: false` 缺一不可
- 與一般 partial 的差異：一般 partial 每頁內容獨立；global partial 是全站共用同一份（Single Source of Truth）
- 引用路徑要從「主題根目錄」算起：`yo-pets-clinic-theme/partials/global-header.html`
- <!-- TODO: 補驗收測試結果：改 header CTA 文字 → hs cms upload → Home 與 Services 的 Preview 同步更新（貼 before/after 截圖） -->

### 4. DND Area（拖放區域）
- `{% dnd_area %}` 是留給「內容編輯者」的可編輯區，非工程師也能在頁面編輯器拖拉模組
- 層級規則：`dnd_area → dnd_section → dnd_row / dnd_column → dnd_module`
- 編輯器顯示 "Let your creativity flow" 空區塊是正常的（代表區域正確、等待內容）

## 三、實作過程中的問題與解決

<!-- 保留真實遇到的，刪掉沒遇到的；也可以自己補 -->

| 問題 | 原因 | 解決方式 |
|------|------|---------|
| 舊架構的 header 沒有正確渲染 | 舊 `layouts/base.html` 引用的 `partials/header.html` 檔案根本不存在 | 改用新的 `base.html` + `global-header.html`，順便修復 |
| global partial 上傳失敗風險 | `isAvailableForNewContent: true` 會觸發「Global partials cannot be available for new content」 | 全域 partial 一律設 `false` |
| global_partial 路徑寫錯 | 寫成 `./partials/...`（相對檔案）不會被解析 | 改成從主題根目錄算起的路徑 |
| <!-- TODO: 補你自己遇到的其他問題 --> | | |

## 四、驗收結果

- [ ] 5 個頁面全部用正確模板建立，Preview 無渲染錯誤 <!-- TODO: 截圖 -->
- [ ] `base.html` 不出現在建頁模板選單 <!-- TODO: 截圖佐證 -->
- [ ] 修改 `global-header.html` → 重新上傳 → 多個頁面同步更新 <!-- TODO: 影片連結 -->

## 五、A5 作業學習重點（條列整理）

### 模板架構
- **Base Template（母模板）＝全站骨架**：`<html>`、`<head>`、header、footer 只寫一次，其他頁面繼承它，避免每頁複製同一份 HTML
- **`{% extends %}` + `{% block %}` 是繼承機制**：母模板挖洞（block），子模板填洞；改共用結構從「改 N 個檔案」變成「改 1 個檔案」
- **子模板的第一個非註解行必須是 `{% extends %}`**，否則繼承不生效
- **`isAvailableForNewContent` 控制模板選單**：母模板設 `false`（不能拿來直接建頁）、頁面模板設 `true`，讓編輯者只能選到「完整可用」的模板

### Global Partial（全域 Partial）
- **Global Partial ＝ Single Source of Truth**：header/footer 存一份、全站渲染，改一次所有頁面同步更新（本次驗收：改 CTA 文字 → 上傳 → Home 與 Services 同步變更）
- **檔頭註解決定身分**：`templateType: global_partial` 少寫 HubSpot 就不認得；global partial 必須 `isAvailableForNewContent: false`，設 `true` 會直接上傳失敗
- **一般 partial vs 全域 partial**：一般 partial（`{% include %}`）每頁內容各自獨立；全域 partial（`{% global_partial %}`）全站共用同一份內容
- **引用路徑從主題根目錄算起**（`yo-pets-clinic-theme/partials/...`），寫成 `./partials/...` 會解析失敗

### DND Area（拖放區域）
- **`{% dnd_area %}` 是留給內容編輯者的地盤**：工程師定義區域範圍，非工程師在頁面編輯器內拖拉模組、不會弄壞骨架
- **層級規則固定**：`dnd_area → dnd_section → dnd_row / dnd_column → dnd_module`，不能亂跳層
- **編輯器出現 "Let your creativity flow" 空區塊是正常現象**，代表 DND 區域正確掛載、等待內容

### 開發流程與工具
- **HubSpot CLI 部署流**：本機編輯 → `hs cms upload <src> <dest> --account=<id>` → Design Manager 生效；單檔上傳比整包快很多，適合迭代修改
- **上傳錯誤訊息會指出檔案與行號**，先讀錯誤訊息再猜原因
- **檔案位置就是分類**：模板放 `templates/`、partial 放 `partials/`，放錯資料夾 HubSpot 會分類錯誤
- **敏感資訊不進版控**：portal ID / form GUID 用佔位符（`__HS_PORTAL_ID__` 等）替換後才 push，真實值放在被 `.gitignore` 排除的本機檔案

### 可遷移的觀念
- **extends / block / partial 不是 HubSpot 專利**：Jinja、Django、Laravel Blade、WordPress 模板階層都是同一套思想，學一次到處適用
- **Developer 與 Content Editor 的分工邊界**：工程師管骨架與可編輯範圍，編輯者在安全範圍內自由發揮——這是現代 CMS 設計的核心精神
