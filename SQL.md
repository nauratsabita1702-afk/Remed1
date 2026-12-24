# MS Access Function
### Definisi
MS Access Function yaitu fungsi bawaan yang sudah tersedia di MS Access untuk mengolah teks, angka, dan tanggal

## Function string MS Access
### 1. Asc
fungsi Asc() untuk menampilkan nilai ASCII dari suaru karakter. parameter yang digunakan yaitu *character*. *character* ini wajib diisi dan nilai ASCII nya akan dikembalikan. jika terdapat lebih dari satu karakter, hanya karakter pertama yang menghasilkan nilai ASCII.

sintaksis yang digunakan yaitu Asc(*character*)

__ASCII__ (American Standard Code for Information Interchange) merupakan aturan standar yang dipakai komputer untuk menyimpan karakter, dengan cara memberi setiap huruf, angka, dan tanda baca sebuah nomor.

### 2. Chr
fungsi Chr() dapat menghasilkan karakter sesuai kode angka ASCII yang diberikan. parameter yang digunakan yaitu *code*.
*code* wajib. dimana kode angka ASCII yang digunakan untuk menampilkan karakter sesuai kode angka tersebut.

sintaksis yang digunakan yaitu Chr(*code*)

### 3. Contact with &
operator & digunakan untuk menggabungkan dua teks atau lebih. operator ini sering dipakai untuk menggabungkan isi dari beberapa kolom menjadi satu. parameter yang digunakan yaitu *string1, string2, string_n*. *string1, string2, string_n* ini wajib diisi dengan teks yang akan digabungkan menjadi satu.

sintaksis yang digunakan yaitu *string1 & string2 & string_n*

### 4. CurDir
fungsi Curdir() digunakan untuk menampilkan lokasi lengkap dari drive yang kita pilih. parameter yang digunakan yaitu *drive*. *drive* ini opsional, dimana drive ini boleh diisi atau dikosongkan. kalau dikosongkan Access akan memakai drive yang sedang aktif.

sintaksis yang digunakan yaitu CurDir(*drive*)

### 5. Format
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

### 6. InStr
fungsi InStr() digunakan untuk mengetahui posisi pertama suatu teks di dalam teks lain dan Fungsi ini melakukan pencarian tanpa memperhatikan huruf besar atau kecil. Parameter yang digunakan yaitu *start*, *string1*, *string2*, *compare*.
1. *start* bersifat tidak wajib, merupakan posisi awal pencarian dimulai. jika kosong, akan dimulai dari posisi 1.
2. *string1* bersifat wajib untuk diisi, merupakan teks yang akan dicari di dalamnya. *String2* bersifat wajib untuk diisi, merupakan teks yang ingin dicari.
3. *compare* bersifat tidak wajib diisi, merupakan jenis perbandingan teks yang akan dipakai.

sintaksis yang digunakan yaitu InStr(*start, string1, string2, compare*)

### 7. InstrRev
fungsi InstrRev() digunakan untuk mengetahui posisi pertama suatu teks di dalam teks lain dengan pencarian yang dimulai dari bagian akhir teks.

sintaksis yang digunakan yaitu InstrRev(*string1, string2, start, compare*)

### 8. LCase
Fungsi LCase() untuk mengubah teks dari huruf besar menjadi huruf kecil. di fungsi ini, sebuah teks dimasukkan sebagai parameter, kemudian fungsi akan menghasilkan teks tersebu dalam bentuk huruf kecil. paramter yang digunakan yaitu *text* yang sifat nya wajib, yaitu berisi teks yang mau diubah.

sintaksis yang digunakan yaitu LCase(*text

### 9. Left
fungsi Left() digunakan untuk mengambil sejumlah karakter dari sebuah teks, dimulai dari sebelah kiri. pada fungsi ini, memasukkan teks dan sebuah angka, lalu fungsi akan menghasilkan bagian teks dari sebelah kiri sebanyak angka yang dimasukkan. parameter yang digunakan yaitu *string* *number_of_chars*. *string*  sifat nya wajib diisi, ini merupakan teks yang mau diambil sebagian, *number_of_chars* sifat nya wajib diisi, ini merupakan jumlah karakter yang mau diambil. kalau jumlah karakter yang dimasukkan melebihi maka teks tersebut akan tampil semua.

sintaksis yang digunakan yaitu Left(*string, number_of_chars*)

### 10. Len
fungsi Len() digunakan untuk menampilkan panjang dari suatu teks. semua karakter akan dihitung. parameter yang digunakan yaitu *string/varname*. *string/varname* bersifat wajib, karena akan berisi teks atau nama variabel yang akan dihitung jumlah panjangnya. 

sintaksis yang digunakan yaitu Len(*string/varname*)

### 11. LTrim
fungsi LTrim() digunakan untuk membuang spasi yang berada di awal teks

