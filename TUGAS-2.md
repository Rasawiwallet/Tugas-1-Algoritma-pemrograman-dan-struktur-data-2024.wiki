**### TUGAS2 CASE1**

![Screenshot (1)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/d8bb6fb1-229d-497d-a451-f863ded73c16)

```#include <iostream>
#include <string>

using namespace std;

// Fungsi untuk menghitung nilai rata-rata
double hitung_rata_rata(double nilai_tugas1, double nilai_tugas2, double nilai_tugas3) {
    return (nilai_tugas1 + nilai_tugas2 + nilai_tugas3) / 3;
}

int main() {
    // Deklarasi variabel
    string nim_siswa, nama_siswa;
    double nilai_tugas1, nilai_tugas2, nilai_tugas3;

    // Input data siswa
    cout << "Masukkan NIM siswa: ";
    getline(cin, nim_siswa);
    cout << "Masukkan Nama siswa: ";
    getline(cin, nama_siswa);
    cout << "Masukkan Nilai Tugas 1: ";
    cin >> nilai_tugas1;
    cout << "Masukkan Nilai Tugas 2: ";
    cin >> nilai_tugas2;
    cout << "Masukkan Nilai Tugas 3: ";
    cin >> nilai_tugas3;

    // Hitung nilai rata-rata
    double rata_rata = hitung_rata_rata(nilai_tugas1, nilai_tugas2, nilai_tugas3);

    // Output hasil
	cout << "\nNim " << nim_siswa << " Siswa yang bernama " << nama_siswa << endl;
    cout << "Memperoleh nilai rata-rata " << rata_rata << " dari hasil tugas yang diikutinya." << endl;


    return 0;
}
```

**### CASE 2**
![Screenshot (2)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/4b0c615a-0a6a-4f67-ae91-5d4e11e86017)

```#include <iostream>
#include <string>

using namespace std;

// Fungsi untuk menghitung nilai akhir
double hitung_nilai_akhir(double nilai_keaktifan, double nilai_tugas, double nilai_ujian) {
    double nilai_murni_keaktifan = nilai_keaktifan * 0.20;
    double nilai_murni_tugas = nilai_tugas * 0.50;
    double nilai_murni_ujian = nilai_ujian * 0.30;

    double nilai_akhir = nilai_murni_keaktifan + nilai_murni_tugas + nilai_murni_ujian;
    return nilai_akhir;
}

int main() {
    // Deklarasi variabel
    string nama_siswa;
    double nilai_keaktifan, nilai_tugas, nilai_ujian;

    // Input data siswa
    cout << "PROGRAM HITUNG NILAI AKHIR" << endl;
    cout << "Nama Siswa: ";
    getline(cin, nama_siswa);
    cout << "Nilai Keaktifan: ";
    cin >> nilai_keaktifan;
    cout << "Nilai Tugas: ";
    cin >> nilai_tugas;
    cout << "Nilai Ujian: ";
    cin >> nilai_ujian;

    // Hitung nilai murni
    double nilai_murni_keaktifan = nilai_keaktifan * 0.20;
    double nilai_murni_tugas = nilai_tugas * 0.50;
    double nilai_murni_ujian = nilai_ujian * 0.30;

    // Hitung nilai akhir
    double nilai_akhir = hitung_nilai_akhir(nilai_keaktifan, nilai_tugas, nilai_ujian);

    // Output hasil
    cout << "\nSiswa yang bernama " << nama_siswa << endl;
    cout << "Dengan Nilai Persentasi Yang dihasilkan." << endl;
    cout << "Nilai Keaktifan * 20%: " << nilai_murni_keaktifan << endl;
    cout << "Nilai Tugas * 50%: " << nilai_murni_tugas << endl;
    cout << "Nilai Ujian * 30%: " << nilai_murni_ujian << endl;
    cout << "Jadi Siswa yang bernama " << nama_siswa << " memperoleh nilai akhir sebesar " << nilai_akhir << endl;

    return 0;
}
```