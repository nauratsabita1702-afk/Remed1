---
date: 2026-12-28
title: WriteStream (fs,stream)
group: Node.js
sorts: 24
terms: programming
owner: Naura Tsabita
description: Dokumentasi penjelasan mengenai Node.js bagian WriteStream (fs,stream)
---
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

pada kode tersebut  menunjukkan cara menangani backpressure saat menulis data dalam jumlah besar.

### Menggunakan cork() dan uncork()

```
const fs = require('fs');
const path = require('path');

// Define the output file paths
const uncorkedFile = path.join(__dirname, 'uncorked-example.txt');
const corkedFile = path.join(__dirname, 'corked-example.txt');

// Function to run the demonstration
function demonstrateCorkUncork() {
  console.log('Demonstrating cork() and uncork() methods');
  
  // 1. Write without corking
  const uncorkedStream = fs.createWriteStream(uncorkedFile);
  
  uncorkedStream.on('finish', () => {
    console.log(`Uncorked stream finished. Bytes written: ${uncorkedStream.bytesWritten}`);
    
    // 2. Now write with corking
    const corkedStream = fs.createWriteStream(corkedFile);
    
    corkedStream.on('finish', () => {
      console.log(`Corked stream finished. Bytes written: ${corkedStream.bytesWritten}`);
      
      // Compare files
      fs.readFile(uncorkedFile, 'utf8', (err, uncorkedData) => {
        if (err) {
          console.error(`Error reading uncorked file: ${err.message}`);
          return;
        }
        
        fs.readFile(corkedFile, 'utf8', (err, corkedData) => {
          if (err) {
            console.error(`Error reading corked file: ${err.message}`);
            return;
          }
          
          console.log('\nFile comparison:');
          console.log(`- Uncorked file size: ${uncorkedData.length} bytes`);
          console.log(`- Corked file size: ${corkedData.length} bytes`);
          console.log(`- Content identical: ${uncorkedData === corkedData}`);
          
          // Clean up sample files
          fs.unlinkSync(uncorkedFile);
          fs.unlinkSync(corkedFile);
          console.log('Sample files removed');
        });
      });
    });
    
    // Start cork operation
    console.log('Writing with cork()...');
    corkedStream.cork();
    
    // Write multiple chunks of data
    for (let i = 0; i < 1000; i++) {
      corkedStream.write(`Line ${i}: This data is being corked.\n`);
    }
    
    // Uncork to flush the buffer - in real applications, you might cork/uncork
    // multiple times to batch writes together
    corkedStream.uncork();
    
    // End the stream
    corkedStream.end();
  });
  
  // Write without corking
  console.log('Writing without cork()...');
  for (let i = 0; i < 1000; i++) {
    uncorkedStream.write(`Line ${i}: This data is not being corked.\n`);
  }
  
  // End the stream
  uncorkedStream.end();
}

// Run the demonstration
demonstrateCorkUncork();
```

pada kode tersebut, menunjukkan cara menggunakan cork()dan uncork()untuk melakukan penulisan batch secara bersamaan.

### Menulis ke Output Standar

```
// process.stdout is a WriteStream

// Basic writing to stdout
process.stdout.write('Hello, ');
process.stdout.write('world!\n');

// Check if stdout supports color (most terminals do)
const supportsColor = process.stdout.hasColors && process.stdout.hasColors();

// Simple formatting if color is supported
if (supportsColor) {
  // ANSI escape codes for colors
  const colors = {
    red: '\x1b[31m',
    green: '\x1b[32m',
    yellow: '\x1b[33m',
    blue: '\x1b[34m',
    reset: '\x1b[0m'
  };
  
  process.stdout.write(`${colors.red}This text is red.\n${colors.reset}`);
  process.stdout.write(`${colors.green}This text is green.\n${colors.reset}`);
  process.stdout.write(`${colors.blue}This text is blue.\n${colors.reset}`);
} else {
  process.stdout.write('Your terminal does not support colors.\n');
}

// Writing tabular data
const table = [
  ['Name', 'Age', 'Country'],
  ['John', '28', 'USA'],
  ['Maria', '32', 'Spain'],
  ['Yuki', '24', 'Japan']
];

process.stdout.write('\nTable Example:\n');
table.forEach(row => {
  process.stdout.write(`${row[0].padEnd(10)}${row[1].padEnd(5)}${row[2]}\n`);
});

// Progress bar example
process.stdout.write('\nProgress Bar Example:\n');

function showProgress(percent) {
  const width = 40;
  const completed = Math.floor(width * (percent / 100));
  const remaining = width - completed;
  
  // Create the progress bar
  const bar = '[' + '#'.repeat(completed) + ' '.repeat(remaining) + ']';
  
  // Use \r to return to the beginning of the line
  process.stdout.write(`\r${bar} ${percent}%`);
  
  // When complete, add a newline
  if (percent === 100) {
    process.stdout.write('\nComplete!\n');
  }
}

// Simulate progress
let progress = 0;
const progressInterval = setInterval(() => {
  progress += 10;
  showProgress(progress);
  
  if (progress >= 100) {
    clearInterval(progressInterval);
  }
}, 300);

// Note: The progress bar example is more effective in a terminal
// than in the W3Schools TryIt editor
```

