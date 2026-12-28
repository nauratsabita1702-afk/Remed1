---
date: 2026-12-29 04:58:00 +0700
title: MariaDB Replikasi
group: MariaDB
sorts: 1
terms: programming
owner: Naura Tsabita
description: menjelaskan Replikasi pada MariaDB yang tersedia di dalam HA dan Performance
---

# General
## Definisi
Replikasi di MariaDB berfungsi memindahkan salinan data dari sebuah server menuju server lainnya. Server asal yang menyediakan data dinamakan primary, sementara server tujuan yang memperoleh duplikat data disebut replica.

# Attribute
1. **Primary-Replica** digunakan untuk menetapkan keterkaitan antara server utama dengan server yang memperoleh duplikat data.
2. **Binary Log** dapat digunakan untuk mencatat perubahan yang terjadi pada database untuk diteruskan ke server replica.
3. **Global Transaction ID (GTID)** untuk menandai setiap transaksi dengan identitas supaya letak replikasi lebih gampang diketahui dan diatur.
4. **Multi-Source Replication** dipakai untuk membuat sebuah server replica dapat mengambil data dari sejumlah server primary.
5. **Prallel Replication** digunakan agar replica dapat menjalankan beberapa transaksi pada waktu yang sama untuk membantu mempercepat proses replikasi.
6. **Semisynchronous Replication** untuk membuat server primary menunggu konfirmasi penerimaan transaksi dari setidaknya satu replica sebelum transaksi diselesaikan.

# Contoh
## Mengaktifkan Binary Log
```
[mariadb]
log-bin
server_id=1
log-basename=primary1
binlog-format=mixed
```
pada kode ini log-bin berfungsi mengaktifkan pencatatan perubahan data, sedangkan server_id menjadi identitas server.

## Membuat Pengguna Replication
```
CREATE USER 'replica_user'@'%'
IDENTIFIED BY 'password123';

GRANT REPLICATION SLAVE
ON *.* TO 'replica_user'@'%';
```
kode tersebut digunakan untuk membuat akun khusus yang digunakan server replica untuk terhubung ke primary. Hak akses REPLICATION SLAVE diberikan agar akun tersebut dapat mengambil perubahan data dari server utama.

## Menghubungkan Server Replica
```
CHANGE MASTER TO
MASTER_HOST='192.168.1.10',
MASTER_USER='replica_user',
MASTER_PASSWORD='password123',
MASTER_PORT=3306;
```
kode tersebut dapat digunakan untuk menentukan server primary yang akan menjadi sumber data. Alamat server, nama pengguna, dan password diisi sesuai dengan pengaturan yang digunakan agar replica dapat terhubung ke server utama.

## Menjalankan Replication
```
START REPLICA;
```
kode ini dapat dipakai untuk memulai proses replikasi. Setelah dijalankan, server replica mulai mengambil dan menerapkan perubahan data yang dikirimkan oleh server primary.

## Memeriksa Status Replication
```
SHOW REPLICA STATUS\G
```
dapat digunakan untuk melihat kondisi replication pada server replica.

# Keamanan dan privasi
Dalam replikasi, data dikirim melalui jaringan dari server primary ke replica. Karena itu, koneksi antarserver perlu dilindungi agar informasi tidak mudah diketahui pihak lain. MariaDB mendukung penggunaan TLS untuk mengamankan komunikasi tersebut.

# Ringkasan teknis
Replikasi membutuhkan beberapa pengaturan pada kedua server agar proses penyalinan data berjalan dengan benar. Administrator perlu mengatur binary log, server_id, akun replication, serta posisi log yang digunakan oleh replica.

# Kompatibilitas
Untuk menghubungkan server primary dan replica, versi MariaDB serta format binary log yang digunakan harus saling mendukung. Server replica juga perlu menggunakan versi yang sesuai agar perubahan data bisa diterima dengan benar.

# Refrensi
- MariaDB. (n.d.). *Replication*. MariaDB Documentation. https://mariadb.com/docs/server/ha-and-performance/standard-replication
