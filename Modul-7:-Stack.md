**Tujuan Praktikum:**
1. Memahami konsep stack
2. Mengimplementasikan stack dengan representasi pointer dan representasi tabel

## 7.1 Pengertian Stack

Stack adalah struktur data dengan prinsip tumpukan: elemen yang bisa diambil lebih dulu adalah elemen yang berada paling atas yaitu elemen yang **terakhir** masuk. Prinsip ini disebut **LIFO** (*Last In First Out*). Analogi yang paling dekat adalah tumpukan piring: piring baru selalu diletakkan di atas tumpukan, dan piring yang diambil juga selalu dari atas, karena mengambil piring paling bawah tanpa mengangkat piring di atasnya tidak mungkin dilakukan.

```
        +-------+
        |  333  |  <- top: elemen paling atas, diambil lebih dulu
        +-------+
        |  222  |
        +-------+
        |  111  |  <- elemen pertama yang masuk, diambil paling akhir
        +-------+
```

Akibat prinsip LIFO, satu-satunya titik akses pada stack adalah bagian atas. Tidak ada operasi untuk menyisipkan atau mengambil elemen di tengah maupun di bawah dan inilah yang membedakan stack dari linked list biasa. Pembatasan ini bukan kekurangan melainkan jaminan bahwa urutan keluar selalu terbalik dari urutan masuk, yang justru dibutuhkan pada banyak kasus nyata seperti fitur *undo*, riwayat halaman pada browser, dan pemanggilan fungsi pada program.

## 7.2 Komponen-Komponen dalam Stack

Komponen stack pada dasarnya sama dengan singly linked list, hanya saja akses dibatasi pada awal stack. Komponen utama yang dipakai untuk mengakses data adalah elemen paling atas, yang disebut **top**.

Stack kosong `top` langsung menunjuk `NULL`:

```
+--------+
|  top   |----> NULL
+--------+
```

Stack berisi 2 elemen. `top` menunjuk elemen teratas (`222`), sedangkan `next` pada tiap node menunjuk elemen di bawahnya:

```
+--------+     +------+------+     +------+------+
|  top   |---->| info | next |---->| info | next |---> NULL
+--------+     | 222  |  *   |     | 111  |  *   |
               +------+------+     +------+------+
```

Tanda `*` pada kolom `next` berarti "berisi alamat node berikutnya", ditunjukkan oleh anak panah. Node paling kanan (`111`) adalah elemen yang pertama kali masuk, sehingga menjadi elemen paling bawah.

Pendeklarasian tipe data stack (representasi pointer) ditulis tanpa alias, sama seperti modul-modul sebelumnya:

```cpp
struct mhs {
    string nama;
    string nim;
};

struct elmStack {
    mhs info;          // data mahasiswa yang disimpan node
    elmStack* next;    // pointer ke elemen di bawahnya
};

struct Stack {
    elmStack* top;     // pointer ke elemen paling atas
};
```

Struct `Stack` hanya memiliki **satu** pointer, `top`, berbeda dari doubly linked list yang memiliki `first` dan `last`. Pointer kedua tidak diperlukan karena seluruh operasi stack terjadi di satu ujung saja sehingga posisi ujung lainnya tidak pernah perlu diketahui.

## 7.3 Operasi-Operasi dalam Stack

Stack memiliki dua operasi utama: **Push** (penyisipan) dan **Pop** (pengambilan).

### 7.3.1 Push

Push adalah operasi menyisipkan elemen ke atas tumpukan. Operasi ini sama dengan *insert first* pada linked list: node baru menjadi elemen paling atas, dan `next`-nya menunjuk ke elemen yang sebelumnya berada di atas.

**Sebelum** stack berisi node `111`. Node `222` baru dibuat dengan `newNode`, tetapi belum tersambung:

```
+--------+     +------+------+
|  top   |---->| info | next |---> NULL
+--------+     | 111  |  *   |
               +------+------+

+------+------+
| info | next |---> NULL     <- node baru (p)
| 222  |  *   |
+------+------+
```

**Sesudah** `p->next = S.top;` dijalankan dulu (node `222` menunjuk node `111` yang lama), baru `S.top = p;` (top dipindah ke node `222`):

```
+--------+     +------+------+     +------+------+
|  top   |---->| info | next |---->| info | next |---> NULL
+--------+     | 222  |  *   |     | 111  |  *   |
               +------+------+     +------+------+
```

