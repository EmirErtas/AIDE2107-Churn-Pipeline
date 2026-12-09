# Datasheet for Dataset: Bank Customer Churn Modeling

## 1. Motivasyon ve Kaynak
* **Veri Seti Adı:** Bank Customer Churn Modeling
* **Kaynak:** Kaggle (`barelydedicated/bank-customer-churn-modeling`)
* **Lisans:** CC0: Public Domain
* **Amaç:** Avrupa'daki (Fransa, Almanya, İspanya) banka müşterilerinin demografik ve finansal özelliklerine dayanarak bankayı terk etme (`Churn = 1`) davranışını analiz etmek.

## 2. Veri Bileşimi ve Ön İşleme
* **Ham Boyut:** 10.025 satır, 13 öznitelik.
* **Temizlik:** 25 mükerrer satır kaldırıldı; eksik `Age` ve `Estimated Salary` değerleri medyan ile dolduruldu; `Gender` formatları standartlaştırıldı.
* **Hassas Değişkenler:** `Age`, `Gender`, `Geography`.

## 3. KVKK ve Gizlilik Önlemleri
* 6698 sayılı KVKK veri minimizasyonu ilkesi gereği `CustomerId` ve `Surname` sütunları `curated` katmanında silindi.
* Yaş değişkeni 10 yıllık aralıklara (`Age_Bin`) genelleştirildiğinde k-anonimlik seviyesi belirgin biçimde yükselmektedir.
