# TUGAS APLIKASI KOMPUTER

# MENYELESAIKAN MASALAH-MASALAH ALJABAR DENGAN EULER MATH TOOLBOX (EMT)

Nama          : Syaluna Alga Saputri  
NIM           : 25030630012  
Program Studi : Matematika  
Kelas         : E  
Mata Kuliah   : Aplikasi Komputer  
Pekan         : 3–4

**Pendahuluan**

Euler Math Toolbox (EMT) merupakan perangkat lunak yang dapat digunakan untuk melakukan berbagai perhitungan matematika secara numerik maupun simbolik. Dalam kegiatan pembelajaran ini, EMT digunakan untuk membantu menyelesaikan berbagai permasalahan yang berkaitan dengan materi Aljabar.

Melalui EMT, operasi aljabar dapat dilakukan secara lebih sistematis, mulai dari menyederhanakan dan menjabarkan bentuk aljabar, melakukan berbagai operasi dan fungsi matematika, menggunakan bilangan kompleks, mendefinisikan fungsi sendiri, menyelesaikan persamaan dan pertidaksamaan, hingga melakukan manipulasi terhadap matriks dan vektor.

Penggunaan EMT juga memungkinkan hasil perhitungan ditampilkan secara numerik maupun eksak atau simbolik. Dengan demikian, EMT tidak hanya digunakan untuk memperoleh hasil akhir, tetapi juga dapat membantu memahami proses dan bentuk hasil dari suatu permasalahan matematika.

Pada notebook ini, materi dan contoh dari notebook EMT yang diberikan diterjemahkan ke dalam bahasa Indonesia, kemudian dilengkapi dengan penjelasan dan latihan soal Aljabar. Setiap penyelesaian disertai perintah EMT serta penjelasan terhadap hasil yang diperoleh.

**Tujuan**

Setelah mempelajari dan mengerjakan notebook ini, mahasiswa diharapkan mampu:

1. Melakukan operasi pada bentuk-bentuk aljabar menggunakan EMT.

2. Melakukan berbagai perhitungan numerik dan fungsi matematika menggunakan EMT.

3. Menggunakan EMT untuk melakukan perhitungan secara simbolik.

4. Membuat dan menggunakan fungsi sendiri pada EMT.

5. Menyelesaikan persamaan dan sistem persamaan menggunakan EMT.

6. Menyelesaikan pertidaksamaan menggunakan EMT.

7. Melakukan manipulasi dan perhitungan menggunakan matriks dan vektor.

8. Menggunakan EMT untuk membantu menyelesaikan permasalahan matematika dan permasalahan dalam kehidupan sehari-hari.

## BAB 1. OPERASI BENTUK-BENTUK ALJABAR

### 1.1 Menyederhanakan Bentuk Aljabar

Menyederhanakan bentuk aljabar dilakukan dengan menggunakan sifat-sifat operasi aljabar dan aturan pangkat sehingga diperoleh bentuk yang lebih sederhana dan ekuivalen.

Dalam EMT, perhitungan aljabar dapat dilakukan menggunakan operasi dasar seperti penjumlahan, pengurangan, perkalian, pembagian, dan perpangkatan. Untuk perhitungan simbolik, EMT dapat menggunakan kemampuan aljabar simbolik sehingga variabel tetap dipertahankan sebagai simbol.

Sebagai contoh, bentuk

$$6x^{-3}y^5 \times (-7x^2y^{-9})$$

dapat disederhanakan dengan mengalikan koefisien dan menggunakan sifat perpangkatan.

$$x^a x^b=x^{a+b}$$

$$6x^{-3}y^5 \times (-7x^2y^{-9})$$

```
>$&6*x^(-3)*y^5*(-7*x^2*y^(-9))
```

$$-\frac{42}{xy^4}$$

Hasil penyederhanaan adalah

$$-\frac{42}{xy^4}$$

Hal ini diperoleh karena koefisiennya menghasilkan

$$6(-7)=-42$$

sedangkan pangkat masing-masing variabel dijumlahkan:

$$x^{-3}x^2=x^{-1}$$

dan

$$y^5y^{-9}=y^{-4}$$

Sehingga bentuk akhirnya dapat ditulis sebagai

$$-42x^{-1}y^{-4}=-\frac{42}{xy^4}.$$

### 1.2 Menjabarkan Bentuk Aljabar

Menjabarkan bentuk aljabar berarti mengubah bentuk perkalian beberapa faktor menjadi bentuk penjumlahan atau pengurangan suku-suku dengan menggunakan sifat distributif.

Secara umum,

$$a(b+c)=ab+ac$$

Untuk bentuk yang terdiri atas dua binomial, setiap suku pada faktor pertama dikalikan dengan setiap suku pada faktor kedua.

EMT menyediakan fungsi expand() untuk menjabarkan bentuk aljabar secara simbolik.

$$(6x^{-3}+y^5)(-7x^2-y^{-9})$$

```
>$&expand((6*x^(-3)+y^5)*(-7*x^2-y^(-9)))
```

$$-7x^2y^5-\frac{1}{y^4}-\frac{6}{x^3y^9}-\frac{42}{x}$$

Hasil tersebut diperoleh dengan mengalikan setiap suku pada faktor pertama dengan setiap suku pada faktor kedua. Fungsi expand() secara otomatis melakukan proses penjabaran dan menghasilkan bentuk aljabar yang ekuivalen dengan bentuk awal.

## BAB 2. OPERASI DAN FUNGSI MATEMATIKA

### 2.1 Bentuk Umum Command Line

Command line pada Euler dapat terdiri atas satu atau beberapa perintah EMT. Beberapa perintah dalam satu baris dapat dipisahkan menggunakan tanda titik koma atau koma.

Tanda titik koma digunakan untuk menjalankan suatu perintah tanpa menampilkan hasilnya. Sementara itu, hasil dari perintah terakhir akan ditampilkan jika tidak diakhiri dengan tanda titik koma.

Variabel dapat diberikan nilai menggunakan tanda = atau :=. Pada notebook ini digunakan := agar lebih jelas membedakan proses pemberian nilai kepada variabel.

```
>r:=2;
```

```
>h:=4;
```

```
>pi*r^2*h/3
```
```text
16.7551608191
```

Pada perintah tersebut, variabel r diberi nilai 2 dan variabel h diberi nilai 4. Selanjutnya EMT menghitung

$$\frac{\pi r^2h}{3}$$

dan menghasilkan nilai numerik.

```
>pi*2r*h;
```

```
>%+2*pi*r*h
```
```text
100.530964915
```

Simbol % digunakan untuk merujuk pada hasil perhitungan sebelumnya. Oleh karena itu, hasil pertama pada baris tersebut dapat digunakan kembali dalam perhitungan berikutnya.

### 2.3 Urutan Eksekusi Perintah

