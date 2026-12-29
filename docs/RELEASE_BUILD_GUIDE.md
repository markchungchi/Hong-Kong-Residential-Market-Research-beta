# Release Build、瘦身與歷史清理指南

本文件整理了檢視 `v1.5` APK（`ccl-rvd-lookup-debug.apk`）後發現的可優化項目，供 Android 原始碼倉庫遷移至正式 Release 流程時參考。

## 1. 目前 Debug APK 的實測數據（v1.5）

- `AndroidManifest.xml`：`debuggable="true"`，並包含以下多餘的 `exported="true"` 元件：
  - `androidx.compose.ui.tooling.PreviewActivity`
  - `androidx.activity.ComponentActivity`（來自 `ui-test-manifest`）
- 簽署證書：標準 `CN=Android Debug, O=Android, C=US`（SHA-256 指紋 `A5:EF:05:9A:DE:8E:9A:E1:99:E8:00:DB:B2:6C:A8:0A:CE:DA:72:03:6D:A0:27:08:4D:94:27:12:02:49:DF:F4`）
- 體積結構（未開 R8）：總解壓 **55.04 MB**、壓縮 **16.27 MB**（檔案 17.12 MB）
  - `classes.dex`：壓縮 11.11 MB（原始 **42.64 MB**），單是 `androidx/compose/material/icons/` 就有 **22,813 個** class refs
  - `classes8.dex`：壓縮 4.42 MB（原始 **11.30 MB**），含 381 個 `ui/tooling` class refs
  - App 本身程式碼（`classes2`–`classes7.dex`）：合計僅約 **0.57 MB** 原始大小

---

## 2. 建立正式 Release Keystore

在本地安全位置產生並加密備份（**切勿 commit 入任何 Git 倉庫**）：

```bash
keytool -genkeypair -v \
  -keystore ccl-rvd-release.jks \
  -alias ccl-rvd \
  -keyalg RSA \
  -keysize 4096 \
  -validity 10000
```

如使用 GitHub Actions 建置，把 keystore 轉成 Base64 存入 private 原始碼倉庫的 **Settings → Secrets and variables → Actions**：

```bash
base64 -w0 ccl-rvd-release.jks
```

建議 Secrets 名稱：
- `RELEASE_KEYSTORE_BASE64`
- `RELEASE_STORE_PASSWORD`
- `RELEASE_KEY_ALIAS`
- `RELEASE_KEY_PASSWORD`

> **升級過渡提醒**：由於現有 Beta 用戶安裝的是 Debug Key 簽署的版本，第一次切換到正式 Release Key 時，Android 系統會阻止直接覆蓋升級。請在最後一個公告或 Release Notes 提示用戶：**先卸載舊版，再安裝正式簽署新版**（之後所有版本只要沿用同一個 keystore 即可無縫升級）。

---

## 3. Gradle 設定（`app/build.gradle.kts`）

### 3.1 啟用 Release 簽署、R8 混淆及資源瘦身

```kotlin
android {
    signingConfigs {
        create("release") {
            val keystorePath = System.getenv("KEYSTORE_PATH")
            if (!keystorePath.isNullOrBlank()) {
                storeFile = file(keystorePath)
                storePassword = System.getenv("KEYSTORE_PASSWORD")
                keyAlias = System.getenv("KEY_ALIAS")
                keyPassword = System.getenv("KEY_PASSWORD")
            }
        }
    }

    buildTypes {
        release {
            isDebuggable = false
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

### 3.2 將 Debug 工具依賴改為 `debugImplementation`

避免將 `PreviewActivity`、`ui-tooling` 及 `ui-test-manifest` 打包進正式 APK：

```kotlin
dependencies {
    implementation("androidx.compose.ui:ui-tooling-preview")
    debugImplementation("androidx.compose.ui:ui-tooling")
    debugImplementation("androidx.compose.ui:ui-test-manifest")
}
```

### 3.3 瘦身 Material Icons

目前 APK 包含完整 `material-icons-extended`。二選一即可大幅縮小體積：
1. **推薦**：保留 R8 (`isMinifyEnabled = true`)，未使用的 icon class 會在 release build 自動被裁走；或者
2. 移除 `material-icons-extended`，改為只引入實際用到的 Material Symbols / Vector Drawables（連 debug build 都會快得多、小得多）。

---

## 4. `proguard-rules.pro` 基礎參考

由於專案主要使用 OkHttp 與 `org.json.JSONObject`（不依賴反射解析 JSON data class），基本規則非常精簡：

```proguard
# OkHttp（多數新版已自帶 consumer rules）
-dontwarn okhttp3.**
-dontwarn okio.**

# 保留 stack trace 行號方便除錯 crash
-keepattributes SourceFile,LineNumberTable
-renamesourcefileattribute SourceFile
```

建議在每次開啟 R8 後實機測試以下流程：
1. 中原指數 CCL 查詢、下拉選單與圖表掃動
2. 差估署 RVD 查詢、期間篩選與圖表掃動
3. CSV 匯出（如重新啟用）與 `FileProvider` 分享
4. 檢查更新、下載 APK 及觸發安裝

---

## 5. 確認產出 APK 品質

發布前可用 Android Build Tools 檢查（確認 `debuggable` 已移除、無多餘 exported activity、已簽署 v2/v3）：

```bash
apksigner verify --verbose --print-certs app-release.apk
aapt2 dump badging app-release.apk | head -n 20
aapt2 dump xmltree app-release.apk --file AndroidManifest.xml | grep -E "debuggable|exported"
```

---

## 6. 選配：清理本發布庫的舊 Git 歷史體積

因過往 4 次發布曾透過 base64 `apk-parts/` 提交入 `main`，目前倉庫約 **43.9 MB**。確認所有用戶都已經轉用 **GitHub Releases**（`update.json` 不再依賴根目錄的 `ccl-rvd-lookup-debug.apk`）後，可選擇在確認備份完成的情況下重建乾淨歷史（會改寫 commit SHA，執行前請審慎評估）：

```bash
# 例：移除舊的 apk-parts 與歷史 apk blob（需先安裝 git-filter-repo）
git filter-repo --path apk-parts --path ccl-rvd-lookup-debug.apk --invert-paths
git push --force-with-lease origin main
```

（若不想 force push 舊倉庫，亦可直接停止 commit APK 入 `main` 即可；後續體積不會再膨脹。）
