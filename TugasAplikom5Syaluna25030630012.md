# PENERAPAN EMT DALAM PERHITUNGAN KALKULUS

Nama: Syaluna Alga Saputri  
NIM : 25030630012  
Program Studi : Matematika  
Kelas : E  
Mata Kuliah : Aplikasi Komputer  
Tugas : Pekan 9-10

## BAB 1 Fungsi

### 1.1 Mendefinisikan Fungsi

EMT menyediakan beberapa format untuk mendefinisikan fungsi:

1. Fungsi numerik: menggunakan :=

2. Fungsi simbolik: menggunakan &=

3. Fungsi simbolik murni: menggunakan &&=

4. Fungsi sebagai program EMT.

Setiap definisi fungsi diawali dengan perintah function.

Contoh:

Diberikan fungsi

$$f(x) =2x^2+e^{\sin x}$$

Tentukan nilai f(0), f(1), dan f(pi).

```
>function f(x):= 2*x^2+exp(sin(x))
```

```
>f(0)
```
```text
1
```

```
>f(1)
```
```text
4.31977682472
```

```
>f(pi)
```
```text
20.7392088022
```

Hasil perhitungan:

$$f(0)=1$$

$$f(1)\approx4.3198$$

$$f(\pi)\approx20.7392$$

Fungsi numerik dapat dihitung dengan memasukkan

nilai x tertentu.

### 1.2 Fungsi Simbolik

Fungsi simbolik didefinisikan menggunakan operator &=.

Fungsi ini dapat ditampilkan dalam bentuk simbolik dan tetap dapat dihitung secara numerik.

Contoh:

Diberikan fungsi

$$f(x) = 2e^x$$

$$g(x) = 3x + 1$$

Tentukan bentuk kedua fungsi tersebut.

```
>function f(x) &= 2*E^x
```
```text
                                    x
                                 2 E
```

```
>function g(x) &= 3*x+1
```
```text
                               3 x + 1
```

EMT menampilkan fungsi dalam bentuk simbolik:

$$f(x)=2e^x$$

$$g(x)=3x+1$$

Fungsi ditampilkan dalam bentuk simbolik. Fungsi tersebut juga dapat dievaluasi secara numerik dengan memberikan nilai masukan.

### 1.3 Komposisi Fungsi

Komposisi fungsi merupakan penggabungan dua fungsi dengan memasukkan hasil suatu fungsi ke fungsi lainnya.

Diberikan:

$$f(x)=2e^x$$

$$g(x)=3x+1$$

Tentukan:

$$(f \circ g)(x)$$

$$(f \circ g)(1)$$

```
>function h(x) &= f(g(x))
```
```text
                                 3 x + 1
                              2 E
```

```
>$h(1)
```

Hasil:

$$h(x)=2e^{3x+1}$$

$$h(1)=2e^4 \approx 109.1963$$

Fungsi g dikerjakan terlebih dahulu, kemudian hasilnya dimasukkan ke fungsi f.

### 1.4 Fungsi dengan Vektor

EMT dapat menghitung nilai fungsi untuk beberapa masukan sekaligus menggunakan vektor.

Contoh:

Gunakan fungsi

$$f(x)=2x^2+e^{\sin x}$$

Tentukan nilai fungsi untuk

$$x=0,1,2,\ldots,10$$

```
>f(0:10)
```
```text
[2,  5.43656,  14.7781,  40.1711,  109.196,  296.826,  806.858,
2193.27,  5961.92,  16206.2,  44052.9]
```

```
>fmap(0:10)
```
```text
[2,  5.43656,  14.7781,  40.1711,  109.196,  296.826,  806.858,
2193.27,  5961.92,  16206.2,  44052.9]
```

Hasil:

EMT menghasilkan vektor yang berisi nilai fungsi untuk setiap masukan dari 0 sampai 10. Perintah fmap(0:10) memberikan hasil yang sama dengan f(0:10) pada fungsi yang sedang digunakan.

### 1.5 Fungsi Potongan

Fungsi potongan memiliki aturan berbeda berdasarkan kondisi nilai x.

Diberikan fungsi

$$f(x)=\begin{cases} x^3, & x>0\\x^2, & x\leq 0\end{cases}$$

Tentukan:

1. f(1)

2. f(-2)

3. Nilai fungsi untuk -5 = x = 5.

```
>function map f(x)...
if x>0 then return x^3
else return x^2
endif;
endfunction
```

```
>f(1)
```
```text
1
```

```
>f(-2)
```
```text
4
```

```
>f(-5:5)
```
```text
[25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]
```

Hasil:

$$f(1)=1$$

$$f(-2)=4$$

Untuk masukan -5 sampai 5 diperoleh:

[25, 16, 9, 4, 1, 0, 1, 8, 27, 64, 125]

Kata map memungkinkan fungsi menerima masukan berupa vektor dan menghasilkan vektor.

### 1.6 Grafik Fungsi

EMT menyediakan perintah plot2d() untuk menggambar grafik fungsi.

Contoh:

Gunakan fungsi potongan pada subbab sebelumnya.

Gambarkan grafik fungsi pada interval

$$-5\leq x\leq 5$$

```
>aspect(1,5);
```

```
>plot2d("f(x)",-5,5):
```

![](../images/TugasAplikom5Syaluna25030630012-024.png)

Hasil:

EMT menampilkan grafik fungsi pada interval -5 sampai 5. Grafik menunjukkan perubahan nilai fungsi berdasarkan aturan pada masing-masing interval.

### 1.7 Latihan Fungsi

Pilih minimal lima fungsi berbeda tipe, bentuk, atau jenis dari buku Kalkulus.

Untuk setiap fungsi:

a. Fungsi Satu Variabel

Pilih lima fungsi dengan bentuk berbeda:

1. Fungsi aljabar

$$f1(x) = x^2 + 2x + 1$$

```
>function f1(x):= x^2+2*x+1
```

```
>f1(2)
```
```text
9
```

```
>f1(0:5)
```
```text
[1,  4,  9,  16,  25,  36]
```

2. Fungsi trigonometri

$$f2(x) = sin(x)$$

```
>function f2(x):= sin(x)
```

```
>f2(pi/2)
```
```text
1
```

```
>f2(0:5)
```
```text
[0,  0.841471,  0.909297,  0.14112,  -0.756802,  -0.958924]
```

```
>plot2d("f2(x)",-2*pi,2*pi):
```

![](../images/TugasAplikom5Syaluna25030630012-027.png)

3. Fungsi eksponensial

$$f3(x)=e^x$$

```
>function f3(x):= exp(x)
```

```
>f3(1)
```
```text
2.71828182846
```

```
>f3(0:5)
```
```text
[1,  2.71828,  7.38906,  20.0855,  54.5982,  148.413]
```

```
>plot2d("f3(x)",-3,3):
```

![](../images/TugasAplikom5Syaluna25030630012-029.png)

4. Fungsi logaritma

$$f4(x)=ln(x)$$

```
>function f4(x):=log(x)
```

```
>f4(1)
```
```text
0
```

```
>f4(1:5)
```
```text
[0,  0.693147,  1.09861,  1.38629,  1.60944]
```

```
>plot2d("f4(x)",0.1,5):
```

![](../images/TugasAplikom5Syaluna25030630012-031.png)

5. Fungsi aljabar

$$f5(x)=sqrt(x)$$

```
>function f5(x):=sqrt(x)
```

