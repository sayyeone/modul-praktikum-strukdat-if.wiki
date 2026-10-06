# Modul 4 Singly Linked List (Bagian Pertama)

**Tujuan Praktikum:**
1. Memahami penggunaan linked list dengan pointer dan operator-operatornya dalam program
2. Memahami operasi-operasi dasar dalam linked list
3. Membuat program menggunakan linked list dengan prototype yang ada

## 4.1 Linked List dengan Pointer

Linked list (sering disebut *list* saja) adalah struktur data berupa serangkaian elemen yang saling berkait, bersifat fleksibel karena bisa tumbuh dan mengerut sesuai kebutuhan berbeda dari array yang ukurannya harus ditentukan di awal dan tetap sepanjang program berjalan. Data yang disimpan bisa berupa data tunggal (misalnya satu variabel string) atau data majemuk (record dengan beberapa field, misalnya data mahasiswa berisi NIM dan nama).

Linked list bisa diimplementasikan dengan array maupun pointer, tetapi pointer yang dipilih karena beberapa alasan:

1. Array bersifat statis, sedangkan pointer bersifat dinamis ukurannya menyesuaikan kebutuhan saat program berjalan
2. Elemen pada linked list saling bergandengan (berhubungan), sehingga lebih alami direpresentasikan lewat pointer yang memang dirancang untuk "menunjuk" ke lokasi lain
3. Sifat list yang fleksibel lebih cocok dengan pointer yang bisa dialokasikan dan dibebaskan kapan saja bukan dengan array yang ukurannya kaku
4. Array lebih cocok untuk kumpulan data yang jumlah maksimumnya sudah diketahui sejak awal, sedangkan linked list justru dipakai ketika jumlah data tidak bisa dipastikan di awal

Pengaksesan elemen linked list lewat pointer memakai operator panah (`->`), bukan tanda titik (`.`) karena yang diakses bukan struct secara langsung, melainkan struct yang ditunjuk oleh sebuah pointer, sehingga perlu "dibuka" dulu alamatnya sebelum field di dalamnya bisa dijangkau. Supaya penulisan `->` yang berulang-ulang tidak membuat kode sulit dibaca, umum dipakai *macro* sebagai singkatan pola ini dipakai konsisten sepanjang modul ini:

```cpp
#define first(L) L.first
#define nil NULL
#define next(P) P->next
#define info(P) P->info
```

Dengan macro di atas, `L.first` cukup ditulis `first(L)`, dan `P->next` cukup ditulis `next(P)` bukan sekadar mempersingkat ketikan, melainkan membuat kode lebih dekat dengan notasi algoritma (`first(L)`, `next(P)`) yang biasa dipakai saat merancang pseudocode, sehingga terjemahan dari algoritma ke C++ jadi lebih langsung.

Beberapa model ADT linked list yang akan dipelajari: Singly Linked List, Doubly Linked List, Circular Linked List, Multi Linked List, Stack, Queue, Tree, dan Graph masing-masing memiliki karakteristik berbeda sesuai kebutuhan pemakaiannya.

Secara umum, operasi-operasi dasar ADT pada linked list meliputi: penciptaan/inisialisasi list (*Create*), penyisipan elemen (*Insert*), penghapusan elemen (*Delete*), penelusuran dan penampilan elemen (*View*), pencarian elemen (*Searching*), dan pengubahan isi elemen (*Update*).

## 4.2 Singly Linked List

Singly linked list adalah model linked list yang hanya memiliki satu arah pointer setiap elemen hanya tahu elemen berikutnya, tidak tahu elemen sebelumnya. Setiap elemen (*node*) terdiri dari dua bagian:

```
+------+------+
| info | next |
+------+------+
```

- **info** data utama yang disimpan node tersebut
- **next** penunjuk (pointer) ke node berikutnya dalam list, berfungsi sebagai *successor*

Sifat singly linked list:
1. Hanya memerlukan satu pointer per node (`next`)
2. Node terakhir menunjuk ke `nil`/`NULL`, kecuali pada list circular
3. Hanya bisa dibaca maju (dari awal ke akhir), tidak bisa mundur
4. Pencarian dilakukan secara sekuensial jika data tidak terurut
5. Lebih mudah melakukan penyisipan/penghapusan di tengah list dibanding array, karena tidak perlu menggeser elemen lain

