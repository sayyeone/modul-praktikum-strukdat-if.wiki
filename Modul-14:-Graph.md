**Tujuan Praktikum:**
1. Memahami konsep graph (node, edge, graph berarah, tak berarah, dan berbobot) serta perbedaannya dengan tree
2. Memahami dua cara merepresentasikan graph: matriks ketetanggaan dan list ketetanggaan (multilist)
3. Mengimplementasikan graph dengan pointer dalam bahasa C++, memakai struktur `Graph.h`, `Graph.cpp`, dan `main.cpp`
4. Mengimplementasikan penelusuran graph (DFS dan BFS) serta memahami topological sort

Semua diagram pada modul ini ditulis dalam Mermaid. Diagram linked list (bagian 14.3 dan 14.7) memakai jenis *block diagram*, yang membutuhkan Mermaid versi 11 ke atas.

## 14.1 Pengertian Graph

Graph adalah himpunan tidak kosong dari **node** (*vertex*) dan **edge** (garis penghubung antar node). Secara matematis ditulis `G = (V, E)`, dengan `V` himpunan node dan `E` himpunan edge.

Contoh paling sederhana: tempat kost dan Common Lab. Tempat kost dan Common Lab adalah node, dan jalan yang menghubungkan keduanya adalah edge.

```mermaid
flowchart LR
    nK(["Kost"])
    nL(["Common Lab"])
    nK ---|jalan| nL
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

Tree (Modul 12) sebenarnya adalah graph yang dibatasi, sehingga graph lebih umum:

| | Tree | Graph |
|---|---|---|
| Akar | tepat satu | tidak ada |
| Siklus (lintasan yang kembali ke titik awal) | tidak boleh | boleh |
| Orangtua tiap node | tepat satu | node bisa terhubung ke banyak node |
| Jalur antar dua node | tepat satu | bisa lebih dari satu, bisa juga tidak ada |
| Jumlah pointer per node | tetap (`left`, `right`) | bervariasi, sehingga butuh **list** edge |

Baris terakhir menentukan cara menyimpannya: karena jumlah edge tiap node berbeda-beda dan bisa bertambah, setiap node menyimpan **list edge miliknya sendiri** (lihat bagian 14.3).

## 14.2 Jenis-Jenis Graph

**Graph tak berarah** (*undirected graph*): edge tidak punya arah. Jika `A` terhubung dengan `B`, otomatis `B` terhubung dengan `A`.

```mermaid
flowchart LR
    nA(("A"))
    nB(("B"))
    nC(("C"))
    nD(("D"))
    nA --- nB
    nB --- nC
    nC --- nD
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

**Graph berarah** (*directed graph*): setiap edge punya arah. Edge `A → B` tidak berarti ada edge `B → A`.

```mermaid
flowchart LR
    nA(("A"))
    nB(("B"))
    nC(("C"))
    nD(("D"))
    nA --> nB
    nB --> nC
    nC --> nA
    nC --> nD
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

**Graph berbobot** (*weighted graph*): setiap edge memiliki nilai, misalnya jarak, biaya, atau waktu tempuh.

```mermaid
flowchart LR
    nA(("A"))
    nB(("B"))
    nC(("C"))
    nD(("D"))
    nA ---|10| nB
    nA ---|4| nC
    nB ---|12| nD
    nC ---|9| nD
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

Istilah yang akan dipakai pada modul ini:

| Istilah | Penjelasan | Pada gambar di atas |
|---|---|---|
| Bertetangga (*adjacent*) | Dua node yang dihubungkan langsung oleh satu edge | Graph tak berarah: `A` bertetangga dengan `B`, `B` dengan `C`. `A` tidak bertetangga dengan `C`, dan `B` tidak bertetangga dengan `D` |
| Derajat (*degree*) | Jumlah edge pada sebuah node | Graph tak berarah: derajat `B` = 2 |
| Derajat masuk / keluar | Pada graph berarah: jumlah edge yang masuk / keluar dari sebuah node | Graph berarah: `C` punya 1 edge masuk (dari `B`) dan 2 edge keluar (ke `A` dan `D`) |
| Lintasan (*path*) | Urutan node yang dihubungkan edge secara berurutan | `A, B, C, D` pada graph tak berarah |
| Siklus (*cycle*) | Lintasan yang kembali ke node awalnya | `A → B → C → A` pada graph berarah |
| Terhubung (*connected*) | Ada lintasan antara dua node mana pun | Graph tak berarah dan graph berbobot di atas terhubung |

Masalah ketetanggaan harus diperhatikan dalam implementasi, karena informasi ini dibutuhkan oleh banyak proses: mencari lintasan terpendek, mengubah graph menjadi tree untuk perancangan jaringan, dan lain-lain. Algoritma seperti Dijkstra, Kruskal, dan Prim tidak dibahas di sini. Modul ini hanya membahas cara **menyimpan** graph di dalam program dan menelusurinya. Bobot pada edge juga tidak diimplementasikan, tetapi mudah ditambahkan nanti sebagai satu field `bobot` pada edge.

## 14.3 Representasi Graph

Contoh yang dipakai pada seluruh modul ini adalah graph tak berarah dengan 8 node dan 8 edge berikut:

