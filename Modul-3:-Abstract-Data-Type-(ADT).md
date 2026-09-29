**Tujuan Praktikum:**
1. Memahami penggunaan pointer dan alamat memori
2. Memahami konsep Abstract Data Type (ADT) dan penggunaannya dalam pemrograman

## 3.1 Pointer

### 3.1.1 Data dan Memori

Semua data yang dipakai program disimpan di memori (RAM), yang bisa dibayangkan sebagai array satu dimensi berukuran sangat besar setiap sel memori memiliki alamat unik, mirip seperti indeks pada array. Ketika program berjalan, sistem operasi mengalokasikan ruang memori untuk tiap variabel yang dideklarasikan; lokasi alokasinya bisa berbeda-beda setiap kali program dijalankan, karena bergantung pada kondisi memori sistem saat itu bukan posisi tetap yang bisa diprediksi dari kode saja.

Untuk mengetahui alamat memori suatu variabel, digunakan operator `&` di depan nama variabel:

```cpp
char a; int j; char arr[6];
arr[3] = 'b';
a = 'u';

cout << a << endl;         // 'u'        -> nilai variabel a
cout << &a << endl;        // alamat a   -> alamat variabel a
cout << j << endl;         // nilai variabel j
cout << &j << endl;        // alamat variabel j
cout << &(arr[4]) << endl; // alamat elemen arr[4]
```

Ilustrasi memori setelah kode di atas dijalankan tiap kotak mewakili satu sel/alamat memori:

```
alamat:   0x100        0x104      0x105 0x106 0x107 0x108 0x109 0x10A
         +--------+   +------+   +-----+-----+-----+-----+-----+-----+
variabel |   a    |   |  j   |   |          arr[0..5]                |
         |  'u'   |   |  0   |   |  ?  |  ?  |  ?  |'b'  |  ?  |  ?  |
         +--------+   +------+   +-----+-----+-----+-----+-----+-----+
                                   arr[0] arr[1] arr[2] arr[3] arr[4] arr[5]
```

Alamat pada gambar (`0x100`, `0x104`, dst.) hanya contoh nilai aslinya ditentukan sistem operasi dan berbeda-beda tiap program dijalankan. Yang penting dipahami adalah polanya: setiap variabel menempati alamat tertentu, dan array menempati alamat yang berurutan, elemen demi elemen.

### 3.1.2 Pointer dan Alamat

Pointer adalah variabel yang menyimpan alamat memori dari variabel lain, sehingga lewat pointer suatu nilai bisa diakses secara tidak langsung bukan lewat nama variabelnya, melainkan lewat alamat tempat nilai itu disimpan.

```cpp
type *nama_variabel;
```

```cpp
int *p_int;   // p_int adalah pointer yang menunjuk ke data bertipe int
p_int = &j;   // p_int diisi alamat variabel j -> p_int "menunjuk" ke j
```

Untuk mengambil nilai dari variabel yang ditunjuk pointer, digunakan operator `*` (disebut *dereference*) di depan nama pointer:

```cpp
int j = 10, k;
int *p_int = &j;

cout << j << endl;      // 10   -> nilai j
cout << &j << endl;     // alamat j
cout << p_int << endl;  // alamat j juga -> karena p_int menyimpan alamat j
cout << *p_int << endl; // 10   -> nilai yang ditunjuk p_int, sama dengan nilai j
k = *p_int;              // k disalin dari nilai yang ditunjuk p_int, bukan dari j langsung
```

Ilustrasi hubungan `p_int` dan `j` panah menunjukkan bahwa **isi** `p_int` adalah alamat `j`, bukan nilai `10` itu sendiri:

```
        p_int                         j
      +--------+                  +--------+
      | 0x200  |----------------->|   10   |
      +--------+                  +--------+
      alamat: 0x300                alamat: 0x200

*p_int  -> "buka" alamat yang disimpan p_int -> baca isinya -> 10
 p_int  -> isi variabel p_int itu sendiri     -> 0x200 (alamat j)
&p_int  -> alamat tempat p_int disimpan       -> 0x300
```

