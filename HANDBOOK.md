# 📖 CaseFlow OS 員工操作與技術手冊 (Handbook)

歡迎來到 **CaseFlow OS**！本手冊統整系統架構、雲端資料庫規範、核心功能操作、部署協議、歷史開發里程碑與未來 Roadmap。

---

## 🌟 1. 系統定位與核心架構

**CaseFlow OS** 是一個以 **Supabase Cloud PostgreSQL** 為核心即時雲端資料庫，透過 **Supabase Client-side SDK (JavaScript)** 與 **GitHub Pages** 雙軌運作的事件驅動專案作業系統 (Event-Driven OS)。

### 🛠️ 技術規格
- **後端與資料庫**：Supabase Cloud PostgreSQL 雲端資料庫（7 大核心資料表：`roles`, `users`, `cases`, `tasks`, `comments`, `case_templates`, `template_tasks`）。
- **前端介面**：HTML5 + Vanilla JS + Tailwind CSS + `@supabase/supabase-js v2`，整合 FullCalendar v6（日曆）。
- **輔助後端服務**：Google Apps Script (GAS) Web App 負責自動化串接（如 Google Drive 資料夾建立、檔案處理）。
- **極速效能與 Realtime 架構**：
  - **資料層與歷史資料備份**：淘汰原本 GAS Web App 之 HTTP Table Lock 與寫入延遲，改採 **Supabase Client SDK 直接讀寫 PostgreSQL**，具備 ACID 特性與外鍵級聯刪除 (`ON DELETE CASCADE`)；原試算表歷史案件、待辦與留言已完整無損匯入。
  - **即時連線 (WebSocket Realtime)**：掛載 Supabase Realtime 頻道監聽 (`tasks`, `cases`, `comments`)，團隊成員異動資料時自動無感刷新全站視圖。
  - **主鍵序號自愈與容錯寫入 (`safeInsert`)**：內建 `safeInsert` 自動捕捉 `23505 duplicate key` 錯誤，0ms 動態以 `max(id) + 1` 恢復重試，確保留言與任務寫入 100% 成功。
  - **前端效能**：`Promise.all` 7 表併行載入 (`loadSupabaseData`)；`renderActiveViewOnly` 視圖懶加載與原地 DOM 變更 (In-place Mutation)，待辦勾選 0ms 立即響應。
- **行動優先與自適應字級架構 (Mobile-First UX)**：
  - **行動抽屜選單**：`<1024px` 預設隱藏側邊欄，透過頂欄 ☰ 漢堡按鈕與毛玻璃遮罩展開，切換分頁自動平滑收合。
  - **個人化字級調節器 (Font Scaler)**：動態控制根元素 `html.font-scale-*`（標準 16px / 舒適 18px / 大字 20px），透過 `localStorage` 跨裝置持久化記憶。
  - **44px 拇指友善觸控**：加大 Checkbox (`h-5 w-5`) 與按鈕熱區，輸入框防 iOS Safari 點擊自動拉近放大。
- **全平台 PWA 原生應用架構 (Progressive Web App)**：
  - **全螢幕獨立運行**：支援 Android 與 iOS 瀏覽器一鍵「安裝為獨立 App」至手機主畫面，無網址列干擾。
  - **智慧快取與 API 零延遲直通**：`sw.js` 預載 App Shell 靜態資源；Supabase REST、Realtime WebSocket 與 GAS 端點 100% 旁路直通，杜絕資料延遲或快取污染。
  - **自適應 Maskable 圖示**：內建 Android 80% 安全防護區圖示與 iOS 專屬 `apple-touch-icon`。
- **門禁與權限控管**：
  - **Email 白名單門禁**：以 `users.google_email` 為進站名單（`#login-modal`）。
  - **Super Master 穿透權限**：`Martin` (`id: 1` / `is_super_master: true`) 具全域穿透檢視權限與單向 PIN 碼鎖（`ADMIN_PASSCODE: 8888`）。
  - **動態 RBAC 權限體系**：由 `roles.can_create_case` 全域動態賦權，載入時由 `enrichUsersWithRoles` 動態注入使用者物件，涵蓋「新增案件」與「自由指派任務可見成員」雙重職能。
  - **案件操作安全解耦**：
    - `✏️ 編輯案件 / 批量人員指派`：開放 SuperMaster、案件建立者，以及具權限者（如 OP）。
    - `📦 封存案件 / 🔓 解除封存`：開放 SuperMaster、案件建立者，以及具權限者（如 OP）。
    - `🗑️ 永久刪除案件`：嚴格限定 SuperMaster 與案件原建立者。

