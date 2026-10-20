**Tujuan Praktikum:**
1. Memahami konsep doubly linked list dan perbedaannya dengan singly linked list
2. Mengaplikasikan doubly linked list dengan pointer dalam bahasa C++, memakai struktur `DLL.h`, `DLL.cpp`, dan `main.cpp`

## 6.1 Doubly Linked List

Doubly linked list adalah linked list yang setiap elemennya memiliki **dua** successor: `next` yang menunjuk ke elemen sesudahnya, dan `prev` yang menunjuk ke elemen sebelumnya. Tambahan `prev` inilah yang membedakannya dari singly linked list pada singly list setiap node hanya tahu node di depannya, sedangkan pada doubly list setiap node tahu node di depan **dan** di belakangnya, sehingga list bisa ditelusuri dua arah.

Selain itu, list-nya sendiri menyimpan dua pointer utama, bukan satu: `first` untuk elemen pertama dan `last` untuk elemen terakhir.

Komponen-komponen doubly linked list:
1. **first** pointer pada list yang menunjuk elemen pertama
2. **last** pointer pada list yang menunjuk elemen terakhir
3. **next** pointer pada elemen yang menunjuk elemen sesudahnya
4. **prev** pointer pada elemen yang menunjuk elemen sebelumnya

Satu node pada doubly linked list memiliki tiga bagian:

```
+----+----+----+
|prev|info|next|
+----+----+----+
```

List kosong `first` dan `last` sama-sama bernilai `NULL`:

```
+-------+
| first |----> NULL
+-------+
| last  |----> NULL
+-------+
```

List berisi 2 node (`111` dan `222`). `first` menunjuk node pertama, `last` menunjuk node terakhir:

```
     first                last
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |222 |NULL|
+----+----+----+     +----+----+----+
```

Cara membaca diagram: pada garis penghubung `<--->` di antara dua node, ujung kanan (`>`) adalah pointer `next` milik node kiri yang menunjuk ke node kanan, sedangkan ujung kiri (`<`) adalah pointer `prev` milik node kanan yang menunjuk balik ke node kiri. Node pertama selalu memiliki `prev` bernilai `NULL`, dan node terakhir selalu memiliki `next` bernilai `NULL`. Tanda `*` pada kolom `prev`/`next` berarti "berisi alamat node lain".

### Perbandingan dengan Singly Linked List

| | Singly Linked List | Doubly Linked List |
|---|---|---|
| Pointer pada tiap node | `next` saja | `next` dan `prev` |
| Pointer pada list | `first` saja | `first` dan `last` |
| Arah penelusuran | maju saja | maju dan mundur |
| Insert last | harus menyusuri list sampai node terakhir | langsung lewat `last` |
| Delete last | perlu pointer bantu `q` untuk node sebelum terakhir | langsung lewat `last->prev` |
| Memori per node | lebih kecil | lebih besar (satu pointer tambahan) |

Keuntungan doubly list datang dengan harga: setiap node menyimpan satu pointer tambahan, dan setiap operasi harus merawat **dua** pointer (`next` dan `prev`) agar tetap konsisten. Kesalahan pada salah satunya membuat list "berbohong" penelusuran maju dan mundur menghasilkan urutan yang berbeda.

## 6.2 Struktur Data `DLL.h`

Gaya penulisan mengikuti Modul 4 dan Modul 5: tanpa `typedef` maupun macro, memakai `mhs` dan `elmlist*` langsung. Perbedaannya hanya dua node mendapat pointer `prev`, dan `List` mendapat pointer `last`.