Perintah pada EMT dijalankan sesuai dengan urutan ketika perintah tersebut dieksekusi. Nilai suatu variabel dapat berubah setelah diberikan nilai baru.

Sebagai contoh, mula-mula x diberi nilai 1. Kemudian nilai x dihitung kembali menggunakan fungsi cos().

```
>x:=1;
```

```
>x:=cos(x)
```
```text
0.540302305868
```

Pada perintah pertama, nilai x adalah 1. Setelah dilakukan perhitungan cos(x), nilai x berubah menjadi nilai cosinus dari nilai sebelumnya. Ketika perintah berikutnya dijalankan, nilai baru tersebut kembali digunakan sebagai masukan fungsi cos().

## BAB 3. OPERASI DAN FUNGSI MATEMATIKA LANJUTAN

### 3.1 Operasi Dasar

EMT menyediakan berbagai operator matematika yang dapat digunakan untuk melakukan perhitungan numerik maupun simbolik.

Beberapa operator dasar yang digunakan antara lain:

$$+ \quad \text{untuk penjumlahan}$$

$$- \quad \text{untuk pengurangan}$$

$$* \quad \text{untuk perkalian}$$

$$/ \quad \text{untuk pembagian}$$

$$x^n \quad \text{untuk perpangkatan}$$

Operator tersebut dapat digunakan bersama dengan fungsi matematika. Penggunaan tanda kurung sangat penting untuk memastikan urutan operasi sesuai dengan yang diinginkan.

$$\left(\cos\frac{\pi}{4}+1\right)^3\left(\sin\frac{\pi}{4}+1\right)^2$$

```
>(cos(pi/4)+1)^3*(sin(pi/4)+1)^2
```
```text
14.4978445072
```

Perintah tersebut menghitung nilai dari suatu ekspresi yang terdiri atas fungsi trigonometri, penjumlahan, perpangkatan, dan perkalian.

EMT mengikuti urutan operasi matematika. Tanda kurung digunakan agar bagian-bagian tertentu dari ekspresi dihitung terlebih dahulu.

### 3.2 Fungsi Matematika

EMT menyediakan berbagai fungsi matematika yang dapat digunakan secara langsung. Beberapa fungsi yang umum digunakan antara lain fungsi trigonometri, logaritma, eksponensial, akar, pembulatan, nilai mutlak, serta fungsi bilangan kompleks.

Beberapa fungsi tersebut adalah:

$$\sin,\cos,\tan,\arctan,\arcsin,\arccos$$

$$\log,\exp,\log10,\sqrt{}$$

$$\lfloor x\rfloor,\quad \lceil x\rceil,\quad |x|$$

Untuk fungsi trigonometri, EMT dapat menggunakan sudut dalam radian maupun derajat.

```
>$sqrt(sin(10°)/cos(20°))
```

Perintah tersebut menghitung nilai akar kuadrat dari perbandingan antara sinus 10 derajat dan cosinus 20 derajat.

Hasil numeriknya adalah sekitar

$$0.429875017772$$

**Contoh**

Hitung nilai

$$e^2\left(\frac{1}{3+4\log(0.6)}+\frac{1}{7}\right)$$

```
>E^2*(1/(3+4*log(0.6))+1/7)
```
```text
8.77908249441
```

Dalam EMT, konstanta Euler ditulis sebagai E. Operasi pembagian dituliskan menggunakan tanda / dan ekspresi yang harus dihitung terlebih dahulu diberi tanda kurung.

Hasil perhitungan numeriknya adalah sekitar

$$8.77908249441$$

### 3.4 Perhitungan Pecahan Secara Eksak

Selain menghasilkan pendekatan desimal, EMT juga dapat digunakan untuk memperoleh hasil pecahan secara eksak.

Sebagai contoh,

$$\frac{1}{3}+\frac{1}{7}=\frac{10}{21}$$

```
>1/3+1/7
```
```text
0.47619047619
```

```
>fraction %
```
```text
10/21
```

Perintah fraction digunakan untuk menampilkan hasil dalam bentuk pecahan. Dengan demikian, hasil perhitungan tidak hanya ditampilkan sebagai pendekatan desimal, tetapi juga dapat dituliskan dalam bentuk eksak.

### 3.5 Format Hasil Perhitungan

Secara default, EMT menampilkan bilangan desimal dengan sejumlah digit tertentu. Format keluaran dapat diubah sesuai kebutuhan.

Perintah defformat digunakan untuk mengembalikan format ke bentuk standar. Sementara itu, longestformat dapat digunakan untuk menampilkan lebih banyak digit dari suatu bilangan.

```
>defformat;
```

```
>pi
```
```text
3.14159265359
```

```
>longestformat;
```

```
>pi
```
```text
3.141592653589793
```

Perbedaan kedua perintah tersebut terletak pada jumlah digit yang ditampilkan. Nilai yang disimpan secara internal memiliki ketelitian yang lebih tinggi daripada jumlah digit yang biasanya ditampilkan pada layar.

## BAB 4. BILANGAN KOMPLEKS

### 4.1 Bilangan Kompleks

Bilangan kompleks merupakan bilangan yang terdiri atas bagian riil dan bagian imajiner. Bilangan kompleks secara umum dapat ditulis dalam bentuk

$$z=a+bi$$

dengan a merupakan bagian riil, b merupakan koefisien bagian imajiner, dan i merupakan satuan imajiner yang memenuhi

$$i=\sqrt{-1}$$

Dalam EMT, satuan imajiner dituliskan menggunakan huruf I. Ketika ditampilkan pada output, EMT akan menuliskannya sebagai i.

EMT menyediakan beberapa fungsi untuk melakukan operasi terhadap bilangan kompleks, antara lain re() untuk mengambil bagian riil, im() untuk mengambil bagian imajiner, conj() untuk menentukan konjugat, arg() untuk menentukan argumen, dan complex() untuk mengubah bilangan riil menjadi bilangan kompleks.

### 4.2 Mendefinisikan Bilangan Kompleks

**Contoh**

Diberikan bilangan kompleks

$$z=2+3i$$

Tentukan bagian riil, bagian imajiner, konjugat, dan argumen dari z.

```
>z=2+3*I
```
```text
2+3i
```

```
>re(z)
```
```text
2
```

```
>im(z)
```
```text
3
```

```
>conj(z)
```
```text
2-3i
```

```
>arg(z)
```
```text
0.9827937232473291
```

```
>deg(arg(z))
```
```text
56.30993247402021
```

Hasil yang diperoleh adalah:

$$\operatorname{Re}(z)=2$$

$$\operatorname{Im}(z)=3$$

$$\overline{z}=2-3i$$

Argumen z dalam radian adalah sekitar

$$0.982793723247$$

Jika dinyatakan dalam derajat, argumennya adalah sekitar

$$56.309932474^\circ$$

