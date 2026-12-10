# Laporan Praktikum Pertemuan 5 — Pemrograman Web 1

Nama : MUHAMMAD ALVIN ABRAR  
NPM : 2510010248 
Kelas : 3B REG TI BJB
> Catatan: isi identitas sesuai data sendiri. Tabel di bawah berisi hasil yang diharapkan berdasarkan modul. Setelah praktik, cocokkan kembali dengan hasil yang terlihat di browser/DevTools dan ubah jika hasil pengamatan berbeda.

## Percobaan 1 — Box Model

### Tabel pengamatan A: ukuran kotak

| No | Kondisi | Lebar Kotak A (px) | Lebar Kotak B (px) |
|---|---|---:|---:|
| 1 | padding 20px | 350 | 300 |
| 2 | padding 40px | 390 | 300 |

### Tabel pengamatan B: margin collapsing

| No | Kondisi | Jarak judul–paragraf (px) |
|---|---|---:|
| 3 | Block biasa | 30 |
| 4 | Di dalam flex column | 50 |

### Tabel pengamatan C: inline dan inline-block

| No | Kondisi `.menu a` | Latar menimpa teks lain? |
|---|---|---|
| 5 | inline (bawaan) | Ya |
| 6 | inline-block | Tidak |

**Kesimpulan percobaan 1:**  
Pada `content-box`, padding dan border menambah ukuran total kotak. Pada `border-box`, ukuran yang ditentukan sudah termasuk padding dan border. Margin dua elemen block dapat bergabung, sedangkan di dalam Flexbox jaraknya tidak bergabung.

## Percobaan 2 — Flexbox Lab

| No | Properti dan nilai | Pengamatan |
|---|---|---|
| 1 | `display: flex` | Ketiga item yang awalnya tersusun ke bawah berubah menjadi berjajar ke samping. |
| 2 | `justify-content: space-between` | Item A berada di kiri, item C di kanan, dan item B berada di antara keduanya. |
| 2 | `justify-content: space-evenly` | Jarak antaritem dan jarak dari tepi container terlihat sama. |
| 3 | `align-items: stretch` vs `center` | Stretch membuat item memenuhi tinggi container, sedangkan center membuat item berada di tengah secara vertikal. |
| 4 | `flex-direction: column` + `justify-content: center` | Item tersusun ke bawah dan berkumpul di tengah secara vertikal. |
| 5 | 8 item × 200 px, nowrap vs wrap | Nowrap memaksa item tetap satu baris sehingga item menyusut; wrap membuat item turun ke baris berikutnya. |
| 6 | `.b { flex-grow: 1 }` | Item B mengambil ruang kosong yang tersisa. |
| 7 | Lebar A / B / C | A = 200 px, B sekitar 266,7 px, C sekitar 533,3 px. |
| 8 | `.c { order: -1 }` | Item C tampil paling kiri, tetapi urutan HTML tidak berubah. |
| 9 | `.c { margin-left: auto }` | Item C terdorong ke ujung kanan container. |
| 10 | `gap: 24px` | Muncul jarak 24 px di antara item. |

**Kesimpulan percobaan 2:**  
Flexbox membantu mengatur posisi item di dalam container. `justify-content` mengatur posisi pada main axis, sedangkan `align-items` mengatur posisi pada cross axis. Properti seperti `flex-wrap`, `flex-grow`, `order`, dan `gap` membantu mengatur susunan serta jarak item.

## Percobaan 3 — Positioning

| No | Eksperimen | Pengamatan |
|---|---|---|
| 1 | Header sticky saat digulir | Header mengikuti aliran halaman lalu menempel di bagian atas saat halaman digulir. |
| 2a | Header fixed tanpa padding-top body | Header tetap di atas layar, tetapi bagian awal konten tertutup header. |
| 2b | Header fixed dengan padding-top 64px | Konten bergeser ke bawah sehingga tidak tertutup header. |
| 3 | `.notif` tanpa `position: relative` | Badge berpindah mengikuti elemen terdekat yang memiliki positioning, yaitu header. |
| 4 | `.lapis-1` z-index 3, lalu `.lapis-2` z-index 5 | Lapis 2 tampil paling depan karena nilai z-index lebih tinggi. |
| 5 | Header z-index 1 | Lapis 1 dan Lapis 2 dapat menutupi header ketika bertumpuk dengannya. |
| 6 | Tombol Bantuan di layar 375 px | Tombol tetap berada di pojok kanan bawah layar saat halaman digulir. |