```cpp
/* file: DLL.h */
#ifndef DLL_H_INCLUDED
#define DLL_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

struct mhs {
    string nama;
    string nim;
};

struct elmlist {
    mhs info;          // data mahasiswa yang disimpan node
    elmlist* next;     // pointer ke node sesudahnya
    elmlist* prev;     // pointer ke node sebelumnya
};

struct List {
    elmlist* first;    // pointer ke node pertama
    elmlist* last;     // pointer ke node terakhir
};

void createList(List &L);
bool empty(List L);
elmlist* newNode(string nama, string nim);
void insertLast(List &L, elmlist* p);
void deleteFirst(List &L, elmlist* &p);
void deleteLast(List &L, elmlist* &p);
void showAll(List L);
void showAllReverse(List L);

#endif
```

Prototype yang tersedia sama dengan Modul 4 (`createList`, `empty`, `newNode`, `insertLast`, `deleteFirst`, `deleteLast`, `showAll`), ditambah satu fungsi baru `showAllReverse` untuk menampilkan isi list dari belakang fungsi yang hanya mungkin dibuat karena adanya `prev`.

## 6.3 Pembentukan Komponen-Komponen List

**A. Pembentukan List `createList`**

```cpp
void createList(List &L){
    L.first = nullptr;
    L.last = nullptr;
}
```

Dua pointer sekaligus diisi `nullptr`, bukan hanya `first` seperti pada singly list. Jika `last` dibiarkan berisi alamat acak, `insertLast` pertama pada list kosong akan memakai alamat sembarang itu sebagai node terakhir dan program crash.

**B. Pengecekan List `empty`**

```cpp
bool empty(List L){
    return (L.first == nullptr);
}
```

Fungsi ini dipakai oleh fungsi-fungsi lain untuk mengecek list kosong bukan dengan membandingkan `L.first == nullptr` langsung di tiap fungsi agar maksud pengecekan terbaca dari namanya (`empty(L)` jelas berarti "apakah list kosong?"), dan agar jika cara menandai list kosong suatu saat berubah, cukup satu fungsi ini yang diubah, bukan semua fungsi yang melakukan pengecekan.

**C. Pembuatan Node Baru `newNode`**

```cpp
elmlist* newNode(string nama, string nim){
    elmlist* p = new elmlist;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    p->prev = nullptr;
    return p;
}
```

Kedua pointer (`next` dan `prev`) diisi `nullptr` karena node baru belum tersambung ke node manapun. Dengan begitu operasi insert nantinya cukup mengubah pointer yang memang perlu diubah, tanpa khawatir ada pointer yang berisi nilai acak.

## 6.4 Insert

### Insert Last

Memasukkan node baru di **akhir** list. Pada singly list, node terakhir harus dicari dulu dengan menyusuri seluruh list. Pada doubly list, node terakhir sudah diketahui langsung lewat `L.last`, sehingga tidak ada perulangan sama sekali.

Langkahnya ada empat: alokasikan node baru (`newNode`), sambungkan `prev` node baru ke `last` yang lama, sambungkan `next` dari `last` yang lama ke node baru, lalu pindahkan `last` ke node baru.

**Sebelum** list berisi node `111`. Node `222` baru dibuat dengan `newNode`, belum tersambung (`first` dan `last` sama-sama menunjuk node `111` karena hanya ada satu node):

```
  first/last
       |
       v
+----+----+----+
|prev|info|next|
|NULL|111 |NULL|
+----+----+----+

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|222 |NULL|
+----+----+----+
```

**Tengah** `p->prev = L.last;` dan `L.last->next = p;` sudah dijalankan. Kedua node sudah saling menunjuk, tetapi `last` belum dipindah dan masih menunjuk node `111`:

```
  first/last                p
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |222 |NULL|
+----+----+----+     +----+----+----+
```

**Sesudah** `L.last = p;` dijalankan, sehingga `last` pindah ke node `222`:

```
     first                last
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |222 |NULL|
+----+----+----+     +----+----+----+
```

```cpp
void insertLast(List &L, elmlist* p){
    if (empty(L)){
        L.first = p;     // list kosong -> node baru jadi node pertama sekaligus terakhir
        L.last = p;
    } else {
        p->prev = L.last;    // p menunjuk balik ke node terakhir yang lama
        L.last->next = p;    // node terakhir yang lama menunjuk ke p
        L.last = p;          // last dipindah ke p
    }
}
```

