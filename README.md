# Obsidian 由零開始安裝包

> 適用對象：全新電腦，從未安裝過 Obsidian
> 目標：安裝完成後，Obsidian vault 自動同步 GitHub，並連接 Claude / ChatGPT 手機 App
> 作者：Kenji Poon｜最後更新：2026-06-07

---

## 完成後的架構

```
你的電腦 Obsidian
    │  每 5 分鐘自動 git push
    ▼
GitHub Private Repo（vault 雲端備份）
    │  Vercel MCP Server 讀寫
    ▼
Claude / ChatGPT 手機 App
```

---

## 需要時間：約 30–45 分鐘（全新電腦）

---

## 第一部分：安裝基礎工具

### 步驟 1：安裝 Homebrew（macOS 套件管理器）

打開 Terminal，貼上：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安裝完成後驗證：
```bash
brew --version
# 應該顯示：Homebrew 4.x.x
```

> **Windows 用戶**：跳過此步驟，改用 https://git-scm.com/download/win 安裝 Git

---

### 步驟 2：安裝 Git

```bash
brew install git
git --version
# 應該顯示：git version 2.x.x
```

設定 git 身份（用你的真實資料）：
```bash
git config --global user.name "你的名字"
git config --global user.email "你的email@gmail.com"
```

---

### 步驟 3：安裝 GitHub CLI

```bash
brew install gh
gh --version
# 應該顯示：gh version 2.x.x
```

登入 GitHub 帳號：
```bash
gh auth login
# 選擇：GitHub.com → HTTPS → Login with a web browser
# 複製出現的 8 位 code，瀏覽器自動開啟，貼上 code → 授權
```

驗證登入：
```bash
gh api user --jq '.login'
# 應該顯示你的 GitHub username
```

> **還沒有 GitHub 帳號？** 先到 https://github.com/signup 免費註冊

---

### 步驟 4：安裝 Obsidian

前往 https://obsidian.md/download 下載安裝包。

- macOS：下載 `.dmg`，拖入 Applications
- Windows：下載 `.exe`，直接安裝

安裝完成後，**先不要開啟 Obsidian**，繼續下面步驟。

---

## 第二部分：建立 GitHub Vault Repo

### 步驟 5：在 GitHub 建立 private repo

```bash
gh repo create obsidian-vault \
  --private \
  --description "My Obsidian vault backup"
```

記下 repo URL：`https://github.com/你的USERNAME/obsidian-vault`

---

### 步驟 6：Clone 這個安裝包到本機

```bash
cd ~
git clone https://github.com/KenjiPoon/obsidian-starter.git
cd obsidian-starter
```

---

### 步驟 7：用安裝包的 vault 範本作為你的 vault

```bash
# 複製 vault 範本到你的 Documents
cp -r ~/obsidian-starter/vault ~/Documents/obsidian-vault

# 進入 vault 資料夾
cd ~/Documents/obsidian-vault

# 初始化 git 並連接你剛建立的 GitHub repo
git init
git remote add origin https://github.com/你的USERNAME/obsidian-vault.git
git add .
git commit -m "init: obsidian vault from starter template"
git push -u origin main
```

---

## 第三部分：開啟 Obsidian 並設定

### 步驟 8：用 Obsidian 開啟你的 vault

1. 開啟 Obsidian App
2. 點 **Open folder as vault**
3. 選擇 `~/Documents/obsidian-vault`
4. 點 **Open**

Obsidian 會開啟，左側欄應該顯示資料夾結構。

---

### 步驟 9：安裝 Obsidian Git Plugin（自動同步）

1. Obsidian → 左下角齒輪圖示 → **Settings**
2. 左側選單 → **Community plugins**
3. 點 **Turn on community plugins**（如果還沒開啟）
4. 點 **Browse**
5. 搜尋框輸入 `Obsidian Git`
6. 點 **Install** → 點 **Enable**

---

### 步驟 10：設定 Obsidian Git 自動同步

Settings → Obsidian Git，設定以下值：

| 設定項 | 值 |
|--------|-----|
| Vault backup interval (minutes) | `5` |
| Auto pull interval (minutes) | `5` |
| Commit message | `vault backup: {{date}}` |
| Pull updates on startup | ✅ 開啟 |

關閉 Settings。

驗證同步：按 `Cmd+P`（Windows: `Ctrl+P`）→ 輸入 `git`，應該看到 `Obsidian Git: Commit all changes` 等指令。

---

## 第四部分：連接 Claude MCP（可選）

> 需要已部署好 MCP Server。如果還沒有，請先參考：
> https://github.com/KenjiPoon/obsidian-mcp/blob/main/SETUP.md

### 步驟 11：在 Claude.ai 加入 MCP

1. 打開 https://claude.ai
2. 左下角頭像 → **Settings** → **Integrations**
3. 點 **Add MCP server**
4. 填入：
   - **Name**: `obsidian-vault`
   - **URL**: `https://你的vercel專案.vercel.app/api/mcp`
5. 點 **Connect** → 授權

手機版 Claude App 會自動同步這個設定。

---

## Vault 資料夾結構說明

```
obsidian-vault/
├── 00_Inbox/          ← 所有新想法、未整理的筆記先放這裡
├── 01_Daily/          ← 每日日記、工作紀錄
├── 02_Projects/       ← 各個進行中的專案
├── 03_Resources/      ← 參考資料、知識庫
├── 04_Archive/        ← 已完成或不再使用的內容
└── .obsidian/         ← Obsidian 設定（自動生成，不用管）
```

---

## 推薦安裝的其他 Plugins

| Plugin | 用途 | 安裝方式 |
|--------|------|---------|
| Obsidian Git | GitHub 自動同步 | 已安裝（步驟 9）|
| Templater | 筆記範本 | Community plugins 搜尋 |
| Dataview | 筆記資料庫查詢 | Community plugins 搜尋 |
| Calendar | 日曆視圖 | Community plugins 搜尋 |

---

## 常見問題

### git push 報錯 403 / Permission denied

```bash
# 重新登入 GitHub CLI
gh auth login
# 再試一次
git push -u origin main
```

### Obsidian Git 顯示 "git not found"

```bash
# 確認 git 安裝路徑
which git
# 通常是 /usr/bin/git 或 /opt/homebrew/bin/git

# 在 Obsidian Git Settings → Git executable path 填入上面的路徑
```

### Obsidian 開啟後一片空白 / 看不到資料夾

確認選的是 `obsidian-vault` 資料夾本身（不是它的父資料夾）。
File → Open vault → 重新選擇正確路徑。

---

## 安裝完成 Checklist

- [ ] Homebrew 安裝完成（`brew --version` 有輸出）
- [ ] Git 安裝完成（`git --version` 有輸出）
- [ ] GitHub CLI 安裝並登入（`gh api user --jq '.login'` 顯示你的 username）
- [ ] Obsidian App 已安裝
- [ ] GitHub `obsidian-vault` private repo 已建立
- [ ] vault 資料夾已 clone + push 到 GitHub
- [ ] Obsidian 成功開啟 vault，看到 5 個資料夾
- [ ] Obsidian Git plugin 已安裝並啟用
- [ ] 自動同步設定為每 5 分鐘
- [ ] （可選）Claude MCP 已連接

---

## 相關資源

- MCP Server 部署：https://github.com/KenjiPoon/obsidian-mcp
- 踩坑紀錄：https://github.com/KenjiPoon/obsidian-mcp/blob/main/TROUBLESHOOTING.md
- Obsidian 官方文件：https://help.obsidian.md
- Obsidian Git Plugin：https://github.com/denolehov/obsidian-git
