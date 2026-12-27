# Socket (dgram, net, tls)

# General
## Definisi
socket merupakan penghubung yang membuat dua program bisa saling bertukar data lewat jaringan. sifat nya ini dua arah (_duplex stream_), jadi data bisa diterima dan dikirim melalui koneksi yang sama. di dalam modul node.js berasal dari `net` dan dapat digunakan di sisi client maupun server.

socket juga berperan sebagai penghubung antara program atau server lainnya melalui koneksi TCP maupun IPC. di dalamnya terdapat beragam metode dan event yang bisa digunakan untuk mengatur jalannya koneksi, mulai dari membuat koneksi, bertukar data,  dan mengakhiri koneksi.

## Impor modul jaringan
```
// Import the net module
const net = require('net');

// Create a Socket
const socket = new net.Socket();
```

Kode ini menggunakan `require` untuk memuat modul `net`, modul bawaan Node. js yang menangani koneksi jaringan. Berikutnya, `new net.Socket()` membentuk objek Socket lalu menaruhnya ke dalam variabel `socket`. Socket itu belum terhubung ke tujuan mana pun sebelum perintah `socket. connect()` dijalankan.

# Attribute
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
4. **'drain'** ada pada saat buffer pengiriman sudah kosong.
5. **'end'** disebabkan saat ujung lain dari soket menandakan berakhirnya transmisi.
6. **'error'** disebabkan pada saat terjadi kesalahan. kemudian event `error` langsung menyusul.
7. **'lookup'** diperoleh setelah nama host berhasil diterjemahkan, namun sebelum tersambung. Di dalamnya ada informasi hasil pencarian tersebut.
8. **'ready'** disebabkan saat soket siap untuk digunakan.
9. **'timeout'** Terjadi ketika tidak ada kegiatan hingga waktu yang ditentukan berakhir. hal ini hanya pemberitahuan, jadi socket tidak akan ditutup dengan sendirinya.

## Membuat klien TCP
```
const net = require('net');

// Create a new socket
const client = new net.Socket();

// Connect to a server
client.connect(8080, '127.0.0.1', () => {
  console.log('Connected to server');
  
  // Send data to the server
  client.write('Hello, server! From client.');
});

// Handle data received from the server
client.on('data', (data) => {
  console.log(`Received from server: ${data.toString()}`);
  
  // Close the connection after receiving a response
  client.end();
});

// Handle connection closure
client.on('close', () => {
  console.log('Connection closed');
});

// Handle errors
client.on('error', (err) => {
  console.error(`Error: ${err.message}`);
});
```

pada kode tersebut, menunjukkan cara membuat klien TCP yang terhubung ke server. sesudah modul `net` dipanggil, socket dibuat lalu disambungkan ke port `8080` pada komputer dengan `client.connect()`. ketika sudah tersambung, pesan akan dikirim menggunakan `client.write()`. jawaban server ditampilkan melalui event data, lalu diakhiri dengan memakai `client. end()`.

## Batas waktu socket

```
const net = require('net');

// Create a server with timeouts
const server = net.createServer((socket) => {
  console.log('Client connected');
  
  // Set socket timeout to 10 seconds
  socket.setTimeout(10000);
  
  // Handle socket timeout
  socket.on('timeout', () => {
    console.log('Socket timeout - no activity for 10 seconds');
    socket.write('You have been inactive for too long. The connection will be closed.');
    socket.end();
  });
  
  // Handle data
  socket.on('data', (data) => {
    console.log(`Received: ${data.toString()}`);
    socket.write('Data received');
    
    // Each time we receive data, the timeout is reset
    console.log('Timeout timer reset');
  });
  
  // Handle socket closure
  socket.on('close', () => {
    console.log('Socket closed');
  });
  
  // Send welcome message
  socket.write('Welcome! This connection will timeout after 10 seconds of inactivity.\n');
});

// Start the server
const PORT = 8081;
server.listen(PORT, () => {
  console.log(`Timeout example server running on port ${PORT}`);
  
  // For testing: create a client that connects but doesn't send data
  const client = new net.Socket();
  client.connect(PORT, '127.0.0.1', () => {
    console.log('Test client connected');
    
    // We'll send a message after 5 seconds (before timeout)
    setTimeout(() => {
      client.write('Hello after 5 seconds');
    }, 5000);
    
    // We won't send anything else, so the connection should timeout
    // after another 10 seconds
  });
  
  client.on('data', (data) => {
    console.log(`Client received: ${data.toString()}`);
  });
  
  client.on('close', () => {
    console.log('Client disconnected');
  });
});
```

kode tersebut menunjukkan cara mengatur dan menangani batas waktu soket. di mana, Server tidak akan terus menanti klien yang tidak aktif dalam waktu lama. Waktu tunggunya ditetapkan selama 10 detik menggunakan `socket. setTimeout(10000). Klien mengirimkan pesan pada detik ke 5, sehingga penghitung waktu kembali dimulai dari awal. Berikutnya klien tidak mengirim apa pun, maka kira-kira 10 detik kemudian event *timeout* muncul, server mengirim pemberitahuan, lalu menutup koneksi.

## Opsi socket

```
const net = require('net');

