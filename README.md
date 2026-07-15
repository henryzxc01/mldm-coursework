# 機器學習與醫療資料探勘課程作業 (MLDM Coursework)

本儲存庫 (Repository) 包含了機器學習與醫療資料探勘相關的實作專案與作業。這些專案循序漸進地涵蓋了從醫療資料前處理、抽樣策略實驗，到建立特定疾病風險預測模型的完整資料科學與機器學習流程。

## 📂 專案列表

本儲存庫包含以下三個子專案，各自針對不同的機器學習主題與任務：

### 1. [HW_A1_Medical_Preprocessing](./HW_A1_Medical_Preprocessing/)
**MIMIC-III Medical Data Preprocessing & EDA (醫療資料前處理與探索性分析)**
* **說明**：針對 MIMIC-III 臨床資料庫進行探索性資料分析 (EDA) 與資料清洗。專案涵蓋了缺失值處理、資料型態轉換、特徵工程，最終建立起從原始雜亂資料到模型可用資料 (Model-ready Data) 的標準化前處理工作流程。
* **重點技術**：Python, Pandas, Scikit-Learn, 資料清洗與視覺化

### 2. [HW_A2_Stratified_Sampling](./HW_A2_Stratified_Sampling/)
**機器學習實驗：MIMIC3C 資料集上的分層抽樣研究**
* **說明**：探討「分層抽樣 (Stratified Sampling)」與隨機抽樣對機器學習模型效能與穩定性的影響。實驗針對院內死亡率預測任務，在不同資料規模下，比較兩者在多種模型（如 RandomForest, SVM, DecisionTree 等）上的表現差異與實驗設計。
* **重點技術**：抽樣策略評估, 多模型交叉比對, 實驗分析與成效評估

### 3. [HW_A3_Candidemia_Prediction](./HW_A3_Candidemia_Prediction/)
**Candidemia 14-Day Mortality Prediction Challenge (念珠菌血症 14 天死亡率預測)**
* **說明**：一個以真實臨床情境出發的二元分類任務。專案透過多種機器學習分類器進行訓練與比較，目標是建立能早期預測 Candidemia 患者在確診後 14 天內死亡風險的機器學習模型。
* **重點技術**：二元分類預測, 醫療風險評估模型, 模型訓練與驗證流程

## 🛠️ 環境建置與執行方式

每個子專案皆可作為獨立的工作區運作，並附帶各自的說明文件。若要執行或檢視個別專案：

1. **進入對應的專案目錄**：
   ```bash
   cd HW_A1_Medical_Preprocessing  # 或其他專案目錄
   ```
2. **安裝環境依賴**：
   每個目錄下皆附有專屬的 `requirements.txt` 檔案，建議使用虛擬環境 (Virtual Environment) 進行安裝：
   ```bash
   pip install -r requirements.txt
   ```
3. **查閱詳細說明**：
   請參閱各專案目錄下專屬的 `README.md`，裡面提供詳細的資料集取得方式、檔案結構及執行步驟說明。

## 📝 備註

* 專案內使用的資料集（如 MIMIC-III demo data 等）可能涉及隱私及授權考量，相關 `.csv` 等資料檔已透過 `.gitignore` 排除。請依各專案 `README.md` 中的指示，自行下載資料集並放置於對應的 `data/` 目錄中以利程式順利執行。
