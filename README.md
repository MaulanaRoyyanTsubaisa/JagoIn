<div align="center">

<img src="screenshot/icon.png" width="120" alt="Ikon JagoIn" />

# JagoIn: Catat Keuangan

**Catat uang semudah ngetik chat.** Tulis *"bakso 15rb dan parkir 2rb"*, langsung jadi 2 transaksi lengkap dengan kategorinya.

[![Download APK](https://img.shields.io/badge/Download-APK%20v2.1-7C5CFC?style=for-the-badge&logo=android&logoColor=white)](https://github.com/MaulanaRoyyanTsubaisa/JagoIn/releases/latest/download/JagoIn-v2.1.apk)
[![Video Presentasi](https://img.shields.io/badge/Tonton-Video%20Presentasi-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/YXaIVSLRSUE)

![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![Versi](https://img.shields.io/badge/versi-2.1-7C5CFC)
![Ukuran](https://img.shields.io/badge/ukuran-8.2%20MB-blue)
![Offline](https://img.shields.io/badge/bisa-offline-success)

Proyek Akhir Mata Kuliah **Pemrograman Mobile**<br/>
oleh **Maulana Royyan Tsubaisa**

</div>

---

## 📱 Tampilan

<div align="center">
<table>
  <tr>
    <td align="center"><img src="screenshot/01-beranda.jpg" width="200"/><br/><b>Beranda</b></td>
    <td align="center"><img src="screenshot/05-asisten.jpg" width="200"/><br/><b>Catat secepat chat</b></td>
    <td align="center"><img src="screenshot/02-laporan.jpg" width="200"/><br/><b>Laporan</b></td>
    <td align="center"><img src="screenshot/03-laporan-kategori.jpg" width="200"/><br/><b>Ke mana uangmu?</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshot/06-budget.jpg" width="200"/><br/><b>Budget</b></td>
    <td align="center"><img src="screenshot/04-jurnal.jpg" width="200"/><br/><b>Jurnal harian</b></td>
    <td align="center"><img src="screenshot/07-trading.jpg" width="200"/><br/><b>Jurnal trading</b></td>
    <td align="center">🎬<br/><a href="https://youtu.be/YXaIVSLRSUE"><b>Lihat demonya<br/>di YouTube</b></a></td>
  </tr>
</table>
</div>

## ✨ Fitur

| | Fitur | Keterangan |
|---|---|---|
| 💬 | **Catat secepat chat** | Ketik atau ucapkan *"makan siang 25rb"*, *"gajian 5 juta"*. Satu kalimat bisa berisi beberapa transaksi, kategorinya ditebak otomatis. |
| ⚡ | **Form cepat** | Pilih nominal, pilih kategori, simpan. Tiga ketukan. |
| 📊 | **Laporan lengkap** | Harian, mingguan, bulanan, atau rentang tanggal sendiri. Ada grafik arus kas, donat kategori, dan perbandingan dengan periode sebelumnya. |
| 🎯 | **Budget per kategori** | Batas belanja tiap kategori, dengan peringatan sebelum kebablasan. |
| 📔 | **Jurnal harian** | Catatan dan suasana hati per hari di kalender. |
| 📈 | **Jurnal trading** | Saham, kripto, forex, emas. Untung/rugi, *win rate*, *profit factor*, dan kurva ekuitas dihitung otomatis. |
| 🏆 | **Pencapaian** | XP, level, dan lencana supaya rajin mencatat. |
| 📤 | **Ekspor & backup** | Laporan ke **PDF** dan **CSV/Excel**. Backup dan pulihkan data kapan saja. |
| 🌗 | **Nyaman dipakai** | Tema terang & gelap, Bahasa Indonesia & Inggris, banyak mata uang, pengingat harian. |
| 📴 | **Bisa offline** | Semua data tersimpan di HP, aplikasi tetap jalan tanpa internet. |

## 🔐 Login

Ada tiga cara masuk, pilih yang paling enak:

- **Login dengan Google**: satu ketukan, data otomatis disinkronkan ke cloud dan aman kalau ganti HP.
- **Email & kata sandi**: daftar akun baru, bisa reset kata sandi lewat email.
- **Mode Tamu**: langsung pakai tanpa akun. Data hanya tersimpan di HP ini (bisa ditautkan ke akun nanti).

Akun beserta datanya bisa dihapus kapan saja dari **Pengaturan → Hapus akun**.

## ⬇️ Cara Install

1. Klik tombol **Download APK** di atas, atau klik file **[`JagoIn-v2.1.apk`](JagoIn-v2.1.apk)** di daftar file repo ini lalu tombol unduh (ikon ⬇️). File yang sama juga ada di halaman **[Releases](https://github.com/MaulanaRoyyanTsubaisa/JagoIn/releases/latest)**.
2. Buka file APK yang sudah terunduh di HP Android.
3. Kalau muncul peringatan *"Instal aplikasi tidak dikenal"*, izinkan untuk browser / file manager yang dipakai. Ini normal untuk aplikasi yang dipasang di luar Play Store.
4. Ketuk **Instal**, lalu **Buka**. Pilih login Google, email, atau Mode Tamu.

> **Syarat:** Android 7.0 (Nougat) atau lebih baru. Izin utama: **Internet** (sinkron & login), **Notifikasi** (pengingat harian), dan **Mikrofon** (hanya dipakai saat kamu menekan tombol suara di Asisten).

## 🛠️ Dibangun dengan

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?logo=capacitor&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)

- **Tampilan:** React + TypeScript + Tailwind, dibungkus jadi aplikasi Android native dengan Capacitor.
- **Data lokal:** tersimpan di perangkat, jadi tetap jalan offline.
- **Cloud & login:** Supabase (Google Sign-In, email), sinkron otomatis saat online.
- **Rilis:** APK ditandatangani dan diobfuskasi (R8).

## 🔒 Privasi

Data keuanganmu **tidak pernah dijual** atau dipakai untuk iklan. Aplikasi menampilkan satu iklan sesekali saat dibuka. Tanpa akun pun bisa dipakai penuh lewat Mode Tamu.

---

<div align="center">

Dibuat oleh **Maulana Royyan Tsubaisa** · Proyek Akhir Pemrograman Mobile · 2026

Repo ini hanya berisi aplikasi siap pasang (`JagoIn-v2.1.apk`) dan gambar tampilannya. Kode sumber tidak disertakan.

</div>
