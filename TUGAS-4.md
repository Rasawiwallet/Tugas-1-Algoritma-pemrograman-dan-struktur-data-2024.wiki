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
![Screenshot (113)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/8aca6c1c-b0dd-419d-acbf-1872935a2c31)

```
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;
    
    cout << "Masukkan jumlah baris: ";
    cin >> n;
    
    for (int i = 1; i <= n; ++i) {
        sum = 0;
        for (int j = 1; j <= i; ++j) {
            sum += 2 * j;
            cout << 2 * j;
            if (j < i) {
                cout << " + ";
            }
        }
        cout << " = " << sum << endl;
    }

    return 0;
}
```

**### CASE4**
![Screenshot (114)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/d5a89419-59d1-4ee3-84c4-c9dceb7383bf)

```
#include <iostream>
using namespace std;

int main() {
    int n, product;

    cout << "Masukkan jumlah baris: ";
    cin >> n;

    for (int i = 1; i <= n; ++i) {
        product = 1;
        for (int j = 1; j <= i; ++j) {
            int oddNumber = 2 * j - 1;
            product *= oddNumber;
            cout << oddNumber;
            if (j < i) {
                cout << " * ";
            }
        }
        cout << " = " << product << endl;
    }

    return 0;
}
```

**### CASE 5**
![Screenshot (115)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/9de9b78b-a4b4-49fd-9482-524c76000995)

```
#include <iostream>
using namespace std;

int main() {
    int n = 5; // Jumlah baris
    int sumTotal = 0;

    for (int i = n; i >= 1; --i) {
        int sum = 0;
        for (int j = i; j >= 1; --j) {
            int evenNumber = 2 * j;
            sum += evenNumber;
            cout << evenNumber;
            if (j > 1) {
                cout << " + ";
            }
        }
        cout << " = " << sum << endl;
        sumTotal += sum;
    }

    cout << "----------" << endl;
    cout << sumTotal << endl;

    return 0;
}

```