```mermaid
flowchart TB
    nA(("A"))
    nB(("B"))
    nC(("C"))
    nD(("D"))
    nE(("E"))
    nF(("F"))
    nG(("G"))
    nH(("H"))
    nA --- nB
    nA --- nC
    nB --- nD
    nB --- nE
    nC --- nF
    nC --- nG
    nD --- nH
    nE --- nF
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

Ada dua cara menyimpan graph.

**A. Matriks Ketetanggaan (Array 2 Dimensi)**

Graph dengan `n` node disimpan dalam matriks `n × n`. Sel baris `X` kolom `Y` bernilai 1 jika ada edge dari `X` ke `Y`, dan 0 jika tidak.

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| **A** | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| **B** | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 |
| **C** | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| **D** | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| **E** | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| **F** | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |
| **G** | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| **H** | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |

Pada graph tak berarah matriksnya **simetris**, karena setiap edge dicatat dua kali (`A–B` mengisi sel `A,B` dan sel `B,A`).

**B. List Ketetanggaan (Multi Linked List)**

Setiap node memiliki list edge berisi node-node yang bertetangga dengannya. Hasilnya adalah **multi linked list**: list node sebagai list induk (vertikal), dan list edge milik tiap node sebagai list anak (horizontal).

```mermaid
block-beta
    columns 5
    hd["G.first"] space:4
    space:5
    v_A["A"] e_A_1["B"] e_A_2["C"] z_A["NULL"] space:1
    space:5
    v_B["B"] e_B_1["A"] e_B_2["D"] e_B_3["E"] z_B["NULL"]
    space:5
    v_C["C"] e_C_1["A"] e_C_2["F"] e_C_3["G"] z_C["NULL"]
    space:5
    v_D["D"] e_D_1["B"] e_D_2["H"] z_D["NULL"] space:1
    space:5
    v_E["E"] e_E_1["B"] e_E_2["F"] z_E["NULL"] space:1
    space:5
    v_F["F"] e_F_1["C"] e_F_2["E"] z_F["NULL"] space:1
    space:5
    v_G["G"] e_G_1["C"] z_G["NULL"] space:2
    space:5
    v_H["H"] e_H_1["D"] z_H["NULL"] space:2
    hd --> v_A
    v_A --> v_B
    v_A --> e_A_1
    e_A_1 --> e_A_2
    e_A_2 --> z_A
    v_B --> v_C
    v_B --> e_B_1
    e_B_1 --> e_B_2
    e_B_2 --> e_B_3
    e_B_3 --> z_B
    v_C --> v_D
    v_C --> e_C_1
    e_C_1 --> e_C_2
    e_C_2 --> e_C_3
    e_C_3 --> z_C
    v_D --> v_E
    v_D --> e_D_1
    e_D_1 --> e_D_2
    e_D_2 --> z_D
    v_E --> v_F
    v_E --> e_E_1
    e_E_1 --> e_E_2
    e_E_2 --> z_E
    v_F --> v_G
    v_F --> e_F_1
    e_F_1 --> e_F_2
    e_F_2 --> z_F
    v_G --> v_H
    v_G --> e_G_1
    e_G_1 --> z_G
    v_H --> e_H_1
    e_H_1 --> z_H
    classDef vert fill:#ddd6fe,stroke:#6d28d9,color:#000
    classDef edg fill:#d1fae5,stroke:#047857,color:#000
    classDef nul fill:#f3f4f6,stroke:#9ca3af,color:#4b5563
    classDef head fill:#e0f2fe,stroke:#0369a1,color:#000
    classDef new fill:#fde68a,stroke:#b45309,color:#000
    class v_A,v_B,v_C,v_D,v_E,v_F,v_G,v_H vert
    class e_A_1,e_A_2,e_B_1,e_B_2,e_B_3,e_C_1,e_C_2,e_C_3,e_D_1,e_D_2,e_E_1,e_E_2,e_F_1,e_F_2,e_G_1,e_H_1 edg
    class z_A,z_B,z_C,z_D,z_E,z_F,z_G,z_H nul
    class hd head
```

Cara membaca diagram:
- Kotak biru muda `G.first` adalah pointer pada graph ke node pertama
- Kotak **ungu** adalah node (`elmNode`). Panah vertikal antar kotak ungu adalah pointer `next` pada list node
- Kotak **hijau** adalah edge (`elmEdge`), berisi label node **tujuan**. Rantai ke kanan dimulai dari `firstEdge` milik node, lalu pointer `next` pada edge
- Kotak abu-abu `NULL` menandai akhir list edge
- Pointer `node` pada setiap kotak hijau menunjuk ke kotak ungu dengan label yang sama. Panah ini tidak digambar agar diagram tetap terbaca

Pada graph tak berarah, setiap edge muncul **dua kali**: edge `A–B` membuat `B` muncul di list `A`, dan `A` muncul di list `B`.

<details>
<summary>Versi teks (jika diagram di atas tidak tampil)</summary>

```
G.first
  |
  v
[A] -> (B) -> (C) -> NULL
  |
[B] -> (A) -> (D) -> (E) -> NULL
  |
[C] -> (A) -> (F) -> (G) -> NULL
  |
[D] -> (B) -> (H) -> NULL
  |
[E] -> (B) -> (F) -> NULL
  |
[F] -> (C) -> (E) -> NULL
  |
[G] -> (C) -> NULL
  |