---

## 🗄️ 2. Supabase Cloud PostgreSQL 資料庫架構 (7 大資料表)

👉 **Supabase Project URL**: `https://lzfiemnygaarzgvvonwt.supabase.co`  
👉 **Google Drive 母目錄 ID**: `1VH0znKP7xmG_UKF4BcqV6hb6c7c_BwMI`

| 資料表 | 作用 | 核心欄位結構 (Key Schema) |
| :--- | :--- | :--- |
| **`roles`** | 角色名稱與專案建立及成員指派權限定義 | `id`, `role_name`, `can_create_case` |
| **`users`** | 成員帳號、角色、顏色、語系與管理權限 | `id`, `username`, `role_id`, `avatar_color`, `language`, `google_email`, `is_super_master` |
| **`cases`** | 專案總表、Drive 掛載、出發基準日與封存 | `id`, `title`, `description`, `owner_id`, `drive_url`, `group_names`, `reference_date`, `is_archived` |
| **`tasks`** | 待辦項目、起訖死線、備註與可見人員 | `id`, `case_id`, `group_name`, `title`, `due_date`, `start_date`, `is_completed`, `notes`, `visible_user_ids` |
| **`comments`** | 任務即時討論留言串 | `id`, `task_id`, `user_id`, `content`, `created_at` |
| **`case_templates`** | SOP 專案範本、預置描述與行前 Briefing 選項 | `id`, `template_name`, `description`, `group_names`, `default_description`, `briefing_options` |
| **`template_tasks`** | 範本標準待辦、相對偏移天數與備註 | `id`, `template_id`, `group_name`, `title`, `start_day_offset`, `due_day_offset`, `notes` |

---

## 🖥️ 3. 核心功能與檢視模式

### 📊 A. 個人待辦儀表板 (Personal Dashboard - 預設首頁)
- **智慧排序與狀態燈號**：自動依 🔴 過期 ➡️ 🟡 48H內急件 ➡️ 🔵 進行中 排序；當日截止日精確解析至 23:59:59 消除過期誤判。
- **互動操作**：列表中 0ms 原地動畫勾選完成 (`dashboard-task-row` in-place mutation)、點擊案件名稱跳轉案件樹狀圖（帶閃爍高亮定位）、一鍵開啟討論抽屜。
- **案件出發狀態聯動**：任務列表直接連動顯示案件出發倒數徽章，直觀掌握行程出發急迫性。

### 📅 B. 日曆模式 (Calendar View)
- 支援死線狀態燈號（紅/黃/綠/藍）與「組別色彩優先 / 雙色混合 / 死線優先」3 種配色切換。

### 📋 C. 案件樹狀模式 (Case Tree View)
- **卡片管理**：標題採用自適應字級，預設收合帶有 `openCaseIds` 記憶；支援專案「📦 封存 / 🔓 解封」（封存案件可透過切換開關顯示）。
- **案件出發日自愈與倒數精確歸零**：自動從出發日或團號編碼提取日期並升序排列，直顯出發日大字徽章；以本地午夜 00:00:00 統一基準精算天數差，嚴謹區隔「⏱️ 倒數 X 天」、「🚀 今日出發！」與「✈️ 已出發 X 天」（案件卡片、任務抽屜與儀表板全域同步聯動），徹底杜絕跨週末工作天誤判。
- **任務群組保底與即時新增**：無預設群組時自愈為「一般待辦」容器；案件底部內建「➕ 新增任務群組」即時展開式輸入工具，支援 `Enter` 快捷送出。
- **快速待辦建立**：標題與截止日支援按下 `Enter` 立即建立；OP 可自由指派「🔒 可見成員」。
- **批次人員權限**：編輯案件內建「➕ 批量加入」、「🔄 覆蓋重設」、「⏸️ 不變更」3 種模式一鍵套用至所有待辦。
- **討論抽屜與時程推算機**：任務抽屜直顯留言討論串，內建雙向時程偏移計算機（行前倒算/團後順推 + 臺灣國定假日/補班工作天計算引擎 + 一鍵套用）。
- **Google Drive 階層自動歸檔與直連導航**：新建案件自動依出發日於母目錄歸納進 `[年份]年` ➔ `[月份]月`（無日期則歸入 `未定出發日`）並建置 4 大子目錄（`TKT`/`LOCAL`/`PP`/`INS`），具「前端傳參 ➔ Supabase 自查 ➔ 案名日期擷取」三層備援；案件卡片「📂 雲端資料夾」與任務抽屜捷徑皆可直接開啟。

