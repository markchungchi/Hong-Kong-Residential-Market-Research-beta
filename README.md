# 樓市數據（Hong Kong Residential Market Research）Beta

整合**中原城市領先指數（CCL）**、**差餉物業估價署（RVD）**與**屋宇署資料月報（BD 表 5.3 / 表 5.6）**的 Android 應用程式（`hk.mark.ccllookup`）Beta 發布庫。

> 本倉庫僅用作分發安裝檔（APK）、更新清單（`update.json`）及發布流程文件，不包含應用程式原始碼。

---

## 最新版本資訊

| 項目 | 數值 |
| --- | --- |
| 版本 | `v1.6`（`versionCode: 7`） |
| 套件名稱 | `hk.mark.ccllookup` |
| 最低系統要求 | Android 8.0（API 26）或以上 |
| 目標 SDK | Android 15（API 35） |
| APK 檔案 | `ccl-rvd-lookup.apk`（經 GitHub Releases 下載） |
| 檔案大小 | `1,375,072` bytes（約 **1.3 MiB**，較 v1.5 縮減超過 92%） |
| SHA-256 | `1f070175bedc3255ad559bd3a08d3eac568fadb0d85ddd6a767b0d2f94b7a559` |
| 簽署證書 SHA-256 | `61ca45408710b9a58ce9d6462083c55d4c40f07c4a8b986b6e5dc585effce06d` |

## 下載與安裝

1. 前往 **[GitHub Releases（最新版本）](https://github.com/markchungchi/Hong-Kong-Residential-Market-Research-beta/releases/latest)** 下載 `ccl-rvd-lookup.apk`。
2. **⚠️ 由 v1.5 或更早版本升級請注意（僅此一次）**：`v1.6` 改用正式 **Release Keystore** 簽署（並開啟 R8 瘦身），請先**卸載舊版 App 一次**再安裝 `v1.6`。之後所有版本只要沿用同一條 Release Keystore 即可無縫覆蓋升級。
3. 之後可透過 App 內建「更新」分頁（預設已填好 [`update.json`](https://raw.githubusercontent.com/markchungchi/Hong-Kong-Residential-Market-Research-beta/main/update.json)）檢查新版本，並自動進行 SHA-256 校驗。

### 校驗下載檔案（SHA-256）

```bash
# Linux
sha256sum ccl-rvd-lookup.apk

# macOS
shasum -a 256 ccl-rvd-lookup.apk
```

預期輸出應包含：

```text
1f070175bedc3255ad559bd3a08d3eac568fadb0d85ddd6a767b0d2f94b7a559
```

---

## 主要功能

- **中原城市領先指數（CCL）**：動態指數類別下拉選單、期間切換、統計摘要、可掃動折線圖、本機快取
- **差餉物業估價署（RVD）**：6 大系列下拉（1.1–1.4、5.1、5.2）、按月／按季／按年、單位類別附實用面積說明、預設近 3 年、可掃動折線圖
- **屋宇署資料月報（BD）**（`v1.6` 新增）：
  - **表 5.3**：已獲審批圖則的新建樓宇（`BDMD53`）
  - **表 5.6**：已獲發佔用許可證的新落成樓宇（`BDMD56`）
  - 期間預設顯示**近 1 個月**（以資料集最新可用月份為基準），並可切換**近 3 個月 / 近 6 個月 / 近 1 年 / 自訂範圍**
  - 摘要統計卡（項目數、總座數、住宅/非住宅 GFA；表 5.6 額外顯示住宅單位總數與車位數）、地區篩選、關鍵字搜尋、展開詳情及「喺地圖開啟」
- **App 內更新**：HTTPS 網域白名單、下載進度條、`sizeBytes` 與 SHA-256 校驗

## 資料來源

- 中原城市領先指數 API：`https://hk.centanet.com/CCI/api`
- 差餉物業估價署開放數據：`https://www.rvd.gov.hk/datagovhk/`
- 屋宇署資料月報（CSDI WFS CSV）：
  - 表 5.3：`https://data.gov.hk/tc-data/dataset/hk-bd-opendata-monthly-digests/resource/c90121de-f874-4288-a16d-27e2aea15e10`
  - 表 5.6：`https://data.gov.hk/tc-data/dataset/hk-bd-opendata-monthly-digests/resource/7662368e-a010-4c8c-a779-327703cc2104`

---

## 版本更新紀錄

- **v1.6（`versionCode: 7`）**：新增屋宇署資料月報（表 5.3 圖則審批、表 5.6 佔用許可證），預設近 1 個月並支援近 3/6 個月、1 年及自訂範圍；重建乾淨原始碼並轉用正式 Release 簽署＋R8 瘦身（17.1 MB → 1.38 MB）；App 內更新加入 SHA-256 校驗。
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

- 本應用程式為非官方個人研究工具，與中原地產或香港特別行政區政府差餉物業估價署、屋宇署並無關聯。
- 數據內容及更新時間以相關官方來源公布為準，本應用程式不構成任何投資或置業建議。
- 本倉庫未附帶開源授權條款（未公開原始碼），未經許可請勿再分發或作商業用途。
