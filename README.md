# Program Penjumlahan Dua Matriks

## Deskripsi Program
Program ini melakukan operasi penjumlahan dua matriks dengan ukuran yang sama (baris × kolom). Program akan meminta input dua matriks, menjumlahkannya, dan menampilkan hasil penjumlahan.

## Cara Kerja Program

### Input
Program meminta pengguna memasukkan:
1. **Jumlah baris** matriks
2. **Jumlah kolom** matriks
3. **Elemen-elemen Matriks Pertama** (sebanyak baris × kolom)
4. **Elemen-elemen Matriks Kedua** (sebanyak baris × kolom)

### Proses
1. **Deklarasi Array 2D**: Membuat 3 matriks (matriks1, matriks2, hasil)
2. **Input Matriks 1**: Loop nested untuk mengisi elemen matriks pertama
3. **Input Matriks 2**: Loop nested untuk mengisi elemen matriks kedua
4. **Penjumlahan**: 
   ```
   hasil[i][j] = matriks1[i][j] + matriks2[i][j]
   ```
5. **Tampilkan Hasil**: Memanggil method `tampilkanMatriks()` untuk menampilkan ketiga matriks

### Method Tambahan
```java
public static void tampilkanMatriks(int[][] matriks, int baris, int kolom)
```
Method ini menampilkan matriks dalam format yang rapi dengan tab separator.

### Output
Program menampilkan:
- Matriks 1
- Matriks 2
- Hasil Penjumlahan (Matriks 1 + Matriks 2)

## Cara Menjalankan
```bash
javac OneDay/Soal3point2.java
java OneDay.Soal3point2
```

## Screenshot Output

![Screenshot Soal3point2] ![alt text](<Screenshot 2025-11-03 151400.png>)

### Hasil Eksekusi Program:
```
=== PROGRAM PENJUMLAHAN DUA MATRIKS ===
Masukkan jumlah baris: 3
Masukkan jumlah kolom: 3

--- Input Matriks Pertama ---
[Input elemen matriks 1]

--- Input Matriks Kedua ---
[Input elemen matriks 2]

=== HASIL PENJUMLAHAN ===

Matriks 1:
12      10      11
9       5       3
2       16      7

Matriks 2:
9       34      25
64      19      58
63      29      40

Hasil Penjumlahan:
21      44      36
73      24      61
65      45      47
```

### Penjelasan Perhitungan:
Penjumlahan dilakukan per elemen dengan posisi yang sama:

```
Matriks 1          Matriks 2          Hasil
[12  10  11]   +   [9   34  25]   =   [21  44  36]
[9   5   3 ]       [64  19  58]       [73  24  61]
[2   16  7 ]       [63  29  40]       [65  45  47]

Contoh perhitungan:
- Posisi [0][0]: 12 + 9 = 21
- Posisi [0][1]: 10 + 34 = 44
- Posisi [1][0]: 9 + 64 = 73
- Posisi [2][2]: 7 + 40 = 47
```

## Rumus Penjumlahan Matriks

Untuk matriks A dan B dengan ukuran yang sama (m × n):
```
C[i][j] = A[i][j] + B[i][j]

untuk semua i = 0 sampai m-1
dan j = 0 sampai n-1
```

## Contoh Output Lain

### Matriks 2×2:
```
=== PROGRAM PENJUMLAHAN DUA MATRIKS ===
Masukkan jumlah baris: 2
Masukkan jumlah kolom: 2

Matriks 1:
1       2
3       4

Matriks 2:
5       6
7       8

Hasil Penjumlahan:
6       8
10      12
```

## Fitur Teknis
- **Array 2 Dimensi**: Menggunakan array 2D untuk representasi matriks
- **Nested Loop**: Double loop untuk iterasi baris dan kolom
- **Method Modular**: Pemisahan fungsi tampilan dalam method tersendiri
- **Input Terstruktur**: Input yang jelas dan terorganisir per elemen
- **Format Output**: Penggunaan tab (`\t`) untuk alignment yang rapi

## Catatan
- Kedua matriks harus memiliki dimensi yang sama agar bisa dijumlahkan
- Program menggunakan tipe data `int` untuk elemen matriks
- Method `tampilkanMatriks()` bersifat reusable untuk menampilkan matriks apa pun
- Penjumlahan matriks bersifat komutatif: A + B = B + A
- Hasil penjumlahan memiliki dimensi yang sama dengan matriks input