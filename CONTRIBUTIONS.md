# 組員貢獻

| 組員 | GitHub | 負責項目 | 具體內容 | 依據 |
|---|---|---|---|---|
| S13490040 游芷綾 | lina1006111 | S1 Agent 與工具、S2 RAG 與評估 | 實作 Agent Loop（步數上限、危險工具人工確認）與自建 MCP Server；建立退貨政策向量檢索（ChromaDB）與 10 題評估集，取得改進前基準正確率 | 提交 `d959fae` |
| S13490001 陳柔安 | alana-ch24 | S3 自我改進、S4 容器化與 CI | 分析評估失敗案例並調整系統提示詞，完成改進前後比較（70% → 90%）；建立 Dockerfile、Docker Compose 與 GitHub Actions 自動化測試 | 提交 `22725df` |
| S13490017 駱沛廷 | pattylo941223-cmyk | S5 文件、S6 發表、加分項目 | 撰寫 README（啟動步驟、系統架構圖、評分對照）、治理說明（工具權限、風險、紀錄）、AGENTS.md、AI 使用說明；設計 demo 流程與 Q&A 準備；整理證據檔案並建立發布版本；導入 Trivy ；建立 K8s manifest 並於 CI 通過 kustomize build 與 kubeconform 驗證映像弱點掃描並納入 CI | 本 repo 之文件與 `docs/DEMO_SCRIPT.md` |
