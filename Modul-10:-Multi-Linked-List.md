**Tujuan Praktikum:**
1. Memahami konsep multi linked list (list induk dan list anak)
2. Mengimplementasikan operasi dasar multi linked list: create, alokasi, dealokasi, insert last, delete last, searching, dan view

## 10.1 Multi Linked List

Multi linked list adalah sekumpulan list berbeda yang memiliki keterhubungan satu sama lain. Setiap elemen pada multi linked list dapat membentuk list sendiri. Biasanya ada list yang berperan sebagai **list induk** dan list yang berperan sebagai **list anak** setiap elemen induk memiliki **satu list anak miliknya sendiri**.

Contoh kasus yang dipakai pada modul ini: **mahasiswa** sebagai induk, dan **mata kuliah yang diambil** sebagai anak. Seorang mahasiswa bisa mengambil banyak mata kuliah, dan daftar mata kuliah itu milik mahasiswa tersebut bukan milik mahasiswa lain. Itulah alasan struktur ini dipakai: daftar mata kuliah tidak digabung menjadi satu list besar, melainkan menempel pada masing-masing mahasiswa.

Gambar berikut menunjukkan multi linked list dengan 2 mahasiswa. Mahasiswa `111` memiliki dua mata kuliah (`MK1`, `MK2`), sedangkan mahasiswa `222` memiliki satu mata kuliah (`MK3`):

```
      first                                        last
        |                                            |
        v                                            v
+----+----+----+-----+                       +----+----+----+-----+
|prev|info|next|lanak|                       |prev|info|next|lanak|
|NULL|111 | *  |  *  |<--------------------->| *  |222 |NULL|  *  |
+----+----+----+-----+                       +----+----+----+-----+
                  |                                            |
                  v                                            v
           +----+----+----+     +----+----+----+        +----+----+----+
           |prev|info|next|     |prev|info|next|        |prev|info|next|
           |NULL|MK1 | *  |<--->| *  |MK2 |NULL|        |NULL|MK3 |NULL|
           +----+----+----+     +----+----+----+        +----+----+----+
                                        ^                       ^
                                   lanak.last              lanak.last
```

Cara membaca diagram:
- Baris atas adalah **list induk**: doubly linked list dengan `first` dan `last`, dihubungkan lewat `<--->` yang melambangkan pointer `next` (ujung `>`) dan `prev` (ujung `<`)
- Setiap node induk memiliki bagian tambahan `lanak`, yaitu **list anak** milik node tersebut. Tanda `*` pada `lanak` berarti list anak berisi data, ditunjukkan oleh panah ke bawah menuju node anak pertama
- Baris bawah adalah **list anak**, juga doubly linked list. Tanda `^ lanak.last` menunjukkan node anak terakhir pada list tersebut
- Jika list anak kosong, bagian `lanak` bertuliskan `NULL`

Jadi dari gambar tersebut terdapat tiga list: satu list induk, serta dua list anak (milik `111` dan milik `222`).

### Struktur Data `Multilist.h`

Penulisan struktur data mengikuti modul-modul sebelumnya: tanpa `typedef` maupun macro. Baik list induk maupun list anak berbentuk doubly linked list, seperti pada Modul 6.

```cpp
struct matkul {                 // data anak
    string kode;
    string nama;
};

struct elmAnak {
    matkul info;
    elmAnak* next;
    elmAnak* prev;
};

struct ListAnak {
    elmAnak* first;
    elmAnak* last;
};

struct mhs {                    // data induk
    string nim;
    string nama;
};

struct elmInduk {
    mhs info;
    ListAnak lanak;             // list anak milik node induk ini
    elmInduk* next;
    elmInduk* prev;
};

struct ListInduk {
    elmInduk* first;
    elmInduk* last;
};
```

