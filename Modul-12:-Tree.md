**Tujuan Praktikum:**
1. Memahami konsep fungsi rekursif beserta kriterianya
2. Mengimplementasikan bentuk-bentuk fungsi rekursif (pangkat dan faktorial)
3. Memahami konsep tree, khususnya binary tree dan binary search tree (BST)
4. Mengimplementasikan binary search tree dengan pointer dalam bahasa C++, memakai struktur `Tree.h`, `Tree.cpp`, dan `main.cpp`

Modul ini terdiri dari dua bagian. Bagian 12.1–12.4 membahas rekursif, dan bagian 12.5–12.14 membahas tree. Urutan ini disengaja: hampir semua operasi pada tree ditulis secara rekursif, jadi rekursif harus dipahami lebih dulu.

## 12.1 Pengertian Rekursif

Rekursif adalah proses yang memanggil dirinya sendiri. Sub program rekursif adalah fungsi atau prosedur yang memanggil dirinya sendiri selama kondisi pemanggilannya dipenuhi. Prinsip ini erat kaitannya dengan induksi matematika: persoalan besar diselesaikan dengan menyelesaikan persoalan yang sama tetapi lebih kecil.

Contoh paling sederhana adalah pangkat dua. Secara matematis:

```
f(x) = 1                 , jika x = 0
f(x) = 2 * f(x - 1)      , jika x > 0
```

Dari rumus tersebut dapat dibuat algoritma rekursif:

```
function pangkat_2 (x : integer) -> integer
kamus
algoritma
    if (x = 0) then
        -> 1
    else
        -> 2 * pangkat_2(x - 1)
```

Jika dijalankan dengan `x = 4`, prosesnya terjadi dalam dua fase. Fase **turun**: pemanggilan terus bertambah sampai `x = 0`. Fase **naik**: setiap pemanggilan kembali ke pemanggilnya dengan membawa hasil.

```
pangkat_2(4)
= 2 * pangkat_2(3)
= 2 * (2 * pangkat_2(2))
= 2 * (2 * (2 * pangkat_2(1)))
= 2 * (2 * (2 * (2 * pangkat_2(0))))
= 2 * (2 * (2 * (2 * 1)))        <- kondisi khusus tercapai, fase naik dimulai
= 2 * (2 * (2 * 2))
= 2 * (2 * 4)
= 2 * 8
= 16
```

## 12.2 Kriteria Rekursif

Sub program rekursif harus memiliki dua hal:
1. **Kondisi khusus** (*base case*), yaitu kondisi yang menghentikan pemanggilan diri
2. **Pemanggilan diri** (*recursive case*), yang dijalankan bila kondisi khusus belum terpenuhi

Bentuk umumnya:

```
if kondisi khusus terpenuhi
    lakukan instruksi penghentian
else
    panggil diri sendiri dengan parameter yang MENDEKATI kondisi khusus
```

Kata kunci pada baris terakhir adalah **mendekati**. Memiliki kondisi khusus saja tidak cukup. Setiap pemanggilan harus membawa parameter satu langkah lebih dekat ke kondisi itu. Jika tidak, kondisi khusus tidak pernah tercapai, pemanggilan tidak pernah berhenti, dan program crash. Contoh nyatanya dibahas pada bagian 12.4.

## 12.3 Kekurangan Rekursif

Rekursif sering menghasilkan program yang lebih singkat dan lebih mudah dibaca, tetapi ada harganya. Setiap pemanggilan fungsi menyimpan satu **activation record** di *stack*: parameter, variabel lokal, dan alamat kembali. Akibatnya:
1. Memori yang dipakai bertambah sebanding dengan **kedalaman** rekursi, karena semua activation record yang belum selesai harus disimpan sekaligus
2. Waktu eksekusi bertambah karena pengelolaan activation record pada setiap pemanggilan
3. Kedalaman rekursi dibatasi ukuran stack (umumnya 8 MB pada Linux). Jika terlampaui, program crash

Gunakan penyelesaian rekursif hanya jika:
- Penyelesaian sulit dilakukan secara iteratif (perulangan)
- Efisiensi cara rekursif sudah memadai
- Kejelasan logika lebih penting daripada efisiensi

Pada tree, kedalaman rekursi sama dengan **tinggi tree**, sehingga batasan nomor 3 akan muncul lagi pada bagian 12.9.

## 12.4 Contoh Rekursif

Dua contoh berikut ditulis dalam satu file, `rekursif.cpp`: menghitung pangkat `x^y` dan faktorial `n!`.

```cpp
#include <iostream>
using namespace std;

long long pangkat(long long x, int y);
long long faktorial(int a);

int main(){
    long long x;
    int y, n;

    cout << "menghitung x^y" << endl;
    cout << "x = "; cin >> x;
    cout << "y = "; cin >> y;
    if (y < 0){
        cout << "y harus >= 0." << endl;
    } else {
        cout << x << "^" << y << " = " << pangkat(x, y) << endl;
    }

    cout << "menghitung n!" << endl;
    cout << "n = "; cin >> n;
    if (n < 0 || n > 20){
        cout << "n harus 0..20 (21! melebihi batas long long)." << endl;
    } else {
        cout << n << "! = " << faktorial(n) << endl;
    }
    return 0;
}

long long pangkat(long long x, int y){
    if (y == 0){
        return 1;                       // kondisi khusus: berhenti
    } else if (y > 0){
        return x * pangkat(x, y - 1);   // memanggil diri sendiri, y semakin kecil
    } else {
        return 0;                       // y negatif: tidak didefinisikan untuk bilangan bulat
    }
}

long long faktorial(int a){
    if (a == 0 || a == 1){
        return 1;                       // kondisi khusus: berhenti
    } else if (a > 1){
        return a * faktorial(a - 1);    // memanggil diri sendiri, a semakin kecil
    } else {
        return 0;                       // a negatif: faktorial tidak terdefinisi
    }
}
```

