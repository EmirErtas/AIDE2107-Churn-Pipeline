# Threat Map & Risk Mitigation

| Tehdit Kategorisi | Tanımlanan Risk | Etki | Uygulanan / Önerilen Önlem |
| :--- | :--- | :---: | :--- |
| **1. Veri Zehirlenmesi** | Mükerrer kayıt ve bozuk formatların modeli saptırması. | Yüksek | ETL aşamasında `drop_duplicates`, aralık filtreleri ve `assert` kontrolleri uygulandı. |
| **2. Kimlik İfşası (KVKK)** | `CustomerId`, `Surname` ve nadir yaş-bölge kombinasyonları. | Yüksek | Doğrudan tanımlayıcılar silindi; k-anonimlik ve `Age_Bin` genelleştirmesi doğrulandı. |
| **3. Algoritmik Önyargı** | Cinsiyet, yaş veya ülkeye göre haksız risk skoru atanması. | Orta | Demographic Parity ve Equal Opportunity farkları denetlendi; SHAP ile şeffaflık sağlandı. |
| **4. Veri Sızıntısı** | Ölçeklendirmenin Train/Test ayrımından önce sızıntı yaratması. | Orta | `StandardScaler` yalnızca `X_train` üzerinde `fit` edildi. |