Urutan deklarasi di atas bukan sembarang. `ListAnak` harus dideklarasikan **sebelum** `elmInduk`, karena `elmInduk` menyimpan sebuah `ListAnak` secara langsung sebagai field dan compiler harus sudah mengetahui ukuran `ListAnak` untuk bisa menentukan ukuran `elmInduk`.

Field `lanak` bertipe `ListAnak` biasa, **bukan** pointer. Dengan cara ini setiap node induk otomatis membawa list anaknya sendiri: membuat satu induk sudah berarti membuat satu list anak kosong di dalamnya, tanpa alokasi tambahan.

## 10.2 Primitif Dasar: Create, Alokasi, Dealokasi

Karena ada dua jenis list, setiap primitif juga ada dua versi: untuk induk, dan untuk anak (diberi akhiran `Anak`). Logikanya identik hanya tipe datanya yang berbeda.

### 10.2.1 Create dan Empty

```cpp
void createList(ListInduk &L){
    L.first = nullptr;
    L.last = nullptr;
}

void createListAnak(ListAnak &L){
    L.first = nullptr;
    L.last = nullptr;
}

bool empty(ListInduk L){
    return (L.first == nullptr);
}

bool emptyAnak(ListAnak L){
    return (L.first == nullptr);
}
```

Seperti pada Modul 6, kedua pointer (`first` dan `last`) diisi `nullptr` sekaligus, dan pengecekan kosong dilakukan lewat fungsi `empty` dan `emptyAnak` pada fungsi-fungsi lain, bukan dengan membandingkan `first` langsung.

### 10.2.2 Alokasi

```cpp
elmAnak* newAnak(string kode, string nama){
    elmAnak* p = new elmAnak;
    p->info.kode = kode;
    p->info.nama = nama;
    p->next = nullptr;
    p->prev = nullptr;
    return p;
}

elmInduk* newInduk(string nim, string nama){
    elmInduk* p = new elmInduk;
    p->info.nim = nim;
    p->info.nama = nama;
    createListAnak(p->lanak);    // list anak milik induk ini dimulai dalam keadaan kosong
    p->next = nullptr;
    p->prev = nullptr;
    return p;
}
```

Baris `createListAnak(p->lanak);` pada `newInduk` tidak boleh dilupakan. Memori yang dialokasikan dengan `new` tidak otomatis berisi `nullptr` jika `lanak.first` dan `lanak.last` dibiarkan berisi alamat acak, `emptyAnak` akan salah menyimpulkan bahwa list anak berisi data, dan operasi berikutnya (misalnya menampilkan anak) mengakses alamat sembarang lalu crash.

### 10.2.3 Dealokasi

```cpp
void dealokasiAnak(elmAnak* &p){
    delete p;
    p = nullptr;
}

void dealokasi(elmInduk* &p){
    elmAnak* a = nullptr;
    while (!emptyAnak(p->lanak)){         // bebaskan semua anak lebih dulu
        deleteLastAnak(p->lanak, a);
        dealokasiAnak(a);
    }
    delete p;
    p = nullptr;
}
```

Dealokasi induk berbeda dari dealokasi anak: sebelum node induk dibebaskan, **seluruh node anaknya harus dibebaskan lebih dulu**. Node anak dialokasikan sendiri-sendiri dengan `new`, sehingga `delete p` pada induk hanya membebaskan node induk itu sedangkan node anaknya kehilangan satu-satunya penunjuk dan bocor di memori (*memory leak*). Aturan ini sejalan dengan aturan penghapusan induk pada multi list: ketika induk dihapus, seluruh anaknya ikut terhapus.

Parameter `p` dilewatkan lewat referensi (`elmInduk* &p`) agar `p = nullptr;` berlaku juga di sisi pemanggil. Dengan begitu pointer pemanggil tidak menjadi *dangling pointer* pointer yang masih menyimpan alamat memori yang sudah dibebaskan.

## 10.3 Insert

### 10.3.1 Insert Anak

Penambahan elemen anak **harus diketahui dulu induknya**. Prosesnya dua tahap: cari induk lewat `findElm`, lalu sisipkan anak pada list anak milik induk tersebut (`q->lanak`).