Jadi, bilangan kompleks z=2+3i mempunyai bagian riil 2 dan bagian imajiner 3.

### 4.3 Akar Bilangan Negatif

Secara default, EMT menganggap hasil perhitungan sebagai bilangan riil. Oleh karena itu, akar kuadrat dari bilangan negatif tidak langsung diproses sebagai bilangan kompleks.

Untuk melakukan perhitungan pada bilangan kompleks, bilangan riil dapat terlebih dahulu diubah menjadi bilangan kompleks menggunakan fungsi complex().

```
>sqrt(-1)
```
```text
Floating point error!
Error in sqrt
Error in:
sqrt(-1) ...
        ^
```

Perintah tersebut menghasilkan kesalahan karena EMT mencoba menghitung akar kuadrat dalam bilangan riil.

```
>sqrt(complex(-1))
```
```text
6.123233995736766e-17+1i
```

Hasil perhitungan berupa 6.123233995736766e-17+1i. Bagian 6.123233995736766e-17 sangat dekat dengan nol dan muncul akibat perhitungan numerik komputer. Oleh karena itu, secara matematis hasil tersebut setara dengan 0+1i atau i.

### 4.4 Konjugat dan Argumen

```
>z=2+3*I;
```

```
>conj(z)
```
```text
2-3i
```

```
>arg(z)
```
```text
0.9827937232473291
```

```
>deg(arg(z))
```
```text
56.30993247402021
```

Konjugat suatu bilangan kompleks diperoleh dengan mengubah tanda bagian imajinernya. Untuk z=2+3i, diperoleh

$$\overline{z}=2-3i$$

Argumen merupakan sudut yang dibentuk oleh bilangan kompleks terhadap sumbu riil positif. EMT memberikan argumen dalam radian melalui arg(), sedangkan deg() dapat digunakan untuk mengubahnya menjadi derajat.

## BAB 5 MATEMATIKA SIMBOLIK

### 5.1 Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolik atau eksak dengan bantuan Maxima. Bagian simbolik digunakan ketika variabel matematika perlu dipertahankan sebagai simbol, bukan langsung digantikan dengan nilai numerik.

Pada EMT, perintah yang akan diproses oleh Maxima diawali dengan tanda &.

Dengan menggunakan perhitungan simbolik, EMT dapat melakukan operasi seperti menyederhanakan ekspresi, menjabarkan bentuk aljabar, memfaktorkan, melakukan diferensiasi, serta menyelesaikan persamaan.

### 5.2 Menyederhanakan dan Menjabarkan Ekspresi

**Contoh**

Sederhanakan dan jabarkan

$$(x+1)(x-2)$$

```
>$&expand((x+1)*(x-2))
```

Hasil yang diperoleh adalah

$$x^2-x-2$$

Fungsi expand() menjabarkan hasil perkalian dua faktor menjadi bentuk polinomial.

### 5.3 Turunan Secara Simbolik

**Contoh**

Tentukan turunan dari

$$\frac{x^3-1}{x+1}$$

```
>$&diff((x^3-1)/(x+1),x)
```

Perintah diff() digunakan untuk menentukan turunan suatu ekspresi terhadap variabel tertentu.

Pada contoh tersebut, variabel yang diturunkan adalah x.

```
>$&diff((x^3-1)/(x+1),x)|ratsimp
```

## BAB 6 FUNGSI BUATAN SENDIRI

### 6.1 Fungsi Buatan Sendiri

EMT memungkinkan pengguna membuat fungsi sendiri menggunakan perintah function. Fungsi dapat dibuat dalam bentuk satu baris maupun beberapa baris.

Untuk fungsi numerik satu baris, digunakan bentuk

$$\text{function } f(x):= \text{ekspresi}$$

Setelah didefinisikan, fungsi dapat digunakan seperti fungsi bawaan EMT.

### 6.2 Contoh Fungsi Numerik

**Contoh**

Definisikan fungsi

$$f(x)=x\sqrt{x^2+1}$$

```
>function f(x):=x*sqrt(x^2+1)
```

```
>f(2)
```
```text
4.47213595499958
```

Untuk x=2 diperoleh

$$f(2)=2\sqrt{5}$$

Secara numerik, nilainya sekitar

$$4.472135955$$

Dengan demikian, fungsi yang dibuat sendiri dapat dipanggil menggunakan nama fungsi seperti fungsi bawaan EMT.

### 6.3 Fungsi pada Vektor

Fungsi yang dibuat menggunakan operasi yang bersifat vectorized dapat diterapkan langsung pada vektor.

Misalnya, fungsi f(x) yang telah didefinisikan sebelumnya diterapkan pada nilai x dari 0 sampai 1 dengan interval 0.1.

```
>f(0:0.1:1)
```
```text
[0,  0.1004987562112089,  0.2039607805437114,  0.3132091952673166,
0.4308131845707604,  0.5590169943749475,  0.699714227381436,
0.8544588931013591,  1.024499877989256,  1.210826164236634,
1.414213562373095]
```

## BAB 7 PERSAMAAN DAN SISTEM PERSAMAAN

### 7.1 Persamaan

Persamaan matematika dapat diselesaikan secara simbolik menggunakan fungsi solve() yang tersedia melalui Maxima.

Untuk menggunakan solve() dalam bentuk simbolik, perintah diawali dengan tanda &.

### 7.2 Persamaan Kuadrat

**Contoh**

Tentukan penyelesaian persamaan

$$x^2-x+1=0$$

```
>sol &=solve(x^2-x+1,x)
```
```text
                     1 - sqrt(3) I      sqrt(3) I + 1
                [x = -------------, x = -------------]
                           2                  2
```

Persamaan tersebut memiliki dua penyelesaian kompleks. EMT menyimpan hasil penyelesaian dalam variabel sol.

Hasilnya dapat dituliskan sebagai

$$x=\frac{1-\sqrt{3}i}{2}$$

dan

$$x=\frac{1+\sqrt{3}i}{2}$$

**Contoh**

Tentukan penyelesaian persamaan

$$x^2+2x=4$$

```
>sol &= solve(x^2+2*x=4,x)
```
```text
                 [x = - sqrt(5) - 1, x = sqrt(5) - 1]
```

sol()

Perintah solve() menghasilkan solusi secara simbolik, sedangkan sol() dapat digunakan untuk memperoleh nilai numeriknya.

Penyelesaian numeriknya adalah sekitar

$$x=-3.23607$$

dan

$$x=1.23607$$

### 7.2 Sistem Persamaan

Sistem persamaan dapat diselesaikan dengan memasukkan beberapa persamaan ke dalam sebuah vektor. Variabel yang akan dicari juga diberikan dalam bentuk vektor.

Sebagai contoh, diberikan sistem

$$x+y=3$$

$$x^2+y^2=5$$

Sistem tersebut dapat diselesaikan secara simbolik menggunakan solve().

