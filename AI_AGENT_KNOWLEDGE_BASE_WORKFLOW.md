# AI Agent 影片知識庫建置流程

本文件供其他 Agent 執行。目標是從指定 YouTube 頻道篩選 AI Agent 相關影片、建立純網址清單、下載字幕，並將每支影片整理成一份可匯入知識庫的 Markdown 檔。

## 最終產出

1. `影片清單.md`：每行一個 YouTube 網址，不要標題、編號或說明文字。
2. `字幕資料夾/`：每支影片各一份 `<影片ID>.md` 字幕檔。
3. 字幕檔只保留文字內容，移除 VTT 時間碼、標籤與相鄰重複句。

## 先決條件

- Windows PowerShell。
- 已安裝最新版 `yt-dlp`。
- 網路可存取 YouTube。
- 對目標資料夾具有寫入權限。

### 安裝 yt-dlp（Windows）

若 `yt-dlp --version` 無法執行，以下方式會下載官方 Windows 執行檔、安裝到使用者資料夾並加入使用者 PATH：

```powershell
$installDir = Join-Path $env:LOCALAPPDATA 'Programs\yt-dlp'
New-Item -ItemType Directory -Force -Path $installDir | Out-Null
$exe = Join-Path $installDir 'yt-dlp.exe'
Invoke-WebRequest -Uri 'https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe' -OutFile $exe
$userPath = [Environment]::GetEnvironmentVariable('Path','User')
if (($userPath -split ';') -notcontains $installDir) {
  [Environment]::SetEnvironmentVariable('Path', (($userPath.TrimEnd(';') + ';' + $installDir).Trim(';')), 'User')
}
& $exe --version
```

重新開啟 PowerShell 後，可用 `yt-dlp --version` 驗證。

## 步驟 1：取得頻道全部影片並篩選

以頻道的 `/videos` 網址做平面清單擷取，避免下載影片本身。以下範例篩選 Claude、Codex、AntiGravity、OpenCode 與 AI Agent 相關標題：

```powershell
yt-dlp --flat-playlist `
  --match-filter "title ~= '(?i)(claude|codex|anti.?gravity|opencode|ai agent)'" `
  --print "%(webpage_url)s" `
  "https://www.youtube.com/@sensebar/videos"
```

### 清單規則

- 每行只能有一個網址，才能直接貼入 NotebookLM。
- 不放 Markdown 標題、項目符號、影片名稱或註解。
- 以影片 ID 去除重複網址。
- 若使用者另提供影片或直播網址，另加一行到清單末端。

## 步驟 2：下載字幕（先繁中，再備援）

將網址清單存成 `影片清單.md`，每行一個網址。第一輪優先取得 `zh-TW` 字幕：

```powershell
$target = 'C:\目標\字幕資料夾'
New-Item -ItemType Directory -Force -Path $target | Out-Null

yt-dlp --skip-download --write-subs --write-auto-subs `
  --sub-langs "zh-TW" --sub-format vtt `
  --sleep-requests 5 --retries 2 `
  --output "$target\%(id)s.%(ext)s" `
  --batch-file 'C:\路徑\影片清單.md'
```

### 請求限制處理

YouTube 可能回傳 `HTTP Error 429: Too Many Requests`。遇到時：

1. 不要立刻以大量平行請求重跑。
2. 保留已下載的 `.vtt` 檔。
3. 改成每批 2 至 4 支影片。
4. 使用 `--sleep-requests 5 --retries 2`。
5. 只指定一種語言，避免同一影片嘗試多種自動翻譯字幕而加速觸發限制。

範例：

```powershell
yt-dlp --skip-download --write-subs --write-auto-subs `
  --sub-langs "zh-TW" --sub-format vtt `
  --sleep-requests 5 --retries 2 `
  --output "$target\%(id)s.%(ext)s" `
  "https://www.youtube.com/watch?v=影片ID1" `
  "https://www.youtube.com/watch?v=影片ID2"
```

### 繁中備援

若某支影片沒有 `zh-TW`，先查詢可用字幕：

```powershell
yt-dlp --list-subs "https://www.youtube.com/watch?v=影片ID"
```

若可用清單出現 `zh-Hant`，以下載 `zh-Hant` 補齊：

```powershell
yt-dlp --skip-download --write-subs --write-auto-subs `
  --sub-langs "zh-Hant" --sub-format vtt `
  --sleep-requests 5 --retries 2 `
  --output "$target\%(id)s.%(ext)s" `
  "https://www.youtube.com/watch?v=影片ID"
```

## 步驟 3：將 VTT 轉為每支影片一份 Markdown

以下 PowerShell 會優先使用 `zh-TW`，若沒有才使用 `zh-Hant`；輸出的檔名是 `<影片ID>.md`。內容會刪除 WebVTT 標頭、時間碼、HTML 標籤與相鄰重複行。

```powershell
$target = 'C:\目標\字幕資料夾'

$groups = Get-ChildItem -LiteralPath $target -Filter '*.vtt' |
  Where-Object { $_.Name -match '\.(zh-TW|zh-Hant)\.vtt$' } |
  Group-Object { $_.Name -replace '\.(zh-TW|zh-Hant)\.vtt$','' }

foreach ($group in $groups) {
  $vtt = $group.Group |
    Sort-Object @{Expression={ if ($_.Name -match '\.zh-TW\.vtt$') { 0 } else { 1 } }} |
    Select-Object -First 1

  $out = Join-Path $target ($group.Name + '.md')
  $previous = ''
  $text = foreach ($line in Get-Content -LiteralPath $vtt.FullName) {
    $clean = $line -replace '<[^>]+>',''
    if ($clean -and
        $clean -notmatch '^(WEBVTT|Kind:|Language:|NOTE|\d+$|\d{2}:\d{2}:\d{2}\.\d{3}\s+-->)' -and
        $clean -ne $previous) {
      $previous = $clean
      $clean
    }
  }
  Set-Content -LiteralPath $out -Value $text -Encoding utf8
}
```

## 步驟 4：驗證完成度

確認 Markdown 字幕檔數量是否等於不同影片數量：

```powershell
$markdownCount = (Get-ChildItem -LiteralPath $target -Filter '*.md' | Measure-Object).Count
$videoCount = $groups.Count

[PSCustomObject]@{
  SubtitleMarkdownFiles = $markdownCount
  DistinctVideos = $videoCount
  Passed = ($markdownCount -eq $videoCount)
} | Format-List
```

只有 `Passed : True` 才能回報「全部完成」。若有影片沒有任何字幕可下載，需明確列出影片網址與原因，不可將它算作成功。

## NotebookLM 匯入建議

1. 先將純網址清單逐一加入 NotebookLM，或用它作為來源紀錄。
2. 將每支 `<影片ID>.md` 作為個別文字來源上傳。
3. 不要把 `.vtt` 與 `.md` 同時上傳，避免同一內容重複進入知識庫。
4. 建議保留 `.vtt` 作為原始備份，但以 `.md` 作為 NotebookLM 的正式輸入。

## 執行紀錄範例

- 來源：YouTube 頻道影片頁與使用者額外提供的直播網址。
- 篩選：影片標題含 Claude、Codex、AntiGravity、OpenCode 或 AI Agent。
- 產出：46 支影片、46 份 Markdown 字幕檔。
- 風險：YouTube 節流；應分批、延遲並保留已完成檔案後續接續。