[H] -> (D) -> NULL
```

</details>

Ada satu perbedaan penting dengan multi linked list biasa. Pada multi linked list, node anak **menyimpan data sendiri** dan dimiliki induknya. Pada graph, kotak hijau tidak menyimpan data, melainkan **pointer ke node lain** yang ada di list node. Node tujuan tidak dimiliki edge itu, sehingga bisa ditunjuk oleh banyak edge sekaligus. Akibatnya terlihat pada latihan C: menghapus sebuah node berarti harus mencabut semua edge yang menunjuk ke node tersebut.

Perbandingan kedua cara:

| | Matriks ketetanggaan | List ketetanggaan (multilist) |
|---|---|---|
| Memori | `n²` sel (di contoh: 64 sel untuk 8 edge) | 1 elemen per node dan 1 per edge terarah (di contoh: 8 + 16 = 24 elemen) |
| Apakah ada edge `A–B`? | langsung, 1 langkah | menelusuri list edge `A` |
| Daftar tetangga `A` | membaca satu baris penuh (`n` sel) | menelusuri list `A` saja |
| Menambah node | ukuran array harus diubah | cukup alokasi satu node |
| Cocok untuk | graph **padat** (edge hampir sebanyak `n²`) | graph **jarang** (edge jauh lebih sedikit dari `n²`) |

Modul ini memakai multilist karena sifat list yang dinamis: jumlah node dan edge dapat bertambah tanpa batas yang ditentukan di awal.

## 14.4 Struktur Data — `Graph.h`

Gaya penulisan mengikuti modul-modul sebelumnya: tanpa `typedef` maupun macro, memakai `elmNode*` dan `elmEdge*` langsung. Satu struktur yang sama dipakai untuk graph tak berarah **dan** graph berarah.

```cpp
/* file: Graph.h */
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>
using namespace std;

struct elmEdge;                // deklarasi awal: elmNode memakai elmEdge*, sedangkan elmEdge memakai elmNode*

struct elmNode {
    char info;             // label node
    bool visited;          // penanda sudah dikunjungi (dipakai penelusuran)
    int pred;              // jumlah edge yang MASUK ke node ini
    elmEdge* firstEdge;    // edge pertama milik node ini (list edge)
    elmNode* next;         // node berikutnya pada list node
};

struct elmEdge {
    elmNode* node;         // node TUJUAN edge ini
    elmEdge* next;         // edge berikutnya milik node yang sama
};

struct Graph {
    elmNode* first;        // pointer ke node pertama
};

void createGraph(Graph &G);
bool empty(Graph G);
elmNode* newNode(char x);
elmEdge* newEdge(elmNode* tujuan);
elmNode* findNode(Graph G, char x);
elmEdge* findEdge(elmNode* n1, elmNode* n2);
bool insertNode(Graph &G, char x);
bool addEdge(elmNode* n1, elmNode* n2);
bool connectNode(elmNode* n1, elmNode* n2);
void printInfoGraph(Graph G);
void resetVisited(Graph G);
void printDFS(Graph G, elmNode* start);

#endif
```

Beberapa hal yang perlu diperhatikan:

**1. Deklarasi awal `struct elmEdge;`.** `elmNode` memakai `elmEdge*`, sedangkan `elmEdge` memakai `elmNode*`, sehingga keduanya saling merujuk. Compiler membaca dari atas ke bawah, jadi salah satunya harus diperkenalkan lebih dulu sebagai nama saja. Materi sumber menyelesaikan hal ini lewat `typedef struct ElmNode *adrNode;`. Modul ini memakai deklarasi awal agar tetap tanpa `typedef`.

**2. `info` bertipe `char`**, karena node pada contoh diberi label huruf (`A`, `B`, ...) dan label dipakai sebagai kunci pencarian.

**3. `visited`** adalah penanda sudah dikunjungi, dipakai pada penelusuran (bagian 14.9). Tanpa penanda ini penelusuran pada graph yang punya siklus tidak akan pernah berhenti.

**4. `pred`** menyimpan jumlah edge yang **masuk** ke node (derajat masuk). Field ini dirawat oleh `addEdge` dan dipakai pada topological sort (bagian 14.10).

**5. Graph hanya memiliki `first`.** Berbeda dengan doubly linked list (Modul 6) yang memiliki `first` dan `last`, list node di sini adalah singly linked list.

Fungsi-fungsi pada `Graph.h`:

| Fungsi | Tugas |
|---|---|
| `createGraph`, `empty` | membuat graph kosong, mengecek graph kosong |
| `newNode`, `newEdge` | mengalokasikan node dan edge baru |
| `findNode`, `findEdge` | mencari node berdasarkan label, mencari edge dari satu node ke node lain |
| `insertNode` | menambah node ke graph |
| `addEdge`, `connectNode` | menambah edge satu arah (graph berarah), menambah edge dua arah (graph tak berarah) |
| `printInfoGraph` | menampilkan isi graph |
| `resetVisited`, `printDFS` | menelusuri graph secara depth first |

## 14.5 Pembentukan Komponen-Komponen Graph

**A. Pembentukan Graph — `createGraph`**

```cpp
void createGraph(Graph &G){
    G.first = nullptr;
}
```

**B. Pengecekan Graph — `empty`**

```cpp
bool empty(Graph G){
    return (G.first == nullptr);
}
```

**C. Pembuatan Node dan Edge Baru — `newNode`, `newEdge`**

```cpp
elmNode* newNode(char x){
    elmNode* p = new elmNode;
    p->info = x;
    p->visited = false;
    p->pred = 0;
    p->firstEdge = nullptr;
    p->next = nullptr;
    return p;
}

elmEdge* newEdge(elmNode* tujuan){
    elmEdge* e = new elmEdge;
    e->node = tujuan;
    e->next = nullptr;
    return e;
}
```

Seluruh field node baru diisi nilai awal, termasuk `firstEdge = nullptr`. Jika `firstEdge` dibiarkan berisi alamat acak, `printInfoGraph` akan menelusuri alamat sembarang sebagai list edge dan program crash. Edge baru juga belum tersambung ke edge manapun, sehingga `next` diisi `nullptr`.

## 14.6 Searching

```cpp
elmNode* findNode(Graph G, char x){
    elmNode* p = G.first;
    while (p != nullptr){
        if (p->info == x){
            return p;
        }
        p = p->next;
    }
    return nullptr;
}

