---
date: 2026-12-28
title: ReadStream (fs, stream)
group: Node.js
sorts: 24
terms: programming
owner: Naura Tsabita
description: Dokumentasi penjelasan mengenai Node.js bagian ReadStream (fs, stream)
---
# ReadStream (fs, stream)

# General
## Definisi
ReadStreams merupakan aliran data yang digunakan untuk membaca isi dari suatu sumber. Isinya dapat dibaca secara bertahap, tanpa perlu memuat semuanya sekaligus.node.js menyediakan beragam ReadStream untuk keperluan berbeda, seperti `fs.ReadStream` guna membaca berkas dan `process.stdin` untuk membaca input dari keyboard atau terminal. ReadStreams menggunakan interface `stream.Readable`, yang memungkinkan data dibaca sedikit demi sedikit tanpa perlu menunggu semuanya terkumpul. ReadStream juga bisa mengatur proses pembacaan data agar tidak terlalu cepat, dan menyediakan dua mode, yaitu _flowing_ (data dibaca secara langsung) dan _paused_ (pembacaan data dijeda).

## Tipe ReadStream umum
- **fs.ReadStream** Untuk membaca dari file
- **process.stdin** Untuk membaca dari input standar
- **net.Socket** Untuk membaca dari koneksi jaringan
- **http.IncomingMessage** Untuk membaca isi permintaan HTTP

# Atribute
## Properti ReadStream
1. **readStream.bytesRead** merupakan jumlah byte yang telah dibaca sejauh ini.
2. **readStream.path** merupakan lokasi file yang sedang dibaca. hanya terdapat di `fs.ReadStream`.
3. **readStream.pending** Jika bernilai `true`, berarti file yang mendasarinya belum dibuka.
4. **readStream.readableHighWaterMark** menunjukkan nilai `HighWaterMark`, yaitu merupakan batas ukuran buffer baca.
5. **readStream.readableLength** merupakan jumlah byte (atau objek) dalam antrean baca yang siap untuk dibaca.
6. **readStream.readableEnded** akan berubah menjadi nilai `true` setelah event `end` muncul, tandanya data sudah habis dibaca.
7. **readStream.readableFlowing** menunjukkan status ReadStream (null, false, atau true).
8. **readStream.destroyed** menunjukkan apakah stream telah dihancurkan.

## Metode ReadStream
1. **readStream.read([size])** mengambil data dari buffer internal. jika size sudah terisi, banyaknya byte yang diambil mengikuti angka tersebut. kalau datanya belum tersedia, hasil yang diberikan adalah null.
2. **readStream.pause()** menghentikan aliran data untuk sementara, sehingga aliran tidak keluar dari mode mengalir.
3. **readStream.resume()** meneruskan kembali aliran data yang sempat dihentikan sementara, agar aliran masuk kembali ke mode mengalir.
4. **readStream.pipe(destination[, options])** mengirimkan data langsung ke writable stream. kecepatan alirannya diatur otomatis agar tujuan tidak terbatas.
5. **readStream.unpipe([destination])** Memutuskan hubungan stream Writable yang sebelumnya dihubungkan menggunakan pipe().
6. **readStream.unshift(chunk[, encoding])** mengembalikan potongan data yang sudah ke ambil kedepan bagian buffer internal, sehingga data tersebeut bisa dibaca lagi.
7. **readStream.wrap(stream)** membungkus stream "gaya lama" agar bisa dgunakan seperti Readble stream yang sekarang.
8. **readStream.destroy([error])** menghancurkan stream dan sekaligus dapat memunculkan event error. setelah itu stream tidak bisa dipakai lagi.
9. **readStream.setEncoding(encoding)** mengatur format teks data yang dibaca, sehingga hasilnya berupa string, bukan buffer.

## Acara ReadStream
1. **'close'** muncul saat stream beserta sumber yang dipakai nya sudah tutup.
2. **'data'** muncul saat ada data yang bisa dibaca. bentuknya berupa `buffer`, atau string jika sudah diatur dengan `setEnconding()`.
3. **'end'** disebabkan karena tidak ada lagi data yang bisa dibaca.
4. **'error'** disebabkan karena terjadi kesalahan selama proses pembacaan. setelah itu, Stream akan ditutup.
5. **'open'** dimunculkan pada saat sumber nya berhasil dibuka, misal file (file _descriptor_). event ini khusus `fs.ReadStream`.
6. **'readable'** disebabkan pada saat ada data yang siap dibaca, atau sudah sampai di akhir stream.
7. **'ready'** muncul saat stream siap untuk digunakan
8. **'pause'** muncul saat stream diberhentikan sementara.
9. **'resume'** muncul saat stream dilanjutkan kembali.

