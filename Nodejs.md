# Socket (dgram, net, tls)
## Definisi
socket merupakan penghubung yang membuat dua program bisa saling bertukar data lewat jaringan. sifat nya ini dua arah (_duplex stream_), jadi data bisa diterima dan dikirim melalui koneksi yang sama. di dalam modul node.js berasal dari `net` dan dapat digunakan di sisi client maupun server.

socket juga berperan sebagai penghubung antara program atau server lainnya melalui koneksi TCP maupun ICP. di dalamnya terdapat beragam metode dan event yang bisa digunakan untuk mengatur jalannya koneksi, mulai dari membuat koneksi, bertukar data,  dan mengakhiri koneksi.

## Impor modul jaringan
```
// Import the net module
const net = require('net');

// Create a Socket
const socket = new net.Socket();
```

Kode ini menggunakan `require` untuk memuat modul `net`, modul bawaan Node. js yang menangani koneksi jaringan. Berikutnya, `new net.Socket()` membentuk objek Socket lalu menaruhnya ke dalam variabel `socket`. Socket itu belum terhubung ke tujuan mana pun sebelum perintah `socket. connect()` dijalankan.

## Properti socket
1. **socket.bufferSize** jumlah byte yang masih berada di buffer dan belum terkirim.
2. **socket.bytesRead** jumlah byte yang diterima socket.
3. **socket.bytesWritten** jumlah byte yang sudah dikirim socket.
4. **socket.connecting** Nilai boolean yang menunjukkan apakah soket sedang dalam proses menghubungkan.
5. **socket.destroyed** Nilai boolean yang menunjukkan apakah soket telah dihancurkan.
6. **socket.localAddress** alamat IP dari socket.
7. **socket.localPort** port lokal dari socket.
8. **socket.remoteAddress** Alamat IP jarak jauh dari socket.
9. **socket.remoteFamily** jenis IP dari soket jarak jauh
10. **socket.remotePort** nomor port di pihak sebrang.

## Metode socket
1. **socket.connect(options[, connectListener])** menyambungkan socket ke alamat dan port tujuan. pengaturannya ditulis dalam `options` dan mencakup `port`, `host`, `localAddress`, `localPort`, dan lainnya.
2. **socket.connect(path[, connectListener])** menyambungkan socket lewat jalur IPC
3. **socket.connect(port[, host][, connectListener])** menghubungkan socket dengan langsung menuliskan port dan host tujuan.
4. **socket.destroy([error])** menghancurkan socket. jika `error` diisi, error tersebut akan muncu di event `'error'`
5. **socket.end([data][, encoding][, callback])** Mengirim data dan menutup socket, yang menandakan tidak ada lagi data yang akan dikirim.
6. **socket.pause()** menghentikan pembacaan data dan data yang masuk di tampung dulu di buffer.
7. **socket.resume()** melanjutkan lagi pembacaan data setelah di `pause()`.
8. **socket.setEncoding([encoding])** Mengatur socket untuk mengodekan data menggunakan encoding yang ditentukan, jika tidak diatur data akan berbentuk buffer.
9. **socket.setKeepAlive([enable][, initialDelay])** Mengaktifkan atau mematikan `keep-alive` dengan `initialDelay` dalam satuan milidetik.
10. **socket.setNoDelay([noDelay])** mengatur algoritma nagle, jika `true`, data langsung dikirim tanpa dikumpulkan dulu.
11. **socket.setTimeout(timeout[, callback])** memberikan batas waktu. jika tidak ada aktivitas selama itu, event `time out` akan muncul.
12. **socket.write(data[, encoding][, callback])** mengirim data. Nilainya `true` apabila data segera dikirim, sedangkan `false` jika data masih disimpan sementara dalam buffer.

## Peristiwa socket
1. **'close'** Terjadi ketika socket telah ditutup sepenuhnya, Argumen `hadError` menunjukkan apakah penutupannya disebabkan error.
2. **'connect'** muncul saat koneksi soket berhasil dibuat.
3. **'data'** muncul saat ada data yang diterima. data nya bisa berupa `buffer` atau `string`.
4. 