elmEdge* findEdge(elmNode* n1, elmNode* n2){
    elmEdge* e = n1->firstEdge;
    while (e != nullptr){
        if (e->node == n2){
            return e;
        }
        e = e->next;
    }
    return nullptr;
}
```

`findNode` mengembalikan **alamat node** dengan label yang dicari, atau `nullptr` jika tidak ada, sama seperti `findElm` pada modul sebelumnya. `findEdge(n1, n2)` mengecek apakah ada edge **dari `n1` ke `n2`**. Arahnya penting: fungsi ini hanya menelusuri list edge milik `n1`, tidak melihat list milik `n2`. Pada graph berarah, `findEdge(A, B)` dan `findEdge(B, A)` bisa memberi hasil berbeda.

## 14.7 Insert

### Menambah Node — `insertNode`

```cpp
bool insertNode(Graph &G, char x){
    if (findNode(G, x) != nullptr){
        return false;                       // label sudah ada -> ditolak
    }
    elmNode* p = newNode(x);
    if (empty(G)){
        G.first = p;
    } else {
        elmNode* q = G.first;
        while (q->next != nullptr){         // cari node terakhir
            q = q->next;
        }
        q->next = p;
    }
    return true;
}
```

Label yang sudah ada ditolak (fungsi mengembalikan `false`), karena label dipakai sebagai kunci pencarian. Node baru disisipkan di **akhir** list node, seperti insert last pada Modul 4, sehingga urutan node saat ditampilkan sama dengan urutan pemasukannya.

### Menghubungkan Node — `addEdge` dan `connectNode`

```cpp
bool addEdge(elmNode* n1, elmNode* n2){
    if (n1 == n2 || findEdge(n1, n2) != nullptr){
        return false;                       // loop ke diri sendiri atau edge kembar -> ditolak
    }
    elmEdge* e = newEdge(n2);
    if (n1->firstEdge == nullptr){
        n1->firstEdge = e;
    } else {
        elmEdge* q = n1->firstEdge;
        while (q->next != nullptr){         // sisipkan di akhir list edge n1
            q = q->next;
        }
        q->next = e;
    }
    n2->pred++;                             // n2 kini punya satu edge masuk lagi
    return true;
}

bool connectNode(elmNode* n1, elmNode* n2){
    bool a = addEdge(n1, n2);               // n1 -> n2
    bool b = addEdge(n2, n1);               // n2 -> n1
    return (a || b);
}
```

`addEdge(n1, n2)` membuat **satu** edge berarah dari `n1` ke `n2`: `n2` ditambahkan ke list edge milik `n1`, dan `pred` milik `n2` bertambah satu. Untuk graph berarah, cukup memanggil `addEdge` sekali.

`connectNode(n1, n2)` untuk graph tak berarah memanggil `addEdge` dua kali, sekali untuk tiap arah. Berikut `connectNode(A, B)` pada dua node yang belum terhubung.

**Sebelum** — node `A` dan `B` ada, tetapi list edge keduanya kosong. Panah vertikal adalah `next` pada list node:

```mermaid
block-beta
    columns 2
    v_A["A"] z_A["NULL"]
    space:2
    v_B["B"] z_B["NULL"]
    v_A --> v_B
    v_A --> z_A
    v_B --> z_B
    classDef vert fill:#ddd6fe,stroke:#6d28d9,color:#000
    classDef edg fill:#d1fae5,stroke:#047857,color:#000
    classDef nul fill:#f3f4f6,stroke:#9ca3af,color:#4b5563
    classDef head fill:#e0f2fe,stroke:#0369a1,color:#000
    classDef new fill:#fde68a,stroke:#b45309,color:#000
    class v_A,v_B vert
    class z_A,z_B nul
```

**Sesudah** — dua edge baru (kuning) terbentuk: `B` pada list `A`, dan `A` pada list `B`:

```mermaid
block-beta
    columns 3
    v_A["A"] e_A_1["B"] z_A["NULL"]
    space:3
    v_B["B"] e_B_1["A"] z_B["NULL"]
    v_A --> v_B
    v_A --> e_A_1
    e_A_1 --> z_A
    v_B --> e_B_1
    e_B_1 --> z_B
    classDef vert fill:#ddd6fe,stroke:#6d28d9,color:#000
    classDef edg fill:#d1fae5,stroke:#047857,color:#000
    classDef nul fill:#f3f4f6,stroke:#9ca3af,color:#4b5563
    classDef head fill:#e0f2fe,stroke:#0369a1,color:#000
    classDef new fill:#fde68a,stroke:#b45309,color:#000
    class v_A,v_B vert
    class e_A_1,e_B_1 new
    class z_A,z_B nul
