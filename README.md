# esp32s3-control-board

![Foto fisik esp32s3-control-board](Doc/fisik.jpeg)

Papan kontrol dan pengembangan (*control & I/O board*) berbasis **ESP32-S3-WROOM-1 (N16R8)** yang dirancang menggunakan **KiCad 10.0.7** dengan ukuran 100 × 100 mm (2 layer). Mengintegrasikan regulator daya ganda (12–24 V DC / USB 5 V), proteksi ESD USB native, antarmuka input sensor (analog, digital, I2C, SPI, UART0), serta output aktuator (relay SPDT, MOSFET *low-side*, servo, dan header driver stepper).

> **Catatan penamaan internal:** file sumber KiCad di folder `kicad/` dan file produksi di `Fabrication/` tetap menggunakan nama dasar `tubes-pcb-esp32-s3.*` sesuai berkas desain asli agar tautan skematik hierarki tetap utuh.

## Spesifikasi Hardware

| Parameter | Nilai |
| --- | --- |
| Mikrokontroler | `ESP32-S3-WROOM-1` (N16R8 — `IO35`–`IO37` tidak digunakan / khusus PSRAM) |
| Dimensi PCB | 100,00 × 100,00 mm (*centerline* `Edge_Cuts`), fillet sudut R3 mm, 4× lubang mounting Ø3,20 mm |
| Layer & Material | 2 layer FR4 (dielektrik 1,51 mm), tebal total 1,6 mm, tembaga 35 µm (`F.Cu` / `B.Cu`), top silkscreen (`F.Silkscreen`) |
| Aturan Desain (`job.gbrjob`) | Min. lebar jalur 0,30 mm, *track-to-track* 0,30 mm, *pad-to-pad* & *pad-to-track* 0,254 mm, *track/region-to-region* 0,60 mm |
| Catu Daya | Barrel jack 12–24 V DC (`J7`) atau USB-B 5 V (`J6`), fuse `F1`/`F2`, proteksi polaritas balik `D3` (`SS34`) |
| Regulasi Daya | Buck `U2` (`LM2596S-5`, 5 V) dan LDO `U3` (`AMS1117-3.3`, 3,3 V) |
| Total Komponen (`BOM.xlsx`) | 68 baris / 92 total kuantitas (67 komponen fisik + 25 *test point* `TP*`) |
| Ekspor Gerber | KiCad 10.0.7 — 26 Desember 2026 (status revisi internal di `job.gbrjob`: `rev?`) |

## Struktur Skematik Hierarki

| Sheet | File | Fungsi |
| --- | --- | --- |
| `/` | `tubes-pcb-esp32-s3.kicad_sch` | Blok utama & 4 lubang mounting (`H1`–`H4`) |
| `/INPUT/` | `input_sch.kicad_sch` | USB-B + ESD (`USBLC6-2SC6`), input Analog, Digital, SPI, I2C, UART0, label UART1 |
| `/POWER SUPPLY/` | `power.supply_sch.kicad_sch` | Input 12–24 V, jumper `J8`, saklar `SW1`, buck `LM2596S-5`, LDO `AMS1117-3.3` |
| `/MICROCONTROLLER UNIT/` | `microcontroller.unit_sch.kicad_sch` | `ESP32-S3-WROOM-1`, decoupling, tombol `RST`/`BOOT` |
| `/INDIKATOR/` | `indikator_sch.kicad_sch` | LED indikator daya +3,3 V & +5 V serta RGB `WS2812B` |
| `/OUTPUT/` | `output_sch.kicad_sch` | Relay SPDT, MOSFET `AO3400A`, servo, header stepper, ekspansi GPIO, rail daya tambahan |

## Konfigurasi Catu Daya (`J8` & `SW1`)

| Mode Daya | Jumper `J8` (`JUMPER POWER`) | Saklar `SW1` (`SW_SPDT`) | Alur Daya |
| --- | --- | --- | --- |
| PSU 12–24 V (`J7`) | Pin **2–3** (`VIN` → `VIN PSU`) | Pin **1–2** (`+5V` → `VIN USB`) | `VIN` → `LM2596S-5` → `+5V` → `AMS1117-3.3` → `+3.3V` |
| USB 5 V (`J6`) | Pin **1–2** (`VBUS` → `VIN PSU`) | Pin **2–3** (`VIN PSU` → `VIN USB`) | `VBUS` → `AMS1117-3.3` → `+3.3V` (*bypass* `LM2596S-5`, karena `LM2596-5.0` butuh input min. 7 V untuk regulasi 5 V) |

> **Peringatan:** Jangan menyetel `J8` di **2–3** bersamaan dengan `SW1` di **2–3**, karena tegangan 12–24 V akan masuk langsung ke `U3` (`AMS1117-3.3`, batas maksimum absolut input 15 V).

## Pemetaan Konektor & Pinout