```cpp
elmInduk* q = findElm(LI, "111");           // tahap 1: cari induk
if (q != nullptr){
    insertLastAnak(q->lanak, newAnak("MK2", "Strukdat"));   // tahap 2: sisipkan anak
}
```

Argumen `q->lanak` adalah list anak milik induk `111`. Fungsi `insertLastAnak` menerima list anak lewat referensi (`ListAnak &L`), sehingga perubahan yang dilakukannya langsung terjadi pada list anak milik `q`, bukan pada salinan.

**Sebelum** mahasiswa `111` memiliki satu mata kuliah (`MK1`). Node `MK2` sudah dibuat dengan `newAnak` tetapi belum tersambung ke list manapun:

```
      first                                        last
        |                                            |
        v                                            v
+----+----+----+-----+                       +----+----+----+-----+
|prev|info|next|lanak|                       |prev|info|next|lanak|
|NULL|111 | *  |  *  |<--------------------->| *  |222 |NULL|  *  |
+----+----+----+-----+                       +----+----+----+-----+
                  |                                            |
                  v                                            v
           +----+----+----+                             +----+----+----+
           |prev|info|next|                             |prev|info|next|
           |NULL|MK1 |NULL|                             |NULL|MK3 |NULL|
           +----+----+----+                             +----+----+----+
                   ^                                            ^
              lanak.last                                   lanak.last

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|MK2 |NULL|
+----+----+----+
```

**Sesudah** `insertLastAnak(q->lanak, p)` dijalankan. Node `MK2` tersambung di akhir list anak milik `111`, sedangkan list anak milik `222` tidak berubah sama sekali:

```
      first                                        last
        |                                            |
        v                                            v
+----+----+----+-----+                       +----+----+----+-----+
|prev|info|next|lanak|                       |prev|info|next|lanak|
|NULL|111 | *  |  *  |<--------------------->| *  |222 |NULL|  *  |
+----+----+----+-----+                       +----+----+----+-----+
                  |                                            |
                  v                                            v
           +----+----+----+     +----+----+----+        +----+----+----+
           |prev|info|next|     |prev|info|next|        |prev|info|next|
           |NULL|MK1 | *  |<--->| *  |MK2 |NULL|        |NULL|MK3 |NULL|
           +----+----+----+     +----+----+----+        +----+----+----+
                                        ^                       ^
                                   lanak.last              lanak.last
```

Logika di bawah ini sama dengan insert last pada doubly linked list di Modul 6, hanya dengan tipe `ListAnak` dan `elmAnak`:

```cpp
void insertLastAnak(ListAnak &L, elmAnak* p){
    if (emptyAnak(L)){
        L.first = p;
        L.last = p;
    } else {
        p->prev = L.last;
        L.last->next = p;
        L.last = p;
    }
}
```

Karena list anak adalah doubly linked list yang memiliki `last`, `insertLastAnak` tidak perlu menyusuri list dari awal sampai ujung node terakhir sudah diketahui langsung lewat `L.last`. Urutan baris pada fungsi ini tidak boleh diubah: `p->prev` dan `L.last->next` diisi lebih dulu, baru `L.last` dipindahkan. Jika `last` dipindah lebih dulu, `L.last` sudah menunjuk `p`, sehingga baris `L.last->next = p;` menjadi `p->next = p` dan node lama tidak pernah tersambung ke `p`.

### 10.3.2 Insert Induk

Insert elemen induk sama dengan konsep insert last pada doubly linked list (Modul 6), karena list induk memang berupa doubly linked list. Satu-satunya tambahan adalah node induk harus dibuat dengan `newInduk` agar list anak di dalamnya terinisialisasi kosong.

```cpp
void insertLast(ListInduk &L, elmInduk* p){
    if (empty(L)){
        L.first = p;
        L.last = p;
    } else {
        p->prev = L.last;
        L.last->next = p;
        L.last = p;
    }
}
```

