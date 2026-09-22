**Tujuan Praktikum:**
1. Memahami penggunaan array untuk menyimpan kumpulan data
2. Mengimplementasikan fungsi dan prosedur dalam program

## 2.1 Array

Array merupakan kumpulan data dengan nama yang sama, di mana setiap elemennya bertipe data sama dan diakses berdasarkan indeks bukan berdasarkan nama variabel terpisah seperti pada variabel biasa. Pendekatan ini dipakai ketika jumlah data yang dikelola cukup banyak dan sejenis, sehingga tidak perlu mendeklarasikan puluhan variabel satu per satu.

### 2.1.1 Array Satu Dimensi

```cpp
tipe_data nama_var[ukuran];
```

```cpp
int nilai[10];   // array nilai berisi 10 elemen bertipe int
```

Data array disimpan pada lokasi memori yang berurutan, dengan elemen pertama berindeks 0 bukan 1 karena indeks di C++ merepresentasikan *offset* (jarak pergeseran) dari elemen pertama, bukan urutan penomoran. Sehingga array dengan 5 elemen memiliki indeks 0 sampai 4, bukan 1 sampai 5.

```cpp
nilai[4] = 90;   // memasukkan 90 ke elemen indeks ke-4
cin >> nilai[4]; // membaca input dari keyboard ke elemen indeks ke-4
```

### 2.1.2 Array Dua Dimensi

Dipakai kalau data secara alami berbentuk **tabel** (butuh 2 indeks: baris & kolom).
 
```cpp
tipe_data nama_var[baris][kolom];
```
 
**Contoh Denah Kursi Bioskop** (lebih gampang dibayangkan daripada tabel angka abstrak):
 
```cpp
#include <iostream>
using namespace std;
 
int main(){
    // 0 = kosong, 1 = terisi
    int kursi[3][4] = {
        {1, 0, 0, 1},   // baris A
        {0, 0, 1, 0},   // baris B
        {1, 1, 0, 0}    // baris C
    };
 
    cout << "Denah kursi:\n";
    for (int baris = 0; baris < 3; baris++){
        for (int kolom = 0; kolom < 4; kolom++){
            cout << kursi[baris][kolom] << " ";
        }
        cout << "\n";
    }
 
    cout << "\nKursi B3 status: " << kursi[1][2] << endl; // deret B, kursi ke-3
    return 0;
}
```
 
- Baris = deret kursi (A, B, C)
- Kolom = nomor kursi dalam satu deret
- `kursi[1][2]` = deret B (indeks 1), kursi ke-3 (indeks 2) → langsung kebayang posisinya.
Contoh lain yang juga enak: **tabel perkalian**, `hasil[i][j] = i * j`, karena hasilnya bisa dicek manual.
 
### 2.1.3 Array Berdimensi Banyak
 
```cpp
tipe_data nama_var[ukuran1][ukuran2]...[ukuran-N];
int data_rumit[4][6][6];
```
 
Konsepnya sama: tiap dimensi baru = tambah satu indeks. Cuma sudah gak bisa
digambarkan sebagai tabel datar (2D) lagi.
 
---

## 2.2 Fungsi

Fungsi adalah blok kode yang melaksanakan tugas tertentu, dipakai dengan dua tujuan utama: membuat program terstruktur dan mudah dikembangkan (dipecah jadi modul-modul kecil), serta mengurangi duplikasi kode bagian logika yang sama tidak perlu ditulis ulang di banyak tempat, melainkan cukup dipanggil sebagai fungsi.

```cpp
tipe_keluaran nama_fungsi(daftar_parameter) {
    blok pernyataan fungsi;
}
```

```cpp
#include <iostream>
using namespace std;

int maks3(int a, int b, int c);   // prototype fungsi

int main(){
    int x, y, z;
    cout << "masukkan nilai bilangan ke-1 = "; cin >> x;
    cout << "masukkan nilai bilangan ke-2 = "; cin >> y;
    cout << "masukkan nilai bilangan ke-3 = "; cin >> z;
    cout << "nilai maksimumnya adalah = " << maks3(x, y, z);
    return 0;
}

int maks3(int a, int b, int c){
    int temp_max = a;
    if (b > temp_max) temp_max = b;
    if (c > temp_max) temp_max = c;
    return temp_max;
}
```

Prototype fungsi (`int maks3(int a, int b, int c);`) dideklarasikan sebelum `main()`, sedangkan definisi lengkapnya diletakkan setelahnya sehingga `main()` sudah "mengenal" tanda tangan fungsi (nama, parameter, tipe kembalian) sebelum memanggilnya, walau isi lengkap fungsinya baru dibaca compiler belakangan.