```
>sol &= solve([x+y=3,x^2+y^2=5],[x,y])
```
```text
                   [[x = 2, y = 1], [x = 1, y = 2]]
```

Hasil solve() berupa daftar pasangan nilai x dan y yang memenuhi kedua persamaan secara bersamaan.

Penggunaan vektor persamaan memungkinkan beberapa persamaan diselesaikan dalam satu perintah.

**Contoh sistem persamaan**

Tentukan penyelesaian sistem

$$a+b=4$$

$$a-2b=3$$

```
>$&solve([a+b=4,a-2*b=3],[a,b])
```

Diperoleh

$$a=\frac{11}{3}$$

dan

$$b=\frac{1}{3}$$

Jadi, pasangan nilai tersebut merupakan penyelesaian sistem persamaan.

## BAB 8 PERTIDAKSAMAAN DAN SISTEM PERTIDAKSAMAAN

### 8.1 Pertidaksamaan

Untuk menyelesaikan pertidaksamaan secara eksak, EMT menggunakan bantuan Maxima. Pada notebook sumber digunakan fungsi fourier_elim() yang harus dimuat terlebih dahulu.

Fungsi tersebut dapat digunakan untuk menentukan himpunan penyelesaian pertidaksamaan maupun sistem pertidaksamaan.

```
>&load(fourier_elim)
```
```text
       C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/fo\
urier_elim/fourier_elim.lisp
```

**Contoh**

Tentukan himpunan penyelesaian

$$x^2-1>0$$

```
>$&fourier_elim([x^2-1>0],[x])
```

Hasilnya adalah

$$x>1 \quad \text{atau} \quad x<-1$$

Dengan demikian, himpunan penyelesaiannya dapat ditulis sebagai

$$(-\infty,-1)\cup(1,\infty)$$

**Contoh**

Tentukan himpunan penyelesaian

$$x^2-1<0$$

```
>$&fourier_elim([x^2-1<0],[x])
```

Diperoleh

$$-1<x<1$$

Jadi, himpunan penyelesaiannya adalah

$$(-1,1)$$

### 8.2 sistem pertidaksamaan

Tentukan penyelesaian sistem

$$y-x<5$$

$$x-y<7$$

$$10<y$$

```
>$&fourier_elim([y-x<5,x-y<7,10<y],[x,y])
```

Hasil yang diperoleh merupakan kondisi yang harus dipenuhi oleh x dan y secara bersamaan. Dari hasil tersebut dapat diketahui batas nilai x berdasarkan nilai y serta syarat bahwa y harus lebih besar dari 10.

## BAB 9 MATRIKS DAN VEKTOR

### 9.1 Vektor

Vektor pada EMT dituliskan menggunakan tanda kurung siku. Elemen-elemen dalam satu baris dipisahkan dengan koma.

Sebagai contoh, vektor

$$v=[4,5,6,3,2,1]$$

```
>v=[4,5,6,3,2,1]
```
```text
[4,  5,  6,  3,  2,  1]
```

Vektor tersebut terdiri atas enam elemen yang tersusun dalam satu baris.

### 9.2 Matriks

Matriks juga dituliskan menggunakan tanda kurung siku. Elemen dalam satu baris dipisahkan dengan koma, sedangkan baris yang berbeda dipisahkan dengan titik koma.

Sebagai contoh,

$$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$$

```
>A=[1,2;3,4]
```
```text
            1             2
            3             4
```

Matriks A memiliki dua baris dan dua kolom.

### 9.3 Transpose

Transpose suatu matriks atau vektor diperoleh dengan menukar baris menjadi kolom dan kolom menjadi baris.

```
>b=[3;4]
```
```text
            3
            4
```

```
>b'
```
```text
[3,  4]
```

Vektor kolom

$$b=\begin{pmatrix}3\\4\end{pmatrix}$$

setelah ditransposisikan menjadi vektor baris

$$b^T=[3,4]$$

### 9.4 Invers Matriks

Untuk matriks persegi yang memiliki invers, EMT menyediakan fungsi inv() untuk menentukan matriks invers.

```
>inv(A)
```
```text
           -2             1
          1.5          -0.5
```

Untuk

$$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$$

diperoleh

$$A^{-1}=\begin{pmatrix}-2&1\\\frac{3}{2}&-\frac{1}{2}\end{pmatrix}$$

### 9.5 Perkalian Matriks

Pada EMT, perkalian matriks menggunakan operator titik. Operator tersebut membedakan perkalian matriks dari perkalian elemen-per-elemen.

```
>b=[3;4]
```
```text
            3
            4
```

```
>A.b
```
```text
           11
           25
```

Dengan

$$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$$

dan

$$b=\begin{pmatrix}3\\4\end{pmatrix}$$

diperoleh

$$Ab=\begin{pmatrix}11\\25\end{pmatrix}$$

## BAB 10 OPERASI ELEMEN PER ELEMEN PADA MATRIKS

Salah satu karakteristik penting bahasa matriks EMT adalah fungsi dan operator tertentu dapat diterapkan secara elemen-per-elemen pada matriks atau vektor.

Hal ini berbeda dengan perkalian matriks. Perkalian elemen-per-elemen menggunakan operator biasa seperti * atau ^, sedangkan perkalian matriks menggunakan operator titik.

### 10.1 Perkalian Elemen

```
>A*A
```
```text
            1             4
            9            16
```

Perintah A*A menghasilkan perkalian elemen yang posisinya sama.

Untuk

$$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$$

diperoleh

$$A*A=\begin{pmatrix}1&4\\9&16\end{pmatrix}$$

Jadi, hasil tersebut bukan hasil perkalian matriks A dengan A.

### 10.2 Pangkat Elemen

```
>b^2
```
```text
            9
           16
```

Pangkat juga diterapkan pada setiap elemen vektor. Jika

$$b=\begin{pmatrix}3\\4\end{pmatrix}$$

maka

$$b^2=\begin{pmatrix}9\\16\end{pmatrix}$$

### 10.3 Perkalian Matriks Sebenarnya

```
>power(A,3)
```
```text
           37            54
           81           118
```

Fungsi power() digunakan untuk menghitung perpangkatan matriks.

Untuk A yang sama, diperoleh

$$A^3=\begin{pmatrix}37&54\\81&118\end{pmatrix}$$

### 10.4 Operasi Matriks dengan Skalar

```
>2*A
```
```text
            2             4
            6             8
```

Perkalian matriks dengan skalar dilakukan terhadap setiap elemen matriks.

$$2A=\begin{pmatrix}2&4\\6&8\end{pmatrix}$$

### 10.5 Perkalian dengan Vektor

```
>[1,2]*A
```
```text
            1             4
            3             8
```

Karena [1,2] merupakan vektor baris, elemen-elemennya diterapkan pada kolom matriks A.

