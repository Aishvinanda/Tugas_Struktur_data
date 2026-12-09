
LAPORAN Praktikum 09 STRUKTUR DATA (INf105)

NAMA : Aish Regina Vinanda
NIM : 250403010012
Kelas : A


Hasil eksekusi program dan unitest


JAWABAN ANALISIS 1

dari strtuktur pohon yang telah dibuat pohon tidak termasuk kategori Complete Binary Tree? Tidak, pohon ini bukan Complete, Full, maupun Perfect Binary Tree
Pohon tersebut memiliki 6 node, yaitu A, B, C, D, E, dan F. Node A memiliki dua anak, node B memiliki dua anak, sedangkan node C hanya memiliki satu anak, yaitu F.
Jadi, struktur pohon tersebut merupakan Binary Tree biasa (tidak termasuk keempat kategori khusus tersebut).



JAWABAN ANALISIS 2
Penghitungan ukuran total folder dan penghapusan direktori memakai Post-Order Traversal (LRN) karena seluruh isi folder harus diproses lebih dulu sebelum folder induknya. Saat menghitung ukuran, berkas dan subfolder dijumlahkan dari bawah ke atas hingga ke folder utama; saat menghapus direktori, seluruh isi dihapus dulu agar folder induk bisa dihapus dengan aman.

Sebaliknya, Pre-Order Traversal (NLR) mengunjungi folder induk lebih dulu sebelum isinya selesai diproses. Cara ini kurang sesuai karena folder induk diproses saat isi di dalamnya belum selesai dihitung atau dibersihkan.




JAWABAN ANALISIS 3
Tidak, sebuah Binary Tree tidak selalu dapat direkonstruksi secara unik jika hanya memiliki urutan Pre-Order dan Post-Order tanpa In-Order. Hal ini karena kedua traversal tersebut belum tentu dapat menentukan posisi anak kiri dan anak kanan secara pasti.