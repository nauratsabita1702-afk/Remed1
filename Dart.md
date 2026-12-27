---
date: 2026-12-26T22:54:00+07:00
title: Dart user input
group: 3C
sorts: 1
terms: programing
owner: Naura Tsabita
description: Penjelasan mengenai Dart user input
---

# Dart User Input

## General
### Definisi
Dart User Input merupakan proses ketika program konsol meminta pengguna untuk memasukkan suatu data dengan cara mengetiknya, data yang dimasukkan bisa berupa nama atau angka. untuk membaca apa yang pengguna ketik, dart menyediakan stdin.readLineSync() yang berasal dari pustaka dart:io. pada bagian stdin fungsi nya sebagai tempat masuknya data dari pengguna kalo readLineSync() merupakan metode yang digunakan untuk membaca teks yang diketik oleh pengguna. 

saat pengguna memasukkan data, program akan menunggu sampai pengguna menekan tombol enter. lalu, teks yang sudah diketik akan dibaca oleh program.

### Contoh
```
import 'dart:io';

void main() {
  print('What is your name?');
  String? name = stdin.readLineSync();
  print('Hello, $name');
}
```

kode diatas digunakan untuk menanyakan nama kepada pengguna. nah setelah pengguna mengetik nama dan menekan enter `stdin.readLineSync()` akan membaca teks yang diketik oleh pengguna, lalu akan menyimpannya ke variabel `name`. kemudian, program akan menampilkan sapaan hello yang diikuti nama yang pengguna masukkan.

```
Hasil:

What is your name?
Hello, null
```
hasil tersebut,menampilkan `Hello, null` di karenakan pada saat program dijalankan tidak ada yang mengetik, sehingga teks tersebut tidak dapat dibaca. jadi, variabel `name` nya akan berniali `null`. 

## Mengapa input bisa bernilai null
tipe data yang dihasilkan oleh `readLineSync()` adalah `string?`, yaitu teks yang boleh bernilai null. fungsi ini memberikan nilai `null` ketika sudah tidak ada lagi input yang bisa dibaca. hal ini dapat terjadi saat program dijalankan tanpa ada pengguna yang mengetik. tetapi, kalau program dijalankan dikomputer sendiri dengan `dart run`, lalu pengguna mengetik Anna, hasilnya akan seperti ini:

```
Hasil:

What is your name?
Anna
Hello, Anna
```

## Tangani nilai null dengan ??
saat membuat program yang menerima input, tidak boleh hanya menganggap data dari pengguna selalu ada. karena itu, program yang baik harus siap menghadapi ketika input nya `null`. cara nya dapat memakai operator iff-null `??` yang memberikan nilai pengganti jika inputnya `null`

```
import 'dart:io';

void main() {
  print('What is your name?');
  String name = stdin.readLineSync() ?? 'Guest';
  print('Hello, $name');
}
```

```
Hasil:

What is your name?
Hello, Guest
```

hasil tersebut menunjukkan tidak ada input yang bisa dibaca, sehingga kata `Guest` digunakan sebagai pengganti, dengan  cara ini, variabel `name` menjadi `string` biasa yang tidak akan bernilai `null`

selain menggunakan `print()`, dapat juga menggunakan `stdout.write()` ketika ingin menampilkan pertanyaan dan menerima jawaban pada baris yang sama.

```
import 'dart:io';

void main() {
  stdout.write('Enter your city: ');
  String city = stdin.readLineSync() ?? 'Unknown';
  print('You live in $city');
}
```
pada kode tersebut, program akan menampilkan pertanyaan `Enter your city:` dengan menggunakan `stdout.write`, jadi pengguna bisa langsung mengetik nama kotanya di sebelah pertanyaan itu, tanpa pindah ke baris baru. nama kota yang diketik kemudian dibaca oleh `stdin.readLineSync()` dan disimpan di variabel `city`. kalau inputnya berupa `null`, program akan memakai `'unknown'` sebagai penggantinya.

```
Hasil:

Enter your city: You live in Unknown
```
hasil tersebut muncul karena pada percobaan tersebut tidak ada yang mengetik apa pun. maka, `You live in Unknown` langsung tampil setelah pertanyaan dan masih ada di baris yang sama.

