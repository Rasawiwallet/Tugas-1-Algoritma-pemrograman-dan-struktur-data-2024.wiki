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
![Screenshot (112)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/a6afb50d-063d-469e-b81a-da9996269543)


```
#include <iostream>
#include <string>

using namespace std;

// Fungsi untuk menghitung tunjangan jabatan
double hitung_tunjangan_jabatan(int golongan) {
    if (golongan == 1) {
        return 0.05 * 300000; // 5% dari gaji pokok
    } else if (golongan == 2) {
        return 0.10 * 300000; // 10% dari gaji pokok
    } else if (golongan == 3) {
        return 0.15 * 300000; // 15% dari gaji pokok
    } else {
        return 0; // Golongan tidak valid
    }
}

// Fungsi untuk menghitung tunjangan pendidikan
double hitung_tunjangan_pendidikan(string pendidikan) {
    if (pendidikan == "SMA") {
        return 0.025 * 300000; // 2.5% dari gaji pokok
    } else if (pendidikan == "D1") {
        return 0.05 * 300000; // 5% dari gaji pokok
    } else if (pendidikan == "D3") {
        return 0.20 * 300000; // 20% dari gaji pokok
    } else if (pendidikan == "S1") {
        return 0.30 * 300000; // 30% dari gaji pokok
    } else {
        return 0; // Pendidikan tidak valid
    }
}

// Fungsi untuk menghitung honor lembur
double hitung_honor_lembur(int jam_kerja) {
    if (jam_kerja > 8) {
        int jam_lembur = jam_kerja - 8;
        return jam_lembur * 3500; // Honor lembur per jam
    } else {
        return 0; // Tidak ada lembur
    }
}

int main() {
    // Deklarasi variabel
    string nama_karyawan, pendidikan;
    int golongan, jam_kerja;

    // Input data karyawan
    cout << "PROGRAM HITUNG NILAI AKHIR" << endl;
    cout << "Nama Karyawan: ";
    getline(cin, nama_karyawan);
    cout << "Golongan Jabatan (1/2/3): ";
    cin >> golongan;
    cout << "Pendidikan (SMA/D1/D3/S1): ";
    cin >> pendidikan;
    cout << "Jumlah jam kerja: ";
    cin >> jam_kerja;

    // Hitung tunjangan jabatan, tunjangan pendidikan, dan honor lembur
    double tunjangan_jabatan = hitung_tunjangan_jabatan(golongan);
    double tunjangan_pendidikan = hitung_tunjangan_pendidikan(pendidikan);
    double honor_lembur = hitung_honor_lembur(jam_kerja);

    // Hitung total gaji
    double gaji_total = 300000 + tunjangan_jabatan + tunjangan_pendidikan + honor_lembur;

    // Output hasil
    cout << "\nKaryawan yang bernama " << nama_karyawan << endl;
    cout << "Tunjangan Jabatan Rp " << tunjangan_jabatan << endl;
    cout << "Tunjangan Pendidikan Rp " << tunjangan_pendidikan << endl;
    cout << "Honor Lembur Rp " << honor_lembur << endl;
    cout << "-----------------------------------" << endl;
    cout << "Total Gaji Rp " << gaji_total << endl;

    return 0;
}
```
