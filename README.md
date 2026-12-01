# ET₀ Irrigation Planner: İzmir Case Study

How much irrigation water do tomato and olive need in İzmir, and how much does it change from year to year? This project estimates monthly and seasonal irrigation needs from open weather data using the FAO-56 crop coefficient method, and compares ten seasons (2016–2025).

*Türkçe açıklama için: [Türkçe](#türkçe)*

## Method

- **Data:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ERA5-based), daily reference evapotranspiration (ET₀, FAO-56 Penman-Monteith) and precipitation for İzmir (38.42, 27.14), 2016–2025.
- **Crop water need** = Kc × ET₀, where Kc is the crop coefficient for each month.
- **Net irrigation need** = crop water need − precipitation (floored at 0).
- **Units:** 1 mm = 1 L/m² = 1 tonne of water per decare (1,000 m²).

| Crop | Season | Kc (approximate FAO-56 values) |
|---|---|---|
| Tomato | May–Aug | 0.60 (May), 1.15 (Jun–Jul), 0.80 (Aug) |
| Olive | Apr–Oct | 0.65 (Apr–May), 0.70 (Jun–Oct) |

## Results

![Seasonal irrigation need by year](assets/yillik_ihtiyac.png)

**2025, İzmir:** tomato needed about **800 mm** (800 t/decare) over the season, olive about **671 mm**. Olive has a season almost twice as long but needs about 16% less water, because its Kc is lower and rain in April and October covered the demand in those months.

**Ten seasons (2016–2025):**

| Year | Annual rain (mm) | Apr–Oct rain (mm) | Apr–Oct ET₀ (mm) | Tomato need | Olive need |
|---|---|---|---|---|---|
| 2016 | 721 | 154 | 1172 | 674 | 653 |
| 2017 | 654 | 138 | 1176 | 690 | 672 |
| 2018 | 554 | 129 | 1145 | 647 | 658 |
| 2019 | 656 | 178 | 1163 | 735 | 637 |
| 2020 | 558 | 194 | 1169 | 671 | 611 |
| 2021 | 894 | 154 | 1213 | 749 | 681 |
| 2022 | 418 | 96 | 1243 | 769 | 759 |
| 2023 | 880 | 322 | 1112 | 543 | 505 |
| 2024 | 614 | 130 | 1272 | 779 | 744 |
| 2025 | 524 | 243 | 1231 | 800 | 671 |

![In-season rain vs olive irrigation need](assets/yagis_ihtiyac.png)

**Main finding: annual rainfall is a poor guide to irrigation need.** Most rain falls in winter, outside the irrigation season.
- 2021 was the wettest year (894 mm) but tomato still needed 749 mm.
- 2020 was a dry year (558 mm) but olive needed only 611 mm, because more of the rain fell inside the April–October season.
- In 2025 the same rain gave different results for the two crops: rain in April and October fell inside the olive season but outside the tomato season, so tomato reached its ten-year maximum (800 mm) while olive stayed near average.
- What drives the need is **when** rain falls and **how hot and dry** the summer is. Between the easiest (2023) and hardest (2025) seasons, tomato's need differed by about 47%.

## Limitations

- Kc values are generic FAO-56 values. Real values depend on variety, planting date and local conditions and should be confirmed with an agronomist.
- Irrigation system losses are not included (with ~90% drip efficiency, the applied water would be about 10% higher).
- All in-season rain is treated as effective, and winter rain stored in the soil is ignored. A daily soil water balance would capture this (planned next step).
- Weather data is model-based (ERA5), not measured at a field station.

## Next steps