Istilah-istilah penting:
- **first/head** pointer pada list yang menunjuk ke elemen pertama
- **next** pointer pada tiap node, menunjuk ke elemen setelahnya
- **nil/NULL** penanda "tidak menunjuk ke mana-mana", dipakai sebagai tanda akhir list
- **node/simpul/elemen** satu unit penyimpanan data dalam list

List kosong `first` langsung menunjuk `nil`:

```
+--------+
| first  |----> NULL
+--------+
```

List berisi 2 elemen (node A dan node B), saling terhubung lewat `next`, node terakhir menunjuk `NULL`:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |
               +------+------+     +------+------+
```

Catatan membaca diagram: tanda `*` di kolom `next` berarti "berisi alamat ke node berikutnya" (ditunjukkan oleh anak panah `--->`), bukan nilai `*` secara harfiah. Semua diagram pada modul ini mengikuti pola yang sama kotak kiri (`info`) berisi data, kotak kanan (`next`) berisi panah ke node berikutnya.

### Deklarasi Struktur Data

Contoh kasus yang dipakai sepanjang modul ini adalah ADT list untuk menyimpan data **mahasiswa** (NIM dan nama) mengikuti kasus yang sudah dipakai sejak Modul 3, sehingga alur antar modul tetap nyambung.

```cpp
/* file: SLL.h */
#ifndef SLL_H_INCLUDED
#define SLL_H_INCLUDED

#include <iostream>
using namespace std;

#define first(L) L.first
#define nil NULL
#define next(P) P->next
#define info(P) P->info

struct mahasiswa {
    string nim;    // nomor induk mahasiswa
    string nama;   // nama mahasiswa
};

typedef mahasiswa infotype;         // alias tipe data yang disimpan list
typedef struct ElmtMhs *address;    // alias pointer ke elemen

struct ElmtMhs {
    infotype info;   // data yang disimpan
    address next;     // pointer ke elemen berikutnya
};

struct List {
    address first;   // pointer ke elemen pertama
};

#endif
```

Pola `typedef mahasiswa infotype` dipakai agar seluruh operasi list (insert, delete, dst.) cukup merujuk ke `infotype`, bukan ke `mahasiswa` secara langsung sehingga jika suatu saat tipe data yang disimpan berubah (misalnya ditambah field nilai), cukup ubah struct `mahasiswa` dan `typedef`-nya, tanpa menyentuh fungsi-fungsi list yang lain sama sekali.

### Prototype Fungsi

```cpp
void createNewList(List &L);
void insertLast(List &L, address p);
void deleteFirst(List &L, address &p);
void deleteLast(List &L, address &p);
bool empty(List L);
infotype newMahasiswa(string nim, string nama);
address newElementList(infotype m);
void showAllMahasiswa(List L);
```

## 4.2.1 Pembentukan Komponen-Komponen List

**A. Pembentukan List `createNewList`**

```cpp
void createNewList(List &L){
    first(L) = nil;
}
```

Fungsi ini mengeset `first` menjadi `nil`, menandakan list dalam keadaan kosong langkah ini wajib dilakukan sebelum list dipakai, karena tanpa inisialisasi ini, `first(L)` akan berisi alamat memori acak (bukan benar-benar kosong), sehingga operasi berikutnya seperti pengecekan list kosong bisa salah membaca kondisinya.

**B. Pengecekan List `empty`**

```cpp
bool empty(List L){
    return (first(L) == nil);
}
```

**C. Pembuatan Elemen Baru `newMahasiswa` dan `newElementList`**

```cpp
infotype newMahasiswa(string nim, string nama){
    infotype m;
    m.nim = nim;
    m.nama = nama;
    return m;
}

