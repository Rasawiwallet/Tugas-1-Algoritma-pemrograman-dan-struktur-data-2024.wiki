**### CASE 1**
![Screenshot (5)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/929ea0cb-9ab4-488f-a585-5ab45c87ef06)

```#include <iostream>

using namespace std;

int main() {
    // Inisialisasi variabel untuk menjumlahkan deret bilangan genap
    int total = 0;

    // Iterasi dari 1 sampai 10 untuk mendapatkan 10 bilangan genap
    for (int i = 1; i <= 10; i++) {
        // Hitung bilangan genap ke-i (genap * 2)
        int bilangan_genap = i * 2;
        // Tambahkan bilangan genap ke total
        total += bilangan_genap;
        
        // Tampilkan bilangan genap pada setiap iterasi
        cout << bilangan_genap;
        
        // Tampilkan tanda tambah kecuali pada iterasi terakhir
        if (i < 10) {
            cout << " + ";
        }
    }

    // Tampilkan hasil penjumlahan
    cout << " = " << total << endl;

    return 0;
}
```

**### CASE 2**
![Screenshot (6)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/45b251ff-7444-4487-b744-8ef15d915fae)

```#include <iostream>

using namespace std;

int main() {
    // Inisialisasi variabel untuk menjumlahkan deret bilangan ganjil
    int total = 0;

    // Iterasi dari 1 sampai 10 untuk mendapatkan 10 bilangan ganjil
    for (int i = 1; i <= 10; i++) {
        // Hitung bilangan ganjil ke-i (ganjil * 2 - 1)
        int bilangan_ganjil = i * 2 - 1;
        // Tambahkan bilangan ganjil ke total
        total += bilangan_ganjil;
        
        // Tampilkan bilangan ganjil pada setiap iterasi
        cout << bilangan_ganjil;
        
        // Tampilkan tanda tambah kecuali pada iterasi terakhir
        if (i < 10) {
            cout << " + ";
        }
    }

    // Tampilkan hasil penjumlahan
    cout << " = " << total << endl;

    return 0;
}
```

**### CASE 3**
