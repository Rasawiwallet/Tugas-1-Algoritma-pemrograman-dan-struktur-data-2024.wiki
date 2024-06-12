**### TUGAS 1**
![Screenshot (118)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/be0a6ba7-ef26-47a5-ba98-ea7af6f559bd)

```
#include <iostream>
#include <iomanip>
using namespace std;

struct Mahasiswa {
    char nim[5];
    char nama[15];
    float nilaiUTS;
    float nilaiUAS;
    float nilaiAkhir;
    char nilaiHuruf;
};

char hitungNilaiHuruf(float nilaiAkhir) {
    if (nilaiAkhir >= 80) return 'A';
    else if (nilaiAkhir >= 70) return 'B';
    else if (nilaiAkhir >= 56) return 'C';
    else if (nilaiAkhir >= 47) return 'D';
    else return 'E';
}

int main() {
    int n;
    cout << "Masukkan banyaknya data mahasiswa: ";
    cin >> n;
    
    Mahasiswa mahasiswa[n];
    
    for (int i = 0; i < n; ++i) {
        cout << "Masukkan data mahasiswa ke-" << i+1 << ":\n";
        cout << "Masukkan NIM: ";
        cin >> mahasiswa[i].nim;
        cout << "Masukkan Nama: ";
        cin >> mahasiswa[i].nama;
        cout << "Masukkan Nilai UTS: ";
        cin >> mahasiswa[i].nilaiUTS;
        cout << "Masukkan Nilai UAS: ";
        cin >> mahasiswa[i].nilaiUAS;
        
        // Hitung nilai akhir
        mahasiswa[i].nilaiAkhir = (mahasiswa[i].nilaiUAS * 0.4) + (mahasiswa[i].nilaiUTS * 0.6);
        mahasiswa[i].nilaiHuruf = hitungNilaiHuruf(mahasiswa[i].nilaiAkhir);
    }
    
    // Tampilkan tabel
    cout << "\n| No | Nama Mahasiswa | Nilai UTS | Nilai UAS | Nilai Akhir | Nilai Huruf |\n";
    cout << "|----|----------------|-----------|-----------|-------------|-------------|\n";
    
    for (int i = 0; i < n; ++i) {
        cout << "| " << setw(2) << i+1 
             << " | " << setw(14) << mahasiswa[i].nama 
             << " | " << setw(9) << mahasiswa[i].nilaiUTS 
             << " | " << setw(9) << mahasiswa[i].nilaiUAS 
             << " | " << setw(11) << mahasiswa[i].nilaiAkhir 
             << " | " << setw(11) << mahasiswa[i].nilaiHuruf 
             << " |\n";
    }
    
    return 0;
}
```

**### TUGAS 2**
![Screenshot (119)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/d77cd986-d0bd-4f5d-b645-c18db6e62f44)

```
#include <iostream>
#include <iomanip>
using namespace std;

struct Pegawai {
    char nama[30];
    int jamKerja;
    int honorLembur;
    int totalHonor;
};

int main() {
    int n;
    const int honorHarian = 15000;
    const int honorPerJamLembur = 5000;

    cout << "Masukkan banyaknya data pegawai: ";
    cin >> n;
    
    Pegawai pegawai[n];
    
    for (int i = 0; i < n; ++i) {
        cout << "Masukkan data pegawai ke-" << i+1 << ":\n";
        cout << "Masukkan Nama: ";
        cin >> pegawai[i].nama;
        cout << "Masukkan Jam Kerja: ";
        cin >> pegawai[i].jamKerja;

        if (pegawai[i].jamKerja > 8) {
            int jamLembur = pegawai[i].jamKerja - 8;
            pegawai[i].honorLembur = jamLembur * honorPerJamLembur;
        } else {
            pegawai[i].honorLembur = 0;
        }
        
        pegawai[i].totalHonor = honorHarian + pegawai[i].honorLembur;
    }
    
    // Tampilkan tabel
    cout << "\n| No | Nama Pegawai       | Jam Kerja | Honor Lembur | Total Honor |\n";
    cout << "|----|--------------------|-----------|--------------|-------------|\n";
    
    for (int i = 0; i < n; ++i) {
        cout << "| " << setw(2) << i+1 
             << " | " << setw(18) << pegawai[i].nama 
             << " | " << setw(9) << pegawai[i].jamKerja 
             << " | " << setw(12) << pegawai[i].honorLembur 
             << " | " << setw(11) << pegawai[i].totalHonor 
             << " |\n";
    }
    
    return 0;
}

```