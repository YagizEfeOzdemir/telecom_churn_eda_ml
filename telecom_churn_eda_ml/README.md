# 📞 Telecom Churn Prediction

Bu proje, telekom müşterilerinin **hizmeti bırakma (churn)** olasılığını tahmin eder.  
Model olarak **CatBoost Classifier** kullanılmıştır.

---

## 🔹 Adımlar
1. **EDA:** Veri keşfi ve görselleştirmeler
2. **Preprocessing:** Kategorik değişkenlerin encode edilmesi
3. **Model:** CatBoost ile eğitim/test
4. **Threshold Analizi:** Default (0.5) yerine **0.3 threshold** seçildi → Recall artarken Precision kabul edilebilir seviyede kaldı
5. **Evaluation:** Accuracy, Recall, F1, ROC-AUC metrikleri

---

## ⚙️ Kurulum
```bash
pip install -r requirements.txt
```


---

## telecom-churn-eda-ml/
├── data/
├── notebooks/
├── requirements.txt
└── README.md