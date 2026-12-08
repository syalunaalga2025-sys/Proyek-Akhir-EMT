Nama: Syaluna Alga Saputri  
NIM: 25030630012  
Program Studi: Matematika  
Kelas: E  
Mata Kuliah: Aplikasi Komputer  
Tugas: Pekan 1-2

**PENDAHULUAN DAN PENGENALAN CARA KERJA EMT**

## BAB I. PENGENALAN EMT DAN NOTEBOOK

### 1.1 Pengertian EMT

Euler Math Toolbox (disingkat EMT atau Euler) adalah sistem terintegrasi yang merupakan perpaduan kernel numerik Euler dan program komputer aljabar Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima dikembangkan oleh R. Grothmann, seorang profesor matematika di Universitas Eichstaett, Jerman. Banyak algoritma numerik dan pustaka software open source yang digunakan di dalamnya.
- Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok pengembang di Internet.
- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau grafik yang lebih baik.

### 1.2 Notebook EMT

Berkas notebook di EMT memiliki ekstensi ".en". Notebook asli bawaan EMT (berbahasa Inggris) dapat dibuka melalui menu File, pilih "Open Tutorials and Examples", lalu pilih file "00 First Steps.en". Notebook berisi teks (deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi matematika, atau gambar/plot), dan gambar yang disisipkan dari file gambar.

### 1.3 Tata Letak dan Pintasan Keyboard

- [F11]: menambah jendela grafik di layar desktop. Tekan [F11] lagi untuk kembali ke tata letak favorit. Tata letak disimpan untuk sesi berikutnya.
- [Ctrl]+[G]: menyembunyikan jendela grafik.
- [TAB]: berpindah antara grafik dan teks.
- [F5] atau menu Edit -> Edit Comment: mengedit komentar (teks hijau). Bisa juga dengan klik kanan.
- [Shift]+[Ctrl]+[Enter]: menyisipkan baris perintah baru.

Teks penjelasan berwarna hijau (komentar), sedangkan baris perintah EMT ditandai dengan ">" dan berwarna merah.

### 1.4 Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks sebagai berikut.

- * Judul
- ** Sub-Judul
- latex: F(x) = \int_a^x f(t) \, dt
- mathjax: \frac{x^2-1}{x-1} = x + 1
- maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
- http://www.euler-math-toolbox.de
- See: http://www.google.de | Google
- image: hati.png

Hasil sintaks-sintaks tersebut (tanpa diawali tanda strip) adalah sebagai berikut.

$$F(x) = \int_a^x f(t) \, dt$$

$$\frac{x^2-1}{x-1} = x + 1$$

$$\int {x^3}{\;dx}=C+\frac{x^4}{4}$$

http://www.euler-math-toolbox.de

See: http://www.google.de | Google

Gambar diambil dari folder images di tempat file notebook berada dan tidak dapat dibaca dari Web. Untuk "See:", tautan (URL) web lokal dapat digunakan. Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai baris baru. Paragraf harus dipisahkan dengan baris kosong.

```
>// baris perintah diawali dengan >, komentar (keterangan) diawali dengan //
```

### 1.5 Menampilkan Panduan

Panduan penggunaan perintah atau fungsi dibuka dengan menekan [F1] lalu mencari fungsinya. Panduan juga dapat dibuka dengan klik dua kali pada fungsi yang tertulis di baris perintah atau di teks. Coba klik dua kali pada perintah "intrandom" berikut ini.

```
>intrandom(10,6)
```
```text
[4,  2,  6,  2,  4,  2,  3,  2,  2,  6]
```

Di jendela panduan, kata apa saja dapat diklik untuk menemukan referensi atau fungsi lain. Misalnya kata "random" menjelaskan fungsi untuk menghasilkan bilangan acak berdistribusi uniform antara 0 dan 1. Dari panduan "random" dapat dibuka panduan fungsi "normal", dan seterusnya.

```
>random(10)
```
```text
[0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
0.193585,  0.463387,  0.095153,  0.595017]
```

```
>normal(10)
```
```text
[-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
-0.733427,  -0.526167,  1.10018,  0.108453]
```

Daftar lengkap fungsi matematika EMT ada pada berkas Referensi (menu Help -> Reference).