Tiga baris terakhir sering tertukar oleh pemula kuncinya: `p_int` tanpa tanda apapun berarti "isi kotak p_int" (yaitu alamat), `*p_int` berarti "ikuti panahnya, baca isi di ujung sana", dan `&p_int` berarti "di mana kotak p_int sendiri berada".

Pointer sendiri juga merupakan variabel sehingga pointer juga menempati ruang memori dan punya alamatnya sendiri, terlepas dari alamat variabel yang ditunjuknya.

```cpp
#include <iostream>
using namespace std;

int main(){
    int x, y;
    int *px;       // px menunjuk ke variabel bertipe int

    x = 87;
    px = &x;
    y = *px;

    cout << "Alamat x = " << &x << endl;
    cout << "Isi px = " << px << endl;
    cout << "Isi x = " << x << endl;
    cout << "Nilai yang ditunjuk px = " << *px << endl;
    cout << "Nilai y = " << y << endl;
    return 0;
}
```

### 3.1.3 Pointer dan Array

Array dan pointer berhubungan erat, karena nama array pada dasarnya merepresentasikan alamat elemen pertamanya.

```cpp
int a[10];   // a[0], a[1], ..., a[9]
int *pa;
pa = &a[0];  // pa menunjuk ke elemen pertama array a
```

Notasi `pa + i` akan menunjuk elemen ke-`i` setelah posisi `pa` saat ini, dan `*(pa + i)` akan mengambil isi dari elemen tersebut sehingga jika `pa` menunjuk `a[0]`, maka `*(pa + 1)` sama nilainya dengan `a[1]`. Pergeseran ini dihitung otomatis oleh compiler berdasarkan ukuran tipe datanya, bukan berdasarkan byte secara langsung sehingga `pa + 1` pada pointer `int` akan bergeser 4 byte, bukan 1 byte, karena `int` berukuran 4 byte.

```
pa
 |
 v
+------+------+------+------+------+------+------+------+------+------+
| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
+------+------+------+------+------+------+------+------+------+------+
  ^^^^                                                     
  pa menunjuk ke sini (pa = &a[0])

pa + 1   -> menunjuk ke a[1]   (geser 1 elemen, otomatis 4 byte untuk int)
*(pa+1)  -> isi dari a[1]
pa + 4   -> menunjuk ke a[4]
```

Ini sebabnya `a[i]` dan `*(pa + i)` saling dipertukarkan dalam banyak kode C++ keduanya menghasilkan hal yang sama, hanya berbeda notasi: satu lewat indeks array, satu lewat aritmatika pointer.

### 3.1.4 Call by Pointer

Pointer juga dipakai untuk melewatkan alamat variabel ke dalam fungsi, sehingga perubahan pada parameter formal ikut mengubah variabel aslinya di luar fungsi berbeda dari call by value, di mana parameter formal hanyalah salinan.

```cpp
#include <iostream>
using namespace std;

void tukar(int *x, int *y);

int main() {
    int a = 4, b = 6;
    cout << "kondisi sebelum ditukar\n";
    cout << "a = " << a << " b = " << b << endl;
    tukar(&a, &b);
    cout << "kondisi setelah ditukar\n";
    cout << "a = " << a << " b = " << b << endl;
    return 0;
}

void tukar(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}
```

Output program:
```
kondisi sebelum ditukar
a = 4 b = 6
kondisi setelah ditukar
a = 6 b = 4
```

Pada `tukar(&a, &b)`, yang dilewatkan adalah alamat `a` dan `b`, bukan salinan nilainya:

```
main()                          tukar(int *x, int *y)
+---+     +---+                 +---+       +---+
| a |     | b |                 | x |       | y |
| 4 |     | 6 |                 |---|------>| a |
+---+     +---+                 |ptr|       +---+
  ^         ^                   +---+
  |         |                     |       +---+
  +---------|-------------------->|------>| b |
            +--------------------(ptr)    +---+

  x menyimpan alamat a, y menyimpan alamat b
  *x = *y  ->  mengubah isi di alamat a, memakai nilai dari alamat b
```