address newElementList(infotype m){
    address p;
    p = new ElmtMhs;   // alokasi memori untuk node baru
    info(p) = m;
    next(p) = nil;
    return p;
}
```

Dua fungsi ini sengaja dipisah `newMahasiswa` hanya membentuk *data*-nya (`infotype`), sedangkan `newElementList` membungkus data itu ke dalam *node* list (`address`) sekaligus mengalokasikan memorinya. Pemisahan ini membuat `newMahasiswa` bisa dipakai ulang di konteks lain yang tidak melibatkan list sama sekali misalnya untuk sekadar membuat satu data mahasiswa tanpa langsung memasukkannya ke list.

## 4.2.2 Insert

### Insert Last

Memasukkan elemen baru di **akhir** list node terakhir yang sebelumnya menunjuk `NULL` diarahkan ke node baru, dan node baru itulah yang menunjuk `NULL`.

**Sebelum** list berisi node A dan node B. Pointer bantu `x` menyusuri list mulai dari `first` sampai berhenti di node B (karena `next` milik B bernilai `NULL`). Node `p` sudah dialokasikan tapi belum tersambung ke list:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |   <- x berhenti di sini
               +------+------+     +------+------+

+------+------+
| info | next |---> NULL     <- node p (baru, belum tersambung)
|  p   |  *   |
+------+------+
```

**Sesudah** baris kode `next(x) = p;` dijalankan, sehingga node B diarahkan ke node p, dan node p menjadi elemen akhir yang baru:

```
+--------+     +------+------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |     |  p   |  *   |
               +------+------+     +------+------+     +------+------+
```

```cpp
void insertLast(List &L, address p){
    address x;

    if (first(L) == nil){
        first(L) = p;   // list kosong -> elemen baru langsung jadi elemen pertama
    } else {
        x = first(L);
        while (next(x) != nil){   // menyusuri sampai menemukan elemen terakhir
            x = next(x);
        }
        next(x) = p;   // elemen terakhir diarahkan ke elemen baru
    }
}
```

Pengecekan `if (first(L) == nil)` di awal diperlukan sebagai kasus khusus karena jika list masih kosong, tidak ada elemen terakhir yang bisa dicari lewat perulangan `while`, sehingga elemen baru harus langsung dijadikan `first`, bukan disambungkan lewat `next` milik elemen lain yang sebenarnya tidak ada.

## 4.2.3 View (Menampilkan Isi List)

```cpp
void showAllMahasiswa(List L){
    address p;

    if (!empty(L)){
        p = first(L);
        while (p != nil){
            cout << "NIM: " << info(p).nim << " - " << info(p).nama << endl;
            p = next(p);
        }
    } else {
        cout << "Tidak ada data mahasiswa yang dapat ditampilkan." << endl;
    }
}
```

Penelusuran dilakukan dengan pointer bantu `p` yang bergerak dari `first` menuju `nil`, bukan dengan memodifikasi `L.first` secara langsung karena jika `first(L)` sendiri yang digeser-geser untuk menelusuri list, posisi elemen pertama yang asli akan hilang begitu penelusuran selesai, sehingga list tidak bisa diakses lagi dari awal.

## 4.3 Delete

### Delete First

Mengambil elemen pertama `first` dialihkan ke node kedua, node pertama lama dilepas lewat pointer `p`.

**Sebelum** list berisi node A dan node B:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |
               +------+------+     +------+------+
```

**Sesudah** `p = first(L);` lalu `first(L) = next(p);` dijalankan. Pointer `p` sekarang menunjuk node A yang sudah terlepas dari list, dan `first` sudah pindah ke node B:

```
+--------+     +------+------+
| first  |---->| info | next |---> NULL
+--------+     |  B   |  *   |
               +------+------+

+--------+     +------+------+
|   p    |---->| info | next |---> NULL    <- node A, terpisah dari list
+--------+     |  A   |  *   |
               +------+------+
```

```cpp
void deleteFirst(List &L, address &p){
    if (first(L) == nil){
        cout << "List mahasiswa kosong" << endl;
    } else {
        p = first(L);
        first(L) = next(p);
    }
}
```

### Delete Last

Mengambil elemen terakhir memerlukan dua pointer bantu: `p` yang berhenti di elemen terakhir, dan `q` yang berhenti di elemen sebelumnya.

**Sebelum** `p` menyusuri list sampai berhenti di node B (karena `next` milik B bernilai `NULL`), sementara `q` berhenti satu langkah sebelumnya, di node A:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |
               +------+------+     +------+------+
                    ^                   ^
                    q                   p
```

