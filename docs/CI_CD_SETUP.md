# CI/CD 自動發布設定指南

由於本倉庫（`Hong-Kong-Residential-Market-Research-beta`）不含 Android 原始碼，自動建置工作流程應放在你的 **Android 原始碼倉庫**，再自動把產出的 APK 發布到本倉庫的 **GitHub Releases** 並更新 `update.json`。

## 步驟

1. 將 [`docs/templates/release.yml`](./templates/release.yml) 複製到原始碼倉庫的 `.github/workflows/release.yml`。
2. 建立一個只授權本倉庫（`Hong-Kong-Residential-Market-Research-beta`）的 **Fine-grained Personal Access Token**：
   - Repository access: Only select repositories → `Hong-Kong-Residential-Market-Research-beta`
   - Permissions: **Contents: Read and write**
3. 在**原始碼倉庫**的 **Settings → Secrets and variables → Actions** 加入以下 Secrets：
   - `RELEASE_KEYSTORE_BASE64`（正式 keystore 經 `base64 -w0` 編碼）
   - `RELEASE_STORE_PASSWORD`
   - `RELEASE_KEY_ALIAS`
   - `RELEASE_KEY_PASSWORD`
   - `RELEASE_REPO_TOKEN`（上述 Fine-grained PAT）
4. 確認原始碼倉庫 `app/build.gradle.kts` 的 `signingConfigs.release` 有讀取 `KEYSTORE_PATH`、`KEYSTORE_PASSWORD`、`KEY_ALIAS`、`KEY_PASSWORD` 環境變數（詳見 [`RELEASE_BUILD_GUIDE.md`](./RELEASE_BUILD_GUIDE.md)）。
5. 發布新版本時，只需：
   - **方法 A**：在原始碼倉庫推上 tag（例如 `git tag v1.6 && git push origin v1.6`）；或
   - **方法 B**：在 GitHub Actions 頁面手動執行 **Build and Publish Beta APK**（`workflow_dispatch`），填入 `version_name`、`version_code` 同 `notes`。

## 流程效果

- 不再需要切分 base64 `apk-parts/`
- 不再需要臨時 `assemble-apk.yml` 與 `cleanup-parts.yml`
- `main` 分支不會再因重複 commit 17 MB APK 而膨脹
- 每次更新 `update.json` 後，本倉庫的 [`.github/workflows/validate-update-json.yml`](../.github/workflows/validate-update-json.yml) 會自動檢查 JSON 格式、HTTPS 連結、檔案大小及 SHA-256
