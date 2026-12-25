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
tipe data yang dihasilkan 