# Contoh
## Membaca data dari file

```
const fs = require('fs');
const path = require('path');

// Membuat file percobaan
const lokasiFile = path.join(__dirname, 'materi-bacaan.txt');

fs.writeFileSync(
  lokasiFile,
  'Belajar Node.js ReadStream.\nMembaca file secara bertahap.\nData diproses melalui stream.'
);

// Membuat ReadStream untuk membaca file
const pembacaFile = fs.createReadStream(lokasiFile, {
  encoding: 'utf8',
  highWaterMark: 64,
  autoClose: true
});

// Menampilkan informasi ReadStream
console.log('Informasi file:');
console.log('Lokasi:', pembacaFile.path);
console.log('Status pending:', pembacaFile.pending);
console.log('Ukuran buffer:', pembacaFile.readableHighWaterMark);

// Menangani event saat file dibuka
pembacaFile.on('open', (nomorFile) => {
  console.log('File berhasil dibuka:', nomorFile);
});

// Menangani event saat stream siap digunakan
pembacaFile.on('ready', () => {
  console.log('Stream siap membaca data.');
});

// Membaca data yang masuk
pembacaFile.on('data', (isiData) => {
  console.log('\nData yang diterima:');
  console.log('-'.repeat(25));
  console.log(isiData);
  console.log('-'.repeat(25));
  console.log('Jumlah byte yang sudah dibaca:', pembacaFile.bytesRead);
});

// Menangani saat seluruh data selesai dibaca
pembacaFile.on('end', () => {
  console.log('\nSemua isi file sudah dibaca.');
  console.log('Total byte:', pembacaFile.bytesRead);

  // Menghapus file percobaan
  fs.unlinkSync(lokasiFile);
  console.log('File percobaan berhasil dihapus.');
});

// Menangani saat stream ditutup
pembacaFile.on('close', () => {
  console.log('ReadStream sudah ditutup.');
});

// Menangani kesalahan saat membaca file
pembacaFile.on('error', (kesalahan) => {
  console.error('Terjadi kesalahan:', kesalahan.message);
});
```

pada kode tersebut berfungsi untuk membaca isi file `materi-bacaan.txt` dengan memanfaatkan `fs.createReadStream()`. data akan dibaca secara bertahap sesuai ukuran buffer yang ditentukan.

## Mengatur aliran pembacaan data
```
const fs = require('fs');
const path = require('path');

// Membuat file dengan banyak baris
const lokasiData = path.join(__dirname, 'kumpulan-data.txt');
let isiDokumen = '';

for (let nomor = 1; nomor <= 1000; nomor++) {
  isiDokumen += `Ini merupakan isi data pada baris ke-${nomor}.\n`;
}

fs.writeFileSync(lokasiData, isiDokumen);

// Membuat ReadStream
const aliranDokumen = fs.createReadStream(lokasiData, {
  encoding: 'utf8',
  highWaterMark: 1024
});

// Menyiapkan penghitung data
let jumlahPotongan = 0;
let totalKarakter = 0;
let statusJeda = false;

// Menangani data yang dibaca
aliranDokumen.on('data', (potonganData) => {
  jumlahPotongan++;
  totalKarakter += potonganData.length;

  console.log(
    `Potongan ke-${jumlahPotongan} diterima, ukuran: ${potonganData.length} karakter`
  );

  // Menjeda pembacaan setiap 5 potongan
  if (jumlahPotongan % 5 === 0 && !statusJeda) {
    console.log('\nPembacaan dihentikan sementara selama 1 detik.');
    statusJeda = true;

    // Menghentikan aliran data sementara
    aliranDokumen.pause();

    // Melanjutkan pembacaan setelah 1 detik
    setTimeout(() => {
      console.log('Pembacaan data dilanjutkan.\n');
      statusJeda = false;
      aliranDokumen.resume();
    }, 1000);
  }
});

// Menangani saat pembacaan selesai
aliranDokumen.on('end', () => {
  console.log('\nProses membaca file sudah selesai.');
  console.log('Jumlah potongan data:', jumlahPotongan);
  console.log('Total karakter yang dibaca:', totalKarakter);

  // Menghapus file setelah selesai
  fs.unlinkSync(lokasiData);
  console.log('File berhasil dihapus.');
});

// Menangani kesalahan
aliranDokumen.on('error', (kesalahan) => {
  console.error('Kesalahan saat membaca:', kesalahan.message);
});
```
Kode ini memperlihatkan langkah untuk mengendalikan pembacaan data dengan pause() dan resume(). Berkas yang memuat banyak baris diproses sedikit demi sedikit. Setelah lima bagian data dibaca, prosesnya dijeda selama satu detik sebelum diteruskan kembali.