Sebaliknya, jika digunakan vektor kolom, elemennya diterapkan pada baris matriks.

```
>A*[2,3]
```
```text
            2             6
            6            12
```

Pada perintah tersebut, vektor baris [2,3] diterapkan pada setiap baris matriks sesuai dengan aturan bahasa matriks EMT.

## BAB 11 VECTORISATION

Salah satu kemampuan penting EMT adalah vectorisation. Jika suatu fungsi yang biasanya menerima bilangan skalar diterapkan pada vektor atau matriks, fungsi tersebut dapat diterapkan pada setiap elemen.

Sebagai contoh, vektor

$$v=[1,2,3,4,5]$$

dapat langsung dikenai operasi perpangkatan atau fungsi akar.

```
>v=1:5
```
```text
[1,  2,  3,  4,  5]
```

```
>v^2
```
```text
[1,  4,  9,  16,  25]
```

```
>sqrt(v)
```
```text
[1,  1.41421,  1.73205,  2,  2.23607]
```

Untuk

$$v=[1,2,3,4,5]$$

diperoleh

$$v^2=[1,4,9,16,25]$$

sedangkan

$$\sqrt{v}=[1,\sqrt{2},\sqrt{3},2,\sqrt{5}]$$

dengan output EMT berupa pendekatan numerik untuk elemen yang tidak menghasilkan bilangan bulat.

### 11.2 Perkalian Elemen Vektor

Vektor juga dapat digunakan untuk menghasilkan tabel nilai secara langsung. Misalnya, perkalian vektor baris dengan transpose-nya dapat menghasilkan tabel perkalian elemen.

```
>(1:5)*(1:5)'
```
```text
            1             2             3             4             5
            2             4             6             8            10
            3             6             9            12            15
            4             8            12            16            20
            5            10            15            20            25
```

Hasilnya berupa tabel

$$\begin{pmatrix}1&2&3&4&5\\2&4&6&8&10\\3&6&9&12&15\\4&8&12&16&20\\5&10&15&20&25\end{pmatrix}$$

Hasil ini merupakan operasi elemen-per-elemen antara vektor baris dan vektor kolom, bukan perkalian matriks dalam pengertian biasa.

## BAB 12 PENERAPAN ALJABAR

Penerapan aljabar dapat digunakan untuk menyelesaikan berbagai masalah dalam kehidupan sehari-hari. Salah satu contoh yang terdapat pada notebook sumber adalah perhitungan pertumbuhan modal dengan bunga. EMT dapat digunakan untuk melakukan perhitungan secara numerik maupun membantu melihat pola perubahan nilai dari tahun ke tahun.

### 12.1 Perhitungan Bunga

Misalkan terdapat modal awal sebesar 5000 dengan tingkat bunga sebesar 3% per tahun. Jika bunga dihitung secara sederhana setiap tahun dengan faktor pertumbuhan 1,03, maka nilai modal setelah satu tahun dapat dihitung dengan mengalikan modal awal dengan faktor tersebut.

```
>K=5000
```
```text
5000
```

```
>q=1.03
```
```text
1.03
```

```
>K*q
```
```text
5150
```

Hasil yang diperoleh adalah 5150.

Artinya, modal sebesar 5000 setelah satu tahun dengan bunga 3% menjadi 5150.

### 12.2 Menghitung Modal Setelah Beberapa Tahun

Jika bunga diberikan setiap tahun dan bunga ikut menjadi bagian dari modal, maka pertumbuhan modal dapat dihitung menggunakan perpangkatan.

Secara umum:

$$K_n=K_0q^n$$

dengan:

- (K_0) = modal awal
- (q)   = faktor pertumbuhan
- (n)   = banyak tahun
- (K_n) = modal setelah (n) tahun

```
>K=5000;
```

```
>q=1.03;
```

```
>n=10;
```

```
>K*q^n
```
```text
6719.58189672
```

Hasilnya sekitar 6719,58.

Jadi, setelah 10 tahun, modal awal 5000 akan menjadi sekitar 6719,58 jika pertumbuhannya 3% setiap tahun.

### 12.3 Menghitung Modal untuk Beberapa Tahun

EMT dapat menghitung beberapa nilai sekaligus dengan menggunakan vektor. Dengan demikian, pertumbuhan modal dari tahun ke-0 sampai tahun ke-10 dapat ditampilkan dalam satu perintah.

```
>K=5000;
```

```
>q=1.03;
```

```
>K*q^(0:10)
```
```text
[5000,  5150,  5304.5,  5463.64,  5627.54,  5796.37,  5970.26,
6149.37,  6333.85,  6523.87,  6719.58]
```

Output berupa sekumpulan nilai modal mulai dari tahun ke-0 sampai tahun ke-10. Nilai tersebut menunjukkan bahwa modal terus bertambah setiap tahun karena adanya bunga.

### 12.4 Membuat Fungsi Pertumbuhan Modal

Perhitungan yang dilakukan berulang dapat dibuat menjadi sebuah fungsi. Fungsi tersebut menerima modal awal sebagai input dan menghasilkan nilai modal setelah satu tahun.

```
>q=1.03;
```

```
>function oneyear(K):=round(K*q,2)
```

Fungsi `oneyear(K)` mengalikan modal dengan faktor pertumbuhan 1,03 kemudian membulatkan hasilnya menjadi dua angka desimal.

```
>oneyear(1234.57)
```
```text
1271.61
```

Hasilnya adalah 1271,61. Artinya, modal sebesar 1234,57 setelah mengalami pertumbuhan sebesar 3% selama satu tahun menjadi 1271,61.

### 12.5 Kesimpulan Penerapan Aljabar

Dari contoh tersebut dapat dilihat bahwa EMT dapat digunakan untuk memodelkan dan menyelesaikan masalah aljabar dalam kehidupan sehari-hari. Perhitungan dapat dilakukan menggunakan variabel, operasi matematika, perpangkatan, vektor, dan fungsi buatan sendiri.

## BAB 13 BANK SOAL ALJABAR

### 13.1 Sistem Persamaan

**Soal 1**

Selesaikan sistem persamaan berikut:

$$\begin{cases}5x+2y+2z=13\\6x-4y+5z=31\\x+y+z=2\end{cases}$$

Hasil penyelesaian akan memberikan nilai x, y, dan z yang memenuhi ketiga persamaan.

```
>&solve([5*x+2*y+2*z=13,6*x-4*y+5*z=31,x+y+z=2],[x,y,z])
```
```text
                      [[x = 3, y = - 2, z = 1]]
```

**Soal 2**

Selesaikan sistem persamaan berikut:

$$\begin{cases}2x+y+z=-3\\x+2y+3z=4\\x-y+2z=-3\end{cases}$$

Hasil penyelesaian merupakan nilai x, y, dan z yang memenuhi ketiga persamaan.