### 📱 D. PWA 原生應用模式 (Mobile Standalone App)
- **獨立全螢幕視窗**：安裝後點擊桌面圖示直接以全螢幕啟動，完全隱藏瀏覽器網址列與選單，極致提升操作專注度與視覺空間。
- **雙平台安裝導引**：
  - **Android / Chromium**：主動捕捉 `beforeinstallprompt` 事件，頁面底部滑出安裝橫幅，點擊「立即安裝」一秒呼叫系統安裝對話框。
  - **iOS Safari**：自動辨識 iPhone / iPad 瀏覽環境，彈出清晰的三步驟圖解指示（分享按鈕 ⎋ ➡️「加入主畫面 ➕」➡️ 右上角「新增」）。
  - **側邊欄快捷入口**：選單內建「📱 安裝手機 App」按鈕；使用者進入獨立 App 模式後自動靜默隱藏所有安裝提示。
- **桌面快捷操作 (App Shortcuts)**：長按手機桌面圖示可直接捷徑進入「📊 個人儀表板」、「📅 日曆模式」或「📋 案件樹狀」。

---

## ⚙️ 4. 部署方式與自動化協議

### 🚀 部署架構
1. **前端與靜態資源**：託管於 **GitHub Pages**，包含 PWA 核心資產（`manifest.json`, `sw.js`, `icons/`），透過 `@supabase/supabase-js` 直接與 Supabase Cloud 連線。
2. **後端自動化**：託管於 **Google Apps Script**（Web App 發布），處理 Google Drive 自動化建檔與目錄建立。
3. **雲端隔離協議 (.claspignore)**：配置白名單隔離規則，確保僅有 GAS 相關程式碼 (`Code.js`, `index.html`, `appsscript.json`) 推送至雲端，防止瀏覽器專用資產 (`sw.js`, `manifest.json`, `icons/`) 污染 GAS 專案。

### 🤝 AI 自動化部署協議
- 程式碼修改完成後，依序執行：
  1. `clasp push` 與 `clasp deploy`（若涉及後端 GAS 自動化）
  2. `git add .`
  3. `git commit -m "..."`
  4. `git push origin main`（觸發 GitHub Pages 自動部署）

---

## 🛠️ 5. 開發歷程與里程碑 (Milestones Log)

