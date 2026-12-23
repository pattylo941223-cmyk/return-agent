# return-agent：可自我改進的電商退換貨判定 AI Agent

輸入退貨問題，Agent 會檢索公司退貨政策（附條款編號引用）、查詢模擬訂單、計算退貨期限；若使用者要求建立退貨單，必須先經人工輸入 Y 確認。
企業情境：電商客服。所有資料皆為虛構的模擬資料。

## 啟動
1. 複製 `.env.example` 為 `.env`，填入自己的 Gemini API Key（`.env` 已被 `.gitignore` 排除，請勿上傳）。
2. 啟動：
   ```sh
   docker compose up
   ```
3. 另開終端機進入互動：`docker compose exec agent python agent.py`
4. 測試：`docker compose exec agent python -m unittest discover -s tests -v`（不需 API Key）
5. 評估：`python evaluate.py`（需 API Key，輸出 `docs/evidence/eval_after.json`）

詳細步驟見 [docs/S4.md](docs/S4.md)。

## 架構圖
```mermaid
flowchart LR
  U[使用者問題] --> R[rag.py 政策檢索\nTF-IDF 向量 + ChromaDB top 3]
  P[(policies/return_policy.md)] --> R
  R -->|政策條文與編號| A[agent.py Agent Loop\n步數上限 10]
  A <--> L[Gemini\nOpenAI 相容 API]
  A <-->|MCP stdio| M[mcp_server.py 自建 MCP Server]
  M --> T1[get_order 唯讀]
  M --> T2[calculate_return_days 唯讀]
  M --> T3[create_return_request 寫入]
  T3 -. Python 程式要求人工 Y/N .-> H[人工確認]
  T3 --> F[(data/returns.jsonl)]
```

## 評分對照
| 項目 | 證據 |
|---|---|
| S1 Agent 與工具 | [agent.py](agent.py)（agent loop、`MAX_STEPS = 10`、危險工具人工確認）、[mcp_server.py](mcp_server.py)（3 個 MCP 工具）、[tests/test_services.py](tests/test_services.py)；截圖：[Agent Loop](docs/evidence/S1_agent_loop.png)、[MCP 工具](docs/evidence/S1_mcp_tools.png)、[人工確認：同意](docs/evidence/S1_confirm_yes.png)、[人工確認：拒絕](docs/evidence/S1_confirm_no.png) |
| S2 RAG 與評估 | [rag.py](rag.py)、[policies/return_policy.md](policies/return_policy.md)、[data/evaluation.json](data/evaluation.json)（10 題）、[evaluate.py](evaluate.py)；改進前 70%：[eval_before.json](docs/evidence/eval_before.json)；截圖：[RAG 檢索](docs/evidence/S2_rag.png)、[RAG 搭配 Agent](docs/evidence/S2_rag_agent.png)、[改進前評估](docs/evidence/S2_eval_before.png) |
| S3 自我改進 | [docs/EVAL.md](docs/EVAL.md)：70%（7/10）→ 90%（9/10）；[eval_after.json](docs/evidence/eval_after.json)；截圖：[改進後 90%](docs/evidence/S3_eval_after.png) |
| S4 容器化與 CI | [compose.yaml](compose.yaml)、[Dockerfile](Dockerfile)、[.github/workflows/ci.yml](.github/workflows/ci.yml)、[docs/S4.md](docs/S4.md)；截圖：[docker compose up](docs/evidence/S4_docker_up.png)、[CI 綠燈](docs/evidence/S4_ci_green.png) |
| S5 文件 | 本 README、[docs/GOVERNANCE.md](docs/GOVERNANCE.md)、[AGENTS.md](AGENTS.md)、[docs/AI_USAGE.md](docs/AI_USAGE.md)、[CONTRIBUTIONS.md](CONTRIBUTIONS.md) |
| S6 發表 | [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) |
| 加分項目 | 安全：[Trivy 映像掃描](.github/workflows/ci.yml)（結果 0 個 HIGH／CRITICAL 弱點），截圖：[掃描結果](docs/evidence/trivy_scan.png)；K8s：[k8s/](k8s/) manifest，CI 的 `k8s` job 通過 `kustomize build` 與 `kubeconform`，截圖：[CI 結果](docs/evidence/k8s_ci.png) |

## Kubernetes
`k8s/` 內有 Deployment 與 kustomization，CI 會執行 `kustomize build` 與 `kubeconform` 驗證。金鑰不放在 repo，需自行建立 Secret：

    kubectl create secret generic return-agent-secret --from-literal=GEMINI_API_KEY=你的金鑰

本專案只驗證 manifest 格式，沒有實際部署到叢集。Agent 是互動式終端程式（`stdin`、`tty`），不是常駐服務。

## 已知限制
- 第 3 題改進後仍未通過：回答語意正確，但評估採逐字比對，期望字串與政策原文用字不同。詳見 [docs/EVAL.md](docs/EVAL.md)。
- 評估集僅 10 題，且改進與測試使用同一份題目，只能看趨勢。
- `create_return_request` 本身不檢查資格，資格判斷依賴模型與提示詞（見治理說明）。