```

Beberapa keputusan pada `addEdge` perlu dipahami:
- **Edge kembar ditolak.** `findEdge` dipanggil **sebelum** `newEdge`, sehingga edge yang ditolak tidak sempat dialokasikan dan tidak membocorkan memori.
- **Loop ke diri sendiri (`n1 == n2`) ditolak**, agar graph tetap sederhana.
- **Edge disisipkan di akhir list edge.** Urutan tetangga pada list menentukan urutan penelusuran (bagian 14.9), jadi urutan ini harus dapat diprediksi: tetangga pertama yang dihubungkan adalah tetangga pertama yang dikunjungi.
- **`connectNode` mengembalikan `true` jika setidaknya satu edge baru terbentuk.** Jika sebelumnya sudah ada edge `B → C` lalu dipanggil `connectNode(B, C)`, hanya `C → B` yang baru dibuat, dan hasilnya tetap `true`.

## 14.8 View

```cpp
void printInfoGraph(Graph G){
    if (empty(G)){
        cout << "Graph kosong." << endl;
    } else {
        elmNode* p = G.first;
        while (p != nullptr){
            cout << p->info << " ->";
            elmEdge* e = p->firstEdge;
            while (e != nullptr){
                cout << " " << e->node->info;
                e = e->next;
            }
            cout << endl;
            p = p->next;
        }
    }
}
```

Fungsi menampilkan isi graph dalam bentuk list ketetanggaan, satu node per baris. Pada graph contoh, hasilnya sama dengan diagram pada bagian 14.3:

```
A -> B C
B -> A D E
C -> A F G
D -> B H
E -> B F
F -> C E
G -> C
H -> D
```

Penelusuran dua tingkat: perulangan luar atas node, perulangan dalam atas edge milik node tersebut. Polanya sama dengan `printInfo` pada multi linked list. Node tanpa edge ditampilkan sebagai `D ->` saja.

## 14.9 Penelusuran Graph

Penelusuran (*traversal*) adalah mengunjungi node-node graph satu per satu mulai dari sebuah node awal. Pada tree, penelusuran cukup mengikuti `left` dan `right` karena tidak ada siklus. Pada graph ada siklus, jadi tanpa penanda node akan dikunjungi berulang-ulang tanpa henti. Pada percobaan, DFS yang tidak memeriksa `visited` pada graph yang hanya berisi **satu** edge tak berarah `A–B` langsung berhenti dengan `stack-overflow`: `A` memanggil `B`, `B` memanggil `A` kembali, dan seterusnya.

Karena itu setiap node memiliki `visited`. Sebelum setiap penelusuran, semua penanda harus dikosongkan lebih dulu:

```cpp
void resetVisited(Graph G){
    elmNode* p = G.first;
    while (p != nullptr){
        p->visited = false;
        p = p->next;
    }
}
```

Penelusuran hanya menjangkau node yang **dapat dicapai** dari node awal. Pada graph yang tidak terhubung, node di komponen lain tidak ikut dikunjungi.

### Depth First Search (DFS)

DFS menelusuri sedalam mungkin lebih dulu. Dari node yang sedang dikunjungi, pilih satu tetangga yang belum dikunjungi dan langsung masuk ke sana. Jika sudah buntu (semua tetangga sudah dikunjungi), mundur ke node sebelumnya dan coba tetangga berikutnya. Mundur ini terjadi otomatis lewat rekursi: setiap pemanggilan `dfs` yang selesai kembali ke pemanggilnya.

```cpp
void dfs(elmNode* n){                       // fungsi bantu rekursif
    n->visited = true;
    cout << n->info << " ";
    elmEdge* e = n->firstEdge;
    while (e != nullptr){
        if (!e->node->visited){
            dfs(e->node);
        }
        e = e->next;
    }
}

void printDFS(Graph G, elmNode* start){
    resetVisited(G);
    dfs(start);
    cout << endl;
}
```

`dfs` adalah fungsi bantu rekursif, dan `printDFS` menyiapkan penanda, memulai penelusuran, lalu mengakhiri baris. Kondisi khusus rekursinya ada pada `if (!e->node->visited)`: node yang sudah dikunjungi tidak dimasuki lagi.

Hasil `printDFS` dari `A` pada graph contoh: `A B D H E F C G`. Nomor pada node menunjukkan urutan kunjungan:

```mermaid
flowchart TB
    nA(("A (1)"))
    nB(("B (2)"))
    nC(("C (7)"))
    nD(("D (3)"))
    nE(("E (5)"))
    nF(("F (6)"))
    nG(("G (8)"))
    nH(("H (4)"))
    nA --- nB
    nA --- nC
    nB --- nD
    nB --- nE
    nC --- nF
    nC --- nG
    nD --- nH
    nE --- nF
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

| Urutan | Node | Dipanggil dari | Keterangan |
|---|---|---|---|
| 1 | `A` | (awal) | titik mulai; tetangga pertama `B` |
| 2 | `B` | `A` | tetangga pertama `B` yang belum dikunjungi adalah `D` (`A` sudah) |
| 3 | `D` | `B` | tetangga: `B` (sudah), `H` |
| 4 | `H` | `D` | buntu: satu-satunya tetangga `D` sudah dikunjungi, mundur sampai ke `B` |
| 5 | `E` | `B` | kembali ke `B`, tetangga berikutnya `E` |
| 6 | `F` | `E` | tetangga `E`: `B` (sudah), `F` |
| 7 | `C` | `F` | `C` dicapai lewat `F`, bukan langsung dari `A`, walaupun ada edge `A–C` |
| 8 | `G` | `C` | buntu, seluruh rekursi kembali, penelusuran selesai |

Kedalaman rekursi DFS bisa mencapai jumlah node (misalnya pada graph berbentuk rantai), sehingga batas stack yang dibahas pada Modul 12 berlaku di sini juga.

### Breadth First Search (BFS)

BFS menelusuri **level demi level**: seluruh tetangga langsung node awal dulu, lalu tetangga dari tetangga itu, dan seterusnya. Urutan "siapa dikunjungi lebih dulu" dijaga oleh **queue** (Modul 10): node yang masuk lebih awal diproses lebih awal. Hasil BFS dari `A` pada graph contoh: `A B C D E F G H`. BFS dikerjakan pada latihan A.

| | DFS | BFS |
|---|---|---|
| Struktur bantu | stack (rekursi) | queue |
| Urutan | sedalam mungkin dulu, lalu mundur | level demi level |
| Contoh hasil dari `A` | `A B D H E F C G` | `A B C D E F G H` |
| Kegunaan umum | mendeteksi siklus, topological sort, memeriksa keterhubungan | mencari lintasan dengan jumlah edge paling sedikit |

