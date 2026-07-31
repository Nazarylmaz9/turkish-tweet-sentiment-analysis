# 🎭 Türkçe Tweet Duygu Analizi (Sentiment Analysis)

Bu proje, Türkçe tweet verileri üzerinde Doğal Dil İşleme (NLP) ve Makine Öğrenmesi (ML) teknikleri kullanılarak duygu analizi (Olumlu, Olumsuz, Nötr) yapmak amacıyla geliştirilmiştir.

Projede metin ön işleme, veri dengeleme, TF-IDF öznitelik çıkarımı yapılmış ve farklı sınıflandırma modelleri karşılaştırılmıştır.

---

## 🚀 Proje Adımları & Yöntem

1. **Veri Ön İşleme (Preprocessing):**
   * NLTK kütüphanesi ile Türkçe gereksiz kelimeler (stop-words) temizlendi.
   * RegEx kullanılarak URL'ler, kullanıcı adları (`@mention`), noktalama işaretleri ve sayılar metinden ayıklandı.
   * Tüm metinler küçük harfe dönüştürüldü.

2. **Veri Dengeleme (Undersampling):**
   * Sınıf dengesizliğini önlemek amacıyla veri seti rastgele örnekleme ile eşit (800'er adet) veri oranına getirildi.

3. **Öznitelik Çıkarımı (Feature Extraction):**
   * Metin verileri **TF-IDF Vectorizer** (en sık geçen 2000 kelime) kullanılarak sayısal vektörlere dönüştürüldü.

4. **Model Eğitimi ve Testi:**
   * Veri seti %80 Eğitim, %20 Test olarak ayrıldı.
   * **Multinomial Naive Bayes** ve **Support Vector Machine (SVM)** algoritmaları eğitildi ve performansları kıyaslandı.

---

## 📊 Model Başarı Karşılaştırması

| Model | Accuracy (Doğruluk) | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Multinomial Naive Bayes** | %95.20 | 0.95 | 0.95 | 0.95 |
| **SVM (Support Vector Machine)** | **%98.12** | **0.98** | **0.98** | **0.98** |

*SVM modeli, %98.12'lik doğruluk oranı ile en yüksek başarıyı göstermiştir.*

---

## 🛠️ Kullanılan Teknolojiler & Kütüphaneler

* **Programlama Dili:** Python 3
* **NLP & Metin İşleme:** `nltk`, `re`
* **Makine Öğrenmesi:** `scikit-learn` (`TfidfVectorizer`, `MultinomialNB`, `SVC`)
* **Veri Analizi & Görselleştirme:** `pandas`, `matplotlib`, `seaborn`, `wordcloud`

---

## ⚙️ Nasıl Çalıştırılır?

1. Repoyu klonlayın:
   ```bash
   git clone [https://github.com/KULLANICI_ADIN/REPO_ADIN.git](https://github.com/KULLANICI_ADIN/REPO_ADIN.git)
2.Gerekli kütüphaneleri yükleyin:
   pip install pandas scikit-learn nltk matplotlib seaborn wordcloud
3.veriprojeson.ipynb dosyasını Jupyter Notebook veya Google Colab üzerinden çalıştırın.
