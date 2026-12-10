# ReviewSend: Recipient Check for Gmail

[English](README.md) | **繁體中文**

按下 Gmail 的「傳送」或 Ctrl+Enter 後，先跳出視窗列出所有收件人（收件者 / 副本 / 密件副本）、主旨與附件，你按「立即寄出」才會寄出；按「取消，返回編輯」回到信件。

<img src="docs/images/dialog-hero.png" alt="按下傳送後的確認視窗" width="800" style="width:800px;max-width:100%;height:auto">

- 全部在本機執行，不連任何外部伺服器，也不讀取內文。
- 外部收件人會標「外部」；群組地址（all@ 等）會標「群組」；自訂名單裡的地址會標「特別警示」。
- 群組地址、特別警示名單、同時寄給多個外部網域、讀不到收件人時，會顯示紅色警示。
- 收件人含特別警示名單時，按「立即寄出」後還會再倒數 5 秒，這段時間仍可取消。
- 按 Esc 等於取消。
- 收件者、副本、密件副本各欄內，收件人會依網域排在一起：外部網域在前（依字母順序），內部在後。
- 介面有繁體中文與英文，預設跟隨瀏覽器語言，可在設定頁切換。

> 本文的截圖都是用 `test/mock_gmail.html` 的範例資料產生的，地址與主旨皆為虛構。

## 安裝

擴充套件尚未上架 Chrome 線上應用程式商店，需要用「載入未封裝項目」的方式安裝。

1. 下載這個專案並解壓縮，記住 `extension` 資料夾的位置。
2. 在 Chrome 網址列輸入 `chrome://extensions` 並按 Enter。
3. 打開頁面右上角的「開發人員模式」開關（下圖 1）。
4. 左上角會多出一排按鈕，按「載入未封裝項目」（下圖 2）。

   <img src="docs/images/install.png" alt="chrome://extensions 的開發人員模式與載入未封裝項目" width="760">

5. 在選擇資料夾的視窗裡，選專案中的 `extension` 資料夾（不是專案最外層）。
6. 清單裡出現黃色盾牌圖示的「ReviewSend」卡片就代表安裝成功，同時會自動開啟設定頁。
7. 依照「設定」一節完成設定後，**重新整理已經開著的 Gmail 分頁**。
8. 建議把圖示釘選到工具列：按網址列右邊的拼圖圖示，在「ReviewSend」旁邊按圖釘。

### 怎麼確認有在運作

看工具列上的黃色盾牌圖示右下角有沒有小圓點：

<img src="docs/images/icon-states.png" alt="工具列圖示的四種狀態" width="620">

| 圖示狀態 | 代表 |
|---|---|
| 右下角有綠色圓點 | 這個 Gmail 分頁正在受保護，按傳送會先跳出確認視窗 |
| 右下角有灰色圓點 | 設定裡的「啟用寄出確認」被關掉了，信會直接寄出 |
| 右下角有紅色圓點 | 可能失效：頁面上有撰寫視窗，但認不出 Gmail 的傳送按鈕，通常代表 Gmail 改版。寄信前請自行確認收件人 |
| 沒有圓點 | 這個分頁不是 Gmail；如果是 Gmail，代表安裝或更新後還沒重新整理這個分頁 |

圖示如果是整個灰色的、名稱也不是「ReviewSend」，代表這個 Chrome 設定檔載入的還是舊版，請到 `chrome://extensions` 按重新載入。每個 Chrome 設定檔要各自安裝與重新載入。

點一下圖示會顯示文字說明，也可以從這裡開啟設定：

<img src="docs/images/popup.png" alt="點工具列圖示顯示運作中" width="300">

最直接的確認方式是寄一封信給自己：按「傳送」後有跳出確認視窗，就是正常運作。

之後要更新版本：把新的檔案覆蓋到同一個資料夾，到 `chrome://extensions` 按擴充套件卡片上的重新載入按鈕，再重新整理 Gmail。

## 設定

第一次安裝會自動開啟設定頁。之後要再打開：`chrome://extensions` → ReviewSend →「詳細資料」→「擴充功能選項」。

<img src="docs/images/settings.png" alt="設定頁" width="760">

右上角的「語言 / Language」可以切換介面語言（自動、繁體中文、English），選了立刻生效，確認視窗也會跟著換。

每一項設定左邊是要填的欄位，右邊是說明。照編號由上往下填即可：

1. **公司內部網域**（預設留白）<br>
   公司信箱 `@` 後面的網域，一行一個。不在清單裡的收件人會標「外部」。
   留白會自動使用登入 Gmail 帳號的網域。
2. **群組地址**（預設 all@、everyone@、all-staff@、allstaff@、staff@、company@）<br>
   一次會寄給很多人的地址。
   - `all@`：任何網域的 all 信箱
   - `team@example.com`：只比對這個地址
