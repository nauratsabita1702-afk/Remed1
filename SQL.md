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
fungsi format() digunakan untuk menampilkan suatu nilai sesuai dengan format yang ditentukan. parameter yang digunakan yaitu *Value* dan *format*. *value* ini bersifat wajib, yaitu nilai yang mau diubah tampilannya. *format* ini bersifat tidak wajib, yaitu bentuk 