Bandingkan dengan **call by value**, di mana `x` dan `y` punya kotak memori sendiri yang terpisah dari `a` dan `b` pertukaran di dalam fungsi sama sekali tidak menyentuh kotak `a` dan `b` yang asli:

```
main()             tukar(int x, int y)   <- ini KOTAK BARU, bukan alamat a/b
+---+  +---+        +---+  +---+
| a |  | b |        | x |  | y |
| 4 |  | 6 |        | 4 |  | 6 |   -> ditukar di sini jadi x=6, y=4
+---+  +---+        +---+  +---+   -> tapi a dan b di kotak sebelah tetap 4 dan 6
```

Operasi `*x = *y` di dalam fungsi mengubah isi memori yang sama dengan `a` dan `b` di `main()`. Berbeda dengan call by reference (memakai `&` pada parameter fungsi) yang terlihat seperti variabel biasa saat dipanggil, call by pointer eksplisit menyebutkan alamat (`&a`, `&b`) saat pemanggilan dan mendereferensi (`*x`, `*y`) saat mengakses nilainya di dalam fungsi sehingga dari kodenya sendiri terlihat jelas bahwa yang sedang bekerja adalah alamat memori, bukan nilai langsung.

## 3.2 Abstract Data Type (ADT)

ADT adalah gabungan dari sebuah **TYPE** dan sekumpulan **PRIMITIF** (operasi dasar) terhadap type tersebut, lengkap dengan invarian dan aksioma yang berlaku padanya ADT merupakan definisi statik, artinya mendeskripsikan *apa* yang bisa dilakukan terhadap suatu tipe data, bukan *bagaimana* detail implementasinya di level bahasa pemrograman.

Definisi type pada suatu ADT bisa mengandung ADT lain di dalamnya misalnya ADT WAKTU tersusun dari ADT JAM dan ADT TANGGAL, atau ADT SEGI4 tersusun dari pasangan ADT POINT. Pendekatan ini dipakai karena struktur data kompleks pada dasarnya memang tersusun dari struktur data yang lebih sederhana, sehingga mendefinisikannya secara bertingkat lebih mencerminkan hubungan datanya dibanding memaksakan semua field ke dalam satu struct datar.

Dalam bahasa C++, TYPE diterjemahkan menjadi `struct`, sedangkan PRIMITIF diterjemahkan menjadi fungsi atau prosedur. PRIMITIF sendiri dikelompokkan menjadi beberapa jenis:

1. **Konstruktor/Kreator** pembentuk nilai type, biasa diawali `Make`
2. **Selector** untuk mengakses komponen tipe, biasa diawali `Get`
3. **Prosedur pengubah** nilai komponen
4. **Validator** mengetes apakah suatu nilai memenuhi batasan tipe
5. **Destruktor/Dealokator** untuk menghapus nilai objek beserta memorinya
6. **Baca/Tulis** untuk interface dengan input/output
7. **Operator relasional** lebih besar, lebih kecil, sama dengan, dsb.
8. **Aritmatika** karena operasi aritmatika bawaan bahasa C++ hanya berlaku untuk tipe numerik dasar, bukan struct
9. **Konversi** dari tipe tersebut ke tipe dasar dan sebaliknya

### 3.2.1 Implementasi ADT Tanpa Pemisahan File

Sebagai ilustrasi awal, berikut implementasi ADT `mahasiswa` yang masih ditulis dalam satu file:

```cpp
#include <iostream>
using namespace std;

struct mahasiswa{
    char nim[10];
    int nilai1, nilai2;
};

void inputMhs(mahasiswa &m);
float rata2(mahasiswa m);

int main(){
    mahasiswa mhs;
    inputMhs(mhs);
    cout << "rata-rata = " << rata2(mhs);
    return 0;
}

void inputMhs(mahasiswa &m){
    cout << "input nim = ";
    cin >> m.nim;
    cout << "input nilai1 = ";
    cin >> m.nilai1;
    cout << "input nilai2 = ";
    cin >> m.nilai2;
}

float rata2(mahasiswa m){
    return float(m.nilai1 + m.nilai2) / 2;
}
```

