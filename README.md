# PayTheMoney-Discord_Bot

> 一個用 **discord.js v14** 寫的「借還錢記帳」Discord 機器人:在伺服器裡用斜線指令開出表單登記欠款,並用按鈕標記「已收到款項」。本專案為課堂/練習性質的小型專案。

![Language](https://img.shields.io/badge/Node.js-18.x-339933?logo=node.js&logoColor=white)
![discord.js](https://img.shields.io/badge/discord.js-v14-5865F2?logo=discord&logoColor=white)
![License](https://img.shields.io/badge/license-ISC-blue)

> 本 repo 為 fork 自 [grant1004/PayTheMoney-Discord_Bot](https://github.com/grant1004/PayTheMoney-Discord_Bot) 的衍生版本。

### 關於這個 fork 與我的貢獻

- **核心機器人功能**(斜線指令表單、按鈕標記、記帳流程、`index.js` / 指令邏輯)源自上游 grant1004 的原始專案。
- **我(@q86865511)在此 fork 的貢獻**,以 commit 歷史為準:
  - 重寫並整理整份 README(問題背景 / 方法與技術 / Gateway Intents / 結果 / build 與執行 / 已知限制),補上可信的工程說明。
- 由於本專案的核心程式來自上游,**不作為個人代表作主打**;授權沿用上游的 **ISC**(未更改)。完整改動請見本 fork 的 commit 歷史。

---

## 問題(這個程式做什麼)

朋友之間借錢、代墊款,常常事後忘記誰欠誰、欠多少、為了什麼用途。
這支 Discord 機器人讓使用者直接在聊天頻道裡:

- 用一個斜線指令叫出表單,填入「借錢的人 / 該收錢的人 / 金額 / 用途」。
- 把這筆欠款以訊息形式公告在頻道,並附上一顆「確認已收到」按鈕。
- 收到錢的人按下按鈕後,該筆記錄狀態就從「未收到」更新為「已收到」。

整個流程都在 Discord 內完成,不需要額外的 App 或表單工具。

---

## 方法與技術

- **執行環境**:Node.js(CI 使用 18.x)。
- **核心函式庫**:[discord.js v14](https://discord.js.org/)。
- **互動介面(Discord Interactions)**:
  - **Slash Command**:啟動時透過 `client.application.commands.set()` 註冊 `/adddebt` 指令。
  - **Modal(模態表單)**:`ModalBuilder` + `TextInputBuilder`,組出含 4 個欄位的表單(債務人、債權人、金額、用途;用途為多行 `Paragraph` 樣式)。
  - **Button(按鈕)**:`ButtonBuilder` 產生「確認已收到」按鈕,`customId` 帶上記錄 ID(`confirm_<id>`),點擊後用 `interaction.update()` 就地更新訊息。
- **事件處理**:以多個 `interactionCreate` 監聽器分別處理 `isCommand()`、`isModalSubmit()`、`isButton()` 三種互動。
- **資料儲存**:用一個 **記憶體內的 `Map`(`debtRecords`)** 暫存每筆記錄,以 `Date.now()` 字串當作 key。
- **設定管理**:用 [`dotenv`](https://www.npmjs.com/package/dotenv) 從環境變數讀取 `DISCORD_TOKEN`,不把 token 寫死在程式碼裡。
- **測試**:使用 [Jest](https://jestjs.io/) 撰寫單元測試,並 mock 掉 `discord.js`,驗證指令會開啟 Modal、Modal 送出會回覆等行為。
- **CI/CD**:GitHub Actions(`.github/workflows/main.yml`)在 push 到 `main` 時跑 `npm ci` + `npm test`,測試通過後透過 SSH 部署到 EC2 並用 `pm2` 重啟服務。

### 啟用的 Gateway Intents

```js
GatewayIntentBits.Guilds
GatewayIntentBits.GuildMessages
GatewayIntentBits.MessageContent
GatewayIntentBits.GuildMembers
```

---

## 結果

機器人上線後可在伺服器使用 `/adddebt` 指令,完整流程如下:

1. 輸入 `/adddebt` → 跳出「新增欠款記錄」表單。
2. 填寫並送出後,機器人在頻道回覆類似下方的訊息,並附上一顆按鈕:

   ```
   2026/6/24
   小明 今天欠 小華 100 元
   用途：聚餐代墊
   狀態：未收到
   [ 確認已收到 ]
   ```

3. 收款人按下「確認已收到」按鈕後,訊息更新為:

   ```
   2026/6/24
   小明 今天欠 小華 100 元
   用途：聚餐代墊
   狀態：已收到
   ```

---

## 如何 build 與執行

### 先決條件

- 已安裝 Node.js(建議與 CI 一致的 18.x 或以上)與 npm。
- 一個 Discord Bot Token(到 [Discord Developer Portal](https://discord.com/developers/applications) 建立 Application → Bot,取得 Token)。
- 邀請機器人進入你的伺服器時,需勾選 `applications.commands` 權限(斜線指令),並依需求開啟相關 Intents。

### 1. 安裝依賴

```bash
npm install
```

### 2. 設定環境變數

在專案根目錄建立 `.env` 檔(可參考下方 `.env.example`),填入你的 Bot Token:

```bash
# .env.example
DISCORD_TOKEN=你的_Discord_Bot_Token
```

> `.env` 已列在 `.gitignore`,不會被 commit,請勿把真實 token 推上 GitHub。

### 3. 啟動機器人

```bash
npm start
# 等同於 node index.js
```

啟動成功後,主控台會印出:

```
Bot is ready!
Logged in as <你的機器人名稱>
Slash commands registered successfully
```

斜線指令是透過 `client.application.commands.set()` 以**全域指令**註冊的,首次註冊到所有伺服器可見可能需要一段時間生效。

### 4. 執行測試

```bash
npm test
# 使用 Jest;設定見 jest.config.js,測試檔在 test/ 下
```

---

## 已知限制

- **資料只存在記憶體**:所有欠款記錄存在程式內的 `Map`,**機器人一旦重啟或當掉,所有記錄都會消失**,沒有任何持久化(資料庫/檔案)。
- **沒有查詢/刪除/列表功能**:目前只有「新增一筆」與「標記已收到」,無法查詢歷史、編輯或刪除既有記錄。
- **金額未做驗證**:`金額` 欄位以字串形式直接顯示,程式不會檢查是否為合法數字。
- **斜線指令為全域註冊**:沒有針對單一測試伺服器做即時註冊,開發時指令更新可能有延遲。
- **部署設定為特定環境**:`main.yml` 內含特定的 EC2 主機與 `pm2` 流程,直接套用到其他環境前需自行調整;`deploy.yml` 目前為空檔。
- **fork 專案**:本 repo 衍生自上游 [grant1004/PayTheMoney-Discord_Bot](https://github.com/grant1004/PayTheMoney-Discord_Bot),部分歷史與行為來自上游。

---

## 授權

ISC License(見 `package.json`)。
