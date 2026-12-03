<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · Bahasa Indonesia · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Ikon Palotch: TV kecil biru dengan segitiga putar putih">

  <h1>Palotch</h1>

  <p><strong>Tonton video bersama. Pemutaran tetap tersinkron.</strong><br>
  Peer-to-peer, tanpa akun. Videonya sendiri tidak pernah dikirim — hanya play, jeda, lompat, dan kecepatan.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Versi 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Pasang-4285F4?logo=googlechrome&logoColor=white" alt="Pasang dari Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Pengaya%20Edge-Pasang-0078D7?logo=microsoftedge&logoColor=white" alt="Pasang dari Pengaya Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Popup Palotch: buat ruang, kode ruang host, dan status sinkronisasi anggota" width="800">
  </picture>
</div>

## Sorotan

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Sinkronisasi pemutaran</strong><br>Play, jeda, lompat, dan kecepatan host diikuti semua orang.</td>
    <td width="33%">🔗 <strong>Peer-to-peer</strong><br>Koneksi langsung WebRTC. Server hanya memperkenalkan rekan. Video, audio, atau layar tidak pernah dikirim.</td>
    <td width="33%">😌 <strong>Sinkronisasi longgar</strong><br>Iklan, paywall, atau buffering tidak pernah dipaksakan. Saat kembali ke video utama, Anda mengejar host secara otomatis. Anda juga bisa menjeda sendiri.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Ikuti host</strong><br>Opsional: tab ini membuka halaman yang sama saat host pindah. Mati jika Anda sendiri keluar halaman. Default-nya mati.</td>
    <td>🌐 <strong>Hampir semua situs</strong><br>Bekerja dengan pemutar HTML5 standar, termasuk sebagian besar pemutar tertanam.</td>
    <td>🌙 <strong>Terang / gelap</strong><br>Mengikuti tampilan sistem. Antarmuka tersedia dalam 16 bahasa, mengikuti bahasa browser.</td>
  </tr>
</table>

## Cara memakai

Semua orang memasang ekstensi dari [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) atau [Pengaya Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), lalu mengetuk sekali **Aktifkan di semua situs** di popup. Segarkan halaman video yang sudah terbuka sebelum memakai.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Buat ruang</strong><br>
      Satu orang menjadi host dan mengetuk Buat ruang.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Popup saat belum masuk: buat ruang, atau masukkan kode untuk gabung" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Kirim kode ruang ke teman</strong><br>
      Mereka gabung dengan kode 6 karakter.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Popup host menampilkan kode ruang, dengan tombol salin" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Tonton bersama, otomatis sinkron</strong><br>
      Atau lompat ke halaman host dengan satu ketukan.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Popup anggota: tersinkron, dengan opsi Ikuti host" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Gratis dan Pro

Ruang gratis menampung hingga **6 orang** (termasuk host). Ruang Pro menampung hingga **30**, dan jika koneksi langsung gagal, perintah di-relay melalui server agar tetap tersinkron. Manfaat mengikuti host: semua orang di ruang buatan pengguna Pro mendapatkannya.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="Kiri ruang gratis 3 / 6 orang, kanan ruang Pro 12 / 30" width="720">
  </picture>
</div>

| | Gratis | Pro (sedang diuji) |
| --- | --- | --- |
| Ukuran ruang (termasuk host) | 6 orang | 30 orang |
| Jika koneksi langsung gagal | Tidak sinkron | Relay otomatis, tetap sinkron |
| Ikuti host | Ada | Ada |

> [!TIP]
> **Pro sedang diuji — silakan coba.** Kirim dua atau lebih masukan atau saran ke [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com), dan saya akan mengirim kode aktivasi secara manual; aktifkan di Pengaturan. **30 orang pertama** mendapat **Pro seumur hidup**.

## Izin

Memasang ekstensi tidak menampilkan peringatan akses ke semua situs. Setiap izin hanya dipakai untuk satu tugas:

| Izin | Mengapa diperlukan |
| --- | --- |
| `storage` | Menyimpan status ruang dan preferensi secara lokal. Tidak ada yang diunggah. |
| `offscreen` | Menjaga koneksi peer-to-peer tetap hidup di latar belakang, dan hanya saat Anda berada di ruang. |
| `scripting`, `activeTab` | Menyuntikkan skrip sinkronisasi pada halaman yang Anda izinkan, dan membaca alamat halaman saat ini agar anggota bisa lompat ke sana. |
| Akses situs opsional (`*://*/*`) | Diminta hanya setelah Anda mengetuk **Aktifkan di semua situs**. Dipakai untuk menemukan pemutar video — termasuk pemutar tertanam — dan mengontrol pemutaran. Ekstensi tidak membaca atau mengumpulkan konten halaman. Anda dapat mencabut akses kapan saja dari popup atau dari pengaturan ekstensi browser. |

## Privasi

Tanpa akun, tanpa pelacakan, tanpa analitik. Anggota ruang hanya saling menukar perintah pemutaran serta judul dan URL halaman host saat ini. Video, audio, atau layar tidak pernah dikirim. Server signaling hanya memperkenalkan rekan. Lihat [kebijakan privasi](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Perlu diketahui

- Bekerja dengan pemutar video HTML5 standar, termasuk sebagian besar pemutar tertanam. Jendela pop-up dan beberapa pemutar terlindungi mungkin tidak didukung.
- Koneksi peer-to-peer bisa gagal di balik beberapa VPN atau jaringan perusahaan/operator yang ketat. Ruang gratis tidak merelay lalu lintas melalui server; ruang Pro dapat memakai relay sementara ketika koneksi langsung tidak tersedia.
- Setiap orang perlu memiliki akses sah sendiri ke video tersebut.
- Ikuti host hanya memindahkan tab ruang, dan hanya ke halaman http(s) yang sudah diizinkan.

## Masukan

Ada pertanyaan atau saran? Kirim email ke [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
