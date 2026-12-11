# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627020]
* **姓名**：[張峻毓]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[ Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [X] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [X] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [X] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [X] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [X] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。

---

本專案以 Docling 解析 PDF，將校規轉換為 Markdown，再使用 Regex 清理、切塊並輸出 JSON。

## Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：已設定 `.gitignore` 和 `.keep`。
- [x] **資料擷取與合併**：已完成 1-A / 1-B / 1-C 正則與範例斷言。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度**：已用 9 份真實 PDF 計算 TAR 與 chunk 長度中位數。
- [x] **語意品質（選修）**：已計算 Raw／Cleaned 的 Shannon 資訊熵中位數。
- [x] **觀測儀表板與指標**：已產生 4 拼圖並輸出根目錄 `metrics.json`。

## Week 10：關鍵字檢索與語意檢索

- [x] 使用 jieba 斷詞，完成 TF-IDF 與 BM25 關鍵字檢索。
- [x] 使用 `BAAI/bge-small-zh-v1.5` 句向量與 cosine 相似度完成語意檢索。
- [x] 以 10 個校規問題人工判斷 Top-3 是否命中正確條文：TF-IDF `hit@3 = 0.40`、BM25 `0.50`、dense `0.80`。
- [x] 完成兩個自訂問題與三題反思，並輸出 `week10_retrieval_comparison.json`。

### Week 10 新增檔案

- `notebooks/10_vector_similarity.ipynb`：7 個 TODO、檢索結果、人工判斷及反思，保留完整執行輸出。
- `week10_retrieval_comparison.json`：10 題三種方法的 Top-3、人工判斷、hit@3 與自訂問題。

### Week 10 執行方式

1. 執行 `pip install -r requirements.txt`。
2. 將老師提供的 `bge-small-zh-v1.5` 放在 `models/bge-small-zh-v1.5/`。
3. 從 `notebooks/` 執行 `10_vector_similarity.ipynb` 的 **Run All**。
4. `models/` 與 `data/embeddings/` 只留在本機，已由 `.gitignore` 排除。

### Week 12: Chunking Strategies & Vector Index
- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 | 0.75 | 0.79 |
  | B 固定長度+重疊 | 0.67 | 0.83 |
  | C 依條文(無標題) | 0.67 | 0.83 |
  | D 依條文+標題 | 0.71 | 0.88 |
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [ ] (選做) 改一個設定再比較一次

## 執行方式
1. 在專案資料夾安裝：`pip install -r requirements.txt`。
2. 放置原始 PDF 至 `data/raw/Academic_Affairs/` 等類別子資料夾。
3. 用 VS Code / Jupyter 開啟 `notebooks/01_Data_Ingestion.ipynb` 從頭執行並儲存，保留 3 項斷言輸出與 4 拼圖儀表板。
4. 執行時檔案撞名會詢問 `O` 覆蓋、`A` 追加或 `S` 略過；若無法輸入則安全略過。
5. 根目錄自動產出 `metrics.json`，並將數據填入 `DATA_REPORT.md`（第 9 週課堂報告）。

本次以本機 `data/raw/` 內 9 份校規 PDF 完成實測；原始 PDF、interim Markdown 與 processed JSON 依課程規定僅保留在本機，不上傳 GitHub。

## GitHub 提交
`git add .` → `git commit -m "完成 Week 08 資料前處理 (任務 1-A, 1-B, 1-C)"` → `git push`。
請確認 GitHub 上**沒有**原始 PDF、大量 interim Markdown 或 processed JSON。

### Week 14: RAG Pipeline

- [x] **檢索 R**：`retrieve` 使用 Week 12 策略 D 的索引取前 5 名。
- [x] **組合提示 A**：`build_prompt` 為 `embed_text` 加上來源編號，再組合條文與問題。
- [x] **生成 G**：用 Groq `openai/gpt-oss-120b` 根據檢索條文回答，並檢查引用與找不到的回覆。
- [x] **11 題測試**：答對 5 / 8，校規沒有時說找不到 3 / 3。
- [x] **自己出 3 題並查證**：依原文與引用條號核對結果，判定為錯誤、正確、找不到各一題。
- [x] （自學，12/27 前）Streamlit 網頁介面與[實際介面截圖](app/screenshot.png)。

使用專案的 `.venv` 開啟 `notebooks/week14/14_rag_pipeline.ipynb`。需備妥 Week 12 的切塊、索引和模型，以及 Week 13 的本機 `.env`。

從專案根目錄執行網頁介面。範例按鈕會將問題填入查詢欄，送出前可以編輯。

```powershell
pip install -r requirements.txt
streamlit run app/app.py --server.address 127.0.0.1
```