## Membaca data meneggunakan metode `read()`
```
const fs = require('fs');
const path = require('path');

// Membuat file untuk percobaan
const alamatDokumen = path.join(__dirname, 'huruf-data.txt');

fs.writeFileSync(
  alamatDokumen,
  'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.repeat(100)
);

// Membuat ReadStream tanpa mode flowing
const pembacaData = fs.createReadStream(alamatDokumen, {
  highWaterMark: 32
});

console.log('Membaca file menggunakan metode read()');

// Mengambil data melalui event readable
pembacaData.on('readable', () => {
  let hasilBaca;

  // Membaca data sebanyak 16 byte setiap kali
  while (null !== (hasilBaca = pembacaData.read(16))) {
    console.log(
      `Data yang dibaca: ${hasilBaca.length} byte`
    );

    console.log(
      hasilBaca.toString('utf8').substring(0, 10) + '...'
    );
  }
});

// Menangani saat seluruh data sudah dibaca
pembacaData.on('end', () => {
  console.log('\nSeluruh isi file sudah selesai dibaca.');

  // Menghapus file percobaan
  fs.unlinkSync(alamatDokumen);
  console.log('File percobaan berhasil dihapus.');
});

// Menangani kesalahan saat pembacaan
pembacaData.on('error', (kesalahan) => {
  console.error('Terjadi kesalahan:', kesalahan.message);
});
```

pada kode tersebut, menggunakan metode read() untuk mengambil data dari file sebanyak 16 byte dalam setiap proses pembacaan. event 'readable' menandakan bahwa data telah siap diakses. Ketika tidak ada lagi data yang dapat diambil, fungsi read() mengembalikan nilai null. Sesudah proses berakhir, file percobaan  akan dihapus.

## Menghubungkan ReadStream dengaan WriteStream
```
const fs = require('fs');
const path = require('path');
const zlib = require('zlib');

// Menentukan lokasi file
const fileUtama = path.join(__dirname, 'dokumen-utama.txt');
const fileHasil = path.join(__dirname, 'dokumen-hasil.txt');
const fileZip = path.join(__dirname, 'dokumen-arsip.gz');

// Membuat isi file percobaan
fs.writeFileSync(
  fileUtama,
  'Contoh penggunaan ReadStream untuk membaca data.\n'.repeat(100)
);

// Membuat ReadStream dan WriteStream
const sumberData = fs.createReadStream(fileUtama);
const tujuanData = fs.createWriteStream(fileHasil);

// Membuat stream untuk proses kompresi
const prosesKompresi = zlib.createGzip();
const penyimpanArsip = fs.createWriteStream(fileZip);

// Mengalirkan data dari file utama ke file hasil
sumberData.pipe(tujuanData);

// Menangani proses penyalinan yang selesai
tujuanData.on('finish', () => {
  console.log(`Data berhasil disalin ke ${fileHasil}`);

  // Membaca kembali file utama
  const pembacaUlang = fs.createReadStream(fileUtama);

  // Menghubungkan ReadStream dengan proses kompresi
  pembacaUlang.pipe(prosesKompresi).pipe(penyimpanArsip);

  // Menangani proses kompresi yang selesai
  penyimpanArsip.on('finish', () => {
    console.log(`File berhasil dikompres menjadi ${fileZip}`);

    // Melihat ukuran file sebelum dan sesudah kompresi
    const ukuranAwal = fs.statSync(fileUtama).size;
    const ukuranAkhir = fs.statSync(fileZip).size;

    console.log('Ukuran file awal:', ukuranAwal, 'byte');
    console.log('Ukuran setelah kompresi:', ukuranAkhir, 'byte');

    const persentase = (ukuranAkhir / ukuranAwal * 100).toFixed(2);

    console.log('Persentase ukuran setelah kompresi:', persentase + '%');

    // Menghapus seluruh file percobaan
    [fileUtama, fileHasil, fileZip].forEach((lokasi) => {
      fs.unlinkSync(lokasi);
    });

    console.log('Seluruh file percobaan berhasil dihapus.');
  });
});

// Menangani kesalahan pada setiap stream
sumberData.on('error', (err) => {
  console.error('Kesalahan membaca file:', err.message);
});

tujuanData.on('error', (err) => {
  console.error('Kesalahan menyalin file:', err.message);
});

prosesKompresi.on('error', (err) => {
  console.error('Kesalahan saat kompresi:', err.message);
});

penyimpanArsip.on('error', (err) => {
  console.error('Kesalahan menyimpan arsip:', err.message);
});
```
kode ini menunjukkan cara memakai `pipe()` untuk memindahkan data dari sebuah file ke file lain. Begitu penyalinan tuntas, file dibaca lagi lalu dipadatkan dengan `zlib. createGzip()`. Program ini turut membandingkan ukuran file sebelum dan setelah pemadatan.

