**Tujuan Praktikum:**
1. Memahami konsep queue
2. Mengimplementasikan queue dengan representasi pointer (linked list dengan `head` dan `tail`)

## 8.1 Pengertian Queue

Queue (dibaca: *kyu*) adalah struktur data yang diumpamakan seperti sebuah antrean. Pada antrean loket tiket kereta api, orang yang pertama kali masuk antrean adalah orang yang pertama kali dilayani, sedangkan orang yang masuk paling akhir dilayani paling akhir. Prinsip dasar ini disebut **FIFO** (*First In First Out*): proses yang pertama masuk akan diakses terlebih dahulu.

Prinsip FIFO adalah kebalikan dari LIFO pada stack (Modul 7). Pada stack, elemen yang terakhir masuk keluar lebih dulu bukan elemen yang paling lama menunggu. Pada queue, justru elemen yang paling lama menunggulah yang keluar lebih dulu, sehingga urutan keluar **sama** dengan urutan masuk.

Pada praktikum ini queue diimplementasikan dalam bentuk linked list. Implementasinya tidak jauh berbeda dari operasi list biasa bahkan lebih sederhana karena aturan FIFO membatasi tempat operasi:
- **Insert** (*enqueue*) selalu dilakukan di bagian belakang, disebut **tail**
- **Delete** (*dequeue*) selalu dilakukan di bagian depan, disebut **head**

Arah ini bisa dibalik (insert di head, delete di tail), tetapi pada singly linked list arah di atas dipilih karena lebih murah: menghapus node di belakang memerlukan pencarian node sebelumnya (seperti `deleteLast` pada Modul 4), sedangkan menghapus node di depan cukup memindahkan `head`.

Queue kosong `head` dan `tail` sama-sama menunjuk `NULL`:

```
+--------+
|  head  |----> NULL
+--------+
|  tail  |----> NULL
+--------+
```

Queue dengan 1 elemen `head` dan `tail` menunjuk node yang sama, karena node itu sekaligus yang paling depan dan paling belakang:

```
head/tail
   |
   v
+------+------+
| info | next |---> NULL
| 111  |  *   |
+------+------+
```

Queue dengan 2 elemen. `head` menunjuk elemen terdepan (`111`, yang paling lama menunggu), sedangkan `tail` menunjuk elemen paling belakang (`222`, yang paling baru masuk):

```
 head                tail
   |                   |
   v                   v
+------+------+     +------+------+
| info | next |---->| info | next |---> NULL
| 111  |  *   |     | 222  |  *   |
+------+------+     +------+------+
```

Tanda `*` pada kolom `next` berarti "berisi alamat node berikutnya", ditunjukkan oleh anak panah. Arah `next` mengalir dari depan ke belakang antrean dari `head` menuju `tail`.

### Struktur Data

Pendeklarasian tipe data queue ditulis tanpa alias (`typedef`) maupun macro, sama seperti modul-modul sebelumnya:

```cpp
struct mhs {
    string nama;
    string nim;
};

struct elmQueue {
    mhs info;           // data mahasiswa yang disimpan node
    elmQueue* next;     // pointer ke node di belakangnya
};

struct Queue {
    elmQueue* head;     // pointer ke elemen terdepan
    elmQueue* tail;     // pointer ke elemen paling belakang
};
```

Struct `Queue` memiliki **dua** pointer, berbeda dari `Stack` yang hanya memiliki `top`. Pointer `tail` diperlukan agar `enqueue` bisa langsung menyambung ke elemen terakhir tanpa menyusuri seluruh antrean jika hanya ada `head`, setiap `enqueue` harus berjalan dari depan sampai ke ujung seperti `insertLast` pada Modul 4.

## 8.2 Operasi-Operasi dalam Queue

Queue memiliki dua operasi utama: **Insert/Enqueue** (penyisipan) dan **Delete/Dequeue** (pengambilan).

### 8.2.1 Insert (Enqueue)

Penyisipan selalu dilakukan di **akhir** antrean (tail). Langkahnya: alokasikan node baru, sambungkan `next` dari `tail` yang lama ke node baru, lalu pindahkan `tail` ke node baru.

**Sebelum** queue berisi node `111`. Node `222` baru dibuat dengan `newNode`, tetapi belum tersambung:

```
head/tail
   |
   v
+------+------+
| info | next |---> NULL
| 111  |  *   |
+------+------+

   p
   |
   v
+------+------+
| info | next |---> NULL
| 222  |  *   |
+------+------+
```

