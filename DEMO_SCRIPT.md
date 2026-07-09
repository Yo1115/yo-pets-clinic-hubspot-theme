# Yo Pets Clinic — Demo 腳本（精簡版）

> 6 段，每段對應驗收標準。開錄前確認：要展示的頁面都已 Publish、global 內容已「發布全域內容」。
> （畫面）= 操作，`口白` = 台詞，✅ = 對應驗收標準。

驗收標準對照：
- **A. Theme 可在 HubSpot 中使用** → 段 1、2
- **B. Modules 可重用且可編輯** → 段 3
- **C. Editor experience 完整** → 段 1–4
- **D. Global content 與 multilingual 正確** → 段 5

---

## 1. Page Creation

（畫面）後台 → Website Pages → Create → 進入編輯器。

口白：
> 「從我的主題建立一個新頁面，直接進入編輯器。」

✅ A（主題能實際建頁）

---

## 2. Template Application

（畫面）建頁時的模板選單：指出主題的 **Website page** 與 **Landing page** 兩個模板、各在正確分類；選定後頁面套用該模板，並秀出 **DND 拖放區**可編排。

口白：
> 「我有 website page 和 landing page 兩種模板，分類正確。套用後頁面是拖放版面，可以自由排模組。」

✅ A、C（模板可套用、編輯器版面完整）

---

## 3. Module Usage

（畫面）在頁面拖入一個自訂模組 → 在 Content 分頁**編輯欄位**、對 Repeater 模組（醫師團隊卡）**+ Add / 排序** → 切 Style 分頁改一個設定即時生效。順帶指出同一模組可重複使用。

口白：
> 「模組可以重複拉進頁面、內容都可編輯。這個是 Repeater，可新增和排序項目；Style 分頁的設定改了會即時反映。」

✅ B、C（模組可重用可編輯、編輯體驗完整）

---

## 4. Theme Editor Configuration

（畫面）後台 → 主題 → Edit theme settings → 改**主色** → 秀出 header／按鈕等**多處同時變色** → Publish。

口白：
> 「主題設定改一個主色，全站多個地方同時變色，是全站生效的設定。」

✅ C（編輯器設定完整且生效）

---

## 5. Multilingual Switching

（畫面）前台開一個**內頁**（服務頁或醫療團隊頁，不要用首頁）→ 用右上語言切換器切 **English** → 網址正確跳到**這一頁的英文版**（`/en/...`）、整頁變英文（含 header/footer）→ 再切回中文。

口白：
> 「這是全站共用的 header 和 footer。在內頁切換語言，網址正確跳到這一頁的英文版本、不是跳首頁，整站內容都跟著切，可以來回切。」

✅ D（global content + 多語系正確）

---

## 6. QA and Validation

（畫面）快速驗證三點：
1. 檢視原始碼：中文頁 `<html lang="zh-tw">`、英文頁 `<html lang="en">`。
2. 捲一次頁面，確認**沒有中英夾雜**（特別看 hero 輪播）。
3. nav 連結、預約表單各點/送一次，確認能動。

口白：
> 「驗證：html lang 正確、頁面沒有中英夾雜、連結和表單都正常。以上就是完整功能。」

✅ A–D（整體可用性驗證）

---

### 交付物（影片外）
- 三張截圖：語言切換器展開、zh-TW 頁面、模組雙語欄位
- README ✅
