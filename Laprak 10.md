# <h1 align="center">Laporan Praktikum Modul 10 - Tree (Bagian Pertama)</h1>
<p align="center">Ignatius Steven Manurung - 109082500089</p>

## Dasar Teori
Rekursif merupakan suatu konsep pemrograman di mana sebuah fungsi atau prosedur memanggil dirinya sendiri secara berulang selama kondisi tertentu masih terpenuhi. Setiap subprogram rekursif wajib memiliki dua bagian utama, yaitu kondisi khusus (base case) yang berfungsi menghentikan proses pemanggilan diri sendiri, serta langkah rekursif untuk memecah masalah menjadi bagian yang lebih kecil. Penggunaan metode rekursif sangat membantu menyederhanakan penulisan algoritma yang memiliki pola berulang, meskipun membutuhkan alokasi memori tambahan untuk menyimpan activation record pada setiap pemanggilannya.   

Struktur data tree (pohon) adalah struktur data non-linear yang digambarkan sebagai graf tak berarah yang terhubung dan tidak memiliki sirkuit. Di dalam sebuah tree, terdapat satu simpul awal tanpa pendahulu yang disebut akar (root), simpul induk (parent), simpul anak (child), serta simpul daun (leaf) yang tidak memiliki anak sama sekali. Salah satu pengembangan dari struktur ini adalah Binary Search Tree (BST), yaitu pohon biner di mana setiap simpul maksimal memiliki dua anak dengan aturan bahwa nilai anak kiri (left child) harus selalu lebih kecil daripada induknya, sedangkan nilai anak kanan (right child) harus lebih besar daripada induknya.   

Untuk membaca atau mengunjungi seluruh simpul di dalam Binary Search Tree, digunakan metode penelusuran atau traversal yang terbagi menjadi tiga jenis utama. Penelusuran Pre-order mengunjungi simpul akar terlebih dahulu, kemudian cabang kiri, dan diakhiri cabang kanan. Penelusuran In-order mengunjungi cabang kiri terlebih dahulu, lalu simpul akar, dan dilanjutkan ke cabang kanan sehingga pada BST akan menghasilkan urutan data yang terurut dari nilai terkecil hingga terbesar. Sementara itu, penelusuran Post-order mengunjungi cabang kiri dan cabang kanan terlebih dahulu sebelum akhirnya mengunjungi simpul akar. 

## Unguided 

### 1. bstree.h (sudah mencakup soal nomor 1, 2, 3)

```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

/* Primitif Dasar BST (Latihan 1) */
address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

/* Fungsi Perhitungan BST (Latihan 2) */
int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

/* Traversal Pre-Order dan Post-Order (Latihan 3) */
void printPreorder(address root);
void PreOrder(address root);
void printPostorder(address root);
void PostOrder(address root);

#endif
```
### Penjelasan Unguided 1 :

##### Penjelasan 

Pada file bstree.h, kode berfungsi sebagai header yang mendefinisikan Tipe Data Abstrak (ADT) untuk Binary Search Tree menggunakan representasi linked list. Bagian ini mendeklarasikan struktur Node yang memuat komponen info bertipe integer untuk menyimpan nilai data, serta dua buah pointer left dan right yang menunjuk ke anak kiri dan anak kanan. Selain struktur data, file ini juga berisi daftar prototipe seluruh fungsi dan prosedur dasar agar dapat dikenali dan dipanggil oleh file program lainnya.

### 2. bstree.cpp (sudah mencakup soal nomor 1, 2, 3)

```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    P->info = x;
    P->left = Nil;
    P->right = Nil;
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << "-";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    return start + root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0);
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kiri = hitungKedalaman(root->left, start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    if (kiri > kanan) {
        return kiri;
    } else {
        return kanan;
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << "-";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void PreOrder(address root) {
    printPreorder(root);
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << "-";
    }
}

void PostOrder(address root) {
    printPostorder(root);
}
```
### Penjelasan Unguided 2 :

##### Penjelasan 

