---
date: 2026-12-27 20:32:00 +0700
title: High Avability dan perfomance MariaDB
group: MariaDB
sorts: 1
terms: programming
owner: Naura Tsabita
description: menjelaskan High Avability pada MariaDB
---

# General
## Definisi
HA dan Perfomance pada MariaDb membahas berbagai cara untuk mempertahankan ketersediaan database dan mencegahnya agar tidak mudah mengalami gangguan. bagian ini juga menerangkan langkah-langkah untuk meningkatkan performa database agar pengolahan data berlangsung lebih optimal. topik yang dibahas mencakup replikasi, pengelompokan server, pembagian beban, serta konfigurasi server. melalui pengelolaan ini, MariaDB mampu melayani permintaan data secara lebih efektif sekaligus menekan kemungkinan layanan berhenti saat server mengalami kendala.

# Attribute
1. **Optimization and Tuning** untuk menyesuaikan konfigurasi basis data, mencakup buffer, cache, indeks, serta pengoptimal kueri, guna meningkatkan performa MariaDB.
2. **Replication** digunakan untuk memproses penyalinan data dari server utama (primary) ke server replica.
3. **Benchmarking**  untuk mengukur proses pada kinerja MariaDB untuk memahami kemampuan server dalam menangani beban kerja.
4. **MariaDB Memory Allocation** untuk pengaturan pemakaian memori, termasuk cache global dan buffer yang dimanfaatkan oleh tiap koneksi.
5. **Hardware Optimization** dapat digunakan untuk meningkatkan kinerja komponen perangkat keras, seperti CPU, RAM, dan media penyimpanan, agar basis data bekerja secara lebih optimal.
6. **Connection Redirection** untuk memindahkan koneksi pengguna menuju server lain untuk membantu mempertahankan ketersediaan basis data sekaligus mendukung pembagian beban.

# Contoh
## Optimization and Tuning
```
CREATE TABLE mahasiswa (
    id INT PRIMARY KEY,
    nama VARCHAR(100),
    jurusan VARCHAR(100)
);

CREATE INDEX idx_nama
ON mahasiswa(nama);

SELECT * FROM mahasiswa
WHERE nama = 'Naura';
```
pada kode tersebut digunakan untuk membuat index pada kolom nama.

## Replication
```
[mariadb]
server_id=1
log_bin=mariadb-bin
binlog_format=ROW
```
pada kode ini pengaturan diterapkan pada server utama. nilai server berfungsi sebagai pengenal server, sementara log_bin menyalakan binary log guna merekam setiap perubahan pada data. Server replica kemudian memanfaatkan rekaman tersebut untuk mengikuti perubahan dengan server utama.

## Benchmarking
```
SELECT BENCHMARK(
    100000,
    SHA2('MariaDB Performance', 256)
);
```
pada kode ini dapat digunakan untuk menjalankan proses perhitunga SHA2 sebanyak 100.000 kali.

## MariaDB Memory Allocation
```
100000,
    SHA2('MariaDB Performance', 256)
);
```
pada kode tersebut dapat mengatur ukuran InnoDB buffer pool menjadi 256 MB.

## Connection Redirection
```
SHOW PROCESSLIST;
```
pada kode tersebut menampilkan daftar koneksi dan aktivitas yang sedang berlangsung di MariaDB.

# Keamanan dan privasi
saat menggunakan MariaDB, perlindungan data harus menjadi perhatian, terutama ketika basis data tersambung ke sejumlah server. Dalam mekanisme replikasi, informasi berpindah dari sebuah server menuju server lain, sehingga jalur koneksinya wajib diamankan. MariaDB menyediakan TLS untuk menjaga keamanan komunikasi ini. Hak akses pun harus diatur agar setiap pengguna hanya dapat melihat atau memodifikasi data berdasarkan izin yang telah ditetapkan.

# Ringkasan teknis
MariaDB menerapkan sejumlah pengaturan untuk mempertahankan performa serta ketersediaan basis data. Dalam replikasi, perubahan pada data direkam di binary log sehingga bisa dikirimkan ke server replica. Performa basis data turut dipengaruhi oleh pemakaian InnoDB Buffer Pool, indeks, dan pengaturan query. Di samping itu, benchmarking bisa dimanfaatkan untuk mengukur durasi pemrosesan sebuah operasi. pengaturan itu perlu diselaraskan dengan keadaan server supaya pemakaian sumber daya tetap terkendali dan pengolahan data berlangsung lancar.

# Kompatibilitas
pada sistem operasi MariaDb dapat dijalankan di linux dan windows.

# Refrensi
- MariaDB. (n.d.). *HA & performance*. MariaDB Documentation. https://mariadb.com/docs/server/ha-and-performance


