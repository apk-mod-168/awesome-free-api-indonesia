# Awesome Free API Indonesia 🇮🇩

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Status](https://img.shields.io/badge/Status-Aktif%202026-brightgreen)
![License](https://img.shields.io/badge/License-CC%20BY%204.0-blue)

**Awesome Free API Indonesia** adalah direktori kurasi kumpulan **REST API publik gratis dan dataset terbuka** seputar Indonesia maupun API yang dikembangkan oleh *developer* Indonesia. 

Repositori ini dirancang untuk membantu *programmer*, mahasiswa IT, dan *indie developer* menemukan sumber data siap pakai—mulai dari data wilayah administratif, cuaca dan gempa BMKG, jadwal sholat, keuangan, hingga **Daftar SPKLU PLN & Swasta untuk menjawab kebutuhan "nge charge mobil listrik di luar kota dimana ?"**—tanpa perlu membangun *database* dari nol.

---

## Daftar Isi
- [Wilayah Administratif & Kode Pos](#wilayah-administratif--kode-pos)
- [Cuaca, Iklim & Kebencanaan (BMKG)](#cuaca-iklim--kebencanaan-bmkg)
- [Transportasi, Kendaraan Listrik & Daftar SPKLU PLN & Swasta](#transportasi-kendaraan-listrik--daftar-spklu-pln--swasta)
- [Keagamaan & Kalender](#keagamaan--kalender)
- [Pemerintahan & Data Terbuka](#pemerintahan--data-terbuka)
- [Keuangan, Kurs & Harga Emas](#keuangan-kurs--harga-emas)
- [Kuliner, Budaya & Hiburan](#kuliner-budaya--hiburan)
- [Cara Menggunakan & Kontribusi](#cara-menggunakan--kontribusi)
- [Tentang Penyusun](#tentang-penyusun)

---

## Wilayah Administratif & Kode Pos

Kumpulan API untuk mendapatkan hierarki data wilayah Indonesia (Provinsi, Kabupaten/Kota, Kecamatan, Desa/Kelurahan) hingga kode pos.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **API Wilayah Indonesia (Static JSON)** | emsifa | Tanpa Key | Data wilayah administratif (provinsi hingga desa/kelurahan) berbasis JSON statis yang cepat dan ringan. | [Dokumentasi](https://github.com/emsifa/api-wilayah-indonesia) |
| **IDN Area API** | fityannugroho | Tanpa Key | REST API data wilayah administratif Indonesia beserta data pulau berdasarkan rujukan resmi terbaru. | [Dokumentasi](https://github.com/fityannugroho/idn-area) |
| **API Wilayah & Kode Pos** | bahrye | Tanpa Key | API *serverless* berbasis Cloudflare untuk data wilayah administratif lengkap dengan kode pos. | [Dokumentasi](https://github.com/bahrye/api-wilayah-indonesia) |
| **Wilayah Indonesia JSON** | ihsaninh | Tanpa Key | Endpoint JSON terpisah per tingkat wilayah yang di-host langsung melalui GitHub Pages. | [Dokumentasi](https://github.com/ihsaninh/wilayah-indonesia) |

---

## Cuaca, Iklim & Kebencanaan (BMKG)

API konversi data terbuka Badan Meteorologi, Klimatologi, dan Geofisika (BMKG) dari format XML ke JSON yang ramah pengembang.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **Cuaca & Gempa REST API** | renomureza | Tanpa Key | Prakiraan cuaca 3 harian kota-kota besar di Indonesia serta data gempa bumi terkini dari BMKG. | [Dokumentasi](https://github.com/renomureza/cuaca-gempa-rest-api) |
| **BMKG Wrapper (Node.js)** | SlavyanDesu | Tanpa Key | *Library wrapper* ESM/CommonJS untuk mengakses data gempa terkini, gempa dirasakan, dan cuaca kelurahan. | [Dokumentasi](https://github.com/SlavyanDesu/bmkg-wrapper) |
| **BMKG Unofficial REST API** | febryardiansyah | Tanpa Key | Menyediakan rute API cuaca per provinsi, cuaca bandara, kondisi udara, hingga gempa dirasakan. | [Dokumentasi](https://github.com/febryardiansyah/bmkg.go.id-rest-api) |

---

## Transportasi, Kendaraan Listrik & Daftar SPKLU PLN & Swasta

> **Nge charge mobil listrik di luar kota dimana ?** Gunakan kumpulan API dan dataset geospasial di bawah ini untuk membangun peta pencarian titik pengisian daya kendaraan listrik (SPKLU) milik PLN maupun operator swasta (Charge+, Shell Recharge, Starvo, Voltron, Hyundai) di rest area tol, hotel, mal, dan kota tujuan perjalanan jauh.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **Open Charge Map API (Filter Indonesia)** | Open Charge Map | API Key (Gratis) | REST API global dengan filter negara Indonesia (`countrycode=ID`) yang memuat titik SPKLU PLN & swasta beserta koordinat GPS, daya (kW), dan tipe konektor. | [Dokumentasi](https://openchargemap.org/develop) |
| **Indonesia SPKLU Geospatial Dataset** | Komunitas / Mendeley | Tanpa Key (CSV/JSON) | Dataset terkurasi mencakup 2.454+ titik SPKLU di seluruh Indonesia lengkap dengan atribut wilayah, koordinat spasial, dan kapasitas daya pengisian. | [Referensi](https://github.com/torgusonyan/indonesia-spklu-coverage-analysis) |
| **Indo Airports API** | denshanif | Tanpa Key | Informasi daftar bandara di Indonesia lengkap dengan nama kota, provinsi, kode IATA, dan kode ICAO. | [Dokumentasi](https://github.com/topics/indonesian-api) |

---

## Keagamaan & Kalender

Sumber data jadwal waktu ibadah, teks kitab suci terjemahan Bahasa Indonesia, serta hari libur nasional.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **EQuran.id API v2** | EQuran.id | Tanpa Key | API Al-Qur'an Bahasa Indonesia lengkap dengan terjemahan, tafsir, audio murottal, dan jadwal sholat Kemenag. | [Dokumentasi](https://equran.id/apidev) |
| **myQuran API (v2 & v3)** | myQuran | Tanpa Key | Menyediakan jadwal sholat untuk 518 kabupaten/kota di Indonesia, arah kiblat, dan data Al-Qur'an. | [Dokumentasi](https://api.myquran.com) |
| **Jadwal Sholat Google Apps Script** | classyid | Tanpa Key | API ringan berbasis Google Apps Script untuk mengambil jadwal sholat harian berdasarkan nama kota. | [Dokumentasi](https://github.com/classyid/jadwal-sholat-api) |
| **API Indonesia (Jadwal Sholat & Libur)** | Khaisa Studio | API Key (Gratis) | Mencakup jadwal sholat 514 kabupaten/kota, kalender Hijriah, serta daftar hari libur nasional & cuti bersama. | [Dokumentasi](https://docs.apiindonesia.id/en/) |

---

## Pemerintahan & Data Terbuka

Kumpulan portal dan dokumentasi endpoint data lembaga negara serta regulasi hukum Indonesia.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **Indonesia Gov APIs & Data Sources** | suryast | Bervariasi | Kumpulan 50+ sumber data dan API pemerintah (BPS, OJK, BPOM, Bank Indonesia, IDX, BMKG) beserta contoh Python. | [Dokumentasi](https://github.com/suryast/indonesia-gov-apis) |
| **Daftar API Lokal Indonesia** | farizdotid | Bervariasi | Katalog komunitas terbesar yang menghimpun ratusan API lokal lintas kategori di Indonesia. | [Dokumentasi](https://github.com/farizdotid/DAFTAR-API-LOKAL-INDONESIA) |

---

## Keuangan, Kurs & Harga Emas

API untuk kebutuhan aplikasi finansial, konversi mata uang Rupiah (IDR), dan pemantauan harga logam mulia.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **API Indonesia (Kurs BI & Validasi)** | Khaisa Studio | API Key (Gratis) | Menyediakan nilai tukar kurs Bank Indonesia, data UMP, validasi format NIK/NPWP/rekening, dan harga pangan Bapanas. | [Dokumentasi](https://docs.apiindonesia.id/en/) |
| **OJK Investasi API** | Komunitas | Tanpa Key | Menampilkan daftar entitas investasi legal maupun ilegal yang terdaftar di Otoritas Jasa Keuangan (OJK). | [Referensi](https://github.com/api-publik/indonesia) |

---

## Kuliner, Budaya & Hiburan

API kreatif bertema Nusantara untuk proyek latihan, portofolio *frontend*, atau aplikasi mobile.

| Nama API | Pengembang | Autentikasi | Deskripsi & Fitur Utama | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **Resep Masakan Indonesia API** | tomorisakura | Tanpa Key | Kumpulan resep masakan Nusantara lengkap dengan bahan dan langkah pembuatan dalam format JSON. | [Dokumentasi](https://github.com/topics/indonesian-api) |
| **Lambang Daerah Seluruh Indonesia** | feri-irawan | Tanpa Key | Kumpulan aset dan data JSON lambang provinsi serta kabupaten/kota di seluruh Indonesia. | [Dokumentasi](https://github.com/feri-irawan/lambang-daerah-seluruh-indonesia) |

---

## Cara Menggunakan & Kontribusi

### 1. Contoh Pemanggilan API Wilayah Indonesia
```javascript
// Mengambil daftar seluruh provinsi di Indonesia
fetch('https://emsifa.github.io/api-wilayah-indonesia/api/provinces.json')
  .then(response => response.json())
  .then(provinces => console.log(provinces))
  .catch(error => console.error('Gagal mengambil data:', error));
```

### 2. Contoh Pemanggilan API Titik SPKLU PLN & Swasta di Indonesia (Open Charge Map)
```javascript
// Mengambil 20 titik lokasi SPKLU PLN & Swasta di Indonesia (Ganti YOUR_API_KEY)
fetch('https://api.openchargemap.io/v3/poi/?output=json&countrycode=ID&maxresults=20&key=YOUR_API_KEY')
  .then(response => response.json())
  .then(spklu => console.log(spklu))
  .catch(error => console.error('Gagal mengambil data SPKLU:', error));
```

### Ingin Menambahkan API Baru?
Kontribusi sangat terbuka bagi siapa saja:
1. Lakukan **Fork** pada repositori ini.
2. Tambahkan API atau dataset baru pada kategori yang sesuai di file `README.md` (pastikan tautan aktif dan gratis digunakan).
3. Ajukan **Pull Request** dengan deskripsi singkat mengenai API tersebut.

---

## Tentang Penyusun

Dikurasi dan dipelihara oleh **apk-mod-168** — pengembang dan kurator sumber daya teknologi terbuka Indonesia.

---
*Catatan: Seluruh API dan dataset yang tercantum merupakan milik masing-masing pengembang atau instansi terkait. Selalu periksa batas penggunaan (rate limit) dan ketentuan layanan sebelum menggunakannya di lingkungan produksi.*
