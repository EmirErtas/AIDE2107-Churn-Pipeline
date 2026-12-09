# Model Card: Bank Customer Churn Classifier (Gradient Boosting)

## 1. Model Detayları
* **Model Tipi:** Gradient Boosting Classifier (`n_estimators=150`, `learning_rate=0.1`, `max_depth=4`, `random_state=42`)
* **Eğitim / Test Ayrımı:** %80 Eğitim (8.000 satır) / %20 Test (2.000 satır), Stratified Split.

## 2. Performans Metrikleri (Test Seti)
* **ROC-AUC:** 0.8699 | **Accuracy:** 0.8635 | **Precision:** 0.7702 | **Recall:** 0.4693 | **F1-Score:** 0.5832

## 3. Açıklanabilirlik (XAI — Feature Importance & SHAP)
* En etkili ilk 5 özellik: `Age`, `Num Of Products`, `Balance`, `Is Active Member` ve `Geography_Germany`.
* Yaş arttıkça ve pasif üyelikte churn riski yükselmektedir. 2 ürüne sahip müşteriler en sadık grubu oluştururken 3-4 ürünlü müşterilerde yüksek terk eğilimi görülmüştür.

## 4. Etik ve Adalet (Fairness)
* Kadın müşterilerde gerçek churn ~%25.1, tahmin ~%16.2; erkeklerde gerçek oran ~%16.3, tahmin ~%9.1 olup model gerçek dağılımla orantılı davranmaktadır.
