---
date: 2026-12-26T22:54:00+07:00
title: "MS Access string and numerik functions"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: dokumetasi Penjelasan fungsi string dan numerik
---

# MS Access Function

## General
## Definisi
MS Access Function yaitu fungsi bawaan yang sudah tersedia di MS Access untuk mengolah teks, angka, dan tanggal

## Atribut
### Fungsi string MS Access
#### 1. Asc
fungsi Asc() untuk menampilkan nilai ASCII dari suaru karakter. parameter yang digunakan yaitu *character*. *character* ini wajib diisi dan nilai ASCII nya akan dikembalikan. jika terdapat lebih dari satu karakter, hanya karakter pertama yang menghasilkan nilai ASCII.

sintaksis yang digunakan yaitu Asc(*character*)

__ASCII__ (American Standard Code for Information Interchange) merupakan aturan standar yang dipakai komputer untuk menyimpan karakter, dengan cara memberi setiap huruf, angka, dan tanda baca sebuah nomor.

#### 2. Chr
fungsi Chr() dapat menghasilkan karakter sesuai kode angka ASCII yang diberikan. parameter yang digunakan yaitu *code*.
*code* wajib. dimana kode angka ASCII yang digunakan untuk menampilkan karakter sesuai kode angka tersebut.

sintaksis yang digunakan yaitu Chr(*code*)

#### 3. Contact with &
operator & digunakan untuk menggabungkan dua teks atau lebih. operator ini sering dipakai untuk menggabungkan isi dari beberapa kolom menjadi satu. parameter yang digunakan yaitu *string1, string2, string_n*. *string1, string2, string_n* ini wajib diisi dengan teks yang akan digabungkan menjadi satu.

sintaksis yang digunakan yaitu *string1 & string2 & string_n*

#### 4. CurDir
fungsi Curdir() digunakan untuk menampilkan lokasi lengkap dari drive yang kita pilih. parameter yang digunakan yaitu *drive*. *drive* ini opsional, dimana drive ini boleh diisi atau dikosongkan. kalau dikosongkan Access akan memakai drive yang sedang aktif.

sintaksis yang digunakan yaitu CurDir(*drive*)

#### 5. Format
fungsi format() digunakan untuk menampilkan suatu nilai sesuai dengan format yang ditentukan. parameter yang digunakan yaitu *Value* dan *format*. *value* ini bersifat wajib, yaitu nilai yang mau diubah tampilannya. *format* ini bersifat tidak wajib, yaitu format yang diinginkan

fungsi format() memiliki beberapa pilihan format 
1. __General Number__ menunjukkan angka biasa tanpa pemisah ribuaan
2. __Currency__ menunjukkan angka dalam bentuk mata uang dengan pemisah ribuan dan dua angka dibelakang koma
3. __Fixed__ menampilkan angka minimal 1 digit sebelum tanda desimal dan dua digit setelah tanda desimal.
4. __Standard__ menampilkan angka menggunakan pemisah ribuan dengan minimal 1 digit  sebelum tanda desimal dan dua digit setelah tanda desimal.
5. __Percent__ menampilkan nilai presentase dan dua digit di belakang tanda koma desimal.
6. __Scientific__ mengubah menjadi notasi ilmiah
7. __Yes/No__ Jika _nilai_ 0 maka akan menampilkan No tetapi jika _nilai_ bukan 0 maka akan menampilkan Yes.
8. __True/False__ jika _nilai_ 0 maka akan menampilkan False tetapi jika _nilai_ bukan 0 maka akan menampilkan True.
9. __On/Off__ jika _nilai_ 0 maka akan menampilkan Off tetapi jika _nilai_ bukan 0 maka akan menampilkan On.
10. __General date__ Menampilkan nilai sebagai tanggal berdasarkan pengaturan sistem
11. __Long date__ menampilkan tanggal dengan format panjang pada sistem.
12. __Medium date__ menampilkan tanggal dengan format menengah pada sistem.
13. __Short date__ menampilkan tanggal dengan format pendek pada sistem.
14. __Long time__ Menampilkan nilai sebagai tanggal berdasarkan pengaturan waktu format panjang pada sistem.
15. __Medium time__ menampilkan waktu sebagai format menengah pada sistem.
16. __Short time__ menampilkan waktu sebagai format pendek pada sistem.

