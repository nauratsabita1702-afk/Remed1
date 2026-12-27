# ReadStream (fs, stream)

# General
## Definisi
ReadStreams merupakan aliran data yang digunakan untuk membaca isi dari suatu sumber. Isinya dapat dibaca secara bertahap, tanpa perlu memuat semuanya sekaligus.node.js menyediakan beragam ReadStream untuk keperluan berbeda, seperti `fs.ReadStream` guna membaca berkas dan `process.stdin` untuk membaca input dari keyboard atau terminal. ReadStreams menggunakan interface `stream.Readable`, yang memungkinkan data dibaca sedikit demi sedikit tanpa perlu menunggu semuanya terkumpul. ReadStream juga bisa mengatur proses pembacaan data agar tidak terlalu cepat, dan menyediakan dua mode, yaitu _flowing_ (data dibaca secara langsung) dan _paused_ (pembacaan data dijeda).

## Tipe ReadStream umum
- **fs.ReadStream** Untuk membaca dari file
- **process.stdin** Untuk membaca dari input standar
- **net.Socket** Untuk membaca dari koneksi jaringan
- **http.IncomingMessage** Untuk membaca isi permintaan HTTP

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


