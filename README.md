# Rig NOR & SYSCON PS4 / PS5 + UART PS3 / PS4 / PS5 dari YD-RP2040

[English](README_EN.md)

Rig gratis dari papan **YD-RP2040** untuk membaca dan menulis **NOR PS4 & PS5**, memperbaiki **SYSCON PS4**, dan membaca **UART PS3 / PS4 / PS5**. Rig ini dipakai bersama aplikasi **Admiral Revert Pro**.

> Firmware rig hanya bekerja bersama aplikasi resmi Admiral. Tidak bisa dipakai dengan tool atau firmware lain.

## Unduh aplikasi

| Platform | Unduhan |
|---|---|
| Android (APK) | [Admiral Revert Pro 1.1.55 untuk Android](https://admiral-chat-api.enggaps.workers.dev/content/media/content/admiral-revert-pro-1.1.55.apk) |
| Windows | Admiral Revert Pro untuk Windows (segera tersedia) |

Daftar akun gratis langsung dari aplikasi: isi nama/toko, No. HP/WhatsApp, alamat, dan foto, lalu tunggu persetujuan admin. Aplikasi terbuka otomatis setelah disetujui.

## Panduan perakitan lengkap

Daftar komponen, peta pin bergambar, sambungan UART, aturan kabel, dan langkah aman ada di artikel:
**https://admiral-game.com/artikel/rakit-rig-nor-syscon-uart-ps3-ps4-ps5-yd-rp2040**

Rig NOR dan rig SYSCON adalah dua papan terpisah. Pakai satu rig untuk satu pekerjaan.

### Rig NOR (+ UART)

| Pin YD-RP2040 | Fungsi | Ke |
|---|---|---|
| GP2 | CLK / SCK | SCK (CLK) chip NOR |
| GP3 | SI (MOSI) | SI / DI chip NOR |
| GP4 | SO (MISO) | SO / DO chip NOR |
| GP5 | CS# | CE# / CS# chip NOR |
| 3V3 | Daya chip | VCC chip lewat dioda Schottky (anoda di 3V3, katoda di VCC) |
| GND | Ground | GND konsol |
| GP1 (opsional) | UART RX | TX UART konsol, atau TX EMC |
| GP0 (opsional) | UART TX | RX EMC (hanya untuk error log EMC) |

Hanya untuk chip NOR 3,3 V (PS4 SPI dan PS5 W25Q16JV). Konsol wajib dicabut dari listrik.

![Rig NOR](https://admiral-game.com/uploads/public/artikel/rakit-rig-yd-rp2040/rig_nor_yd_rp2040.jpg)

### UART (pin ada di rig NOR, 115200 baud)

- **Merekam log boot UART:** cukup 1 kabel, TX UART konsol ke **GP1**, ditambah **GND**.
- **Membaca error log EMC (deteksi kerusakan):** 2 kabel, TX EMC ke **GP1** dan **GP0** ke RX EMC, ditambah **GND**.

### Rig SYSCON

| Pin YD-RP2040 | Fungsi | Ke |
|---|---|---|
| GP0 | TOOL0 (pull-up 2,2 kΩ ke 3V3) | TOOL0 SYSCON |
| GP1, GP2, GP3, GP4 | Suplai VDD SYSCON (keempatnya disatukan) | VDD SYSCON |
| GP5 | Gate MOSFET N-channel (contoh AO3400A) | Drain ke VDD SYSCON, Source ke GND |
| GP6 | /RESET | RESET SYSCON |
| GND | Ground | GND konsol |

Pakai MOSFET N-channel SOT-23 logic-level dan pasang sedekat mungkin dengan SYSCON.

![Rig SYSCON](https://admiral-game.com/uploads/public/artikel/rakit-rig-yd-rp2040/rig_syscon_yd_rp2040.jpg)

## Mau lebih praktis?

Rig **Fusion** siap pakai: SYSCON PS4, UART, NOR PS4 / PS5, dan NOR PS3 dengan soket TSOP56 dalam satu alat yang sudah teruji, tinggal colok. Harga dan stok lewat [WhatsApp](https://wa.me/6285157606014) atau [Facebook](https://web.facebook.com/enggaps). Detailnya ada di bagian Fusion pada [artikel](https://admiral-game.com/artikel/rakit-rig-nor-syscon-uart-ps3-ps4-ps5-yd-rp2040).

## Tautan

- Artikel: https://admiral-game.com/artikel/rakit-rig-nor-syscon-uart-ps3-ps4-ps5-yd-rp2040
- Repo: https://github.com/enggaps/nor-syscon-uart-ps3-ps4-ps5-yd-rp2040
- Facebook: https://web.facebook.com/enggaps
- WhatsApp: https://wa.me/6285157606014