3. **特別警示名單**（預設留白）<br>
   想特別小心的收件人。
   - `boss@example.com`：只比對這個地址
   - `@example.com` 或 `example.com`：整個網域，含子網域
   - `ceo@`：任何網域的 ceo 信箱
4. **開關**（預設開啟）<br>
   - 啟用寄出確認

填完後：

1. 在最下面的「試試看」輸入任何一個地址，確認它被標成「內部」、「外部」、「群組」或「特別警示」的結果符合預期。這一步不會寄信，也不需要先儲存。
2. 按「儲存」。
3. 重新整理 Gmail 分頁。

### 把設定分給其他人

設定頁最下方有「下載設定檔」與「上傳設定檔」：

- 「下載設定檔」會把畫面上目前的設定存成 `reviewsend-config.json`。
- 其他人安裝後按「上傳設定檔」選這個檔案，欄位會自動填好，確認後按「儲存」才會生效。
- 設定檔裡包含公司網域與名單，請不要放進公開的地方。

## 給 IT 管理員：統一下發設定（選用）

這一節是選用的。沒有做任何設定時，擴充套件的行為和個人安裝完全相同，每個人用自己的設定。

擴充套件支援 Chrome 的受管理設定（managed storage）。管理員下發後：

- **公司內部網域、群組地址、特別警示名單**：與使用者自己填的合併。使用者可以再加，但不能移除管理員的項目。
- **強制啟用**：`forceEnabled` 設為 `true` 時，使用者不能關閉寄出確認。
- 沒有下發的項目，仍由使用者自己決定。

設定頁上，由管理員下發的項目會以藍色標示「由管理員設定」。

做法概要：

1. 擴充套件需要先有固定的 ID，也就是先發佈到 Chrome 線上應用程式商店（可選不公開或僅限本機構），或由公司自行架設更新來源。
2. 在 Google Workspace 管理後台的 Chrome 應用程式與擴充功能設定中，用 ID 加入這個擴充套件，並設為強制安裝。
3. 在該擴充套件的政策欄位貼上 JSON。範例見 [docs/policy-example.json](docs/policy-example.json)，可用的項目定義在 `extension/managed_schema.json`。
4. 在使用者的 Chrome 開 `chrome://policy`，可以確認擴充套件收到的值。

管理後台的選單位置與格式可能隨 Google 更新而改變，請以當下的管理員說明文件為準。這項功能目前只用模擬的受管理設定測試過，尚未在實際的 Workspace 環境驗證。

## 寄信時會看到什麼

照平常的方式寫信，按「傳送」或 Ctrl+Enter。信不會馬上寄出，會先出現確認視窗。

### 一般情況

<img src="docs/images/dialog-normal.png" alt="一般情況" width="600">

- 上方顯示收件人總數與主旨，接著依「收件者 / 副本 / 密件副本」分組列出每一個地址。
- 外部收件人後面有紅色的「外部」標籤，黃色區塊會列出外部網域。
- 你按「立即寄出」之前都不會寄出，可以慢慢檢查。「取消，返回編輯」或 Esc：不寄出，回到撰寫視窗。

### 有紅色警示

<img src="docs/images/dialog-warning.png" alt="紅色警示" width="600">

出現下列任一情況時，視窗上方會有紅色警示，請仔細確認後再按「立即寄出」：

- 收件人包含群組地址。
- 收件人包含特別警示名單裡的地址。
- 同時寄給兩個以上不同的外部網域。
- 讀不到任何收件人（通常代表 Gmail 介面改版）。

如果收件人包含特別警示名單裡的地址，按「立即寄出」後不會馬上寄出，而是再倒數 5 秒，按鈕會顯示剩餘秒數。這 5 秒內按「取消，返回編輯」或 Esc 可以反悔。其他紅色警示（例如群組地址）按「立即寄出」會直接寄出。

### 收件人很多

<img src="docs/images/dialog-long.png" alt="收件人很多" width="600">

清單超過視窗高度時，往下捲動逐一確認。你按「立即寄出」之前都不會寄出。

## 目錄結構

```
reviewsend/
├── extension/          ← Chrome 擴充套件本體（載入這個資料夾）
│   ├── manifest.json
│   ├── managed_schema.json  ← IT 可下發的設定項目定義
│   ├── background.js   ← 第一次安裝時打開設定頁、在工具列圖示上畫運作狀態的圓點
│   ├── content.js      ← 攔截傳送、讀收件人、顯示確認視窗
│   ├── i18n.js         ← 介面文字（繁體中文 / English）
│   ├── _locales/       ← 擴充套件說明文字的各語言版本
│   ├── icons/
│   ├── options.html / options.js   ← 設定頁
│   └── popup.html / popup.js       ← 點工具列圖示顯示運作狀態
├── docs/               ← 使用手冊、截圖（英文版在 images/en）、IT 政策範例
├── scripts/
│   ├── package.py      ← 檢查並打包成安裝用的 zip
│   └── check_private.py ← 避免個人與公司資訊被 commit
├── .githooks/          ← commit 和 push 時執行 check_private.py
├── test/
│   ├── mock_gmail.html ← 模擬 Gmail 撰寫視窗
│   └── run_test.py     ← Playwright 自動測試（45 項）
└── .github/workflows/release.yml  ← 推送版本標記時自動測試、打包、發布
```

