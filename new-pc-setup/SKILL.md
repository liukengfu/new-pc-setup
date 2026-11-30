---
name: new-pc-setup
description: 新電腦安裝 Claude 環境時使用：裝 Python（最新穩定版）與 Node.js LTS（必裝），可選裝 ShareX、Typeless，並設定快捷鍵。
---

# 新 CLAUDE 安裝技能包

適用於 Windows 新電腦。全程用繁體中文跟使用者溝通，一步做完、確認了再做下一步。

## 開始前

先問使用者要不要裝兩個選配項目（可複選）：
- ShareX（截圖工具）
- Typeless（語音輸入）

Python 與 Node.js 一定要裝，不用問。

## 1. Python（必裝）

1. 先查出 Python 目前最新的穩定版（上網查 python.org，或執行 `winget search Python.Python`），不要憑記憶認定版本號。
2. 用 winget 安裝該版本，例如：
   ```
   winget install -e --id Python.Python.3.XX
   ```
   （XX 換成查到的最新穩定版）
3. 請使用者**關掉並重開終端機**，讓 PATH 生效。
4. 執行 `python --version` 確認。

### 如果打 `python` 跳出微軟商店

這是新電腦常見狀況，是 Windows 的「應用程式執行別名」攔截了指令。請使用者：
1. 開啟「設定」→「應用程式」→「進階應用程式設定」→「應用程式執行別名」。
2. 把 **python.exe**、**python3.exe**（應用程式安裝程式）這兩個開關關掉。
3. 重開終端機，再執行一次 `python --version`。

## 2. Node.js（必裝）

1. 安裝 LTS 版：
   ```
   winget install -e --id OpenJS.NodeJS.LTS
   ```
2. 重開終端機後執行 `node --version` 確認。

## 3. ShareX（選配）

1. 用 winget 安裝：
   ```
   winget install -e --id ShareX.ShareX
   ```
2. 裝好後請使用者打開 ShareX →「快捷鍵設定」，把「擷取區域」改成 `Ctrl + Alt + Z`。
   原因：避免跟 AutoCAD 的快捷鍵衝突。

## 4. Typeless（選配）

1. 先用 `winget search Typeless` 搜尋 winget 有沒有收錄。
   - 有收錄 → 用 `winget install -e --id <查到的 ID>` 安裝。
   - 沒收錄 → 上網查出 Typeless **官方網站**，帶使用者到官網下載安裝。**不從第三方下載站裝。**
2. 裝好後請使用者依序設定：
   - 用 **Google 帳號**登入
   - 選「**繼續使用免費版**」
   - 快捷鍵改成 `Alt + /`
   - 語言選 **繁體中文（台灣）**

## 結束

列一張簡短清單給使用者：每一項裝好的軟體、版本號（Python、Node.js 附上版本確認結果），以及有沒有哪一步需要他自己再處理。