**Tengah** `Q.tail->next = p;` sudah dijalankan. Kedua node sudah tersambung, tetapi `tail` belum dipindah dan masih menunjuk node `111`:

```
head/tail              p
   |                   |
   v                   v
+------+------+     +------+------+
| info | next |---->| info | next |---> NULL
| 111  |  *   |     | 222  |  *   |
+------+------+     +------+------+
```

**Sesudah** `Q.tail = p;` dijalankan, sehingga `tail` pindah ke node `222`:

```
 head                tail
   |                   |
   v                   v
+------+------+     +------+------+
| info | next |---->| info | next |---> NULL
| 111  |  *   |     | 222  |  *   |
+------+------+     +------+------+
```

```cpp
elmQueue* newNode(string nama, string nim){
    elmQueue* p = new elmQueue;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    return p;
}

void enqueue(Queue &Q, elmQueue* p){
    if (empty(Q)){
        Q.head = p;          // queue kosong -> node baru jadi elemen terdepan
        Q.tail = p;          // sekaligus elemen paling belakang
    } else {
        Q.tail->next = p;    // elemen paling belakang yang lama menunjuk ke p
        Q.tail = p;          // tail pindah ke p
    }
}
```

Urutan `Q.tail->next = p;` sebelum `Q.tail = p;` tidak boleh dibalik. Jika `tail` dipindah lebih dulu, `Q.tail` sudah menunjuk `p`, sehingga baris berikutnya menjadi `p->next = p` node menunjuk dirinya sendiri sementara node lama tidak pernah tersambung ke `p`.

Kasus queue kosong ditangani terpisah karena `Q.tail` bernilai `nullptr`, sehingga `Q.tail->next` mengakses alamat kosong dan program crash. Node pertama pada queue kosong sekaligus menjadi `head` dan `tail` itulah sebabnya keduanya diisi bersamaan.

### 8.2.2 Delete (Dequeue)

Penghapusan selalu dilakukan di **awal** antrean (head). Langkahnya: simpan elemen terdepan, geser `head` ke elemen berikutnya, lalu putuskan node yang diambil dari sisa antrean.

**Sebelum** queue berisi node `111` (depan) dan `222` (belakang):

```
 head                tail
   |                   |
   v                   v
+------+------+     +------+------+
| info | next |---->| info | next |---> NULL
| 111  |  *   |     | 222  |  *   |
+------+------+     +------+------+
```

**Sesudah** `p = Q.head;`, `Q.head = p->next;`, lalu `p->next = nullptr;` dijalankan. Node `111` terlepas lewat pointer `p`, dan node `222` menjadi satu-satunya elemen:

```
head/tail
   |
   v
+------+------+
| info | next |---> NULL
| 222  |  *   |
+------+------+

   p
   |
   v
+------+------+
| info | next |---> NULL
| 111  |  *   |
+------+------+
```

```cpp
void dequeue(Queue &Q, elmQueue* &p){
    if (empty(Q)){
        cout << "Queue kosong." << endl;
    } else if (Q.head == Q.tail){
        p = Q.head;           // hanya ada satu elemen -> queue menjadi kosong
        Q.head = nullptr;
        Q.tail = nullptr;
    } else {
        p = Q.head;
        Q.head = p->next;     // head pindah ke elemen berikutnya
        p->next = nullptr;    // lepaskan node lama dari sisa antrean
    }
}
```

Kasus "hanya ada satu elemen" (`Q.head == Q.tail`) wajib ditangani terpisah, dan di sinilah kesalahan paling sering terjadi. Jika hanya `head` yang digeser, `Q.head = p->next` memang menjadi `nullptr` dan queue tampak kosong tetapi `tail` masih menunjuk node yang sudah terlepas:

**Satu elemen, hanya `head` yang diperbarui (SALAH):**

```
+--------+
|  head  |----> NULL
+--------+

p/tail
   |
   v
+------+------+
| info | next |---> NULL
| 111  |  *   |
+------+------+
```

Pada kondisi ini `empty(Q)` bernilai `true` karena `head` adalah `nullptr`, tetapi `tail` menyimpan alamat node yang sudah dilepas (dan biasanya sudah di-`delete`). Saat `enqueue` berikutnya dipanggil, `empty(Q)` menyebabkan `head` dan `tail` diisi ulang dengan benar sehingga bug ini kadang tidak terlihat tetapi pada operasi lain yang membaca `tail` langsung, program mengakses memori yang sudah dibebaskan. Karena itulah **kedua** pointer direset bersamaan pada cabang ini.

