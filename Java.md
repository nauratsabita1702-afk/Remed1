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

- ketika class menggunakan interface `Runnable`, objek dari