Perintah kompilasi dan eksekusi:

```
g++ rekursif.cpp -o rekursif && ./rekursif
```

Dengan masukan `x = 2`, `y = 10`, dan `n = 5`:

```
menghitung x^y
x = 2
y = 10
2^10 = 1024
menghitung n!
n = 5
5! = 120
```

Kedua fungsi mengikuti kriteria pada bagian 12.2:

| | `pangkat(x, y)` | `faktorial(a)` |
|---|---|---|
| Kondisi khusus | `y == 0` → 1 | `a == 0` atau `a == 1` → 1 |
| Pemanggilan diri | `x * pangkat(x, y - 1)` | `a * faktorial(a - 1)` |
| Parameter mendekati kondisi khusus | `y` turun 1 | `a` turun 1 |

### Kondisi Khusus yang Salah

Kondisi khusus `pangkat` ditulis `y == 0`, bukan `y == 1`. Perhatikan versi berikut, yang memakai `y == 1` sebagai kondisi berhenti:

```cpp
int pangkat(int x, int y){
    if (y == 1) return x;
    else return x * pangkat(x, y - 1);
}
```

Fungsi ini benar untuk `y >= 1`, tetapi pada `pangkat(2, 0)` nilai `y` menjadi 0, -1, -2, dan seterusnya, **tidak pernah bernilai 1**. Pemanggilan tidak pernah berhenti sampai stack habis. Hasil uji: tanpa sanitizer program berhenti dengan *Segmentation fault*, dan dengan `-fsanitize=address` dilaporkan sebagai `stack-overflow`. Kondisi khusus `y == 0` sekaligus menangani `y = 0`, yaitu `x^0 = 1`.

### Batas Nilai

- `faktorial` memakai `long long` dan hanya benar sampai `n = 20`. Nilai `21!` (51090942171709440000) melebihi batas `long long` (9223372036854775807), sehingga `main` menolak `n > 20`. Tanpa penjagaan ini hasilnya salah tanpa pesan kesalahan apa pun.
- `pangkat` juga bisa melampaui batas untuk `x` dan `y` yang besar, dengan akibat yang sama.
- Cabang `else` yang mengembalikan 0 (untuk `y` atau `a` negatif) hanyalah penanda "tidak terdefinisi". Pemanggil tetap harus memeriksa masukannya, seperti pada `main`.

## 12.5 Pengertian Tree

List, stack, dan queue adalah struktur data **linear**: setiap elemen paling banyak memiliki satu elemen sesudahnya. Tree adalah struktur data **non-linear**: satu elemen dapat memiliki beberapa elemen di bawahnya.

Tree adalah graf tak berarah yang terhubung dan tidak mengandung sirkuit. Karakteristik tree T:
1. T boleh kosong (*empty tree*)
2. Hanya ada satu node tanpa pendahulu, disebut **akar** (*root*)
3. Semua node lainnya memiliki tepat satu pendahulu, disebut **orangtua** (*parent*)

Definisi ini sendiri bersifat rekursif: tree adalah sebuah akar yang diikuti nol atau lebih **subtree**, dan setiap subtree juga sebuah tree. Karena itulah operasi pada tree hampir selalu paling mudah ditulis secara rekursif.

Cara membaca diagram pada modul ini:
- Setiap lingkaran adalah satu node, dan panah menunjuk dari orangtua ke anak
- Pada binary tree, anak yang digambar di sebelah kiri bawah adalah `left` dan yang di kanan bawah adalah `right`. Node yang hanya punya satu anak tetap digambar di sisi yang sebenarnya
- Node berwarna **kuning** adalah node yang sedang dibahas (misalnya node yang baru dipasang atau lintasan pencarian), dan node berwarna **merah** menandai pelanggaran aturan atau node yang akan dihapus

Gambar berikut dipakai untuk menjelaskan istilah-istilah pada tree. Node kuning adalah lintasan dari `A` ke `J`.

```mermaid
flowchart TD
    nA((A))
    nB((B))
    nE((E))
    nH((H))
    nI((I))
    nJ((J))
    nF((F))
    nC((C))
    nD((D))
    nG((G))
    nK((K))
    nL((L))
    nM((M))
    nA --> nB
    nB --> nE
    nE --> nH
    nE --> nI
    nE --> nJ
    nB --> nF
    nA --> nC
    nA --> nD
    nD --> nG
    nG --> nK
    nK --> nL
    nK --> nM
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class nA,nB,nE,nJ hl
```