// Create a socket with options
const socket = new net.Socket();

// Configure socket options
socket.setKeepAlive(true, 1000); // Enable keep-alive with 1 second initial delay
socket.setNoDelay(true); // Disable Nagle's algorithm (no buffering)

// Connect to a server
socket.connect({
  port: 80,
  host: 'example.com',
  family: 4, // IPv4
  localAddress: '0.0.0.0', // Local interface to bind to
  localPort: 8000 // Local port to bind to
}, () => {
  console.log('Connected with options');
  
  // Display socket information
  console.log(`Local address: ${socket.localAddress}:${socket.localPort}`);
  console.log(`Remote address: ${socket.remoteAddress}:${socket.remotePort}`);
  console.log(`Remote family: ${socket.remoteFamily}`);
  
  // Send a simple HTTP request
  socket.write('GET / HTTP/1.1\r\n');
  socket.write('Host: example.com\r\n');
  socket.write('Connection: close\r\n');
  socket.write('\r\n');
});

// Handle data
let responseData = '';
socket.on('data', (data) => {
  const chunk = data.toString();
  responseData += chunk;
  
  // Show first line of the response
  if (responseData.includes('\r\n') && !socket.firstLineShown) {
    const firstLine = responseData.split('\r\n')[0];
    console.log(`First line of response: ${firstLine}`);
    socket.firstLineShown = true;
  }
});

// Handle end of data
socket.on('end', () => {
  console.log('Response complete');
  console.log(`Total bytes received: ${socket.bytesRead}`);
  console.log(`Total bytes sent: ${socket.bytesWritten}`);
});

// Handle errors
socket.on('error', (err) => {
  console.error(`Socket error: ${err.message}`);
});
```

pada kode tersebut digunakan untuk menunjukkan cara mengkonfigurasi berbagai opsi soket. `socket.setKeepAlive()` digunakan untuk menjaga koneksi tetap aktif, sedangkan `socket.setNoDelay()`mengatur agar pengiriman data tidak menunggu proses penggabungan data terlebih dahulu. Berikutnya, `socket.connect()` menyambungkan socket ke server berdasarkan pengaturan port, host, dan alamat IP .Sesudah koneksi terbentuk, program menampilkan detail koneksi lalu mengirim permintaan HTTP lewat `socket.write()` .Balasan yang masuk kemudian diterima, disimpan, dan ditampilkan.

## Bekerja dengan Socket buffer

```
const net = require('net');

// Create server to demonstrate buffer handling
const server = net.createServer((socket) => {
  console.log('Client connected');
  
  // Make buffer small to demonstrate filling it faster
  socket.bufferSize = 1024; // Note: This doesn't actually limit the buffer size
  
  // Send a slow response to the client to demonstrate buffering
  socket.on('data', (data) => {
    console.log(`Received data: ${data.toString().trim()}`);
    console.log('Sending large response...');
    
    // Function to write data until buffer is full
    const writeUntilBufferFull = () => {
      // Generate some data to send
      const chunk = 'x'.repeat(1024);
      
      // Keep writing until the buffer is full (write returns false)
      let i = 0;
      while (i < 100) {
        const canContinue = socket.write(`Chunk ${i}: ${chunk}\n`);
        console.log(`Wrote chunk ${i}, buffer full? ${!canContinue}`);
        
        // If the buffer is full, wait for it to drain
        if (!canContinue) {
          console.log(`Buffer is full after ${i} writes. Current buffer size: ${socket.bufferSize} bytes`);
          // Stop writing and wait for the 'drain' event
          socket.once('drain', () => {
            console.log('Buffer drained, resuming writes');
            writeUntilBufferFull();
          });
          return;
        }
        i++;
      }
      
      // All chunks written
      console.log('All data sent');
      socket.end('\nTransmission complete');
    };
    
    // Start the writing process
    writeUntilBufferFull();
  });
  
  socket.on('end', () => {
    console.log('Client disconnected');
  });
  
  socket.on('error', (err) => {
    console.error(`Socket error: ${err.message}`);
  });
  
  socket.write('Send any message to receive a large response\n');
});

// Start the server
const PORT = 8082;
server.listen(PORT, () => {
  console.log(`Buffer demonstration server running on port ${PORT}`);
  
  // For demonstration, create a client that connects and sends a message
  const client = new net.Socket();
  
  client.connect(PORT, '127.0.0.1', () => {
    console.log('Test client connected');
    
    // Send a message after 1 second
    setTimeout(() => {
      client.write('Please send me a large response');
    }, 1000);
  });
  
  let receivedData = 0;
  client.on('data', (data) => {
    receivedData += data.length;
    console.log(`Client received ${data.length} bytes, total: ${receivedData}`);
  });
  
  client.on('end', () => {
    console.log(`Client disconnected after receiving ${receivedData} bytes`);
    process.exit(0);
  });
  
  client.on('error', (err) => {
    console.error(`Client error: ${err.message}`);
  });
});
```

kode ini digunakan untuk menunjukkan proses socket buffer saat server mengirim data berukuran besar ke klien.

## Komunikasi Soket IPC

```
const net = require('net');
const path = require('path');
const fs = require('fs');