## 14.10 Graph Berarah dan Topological Sort

**Topological sort** mengubah urutan **parsial** menjadi urutan **linear**. Urutan parsial adalah aturan "X harus sebelum Y" yang hanya berlaku untuk sebagian pasangan elemen. Contoh dalam kehidupan sehari-hari:
1. Prasyarat mata kuliah pada kurikulum. Urutan linear adalah urutan mengambil seluruh mata kuliah
2. Urutan pengerjaan proyek: fondasi sebelum dinding, dinding sebelum pintu. Pintu dan jendela dapat dikerjakan bersamaan
3. Pembuatan tabel pada basis data: tabel yang dirujuk tabel lain harus dibuat lebih dulu

Jika `X < Y` berarti "X sebelum Y", urutan parsial digambarkan sebagai graph berarah dengan edge `X → Y`. Contoh dengan 10 elemen (`A` sampai `J` mewakili 1 sampai 10 pada materi sumber):

```
A<B  B<D  D<F  B<J  D<H  F<C  A<C  C<E  E<H  G<E  G<I  I<D  I<J
```

```mermaid
flowchart LR
    nA(("A"))
    nB(("B"))
    nC(("C"))
    nD(("D"))
    nE(("E"))
    nF(("F"))
    nG(("G"))
    nH(("H"))
    nI(("I"))
    nJ(("J"))
    nA --> nB
    nB --> nD
    nD --> nF
    nB --> nJ
    nD --> nH
    nF --> nC
    nA --> nC
    nC --> nE
    nE --> nH
    nG --> nE
    nG --> nI
    nI --> nD
    nI --> nJ
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

Satu urutan linear yang memenuhi semua aturan di atas: `A B G I D F C E H J`. Urutan ini **bukan satu-satunya**: `G` boleh keluar lebih dulu daripada `A` karena keduanya tidak punya predecessor. Itulah sebabnya hasil topological sort disebut "salah satu urutan linear".

Algoritmanya:
1. Pilih satu node yang **tidak punya predecessor** (`pred = 0`)
2. Keluarkan node itu ke hasil
3. "Hapus" node itu dari graph dengan mengurangi `pred` setiap successor-nya (node yang ditunjuk oleh edge-nya)
4. Ulangi langkah 1–3 sampai semua node keluar

Jika di suatu langkah **tidak ada** node dengan `pred = 0` padahal masih ada node tersisa, berarti graph memiliki **siklus** (misalnya `A → B → C → A`), dan urutan linear tidak mungkin dibuat.

Representasi yang dibutuhkan algoritma ini sama persis dengan struktur pada bagian 14.4: setiap node memiliki identitas (`info`), banyaknya predecessor (`pred`), dan list successor (`firstEdge`). Pada materi sumber, ini disebut representasi *Leader* (list node beserta jumlah predecessor) dan *Trailer* (list successor). Pada graph contoh, nilai `pred` awal adalah:

| Node | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| `pred` | 0 | 1 | 2 | 2 | 2 | 1 | 0 | 2 | 1 | 2 |

Implementasi topological sort dikerjakan pada latihan B.

## 14.11 Program Lengkap (3 File)

**Graph.h** — sudah dibahas pada bagian 14.4.

**Graph.cpp** — implementasi semua fungsi:

```cpp
#include "Graph.h"

void createGraph(Graph &G){
    G.first = nullptr;
}

bool empty(Graph G){
    return (G.first == nullptr);
}

elmNode* newNode(char x){
    elmNode* p = new elmNode;
    p->info = x;
    p->visited = false;
    p->pred = 0;
    p->firstEdge = nullptr;
    p->next = nullptr;
    return p;
}

elmEdge* newEdge(elmNode* tujuan){
    elmEdge* e = new elmEdge;
    e->node = tujuan;
    e->next = nullptr;
    return e;
}

elmNode* findNode(Graph G, char x){
    elmNode* p = G.first;
    while (p != nullptr){
        if (p->info == x){
            return p;
        }
        p = p->next;
    }
    return nullptr;
}

elmEdge* findEdge(elmNode* n1, elmNode* n2){
    elmEdge* e = n1->firstEdge;
    while (e != nullptr){
        if (e->node == n2){
            return e;
        }
        e = e->next;
    }
    return nullptr;
}

bool insertNode(Graph &G, char x){
    if (findNode(G, x) != nullptr){
        return false;                       // label sudah ada -> ditolak
    }
    elmNode* p = newNode(x);
    if (empty(G)){
        G.first = p;
    } else {
        elmNode* q = G.first;
        while (q->next != nullptr){         // cari node terakhir
            q = q->next;
        }
        q->next = p;
    }
    return true;
}

bool addEdge(elmNode* n1, elmNode* n2){
    if (n1 == n2 || findEdge(n1, n2) != nullptr){
        return false;                       // loop ke diri sendiri atau edge kembar -> ditolak
    }
    elmEdge* e = newEdge(n2);
    if (n1->firstEdge == nullptr){
        n1->firstEdge = e;
    } else {
        elmEdge* q = n1->firstEdge;
        while (q->next != nullptr){         // sisipkan di akhir list edge n1
            q = q->next;
        }
        q->next = e;
    }
    n2->pred++;                             // n2 kini punya satu edge masuk lagi
    return true;
}

bool connectNode(elmNode* n1, elmNode* n2){
    bool a = addEdge(n1, n2);               // n1 -> n2
    bool b = addEdge(n2, n1);               // n2 -> n1
    return (a || b);
}

void printInfoGraph(Graph G){
    if (empty(G)){
        cout << "Graph kosong." << endl;
    } else {
        elmNode* p = G.first;
        while (p != nullptr){
            cout << p->info << " ->";
            elmEdge* e = p->firstEdge;
            while (e != nullptr){
                cout << " " << e->node->info;
                e = e->next;
            }
            cout << endl;
            p = p->next;
        }
    }
}