pada kode tersebut, menunjukkan cara menggunakan process.stdoutWriteStream

### HTTP WriteStream

```
const http = require('http');

// Create an HTTP server
const server = http.createServer((req, res) => {
  // res is an http.ServerResponse, which is a WriteStream
  console.log(`Received ${req.method} request to ${req.url}`);
  
  // Set response headers
  res.setHeader('Content-Type', 'text/html');
  
  // Check if the client requested a streaming response
  if (req.url === '/stream') {
    // Demonstrate streaming a large response
    streamLargeResponse(res);
  } else {
    // Default handler - show links to examples
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end(`
      <!DOCTYPE html>
      <html>
      <head><title>HTTP WriteStream Example</title></head>
      <body>
        <h1>HTTP WriteStream Examples</h1>
        <ul>
          <li><a href="/stream">Stream a large response</a></li>
        </ul>
      </body>
      </html>
    `);
  }
});

// Function to stream a large response piece by piece
function streamLargeResponse(res) {
  // Set appropriate headers
  res.writeHead(200, {
    'Content-Type': 'text/html',
    'Transfer-Encoding': 'chunked'  // Enable chunked transfer encoding
  });
  
  // Write the HTML header
  res.write(`
    <!DOCTYPE html>
    <html>
    <head>
      <title>Streaming Response Example</title>
      <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .chunk { padding: 10px; margin: 5px; background-color: #f0f0f0; }
      </style>
    </head>
    <body>
      <h1>Streaming Response Example</h1>
      <p>This response is being streamed in chunks with delays between them.</p>
      <div id="chunks">
  `);
  
  // Number of chunks to send
  const totalChunks = 10;
  let sentChunks = 0;
  
  // Function to send a chunk
  function sendChunk() {
    sentChunks++;
    
    const now = new Date().toISOString();
    const chunk = `
      <div class="chunk">
        <h3>Chunk ${sentChunks} of ${totalChunks}</h3>
        <p>Sent at: ${now}</p>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam vehicula magna eros,
        eget gravida dolor fermentum non.</p>
      </div>
    `;
    
    // Write the chunk to the response
    res.write(chunk);
    
    // If we've sent all chunks, end the response
    if (sentChunks >= totalChunks) {
      // Write HTML footer
      res.end(`
        </div>
        <p>All chunks have been sent.</p>
      </body>
      </html>
      `);
      console.log('Finished streaming response');
    } else {
      // Otherwise, schedule the next chunk
      setTimeout(sendChunk, 500); // Send a chunk every 500ms
    }
  }
  
  // Start sending chunks
  console.log('Starting to stream response');
  sendChunk();
}

// Start the server
const PORT = 8080;
server.listen(PORT, () => {
  console.log(`HTTP WriteStream example server running at http://localhost:${PORT}`);
});

// Note: To see this in action, you need to run the server and open the browser at
// http://localhost:8080
```
pada kode tersebut, menunjukkan cara menggunakan WriteStream untuk menangani data respons HTTP.

## keamanan dan privasi
lokasi file yang digunakan harus dipastikan benar dan akses nya perlu dibatasi agar tidak disalah gunakan. jika terjadi kesalahan selama proses penulisan, evenet `error` dapat digunakan untuk mengetahui masalah tersebut.

## Ringkasan teknisi
WriteStream pada node js digunakan untuk menulis data ke dalam file secara bertahap. proses ini memiliki beberapa method seperti `write()` memasukkan data dan `end()` untuk mengakhiri penulisan. selain itu, terdapat event `finish` yang menandakan proses penulisan selesai dan `error` untuk menangani kesalahan yang terjadi.

## kompabilitas
dapat digunakan pada Node.js melalui modul `fs`. fitur ini bisa dijalankan diberbagai sistem operasi, seperti windows, linux, dan macOS. Namun, WriteStream tidak dapat digunakan langsung di browser.

## Refrensi
- W3Schools. (n.d.). *Node.js WriteStream reference*. https://www.w3schools.com/nodejs/ref_writestream.asp