```cpp
elmStack* newNode(string nama, string nim){
    elmStack* p = new elmStack;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    return p;
}

void push(Stack &S, elmStack* p){
    p->next = S.top;    // p menunjuk elemen yang sekarang berada di atas
    S.top = p;          // top pindah ke p
}
```

Urutan dua baris di dalam `push` tidak boleh dibalik. Jika `S.top = p;` dijalankan lebih dulu, alamat elemen lama hilang dari `S.top`, sehingga `p->next = S.top;` justru membuat `p` menunjuk dirinya sendiri dan seluruh isi stack sebelumnya terputus tanpa ada pointer yang menunjuknya.

Berbeda dari `insertLast` pada list, `push` tidak memerlukan kasus khusus untuk stack kosong. Pada stack kosong `S.top` bernilai `nullptr`, sehingga `p->next = S.top;` otomatis membuat `p` menjadi elemen terakhir yang menunjuk `NULL` hasilnya benar tanpa pengecekan tambahan, karena operasi dilakukan di awal, bukan di akhir.

### 7.3.2 Pop

Pop adalah operasi pengambilan elemen dari tumpukan. Operasi ini mirip *delete first* pada linked list, karena elemen yang pertama kali diakses adalah elemen paling atas.

**Sebelum** stack berisi node `222` (atas) dan `111` (bawah):

```
+--------+     +------+------+     +------+------+
|  top   |---->| info | next |---->| info | next |---> NULL
+--------+     | 222  |  *   |     | 111  |  *   |
               +------+------+     +------+------+
```

**Sesudah** `p = S.top;` menyimpan elemen teratas, `S.top = p->next;` menggeser top ke elemen di bawahnya, lalu `p->next = nullptr;` memutus node yang diambil dari sisa stack:

```
+--------+     +------+------+
|  top   |---->| info | next |---> NULL
+--------+     | 111  |  *   |
               +------+------+

+--------+     +------+------+
|   p    |---->| info | next |---> NULL    <- node 222, terpisah dari stack
+--------+     | 222  |  *   |
               +------+------+
```

```cpp
void pop(Stack &S, elmStack* &p){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        p = S.top;
        S.top = p->next;
        p->next = nullptr;
    }
}
```

Parameter `elmStack* &p` adalah pointer yang dilewatkan lewat referensi, sama seperti pada `deleteFirst` di Modul 4 agar alamat node yang diambil bisa dibaca oleh pemanggil. Fungsi ini hanya **melepas** node dari stack, bukan membebaskan memorinya. Pemanggil yang menentukan: data pada node bisa dibaca dulu (misalnya ditampilkan sebagai data yang diambil), baru kemudian node dibebaskan dengan `delete`.

Pengecekan `empty(S)` wajib dilakukan sebelum `S.top->next` diakses. Pada stack kosong `S.top` bernilai `nullptr`, dan mengakses `nullptr->next` membuat program berhenti mendadak (*crash*).

## 7.4 Primitif-Primitif dalam Stack

Primitif pada stack pada dasarnya sama dengan primitif pada list lainnya, bahkan lebih sedikit karena operasi hanya dilakukan pada elemen paling atas. Primitif yang dipakai:

1. `createStack` membentuk stack kosong
2. `empty` mengecek apakah stack kosong
3. `newNode` mengalokasikan node baru (pada materi lain disebut `alokasi`)
4. Pembebasan memori dilakukan dengan `delete` oleh pemanggil setelah `pop`
5. Fungsi-fungsi pencarian dan primitif lainnya (misalnya `showAll`)

```cpp
void createStack(Stack &S){
    S.top = nullptr;
}

bool empty(Stack S){
    return (S.top == nullptr);
}

void showAll(Stack S){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        elmStack* p = S.top;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->next;
        }
    }
}
```

`showAll` menelusuri stack dari `top` ke bawah tanpa mengubah isi stack sehingga urutan tampilnya dari elemen terbaru ke elemen paling lama, sesuai prinsip LIFO. Seperti pada model list yang lain, seluruh primitif ini disimpan dalam pasangan file `.h` (prototype) dan `.cpp` (implementasi).

## 7.5 Stack (Representasi Tabel)

Prinsip representasi tabel sama dengan representasi pointer. Perbedaannya terletak pada struktur datanya: stack disimpan dalam **array berindeks** dengan kapasitas **terbatas**, dan `top` berupa **indeks** (bilangan bulat), bukan pointer.