**Kesimpulan percobaan 3:**  
Positioning digunakan untuk mengatur letak elemen. Sticky menempel ketika halaman digulir, fixed tetap berada pada posisi layar, relative menjadi titik acuan, absolute mengikuti leluhur terdekat yang memiliki positioning, dan z-index mengatur urutan tumpukan elemen.

## Percobaan 4 — Dashboard SIAKAD Mini

Dashboard dibuat menggunakan HTML semantik dan CSS Flexbox. Bagian yang dibuat meliputi navbar, sidebar, konten, kartu statistik, pengumuman, dan footer.

Tugas mandiri yang ditambahkan:
1. Profil pengguna berupa avatar inisial A dan teks Admin Prodi pada navbar.
2. Menu Pengaturan di bagian bawah sidebar.
3. Label Baru pada kartu Kelas Hari Ini.

Tambahkan tangkapan layar hasil praktik di bawah ini setelah mengambil screenshot dari browser.

### Tampilan desktop 1366 px

![Desktop 1366 px](p4-dashboard/desktop.png)

### Tampilan mobile 375 px

![Mobile 375 px](p4-dashboard/mobile.png)

## Jawaban Pertanyaan Analisis

**1. Mengapa `box-sizing: border-box` hampir selalu ditulis di baris pertama stylesheet proyek?**  
Karena dengan `border-box`, ukuran width sudah termasuk padding dan border. Jadi ukuran elemen lebih mudah diatur dan tidak melebar dari ukuran yang sudah ditentukan.

**2. Mengapa pada Percobaan 2 eksperimen 4 item terkumpul di tengah secara vertikal?**  
Karena `flex-direction: column` mengubah main axis menjadi vertikal. Akibatnya, `justify-content: center` mengatur item agar berkumpul di tengah secara vertikal.

**3. Tunjukkan perhitungan lebar B dan C pada eksperimen 7. Apa yang berubah jika `.b` diberi `flex: 1 1 auto`, bukan `flex: 1`?**  
Lebar A adalah 200 px. Sisa ruang 800 px dibagi dengan perbandingan 1 : 2, sehingga B sekitar 266,7 px dan C sekitar 533,3 px. Jika B memakai `flex: 1 1 auto`, ukuran awal B mengikuti ukuran kontennya, sehingga pembagian ruang sisa tidak lagi sama seperti saat memakai `flex: 1`.

**4. Mengapa pada Percobaan 3 eksperimen 3 badge menempel ke header, bukan ke pojok halaman?**  
Karena badge memakai `position: absolute` dan tombol notifikasi tidak lagi menjadi titik acuan. Elemen terdekat yang memiliki positioning adalah header, sehingga badge mengikuti header.

**5. Bandingkan sticky dan fixed untuk navbar dashboard. Mana yang dipilih dan alasannya?**  
Sticky mengikuti posisi normal halaman lalu menempel di bagian atas ketika digulir. Fixed selalu berada pada posisi layar dan keluar dari aliran halaman. Saya memilih sticky karena konten awal tidak langsung tertutup navbar.

**6. Apa fungsi `flex: 1` pada `.wrapper`? Apa yang terjadi jika baris itu dihapus?**  
`flex: 1` membuat wrapper mengisi ruang kosong yang tersedia di antara navbar dan footer. Jika dihapus, wrapper tidak otomatis mengisi ruang tersebut sehingga footer bisa naik dan tidak berada di dasar layar.

## Kesimpulan

Pada praktikum ini saya mempelajari Box Model, Flexbox, dan Positioning pada CSS. Saya juga belajar mengatur ukuran elemen, menyusun layout, dan membuat tampilan yang menyesuaikan ukuran layar. Melalui proyek Dashboard SIAKAD Mini, saya menerapkan materi tersebut untuk membuat navbar, sidebar, kartu statistik, dan footer. Kendala yang perlu diperhatikan adalah ketelitian saat menulis properti CSS dan memeriksa hasilnya melalui browser.