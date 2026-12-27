# WriteStream (fs,stream)
## General

### Defini
WriteStream merupakan aliran data yang digunakan untuk menulis data ke suatu tujuan. nodejs menyediakan beberapa jenis Writestream sesuai kebutuhan, seperti `fs.WriteStream` untuk menulis ke file dan `process.stdout` untuk menampilkan output di terminal.

WriteStream mengikuti aturan dasar `stream.writable`. karena itu, tersedia berbagai method dan event untuk menulis data secara asinkron yang dimana program tetap bisa mengerjakan hal lain selagi penulisan berlangsung. Writestream juga mendukung penanganan backpressure, yaitu kondisi ketika data masuk lebih cepat daripada kemampuan tujuan untuk menuliskannya.

### Jenis WriteStrearm
1. `fs.WriteStream` Untuk menulis ke file
2. `process.stdoutdan process.stderr` Untuk menulis ke output standar dan kesalahan
3. `net.Socket` Untuk menulis ke koneksi jaringan
4. `http.ServerResponse` Untuk menulis respons HTTP

## Atribute

### Properti WriteStream
1. **writeStream.bytesWritten** Jumlah byte yang telah ditulis sejauh ini
2. **writeStream.path** Jalur file tempat WriteStream ini menulis data khusus untuk fs.WriteStream.
3. **writeStream.pending** bernilai `true` jika tujuan belum selesai dibuka.
4. **writeStream.writableHighWaterMark** menunjukkan nilai `highWaterMark` yaitu batas ukuran buffer.
5. **writeStream.writableLength** jumlah byte yang masih antre untuk ditulis.
6. **writeStream.writableEnded** Bernilai true setelah metode end() dipanggil.
7. **writeStream.writableFinished** bernilai true setelah event `'finis'` muncul.
8. **writeStream.writableObjectMode** Menunjukkan apakah WriteStream berada dalam mode objek
9. **writeStream.destroyed** Menunjukkan apakah stream telah dihancurkan

### Metode WriteStream
1. 
