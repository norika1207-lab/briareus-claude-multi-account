> **主要頁面已經搬到 [norika1207-lab/Briareus](https://github.com/norika1207-lab/Briareus/blob/main/README.zh-TW.md)。** 這裡的下載一樣可以用。

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a></p>

<p align="center"><a href="https://briareus.argonixy.com/zh/"><img src="images/hero-zh.png" alt="Briareus 在同一台 Mac 同時開多個 Claude 帳號" width="100%"></a></p>

# Briareus：同一台 Mac 同時開多個 Claude 帳號

Claude 雙開、三開都可以。每個帳號有自己的視窗和登入，不用登出再登入。Codex 和 Grok 也能多開。

換到另一個帳號時，Claude Code 的 Session 整個帶著走，也看得到是哪個 Session 在扣你的額度。

### [下載 macOS 版](https://github.com/norika1207-lab/briareus-claude-multi-account/releases/latest) · [在網頁上試玩](https://briareus.argonixy.com/zh/demo.html) · [官方網站](https://briareus.argonixy.com/zh/)

免費試用 7 天，不用授權碼。之後 [US$19 買斷](https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr)，你的每一台 Mac 都能用。

## 可以用來做什麼

| 你想要 | Briareus |
|---|---|
| 每個客戶用自己的 Claude 帳號 | 客戶的資料夾綁定一個帳號，從別的帳號在那裡送出 Claude Code 訊息會先擋下，每月一份客戶報表 |
| 工作和私人的 Claude 帳號同時開著 | 每個帳號一個視窗，各自登入 |
| 換帳號，工作不中斷 | 整個帳號的 Claude Code Session 帶過去，子 Session 和側邊欄分組都保留 |
| 在另一台 Mac 接著做 | 兩台配對一次，落後的 Session 會自動補上 |
| 查出沒在用，額度為什麼一直掉 | 列出每個 Session 占多少，是你下的指令，還是定時喚醒 |
| 避免同一個 Session 扣兩個帳號 | 同一個 Claude Code Session，同一時間只有一個帳號能用 |
| 保留之前自己做的 Claude 雙開 | 自動找出來接手，不搬檔案，不用重新登入 |
| 拿回記憶體和硬碟空間 | 看每個帳號的記憶體和 CPU，清掉舊快取和用完的工作副本 |

## 每個客戶一個 Claude 帳號

<img src="images/clients.webp" alt="Briareus 的客戶頁：每個客戶、對應的 Claude 帳號、訊息數、工作時間和用量" width="100%">

選好客戶的資料夾和對應的帳號。在那裡從別的帳號送出訊息時，Briareus 會先擋下。月底可以匯出每個客戶一頁的報表，有日期、工作時間和做了哪些事。範圍是這台 Mac 上的 Claude Code。

## 同一個 Session，不該讓兩個帳號一起扣額度

<img src="images/guard-zh.png" alt="額度保護：同一個 Claude Code Session 不會被兩個帳號重複扣額度" width="100%">

把 Session 複製到第二個帳號之後，原本那邊的定時喚醒、背景工作和別的 Session 傳來的訊息可能還在跑。你什麼都沒輸入，兩邊的額度卻一起往下掉。額度保護會在送出之前就擋下另一邊。

## 看得到誰在扣 Claude 額度

<img src="images/usage.webp" alt="Claude 額度監控：每個帳號、每個 Session 的用量" width="100%">

綠色是你下的指令，紅色是定時喚醒，黃色是背景工作。Session 自己跑太久會提醒你。

## 把 Claude Code Session 搬到另一個帳號

<img src="images/sessions.webp" alt="在帳號之間搬移或共用 Claude Code Session" width="100%">

先選 Session 從哪個帳號拿，勾幾個或全選，再按目標帳號旁邊的「送過去」。想兩邊都看得到就按「同步」。過程有進度條。子 Session 的上下層和側邊欄分組照原樣，搬完會逐一核對，少了哪個直接列出來。

## 所有帳號放在一起管理

<img src="images/accounts.webp" alt="在一個 macOS App 裡管理多個 Claude、Codex、Grok 帳號" width="100%">

取個名字、按新增、登入，就完成了。每個帳號都寫著 Email 和還剩多少額度，一看就知道該開哪一個。選單列也看得到每個帳號本週還剩多少。

## 各 App 支援的功能

| | Claude | Codex | Grok |
|---|---|---|---|
| 同時開多個帳號 | 可以 | 可以 | 可以 |
| 在帳號之間搬 Session | 可以 | 不行 | 不行 |
| 兩台 Mac 同步 Session | 可以 | 不行 | 不行 |
| 額度保護 | 可以 | 不行 | 不行 |
| 每個 Session 的用量 | 可以 | 不行 | 不行 |

## 安裝

1. 到 [Releases](https://github.com/norika1207-lab/briareus-claude-multi-account/releases/latest) 下載 `Briareus-1.1.0.dmg`。
2. 把 Briareus 拖進「應用程式」再打開，試用會自動開始。
3. 新增帳號、取名字，在打開的視窗裡登入。

也可以用 [Homebrew](https://github.com/norika1207-lab/homebrew-tap) 安裝：

```bash
brew install --cask norika1207-lab/tap/briareus
```

支援 macOS 12 以上，Apple 晶片和 Intel 都可以。App 已簽章並通過 Apple 公證。完整步驟看[使用教學](https://briareus.argonixy.com/zh/guide.html)。

## 教學文章

- [自己動手：一台 Mac 同時用兩個 Claude 帳號](https://briareus.argonixy.com/zh/two-claude-accounts-on-one-mac.html)
- [Claude Code 怎麼換帳號](https://briareus.argonixy.com/zh/claude-code-switch-account.html)
- [CLAUDE_CONFIG_DIR 怎麼用](https://briareus.argonixy.com/zh/claude-config-dir.html)
- [Claude Code 對話紀錄不見了](https://briareus.argonixy.com/zh/claude-code-sessions-disappeared.html)
- [把 Claude Code 對話搬到另一台電腦](https://briareus.argonixy.com/zh/claude-code-move-session-to-another-computer.html)
- [Claude 額度為什麼自己一直掉](https://briareus.argonixy.com/zh/session-charged-twice.html)
- [一台電腦用好幾個 Codex 帳號](https://briareus.argonixy.com/zh/codex-multiple-accounts.html)
- [每個客戶的 Claude Code 時數](https://briareus.argonixy.com/zh/claude-code-time-tracking-per-client.html)
- [CC Switch 還是 Briareus？](https://briareus.argonixy.com/zh/cc-switch-vs-briareus.html)

## 常見問題

### 同一台 Mac 可以同時登入兩個 Claude 帳號嗎？

可以。每個帳號用自己的資料夾，兩邊都保持登入，視窗也能同時開著。你原本的 Claude 登入不會被動到。

### 支援 Claude Code 嗎？

支援 Claude 桌面版裡的 Claude Code Session。搬 Session、額度保護和用量分析都是為它做的。

### 用了會有更多額度嗎？

不會。每個帳號的額度由官方決定。Briareus 讓你看清楚用在哪裡，並防止同一份工作被重複扣。

### 密碼和對話會傳給你們嗎？

不會。登入都在官方 App 裡完成。啟動時只送出授權碼和這台 Mac 的識別碼。

### 怎麼移除？

先在額度頁關閉額度保護，再把 App 丟進垃圾桶。官方 App 和 Session 都還在原處。

## 關於這個專案頁

這裡放下載檔、介紹和[問題回報](https://github.com/norika1207-lab/briareus-claude-multi-account/issues)。Briareus 是商業軟體，這裡不公開原始碼。

Briareus 是獨立開發的軟體，不隸屬於 Anthropic、OpenAI 或 xAI，也沒有獲得它們的贊助或背書。Claude、Codex、Grok 是各公司的商標。每個帳號都要遵守各服務的使用條款。畫面使用示範資料。