```
>f5(4)
```
```text
2
```

```
>f5(0:5)
```
```text
[0,  1,  1.41421,  1.73205,  2,  2.23607]
```

```
>plot2d("f(x)",0,10):
```

![](../images/TugasAplikom5Syaluna25030630012-033.png)

b. Fungsi Dua Variabel

Pilih beberapa fungsi dua variabel:

1. Fungsi aljabar

$$f(x,y) = x^2 + y^2$$

```
>function f(x,y):=x^2+y^2
```

```
>f(1,2)
```
```text
5
```

2. Fungsi trigonometri

$$g(x,y) = sin(x) + cos(y)$$

```
>function g(x,y):=sin(x)+cos(x)
```

```
>g(0,pi)
```
```text
1
```

3. Fungsi eksponensial

$$h(x,y) = e^{x+y}$$

```
>function h(x,y):=exp(x+y)
```

```
>h(1,1)
```
```text
7.38905609893
```

Hasil:

$$f(1,2) = 5$$

$$g(0,pi) = 1$$

$$h(1,1) = e^2$$

Nilai fungsi diperoleh dengan memasukkan pasangan nilai x dan y.

## BAB 2 Menghitung Limit

### 2.1 Menghitung Limit Fungsi

Limit adalah nilai yang didekati oleh f(x) ketika x mendekati suatu bilangan.

$$lim_{x -> a} f(x) = L$$

Perintah EMT menggunakan fungsi Maxima:

limit(ekspresi, variabel, nilai pendekatan)

Untuk menampilkan proses dan hasil digunakan:

$showev('limit(...))

Contoh:

$$lim_{x -> 3} [(x^3-13x^2+51x-63)/(x^3-4x^2-3x+18)] = -4/5$$

```
>$showev('limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3))
```

Hasil limit = -4/5.

ungsi tidak terdefinisi di x = 3, tetapi limitnya tetap ada.

### 2.2 Limit Fungsi Trigonometri

Limit trigonometri dapat dihitung menggunakan perintah limit.

Contoh:

$$lim_{x -> 0} [2x sin(x)/(1-cos(x))] = 4$$

$$lim_{h -> 0} [cot(7h)/cot(5h)] = 5/7$$

```
>$showev('limit(2*x*sin(x)/(1-cos(x)),x,0))
```

```
>$showev('limit(cot(7*h)/cot(5*h),h,0))
```

Hasil:

- Limit pertama = 4
- Limit kedua = 5/7

Grafik digunakan untuk mengamati perilaku fungsi di sekitar titik pendekatan.

```
>plot2d("2*x*sin(x)/(1-cos(x))",-pi,pi);
```

```
>plot2d(0,4,>points,style="ow",>add):
```

![](../images/TugasAplikom5Syaluna25030630012-048.png)

```
>plot2d("cot(7*x)/cot(5*x)",-0.001,0.001);
```

```
>plot2d(0,5/7,>points,style="ow",>add):
```

![](../images/TugasAplikom5Syaluna25030630012-049.png)

### 2.3 Limit pada Tak Hingga

Limit juga dapat dihitung ketika variabel mendekati tak hingga.

$$lim_{x -> infinity} f(x) = L$$

Penulisan di EMT:

inf  = positif tak hingga

minf = negatif tak hingga

Contoh:

$$lim_{x -> infinity} [sqrt(x^2+x)-x] = 1/2$$

$$lim_{x -> infinity} (1+1/x)^x = e$$

$$lim_{x -> infinity} (1+k/x)^x = e^k$$

```
>$showev('limit(sqrt(x^2+x)-x,x,inf))
```

```
>$showev('limit((1+1/x)^x,x,inf))
```

```
>$showev('limit((1+k/x)^x,x,inf))
```

### 2.4 Limit Kiri dan Limit Kanan

Limit kiri: x mendekati a dari sebelah kiri.

$$lim_{x -> a^-} f(x)$$

Limit kanan: x mendekati a dari sebelah kanan.

$$lim_{x -> a^+} f(x)$$

Perintah EMT:

minus = limit kiri

plus  = limit kanan

Contoh:

```
>$showev('limit(abs(x-1)/(x-1),x,1,minus))
```

```
>$showev('limit(t-sqrt(2-t),t,2,minus))
```

```
>$showev('limit(t-sqrt(2-t),t,5,plus))
```

Hasil:

1. -1

2. 2

3. 5-sqrt(3)i

Nilai limit dapat berupa:

- Nilai tertentu
- und : tak terdefinisi
- ind : tak tentu tetapi terbatas
- infinity : tak hingga

### 2.5 Contoh Limit Lainnya

Beberapa bentuk limit yang dapat dihitung menggunakan EMT.

1. Bentuk aljabar

$$lim_{x -> 3} [(x^2-9)/(2x^2-5x-3)] = 6/7$$

2. Bentuk trigonometri

$$lim_{x -> 0} [(1-cos(x))/x] = 0$$

3. Bentuk nilai mutlak

$$lim_{x -> 0} [(x^2+|x|)/(x^2-|x|)] = -1$$

4. Bentuk eksponensial

$$lim_{x -> infinity} (1+1/x)^x = e$$

```
>$showev('limit((x^2-9)/(2*x^2-5*x-3),x,3))
```

```
>$showev('limit((1-cos(x))/x,x,0))
```

```
>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))
```

### 2.6 Latihan Limit

Pilih minimal 5 fungsi dengan tipe atau bentuk berbeda dari buku Kalkulus. Untuk setiap fungsi:

1. Definisikan fungsi di EMT.

2. Hitung limit pada beberapa titik dan tak hingga.

3. Gambar grafik untuk mengonfirmasi hasil limit.

a. Limit fungsi aljabar berbentuk tak tentu (0/0)

$$f1(x)=(x^2-4)/(x-2)$$

Menghitung limit saat x mendekti 2

```
>function f1(x)&=(x^2-4)/(x-2)
```
```text
                                 2
                                x  - 4
                                ------
                                x - 2
```

```
>$showev('limit(f1(x),x,2))
```

```
>plot2d("f1(x)",0,4):
```

![](../images/TugasAplikom5Syaluna25030630012-071.png)

b. Limit fungsi trigonometri

$$f2(x)=sin(x)/x$$

Menghitung limit saat x mendekati 0

```
>function f2(x)&=sin(x)/x
```
```text
                                sin(x)
                                ------
                                  x
```

```
>$showev('limit(f2(x),x,0))
```

```
>plot2d("f2(x)",-pi,pi):
```

![](../images/TugasAplikom5Syaluna25030630012-074.png)

c. Limit fungsi trigonometri

$$f3(x)=(1-cos(x))/x$$

Menghitung limit saat x mendekati 0

```
>function f3(x)&=(1-cos(x))/x
```
```text
                              1 - cos(x)
                              ----------
                                  x
```

```
>$showev('limit(f3(x),x,0))
```

```
>plot2d("f3(x)",-2,2):
```

![](../images/TugasAplikom5Syaluna25030630012-077.png)

d. Limit fungsi eksponensial menuju tak hingga

$$f4(x)=(1+1/x)^x$$

Menghitung limit saat x menuju tak hingga

```
>function f4(x)&=(1+1/x)^x
```
```text
                                1     x
                               (- + 1)
                                x
```

```
>$showev('limit(f4(x),x,inf))
```

```
>plot2d("f4(x)",1,100):
```

![](../images/TugasAplikom5Syaluna25030630012-080.png)

e. limit fungsi rasional menuju tak hingga

$$f5(x)=(x^2+1)/(2x^2+3)$$

Menghitung limit saat x menuju tak hingga

```
>function f5(x)&=(x^2+1)/(2*x^2+3)
```
```text
                                 2
                                x  + 1
                               --------
                                  2
                               2 x  + 3
```

```
>$showev('limit(f5(x),x,inf))
```

```
>plot2d("f5(x)",-10,10):
```

![](../images/TugasAplikom5Syaluna25030630012-083.png)

## BAB 3 TURUNAN FUNGSI

### 3.1 Definisi Turunan

Turunan menyatakan laju perubahan suatu fungsi terhadap variabelnya.

Definisi turunan menggunakan limit:

$$f'(x) = lim_{h->0} [f(x+h)-f(x)]/h$$

Turunan diperoleh dengan menghitung limit hasil bagi selisih fungsi saat h mendekati 0.

### 3.2 Turunan Fungsi Pangkat

Menentukan turunan f(x) = x^n menggunakan definisi turunan.

$$f'(x) = lim_{h->0} [(x+h)^n-x^n]/h$$

Dengan teorema binomial:

$$(x+h)^n = x^n + nx^{n-1}h + ... + h^n$$

Setelah disubstitusikan dan disederhanakan, diperoleh:

$$f'(x) = nx^{n-1}$$

```
>$showev('limit(((x+h)^n-x^n)/h,h,0))
```

### 3.3 Turunan Fungsi Trigonometri

a. Turunan sin(x)

Menggunakan rumus jumlah dua sudut:

$$sin(x+h) = sin(x)cos(h) + cos(x)sin(h)$$

Diperoleh:

$$f'(x) = cos(x)$$

```
>$showev('limit((sin(x+h)-sin(x))/h,h,0))
```

b. Turunan arcsin(x)

Turunan fungsi invers sinus:

$$f'(x)=1/sqrt(1-x^2)$$

```
>$showev('limit((asin(x+h)-asin(x))/h,h,0))
```

c. Turunan tan(x)

Turunan fungsi tangen:

$$f'(x)=1/cos^2(x)$$

```
>$showev('limit((tan(x+h)-tan(x))/h,h,0))
```

### 3.4 Turunan Fungsi Logaritma

Menentukan turunan f(x) = log(x).

Menggunakan sifat logaritma:

$$log(x+h)-log(x) = log(1+h/x)$$

Diperoleh:

$$f'(x) = 1/x)$$

```
>$showev('limit((log(x+h)-log(x))/h,h,0))
```

### 3.5 Turunan Fungsi Pecahan

Menentukan turunan f(x)=1/x menggunakan definisi turunan.

$$f'(x)= lim_{h->0} [1/(x+h)-1/x]/h$$

Setelah disederhanakan, diperoleh:

$$f'(x)=-1/x^2$$

```
>$showev('limit((1/(x+h)-1/x)/h,h,0))
```

### 3.6 Turunan Fungsi Eksponensial

Menentukan turunan f(x) = e^x.

EMT mengalami kendala saat menghitung limit secara langsung. Oleh karena itu, digunakan bentuk:

$$lim_{h->0} (e^h-1)/h = 1$$

Dengan memfaktorkan e^x, diperoleh:

$$f'(x) = e^x$$

```
>$showev('limit((E^h-1)/h,h,0))
```

```
>$factor(E^(x+h)-E^x)
```

```
>$showev('limit(factor((E^(x+h)-E^x)/h),h,0))
```

### 3.7 Turunan Fungsi x^x

Diketahui:

$$f(x) = x^x$$

Untuk menghitung turunannya, diperlukan asumsi x > 0.

Hasil turunannya:

$$f'(x) = x^x(log(x)+1)$$

Asumsi dapat dihapus kembali menggunakan perintah forget.

```
>function f(x)&=x^x
```
```text
                                   x
                                  x
```

```
>$showev('limit((f(x+h)-f(x))/h,h,0))
```

```
>&assume(x>0);
```

```
>$showev('limit((f(x+h)-f(x))/h,h,o))
```

```
>&forget(x>0)
```
```text
                               [x > 0]
```

### 3.8 Turunan Fungsi Hiperbolik

Diketahui:

$$f(x) = sinh(x)$$

Turunannya adalah:

$$f'(x) = cosh(x)$$

Dengan:

$$cosh(x) = (e^x+e^{-x})/2$$

```
>function f(x)&=sinh(x)
```
```text
                               sinh(x)
```

```
>function df(x)&=limit((f(x+h)-f(x))/h,h,0)
```
```text
                            - x   2 x
                           E    (E    + 1)
                           ---------------
                                  2
```

```
>$df(x)
```

### 3.9 Menghitung Turunan dengan Perintah EMT

EMT menyediakan perintah untuk menghitung turunan secara numerik dan simbolik.

- diff(f,3) dan diffc(f,3): menghitung turunan numerik fungsi pada x = 3.
- diff(f(x),x): menghitung turunan secara simbolik.
- $showev: menampilkan proses perhitungan simbolik.

```
>function f(x)&=sin(3*x^5+7)^2
```
```text
                               2    5
                            sin (3 x  + 7)
```

```
>diff(f,3)
```
```text
1198.32948904
```

```
>diffc(f,3)
```
```text
1198.72863721
```

```
>$showev('diff(f(x),x))
```

### 3.10 Grafik Fungsi dan Turunannya

Grafik digunakan untuk membandingkan fungsi f(x) dengan turunannya f'(x).

- Kurva pertama menunjukkan fungsi f(x).
- Kurva kedua menunjukkan turunan f'(x).

```
>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):
```

![](../images/TugasAplikom5Syaluna25030630012-117.png)

## BAB 4 INTEGRAL

### 4.1 Pengertian Integral

Integral merupakan operasi kebalikan dari turunan. Terdapat dua jenis integral:

1. Integral tak tentu, yaitu integral tanpa batas.

2. Integral tentu, yaitu integral dengan batas bawah dan batas atas.

EMT menggunakan Maxima untuk menghitung integral tak tentu secara simbolik. Integral tentu dapat dihitung secara numerik.

### 4.2 Teorema Dasar Kalkulus

Jika F'(x) = f(x), maka:

$$\int_a^b f(x) dx = F(b) - F(a)$$

Keterangan:

- a = batas bawah integral.
- b = batas atas integral.
- F(x) = antiturunan dari f(x).

Teorema ini digunakan untuk menghitung integral tentu melalui antiturunannya.

### 4.3 Integral Tak Tentu

Integral tak tentu menghasilkan fuungsi antiturunan. Bentuk umum:

$$\int f(x)\,dx=F(x)+C$$

contoh:

1.

$$\int x^n\,dx=\frac{x^{n+1}}{n+1},\quad n\neq -1$$

2.

$$\int \frac{1}{1+x}\,dx= \ln|1+x|+C$$

3.

$$\int \frac{1}{1+x^2}\,dx= \arctan x+C$$

4.

$$\int \frac{1}{\sqrt{1-x^2}}\,dx= \arcsin x+C$$

```
>$showev('integrate(x^n,x))
```
```text
Answering "Is n equal to -1?" with "no"
```

```
>$showev('integrate(1/(1+x),x))
```

```
>$showev('integrate(1/(1+x^2),x))
```

```
>$showev('integrate(1/sqrt(1-x^2),x))
```

### 4.4 Integral Tentu

Integral tentu memiliki batas bawah dan batas atas. Bentuk umum:

$$\int_a^b f(x)\,dx= F(b)-F(a)$$

contoh:

1.

$$\int_0^\pi \sin x\,dx=2$$

2.

$$\int_a^b x^n\,dx= \frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$

```
>$showev('integrate(sin(x),x,0,pi))
```

```
>$showev('integrate(sin(x),x,a,b))
```

```
>$showev('integrate(x^n,x,a,b))
```
```text
Answering "Is n positive, negative or zero?" with "positive"
```

### 4.5 Integral Fungsi yang Tidak Memiliki Antiturunan

Tidak semua fungsi memiliki antiturunan dalam bentuk fugsi elementer.

Contoh:

1.

$$f(x)=e^{-x^2}$$

Integral tak tentunya masih memuat fungsi khusus, yaitu erf(x).

2.

$$\int e^{-x^2}\,dx= \frac{\sqrt{\pi}}{2}\operatorname{erf}(x)$$

untuk menghitung integral tetu pada batas berhingga, dapat igunakan metode numerik.

```
>function map f(x)&=E^(-x^2)
```
```text
                                    2
                                 - x
                                E
```

```
>$showev('integrate(f(x),x))
```

### 4.6 Menghampiri Integral dengan Jumlah Luas Persegi Panjang

Integral tentu dapat dihampiri menggunakan jumlah luas persegi panjang di bawah kurva. Misalkan lebar setiap subinterval adalah:

atex: \Delta x

Maka luas setiap persegi panjang:

$$L_i = \Delta x\,f(x_i)$$

Jumlah luas persegi panjang:

$$I \approx \Delta x \sum_{i=1}^{n} f(x_i)$$

Semakin kecil nilai \Delta x, semakin baik hampiran integralnya.

```
>function map f(x)&=E^(-x^2)
```
```text
                                    2
                                 - x
                                E
```

```
>x=0:0.1:pi-0.1;
```

```
>plot2d(x,f(x+0.1),>bar);
```

```
>plot2d("f(x)",0,pi,>add):
```

![](../images/TugasAplikom5Syaluna25030630012-140.png)

```
>t &= makelist(a,a,0,pi-0.1,0.1);
```

```
>fx &= makelist(f(t[i]+0.1),i,1,length(t));
```

```
>0.1*sum(f(x+0.1))
```
```text
0.836219610253
```

### 4.7 Integral dengan Batas tak Hingga

Beberapa integral yang sulit dihitung pada batas berhingga dapat memiliki hasil eksak pada batas tak hingga.

contoh:

$$\int_0^\infty e^{-x^2}\,dx=\frac{\sqrt{\pi}}{2}$$

```
>$showev('integrate(f(x),x,0,inf))
```

### 4.8 Contoh Integral Numerik Lain

Fungsi yang tidak memiliki antiturnunan elementer dapat dihitung menggunakan metode numerik.

Contoh:

lates: \int_0^1 x^x\,dx

Nilai integral dihampiri dengan menjumlahkan luas persegi panjang di bawah kurva.

```
>function f(x)&=x^x
```
```text
                                   x
                                  x
```

```
>$showev('integarte(f(x),x,0,1))
```

```
>x=0:0.1:1-0.01;
```

```
>plot2d(x,f(x+0.01),>bar);
```

```
>plot2d("f(x)",0,1,>add):
```

![](../images/TugasAplikom5Syaluna25030630012-144.png)

```
>function f(x) &=x^x
```
```text
                                   x
                                  x
```

```
>x=0:0.01:1-0.01;
```

```
>0.01*sum(f(x+0.01))
```
```text
0.783493587903
```

### 4.9 Aplikasi Integral Tentu: Luas Daerah antara Dua Kurva

Integral tentu dapat digunakan untuk menghitung luas daerah yang dibatasi oleh dua kurva. Jika kurva atas adalah f(x) dan kurva bawah adalah g(x), maka:

lates: L=\inf_a^b [f(x)-g(x)]\,dx

dengan a dan b merupakan absis titik potong kedua kurva.

Contoh:

$$f(x)=x^3-x$$

$$g(x)=-x^2$$

Titik potong kedua kurva:

$$x=0 \quad \text{dan} \quad x=\frac{\sqrt{5}-1}{2}$$

Luas daerah:

$$L=\int_0^{\frac{\sqrt{5}-1}{2}} [(-x^2)-(x^3-x)]\,dx$$

$$L=\frac{13-5\sqrt{5}}{24}$$

```
>plot2d("x^3-x",-0.1,1.1);
```

```
>plot2d("-x^2",>add):
```

![](../images/TugasAplikom5Syaluna25030630012-150.png)

```
>a=solve("x^3-x+x^2",0);
```

```
>b=solve("x^3-x+x^2",1);
```

```
>integrate("(-x^2)-(x^3-x)",a,b)
```
```text
0.0758191713542
```

```
>a &= solve((-x^2)-(x^3-x),x);
```

```
>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2))
```

```
>$float(%)
```

### 4.10 Panjang Kurva Parametrik

Kurva parametrik dinyatakan dalam bentuk:

$$x=f(t), \quad y=g(t)$$

Elemen panjang kurva:

$$ds=\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}\,dt$$

