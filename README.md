# YSA ile Enerji Tüketimi Tahmini

![Python](https://img.shields.io/badge/Python-3-blue) ![Keras](https://img.shields.io/badge/Keras-YSA-red)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/meteefgd/YSA-Enerji-Tahmin-Quiz/blob/main/enerji_tahmin.ipynb)

## Amaç
Akıllı ev sisteminde ortam sıcaklığı, kişi sayısı, aktif cihaz sayısı ve ortalama cihaz kullanım süresinden günlük enerji tüketimini (kWh) tahmin etmek.

## Veri Seti
`enerji_veri_seti.csv`: 5000 satırlık sentetik veri. Tüketim; kişi sayısı, cihaz sayısı × kullanım süresi, ısıtma (18 °C altı) ve soğutma (24 °C üstü) etkileriyle üretildi, rastgele gürültü eklendi.

Veri %80 eğitim, %20 test olarak ayrıldı. `StandardScaler` yalnızca eğitim verisine uyduruldu.

## Model Mimarisi
| Katman | Nöron | Aktivasyon | Parametre |
|---|---|---|---|
| Giriş | 4 | - | 0 |
| Gizli 1 | 64 | ReLU | 320 |
| Gizli 2 | 32 | ReLU | 2080 |
| Gizli 3 | 16 | ReLU | 528 |
| Çıkış | 1 | Linear | 17 |

Toplam parametre: **2945**

## Eğitim
İki model aynı başlangıç ağırlıkları ve aynı veri bölümleriyle eğitildi. Adam (lr=0.001), 20 epoch, batch size 32, validation split 0.20. Kayıp fonksiyonları: MSE ve MAE.

## Test Sonuçları
| Model | MSE | MAE | RMSE | R² |
|---|---|---|---|---|
| **MSE kaybı** | **1.1827** | **0.8737** | **1.0875** | **0.9650** |
| MAE kaybı | 1.2037 | 0.8827 | 1.0971 | 0.9644 |

MSE kaybıyla eğitilen model dört ortak test metriğinde de daha iyi. Fark çok küçük olduğundan bu veri için belirgin bir üstünlük sayılmaz.

![Performans grafikleri](performans_grafikleri.png)

## Örnek Tahminler (kaydedilen modelle)
| Sıcaklık (°C) | Kişi | Cihaz | Süre (saat) | Tahmin (kWh) |
|---|---|---|---|---|
| 0 | 4 | 10 | 8 | 21.50 |
| 22 | 1 | 3 | 2 | 3.93 |
| 36 | 5 | 12 | 9 | 25.30 |

## Değerlendirme Soruları

**1. Bu problem neden bir regresyon problemidir?**
Tahmin edilen değer (kWh) bir sınıf değil, sürekli bir sayıdır.

**2. MSE ve MAE arasındaki fark nedir?**
MSE hataların karelerinin ortalamasıdır, MAE hataların mutlak değerlerinin ortalamasıdır. MSE'nin birimi kWh², MAE'nin birimi kWh'dir.

**3. Hangisi büyük hatalara daha duyarlıdır?**
MSE. Hatanın karesi alındığı için 2 birimlik hata 4, 10 birimlik hata 100 ceza alır.

**4. Optimizer ve kayıp fonksiyonu arasındaki fark nedir?**
Kayıp fonksiyonu modelin ne kadar hata yaptığını ölçer. Optimizer (Adam) bu hatayı azaltacak şekilde ağırlıkları günceller.

**5. Modeli kaydetmenin ve yüklemenin avantajları nelerdir?**
Yeniden eğitim gerekmez, zaman ve işlem gücü kazanılır, aynı sonuçlar tekrar üretilebilir ve model başka ortamda kullanılabilir. Yeni verinin aynı şekilde ölçeklenmesi için scaler da kaydedilir.

## Dosyalar
- `enerji_tahmin.ipynb`: kaynak kod
- `enerji_veri_seti.csv`: veri seti
- `enerji_tahmin_modeli.keras`: kaydedilen model
- `scaler.pkl`: ölçeklendirme nesnesi
- `performans_grafikleri.png`: grafikler
- `requirements.txt`: gerekli kütüphaneler

## Çalıştırma
Yukarıdaki **Open in Colab** butonuna tıklayıp **Çalışma zamanı → Tümünü çalıştır** seçin.

Kendi bilgisayarınızda:
```
pip install -r requirements.txt
jupyter notebook enerji_tahmin.ipynb
```