## Membaca input terminal
```
// Menampilkan pesan sebelum menerima input
console.log('Silakan masukkan teks melalui terminal.');
console.log('Tekan Ctrl+D jika sudah selesai memasukkan teks.');

// Mengatur format input menjadi teks
process.stdin.setEncoding('utf8');

// Menyiapkan variabel untuk menyimpan input
let kumpulanTeks = '';

// Menangani data yang dimasukkan pengguna
process.stdin.on('data', (teksMasuk) => {
  console.log(`Data yang diterima: "${teksMasuk.trim()}"`);

  // Menggabungkan setiap input yang diterima
  kumpulanTeks += teksMasuk;
});

// Menangani ketika input sudah selesai
process.stdin.on('end', () => {
  console.log('\nProses memasukkan teks sudah selesai.');

  // Menghitung jumlah karakter
  console.log(`Jumlah karakter yang diterima: ${kumpulanTeks.length}`);

  // Menampilkan seluruh teks yang dimasukkan
  console.log('\nBerikut teks yang sudah dimasukkan:');
  console.log('-'.repeat(30));
  console.log(kumpulanTeks);
  console.log('-'.repeat(30));
});

// Menangani jika program dihentikan dengan Ctrl+C
process.on('SIGINT', () => {
  console.log('\nProses input dihentikan oleh pengguna.');
  process.exit();
});
```

kode tersebut menggunakan `process.stdin` untuk membaca teks yang dimasukkan melalui terminal. setiap  teks yang diterima akan disimpan ke dalam variabel `kumpulan teks`. setelah pengguna selesai memasukkan teks, program akan menampilkan seluruh input beserta jumlah karakter nya.

# Keamanan dan privasi
ReadStream bisa membaca file apa pun yang boleh diakses program. jadi, nama file dari pengguna harus dicek dulu agar tidak bisa membuka file di luar folder yang ditentukan, seperti dengan menggunakan `../`. file yang dibaca juga bisa berisi data pribadi atau kata sandi, sehingga isi nya tidak boleh tampil sembarangan di log atau respons.

# Ringkasan teknis
kalau file yang mau dibaca ukurannya besar, ReadStream bisa dipakai supaya isinya tidak dimuat sekaligus. data dibaca per bagian, jadi memori lebih hemat. di dalam node js, stream ini dibuat dengan `fs.createReadStream()`.

# Kompatibilitas
- dapat digunakan di windows, linux, dan macOs.
- file bisa dikompres dengan `zlib` sambil dibaca.

# Refrensi
-W3Schools. (n.d.). *Node.js ReadStream reference*. https://www.w3schools.com/nodejs/ref_readstream.asp
-OpenJS Foundation. (n.d.). *Stream | Node.js v26.15.1 documentation*. https://nodejs.org/api/stream.html



