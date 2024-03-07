Algoritma merupakan sekumpulan instruksi untuk menyelesaikan suatu tugas/task.

# **Binary search (pencarian biner):**
Binary search merupakan salah satu algoritma pencarian yang digunakan untuk mencari nilai tertentu dalam sebuah himpunan data terurut secara efisien, bisa diibaratkan seperti mencari buku di perpustakaan yang sudah disusun rapi berdasarkan urutan judul buku. Bayangkan buku diatur berdasarkan judul. Mulai dari tengah, bandingkan dengan buku target. Jika lebih kecil, fokus ke kiri; jika lebih besar, ke kanan. Terus ulang prosesnya hingga temukan buku atau menyadari tidak ada. Efisien karena setiap langkah mengurangi opsi setengahnya, seperti mencari jarum di tumpukan jerami secara terstruktur.

Performa dari binary search jika ada 100 angka maka memerlukan setidaknya 7 langkah untuk skenario paling buruk atau sial dalam menemukan suatu angka. karena selalu mengeliminasi setengah dari jumlah angka. 

Note : binary search dapat digunakan jika list kita sudah terurut.

**logaritma : **
logaritma pemrograman merujuk pada kompleksitas waktu algoritma tersebut. Binary search memiliki kompleksitas waktu O(log n), di mana 'n' adalah jumlah elemen dalam himpunan data yang diurutkan. jika kita memiliki himpunan data dengan 8 elemen, binary search membutuhkan maksimal 3 langkah (log2(8) = 3).

_**Binary search dalam python : **_

***

```python
low = 0
    high = len(angka) - 1
    mid = 0

    while low <= high :
        mid = int((high + low)/2)
        if angka[mid] < cari :
            low = mid + 1
        elif angka[mid] > cari :
            high = mid - 1
        else:
            return mid
        
    return -1

angka = [0,1,2,3]
cari = int(input())

result = binary_search(angka,cari)

if result != -1:
    print(f"angka {cari} ketemu di index {result}")
else :
    print(f"Angka {cari} tidak ketemu")
```

***

**1. Inisialisasi Variabel:**
- low = 0: Indeks bawah dari rentang pencarian.
- high = len(angka) - 1: Indeks atas dari rentang pencarian, dihitung dari panjang array angka dikurangi 1.
- mid = 0: Digunakan untuk menyimpan indeks tengah saat ini.

**2. Pencarian dengan Loop While:**
- Selama low kurang dari atau sama dengan high, program akan terus menjalankan pencarian.

**3. Hitung Indeks Tengah Baru:**
- Setiap iterasi, indeks tengah (mid) dihitung sebagai rata-rata dari low dan high.

**4. Perbandingan dengan Nilai yang Dicari:**
- Jika nilai pada indeks tengah (angka[mid]) kurang dari nilai yang dicari (cari), berarti elemen yang dicari berada di bagian kanan. Oleh karena itu, low diperbarui menjadi mid + 1.
- Jika nilai pada indeks tengah (angka[mid]) lebih besar dari nilai yang dicari (cari), berarti elemen yang dicari berada di bagian kiri. Oleh karena itu, high diperbarui menjadi mid - 1.
- Jika kedua kondisi di atas tidak terpenuhi, berarti nilai yang dicari ditemukan pada indeks tengah (mid), dan fungsi mengembalikan nilai mid.

**5. Pengecualian:**
- Jika loop selesai dan tidak menemukan nilai yang dicari, fungsi mengembalikan nilai -1, menandakan bahwa nilai yang dicari tidak ada dalam array.

# Big o notation
notasi matematis/khusus yang digunakan dalam ilmu komputer untuk menggambarkan performa atau seberapa cepat suatu algoritma
Big O notation menggunakan simbol "O" diikuti oleh fungsi matematis yang merepresentasikan pertumbuhan algoritma. 
Contohnya, O(1) untuk kompleksitas waktu konstan, O(n) untuk kompleksitas waktu linear, dan O(log n) untuk kompleksitas waktu logaritmik.

Mengidentifikasi Tingkat Efisiensi Algoritma: Dengan Big O notation, kita dapat 
# Running time
waktu berjalan algoritma tumbuh pada tingkat yang berbeda
Ketika kita membandingkan algoritma pencarian sederhana (simple search) dengan algoritma pencarian biner (binary search), kita dapat melihat perbedaan besar dalam laju pertumbuhan waktu (running time).

Perbandingan:
- Jika kita memiliki himpunan data yang sudah diurutkan, binary search memiliki laju pertumbuhan waktu yang jauh lebih baik (O(log n)) dibandingkan dengan simple search (O(n)).
- Simple search efektif pada himpunan data yang tidak diurutkan, tetapi waktu eksekusinya dapat tumbuh secara linier seiring pertambahan elemen.
- Binary search cocok untuk himpunan data besar karena waktu eksekusinya tumbuh secara logaritmik, yang membuatnya jauh lebih cepat daripada simple search dalam banyak kasus. Namun, penting untuk diingat bahwa persyaratan himpunan data yang sudah diurutkan merupakan batasan utama untuk penggunaan binary search.