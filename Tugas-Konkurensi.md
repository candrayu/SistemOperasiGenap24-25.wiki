# Konkurensi dalam Sistem Operasi

## A. Konkurensi dalam Sistem Operasi
### 1. Pengertian Konkurensi
Konkurensi dalam sistem operasi adalah kemampuan menjalankan beberapa proses secara bersamaan (*concurrent*) dalam satu sistem komputer. Konkurensi memungkinkan CPU untuk menangani banyak tugas dalam waktu bersamaan dengan membagi sumber daya secara efisien.

### 2. Contoh Konkurensi
- **Multitasking**: Pengguna dapat menjalankan beberapa aplikasi seperti browser, musik, dan dokumen secara bersamaan.
- **Multithreading**: Sebuah aplikasi dapat memiliki beberapa thread yang bekerja bersamaan, seperti browser yang memuat beberapa tab sekaligus.
- **Time-sharing system**: CPU membagi waktu eksekusi untuk setiap proses menggunakan teknik *time slicing*.

---

## B. Race Condition dalam Sistem Operasi
### 1. Pengertian Race Condition
Race condition terjadi ketika beberapa proses atau thread mengakses dan memodifikasi *shared resource* secara bersamaan tanpa mekanisme sinkronisasi yang tepat, sehingga menyebabkan hasil akhir yang tidak diharapkan.

### 2. Contoh Race Condition
- **Transaksi Bank**: Jika dua orang menarik uang dari rekening yang sama secara bersamaan tanpa sinkronisasi, saldo bisa salah diperbarui.
- **Pencetakan Dokumen**: Jika dua program mencoba mencetak dokumen ke printer dalam waktu yang sama, hasil cetakan bisa bercampur atau salah.

### 3. Cara Mengatasi Race Condition
- Menggunakan **Mutex (Mutual Exclusion)**
- Menggunakan **Semaphore**
- Menggunakan **Monitor** dalam bahasa pemrograman

---

## C. Semaphore dalam Sistem Operasi
### 1. Pengertian Semaphore
Semaphore adalah mekanisme sinkronisasi yang digunakan untuk mengatur akses ke sumber daya bersama agar menghindari *race condition*. Semaphore adalah variabel integer yang dikontrol dengan dua operasi utama:
- **wait()** atau **P()**: Menurunkan nilai semaphore dan mungkin memblokir proses.
- **signal()** atau **V()**: Meningkatkan nilai semaphore dan membebaskan proses yang sedang menunggu.

### 2. Jenis Semaphore
- **Counting Semaphore**: Digunakan untuk mengelola sumber daya dalam jumlah banyak.
- **Binary Semaphore (Mutex)**: Hanya memiliki dua nilai (0 dan 1), digunakan untuk *mutual exclusion*.

### 3. Contoh Semaphore dalam Kehidupan Nyata
- **Lampu lalu lintas**: Hanya satu arah jalan yang bisa berjalan pada waktu tertentu.
- **Ruang baca perpustakaan**: Jika kapasitas penuh, pengguna lain harus menunggu sebelum masuk.

### 4. Implementasi Semaphore dalam Kode (Pseudocode)
```c
semaphore S = 1;

void process() {
    wait(S); // Masuk ke critical section
    // Critical section (akses sumber daya bersama)
    signal(S); // Keluar dari critical section
}
```

---

## D. Mutual Exclusion dalam Sistem Operasi
### 1. Pengertian Mutual Exclusion (Mutex)
Mutual exclusion adalah teknik yang memastikan bahwa hanya satu proses atau thread yang dapat mengakses *shared resource* dalam satu waktu untuk menghindari *race condition*.

### 2. Contoh Mutual Exclusion
- **Database Management**: Jika satu user sedang mengedit data dalam database, user lain tidak dapat mengedit data yang sama secara bersamaan.
- **File Access**: Jika satu program membuka file dalam mode tulis, program lain tidak bisa mengaksesnya sampai program pertama selesai.

### 3. Cara Menerapkan Mutual Exclusion
- Menggunakan **Mutex (Binary Semaphore)**
- Menggunakan **Locking Mechanism**
- Menggunakan **Monitor atau Critical Section dalam bahasa pemrograman**

### 4. Implementasi Mutex dalam Kode (Pseudocode)
```c
mutex lock;

void process() {
    lock(mutex);
    // Critical section
    unlock(mutex);
}
```

---

## Kesimpulan
1. **Konkurensi** memungkinkan beberapa proses berjalan bersamaan dalam satu sistem.
2. **Race condition** adalah masalah yang terjadi saat banyak proses mengakses sumber daya bersama tanpa sinkronisasi.
3. **Semaphore** digunakan untuk mengatur akses ke sumber daya bersama dan mencegah *race condition*.
4. **Mutual exclusion (Mutex)** memastikan hanya satu proses yang bisa mengakses *critical section* pada satu waktu.

