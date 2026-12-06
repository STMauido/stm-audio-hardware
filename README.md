# STM.audio — Donanım (PCB) dosyaları

[STM.audio](https://github.com/STMauido/stm-audio) medya oynatıcısının (Raspberry Pi CM5) yardımcı kartları.
Kartlar **Altium Designer** ile çizildi. Her klasörde şema / 3B görünüm PDF'i ve STEP modeli bulunur.

| Klasör | Kart | Durum |
|---|---|---|
| [`Encoder_File/`](Encoder_File) | Encoder LED halkası (24 adet WS2812) | Çizildi (ENC_V1.0.0) |
| [`adc_fm_module/`](adc_fm_module) | AUX girişi (ADC) + FM radyo modülü | Geliştiriliyor |

---

## Encoder LED halkası — `Encoder_File/`

Ses düğmesinin (döner encoder) çevresine oturan yuvarlak kart. Üzerindeki 24 adresli RGB LED, cihazda
**LED Halka** olarak kullanılır: çalan kapağın / uygulamanın rengi, ses düzeyi yayı, sessizde kırmızı,
beklemede "nefes alma" efekti (ayarlar: Ayarlar › LED Halka).

- **LED:** 24 × WS2812-3528 (zincir halinde, tek veri hattı)
- **Kondansatör:** her LED'in yanında 100 nF (0603), toplam 24
- **Bağlantı:** CN2, 3 pinli 2,50 mm konnektör (DS1069-3MRW6SA): `+5V`, `DIN`, `GND`
- **Cihaza bağlantı:** DIN → CM5 **GPIO 10** (fiziksel pin 19), besleme 5 V
- **Revizyon:** ENC_V1.0.0

Dosyalar:

| Dosya | İçerik |
|---|---|
| `Encoder.pdf` | Şema, PCB yerleşimi ve malzeme listesi (BOM) |
| `Encoder_led_2.step` | 3B model (kutu tasarımı için) |
| `Encoder_led_2_3d.pdf` | 3B görünüm (yalnızca Adobe Acrobat Reader'da görünür) |
| `Encoder_PCB/` | Altium proje dosyaları (`.PrjPcb`, `.SchDoc`, `.PcbDoc`) |

## AUX girişi + FM radyo modülü — `adc_fm_module/`

Cihaza analog ses girişi (AUX) ve FM radyo eklemek için kart. **Geliştirme aşamasında**; şema ve üretim
dosyaları kart denendikten sonra eklenecek.

- **ADC:** Texas Instruments **TLV320AIC3104** ses kodlayıcı (I²S + I²C)
- **FM alıcı:** planlanan Si4703 (RDS)

| Dosya | İçerik |
|---|---|
| `adc_fm_module.step` | 3B model |
| `adc_fm_module_3d.pdf` | 3B görünüm (yalnızca Adobe Acrobat Reader'da görünür) |
| `TLV320AIC3104IRHBR.pdf` | Entegrenin üretici belgesi (datasheet) |

---

## Notlar

- **3B PDF'ler** içlerine gömülü 3B model taşır; tarayıcıda ya da çoğu PDF görüntüleyicide boş sayfa
  görünür. Adobe Acrobat Reader ile açıp modelin üstüne tıklayın.
- **STEP** dosyaları FreeCAD, Fusion 360, KiCad vb. ile açılır; kutu çizimine eklemek için kullanılabilir.
- Cihaz yazılımı ve bağlantı (GPIO) tablosu: [stm-audio / docs/KURULUM.md](https://github.com/STMauido/stm-audio/blob/main/docs/KURULUM.md)