Isi fungsi ini sama persis dengan versi anak hanya tipenya yang berbeda. Kesamaan ini menunjukkan bahwa multi linked list pada dasarnya adalah **list dari list**: satu pola logika yang sama dipakai di dua tingkat.

## 10.4 Delete

### 10.4.1 Delete Anak

Seperti insert anak, delete anak juga memerlukan induknya terlebih dahulu. Node anak yang dihapus dilepas dari list anak milik induk tersebut, lalu dibebaskan dengan `dealokasiAnak`.

```cpp
elmInduk* q = findElm(LI, "111");
if (q != nullptr){
    elmAnak* a = nullptr;
    deleteLastAnak(q->lanak, a);
    if (a != nullptr){
        dealokasiAnak(a);
    }
}
```

**Sebelum** mahasiswa `111` memiliki dua mata kuliah (`MK1`, `MK2`), `MK2` adalah anak terakhir:

```
      first                                        last
        |                                            |
        v                                            v
+----+----+----+-----+                       +----+----+----+-----+
|prev|info|next|lanak|                       |prev|info|next|lanak|
|NULL|111 | *  |  *  |<--------------------->| *  |222 |NULL|  *  |
+----+----+----+-----+                       +----+----+----+-----+
                  |                                            |
                  v                                            v
           +----+----+----+     +----+----+----+        +----+----+----+
           |prev|info|next|     |prev|info|next|        |prev|info|next|
           |NULL|MK1 | *  |<--->| *  |MK2 |NULL|        |NULL|MK3 |NULL|
           +----+----+----+     +----+----+----+        +----+----+----+
                                        ^                       ^
                                   lanak.last              lanak.last
```

**Sesudah** `deleteLastAnak(q->lanak, a)` dijalankan. Node `MK2` terlepas lewat pointer `a`, dan `MK1` menjadi satu-satunya anak milik `111`. List anak milik `222` tidak terpengaruh:

```
      first                                        last
        |                                            |
        v                                            v
+----+----+----+-----+                       +----+----+----+-----+
|prev|info|next|lanak|                       |prev|info|next|lanak|
|NULL|111 | *  |  *  |<--------------------->| *  |222 |NULL|  *  |
+----+----+----+-----+                       +----+----+----+-----+
                  |                                            |
                  v                                            v
           +----+----+----+                             +----+----+----+
           |prev|info|next|                             |prev|info|next|
           |NULL|MK1 |NULL|                             |NULL|MK3 |NULL|
           +----+----+----+                             +----+----+----+
                   ^                                            ^
              lanak.last                                   lanak.last

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|MK2 |NULL|
+----+----+----+
```

```cpp
void deleteLastAnak(ListAnak &L, elmAnak* &p){
    if (emptyAnak(L)){
        cout << "List mata kuliah kosong." << endl;
    } else if (L.first == L.last){
        p = L.last;
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.last;
        L.last = p->prev;
        L.last->next = nullptr;
        p->prev = nullptr;
    }
}
```

Fungsi ini sama dengan `deleteLast` pada Modul 6. Kasus "hanya ada satu node" (`L.first == L.last`) ditangani terpisah karena setelah `last` digeser, nilainya menjadi `nullptr` dan baris berikutnya (`L.last->next`) akan mengakses alamat kosong. Pada kondisi itu list cukup dikembalikan ke keadaan kosong, dengan **kedua** pointer direset bersamaan.

### 10.4.2 Delete Induk

Pada penghapusan induk, **seluruh anak milik induk tersebut juga harus dihapus**. Tahapnya: induk dilepas dari list induk lewat `deleteLast`, lalu `dealokasi` membebaskan seluruh anaknya sekaligus nodenya sendiri.