## Bersihkan input
saat mengetik, pengguna sering kali tidak sengaja memasukkan spasi tambahan. untuk mengatasi hal tersebut, dapat menggunakan `trim()` yang fungsi nya untuk menghapus spasi dibaagian awal dan diakhir teks. pemanggilannya digabung dengan operator `?`, sehingga `Trim()` hanya dijalankan jika inputnya bukan `null`
```
Contoh
import 'dart:io';

void main() {
  print('Pick a color:');
  String color = stdin.readLineSync()?.trim() ?? '';
  if (color.isEmpty) {
    print('You did not pick a color');
  } else {
    print('You picked $color');
  }
}
```
Pada kode tersebut, pengguna diminta memilih warna lewat `'pick a color:'`. warna yang diketik akan dibaca oleh 'stdin.readLineSync()', lalu spasi didepan dan dibelakangnya akan dibuang menggunakan `Trim()`, pemanggilan `Trim()` akan digabung dengan operator `?`., sehingga dapat dijalankan jika inputnya bukan `null`.lalu operator `??` akan memberikan teks kosong sebagai pengganti jika inputnya `null`. kemudian, hasilnya akan disimpan di variabel `color`. kalau variabel `color` kosong akan menampilkan `You did not pick a color` tetapi kalau misalnya diisi akan menampilkan `You picked $color`

```
Hasil:

Pick a color:
You did not pick a color
```
hasil tersebut muncul karena pengguna tidak memasukkan warna apa pun. sehingga, nilai `color` menjadi teks kosong `(' ')` dan keadaan `color.isEmpty` terpenuhi dan akan menampilkan pesan `You did not pick a color`

## Baca Angka 
jika pengguna mengetik apa pun maka akan selalu dibaca sebagai teks, termasuk angka. supaya bisa dihitung, teks tersebut perlu diubah dulu dengan `int.tryParse()`. kalau teks nya bukan angka yang valid seperti `abc, fungsi ini akan memberikan nilai `null`, sehingga program tidak akan mengalami crash.

```
import 'dart:io';

void main() {
  print('How old are you?');
  String input = stdin.readLineSync() ?? '';
  int? age = int.tryParse(input);

  if (age == null) {
    print('That is not a valid age');
  } else {
    print('Next year you will be ${age + 1}');
  }
}
```

kode tersebut, program meminta pengguna memasukkan usia. input yang diberikan akan dibaca dan disimpan ke dalam variabel `input`. pada `int.tryParse()` digunakan untuk mengubah input tersebut menjadi bilangan bulat dan hasilnya akan disimpan di variabel `age`. setelah itu, program akan memeriksa apakah variabel `age` adalah `null`, jika pengguna memasukkan teks yang bukan angka, program akan menampilkan pesan bahwa usia yang dimasukkan tidak valid. tetapi kalau pengguna memasukkan angka, program akan meenghitung usia tersebut ditambah 1 dan menampilkan hasilnya.

```
Hasil:

How old are you?
That is not a valid age
```
hasil ini muncul karena pengguna tidak mengetik apapun.

kalau pengguna mengetik angka 30, maka hasilnya akan seperti ini

```
How old are you?
30
Next year you will be 31
```

selain membaca satu angka, program juga bisa membaca input baris demi baris sampai habis, lalu menjalankan semua angkanya.

```
import 'dart:io';

void main() {
  int total = 0;
  String? line = stdin.readLineSync();
  while (line != null) {
    total += int.tryParse(line) ?? 0;
    line = stdin.readLineSync();
  }
  print('Total: $total');
}
```

```
Hasil:

Total: 0
```
Di sini tidak ada input sama sekali, jadi loop tidak berjalan dan totalnya adalah 0.

## Contoh

### contoh 1
```
import 'dart:io';

void main() {
  print('Asal kota?');
  String? asal = stdin.readLineSync();
  print('Tujuan kota?');
  String? tujuan = stdin.readLineSync();
  print('Perjalanan: $asal ke $tujuan');
}
```

### contoh 2
```
import 'dart:io';

void main() {
  print('Ada pesan buat penjualnya?');
  String pesan = stdin.readLineSync() ?? 'Tidak ada';
  print('Pesan: $pesan');
}
```

### contoh 3
```
import 'dart:io';

void main() {
  stdout.write('Merk motor: ');
  String merk = stdin.readLineSync() ?? '-';
  stdout.write('Plat nomor: ');
  String plat = stdin.readLineSync() ?? '-';
  print('Motor $merk dengan plat $plat');
}
```

### contoh 4
```
import 'dart:io';

void main() {
  stdout.write('Sudah makan? (udah/belum): ');
  String jawab = stdin.readLineSync()?.trim().toLowerCase() ?? '';

  if (jawab == 'udah') {
    print('Oke, lanjut kerja');
  } else {
    print('Makan dulu sana');
  }
}
```

### contoh 5
```
import 'dart:io';

void main() {
  stdout.write('Nilai ujian: ');
  int? nilai = int.tryParse(stdin.readLineSync() ?? '');

  if (nilai == null) {
    print('Nilai harus berupa angka');
  } else if (nilai >= 75) {
    print('Lulus');
  } else {
    print('Belum lulus');
  }
}
```


