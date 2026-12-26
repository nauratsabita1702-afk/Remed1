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
2. **socket.connect(path[, connectListener])** menyambungkan socket

