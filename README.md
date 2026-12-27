<p align="center">
  <a href="https://jrg-lang.org/id/ide.html">
    <picture>
      <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset=".github/banner-malam-diam.webp">
      <source media="(prefers-color-scheme: dark)" srcset=".github/banner-malam.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset=".github/banner-siang-diam.webp">
      <img src=".github/banner-siang.webp" alt="IDE yang menjadikan HP-mu komputer: HP yang bayangannya berbentuk laptop" width="100%">
    </picture>
  </a>
</p>

<h1 align="center">JRG IDE++</h1>

<p align="center">
  Menulis, menjalankan, dan membungkus kode jadi APK, langsung dari HP.<br>
  Ada juga untuk Linux, macOS, dan Windows.
</p>

<p align="center">
  <a href="https://jrg-lang.org/id/ide.html">Halaman web</a> ·
  <a href="#unduh">Unduh</a> ·
  <a href="https://github.com/Olsyren/jrg-ide/releases/latest">Catatan rilis</a> ·
  <a href="RANCANGAN.md">Rancangan</a> ·
  <a href="https://github.com/Olsyren/jrg">Bahasa JRG</a>
</p>

---

## Unduh

| sistem | unduhan | ukuran |
|---|---|---|
| **Android** 8 ke atas, arm64 | [`jrg-ide-plus-1.0.0-android-arm64.apk`](https://github.com/Olsyren/jrg-ide/releases/download/v1.0.0/jrg-ide-plus-1.0.0-android-arm64.apk) | 38 MB |
| **Linux** x86_64: Ubuntu 22.04, Debian 12, atau lebih baru | [`jrg-ide-plus-1.0.0-linux-x86_64.tar.gz`](https://github.com/Olsyren/jrg-ide/releases/download/v1.0.0/jrg-ide-plus-1.0.0-linux-x86_64.tar.gz) | 22 MB |
| **macOS** 11 ke atas, Apple Silicon | [`jrg-ide-plus-1.0.0-macos-aarch64.tar.gz`](https://github.com/Olsyren/jrg-ide/releases/download/v1.0.0/jrg-ide-plus-1.0.0-macos-aarch64.tar.gz) | 20 MB |
| **macOS** 11 ke atas, Intel | [`jrg-ide-plus-1.0.0-macos-x86_64.tar.gz`](https://github.com/Olsyren/jrg-ide/releases/download/v1.0.0/jrg-ide-plus-1.0.0-macos-x86_64.tar.gz) | 21 MB |
| **Windows** 10 dan 11 | [`jrg-ide-plus-1.0.0-windows-x86_64.zip`](https://github.com/Olsyren/jrg-ide/releases/download/v1.0.0/jrg-ide-plus-1.0.0-windows-x86_64.zip) | 21 MB |

Mesin JRG sudah ada di dalam semua paket. Langkah pasangnya di [Memasang](#memasang).

## Semua panel, sejauh satu ketukan

<table>
  <tr>
    <td width="33%" valign="top"><img src=".github/gambar/layar-tulis.webp" alt="Penyunting membuka nilai.jrg dengan sorotan sintaks"></td>
    <td width="33%" valign="top"><img src=".github/gambar/layar-keluaran.webp" alt="Panel Keluaran menampilkan hasil program"></td>
    <td width="33%" valign="top"><img src=".github/gambar/layar-konsol.webp" alt="Panel Konsol menjalankan jrgc nilai.jrg"></td>
  </tr>
  <tr>
    <td valign="top"><b>Tulis</b><br>Sorotan sintaks, saran ketik, dan baris simbol di atas papan ketik HP.</td>
    <td valign="top"><b>Keluaran</b><br>Tekan tombol jalankan. Program yang meminta masukan bisa dijawab di sini.</td>
    <td valign="top"><b>Konsol</b><br>Terminal sungguhan. <code>vi</code>, <code>top</code>, dan Ctrl+C bekerja.</td>
  </tr>
  <tr>
    <td valign="top"><img src=".github/gambar/layar-masalah.webp" alt="Panel Masalah menunjuk nama variabel yang salah ketik di baris 19"></td>
    <td valign="top"><img src=".github/gambar/layar-cari.webp" alt="Mencari kata jumlah di semua berkas"></td>
    <td valign="top"><img src=".github/gambar/layar-ai.webp" alt="Panel Asisten AI dengan kotak pertanyaan"></td>
  </tr>
  <tr>
    <td valign="top"><b>Masalah</b><br>Galat ketahuan sebelum dijalankan. Ketuk, kursornya pindah ke baris itu.</td>
    <td valign="top"><b>Cari</b><br>Cari dan ganti di semua berkas. Versi lamanya masuk Riwayat.</td>
    <td valign="top"><b>AI</b><br>Opsional, pakai penyedia pilihanmu. Usulannya baru berlaku setelah kamu terapkan.</td>
  </tr>
</table>

Ada juga panel Git (perubahan, commit, cabang, riwayat, tarik, dan dorong), pohon berkas, daftar simbol, ke definisi, ganti nama, dan
riwayat tiap berkas.

## Masuk folder, keluar APK

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/gambar/apk-malam.webp">
  <img src=".github/gambar/apk-siang.webp" alt="Lima lapis isi APK yang bertumpuk; lapis jingga adalah kodemu" width="38%" align="right">
</picture>

Semuanya terjadi di HP, tanpa Android SDK. Sumbernya program JRG, Lua, JavaScript, atau SQL, situs HTML, atau sebuah tautan. Isi APK-nya:

- **Manifes**: nama, versi, dan izin yang kamu isi.
- **Kodemu**: folder proyekmu, apa adanya.
- **Sumber daya**: berkas ikon dan tabel penunjuknya.
- **Aktivitas**: kerangka aplikasi Android-nya.
- **Mesin JRG**: pelayan dan penjalan kodenya.

Hasilnya sekitar 7,5 MB dan sudah ditandatangani. Kuncinya dibuat sekali di HP-mu, jadi versi berikutnya bisa menimpa yang lama.

<br clear="all">

## Ada Ubuntu di dalamnya

Di Android, tanpa root. Pasang sekali dari **Lainnya > Linux**, lalu kompilator, Git, dan paket Ubuntu lain tinggal `pkg install`. Di
komputer, terminalnya memakai shell yang sudah ada.

| di terminal | gunanya |
|---|---|
| `pkg install rust` | memasang `rustc` dan `cargo` dari Ubuntu; tombol jalankan langsung memakainya |
| `debian` | masuk Debian 13, yang bisa dipasang di samping Ubuntu 24.04 |
| `cd ~/berkas` | folder yang sama dengan yang terbuka di penyunting |
| `buka main.rs` | membuka berkasnya di tab baru |

## Delapan belas bahasa, satu tombol jalankan

| cara jalannya | bahasa |
|---|---|
| Sudah ada di APK-nya | JRG, Shell, Lua, JavaScript, SQL |
| Diunduh sekali dari dalam IDE, sesudah itu jalan tanpa internet | Python, TypeScript, CoffeeScript, Ruby, Scheme, Prolog |
| Lewat kompilator: dari Ubuntu di HP, atau yang sudah terpasang di komputermu | C, C++, Assembly, Rust, Zig, Fortran, Java |

## Memasang

**Android.** Unduh APK-nya, buka dari pengelola berkas, lalu izinkan pemasangan dari sumber itu.

**Linux.** Bongkar, lalu jalankan.

```sh
tar xzf jrg-ide-plus-1.0.0-linux-x86_64.tar.gz
cd jrg-ide-plus-1.0.0-linux-x86_64
./jrg-ide --menu     # sekali saja, memasang ikonnya di menu aplikasi
./jrg-ide
```

**macOS.** Bongkar, lalu buka `JRG IDE++.app`.

**Windows.** Ekstrak semua isi zip-nya, lalu buka `JRG IDE++.cmd`. Terminal penuhnya butuh [Git for Windows](https://gitforwindows.org).

Di komputer, IDE-nya terbuka di peramban yang sudah terpasang. Agen AI di sana butuh Node.js 22 atau lebih baru.

### Memeriksa unduhan

Paketnya tidak bersertifikat, jadi Windows dan macOS bisa menampilkan peringatan saat pertama dibuka. Cocokkan dulu
checksum-nya, baru izinkan: di Windows **More info > Run anyway**, di macOS **System Settings > Privacy & Security > Open Anyway**.

Taruh [`SHA256SUMS`](https://github.com/Olsyren/jrg-ide/releases/download/v1.0.0/SHA256SUMS) di folder yang sama dengan unduhanmu.

```sh
sha256sum -c SHA256SUMS --ignore-missing          # Linux, Termux
shasum -a 256 -c SHA256SUMS --ignore-missing      # macOS
```

```powershell
Get-FileHash .\nama-berkas.zip -Algorithm SHA256  # Windows: bandingkan dengan barisnya di SHA256SUMS
```

Kalau tidak cocok, jangan dibuka; unduh ulang dari tabel di atas. Checksum membuktikan berkasnya sama dengan yang ada di halaman rilis ini,
bukan pengganti sertifikat.

APK-nya ditandatangani kunci rilis JRG IDE++. Sidik SHA-256 sertifikatnya, untuk dicocokkan dengan `apksigner verify --print-certs`:
`f3cfc2fcb2876cf8bf8fdb21d1c359c6ae3c43ddfd88b754071520ff0c5d3a9c`.

## Ditulis dengan bahasanya sendiri

Pelayannya 3.847 baris JRG. Tampilannya HTML, CSS, dan JavaScript tanpa pustaka luar. Di gambar ini, JRG IDE++ membuka kode sumbernya sendiri.

<img src=".github/gambar/laptop-sumber.webp" alt="JRG IDE++ di layar laptop membuka src/main.jrg miliknya sendiri" width="100%">

| folder | isi |
|---|---|
| `src/` | pelayan: berkas, penjalan kode, terminal, Git, Linux |
| `web/` | halaman: penyunting, panel, terminal, pengaturan |
| `komputer/`, `varian/`, `linux/` | bagian khusus komputer, Android, dan Ubuntu di Android |
| `contoh/` | berkas contoh yang disalin saat pertama dibuka |
| `uji/` | uji otomatis |

Alasan di balik rancangannya ada di [RANCANGAN.md](RANCANGAN.md).

### Menjalankan dari sumber

Tidak ada yang perlu dikompilasi. Butuh [JRG](https://github.com/Olsyren/jrg/releases/latest) 0.7.0 atau lebih baru.

```sh
git clone https://github.com/Olsyren/jrg-ide
cd jrg-ide
jrgm run          # lalu buka http://127.0.0.1:8080
```

Yang dijalankan begini tidak terkunci: program lain di komputer yang sama bisa memakai pelayannya. Paket di Releases memasang kuncinya sendiri.

### Membangun paket

Skripnya memakai mesin JRG dari sumber, jadi taruh repo ini sebagai folder `ide` di dalam sumber JRG.

```sh
git clone https://github.com/Olsyren/jrg
git clone https://github.com/Olsyren/jrg-ide jrg/ide
cd jrg
cargo build --release
sh ide/komputer/bungkus.sh       # paket untuk sistem ini, di ide/target/komputer/
sh ide/bangun_apk.sh terminal    # APK JRG IDE++; butuh Android SDK, NDK, dan JDK
sh ide/uji/uji.sh                # uji di Chromium headless; butuh Node.js dan curl
```

## Lisensi

JRG IDE++ berlisensi MIT. APK Android membawa [proot](https://github.com/termux/proot) (GPL-2.0) dan talloc; versi, tambalan, dan cara
membangunnya ada di [`linux/proot/`](linux/proot/SUMBER.md). Huruf di `web/aset/huruf/` berlisensi OFL.