#### 6. InStr
fungsi InStr() digunakan untuk mengetahui posisi pertama suatu teks di dalam teks lain dan Fungsi ini melakukan pencarian tanpa memperhatikan huruf besar atau kecil. Parameter yang digunakan yaitu *start*, *string1*, *string2*, *compare*.
1. *start* bersifat tidak wajib, merupakan posisi awal pencarian dimulai. jika kosong, akan dimulai dari posisi 1.
2. *string1* bersifat wajib untuk diisi, merupakan teks yang akan dicari di dalamnya. *String2* bersifat wajib untuk diisi, merupakan teks yang ingin dicari.
3. *compare* bersifat tidak wajib diisi, merupakan jenis perbandingan teks yang akan dipakai.

sintaksis yang digunakan yaitu InStr(*start, string1, string2, compare*)

#### 7. InstrRev
fungsi InstrRev() digunakan untuk mengetahui posisi pertama suatu teks di dalam teks lain dengan pencarian yang dimulai dari bagian akhir teks.

sintaksis yang digunakan yaitu InstrRev(*string1, string2, start, compare*)

#### 8. LCase
Fungsi LCase() untuk mengubah teks dari huruf besar menjadi huruf kecil. di fungsi ini, sebuah teks dimasukkan sebagai parameter, kemudian fungsi akan menghasilkan teks tersebu dalam bentuk huruf kecil. paramter yang digunakan yaitu *text* yang sifat nya wajib, yaitu berisi teks yang mau diubah.

