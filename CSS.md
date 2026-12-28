---
date: 2026-12-28
title: CSS Grid
group: CSS
sorts: 2
terms: programming
owner: Naura Tsabita
description: menjelaskan bahasa pemrograman mengenai CSS bagian CSS Grid tentang Grid Intro
---
# CSS
# CSS Grid

# Grid Intro
## General
### Definisi 
CSS Grid digunakan untuk menyusun elemen halaman web berdasarkan baris dan kolom.penggunaan nya membuat tata letaak lebih rapih dan memudahkan pengaturan elemen tanpa perlu menggunakan `float`.

CSS Grid juga dapat digunakan untuk membuat tampilan web yang responsif. susunan elemen juga bisa diatur sesuai kebutuhan dengan memanfaatkan grid lines dan grid areas.

### Fungsi CSS Grid
1. Tata letak grid bekerja dengan baris dan kolom secara bersamaan.
2. membantu menciptakan tata letak halaman yang terstruktur dan responsif.
3. dapat menentukan posisi elemen melalui garis dan area grid.

### Komponen Grid CSS
- **Kontainer grid** elemen induk yang menjadi tempat untuk mengatur susunan grid. elemen ini menggunakan properti `display` dengan nilai `grid` atau `inline-grid`.
- **Satu atau lebih Item Grid** elemen anak yang berada langsung di dalam kontainer grid. elemen tersebut akan otomatis menjadi bagian dari grid.

### Attribute
#### Properti CSS grid
1. **align-content** digunakan untuk mengatur letak baris dan jarak anatarbaris dalam Grid atau Flexbox. pada Flexbox, arah pengaturannya mengikuti sumbu silang (_cross axis_), yaitu arah yang berlawanan dengan sumbu utama (_main axis_). jika ` flex-direction` bernilai `row`, sumbu utama bergerak ke samping, sedangkan sumbu silang bergerak dari atas ke bawah. untuk mengatur posisi item pada sumbu utama gunakan`justify-content`.
2. **align-items** mengatur posisi item di dalam grid atau flexbox secara keseluruhan.
3. **align-self** mengatur posisi salah satu item grid pada arah vertikal (kolom).
4. **display** menentukan bagaimana sebuah elemen ditampilkan pada halaman web.
5. **column-gap** Menentukan jarak antar kolom.
6. **gap** Menentukan jarak (juga disebut gutter) antara baris dan kolom dalam tata letak CSS Grid dan Flexbox.
7. **grid** Sistem tata letak berbasis grid di CSS yang menyediakan baris dan kolom.
8. **grid-area** digunakan untuk memberi nama pada item grid dan untuk menentukan posisi item berdasarkan baris dan kolom.
9. **grid-auto-columns** untuk mengatur ukuran kolom yang dibuat secara otomatasi.
10. **grid-auto-flow** digunakan untuk mengatur arah penempatan item otomatis.
11. **row-gap, column-gap, gap** digunakan untuk menentukan jarak antarbaris dan antarkolom.
12. **grid-column-start, grid-column-end, grid-column** merupakan posisi awal dan akhir item pada kolom.
13. **grid-row-start, grid-row-end, grid-row** merupakan posisi awal dan akhir item pada baris.
14. **grid-area** dapat memberi nama item atau menentukan posisinya sekaligus.
15. **justify-content, align-content, place-content** untuk mengatur posisi seluruh grid di dalam container, horizontal dan vertikal.
16. **align-items** dapat digunakan untuk perataan bawaan untuk semua item.
17. **justify-self, align-self, place-self** untuk perataan satu item tertentu.

### Contoh
#### Tiga kolom dasar
```
.container {
  display: grid;
  grid-template-columns: auto auto auto;
}
```

Kode tersebut digunakan untuk membagi tampilan menjadi tiga kolom dengan ukuran yang sama. Jika terdapat lima item, tiga item akan mengisi baris pertama, sedangkan dua sisanya berpindah ke baris berikutnya.

#### Ukuran kolom berbeda, diberi jarak
```
.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  gap: 10px;
}
```

pada kode tersebut untuk mengatur tiga kolom dengan ukuran yang berbeda. kolom tengah memiliki ruang dua kali lebih besar dibandingkan kolom pertama dan ketiga. lalu, pada `gap: 10px` digunakan untuk memberikan jarak antaritem sebesar 10 piksel.

#### Item melebar dua kolom
```
.judul {
  grid-column: 1 / 3;
}
```

pada kode tersebut, properti `grid-column: 1 / 3` digunakan agar satu item menempati ruang sepanjang dua kolom. angka 1 menunjukkan garis awal, sedangkan angka 3 menunjukkan garis akhir kolom.

#### Layout halaman dengan nama area
```
.container {
  display: grid;
  grid-template-areas:
    "header header"
    "menu   isi"
    "footer footer";
  grid-template-columns: 150px 1fr;
}
.header { grid-area: header; }
.menu   { grid-area: menu; }
.isi    { grid-area: isi; }
.footer { grid-area: footer; }
```
pada kode ini digunakan untuk menyusun bagian halaman berdasarkan nama area, seperti header, menu, isi, dan footer. Setiap bagian ditempatkan sesuai nama yang sudah ditentukan sehingga susunan halaman lebih mudah diatur.

#### Galeri responsif
```
.galeri {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 12px;
}
```

Pada kode tersebut digunakan untuk membuat tampilan galeri yang dapat menyesuaikan jumlah kolom berdasarkan ukuran layar. Jika layar lebih lebar, kolom yang ditampilkan bisa lebih banyak, sedangkan pada layar yang lebih kecil jumlah kolom akan menyesuaikan secara otomatis.

### keamanan dan privasi
CSS Grid sendiri tidak banyak menimbulkan masalah keamanan karena fungsinya hanya untuk mengatur posisi elemen pada halaman web. Namun, elemen yang disembunyikan dengan CSS tetap bisa dilihat melalui kode halaman. Jadi, menyembunyikan suatu elemen bukan berarti informasi di dalamnya ikut terlindungi. Penggunaan file CSS dari situs lain juga perlu diperhatikan. Jangan sembarangan mengambil file dari sumber yang tidak dikenal karena bisa saja file tersebut digunakan untuk mengubah tampilan web atau memantau aktivitas pengunjung.

### Ringkasan teknis
Untuk membuat tampilan berbentuk grid, cukup tambahkan display: grid pada elemen pembungkus. Ukuran kolom dan baris dapat disesuaikan, sedangkan satuan fr digunakan untuk membagi ruang yang tersedia. Urutan item juga bisa diubah tanpa harus mengubah susunan HTML aslinya.

### Kompatibility
- chrome 57
- fire fox 52
- safari 10.1

### Refrensi
- W3Schools. (n.d.). *CSS Grid Layout*. https://www.w3schools.com/css/css_grid.asp
