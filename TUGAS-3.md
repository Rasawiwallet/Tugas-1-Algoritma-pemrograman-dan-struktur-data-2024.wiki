**### CASE 1**
![Screenshot (3)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/1dd0ba41-e998-41be-9833-9c9fd742a414)

```#include <iostream>
#include <string>

using namespace std;

// Fungsi untuk menghitung nilai rata-rata
double hitung_rata_rata(double nilai1, double nilai2, double nilai3) {
    return (nilai1 + nilai2 + nilai3) / 3;
}

// Fungsi untuk menentukan juara
string tentukan_juara(double rata_rata) {
    if (rata_rata > 80) {
        return "I";
    } else if (rata_rata > 75) {
        return "II";
    } else if (rata_rata > 65) {
        return "III";
    } else {
        return "Tidak Juara";
    }
}

int main() {
    // Deklarasi variabel
    string nama_siswa;
    double nilai_pertandingan1, nilai_pertandingan2, nilai_pertandingan3;

    // Input data siswa
    cout << "PROGRAM HITUNG NILAI RATA-RATA" << endl;
    cout << "Nama Siswa: ";
    getline(cin, nama_siswa);
    cout << "Nilai Pertandingan I: ";
    cin >> nilai_pertandingan1;
    cout << "Nilai Pertandingan II: ";
    cin >> nilai_pertandingan2;
    cout << "Nilai Pertandingan III: ";
    cin >> nilai_pertandingan3;

    // Hitung nilai rata-rata
    double rata_rata = hitung_rata_rata(nilai_pertandingan1, nilai_pertandingan2, nilai_pertandingan3);

    // Tentukan juara
    string juara = tentukan_juara(rata_rata);

    // Output hasil
    cout << "\nSiswa yang bernama " << nama_siswa << endl;
    cout << "Memperoleh nilai rata-rata " << rata_rata << " dan menjadi juara ke-" << juara << " dari hasil perlombaan yang diikutinya." << endl;

    return 0;
}
```

**### CASE 2**
![Screenshot (4)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/fa5b9f87-a274-4db1-801e-1d1b165c1619)

```#include <iostream>
#include <string>

using namespace std;

// Fungsi untuk menghitung nilai akhir
double hitung_nilai_akhir(double nilai_keaktifan, double nilai_tugas, double nilai_ujian) {
    double nilai_murni_keaktifan = nilai_keaktifan * 0.20;
    double nilai_murni_tugas = nilai_tugas * 0.30;
    double nilai_murni_ujian = nilai_ujian * 0.50;

    double nilai_akhir = nilai_murni_keaktifan + nilai_murni_tugas + nilai_murni_ujian;
    return nilai_akhir;
}

// Fungsi untuk menentukan grade
char tentukan_grade(double nilai_akhir) {
    if (nilai_akhir > 80) {
        return 'A';
    } else if (nilai_akhir > 70) {
        return 'B';
    } else if (nilai_akhir > 56) {
        return 'C';
    } else if (nilai_akhir > 46) {
        return 'D';
    } else {
        return 'E';
    }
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

    // Hitung nilai akhir
    double nilai_akhir = hitung_nilai_akhir(nilai_keaktifan, nilai_tugas, nilai_ujian);

    // Tentukan grade
    char grade = tentukan_grade(nilai_akhir);

    // Output hasil
    cout << "\nSiswa yang bernama " << nama_siswa << endl;
    cout << "Dengan Nilai Persentasi Yang dihasilkan." << endl;
    cout << "Nilai Keaktifan * 20%: " << nilai_keaktifan * 0.20 << endl;
    cout << "Nilai Tugas * 30%: " << nilai_tugas * 0.30 << endl;
    cout << "Nilai Ujian * 50%: " << nilai_ujian * 0.50 << endl;
    cout << "Jadi Siswa yang bernama " << nama_siswa << " memperoleh nilai akhir sebesar " << nilai_akhir << " dengan grade " << grade << endl;
}
```

**### CASE 3**
