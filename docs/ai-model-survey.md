# 瑕疵定位模型選型

> 狀態：待審查｜對應 issue：#4｜調查與實測日期：2026-12-31
> 結論供 #6（本地推論服務）使用。瑕疵類型與標註格式見 #5。

## 1. 結論

- **建議 #6 採用物件偵測，模型用 RF-DETR Small**：直接輸出框、推論快、顯存需求低，程式與權重為 Apache 2.0。
- **目前準確度還不能直接上線**：用公開資料訓練後，50 張測試圖的 AP50 只有 0.184，框出的結果約每 5 個有 1 個正確。只適合當「建議」，必須由審圖者確認。
- **免訓練的開放詞彙偵測不建議採用**：Grounding DINO 在同一批圖的 AP50 為 0.087，而且比較慢。
- **準確度的關鍵是標註資料，不是換模型**。建議先縮小到手部、臉部、文字三類，用團隊自己的圖標註後再訓練。

#6 可以先依「輸入圖片，輸出框、類型、信心值」的介面開工，之後換權重不影響介面。

## 2. 候選做法比較

| 做法 | 代表模型 | 能否定位瑕疵 | 公開準確度 | 需要的標註 | 速度與顯存 | 授權 |
|---|---|---|---|---|---|---|
| 物件偵測（通用，需微調） | [RF-DETR Small](https://github.com/roboflow/rf-detr) | 可，輸出框 | COCO AP50:95 53.0（一般物件，非瑕疵） | 框 | 官方 3.5 ms（T4、TensorRT）；本次實測見第 3 節 | Apache 2.0 |
| 物件偵測（通用，需微調） | [YOLO26s](https://docs.ultralytics.com/models/yolo26/) | 可，輸出框 | COCO AP50:95 48.6（一般物件，非瑕疵） | 框 | 參數 9.5M，比 RF-DETR Small（32.1M）小；未實測 | AGPL-3.0 |
| 物件偵測（人體瑕疵專用） | [HADM](https://github.com/wangkaihong/HADM) | 可，限人體部位 | 論文 AP50：手 74.5、臉 53.4、手臂 28.9、腿 28.1 | 已訓練；資料集超過 37,000 張 | 主幹為 EVA-02-L，較大；未實測 | repo 沒有授權檔 |
| 分割 | [PAL4VST](https://github.com/owenzlz/PAL4VST) | 可，輸出像素遮罩，不分類型 | 本文件未取得可直接比較的數字 | 像素遮罩，標註成本最高 | Swin-L 主幹；未實測 | repo 沒有授權檔 |
| 開放詞彙偵測 | [Grounding DINO tiny](https://huggingface.co/IDEA-Research/grounding-dino-tiny) | 以文字提示找物件，不是為瑕疵設計 | COCO 零樣本 AP 52.5（模型卡，一般物件） | 不需要 | 本次實測見第 3 節 | Apache 2.0 |
| 標籤／美學分數（輔助） | [WD Tagger v3](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3)、[Aesthetic Predictor](https://github.com/christophschuhmann/improved-aesthetic-predictor) | **不可**，只給整張圖的標籤或分數 | 不適用 | 不需要 | 未實測 | Apache 2.0 |

公開數字來自不同資料集，不能跨列直接比較。

授權的影響：

- **AGPL-3.0（YOLO）**：透過網路提供服務時，可能需要公開整個應用程式的原始碼，或另購商業授權。RF-DETR 沒有這個限制，COCO 準確度也較高。
- **沒有授權檔（HADM、PAL4VST）**：預設不能視為可自由使用。HADM 的手部成績最好，若要採用，須先取得作者同意。

## 3. 實測

### 3.1 設定

| 項目 | 內容 |
|---|---|
| 測試圖 | 50 張 AI 生成圖，427 個人工標註瑕疵，來自 [X-AIGD-demo](https://huggingface.co/datasets/Coxy7/X-AIGD-demo) 的 `labeled_test`（65 張，以固定亂數種子取 50 張） |
| 訓練資料 | [X-AIGD](https://huggingface.co/datasets/Coxy7/X-AIGD) `labeled_train` 918 張：825 張訓練（4,894 個框）、93 張驗證，依來源圖切分，三組互不重疊 |
| 標註處理 | 多邊形轉成外接矩形；7 種瑕疵合併成單一類別 `defect` |
| Grounding DINO tiny | 不訓練；提示詞 `deformed hand. extra fingers. distorted face. extra limb. broken object. garbled text. blurry artifact.` |
| RF-DETR Small | 從 COCO 權重微調，批次 4、學習率 1e-4；採驗證集最佳權重（第 8 輪）。原訂 25 輪，因第 8 輪後驗證分數未再提升，在第 21 輪停止 |
| 信心門檻 | 各模型在驗證集上選 F1（IoU 0.3）最高的值，再套用到測試圖 |
| 環境 | RTX 4060 Ti 16GB、Windows 11、PyTorch 2.11（CUDA 12.8）、transformers 5.27.1、rfdetr 1.14.3 |

### 3.2 結果

| 指標（50 張測試圖） | Grounding DINO tiny | RF-DETR Small（微調） |
|---|---:|---:|
| AP50 | 0.087 | **0.184** |
| AP50 的 95% 信賴區間（重抽樣 400 次） | 0.063–0.118 | 0.141–0.233 |
| AP30（放寬框的重疊要求） | 0.135 | **0.276** |
| 精確率（IoU 0.5） | 14.4% | **22.1%** |
| 召回率（IoU 0.5） | 15.9% | **32.8%** |
| 像素 IoU（把整張圖都框起來是 0.156） | 0.132 | **0.236** |
| 推論時間中位數（單張，含前後處理） | 328 ms | **16.8 ms** |
| 推論時 PyTorch 顯存峰值 | 2,108 MB | **173 MB** |

顯存只計 PyTorch 配置的張量，不含 CUDA 本身的固定用量，實際佔用會更高。測試時電腦上還有其他程式使用 GPU，速度僅供參考。

各類瑕疵被框到的比例（IoU 0.3）：

| X-AIGD 類別 | Grounding DINO tiny | RF-DETR Small |
|---|---:|---:|
| 邊緣與形狀 | 48/274 | 106/274 |
| 語意結構（例如人體或物件結構異常） | 14/59 | 31/59 |
| 材質 | 3/38 | 9/38 |
| 文字與符號 | 22/30 | 23/30 |
| 常識矛盾 | 4/15 | 11/15 |
| 物理矛盾 | 2/8 | 2/8 |
| 顏色 | 0/3 | 0/3 |

後三類樣本太少，不能下結論。

### 3.3 結果截圖

隨機抽 6 張。綠框是人工標註，紅框是模型輸出。

![人工標註、Grounding DINO 與 RF-DETR 的結果比較](images/ai-model-survey/comparison.jpg)

圖片來源：[X-AIGD](https://huggingface.co/datasets/Coxy7/X-AIGD)（Xiao et al., ICLR 2026），[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；已縮小並加上標註框。

### 3.4 觀察

- **Grounding DINO 找的是物件，不是瑕疵**。提示「文字」時會框出招牌，不論文字是否正確，因此文字類看起來不錯，但不代表它能判斷對錯。
- **RF-DETR 有學到瑕疵的特徵，但誤報仍多**。4 張沒有標註瑕疵的圖，它仍各框出 1 到 11 個。
- **對沒看過的生成模型較弱**。訓練資料涵蓋 5 種生成模型；測試圖屬於這 5 種時 AP50 為 0.238（19 張），其他模型的圖為 0.158（31 張）。團隊換用新的生圖模型時，需要補資料。
- **標註本身有模糊地帶**。X-AIGD 的框大小差異很大，也常重疊，會壓低所有模型的分數。#5 需要訂清楚框選規則。

### 3.5 限制

- 測試圖以寫實風格為主，不代表動漫或插畫風格的表現。
- 只有 50 張測試圖，沒有依手部、臉部分開評估，因為 X-AIGD 不是這樣分類。
- RF-DETR 只訓練一次，沒有調整參數，也沒有試過更大的模型。

## 4. 建議做法

1. **#6 先用 RF-DETR Small 建立推論服務**，回傳框、類型與信心值。模型權重放 `models/`，不進 repo。
2. **第一版只做手部、臉部、文字**。HADM 的結果顯示，範圍限定且資料充足時，手部可達 AP50 74.5。
3. **用團隊自己的圖標註**，格式依 #5。825 張公開圖片混合所有瑕疵仍不夠，建議每類先標 300 到 500 張再評估；這個數量是估計，不是實測結果。
4. **上線前以團隊的圖重新測試**。建議至少達到精確率 50%，審圖者才不會花太多時間刪除誤報；此門檻需由 David 決定。
5. **WD Tagger 與美學分數只作排序或搜尋輔助**，不用來框瑕疵。

## 5. 待確認

- [ ] David 主機的 GPU 型號與可用顯存
- [ ] 團隊主要產出的畫風，以決定標註資料的組成
- [ ] 是否聯絡 HADM 作者詢問授權
- [ ] 第一版可接受的精確率門檻

## 6. 參考資料

- X-AIGD：[論文](https://arxiv.org/abs/2601.19430)、[資料集](https://huggingface.co/datasets/Coxy7/X-AIGD)
- HADM：[論文](https://arxiv.org/abs/2411.13842)、[程式碼](https://github.com/wangkaihong/HADM)
- PAL4VST：[程式碼](https://github.com/owenzlz/PAL4VST)
- RF-DETR：[程式碼與效能表](https://github.com/roboflow/rf-detr)
- YOLO26：[官方文件](https://docs.ultralytics.com/models/yolo26/)
- Grounding DINO tiny：[模型頁](https://huggingface.co/IDEA-Research/grounding-dino-tiny)