## BAB II. BARIS PERINTAH DAN PERHITUNGAN DASAR

### 2.1 Baris Perintah

EMT berorientasi pada baris perintah. Satu baris perintah dapat berisi satu atau lebih perintah. Setiap perintah harus diakhiri dengan koma atau titik koma.

- Titik koma menyembunyikan output (hasil) dari perintah.
- Sebuah koma mencetak hasilnya.
- Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak ditulis).

Pada contoh berikut, variabel r diberi nilai 1.25. Karena ada titik koma, nilainya tidak ditampilkan. Pada dua perintah di belakangnya, hasil perhitungannya ditampilkan.

```
>r=1.25; pi*r^2, 2*pi*r
```
```text
4.90873852123
7.85398163397
```

### 2.2 Aturan Penulisan Sintaks

- Gunakan titik desimal, bukan koma desimal, untuk bilangan.
- Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).
- Seperti biasa, * dan / lebih kuat daripada + atau -.
- ^ mengikat lebih kuat daripada *, sehingga pi*r^2 merupakan rumus luas lingkaran.
- Jika perlu, tambahkan tanda kurung, seperti pada 2^(2^3).

```
>2^(2^3), 2^2^3
```
```text
256
256
```

### 2.3 Menyimpan Nilai ke Variabel

Perintah r=1.25 menyimpan nilai ke variabel. Dapat juga ditulis r:=1.25. Spasi boleh dipakai sesukanya. Baris perintah juga dapat diakhiri komentar yang diawali dua garis miring (//).

```
>r := 1.25 // Komentar: menggunakan := sebagai ganti =
```
```text
1.25
```

### 2.4 Fungsi Matematika

Argumen fungsi ditulis di dalam tanda kurung.

```
>sin(45°), cos(pi), log(sqrt(E))
```
```text
0.707106781187
-1
0.5
```

Fungsi trigonometri bekerja dengan radian, dan derajat dapat diubah dengan tanda °. Jika keyboard tidak memiliki karakter derajat, tekan [F7] atau gunakan fungsi deg() untuk mengonversi. Hampir semua fungsi matematika tersedia di EMT.

### 2.5 Merujuk Hasil Sebelumnya

Tanda "%" merujuk pada hasil perhitungan sebelumnya. Sebaiknya hanya dipakai dalam baris perintah yang sama.

```
>(sqrt(5)+1)/2, %^2-%+1 // memeriksa solusi x^2-x+1=0
```
```text
1.61803398875
2
```

### 2.6 Satuan

EMT dapat mengubah satuan menjadi sistem standar internasional (SI). Tambahkan satuan di belakang angka untuk konversi sederhana.

```
>1miles // 1 mil = 1609,344 m
```
```text
1609.344
```

Beberapa satuan yang dikenal EMT (semuanya berakhiran tanda dolar, yang boleh tidak ditulis dengan mengaktifkan easyunits):

- kilometer$=1000, km$, cm$=0.01, mm$=0.001
- minute$=60, min$, hour$=60*minute$, h$, day$=24*hour$, d$, year$=365.2425*day$, y$
- inch$=0.0254, in$, feet$=12*inch$, ft$, yard$=3*feet$, yd$, mile$=1760*yard$ - kg$=1, sec$=1, ha$=10000, Ar$=100, Tagwerk$=3408, Acre$=4046.8564224, pt$=0.376mm

Konversi ke dan antar satuan memakai operator khusus "->".

```
>4km -> miles, 4inch -> " mm"
```
```text
2.48548476895
101.6 mm
```

### 2.7 Format Tampilan Nilai

Akurasi internal bilangan di EMT adalah standar IEEE, sekitar 16 digit desimal. Secara bawaan EMT tidak mencetak semua digit (sekitar 10 digit) agar hemat tempat dan lebih rapi. Format tampilan dapat diatur untuk satu nilai saja dengan operator berikut.

```
>pi
```
```text
3.14159265359
```

```
>longest pi
```
```text
      3.141592653589793
```

```
>long pi
```
```text
3.14159265359
```

```
>short pi
```
```text
3.1416
```

```
>shortest pi
```
```text
   3.1
```

```
>fraction pi
```
```text
312689/99532
```

```
>short 1200*1.03^10, long E, longest pi
```
```text
1612.7
2.71828182846
      3.141592653589793
```

Format tampilan dapat pula diganti untuk semua perintah berikutnya. Untuk mengembalikan ke format awal digunakan perintah "defformat" atau "reset".

```
>longestformat; pi, defformat; pi
```
```text
3.141592653589793
3.14159265359
```

### 2.8 Hasil dalam Bentuk Pecahan

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point) presisi ganda IEEE (berbeda dengan bagian simbolik). Hasil numerik dapat ditampilkan dalam bentuk pecahan.