```
>&solve([2*x+y+z=-3,x+2*y+3*z=4,x-y+2*z=-3],[x,y,z])
```
```text
                      [[x = - 3, y = 2, z = 1]]
```

**Soal 3**

Selesaikan sistem persamaan berikut:

$$\begin{cases}3x-2y+z=0\\2x+y+2z=3\\x+6y+3z=4\end{cases}$$

Nilai x, y, dan z diperoleh dengan menyelesaikan ketiga persamaan secara simultan.

```
>&solve([3*x-2*y+z=0,2*x+y+2*z=3,x+6*y+3*z=4],[x,y,z])
```
```text
                     [[x = - 2, y = - 1, z = 4]]
```

**Soal 4**

Selesaikan sistem persamaan berikut:

$$\begin{cases}x-2y+3z=6\\2x-y-z=-3\\x+y+z=6\end{cases}$$

Penyelesaian diperoleh dengan mencari nilai x, y, dan z yang memenuhi ketiga persamaan.

```
>&solve([x-2*y+3*z=6,2*x-y-z=-3,x+y+z=6],[x,y,z])
```
```text
                       [[x = 1, y = 2, z = 3]]
```

**Soal 5**

Selesaikan sistem persamaan berikut:

$$\begin{cases}3x+2y+2z=3\\2x-4y+z=0\\x+2y-z=5\end{cases}$$

Hasil penyelesaian memberikan nilai x, y, dan z yang memenuhi seluruh persamaan.

```
>&solve([3*x+2*y+2*z=3,2*x-4*y+z=0,x+2*y-z=5],[x,y,z])
```
```text
                                   1
                      [[x = 2, y = -, z = - 2]]
                                   2
```

### 13.2 Matriks

**Soal 1**

Food Service Management. Tabel berikut menyatakan biaya per porsi dalam dolar untuk lima jenis makanan pada empat menu.

$$\begin{array}{c|ccccc}\text{Menu} & \text{Daging} & \text{Kentang} & \text{Sayuran} & \text{Salad} & \text{Dessert}\\1 & 0.98 & 0.23 & 0.30 & 0.28 & 0.45\\2 & 1.03 & 0.19 & 0.27 & 0.34 & 0.41\\3 & 1.01 & 0.21 & 0.35 & 0.31 & 0.39\\4 & 0.99 & 0.25 & 0.29 & 0.33 & 0.42\end{array}$$

Pada suatu hari dipesan 32 menu 1, 19 menu 2, 43 menu 3, dan 38 menu 4. Buat matriks M yang menyatakan informasi biaya tersebut.

```
>M=[0.98,0.23,0.30,0.28,0.45;1.03,0.19,0.27,0.34,0.41;1.01,0.21,0.35,0.31,0.39;0.99,0.25,0.29,0.33,0.42]
```
```text
         0.98          0.23           0.3          0.28          0.45
         1.03          0.19          0.27          0.34          0.41
         1.01          0.21          0.35          0.31          0.39
         0.99          0.25          0.29          0.33          0.42
```

Matriks M berukuran 4 x 5. Setiap baris menyatakan satu menu, sedangkan setiap kolom menyatakan jenis makanan beserta biaya per porsinya.

**Soal 2**

Berdasarkan soal sebelumnya, buat matriks baris N yang menyatakan jumlah setiap menu yang dipesan, yaitu 32 menu 1, 19 menu 2, 43 menu 3, dan 38 menu 4.

```
>N=[32,19,43,39]
```
```text
[32,  19,  43,  39]
```

Matriks N berukuran 1 x 4. Setiap elemen menunjukkan banyaknya pesanan untuk masing-masing menu.

**Soal 3**

Gunakan matriks M dan N pada soal sebelumnya untuk menentukan hasil perkalian NM.

```
>N.M
```
```text
[132.97,  29.75,  41.09,  41.62,  55.34]
```

Hasil NM merupakan matriks baris berukuran 1 x 5. Setiap elemen menyatakan total biaya untuk masing-masing jenis makanan dari seluruh menu yang dipesan.

**Soal 4**

Jumlahkan seluruh elemen dari hasil NM untuk memperoleh total biaya seluruh makanan yang dipesan.

```
>sum(N.M)
```
```text
300.77
```

Hasil tersebut merupakan total biaya seluruh komponen makanan untuk semua menu yang dipesan pada hari tersebut.

**Soal 5**

Selesaikan sistem persamaan berikut menggunakan bentuk matriks:

$$\begin{cases}5x+2y=12\\4x-3y=8\end{cases}$$

Sistem dapat ditulis dalam bentuk AX=b.

```
>A=[5,2;4,-3]
```
```text
            5             2
            4            -3
```

```
>b=[12;8]
```
```text
           12
            8
```

```
>A\b
```
```text
      2.26087
     0.347826
```

Hasil A\b memberikan nilai x dan y yang memenuhi sistem persamaan. Operator \ digunakan EMT untuk menyelesaikan sistem linear AX=b dengan metode Gauss.

### 13.3 Pertidaksamaan

Soal1

Selesaikan pertidaksamaan:

$$4-x^2<0$$

Pertidaksamaan diubah menjadi bentuk polinomial dan diselesaikan menggunakan fourier_elim().

```
>&load(fourier_elim)
```
```text
        C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
ourier_elim/fourier_elim.lisp
```

```
>$&fourier_elim([4-x^2<0],[x])
```

Penjelasan:

Jadi, himpunan penyelesaiannya adalah semua nilai x yang kurang dari -2 atau lebih dari 2.

**Soal 2**

Selesaikan pertidaksamaan:

$$x^2<1$$

Pertidaksamaan diselesaikan secara simbolik menggunakan fourier_elim().

```
>&fourier_elim([x^2<1],[x])
```
```text
                           [- 1 < x, x < 1]
```

Penjelasan:

Jadi, nilai x harus berada di antara -1 dan 1.

**Soal 3**

Selesaikan pertidaksamaan:

$$x^2>25$$

Pertidaksamaan diselesaikan menggunakan fourier_elim().

```
>$&fourier_elim([x^2>25],[x])
```

Penjelasan:

Jadi, penyelesaiannya adalah x kurang dari -5 atau x lebih dari 5.

**Soal 4**

Selesaikan pertidaksamaan:

$$x^2+4x+7\geq5x+9$$

Pertidaksamaan disederhanakan terlebih dahulu menjadi bentuk polinomial, kemudian diselesaikan menggunakan fourier_elim().

```
>$&fourier_elim([x^2+4*x>5*x+9],[x])
```

Penjelasan:

Jadi, nilai x yang memenuhi adalah x kurang dari atau sama dengan -1, atau x lebih dari atau sama dengan 2.

**Soal 5**

Selesaikan pertidaksamaan:

$$x^2-x-5\geq x-2$$

Pertidaksamaan diselesaikan secara simbolik menggunakan fourier_elim().

