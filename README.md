# Mikroskobik Hücre Segmentasyonu ve Sayımı

## Proje Hakkında

Bu proje, yüksek lisans Sayısal Görüntü İşleme dersi ara sınav çalışması kapsamında hazırlanmıştır.

Amaç, mikroskobik görüntülerde klasik görüntü işleme yöntemleri kullanarak hücrelerin segmentasyonunu gerçekleştirmek, hücre sayılarını tahmin etmek ve zamansal değişimleri analiz etmektir.

Projede önceden eğitilmiş derin öğrenme modelleri kullanılmamıştır.

## Veri Seti

- **Veri seti:** Cell Tracking Challenge – Fluo-N2DH-GOWT1
- **Sequence 01:** Geliştirme ve doğrulama
- **Sequence 02:** Bağımsız test
- **Test kapsamı:** Üç ayrı blokta toplam 15 görüntü

Veri seti: https://celltrackingchallenge.net/

Ham mikroskop görüntüleri ve referans maskeleri bu GitHub deposuna eklenmemektedir.

## Kullanılan Yöntemler

Projede aşağıdaki klasik görüntü işleme teknikleri incelenmiştir:

- Yoğunluk dönüşümleri ve kontrast iyileştirme
- Gaussian ve median filtreleme
- Eşikleme ve Otsu yöntemi
- Morfolojik işlemler
- Bağlı bileşen analizi
- Alan tabanlı nesne filtreleme
- Watershed ile temas eden hücreleri ayırma

## Nihai Yöntem

Geliştirme ve doğrulama aşamalarında farklı yöntemler karşılaştırılmıştır.

Üç aday arasından doğrulama kümesinde en düşük MAE değerini veren **alan filtreleme yöntemi** seçilmiştir.

Nihai parametre: `min_area = 20`

## Doğrulama Sonuçları

| Yöntem | MAE |
|---|---:|
| Alan filtresi | 4.4 |
| Morfolojik kapama | 5.2 |
| Watershed | 6.4 |

## Bağımsız Test Sonuçları

Nihai yöntem, 15 bağımsız test görüntüsünde değerlendirilmiştir.

| Metrik | Sonuç |
|---|---:|
| MAE | 13.533 |
| RMSE | 15.661 |
| Bias | +13.533 |
| MAPE | %53.068 |

Test sonuçları, yöntemin hücre sayılarını sistematik olarak yüksek tahmin etme eğiliminde olduğunu göstermektedir.

## Proje Dosyaları

- `main.ipynb`: Görüntü işleme ve değerlendirme kodları
- `selected_frames.csv`: Seçilen görüntülerin kaydı
- `experiments.csv`: Kontrollü deney sonuçları
- `validation_results.csv`: Doğrulama karşılaştırmaları
- `final_pipeline.json`: Nihai yöntem ayarları
- `test_predictions_locked.csv`: Test öncesinde kilitlenen tahminler (varsa özgün kayıt)
- `test_results.csv`: Bağımsız test değerlendirmesi
- `requirements.txt`: Python bağımlılıkları

Dosyalar, mevcut deney kayıtları doğrulandıktan sonra depoya eklenecektir.

## Çalıştırma

1. Python ve Jupyter Notebook ortamını hazırlayın.
2. `requirements.txt` dosyasındaki bağımlılıkları kurun.
3. Cell Tracking Challenge veri setini indirerek notebook'un beklediği dizin yapısına yerleştirin.
4. `main.ipynb` dosyasını açın.
5. Veri seçimi, geliştirme, doğrulama ve test aşamalarını notebook içindeki yönergelere göre takip edin.

**Not:** Test referanslarının kullanım sırası bilimsel değerlendirme açısından önemlidir. Test tahminleri oluşturulup sabitlenmeden test referanslarına göre yöntem ayarı yapılmamalıdır.

## Akademik Not

Bu çalışma eğitim ve araştırma amaçlıdır. Bağımsız test sonuçları görüldükten sonra nihai yöntemde değişiklik yapılmamıştır.
