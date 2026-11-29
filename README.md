# Ahşap mobilya ve iç mekân bölmelerinin sismik davranışı — analiz kodu ve verileri

Bu depo, *Ahşap mobilya ve iç mekân bölmelerinin sismik davranışı: FEMA P-58 ve Monte Carlo benzetimiyle hasar ve onarım tahmini* başlıklı makalenin (Mobilya ve Ahşap Malzeme Araştırmaları Dergisi) analiz kodunu, işlenmiş verilerini ve çıktılarını içerir.

*English summary: Code, processed data and outputs for a probabilistic study of wooden furniture overturning and wood-based partition/wall-finish repair consequences, combining FEMA P-58 component fragilities (NHERI SimCenter DLML), the New Zealand Strong Motion Database flat-file, and instrumented-building floor records in a calibrated flexural–shear continuum model with Monte Carlo simulation.*

## Klasör yapısı

```
code/            Python analiz kodu (çalıştırma sırası aşağıda)
data/raw/        Açık kaynak ham veriler (depoya eklenmez; indirme bilgisi data/raw/README.md'de)
data/processed/  Ayıklanmış kayıtlar, eşleştirilmiş bina kayıtları, bileşen parametreleri
outputs/         Çizelge ve şekillerin dayandığı sayısal sonuçlar (CSV)
figures/         Makaledeki şekiller (Şekil 1–9)
```

## Veri kaynakları

| Kaynak | Kullanım | Erişim |
|---|---|---|
| NHERI SimCenter Damage and Loss Model Library (DLML), FEMA P-58 2. baskı bileşen verileri | 19 bileşenin kırılganlık ve onarım parametreleri | https://github.com/NHERI-SimCenter/DamageAndLossModelLibrary, 3 Ekim 2026 tarihli `869423b` kaydı |
| GeoNet veri deposu, `nzsmd-flatfiles` | 4 284 kayıt (eksik ordinatlılar çıkarıldıktan sonra 4 266) | https://github.com/GeoNet/data |
| GeoNet veri deposu, `strong-motion-peaks` (1966–2015) | 11 aletli binada 69 kayıt çifti | https://github.com/GeoNet/data |

Ham veriler kaynakların kendi lisanslarıyla dağıtılır; bu depoda yalnızca indirme ve ayıklama adımları ile işlenmiş türevler bulunur. Son erişim: 19.10.2026.

## Çalıştırma

Hesaplar Python 3.13 ile NumPy, SciPy, pandas ve matplotlib kullanılarak yapılmıştır. Analizler sabit tohumla (`20261019`) başlatılır ve aynı sürümlerle yeniden üretilebilir.

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Kod dosyalarının çalıştırma sırası, makaledeki yöntem akışıyla (Çizelge 2) aynıdır:

| Adım | İşlem | Kod dosyası |
|---|---|---|
| 1 | Bileşen seçimi | `code/` — eklenecek |
| 2 | Kayıt ayıklama ve ölçekleme | `code/` — eklenecek |
| 3 | Bina kayıtlarını eşleştirme | `code/` — eklenecek |
| 4–5 | Belirsizlik örneklemesi ve kat talebi modeli | `code/` — eklenecek |
| 6 | Medyan kalibrasyonu (cA, cV) | `code/` — eklenecek |
| 7–8 | Hasar olasılığı ve onarım sonuçları | `code/` — eklenecek |
| 9 | Ankraj kapasitesi ve narinlik ters çözümü | `code/` — eklenecek |
| 10 | Kırılganlık uydurma ve duyarlılık analizi | `code/` — eklenecek |
| — | Şekiller | `code/` — eklenecek |

## Atıf

Bu depoyu kullanırsanız lütfen makaleye ve depo DOI'sine atıf yapınız (`CITATION.cff`).

## Lisans

Kod: MIT (`LICENSE`). İşlenmiş veriler ve çıktılar: CC BY 4.0. Ham veriler kaynaklarının lisanslarına tabidir.