| Istilah | Penjelasan | Pada gambar |
|---|---|---|
| Anak (*child*) dan orangtua (*parent*) | Node di bawah suatu node adalah anaknya, dan node di atasnya adalah orangtuanya | `B`, `C`, `D` adalah anak `A`; `A` adalah orangtua mereka |
| Lintasan (*path*) | Urutan node dari satu node ke keturunannya. Panjang lintasan adalah jumlah **edge** (panah) yang dilalui | Lintasan `A` ke `J` adalah `A, B, E, J`, panjangnya 3 |
| Saudara kandung (*sibling*) | Node-node yang memiliki orangtua yang sama | `F` saudara `E`, tetapi `G` bukan saudara `E` karena orangtuanya `D` |
| Derajat (*degree*) | Jumlah anak suatu node. Derajat maksimum semua node adalah derajat tree | Derajat `A` = 3, `D` = 1, `C` = 0; tree berderajat 3 |
| Daun (*leaf*) | Node berderajat 0 (tidak punya anak) | `H`, `I`, `J`, `F`, `C`, `L`, `M` |
| Simpul dalam (*internal node*) | Node yang punya anak | `A`, `B`, `D`, `E`, `G`, `K` |
| Level | Jarak node dari akar, dihitung dalam edge. Level akar adalah 0 | `A` level 0, `E` level 2, `L` level 4 |
| Tinggi (*height*) | Panjang lintasan terpanjang dari akar ke sebuah daun, dihitung dalam edge | Lintasan terpanjang `A, D, G, K, L`, sehingga tinggi tree 4 |

Tinggi dihitung dalam **edge**, bukan dalam jumlah node, agar konsisten dengan panjang lintasan. Dengan aturan ini, tree yang hanya berisi satu node (akar saja) bertinggi 0.

## 12.6 Jenis-Jenis Tree

### 12.6.1 Ordered Tree

Ordered tree adalah tree yang urutan anak-anaknya **penting**. Contohnya daftar isi buku: bab 1 harus tampil sebelum bab 2. Pada ordered tree, node `A` dengan anak `(B, C)` dianggap berbeda dengan `A` dengan anak `(C, B)`.

### 12.6.2 Binary Tree

Pada binary tree, setiap node memiliki **paling banyak 2 anak** tanpa pengecualian, yang dibedakan sebagai anak **kiri** (`left`) dan anak **kanan** (`right`). Pada level `r` (akar berada di level 0), jumlah node maksimum adalah **2^r**. Tree bertinggi `h` memiliki paling banyak **2^(h+1) − 1** node.

**A. Complete Binary Tree**

Binary tree disebut *complete* jika semua level terisi penuh, kecuali level terakhir yang boleh tidak penuh, dengan syarat node pada level terakhir terisi **dari kiri ke kanan** tanpa celah. Complete tree dengan `n` node bentuknya unik.

Jika node diberi nomor 1, 2, 3, ... level demi level dari kiri ke kanan, maka untuk node bernomor `K`:
1. Anak kiri: `2K`
2. Anak kanan: `2K + 1`
3. Orangtua: `⌊K / 2⌋`

Rumus ini memungkinkan complete tree disimpan di dalam array tanpa pointer sama sekali. Pada gambar berikut, node `3` hanya punya anak kiri (`6 = 2 × 3`), dan itu sah karena `3` berada di ujung level terakhir.

```mermaid
flowchart TD
    n1((1))
    n2((2))
    n4((4))
    n5((5))
    n3((3))
    n6((6))
    h1[" "]:::hid
    n1 --> n2
    n2 --> n4
    n2 --> n5
    n1 --> n3
    n3 --> n6
    n3 ~~~ h1
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
```

**B. Extended Binary Tree**

Extended binary tree (2-tree) adalah binary tree yang setiap node-nya memiliki tepat **0 atau 2 anak**. Node dengan 2 anak disebut *internal node*, dan node dengan 0 anak disebut *external node*.

**C. Binary Search Tree (BST)**

BST adalah binary tree yang terurut dengan aturan: untuk **setiap** node, semua key pada subtree kiri **lebih kecil** daripada key node tersebut, dan semua key pada subtree kanan **lebih besar**.

Kata "semua" penting. Memeriksa anak langsungnya saja tidak cukup. Pada gambar berikut, `600` lebih besar daripada orangtuanya (`300`), tetapi `600` berada di subtree kiri `500` sedangkan `600 > 500`. Tree ini **bukan** BST:

```mermaid
flowchart TD
    n500((500))
    n300((300))
    h1[" "]:::hid
    n600((600))
    n700((700))
    n500 --> n300
    n300 ~~~ h1
    n300 --> n600
    n500 --> n700
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n600 hl2
```

Akibatnya, pencarian `600` mulai dari akar akan berbelok ke kanan (karena `600 > 500`) menuju `700`, dan `600` tidak akan pernah ditemukan walaupun ada di dalam tree.

**D. AVL Tree**

AVL tree adalah BST yang menjaga selisih tinggi subtree kiri dan subtree kanan **setiap node** paling besar 1. Aturan ini dijaga dengan operasi rotasi setiap kali ada insert atau delete. Alasan keberadaannya dijelaskan pada bagian 12.9: BST biasa dapat merosot menjadi sebuah rantai.

**E. Heap Tree**

Heap adalah complete binary tree yang memenuhi syarat urutan antara orangtua dan anak-anaknya:
- **Min-heap**: nilai orangtua selalu lebih kecil atau sama dengan nilai kedua anaknya
- **Max-heap**: nilai orangtua selalu lebih besar atau sama dengan nilai kedua anaknya

Dengan penomoran seperti pada complete tree, min-heap memenuhi `R[i] ≤ R[2i]` dan `R[i] ≤ R[2i+1]`. Heap **bukan** BST: tidak ada aturan kiri lebih kecil dari kanan, hanya aturan orangtua terhadap anak. Karena berbentuk complete tree, satu node (paling akhir) bisa saja hanya punya satu anak.

Praktikum ini difokuskan pada **Binary Search Tree**.

## 12.7 Struktur Data — `Tree.h`