Panjang kurva pada interval a sampai b:

$$L=\int_a^b \sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}\,dt$$

Contoh kurva:

$$x=r(t)\cos t$$

$$y=r(t)\sin t$$

dengan:

$$r(t)=1+\frac{\sin(3t)}{2}, \quad 0\leq t\leq 2\pi$$

```
>function r(t)&=1+sin(3*t)/2
```
```text
        [1, 1.014997750101248, 1.029982003239722, 1.044939274599006,
1.05985610364446, 1.0747190662368, 1.089514786712912,
1.10422994992305, 1.118851313213567, 1.133365718344415,
1.14776010333067, 1.162021514197434, 1.176137116637545,
1.190094207561581, 1.203880226529785, 1.217482767055615,
1.230889587770742, 1.244088623441454, 1.257067995826556,
1.269816024366985, 1.282321236697518, 1.294572378971135,
1.306558425986717, 1.318268591110984, 1.329692335985737,
1.340819380011667, 1.351639709600205, 1.362143587185071,
1.37232155998543, 1.382164468512753, 1.391663454813742,
1.400809970441889, 1.409595784150499, 1.41801298930026,
1.426054010974682, 1.433711612797009, 1.440978903442474,
1.447849342840024, 1.454316748057942, 1.460375298868068,
1.466019542983613, 1.471244400965849, 1.476045170795258,
1.480417532103036, 1.484357550059133, 1.48786167891333,
1.49092676518618, 1.493550050506925, 1.495729174095843,
1.49746217488879, 1.498747493302027, 1.499583972635738,
1.499970860114983, 1.499907807567145, 1.499394871735262,
1.498432514226959, 1.497021601099038, 1.495163402078079,
1.492859589417777, 1.490112236394023, 1.486923815439098,
1.483297195916649, 1.479235641539457, 1.474742807432315,
1.469822736842662, 1.464479857501934, 1.458718977640905,
1.4525452816626, 1.44596432547669, 1.438982031499539,
1.431604683324436, 1.423838920066784, 1.415691730389341,
1.407170446212898, 1.398282736118043, 1.38903659844396,
1.379440354090461, 1.369502639029735, 1.359232396534563,
1.348638869129968, 1.337731590275575, 1.326520375786132,
1.315015314997945, 1.303226761689157, 1.29116532476204,
1.278841858695708, 1.26626745377781, 1.253453426124026,
1.240411307494323, 1.227152834915152, 1.213689940116914,
1.200034738796209, 1.186199519712527, 1.172196733629194,
1.158038982108526, 1.143739006171271, 1.129309674830555,
1.114763973510631, 1.100114992360884, 1.085375914475572]
```