- Daily root-zone soil water balance (FAO-56, chapter 8) to produce an irrigation calendar: on which days and how many mm.
- A 7-day irrigation plan using weather forecasts.
- A language-model layer that explains the plan to farmers in plain Turkish and English, with automatic checks that the numbers in the text match the calculation.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook et0_sulama_planlayici.ipynb
```
Or open the notebook in Google Colab. No API key is needed. Open-Meteo is free for non-commercial use.

---

## Türkçe

**ET₀ ile Sulama Planlayıcı: İzmir Örneği**

İzmir'de domates ve zeytin ne kadar sulama suyuna ihtiyaç duyuyor ve bu ihtiyaç yıldan yıla ne kadar değişiyor? Bu proje, açık hava verisinden FAO-56 ürün katsayısı yöntemiyle aylık ve sezonluk sulama ihtiyacını hesaplıyor ve on sezonu (2016–2025) karşılaştırıyor.

### Yöntem

- **Veri:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ERA5 tabanlı). İzmir (38.42, 27.14) için 2016–2025 arası günlük referans evapotranspirasyon (ET₀, FAO-56 Penman-Monteith) ve yağış.
- **Bitkinin su ihtiyacı** = Kc × ET₀. Kc, her ay için ürün katsayısı.
- **Net sulama ihtiyacı** = bitkinin su ihtiyacı − yağış (eksiye düşerse 0).
- **Birim:** 1 mm = 1 L/m² = dekar (1.000 m²) başına 1 ton su.

| Ürün | Sezon | Kc (yaklaşık FAO-56 değerleri) |
|---|---|---|
| Domates | Mayıs–Ağustos | 0,60 (Mayıs), 1,15 (Haziran–Temmuz), 0,80 (Ağustos) |
| Zeytin | Nisan–Ekim | 0,65 (Nisan–Mayıs), 0,70 (Haziran–Ekim) |

### Sonuçlar

**2025, İzmir:** Sezon boyunca domates için yaklaşık **800 mm** (dekara 800 ton), zeytin için yaklaşık **671 mm** su gerekti. Zeytinin sezonu neredeyse iki kat uzun, ama yaklaşık %16 daha az su istiyor. Sebebi Kc'sinin düşük olması ve Nisan ile Ekim'deki yağışın o aylardaki ihtiyacı karşılaması.

**On sezon (2016–2025):** Tablo ve grafikler için İngilizce bölüme bakabilirsiniz.

**Ana bulgu: Yıllık yağış, sulama ihtiyacı için iyi bir gösterge değil.** Yağışın çoğu kışın, sulama sezonu dışında düşüyor.
- 2021 en yağışlı yıldı (894 mm), ama domates yine 749 mm suya ihtiyaç duydu.
- 2020 kurak bir yıldı (558 mm), ama yağışın daha büyük kısmı Nisan–Ekim arasında düştüğü için zeytinin ihtiyacı sadece 611 mm oldu.
- 2025'te aynı yağış iki ürün için farklı sonuç verdi: Nisan ve Ekim'deki yağmur zeytinin sezonuna denk geldi ama domatesinkine gelmedi. Bu yüzden domates on yılın en yüksek ihtiyacına (800 mm) ulaşırken zeytin ortalama düzeyde kaldı.
- İhtiyacı belirleyen şey yağmurun **ne zaman** yağdığı ve yazın **ne kadar sıcak ve kuru** geçtiği. En kolay (2023) ve en zor (2025) sezon arasında domatesin ihtiyacı yaklaşık %47 farklı.

### Sınırlar

- Kc değerleri genel FAO-56 değerleri. Gerçek değerler çeşide, ekim tarihine ve yerel koşullara göre değişir; bir agronomistle netleştirilmeli.
- Sulama sistemindeki kayıplar hesaba katılmadı (damla sulamada yaklaşık %90 verimle verilmesi gereken su yaklaşık %10 daha fazla olur).
- Sezon içindeki yağışın tamamı etkili kabul edildi; toprakta depolanan kış yağışı hesaba katılmadı. Günlük toprak su dengesi bunu yakalayabilir (planlanan sonraki adım).
- Hava verisi model tabanlı (ERA5), tarladaki bir istasyonun ölçümü değil.

### Sonraki adımlar

- Günlük kök bölgesi toprak su dengesi (FAO-56, 8. bölüm) ile sulama takvimi: hangi gün, kaç mm.
- Hava tahminleriyle 7 günlük sulama planı.
- Planı çiftçiye sade bir Türkçe ve İngilizceyle açıklayan, metindeki sayıların hesapla tutarlı olup olmadığını otomatik kontrol eden bir dil modeli katmanı.

### Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook et0_sulama_planlayici.ipynb
```
Ya da not defterini Google Colab'de açın. API anahtarı gerekmiyor. Open-Meteo ticari olmayan kullanım için ücretsizdir.
