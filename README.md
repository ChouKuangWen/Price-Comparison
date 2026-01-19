# 比價小幫手 Price Comparison Helper Linebot

## 專案概述
**Price Comparison Helper Linebot** 是一款整合 Web 爬蟲技術與 LINE 互動介面的比價工具。
使用者無需手動切換多個電商平台，僅需透過 LINE 輸入商品名稱與價格區間，系統即可自動採集 **飛比比價網** 數據，並產出視覺化價格分佈圖表，協助使用者做出快速且準確的購買決策。

---

## 使用技術

- **後端框架：** Python Flask（Webhook 與 API 處理）
- **通訊整合：** LINE Messaging API、LIFF（LINE Front-end Framework）
- **數據採集：** Requests、BeautifulSoup（自動化網頁爬蟲）
- **資料視覺化：** Matplotlib（動態生成價格分析圖）
- **第三方 API 整合：**
  - **Imgur API：** 圖表雲端託管，減輕伺服器頻寬負擔
  - **TinyURL API：** 縮短導購網址，提升訊息可讀性
- **非同步處理：** Asyncio（提升爬蟲與 I/O 任務效能）

---

## 目錄結構
```
Price-Comparison-Helper-Linebot/
├── crawler.py              # 核心爬蟲模組：負責飛比網數據採集與清洗
├── main.py                 # Flask 入口程式：處理 Webhook 路由、LIFF 提交與安全性驗證
├── templates/
│   └── ccClub2024Spring_linebot.html   # LIFF 內嵌網頁模板 (HTML/JS)
├── visualization.py        # 視覺化模組：負責長條圖繪製與 Imgur API 串接
├── requirements.txt        # 環境依賴清單
└── .env.example            # 環境變數範例 (Secret Management 範本)
```
---

## 核心功能與技術實作

### 1. 智慧參數查詢（LIFF 整合）
- **功能：**  
  使用者透過 LINE 圖文選單開啟 **LIFF 內嵌網頁表單**，輸入商品名稱與價格範圍。
- **技術亮點：**  
  - 解決傳統 Bot 難以輸入複雜參數的限制  
  - 使用前端 JavaScript `fetch` 將 JSON 資料送至後端 `/submit` API

---

### 2. 資料視覺化分析（Price Analytics）
- **功能：**  
  擷取 PChome、蝦皮、MOMO 等平台中最優惠的前十筆商品價格。
- **技術亮點：**  
  - 使用 **Matplotlib** 即時產生價格長條圖  
  - 上傳至 **Imgur API** 後再回傳圖片連結至 LINE

---

### 3. 優惠券自動化引導
- **功能：**  
  提供各大購物平台的快速導購入口。
- **技術亮點：**  
  - 使用 LINE **Quick Reply**  
  - 根據使用者選擇的平台，動態回傳對應優惠連結

---
## 系統流程圖
> （可使用 Mermaid 補上流程圖，提升專業度）

```mermaid
flowchart TD
    A[使用者 LINE 輸入] --> B[LIFF 表單]
    B --> C[Flask API 接收參數]
    C --> D[爬蟲擷取飛比比價資料]
    D --> E[Matplotlib 產生圖表]
    E --> F[Imgur 上傳圖片]
    F --> G[LINE 回傳價格分析結果]
```
---

## 目錄結構
```
Price-Comparison-Helper-Linebot/
├── crawler.py              # 負責抓取飛比網站資料
├── main.py                 # Flask 主程式
├── templates/
│   └── ccClub2024Spring_linebot.html   # 內嵌網頁模板
├── visualization.py        # 長條圖繪製與上傳功能
├── requirements.txt        # 套件安裝清單
├── .env.example            # 環境變數設定範例
├── README.md
└── 比價小幫手.pdf           # 專案介紹簡報
```
---
## 系統安全性與維運細節

### 環境變數管理
- 使用 `os.getenv()` 讀取敏感資訊（如 LINE Token、API Key）
- 避免金鑰寫死於程式碼中，符合正式環境安全性規範