Gaya penulisan mengikuti modul-modul sebelumnya: tanpa `typedef` maupun macro, memakai `mhs` dan `elmTree*` langsung. Key yang dipakai untuk mengurutkan BST adalah **NIM**.

```cpp
/* file: Tree.h */
#ifndef TREE_H_INCLUDED
#define TREE_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

struct mhs {
    string nama;
    string nim;
};

struct elmTree {
    mhs info;          // data mahasiswa yang disimpan node
    elmTree* left;     // pointer ke anak kiri (NIM lebih kecil)
    elmTree* right;    // pointer ke anak kanan (NIM lebih besar)
};

struct Tree {
    elmTree* root;     // pointer ke akar tree
};

void createTree(Tree &T);
bool empty(Tree T);
elmTree* newNode(string nama, string nim);
bool insertNode(elmTree* &root, elmTree* p);
elmTree* findNode(elmTree* root, string nim);
void preOrder(elmTree* root);
void inOrder(elmTree* root);
void postOrder(elmTree* root);

#endif
```

Dua hal yang perlu diperhatikan:

**1. Pointer `left` dan `right` tidak saling menunjuk.** Sekilas node ini mirip node doubly linked list (Modul 6) karena sama-sama memiliki dua pointer, tetapi artinya berbeda:

| | Doubly Linked List (Modul 6) | Binary Tree |
|---|---|---|
| Pointer pada node | `next` dan `prev` | `left` dan `right` |
| Arah pointer | saling menunjuk bolak-balik | keduanya menunjuk **ke bawah**, tidak ada pointer ke atas |
| Pointer pada struktur | `first` dan `last` | `root` |
| Bentuk | satu jalur lurus | bercabang |
| Urutan elemen | urutan penyisipan | ditentukan nilai key (pada BST) |

**2. NIM dibandingkan sebagai `string`**, yaitu urut huruf per huruf, bukan urut nilai angka. Selama semua NIM **berpanjang sama** (misalnya semuanya 3 digit), urutannya sama dengan urutan angka. Jika panjangnya berbeda, hasilnya bisa mengejutkan: `"9"` dianggap lebih besar daripada `"10"` karena karakter `'9'` lebih besar daripada `'1'`. Pada percobaan, memasukkan `"9"` lalu `"10"` menghasilkan `10` sebagai anak **kiri** dari `9`. Karena itu semua contoh pada modul ini memakai NIM 3 digit.

Prototype yang tersedia: `createTree`, `empty`, dan `newNode` seperti pada modul sebelumnya, ditambah `insertNode`, `findNode`, serta tiga fungsi penelusuran `preOrder`, `inOrder`, `postOrder`. Fungsi-fungsi rekursif menerima **pointer ke node** (`elmTree* root`), bukan `Tree`, karena setiap subtree juga sebuah tree: pemanggilan rekursif cukup mengirim `root->left` atau `root->right`. Struktur `Tree` dipakai oleh `main` untuk menyimpan akar tree utama, dan fungsi rekursif dipanggil dengan `T.root`.

## 12.8 Pembentukan Komponen-Komponen Tree

**A. Pembentukan Tree — `createTree`**

```cpp
void createTree(Tree &T){
    T.root = nullptr;
}
```

Tree kosong ditandai `root` bernilai `nullptr`. Jika `root` dibiarkan berisi alamat acak, `insertNode` pertama menganggap tree sudah berisi node dan menelusuri alamat sembarang, lalu program crash.

**B. Pengecekan Tree — `empty`**

```cpp
bool empty(Tree T){
    return (T.root == nullptr);
}
```

**C. Pembuatan Node Baru — `newNode`**

```cpp
elmTree* newNode(string nama, string nim){
    elmTree* p = new elmTree;
    p->info.nama = nama;
    p->info.nim = nim;
    p->left = nullptr;
    p->right = nullptr;
    return p;
}
```

Kedua pointer (`left` dan `right`) diisi `nullptr` karena node baru belum tersambung ke node manapun. Node yang baru dibuat selalu berstatus **daun**.

## 12.9 Insert

Aturan memasukkan node ke BST:
1. Jika key node baru **lebih kecil** daripada key node yang sedang ditunjuk, masukkan ke **subtree kiri**
2. Jika **lebih besar**, masukkan ke **subtree kanan**
3. Jika tempat yang dituju kosong, pasang node baru di sana

Gambar berikut menunjukkan insert `200`, lalu `500`, lalu `400` (node kuning adalah node yang baru dipasang):

**Insert(200)** — tree kosong, `200` menjadi akar:

```mermaid
flowchart TD
    n200((200))
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n200 hl
```

**Insert(500)** — `500 > 200`, sehingga masuk ke kanan `200`:

```mermaid
flowchart TD
    n200((200))
    h1[" "]:::hid
    n500((500))
    n200 ~~~ h1
    n200 --> n500
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n500 hl
```

**Insert(400)** — `400 > 200` (ke kanan), lalu `400 < 500` (ke kiri `500`):

```mermaid
flowchart TD
    n200((200))
    h1[" "]:::hid
    n500((500))
    n400((400))
    h2[" "]:::hid
    n200 ~~~ h1
    n200 --> n500
    n500 --> n400
    n500 ~~~ h2
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n400 hl
```

```cpp
bool insertNode(elmTree* &root, elmTree* p){
    if (root == nullptr){
        root = p;                               // tempat kosong ditemukan -> pasang node di sini
        return true;
    } else if (p->info.nim < root->info.nim){
        return insertNode(root->left, p);       // lebih kecil -> subtree kiri
    } else if (p->info.nim > root->info.nim){
        return insertNode(root->right, p);      // lebih besar -> subtree kanan
    } else {
        return false;                           // NIM sama -> ditolak, node p tidak dipasang
    }
}
```