`inputMhs` menerima parameter lewat referensi (`mahasiswa &m`) bukan lewat nilai karena fungsi ini perlu mengubah isi struct `mhs` yang ada di `main()`, sedangkan `rata2` cukup menerima lewat nilai karena hanya perlu membaca isinya untuk dihitung, tanpa perlu mengubah apapun pada struct aslinya.

### 3.2.2 Pemisahan Menjadi Modul ADT (.h dan .cpp)

Menerapkan konsep ADT secara penuh berarti memisahkan definisi tipe dan spesifikasi primitif (file `.h`) dari realisasi/implementasinya (file `.cpp`) bukan sekadar gaya penulisan, melainkan agar bagian "apa yang bisa dilakukan" (interface) terpisah dari "bagaimana caranya" (implementasi), sehingga modul ADT bisa dipakai program lain cukup dengan meng-*include* header-nya, tanpa perlu tahu detail isi implementasinya.

**mahasiswa.h** deklarasi type dan prototype primitif:

```cpp
#ifndef MAHASISWA_H_INCLUDED
#define MAHASISWA_H_INCLUDED

struct mahasiswa{
    char nim[10];
    int nilai1, nilai2;
};

void inputMhs(mahasiswa &m);
float rata2(mahasiswa m);

#endif
```

*Include guard* (`#ifndef` ... `#endif`) dipasang agar header ini tidak ter-*include* dua kali ke file yang sama tanpa guard ini, program dengan struktur file besar yang saling meng-include bisa memicu error "redefinition" karena compiler membaca deklarasi struct yang sama lebih dari sekali.

**mahasiswa.cpp** realisasi/body dari primitif:

```cpp
#include "mahasiswa.h"
#include <iostream>
using namespace std;

void inputMhs(mahasiswa &m){
    cout << "input nim = ";
    cin >> m.nim;
    cout << "input nilai1 = ";
    cin >> m.nilai1;
    cout << "input nilai2 = ";
    cin >> m.nilai2;
}

float rata2(mahasiswa m){
    return float(m.nilai1 + m.nilai2) / 2;
}
```

**main.cpp** program utama (driver) yang memanfaatkan ADT:

```cpp
#include <iostream>
#include "mahasiswa.h"
using namespace std;

int main(){
    mahasiswa mhs;
    inputMhs(mhs);
    cout << "rata-rata = " << rata2(mhs);
    return 0;
}
```

`main.cpp` cukup meng-*include* `mahasiswa.h`, bukan `mahasiswa.cpp` karena yang dibutuhkan `main.cpp` hanyalah tahu *signature* fungsi (nama, parameter, tipe kembalian) untuk bisa memanggilnya, sedangkan proses penyambungan ke implementasi aslinya dilakukan oleh linker saat proses compile, bukan lewat `#include` langsung ke file `.cpp`.

## 3.3 Latihan

1. Buat program yang menyimpan data mahasiswa (maksimal 10) ke dalam array, dengan field nama, nim, uts, uas, tugas, dan nilai akhir. Nilai akhir dihitung lewat fungsi dengan rumus `0.3*uts + 0.4*uas + 0.3*tugas`.
2. Buat ADT `pelajaran` pada file `pelajaran.h`:

```cpp
struct pelajaran {
    string namaMapel;
    string kodeMapel;
};

pelajaran create_pelajaran(string namapel, string kodepel);
void tampil_pelajaran(pelajaran pel);
```

   Implementasikan pada `pelajaran.cpp`, lalu uji lewat `main.cpp`:

   ```cpp
   #include "pelajaran.h"
   using namespace std;

   int main(){
       string namapel = "Struktur Data";
       string kodepel = "STD";
       pelajaran pel = create_pelajaran(namapel, kodepel);
       tampil_pelajaran(pel);
       return 0;
   }
   ```

3. Buat program dengan ketentuan:
   - 2 buah array 2D integer berukuran 3x3, dan 2 buah pointer integer
   - fungsi/prosedur yang menampilkan isi sebuah array integer 2D
   - fungsi/prosedur yang menukarkan isi dari 2 array integer 2D pada posisi tertentu
   - fungsi/prosedur yang menukarkan isi dari variabel yang ditunjuk oleh kedua pointer