void resetVisited(Graph G){
    elmNode* p = G.first;
    while (p != nullptr){
        p->visited = false;
        p = p->next;
    }
}

void dfs(elmNode* n){                       // fungsi bantu rekursif
    n->visited = true;
    cout << n->info << " ";
    elmEdge* e = n->firstEdge;
    while (e != nullptr){
        if (!e->node->visited){
            dfs(e->node);
        }
        e = e->next;
    }
}

void printDFS(Graph G, elmNode* start){
    resetVisited(G);
    dfs(start);
    cout << endl;
}
```

**main.cpp** — program utama bergaya menu:

```cpp
#include "Graph.h"

int main(){
    Graph G;
    createGraph(G);

    int pilih = -1;
    while (pilih != 0){
        cout << "Menu" << endl;
        cout << "1. Tambah node" << endl;
        cout << "2. Hubungkan dua node (tak berarah)" << endl;
        cout << "3. Hubungkan dua node (berarah, N1 ke N2)" << endl;
        cout << "4. Tampilkan graph" << endl;
        cout << "5. Telusuri DFS dari node tertentu" << endl;
        cout << "0. Selesai" << endl;
        cout << "Pilih menu: ";
        cin >> pilih;

        if (pilih == 1){
            char x;
            cout << "Label node: "; cin >> x;
            if (!insertNode(G, x)){
                cout << "Node sudah ada." << endl;
            }
        } else if (pilih == 2 || pilih == 3){
            char a, b;
            cout << "Node asal: "; cin >> a;
            cout << "Node tujuan: "; cin >> b;
            elmNode* n1 = findNode(G, a);
            elmNode* n2 = findNode(G, b);
            if (n1 == nullptr || n2 == nullptr){
                cout << "Node tidak ditemukan." << endl;
            } else {
                bool ok = (pilih == 2) ? connectNode(n1, n2) : addEdge(n1, n2);
                if (!ok){
                    cout << "Edge sudah ada atau node sama." << endl;
                }
            }
        } else if (pilih == 4){
            printInfoGraph(G);
        } else if (pilih == 5){
            char x;
            cout << "Mulai dari node: "; cin >> x;
            elmNode* start = findNode(G, x);
            if (start == nullptr){
                cout << "Node tidak ditemukan." << endl;
            } else {
                printDFS(G, start);
            }
        }
        cout << endl;
    }
    return 0;
}
```

Perintah kompilasi dan eksekusi:

```
g++ main.cpp Graph.cpp -o main && ./main
```

Skenario uji 1: tambah node `A` sampai `H` (menu 1), hubungkan `A-B`, `A-C`, `B-D`, `B-E`, `C-F`, `C-G`, `D-H`, dan `E-F` (menu 2), tampilkan graph (menu 4), lalu telusuri DFS dari `A` (menu 5).

Output program:
```
A -> B C
B -> A D E
C -> A F G
D -> B H
E -> B F
F -> C E
G -> C
H -> D
A B D H E F C G
```

Delapan baris pertama adalah isi graph dalam bentuk list ketetanggaan, sama dengan diagram pada bagian 14.3. Urutan tetangga pada tiap baris mengikuti urutan edge dihubungkan: `B` menerima `A` lebih dulu daripada `D` dan `E`. Baris terakhir adalah hasil DFS dari `A`, sama dengan penomoran pada diagram bagian 14.9.

Skenario uji 2 (kasus tepi): tampilkan graph saat masih kosong, tambah node `A`, tambah `A` lagi, tambah `B`, `C`, `D`, hubungkan `A-B`, hubungkan `B-A` (kembar), hubungkan `A-A` (loop), hubungkan `A-Z` (node tidak ada), hubungkan `B → C` secara berarah (menu 3), hubungkan `C-B` secara tak berarah, tampilkan graph, lalu DFS dari `A`, `D`, dan `Z`.

Output program:
```
Graph kosong.
Node sudah ada.
Edge sudah ada atau node sama.
Edge sudah ada atau node sama.
Node tidak ditemukan.
A -> B
B -> A C
C -> B
D ->
A B C
D
Node tidak ditemukan.
```

Skenario ini menguji beberapa hal sekaligus. Node kembar, edge kembar, dan loop ditolak. `connectNode(C, B)` hanya menambah `C → B`, karena `B → C` sudah ada dari menu 3. `D` tidak terhubung ke siapa pun sehingga DFS dari `A` tidak menjangkau `D`, dan DFS dari `D` hanya menghasilkan `D`.

Untuk menangkap kesalahan memori lebih awal, kompilasi juga dengan sanitizer:

```
g++ -g -fsanitize=address main.cpp Graph.cpp -o main && ./main
```

Program akan melaporkan **memory leak** saat selesai jika graph masih berisi node dan edge, karena tidak ada yang di-`delete`. Laporan ini diharapkan untuk saat ini, dan akan diselesaikan pada latihan C.

## 14.12 Latihan Tambahan — Coba Sendiri

Operasi dasar (insert node, hubungkan node, view, DFS) sudah diimplementasikan penuh di atas. Operasi berikut sengaja **belum diisi**. Kerjakan sendiri dengan gaya yang sama, lalu tambahkan prototype-nya di `Graph.h` dan menu pemanggilnya di `main.cpp`.

### A. Breadth First Search — `printBFS`

```cpp
void printBFS(Graph G, elmNode* start){
    // TODO: isi sendiri
    // petunjuk:
    //   1. resetVisited(G)
    //   2. siapkan queue berisi elmNode* (boleh membuat struct antrean kecil
    //      dengan head/tail seperti pada modul Queue, tetapi isinya pointer node)
    //   3. tandai start sebagai visited, lalu enqueue start
    //   4. selama queue belum kosong:
    //        - dequeue satu node x, cetak x->info
    //        - untuk setiap tetangga w dari x yang belum visited:
    //              tandai w sebagai visited, lalu enqueue w
    //   5. cetak endl; bebaskan node queue yang sudah di-dequeue
}
```

Penanda `visited` diberikan **saat node masuk queue**, bukan saat keluar. Pada graph contoh, `F` bertetangga dengan `C` dan `E`. Jika penanda baru diberikan saat dequeue, `F` dimasukkan ke queue dua kali (sekali oleh `E`, sekali oleh `C`), sehingga queue memuat duplikat. Dengan menandai saat enqueue, setiap node masuk queue paling banyak satu kali.

Hasil yang benar pada graph contoh: BFS dari `A` adalah `A B C D E F G H` (penomoran pada diagram berikut), dan BFS dari `H` adalah `H D B A E C F G`.

```mermaid
flowchart TB
    nA(("A (1)"))
    nB(("B (2)"))
    nC(("C (3)"))
    nD(("D (4)"))
    nE(("E (5)"))
    nF(("F (6)"))
    nG(("G (7)"))
    nH(("H (8)"))
    nA --- nB
    nA --- nC
    nB --- nD
    nB --- nE
    nC --- nF
    nC --- nG
    nD --- nH
    nE --- nF
    classDef hl fill:#fde68a,stroke:#b45309,color:#000
