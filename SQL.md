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
fungsi LTrim() untuk membuang spasi yang berada di awal teks. fungsi LTrim ini berguna ketika ada data yang tidak sengaja diawali spasi. parameter yang digunakan yaitu *string*. *string* ini sifat nya wajib untuk diiisi karena akan berisi teks yang akan dihilangkan spasi di bagian depannya.

sintaksis yang digunakan yaitu LTrim(*string*)

### 12. Mid
fungsi Mid() untuk mengambil beberapa karakter dari sebuah teks, karakter tersebut bisa diambil dari posisi mana saja. parameter yang digunakan yaitu *string*, *start*, *length*. *string* ini wajib, karena berisi teks yang akan diambil sebagian. *start* ini wajib, yaitu mulai mengambil. *length* ini tidak wajib,  karena merupakan jumlah karakter yang akan diambil kalo diabaikan,fungsi ini akan mengambil semua karakter mulai dari posisi awal.

sintaksis yang digunakan yaitu Mid(*string, start, length*)

### 13. Replace
fungsi Replace() ini untuk mengganti bagian dari sebuah teks dengan teks lain, sebanyak jumlah yang ditentukan. fungsi ini digunakan ketika ingin mengubah isi data pada kolom teks. parameter yang digunakan yaitu *string1*, *find*, *replacement*, *start*, *count*, *compare*. *string1* ini wajib, karena merupakan teks asli. *find* wajib, karena merupakan bagian teks yang mau dicari. *replacemenet* ini wajib, karena merupakan teks pengganti yang akan menggantikan bagian yang dicari di dalam teks asli. *start* ini tidak wajib, karena merupakan posisi awal untuk memulai pencarian kalau tidak diisi pencarian akan dimulai dari karakter pertama. *count* tidak wajib, karena untuk menentukan berapa kali teks nya akan diganti kalau tidak diisi, semua teks yang dicari akan diganti teks baru. *compare* tidak wajib, karena merupakan jenis perbandingan pada teks.

sintaksis yang digunakan yaitu Replace(*string1, find, replacement, start, count, compare*)

### 14. Right
fungsi Right() ini digunakan untuk mengambil sejumlah karakter dari sebuah teks, karakter yang diambil bisa dimulai dari kanan. parameter yang digunakan yaitu *string*, *number_of_chars*. *string* wajib, karena berupa teks yang bagiannya mau diambil. *number_of_chars* wajib, karena merupakan banyak nya karakter yang mau diambil jika angka nya lebih besaar dari jumlah karakter di teks, seluruh isi teks akan ditampilkan.

sintaksis yang digunakan yaitu Right(*string, number_of_chars*)

### 15. RTrim
fungsi RTrim() digunakan untuk menghapus spasi dibagian akhir sebuah teks, spasi tersebut berada di sisi kanan. parameter yang digunakan yaitu *string*, *string* ini wajib, karena berisi teks yang akan dihapus spasi dibagian akhirnya.

sintaksis yang digunakan yaitu RTrim(*string*)

### 16. Space
fungsi space() digunakan untuk menghasilkan teks yang berisi karakter spasi sebanyak angka yang ditentukan. parameter yang digunakan yaitu *number*, *number* wajib, karena merupakan jumlah spasi yang ingin dihasilkan.

sintaksis yang digunakan yaitu Space(*number*)

### 17. Split


