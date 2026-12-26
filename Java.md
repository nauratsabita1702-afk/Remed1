# Java Threads
## Definisi
Thread memungkinkan program bekerja lebih efisien dengan melakukan banyak hal secara bersamaan, sehingga tugas-tugas yang rumit bisa dijalankan tanapa menggangu program utama. nah, thread ini merupakan unit eksekusi dalam sebuah proses, jika menggunakan thread beberapa tugas bisa dijalankan secara bersamaan, seperti pemrosesan latar belakang, permintaan jaringan, dan operasi file.

## Membuat Thread 
terdapat dua cara yang bisa digunakan untuk membuat thread.

- cara pertama, dapat dilakukan dengan memakai `extends thread`pada class yang dibuat agar class tersebut bisa menggunakan fungsi yang sudah tersedia di dalam `thread`. kemudian, mengisi `run()` dengan perintah yang dijalankan.

### Perluas sintaks

```
public class Main extends Thread {
  public void run() {
    System.out.println("This code is running in a thread");
  } 
}
```

jadi pada kode tersebut, menunjukkan cara membuat thread dengan menggunakan `extends thread`. nah jadi pada class `main` ini dibuat dengan mengambil class `thread` agar bisa menjalankan tugas menggunakan thread.

pada bagian `public void run()` merupakan method yang isi nya merupakan perintah untuk dijalankan oleh thread. lalu didalamnya terdapat `System.out.println` yang digunakan untuk menampilkan tulisan `This code is running in a thread` yang fungsi nya sebagai output ketika thread dijalankan.

- cara kedua,  thread dibuat dengan mengimplementasikan interface `Runnable`. interface ini fungsi nya untuk membat tugas yang nanti nya akan dijalankan oleh thread melalui method `Run()`.

### Implementasikan Sintaks

```
public class Main implements Runnable {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

jadi pada kode ini, class `main` menggunakan `implements Runnable` untuk menerapakn interface `Runnable`. dengan penggunaan interface, class dapat menentukan tugas yang nantinya dijalankan oleh thread. lalu `System.out.println` berfungsi untuk menampilkan tulisan `"This code is running in a thread"` sebagai output.

## Menjalankan thread
- kalau class dibuat dengan mewarisi class `Thread` dapat dijalankkan dengan membuat _Istance_ dari class tersebut. nah, method `start()`dipanggil untuk memulai thread.

```
public class Main extends Thread {
  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

di kode ini, `Main thread = new Main()` digunakan untuk membuat istance baru dari class `main`. lalu pada `thread.start()` akan mulai menjalankan, sehinnga perintah di dalam `run()` ikut dikerjakan. lalu, program akan tetap menjalankan perintah untuk menampilkan tulisan `"This code is outside of the thread"`

- ketika class menggunakan interface `Runnable`, objek dari class tersebut perlu dimasukkan terlebih dahulu ke dalam konstruktor `thread`. lalu, digunakan lah method `start()` untuk mulai menjalankan tugas yang sudah ditentukkan.

```
public class Main implements Runnable {
  public static void main(String[] args) {
    Main obj = new Main();
    Thread thread = new Thread(obj);
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```


pada kode tersebut dibagian `Main obj = new Main()` membuat objek baru bernama `obj` dari class `main`. nah, abis itu objek tersebut ditempatkan dalam `thread` dengan menggunakan `new Thread(obj)`. kemudian, `thread.start()` digunakan untuk memulai thread agar tugas didalam nya dapat dijalankan. lalu, baru lah digunakan perintah `System.out.println` untuk menampilkan tulisan `This code is outside of the thread`.

## Masalah Konkurensi
thread berjalan bersamaan dengan bagian program yang lain, jadi tidak dapat dipastikan kode mana yang dapat dikerjakan terlebih dahulu. kalau thread dan program utama sama-sama membaca dan mengubah variabel yang sama, nilai nya jadi susah di tebak. nah, inilah yang disebut masalah konkurensi

- Contoh nilai variabel **amount** tidak dapat dipastikan
  
```
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println(amount);
    amount++;
    System.out.println(amount);
  } } }

  public void run() {
    amount++;
```

pada kkode tersebut, perintah `run()` dan `main` sama-sama menambah `amount`. hasil angka yang ditampilkan tergantung siapa yang lebih dulu dijalankan, bisa saja thread sudah menambah  nilai nya atau belum saat program utama mencetaknya.

untuk menghindari masalah tersebut, batasi jumlah atribut yang digunakan bersama oleh beberapa thread. Jika penggunaan bersama tidak dapat dihindari, periksa status thread memakai `isAlive()`, lalu gunakan atribut yang dapat diubah setelah thread tersebut berhenti.

- Contoh igunakan isAlive()untuk mencegah masalah konkurensi

```
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    // Wait for the thread to finish
    while(thread.isAlive()) {
      System.out.println("Waiting...");
    } } } }
    // Update amount and print its value
    System.out.println("Main: " + amount);
    amount++;
    System.out.println("Main: " + amount);
  
  public void run() {
    amount++;
  ```

pada kode tersebut, program akan terus mencetak "Waiting... " selama thread belum berhenti. Setelah thread selesai, nilai `amount` menjadi 1, kemudian program utama menampilkan nilai itu dan menaikkannya menjadi 2. lalu, hasil akhirnya sudah pasti.

## contoh

### contoh 1

```
public class Belajar extends Thread {
  public void run() {
    System.out.println("Belajar Java dimulai");
  }
}
```

### contoh 2

```
public class Membaca implements Runnable {
  public void run() {
    System.out.println("Buka buku halaman pertama");
  }
}
```

### contoh 3

```
public class Menulis extends Thread {
  public static void main(String[] args) {
    Menulis tugas = new Menulis();
    tugas.start();
    System.out.println("Siapkan kertas");
  }
  public void run() {
    System.out.println("Tulis judul tugas");
  }
}
```

### contoh 4

```
public class Menggambar implements Runnable {
  public static void main(String[] args) {
    Menggambar gambar = new Menggambar();
    Thread thread = new Thread(gambar);
    thread.start();
    System.out.println("Ambil pensil warna");
  }
  public void run() {
    System.out.println("Gambar pemandangan");
  }
}
```

### contoh 5

```
public class Stok extends Thread {
  public static int barang = 0;

  public static void main(String[] args) {
    Stok gudang = new Stok();
    gudang.start();
    // Tunggu sampai thread selesai
    while (gudang.isAlive()) {
      System.out.println("Tunggu...");
    }
    System.out.println("Stok awal: " + barang);
    barang++;
    System.out.println("Stok akhir: " + barang);
  }
  public void run() {
    barang++;
  }
}
```
