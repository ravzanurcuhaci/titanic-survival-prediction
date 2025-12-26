# 🚢 Titanic Survival Prediction

Bu proje, Titanic faciasında yolcuların **hayatta kalıp kalmayacağını tahmin etmek**
amacıyla geliştirilmiş bir **Makine Öğrenmesi (Machine Learning)** çalışmasıdır.

Proje, temel veri analizi, veri temizleme ,sınıflandırma modeli eğitme adımlarını ve farklı makine öğrenmesi modelleriyle karşılaştırma adımları uygulanmıştır. Yapay zekâya yeni başlayanlar için örnek bir başlangıç projesidir.

---

## 📊 Kullanılan Veri Seti

- **Kaynak:** Kaggle – Titanic: Machine Learning from Disaster
- **Dosya:** `train.csv`
- **Problem Türü:** Classification (Sınıflandırma)
- **Hedef Değişken:** `Survived`
  - `0` → Hayatta kalmadı
  - `1` → Hayatta kaldı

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

- **Algoritma:** Logistic Regression, Decision Tree (Karar Ağacı), Random Forest
- **Kütüphane:** `scikit-learn`
- **Veri Bölme:** Train / Test Split

---

## 📈 Model Başarımı
| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | %79      |
| Decision Tree       | %79      |
| Random Forest       | %82      |

📌 En yüksek doğruluk Random Forest modeli ile elde edilmiştir.

---

## 🛠 Kullanılan Teknolojiler

- Python
- Google Colab
- Pandas
- Scikit-learn
- Matplotlib

---

## 🚀 Nasıl Çalıştırılır?

1. Projeyi klonlayın:
   ```bash
   git clone https://github.com/ravzanurchuhaci/titanic-survival-prediction.git

🎯 Projenin Amacı

-Makine öğrenmesinin temel çalışma mantığını öğrenmek
-Veri temizleme ve model eğitme sürecini deneyimlemek
-Farklı modellerin performanslarını karşılaştırmak amaçlanmıştır.