### Mengapa Parameternya `elmTree* &root`

Parameter `root` bertipe **referensi ke pointer**. Perhatikan jalannya `Insert(400)` pada gambar terakhir:

```
insertNode(T.root, p)                  // root = akar (200)           -> 400 > 200, ke kanan
insertNode(T.root->right, p)           // root = anak kanan 200 (500) -> 400 < 500, ke kiri
insertNode(T.root->right->left, p)     // root = anak kiri 500 (isinya nullptr) -> root = p
```

Pada pemanggilan terakhir, `root` adalah **nama lain** dari field `left` milik node `500`. Jadi baris `root = p;` benar-benar mengisi field `left` milik `500`, tanpa perlu menyimpan pointer ke orangtuanya.

Jika parameternya ditulis `elmTree* root` (tanpa `&`), `root` hanyalah salinan. Baris `root = p;` hanya mengubah salinan itu, lalu hilang saat fungsi selesai. Hasil uji pada tree kosong: fungsi mengembalikan `true` (seolah berhasil), tree tetap kosong, dan node `p` bocor di memori. Kesalahan seperti ini sulit dilacak karena tidak ada pesan kesalahan apa pun.

### Kasus Khusus dan Urutan Pengecekan

Berbeda dengan insert pada doubly linked list (Modul 6), `insertNode` **tidak perlu** kasus khusus untuk tree kosong. Tree kosong sudah tertangani oleh kondisi khusus rekursif `root == nullptr`, yang kebetulan juga merupakan "tempat kosong" tempat node dipasang.

Pengecekan `root == nullptr` harus berada **paling pertama**. Jika dibalik, ekspresi `root->info.nim` pada baris berikutnya mengakses alamat kosong saat sampai di ujung tree, dan program crash.

### NIM yang Sama

Jika NIM sudah ada, node ditolak dan fungsi mengembalikan `false`. Node `p` sudah dialokasikan oleh pemanggil lewat `newNode`, sehingga **pemanggil yang bertanggung jawab** membebaskannya dengan `delete` (lihat `main.cpp`). Jika tidak, node itu bocor. Prinsipnya sama seperti pada modul sebelumnya: fungsi struktur data tidak membebaskan node yang tidak dialokasikannya.

### Bentuk Tree Bergantung pada Urutan Insert

Empat key yang sama menghasilkan tree yang berbeda bentuk, tergantung urutan pemasukannya.

Insert `100, 200, 300, 400` (urut naik) — setiap key baru lebih besar daripada semua key sebelumnya, sehingga selalu masuk ke kanan dan tree menjadi **rantai** bertinggi 3:

```mermaid
flowchart TD
    n100((100))
    h1[" "]:::hid
    n200((200))
    h2[" "]:::hid
    n300((300))
    h3[" "]:::hid
    n400((400))
    n100 ~~~ h1
    n100 --> n200
    n200 ~~~ h2
    n200 --> n300
    n300 ~~~ h3
    n300 --> n400
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
```

Insert `200, 100, 300, 400` — tree lebih seimbang dan bertinggi 2:

```mermaid
flowchart TD
    n200((200))
    n100((100))
    n300((300))
    h1[" "]:::hid
    n400((400))
    n200 --> n100
    n200 --> n300
    n300 ~~~ h1
    n300 --> n400
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
```

Biaya insert dan search sebanding dengan **tinggi tree**, bukan jumlah node. Pada tree seimbang tinggi sekitar log₂(n), sedangkan pada rantai tinggi n − 1, dan BST berubah menjadi linked list biasa. Data yang dimasukkan **sudah terurut** (misalnya NIM yang dicatat berdasarkan urutan pendaftaran) adalah kasus terburuk. Inilah alasan AVL tree dan jenis tree seimbang lainnya ada.

Tinggi tree juga menentukan kedalaman rekursi (bagian 12.3). Pada percobaan di Linux dengan stack 8 MB tanpa optimasi, fungsi rekursif pada tree berbentuk rantai masih berjalan pada 150.000 node, tetapi 200.000 node menghasilkan *Segmentation fault*. Untuk data kecil hal ini tidak terasa, tetapi pada data besar atau pada perangkat dengan stack kecil, kedalaman rekursi harus diperhitungkan.

## 12.10 Search

Pencarian pada BST memanfaatkan urutan key. Langkahnya:
1. Mulai dari akar, bandingkan key yang dicari dengan key node yang ditunjuk
2. Jika **sama**, node ditemukan
3. Jika key yang dicari **lebih kecil**, lanjutkan ke **anak kiri**. Jika **lebih besar**, lanjutkan ke **anak kanan**
4. Ulangi langkah 2–3. Jika pointer sampai `nullptr`, key tidak ada di dalam tree

Setiap langkah membuang satu subtree sekaligus dari pencarian, karena BST menjamin key yang dicari tidak mungkin berada di sana.

Contoh pada tree uji berikut (node kuning adalah lintasan pencarian untuk NIM `400`):

```mermaid
flowchart TD
    n500((500))
    n300((300))
    n200((200))
    n400((400))
    n700((700))
    n500 --> n300
    n300 --> n200
    n300 --> n400
    n500 --> n700
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n500,n300,n400 hl
```

