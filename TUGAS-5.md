![Screenshot (117)](https://github.com/Rasawiwallet/Tugas-1-Algoritma-pemrograman-dan-struktur-data-2024/assets/72932389/ac34f6d8-c612-4cd0-91a9-9b3602f36d3f)

```
#include <iostream>
using namespace std;

// Fungsi untuk menukar dua elemen
void swap(int* a, int* b) {
    int t = *a;
    *a = *b;
    *b = t;
}

// Fungsi partisi
int partition(int arr[], int low, int high) {
    int pivot = arr[high]; // Elemen pivot
    int i = (low - 1); // Indeks elemen yang lebih kecil

    for (int j = low; j <= high - 1; j++) {
        if (arr[j] < pivot) {
            i++; // Increment indeks elemen yang lebih kecil
            swap(&arr[i], &arr[j]);
        }
    }
    swap(&arr[i + 1], &arr[high]);
    return (i + 1);
}

// Fungsi quicksort
void quickSort(int arr[], int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high); // Indeks partisi

        quickSort(arr, low, pi - 1); // Urutkan elemen sebelum partisi
        quickSort(arr, pi + 1, high); // Urutkan elemen setelah partisi
    }
}

int main() {
    int n;
    
    cout << "Masukkan panjang array: ";
    cin >> n;

    int arr[n];
    
    cout << "Masukkan elemen-elemen array: ";
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << "Array sebelum diurutkan: ";
    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;

    quickSort(arr, 0, n - 1);

    cout << "Array setelah diurutkan: ";
    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;

    return 0;
}
```