# Yapay Zeka Tabanlı Hastalık Tespiti ve Performans Değerlendirmesi

Hüseyin Gülşin ve Gülay Çiçek — Beykent Üniversitesi, Yazılım Mühendisliği.

## Projenin amacı
Kalp hastalığı, kalp yetmezliği ve diyabet veri setlerinde sınıflandırma yöntemlerinin karşılaştırılması; veri ön işleme, boyut indirgeme ve ensemble yaklaşımlarının incelenmesi.

## Kullanılan yöntemler
| Makine öğrenmesi | Derin öğrenme |
|---|---|
| SVM | ANN |
| KNN | CNN |
| Random Forest | LSTM |
| Decision Tree | DFFN |
| Logistic Regression | Deep Autoencoder |

### Özgün ensemble yaklaşımı (AFOE)
AUC ve F1 performans ölçütlerinden yararlanan ağırlıklı model birleştirme yaklaşımı incelenmiştir. Heart Disease ve Pima Indians Diabetes uygulamalarında Random Forest, Logistic Regression ve SVM; Heart Failure uygulamasında bunlara ek olarak Decision Tree ve KNN kullanılmıştır. Uygulamalar arasında ağırlıklandırma ve optimizasyon farklılıkları bulunmaktadır. Heart Failure kodunda F1 ağırlıklandırması görülmektedir.

## Veri setleri
- Heart Disease (`heart.csv`)
- Heart Failure (`Heart_Failure_PCA.csv`)
- Pima Indians Diabetes (`diabetes.csv`)

CSV dosyaları orijinal arşivde mevcuttur; dağıtım lisansları doğrulanmadığı için bu yayın paketine dahil edilmemiştir.

## Yöntem ve değerlendirme
Veri ön işleme, StandardScaler, PCA, SMOTE, eğitim/test ayrımı ve bazı ensemble uygulamalarında GridSearchCV kullanılmıştır. Doğruluk, F1, ROC-AUC, karışıklık matrisi ve ilgili grafikler üzerinden performans değerlendirilmiştir.

## Dosyalar
- [Makine öğrenmesi notebook dosyaları](machine-learning/)
- [Derin öğrenme notebook dosyaları](deep-learning/)
- [Özgün ensemble notebook dosyaları](ensemble/)
- [PCA notebook dosyaları](pca/)
- [Deney grafikleri](results/)
- [Türkçe araştırma PDF'si](research/Makale_TR.pdf)
- [İngilizce araştırma PDF'si](research/Research_Paper_EN.pdf)

Her algoritma ve veri seti ayrı klasörde düzenlenmiştir. Orijinal notebook adları ve içerikleri korunmuştur. RNN/LSTM klasöründe SimpleRNN ve LSTM uygulamaları bulunmaktadır.

## Kullanılan kütüphaneler
Python, pandas, numpy, scikit-learn, TensorFlow/Keras, matplotlib, seaborn ve imbalanced-learn.

## Çalıştırma durumu
Orijinal Jupyter Notebook (`.ipynb`) dosyaları içerikleri değiştirilmeden paylaşılmıştır. GitHub üzerinden kayıtlı kod ve çıktılar incelenebilir. Yerel ortamda incelemek için Python ve Jupyter Notebook kurulabilir:

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook
```

Yeniden çalıştırmak için ilgili CSV dosyalarını notebook'un beklediği konuma yerleştirmek gerekir. Kütüphane sürümleri, çalışma ortamı ve sonuçlar yeniden çalıştırılarak doğrulanmamıştır.

## Araştırma durumu
Grafikler ve notebook çıktıları mevcut deneylerin arşividir; bağımsız olarak yeniden çalıştırılmamış ve doğrulanmamıştır. Ensemble ağırlıklandırmasında test verisi kullanımı nedeniyle sonuçların bağımsız test setinde yeniden değerlendirilmesi gerekir. Klinik tanı amacıyla kullanılmamalıdır.

## Yazarlık ve kullanım
Araştırma yazarları: Hüseyin Gülşin ve Gülay Çiçek. Bu depo için açık kaynak lisansı tanımlanmamıştır. Makale ve grafiklerin kamuya açık paylaşımı öncesinde ortak yazar onayı ve dergi politikası kontrol edilmelidir.
