**Tujuan Praktikum:**
1. Memahami penggunaan linked list dengan pointer dan operator-operatornya dalam program
2. Memahami operasi searching sebagai dasar operasi lain pada list
3. Membuat program linked list yang memakai searching untuk insert after, delete after, dan update

## 5.1 Searching

Searching adalah operasi pencarian terhadap node tertentu di dalam list. Prosesnya mengunjungi node satu per satu dari awal, lalu berhenti begitu node yang dicari ditemukan bukan melompat langsung ke posisi tertentu seperti pada array, karena list tidak memiliki indeks, sehingga satu-satunya cara menjangkau suatu node adalah menyusuri `next` dari `first`.

Searching menjadi operasi dasar yang dipakai operasi lain. Insert after, delete after, dan update sama-sama membutuhkan alamat sebuah node sebagai titik acuan, sehingga ketiganya dimulai dengan memanggil searching terlebih dahulu. Dengan pola ini, fungsi-fungsi tersebut cukup menerima **NIM yang dicari** sebagai parameter bukan alamat node yang harus ditemukan sendiri oleh pemanggilnya.

### 5.1.1 Struktur Data (Versi Sederhana)

Pada modul ini, struktur data ditulis langsung tanpa alias (`typedef`) maupun macro. Tipe data yang dipakai disebut apa adanya `mhs` untuk data mahasiswa dan `elmlist*` untuk pointer ke node sehingga hubungan antara `info`, `next`, dan `first` bisa dibaca langsung dari kodenya tanpa perlu menerjemahkan nama alias terlebih dahulu.

```cpp
/* file: SLL.h */
#ifndef SLL_H_INCLUDED
#define SLL_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

struct mhs {
    string nama;
    string nim;
};

struct elmlist {
    mhs info;          // data mahasiswa yang disimpan node
    elmlist* next;     // pointer ke node berikutnya
};

struct List {
    elmlist* first;    // pointer ke node pertama
};

void createList(List &L);
elmlist* newNode(string nama, string nim);
void insertLast(List &L, elmlist* p);
void showAll(List L);

elmlist* findElm(List L, string nim);
void insertAfter(List &L, string nimCari, elmlist* baru);
void deleteAfter(List &L, string nimCari);
void updateData(List &L, string nimCari, string namaBaru);
int countNode(List L);

#endif
```

`SLL.h` ini merupakan kelanjutan dari `SLL.h` pada Modul 4: tiga `struct` dan empat fungsi pertama sama persis, sedangkan lima prototype di bawahnya adalah tambahan baru. Fungsi lain dari Modul 4 (`empty`, `deleteFirst`, `deleteLast`) boleh tetap dipertahankan di file yang sama tidak ada yang bentrok, karena semuanya memakai struktur data yang sama.

Tiga `struct` di atas tersusun bertingkat: `mhs` adalah data, `elmlist` membungkus data itu bersama pointer `next` menjadi satu node, dan `List` hanya menyimpan pointer `first` ke node pertama. Pemisahan ini dipertahankan bukan digabung jadi satu struct agar isi data (`mhs`) bisa berubah tanpa memengaruhi cara node saling tersambung.

Bentuk list dengan dua node, nilai di kolom `info` diwakili NIM:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     | 111  |  *   |     | 222  |  *   |
               +------+------+     +------+------+
```

Tanda `*` pada kolom `next` berarti "berisi alamat node berikutnya", ditunjukkan oleh anak panah.

### 5.1.2 Fungsi Dasar dari Modul Sebelumnya

Empat fungsi berikut sudah dikenal dari Modul 4 dan dipakai ulang tanpa perubahan konsep, hanya ditulis dengan gaya sederhana:

```cpp
void createList(List &L){
    L.first = nullptr;
}

elmlist* newNode(string nama, string nim){
    elmlist* p = new elmlist;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    return p;
}

void insertLast(List &L, elmlist* p){
    if (L.first == nullptr){
        L.first = p;
    } else {
        elmlist* x = L.first;
        while (x->next != nullptr){
            x = x->next;
        }
        x->next = p;
    }
}