Urutan `L.last->next = p;` sebelum `L.last = p;` tidak boleh dibalik. Jika `last` dipindah lebih dulu, `L.last` sudah menunjuk `p`, sehingga baris berikutnya menjadi `p->next = p` node menunjuk dirinya sendiri sementara node lama tidak pernah tersambung ke `p`.

Pengecekan list kosong tetap diperlukan sebagai kasus khusus. Pada list kosong `L.last` bernilai `nullptr`, sehingga `L.last->next` mengakses alamat kosong dan program crash. Node pertama pada list kosong juga sekaligus menjadi node terakhir itulah sebabnya `first` dan `last` diisi bersamaan.

## 6.5 View (Menampilkan Isi List)

Doubly list bisa ditampilkan dari dua arah. **Maju** memakai `first` dan `next`, **mundur** memakai `last` dan `prev`.

```cpp
void showAll(List L){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else {
        elmlist* p = L.first;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->next;
        }
    }
}

void showAllReverse(List L){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else {
        elmlist* p = L.last;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->prev;
        }
    }
}
```

Kedua fungsi hampir identik hanya titik awal (`first` atau `last`) dan arah geraknya (`next` atau `prev`) yang berbeda. Berhenti di `nullptr` sama-sama berlaku, karena `prev` milik node pertama dan `next` milik node terakhir keduanya bernilai `NULL`. Penelusuran mundur tidak mungkin dilakukan pada singly list, karena node di sana tidak menyimpan alamat node sebelumnya.

## 6.6 Delete

### Delete First

Mengambil node pertama `first` dialihkan ke node kedua, dan node kedua itu harus diputus `prev`-nya karena sekarang menjadi node pertama.

**Sebelum** list berisi node `111` dan `222`:

```
     first                last
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |222 |NULL|
+----+----+----+     +----+----+----+
```

**Sesudah** `p = L.first;`, `L.first = p->next;`, `L.first->prev = nullptr;`, lalu `p->next = nullptr;` dijalankan. Node `111` terlepas lewat pointer `p`, dan node `222` menjadi satu-satunya node dalam list:

```
  first/last
       |
       v
+----+----+----+
|prev|info|next|
|NULL|222 |NULL|
+----+----+----+

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|111 |NULL|
+----+----+----+
```

```cpp
void deleteFirst(List &L, elmlist* &p){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else if (L.first == L.last){
        p = L.first;          // hanya ada satu node -> list menjadi kosong
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.first;
        L.first = p->next;        // first pindah ke node kedua
        L.first->prev = nullptr;  // node kedua kini menjadi node pertama
        p->next = nullptr;        // lepaskan node lama dari sisa list
    }
}
```

Kasus "hanya ada satu node" (`L.first == L.last`) ditangani terpisah karena setelah `L.first = p->next;` nilai `L.first` menjadi `nullptr`, sehingga baris `L.first->prev = nullptr;` mengakses alamat kosong dan crash. Pada kondisi ini list cukup dikembalikan ke keadaan kosong, dan **dua** pointer (`first` dan `last`) harus direset bersamaan agar tidak ada yang tertinggal menunjuk node yang sudah terlepas.

### Delete Last

Mengambil node terakhir. Pada singly list, operasi ini membutuhkan pointer bantu `q` untuk mencari node sebelum terakhir lewat perulangan. Pada doubly list, node sebelum terakhir langsung tersedia lewat `last->prev`.

**Sebelum** list berisi node `111` dan `222`:

```
     first                last
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |222 |NULL|
+----+----+----+     +----+----+----+
```

**Sesudah** `p = L.last;`, `L.last = p->prev;`, `L.last->next = nullptr;`, lalu `p->prev = nullptr;` dijalankan. Node `222` terlepas lewat pointer `p`, dan node `111` menjadi node terakhir sekaligus satu-satunya node:

