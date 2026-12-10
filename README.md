# CST Studio Suite ile Anten ve İletim Hattı Simülasyonları

![Banner](docs/images/banner.jpg)

CST Studio Suite (Learning Edition) ile dört RF yapının modellenmesi ve 3D elektromanyetik simülasyonu:

| # | Yapı | Hedef | Bakılan sonuçlar |
|---|---|---|---|
| 1 | **Mikroşerit yama (patch) anten** | 2.4 GHz (2–2.8 GHz bandı), FR-4 alttaş | S11, E/H alanı, uzak alan |
| 2 | **RG-9B/U koaksiyel kablo** | Z₀ = 50 Ω (iç iletken 2.9 mm, dış 9.5 mm, PE dielektrik) | S11, S21 |
| 3 | **WR-340 dikdörtgen dalga kılavuzu** | TE10 kesim frekansı ≈ 1.74 GHz, çalışma bandı 2.2–3.3 GHz | S11, S21, E/H alanı |
| 4 | **Yarım dalga (λ/2) dipol anten** | 1.89 GHz, L = 83.35 mm, Ø 1.5 mm, Zᵢ = 73 Ω | S11, E/H alanı, uzak alan |

Kocaeli Üniversitesi, Elektronik ve Haberleşme Mühendisliği — **Mühendislik Uygulamalarına Giriş** dersi (Bahar 2025, Prof. Dr. Alp Oral Salman).

## Bir bakışta

| Mikroşerit yama anten | λ/2 dipol uzak alan | WR-340 dalga kılavuzu E alanı |
|---|---|---|
| ![](docs/images/patch_model.jpg) | ![](docs/images/dipol_farfield.jpg) | ![](docs/images/waveguide_e_alani.jpg) |
| **Patch S11 (2.4 GHz)** | **Dipol modeli** | **Koaks modeli (RG-9B/U)** |
| ![](docs/images/patch_s11.jpg) | ![](docs/images/dipol_model.jpg) | ![](docs/images/koaks_model.jpg) |

## Hesaplar
- **Dipol:** λ = c / f = 3·10⁸ / 1.89·10⁹ ≈ 158.7 mm. Modelde dipol uzunluğu 83.35 mm alındı. Port empedansı, yarım dalga dipolün giriş direnci olan 73 Ω'a ayarlandı.
- **WR-340 kesim frekansı (TE10):** f_c = c / (2a) = 3·10⁸ / (2 × 86.36 mm) ≈ 1.74 GHz. Bu yüzden bant 2.2 GHz'ten başlatıldı.
- **Koaksiyel empedans:** `Macros → Calculate Analytical Line Impedance` (Coax) ile iç/dış çap ve dielektrik girilerek 50 Ω doğrulandı.
- **Patch besleme hattı:** Mikroşerit hat genişliği `Calculate Analytical Line Impedance` (Thin Microstrip) ile hesaplandı. Port boyutu `Calculate Port Extension Coefficient` makrosuyla ayarlandı.

## Modelleme akışı
- **Patch:** `New Template → Antennas → Planar`, merkez frekans ±0.4 GHz bant. Katmanlar `Brick` ile oluşturuldu: bakır ground, FR-4 (lossy) dielektrik, bakır yama, bakır besleme hattı. Hat ile yama `Boolean → Add` ile birleştirildi. Waveguide port alttan verildi.
- **Koaks:** `3D Simulation → High Frequency`. Önce iç iletken, sonra dielektrik, sonra dış iletken silindirleri oluşturuldu.
- **Dalga kılavuzu:** `Antennas → Waveguide`. Dış gövde (solid1) eksi iç hacim (solid2) `Boolean → Subtract` ile boşaltıldı, iki uca waveguide port tanımlandı.
- **Dipol:** `Antenna → Wire`. Bakır silindir ile vakum besleme bölgesi oluşturuldu, besleme `Boolean → Insert` ile ayrıldı, 73 Ω discrete port tanımlandı.

## Sonuçlar
| Dipol S11 | Dipol E alanı | Patch S11 |
|---|---|---|
| ![](docs/images/dipol_s11.jpg) | ![](docs/images/dipol_e_alani.jpg) | ![](docs/images/patch_s11.jpg) |
| **Patch modeli** | **Patch 2.4 GHz yönlülük** | **Patch uzak alan** |
| ![](docs/images/patch_model.jpg) | ![](docs/images/patch_polar_2v4ghz.jpg) | ![](docs/images/patch_farfield_3d.jpg) |
| **Dalga kılavuzu S21** | **Dalga kılavuzu E alanı** | **Koaks S21** |
| ![](docs/images/waveguide_s21.jpg) | ![](docs/images/waveguide_e_alani.jpg) | ![](docs/images/koaks_s21.jpg) |

- **Patch:** S11'de 2.4 GHz civarında belirgin bir rezonans çukuru var. Uzak alanda ana lob yaklaşık 7.3 dBi, 3 dB hüzme genişliği yaklaşık 78°.
- **Dipol:** S11 çukuru ~1.8 GHz civarında. Uzak alan, dipole özgü simit (donut) biçiminde.
- **Dalga kılavuzu:** Kesim frekansının altında iletim yok, üstünde S21 ≈ 0 dB.
- **Koaks:** Bant boyunca S21 ≈ 0 dB, yani kayıp düşük.

## Klasörler
```
docs/Anten_Projesi_Raporu.pdf          Proje raporu (İngilizce)
docs/images/                           Seçilmiş sonuç görüntüleri
simulasyon_ekran_goruntuleri/          Adım adım CST ekran görüntüleri (tarihli)
```

## Bu repo hakkında
CST proje dosyaları (`.cst`) o dönemden kalmadı. Bu repo, simülasyon sırasında alınan tarihli ekran görüntülerinden ve rapordan Aralık 2026'da oluşturuldu. Commit tarihleri, ekran görüntülerinin alındığı tarihlerdir.

**Mehmed Fatih Demiral**
