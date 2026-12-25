# YSA ile Enerji Tüketimi Tahmini

![Python](https://img.shields.io/badge/Python-3-blue) ![Keras](https://img.shields.io/badge/Keras-YSA-red)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/meteefgd/YSA-Enerji-Tahmin-Quiz/blob/main/enerji_tahmin.ipynb)

## Amaç
Akıllı ev sisteminde aşağıdaki 4 bilgiden günlük enerji tüketimini (kWh) tahmin etmek:
- Ortam sıcaklığı (°C)
- Evdeki kişi sayısı
- Aktif elektronik cihaz sayısı
- Ortalama cihaz kullanım süresi (saat)

## Nasıl Çalıştırılır?

### Yöntem 1: Google Colab (kurulum gerekmez)
1. Yukarıdaki **Open in Colab** butonuna tıklayın ve Google hesabınızla giriş yapın.
2. Menüden **Çalışma zamanı → Tümünü çalıştır** seçin. Uyarı çıkarsa **Yine de çalıştır** deyin.
3. Sonuçlar hücrelerin altında görünür. Son adımda `quiz.zip` indirilir.

### Yöntem 2: Kendi bilgisayarınız
1. [Python](https://www.python.org/downloads/) kurun (TensorFlow'un desteklediği bir sürüm olmalı). Windows'ta **Add Python to PATH** seçeneğini işaretleyin.
2. Bu sayfada **Code → Download ZIP** ile projeyi indirip klasöre ayıklayın.
3. O klasörde terminal açıp sırayla çalıştırın:
```
pip install -r requirements.txt
pip install notebook
jupyter notebook enerji_tahmin.ipynb
```
4. Son hücredeki `!zip`, `from google.colab` ve `files.download` satırlarını silin (yalnızca Colab içindir).
5. **Run → Run All Cells** seçin.

## Proje Adımları
1. **Veri üretimi:** 5000 evlik sentetik veri. Tüketim; kişi sayısı, cihaz sayısı × kullanım süresi, ısıtma (18 °C altı) ve soğutma (24 °C üstü) etkileriyle hesaplandı, rastgele sapma eklendi.
2. **Ön işleme:** Eksik veri kontrolü, %80 eğitim / %20 test ayrımı, yalnızca eğitim verisine uydurulan `StandardScaler`.
3. **Eğitim:** Aynı başlangıç ağırlıklarıyla iki model (MSE ve MAE). Adam (lr=0.001), 20 epoch, batch size 32, validation split 0.20.
4. **Değerlendirme:** İki model aynı test verisinde karşılaştırıldı.
5. **Kayıt ve tahmin:** İyi olan model kaydedildi, yeniden yüklendi ve 3 senaryoda denendi.

## Model Mimarisi
| Katman | Nöron | Aktivasyon | Parametre |
|---|---|---|---|
| Giriş | 4 | - | 0 |
| Gizli 1 | 64 | ReLU | 320 |
| Gizli 2 | 32 | ReLU | 2080 |
| Gizli 3 | 16 | ReLU | 528 |
| Çıkış | 1 | Linear | 17 |

Toplam parametre: **2945**

## Test Sonuçları
| Model | MSE | MAE | RMSE | R² |
|---|---|---|---|---|
| **MSE kaybı** | **1.1827** | **0.8737** | **1.0875** | **0.9650** |
| MAE kaybı | 1.2037 | 0.8827 | 1.0971 | 0.9644 |

MSE kaybıyla eğitilen model dört metrikte de daha iyi. Fark çok küçük olduğundan belirgin bir üstünlük sayılmaz. Veri sentetik olduğu için sonuçlar gerçek evlerdeki başarıyı göstermez.

![Performans grafikleri](performans_grafikleri.png)

## Örnek Tahminler
| Sıcaklık (°C) | Kişi | Cihaz | Süre (saat) | Tahmin (kWh) |
|---|---|---|---|---|
| 0 | 4 | 10 | 8 | 21.50 |
| 22 | 1 | 3 | 2 | 3.93 |
| 36 | 5 | 12 | 9 | 25.30 |

## Değerlendirme Soruları

**1. Bu problem neden bir regresyon problemidir?**
Tahmin edilen değer (kWh) bir sınıf değil, sürekli bir sayıdır.

**2. MSE ve MAE arasındaki fark nedir?**
MSE hataların karelerinin ortalamasıdır (birimi kWh²), MAE hataların mutlak değerlerinin ortalamasıdır (birimi kWh).

**3. Hangisi büyük hatalara daha duyarlıdır?**
MSE. Hatanın karesi alındığı için 2 birimlik hata 4, 10 birimlik hata 100 ceza alır.

**4. Optimizer ve kayıp fonksiyonu arasındaki fark nedir?**
Kayıp fonksiyonu hatayı ölçer. Optimizer (Adam) bu hatayı azaltacak şekilde ağırlıkları günceller.

**5. Modeli kaydetmenin ve yüklemenin avantajları nelerdir?**
Yeniden eğitim gerekmez, zaman ve işlem gücü kazanılır, sonuçlar tekrar üretilebilir ve model başka ortamda kullanılabilir.

## Dosyalar
| Dosya | İçerik |
|---|---|
| `enerji_tahmin.ipynb` | Kaynak kod |
| `enerji_veri_seti.csv` | Veri seti |
| `enerji_tahmin_modeli.keras` | Kaydedilen model |
| `scaler.pkl` | Ölçeklendirme nesnesi |
| `performans_grafikleri.png` | Grafikler |
| `requirements.txt` | Gerekli kütüphaneler |