Pada contoh ini kapasitas maksimum adalah `IMAX = 5`. Indeks 0 tidak dipakai menyimpan data nilai `top = 0` dijadikan penanda bahwa stack masih kosong, sehingga data pertama disimpan pada indeks 1.

Stack kosong (`top = 0`):

```
indeks     0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
isi     |  -  |     |     |     |     |     |
        +-----+-----+-----+-----+-----+-----+
           ^
         top=0
```

```cpp
const int IMAX = 5;     // kapasitas maksimum stack

struct mhs {
    string nama;
    string nim;
};

struct Stack {
    mhs info[IMAX + 1];   // indeks 0 tidak dipakai, data disimpan pada indeks 1..IMAX
    int top;              // indeks elemen teratas, 0 jika stack kosong
};
```

Ukuran array dibuat `IMAX + 1`, bukan `IMAX`, karena indeks 0 sengaja "dikorbankan" sebagai penanda kosong. Jika ukurannya hanya `IMAX`, data ke-`IMAX` akan disimpan pada indeks `IMAX` yang sudah berada di luar batas array kesalahan yang tidak menghasilkan error saat compile, tetapi merusak memori di sebelahnya saat program berjalan.

### 7.5.1 Operasi-Operasi dalam Stack

**A. Push**

Push menyisipkan data dengan menggeser indeks `top` ke indeks berikutnya, lalu menyimpan data pada posisi tersebut. Urutannya: `top` dinaikkan dulu, baru data disimpan pada `info[top]`.

**Sebelum** stack berisi satu data (`top = 1`), data baru `222` akan di-push:

```
indeks     0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
isi     |  -  | 111 |     |     |     |     |
        +-----+-----+-----+-----+-----+-----+
                 ^
               top=1
```

**Sesudah** `S.top = S.top + 1;` lalu `S.info[S.top] = X;` dijalankan. Data `222` tersimpan pada indeks 2 dan `top` berpindah ke sana:

```
indeks     0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
isi     |  -  | 111 | 222 |     |     |     |
        +-----+-----+-----+-----+-----+-----+
                       ^
                     top=2
```

Pada representasi tabel, push bisa gagal yaitu ketika `top` sudah mencapai `IMAX`. Karena itu diperlukan pengecekan **stack penuh** (`full`) sebelum data disimpan. Pada representasi pointer pengecekan seperti ini tidak diperlukan, sebab kapasitas hanya dibatasi oleh memori komputer.

**B. Pop**

Pop mengambil data pada indeks `top`, lalu menurunkan `top` satu indeks. Data pada indeks yang ditinggalkan **tidak dihapus** dari array `top` hanya bergeser, sehingga data tersebut berada di luar jangkauan stack dan akan ditimpa oleh push berikutnya.

**Sebelum** `top = 2`:

```
indeks     0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
isi     |  -  | 111 | 222 |     |     |     |
        +-----+-----+-----+-----+-----+-----+
                       ^
                     top=2
```

**Sesudah** `X = S.info[S.top];` menyimpan data teratas ke `X`, lalu `S.top = S.top - 1;` dijalankan. Data `222` masih tampak di array (ditandai tanda kurung), tetapi sudah bukan bagian dari stack karena berada di atas `top`:

```
indeks     0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
isi     |  -  | 111 |(222)|     |     |     |
        +-----+-----+-----+-----+-----+-----+
                 ^
               top=1
```

Cara ini dipilih bukan mengosongkan sel yang ditinggalkan karena menurunkan `top` sudah cukup untuk "menghilangkan" data secara logis, sehingga tidak ada pekerjaan tambahan yang perlu dilakukan pada array.

### 7.5.2 Primitif-Primitif dalam Stack

Primitif pada representasi tabel pada dasarnya sama dengan representasi pointer. Perbedaannya: tidak diperlukan manajemen memori (tidak ada alokasi maupun dealokasi), karena seluruh ruang array sudah tersedia sejak variabel `Stack` dideklarasikan. Primitif yang dipakai:

1. `createStack` membentuk stack kosong (`top = 0`)
2. `empty` mengecek apakah stack kosong
3. `full` mengecek apakah stack penuh (khusus representasi tabel)
4. `push`, `pop`, dan `showAll`

```cpp
void createStack(Stack &S){
    S.top = 0;
}

bool empty(Stack S){
    return (S.top == 0);
}

bool full(Stack S){
    return (S.top == IMAX);
}

void push(Stack &S, mhs X){
    if (full(S)){
        cout << "Stack penuh." << endl;
    } else {
        S.top = S.top + 1;
        S.info[S.top] = X;
    }
}

void pop(Stack &S, mhs &X){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        X = S.info[S.top];
        S.top = S.top - 1;
    }
}
```

