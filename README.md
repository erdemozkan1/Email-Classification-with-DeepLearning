# E-mail Classification with Deep Learning (PyTorch) 📧🤖

Bu proje, e-postaların belirli özelliklerine dayanarak (formality score ve relationship score) türlerini sınıflandırmak için geliştirilmiş bir **Deep Learning (Derin Öğrenme)** çalışmasıdır. Projede modelleme için **PyTorch**, veri işleme için **Pandas** ve görselleştirme için **Seaborn** kullanılmıştır.

## 📊 Proje Özeti
Proje kapsamında sunulan veri setinde e-postaların iki temel skoru bulunmaktadır:
1.  **Subject Formality Score:** Konu başlığının resmiyet derecesi.
2.  **Sender Relationship Score:** Gönderici ile olan ilişki düzeyi skoru.

Model, bu iki özelliği girdi (feature) olarak alıp, e-postanın türünü (Binary Classification: 0 veya 1) tahmin etmektedir.

## 🛠 Kullanılan Teknolojiler
* **Python**
* **PyTorch** (Model mimarisi ve eğitim)
* **Pandas & NumPy** (Veri manipülasyonu)
* **Scikit-Learn** (Veri setini bölme)
* **Matplotlib & Seaborn** (Veri görselleştirme)

## 🏗 Model Mimarisi
Model, PyTorch'un `nn.Module` sınıfı kullanılarak inşa edilmiştir. Yapı şu şekildedir:
* **Giriş Katmanı:** 2 özellik (Scores).
* **Gizli Katman:** 5 nöronlu tam bağlantılı (Linear) katman.
* **Çıkış Katmanı:** 1 nöron (Sınıflandırma sonucu için).
* **Loss Fonksiyonu:** `BCEWithLogitsLoss` (Binary Cross Entropy).
* **Optimizer:** `SGD` (Stochastic Gradient Descent) - Learning Rate: 0.01.

## 🚀 Başarı Metrikleri
Model 100 epoch boyunca eğitilmiş ve eğitim sürecinde yüksek doğruluk oranlarına ulaşılmıştır:
* **Training Accuracy:** ~%98.0
* **Test Accuracy:** ~%96.0

## 📈 Veri Görselleştirme
Eğitim öncesinde verilerin dağılımı aşağıdaki gibi analiz edilmiştir:
- E-posta türlerinin (`email_type`) özellik uzayındaki dağılımı `Seaborn` ile görselleştirilerek sınıfların ayrılabilirliği kontrol edilmiştir.

## 💻 Nasıl Çalıştırılır?
1. Repoyu klonlayın:
   ```bash
   git clone [https://github.com/erdemozkan1/Email-Classification-with-DeepLearning.git](https://github.com/erdemozkan1/Email-Classification-with-DeepLearning.git)
   ```
2. Gerekli kütüphaneleri kurun:
  ```Bash
  pip install torch pandas matplotlib seaborn scikit-learn
  ```
3. Jupyter Notebook dosyasını (E-mail Classification.ipynb) herhangi bir editörde (VS Code, JupyterLab vb.) açarak hücreleri sırasıyla çalıştırın.