### 資源自動釋放
- 圖表成功上傳至 Imgur 後，即呼叫 `os.remove()` 刪除伺服器暫存檔案
- 防止磁碟空間長期累積造成資源浪費

### 異常處理機制
- **Webhook 簽章驗證**
  - 使用 `InvalidSignatureError` 防止偽造請求
- **錯誤捕捉與回應**
  - 使用 `try-except` 捕捉爬蟲與第三方 API 連線錯誤
  - 回傳友善錯誤訊息，提升使用者體驗與系統穩定性

---

## 運作演示

| LIFF 查詢介面 | 價格分析圖回傳 | 優惠券快速選單 |
| :---: | :---: | :---: |
| ![LIFF UI](https://drive.google.com/uc?export=view&id=1CBqIt9aEkEaJ0SHi5dRFDXKtaAoQeT2g) | ![Price Chart](https://drive.google.com/uc?export=view&id=126yhqP-otzhMluCU-9jZh4gLpCmye3i5) | ![Quick Reply](https://drive.google.com/uc?export=view&id=1yKFg0gbgLUHmqfvsN3hKMX1AoQqmY8Mz) |


---

## 安裝與啟動

### 複製專案
```bash
git clone https://github.com/ChouKuangWen/Price-Comparison-Helper-Linebot.git
cd Price-Comparison-Helper-Linebot
```
### 安裝依賴套件
```bash
pip install --upgrade pip
pip install -r requirements.txt
```
### 環境變數設定
```bash
cp .env.example .env
```
請編輯 .env 檔案，填入以下必要資訊：
YOUR_LINE_CHANNEL_ACCESS_TOKEN=你的AccessToken
YOUR_LINE_CHANNEL_SECRET=你的ChannelSecret
YOUR_LIFF_ID=你的LIFF_ID
YOUR_IMGUR_CLIENT_ID=你的ClientID
YOUR_IMGUR_CLIENT_SECRET=你的ClientSecret


### 啟動服務
```bash
python main.py
```
Note: 在本地開發時，若需對外網開放 Webhook，建議配合 ngrok 使用，並將 https 網址填入 LINE Developer Console。

---
##  運作圖
![圖1](https://drive.google.com/uc?export=view&id=1_QSuJh5bfLXPpFAi-UBjMu2jIGSepBJ1)
*圖 1：點選 Linebot 商品查詢圖文選單*

![圖2](https://drive.google.com/uc?export=view&id=1CBqIt9aEkEaJ0SHi5dRFDXKtaAoQeT2g)
*圖 2：輸入商品名稱與價格範圍*

![圖3](https://drive.google.com/uc?export=view&id=1vAvEY5_5qgPMiEemJRc7CqMv89a5pTyu)
*圖 3：送出後觸發爬蟲查詢飛比比價資料*

![圖4](https://drive.google.com/uc?export=view&id= 1Il3Ql9tSIfHyTqdc7ivgJjM6dLPErFFm)
*圖 4：回傳價格最低的三筆商品資訊*

![圖5](https://drive.google.com/uc?export=view&id=1dt3hQxszeatT3KSF6ogxZA8QBYsscpj-)
*圖 5：點選 Linebot 圖表分析圖文選單*

![圖6](https://drive.google.com/uc?export=view&id=1PytMMrAHNbGujM-1xS3YKYqD8aAXXGLc)
*圖 6：輸入商品名稱與價格範圍*

![圖7](https://drive.google.com/uc?export=view&id=126yhqP-otzhMluCU-9jZh4gLpCmye3i5)
*圖 7：回傳前十低價格長條圖*

![圖8](https://drive.google.com/uc?export=view&id=1uq-xFDw4-LLiJoJIPjGN2a9LN_I9k7hE)
*圖 8：價格長條圖*

![圖9](https://drive.google.com/uc?export=view&id=1yKFg0gbgLUHmqfvsN3hKMX1AoQqmY8Mz)
*圖 9：點選 Linebot 優惠券圖文選單*

![圖10](https://drive.google.com/uc?export=view&id=13WtBS6puU549MnriwPQPv2ao1-OT_Sty)
*圖 10：選擇店商平台*


=======