Parameter `mhs &X` pada `pop` memakai referensi agar data yang diambil bisa dibaca pemanggil, sedangkan `Stack &S` memakai referensi karena `top` berubah di dalam fungsi. Pada `push`, data `X` cukup dilewatkan lewat nilai karena hanya dibaca untuk disalin ke array.

## 7.6 Perbandingan Representasi Pointer dan Tabel

| | Representasi Pointer | Representasi Tabel |
|---|---|---|
| Kapasitas | tidak dibatasi (selama memori tersedia) | terbatas (`IMAX`) |
| `top` berupa | pointer ke node | indeks array |
| Penanda stack kosong | `top == nullptr` | `top == 0` |
| Pengecekan penuh | tidak diperlukan | diperlukan (`full`) |
| Manajemen memori | `new` dan `delete` | tidak ada |
| Jumlah elemen | harus dihitung dengan menelusuri | langsung sama dengan `top` |

Representasi tabel lebih sederhana dan tidak berisiko kebocoran memori, tetapi kapasitasnya harus ditentukan di awal. Representasi pointer lebih fleksibel, tetapi setiap node harus dibebaskan dengan benar. Pilihannya bergantung pada apakah jumlah data maksimum bisa diperkirakan sejak awal.

## 7.7 Latihan Coba Sendiri

Fungsi-fungsi berikut sengaja **belum diisi**. Kerjakan sendiri, lalu tambahkan prototype-nya di file `.h` yang sesuai.

### A. Peek (Representasi Pointer)

Melihat data teratas **tanpa mengambilnya** dari stack.

```cpp
elmStack* peek(Stack S){
    // TODO: isi sendiri
    // petunjuk: kembalikan S.top, tanpa mengubah S.top sama sekali
    // perhatikan kasus stack kosong
}
```

Bedakan dengan `pop`: `pop` menggeser `top` dan melepas node, sedangkan `peek` tidak mengubah apa pun pada stack.

### B. Menghitung Jumlah Elemen

```cpp
int countStack(Stack S){
    // TODO: isi sendiri (versi pointer)
    // petunjuk: telusuri dari S.top sambil menghitung node
}
```

Kerjakan juga untuk representasi tabel. Bandingkan kedua versinya mengapa versi tabel jauh lebih singkat?

### C. Membalik Urutan Data

Aplikasi klasik prinsip LIFO. Baca beberapa data mahasiswa, `push` semuanya satu per satu, lalu `pop` semuanya dan tampilkan.

```cpp
// TODO: isi sendiri di main.cpp
// petunjuk: sebelum menjalankan, tebak dulu urutan tampilnya di kertas
// (apakah sama dengan urutan input, atau terbalik?)
```

## 7.8 Program Lengkap (3 File)

### A. Representasi Pointer

**Stack.h**

```cpp
/* file: Stack.h */
#ifndef STACK_H_INCLUDED
#define STACK_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

struct mhs {
    string nama;
    string nim;
};

struct elmStack {
    mhs info;          // data mahasiswa yang disimpan node
    elmStack* next;    // pointer ke elemen di bawahnya
};

struct Stack {
    elmStack* top;     // pointer ke elemen paling atas
};

void createStack(Stack &S);
bool empty(Stack S);
elmStack* newNode(string nama, string nim);
void push(Stack &S, elmStack* p);
void pop(Stack &S, elmStack* &p);
void showAll(Stack S);

#endif
```

**Stack.cpp**

```cpp
#include "Stack.h"

void createStack(Stack &S){
    S.top = nullptr;
}

bool empty(Stack S){
    return (S.top == nullptr);
}

elmStack* newNode(string nama, string nim){
    elmStack* p = new elmStack;
    p->info.nama = nama;
    p->info.nim = nim;
    p->next = nullptr;
    return p;
}

void push(Stack &S, elmStack* p){
    p->next = S.top;
    S.top = p;
}

void pop(Stack &S, elmStack* &p){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        p = S.top;
        S.top = p->next;
        p->next = nullptr;
    }
}

void showAll(Stack S){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        elmStack* p = S.top;
        while (p != nullptr){
            cout << "NIM: " << p->info.nim << " - " << p->info.nama << endl;
            p = p->next;
        }
    }
}
```

**main.cpp**

