---
date: 2026-12-28
title: CSS Grid Kontainer (Tracks, Gaps, Align)
group: CSS
sorts: 2
terms: programming
owner: Naura Tsabita
description: menjelaskan bahasa pemrograman mengenai CSS bagian CSS Grid tentang Grid kontainer yang didalam nya terdapat Tracks, Gaps, Align.
---
# General
## Definisi CSS Kontainer Grid
Kontainer gridmerupakan elemen yang digunakan sebagai tempat untuk menyusun beberapa elemen dalam bentuk baris dan kolom. elemn yang berada tepat di dalam kontainer grid secara otomatis disebeut Grid Items.

agar sebuah elemen bisa menggunakan sistem grid, bagian `display` harus diberi nilai `grid` atau `inline-grid`. keduanya memiliki fungsi yang sama untuk membuat kontainer grid, tetapi cara tampilannya sedikit berbeda.

## Jenis pengaturan yang bisa digunakan
- `display: grid` untuk membuat wadah grid dengan tampilan block, sehingga biasanya mengambil ruang sepanjang baris.
- -`display: inline-grid` untuk membuat wadah grid dengan tampilan inline, sehingga bisa berada sejajar dengan elemen lainnya.

## Definisi CSS jalur grid
jalur grid merupakan bagian yang mengatur jumlah dan ukuran baris serta kolom pada Grid. Pengaturan kolom menggunakan grid-template-columns, sedangkan baris menggunakan grid-template-rows. Ukurannya dapat ditentukan dengan px, %, fr, dan auto.

## Definii CSS  celah kisi
celah kisi adalah pengaturan jarak antara baris dan kolom agar elemen tidak saling berdempatan. `column-gap` digunakan untuk antar kolom, `row-gap` untuk jarak antar baris, dan `gap` untuk mengatur keduanya sekaligus.

## Definisi Penyelarasan grid
penyelarasan grid dapat kita artikan sebagai pengaturan posisi keseluruhan isi Grid di dalam container. `justify-content` digunakan untuk mengatur posisi horizontal, sedangkan `align-content` untuk posisi vertikal. Kedua pengaturan tersebut juga dapat digabung menggunakan `place-content`.

# Attribute
1. **justify-content** untuk mengatur posisi keseluruhan isi grid secara horizontal.
2. **align-content** untuk mengatur posisi keseluruhan isi grid secara vertikal.
3. **place-content** dapat digunakan untuk mengatur posisi horizontal dan vertikal.
4. **start** untuk menempatkan isi grid di bagian awal container.
5. **start** untuk menempatkan isi grid di bagian akhir container.
6. **center** digunakan untuk menempatkan isi Grid di bagian tengah container.
7. **space-between** dapat memberikan jarak di antara elemen, tanpa jarak tambahan pada kedua ujung.
8. **space-around** untuk memberikan ruang di sekitar setiap elemen.
9. **space-evenly** untuk memberikan jarak yang sama di antara elemen dan bagian tepi kontainer.

# Contoh
## Membuat item memenuhi dua kolom
```
<!DOCTYPE html>
<html>
<head>
<style>
.koleksi {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 10px;
}

.koleksi div {
    background-color: lightblue;
    padding: 20px;
    text-align: center;
}

.buku {
    grid-column: 1 / span 2;
}
</style>
</head>
<body>

<div class="koleksi">
    <div class="buku">Buku Sejarah</div>
    <div>Novel</div>
    <div>Majalah</div>
    <div>Jurnal</div>
    <div>Ensiklopedia</div>
</div>

</body>
</html>
```

pada kode tersebut menggunakan grid-column: 1 / span 2 agar item Buku Sejarah menempati dua kolom sekaligus. Dengan begitu, ukurannya menjadi lebih lebar dibandingkan item lainnya.

## Membuat item memenuhi dua baris
```
<!DOCTYPE html>
<html>
<head>
<style>
.arsip {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 100px 100px;
    gap: 10px;
}

.arsip div {
    background-color: lightgreen;
    padding: 20px;
    text-align: center;
}

.surat {
    grid-row: 1 / span 2;
}
</style>
</head>
<body>

<div class="arsip">
    <div class="surat">Surat Masuk</div>
    <div>Surat Keluar</div>
    <div>Arsip Guru</div>
    <div>Arsip Siswa</div>
    <div>Data Sekolah</div>
</div>

</body>
</html>
```

