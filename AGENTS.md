# 臺灣繁中語言包維護

## 更新來源與基準

- 只在使用者要求更新時執行。讀取 `Orsoniks/scavgame-locale` 的 `main:release/zh-CN.json`，並更新本 repo 的 `main:release/zh-TW.json`。
- 以上次完成翻譯時記錄的上游 commit 與檔案 blob SHA 為比對基準。第一版的來源 commit 是 `d2bb1e2af6b467557139d503a936f5a4492732da`，簡中檔案 blob SHA 是 `2f155649be973ac3c6140456765fbd1ea527569e`。
- 上游檔案未變動時，回報結果即可。有變動時，比對兩份簡中 JSON，翻譯新增或修改的字串，移除已刪除的鍵，並保留未變動的臺灣繁中譯文。

## 翻譯與驗證

- 使用臺灣慣用的繁體中文，沿用既有術語，保留原譯者署名。
- 保留 JSON 鍵名、資料型別、佔位符、格式標記和按鍵提示。提交前確認 UTF-8 JSON 可解析、鍵與巢狀結構對齊上游，以及遊戲使用的標記完整。
- 在更新語言包的同一筆 commit 訊息記錄處理完成的上游 commit 與檔案 blob SHA，讓下次更新能取回正確的基準。

## 發布

- 把驗證完成的語言包提交到 `main`，以該 commit 內 JSON 的 `version` 建立本 repo 的 `v<version>` tag 和 GitHub Release。
- 在 Release 說明列出更新重點，並提供指向該 tag 的 `zh-TW.json` 下載連結。
- 如果該版號已用於發布且內容不同，先向使用者確認新發布版號。保留既有 tag 與對應的下載內容。