```
>function fx(t)&= r(t)*cos(t)
```
```text
        [1, 1.014947000636657, 1.029776013705529, 1.044469087191079,
1.059008331806833, 1.073375947255439, 1.087554248364218,
1.101525691055367, 1.11527289811021, 1.128778684687222,
1.142026083553954, 1.154998369993414, 1.16767908634602,
1.180052066148761, 1.192101457833886, 1.203811747950136,
1.215167783870255, 1.226154795949382, 1.236758419099762,
1.246964713748154, 1.256760186143285, 1.266131807981756,
1.275067035321848, 1.283553826755846, 1.29158066081265,
1.29913655256367, 1.306211069406282, 1.312794346000405,
1.318877098335118, 1.324450636903608, 1.329506878966172,
1.334038359882425, 1.338038243495345, 1.341500331551311,
1.344419072141793, 1.346789567153917, 1.348607578718725,
1.349869534647481, 1.350572532848044, 1.350714344714907,
1.350293417488142, 1.349308875578123, 1.347760520854542,
1.345648831899879, 1.342974962229111, 1.339740737479097,
1.335948651572729, 1.331601861864506, 1.326704183275865,
1.321260081430156, 1.315274664798767, 1.308753675871437,
1.301703481365363, 1.294131061489226, 1.286043998279732,
1.277450463029762, 1.268359202828647, 1.25877952623647,
1.248721288115691, 1.238194873644713, 1.227211181539273,
1.215781606508839, 1.203918020976346, 1.191632756090801,
1.17893858206338, 1.165848687858719, 1.152376660274093,
1.138536462440146, 1.124342411777761, 1.10980915744646,
1.094951657320579, 1.079785154530145, 1.064325153604093,
1.04858739625406, 1.032587836837555, 1.0163426175398,
0.999868043313951, 0.9831805566197906, 0.9662967120012925,
0.9492331505436565, 0.932006574250646, 0.9146337203831,
0.897131335799599, 0.8795161513401855, 0.8618048562939812,
0.8440140729913906, 0.8261603315613344, 0.8082600448937051,
0.7903294838468643, 0.7723847527396025, 0.754441765166499,
0.7365162201750889, 0.7186235788426429, 0.7007790412897039,
0.6829975241668103, 0.6652936386500562, 0.6476816689803099,
0.6301755515800127, 0.6127888547805567, 0.595534759192214]
```

```
>function fy(t)&= r(t)*sin(t)
```
```text
        [0, 0.01014980833556662, 0.02059826678292271,
0.03134347622283015, 0.04238293991838228, 0.05371356612987439,
0.06533167172990376, 0.07723298681299934, 0.08941266029246918,
0.1018652664755576, 0.1145848126064173, 0.1275647473648353,
0.1407979703071057, 0.1542768422339107, 0.1679931964685752,
0.1819383510275811, 0.1961031216637831, 0.2104778357613507,
0.2250523470600841, 0.2398160511854019, 0.2547579019589912,
0.2698664284638497, 0.2851297528362152, 0.3005356087557041,
0.3160713606038417, 0.3317240232600813, 0.3474802825033731,
0.3633265159863522, 0.3792488147482899, 0.3952330052320643,
0.411264671769591, 0.4273291794993832, 0.4434116976792021,
0.4594972233561165, 0.4755706053556919, 0.4916165685515136,
0.5076197383757777, 0.5235646655312819, 0.5394358508648145,
0.5552177703616642, 0.5708949002207642, 0.5864517419698421,
0.6018728475798654, 0.6171428445380648, 0.6322464608388652,
0.6471685498521687, 0.6618941150286309, 0.6764083344018014,
0.6906965848473219, 0.704744466059751, 0.7185378242080237,
0.7320627752310482, 0.7453057277355214, 0.7582534054586558,
0.7708928692592016, 0.7832115386008901, 0.7951972124932317,
0.8068380898554457, 0.8181227892702304, 0.8290403680950348,
0.8395803408995157, 0.8497326971989371, 0.8594879184543822,
0.8688369943118147, 0.877771438053233, 0.8862833012344233,
0.894365187485098, 0.9020102654485477, 0.9092122808393135,
0.91596556759876, 0.9222650581299157, 0.9281062925943645,
0.9334854272555032, 0.9383992418539865, 0.9428451460027243,
0.9468211845903713, 0.9503260421838114, 0.9533590464217597,
0.9559201703932094, 0.9580100339960551, 0.9596299042728891,
0.9607816947225576, 0.9614679635877484, 0.9616919111204768,
0.9614573758289937, 0.9607688297112769, 0.9596313724818526,
0.9580507248003547, 0.9560332205117796, 0.9535857979100135,
0.950715990037748, 0.9474319140374602, 0.9437422595696462,
0.9396562763159917, 0.9351837605866338, 0.9303350410521015,
0.9251209636219332, 0.9195528754933222, 0.9136426083945087,
0.9074024610488752]
```

```
>function ds(fx,fy)&&= sqrt(diff(fx,x)^2+diff(fy,x)^2)
```
```text
                           2              2
                  sqrt(diff (fy, x) + diff (fx, x))
```

```
>sol &= ds(x*cos(x),x*sin(x))
```
```text
                                  2                      2
          sqrt((cos(x) - x sin(x))  + (sin(x) + x cos(x)) )
```

```
>&sol|trigreduce|expand;
```

```
>$integrate(%,x,0,2*pi)
```

```
>%()
```
```text
21.2562941482
```

### 4.11 Panjang Spiral Logaritmik

Spiral logaritmik dinyatakan dalam bentuk:

$$x=e^{at}\cos t$$

$$y=e^{at}\sin t$$

Elemen panjang kurva:

$$ds=\sqrt{a^2+1}\,e^{at}\,dt$$

Panjang kurva:

$$L=\int_0^{2\pi}\sqrt{a^2+1}\,e^{at}\,dt$$

$$L=\frac{\sqrt{a^2+1}}{a}(e^{2\pi a}-1)$$

untuk a=0.01, panjang kurva dihitung secara numerik.

```
>&kill(ds,x,fx,fy,df,S,a)
```
```text
                                 done
```

```
>function ds(fx,fy)&&= sqrt(diff(fx,x)^2+diff(fy,x)^2)
```
```text
                           2              2
                  sqrt(diff (fy, x) + diff (fx, x))
```

```
>sol &= ds(exp(a*x)*cos(x),exp(a*x)*sin(x));
```

```
>$sol
```

```
>S &= integrate(sol,x,0,2*pi);
```

```
>$S
```

```
>S(a=0.01)
```
```text
6.48510156026
```

### 4.12 Panjang Kurva dalam Koordinat Kartesius

Jika kurva dinyatakan sebagai y=f(x), elemen panjang kurva adalah:

