---
date: 2026-12-28
title: Grid 12-column layout
group: CSS
sorts: 2
terms: programming
owner: Naura Tsabita
description: menjelaskan bahasa pemrograman mengenai CSS bagian CSS Grid 12-column layout
---

# General
## Definisi
didalam CSS Grid terdapat grid 12-column layout yang di mana adalah cara menyusun tampilan website dengan membagi halaman menjadi dua belas bagian yang saman lebarnya. susunan ini membantu menata beragam bagian website, termasuk menu navigasi, konten utama, sidebar, dan footer.

jumlah dua belas kolom tersebut bisa diatur berdasarkan keperluan, contohnya enam kolom untuk setengah halaman, empat kolom untuk sepertiga halaman, atau tiga kolom untuk seperempat halaman. tata letak ini juga bisa dirancang agar responsif dengan media queries sehingga tampilan website dapat menyesuaikan ukuran laya komputer, tablet, maupun smartphone.

## Manfaat penggunaan
- **Fleksifibilitas** memudahkan pembagian ruang halaman menjadi beberapa ukuran kkolom sesuai kebutuhan desain.
- **Responsif** mempermudah dalam penyesuaian susunan halaman situs web mengikuti ukuran layar perangkat.
- **Efisiensi** dapat mempercepat pembuatan tampilan situs web karena susunan kolomnya telah memiliki pola yang benar.

# Attribute
1. **display: grid** dapat mengubah elemen menjadi wadah grid sehingga elemen do dalamanya dapat disusun menggunakan sistem grid.
2. **grid-template-columns ** untuk menentukan  banyaknya kolom dalam wadah grid beserta ukuran masing-masing kolom.
3. **repeat()** dapat digunakan untuk membuat  pola ukuran kolom berulang sebanyak jumlah yang telah ditetapkan.
4. **1fr** untuk menenatapkan satu bagian dari ruang yang tersedia. Saat diterapkan pada 12 kolom, semua kolom akan memiliki ukuran lebar yang sama.
5. **grid-column** untuk menentukan letak awal sebuah elemen serta banyaknya kolom yang akan ditempatinya.
6. **grid-row** untuk menetapkan  posisi suatu elemen dengan mengacu pada baris dalam grid.
7. **gap** dapat digunakan untuk menambahkan  ruang pemisah di antara baris dan kolom pada grid.
8. **box-sizing** untuk menentukan metode browser dalam menghitung ukuran elemen, dengan memperhitungkan padding serta border.
9. **@media** digunakan untuk mengatur penyesuaian tampilan sesuai keadaan tertentu, misalnya ukuran lebar layar perangkat.
10. **min-width** untuk menetapkan ukuran lebar layar terkecil yang diperlukan agar aturan media queries mulai berlaku.

# Contoh
## Membuat grid dengan 12 kolom
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 15px;
}

.kotak {
    background-color: lightblue;
    padding: 20px;
    text-align: center;
    grid-column: span 4;
}
</style>
</head>
<body>

<div class="container">
    <div class="kotak">Bagian 1</div>
    <div class="kotak">Bagian 2</div>
    <div class="kotak">Bagian 3</div>
</div>

</body>
</html>
```

pada kode diatas membagi halaman menjadi 12 kolom dengan ukuran yang sama. setiap kotak menggunakan 4 kolom, sehingga ketiga kotak bisa tersusun sejajar dalam satu baris.

## Menggunakan item grid nama
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: repeat(12, [kolom] 1fr);
    gap: 10px;
}

.header {
    grid-column: kolom / span 12;
    background-color: lightgreen;
    padding: 20px;
}

.content {
    grid-column: kolom 3 / span 8;
    background-color: lightyellow;
    padding: 30px;
}

.footer {
    grid-column: kolom / span 12;
    background-color: lightgray;
    padding: 20px;
}
</style>
</head>
<body>

<div class="container">
    <div class="header">Header</div>
    <div class="content">Konten Utama</div>
    <div class="footer">Footer</div>
</div>

</body>
</html>
```
pada kode ini setiap garis yang menjadi awal kolom memiliki nama tersendiri. Nama itu berfungsi untuk menetapkan letak elemen. Bagian header dan footer membentang di semua kolom, sementara konten utama berawal pada garis kolom ketiga lalu menempati 8 kolom.

## Mengatur lebar dan posisi elemen
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: repeat(12, [col-start] 1fr);
    gap: 15px;
}

