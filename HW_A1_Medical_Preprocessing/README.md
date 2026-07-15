# MIMIC-III Medical Data Preprocessing & EDA
*(MIMIC-III 醫療資料前處理與探索性分析)*

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/pandas-2.0.3-150458.svg)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.3.0-F7931E.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)

本專案旨在透過 Python、Pandas、Scikit-Learn 等工具，針對原始醫療數據進行清洗與結構化處理，以確保資料品質與正確性。專案中包含基礎的探索性資料分析（EDA），從雜亂的資料中提取具臨床與業務代表性的關鍵指標，最終建立起從資料導入到結果產出的標準化機器學習前處理工作流程。

## 📊 資料集簡介

**Kaggle 資料集來源:** [MIMIC-III Clinical Database Demo](https://www.kaggle.com/datasets/drscarlat/mimic3c)

本資料集包含 **58,976 筆**住院紀錄與 **28 個特徵欄位**，涵蓋病患的基本生理特徵、社會經濟狀態、入院類型、診斷與處置代碼、檢驗次數等。預測的主要目標變數為 **`ExpiredHospital`**，即標記患者是否在院內死亡（`1` 為死亡，`0` 為存活）。

## 📂 專案目錄結構

```text
project_root/
├── data/
│   └── mimic3c.csv             # 原始輸入醫療資料檔 (請從 Kaggle 下載後放置於此)
├── output/                     # 自動生成：存放前處理完畢的模型就緒資料集 (df_model_ready.csv)
├── A1.ipynb                    # 資料探索與前處理的 Jupyter Notebook 原始碼
├── A1.md                       # 專案詳細的分析報告與決策說明
├── requirements.txt            # 專案所需 Python 套件清單
└── README.md                   # 專案說明文件 (本文件)
```

## 🛠️ 環境建置與執行

1. **複製專案到本地端 (Clone the repository)**
   ```bash
   git clone <repository-url>
   cd HW_A1_Medical_Preprocessing
   ```

2. **建立虛擬環境 (建議使用 venv 或 conda)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows 使用者請輸入: venv\Scripts\activate
   ```

3. **安裝依賴套件**
   ```bash
   pip install -r requirements.txt
   ```
   *(註：若您需要執行 Notebook，可能還需要額外安裝 `jupyter` 套件: `pip install jupyter`)*

4. **下載原始資料**
   請至 [Kaggle MIMIC-III Demo](https://www.kaggle.com/datasets/drscarlat/mimic3c) 下載 `mimic3c.csv`，並放置於 `data/` 目錄中。

5. **執行分析**
   啟動 Jupyter Notebook，並執行 `A1.ipynb` 來重現所有的探索性分析與資料前處理步驟：
   ```bash
   jupyter notebook A1.ipynb
   ```

## 💡 探索性分析 (EDA) 核心發現

1. **高度不平衡的目標變數**: 
   整體的院內死亡率約為 **9.93%**。未來在建立分類預測模型時，必須使用分層抽樣 (Stratified Sampling)，並建議採用類別權重調整 (Class Weighting)、SMOTE 或 Focal Loss 處理，指標評估應優先使用 F1-Score 或 ROC AUC。
2. **急診 (EMERGENCY) 為最高風險族群**: 
   急診入院的死亡率高達 **12.92%**，相對於常規預約入院 (2.56%) 顯著較高，證明 `admit_type` 是極具預測力的關鍵特徵。
3. **長尾效應與極端值**: 
   住院天數 (`LOSdays`) 有 8.14% 超出統計上限，醫療處置互動次數 (`TotalNumInteract`) 也有 5.07% 為離群值。這些極端數值反映了真實重症患者的樣貌，為極具業務價值的特徵。
4. **隱性缺失值問題**: 
   許多類別欄位（如 `marital_status`、`religion`、`ethnicity`）使用了特定字串（例如 `UNKNOWN/NOT SPECIFIED`）來表示未知。在特徵工程中需將這些字串統一視為缺失值處理。

## ⚙️ 資料前處理與特徵工程策略

為確保資料能直接餵入後續的機器學習套件，本專案實作了以下前處理流程：

- **缺失值處理 (Imputation)**: 連續型變數缺失使用「中位數」穩健填補，類別型變數缺失則依比例使用「眾數」填補，或直接捨棄無效欄位。
- **數值變數轉換**: 針對高度右偏的計數型變數（如檢測次數等），先使用 `np.log1p()` 進行對數轉換，再以 `StandardScaler` 將其縮放為平均值 0、標準差 1。
- **類別變數編碼 (Encoding)**: 
  - **低基數 (Low Cardinality)** (如性別、入院類型): `One-Hot Encoding`
  - **高基數 (High Cardinality)** (如數以千計的診斷與處置代碼): `Frequency Encoding`，以避免產生維度災難與 Overfitting。
- **特徵建構 (Feature Construction)**:
  - **`resource_intensity`** (醫療資源密集度) = `TotalNumInteract / (LOSdays + 1)`
  - **`complexity_score`** (臨床複雜度分數) = `NumDiagnosis + NumProcs`
  - **`long_LOS_flag`** (長期住院警示) = 若 `LOSdays > 7` 則設為 1，否則為 0
- **特徵降維 (Dimensionality Reduction)**: 
  將 11 個存在高度共線性的醫療事件計數欄位，利用 **主成分分析 (PCA)** 降維至 2 個主成分 (`PCA_Count_1`, `PCA_Count_2`)。

## 🎯 產出結果

Notebook 執行完畢後，將於 `output/` 目錄生成最終模型就緒的資料集 (`df_model_ready.csv`)。
- **總筆數**: 58,976 筆
- **總欄位數**: 98 欄 (包含所有數值特徵與 One-Hot Encoding 展開後的布林特徵)
- **資料品質**: **0 個缺失值**，可直接串接 Scikit-learn 的模型 (如 Logistic Regression, Random Forest, XGBoost 等) 進行訓練。

## 📝 更多細節
關於每一項資料分析背後的詳細業務意義與臨床解釋，請參閱專案中的 `A1.md` 報告與 `A1.ipynb` 筆記本。