// IPC path - depending on OS
const socketPath = process.platform === 'win32'
  ? path.join('\\\\?\\pipe', process.cwd(), 'ipc-demo.sock')
  : path.join(process.cwd(), 'ipc-demo.sock');

// Remove existing socket file if it exists (Unix only)
if (process.platform !== 'win32' && fs.existsSync(socketPath)) {
  fs.unlinkSync(socketPath);
}

// Create IPC server
const server = net.createServer((socket) => {
  console.log('Client connected to IPC socket');
  
  socket.on('data', (data) => {
    const message = data.toString().trim();
    console.log(`Server received: ${message}`);
    
    // Echo back
    socket.write(`Echo: ${message}`);
  });
  
  socket.on('end', () => {
    console.log('Client disconnected from IPC socket');
  });
  
  socket.write('Connected to IPC server\n');
});

// Handle server errors
server.on('error', (err) => {
  console.error(`IPC server error: ${err.message}`);
});

// Start IPC server
server.listen(socketPath, () => {
  console.log(`IPC server listening on ${socketPath}`);
  
  // Create client that connects to the IPC socket
  const client = new net.Socket();
  
  client.on('data', (data) => {
    console.log(`Client received: ${data.toString().trim()}`);
  });
  
  client.on('end', () => {
    console.log('Disconnected from IPC server');
  });
  
  client.on('error', (err) => {
    console.error(`IPC client error: ${err.message}`);
  });
  
  // Connect to the IPC server
  client.connect(socketPath, () => {
    console.log('Connected to IPC server');
    client.write('Hello via IPC socket');
    
    // Send multiple messages
    setTimeout(() => {
      client.write('Message 1');
    }, 1000);
    
    setTimeout(() => {
      client.write('Message 2');
      client.end(); // Close after sending the last message
    }, 2000);
  });
});

// Cleanup on exit
process.on('exit', () => {
  if (process.platform !== 'win32' && fs.existsSync(socketPath)) {
    fs.unlinkSync(socketPath);
  }
});

// Handle Ctrl+C
process.on('SIGINT', () => {
  console.log('Shutting down...');
  process.exit(0);
});
```

kode tersebut digunakan untuk melakukan komunikasi antarproses atau IPC menggunakan socket.

## Soket Setengah Tertutup

```
const net = require('net');

// Create server
const server = net.createServer((socket) => {
  console.log('Client connected');
  
  // Send initial message
  socket.write('Welcome to the half-close demonstration server\n');
  
  // Handle data from client
  socket.on('data', (data) => {
    console.log(`Server received: ${data.toString().trim()}`);
  });
  
  // Handle socket end (client ended their write stream)
  socket.on('end', () => {
    console.log('Client ended their write stream (half-closed)');
    
    // We can still write to the client after they've ended their write stream
    socket.write('You have ended your side of the connection, but I can still talk to you.');
    
    // Close our side after a delay
    setTimeout(() => {
      console.log('Server now closing its write stream');
      socket.end('Goodbye! Closing my side of the connection now.');
    }, 8080);
  });
  
  // Handle complete socket closure
  socket.on('close', (hadError) => {
    console.log(`Socket fully closed. Had error: ${hadError}`);
  });
  
  socket.on('error', (err) => {
    console.error(`Socket error: ${err.message}`);
  });
});

// Start server
const PORT = 8083;
server.listen(PORT, () => {
  console.log(`Half-close demonstration server running on port ${PORT}`);
  
  // Create a client for demonstration
  const client = new net.Socket();
  
  client.connect(PORT, '127.0.0.1', () => {
    console.log('Client connected');
    
    // Send some data
    client.write('Hello from client');
    
    // After a delay, end the client write stream (half-close)
    setTimeout(() => {
      console.log('Client ending its write stream (half-closing)');
      client.end();
      
      // We can't write anymore, but we can still receive data
      console.log('Client waiting to receive more data...');
    }, 2000);
  });
  
  // Handle data from server
  client.on('data', (data) => {
    console.log(`Client received: ${data.toString().trim()}`);
  });
  
  // Handle server closing its write stream
  client.on('end', () => {
    console.log('Server ended its write stream, connection fully closed');
  });
  
  // Handle complete connection closure
  client.on('close', (hadError) => {
    console.log(`Client connection fully closed. Had error: ${hadError}`);
  });
  
  client.on('error', (err) => {
    console.error(`Client error: ${err.message}`);
  });
});
```

kode tersebut digunakan untuk menunjukkan Keadaan saat satu sisi koneksi socket tak lagi mengirimkan data, namun tetap dapat menerima kiriman dari sisi lainnya.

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


