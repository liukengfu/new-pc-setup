# 新 CLAUDE 安裝技能包（new-pc-setup）

Windows 新電腦裝好 Claude 之後，讓 Claude 一步一步帶你把常用工具裝起來：

| 項目 | 必裝／選配 | 內容 |
| :-- | :-- | :-- |
| Python | 必裝 | 查出最新穩定版再用 winget 安裝；處理「打 python 跳出微軟商店」的問題 |
| Node.js | 必裝 | 安裝 LTS 版 |
| ShareX | 選配 | 截圖工具；「擷取區域」快捷鍵改成 `Ctrl + Alt + Z`，避免跟 AutoCAD 衝突 |
| Typeless | 選配 | 語音輸入；只從官網下載，快捷鍵 `Alt + /`，語言繁體中文（台灣） |

## 下載

點上方綠色的 **Code** →「**Download ZIP**」，解壓縮後會看到 `new-pc-setup` 資料夾。

## 安裝

- **Claude Code**：把 `new-pc-setup` 資料夾複製到 `%USERPROFILE%\.claude\skills\`，開新對話就能用。
- **Claude App**：把 `new-pc-setup` 資料夾壓縮成 zip，到 Claude 的技能設定上傳。

## 使用

裝好後對 Claude 說「幫我用新電腦安裝技能包」或「新電腦安裝 Python、Node.js」即可。