```cpp
#include "Stack.h"

int main(){
    Stack S;
    createStack(S);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Push (tambah data)" << endl;
        cout << "2. Pop (ambil data teratas)" << endl;
        cout << "3. Tampilkan isi stack" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            string nama, nim;
            cout << "NIM: "; cin >> nim;
            cout << "Nama: "; cin >> nama;
            push(S, newNode(nama, nim));
        } else if (pilih == 2){
            elmStack* p = nullptr;
            pop(S, p);
            if (p != nullptr){
                cout << "Data diambil: NIM " << p->info.nim << " - " << p->info.nama << endl;
                delete p;
            }
        } else if (pilih == 3){
            showAll(S);
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp Stack.cpp -o main && ./main
```

Skenario uji: push `111 Adis`, push `222 Budi`, push `333 Citra`, tampilkan isi stack, pop, lalu tampilkan lagi.

Output program:
```
NIM: 333 - Citra
NIM: 222 - Budi
NIM: 111 - Adis
Data diambil: NIM 333 - Citra
NIM: 222 - Budi
NIM: 111 - Adis
```

Data yang di-push **terakhir** (`333 Citra`) muncul paling atas dan diambil **pertama** oleh pop inilah prinsip LIFO. Pada `main.cpp`, data node dibaca lebih dulu (`p->info`) sebelum `delete p;` dijalankan, karena setelah `delete` node tidak boleh diakses lagi.

### B. Representasi Tabel

**StackTabel.h**

```cpp
/* file: StackTabel.h */
#ifndef STACKTABEL_H_INCLUDED
#define STACKTABEL_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

const int IMAX = 5;     // kapasitas maksimum stack

struct mhs {
    string nama;
    string nim;
};

struct Stack {
    mhs info[IMAX + 1];   // indeks 0 tidak dipakai, data disimpan pada indeks 1..IMAX
    int top;              // indeks elemen teratas, 0 jika stack kosong
};

void createStack(Stack &S);
bool empty(Stack S);
bool full(Stack S);
void push(Stack &S, mhs X);
void pop(Stack &S, mhs &X);
void showAll(Stack S);

#endif
```

**StackTabel.cpp**

```cpp
#include "StackTabel.h"

void createStack(Stack &S){
    S.top = 0;
}

bool empty(Stack S){
    return (S.top == 0);
}

bool full(Stack S){
    return (S.top == IMAX);
}

void push(Stack &S, mhs X){
    if (full(S)){
        cout << "Stack penuh." << endl;
    } else {
        S.top = S.top + 1;
        S.info[S.top] = X;
    }
}

void pop(Stack &S, mhs &X){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        X = S.info[S.top];
        S.top = S.top - 1;
    }
}

void showAll(Stack S){
    if (empty(S)){
        cout << "Stack kosong." << endl;
    } else {
        for (int i = S.top; i >= 1; i--){
            cout << "NIM: " << S.info[i].nim << " - " << S.info[i].nama << endl;
        }
    }
}
```

**mainTabel.cpp**

```cpp
#include "StackTabel.h"

int main(){
    Stack S;
    createStack(S);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Push (tambah data)" << endl;
        cout << "2. Pop (ambil data teratas)" << endl;
        cout << "3. Tampilkan isi stack" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            mhs X;
            cout << "NIM: "; cin >> X.nim;
            cout << "Nama: "; cin >> X.nama;
            push(S, X);
        } else if (pilih == 2){
            if (empty(S)){
                cout << "Stack kosong." << endl;
            } else {
                mhs X;
                pop(S, X);
                cout << "Data diambil: NIM " << X.nim << " - " << X.nama << endl;
            }
        } else if (pilih == 3){
            showAll(S);
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ mainTabel.cpp StackTabel.cpp -o mainTabel && ./mainTabel
```

Skenario uji: push `111 Adis`, push `222 Budi`, tampilkan isi stack, pop, lalu tampilkan lagi.

Output program:
```
NIM: 222 - Budi
NIM: 111 - Adis
Data diambil: NIM 222 - Budi
NIM: 111 - Adis
```

Pada `mainTabel.cpp`, menu pop mengecek `empty(S)` terlebih dahulu karena `pop` bertipe `void` dan tidak memberi tahu pemanggil apakah pengambilan berhasil, sehingga `main` perlu tahu sendiri apakah ada data yang layak ditampilkan. Jika `push` dipanggil saat `top` sudah mencapai `IMAX` (data ke-6 pada contoh ini), fungsi mencetak `Stack penuh.` dan isi stack tidak berubah.