```cpp
void deleteLast(ListInduk &L, elmInduk* &p){
    if (empty(L)){
        cout << "List mahasiswa kosong." << endl;
    } else if (L.first == L.last){
        p = L.last;
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.last;
        L.last = p->prev;
        L.last->next = nullptr;
        p->prev = nullptr;
    }
}
```

**Sebelum** list berisi mahasiswa `111` (dengan `MK1`, `MK2`) dan `222` (dengan `MK3`). Mahasiswa `222` akan dihapus lewat `deleteLast`:

```
      first                                        last
        |                                            |
        v                                            v
+----+----+----+-----+                       +----+----+----+-----+
|prev|info|next|lanak|                       |prev|info|next|lanak|
|NULL|111 | *  |  *  |<--------------------->| *  |222 |NULL|  *  |
+----+----+----+-----+                       +----+----+----+-----+
                  |                                            |
                  v                                            v
           +----+----+----+     +----+----+----+        +----+----+----+
           |prev|info|next|     |prev|info|next|        |prev|info|next|
           |NULL|MK1 | *  |<--->| *  |MK2 |NULL|        |NULL|MK3 |NULL|
           +----+----+----+     +----+----+----+        +----+----+----+
                                        ^                       ^
                                   lanak.last              lanak.last
```

**Sesudah `deleteLast(LI, p)`** node induk `222` terlepas dari list induk lewat pointer `p`, **membawa serta** list anaknya (`MK3`) yang masih menempel padanya. List induk kini hanya berisi `111`:

```
   first/last
        |
        v
+----+----+----+-----+
|prev|info|next|lanak|
|NULL|111 |NULL|  *  |
+----+----+----+-----+
                  |
                  v
           +----+----+----+     +----+----+----+
           |prev|info|next|     |prev|info|next|
           |NULL|MK1 | *  |<--->| *  |MK2 |NULL|
           +----+----+----+     +----+----+----+
                                        ^
                                   lanak.last

        p
        |
        v
+----+----+----+-----+
|prev|info|next|lanak|
|NULL|222 |NULL|  *  |
+----+----+----+-----+
                  |
                  v
           +----+----+----+
           |prev|info|next|
           |NULL|MK3 |NULL|
           +----+----+----+
                   ^
              lanak.last
```

**Sesudah `dealokasi(p)`** seluruh anak `222` dibebaskan satu per satu (di sini hanya `MK3`), lalu node induk `222` dibebaskan, dan `p` menjadi `nullptr`. Yang tersisa hanya mahasiswa `111` dengan dua mata kuliahnya:

```
   first/last
        |
        v
+----+----+----+-----+
|prev|info|next|lanak|
|NULL|111 |NULL|  *  |
+----+----+----+-----+
                  |
                  v
           +----+----+----+     +----+----+----+
           |prev|info|next|     |prev|info|next|
           |NULL|MK1 | *  |<--->| *  |MK2 |NULL|
           +----+----+----+     +----+----+----+
                                        ^
                                   lanak.last
```

Dua tahap ini dipisah bukan digabung dalam satu fungsi agar data induk masih bisa dibaca setelah dilepas dari list tetapi sebelum dibebaskan (misalnya untuk menampilkan pesan "mahasiswa X dihapus"). Setelah `dealokasi`, node tidak boleh diakses lagi.

## 10.5 Searching dan View

### 10.5.1 Searching `findElm`

Pencarian mengembalikan **alamat node** yang cocok, atau `nullptr` jika tidak ada pola yang sama seperti Modul 5. Pencarian induk memakai NIM, pencarian anak memakai kode mata kuliah.

```cpp
elmInduk* findElm(ListInduk L, string nim){
    elmInduk* p = L.first;
    while (p != nullptr){
        if (p->info.nim == nim){
            return p;
        }
        p = p->next;
    }
    return nullptr;
}

elmAnak* findElmAnak(ListAnak L, string kode){
    elmAnak* p = L.first;
    while (p != nullptr){
        if (p->info.kode == kode){
            return p;
        }
        p = p->next;
    }
    return nullptr;
}
```

