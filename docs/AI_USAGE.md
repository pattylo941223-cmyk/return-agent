# AI 使用說明

| 用途 | 工具 | 說明 |
|---|---|---|
| 題目建議與專案規劃 | ChatGPT、Claude | 依評分表挑選題目、規劃步驟 |
| 程式初版（Agent Loop、MCP Server、RAG） | 游芷綾：ChatGPT（可換成實際工具） | 實際執行並以單元測試與 10 題評估驗證，保留評估前後結果 |
| 評估改進與容器化（S3、S4） | 陳柔安：ChatGPT（可換成實際工具） | 在 Codespaces 執行 docker compose 與 GitHub Actions，並以逐題結果核對數字 |
| 文件、demo 腳本與證據整理（S5、S6） | 駱沛廷：Claude | 依實際程式與執行結果修改文件，並在本機重新執行 demo 驗證 || Agent 執行時的模型 | Google Gemini（`gemini-3.1-flash-lite`，經 OpenAI 相容 API） | 只傳送虛構資料與政策條文 |

## 我們的檢查方式
- 程式經實際執行與單元測試驗證（`tests/test_services.py`、CI）。
- 評估數字來自實際執行輸出（`docs/evidence/eval_*.json`），不是 AI 估算。
- 文件內容由組員對照程式與證據逐項核對。