```
  first/last
       |
       v
+----+----+----+
|prev|info|next|
|NULL|111 |NULL|
+----+----+----+

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|222 |NULL|
+----+----+----+
```

```cpp
void deleteLast(List &L, elmlist* &p){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else if (L.first == L.last){
        p = L.last;           // hanya ada satu node -> list menjadi kosong
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.last;
        L.last = p->prev;         // last mundur ke node sebelumnya
        L.last->next = nullptr;   // node itu kini menjadi node terakhir
        p->prev = nullptr;        // lepaskan node lama dari sisa list
    }
}
```

Dibandingkan `deleteLast` pada Modul 4, perulangan `while` beserta pointer bantu `q` sudah tidak diperlukan `prev` menggantikan seluruh proses pencarian node sebelum terakhir. Inilah keuntungan nyata doubly list: operasi di kedua ujung (`insertLast` dan `deleteLast`) sama-sama berjalan langsung, tanpa menyusuri list.

### Membebaskan Memori Node yang Terlepas

Seperti pada Modul 4, `deleteFirst` dan `deleteLast` hanya **melepas** node dari list. Memorinya dibebaskan oleh pemanggil dengan `delete`:

```cpp
elmlist* p = nullptr;
deleteLast(L, p);
if (p != nullptr){
    delete p;    // kembalikan memori node ke sistem
}
```

## 6.7 Program Lengkap (3 File)

**DLL.h** sudah dibahas pada bagian 6.2.

**DLL.cpp** implementasi semua fungsi:

```cpp
#include "DLL.h"

void createList(List &L){
    L.first = nullptr;
    L.last = nullptr;
}

bool empty(List L){
    return (L.first == nullptr);
}

elmlist* newNode(string nama, string nim){
    elmlist* p = new elmlist;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    p->prev = nullptr;
    return p;
}

void insertLast(List &L, elmlist* p){
    if (empty(L)){
        L.first = p;
        L.last = p;
    } else {
        p->prev = L.last;
        L.last->next = p;
        L.last = p;
    }
}

void deleteFirst(List &L, elmlist* &p){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else if (L.first == L.last){
        p = L.first;
        L.first = nullptr;
        L.last = nullptr;
    } else {
        p = L.first;
        L.first = p->next;
        L.first->prev = nullptr;
        p->next = nullptr;
    }
}

void deleteLast(List &L, elmlist* &p){
    if (empty(L)){
        cout << "List kosong." << endl;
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

void showAll(List L){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else {
        elmlist* p = L.first;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->next;
        }
    }
}

void showAllReverse(List L){
    if (empty(L)){
        cout << "List kosong." << endl;
    } else {
        elmlist* p = L.last;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->prev;
        }
    }
}
```

**main.cpp** program utama bergaya menu:

```cpp
#include "DLL.h"

int main(){
    List L;
    createList(L);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Tambah data di akhir" << endl;
        cout << "2. Tampilkan data (maju)" << endl;
        cout << "3. Tampilkan data (mundur)" << endl;
        cout << "4. Hapus data pertama" << endl;
        cout << "5. Hapus data terakhir" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            string nama, nim;
            cout << "NIM: "; cin >> nim;
            cout << "Nama: "; cin >> nama;
            insertLast(L, newNode(nama, nim));
        } else if (pilih == 2){
            showAll(L);
        } else if (pilih == 3){
            showAllReverse(L);
        } else if (pilih == 4){
            elmlist* p = nullptr;
            deleteFirst(L, p);
            if (p != nullptr){
                delete p;
            }
        } else if (pilih == 5){
            elmlist* p = nullptr;
            deleteLast(L, p);
            if (p != nullptr){
                delete p;
            }
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp DLL.cpp -o main && ./main
```

Skenario uji: tambah `111 Adis`, tambah `222 Budi`, tampilkan maju, tampilkan mundur, hapus data pertama, lalu tampilkan maju.

