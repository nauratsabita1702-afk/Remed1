---
date: 2026-12-28
title: CSS Grid item (Grid item named, grid item order)
group: CSS
sorts: 2
terms: programming
owner: Naura Tsabita
description: menjelaskan bahasa pemrograman mengenai CSS bagian CSS Grid tentang Grid kontainer yang didalam nya terdapat grid item named dan grid item order
---
# General
Item grid ini merupakan elemen yang berada di dalam kontainer grid. bagian ini digunakan untuk mengatur elemen letak setiap elemen supaya susunannya sesuai dengan tampilan yang diinginkan.

pengaturan item grid bisa dilakukan dengan menentukan posisi elemen pada kolom dan baris. selain itu, satu elemen juga bisa dibuat menempati beberapa kolom atau baris sekaligus. nah di item grid ini memiliki pengaturan untuk memberikan nama pada area dan mengubah urutan tampilan elemen.

lalu di dalam Item grid ini terdapat dua bagian

- **item grid bernama** merupakan cara untuk memberikan nama pada item grid agar setiap elemen dapat ditempatkan pada area tertentu sesuai dnegan nama yang sudah ditentukan.
- **Urutan item grid** adalah pengaturan untuk menentukan urutan tampilnya item grid di dalam kontainer gird menggunakan properti `order`.

# Attribute
## Item Grid
1. **grid-column-start** untuk menentukan garis kolom tempat sebuah elemen mulai ditempatkan.
2. **grid-column-end** dapat menentukan garis kolom tempat sebuah elemen berhenti atau berakhir.
3. **grid-column** bisa digunakan untuk mengatur posisi awal dan akhir elemen pada kolom dalam satu penulisan.
4. **grid-row-start** untuk menentukan garis baris tempat sebuah elemen mulai ditempatkan.
5. **grid-row-end** dapat menentukan batas akhir posisi elemen pada baris grid.
6. **grid-row** digunakan untuk mengatur posisi awal dan akhir elemen pada baris dalam satu penulisan.

## Item grid bernama
1. **grid-area** dapat digunakan untuk memberikan nama pada Grid Item agar dapat dipanggil berdasarkan nama tersebut
2. **grid-template-areas** dapat digunakan untuk menentukan susunan area pada kontainer grid dengan menggunakan nama yang sudah diberikan pada item grid.

## Urutan item grid
1. **order** dapat digunakan untuk menentukan urutan tampilan item grid.

# Contoh
## Mengatur posisi elemen pada kolom
```
.container {
    display: grid;
    grid-template-columns: auto auto auto;
    gap: 10px;
}

.item1 {
    grid-column-start: 1;
    grid-column-end: 3;
}
```

pada kode tersebut, container dibuat menjadi tiga kolom. Pada bagian item1, digunakan grid-column-start dan grid-column-end untuk menentukan posisi elemen. Angka 1 menunjukkan garis awal kolom, sedangkan angka 3 menjadi batas akhirnya. Jadi, item1 akan mengambil tempat dari kolom pertama sampai kolom kedua

## Mengatur posisi elemen pada baris
```
.container {
    display: grid;
    grid-template-columns: auto auto;
    gap: 10px;
}

.item1 {
    grid-row-start: 1;
    grid-row-end: 3;
}
```

kode ini menjelaskan bahwa container dibagi menjadi dua kolom. Elemen item1 kemudian diatur menggunakan grid-row-start dan grid-row-end. Nilai 1 menunjukkan garis awal baris, sedangkan nilai 3 menunjukkan batas akhirnya. Artinya, elemen tersebut menggunakan ruang dari baris pertama sampai baris kedua.

## Menggabungkan pengaturan kolom dan baris
```
.container {
    display: grid;
    grid-template-columns: auto auto auto;
    gap: 10px;
}

.item1 {
    grid-column: 1 / span 2;
    grid-row: 1 / span 2;
}
```

kode tersebut menggunakan grid-column dan grid-row secara bersamaan. Pada grid-column, angka 1 menunjukkan titik awal kolom, sedangkan span 2 berarti elemen mengambil ruang dua kolom. Hal yang sama berlaku pada grid-row, yaitu elemen dimulai dari baris pertama dan menggunakan dua baris. Jadi, satu elemen bisa dibuat lebih besar dengan mengatur ruang kolom dan baris sekaligus.

## Memberikan nama pada item grid
```
.container {
    display: grid;
    grid-template-areas:
        'header header header'
        'menu konten konten'
        'footer footer footer';
    gap: 10px;
}

.bagian-atas {
    grid-area: header;
}

.bagian-menu {
    grid-area: menu;
}

.bagian-konten {
    grid-area: konten;
}

.bagian-bawah {
    grid-area: footer;
}
```

pada kode ini setiap bagian halaman diberi nama seperti header, menu, konten, dan footer. Nama tersebut ditulis terlebih dahulu di dalam grid-template-areas untuk menentukan susunan area yang akan digunakan. Setelah itu, masing-masing elemen dihubungkan dengan nama tadi melalui grid-area.

## Mengatur urutan tampilan elemen
```
.container {
    display: grid;
    grid-template-columns: auto auto auto;
    gap: 10px;
}

.kotak1 {
    order: 3;
}

.kotak2 {
    order: 1;
}

.kotak3 {
    order: 2;
}

.kotak4 {
    order: 4;
}
```

kode tersebut menggunakan properti order dipakai untuk mengubah urutan tampilnya setiap kotak. Angka yang diberikan menunjukkan urutan elemen, dimulai dari angka paling kecil.

# Keamanan dan privasi 
pada item grid hanya digunakan untuk mengatur tampilan elemen pada halaman web, seperti posisi, ukuran, dan urutannya. Jadi, properti ini tidak digunakan untuk mengambil atau menyimpan data pribadi pengguna. Hal yang perlu diperhatikan ada pada penggunaan order, karena urutan elemen yang terlihat di layar bisa berbeda dengan urutan aslinya di HTML. Kalau susunannya tidak diperhatikan, pengguna yang menggunakan screen reader bisa kesulitan mengikuti informasi yang ditampilkan.

# Ringkasan teknis
Ada beberapa properti yang bisa digunakan, seperti `grid-column` untuk mengatur posisi elemen pada kolom dan `grid-row` untuk mengatur posisinya pada baris. Kemudian, `grid-area` digunakan untuk memberikan nama pada area elemen, sedangkan `grid-template-areas` mengatur susunan area tersebut. Jika ingin mengubah urutan tampilnya elemen, bisa menggunakan properti `order`.

# Kompatibilitas
dapat digunakan di

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- dan Opera