```
>1/7+1/4, fraction %
```
```text
0.392857142857
11/28
```

### 2.9 Perintah Multibaris

Perintah multibaris membentang di beberapa baris yang dihubungkan dengan "..." di akhir setiap baris, kecuali baris terakhir. Tanda tersebut dibuat dengan [Ctrl]+[Enter], yang menyambung perintah ke baris berikutnya. Untuk menggabungkan suatu baris ke baris sebelumnya, gunakan [Ctrl]+[Backspace]. Perintah multibaris dapat dijalankan saat kursor berada di salah satu barisnya. Tanda ... harus berada di akhir baris meskipun baris itu memuat komentar.

```
>a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
>D=sqrt(b^2/(a^2*4)-c/a); ...
>-b/(2*a) + D, ...
>-b/(2*a) - D
```
```text
-0.138444501319
-3.61155549868
```

### 2.10 Menampilkan Daftar Variabel

Perintah "listvar" menampilkan semua variabel buatan pengguna.

```
>listvar
```
```text
r                   1.25
a                   4
b                   15
c                   2
D                   1.73655549868123
```

EMT membedakan huruf besar dan kecil, sehingga variabel "d" berbeda dengan "D". Variabel lain dapat ditampilkan dengan menambahkan string yang termuat di dalam nama variabelnya. Contoh berikut menampilkan semua satuan yang berakhiran "m" dengan mencari variabel yang memuat "m$".

```
>listvar m$
```
```text
km$                 1000
cm$                 0.01
mm$                 0.001
nm$                 1853.24496
gram$               0.001
m$                  1
hquantum$           6.62606957e-34
atm$                101325
```

### 2.11 Menghapus Variabel

Perintah "remvalue" menghapus variabel tanpa memulai ulang EMT.

```
>remvalue a,b,c,D
```

```
>D
```
```text
Variable D not found!
Error in:
D ...
 ^
```

Pesan "Variable D not found!" menandakan variabel D sudah terhapus.

## BAB III. MATRIKS, VEKTOR, DAN BILANGAN KOMPLEKS

### 3.1 Vektor dan Matriks

EMT mengerti "bahasa matriks", yaitu memakai vektor dan matriks untuk perhitungan tingkat lanjut seperti aljabar linier, statistika, dan optimisasi. Vektor atau matriks didefinisikan dengan tanda kurung siku. Elemen dalam satu baris dipisahkan koma (,), dan antar baris dipisahkan titik koma (;). Vektor dan matriks dapat diberi nama seperti variabel biasa.

```
>v=[4,5,6,3,2,1]
```
```text
[4,  5,  6,  3,  2,  1]
```

```
>A=[1,2,3;4,5,6;7,8,9]
```
```text
            1             2             3
            4             5             6
            7             8             9
```

### 3.2 Vektor dengan Rentang Nilai

Vektor dapat dibuat dengan rentang nilai memakai tanda titik dua (:). Bentuknya awal:akhir atau awal:langkah:akhir.

```
>c=1:5
```
```text
[1,  2,  3,  4,  5]
```

```
>w=0:0.1:1
```
```text
[0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]
```

Fungsi dan operasi bekerja pada seluruh elemen vektor sekaligus.

```
>mean(w^2)
```
```text
0.35
```

### 3.3 Bilangan Kompleks

EMT dapat memakai bilangan kompleks. Bilangan imajiner i = akar(-1) dituliskan dengan huruf I (huruf besar I) tetapi ditampilkan dengan huruf i (i kecil). Fungsi-fungsinya:

- re(x): bagian riil bilangan kompleks x.
- im(x): bagian imajiner bilangan kompleks x.
- complex(x): mengubah bilangan riil x menjadi bilangan kompleks.
- conj(x): konjugat bilangan kompleks x.
- arg(x): argumen (sudut dalam radian) bilangan kompleks x.
- real(x): mengubah x menjadi bilangan riil.

Apabila bagian imajiner terlalu besar, hasilnya menampilkan pesan kesalahan.

```
>z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))
```
```text
2+3i
2
3
2-3i
0.982793723247
56.309932474
56.309932474
```

```
>deg(arg(I)) // 90 derajat
```
```text
90
```

### 3.4 Akar Kuadrat Bilangan Negatif

EMT selalu menganggap hasil perhitungan berupa bilangan riil dan tidak otomatis berubah menjadi kompleks. Karena itu akar kuadrat -1 menghasilkan kesalahan (error yang muncul di bawah ini memang diharapkan).

```
>sqrt(-1) // error
```
```text
Floating point error!
Error in sqrt
Error in:
sqrt(-1) // error ...
        ^
```

Akar kuadrat kompleks didefinisikan seperti biasa. Untuk mengubah bilangan riil menjadi kompleks, tambahkan 0i atau gunakan fungsi "complex".

```
>sqrt(complex(-1))
```
```text
0+1i
```

```
>complex(-1), sqrt(%)
```
```text
-1+0i
0+1i
```

## BAB IV. MATEMATIKA SIMBOLIK DENGAN MAXIMA

### 4.1 Perhitungan Simbolik dengan Tanda &

EMT dapat melakukan perhitungan matematika simbolik (eksak) dengan bantuan software Maxima, yang otomatis terpasang bersama EMT. Pengguna Maxima yang sudah mahir perlu memperhatikan bahwa ada sedikit perbedaan sintaks antara Maxima asli dan ekspresi simbolik di EMT. Untuk perhitungan simbolik, awali perintah dengan tanda "&". Setiap ekspresi yang dimulai dengan "&" adalah ekspresi simbolik dan dikerjakan oleh Maxima.

```
>&(a+b)^2
```
```text
                                      2
                               (b + a)
```

```
>&expand((a+b)^2), &factor(x^2+5*x+6)
```
```text
                            2            2
                           b  + 2 a b + a
                           (x + 2) (x + 3)
```

```
>&solve(a*x^2+b*x+c,x) // rumus abc
```
```text
                     2                         2
             - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
        [x = ----------------------, x = --------------------]
                      2 a                        2 a
```

```
>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan
```
```text
                                2    2
                               a  - b
                               -------
                                b + a
                                a - b
```

Faktorial dapat dihitung dengan modus EMT maupun simbolik dengan Maxima.

```
>10! // nilai faktorial (modus EMT)
```
```text
3628800
```

```
>&10! // nilai faktorial (simbolik dengan Maxima)
```
```text
                               3628800
```

### 4.2 Perintah Maxima Langsung dengan Tanda ::

Perintah Maxima dapat dipakai langsung (seperti pada layar Maxima) dengan mengawalinya tanda "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "modus kompatibilitas").

```
>factor(1000) // mencari semua faktor 1000 (EMT)
```
```text
[2,  2,  2,  5,  5,  5]
```

```
>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima)
```
```text
                                 3  3
                                2  5
```

```
>:: factor(20!)
```
```text
                        18  8  4  2
                       2   3  5  7  11 13 17 19
```

### 4.3 Sintaks Asli Maxima dengan Tanda :::

Pengguna Maxima yang mahir dapat memakai sintaks asli Maxima dengan mengawali setiap perintah dengan ":::". Harus ada spasi antara ":::" dan perintahnya.

```
>::: binomial(5,2); // nilai C(5,2)
```
```text
                                  10
```

```
>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)
```
```text
                      (m - 3) (m - 2) (m - 1) m
                      -------------------------
                                 24
```

```
>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x)cos(y)-sin(x)sin(y)
```
```text
                    cos(x) cos(y) - sin(x) sin(y)
```

