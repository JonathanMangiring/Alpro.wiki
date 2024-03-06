Algoritma merupakan sekumpulan instruksi untuk menyelesaikan suatu tugas/task.

Binary search (pencarian biner):
Binary search merupakan salah satu algoritma pencarian yang digunakan untuk mencari nilai tertentu dalam sebuah himpunan data terurut secara efisien, bisa diibaratkan seperti mencari buku di perpustakaan yang sudah disusun rapi berdasarkan urutan judul buku. Bayangkan buku diatur berdasarkan judul. Mulai dari tengah, bandingkan dengan buku target. Jika lebih kecil, fokus ke kiri; jika lebih besar, ke kanan. Terus ulang prosesnya hingga temukan buku atau menyadari tidak ada. Efisien karena setiap langkah mengurangi opsi setengahnya, seperti mencari jarum di tumpukan jerami secara terstruktur.

Performa dari binary search jika ada 100 angka maka memerlukan setidaknya 7 langkah untuk skenario paling buruk atau sial dalam menemukan suatu angka. karena selalu mengeliminasi setengah dari jumlah angka. 

Note : binary search dapat digunakan jika list kita sudah terurut.

logaritma : 
logaritma pemrograman merujuk pada kompleksitas waktu algoritma tersebut. Binary search memiliki kompleksitas waktu O(log n), di mana 'n' adalah jumlah elemen dalam himpunan data yang diurutkan. jika kita memiliki himpunan data dengan 8 elemen, binary search membutuhkan maksimal 3 langkah (log2(8) = 3).

Binary search dalam python : 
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
```