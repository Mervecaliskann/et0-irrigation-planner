# ET₀ Irrigation Planner: İzmir Case Study

How much irrigation water do tomato and olive need in İzmir, and how much does it change from year to year? This project estimates monthly and seasonal irrigation needs from open weather data using the FAO-56 crop coefficient method, and compares ten seasons (2016–2025).

## Contents

| Part | Question | Notebook |
|---|---|---|
| [Part 1: Monthly need, 10 seasons](#part-1-monthly-irrigation-need-and-10-seasons) | How much water per season, and how much does it change between years? | [et0_sulama_planlayici.ipynb](et0_sulama_planlayici.ipynb) |
| [Part 2: Daily water balance](#part-2-daily-soil-water-balance-and-irrigation-calendar) | On which days and how many mm? Furrow vs drip | [02_toprak_su_dengesi.ipynb](02_toprak_su_dengesi.ipynb) |

*Türkçe açıklama için: [Türkçe](#türkçe)*

## Part 1: Monthly irrigation need and 10 seasons

📓 Notebook: [et0_sulama_planlayici.ipynb](et0_sulama_planlayici.ipynb)

### Method

- **Data:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ERA5-based), daily reference evapotranspiration (ET₀, FAO-56 Penman-Monteith) and precipitation for İzmir (38.42, 27.14), 2016–2025.
- **Crop water need** = Kc × ET₀, where Kc is the crop coefficient for each month.
- **Net irrigation need** = crop water need − precipitation (floored at 0).
- **Units:** 1 mm = 1 L/m² = 1 tonne of water per decare (1,000 m²).

| Crop | Season | Kc (approximate FAO-56 values) |
|---|---|---|
| Tomato | May–Aug | 0.60 (May), 1.15 (Jun–Jul), 0.80 (Aug) |
| Olive | Apr–Oct | 0.65 (Apr–May), 0.70 (Jun–Oct) |

### Results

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

## Part 2: Daily soil water balance and irrigation calendar

📓 Notebook: [02_toprak_su_dengesi.ipynb](02_toprak_su_dengesi.ipynb)

Monthly totals do not tell a farmer **on which day** and **how much** to irrigate. This notebook applies the FAO-56 (chapter 8) daily root-zone water balance to the 2025 tomato season.

- The root zone works like a bucket: the crop uses ETc = Kc × ET₀ each day, rain and irrigation refill it, and any excess drains away.
- **TAW** (total available water) = 150 mm (loam, 1 m root depth). **RAW** = p × TAW = 60 mm, with p = 0.40 for tomato (FAO-56).
- When the root-zone depletion **Dr** exceeds RAW, the model irrigates to refill the bucket. The soil is assumed full on 1 May.

![Daily soil water balance and irrigation calendar](assets/su_dengesi.png)

**Result:** 12 irrigations, 766 mm in total. Every 7 days in June–July, every 11–12 days in August. The total is below the monthly estimate (800 mm) because about 42 mm of depletion remains unirrigated at harvest.

**Scenario: furrow vs drip.** A smaller threshold (p = 0.10) represents frequent, small drip irrigations:

| Scenario | Irrigations | Mean interval (days) | Mean amount (mm) | Total (mm) |
|---|---|---|---|---|
| Furrow (p = 0.40) | 12 | 8.5 | 63.9 | 766 |
| Drip (p = 0.10) | 44 | 2.7 | 18.1 | 798 |

Drip needs slightly **more** water at the root zone, because the soil is kept full (more rain drains away) and less depletion is left at the end of the season. Drip's real saving comes from **system efficiency**, which this model does not include. With assumed efficiencies of 60% (furrow) and 90% (drip), the water applied to the field would be about 1,277 mm and 887 mm, so drip would use about 30% less.

## Limitations

- Kc values are generic FAO-56 values. Real values depend on variety, planting date and local conditions and should be confirmed with an agronomist.
- Irrigation system losses are not included (with ~90% drip efficiency, the applied water would be about 10% higher).
- Part 1 treats all in-season rain as effective and ignores winter rain stored in the soil; Part 2 handles this with a daily water balance.
- Part 2 uses generic TAW and p values and a constant root depth; real soil and root depth should be measured in the field.
- Weather data is model-based (ERA5), not measured at a field station.

## Next steps

- A 7-day irrigation plan using weather forecasts, with system efficiency built in.
- Calibrating the water balance against a field soil moisture sensor.
- A language-model layer that explains the plan to farmers in plain Turkish and English, with automatic checks that the numbers in the text match the calculation.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook et0_sulama_planlayici.ipynb      # Part 1: monthly need, 10 seasons
jupyter notebook 02_toprak_su_dengesi.ipynb       # Part 2: daily water balance
```
Or open the notebooks in Google Colab. No API key is needed. Open-Meteo is free for non-commercial use.

---

## Türkçe

**ET₀ ile Sulama Planlayıcı: İzmir Örneği**

İzmir'de domates ve zeytin ne kadar sulama suyuna ihtiyaç duyuyor ve bu ihtiyaç yıldan yıla ne kadar değişiyor? Bu proje, açık hava verisinden FAO-56 ürün katsayısı yöntemiyle aylık ve sezonluk sulama ihtiyacını hesaplıyor ve on sezonu (2016–2025) karşılaştırıyor.

| Bölüm | Soru | Not defteri |
|---|---|---|
| 1. Bölüm: Aylık ihtiyaç, 10 sezon | Sezon boyunca ne kadar su gerekiyor, yıldan yıla ne kadar değişiyor? | [et0_sulama_planlayici.ipynb](et0_sulama_planlayici.ipynb) |
| 2. Bölüm: Günlük su dengesi | Hangi gün, kaç mm? Karık ve damla karşılaştırması | [02_toprak_su_dengesi.ipynb](02_toprak_su_dengesi.ipynb) |

### 1. Bölüm: Aylık sulama ihtiyacı ve 10 sezon

📓 Not defteri: [et0_sulama_planlayici.ipynb](et0_sulama_planlayici.ipynb)

**Yöntem**

- **Veri:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ERA5 tabanlı). İzmir (38.42, 27.14) için 2016–2025 arası günlük referans evapotranspirasyon (ET₀, FAO-56 Penman-Monteith) ve yağış.
- **Bitkinin su ihtiyacı** = Kc × ET₀. Kc, her ay için ürün katsayısı.
- **Net sulama ihtiyacı** = bitkinin su ihtiyacı − yağış (eksiye düşerse 0).
- **Birim:** 1 mm = 1 L/m² = dekar (1.000 m²) başına 1 ton su.

| Ürün | Sezon | Kc (yaklaşık FAO-56 değerleri) |
|---|---|---|
| Domates | Mayıs–Ağustos | 0,60 (Mayıs), 1,15 (Haziran–Temmuz), 0,80 (Ağustos) |
| Zeytin | Nisan–Ekim | 0,65 (Nisan–Mayıs), 0,70 (Haziran–Ekim) |

**Sonuçlar**

**2025, İzmir:** Sezon boyunca domates için yaklaşık **800 mm** (dekara 800 ton), zeytin için yaklaşık **671 mm** su gerekti. Zeytinin sezonu neredeyse iki kat uzun, ama yaklaşık %16 daha az su istiyor. Sebebi Kc'sinin düşük olması ve Nisan ile Ekim'deki yağışın o aylardaki ihtiyacı karşılaması.

**On sezon (2016–2025):** Tablo ve grafikler için İngilizce bölüme bakabilirsiniz.

**Ana bulgu: Yıllık yağış, sulama ihtiyacı için iyi bir gösterge değil.** Yağışın çoğu kışın, sulama sezonu dışında düşüyor.
- 2021 en yağışlı yıldı (894 mm), ama domates yine 749 mm suya ihtiyaç duydu.
- 2020 kurak bir yıldı (558 mm), ama yağışın daha büyük kısmı Nisan–Ekim arasında düştüğü için zeytinin ihtiyacı sadece 611 mm oldu.
- 2025'te aynı yağış iki ürün için farklı sonuç verdi: Nisan ve Ekim'deki yağmur zeytinin sezonuna denk geldi ama domatesinkine gelmedi. Bu yüzden domates on yılın en yüksek ihtiyacına (800 mm) ulaşırken zeytin ortalama düzeyde kaldı.
- İhtiyacı belirleyen şey yağmurun **ne zaman** yağdığı ve yazın **ne kadar sıcak ve kuru** geçtiği. En kolay (2023) ve en zor (2025) sezon arasında domatesin ihtiyacı yaklaşık %47 farklı.

### 2. Bölüm: Günlük toprak su dengesi ve sulama takvimi

📓 Not defteri: [02_toprak_su_dengesi.ipynb](02_toprak_su_dengesi.ipynb)

Aylık toplamlar çiftçiye **hangi gün** ve **ne kadar** sulayacağını söylemez. Bu not defteri, FAO-56'nın (8. bölüm) günlük kök bölgesi su dengesi yöntemini 2025 domates sezonuna uyguluyor.

- Kök bölgesi bir kova gibi: bitki her gün ETc = Kc × ET₀ kadar su içiyor, yağmur ve sulama kovayı dolduruyor, fazlası süzülüp gidiyor.
- **TAW** (toplam kullanılabilir su) = 150 mm (tınlı toprak, 1 m kök derinliği). **RAW** = p × TAW = 60 mm; domates için p = 0,40 (FAO-56).
- Kök bölgesi açığı **Dr**, RAW'u geçince model kovayı dolduracak kadar sulama yapıyor. 1 Mayıs'ta toprağın dolu olduğu kabul edildi.

**Sonuç:** 12 sulama, toplam 766 mm. Haziran–Temmuz'da 7 günde bir, Ağustos'ta 11–12 günde bir. Toplam, aylık tahminden (800 mm) düşük, çünkü hasatta yaklaşık 42 mm'lik açık sulanmadan kalıyor.

**Senaryo: karık ve damla sulama.** Daha küçük bir eşik (p = 0,10) sık ve az damla sulamayı temsil ediyor. Karıkta 12 sulama (8,5 günde bir, ortalama 64 mm, toplam 766 mm), damlada 44 sulama (2,7 günde bir, ortalama 18 mm, toplam 798 mm). Damla kök bölgesinde biraz **daha fazla** su gerektiriyor, çünkü toprak hep dolu tutulduğu için yağmurun daha fazlası süzülüp gidiyor ve sezon sonunda daha az açık kalıyor. Damlanın gerçek tasarrufu, bu modelin içermediği **sistem veriminden** geliyor: karık için %60, damla için %90 verim varsayılırsa tarlaya verilecek su yaklaşık 1.277 mm ve 887 mm olur, yani damla yaklaşık %30 daha az su kullanır. Grafik için İngilizce bölüme bakabilirsiniz.

### Sınırlar

- Kc değerleri genel FAO-56 değerleri. Gerçek değerler çeşide, ekim tarihine ve yerel koşullara göre değişir; bir agronomistle netleştirilmeli.
- Sulama sistemindeki kayıplar hesaba katılmadı (damla sulamada yaklaşık %90 verimle verilmesi gereken su yaklaşık %10 daha fazla olur).
- 1. bölümde sezon içindeki yağışın tamamı etkili kabul edildi ve toprakta depolanan kış yağışı hesaba katılmadı; 2. bölüm bunu günlük su dengesiyle çözüyor.
- 2. bölümde TAW ve p için genel değerler kullanıldı, kök derinliği sabit kabul edildi; gerçek değerler tarladan ölçülmeli.
- Hava verisi model tabanlı (ERA5), tarladaki bir istasyonun ölçümü değil.

### Sonraki adımlar

- Hava tahminleriyle ve sistem verimiyle 7 günlük sulama planı.
- Su dengesinin tarladaki bir toprak nemi sensörüyle kalibre edilmesi.
- Planı çiftçiye sade bir Türkçe ve İngilizceyle açıklayan, metindeki sayıların hesapla tutarlı olup olmadığını otomatik kontrol eden bir dil modeli katmanı.

### Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook et0_sulama_planlayici.ipynb      # 1. bölüm: aylık ihtiyaç, 10 sezon
jupyter notebook 02_toprak_su_dengesi.ipynb       # 2. bölüm: günlük su dengesi
```
Ya da not defterlerini Google Colab'de açın. API anahtarı gerekmiyor. Open-Meteo ticari olmayan kullanım için ücretsizdir.