| Langkah | Node yang ditunjuk | Perbandingan | Tindakan |
|---|---|---|---|
| 1 | `500` | `400 < 500` | ke anak kiri |
| 2 | `300` | `400 > 300` | ke anak kanan |
| 3 | `400` | `400 == 400` | **ditemukan** |

Hanya 3 node yang diperiksa dari 5 node yang ada.

```cpp
elmTree* findNode(elmTree* root, string nim){
    if (root == nullptr){
        return nullptr;                         // sampai ujung, tidak ketemu
    } else if (nim == root->info.nim){
        return root;                            // ketemu
    } else if (nim < root->info.nim){
        return findNode(root->left, nim);       // cari di subtree kiri
    } else {
        return findNode(root->right, nim);      // cari di subtree kanan
    }
}
```

Fungsi mengembalikan **alamat node** yang cocok, atau `nullptr` jika tidak ada, sama seperti `findElm` pada Modul 5. Pencarian `999` pada tree yang sama berakhir di `nullptr` setelah melewati `500` dan `700`.

Biaya pencarian sebanding dengan tinggi tree. Pada tree seimbang biaya ini jauh lebih kecil daripada menyusuri linked list satu per satu, tetapi pada tree yang merosot menjadi rantai biayanya sama dengan linked list.

## 12.11 Update

**Mengubah data selain key** (misalnya `nama`) sederhana: cari node dengan `findNode`, lalu ubah langsung. Posisi node tidak terpengaruh karena BST hanya mengurutkan berdasarkan `nim`.

```cpp
elmTree* q = findNode(T.root, "400");
if (q != nullptr){
    q->info.nama = "Eko Baru";
}
```

**Mengubah key** (`nim`) **tidak boleh** dilakukan dengan mengisi `q->info.nim` langsung. Posisi node ditentukan oleh key-nya, sehingga key baru bisa membuat node berada di tempat yang salah dan merusak aturan BST (seperti pada gambar `600` di bagian 12.6). Caranya adalah menghapus node lama dari tree, lalu memasukkan node dengan key baru memakai `insertNode`. Proses ini disebut regenerasi. Operasi hapus dikerjakan pada latihan C.

## 12.12 Traversal pada Binary Tree

Traversal adalah mengunjungi seluruh node tree tepat satu kali. Pada binary tree dengan akar `R`, subtree kiri `T1`, dan subtree kanan `T2`, ada tiga urutan kunjungan:

1. **Pre-order**: `R`, `T1`, `T2`
   - kunjungi `R`
   - kunjungi `T1` secara pre-order
   - kunjungi `T2` secara pre-order
2. **In-order**: `T1`, `R`, `T2`
   - kunjungi `T1` secara in-order
   - kunjungi `R`
   - kunjungi `T2` secara in-order
3. **Post-order**: `T1`, `T2`, `R`
   - kunjungi `T1` secara post-order
   - kunjungi `T2` secara post-order
   - kunjungi `R`

Contoh pada tree berikut:

```mermaid
flowchart TD
    n1((1))
    n2((2))
    n5((5))
    n10((10))
    h1[" "]:::hid
    n7((7))
    n4((4))
    n8((8))
    n9((9))
    n1 --> n2
    n2 --> n5
    n5 --> n10
    n5 ~~~ h1
    n2 --> n7
    n1 --> n4
    n4 --> n8
    n4 --> n9
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
```

| Urutan | Hasil |
|---|---|
| Pre-order | 1 - 2 - 5 - 10 - 7 - 4 - 8 - 9 |
| In-order | 10 - 5 - 2 - 7 - 1 - 8 - 4 - 9 |
| Post-order | 10 - 5 - 7 - 2 - 8 - 9 - 4 - 1 |

Ketiganya ditulis dengan pola yang sama. Satu-satunya perbedaan adalah **posisi baris yang mengunjungi `R`** (pada program ini, baris `cout`) terhadap dua pemanggilan rekursif:

```cpp
void preOrder(elmTree* root){
    if (root != nullptr){
        cout << "NIM: " << root->info.nim << " - " << root->info.nama << endl;   // R
        preOrder(root->left);                                                    // T1
        preOrder(root->right);                                                   // T2
    }
}

void inOrder(elmTree* root){
    if (root != nullptr){
        inOrder(root->left);                                                     // T1
        cout << "NIM: " << root->info.nim << " - " << root->info.nama << endl;   // R
        inOrder(root->right);                                                    // T2
    }
}

void postOrder(elmTree* root){
    if (root != nullptr){
        postOrder(root->left);                                                   // T1
        postOrder(root->right);                                                  // T2
        cout << "NIM: " << root->info.nim << " - " << root->info.nama << endl;   // R
    }
}
```

Masing-masing punya kegunaan sendiri:
- **In-order** pada BST menghasilkan key **terurut naik**. Inilah alasan BST bisa dipakai untuk mengurutkan data.
- **Pre-order** mengunjungi orangtua sebelum anaknya, sehingga cocok untuk menyalin tree.
- **Post-order** mengunjungi anak sebelum orangtuanya, sehingga cocok untuk menghapus tree (lihat latihan A).

Perhatikan bahwa pesan "Tree kosong." **tidak** dicetak di dalam fungsi traversal. Fungsi rekursif dipanggil untuk setiap subtree kosong (setiap `nullptr`), sehingga pesan itu akan tercetak berulang kali di tengah daftar data. Pengecekan tree kosong dilakukan sekali oleh pemanggil, yaitu `main`.

## 12.13 Program Lengkap (3 File)

**Tree.h** — sudah dibahas pada bagian 12.7.