void showAll(List L){
    elmlist* p = L.first;
    if (p == nullptr){
        cout << "List kosong." << endl;
    }
    while (p != nullptr){
        cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
        p = p->next;
    }
}
```

Penulisan `p->info.nama` memakai dua operator berbeda dengan alasan yang berbeda pula: `->` dipakai karena `p` adalah **pointer** ke node, sedangkan `.` dipakai karena `info` adalah **struct `mhs` biasa** yang berada di dalam node. Jadi urutannya bukan acak panah "membuka" pointer menuju node, titik "masuk" ke field di dalam struct.

### 5.1.3 Fungsi Searching `findElm`

```cpp
elmlist* findElm(List L, string nim){
    elmlist* cari = L.first;
    while (cari != nullptr){
        if (cari->info.nim == nim){
            return cari;      // ketemu -> kembalikan alamat node
        }
        cari = cari->next;    // belum cocok -> pindah ke node berikutnya
    }
    return nullptr;           // sampai ujung list dan tidak ketemu
}
```

Fungsi ini mengembalikan **alamat node** yang cocok, atau `nullptr` jika tidak ada. Nilai kembalian berupa alamat bukan sekadar `true`/`false` karena pemanggil biasanya membutuhkan node itu untuk operasi berikutnya (menyisipkan setelahnya, menghapus setelahnya, atau mengubah isinya), sehingga satu pencarian cukup untuk keduanya: mengetahui keberadaan node sekaligus mendapatkan akses ke node tersebut.

Visualisasi pencarian NIM `222` pada list berisi node `111` dan `222`. Pointer `cari` mulai dari `first`:

**Langkah 1** `cari` menunjuk node pertama, NIM `111` tidak sama dengan `222`, sehingga `cari` pindah ke node berikutnya:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     | 111  |  *   |     | 222  |  *   |
               +------+------+     +------+------+
                    ^
                   cari
```

**Langkah 2** `cari = cari->next;` dijalankan, sekarang `cari` menunjuk node kedua. NIM `222` cocok, sehingga fungsi langsung `return cari;`:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     | 111  |  *   |     | 222  |  *   |
               +------+------+     +------+------+
                                        ^
                                       cari
```

Jika NIM yang dicari tidak ada, `cari` terus bergeser sampai bernilai `nullptr` (melewati node terakhir), perulangan berhenti, dan fungsi mengembalikan `nullptr`.

## 5.2 Insert After

Insert after menyisipkan node baru **tepat setelah** node yang NIM-nya dicari. Node acuan ditemukan lewat `findElm`, bukan lewat parameter alamat yang diberikan dari luar sehingga pemanggil cukup menyebutkan NIM, dan fungsi ini yang bertugas mencari posisinya.

```cpp
void insertAfter(List &L, string nimCari, elmlist* baru){
    elmlist* target = findElm(L, nimCari);

    if (target == nullptr){
        cout << "NIM " << nimCari << " tidak ditemukan." << endl;
    } else {
        baru->next = target->next;   // baru menunjuk ke node setelah target
        target->next = baru;          // target diarahkan ke baru
    }
}
```

Visualisasi untuk `insertAfter(L, "111", baru)`, dengan `baru` berisi NIM `333`. Hasil `findElm` adalah node `111`, disebut `target`:

**Sebelum** node `333` sudah dibuat tetapi belum tersambung ke list:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     | 111  |  *   |     | 222  |  *   |
               +------+------+     +------+------+
                    ^
                  target

+------+------+
| info | next |---> NULL     <- node baru
| 333  |  *   |
+------+------+
```

**Sesudah** `baru->next = target->next;` dijalankan dulu, sehingga node `333` menunjuk ke node `222`. Setelah itu `target->next = baru;` mengarahkan node `111` ke node `333`:

```
+--------+     +------+------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---->| info | next |---> NULL
+--------+     | 111  |  *   |     | 333  |  *   |     | 222  |  *   |
               +------+------+     +------+------+     +------+------+
                    ^
                  target
```

Urutan dua baris di dalam `else` tidak boleh dibalik. Jika `target->next = baru;` dijalankan lebih dulu, node `111` sudah tidak lagi menyimpan alamat node `222`, sehingga `baru->next = target->next;` justru membuat `baru` menunjuk ke dirinya sendiri dan node `222` beserta seluruh sisa list setelahnya terputus dari list tanpa ada pointer yang menunjuknya.

Pengecekan `target == nullptr` juga wajib dilakukan sebelum `target->next` dipakai. Tanpa pengecekan itu, NIM yang tidak ada di list menghasilkan `nullptr`, dan mengakses `nullptr->next` membuat program berhenti mendadak (*crash*).

## 5.3 Delete After

Delete after menghapus node yang berada **tepat setelah** node dengan NIM yang dicari. Node acuan tetap ditemukan lewat `findElm`, lalu node di sebelahnya yang dilepas dari list.

```cpp
void deleteAfter(List &L, string nimCari){
    elmlist* target = findElm(L, nimCari);

    if (target == nullptr){
        cout << "NIM " << nimCari << " tidak ditemukan." << endl;
    } else if (target->next == nullptr){
        cout << "Tidak ada node setelah NIM " << nimCari << "." << endl;
    } else {
        elmlist* hapus = target->next;   // simpan dulu node yang mau dihapus
        target->next = hapus->next;       // target melompati node hapus
        delete hapus;                      // bebaskan memori node hapus
    }
}
```

Visualisasi untuk `deleteAfter(L, "111")` pada list berisi tiga node. `target` adalah node `111`, sedangkan node yang akan dihapus adalah node `222`:

