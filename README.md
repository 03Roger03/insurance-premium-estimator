# insurance-premium-estimator — 保費即時預估與諮詢回覆網站（HTML / CSS / JavaScript + Make）

> 一個純前端的保費預估網站：使用者輸入年齡、性別、BMI、吸菸、子女數與地區六項因子，前端驗證後透過 Make Webhook 串接推論 API，回傳保費區間、預估信心度與個人化健康建議。未設定 Webhook 時自動切換為內建示範模型，可直接以靜態網頁展示。

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?logo=javascript&logoColor=black)
![Make](https://img.shields.io/badge/automation-Make-6D00CC)
![License](https://img.shields.io/badge/license-MIT-blue)

**線上展示：<https://03roger03.github.io/insurance-premium-estimator/>**（未連接 Webhook，使用內建示範模型）

本專案以「保險前置篩選」為情境，目標是把原本需要業務人工試算、回信的流程，縮短成使用者在網頁上一次送出即可取得結果。前端負責表單驗證與結果呈現，後端流程（推論、寫入試算表、寄送 Email）交由 Make 自動化平台串接，前後端以一個 JSON Webhook 介面解耦。

| 項目 | 內容 |
|---|---|
| 類型 | 單頁式網站（無框架、無建置步驟） |
| 輸入 | 年齡、性別、BMI、是否吸菸、子女數、居住地區 |
| 輸出 | 保費區間（新臺幣／月繳）、預估信心度、健康建議 |

---

## 核心特點與技術亮點

- **前後端以 Webhook 解耦**：前端只負責送出標準化的 JSON payload，推論模型、Google 試算表、Email 通知都在 Make 流程中處理，更換模型不需修改網頁。
- **具容錯的回應解析**：`normalizeResult()` 可接受多種回應格式（`charges` 為數值或物件、`lower/upper`、`p10/p90`、`mean/median` 等欄位），不同推論服務回傳的格式都能顯示。
- **離線示範模式**：Webhook URL 仍為佔位字串、或請求失敗時，自動改用內建的規則式示範模型（年齡、地區係數、BMI、吸菸加成、子女數），頁面不會因後端不可用而失效。
- **完整的前端驗證**：六個欄位皆有範圍檢查（年齡 18–100、BMI 12–45、子女 0–5），錯誤訊息一次彙整顯示；回應中的原始 JSON 會先經 `escapeHTML()` 再顯示，避免 XSS。
- **衛教導向的結果呈現**：除金額外，依 BMI、吸菸、子女數產生對應建議，並以「因子解析」區塊說明各項指標如何影響保費。

## 系統架構與技術棧

| 項目 | 內容 |
|---|---|
| 前端 | HTML5、CSS3（Grid / Flexbox、響應式）、原生 JavaScript（ES2020） |
| 字型與圖示 | Google Fonts Noto Sans TC、Font Awesome 6 |
| 自動化流程 | Make（Custom Webhook → HTTP 推論 → Google Sheets → Email） |
| 資料交換 | JSON over HTTPS（`fetch` POST） |
| 金額格式 | `Intl.NumberFormat('zh-TW')`，預設 TWD |

```mermaid
flowchart LR
    A[使用者填寫表單] --> B[前端驗證 buildPayload]
    B -->|POST JSON| C[Make Webhook]
    C --> D[推論 API]
    D --> E[Google 試算表紀錄]
    D --> F[Email 通知使用者與業務]
    D -->|JSON 回應| G[normalizeResult]
    B -.未設定或失敗.-> H[內建示範模型 mockResponse]
    H --> G
    G --> I[顯示保費區間與建議]
```

## 專案架構目錄

```
insurance-premium-estimator/
├── index.html   # 頁面結構：Hero、預估表單、Make 流程說明、因子解析
├── style.css    # 版面與視覺樣式（響應式）
├── script.js    # 表單驗證、Webhook 呼叫、回應正規化、示範模型
├── LICENSE
└── README.md
```

## 關鍵技術實作細節

### 1. 回應正規化（`normalizeResult` / `extractCharges`）

推論服務的回傳格式不一定相同，因此先在 `charges` 或 `premium` 欄位中依序尋找 `lower/min/low/p10`、`upper/max/high/p90`、`point/mean/median` 等鍵值，找不到時再到最上層尋找 `prediction`、`estimate`。不確定度則接受 `uncertainty`（0–1）或 `confidence`，統一換算成「預估信心 %」。

### 2. 示範模型（`mockResponse`）

為了讓網站在沒有後端的情況下也能展示，內建一個可解釋的規則式估算：

```
base = (9000 + 年齡 × 130) × 地區係數 + max(0, BMI − 24) × 160
若吸菸：base × 1.45
base += 子女數 × 320
區間 = [base × 0.88, base × 1.12]
```

這組係數僅供介面展示，並非精算結果。

### 3. 載入狀態與錯誤處理

送出時停用按鈕並顯示 spinner，`finally` 區塊一定會還原狀態；Webhook 非 2xx 或回應不是 JSON 時會丟出例外，改以示範資料呈現並標示「示範結果（未連線）」。

## 資料來源與授權說明

**本專案不含任何真實投保資料**。表單資料僅在送出時傳給設定的 Webhook；未設定時完全在瀏覽器內計算，不會傳到任何伺服器。示範模型的係數為自行設定，僅用於展示介面流程。

## 量化成果與效能表現

| 項目 | 數值 |
|---|---|
| 輸入因子 | 6 項，皆有前端範圍驗證 |
| 可解析的金額欄位別名 | 下限 4 種、上限 4 種、單點 5 種 |
| 可解析的建議欄位別名 | 3 種（`recommendations` / `healthTips` / `messages`） |
| 外部相依 | 0 個 JavaScript 套件（僅 CDN 字型與圖示） |

## 快速開始

最快的方式是直接開啟[線上展示](https://03roger03.github.io/insurance-premium-estimator/)。若要在本機執行，不需安裝任何套件，直接用瀏覽器開啟即可：

```powershell
# 方式一：直接開啟
start index.html

# 方式二：以本機伺服器開啟（需安裝 Python）
python -m http.server 8000   # 然後瀏覽 http://localhost:8000
```

若要接上真正的 Make 流程，將 `script.js` 第 6 行的 `WEBHOOK_URL` 改成自己的 Webhook 網址。

## 結果圖表

<!-- 將截圖放到 docs/ 資料夾後，取消下面這行的註解：
![首頁與預估表單](docs/screenshot-form.png)
-->

## 授權

本專案採用 [MIT License](LICENSE)。Copyright (c) 2026 李基旗
