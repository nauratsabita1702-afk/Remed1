---
date: 2026-12-27 20:32:00 +0700
title: Java Lambda
group: Java
sorts: 8
terms: programming
owner: Naura Tsabita
description: Dokumentasi penjelasan tentang Java Lambda
---
# Java Lambda

## General
### Definis

ekspresi lambda merupakan bagian yang mulai diperkenalkan pada java 8. ekspresi lambda memudahkan penulisan kode menjadi lebih sederhana tanpa harus membuat method atau class baru. lambda dapat menerima data melalui parameter, kemudian menjalankan perintah atau menghasilkan suatu nilai. penulisannya menggunakan tanda `(->)` sebagai pemisah antara parameter dan bagian kode yang akan dijalankan. selain itu, lambda juga bisa menggunakan variable dari luar bloknya, asalkan nilai variabel tersebut tidak berubah.

### Sintaksis 
- Penulisan ekspresi lambda yang paling sederhana terdiri dari satu parameter dan satu ekspresi. bentuk ini digunakan ketika kode yang ingin dijalankannya hanya berupa satu perintah.

`parameter -> expression`

- jika lambda menggunakan lebih dari satu parameter, semua parameter perlu ditulis di dalam tanda kurung dan dipisahkan dengan koma.

`(parameter1, parameter2) -> expression`

pada lambda yang sederhana, nilai bisa langsung ditulis setelah tanda panah `->` tanpa perlu menambahkan `return`. akan berbeda jika prosesnya lebih panjang dan terdiri dari beberapa perintah. kode perlu ditulis di dalam kurung awal {}. jika ada hasil yang ingin dikembalikan dari proses tersebut, gunakan `return` sebelum nilai yang dihasilkan.

```
(parameter1, parameter2) -> {
  // code block
  return result;
}
```

## Atribute
1. ekspresi lambda menggunakan tanda panah (->) untuk memisahkan parameter dengan perintah yang akan dijalankan.
2. dapat menggunakan variabel yang berasal dari luar blok kode, asalkan nilai variabel tersebut tidak diubah atau ditetapkan sebagai `final`.

## contoh

### ekspresi lambda untuk operasi matematika

```
interface Hitung {
    int proses(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Hitung tambah = (a, b) -> a + b;
        Hitung kali = (a, b) -> a * b;
        Hitung kurang = (a, b) -> a - b;

        System.out.println("Penjumlahan: " + tambah.proses(20, 4));
        System.out.println("Perkalian: " + kali.proses(20, 4));
        System.out.println("Pengurangan: " + kurang.proses(20, 4));
    }
}
```

pada kode tersebut, interface `hitung` digunakan untuk menjalankan operasi matematika dengan dua angka. ekspresi lambda diterapkan untuk membuat perhitungan penjumlahan, perkalian, dan pengurangan tanpa perlu menggunakan method secara terpisah. hasil nya akan ditampilkan melalui ` System.out.println`.

### Menggunakan Ekspresi Lambda

```
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> angka = new ArrayList<Integer>();

        angka.add(12);
        angka.add(7);
        angka.add(15);
        angka.add(3);

        angka.forEach((n) -> {
            System.out.println(n);
        });
    }
}
```

pada kode tersebut, `ArrayList` digunakan untuk menyimpan beberapa angka. Kemudian, `forEach()` digunakan untuk membaca setiap angka yang sudah dimasukkan. Lambda expression `(n) ->` berfungsi mengambil setiap angka dan menampilkannya ke layar menggunakan `System.out.println()`.

### Lambda dalam Variabel

```
import java.util.ArrayList;
import java.util.function.Consumer;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> angka = new ArrayList<Integer>();

        angka.add(10);
        angka.add(20);
        angka.add(30);
        angka.add(40);

        Consumer<Integer> tampilkan = (n) -> {
            System.out.println(n);
        };

        angka.forEach(tampilkan);
    }
}
```

pada kode tersebut, menggunakan `ArrayList` untuk menyimpan beberapa angka. Selanjutnya, `Consumer<Integer>` digunakan pada variabel tampilkan untuk menampung lambda expression. Setelah itu, `forEach()` digunakan untuk menampilkan angka yang sudah tersimpan satu per satu.

### Lambda sebagai Parameter Metode

```
interface Pesan {
    String ubah(String teks);
}

public class Main {
    public static void main(String[] args) {
        Pesan salam = (s) -> s + "!";
        Pesan tanya = (s) -> s + "?";

        tampilkanPesan("Selamat Pagi", salam);
        tampilkanPesan("Apa Kabar", tanya);
    }

    public static void tampilkanPesan(String teks, Pesan format) {
        String hasil = format.ubah(teks);
        System.out.println(hasil);
    }
}
```

kode ini, interface Pesan digunakan untuk mengolah teks yang dimasukkan. Lambda expression `salam` menambahkan tanda seru, sedangkan tanya menambahkan tanda tanya. Kedua lambda tersebut kemudian diberikan ke method `tampilkanPesan()` untuk diproses dan ditampilkan hasilnya.

### lambda untuk menghitung persegi panjang

```
interface Luas {
    int hitung(int panjang, int lebar);
}

public class Main {
    public static void main(String[] args) {
        Luas persegiPanjang = (p, l) -> p * l;

        int hasil = persegiPanjang.hitung(12, 6);

        System.out.println("Luas persegi panjang: " + hasil);
    }
}
```

Kode ini digunakan untuk menghitung luas persegi panjang dengan memasukkan nilai panjang dan lebar. Bagian persegiPanjang menggunakan ekspresi lambda untuk mengalikan kedua nilai tersebut. Setelah dihitung, hasilnya disimpan ke dalam variabel `hasil` dan ditampilkan ke layar.

## keamanan dan privasi
Pada Lambda Expression, hal yang perlu diperhatikan adalah ketika kode disimpan atau dikirim menggunakan serialization. Jika data tersebut berasal dari sumber yang tidak jelas, ada kemungkinan kode yang diterima bisa menimbulkan masalah saat dijalankan. Jadi, sebaiknya jangan sembarangan menggunakan hasil serialization dari pihak lain

## ringkasan teknis
Ekspresi Lambda dipakai dengan antarmuka fungsional yang hanya mempunyai satu metode abstrak. Penulisannya menggunakan simbol panah (->) sebagai penghubung antara parameter dan instruksi yang akan dijalankan. Lambda dapat disimpan dalam variabel maupun diterapkan ketika memanggil metode, sehingga kode dapat ditulis dengan lebih ringkas.

## kompatibilitas
Ekspresi Lambda mulai tersedia pada Java 8. Fitur tersebut juga dapat digunakan di versi Java yang lebih baru.

## refrensi 
- W3Schools. (n.d.). *Java lambda expressions*. https://www.w3schools.com/java/java_lambda.asp
- GeeksforGeeks. (2026, December 18). *Lambda expressions in Java*. https://www.geeksforgeeks.org/java/lambda-expressions-java-8/
- Stack Overflow. (2016, August 22). *What are the security risks in the serialization of a lambda expression* https://stackoverflow.com/questions/39078841/what-are-the-security-risks-in-the-serialization-of-a-lambda-expression
