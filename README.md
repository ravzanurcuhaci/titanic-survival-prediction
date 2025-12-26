# 🚢 Titanic Survival Prediction

Bu proje, Titanic faciasında yolcuların **hayatta kalıp kalmayacağını tahmin etmek**
amacıyla geliştirilmiş bir **Makine Öğrenmesi (Machine Learning)** çalışmasıdır.

Proje, temel veri analizi, veri temizleme ve sınıflandırma modeli eğitme adımlarını
içermektedir. Yapay zekâya yeni başlayanlar için örnek bir başlangıç projesidir.

---

## 📊 Kullanılan Veri Seti

- **Kaynak:** Kaggle – Titanic: Machine Learning from Disaster
- **Dosya:** `train.csv`
- **Problem Türü:** Classification (Sınıflandırma)
- **Hedef Değişken:** `Survived`
  - `0` → Hayatta kalmadı
  - `1` → Hayatta kaldı

> Not: Bu projede sadece `train.csv` dosyası kullanılmıştır.

---

## 🧹 Veri Ön İşleme (Data Preprocessing)

Projede aşağıdaki veri temizleme ve dönüştürme işlemleri yapılmıştır:

- Eksik veriler tespit edildi (`Age`, `Cabin`, `Embarked`)
- `Age` sütunu **medyan değer** ile dolduruldu
- `Cabin` sütunu yüksek oranda boş olduğu için kaldırıldı
- Kategorik veriler sayısal değerlere dönüştürüldü:
  - `Sex` → Label Encoding
  - `Embarked` → Encoding
- Model için gerekli olmayan sütunlar kaldırıldı

---

## 🧠 Kullanılan Model

- **Algoritma:** Logistic Regression
- **Kütüphane:** `scikit-learn`
- **Veri Bölme:** Train / Test Split

---

## 📈 Model Başarımı

- **Accuracy (Doğruluk):** %79

Bu sonuç, temel bir model ve minimal feature engineering ile elde edilmiştir.

---

## 🛠 Kullanılan Teknolojiler

- Python
- Google Colab
- Pandas
- Scikit-learn

---

## 🚀 Nasıl Çalıştırılır?

1. Projeyi klonlayın:
   ```bash
   git clone https://github.com/ravzanurchuhaci/titanic-survival-prediction.git
