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
1. **writeStream.write(chunk[, encoding][, callback])** menulis data. hasil `false` berarti data penuh.
2. **writeStream.end([chunk][, encoding][, callback])** mengakhiri penulisan, bisa sambil mengirim data terakhir.
3. **writeStream.cork()** menahan data di memori.
4. **writeStream.uncork()** mengeluarkan data yang ditahan.
5. **writeStream.destroy([error])** menghancurkan stream sehingga tidak bisa dipakai lagi.
6. **writeStream.setDefaultEncoding(encoding)** mengatur format teks bawaan.

### Acara WriteStream
1. **'close'** stream beserta sumber yang dipakainya sudah tutup.
2. **'drain'** disebabkan pada saat buffer penulisan telah kosong dan aman untuk melakukan penulisan kembali. Ini dapat digunakan untuk pengendalian aliran ketika write() mengembalikan nilai false.
3. **'error'** muncul pada saat terjadi kesalahan pada menulis data.
4. **'finish'** disebabkan setelah end() dipanggil dan seluruh data telah selesai diproses.
5. **'open'** digunakan untuk tujuan penulisan, misalnya pada (file descriptor) berhasil dibuka. khusus untuk `fs.WriteStream.`.
6. **'pipe'** disebabkan pada saat metode pipe() dipanggil pada sebuah ReadStream, yang menambahkan WriteStream ini sebagai tujuannya.
7. **'unpipe'** sambungan dari ReadStream dilepas lewat `unpipe()`
8. **'ready'** muncul pada saat stream siap untuk digunakan.

### Contoh
#### Menulis ke File
```
const fs = require('fs');
const path = require('path');

// Define the output file path
const outputFile = path.join(__dirname, 'writestream-example.txt');

// Create a WriteStream to write to the file
const writeStream = fs.createWriteStream(outputFile, {
  // Options
  flags: 'w',          // 'w' for write (overwrites existing file)
  encoding: 'utf8',    // Set the encoding for strings
  mode: 0o666,         // File mode (permissions)
  autoClose: true      // Automatically close the file descriptor when the stream ends
});

console.log('File WriteStream properties:');
console.log(`- Path: ${writeStream.path}`);
console.log(`- Pending: ${writeStream.pending}`);
console.log(`- High Water Mark: ${writeStream.writableHighWaterMark} bytes`);

// Handle stream events
writeStream.on('open', (fd) => {
  console.log(`File opened with descriptor: ${fd}`);
});

writeStream.on('ready', () => {
  console.log('WriteStream is ready');
  
  // Write data to the stream
  writeStream.write('Hello, this is the first line.\n');
  writeStream.write('This is the second line.\n');
  writeStream.write('And this is the third line.\n');
  
  // End the stream after writing all data
  writeStream.end('This is the final line.\n', () => {
    console.log('Finished writing to the file');
    console.log(`Total bytes written: ${writeStream.bytesWritten}`);
  });
});

// Handle drain event (when buffer is empty)
writeStream.on('drain', () => {
  console.log('Write buffer drained');
});

// Handle finish event (after end() and all data is flushed)
writeStream.on('finish', () => {
  console.log('All writes have been completed');
  
  // Read back the file contents to verify
  fs.readFile(outputFile, 'utf8', (err, data) => {
    if (err) {
      console.error(`Error reading file: ${err.message}`);
      return;
    }
    
    console.log('\nFile content:');
    console.log('-'.repeat(20));
    console.log(data);
    console.log('-'.repeat(20));
    
    // Clean up the sample file
    fs.unlink(outputFile, (err) => {
      if (err) {
        console.error(`Error removing file: ${err.message}`);
        return;
      }
      console.log('Sample file removed');
    });
  });
});

writeStream.on('close', () => {
  console.log('Stream closed');
});

writeStream.on('error', (err) => {
  console.error(`Error: ${err.message}`);
});
```

kode tersebut menunjukkan cara membuat WriteStream file dan menulis data ke dalamnya

#### Menangani Backpressure

```
const fs = require('fs');
const path = require('path');

// Define the output file path
const backpressureFile = path.join(__dirname, 'backpressure-example.txt');

// Create a WriteStream with a small highWaterMark to demonstrate backpressure
const writeStream = fs.createWriteStream(backpressureFile, {
  highWaterMark: 1024 // 1KB buffer (small to demonstrate backpressure)
});

// Counter for how many chunks we've written
let chunksWritten = 0;
let drainEvents = 0;

// Function to write data until backpressure occurs
function writeChunks() {
  console.log('Writing chunks...');
  
  // Create a large chunk of data
  const chunk = 'a'.repeat(256); // 256 bytes per chunk
  
  // Try to write many chunks
  let canContinue = true;
  
  while (canContinue && chunksWritten < 100) {
    // Attempt to write the chunk
    canContinue = writeStream.write(`Chunk ${chunksWritten}: ${chunk}\n`);
    chunksWritten++;
    
    if (chunksWritten % 10 === 0) {
      console.log(`Wrote ${chunksWritten} chunks so far`);
    }
    
    // If canContinue is false, we hit backpressure
    if (!canContinue) {
      console.log(`Backpressure hit after ${chunksWritten} chunks. Waiting for drain...`);
      
      // Wait for the drain event before continuing
      writeStream.once('drain', () => {
        drainEvents++;
        console.log(`Drain event #${drainEvents} occurred. Resuming writes...`);
        writeChunks(); // Continue writing
      });
    }
  }
  
  // If we've written all chunks, end the stream
  if (chunksWritten >= 100) {
    writeStream.end('\nAll chunks have been written.\n', () => {
      console.log('Ended the WriteStream after writing all chunks');
    });
  }
}

// Start writing chunks when the stream is ready
writeStream.on('ready', () => {
  console.log('WriteStream is ready with highWaterMark =',
    writeStream.writableHighWaterMark, 'bytes');
  
  // Start writing chunks
  writeChunks();
});

// Handle finish event
writeStream.on('finish', () => {
  console.log('\nWrite operation completed');
  console.log(`Total chunks written: ${chunksWritten}`);
  console.log(`Total drain events: ${drainEvents}`);
  console.log(`Total bytes written: ${writeStream.bytesWritten}`);
  
  // Clean up the sample file
  fs.unlink(backpressureFile, (err) => {
    if (err) {
      console.error(`Error removing file: ${err.message}`);
      return;
    }
    console.log('Sample file removed');
  });
});

// Handle errors
writeStream.on('error', (err) => {
  console.error(`Error: ${err.message}`);
});
```

pada kode tersebut  menunjukkan cara menangani backpressure saat menulis data dalam jumlah besar

## keamanan dan privasi
lokasi file yang digunakan harus dipastikan benar dan akses nya perlu dibatasi agar tidak disalah gunakan. jika terjadi kesalahan selama proses penulisan, evenet `error` dapat digunakan untuk mengetahui masalah tersebut.

## Ringkasan teknisi
WriteStream pada node js digunakan untuk 