Pada file bstree.cpp, kode berisi implementasi logika dari seluruh prototipe yang telah dideklarasikan sebelumnya. Fungsi alokasi bekerja memesan ruang memori baru untuk menciptakan sebuah simpul dengan pointer anak kiri dan kanan yang diatur bernilai Nil. Prosedur insertNode bekerja secara rekursif untuk menyisipkan data baru ke posisi yang tepat, yaitu menelusuri cabang kiri jika nilai baru lebih kecil dari simpul saat ini atau ke cabang kanan jika lebih besar, sementara data yang bernilai sama akan diabaikan agar tidak terjadi duplikasi. Selanjutnya, fungsi findNode menelusuri cabang kiri atau kanan berdasarkan perbandingan nilai untuk mencari alamat suatu simpul di dalam pohon.

Prosedur printInorder, printPreorder, dan printPostorder menjalankan penelusuran rekursif untuk mencetak isi simpul sesuai urutan kunjungan masing-masing. Fungsi hitungJumlahNode menghitung banyaknya simpul dengan menjumlahkan nilai 1 pada setiap simpul yang dikunjungi dengan hasil perhitungan dari cabang kiri dan kanannya. Fungsi hitungTotalInfo bekerja dengan pola rekursif serupa untuk menjumlahkan seluruh nilai info dari setiap simpul yang ada. Adapun fungsi hitungKedalaman menghitung tingkat kedalaman cabang kiri dan cabang kanan secara bertahap hingga mencapai daun, lalu membandingkan keduanya untuk mengembalikan nilai kedalaman yang paling maksimum.

### 3. main.cpp (sudah mencakup soal nomor 1, 2, 3)

```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;

    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);

    cout << "In-order   : ";
    InOrder(root);
    cout << "\n";

    cout << "Pre-order  : ";
    PreOrder(root);
    cout << "\n";

    cout << "Post-order : ";
    PostOrder(root);
    cout << "\n";

    cout << "kedalaman  : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah Node: " << hitungNode(root) << endl;
    cout << "total      : " << hitungTotal(root) << endl;

    return 0;
}
```
### Penjelasan Unguided 3 dan output :

##### Penjelasan

Pada file main.cpp, kode berperan sebagai program utama untuk menguji keseluruhan fungsi ADT yang telah dibuat. Program dimulai dengan menginisialisasi variabel root bernilai Nil sebagai penanda pohon kosong, lalu memanggil prosedur insertNode secara berurutan untuk memasukkan sekumpulan angka ke dalam pohon. Setelah struktur Binary Search Tree terbentuk, program menampilkan hasil penelusuran In-order, Pre-order, dan Post-order ke layar, lalu memanggil fungsi hitungKedalaman, hitungNode, dan hitungTotal untuk menampilkan informasi ringkas mengenai kondisi pohon tersebut.

![Screenshot Output](https://github.com/ignatiussteven/Laprak-10/blob/main/Screenshot%202026-12-07%20035021.png)

## Kesimpulan
Penerapan fungsi rekursif terbukti sangat efektif dalam membangun dan mengelola operasi pada struktur data Binary Search Tree karena mampu menyederhanakan alur penelusuran cabang pohon yang kompleks menjadi kode yang ringkas. Aturan penempatan nilai pada Binary Search Tree menjaga elemen data tetap terorganisasi secara hierarkis, sehingga proses pencarian berlangsung lebih terarah dan penelusuran secara In-order otomatis menghasilkan deretan angka yang terurut. Selain itu, sifat rekursif pada setiap sub-pohon memudahkan perhitungan properti pohon seperti jumlah simpul, total nilai keseluruhan, serta kedalaman maksimum secara akurat.

## Referensi
Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). Introduction to Algorithms (4th ed.). MIT Press.

Munir, R. (2016). Algoritma dan Pemrograman dalam Bahasa Pascal, C, dan C++ (Edisi Keenam). Penerbit Informatika.

Weiss, M. A. (2014). Data Structures and Algorithm Analysis in C++ (4th ed.). Pearson.