**Sebelum:**

```
+--------+     +------+------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---->| info | next |---> NULL
+--------+     | 111  |  *   |     | 222  |  *   |     | 333  |  *   |
               +------+------+     +------+------+     +------+------+
                    ^                   ^
                  target              hapus
```

**Sesudah** `target->next = hapus->next;` membuat node `111` langsung menunjuk node `333`, sehingga node `222` terlewati:

```
+--------+     +------+------+                         +------+------+
| first  |---->| info | next |------------------------>| info | next |---> NULL
+--------+     | 111  |  *   |                         | 333  |  *   |
               +------+------+                         +------+------+
                    ^
                  target

+--------+     +------+------+
| hapus  |---->| info | next |---> (sudah terlepas dari list)
+--------+     | 222  |  *   |
               +------+------+
```

Node yang dihapus perlu disimpan di `hapus` **sebelum** `target->next` diubah. Alasannya, begitu `target->next` diarahkan ke node `333`, tidak ada lagi pointer di list yang menyimpan alamat node `222` sehingga tanpa variabel `hapus`, node tersebut tidak bisa dijangkau lagi untuk dibebaskan dengan `delete`, dan memorinya bocor (*memory leak*).

Ada dua kondisi khusus yang ditangani terpisah: NIM acuan tidak ditemukan, dan NIM acuan ditemukan tetapi node itu adalah node terakhir. Pada kondisi kedua `target->next` bernilai `nullptr`, sehingga tidak ada node setelahnya yang bisa dihapus dan memanggil `hapus->next` pada `nullptr` akan menyebabkan crash.

## 5.4 Update

Update mengubah isi data node yang NIM-nya dicari. Pola kerjanya sama: cari dulu lewat `findElm`, baru ubah isinya.

```cpp
void updateData(List &L, string nimCari, string namaBaru){
    elmlist* target = findElm(L, nimCari);

    if (target == nullptr){
        cout << "NIM " << nimCari << " tidak ditemukan." << endl;
    } else {
        target->info.nama = namaBaru;
    }
}
```

Yang diubah hanya field `nama`, bukan `nim` karena NIM berperan sebagai kunci pencarian, sehingga mengubahnya di tengah operasi berisiko membuat node tidak lagi bisa ditemukan dengan NIM yang semula dipakai pemanggil.

Satu fungsi pendukung lagi dipakai untuk menghitung banyaknya node:

```cpp
int countNode(List L){
    int jumlah = 0;
    elmlist* p = L.first;
    while (p != nullptr){
        jumlah++;
        p = p->next;
    }
    return jumlah;
}
```

## 5.5 Program Lengkap (3 File)

**SLL.h** sudah dibahas pada bagian 5.1.1.

**SLL.cpp** gabungan seluruh fungsi:

```cpp
#include "SLL.h"

void createList(List &L){
    L.first = nullptr;
}

elmlist* newNode(string nama, string nim){
    elmlist* p = new elmlist;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    return p;
}

void insertLast(List &L, elmlist* p){
    if (L.first == nullptr){
        L.first = p;
    } else {
        elmlist* x = L.first;
        while (x->next != nullptr){
            x = x->next;
        }
        x->next = p;
    }
}

void showAll(List L){
    elmlist* p = L.first;
    if (p == nullptr){
        cout << "List kosong." << endl;
    }
    while (p != nullptr){
        cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
        p = p->next;
    }
}

elmlist* findElm(List L, string nim){
    elmlist* cari = L.first;
    while (cari != nullptr){
        if (cari->info.nim == nim){
            return cari;
        }
        cari = cari->next;
    }
    return nullptr;
}

void insertAfter(List &L, string nimCari, elmlist* baru){
    elmlist* target = findElm(L, nimCari);
    if (target == nullptr){
        cout << "NIM " << nimCari << " tidak ditemukan." << endl;
    } else {
        baru->next = target->next;
        target->next = baru;
    }
}

void deleteAfter(List &L, string nimCari){
    elmlist* target = findElm(L, nimCari);
    if (target == nullptr){
        cout << "NIM " << nimCari << " tidak ditemukan." << endl;
    } else if (target->next == nullptr){
        cout << "Tidak ada node setelah NIM " << nimCari << "." << endl;
    } else {
        elmlist* hapus = target->next;
        target->next = hapus->next;
        delete hapus;
    }
}

void updateData(List &L, string nimCari, string namaBaru){
    elmlist* target = findElm(L, nimCari);
    if (target == nullptr){
        cout << "NIM " << nimCari << " tidak ditemukan." << endl;
    } else {
        target->info.nama = namaBaru;
    }
}

int countNode(List L){
    int jumlah = 0;
    elmlist* p = L.first;
    while (p != nullptr){
        jumlah++;
        p = p->next;
    }
    return jumlah;
}
```