**Sesudah** `next(q) = nil;` dijalankan, sehingga node A menjadi elemen akhir yang baru, dan node B terlepas lewat pointer `p`:

```
+--------+     +------+------+
| first  |---->| info | next |---> NULL
+--------+     |  A   |  *   |
               +------+------+

+--------+     +------+------+
|   p    |---->| info | next |---> NULL    <- node B, terpisah dari list
+--------+     |  B   |  *   |
               +------+------+
```

```cpp
void deleteLast(List &L, address &p){
    if (first(L) == nil){
        cout << "List mahasiswa kosong" << endl;
    } else {
        if (next(first(L)) == nil){
            p = first(L);     // hanya ada satu elemen -> hapus elemen itu langsung
            first(L) = nil;
        } else {
            address q;
            p = first(L);
            while (next(p) != nil){
                q = p;
                p = next(p);   // menyusuri sampai p berhenti di elemen terakhir
            }
            next(q) = nil;     // elemen sebelum p menjadi elemen akhir yang baru
        }
    }
}
```

Kasus "hanya ada satu elemen" (`next(first(L)) == nil`) ditangani terpisah dari kasus umum sebab pada kondisi ini, tidak ada elemen `q` (elemen sebelum elemen terakhir) yang bisa dicari lewat perulangan, karena elemen pertama sekaligus adalah elemen terakhir. Tanpa pengecekan ini, perulangan `while (next(p) != nil)` tidak akan pernah berjalan sama sekali (karena langsung `nil`) dan `q` akan dipakai dalam keadaan belum terisi.

## 4.4 Latihan: Implementasi Lengkap (3 File)

Berikut penerapan lengkap struktur file `.h` / `.cpp` / `main.cpp`, dengan operasi dasar: buat list baru, tambah elemen di akhir, hapus elemen di akhir, dan tampilkan isi list.

**SLL.h** sudah dibahas pada bagian 4.2 (deklarasi struktur dan prototype fungsi).

**SLL.cpp** implementasi fungsi, menggabungkan semua fungsi dasar yang sudah dibahas:

```cpp
#include "SLL.h"

void createNewList(List &L){
    first(L) = nil;
}

bool empty(List L){
    return (first(L) == nil);
}

infotype newMahasiswa(string nim, string nama){
    infotype m;
    m.nim = nim;
    m.nama = nama;
    return m;
}

address newElementList(infotype m){
    address p;
    p = new ElmtMhs;
    info(p) = m;
    next(p) = nil;
    return p;
}

void insertLast(List &L, address p){
    address x;
    if (first(L) == nil){
        first(L) = p;
    } else {
        x = first(L);
        while (next(x) != nil){
            x = next(x);
        }
        next(x) = p;
    }
}

void deleteFirst(List &L, address &p){
    if (first(L) == nil){
        cout << "List mahasiswa kosong" << endl;
    } else {
        p = first(L);
        first(L) = next(p);
    }
}

void deleteLast(List &L, address &p){
    if (first(L) == nil){
        cout << "List mahasiswa kosong" << endl;
    } else {
        if (next(first(L)) == nil){
            p = first(L);
            first(L) = nil;
        } else {
            address q;
            p = first(L);
            while (next(p) != nil){
                q = p;
                p = next(p);
            }
            next(q) = nil;
        }
    }
}

void showAllMahasiswa(List L){
    address p;
    if (!empty(L)){
        p = first(L);
        while (p != nil){
            cout << "NIM: " << info(p).nim << " - " << info(p).nama << endl;
            p = next(p);
        }
    } else {
        cout << "Tidak ada data mahasiswa yang dapat ditampilkan." << endl;
    }
}
```

**main.cpp** program utama bergaya menu, memanfaatkan keempat operasi dasar di atas:

```cpp
#include "SLL.h"

int main(){
    List mhs;
    createNewList(mhs);

    bool status = false;
    int choice;

    while (!status){
        cout << "Menu" << endl;
        cout << "1. Tambah data mahasiswa" << endl;
        cout << "2. Tampilkan semua data mahasiswa" << endl;
        cout << "3. Hapus data mahasiswa terakhir" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> choice;

        switch (choice){
            case 1: {
                string nim, nama;
                cout << "NIM: "; cin >> nim;
                cout << "Nama: "; cin >> nama;
                address p = newElementList(newMahasiswa(nim, nama));
                insertLast(mhs, p);
                break;
            }
            case 2:
                showAllMahasiswa(mhs);
                break;
            case 3: {
                address p;
                deleteLast(mhs, p);
                break;
            }
            case 0:
                status = true;
                break;
            default:
                cout << "Angka yang diinput salah, harap inputkan kembali" << endl;
        }
        cout << endl;
    }
    return 0;
}
```

