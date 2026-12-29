# App 內更新完整性校驗（SHA-256）

現有 `v1.5` 的 `hk.mark.ccllookup.update` 模組使用 `org.json.JSONObject` 解析 `update.json` 與 `OkHttpClient` 下載 APK，但尚未驗證下載檔案的 SHA-256 校驗碼。

## 1. `update.json` 欄位規格

保留所有既有必填欄位以兼容舊版 App，並新增校驗與資訊欄位：

```json
{
  "versionCode": 6,
  "versionName": "1.5",
  "apkUrl": "https://github.com/markchungchi/Hong-Kong-Residential-Market-Research-beta/releases/download/v1.5/ccl-rvd-lookup.apk",
  "sha256": "0f224f9a22bed0327c9bf0664121d3b2057552f6e5d1cbbc1aa2a1c510a76bdd",
  "sizeBytes": 17117325,
  "releaseUrl": "https://github.com/markchungchi/Hong-Kong-Residential-Market-Research-beta/releases/tag/v1.5",
  "notes": "樓市數據 1.5：……"
}
```

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `versionCode` | Integer | 必須大於現時已安裝版本方可覆蓋升級 |
| `versionName` | String | 顯示給用戶的版本字串 |
| `apkUrl` | String (HTTPS) | 帶版本號 tag 的 GitHub Releases asset 下載連結（避免快取舊檔） |
| `sha256` | String | 64 位小寫十六進位 SHA-256 雜湊值 |
| `sizeBytes` | Long | 預期 APK 檔案大小（bytes） |
| `releaseUrl` | String (HTTPS) | 對應 GitHub Release 頁面連結（可選） |
| `notes` | String | 更新說明 |

> **向後兼容性**：已安裝的 `v1.1`–`v1.5` 使用 `org.json.JSONObject`，會自動忽略新增的 `sha256`、`sizeBytes` 及 `releaseUrl` 欄位；同時 `OkHttpClient` 預設跟隨 HTTPS redirect，可直接下載 GitHub Releases asset。

---

## 2. Kotlin 實作參考

### 2.1 更新資料模型與 Parser

```kotlin
data class RemoteUpdate(
    val versionCode: Int,
    val versionName: String,
    val apkUrl: String,
    val notes: String,
    val sha256: String? = null,
    val sizeBytes: Long? = null,
    val releaseUrl: String? = null,
)

// 在 UpdateManifestParser 中：
val sha256 = json.optString("sha256").trim().lowercase().ifEmpty { null }
val sizeBytes = if (json.has("sizeBytes")) json.optLong("sizeBytes").takeIf { it > 0 } else null
val releaseUrl = json.optString("releaseUrl").trim().ifEmpty { null }
```

### 2.2 限制下載協定與網域（建議）

```kotlin
private val ALLOWED_HOSTS = setOf(
    "github.com",
    "release-assets.githubusercontent.com",
    "objects.githubusercontent.com",
    "raw.githubusercontent.com",
)

private fun validateApkUrl(url: HttpUrl) {
    require(url.scheme == "https") { "更新連結必須使用 HTTPS" }
    require(url.host in ALLOWED_HOSTS) { "不支援的下載來源：${url.host}" }
}
```

### 2.3 下載後串流計算並比對 SHA-256

在 `UpdateRepository` 下載 APK 寫入暫存檔後、呼叫安裝 `Intent` 前執行：

```kotlin
import java.io.File
import java.security.MessageDigest

private fun computeSha256(file: File): String {
    val digest = MessageDigest.getInstance("SHA-256")
    file.inputStream().buffered().use { input ->
        val buffer = ByteArray(DEFAULT_BUFFER_SIZE)
        while (true) {
            val read = input.read(buffer)
            if (read <= 0) break
            digest.update(buffer, 0, read)
        }
    }
    return digest.digest().joinToString("") { "%02x".format(it) }
}

private fun verifyDownloadedApk(file: File, update: RemoteUpdate) {
    update.sizeBytes?.let { expectedSize ->
        if (file.length() != expectedSize) {
            file.delete()
            error("下載檔案大小不符（預期 $expectedSize bytes，實際 ${file.length()} bytes）")
        }
    }

    val expectedHash = update.sha256
    if (!expectedHash.isNullOrBlank()) {
        val actualHash = computeSha256(file)
        if (!actualHash.equals(expectedHash, ignoreCase = true)) {
            file.delete()
            error("下載檔案校驗失敗（SHA-256 不符），請稍後重試")
        }
    }
}
```

> 當新版本全面帶上 `sha256` 後，建議將「缺乏 `sha256`」亦視為錯誤（fail-closed），進一步提升安全性。
