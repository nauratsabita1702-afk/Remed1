---
date: 2026-12-28
title: Grid @supports
group: CSS
sorts: 2
terms: programming
owner: Naura Tsabita
description: menjelaskan bahasa pemrograman mengenai CSS bagian Grid @supports
---

# General
## definisi
CSS @supports ini merupakan aturan di dalam CSS yang berfungsi untuk memeriksa dukungan browser terhadap properti atau fitur CSS tertentu. Apabila fitur itu tersedia, kode CSS di dalam aturan @supports akan dijalankan. Sebaliknya, jika browser tidak mendukungnya, pengaturan tersebut tidak akan berlaku. Aturan ini dapat dipadukan dengan kondisi not, and, serta or untuk menentukan fitur yang hendak diuji.

# Attribute
1. **@supports** digunakan untuk memeriksa apakah browser mendukung properti atau nilai CSS tertentu.
2. **not** dapat dipakai ketika ingin menerapkan CSS saat browser tidak mendukung suatu fitur.
3. **and** dipakai untuk mengecek beberapa syarat sekaligus, yang semuanya wajib terpenuhi.
4. **or** digunakan apabila browser  mendukung setidaknya satu dari sejumlah syarat.
5. **property** untuk menentukan properti dan nilai CSS yang ingin diperiksa dukungannya.

# contoh
## Memeriksa dukungan display flex
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    float: left;
    width: 100%;
}

@supports (display: flex) {
    .container {
        display: flex;
        gap: 15px;
    }
}
</style>
</head>
<body>

<div class="container">
    <p>Bagian Pertama</p>
    <p>Bagian Kedua</p>
</div>

</body>
</html>
```
kodei ini digunakan untuk memeriksa apakah browser mendukung display: flex. Jika didukung, kedua bagian akan diatur menggunakan Flexbox. Jika tidak, browser tetap menggunakan pengaturan float sebagai alternatif.

## Memeriksa dukungan CSS grid
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: table;
    width: 90%;
    background-color: lightblue;
    padding: 10px;
}

@supports (display: grid) {
    .container {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
    }
}
</style>
</head>
<body>

<div class="container">
    <div>Kolom Pertama</div>
    <div>Kolom Kedua</div>
</div>

</body>
</html>
```
pada kode ini menggunakan display: table digunakan sebagai pengaturan awal. Jika browser mendukung CSS Grid, tampilan akan berubah menjadi dua kolom menggunakan display: grid.

## Menggunakan kondisi not
```
<!DOCTYPE html>
<html>
<head>
<style>
.peringatan {
    background-color: lightblue;
    padding: 15px;
}

@supports not (display: grid) {
    .peringatan {
        background-color: pink;
        border: 1px solid red;
    }
}
</style>
</head>
<body>

<div class="peringatan">
    Periksa dukungan CSS pada browser.
</div>

</body>
</html>
```
pada kode tersebut menggunakan not untuk memeriksa apakah browser tidak mendukung display: grid. Jika tidak mendukung, bagian peringatan akan mendapatkan warna pink dan garis tepi merah.

## Menggabungkan kondisi dengan and
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: block;
    padding: 15px;
}

@supports (display: grid) and (gap: 10px) {
    .container {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
        background-color: lightgreen;
    }
}
</style>
</head>
<body>

<div class="container">
    <div>Konten A</div>
    <div>Konten B</div>
</div>

</body>
</html>
```
pada kode ini terdapat dua kondisi yang harus diperiksa, yaitu dukungan terhadap display: grid dan gap: 10px. Jika keduanya didukung browser, pengaturan Grid akan diterapkan. Jika salah satunya tidak didukung, pengaturan awal tetap digunakan.

## Menggabungkan kondisi dengan or
```
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    display: block;
    padding: 20px;
    background-color: lightgray;
}

@supports (display: flex) or (display: grid) {
    .container {
        display: flex;
        gap: 15px;
        background-color: lightyellow;
    }
}
</style>
</head>
<body>

<div class="container">
    <div>Menu</div>
    <div>Konten</div>
</div>

</body>
</html>
```
pada kode ini menggunakan or untuk memeriksa dukungan terhadap Flexbox atau Grid. Jika browser mendukung salah satunya, aturan di dalam @supports akan dijalankan. Jika keduanya tidak didukung, tampilan tetap menggunakan pengaturan awal.

# keamanan dan privasi
pada @supports hanya digunakan untuk memeriksa dukungan browser terhadap fitur CSS. Aturan ini tidak mengakses ataupun menyimpan data pribadi pengguna.

# Ringkasan teknis
di dalam CSS @supports ini kondisi not, and, dan or dapat diterapkan untuk menentukan saat aturan CSS dijalankan. Apabila fitur tersebut tidak tersedia, pengaturan pengganti dapat dipakai supaya tampilan situs tetap berfungsi.

# Kompatibilitas
didukung di

- Goole Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- opera

# Refrensi
- W3Schools. (n.d.). *CSS @supports rule*. https://www.w3schools.com/css/css_supports_rule.asp