## 測試

```
pip install playwright
playwright install chromium
python test/run_test.py
```

測試會用模擬頁面驗證：點傳送跳出視窗且不會自行寄出、立即寄出、取消、Ctrl+Enter、Esc、群組地址與多網域警示、收件人依網域排序、不把 Gmail 的「新增：」建議當成收件人、下拉選單不被攔截、收件人很多、英文介面與語言切換。完整跑一次約 2.5 分鐘。

如果電腦的安全設定不允許執行 Playwright 下載的 Chromium，可以改用已安裝的瀏覽器：把環境變數 `CHROME_PATH` 設成 Edge 的執行檔路徑再執行。新版的 Google Chrome 不允許用指令載入擴充套件，所以不能用來跑這份測試。

## 打包與發布

### 在自己的電腦打包

```
python scripts/package.py
```

會在 `dist/` 產生 `reviewsend-<版號>.zip`，版號取自 `extension/manifest.json`。這個 zip 可以直接給別人安裝，也可以上傳到 Chrome 線上應用程式商店。只需要 Python，不用另外安裝套件。同樣的原始碼每次打包出來的檔案完全相同。

打包前會先檢查，任何一項不過就不產生檔案：

- 版號格式正確；`manifest.json` 指到的檔案都存在；有 128×128 圖示。
- 名稱、簡稱、說明（每個語言）沒有超過商店的字數上限。
- 權限只有 `storage`、只在 `mail.google.com` 執行。之後要增加權限，必須同時修改 `scripts/package.py` 裡的允許清單，避免不小心加上去。
- 程式碼裡沒有連線到外部或動態執行程式碼的寫法，頁面也沒有載入外部資源。這是「所有檢查都在本機完成」這句話的自動把關。
- `extension/` 裡沒有不該打包的檔案類型。

只想檢查、不產生檔案：`python scripts/package.py --check`

### 發布新版本

1. 修改 `extension/manifest.json` 的 `version`（商店要求每次上傳的版號都比上一次大），commit 並推送。
2. 建立同版號的標記並推送：

   ```
   git tag -a v1.0.1 -m "ReviewSend 1.0.1"
   git push origin v1.0.1
   ```

3. GitHub 會自動跑測試、打包，並在 Releases 頁面建立該版本、附上 zip。標記和 `manifest.json` 的版號不一致，或測試沒過，就不會發布。

也可以在 GitHub 的 Actions 頁面手動執行「Release」流程：會做同樣的檢查並打包，zip 只留在該次執行的附件裡，不會發布。

## 避免個人與公司資訊進入儲存庫

這個儲存庫是公開的，所以 `scripts/check_private.py` 會檢查每次變更，擋下不該公開的內容：含使用者名稱的個人資料夾路徑、真實的電子郵件地址（測試與截圖用的假地址不算）、內部網路位址、網路共用路徑、內部網域、金鑰與權杖，以及藏在 PNG 檔裡的中繼資料。新增或變更的圖片會列出來，請逐張看過。

在你的複本裡啟用一次：

```
git config core.hooksPath .githooks
```

之後每次 commit 會檢查暫存的變更和 commit 訊息，每次 push 前會檢查所有檔案和所有 commit 訊息。只要找到任何一項，commit 或 push 就會被擋下。發佈流程也會跑同樣的檢查。

你自己的敏感字（公司名稱、客戶名稱、電腦名稱）寫在 `.git/sensitive-words.txt`，這個檔案不會被 commit：一行一個字或 `/正規表示式/`，不分大小寫。寫一行 `!LICENSE` 表示這些字不套用在該檔案上。

手動執行：`python scripts/check_private.py --all`

## 限制

- 只對電腦版 Chrome 的 Gmail 網頁有效，手機 App 不會攔截。
- 靠 Gmail 頁面結構辨識傳送按鈕與收件人，Gmail 改版可能失效。有兩層保護：讀不到收件人時會顯示紅色警示；認不出傳送按鈕時，工具列圖示會變成紅色圓點提醒。
- 傳送按鈕用三種特徵辨識（Gmail 的樣式名稱、各語言的按鈕文字、提示裡的 Ctrl-Enter 快速鍵），任一符合即可，所以介面語言不在內建清單裡也能運作。
- 從「排定傳送」選單寄出的信不會被攔截。
- 寄出後，Gmail 本身的「撤銷傳送」仍然有效。

## 授權

本專案採用 [MIT 授權](LICENSE)。軟體依現況提供，不附任何擔保；使用者須自行確認收件人，作者不對寄錯信件造成的損失負責。