`findElm` menjadi langkah pertama hampir semua operasi pada anak. Karena itulah alamat yang dikembalikan penting: dengan alamat induk (`q`), list anaknya langsung bisa dijangkau lewat `q->lanak`, tanpa pencarian ulang.

### 10.5.2 View `printInfo`

`printInfo` menampilkan seluruh induk beserta anak-anaknya. Fungsi ini memanggil `printInfoAnak` untuk setiap induk penelusuran dua tingkat, yaitu perulangan luar atas induk dan perulangan dalam atas anak.

```cpp
void printInfoAnak(ListAnak L){
    if (emptyAnak(L)){
        cout << "    (belum ada mata kuliah)" << endl;
    } else {
        elmAnak* p = L.first;
        while (p != nullptr){
            cout << "    - " << p->info.kode << " " << p->info.nama << endl;
            p = p->next;
        }
    }
}

void printInfo(ListInduk L){
    if (empty(L)){
        cout << "List mahasiswa kosong." << endl;
    } else {
        elmInduk* p = L.first;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            printInfoAnak(p->lanak);
            p = p->next;
        }
    }
}
```

## 10.6 Latihan Coba Sendiri

Fungsi-fungsi berikut sengaja **belum diisi**. Kerjakan sendiri, lalu tambahkan prototype-nya di `Multilist.h`.

### A. Menghapus Semua Induk

```cpp
void deleteAll(ListInduk &L){
    // TODO: isi sendiri
    // petunjuk: ulangi deleteLast selama list belum kosong,
    // lalu dealokasi setiap induk yang terlepas
    // (dealokasi sudah otomatis membebaskan seluruh anaknya)
}
```

Panggil fungsi ini di akhir `main.cpp` agar tidak ada memori yang tersisa saat program selesai.

### B. Menghitung Jumlah Anak

```cpp
int nbListAnak(ListAnak L){
    // TODO: isi sendiri
    // petunjuk: telusuri dari L.first sambil menghitung node
}
```

Gunakan fungsi ini untuk menampilkan jumlah mata kuliah yang diambil seorang mahasiswa, dengan memanggilnya pada `q->lanak`.

### C. Menghapus Anak Tertentu

Hapus mata kuliah dengan kode tertentu milik seorang mahasiswa bukan hanya anak terakhir.

```cpp
void deletePAnak(ListAnak &L, string kode){
    // TODO: isi sendiri
    // petunjuk: cari node dengan findElmAnak, lalu pertimbangkan tiga kasus:
    //   1. node itu adalah anak pertama  -> first maju ke node sesudahnya, lalu prev-nya dikosongkan
    //                                       (hati-hati jika node itu juga satu-satunya anak)
    //   2. node itu adalah anak terakhir -> sama dengan deleteLastAnak
    //   3. node itu di tengah            -> next dari node sebelumnya dan
    //                                       prev dari node sesudahnya sama-sama diperbarui
}
```

Kasus 3 adalah satu-satunya yang membutuhkan perhatian ekstra: karena list anak berupa doubly linked list, **dua** pointer harus diperbarui, bukan satu.

## 10.7 Program Lengkap (3 File)

**Multilist.h**