```
>::: trigexpand(sin(x+y));
```
```text
                    cos(x) sin(y) + sin(x) cos(y)
```

```
>::: trigsimp(((1-sin(x)^2)*cos(x))/cos(x)^2+tan(x)*sec(x)^2) // menyederhanakan fungsi trigonometri
```
```text
                                       4
                           sin(x) + cos (x)
                           ----------------
                                  3
                               cos (x)
```

### 4.4 Menyimpan Ekspresi Simbolik

Ekspresi simbolik disimpan ke dalam variabel dengan tanda "&=".

```
>p1 &= (x^3+1)/(x+1)
```
```text
                                 3
                                x  + 1
                                ------
                                x + 1
```

```
>&ratsimp(p1)
```
```text
                               2
                              x  - x + 1
```

### 4.5 Substitusi Nilai dengan "with"

Nilai disubstitusikan ke dalam variabel dengan perintah "with".

```
>&p1 with x=3 // (3^3+1)/(3+1)
```
```text
                                  7
```

```
>&p1 with x=a+b, &ratsimp(%) // substitusi dengan variabel baru
```
```text
                                    3
                             (b + a)  + 1
                             ------------
                              b + a + 1
                     2                  2
                    b  + (2 a - 1) b + a  - a + 1
```

### 4.6 Turunan dan Integral

```
>&diff(p1,x) // turunan p1 terhadap x
```
```text
                              2      3
                           3 x      x  + 1
                           ----- - --------
                           x + 1          2
                                   (x + 1)
```

```
>&integrate(p1,x) // integral p1 terhadap x
```
```text
                             3      2
                          2 x  - 3 x  + 6 x
                          -----------------
                                  6
```

## BAB V. TAMPILAN SIMBOLIK DENGAN LATEX DAN LATIHAN

### 5.1 Menampilkan Hasil Simbolik dengan LaTeX

Hasil perhitungan simbolik dapat ditampilkan lebih bagus memakai LaTeX. Tambahkan tanda dolar ($) di depan tanda & pada setiap perintah Maxima. Tampilan yang diinginkan hanya muncul jika komputer sudah terpasang software LaTeX.

```
>$&(a+b)^2
```

```
>$&expand((a+b)^2), $&factor(x^2+5*x+6)
```

```
>$&solve(a*x^2+b*x+c,x) // rumus abc
```

```
>$&(a^2-b^2)/(a+b), $&ratsimp(%)
```

Ekspresi yang disimpan juga dapat ditampilkan dengan cara yang sama.

```
>$&p1
```

```
>$&diff(p1,x)
```

```
>$&integrate(p1,x)
```

### 5.2 Latihan dan Jawaban

Latihan berikut mencakup seluruh materi. Setiap soal disertai jawaban berupa command EMT dan hasil yang diharapkan (nilai desimal dibulatkan).

Soal 1. Hitung luas dan keliling lingkaran dengan jari-jari 7.5.

```
>r=7.5; pi*r^2, 2*pi*r
```
```text
176.714586764
47.1238898038
```

Jawab: luas sekitar 176.715 dan keliling sekitar 47.1239.

**Soal 2. Hitung 2^(2^3) dan (2^2)^3. Mengapa hasilnya berbeda?**

```
>2^(2^3), (2^2)^3
```
```text
256
64
```

Jawab: 256 dan 64. Pada 2^(2^3), pangkat 2^3=8 dihitung lebih dulu sehingga menjadi 2^8. Pada (2^2)^3, kurung menghitung 2^2=4 lebih dulu sehingga menjadi 4^3.

Soal 3. Hitung sin(30 derajat), cos(60 derajat), tan(45 derajat), dan ubah pi/3 radian ke derajat.

```
>sin(30°), cos(60°), tan(45°), deg(pi/3)
```
```text
0.5
0.5
1
60
```

Jawab: 0.5, 0.5, 1, dan 60.

Soal 4. Hitung akar 25, lalu tambahkan 1 pada hasil tersebut memakai tanda %.

```
>sqrt(25), %+1
```
```text
5
6
```

Jawab: 5 dan 6.

Soal 5. Ubah 5 km ke mil, 10 mil ke km, dan 2.5 jam ke menit.