**main.cpp** program utama bergaya menu:

```cpp
#include "SLL.h"

int main(){
    List L;
    createList(L);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Tambah data di akhir" << endl;
        cout << "2. Tampilkan semua data" << endl;
        cout << "3. Cari data berdasarkan NIM" << endl;
        cout << "4. Sisipkan data setelah NIM tertentu" << endl;
        cout << "5. Hapus data setelah NIM tertentu" << endl;
        cout << "6. Ubah nama berdasarkan NIM" << endl;
        cout << "7. Hitung jumlah data" << endl;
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
            string nim;
            cout << "NIM yang dicari: "; cin >> nim;
            elmlist* hasil = findElm(L, nim);
            if (hasil != nullptr){
                cout << "Ditemukan: " << hasil->info.nama << endl;
            } else {
                cout << "NIM tidak ditemukan." << endl;
            }
        } else if (pilih == 4){
            string nimCari, nama, nim;
            cout << "Sisipkan setelah NIM: "; cin >> nimCari;
            cout << "NIM baru: "; cin >> nim;
            cout << "Nama baru: "; cin >> nama;
            insertAfter(L, nimCari, newNode(nama, nim));
        } else if (pilih == 5){
            string nimCari;
            cout << "Hapus data setelah NIM: "; cin >> nimCari;
            deleteAfter(L, nimCari);
        } else if (pilih == 6){
            string nimCari, namaBaru;
            cout << "NIM yang diubah: "; cin >> nimCari;
            cout << "Nama baru: "; cin >> namaBaru;
            updateData(L, nimCari, namaBaru);
        } else if (pilih == 7){
            cout << "Jumlah data: " << countNode(L) << endl;
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp SLL.cpp -o main && ./main
```

Skenario uji: tambah `111 Adis`, tambah `222 Budi`, lalu sisipkan `333 Citra` setelah NIM `111`, kemudian tampilkan semua data.

Output program:
```
NIM: 111 - Adis
NIM: 333 - Citra
NIM: 222 - Budi
```

Urutan akhirnya `111 → 333 → 222`, bukan `111 → 222 → 333`, karena `333` disisipkan di antara dua node yang sudah ada bukan ditambahkan di ujung seperti pada `insertLast`.

## 5.6 Latihan

1. Buat `SLL.h`, `SLL.cpp`, dan `main.cpp` seperti pada bagian 5.5 beserta seluruh fungsinya, lalu isi list dengan lima data mahasiswa berbeda memakai `insertLast`, kemudian tampilkan dengan `showAll`.
2. Cari mahasiswa dengan NIM tertentu memakai `findElm`. Jika ketemu, tampilkan nama dan NIM-nya; jika tidak, tampilkan pesan bahwa data tidak ditemukan.
3. Hitung jumlah seluruh node pada list memakai `countNode`, lalu cocokkan hasilnya dengan jumlah data yang dimasukkan pada nomor 1.
4. Uji `insertAfter`, `deleteAfter`, dan `updateData` pada list dari nomor 1, dengan skenario berikut. Sebelum menjalankan, gambar dulu list di kertas pada tiap langkah, lalu cocokkan hasil `showAll` dengan gambar tersebut:
   - sisipkan satu data setelah node pertama
   - sisipkan satu data setelah node terakhir
   - hapus node setelah node pertama
   - hapus node setelah node terakhir apa yang tampil, dan mengapa program tidak crash?
   - ubah nama pada salah satu NIM, lalu cek hasilnya

### Coba Sendiri (Tantangan)

Dua fungsi berikut sengaja belum diisi. Keduanya mengikuti pola yang sama cari dulu, baru ubah pointer tetapi memerlukan satu langkah tambahan dibanding fungsi-fungsi di atas.

```cpp
void insertFirst(List &L, elmlist* p){
    // TODO: isi sendiri
    // petunjuk: p->next diarahkan ke L.first yang LAMA dulu,
    // baru kemudian L.first dialihkan ke p
}

void deleteByNim(List &L, string nim){
    // TODO: isi sendiri
    // petunjuk: ada dua kasus berbeda
    // (1) node yang dihapus adalah node pertama (L.first harus dipindah)
    // (2) node yang dihapus berada di tengah/akhir
    //     (perlu node SEBELUM-nya; singly list tidak punya pointer mundur,
    //     sehingga node sebelumnya harus dicari lewat penelusuran dari first)
}
```

Fungsi `deleteByNim` lebih menantang daripada `deleteAfter` karena node yang dihapus **adalah** node hasil pencarian itu sendiri, bukan node di sebelahnya. Akibatnya, node sebelumnya harus ikut dilacak selama pencarian berjalan dan hal inilah yang membuat operasi `deleteAfter` lebih mudah dikerjakan pada singly linked list.
