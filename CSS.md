# CSS
# CSS Grid

# Grid Intro
## General
### Definisi 
CSS Grid digunakan untuk menyusun elemen halaman web berdasarkan baris dan kolom.penggunaan nya membuat tata letaak lebih rapih dan memudahkan pengaturan elemen tanpa perlu menggunakan `float`.

CSS Grid juga dapat digunakan untuk membuat tampilan web yang responsif. susunan elemen juga bisa diatur sesuai kebutuhan dengan memanfaatkan grid lines dan grid areas.

### Fungsi CSS Grid
1. Tata letak grid bekerja dengan baris dan kolom secara bersamaan.
2. membantu menciptakan tata letak halaman yang terstruktur dan responsif.
3. dapat menentukan posisi elemen melalui garis dan area grid.

### Komponen Grid CSS
- **Kontainer grid** elemen induk yang menjadi tempat untuk mengatur susunan grid. elemen ini menggunakan properti `display` dengan nilai `grid` atau `inline-grid`.
- **Satu atau lebih Item Grid** elemen anak yang berada langsung di dalam kontainer grid. elemen tersebut akan otomatis menjadi bagian dari grid.

### Attribute
#### Properti CSS grid
1. **align-content** digunakan untuk mengatur letak baris dan jarak anatarbaris dalam Grid atau Flexbox. pada Flexbox, arah pengaturannya mengikuti sumbu silang (_cross axis_), yaitu arah yang berlawanan dengan sumbu utama (_main axis_). jika ` flex-direction` bernilai `row`, sumbu utama bergerak ke samping, sedangkan sumbu silang bergerak dari atas ke bawah. untuk mengatur posisi item pada sumbu utama gunakan`justify-content`.
2. **align-items** 