Output program:
```
NIM: 111 - Adis
NIM: 222 - Budi
NIM: 222 - Budi
NIM: 111 - Adis
NIM: 222 - Budi
```

Tiga kelompok baris tersebut berasal dari tiga pemanggilan tampil. Dua baris pertama adalah tampilan maju (`111` lalu `222`). Dua baris berikutnya adalah tampilan mundur, dengan urutan terbalik (`222` lalu `111`). Baris terakhir adalah tampilan maju setelah node `111` dihapus, menyisakan `222` saja.

## 6.8 Latihan Tambahan Coba Sendiri

Operasi dasar (insert last, delete first/last, view maju/mundur) sudah diimplementasikan penuh di atas. Operasi berikut sengaja **belum diisi** coba kerjakan sendiri dengan gaya yang sama, lalu tambahkan prototype-nya di `DLL.h`.

### A. Insert First

Kebalikan dari insert last node baru diletakkan di **awal** list, dengan `first` sebagai pusatnya (bukan `last`).

**Sebelum** list berisi node `111`, node `222` baru belum tersambung:

```
  first/last
       |
       v
+----+----+----+
|prev|info|next|
|NULL|111 |NULL|
+----+----+----+

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|222 |NULL|
+----+----+----+
```

**Sesudah** node `222` menjadi node pertama, node `111` bergeser menjadi node terakhir:

```
     first                last
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|222 | *  |<--->| *  |111 |NULL|
+----+----+----+     +----+----+----+
```

```cpp
void insertFirst(List &L, elmlist* p){
    // TODO: isi sendiri
    // petunjuk kasus list kosong: first dan last sama-sama diisi p
    // petunjuk kasus lain (urutan penting!):
    //   1. p->next diarahkan ke L.first yang LAMA
    //   2. L.first->prev diarahkan ke p
    //   3. baru L.first dipindah ke p
}
```

Urutan langkah 1 sampai 3 tidak boleh diacak. `L.first->prev = p;` hanya benar selama `L.first` masih menunjuk node lama jika `L.first = p;` dijalankan lebih dulu, baris itu menjadi `p->prev = p`, dan node lama tidak pernah mengetahui bahwa ada node baru di depannya.

### B. Insert After

Menyisipkan node baru **tepat setelah** node yang NIM-nya dicari. Seperti pada Modul 5, node acuan (`target`) ditemukan lewat `findElm` fungsi tersebut dipakai tanpa perubahan karena hanya menyusuri `next`.

**Sebelum** list berisi node `111` dan `333`, `target` adalah node `111`, node `222` baru belum tersambung:

```
 first/target             last
       |                    |
       v                    v
+----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |333 |NULL|
+----+----+----+     +----+----+----+

       p
       |
       v
+----+----+----+
|prev|info|next|
|NULL|222 |NULL|
+----+----+----+
```

**Sesudah** node `222` tersisip di antara `111` dan `333`. Perhatikan bahwa **empat** pointer berubah: `next` milik `111`, `prev` milik `333`, serta `next` dan `prev` milik node `222` sendiri:

```
 first/target                                  last
       |                                         |
       v                                         v
+----+----+----+     +----+----+----+     +----+----+----+
|prev|info|next|     |prev|info|next|     |prev|info|next|
|NULL|111 | *  |<--->| *  |222 | *  |<--->| *  |333 |NULL|
+----+----+----+     +----+----+----+     +----+----+----+
```

```cpp
void insertAfter(List &L, string nimCari, elmlist* p){
    // TODO: isi sendiri
    // petunjuk: cari target dengan findElm(L, nimCari), lalu urutannya:
    //   1. p->next diisi target->next
    //   2. p->prev diisi target
    //   3. node setelah target (jika ada) -> prev-nya diarahkan ke p
    //      jika TIDAK ada (target adalah node terakhir), L.last dipindah ke p
    //   4. target->next diarahkan ke p
}
```

