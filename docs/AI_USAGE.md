# AI 使用說明

| 用途 | 工具 | 說明 |
|---|---|---|
| 題目建議與專案規劃 | ChatGPT、Claude | 依評分表挑選題目、規劃步驟 |
| 程式與文件草稿 | TODO 各組員填寫（例如 ChatGPT、Claude、Copilot） | TODO 說明各自如何修改與驗證 |
| Agent 執行時的模型 | Google Gemini（`gemini-3.1-flash-lite`，經 OpenAI 相容 API） | 只傳送虛構資料與政策條文 |

## 我們的檢查方式
- 程式經實際執行與單元測試驗證（`tests/test_services.py`、CI）。
- 評估數字來自實際執行輸出（`docs/evidence/eval_*.json`），不是 AI 估算。
- 文件內容由組員對照程式與證據逐項核對。
