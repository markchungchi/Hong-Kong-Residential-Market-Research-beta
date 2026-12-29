# 樓市數據（Hong Kong Residential Market Research）Beta

整合**中原城市領先指數（CCL）**與**差餉物業估價署（RVD）**住宅物業數據的 Android 應用程式（`hk.mark.ccllookup`）Beta 發布庫。

> 本倉庫僅用作分發安裝檔（APK）、更新清單（`update.json`）及發布流程文件，不包含應用程式原始碼。

---

## 最新版本資訊

| 項目 | 數值 |
| --- | --- |
| 版本 | `v1.5`（`versionCode: 6`） |
| 套件名稱 | `hk.mark.ccllookup` |
| 最低系統要求 | Android 8.0（API 26）或以上 |
| 目標 SDK | Android 15（API 35） |
| APK 檔案 | `ccl-rvd-lookup-v1.5.apk`（建議經 GitHub Releases 下載） |
| 檔案大小 | `17,117,325` bytes（約 16.3 MiB） |
| SHA-256 | `0f224f9a22bed0327c9bf0664121d3b2057552f6e5d1cbbc1aa2a1c510a76bdd` |

## 下載與安裝

1. 前往 **[GitHub Releases（最新版本）](https://github.com/markchungchi/Hong-Kong-Residential-Market-Research-beta/releases/latest)** 下載 `ccl-rvd-lookup-v1.5.apk`。
   > **舊連結過渡說明**：根目錄原有的 `ccl-rvd-lookup-debug.apk` 僅為兼容舊版連結而暫時保留；未來所有新版本將統一透過 GitHub Releases 分發，不再直接 commit APK 或 base64 碎片入 `main`。
2. 在 Android 手機開啟該 APK，按系統提示允許「安裝未知來源應用程式」並完成安裝。
3. 之後可透過 App 內建的更新功能讀取 [`update.json`](./update.json) 檢查新版本。

> **重要提醒（簽署證書過渡）**：目前 `v1.5` 仍為 Beta 階段的 Debug 簽署 APK（`CN=Android Debug`）。未來轉用正式 Release 簽署證書時，現有用戶須**卸載舊版一次**再安裝新版。詳見 [`docs/RELEASE_BUILD_GUIDE.md`](./docs/RELEASE_BUILD_GUIDE.md)。

### 校驗下載檔案（SHA-256）

下載後建議核對校驗碼以確保檔案完整：

```bash
# Linux
sha256sum ccl-rvd-lookup-v1.5.apk

# macOS
shasum -a 256 ccl-rvd-lookup-v1.5.apk
```

預期輸出應包含：

```text
0f224f9a22bed0327c9bf0664121d3b2057552f6e5d1cbbc1aa2a1c510a76bdd
```

---

## 主要功能

- 查詢**中原城市領先指數（CCL）**及相關分類指數
- 查詢**差餉物業估價署（RVD）**私人住宅物業統計數據
- 透過下拉選單選擇指數或統計系列，並提供「期間」篩選（差估署預設顯示近 3 年）
- 圖表支援手指掃動查看個別時間點的日期與數值
- 住宅類別附有實用面積說明
- 內建版本檢查與 APK 下載更新流程（HTTPS）

## 資料來源

- 中原城市領先指數 API：`https://hk.centanet.com/CCI/api`
- 差餉物業估價署開放數據：`https://www.rvd.gov.hk/datagovhk/`

---

## 版本更新紀錄

- **v1.5（`versionCode: 6`）**：差估署期間預設顯示近 3 年。
- **v1.4（已併入 v1.5）**：分享 CSV 按鈕暫時隱藏但保留功能；中原指數及差估署系列改用下拉選單；差估署「範圍」改為與中原一致的「期間」；住宅類別加上實用面積說明。
- **v1.3（`versionCode: 4`）**：差估署「選擇系列」可直接點擊系列名稱。
- **v1.2（`versionCode: 3`）**：差估署圖表顯示數據期間，支援掃動查看日期及數值。
- **v1.1（`versionCode: 2`）**：整合中原指數與差估署數據。

---

## 維護與優化文件

- [`docs/RELEASE_BUILD_GUIDE.md`](./docs/RELEASE_BUILD_GUIDE.md) — 正式 Release 簽署、R8 瘦身、移除 Debug 依賴及清理 Git 歷史指南
- [`docs/UPDATE_INTEGRITY.md`](./docs/UPDATE_INTEGRITY.md) — `update.json` 新欄位規格及 App 內 SHA-256 校驗實作範例
- [`docs/CI_CD_SETUP.md`](./docs/CI_CD_SETUP.md) & [`docs/templates/release.yml`](./docs/templates/release.yml) — 原始碼倉庫自動建置、發布 GitHub Release 及更新 `update.json` 的 GitHub Actions 範本
- [`.github/workflows/validate-update-json.yml`](./.github/workflows/validate-update-json.yml) — 自動驗證 `update.json` 格式、下載連結及 SHA-256 的工作流程

## 版權及免責聲明

- 本應用程式為非官方個人研究工具，與中原地產或香港特別行政區政府差餉物業估價署並無關聯。
- 數據內容及更新時間以相關官方來源公布為準，本應用程式不構成任何投資或置業建議。
- 本倉庫未附帶開源授權條款（未公開原始碼），未經許可請勿再分發或作商業用途。