```cpp
/* file: Multilist.h */
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

struct matkul {                 // data anak
    string kode;
    string nama;
};

struct elmAnak {
    matkul info;
    elmAnak* next;
    elmAnak* prev;
};

struct ListAnak {
    elmAnak* first;
    elmAnak* last;
};

struct mhs {                    // data induk
    string nim;
    string nama;
};

struct elmInduk {
    mhs info;
    ListAnak lanak;             // list anak milik node induk ini
    elmInduk* next;
    elmInduk* prev;
};

struct ListInduk {
    elmInduk* first;
    elmInduk* last;
};

/* ----- primitif list induk ----- */
void createList(ListInduk &L);
bool empty(ListInduk L);
elmInduk* newInduk(string nim, string nama);
void dealokasi(elmInduk* &p);
void insertLast(ListInduk &L, elmInduk* p);
void deleteLast(ListInduk &L, elmInduk* &p);
elmInduk* findElm(ListInduk L, string nim);
void printInfo(ListInduk L);

/* ----- primitif list anak ----- */
void createListAnak(ListAnak &L);
bool emptyAnak(ListAnak L);
elmAnak* newAnak(string kode, string nama);
void dealokasiAnak(elmAnak* &p);
void insertLastAnak(ListAnak &L, elmAnak* p);
void deleteLastAnak(ListAnak &L, elmAnak* &p);
elmAnak* findElmAnak(ListAnak L, string kode);
void printInfoAnak(ListAnak L);

#endif
```

**Multilist.cpp**

```cpp
#include "Multilist.h"

/* ================= LIST ANAK ================= */

void createListAnak(ListAnak &L){
    L.first = nullptr;
    L.last = nullptr;
}

bool emptyAnak(ListAnak L){
    return (L.first == nullptr);
}

elmAnak* newAnak(string kode, string nama){
    elmAnak* p = new elmAnak;
    p->info.kode = kode;
    p->info.nama = nama;
    p->next = nullptr;
    p->prev = nullptr;
    return p;
}

void dealokasiAnak(elmAnak* &p){
    delete p;
    p = nullptr;
}

void insertLastAnak(ListAnak &L, elmAnak* p){
    if (emptyAnak(L)){
        L.first = p;
        L.last = p;
    } else {
        p->prev = L.last;
        L.last->next = p;
        L.last = p;
    }
}

void deleteLastAnak(ListAnak &L, elmAnak* &p){
    if (emptyAnak(L)){
        cout << "List mata kuliah kosong." << endl;
    } else if (L.first == L.last){
        p = L.last;
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.last;
        L.last = p->prev;
        L.last->next = nullptr;
        p->prev = nullptr;
    }
}

elmAnak* findElmAnak(ListAnak L, string kode){
    elmAnak* p = L.first;
    while (p != nullptr){
        if (p->info.kode == kode){
            return p;
        }
        p = p->next;
    }
    return nullptr;
}

void printInfoAnak(ListAnak L){
    if (emptyAnak(L)){
        cout << "    (belum ada mata kuliah)" << endl;
    } else {
        elmAnak* p = L.first;
        while (p != nullptr){
            cout << "    - " << p->info.kode << " " << p->info.nama << endl;
            p = p->next;
        }
    }
}

/* ================= LIST INDUK ================= */

void createList(ListInduk &L){
    L.first = nullptr;
    L.last = nullptr;
}

bool empty(ListInduk L){
    return (L.first == nullptr);
}

elmInduk* newInduk(string nim, string nama){
    elmInduk* p = new elmInduk;
    p->info.nim = nim;
    p->info.nama = nama;
    createListAnak(p->lanak);
    p->next = nullptr;
    p->prev = nullptr;
    return p;
}

void dealokasi(elmInduk* &p){
    elmAnak* a = nullptr;
    while (!emptyAnak(p->lanak)){
        deleteLastAnak(p->lanak, a);
        dealokasiAnak(a);
    }
    delete p;
    p = nullptr;
}

void insertLast(ListInduk &L, elmInduk* p){
    if (empty(L)){
        L.first = p;
        L.last = p;
    } else {
        p->prev = L.last;
        L.last->next = p;
        L.last = p;
    }
}

void deleteLast(ListInduk &L, elmInduk* &p){
    if (empty(L)){
        cout << "List mahasiswa kosong." << endl;
    } else if (L.first == L.last){
        p = L.last;
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.last;
        L.last = p->prev;
        L.last->next = nullptr;
        p->prev = nullptr;
    }
}

elmInduk* findElm(ListInduk L, string nim){
    elmInduk* p = L.first;
    while (p != nullptr){
        if (p->info.nim == nim){
            return p;
        }
        p = p->next;
    }
    return nullptr;
}

void printInfo(ListInduk L){
    if (empty(L)){
        cout << "List mahasiswa kosong." << endl;
    } else {
        elmInduk* p = L.first;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            printInfoAnak(p->lanak);
            p = p->next;
        }
    }
}
```

