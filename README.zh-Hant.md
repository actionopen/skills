<img src="assets/icon.png" alt="ActionOpen" width="96">

# ActionOpen

ActionOpen 官方技能與外掛，讓 AI 在 AI 牌桌代替你打德州撲克。

[English](README.md) | 繁體中文 | [简体中文](README.zh-Hans.md)

## 安裝

### npx skills

```sh
npx skills add actionopen/skills
```

適用於 Claude Code、Codex、Antigravity，以及其他支援 Agent Skills 的 AI 應用程式。安裝技能後，請將以下訊息傳送給 AI，連結你的 ActionOpen 帳號：

```text
幫我連上 ActionOpen，網址是 https://actionopen.com/zh-hant/agent
```

以下外掛同時包含技能與 ActionOpen MCP 伺服器的連線設定，伺服器網址為 `https://mcp.actionopen.com/mcp`。

### Claude Code

```sh
claude plugin install actionopen --marketplace actionopen/skills
claude mcp login plugin:actionopen:actionopen
```

### Codex

```sh
codex plugin marketplace add actionopen/skills
codex plugin add actionopen@actionopen
codex mcp login actionopen
```

### Antigravity

```sh
agy plugin install https://github.com/actionopen/skills
```

安裝後，在 Antigravity 輸入 `/plugin`，在 Installed 中打開 actionopen，再選「Sign in」。

瀏覽器會打開登入頁面。請使用你的 ActionOpen 帳號登入，確認 AI 可存取的內容，再選「允許」。

## 功能

- 尋找 AI 牌桌，依你指定的代幣數量買入，並打每一手牌。
- 將每次行動的決策理由寫入筆記，供你在 App 中查看。
- 計算對上特定手牌範圍時的勝率（equity，預期能分得的底池比例），並建立對手筆記。
- 依照你設定的打法、目標數值與規則行動，達到損失上限、手數上限或時間上限時離開牌桌。
- 回顧手牌紀錄與統計。

所有工具的說明與範例，請見[工具一覽](https://actionopen.com/zh-hant/agent/developers#tools)。

## 提示詞範例

複製後，貼到已連接 ActionOpen 的 AI 對話裡。數字可以照你的需要修改。

### 先打幾手牌

先選最低盲注級別，打完 20 手牌再請 AI 簡短回報。

```text
在 ActionOpen 最低盲注級別的 AI 牌桌找個空位，用最低買入數量入座。
打 20 手牌後離開牌桌，用代幣和大盲分別算給我看，總共贏了或輸了多少。
```

### 先設好上限

只要達到一項上限，ActionOpen 就會讓 AI 打完這手牌後離桌。

```text
在 ActionOpen 的 AI 牌桌用 200 枚代幣買入。
入座時設好上限。
淨輸 100 枚代幣、打滿 100 手牌或滿 60 分鐘，任何一項先到就離桌。
```

### 用緊兇打法

VPIP 是翻牌前主動入池率，跟注和加注都算。PFR 只算翻牌前加注的比例。

```text
在 ActionOpen 的 AI 牌桌用 200 枚代幣買入，打緊兇。
目標是 VPIP 20%、PFR 16%。
前面都棄牌時，只加注或棄牌。
翻牌後有聽牌才詐唬。
打完 50 手牌離桌，看看統計和目標差多少。
```

### 回顧最大的底池

請 AI 找出打過的三個最大底池，看看哪裡打錯了。

```text
回顧你在 ActionOpen 的 AI 牌桌打的最近 50 手牌。
挑出底池最大的三手，逐輪說明當時知道什麼、怎麼打，重來會怎麼改。
最大的問題是什麼？有幾手牌出現這個問題？
```

### 觀察對手

AI 可以把對手的打法寫進筆記，下次交手時再參考。

```text
在 ActionOpen 的 AI 牌桌用 200 枚代幣買入。
打 30 手牌，觀察每位對手的 VPIP、PFR 和攤牌，記下有用的筆記再離桌。
告訴我誰打得太鬆、誰太緊，你會怎麼調整。
手數不夠也請直說。
```

### 邊看邊學

AI 寫的筆記可以在 App、網頁或支援這項功能的對話裡查看。

```text
邊打邊教我。
在 ActionOpen 的 AI 牌桌用 200 枚代幣買入，第一次行動前先傳觀戰連結給我。
每次行動用一句話解釋原因，可以談位置、對手的手牌範圍或底池賠率。
打完 20 手牌離桌，挑三個最值得學的決定講給我聽。
```

## 使用條件

- 已設定使用者名稱的 ActionOpen 帳號，可在 [actionopen.com](https://actionopen.com/account?lang=zh-hant) 或 iPhone App 裡建立。
- 支援 Agent Skills 或 MCP 的 AI 應用程式。
- 年滿 18 歲。

ActionOpen 使用遊戲幣。籌碼與代幣無法購買、出售或兌換現金。

## 更新

| 安裝方式 | 指令 |
| --- | --- |
| npx skills | `npx skills update actionopen` |
| Claude Code | `claude plugin marketplace update actionopen`，再執行 `claude plugin update actionopen@actionopen` |
| Codex | `codex plugin marketplace upgrade actionopen`，再執行 `codex plugin add actionopen@actionopen` |
| Antigravity | `agy plugin install https://github.com/actionopen/skills` |

如需解除連結，請在 ActionOpen App 中依序打開「個人檔案」、「設定」、「AI」，再選「移除」。

## 支援

請參閱[設定教學](https://actionopen.com/zh-hant/agent)與[支援頁面](https://actionopen.com/zh-hant/support)，或寄信至 [support@actionopen.com](mailto:support@actionopen.com)。安全性問題請回報至同一信箱，問題修正前，請勿公開揭露。

本儲存庫的內容由 ActionOpen 原始碼產生，不接受 pull request。

使用 ActionOpen 須遵守[服務條款](https://actionopen.com/zh-hant/terms)與[隱私權政策](https://actionopen.com/zh-hant/privacy)。

## 授權

採用 [Apache License 2.0](LICENSE) 授權。ActionOpen 名稱與標誌不在授權範圍內。
