# Modul 1 Pengenalan C++ dan Instalasi Environment

## 1.1 Instalasi Environment (VSCode + MinGW)

Sebelumnya, praktikum struktur data menggunakan Code::Blocks sebagai IDE. Pada modul ini, environment diganti ke **VSCode**, karena lebih ringan, lebih fleksibel untuk berbagai bahasa, dan lebih banyak dipakai di industri sehingga terbiasa dengan tool ini juga bermanfaat di luar konteks perkuliahan. VSCode sendiri bukan compiler, jadi tetap dibutuhkan compiler terpisah (MinGW-w64) agar kode C++ bisa di-compile dan dijalankan.

### 1.1.1 Install VSCode

Unduh dari [code.visualstudio.com](https://code.visualstudio.com), pilih installer sesuai sistem operasi. Proses instalasi dilakukan dengan pengaturan default, tanpa perlu konfigurasi tambahan.

### 1.1.2 Install Compiler (MinGW-w64 lewat MSYS2)

Compiler diinstal melalui MSYS2, bukan installer MinGW standalone, karena MSYS2 menyediakan package manager (`pacman`) sehingga compiler lebih mudah di-update ke depannya.

1. Unduh dan install MSYS2 dari [msys2.org](https://www.msys2.org)
2. Buka terminal **MSYS2 UCRT64** dari start menu
3. Jalankan perintah berikut untuk instalasi compiler:

```
pacman -S mingw-w64-ucrt-x86_64-gcc
```

4. Tambahkan folder `bin` compiler (default: `C:\msys64\ucrt64\bin`) ke **Environment Variables > Path**, agar perintah `g++` dapat dipanggil dari terminal manapun bukan hanya dari dalam MSYS2.

### 1.1.3 Verifikasi Instalasi

Buka terminal baru (Command Prompt/PowerShell), lalu jalankan:

```
g++ --version
```

Jika versi compiler muncul, instalasi berhasil. Jika muncul error `not recognized`, kemungkinan besar Path belum diatur dengan benar bukan compiler yang gagal terinstal, sehingga langkah yang perlu diulang adalah bagian Path, bukan instalasi ulang MSYS2.

### 1.1.4 Extension VSCode

Buka tab Extensions (`Ctrl+Shift+X`), install:

- **C/C++** (by Microsoft) wajib, menyediakan syntax highlighting, IntelliSense, dan debugging
- **Code Runner** (opsional) agar compile & run bisa dilakukan lewat tombol ▶ tanpa mengetik command manual

### 1.1.5 Uji Coba Program Pertama

Buat folder project, buka lewat `File > Open Folder`, lalu buat file `hello.cpp`:

```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "Hello World!" << endl;
    return 0;
}
```

Jalankan lewat terminal bawaan VSCode (`` Ctrl+` ``):

```
g++ hello.cpp -o hello
./hello
```

Output program:
```
Hello World!
```

Alur ini compile lalu run sebagai dua perintah terpisah sengaja tidak disembunyikan di balik satu tombol saja pada tahap awal, agar dipahami bahwa proses compile (`g++ hello.cpp -o hello`) dan proses eksekusi (`./hello`) adalah dua tahap yang berbeda. Pemahaman ini penting sebelum nantinya program menjadi lebih kompleks dan proses debug memerlukan pemisahan antara error saat compile dan error saat runtime.

---

## 1.2 Sekilas tentang C++

Bahasa C++ diciptakan oleh Bjarne Stroustrup di AT&T Bell Laboratories pada awal 1980-an, berdasarkan C ANSI. Prototipe awalnya disebut *C with class* C yang ditambahkan fasilitas kelas sehingga sejak awal C++ dirancang bukan sebagai bahasa baru dari nol, melainkan sebagai perluasan dari C. Simbol `++` sendiri diambil dari operator increment pada C, dipakai untuk menunjukkan bahwa bahasa ini adalah versi "satu tingkat lebih lanjut" dari C.

## 1.3 Dasar Pemrograman

### 1.3.1 Struktur Program C++

| Bagian | Keterangan |
|---|---|
| `#include <iostream>` | Deklarasi library |
| `#define PHI 3.14` / `const` | Deklarasi konstanta |
| `struct nama { ... }` | Tipe data bentukan (record) |
| `int var1; float var2[2];` | Deklarasi variabel |
| `int func(){ }` / `void proc(){ }` | Deklarasi fungsi/prosedur |
| `int main(){ return 0; }` | Program utama |

Struktur ini dipisahkan menjadi beberapa bagian bukan tanpa alasan deklarasi library, konstanta, tipe data, variabel, dan fungsi ditempatkan sebelum `main()` karena compiler C++ memproses kode secara top-down, sehingga suatu identifier harus sudah dikenal compiler sebelum dipakai.

### 1.3.2 Identifier

Aturan penamaan identifier:

1. Diawali huruf atau underscore (`_`)
2. Karakter berikutnya boleh huruf, digit, underscore, atau `$`
3. Maksimal 32 karakter
4. Tidak boleh mengandung spasi
5. Tidak boleh berupa operator aritmatika (`+ - / * %`)

C++ bersifat *case sensitive* `panjang` dan `Panjang` dianggap sebagai dua identifier berbeda, sehingga konsistensi penulisan nama variabel menjadi penting agar tidak menimbulkan error yang sulit dilacak.

### 1.3.3 Tipe Data Dasar

| Tipe | Contoh | Ukuran | Jangkauan |
|---|---|---|---|
| `char` | `char nama[20];` | 1 byte | -128 s.d. 127 |
| `int` | `int nilai = 0;` | 2 byte | -32768 s.d. 32767 |
| `long` | `long selisih;` | 4 byte | ±2.147.483.647 |
| `float` | `float jumlah;` | 4 byte | 3.4e-38 s.d. 3.4e+38 |
| `double` | `double hasil;` | 8 byte | 1.7e-308 s.d. 1.7e+308 |

### 1.3.4 Variabel

```cpp
int x, y;
char ch;
int x = 20, y = 6;          // inisialisasi langsung
char nama[30] = "Budi";
```

### 1.3.5 Konstanta

```cpp
const float phi = 3.14;
const int n = 20;
```

Kata kunci `const` dipakai bukan sekadar konvensi penamaan huruf besar karena `const` memberi jaminan pada level compiler bahwa nilai tidak akan berubah selama program berjalan, sehingga percobaan mengubah nilainya akan langsung ditangkap sebagai error saat compile, bukan baru terdeteksi saat runtime.

## 1.4 Input / Output

### 1.4.1 Output `cout`

```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "saya lagi belajar bahasa C++ nih!!!" << endl;
    return 0;
}
```

Output program:
```
saya lagi belajar bahasa C++ nih!!!
```

**Penentu format**, umum dipakai pada `printf` gaya C, meski pada C++ penggunaannya tidak wajib karena `cout` sudah otomatis mengenali tipe data operand-nya:

| Tipe Data | Format |
|---|---|
| Integer | `%d` |
| Float (desimal) | `%f` |
| Float (berpangkat) | `%e` |
| Double | `%lf` |
| Character | `%c` |
| String | `%s` |

**Penentu lebar field**, dipakai agar output float tidak menampilkan desimal berlebihan:

```cpp
float bil = 2.5;
cout << "bilangan = %10.2f\n" << bil;
```

**Escape sequence**:

| Escape | Arti |
|---|---|
| `\n` | Baris baru |
| `\t` | Tabulasi |
| `\\` | Backslash |
| `\"` | Tanda kutip ganda |
| `\'` | Tanda kutip tunggal |

### 1.4.2 Input `cin` dan `getchar()`

```cpp
#include <iostream>
using namespace std;

int main(){
    int inp;
    cin >> inp;
    cout << "nilai = " << inp;
    return 0;
}
```

`cin` tidak memerlukan penentu format seperti `printf`, karena operator `>>` langsung menyesuaikan diri dengan tipe variabel tujuan.

Berbeda dengan `cin` yang menunggu Enter dan bisa menerima banyak karakter sekaligus, `getchar()` hanya membaca satu karakter dan langsung melanjutkan eksekusi begitu satu tombol ditekan sehingga `getchar()` lebih cocok dipakai ketika program hanya butuh satu input pilihan (misalnya menu Y/N), bukan input berupa angka atau kalimat.

```cpp
#include <iostream>
using namespace std;

int main() {
    char ch;
    cout << "Masukkan sebuah karakter: ";
    ch = getchar();
    cout << "Karakter yang Anda masukkan adalah: " << ch << endl;
    return 0;
}
```

## 1.5 Operator

C++ menyediakan operator aritmatika, assignment, logika, unary, bitwise, dan kondisional.

### 1.5.1 Operator Aritmatika

```cpp
int W, X, Y; float Z;
X = 7; Y = 3; W = 1;
Z = (X + Y)/(Y + W);
cout << "Nilai z = " << Z << endl;
```

Tanda kurung `()` dipakai untuk mengubah urutan pengerjaan operator, sehingga `(X + Y)/(Y + W)` tidak dihitung sebagai `X + (Y/Y) + W` sesuai jenjang default operator.

### 1.5.2 Operator Assignment

`A += 7` ekuivalen dengan `A = A + 7`. Bentuk ringkas ini dipakai bukan hanya untuk menghemat penulisan, melainkan juga membuat intensi kode lebih jelas bahwa operasi yang terjadi adalah pembaruan nilai `A` berdasarkan nilai `A` sebelumnya, bukan penggantian nilai baru yang tidak berkaitan.

### 1.5.3 Operator Logika

```cpp
(kar > 'A') && (kar < 'Z')   // benar jika kar berada di antara 'A' dan 'Z'
(pilihan == 'Y') || (pilihan == 'y')  // benar jika salah satu terpenuhi
!operand                      // benar jika operand bernilai salah
```

### 1.5.4 Operator Unary Tipe dan `sizeof`

```cpp
Z = (float)(X + Y)/(Y + W);   // cast eksplisit ke float
```

Tanpa cast `(float)`, hasil pembagian antar `int` akan dibulatkan ke bawah sehingga hasil `2.5` bisa saja menjadi `2` jika seluruh operand bertipe integer, karena pembagian integer di C++ membuang bagian desimalnya, bukan membulatkan.

```cpp
cout << "ukuran variabel char " << sizeof(char) << endl;
```

`sizeof` berguna terutama untuk tipe data kompleks seperti struct, karena ukurannya bisa berbeda antar sistem dan tidak selalu bisa dihitung manual dari penjumlahan ukuran field-nya.

### 1.5.5 Operator Increment/Decrement

Perbedaan **pre-increment** (`++i`) dan **post-increment** (`i++`) terletak pada urutan penggunaan nilai:

```cpp
int r = 10, s;
s = 10 + ++r;   // r di-increment dulu (r=11), baru dipakai -> s=21
```

```cpp
int r = 10, s;
s = 10 + r++;   // r dipakai dulu (r=10), baru di-increment -> s=20, r=11
```

Perbedaan ini penting dipahami bukan sekadar posisi simbol `++` karena kesalahan memilih antara pre/post-increment dalam ekspresi majemuk adalah salah satu sumber bug yang sulit dilacak, sebab program tetap ter-compile tanpa error meski hasilnya berbeda dari yang diharapkan.

## 1.6 Pemodifikasi Tipe

- **`unsigned`** dipakai bila data dipastikan tidak akan bernilai negatif, sehingga jangkauan positifnya bisa dua kali lipat dari tipe signed dengan ukuran yang sama. Contoh: `unsigned int jumlah;`
- **`short`** variasi ukuran integer, bergantung sistem
- **`long`** menaikkan kapasitas jangkauan nilai. Contoh: `unsigned long int harga_rumah;`

## 1.7 Kondisional

### 1.7.1 `if`

```cpp
double tot_pembelian, diskon;
cin >> tot_pembelian;
diskon = 0;
if (tot_pembelian >= 100000)
    diskon = 0.05 * tot_pembelian;
```

### 1.7.2 `if-else`

```cpp
if (tot_pembelian >= 100000)
    diskon = 0.05 * tot_pembelian;
else
    diskon = 0;
```

Bentuk ini dapat disederhanakan memakai operator kondisional (ternary) `expr1 ? expr2 : expr3`, sehingga:

```cpp
diskon = (tot_pembelian >= 100000) ? 0.05 * tot_pembelian : 0;
```

Penyederhanaan ini dipakai bukan untuk kode yang lebih pendek semata, melainkan agar assignment tunggal terlihat sebagai satu kesatuan logis nilai `diskon` selalu dan hanya ditentukan dari satu ekspresi, bukan dari dua cabang assignment yang terpisah.

### 1.7.3 `switch`

```cpp
switch(kode_hari){
    case 1: case 2: case 3: case 4: case 5:
        cout << "Hari Kerja";
        break;
    case 6: case 7:
        cout << "Hari Libur";
        break;
    default:
        cout << "Kode masukan salah!!!";
}
```

`switch` dipilih dibanding rangkaian `if-else` panjang ketika kondisi yang diuji berupa kecocokan nilai tunggal (bukan rentang), karena strukturnya lebih terbaca dan menghindari pengulangan variabel yang sama di setiap kondisi. `break` di akhir tiap case wajib disertakan tanpa itu, eksekusi akan *fall through* ke case berikutnya meski kondisinya tidak cocok.

## 1.8 Perulangan

### 1.8.1 `for` dan `while`

```cpp
for (int i = 0; i < jum; i++){
    cout << "saya pintar\n";
}
```

setara dengan:

```cpp
int i = 0;
while (i < jum) {
    cout << "saya pintar\n";
    i++;
}
```

`for` dipilih ketika jumlah iterasi sudah diketahui sejak awal, karena inisialisasi, kondisi, dan update variabel kontrol terkumpul dalam satu baris sedangkan `while` lebih sesuai dipakai ketika kondisi berhenti bergantung pada sesuatu yang baru diketahui selama program berjalan.

### 1.8.2 `do...while`

```cpp
int i = 1, jum;
cin >> jum;
do {
    cout << "baris ke-" << i << endl;
    i++;
} while(i < jum);
```

Berbeda dari `while` yang mengecek kondisi di awal, `do...while` mengecek kondisi di akhir sehingga sekurang-kurangnya satu kali eksekusi selalu terjadi, sekalipun kondisinya sejak awal sudah salah. Struktur ini dipakai ketika suatu blok kode memang harus dijalankan minimal sekali, misalnya pada program menu yang harus ditampilkan dulu sebelum ada input untuk keluar.

## 1.9 Struktur

```cpp
struct tanggal {
    int tanggal;
    int bulan;
    int tahun;
};

struct data_rekam {
    char nama[31];
    tanggal tgl_lahir;
};

data_rekam info;
```

Elemen struktur diakses lewat tanda titik (`.`):

```cpp
cout << info.nama;
cout << info.tgl_lahir.tanggal << info.tgl_lahir.bulan << info.tgl_lahir.tahun;
```

Struct dipakai untuk mengelompokkan beberapa variabel dengan tipe berbeda ke dalam satu kesatuan logis bukan sekadar menyimpan data dalam variabel terpisah karena data seperti tanggal lahir (tanggal, bulan, tahun) secara semantik memang merepresentasikan satu entitas, sehingga pengelompokan lewat struct membuat kode lebih merepresentasikan makna datanya, bukan hanya tipe datanya.

**Kombinasi struct dengan array** dipakai ketika satu jenis record perlu disimpan berulang kali, misalnya data banyak siswa:

```cpp
#include <iostream>
#define MAX 5
using namespace std;

struct data{
    char nama[40];
    int nilai;
};

int main(){
    data siswa[MAX];
    for(int i = 0; i < MAX; i++){
        cout << "masukkan data ke-" << i+1 << endl;
        cout << "nama = ";
        cin >> siswa[i].nama;
        cout << "nilai = ";
        cin >> siswa[i].nilai;
    }

    cout << "\ndata siswa\n=======";
    for(int i = 0; i < MAX; i++){
        cout << "\n\ndata ke-" << i+1;
        cout << "\n\nnama = " << siswa[i].nama;
        cout << "\n\nnilai = " << siswa[i].nilai;
    }
    return 0;
}
```

## 1.10 Blok Program

```cpp
#include <iostream>
using namespace std;

float ctof(float celcius);   // deklarasi fungsi

int main(){
    float celcius, fahrenheit;
    cin >> celcius;
    fahrenheit = ctof(celcius);
    cout << celcius << " celcius adalah " << fahrenheit << " Fahrenheit" << endl;
    return 0;
}

float ctof(float celcius){   // definisi fungsi
    return celcius * 1.8 + 32;
}
```

Output program:
```
Nilai celcius? 10
10.000000 celcius adalah 50.000000 Fahrenheit
```

Deklarasi fungsi (`float ctof(float celcius);`) diletakkan sebelum `main()`, sedangkan definisinya (isi lengkap fungsi) diletakkan setelah `main()` bukan tanpa alasan, melainkan karena compiler memproses kode secara berurutan dari atas ke bawah, sehingga `main()` perlu sudah "mengenal" `ctof` sebelum memanggilnya, meski isi lengkap fungsinya baru didefinisikan belakangan.

## 1.11 Latihan

1. Buat program menerima dua bilangan bertipe `float`, keluarkan hasil penjumlahan, pengurangan, perkalian, dan pembagian.
2. Buat program menerima input angka (0–100) dan mengeluarkan penulisan angka tersebut dalam bentuk kata.
3. *(soal lanjutan belum lengkap pada dokumen sumber)*