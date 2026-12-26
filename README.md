<p align="center">
  <img src="docs/images/ikon-wordku.png" alt="Ikon WordKu" width="112" height="112">
</p>

<h1 align="center">WordKu</h1>

<p align="center">
  Pengolah kata sumber terbuka untuk menulis laporan, tugas, surat, dan dokumen teknis.<br>
  Membuka dan menyimpan .docx, bekerja luring, tanpa akun, tanpa iklan.
</p>

<p align="center">
  <a href="https://github.com/andriyanto/wordku-release/releases/latest"><b>Unduh versi terbaru</b></a> ·
  <a href="https://www.youtube.com/playlist?list=PLd7CRfwocYkk"><b>Video tutorial</b></a> ·
  <a href="#dukungan"><b>Dukungan</b></a>
</p>

<p align="center">
  <img src="docs/images/wordku.png" alt="Jendela WordKu di Windows: laporan dengan daftar isi di tengah, dan panel AI Agent di kanan" width="100%">
</p>

*WordKu is a free, open-source word processor for Windows, macOS and Linux. Download it from
[Releases](https://github.com/andriyanto/wordku-release/releases/latest).*

## Unduh

Buka [rilis terbaru](https://github.com/andriyanto/wordku-release/releases/latest), lalu pilih
berkas di bagian **Assets**. Tidak perlu akun GitHub.

| Komputer Anda | Berkas yang diunduh |
|---|---|
| Windows, kebanyakan laptop dan PC (Intel atau AMD) | `wordku-<versi>-windows-x64.msi` |
| Windows dengan prosesor Snapdragon (ARM64) | `wordku-<versi>-windows-arm64.msi` |
| macOS (Apple silicon dan Intel) | `wordku-<versi>-macos-universal.dmg` |
| Linux | `.AppImage`, `.deb`, `.rpm`, atau `.tar.gz` untuk `x86_64` atau `aarch64` |

Tidak yakin dengan jenis prosesor Windows Anda? Buka **Settings › System › About** dan lihat
**System type**.

Tersedia juga versi tanpa pemasangan untuk Windows, yaitu berkas berakhiran `-portable.zip`.
Berkas "Source code" di setiap rilis dibuat otomatis oleh GitHub dan bukan kode sumber WordKu.

## Pasang

**Windows**

1. Buka berkas `.msi` yang sudah diunduh.
2. Kalau muncul "Windows protected your PC", klik **More info**, lalu **Run anyway**.
3. Ikuti petunjuk pemasangannya. Hak administrator tidak diperlukan.

**macOS**

1. Buka berkas `.dmg`, lalu seret WordKu ke folder Applications.
2. Kalau macOS menolak membukanya, buka **System Settings › Privacy & Security**, lalu klik
   **Open Anyway**.

Peringatan itu muncul karena berkas WordKu belum ditandatangani secara digital. Unduh WordKu hanya
dari halaman ini. Untuk memastikan berkasnya utuh, cocokkan dengan `SHA256SUMS.txt` di rilis yang
sama. Di Windows, jalankan perintah ini di PowerShell:

```powershell
Get-FileHash .\wordku-<versi>-windows-x64.msi
```

WordKu memberi tahu bila ada versi baru, tetapi tidak memasangnya sendiri. Unduh dan pasang versi
baru dari halaman ini.

## Yang bisa dilakukan

- **Menulis dan menata:** gaya, daftar bertingkat, tabel, kolom, header dan footer, halaman sampul.
- **Referensi:** daftar isi, catatan kaki, sitasi, daftar pustaka, dan indeks.
- **Visual:** gambar, grafik, bentuk, SmartArt, dan rumus matematika.
- **Surat massal:** surat, amplop, dan label dari daftar penerima.
- **Formula:** menghitung rumus di dalam dokumen, dengan variabel, fungsi matematika, dan satuan SI.
- **Canvas:** sketsa dan diagram di atas kertas milimeter, dengan simbol teknik sipil dan kelistrikan.
- **Meninjau:** ejaan, komentar, lacak perubahan, dan perbandingan dokumen.
- **Berkas:** membaca dan menulis `.docx`, `.odt`, `.rtf`, `.html`, `.md`, `.tex`, dan `.txt`, serta
  ekspor PDF.
- **Perlindungan:** kata sandi dokumen, pembatasan penyuntingan, dan pemulihan dokumen yang belum
  disimpan.
- **AI Agent (opsional):** meminta bantuan Claude untuk membaca dan mengubah dokumen. Fitur ini
  memerlukan Claude Code dan akun Claude atau API key Anda sendiri.

Yang belum tersedia antara lain dikte suara, terjemahan, video dan gambar daring, serta add-in.

Dokumen Anda tetap di komputer Anda, kecuali yang Anda minta dikerjakan oleh AI Agent.
Selengkapnya ada di bagian [Privasi](https://github.com/andriyanto/wordku#privasi).

## Video tutorial

Cara memakai WordKu dan fitur-fiturnya tersedia di YouTube:

**[▶ Tonton playlist tutorial WordKu](https://www.youtube.com/playlist?list=PLd7CRfwocYkk)**

Panduan tertulis: [Formula](https://github.com/andriyanto/wordku/blob/main/docs/manual/Panduan_Formula_WordKu.docx)
dan [Canvas](https://github.com/andriyanto/wordku/blob/main/docs/manual/Panduan_Canvas_WordKu.docx).

## Dukungan

WordKu gratis digunakan. Jika bermanfaat, Anda dapat mendukung pengembangnya secara sukarela.

| Dompet | Nomor | Atas nama |
|---|---|---|
| GoPay | `085110534589` | Andri Yanto |
| DANA | `085110534589` | Andri Yanto |

Pastikan nama penerimanya sesuai sebelum mengirim. Terima kasih atas dukungan Anda.

## Bertanya dan melapor

- **Pertanyaan dan ide:** [GitHub Discussions](https://github.com/andriyanto/wordku/discussions)
  atau [grup WhatsApp](https://github.com/andriyanto/wordku#komunitas)
- **Masalah atau bug:** [Issues](https://github.com/andriyanto/wordku/issues). Sertakan versi WordKu
  dan sistem operasi Anda.

## Lisensi dan kode sumber

WordKu dikembangkan oleh Andri Yanto dari [WordCraft](https://github.com/storytold/wordcraft), dan
berlisensi GPL-3.0 atau yang lebih baru sejak versi 2.0.0. Kode sumbernya ada di
[andriyanto/wordku](https://github.com/andriyanto/wordku).

<details>
<summary>Untuk pengelola: cara rilis dibuat</summary>

`.github/workflows/release.yml` membangun commit andriyanto/wordku yang dipilih, dengan font, data
ejaan, dan terjemahan dari andriyanto/wordku-support, lalu menyimpan rilis berstatus **draf** di
sini. Pemilik memeriksanya, menulis catatan rilis, dan menerbitkannya. Tidak ada yang terbit
otomatis.

Rilis sampai v1.4.0 semula terbit di andriyanto/wordku.
`.github/workflows/import-releases.yml` menyalinnya ke sini beserta berkas dan catatannya, setelah
mencocokkan ukuran dan `SHA256SUMS.txt`.

</details>