| 階段與日期 | 里程碑核心成果 | 版本 |
| :--- | :--- | :--- |
| **Phase 1~6** (2026-08) | 建立專案基礎設施、ORM 模型、多語系 (zh-TW / vi-VN)、臺灣工作天計算、個人儀表板、Email 門禁與 SuperMaster PIN 鎖。 | `v0.1` ~ `v0.6` |
| **Phase 7~11** (2026-09-01~03) | 案件批量權限持久化、討論留言 0ms 樂觀連動、雙向時程偏移計算機、待辦勾選 0ms 原地 DOM 更新、卸載甘特圖回歸輕量核心。 | `@46` ~ `@53` |
| **Phase 12~13** (2026-09-03) | 📱 手機響應式抽屜選單 (Drawer) + 漢堡按鈕；🔠 個人化字級調節器 (標準/舒適/大字) 與 44px 拇指友善觸控熱區。 | `@54` ~ `@57` |
| **Phase 14** (2026-09-27) | ⚡ 全面遷移至 Supabase PostgreSQL 雲端資料庫，無損匯入歷史資料，掛載 WebSocket Realtime 跨裝置靜默刷新。 | `v3.0` |
| **Phase 15** (2026-09-29) | 🛠️ PostgreSQL 序號自愈與 `safeInsert` 衝突容錯、群組「一般待辦」保底容器、即時「➕ 新增任務群組」與 `Enter` 快捷流。 | `v3.1` |
| **Phase 16** (2026-10-22) | 🛡️ 動態職位注入 (`enrichUsersWithRoles`)，全面落實 OP「新增案件」、「卡片編輯與批量指派」、「待辦可見人員指派」完整權限。 | `v3.2` |
| **Phase 17** (2026-11-10) | 📦 案件封存與解封權限重構：解耦「封存/解封」與「刪除」權限，正式開放 OP 執行案件封存/解封 (`canArchive`)，並加入防禦性權限檢查。 | `v3.3` |
| **Phase 18** (2026-11-10) | 📁 Google Drive 自動化目錄建置：發起新案件自動於 Drive 母目錄建立案件同名資料夾與 4 大子目錄 (`TKT`/`LOCAL`/`PP`/`INS`)，並自動回填 Supabase `drive_url`。 | `v3.4` |
| **Phase 19** (2026-11-10) | 🔐 GAS OAuth 授權鏈修復與雲端自動化實測驗證：補齊 `appsscript.json` 之 `oauthScopes`（Drive 完整讀寫與 External Request），新增 `testOrAuthorizeDrive` 診斷工具，修復 `DriveApp` 與 `UrlFetchApp` 權限阻擋，完成端點實測並為歷史案件 (Case #36) 補建資料夾。 | `v3.4.1` |
| **Phase 20** (2026-11-10) | 🧹 UI 調校與 2027 全量案件 Drive 目錄批次補建：將右下角 Debugger 面板預設隱藏並支援 `Ctrl+Shift+D` 快捷切換；批次為 2027 年 1 月 1 日起出發之全數 9 筆案件於 Google Drive 自動建立「日期_案件名」專屬資料夾與 4 大子目錄 (`TKT`/`LOCAL`/`PP`/`INS`) 並回寫 Supabase。 | `v3.4.2` |
| **Phase 21** (2026-11-18) | 📱 完整 PWA (Progressive Web App) 支援：導入標準 `manifest.json`、多尺寸與 Maskable App 圖示、Service Worker (`sw.js`) 離線外殼快取（智慧直通 Supabase 與 GAS API）、Android/Chromium 原生安裝提示、iOS Safari「加入主畫面」圖解指引 Modal、側邊欄一鍵安裝捷徑。 | `v3.5.0` |
| **Phase 22** (2026-11-30) | ⏱️ 案件出發日倒數計算偏差修正：統一採用本地午夜時間基準 (`00:00:00`) 計算 `diffDays`，徹底消除跨週末或工作天計算導致昨日出發誤判為「今日出發」問題；精準區隔 `倒數 X 天`、`今日出發！` 與 `✈️ 已出發 X 天`，並於案件樹狀、任務抽屜、儀表板全域一致化顯示；PWA 快取版本升級至 `caseflow-v3.5.1`。 | `v3.5.1` |
| **Phase 23** (2026-12-02) | 🗂️ 雲端案件資料夾依年份／月份自動階層歸檔與三層防呆識別：GAS 新增 `getOrCreateSubFolder` 與 `extractYearMonthFromText`，將新建案件自動歸納至 `[年份]年` ➔ `[月份]月` ➔ `案件資料夾` ➔ `TKT/LOCAL/PP/INS`（無日期則歸入 `未定出發日`）；導入「前端傳參 ➔ Supabase 資料庫自查 ➔ 案名日期擷取」三層備援機制；新增案件視窗無套用範本時亦常駐顯示出發日欄位；GAS 線上端點更新至 `@68`，PWA 快取升級至 `caseflow-v3.5.3`。 | `v3.5.3` |

---

## 🔮 6. 未來展望與待辦事項 (Future Roadmap)

1. **📊 高級統計與專案報告匯出**：一鍵匯出專案進度報告（PDF / Excel）與逾期任務統計。
2. **📎 任務抽屜直傳檔案至 4 大子目錄**：支援於抽屜中直接上傳圖片/PDF 至該案件的 `TKT`、`LOCAL`、`PP`、`INS` 子目錄。
3. **📧 即時 Google Workspace 通訊通知**：討論串 `@同事` 時自動觸發 Gmail 郵件或 Google Chat 推播提醒。
4. **🔗 任務相依性關聯 (Task Dependencies)**：支援前置任務連鎖關聯與延期警告提示。

---

## 🎯 7. 當前開發基準點 (Current Benchmark Milestone)

> 本區塊作為後續功能擴充與 AI 協同開發的最新穩定起點。

* **目前系統版本**：`v3.5.3`
* **資料庫環境**：Supabase Cloud PostgreSQL (`https://lzfiemnygaarzgvvonwt.supabase.co`)
* **Google Apps Script 部署**：`@68` (`AKfycbz_YCRl9tS92Y7tR1GTaVOTMEV7pDmQv3mIN7MiAYwGGDli664-lcx5mg3JonyNRjexIg`)
* **Google Drive 生產母目錄 ID**：`1VH0znKP7xmG_UKF4BcqV6hb6c7c_BwMI`
* **OAuth 授權規格 (appsscript.json)**：
  - `https://www.googleapis.com/auth/spreadsheets`
  - `https://www.googleapis.com/auth/drive` (完整讀寫與目錄建立)
  - `https://www.googleapis.com/auth/script.external_request` (Supabase REST API 回寫)
* **功能驗證狀態**：
  1. ✅ **PWA 原生獨立 App 支援**：通過完整 PWA 標準規範（Web App Manifest + Service Worker + App Icons + Maskable），使用者在 Android Chrome、Edge、iOS Safari 等手機瀏覽器可一鍵「安裝為獨立 App」到手機主畫面。
  2. ✅ **智慧快取與直通策略**：`sw.js` 預先快取 App Shell 與 CDN 套件，靜態資源採 Stale-While-Revalidate；Supabase REST / Realtime WebSocket 與 GAS 端點 100% 直通網路，確保資料庫異動 0ms 即時連動不延遲。
  3. ✅ **iOS / Android 友善引導**：提供原生安裝提示攔截、側邊欄專屬「📱 安裝手機 App」按鈕、以及針對 iOS Safari 的三步驟視覺引導 Modal。
  4. ✅ **Google Drive 年／月階層自動建檔與回寫**：建立案件即自動依出發日歸納至母目錄下 `[年份]年` ➔ `[月份]月`（無日期則歸入 `未定出發日`），並建立案件資料夾與 4 大標準子目錄（`TKT`、`LOCAL`、`PP`、`INS`）；具三層日期備援（前端傳參 ➔ Supabase 自查 ➔ 案名擷取），並自動回填 Supabase `drive_url`。
  5. ✅ **歷史/未來案件全數掛載**：2027 年出發之 9 筆案件（Case #35, #36, #6, #31, #4, #14, #34, #32, #30）已全數補建資料夾與 4 大子目錄，雲端目錄連結 100% 寫入資料庫。
  6. ✅ **專案導航直連**：案件卡片「`📂 雲端資料夾`」與任務抽屜「`📂 案件雲端資料夾`」快捷鍵均正常在新分頁開啟該案件目錄。
  7. ✅ **安全防護機制**：刪除專案時僅刪除資料庫案件與關聯項目，Google Drive 上實體資料夾與檔案安全留存不誤刪。
  8. ✅ **介面乾淨度優化**：`CaseFlow OS Debugger` 預設隱藏，保留 `Ctrl+Shift+D` 快捷調出機制，日常使用介面維持清爽。
  9. ✅ **完整 RBAC 權限鏈**：OP（如 Josie, Ning, Apple）具備新增案件、編輯案件、批量指派成員、指定可見人員與「📦 封存 / 🔓 解封」完整權限；高風險「🗑️ 永久刪除案件」限定 SuperMaster 與建立者。
  10. ✅ **基礎架構穩定性**：`safeInsert` 主鍵衝突自動自愈、視圖懶加載 (Lazy Evaluation)、原地 DOM 更新 (In-place Mutation)、3 段個人化字級調節器穩定運作。
  11. ✅ **出發日倒數午夜歸零與全域同步**：本地午夜 00:00:00 統一基準精算天數差，嚴謹區隔「⏱️ 倒數 X 天」、「🚀 今日出發！」與「✈️ 已出發 X 天」，並同步於案件卡片、任務抽屜與個人儀表板呈現，杜絕跨週末誤判。