sintaksis yang digunakan yaitu LCase(*text

#### 9. Left
fungsi Left() digunakan untuk mengambil sejumlah karakter dari sebuah teks, dimulai dari sebelah kiri. pada fungsi ini, memasukkan teks dan sebuah angka, lalu fungsi akan menghasilkan bagian teks dari sebelah kiri sebanyak angka yang dimasukkan. parameter yang digunakan yaitu *string* *number_of_chars*. *string*  sifat nya wajib diisi, ini merupakan teks yang mau diambil sebagian, *number_of_chars* sifat nya wajib diisi, ini merupakan jumlah karakter yang mau diambil. kalau jumlah karakter yang dimasukkan melebihi maka teks tersebut akan tampil semua.

sintaksis yang digunakan yaitu Left(*string, number_of_chars*)

#### 10. Len
fungsi Len() digunakan untuk menampilkan panjang dari suatu teks. semua karakter akan dihitung. parameter yang digunakan yaitu *string/varname*. *string/varname* bersifat wajib, karena akan berisi teks atau nama variabel yang akan dihitung jumlah panjangnya. 

sintaksis yang digunakan yaitu Len(*string/varname*)

#### 11. LTrim
fungsi LTrim() untuk membuang spasi yang berada di awal teks. fungsi LTrim ini berguna ketika ada data yang tidak sengaja diawali spasi. parameter yang digunakan yaitu *string*. *string* ini sifat nya wajib untuk diiisi karena akan berisi teks yang akan dihilangkan spasi di bagian depannya.

sintaksis yang digunakan yaitu LTrim(*string*)

#### 12. Mid
fungsi Mid() untuk mengambil beberapa karakter dari sebuah teks, karakter tersebut bisa diambil dari posisi mana saja. parameter yang digunakan yaitu *string*, *start*, *length*. *string* ini wajib, karena berisi teks yang akan diambil sebagian. *start* ini wajib, yaitu mulai mengambil. *length* ini tidak wajib,  karena merupakan jumlah karakter yang akan diambil kalo diabaikan,fungsi ini akan mengambil semua karakter mulai dari posisi awal.

sintaksis yang digunakan yaitu Mid(*string, start, length*)

#### 13. Replace
fungsi Replace() ini untuk mengganti bagian dari sebuah teks dengan teks lain, sebanyak jumlah yang ditentukan. fungsi ini digunakan ketika ingin mengubah isi data pada kolom teks. parameter yang digunakan yaitu *string1*, *find*, *replacement*, *start*, *count*, *compare*. *string1* ini wajib, karena merupakan teks asli. *find* wajib, karena merupakan bagian teks yang mau dicari. *replacemenet* ini wajib, karena merupakan teks pengganti yang akan menggantikan bagian yang dicari di dalam teks asli. *start* ini tidak wajib, karena merupakan posisi awal untuk memulai pencarian kalau tidak diisi pencarian akan dimulai dari karakter pertama. *count* tidak wajib, karena untuk menentukan berapa kali teks nya akan diganti kalau tidak diisi, semua teks yang dicari akan diganti teks baru. *compare* tidak wajib, karena merupakan jenis perbandingan pada teks.

sintaksis yang digunakan yaitu Replace(*string1, find, replacement, start, count, compare*)

#### 14. Right
fungsi Right() ini digunakan untuk mengambil sejumlah karakter dari sebuah teks, karakter yang diambil bisa dimulai dari kanan. parameter yang digunakan yaitu *string*, *number_of_chars*. *string* wajib, karena berupa teks yang bagiannya mau diambil. *number_of_chars* wajib, karena merupakan banyak nya karakter yang mau diambil jika angka nya lebih besaar dari jumlah karakter di teks, seluruh isi teks akan ditampilkan.

sintaksis yang digunakan yaitu Right(*string, number_of_chars*)

#### 15. RTrim
fungsi RTrim() digunakan untuk menghapus spasi dibagian akhir sebuah teks, spasi tersebut berada di sisi kanan. parameter yang digunakan yaitu *string*, *string* ini wajib, karena berisi teks yang akan dihapus spasi dibagian akhirnya.

sintaksis yang digunakan yaitu RTrim(*string*)

#### 16. Space
fungsi space() digunakan untuk menghasilkan teks yang berisi karakter spasi sebanyak angka yang ditentukan. parameter yang digunakan yaitu *number*, *number* wajib, karena merupakan jumlah spasi yang ingin dihasilkan.

sintaksis yang digunakan yaitu Space(*number*)

#### 17. Split
fungsi split () digunakan untuk memisahkan sebuah teks menjadi beberapa bagiaan dan menyimpannya dalam bentuk array. parameter yang digunakan yaitu *string*, *separator*, *limit*, *compare*.

sintaksis yang digunakan yaitu Split(*string, separator, limit, compare*)

#### 18. Str
fungsi str() digunakan untuk mengubah nilai angka menjadi bentuk teks atau string.

sintaksis yang digunakan yaitu Str(*number*)

#### 19. StrComp
fungsi StrComp() digunakan untuk memeriksa dua teks untuk menentukan apakah isinya sama atau tidak.

sintaksis yang digunakan yaitu StrComp(*string1, string2, compare*)

#### 20. StrConv
fungsi StrConv() digunakan untuk mengubah teks ke bentuk yang dipilih, seperti mengubah huruf menjadi kapital atau huruf kecil.

sintaksis yang digunakan yaitu StrConv(*string1, conversion, LCID*)

#### 21. StrReverse
fungsi StrReverse() dapat digunakan untuk menyusun kembali karakter dalam teks dengan urutan terbalik.

sintaksis yang digunakan yaitu StrReverse(string)

#### 22. Trim
fungsi Trim() digunakan untuk menghapus spasi di awal dan diakhir.

sintaksis yang digunakan yaitu Trim(*string*)

#### 23. UCase
fungsi UCase() digunakan untuk mengubah semua huruf dalam teks menjadi huruf kapital atau huruf besar.

sintaksis yang digunakan yaitu UCase(text)

### Fungsi numerik  MS Access

#### 1. Abs
fungsi Abs() dapat mngembalikan angka dalam bentuk nilai mutlak, yaitu nilai positif tanpa memedulikan apakah angka asalnya bertanda positif atau negatif.

#### 2. Atn
fungsi Atn() digunakan untuk menghitung nilai arctangent (invers tangen) dari suatu angka.

#### 3. Avg
digunakan untuk  menentukan rata-rata berdasarkan kumpulan data atau nilai yang tersedia.

#### 4. Cos
digunakan untuk menghitung nilai cosinus berdasarkan sudut yang diberikan.

#### 5. Count
untuk menentukan banyaknya data atau record yang dihasilkan oleh suatu perintah SELECT.

#### 6. Exp
dapat menghasilkan nilai e yang dipangkatkan dengan bilangan tertentu.

#### 7. Fix
digunakan untuk mengambil nilai bulat suatu bilangan dengan membuang angka desimal tanpa melakukan pembulatan.

#### 8. Format
digunakan untuk menyesuaikan format angka dengan pola yang ditentukan, seperti bentuk mata uang atau banyaknya angka desimal.

#### 9. Int
dapat menghasilkan bilangan bulat dari suatu angka dengan membulatkan nilainya ke bawah.

#### 10. Max
dapat memperlihatkan nilai tertinggi dalam suatu kumpulan data.

#### 11. Min
dapat memperlihatkan nilai terendah dalam suatu kumpulan data.

#### 12. Randomize
digunakan untuk menyiapkan atau menjalankan pembangkit bilangan acak melalui nilai awal atau seed yang dipakai oleh fungsi Rnd().

#### 13. Rnd
digunakan untuk membuat satu bilangan acak.

#### 14. Round
digunakan untuk mebulatkan suatu angka menurut jumlah digit desimal yang telah ditentukan.

#### 15. Sgn
digunakan untuk menentukan apakah suatu angka bertanda negatif, bernilai nol, atau bertanda positif.

#### 16. Sqr
digunakan untuk mencari akar kuadrat dari sebuah bilangan.

#### 17. Sum
digunakan untuk menambahkan semua nilai yang ada dalam suatu kumpulan data.

#### 18. Val
digunakan untuk mengambil angka yang ada di dalam teks, lalu mengonversinya menjadi nilai numerik.

## Contoh
### Asc() Function
```
SELECT Asc(CustomerName) AS NumCodeOfFirstChar
FROM Customers;
```

Pada kode tersebut, Asc() digunakan untuk mengetahui kode ASCII dari huruf pertama pada kolom CustomerName. Hasilnya ditampilkan dalam kolom NumCodeOfFirstChar.

### Concat with &
```
SELECT Address & ", " & PostalCode & ", " & City AS Address
FROM Customers;
```

pada kode tersebut, operator & berfungsi menyatukan data dari kolom alamat, kode pos, serta kota ke dalam satu rangkaian teks. Koma ditambahkan n di antara bagian-bagian tersebut supaya tampilannya lebih mudah dipahami.

### InStr() Function
```
SELECT InStr("Customer", "t") AS MatchPosition;
```

kode ini dapat digunakan untuk mengetahui letak huruf t di dalam kata Customer. Pencarian menghasilkan angka 4 sebab huruf itu muncul pertama kali pada urutan keempat.

### Abs() Function
```
SELECT Abs(-10) AS AbsoluteValue;
```

kode ini untuk memperoleh nilai tanpa tanda dari sebuah bilangan. Dalam kode tersebut, angka -10 menjadi 10 setelah tanda minusnya dihapus.

### Avg() Function
```
SELECT Avg(Price) AS AveragePrice
FROM Products;
```

kode ini untuk memperoleh nilai rata-rata harga seluruh entri pada kolom Price dalam tabel Products. Nilai hasil perhitungan tersebut ditampilkan menggunakan nama AveragePrice.

## keamanan dan privasi 
Fungsi String dan Numerik pada MS Access lebih berfokus pada pengolahan teks dan angka, bukan untuk melindungi data. Namun, jika data yang diolah berisi informasi pribadi, penggunaannya tetap harus diperhatikan. Data tersebut sebaiknya tidak ditampilkan atau diberikan kepada orang yang tidak memiliki izin.

## Ringkasan teknis
Fungsi MS Access menyediakan berbagai fungsi untuk memproses teks maupun angka. Fungsi String dipakai untuk mengubah atau mengatur teks, sementara fungsi Numerik berperan dalam menghitung dan mengolah nilai angka.

## Kompatibilitas
ditunjukan untuk Microsoft Access.

## Refrensi
- W3Schools. (n.d.). *MS Access functions*. https://www.w3schools.com/sql/sql_ref_msaccess.asp
- TechOnTheNet. (n.d.). *Microsoft Access: AND operator*. https://www.techonthenet.com/access/functions/advanced/and.php


