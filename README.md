# AIDE2107 — Bank Customer Churn End-to-End AI Pipeline

**Grup:** 7  
**Öğrenciler:** Emir Ertaş (5003250001) & Utkan Berk Kağan (5003250002)  
**Görev Türü:** Binary Classification (`Churn`)  
**Mimari:** ETL (Extract, Transform, Load) + KVKK Anonimleştirme + XAI & Fairness Denetimi  

## Proje Özeti
Bu proje, banka müşterilerinin bankadan ayrılma (churn) olasılığını tahmin etmek amacıyla uçtan uca bir yapay zeka veri boru hattı sunar. Operasyonel veri gürültülerini simüle eden ham veri seti (`data/raw/churn_raw.csv`), aşamalı temizleme ve KVKK gizlilik kontrollerinden geçirilerek makine öğrenmesi modellerine hazırlanmıştır.

## Satır Takip Özeti (Row Tracking)
| Aşama | Satır Sayısı | Sütun Sayısı | İşlem Özeti |
| :--- | :---: | :---: | :--- |
| **1. Raw Data** | 10.025 | 13 | GitHub deposundan okunan ham veri |
| **2. Standardization** | 10.025 | 13 | `Gender` (`female`->`Female`) ve boşluk standardizasyonu |
| **3. Deduplication** | 10.000 | 13 | 25 adet mükerrer kayıt ve tekrarlayan `CustomerId` temizlendi |
| **4. Imputation** | 10.000 | 13 | Eksik `Age` (medyan=37.0) ve `Estimated Salary` (medyan=100168.24) dolduruldu |
| **5. Curated Data** | 10.000 | 13 | KVKK gereği `CustomerId` ve `Surname` silindi; kategorikler encode edildi |

## Model Performansı
* **Gradient Boosting (Seçilen Model):** ROC-AUC = `0.8699`, Accuracy = `0.8635`, Precision = `0.7702`, Recall = `0.4693`, F1 = `0.5832`
* **Random Forest:** ROC-AUC = `0.8603`, Accuracy = `0.8655`
* **Logistic Regression:** ROC-AUC = `0.7749`, Accuracy = `0.8090`
