# AGENTS.md

## 專案
電商退換貨判定 Agent（Python 3.12）。Gemini（OpenAI 相容 API）＋自建 MCP server（官方 `mcp` SDK）＋ChromaDB 政策檢索。所有資料為模擬資料。

## 檔案
- `agent.py`：Agent loop（`MAX_STEPS = 10`）、系統提示詞、人工確認
- `mcp_server.py`：MCP 工具 `get_order`、`calculate_return_days`、`create_return_request`
- `rag.py`：讀 `policies/return_policy.md`，以 `## Pxx` 分段，TF-IDF 向量存入 ChromaDB，回傳 top 3 並附來源編號
- `evaluate.py`：跑 `data/evaluation.json` 的 10 題，輸出逐題結果 JSON
- `tests/test_services.py`：MCP 與 RAG 測試（不需 API Key）
- `docs/evidence/`：截圖與評估輸出

## 指令
- 啟動：`docker compose up`；互動：`docker compose exec agent python agent.py`
- 測試：`docker compose exec agent python -m unittest discover -s tests -v`
- 評估：`python evaluate.py --output docs/evidence/eval_after.json`（需 `GEMINI_API_KEY`，每題間隔 5 秒）

## 規則
- 不得移除 `MAX_STEPS`，也不得移除 `create_return_request` 前的人工確認（在 `agent.py` 以程式強制，不靠提示詞）。
- 不得提交 `.env` 或任何金鑰。
- 修改提示詞、政策或程式後，必須重跑評估並更新 `docs/EVAL.md`。不得為了通過而修改 `data/evaluation.json` 的題目或判分條件，除非在 `docs/EVAL.md` 說明原因與前後差異。
- 新增 MCP 工具時，寫入類工具必須加入人工確認。