Kasus "target adalah node terakhir" membutuhkan perlakuan khusus. Pada kondisi itu `target->next` bernilai `nullptr`, sehingga tidak ada node setelah target yang `prev`-nya perlu diperbarui dan `last` harus pindah ke `p`, karena `p` sekarang menjadi node terakhir yang baru.

### C. Delete After

```cpp
void deleteAfter(List &L, string nimCari){
    // TODO: isi sendiri
    // petunjuk: cari target dengan findElm, lalu hapus = target->next
    // perhatikan tiga kasus: target tidak ketemu, tidak ada node setelah target,
    // dan node yang dihapus adalah node terakhir (last harus mundur ke target)
}
```

### D. Insert Before dan Delete Before

Insert before dan delete before adalah kebalikan dari insert after dan delete after. Pencarian tetap dilakukan lewat `findElm`, tetapi operasinya dilakukan pada node **sebelum** target, dengan memanfaatkan `target->prev`. Pointer `prev` inilah yang membuat dua operasi ini bisa dikerjakan tanpa pointer bantu tambahan hal yang tidak mungkin dilakukan pada singly list.

## 6.9 Update, View, dan Searching

Proses pencarian, update data, dan view data pada dasarnya sama dengan singly linked list. Fungsi `findElm` dari Modul 5 dapat dipakai tanpa perubahan pada doubly list, karena hanya menyusuri `next` dari `first`. Perbedaannya, doubly list memiliki pilihan tambahan: pencarian juga bisa dimulai dari `last` lewat `prev`, yang berguna jika data yang dicari diperkirakan berada di dekat ujung belakang list.

## Catatan Revisi dari Materi Sumber

- Struktur data ditulis tanpa `typedef` (`infotype`, `address`) maupun macro, memakai `mhs` dan `elmlist*` langsung, sama seperti Modul 4 dan Modul 5. `Nil` diganti `nullptr`, dan `boolean.h` diganti `bool` bawaan C++.
- Materi asli menuliskan `next` sebagai pointer ke elemen "di depannya" dan `prev` ke elemen "di belakangnya". Penjelasan itu ambigu, karena "depan" bisa berarti arah mana saja. Modul ini mengikuti definisi pada paragraf pembuka materi: `next` menunjuk elemen **sesudahnya**, `prev` menunjuk elemen **sebelumnya**.
- Langkah akhir insert after pada materi asli tertulis `R→prev = P;`. Seharusnya `R→next = P;` (node `R` menunjuk ke `P` sebagai `next`-nya), sehingga langkah tersebut diperbaiki pada petunjuk insert after di atas.
- `deleteFirst` dan `deleteLast` pada materi asli tidak menangani list dengan satu node. Pada kondisi itu `(L.first)→prev` mengakses `nullptr` dan crash, sehingga kasus khusus `L.first == L.last` ditambahkan.
- `insertFirst` dan `insertLast` pada materi asli tidak menangani list kosong. Kasus tersebut ditambahkan pada `insertLast` dan disebutkan pada petunjuk `insertFirst`.
- Fungsi dasar yang diimplementasikan penuh dibatasi pada operasi yang sama dengan Modul 4, ditambah `showAllReverse`. Insert first, insert after, delete after, insert before, dan delete before dijadikan latihan, karena polanya sama dan hanya berbeda pada pointer yang harus dirawat.
- Contoh data `int` pada materi asli diganti data mahasiswa (nama dan NIM), agar konsisten dengan modul-modul sebelumnya.
- Diagram ditulis memakai karakter ASCII polos dengan lebar kotak tetap, agar tampil lurus di berbagai editor dan perangkat.
- Pengecekan list kosong pada `insertLast`, `deleteFirst`, `deleteLast`, `showAll`, dan `showAllReverse` memakai fungsi `empty(L)`, bukan perbandingan `L.first == nullptr` langsung di tiap fungsi.