**Satu elemen, kedua pointer direset (BENAR):**

```
+--------+
|  head  |----> NULL
+--------+
|  tail  |----> NULL
+--------+

   p
   |
   v
+------+------+
| info | next |---> NULL
| 111  |  *   |
+------+------+
```

Seperti pada `pop` di Modul 7, `dequeue` hanya **melepas** node dari antrean, bukan membebaskan memorinya. Pemanggil yang menentukan kapan node dibebaskan dengan `delete` data pada node dibaca lebih dulu (misalnya ditampilkan sebagai data yang dilayani), baru kemudian node dibebaskan.

## 8.3 Primitif-Primitif dalam Queue

Primitif pada queue disimpan dalam ADT queue, dengan pola yang sama seperti materi sebelumnya: prototype pada file `.h` dan implementasi pada file `.cpp`. Primitif yang dipakai:

1. `createQueue` membentuk queue kosong
2. `empty` mengecek apakah queue kosong
3. `newNode` mengalokasikan node baru (pada materi lain disebut `alokasi`)
4. Pembebasan memori dilakukan dengan `delete` oleh pemanggil setelah `dequeue`
5. `enqueue` dan `dequeue`
6. Fungsi tambahan: `showAll` (menampilkan isi), pencarian elemen, penghitungan jumlah elemen, dan penghapusan seluruh elemen

```cpp
void createQueue(Queue &Q){
    Q.head = nullptr;
    Q.tail = nullptr;
}

bool empty(Queue Q){
    return (Q.head == nullptr);
}

void showAll(Queue Q){
    if (empty(Q)){
        cout << "Queue kosong." << endl;
    } else {
        elmQueue* p = Q.head;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->next;
        }
    }
}
```

`createQueue` mengisi **dua** pointer sekaligus, bukan hanya `head`. Jika `tail` dibiarkan berisi alamat acak, nilainya tidak berbahaya selama queue masih kosong tetapi menjadi sumber bug yang sulit dilacak jika suatu saat ada kode yang membaca `tail` sebelum `enqueue` pertama dipanggil.

Pengecekan kosong memakai `Q.head == nullptr` bukan `Q.tail == nullptr` karena `head` adalah pointer yang selalu diperbarui pada kedua kondisi (queue menjadi kosong maupun terisi), sehingga hanya perlu satu pointer yang dijadikan patokan.

`showAll` menelusuri antrean dari `head` ke belakang tanpa mengubah isinya, sehingga elemen yang tampil pertama adalah elemen yang akan dilayani pertama.

## 8.4 Perbandingan Stack dan Queue

| | Stack | Queue |
|---|---|---|
| Prinsip | LIFO (terakhir masuk, pertama keluar) | FIFO (pertama masuk, pertama keluar) |
| Pointer pada struktur | `top` | `head` dan `tail` |
| Insert | di atas (`push`) | di belakang (`enqueue`) |
| Delete | di atas (`pop`) | di depan (`dequeue`) |
| Sama dengan operasi list | insert first dan delete first | insert last dan delete first |
| Contoh pemakaian | undo, riwayat halaman | antrean cetak, antrean loket |

Stack melakukan insert dan delete di **satu** ujung yang sama, sehingga cukup satu pointer. Queue melakukan keduanya di ujung yang **berbeda**, sehingga memerlukan dua pointer `head` untuk mengambil dan `tail` untuk menambah.

## 8.5 Latihan Coba Sendiri

Fungsi-fungsi berikut sengaja **belum diisi**. Kerjakan sendiri, lalu tambahkan prototype-nya di `Queue.h`.

### A. Menghitung Jumlah Elemen

```cpp
int countQueue(Queue Q){
    // TODO: isi sendiri
    // petunjuk: telusuri dari Q.head sambil menghitung node
}
```

### B. Front (Melihat Elemen Terdepan)

Melihat elemen terdepan **tanpa mengambilnya** dari antrean.

```cpp
elmQueue* front(Queue Q){
    // TODO: isi sendiri
    // petunjuk: kembalikan Q.head tanpa mengubah apa pun pada queue
    // perhatikan kasus queue kosong
}
```

### C. Mencari Elemen