kode ini menggunakan Properti `grid-row: 1 / span 2` digunakan agar item Surat Masuk menempati dua baris. Hasilnya, kotak tersebut terlihat lebih tinggi daripada item lainnya.

## Memberikan nama pada grid Item
```
<!DOCTYPE html>
<html>
<head>
<style>
.halaman {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-areas:
        'judul judul judul'
        'menu isi isi'
        'menu bawah bawah';
    gap: 10px;
}

.halaman div {
    background-color: lightpink;
    padding: 20px;
    text-align: center;
}

.kepala {
    grid-area: judul;
}

.navigasi {
    grid-area: menu;
}

.konten {
    grid-area: isi;
}

.kaki {
    grid-area: bawah;
}
</style>
</head>
<body>

<div class="halaman">
    <div class="kepala">Header</div>
    <div class="navigasi">Menu</div>
    <div class="konten">Konten Utama</div>
    <div class="kaki">Footer</div>
</div>

</body>
</html>
```

kode tersebut setiap item diberi nama menggunakan `grid-area`. Nama tersebut kemudian digunakan pada `grid-template-areas` untuk menentukan posisi setiap bagian halaman.

## Mengatur urutann tampilan grid item
```
<!DOCTYPE html>
<html>
<head>
<style>
.jadwal {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 10px;
}

.jadwal div {
    background-color: lightyellow;
    padding: 20px;
    text-align: center;
}

.senin {
    order: 3;
}

.selasa {
    order: 1;
}

.rabu {
    order: 2;
}
</style>
</head>
<body>

<div class="jadwal">
    <div class="senin">Senin</div>
    <div class="selasa">Selasa</div>
    <div class="rabu">Rabu</div>
</div>

</body>
</html>
```

kode ini menggunakan properti `order` digunakan untuk mengubah urutan tampilan item.

## Mengatur posisi dan ukuran item sekaligus
```
<!DOCTYPE html>
<html>
<head>
<style>
.informasi {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 100px 100px 100px;
    gap: 10px;
}

.informasi div {
    background-color: lightsalmon;
    padding: 15px;
    text-align: center;
}

.pengumuman {
    grid-area: 1 / 1 / span 2 / span 2;
}
</style>
</head>
<body>

<div class="informasi">
    <div class="pengumuman">Pengumuman</div>
    <div>Informasi Akademik</div>
    <div>Jadwal Kuliah</div>
    <div>Kalender Akademik</div>
    <div>Informasi Beasiswa</div>
</div>

</body>
</html>
```

pada kode tersebut menggunakan `grid-area` untuk menentukan posisi awal item serta jumlah baris dan kolom yang ditempatinya. Hasilnya, bagian Pengumuman memiliki ukuran lebih besar daripada item lainnya.

# Keamanan dan privasi
kontainer grid hanya mengatur letak dan susunan elemen pada halaman web, jadi tidak digunakan untuk mengambil atau menyimpan data pribadi pengguna. Walaupun ada elemen yang disembunyikan melalui CSS, informasi di dalamnya masih bisa dilihat melalui kode halaman. Karena itu, CSS Grid tidak bisa digunakan untuk melindungi data pribadi.

# ringkasan teknis
Ukuran setiap kolom dan baris bisa diatur menggunakan grid-template-columns dan grid-template-rows. Selain itu, jarak antar elemen dapat diatur dengan gap, sedangkan posisi susunan Grid bisa disesuaikan menggunakan justify-content, align-content, dan place-content

# kompatibilitas
dapat digunakan di
- Google Chrome
- Mozilla Firefox
- Microsog=ft Edge
- Safari
- Opera

# Refrensi
- W3Schools. (n.d.). *CSS grid container*. https://www.w3schools.com/css/css_grid_container.asp
- W3Schools. (n.d.). *CSS grid tracks*. https://www.w3schools.com/css/css_grid_tracks.asp
- W3Schools. (n.d.). *CSS grid gaps*. https://www.w3schools.com/css/css_grid_gap.asp
- W3Schools. (n.d.). *CSS grid align*. https://www.w3schools.com/css/css_grid_align.asp
