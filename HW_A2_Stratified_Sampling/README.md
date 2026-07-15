# 機器學習實驗：MIMIC3C 資料集上的分層抽樣研究

本專案旨在探討分層抽樣（Stratified Sampling）對模型效能與穩定性的影響，並與老師發布之 W7_20260416 報告進行跨領域的驗證與延伸。

## 1. 實驗架構與設定
- **目標變數**：`ExpiredHospital` (院內死亡)。
- **採用方案**：**方案 A** (使用 HW1 處理後之 `df_model_ready.csv`)。
- **實驗變數**：
    - 資料規模 (`n`)：100, 500, 6000
    - 重複次數 (`seeds`)：20
    - 抽樣策略：Stratified vs. Random
- **模型清單**：DecisionTree, KNN, LogisticRegression, SVM, MLP, RandomForest, NaiveBayes

## 2. 環境需求
本實驗建議在 Python 3.10+ 環境下執行，所需套件請安裝 `requirements.txt`

## 3. 檔案路徑與目錄結構
請確保專案目錄下具備以下結構：
.
├── data/
│   └── df_model_ready.csv    # 實驗資料集
├── output/                   # 實驗結果與分析表
├── A2.md                     # 實驗報告
├── A2.ipynb
├── DEBUG_LOG.md              # 除錯紀錄
├── README.md                 # 本檔案
└── requirements.txt          # 環境依賴

## 4. 執行步驟
環境部署：執行 pip install -r requirements.txt。

執行實驗：運行 A2.ipynb。程式將依照 SIZE_GRID 設定，自動產出 output/ 目錄下的所有分析表格與圖表。