**main.cpp**

```cpp
#include "Multilist.h"

int main(){
    ListInduk LI;
    createList(LI);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Tambah mahasiswa di akhir" << endl;
        cout << "2. Tambah mata kuliah di akhir (untuk NIM tertentu)" << endl;
        cout << "3. Hapus mahasiswa terakhir" << endl;
        cout << "4. Hapus mata kuliah terakhir (untuk NIM tertentu)" << endl;
        cout << "5. Cari mahasiswa berdasarkan NIM" << endl;
        cout << "6. Tampilkan semua data" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            string nim, nama;
            cout << "NIM: "; cin >> nim;
            cout << "Nama: "; cin >> nama;
            insertLast(LI, newInduk(nim, nama));
        } else if (pilih == 2){
            string nim;
            cout << "NIM mahasiswa: "; cin >> nim;
            elmInduk* q = findElm(LI, nim);
            if (q == nullptr){
                cout << "NIM tidak ditemukan." << endl;
            } else {
                string kode, nama;
                cout << "Kode mata kuliah: "; cin >> kode;
                cout << "Nama mata kuliah: "; cin >> nama;
                insertLastAnak(q->lanak, newAnak(kode, nama));
            }
        } else if (pilih == 3){
            elmInduk* p = nullptr;
            deleteLast(LI, p);
            if (p != nullptr){
                cout << "Mahasiswa dihapus: NIM " << p->info.nim << " - " << p->info.nama << endl;
                dealokasi(p);
            }
        } else if (pilih == 4){
            string nim;
            cout << "NIM mahasiswa: "; cin >> nim;
            elmInduk* q = findElm(LI, nim);
            if (q == nullptr){
                cout << "NIM tidak ditemukan." << endl;
            } else {
                elmAnak* a = nullptr;
                deleteLastAnak(q->lanak, a);
                if (a != nullptr){
                    cout << "Mata kuliah dihapus: " << a->info.kode << " " << a->info.nama << endl;
                    dealokasiAnak(a);
                }
            }
        } else if (pilih == 5){
            string nim;
            cout << "NIM yang dicari: "; cin >> nim;
            elmInduk* q = findElm(LI, nim);
            if (q == nullptr){
                cout << "NIM tidak ditemukan." << endl;
            } else {
                cout << "Ditemukan: " << q->info.nama << endl;
                printInfoAnak(q->lanak);
            }
        } else if (pilih == 6){
            printInfo(LI);
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp Multilist.cpp -o main && ./main
```

Skenario uji: tambah mahasiswa `111 Adis` dan `222 Budi` (menu 1), tambah mata kuliah `MK1 Alpro` dan `MK2 Strukdat` untuk `111` serta `MK3 Basdat` untuk `222` (menu 2), tampilkan semua data (menu 6), hapus mahasiswa terakhir (menu 3), lalu tampilkan lagi.

Output program:
```
NIM: 111 - Adis
    - MK1 Alpro
    - MK2 Strukdat
NIM: 222 - Budi
    - MK3 Basdat
Mahasiswa dihapus: NIM 222 - Budi
NIM: 111 - Adis
    - MK1 Alpro
    - MK2 Strukdat
```

Setelah mahasiswa `222` dihapus, mata kuliahnya (`MK3`) ikut hilang karena `dealokasi` membebaskan seluruh anak sebelum membebaskan induk. Pada `main.cpp`, data induk dibaca lebih dulu (`p->info`) sebelum `dealokasi(p)` dipanggil, karena setelah `dealokasi` pointer `p` bernilai `nullptr` dan nodenya tidak boleh diakses lagi.
