# Candidemia 14-Day Mortality Prediction Challenge

本專案以 **念珠菌血症（Candidemia）患者 14 天死亡率預測** 為主題，透過多種機器學習分類器進行模型訓練與比較，評估不同演算法在臨床死亡風險預測任務中的表現。

專案主要目標是比較各分類器的預測準確程度，並建立一個可重現的資料處理、模型訓練與模型評估流程，作為醫療資料分析與機器學習分類任務的實作範例。

## 專案簡介

念珠菌血症是一種嚴重的侵襲性真菌感染，常見於重症、免疫功能低下、長期住院或使用侵入性醫療裝置的患者。由於此疾病可能造成較高的短期死亡風險，因此若能透過臨床資料建立預測模型，將有助於早期辨識高風險族群。

本專案將 14 天死亡率預測視為一個二元分類問題，並使用不同分類器進行訓練與比較，以找出較適合此任務的模型。

## 專案目標

* 建立 Candidemia 患者 14 天死亡率預測模型
* 比較不同機器學習分類器的預測表現
* 評估模型在醫療分類任務中的準確度與穩定性
* 建立資料前處理、模型訓練與評估的完整流程
* 提供後續模型優化與臨床風險預測研究的基礎

## 預測任務

| 項目   | 說明                           |
| ---- | ---------------------------- |
| 任務類型 | 二元分類 Binary Classification   |
| 預測目標 | 患者是否於 Candidemia 確診後 14 天內死亡 |
| 輸入資料 | 臨床資料、檢驗數值、病患基本資訊等            |
| 輸出結果 | 死亡 / 存活預測結果，或死亡風險機率          |
| 主要目的 | 比較不同分類器的預測準確程度               |

## 使用技術

本專案主要使用 Python 進行資料處理與模型訓練，使用到的套件包括：

* pandas
* NumPy
* SciPy
* scikit-learn
* openpyxl


## 實作的分類模型與集成方法

本專案實作並比較了以下機器學習模型與集成學習 (Ensemble Learning) 策略：

* Logistic Regression (邏輯迴歸)
* Bagging (裝袋法，基底模型為決策樹)
* Random Forest (隨機森林)
* Extra Trees (極度隨機樹)
* AdaBoost (適應性提升)
* Gradient Boosting (梯度提升機)
* Soft Voting (軟投票集成)
* Stacking (堆疊法集成)

## 專案流程

```text
資料匯入
   ↓
資料清理與前處理
   ↓
特徵選擇 / 特徵工程
   ↓
切分訓練集與測試集
   ↓
建立多種分類器
   ↓
模型訓練
   ↓
模型預測
   ↓
比較各分類器表現
   ↓
輸出評估結果
```

## 模型評估指標

為了比較不同分類器的表現，本專案可使用以下評估指標：

* F1_score 
* MCC
* AUROC


## 專案結構

本專案目前的資料夾與程式碼架構如下：

```text
Candidemia-14-Day-Mortality-Prediction-Challenge/
├── README.md              # 專案說明文件
├── requirements.txt       # Python 套件需求清單
├── cv_results.xlsx        # 交叉驗證結果產出
├── data/                  # 訓練與測試資料集
└── code/                  # 核心程式碼
    ├── data_io.py         # 資料讀取與前處理
    ├── models.py          # 模型定義與超參數設定
    ├── evaluation.py      # 模型訓練與評估 (Cross-validation)
    ├── run_all.py         # 執行所有模型訓練與交叉驗證的主程式
    ├── predict_test.py    # 產生最終測試集預測結果
    ├── results_io.py      # 儲存評估結果與工具
    └── environment_notes.txt # 執行環境與指令筆記
```

## 安裝方式

### 1. 建立虛擬環境

```bash
python -m venv venv
```

Windows：

```bash
venv\Scripts\activate
```

macOS / Linux：

```bash
source venv/bin/activate
```

### 2. 安裝套件

```bash
pip install -r requirements.txt
```

## 使用方式

### 執行交叉驗證 (Cross-validation)

如需重新訓練模型並產生 5-fold stratified cross-validation 的評估結果，請執行：

```bash
python code/run_all.py
```
此程式將讀取 `data/` 下的訓練資料，進行評估並將結果寫入至根目錄下的 `cv_results.xlsx`。

### 產生測試集預測結果

若有新的測試集資料且需產生最終預測結果，請執行：

```bash
python code/predict_test.py
```
（請確認 `test_X.xlsx` 路徑設定正確，預設會讀取 `data/test_X.xlsx` 並產生對應的 `Results.xlsx` 檔案。）

## 輸出結果

模型訓練完成後，自動生成的 Excel 檔案將包含各分類器的評估結果（包括 Mean 與 Standard Deviation），例如：

| Model | F1_mean | F1_std | mcc_mean | mcc_std | AUROC_mean |
| --- | ---: | ---: | ---: | ---: | ---: |
| LogisticRegression | ... | ... | ... | ... | ... |
| RandomForest | ... | ... | ... | ... | ... |
| Stacking | ... | ... | ... | ... | ... |
| SoftVoting | ... | ... | ... | ... | ... |