### 2.2.1 Parameter Formal dan Parameter Aktual

**Parameter formal** adalah variabel pada daftar parameter saat fungsi didefinisikan:

```cpp
float perkalian(float x, float y) {
    return x * y;
}   // x dan y adalah parameter formal
```

**Parameter aktual** adalah nilai yang dipakai saat memanggil fungsi bisa berupa variabel, konstanta, atau ekspresi, tidak harus berupa variabel:

```cpp
X = perkalian(a, b);    // a, b -> parameter aktual berupa variabel
Y = perkalian(10, 30);  // 10, 30 -> parameter aktual berupa konstanta
```

### 2.2.2 Cara Melewatkan Parameter

Ada dua cara melewatkan parameter ke fungsi, dibedakan dari apakah nilai variabel aslinya ikut berubah atau tidak setelah fungsi selesai dijalankan.

**A. Call by Value** nilai parameter aktual disalin ke parameter formal, sehingga perubahan pada parameter formal di dalam fungsi tidak memengaruhi variabel aslinya di luar fungsi.

```cpp
#include <iostream>
using namespace std;

void tukar(int x, int y);

int main() {
    int a = 4, b = 6;
    cout << "kondisi sebelum ditukar\n";
    cout << "a = " << a << " b = " << b << endl;
    tukar(a, b);
    cout << "kondisi setelah ditukar\n";
    cout << "a = " << a << " b = " << b << endl;
    return 0;
}

void tukar(int x, int y) {
    int temp = x;
    x = y;
    y = temp;
    cout << "nilai akhir dalam fungsi tukar\n";
    cout << "x = " << x << " y = " << y << endl;
}
```

Output program:
```
kondisi sebelum ditukar
a = 4 b = 6
nilai akhir dalam fungsi tukar
x = 6 y = 4
kondisi setelah ditukar
a = 4 b = 6
```

Nilai `a` dan `b` di `main()` tetap tidak berubah meski `x` dan `y` di dalam fungsi berhasil tertukar karena `x` dan `y` hanyalah salinan, bukan referensi ke `a` dan `b` yang sebenarnya.

**B. Call by Reference** parameter dilewatkan sebagai alias langsung dari variabel aslinya (ditandai `&` pada parameter fungsi), sehingga perubahan pada parameter formal ikut mengubah variabel aslinya di luar fungsi.

```cpp
#include <iostream>
using namespace std;

void tukar(int &x, int &y);

int main() {
    int a = 4, b = 6;
    cout << "kondisi sebelum ditukar\n";
    cout << "a = " << a << " b = " << b << endl;
    tukar(a, b);
    cout << "kondisi setelah ditukar\n";
    cout << "a = " << a << " b = " << b << endl;
    return 0;
}

void tukar(int &x, int &y) {
    int temp = x;
    x = y;
    y = temp;
}
```

Output program:
```
kondisi sebelum ditukar
a = 4 b = 6
kondisi setelah ditukar
a = 6 b = 4
```

Berbeda dengan call by value, di sini `x` dan `y` bukan salinan keduanya adalah nama lain (alias) untuk `a` dan `b` itu sendiri, sehingga operasi `x = y` benar-benar mengubah isi `a`, bukan sekadar mengubah salinan lokal di dalam fungsi. Cara pemanggilannya pun tetap terlihat seperti variabel biasa (`tukar(a, b)`), tanpa perlu tanda `&` saat memanggil.

## 2.3 Prosedur

Prosedur adalah istilah umum untuk fungsi yang tidak mengembalikan nilai dalam C++ direpresentasikan sebagai fungsi bertipe `void`. Prosedur dipakai ketika suatu blok kode hanya perlu *melakukan* sesuatu (misalnya mencetak output), bukan *menghasilkan* nilai yang akan dipakai lebih lanjut dalam ekspresi lain.

```cpp
void nama_prosedur(daftar_parameter) {
    blok pernyataan prosedur;
}
```

```cpp
#include <iostream>
using namespace std;

void tulis(int x);   // prototype

int main(){
    int jum;
    cout << "jumlah baris = "; cin >> jum;
    tulis(jum);
    return 0;
}

void tulis(int x){
    for (int i = 0; i < x; i++)
        cout << "baris ke-" << i+1 << endl;
}
```

Perbedaan mendasar antara fungsi dan prosedur terletak pada tipe kembaliannya: fungsi seperti `maks3()` menghasilkan nilai yang bisa langsung dipakai dalam ekspresi lain (`cout << maks3(x,y,z)`), sedangkan prosedur seperti `tulis()` hanya menjalankan aksi (mencetak baris) tanpa ada nilai yang dikembalikan ke pemanggilnya.