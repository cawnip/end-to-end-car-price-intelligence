# Uçtan Uca Araç Fiyat Zekası — End-to-End ML Pipeline

Ham araç verisinden başlayıp temizleme, analiz, modelleme ve yorumlamayı tek bir pipeline içinde birleştiren kapsamlı bir makine öğrenmesi projesi.

## Proje Özeti

| | |
|---|---|
| **Problem tipi** | Regresyon (araç fiyat tahmini) |
| **Model** | TensorFlow / Keras sinir ağı |
| **Kapsam** | EDA → Preprocessing → Feature Engineering → Modelleme → Değerlendirme |
| **Veri** | Notebook içinde `numpy.random` ile üretilen sentetik araç verisi (500 kayıt) |

## Pipeline Adımları

```
Veri Üretimi
    │
    ├── Keşifsel Veri Analizi (EDA)
    │   ├── Dağılım grafikleri
    │   ├── Korelasyon matrisi
    │   └── En pahalı araç analizi
    │
    ├── Veri Ön İşleme
    │   ├── Eksik değer ve aykırı değer temizliği
    │   ├── Kategorik encoding
    │   └── StandardScaler normalizasyonu
    │
    ├── Model Eğitimi
    │   └── Keras Sequential regresyon ağı
    │
    └── Değerlendirme & Yorum
        ├── MSE, MAE, R² metrikleri
        ├── Tahmin vs gerçek scatter
        └── Yönetici özeti
```

## Özellikler

- Harici dosya gerekmez — veri notebook'un ilk hücresinde `numpy.random` ile üretilir (500 araç kaydı, `seed=42`)
- Uçtan uca tek notebook akışı — ayrı modüllere gerek kalmadan takip edilebilir
- Görsel ağırlıklı EDA ve sonuç yorumlama
- Yönetici özeti bölümü ile iş çıktısı odaklı sunum

## Proje Yapısı

```
day19-20-21/
├── end_to_end_car_price_intelligence.ipynb   # Tam pipeline
├── requirements.txt
└── .gitignore
```

## Kurulum

```bash
pip install -r requirements.txt
jupyter notebook end_to_end_car_price_intelligence.ipynb
```

## Kullanılan Kütüphaneler

- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib
- scikit-learn