```

### B. Topological Sort — `printTopologicalSort`

```cpp
void printTopologicalSort(Graph &G){
    // TODO: isi sendiri
    // petunjuk: ulangi sampai semua node keluar atau tidak ada kemajuan:
    //   1. cari node PERTAMA pada list node yang belum visited dan pred == 0
    //   2. cetak info-nya, tandai visited
    //   3. kurangi pred setiap node yang ditunjuk oleh edge-nya
    //   4. mulai pencarian lagi dari awal list node
    // jika masih ada node yang belum keluar tetapi tidak ada lagi node dengan pred == 0,
    // cetak "Graph mengandung siklus, urutan tidak lengkap."
}
```

Untuk mengujinya, bangun graph berarah pada bagian 14.10: tambah node `A` sampai `J` (menu 1), lalu hubungkan dengan **menu 3** (berarah) sebanyak 13 edge: `A→B`, `B→D`, `D→F`, `B→J`, `D→H`, `F→C`, `A→C`, `C→E`, `E→H`, `G→E`, `G→I`, `I→D`, `I→J`. Hasil yang benar: `A B G I D F C E H J`.

Dua hal yang perlu diperhatikan:
- Fungsi ini **mengubah `pred`** (langkah 3). Memanggilnya dua kali pada graph yang sama akan memberi hasil salah. Hitung ulang `pred` atau pulihkan nilainya jika fungsi ingin bisa dipanggil berulang.
- Karena langkah 1 selalu mengambil node **pertama** yang siap, hasilnya bergantung pada urutan node dimasukkan. Urutan linear lain yang sama-sama benar tidak masalah, tetapi hasil di atas adalah yang diharapkan bila node dimasukkan `A` sampai `J`.

Uji juga graph bersiklus: `A→B`, `B→C`, `C→A`, `C→D`. Tidak ada node dengan `pred = 0` sejak awal, jadi tidak ada node yang tercetak dan pesan siklus ditampilkan.

### C. Menghapus Node — `disconnectNode` dan `deleteNode`

```cpp
bool disconnectNode(elmNode* n1, elmNode* n2){
    // TODO: isi sendiri
    // petunjuk: cari edge dari n1 ke n2 pada list edge milik n1
    //           (siapkan pointer q untuk edge sebelumnya, seperti deleteAfter pada modul linked list)
    //           lepaskan edge itu, delete, lalu kurangi n2->pred
    //           kembalikan false jika edge tidak ada
}

bool deleteNode(Graph &G, char x){
    // TODO: isi sendiri
    // petunjuk: cari node t dengan findNode, false jika tidak ada. Lalu tiga tahap:
    //   1. untuk SETIAP node lain p: disconnectNode(p, t)   (cabut semua edge yang menuju t)
    //   2. selama t masih punya edge: disconnectNode(t, ...) (bebaskan list edge milik t)
    //   3. lepaskan t dari list node (perhatikan kasus t adalah node pertama), lalu delete t
}
```

Tahap 1 tidak boleh dilewatkan. Edge milik node lain menyimpan **pointer** ke `t`. Jika `t` di-`delete` tanpa mencabut edge-edge itu, pointer tersebut menjadi *dangling pointer*, dan penelusuran atau `printInfoGraph` berikutnya membaca memori yang sudah dibebaskan. Hal ini sudah diuji dengan `-fsanitize=address` dan dilaporkan sebagai `heap-use-after-free`.

Seperti `deleteNode` pada BST (Modul 12), fungsi ini **membebaskan memori sendiri** dan mengembalikan `bool`. Alasannya sama: node dan edge yang terlepas tidak punya satu pointer wajar yang bisa diserahkan kepada pemanggil, karena sebagian di antaranya ditunjuk dari banyak tempat.

Setelah selesai, buat penghapusan seluruh graph dengan memanggil `deleteNode(G, G.first->info)` berulang sampai graph kosong, dan panggil di akhir `main` sebelum `return 0;`. Kompilasi ulang dengan `-fsanitize=address`: laporan memory leak pada bagian 14.11 seharusnya hilang.