$$ds=\sqrt{1+[f'(x)]^2}\,dx$$

Panjang kurva pada interval a sampai b:

$$L=\int_a^b \sqrt{1+[f'(x)]^2}\,dx$$

Contoh:

$$y=x^2, \quad -1\leq x\leq 1$$

Panjang kurva:

$$L=\int_{-1}^{1}\sqrt{1+4x^2}\,dx$$

$$L=\frac{\operatorname{asinh}(2)+2\sqrt{5}}{2}$$

$$L\approx 2.9578857151$$

```
>plot2d("x^2",xmin=-1,xmax=1):
```

![](../images/TugasAplikom5Syaluna25030630012-173.png)

```
>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))
```

```
>$float(%)
```

Panjang kurva juga dapat dihampiri dengan menjumlahkan panjang ruas garis yang menghubungkan titik-titik pada kurva.

```
>x=-1:0.2:1;
```

```
>y=x^2;
```

```
>i=1:cols(x)-1;
```

```
>sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))
```
```text
2.95191957027
```

### 4.13 Fungsi untuk Menghitung Panjang Kurva

EMT dapat digunakan untuk membuat fungsi panjang kurva yang menghitung panjang kurva parametrik. Bentuk umum:

$$x=f(t), \quad y=g(t)$$

Rumus panjang kurva:

$$L=\int_a^b\sqrt{[f'(t)]^2+[g'(t)]^2}\,dt$$

Fungsi ini menggunakan perintah romberg untuk menghitung integral secara numerik.

```
>function panjangkurva(fx,fy,a,b)...
ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
return romberg(ds,a,b);
endfunction
```

Contoh penggunaan pada parabola:

$$x=t,\quad y=t^2,\quad -11\leq t\leq 1$$

```
>panjangkurva("x","x^2",-1,1)
```
```text
2.95788571509
```

Contoh penggunaan pada spiral Archimedes:

$$x=t\cos t$$

$$y=t\sin t$$

$$0\leq t\leq 2\pi$$

```
>plot2d("x*cos(x)","x*sin(x)",xmin=0,xmax=2*pi,square=1):
```

![](../images/TugasAplikom5Syaluna25030630012-182.png)

```
>function panjangkurva(fx,fy,a,b)...

ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
return romberg(ds,a,b);
endfunction
```

```
>panjangkurva("x*cos(x)","x*sin(x)",0,2*pi)
```
```text
21.2562941482
```

### 4.14 Sikloid

Sikloid merupakan lintasan suatu titik pada lingkaran yang berputar di atas permukaan datar. Misalkan jari-jari lingkaran adalah r.Posisi titik pusat lingkaran:

$$(rt,r)$$

Persamaan parametrik sikloid:

$$x=r(t-\sin t)$$

$$y=r(1-\cos t)$$

Elemen panjang kurva:

$$ds=\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}\,dt$$

Untuk r=1, panjang sikloid dalam satu putaran penuh adalah:

$$L=\int_0^{2\pi}\sqrt{2-2\cos t}\,dt$$

$$L=8$$

```
>x &=r*(t-sin(t))
```
```text
                            r (t - sin(t))
```

```
>y &=r*(1-cos(t))
```
```text
                            r (1 - cos(t))
```

```
>
```

Menggambar sikloid untuk r=1

```
>&kill(x,y,r,ex,ey)
```
```text
                                 done
```

```
>ex &= x-sin(x);
```

```
>ey &= 1-cos(x);
```

```
>aspect(1);
```

```
>plot2d(ex,ey,xmin=0,xmax=4*pi,square=1):
```

![](../images/TugasAplikom5Syaluna25030630012-189.png)

Menghitung panjang sikloid satu putaran penuh

```
>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2));
```

```
>$ds=trigsimp(ds)
```

```
>ds &=trigsimp(ds);
```

```
>$ds
```

```
>$showev('integrate(ds,x,0,2*pi))
```

```
>integrate(mxm("ds"),0,2*pi)
```
```text
8
```

## BAB 5 BARISAN DAN DERET

### 5.1 Barisan

Barisan adalah susunan bilangan yang memiliki pola atau aturan tertentu.

Barisan dapat dibuat di EMT dengan beberapa cara:

1. Menggunakan titik dua (:).

2. Menggunakan perintah sequence.

3. Menggunakan perintah iterate atau niterate.

4. Menggunakan fungsi Maxima create_list atau makelist.

5. Menggunakan fungsi biasa.

6. Menggunakan fungsi rekursif.

Perintah EMT terkait barisan:

- sum: menghitung jumlah semua elemen barisan.
- cumsum: menghitung jumlah kumulatif.
- differences: menghitung selisih antar elemen berurutan.

```
>1:10
```
```text
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

```
>1:2:30
```
```text
[1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]
```

### 5.2 Iterasi dan Barisan

Iterasi adalah proses perhitungan berulang dengan menggunakan hasil sebelumnya. EMT menyediakan fungsi iterate("g(x)",x0,n) untuk melakukan iterasi.

$$x_{k+1}=g(x_k)$$

Keterangan:

- x_0 adalah nilai awal.
- g(x) adalah fungsi iterasi.
- k adalah indeks iterasi.

Contoh penerapan:

Pertumbuhan nilai awal 1000 dengan laju pertambahan 5% selama 10 periode.

```
>q=1.05;
```

```
>iterate("x*q",1000,n=10)'
```
```text
         1000
         1050
       1102.5
      1157.63
      1215.51
      1276.28
       1340.1
       1407.1
      1477.46
      1551.33
      1628.89
```

Contoh Saldo tabungan

Saldo tabungan berubah karena bunga dan biaya administrasi.

Dengan bunga 0,5% per bulan, pajak bunga 20%, dan biaya administrasi 10 per bulan, fungsi saldo didefinisikan sebagai:

$$S_{n+1}=(1+0.8r)S_n-a$$

Keterangan:

- r adalah suku bunga.
- a adalah biaya administrasi.
- S_n adalah saldo periode ke-n.

```
>r=0.005;
```

```
>plot2d(iterate("(1+0.8*r)*x-10",1000,n=130)):
```

![](../images/TugasAplikom5Syaluna25030630012-196.png)

Menghitung saldo minimum agar tabungan tidak berkurang. Saldo minimum diperoleh dari kondisi saldo tetap, yaitu bunga setelah pajak sama dengan biaya administrasi.

$$0.8rA-a=0$$

$$A=\frac{a}{0.8r}$$

```
>$subst([r=0.005,a=10],solve(0.8*r*A-a,A))
```

Mendefinisikan fungsi saldo dan melakukan iterasi. Fungsi saldo digunakan untuk mneghitung perubahan saldo setiap periode.

```
>function saldo(x,r,a):=round((1+0.8*r)*x-a,2);
```

```
>iterate({{"saldo",0.005,10}},1000,n=6)
```
```text
[1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]
```

```
>iterate({{"saldo",0.005,10}},2000,n=6)
```
```text
[2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]
```

```
>iterate({{"saldo",0.005,10}},2500,n=6)
```
```text
[2500,  2500,  2500,  2500,  2500,  2500,  2500]
```

```
>iterate({{"saldo",0.005,10}},3000,n=6)
```
```text
[3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]
```

Barisan Fibonacci

Barisan Fibonacci merupakan barisan yang setiap sukunya diperoleh dari jumlah dua suku sebelumnya.

$$x_n=x_{n-1}+x_{n-2}$$

Dengan nilai awal:

$$x_1=1,\quad x_2=1$$

```
>sequence("x[n-1]+x[n-2]",[1,1],15)
```
```text
[1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]
```

Barisan Fibonacci dan Pecahan Emas

Akar pangkat ke-n dari suku ke-n barisan Fibonacci akan konvergen ke pecahan emas.

$$\lim_{n\to\infty}\sqrt[n]{x_n}=\frac{1+\sqrt{5}}{2}$$

Nilai pecahan emas:

$$\frac{1+\sqrt{5}}{2}\approx 1.6180339887$$

```
>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)
```

```
>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):
```

![](../images/TugasAplikom5Syaluna25030630012-205.png)

### 5.3 Barisan Rekursif

Rekursi adalah pembentukan suku suatu barisan berdasarkan suku-suku sebelumnya. Barisan juga dapat dibentuk menggunakan rumus yang bergantung pada seluruh elemen sebelumnya.

Contoh:

Suku ke-n merupakan jumlah seluruh suku sebelumnya, dimulai dari suku pertama yang bernilai 1.

```
>sequence("sum(x)",1,10)
```
```text
[1,  1,  2,  4,  8,  16,  32,  64,  128,  256]
```

Barisan menggunakan Matriks

Barisan dapat dibentuk menggunakan perkalian matriks.

$$x_n=A\cdot x_{n-1}$$

A merupakan matriks berukuran 2 × 2, sedangkan x_n merupakan vektor kolom.

```
>A=[1,1;1,2];
```

```
>function suku(x,n):=A.x[,n-1]
```

```
>sequence("suku",[1;1],6)
```
```text
Real 2 x 6 matrix
            1             2             5            13     ...
            1             3             8            21     ...
```

Barisan menggunakan Perpangkatan Matriks

Barisan yang sama dapat dihasilkan menggunakan fungsi matrixpower().

$$x_n=A^{n-1}x_1$$

Cara ini lebih cepat karena menggunakan perkalian matriks sebanyak logaritma basis 2 dari n.

```
>sequence("matrixpower(A,n).[1;1]",1,6)
```
```text
Real 2 x 6 matrix
            1             5            13            34     ...
            1             8            21            55     ...
```

### 5.4 Spiral Theodorus

Spiral Theodorus merupakan spiral yang dibentuk dari rangkaian segitiga siku-siku. Spiral dapat digambar secara rekursif menggunakan barisan bilangan kompleks.

Rumus rekursif:

$$x_n=\left(1+\frac{i}{\sqrt{n-1}}\right)x_{n-1}$$

Dengan nilai awal:

$$x_1=1$$

```
>function g(n):=1+I/sqrt(n)
```

```
>x=sequence("g(n-1)*x[n-1]",1,17);
```

```
>plot2d(x,r=3.5);
```

```
>textbox(latex("spiral\ Theodorus"),0.4):
```

![](../images/TugasAplikom5Syaluna25030630012-210.png)

Spiral Theodorus juga dapat didefinisikan menggunakan fungsi rekursif tanpa indeks dan bilangan kompleks. Pada cara ini digunakan vektor kolom pada bidang.

```
>function gstep(v)...
w=[-v[2];v[1]];
return v+w/norm(w);
endfunction
```

```
>x=iterate("gstep",[1;0],16);
```

```
>plot2d(x[1],x[2],r=3.5,>points):
```

![](../images/TugasAplikom5Syaluna25030630012-211.png)

### 5.5 Kekonvergenan

Iterasi dapat dilakukan sampai mencapai suatu nilai konvergen.

ika iterasi tidak konvergen setelah waktu yang lama, proses dapat dihentikan dengan menekan tombol ESC.

Contoh iterasi:

$$x_{n+1}=\cos(x_n)$$

Iterasi tersebut konvergen ke penyelesaian persamaan:

$$x=\cos(x)$$

```
>iterate("cos(x)",1)
```
```text
0.739085133216
```

Iterasi menggunakan Interval

Iterasi juga dapat dilakukan pada interval. Hasilnya berupa barisan interval yang memuat akar persamaan.

```
>hasil:= iterate("cos(x)",~1,2~)
```
```text
~0.739085133211,0.7390851332133~
```

```
>h=expand(hasil,100)
```
```text
~0.73908513309,0.73908513333~
```

```
>cos(h)<<h
```
```text
1
```

Contoh Kekonvergenan ke Akar Kuadrat 2

Didefinisikan fungsi:

$$f(x)=\frac{1}{2}\left(x+\frac{2}{x}\right)$$

Iterasi menggunakan fungsi tersebut akan konvergen ke akar kuadrat 2.

$$\lim_{n\to\infty}x_n=\sqrt{2}$$

```
>function f(x):=(x+2/x)/2
```

```
>iterate("f",2)
```
```text
1.41421356237
```

```
>sqrt(2)
```
```text
1.41421356237
```

```
>iterate("f",2,5)
```
```text
[2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]
```

Iterasi pada Interval

Iterasi juga dapat dilakukan pada interval, tetapi hasilnya dapat terlalu longgar sehingga interval tidak semakin mengecil. Untuk meningkatkan perhitungan pada ekspresi dapat digunakan fungsi ieval().

```
>niterate("f",~1,2~,5)
```
```text
[ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]
```

```
>function s(x):=ieval("(x+2/x)/2",x,10)
```

```
>iterate("s",~1,2~)
```
```text
~1.41421356236,1.41421356239~
```

Iterasi pada Vektor

Fungsi iterate() juga dapat digunakan pada vektor. Contoh berikut menghitung rata-rata aritmetika dan rata-rata geometri.

$$a_{n+1}=\frac{a_n+b_n}{2}$$

$$b_{n+1}=\sqrt{a_nb_n}$$

Hasil iterasi akan konvergen ke rata-rata aritmetika dan geometri dari nilai awal.

```
>function g(x):=[(x[1]+x[2])/2;sqrt(x[1]*x[2])]
```

```
>iterate("g",[1;5])
```
```text
      2.60401
      2.60401
```

```
>iterate("g",[1;5],4)
```
```text
            1             3       2.61803       2.60403       2.60401
            5       2.23607       2.59002       2.60399       2.60401
```

```
>iterate("g",[~1~;~5~],4)
```
```text
Interval 2 x 5 matrix
~0.999999999999999778,1.00000000000000022~     ...
~4.99999999999999911,5.00000000000000089~     ...
```

Percepatan Steffenson

Iterasi tertentu dapat mengalami kekonvergenan yang sangat lambat.

Percepatan Steffenson digunakan untuk mempercepat proses kekonvergenan.

```
>iterate("sqrt(x)",2,10)
```
```text
[2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
1.00543,  1.00271,  1.00135,  1.00068]
```

```
>steffenson("sqrt(x)",2,10)
```
```text
[1.04888,  1.00028,  1,  1]
```

### 5.6 Iterasi Menggunakan Loop yang Ditulis Langsung

Iterasi dapat dilakukan secara langsung menggunakan perulangan.

Perintah yang digunakan:

- repeat: mengulang perhitungan sampai kondisi tertentu terpenuhi.
- for: mengulang perhitungan berdasarkan indeks.

Hasil iterasi dapat disimpan dalam sebuah vektor atau matriks.

```
>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,
```
```text
1.41421356237
```

Contoh Penyimpanan Hasil Iterasi

Penggabungan matriks menggunakan tanda | dapat digunakan untuk menyimpan seluruh hasil iterasi.

```
>v=[1]; for i=2 to 8; v=v|(v[i-1]*i); end; v,
```
```text
[1,  2,  6,  24,  120,  720,  5040,  40320]
```

### 5.7 Iterasi di Dalam Fungsi

Fungsi atau program dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Contoh berikut merupakan fungsi untuk menghitung banyaknya iterasi sampai konvergen. Hasil fungsi:

- Banyak iterasi sampai konvergen.
- Nilai awal dapat berupa vektor.

```
>function map hiter(f$,x0)
```

```
>hiter("(x+2/x)/2",2)
```
```text
5
```

Contoh Banyak Iterasi

Banyak iterasi dapat dihitung untuk beberapa nilai awal sekaligus. Hasilnya dapat digambarkan untuk melihat hubungan nilai awal dengan banyaknya iterasi.

```
>x=1.5:0.1:10;
```

```
>hasil=hiter("(x+2/x)/2",x);
```

```
>plot2d(x,hasil):
```

![](../images/TugasAplikom5Syaluna25030630012-218.png)

```
>hasil[1:10]
```
```text
[4,  5,  5,  5,  5,  5,  6,  6,  6,  6]
```

```
>x[nonzeros(differences(hasil))]
```
```text
[1.5,  2,  3.4,  6.6]
```

Metode Newton pada Polinomial Kompleks

Metode Newton digunakan untuk mencari akar persamaan melalui proses iterasi. Contoh polinomial:

$$p(x)=x^3-1$$

Rumus iterasi Newton:

$$x_{n+1}=x_n-\frac{p(x_n)}{p'(x_n)}$$

```
>p&=x^3-1;
```

```
>newton &= x-p/diff(p,x);
```

```
>$newton
```

Fungsi iterasi Newton

Fungsi iterasi digunakan untuk menjalankan proses Newton sebanyak 10 kali.

```
>function iterasi(f$,x,n=10)...
loop 1 to n;
x=f$(x);
end;
return x;
endfunction
```

```
>r=1.5;
```

```
>x=linspace(-r,r,501);
```

```
>Z=x+I*x';
```

```
>W=iterasi(newton,Z);
```

```
>z=&solve(p)()
```
```text
[ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]
```

```
>C=rgb(max(abs(W-z[1]),1),max(abs(W-[2]),1),max(abs(W-z[3]),1));
```

```
>plot2d(none,-r,r,-r,r);
```

```
>plotrgb(C):
```

![](../images/TugasAplikom5Syaluna25030630012-222.png)

### 5.8 Iterasi Simbolik

Untuk menghasilkan barisan ekspresi simbolik dengan Maxima dapat digunakan fungsi makelist(). Hasil barisan simbolik dapat diubah menjadi vektor string menggunakan fungsi mxm2str(). Vektor string tersebut dapat digambar menggunakan plot2d().

```
>deret &= makelist(taylor(exp(x),x,0,k),k,1,3);
```

```
>$deret
```

```
>plot2d("exp(x)",0,3);
```

```
>plot2d(mxm2str("deret"),>add,color=4:6):
```

![](../images/TugasAplikom5Syaluna25030630012-224.png)

Mengakses Elemen Barisan Simbolik

Elemen tertentu dari barisan simbolik dapat diakses menggunakan indeks.

```
>$deret[3]
```

```
>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):
```

![](../images/TugasAplikom5Syaluna25030630012-226.png)

Jumlah Fungsi Sinus

Maxima dapat digunakan untuk menghitung jumlah beberapa fungsi sinus.

Contoh:

$$y=\sum_{k=1}^{5}\frac{\sin(kx)}{k}$$

Bentuk deret fungsi sinus lainnya:

$$y=\sin(x)+\frac{\sin(3x)}{3}+\frac{\sin(5x)}{5}+\cdots$$

```
>$sum(sin(k*x)/k,k,1,5)
```

```
>plot2d(&sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi):
```

![](../images/TugasAplikom5Syaluna25030630012-230.png)

Menggambar Jumlah Fungsi Sinus

Contoh berikut menggambarkan jumlah fungsi sinus sampai 100 suku pada interval:

$$0\leq x\leq 2\pi$$

```
>x=linspace(0,2pi,1000);
```

```
>k=1:100;
```

```
>y=sum(sin(k*x')/k)';
```

```
>plot2d(x,y):
```

![](../images/TugasAplikom5Syaluna25030630012-232.png)

### 5.9 Tabel Fungsi

Perintah mxmtable() digunakan untuk menghasilkan barisan dari ekspresi Maxima. Perintah ini berguna untuk:

1. Menampilkan barisan dalam bentuk tabel.

2. Menggambar barisan.

3. Menghasilkan barisan sebagai vektor kolom.

Contoh pada bagian ini adalah barisan turunan ke-n dari fungsi x^x di x=1.

```
>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);
```
```text
        1
        2
        3
        8
       10
       54
      -42
      944
```

![](../images/TugasAplikom5Syaluna25030630012-233.png)

### 5.10 Jumlah Deret

EMT dan Maxima dapat digunakan untuk menghitung jumlah deret berhingga maupun tak hingga. Perhitungan dapat dilakukan secara numerik maupun simbolik. Contoh jumlah deret bilangan asli:

$$\sum_{k=1}^{n}k=\frac{n(n+1)}{2}$$

```
>$'sum(k,k,1,n)=factor(ev(sum(k,k,1,n),simpsum=true))
```

Deret Geometri Tak Hingga

Deret geometri tak hingga memiliki bentuk:

$$\sum_{k=0}^{\infty}ax^k$$

Dengan syarat:

$$|x|<1$$

Jumlah deret geometri tak hingga adalah:

$$\sum_{k=0}^{\infty}ax^k=\frac{a}{1-x}$$

```
>$assume(abs(x)<1);
```

```
>$'sum(a*x^k,k,0,inf)=ev(sum(a*x^k,k,0,inf),simpsum=true)
```

Contoh Jumlah Deret dengan Fungsi

Didefinisikan fungsi:

$$d(n)=\sum_{k=2}^{n}\frac{1}{k^2-k}$$

Nilai jumlah deret dapat dihitung untuk n tertentu.

```
>function d(n) &= sum(1/(k^2-k),k,2,n);
```

```
>$'d(n)=d(n)
```

```
>$d(10)=ev(d(10),simpsum=true)
```

```
>$d(100)=ev(d(100),simpsum=true)
```

### 5.11 Deret Taylor

Deret Taylor digunakan untuk menyatakan suatu fungsi dalam bentuk deret berdasarkan turunan-turunannya di sekitar titik tertentu. Rumus deret Taylor:

$$f(x)=\sum_{k=0}^{\infty}\frac{(x-a)^k f^{(k)}(a)}{k!}$$

Keterangan:

- a adalah titik pusat pengembangan.
- f^(k)(a) adalah turunan ke-k fungsi pada x=a.
- k! adalah faktorial dari k.

Contoh:

Deret Taylor fungsi e^x di sekitar x=0.

```
>$'e^x=taylor(exp(x),x,0,10)
```

Deret Taylor fungsi logartime natural di sekitar x=1.

$$\ln(x)=\sum_{k=1}^{\infty}(-1)^{k+1}\frac{(x-1)^k}{k}$$

```
>$'log(x)=taylor(log(x),x,1,10)
```

```
>
```
