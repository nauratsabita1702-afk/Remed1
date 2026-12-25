# Dart User Input
## Definisi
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

selain menggunakan print(), dapat menggunakan