```
>$&fourier_elim([x^2-x-5>=x-2],[x])
```

Penjelasan:

adi, himpunan penyelesaiannya adalah x kurang dari atau sama dengan -1, atau x lebih dari atau sama dengan 3.

### 13.4 Faktorisasi Polinom

**Soal 1**

Faktorkan bentuk aljabar berikut:

$$x^2+9x+20$$

Bentuk aljabar difaktorkan menggunakan perintah factor() pada EMT.

```
>$&factor(x^2+9*x+20)
```

Penjelasan:

Hasil menunjukkan bahwa

$$x^2+9x+20$$

dapat ditulis sebagai (x+4)(x+5).

**Soal 2**

Faktorkan bentuk aljabar berikut:

$$y^2+y-6$$

Bentuk aljabar difaktorkan menggunakan perintah factor().

```
>$&factor(y^2+y-6)
```

Penjelasan:

Jadi, bentuk faktornya adalah (y+3)(y-2).

**Soal 3**

Faktorkan bentuk aljabar berikut:

$$y^2-6y+5$$

Bentuk aljabar difaktorkan menggunakan perintah factor().

```
>$&factor(y^2-6*y+5)
```

Penjelasan:

Jadi,

$$y^2-6y+5$$

dapat difaktorkan menjadi (y-1)(y-5).

**Soal 4**

Faktorkan bentuk aljabar berikut:

$$x^2-4x-21$$

Bentuk aljabar difaktorkan menggunakan perintah factor().

```
>$&factor(x^2-4*x-21)
```

Penjelasan:

Jadi, bentuk faktornya adalah (x-7)(x+3).

**Soal 5**

Faktorkan bentuk aljabar berikut:

$$2a^2+9a+4$$

Bentuk aljabar difaktorkan menggunakan perintah factor().

```
>$&factor(2*a^2+9*a+4)
```

Penjelasan:

Jadi,

$$2a^2+9a+4$$

dapat difaktorkan menjadi (2a+1)(a+4).

### 13.5 Bilangan Kompleks

Bilangan kompleks mempunyai bentuk

$$z=a+bi$$

dengan a sebagai bagian real dan b sebagai koefisien bagian imajiner, sedangkan

$$i^2=-1$$

dalam EMT, satuan imajiner ditulis dengan I. Untuk menjumlahkan bilangan kompleks, bagian real dijumlahkan dengan bagian real dan bagian imajiner dengan bagian imajiner.

**Soal 1**

$$\quad (-5-i)+(6+2i)$$

```
>z1:=-5-I;
```

```
>z2:=6+2*I;
```

```
>z1+z2
```
```text
1+1i
```

Hasil menunjukkan bahwa bagian real dan bagian imajiner dijumlahkan secara terpisah.

$$(-5+6)+(-1+2)i=1+1i$$

Jadi,

$$\boxed{1+1i}$$

**Soal 2**

$$\quad (-1-i)+(-3-i)$$

```
>z1:=-1-I;
```

```
>z2:=-3-I;
```

```
>z1+z2
```
```text
-4-2i
```

Bagian real: -1+(-3)=-4

$$\text{Bagian imajiner: } -1+(-1)=-2$$

Sehingga,

$$\boxed{-4-2i}$$

**Soal 3**

$$\quad (-11+4i)+(6+8i)$$

```
>z1:=-11+4*I;
```

```
>z2:=6+8*I;
```

```
>z1+z2
```
```text
-5+12i
```

Bagian real:

$$-11+6=-5$$

$$\text{Bagian imajiner: } 4+8=12$$

jadi,

$$\boxed{-5+12i}$$

**Soal 4**

$$\quad (12+3i)+(-8+5i)$$

```
>z1:=12+3*I;
```

```
>z2:=-8+5*I;
```

```
>z1+z2
```
```text
4+8i
```

Bagian real:

$$12+(-8)=4$$

$$\text{Bagian imajiner: } 3+5=8$$

Maka,

$$\boxed{4+8i}$$

**Soal 5**

$$\quad (7-2i)+(4-5i)$$

```
>z1:=7-2*I;
```

```
>z2:=4-5*I;
```

```
>z1+z2
```
```text
11-7i
```

Bagian real:

$$7+4=11$$

$$\text{Bagian imajiner: } -2+(-5)=-7$$

Sehingga,

$$\boxed{11-7i}$$

### 1.6 Persamaan dan Pertidaksamaan

**Soal 1**

$$\quad x^2+5x+1=0$$

```
>$&solve(x^2+5*x+1=0,x)
```

Hasil EMT memberikan dua nilai penyelesaian untuk x.

$$x=\frac{-5+\sqrt{21}}{2}\quad\text{atau}\quad x=\frac{-5-\sqrt{21}}{2}$$

Jadi,

$$\boxed{x=\frac{-5+\sqrt{21}}{2},\quad x=\frac{-5-\sqrt{21}}{2}}$$

**Soal 2**

$$\quad 2x^2-x=3$$

```
>$&solve(2^x^2-x=3,x)
```

Persamaan diubah terlebih dahulu menjadi bentuk standar:

$$2x^2-x-3=0$$

Kemudian diperoleh,

$$(2x-3)(x+1)=0$$

Sehingga,

$$\boxed{x=\frac{3}{2}\quad\text{atau}\quad x=-1}$$

**Soal 3**

$$\quad 4-x^2<0$$

```
>$&fourier_elim([4-x^2<0],[x])
```

Hasil menunjukkan bahwa pertidaksamaan terpenuhi ketika nilai x berada di luar interval antara -2 dan 2.

$$x<-2\quad\text{atau}\quad x>2$$

Jadi,

$$\boxed{x<-2\quad\text{atau}\quad x>2}$$

**Soal 4**

$$\quad x^2+4x+7\geq5x+9$$

```
>$&fourier_elim([x^2+4*x+7>=5*x+9],[x])
```

Pindahkan semua suku ke satu ruas:

$$x^2-x-2\geq0$$

Faktorkan,

$$(x-2)(x+1)\geq0$$

Maka,

$$x\leq-1\quad\text{atau}\quad x\geq2$$

JAdi,

$$\boxed{x\leq-1\quad\text{atau}\quad x\geq2}$$

**Soal 5**

$$\quad x^2-x-5\geq x-2$$

```
>$&fourier_elim([x^2-x-5>=x-2],[x])
```

Pindahkan semua suku ke ruas kiri:

$$x^2-2x-3\geq0$$

Faktorkan,

$$(x-3)(x+1)\geq0$$

Sehingga,

$$x\leq-1\quad\text{atau}\quad x\geq3$$

Jadi,

$$\boxed{x\leq-1\quad\text{atau}\quad x\geq3}$$

### 13.7 Persamaan Nilai Mutlak

Persamaan nilai mutlak digunakan untuk menentukan nilai x yang memenuhi suatu persamaan yang memuat nilai mutlak.