```cpp
elmQueue* findElm(Queue Q, string nim){
    // TODO: isi sendiri
    // petunjuk: polanya sama dengan findElm pada Modul 5,
    // hanya titik awalnya Q.head, bukan L.first
}
```

### D. Menghapus Semua Elemen

```cpp
void deleteAll(Queue &Q){
    // TODO: isi sendiri
    // petunjuk: ulangi dequeue selama queue belum kosong,
    // dan delete node yang terlepas pada tiap putaran
    // agar tidak terjadi memory leak
}
```

### E. Membandingkan dengan Stack

Ambil program `main.cpp` pada bagian 8.6 dan program stack dari Modul 7. Masukkan tiga data yang sama (`111`, `222`, `333`) ke keduanya, lalu ambil semua datanya satu per satu. Tebak dulu urutan keluarnya di kertas sebelum menjalankan, lalu cocokkan: urutan mana yang sama dengan urutan masuk, dan urutan mana yang terbalik?

## 8.6 Program Lengkap (3 File)

**Queue.h**

```cpp
/* file: Queue.h */
#ifndef QUEUE_H_INCLUDED
#define QUEUE_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

struct mhs {
    string nama;
    string nim;
};

struct elmQueue {
    mhs info;           // data mahasiswa yang disimpan node
    elmQueue* next;     // pointer ke node di belakangnya
};

struct Queue {
    elmQueue* head;     // pointer ke elemen terdepan
    elmQueue* tail;     // pointer ke elemen paling belakang
};

void createQueue(Queue &Q);
bool empty(Queue Q);
elmQueue* newNode(string nama, string nim);
void enqueue(Queue &Q, elmQueue* p);
void dequeue(Queue &Q, elmQueue* &p);
void showAll(Queue Q);

#endif
```

**Queue.cpp**

```cpp
#include "Queue.h"

void createQueue(Queue &Q){
    Q.head = nullptr;
    Q.tail = nullptr;
}

bool empty(Queue Q){
    return (Q.head == nullptr);
}

elmQueue* newNode(string nama, string nim){
    elmQueue* p = new elmQueue;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    return p;
}

void enqueue(Queue &Q, elmQueue* p){
    if (empty(Q)){
        Q.head = p;
        Q.tail = p;
    } else {
        Q.tail->next = p;
        Q.tail = p;
    }
}

void dequeue(Queue &Q, elmQueue* &p){
    if (empty(Q)){
        cout << "Queue kosong." << endl;
    } else if (Q.head == Q.tail){
        p = Q.head;
        Q.head = nullptr;
        Q.tail = nullptr;
    } else {
        p = Q.head;
        Q.head = p->next;
        p->next = nullptr;
    }
}

void showAll(Queue Q){
    if (empty(Q)){
        cout << "Queue kosong." << endl;
    } else {
        elmQueue* p = Q.head;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->next;
        }
    }
}
```

**main.cpp**

```cpp
#include "Queue.h"

int main(){
    Queue Q;
    createQueue(Q);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Enqueue (tambah ke antrean)" << endl;
        cout << "2. Dequeue (layani antrean terdepan)" << endl;
        cout << "3. Tampilkan isi antrean" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            string nama, nim;
            cout << "NIM: "; cin >> nim;
            cout << "Nama: "; cin >> nama;
            enqueue(Q, newNode(nama, nim));
        } else if (pilih == 2){
            elmQueue* p = nullptr;
            dequeue(Q, p);
            if (p != nullptr){
                cout << "Data dilayani: NIM " << p->info.nim << " - " << p->info.nama << endl;
                delete p;
            }
        } else if (pilih == 3){
            showAll(Q);
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp Queue.cpp -o main && ./main
```

Skenario uji: enqueue `111 Adis`, enqueue `222 Budi`, enqueue `333 Citra`, tampilkan isi antrean, dequeue, lalu tampilkan lagi.

Output program:
```
NIM: 111 - Adis
NIM: 222 - Budi
NIM: 333 - Citra
Data dilayani: NIM 111 - Adis
NIM: 222 - Budi
NIM: 333 - Citra
```

Data yang masuk **pertama** (`111 Adis`) berada paling depan dan dilayani **pertama** oleh dequeue kebalikan dari stack pada Modul 7, di mana data yang masuk terakhir (`333 Citra`) yang diambil lebih dulu. Pada `main.cpp`, data node dibaca lebih dulu (`p->info`) sebelum `delete p;` dijalankan, karena setelah `delete` node tidak boleh diakses lagi.