**Tree.cpp** — implementasi semua fungsi:

```cpp
#include "Tree.h"

void createTree(Tree &T){
    T.root = nullptr;
}

bool empty(Tree T){
    return (T.root == nullptr);
}

elmTree* newNode(string nama, string nim){
    elmTree* p = new elmTree;
    p->info.nama = nama;
    p->info.nim = nim;
    p->left = nullptr;
    p->right = nullptr;
    return p;
}

bool insertNode(elmTree* &root, elmTree* p){
    if (root == nullptr){
        root = p;                               // tempat kosong ditemukan -> pasang node di sini
        return true;
    } else if (p->info.nim < root->info.nim){
        return insertNode(root->left, p);       // lebih kecil -> subtree kiri
    } else if (p->info.nim > root->info.nim){
        return insertNode(root->right, p);      // lebih besar -> subtree kanan
    } else {
        return false;                           // NIM sama -> ditolak, node p tidak dipasang
    }
}

elmTree* findNode(elmTree* root, string nim){
    if (root == nullptr){
        return nullptr;                         // sampai ujung, tidak ketemu
    } else if (nim == root->info.nim){
        return root;                            // ketemu
    } else if (nim < root->info.nim){
        return findNode(root->left, nim);       // cari di subtree kiri
    } else {
        return findNode(root->right, nim);      // cari di subtree kanan
    }
}

void preOrder(elmTree* root){
    if (root != nullptr){
        cout << "NIM: " << root->info.nim << " - " << root->info.nama << endl;   // R
        preOrder(root->left);                                                    // T1
        preOrder(root->right);                                                   // T2
    }
}

void inOrder(elmTree* root){
    if (root != nullptr){
        inOrder(root->left);                                                     // T1
        cout << "NIM: " << root->info.nim << " - " << root->info.nama << endl;   // R
        inOrder(root->right);                                                    // T2
    }
}

void postOrder(elmTree* root){
    if (root != nullptr){
        postOrder(root->left);                                                   // T1
        postOrder(root->right);                                                  // T2
        cout << "NIM: " << root->info.nim << " - " << root->info.nama << endl;   // R
    }
}
```

**main.cpp** — program utama bergaya menu:

```cpp
#include "Tree.h"

int main(){
    Tree T;
    createTree(T);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Tambah mahasiswa" << endl;
        cout << "2. Cari mahasiswa berdasarkan NIM" << endl;
        cout << "3. Tampilkan data (pre-order)" << endl;
        cout << "4. Tampilkan data (in-order)" << endl;
        cout << "5. Tampilkan data (post-order)" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            string nama, nim;
            cout << "NIM: "; cin >> nim;
            cout << "Nama: "; cin >> nama;
            elmTree* p = newNode(nama, nim);
            if (!insertNode(T.root, p)){
                cout << "NIM sudah ada, data ditolak." << endl;
                delete p;                       // node tidak jadi dipasang -> bebaskan
            }
        } else if (pilih == 2){
            string nim;
            cout << "NIM yang dicari: "; cin >> nim;
            elmTree* q = findNode(T.root, nim);
            if (q == nullptr){
                cout << "NIM tidak ditemukan." << endl;
            } else {
                cout << "Ditemukan: " << q->info.nama << endl;
            }
        } else if (pilih >= 3 && pilih <= 5){
            if (empty(T)){
                cout << "Tree kosong." << endl;
            } else if (pilih == 3){
                preOrder(T.root);
            } else if (pilih == 4){
                inOrder(T.root);
            } else {
                postOrder(T.root);
            }
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp Tree.cpp -o main && ./main
```

Skenario uji 1: tambah `500 Adis`, `300 Budi`, `700 Citra`, `200 Dina`, dan `400 Eko` (menu 1), tampilkan in-order (menu 4), pre-order (menu 3), dan post-order (menu 5), lalu cari `400` dan `999` (menu 2). Tree yang terbentuk:

```mermaid
flowchart TD
    n500((500))
    n300((300))
    n200((200))
    n400((400))
    n700((700))
    n500 --> n300
    n300 --> n200
    n300 --> n400
    n500 --> n700
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
```

Output program:
```
NIM: 200 - Dina
NIM: 300 - Budi
NIM: 400 - Eko
NIM: 500 - Adis
NIM: 700 - Citra
NIM: 500 - Adis
NIM: 300 - Budi
NIM: 200 - Dina
NIM: 400 - Eko
NIM: 700 - Citra
NIM: 200 - Dina
NIM: 400 - Eko
NIM: 300 - Budi
NIM: 700 - Citra
NIM: 500 - Adis
Ditemukan: Eko
NIM tidak ditemukan.
```

Tiga kelompok lima baris pertama berasal dari tiga pemanggilan tampil. Kelompok pertama (in-order) terurut naik menurut NIM: `200, 300, 400, 500, 700`. Kelompok kedua (pre-order) dimulai dari akar `500`, lalu seluruh subtree kiri, lalu subtree kanan. Kelompok ketiga (post-order) diakhiri akar `500`, karena akar dikunjungi paling terakhir. Dua baris terakhir adalah hasil pencarian: `400` ditemukan, `999` tidak.

Skenario uji 2 (kasus tepi): tampilkan in-order saat tree masih kosong, tambah `500 Adis`, tambah `500 Budi` (NIM kembar), lalu tampilkan in-order.

Output program:
```
Tree kosong.
NIM sudah ada, data ditolak.
NIM: 500 - Adis
```

