# 外食決策轉盤

- 雲端 App：（待填）
- GitHub Repo：（待填）

## 功能
用一句話設定預算、步行時間、類別、不吃辣，篩出候選店家，再用轉盤抽一家。

## 架構
```
使用者輸入
 → Responses API（提出 search_restaurants 呼叫）
 → check_args 檢查參數
 → 篩選 restaurants.csv
 → Responses API（說明結果）
 → SVG 轉盤（程式隨機抽選）
```

| 檔案 | 用途 |
|---|---|
| `app.py` | 全部程式 |
| `restaurants.csv` | 店家資料（目前為虛構範例） |
| `requirements.txt` | 套件版本 |
| `.env.example` | 金鑰設定範本 |
| `SPEC.md`、`期末驗收表.md`、`AI使用紀錄.md` | 規格、驗收、AI 使用說明 |

## 使用方式
本機執行：
1. `pip install -r requirements.txt`
2. 把 `.env.example` 複製成 `.env` 並填入金鑰
3. `streamlit run app.py`

部署：推到 GitHub，在 Streamlit Community Cloud 選 `app.py`，於 Secrets 填入（格式要有引號）：
```toml
OPENAI_API_KEY = "你的金鑰"
OPENAI_MODEL = "gpt-6-luna"
```

操作：輸入條件 → 按「篩選店家」→ 按「轉！」。

## 模擬模式
取消勾選「啟用 OpenAI API」後，改用簡單規則篩選，不需金鑰、不花費用。只認得「數字＋元／塊」、「數字＋分」、類別名稱、拉麵與不吃辣等固定說法，僅供測試畫面與流程。有設定金鑰時預設開啟。

## 限制
- 店家資料手動整理，不含即時營業時間
- 清單沒有的條件（例如「清淡」）無法篩選
- 類別只有 CSV 內的幾種，沒有「拉麵」這類細項，可能篩出整個大類或由模型判斷最接近的類別
- 模型對口語條件的理解可能出錯，請以候選清單為準
- 10 次上限在重新整理後歸零，需另在 OpenAI 後台設用量上限

## 成本估算
假設 `gpt-6-luna` 每百萬 token 輸入 US$0.10、輸出 US$0.50（2026/12/25 查詢，以官方定價頁為準）。
每題估 2 次呼叫、輸入約 2,000 與輸出約 600 token，約 US$0.0005；500 題約 US$0.25。token 數為估計值，請用後台實際用量修正。

## 金鑰安全
金鑰只放在本機 `.env` 與 Cloud 的 Secrets，不推上 GitHub。clone 後請在專案根目錄執行一次 `git config core.hooksPath .githooks`，可擋下含金鑰檔案的 commit。報告結束後移除 Cloud 上的金鑰或關閉 App。