Perintah untuk mengompilasi dan menjalankan program:

```
g++ main.cpp SLL.cpp -o main && ./main
```

`SLL.cpp` tidak perlu disertakan secara manual lewat `#include` di `main.cpp` sebab `main.cpp` hanya meng-*include* `SLL.h` untuk mengetahui *signature* fungsinya, sedangkan isi implementasi aslinya disambungkan oleh linker saat proses compile, sesuai perintah `g++ main.cpp SLL.cpp -o main` yang mengompilasi kedua file sekaligus.

## 4.5 Catatan Lanjutan

Operasi lain seperti **Insert After**, **Delete After**, dan **Update** mengikuti prinsip yang sama mengarahkan ulang pointer `next` tanpa kehilangan akses ke sisa list namun memerlukan penelusuran ke posisi tertentu terlebih dahulu (bukan selalu ke awal/akhir list seperti pada operasi dasar di atas). Bagian ini dibahas lebih lanjut pada Modul 5.

## 4.6 Latihan Tambahan Coba Sendiri

Operasi dasar (insert last, delete first/last, view) sudah diimplementasikan penuh di atas. Operasi berikut sengaja **belum diisi** coba implementasikan sendiri sebagai latihan, memakai pola macro (`first(L)`, `next(P)`, `info(P)`, `nil`) yang sama seperti fungsi-fungsi sebelumnya.

### A. Insert First

Kebalikan dari insert last elemen baru diletakkan di **awal** list, bukan di akhir.

**Sebelum** list berisi node A dan node B, node p baru belum tersambung:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |
               +------+------+     +------+------+

+------+------+
| info | next |---> NULL    <- node p (baru, belum tersambung)
|  p   |  *   |
+------+------+
```

**Sesudah** `next(p) = first(L);` dijalankan dulu (p menunjuk ke node A yang lama), baru `first(L) = p;` (first dialihkan ke p):

```
+--------+     +------+------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---->| info | next |---> NULL
+--------+     |  p   |  *   |     |  A   |  *   |     |  B   |  *   |
               +------+------+     +------+------+     +------+------+
```

```cpp
void insertFirst(List &L, address &p){
    // TODO: isi sendiri
    // petunjuk: arahkan next(p) ke first(L) yang LAMA dulu,
    // baru kemudian first(L) dialihkan ke p
}
```

Ingat urutannya tidak boleh dibalik jika `first(L)` diperbarui duluan sebelum `next(p)` diisi, list lama akan terputus dan tidak bisa diakses lagi.

### B. Insert After

Menyisipkan elemen baru setelah node tertentu, ditunjuk oleh pointer `prec` (singkatan dari *predecessor*).

**Sebelum** `prec` menunjuk node A, node p baru belum tersambung:

```
+--------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |
               +------+------+     +------+------+
                    ^
                   prec

+------+------+
| info | next |---> NULL    <- node p (baru, belum tersambung)
|  p   |  *   |
+------+------+
```

**Sesudah** `next(p) = next(prec);` dijalankan dulu (p "mencuri" tujuan lama prec), baru `next(prec) = p;` (prec diarahkan ke p):

```
+--------+     +------+------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  p   |  *   |     |  B   |  *   |
               +------+------+     +------+------+     +------+------+
                    ^
                   prec
