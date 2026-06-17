# 不同深度學習模型於 Food101 食物影像分類之效能分析與優化
#使用 TensorFlow 提供的 Food101 10% Dataset 作為實驗資料集，原始資料集包含 101 種食物類別。為降低訓練成本並聚焦於模型效能比較，從中選取 10 種常見食物類別進行分類實驗。

**#因為資料集檔案超過 GitHub 上傳限制，故未將資料集直接上傳至 GitHub。相關資料集可透過以下網址下載：**
https://storage.googleapis.com/ztm_tf_course/food_vision/10_food_classes_10_percent.zip

### 資料集資訊

| 項目 | 內容 |
|------|------|
| 資料集名稱 | Food101 |
| 資料來源 | TensorFlow Food101 10% Dataset |
| 原始類別數 | 101 類 |
| 實驗類別數 | 10 類 |
| 訓練影像數 | 750 張 |
| 測試影像數 | 2,500 張 |

### 實驗食物類別

1. Pizza
2. Hamburger
3. Ramen
4. Ice Cream
5. Chicken Curry
6. Chicken Wings
7. Fried Rice
8. Grilled Salmon
9. Sushi
10. Steak

研究實作流程與模型建構方式參考 Kaggle Notebook：
Jaimin Mukesh Jariwala, Food101 Transfer Learning (EfficientNet & ResNet)
https://www.kaggle.com/code/jaiminmukeshjariwala/food101-transfer-learning-efficient-res-net