Untuk a >= 0, persamaan |X| = a ekuivalen dengan:

X = -a atau X = a

Artinya, nilai di dalam tanda nilai mutlak dapat bernilai positif atau negatif, tetapi jaraknya dari nol tetap sama.

Soal 1.

Tentukan penyelesaian dari persamaan:

$$|x-1|=4$$

```
>$&solve(abs(x-1)=4,x)
```

Penyelesaian diperoleh dari dua kemungkinan:

x - 1 = 4 atau x - 1 = -4

Sehingga diperoleh:

$$x=5 atau x=-3$$

Jadi, himpunan penyelesaiannya adalah {-3,5}.

Soal 2.

Tentukan penyelesaian dari persamaan:

$$|x+2|=6$$

```
>$&solve(abs(x+2)=6,x)
```

Diperoleh dua kemungkinan:

x + 2 = 6 atau x + 2 = -6

Sehingga:

$$x=4 atau x=-8$$

Jadi, himpunan penyelesaiannya adalah {-8,4}.

Soal 3.

Tentukan penyelesaian dari persamaan:

$$|3x+2|=1$$

```
>$&solve(abs(3*x+2)=1,x)
```

Diperoleh dua kemungkinan:

3x + 2 = 1 atau 3x + 2 = -1

Untuk kemungkinan pertama:

3x = -1

$$x=-1/3$$

Untuk kemungkinan kedua:

3x = -3

$$x=-1$$

Jadi, himpunan penyelesaiannya adalah {-1,-1/3}.

Soal 4.

Tentukan penyelesaian dari persamaan:

$$|x-1|+3=6$$

```
>$&solve(abs(x-1)+3=6,x)
```

Pertama, kurangi kedua ruas dengan 3:

$$|x-1|=3$$

Kemudian terdapat dua kemungkinan:

x - 1 = 3 atau x - 1 = -3

Sehingga:

$$x=4 atau x=-2$$

Jadi, himpunan penyelesaiannya adalah {-2,4}.

Soal 5.

Tentukan penyelesaian dari persamaan:

$$|4x-3|+1=7$$

```
>$&solve(abs(4*x-3)+1=7,x)
```

Kurangi kedua ruas dengan 1:

$$|4x-3|=6$$

Diperoleh dua kemungkinan:

4x - 3 = 6 atau 4x - 3 = -6

Untuk kemungkinan pertama:

4x = 9

$$x=9/4$$

Untuk kemungkinan kedua:

4x = -3

$$x=-3/4$$

Jadi, himpunan penyelesaiannya adalah {-3/4,9/4}.

### 13.8 Pertidaksamaan Nilai Mutlak

Pertidaksamaan nilai mutlak digunakan untuk menentukan interval nilai x yang memenuhi suatu pertidaksamaan yang memuat nilai mutlak.

Untuk nilai a > 0 berlaku:

$$|X|<a \Longleftrightarrow -a<X<a$$

dan:

$$|X|>a \Longleftrightarrow X<-a \text{ atau } X>a$$

Hasil penyelesaian dapat dituliskan dalam bentuk interval atau pertidaksamaan.

Soal 1.

$$|x| \leq 7$$

Tentukan himpunan penyelesaian dan tuliskan dalam bentuk interval.

```
>$&fourier_elim([abs(x)<=7],[x])
```

Hasil menunjukkan bahwa nilai x berada di antara -7 dan 7.

$$-7 \leq x \leq 7$$

Jadi, himpunan penyelesaiannya dalam bentuk interval adalah

$$[-7,7]$$

**Soal 2**

$$|x| \leq 4.5$$

Tentukan himpunan penyelesaian dan tuliskan dalam bentuk interval.

```
>$&fourier_elim([abs(x)<=4.5],[x])
```

Hasil menunjukkan bahwa nilai x berada di antara -4.5 dan 4.5.

$$-4.5 \leq x \leq 4.5$$

Jadi, himpunan penyelesaiannya dalam bentuk interval adalah

$$[-4.5,4.5]$$

**Soal 3**

$$|x| \leq 2$$

Tentukan himpunan penyelesaian dan tuliskan dalam bentuk interval.

```
>$&fourier_elim([abx(x)<=2],[x])
```

Hasil menunjukkan bahwa nilai x berada di antara -2 dan 2.

$$-2 \leq x \leq 2$$

Jadi, himpunan penyelesaiannya dalam bentuk interval adalah

$$[-2,2]$$

**Soal 4**

$$|x| \leq 3$$

Tentukan himpunan penyelesaian dan tuliskan dalam bentuk interval.

```
>$&fourier_elim([abs(x)<=3],[x])
```

Hasil menunjukkan bahwa nilai x berada di antara -3 dan 3.

$$-3 \leq x \leq 3$$

Jadi, himpunan penyelesaiannya dalam bentuk interval adalah

$$[-3,3]$$

**Soal 5**

$$|x| \geq 4.5$$

Tentukan himpunan penyelesaian dan tuliskan dalam bentuk interval.

```
>$&fourier_elim([abs(x)>=4.5],[x])
```

Hasil menunjukkan bahwa nilai x berada di luar interval antara -4.5 dan 4.5.

$$x \leq -4.5 \quad \text{atau} \quad x \geq 4.5$$

Jadi, himpunan penyelesaiannya dalam bentuk interval adalah

$$(-\infty,-4.5] \cup [4.5,\infty)$$

# KESIMPULAN

Pada materi ini telah dipelajari penggunaan Euler Math Toolbox (EMT) untuk menyelesaikan berbagai masalah aljabar secara sistematis. Materi dimulai dari operasi bentuk aljabar, seperti menyederhanakan, menjabarkan, dan memfaktorkan bentuk aljabar, kemudian dilanjutkan dengan penggunaan berbagai operasi dan fungsi matematika.

EMT juga digunakan untuk melakukan perhitungan bilangan kompleks, membuat fungsi sendiri, serta menyelesaikan persamaan, sistem persamaan, pertidaksamaan, dan sistem pertidaksamaan. Selain itu, dipelajari pula penggunaan matriks dan vektor untuk melakukan berbagai operasi dan perhitungan.

Melalui contoh-contoh soal yang telah diselesaikan, EMT dapat membantu melakukan perhitungan secara lebih cepat sekaligus memeriksa hasil penyelesaian secara langsung. Penggunaan EMT juga dapat membantu memahami hubungan antara konsep aljabar secara teoritis dengan penerapannya dalam penyelesaian masalah.

Dengan demikian, penggunaan EMT dapat menjadi salah satu alat bantu dalam mempelajari dan menyelesaikan masalah-masalah aljabar, mulai dari operasi dasar hingga permasalahan yang melibatkan persamaan, pertidaksamaan, bilangan kompleks, matriks, vektor, dan penerapan aljabar.

```
>
```