```
>5km -> miles, 10miles -> " km", 2.5hours -> " min"
```
```text
3.10685596119
16.09344 km
150 min
```

Jawab: sekitar 3.10686 mil, 16.09344 km, dan 150 menit.

Soal 6. Tampilkan pi dengan 5 digit (format short), 16 digit (longest), dan 0.375 sebagai pecahan.

```
>short pi, longest pi, fraction 0.375
```
```text
3.1416
      3.141592653589793
3/8
```

Jawab: 3.1416, 3.141592653589793, dan 3/8.

**Soal 7. Selesaikan**

$$2x^2-7x+3=0$$

secara manual dengan perintah multibaris (rumus abc), lalu hapus variabel yang dipakai.

```
>a1=2; b1=-7; c1=3; // menyelesaikan a1*x^2+b1*x+c1=0 ...
>D1=sqrt(b1^2/(a1^2*4)-c1/a1); ...
>-b1/(2*a1) + D1, ...
>-b1/(2*a1) - D1
```
```text
3
0.5
```

```
>remvalue a1,b1,c1,D1
```

Jawab: x=3 dan x=0.5. Karena

$$2x^2-7x+3=(2x-1)(x-3).$$

Soal 8. Buat vektor x dari 1 sampai 10, lalu hitung rata-rata dan jumlahnya. Buat juga vektor w=0:0.25:1 dan hitung rata-rata kuadratnya.

```
>x=1:10; mean(x), sum(x)
```
```text
5.5
55
```

```
>w=0:0.25:1; w^2, mean(w^2)
```
```text
[0,  0.0625,  0.25,  0.5625,  1]
0.375
```

Jawab: rata-rata 5.5 dan jumlah 55. Kuadrat w adalah [0, 0.0625, 0.25, 0.5625, 1] dengan rata-rata 0.375.

Soal 9. Diketahui z=3+4i. Tentukan bagian riil, bagian imajiner, konjugat, modulus, argumen dalam radian, dan argumen dalam derajat. Hitung juga akar kuadrat dari -9.

```
>z=3+4*I, re(z), im(z), conj(z), abs(z), arg(z), deg(arg(z))
```
```text
3+4i
3
4
3-4i
5
0.927295218002
53.1301023542
```

```
>sqrt(complex(-9))
```
```text
0+3i
```

Jawab: 3, 4, 3-4i, 5, sekitar 0.927295 radian, sekitar 53.1301 derajat, dan akar -9 adalah 0+3i.

**Soal 10. Jabarkan**

$$(x+2)^3$$

faktorkan

$$x^2-9$$

dan selesaikan

$$x^2-5x+6=0$$

secara simbolik.

```
>&expand((x+2)^3), &factor(x^2-9), &solve(x^2-5*x+6,x)
```
```text
                          3      2
                         x  + 6 x  + 12 x + 8
                           (x - 3) (x + 3)
                            [x = 3, x = 2]
```

Jawab:

$$x^3+6x^2+12x+8$$

$$(x-3)(x+3)$$

x=2 atau x=3.

Soal 11. Faktorkan 360 dengan Maxima dan hitung C(6,3).

```
>:: factor(360)
```
```text
                                3  2
                               2  3  5
```

```
>::: binomial(6,3);
```
```text
                                  20
```

Jawab:

$$2^3 3^2$$

5 dan 20.

**Soal 12. Simpan**

$$p2=x^3-2x$$

sebagai ekspresi simbolik. Tentukan turunan, integral, dan nilai p2 saat x=2.

```
>p2 &= x^3-2*x
```
```text
                                3
                               x  - 2 x
```

```
>&diff(p2,x), &integrate(p2,x), &p2 with x=2
```
```text
                                  2
                               3 x  - 2
                                4
                               x     2
                               -- - x
                               4
                                  4
```

Jawab: turunan

$$3x^2-2$$

integral

$$x^4/4-x^2$$

dan nilai p2(2)=8-4=4.

Soal 13. Tampilkan turunan dan integral p2 dengan LaTeX.

```
>$&diff(p2,x), $&integrate(p2,x)
```

Jawab: tampilan rumus yang sama dengan soal 12 dalam bentuk LaTeX.

```
>
```