```

```cpp
void insertAfter(List &L, address p, address prec){
    // TODO: isi sendiri
    // petunjuk: p harus "mencuri" next milik prec terlebih dahulu,
    // baru kemudian prec diarahkan ke p
}
```

Coba gambar dulu di kertas sebelum menulis kode posisi awal, posisi tengah proses (saat hanya satu pointer yang sudah diubah), dan posisi akhir. Kesalahan paling umum di sini adalah mengubah `next(prec)` terlebih dahulu sebelum `next(p)` sempat menyimpan nilai lamanya.

### C. Delete After

Menghapus node yang berada tepat setelah node tertentu yang ditunjuk `prec`.

**Sebelum** list berisi 3 node agar node yang dihapus dan sisanya terlihat jelas. `prec` menunjuk node A, target hapus adalah node B:

```
+--------+     +------+------+     +------+------+     +------+------+
| first  |---->| info | next |---->| info | next |---->| info | next |---> NULL
+--------+     |  A   |  *   |     |  B   |  *   |     |  C   |  *   |
               +------+------+     +------+------+     +------+------+
                    ^
                   prec
```

**Sesudah** `p = next(prec);` dijalankan dulu (simpan node B lewat p), baru `next(prec) = next(p);` (prec dilompatkan langsung ke node C):

```
+--------+     +------+------+                       +------+------+
| first  |---->| info | next |---------------------->| info | next |---> NULL
+--------+     |  A   |  *   |                        |  C   |  *   |
               +------+------+                        +------+------+
                    ^
                   prec

+--------+     +------+------+
|   p    |---->| info | next |---> NULL    <- node B, terpisah dari list
+--------+     |  B   |  *   |
               +------+------+
```

```cpp
void deleteAfter(List &L, address prec, address &p){
    // TODO: isi sendiri
    // petunjuk: simpan dulu node yang mau dihapus ke p (yaitu next(prec)),
    // baru kemudian prec dilompatkan ke next milik node yang dihapus
}
```

### D. Dealokasi dan Hapus Semua

```cpp
void dealokasi(address &p){
    // TODO: isi sendiri
    // petunjuk: gunakan delete p; lalu set p menjadi nil
    // agar pointer tidak menunjuk ke memori yang sudah dibebaskan (dangling pointer)
}

void delAll(List &L){
    // TODO: isi sendiri
    // petunjuk: panggil deleteFirst() berulang kali dengan perulangan
    // selama list belum kosong, dealokasi tiap elemen yang terambil
}
```

### E. Uji Coba

Setelah fungsi-fungsi di atas diisi, coba rangkai sendiri skenario berikut di `main.cpp` dan bandingkan hasil `showAllMahasiswa` dengan prediksi di atas kertas sebelum dijalankan:

1. Buat list kosong, `insertFirst` tiga data mahasiswa berurutan perhatikan urutan tampilnya pasti terbalik dari urutan input, karena tiap elemen baru selalu menyalip ke posisi paling depan
2. Dari list berisi 3 data di atas, `insertAfter` satu data baru setelah elemen kedua cek apakah posisinya benar di tengah, bukan di ujung
3. `deleteAfter` elemen pertama pastikan elemen yang terhapus adalah elemen kedua, bukan elemen pertama atau ketiga
4. Panggil `delAll`, lalu cek lewat `empty(L)` apakah list benar-benar sudah kosong

## Catatan Revisi dari Materi Sumber

- Gaya kode pada modul ini memakai macro (`first(L)`, `next(P)`, `info(P)`, `nil`) alih-alih notasi `L.first` / `P->next` langsung mengikuti gaya referensi yang diberikan, karena lebih dekat dengan notasi algoritma dan lebih ringkas dibaca berulang kali dalam satu fungsi.
- Contoh kasus dipakai data mahasiswa (NIM, nama) bukan data masakan mengikuti kasus yang sudah dipakai sejak Modul 3, agar konsisten dengan modul-modul sebelumnya.
- Diagram memori ditulis memakai karakter ASCII polos (`+`, `-`, `|`, `<`, `>`, `^`) dengan lebar kotak tetap, bukan karakter garis Unicode karena karakter Unicode sering dirender berbeda lebar di font/perangkat berbeda, sehingga kotaknya terlihat "mencong" saat ditampilkan. ASCII polos lebih konsisten lurus di berbagai editor dan tampilan.
- Operasi yang ditekankan pada modul ini dibatasi ke yang paling dasar: buat list, insert last, delete first/last, dan tampil. Operasi insert after, delete after, dan update tetap disinggung di bagian 4.5 sebagai pengantar ke Modul 5, tanpa detail implementasi penuh.