.menu {
    grid-column: col-start / span 3;
    background-color: lightblue;
    padding: 20px;
}

.artikel {
    grid-column: col-start 4 / span 9;
    background-color: lightpink;
    padding: 20px;
}
</style>
</head>
<body>

<div class="container">
    <div class="menu">Menu Navigasi</div>
    <div class="artikel">Isi Artikel</div>
</div>

</body>
</html>
```
pada kode ini halaman dibagi menjadi dua area, yakni bagian navigasi dan bagian artikel. Navigasi menempati 3 kolom, sementara artikel mengisi 9 kolom dan mulai pada kolom keempat.

## Membuat tampilan responsif dengan media queries
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: grid;
    grid-template-columns: repeat(12, [col-start] 1fr);
    gap: 15px;
}

.container > div {
    grid-column: col-start / span 12;
    padding: 20px;
    background-color: beige;
    border: 1px solid green;
}

/* Tampilan tablet */
@media (min-width: 576px) {
    .menu {
        grid-column: col-start / span 3;
    }

    .artikel {
        grid-column: col-start 4 / span 9;
    }
}

/* Tampilan desktop */
@media (min-width: 768px) {
    .menu {
        grid-column: col-start / span 2;
    }

    .artikel {
        grid-column: col-start 3 / span 10;
    }
}
</style>
</head>
<body>

<div class="container">
    <div class="menu">Menu</div>
    <div class="artikel">Artikel Utama</div>
</div>

</body>
</html>
```
kode diatas menjelaskan bahwa Di layar berukuran kecil, menu dan artikel memenuhi seluruh 12 kolom sehingga posisinya bertumpuk. Saat lebar layar mencapai 576 piksel, keduanya mulai ditata berdampingan. pada layar dengan lebar setidaknya 768 piksel, lebar menu dan artikel diatur ulang agar artikel memiliki ruang yang lebih besar.

## Membuat tata lekat website dengan tiga bagian
```
<!DOCTYPE html>
<html>
<head>
<style>
* {
    box-sizing: border-box;
}

.container {
    display: grid;
    grid-template-columns: repeat(12, [col-start] 1fr);
    gap: 20px;
}

.container > div {
    background-color: beige;
    border: 1px solid green;
    padding: 15px;
    grid-column: col-start / span 12;
}

/* Tampilan tablet */
@media (min-width: 576px) {
    .navigasi {
        grid-column: col-start / span 3;
    }

    .konten {
        grid-column: col-start 4 / span 9;
    }

    .sidebar {
        grid-column: col-start / span 3;
    }
}

/* Tampilan desktop */
@media (min-width: 768px) {
    .navigasi {
        grid-column: col-start / span 2;
    }

    .konten {
        grid-column: col-start 3 / span 8;
    }

    .sidebar {
        grid-column: col-start 11 / span 2;
    }
}
</style>
</head>
<body>

<div class="container">
    <div class="navigasi">Navigasi</div>
    <div class="konten">Konten Utama</div>
    <div class="sidebar">Informasi Samping</div>
</div>

</body>
</html>
```
kode tersebut Menyusun halaman ke dalam tiga area, yakni menu navigasi, isi utama, serta panel samping. Di layar berukuran kecil, seluruh area tersusun satu demi satu. Seiring layar menjadi lebih lebar, masing-masing area mulai mengisi kolom tersendiri. Pada layar desktop, menu navigasi menempati 2 kolom, isi utama menggunakan 8 kolom, sedangkan panel samping mengisi 2 kolom.

# Keamanan dan privasi
dalam bagian CSS ini dapat digunakan untuk mengatur  susunan serta letak berbagai elemen di halaman situs web. bagian tersebut tidak mengakses, menghimpun, maupun menyimpan informasi pribadi milik pengguna secara langsung.

# Ringkasan teknis
Dalam CSS 12-Column Grid Layout, laman web dipecah menjadi 12 kolom untuk mengatur letak dan dimensi tiap elemen. Tata letak tersebut diatur memakai `grid-template-columns` dan `grid-column`. media queries juga dapat diterapkan supaya susunan laman mengikuti ukuran layar, baik pada komputer maupun ponsel pintar.

# Kompatibilitas
di dukung di 
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- opera

# Refrensi
- W3Schools. (n.d.). *CSS 12-column grid layout*. https://www.w3schools.com/css/css_grid_12column.asp
