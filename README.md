<div align="center">

# Myosa App

**Asisten AI yang bekerja langsung di servermu — dari ponselmu.**

Distribusi resmi APK Myosa App (Android).
Ditenagai backend FastAPI dengan agent loop, kendali berkas, terminal, dan kanal perangkat.

[![Rilis terbaru](https://img.shields.io/github/v/release/reinhald90/Myosa-Rilis?label=versi&style=flat-square)](https://github.com/reinhald90/Myosa-Rilis/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/reinhald90/Myosa-Rilis/total?label=unduhan&style=flat-square)](https://github.com/reinhald90/Myosa-Rilis/releases)
[![Platform](https://img.shields.io/badge/platform-Android%205.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#persyaratan)
[![Lisensi](https://img.shields.io/badge/lisensi-MIT-7C6CF0?style=flat-square)](#lisensi)

[**⬇ Unduh APK terbaru**](https://github.com/reinhald90/Myosa-Rilis/releases/latest) · [Semua versi](https://github.com/reinhald90/Myosa-Rilis/releases) · [Laporkan masalah](https://github.com/reinhald90/Myosa-Rilis/issues)

</div>

---

## Tentang

Myosa App adalah klien Android untuk **Myosa Agent** — asisten AI yang tidak hanya
menjawab, tetapi benar-benar mengeksekusi: membaca dan menulis berkas, menjalankan
perintah di server, memantau layanan, sampai mengendalikan perangkat Android.

Semua aksi yang mengubah sistem ditampilkan sebagai permintaan izin. Tidak ada
tindakan diam-diam.

## Fitur

| Kemampuan | Keterangan |
|---|---|
| **Chat streaming** | Jawaban mengalir real-time lewat WebSocket, lengkap dengan blok kode dan tombol salin |
| **Kendali server** | Baca/tulis berkas, terminal, pemantauan layanan, log, dan status sistem |
| **Kendali perangkat** | Info baterai, penyimpanan, jaringan, sensor, kamera, lokasi, SMS, TTS lewat kanal native |
| **Riwayat percakapan** | Tersimpan persisten di server, bisa dicari dan dibuka ulang |
| **Multimodal** | Kirim gambar sebagai lampiran; dikirim inline ke model |
| **Mode kerja** | dev, eng, ops, cyber, data, riset — masing-masing punya panduan perilaku |
| **Tingkat izin** | L0 baca-saja sampai L3 penuh, bisa diubah kapan saja |
| **Rail navigasi** | Chat, Agent, Files, Terminal, Phone selalu terjangkau satu ketukan |

## Unduh & Pasang

1. Buka halaman [Releases](https://github.com/reinhald90/Myosa-Rilis/releases/latest).
2. Unduh berkas `myosa-agent-<versi>.apk` terbaru.
3. Buka berkas di perangkat, izinkan **"instal dari sumber ini"** bila diminta.
4. Jalankan aplikasi, lalu isi **URL backend** dan **token** di tab Server.

> APK ditandatangani dengan kunci rilis yang sama, sehingga pembaruan dapat
> dipasang di atas versi sebelumnya tanpa menghapus data.

## Riwayat versi

| Versi | Build | Sorotan | Berkas |
|---|---|---|---|
| **1.5.1** | 9 | Rail navigasi ikon, perbaikan kode inline markdown | `myosa-agent-1.5.1.apk` |
| 1.4.0 | 8 | Poles UI/UX: token desain, komponen baru, header & composer baru | `myosa-agent-1.4.0.apk` |
| 1.0.0 (multimodal) | 1 | Lampiran gambar inline ke model | `myosa-agent-multimodal.apk` |
| 1.0.0 | 1 | Build awal: chat streaming, kendali server & perangkat | `myosa-agent-v1.3.apk` |

Setiap rilis menyertakan catatan perubahan, ukuran berkas, dan sidik `sha256`.

## Verifikasi unduhan

Selalu cocokkan sidik berkas sebelum memasang:

```bash
sha256sum myosa-agent-1.5.1.apk
# d2a5e2964dde2ea3d6395b84584dad043163aed550cf678ca0182aa34afc1277
```

Di Windows (PowerShell):

```powershell
Get-FileHash myosa-agent-1.5.1.apk -Algorithm SHA256
```

## Persyaratan

- **Android 5.0 (API 21)** atau lebih baru
- Server yang menjalankan **Myosa Backend** (FastAPI) dan dapat dijangkau perangkat
  (lewat HTTPS, SSH tunnel, atau WireGuard)
- Kunci API penyedia model (OpenAI-compatible) yang diisi lewat aplikasi

## Arsitektur

```
Aplikasi Android (Flutter)
   ├── WS  /ws/chat    → chat + agent loop (streaming)
   ├── WS  /ws/phone   → kanal perangkat (native + Termux:API)
   └── REST /api/*     → berkas, pengaturan, riwayat, doctor, tim
            ↓
Backend FastAPI (uvloop + httptools + orjson + gzip)
            ↓
Myosa Agent engine → Penyedia AI (OpenAI-compatible)
```

## Keamanan

- Setiap aksi yang mengubah sistem meminta izin eksplisit di aplikasi.
- Aturan keras yang tidak bisa dibuka lewat izin: menghapus root/home, memformat
  disk, mematikan server, mematikan SSH/firewall, menghapus akun, menghapus log.
- Token autentikasi wajib untuk seluruh endpoint dan kanal WebSocket.
- Kunci API dan token disimpan di server, bukan di dalam APK.

## Dukungan

- **Masalah atau saran:** buka [Issues](https://github.com/reinhald90/Myosa-Rilis/issues)
- **Catatan rilis:** lihat [Releases](https://github.com/reinhald90/Myosa-Rilis/releases)

## Lisensi

Dirilis di bawah **MIT License**. Silakan gunakan, ubah, dan sebarkan dengan
menyertakan atribusi.

---

<div align="center">

**Dibuat dan dipelihara oleh [Azure Tech](https://github.com/reinhald90) · [@ reinhald90](https://github.com/reinhald90)**

<sub>Myosa App — asisten yang benar-benar bekerja, bukan sekadar menjawab.</sub>

</div>