| Ref | Label / Tipe | Pinout |
| --- | --- | --- |
| `J1` | `INPUT_SPI` (JST-XH 6P) | 1: `+5V`, 2: `GND`, 3: `IO38_CS`, 4: `IO39_SCK`, 5: `IO40_MISO`, 6: `IO41_MOSI` |
| `J2` | `INPUT_ANALOG` (JST-XH 3P) | 1: `+3.3V`, 2: `GND`, 3: `IO1_AIN` (pull-up `R1` 4,7 kΩ, `C1` 100 nF) |
| `J3` | `INPUT_DIGITAL` (JST-XH 3P) | 1: `+5V`, 2: `GND`, 3: `IO42_DIN` (pull-up `R2` 4,7 kΩ ke `+5V`, seri `R3` 330 Ω — lihat *Known Issues*) |
| `J4` | `UART_0` (JST-XH 3P) | 1: `TX0` (ke pin 36 `RXD0` U4), 2: `RX0` (ke pin 37 `TXD0` U4), 3: `GND` |
| `J5` | `INPUT_I2C` (JST-XH 4P) | 1: `+3.3V`, 2: `GND`, 3: `IO47_SCL` (pull-up `R4` 4,7 kΩ), 4: `IO48_SDA` (pull-up `R5` 4,7 kΩ) |
| `J6` | `USB_B` | Native USB `U4` pin 13 (`USB_D-`) & 14 (`USB_D+`), proteksi ESD `USBLC6-2SC6`, fuse `F1` |
| `J9` | `OUTPUT_STEPPER` (JST-XH 6P) | 1: `+5V`, 2: `GND`, 3: `IO12_STEP`, 4: `IO13_DIR`, 5: `IO14_EN`, 6: `+3.3V` |
| `J10` | `OUPUT_RELAY` (TerminalBlock 3P 2,54 mm) | 1: `NO` (`K1` pin 3), 2: `COM` (`K1` pin 1), 3: `NC` (`K1` pin 4) — driver `IO10_RLY` via `SS8050` |
| `J11` | `GPIO_EKSPANSI_2` (Header 1×4) | 1: `IO46_EKS`, 2: `IO3_EKS`, 3: `IO45_EKS`, 4: `IO2_EKS` |
| `J12` | `GPIO_EKSPANSI _1` (Header 2×5) | 1: `NC`, 2: `IO4_EKS`, 3: `IO8_EKS`, 4: `IO5_EKS`, 5: `IO18_EKS`, 6: `IO6_EKS`, 7: `IO17_EKS`, 8: `IO7_EKS`, 9: `IO16_EKS`, 10: `IO15_EKS` |
| `J13` | `OUT_MOSFET` (JST-XH 2P) | 1: `OUT_MOSFET` (drain `Q2` `AO3400A`), 2: `VIN` — driver `IO11_MOSFET`, flyback `D10` (`SS34`) |
| `J14` | `V_5V` (Header 1×2) | 1–2: `+5V` |
| `J15` | `V_3.3V` (Header 1×2) | 1–2: `+3.3V` |
| `J16` | `GND` (Header 1×2) | 1–2: `GND` |
| `J18` | `OUTPUT_SERVO` (JST-XH 3P) | 1: `+5V` (`C14` 220 µF), 2: `GND`, 3: `IO9_SERVO` |

## Struktur Repositori

* `kicad/` — file desain sumber KiCad 10.0.7 (`.kicad_pro`, `.kicad_pcb`, 6 file `.kicad_sch`).
* `Fabrication/` — 11 file Gerber, drill (`PTH.drl` 183 lubang, `NPTH.drl` 6 lubang), dan `job.gbrjob` siap cetak.
* `BOM/` — daftar komponen (`BOM.xlsx`).
* `Doc/` — dokumentasi skematik PDF (`skematik.pdf`) dan foto fisik board (`fisik.jpeg`).

## Known Issues / Catatan Revisi

* **Footprint kustom `SW1`:** komponen `SW1` (`SW_SPDT`) merujuk ke footprint kustom `SWITCH_TUBES:SWITCH_TUBES`, yang tidak disertakan dalam repositori ini.
* **`D6` (`WS2812B`):** `R12` (330 Ω, tertulis `330R` di BOM) saat ini terpasang seri di jalur catu `VDD` (+5 V), bukan di jalur data `DIN` (`IO21_WS`). Karena WS2812B bekerja pada catu 5 V (rating 3,5–5,3 V) dan referensi rangkaian merekomendasikan resistor 300–500 Ω pada jalur data `DIN`, resistor seri di `VDD` berisiko menurunkan tegangan catu LED.
* **`J3` (`INPUT_DIGITAL`):** pull-up `R2` (4,7 kΩ) terhubung ke `+5V` menuju `IO42_DIN`, padahal modul `ESP32-S3-WROOM-1` beroperasi pada 3,0–3,6 V dengan batas input tinggi `VDD + 0,3 V` (tidak toleran 5 V). Revisi berikutnya sebaiknya mengubah pull-up ke `+3.3V` atau menambahkan pembagi tegangan / *level shifter*.
* **Label `UART_0` & metadata:** label `TX0`/`RX0` pada `J4` disilangkan terhadap `TXD0`/`RXD0` modul `U4` (perhatikan saat menyambung adaptor USB-UART); blok `INPUT UART 1` hanya berisi label tanpa konektor; kolom *Datasheet* `C9` pada `BOM.xlsx` berisi tautan toko; beberapa penamaan belum seragam (`OUPUT_RELAY`, `GPIO_EKSPANSI _1`, `330R` vs `330`, `4k7` vs `4K7`); dan `TP38` berlabel `TPSERVO_GND` di area `OUTPUT STEPPER`.

## Author

Rafi Rafsanjani — Rekayasa Instrumentasi dan Otomasi, Institut Teknologi Sumatera (ITERA).