Skenario ini menguji tiga hal sekaligus: tree kosong tidak membuat traversal crash, NIM kembar ditolak (dan node-nya dibebaskan oleh `main`), dan data pertama tetap utuh, tidak tertimpa data `Budi`.

Untuk menangkap kesalahan memori lebih awal, kompilasi juga dengan sanitizer:

```
g++ -g -fsanitize=address main.cpp Tree.cpp -o main && ./main
```

Program akan melaporkan **memory leak** saat selesai jika tree masih berisi node, karena node tidak pernah di-`delete`. Laporan ini diharapkan untuk saat ini, dan akan diselesaikan pada latihan A.

## 12.14 Latihan Tambahan — Coba Sendiri

Operasi dasar (insert, search, dan tiga traversal) sudah diimplementasikan penuh di atas. Operasi berikut sengaja **belum diisi**. Kerjakan sendiri dengan gaya yang sama, lalu tambahkan prototype-nya di `Tree.h`.

### A. Menghapus Seluruh Tree — `deleteAll`

```cpp
void deleteAll(elmTree* &root){
    // TODO: isi sendiri
    // petunjuk: gunakan pola POST-ORDER
    //   1. hapus seluruh subtree kiri
    //   2. hapus seluruh subtree kanan
    //   3. baru hapus node ini (delete), lalu root = nullptr
    // kondisi khusus: root == nullptr -> tidak melakukan apa-apa
}
```

Urutannya harus post-order: anak dihapus **sebelum** orangtuanya. Jika `delete root;` dijalankan lebih dulu, node itu sudah dibebaskan ketika baris berikutnya membaca `root->left`, yaitu *use-after-free*. Hal ini sudah diuji dengan `-fsanitize=address` dan dilaporkan sebagai `heap-use-after-free`.

Panggil `deleteAll(T.root);` di `main` tepat sebelum `return 0;`, lalu kompilasi ulang dengan `-fsanitize=address`. Laporan memory leak pada bagian 12.13 seharusnya hilang.

### B. Tinggi dan Jumlah Node

```cpp
int tinggi(elmTree* root){
    // TODO: isi sendiri
    // petunjuk: tinggi tree kosong = -1, sehingga tinggi daun = 0
    //           selain itu: 1 + tinggi anak yang lebih tinggi (gunakan max)
}

int jumlahNode(elmTree* root){
    // TODO: isi sendiri
    // petunjuk: tree kosong -> 0, selain itu: 1 + jumlah node kiri + jumlah node kanan
}
```

Nilai `tinggi` tree kosong sengaja `-1`, bukan `0`, agar rumus `1 + max(tinggi kiri, tinggi kanan)` otomatis menghasilkan 0 untuk daun, sesuai definisi tinggi pada bagian 12.5. Pada tree uji bagian 12.13 hasilnya `tinggi = 2` dan `jumlahNode = 5`. Pada rantai `100, 200, 300, 400` hasilnya `tinggi = 3`.

### C. Menghapus Satu Node — `deleteNode`

```cpp
bool deleteNode(elmTree* &root, string nim){
    // TODO: isi sendiri
    // petunjuk: cari dulu node dengan NIM tersebut secara rekursif (seperti findNode);
    //           kembalikan false jika tidak ditemukan. Setelah ketemu, ada tiga kasus:
    //   1. node tanpa anak (daun)   -> root = nullptr
    //   2. node dengan satu anak    -> root diganti anak tersebut
    //   3. node dengan dua anak     -> salin info node PENGGANTI ke node ini,
    //                                  lalu hapus node pengganti dari subtree kanan
    // node pengganti = node dengan key terkecil di subtree kanan (turun ke kiri terus)
    // jangan lupa delete node yang dilepas
}
```

Kasus 1 dan 2 dapat digabung: jika `left == nullptr`, `root` diganti `right` (yang mungkin `nullptr`, yaitu kasus daun). Kasus 3 adalah satu-satunya yang membutuhkan perhatian ekstra, karena node yang dihapus punya dua anak yang tidak bisa menggantikannya sekaligus. Node pengganti dipilih agar aturan BST tetap terjaga: key-nya lebih besar daripada seluruh subtree kiri, dan lebih kecil daripada seluruh sisa subtree kanan. Contoh menghapus `300` (dua anak: `200` dan `400`). Node merah adalah node yang dihapus:

```mermaid
flowchart TD
    n500((500))
    n300((300))
    n200((200))
    n400((400))
    n700((700))
    n500 --> n300
    n300 --> n200
    n300 --> n400
    n500 --> n700
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n300 hl2
```

Pengganti adalah `400` (key terkecil di subtree kanan `300`). Infonya disalin ke node `300`, lalu node `400` yang lama dihapus. Node kuning adalah node yang kini berisi info `400`:

```mermaid
flowchart TD
    n500((500))
    n400((400))
    n200((200))
    h1[" "]:::hid
    n700((700))
    n500 --> n400
    n400 --> n200
    n400 ~~~ h1
    n500 --> n700
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
    classDef hl2 fill:#fecaca,stroke:#b91c1c,color:#000
    classDef hid fill:none,stroke:none,color:none
    class n400 hl
```

Berbeda dengan `deleteFirst`/`dequeue` pada modul sebelumnya, `deleteNode` **membebaskan memori sendiri** dan mengembalikan `bool`. Alasannya: pada kasus 3, node yang benar-benar terlepas dari tree adalah node pengganti, bukan node yang NIM-nya diminta, sehingga tidak ada satu pointer yang wajar untuk diserahkan kepada pemanggil.
