# MENGGAMBAR KURVA DAN GRAFIK

# DUA DIMENSI (2D)

# DENGAN EULER MATH TOOLBOX (EMT)

Nama: Syaluna Alga Saputri  
NIM: 25030630012  
Program Studi: Matematika  
Kelas: E  
Mata Kuliah: Aplikasi Komputer  
Pekan: 5-6

## BAB I. GRAFIK FUNGSI SATU VARIABEL

Pada bab ini dibahas cara menggambar grafik fungsi satu variabel menggunakan EMT. Pembahasan dimulai dari penggunaan ekspresi fungsi secara langsung, kemudian fungsi yang disimpan dalam variabel, fungsi numerik, dan fungsi simbolik.

### 1.1 Grafik Fungsi Satu Variabel dalam Bentuk Ekspresi Langsung

Perintah plot2d dapat digunakan untuk menggambar grafik fungsi satu variabel pada bidang koordinat dua dimensi. Fungsi dapat dituliskan langsung sebagai ekspresi di dalam perintah plot2d.

**Contoh 1 Fungsi Kuadrat Sederhana**

Diberikan fungsi:

$$f(x)=x^2$$

Grafik akan dibuat pada interval -3 sampai 3.

```
>plot2d("x^2",-3,3):
```

![](../images/TugasAplikom3Syaluna25030630012-008.png)

Hasil:

Grafik berbentuk parabola yang terbuka ke atas dengan titik puncak di (0,0).

Penjelasan:

"x^2" merupakan ekspresi fungsi yang akan digambar. Nilai -3 dan 3 menentukan batas kiri dan kanan interval sumbu-x.

**Contoh 2 Fungsi Kuadrat**

Diberikan fungsi:

$$f(x)=x^2-4x+3$$

Grafik dibuat pada interval -1 sampai 5.

```
>plot2d("x^2-4*x+3",-1,5):
```

![](../images/TugasAplikom3Syaluna25030630012-010.png)

Hasil:

Grafik berbentuk parabola terbuka ke atas. Titik puncaknya adalah (2,-1), sedangkan grafik memotong sumbu-x di (1,0) dan (3,0).

Penjelasan:

Ekspresi fungsi dapat langsung dimasukkan ke dalam plot2d. Dibandingkan contoh sebelumnya, fungsi ini memiliki bentuk yang lebih kompleks karena mengandung suku x^2, x, dan konstanta.

**Contoh 3 Fungsi Trigonometri**

Diberikan fungsi:

$$f(x)=\sin x$$

Grafik dibuat pada interval 0 sampai 2p.

```
>plot2d("sin(x)",0,2*pi):
```

![](../images/TugasAplikom3Syaluna25030630012-012.png)

Hasil:

Grafik menunjukkan fungsi sinus pada interval 0 sampai 2p. Pada interval tersebut terlihat satu periode penuh fungsi sinus.

Penjelasan:

Fungsi trigonometri seperti sin(x) dapat langsung digunakan dalam plot2d. Konstanta pi digunakan untuk menyatakan p.

### 1.2 Grafik Fungsi Satu Variabel dengan Rumus Disimpan dalam Variabel Ekspresi

Ekspresi fungsi tidak harus langsung dituliskan di dalam plot2d. Ekspresi dapat disimpan terlebih dahulu dalam sebuah variabel dan kemudian digunakan untuk menggambar grafik.

**Contoh 1 Fungsi Kubik**

Diberikan fungsi:

$$f(x)=x^3-x$$

```
>expr:="x^3-x";
```

```
>plot2d(expr,-2,2):
```

![](../images/TugasAplikom3Syaluna25030630012-015.png)

Hasil:

Grafik menunjukkan kurva fungsi kubik pada interval -2 sampai 2.

Penjelasan:

Variabel expr digunakan untuk menyimpan ekspresi fungsi. Setelah ekspresi disimpan, variabel tersebut dapat digunakan sebagai masukan pada plot2d.

**Contoh 2 Fungsi Kuadrat**

Diberikan fungsi:

$$f(x)=x^2+2x-3$$

```
>expr:="x^2+2*x-3";
```

```
>plot2d(expr,-4,2):
```

![](../images/TugasAplikom3Syaluna25030630012-017.png)

Hasil:

Grafik berbentuk parabola yang terbuka ke atas.

Penjelasan:

Cara menyimpan ekspresi ke dalam variabel membuat perintah lebih mudah digunakan kembali, terutama ketika ekspresi yang sama akan digunakan pada beberapa perintah EMT.

### 1.3 Grafik Fungsi Satu Variabel sebagai Fungsi Numerik

Fungsi satu variabel dapat didefinisikan sebagai fungsi numerik menggunakan perintah function dengan operator :=.

Contoh

Diberikan fungsi:

$$f(x)=x^2-2x-3$$

```
>function f(x):=x^2-2*x-3;
```

```
>plot2d("f(x)",-4,4):
```

![](../images/TugasAplikom3Syaluna25030630012-020.png)

Hasil:

Grafik berbentuk parabola terbuka ke atas. Grafik memotong sumbu-x pada x=-1 dan x=3, serta mempunyai titik puncak di (1,-4).

Penjelasan:

Perintah function f(x):= digunakan untuk mendefinisikan fungsi numerik. Setelah fungsi didefinisikan, f(x) dapat digunakan dalam plot2d.

### 1.4 Grafik Fungsi Satu Variabel sebagai Fungsi Simbolik

Selain fungsi numerik, EMT juga dapat mendefinisikan fungsi secara simbolik. Fungsi simbolik didefinisikan menggunakan operator &=.

Contoh

Diberikan fungsi:

$$f(x)=x^3-x$$

```
>function f(x)&=x^3-x;
```

```
>plot2d("f(x)",-2,2):
```

![](../images/TugasAplikom3Syaluna25030630012-023.png)

Hasil:

Grafik menunjukkan kurva fungsi kubik f(x)=x^3-x pada interval -2 sampai 2.

Penjelasan:

Operator &= digunakan untuk mendefinisikan fungsi secara simbolik. Bentuk simbolik memungkinkan fungsi digunakan dalam operasi matematika simbolik sebelum hasilnya divisualisasikan.

Contoh Pengembangan Fungsi Simbolik dari Ekspresi

Ekspresi fungsi dapat terlebih dahulu disimpan sebagai ekspresi simbolik, kemudian digunakan untuk mendefinisikan fungsi.

```
>expr &=x^3-x;
```

```
>function f(x)&=expr;
```

```
>plot2d(&x^3-x,r=2):
```

![](../images/TugasAplikom3Syaluna25030630012-024.png)

Hasil:

Grafik menunjukkan fungsi kubik x^3-x pada daerah sekitar x=-2 sampai x=2.

Penjelasan:

Pada contoh ini ekspresi disimpan terlebih dahulu secara simbolik. Fungsi f(x) kemudian didefinisikan berdasarkan ekspresi tersebut. Bentuk ini menunjukkan bahwa EMT dapat menghubungkan perhitungan simbolik dengan visualisasi grafik.

## BAB II. BEBERAPA KURVA DAN PENGATURAN GRAFIK

Pada bab ini dibahas cara menggambar beberapa kurva sekaligus, menampilkan beberapa grafik dalam satu bidang koordinat, serta mengatur label, ukuran, warna, dan style grafik menggunakan EMT.

### 2.1 Beberapa Kurva Sekaligus

Beberapa kurva dapat digambarkan secara bersamaan dengan menggunakan sekumpulan nilai x dan nilai fungsi yang sesuai.

**Contoh 1 Dua Fungsi Sederhana**

Diberikan dua fungsi:

$$y=x$$

$$y=x^2$$

```
>x:=0:0.01:1;
```

```
>plot2d(x,x^2):
```

![](../images/TugasAplikom3Syaluna25030630012-030.png)

Hasil:

Grafik menampilkan dua kurva, yaitu y=x dan y=x^2, pada interval 0 sampai 1.

Penjelasan:

Variabel x berisi nilai dari 0 sampai 1 dengan kenaikan 0,01. Perintah plot2d(x,x^2) digunakan untuk menggambarkan kedua kumpulan nilai tersebut sebagai kurva.

**Contoh 2 Sekumpulan Fungsi Berpangkat**

Diberikan kumpulan fungsi:

$$y=x^n,\quad n=1,2,3,4,5$$

Grafik dibuat pada interval 0 sampai 1.

```
>x:=0:0.01:1;
```

```
>n:=(1:5)';
```

Hasil:

Grafik menampilkan lima kurva yang bersesuaian dengan pangkat n=1, 2, 3, 4, dan 5.

Penjelasan:

Variabel n berisi bilangan 1 sampai 5 dalam bentuk kolom. Ekspresi x^n menghasilkan kumpulan fungsi berpangkat. Contoh ini memperlihatkan bahwa EMT dapat menggambarkan sekumpulan kurva dengan satu perintah plot2d.

### 2.2 Beberapa Kurva dalam Satu Bidang Koordinat

Beberapa kurva dapat ditampilkan pada bidang koordinat yang sama. Opsi >add digunakan untuk menambahkan grafik baru ke grafik yang sudah dibuat.

**Contoh 1 Fungsi Kuadrat dan Fungsi Linear**

Diberikan:

$$y=x^2$$

$$y=x+1$$

```
>plot2d(x,x^n):
```

![](../images/TugasAplikom3Syaluna25030630012-035.png)

Hasil:

Grafik menampilkan dua kurva, yaitu y=x dan y=x^2, pada interval 0 sampai 1.

Penjelasan:

Variabel x berisi nilai dari 0 sampai 1 dengan kenaikan 0,01. Perintah plot2d(x,x^2) digunakan untuk menggambarkan kedua kumpulan nilai tersebut sebagai kurva.

**Contoh 2 Sekumpulan Fungsi Berpangkat**

Diberikan kumpulan fungsi:

$$y=x^n,\quad n=1,2,3,4,5$$

Grafik dibuat pada interval 0 sampai 1.

```
>x:=0:0.01:1;
```

```
>n:=(1:5)';
```

```
>plot2d(x,x^n):
```

![](../images/TugasAplikom3Syaluna25030630012-037.png)

Hasil:

Grafik menampilkan lima kurva yang bersesuaian dengan pangkat n=1, 2, 3, 4, dan 5.

Penjelasan:

Variabel n berisi bilangan 1 sampai 5 dalam bentuk kolom. Ekspresi x^n menghasilkan kumpulan fungsi berpangkat. Contoh ini memperlihatkan bahwa EMT dapat menggambarkan sekumpulan kurva dengan satu perintah plot2d.

### 2.2 Beberapa Kurva dalam Satu Bidang Koordinat

Beberapa kurva dapat ditampilkan pada bidang koordinat yang sama. Opsi >add digunakan untuk menambahkan grafik baru ke grafik yang sudah dibuat.

**Contoh 1 Fungsi Kuadrat dan Fungsi Linear**

Diberikan:

$$y=x^2$$

$$y=x+1$$

```
>plot2d("x^2",-2,2):
```

![](../images/TugasAplikom3Syaluna25030630012-041.png)

```
>plot2d("x+1",>add):
```

![](../images/TugasAplikom3Syaluna25030630012-042.png)

Hasil:

Grafik parabola y=x^2 dan garis y=x+1 ditampilkan pada bidang koordinat yang sama.

Penjelasan:

Perintah pertama menggambar fungsi kuadrat. Perintah kedua menggunakan opsi >add sehingga grafik fungsi linear ditambahkan tanpa menghapus grafik sebelumnya.

**Contoh 2 Fungsi dan Garis Singgung**

Diberikan fungsi:

$$f(x)=x^2e^{-x}$$

Turunan pertama digunakan untuk menentukan persamaan garis singgung pada x=1. Persamaan garis singgung secara umum adalah:

$$T(x)=f(a)+f'(a)(x-a)$$

Pada contoh ini digunakan a=1.

```
>function f(x)&=x^2*exp(-x);
```

```
>function df(x)&=diff(f(x),x);
```

```
>function T(x)&=f(1)+df(1)*(x-1);
```

```
>plot2d("f(x)",a=-1,b=2,c=0,d=1,thickness=2,grid=3):
```

![](../images/TugasAplikom3Syaluna25030630012-045.png)

```
>plot2d("T(x)",>add,thickness=2,color=blue,style="--"):
```

![](../images/TugasAplikom3Syaluna25030630012-046.png)

Hasil:

Grafik menampilkan fungsi f(x) dan garis singgungnya pada x=1 dalam satu bidang koordinat.

Penjelasan:

Perintah diff(f(x),x) digunakan untuk menentukan turunan fungsi f(x). Fungsi T(x) menyatakan persamaan garis singgung. Opsi >add menambahkan garis singgung ke grafik fungsi. Opsi thickness mengatur ketebalan garis, color menentukan warna, dan style="--" membuat garis putus-putus.

### 2.3 Label Sumbu, Label Kurva, dan Legend

Judul dan label sumbu dapat ditambahkan agar grafik lebih mudah dibaca. Legend atau keterangan grafik digunakan untuk membedakan kurva yang ditampilkan.

```
>plot2d("f(x)",a=-1,b=2,c=0,d=1,title="Fungsi dan Garis Singgung",xl="x",yl="y",thickness=2,grid=3):
```

![](../images/TugasAplikom3Syaluna25030630012-048.png)

```
>plot2d("T(x)",>add,thickness=2,color=blue,style="--"):
```

![](../images/TugasAplikom3Syaluna25030630012-049.png)

```
>labelbox(["Fungsi f(x)","Garis Singgung"],colors=[black,blue],styles=["-","--"]):
```

![](../images/TugasAplikom3Syaluna25030630012-050.png)

Hasil:

Grafik menampilkan judul, label sumbu-x dan sumbu-y, serta keterangan untuk membedakan fungsi dan garis singgung.

Penjelasan:

title digunakan untuk memberi judul grafik. xl dan yl menentukan label sumbu horizontal dan vertikal. Perintah labelbox menampilkan keterangan kurva, sedangkan colors dan styles mengatur warna serta bentuk garis pada legend.

### 2.4 Ukuran Gambar, Style, dan Warna Kurva

Tampilan grafik dapat diatur melalui beberapa opsi, antara lain thickness untuk ketebalan garis, color untuk warna, dan style untuk bentuk garis.

**Contoh 1 Mengubah Warna dan Ketebalan Garis**

Diberikan fungsi:

$$f(x)=x^3-x$$

```
>plot2d("x^3-x",a=-2,b=2,c=-2,d=2,xl="x",yl="f(x)",thickness=3,color=red,style="-"):
```

![](../images/TugasAplikom3Syaluna25030630012-053.png)

Hasil:

Grafik fungsi kubik ditampilkan dengan garis merah yang lebih tebal.

Penjelasan:

Batas a dan b menentukan interval sumbu-x, sedangkan c dan d menentukan batas tampilan sumbu-y. Opsi thickness=3 mengatur ketebalan garis, color=red memberikan warna merah, dan style="-" menunjukkan garis penuh.

**Contoh 2 — Mengatur Ukuran Tampilan**

Ukuran font dan jendela grafik dapat diatur menggunakan setfont dan window.

```
>setfont(10pt,8cm);
```

```
>window(100,0,1000,900);
```

```
>plot2d("x^3-x",xl="x",yl="y=x^3-x"):
```

![](../images/TugasAplikom3Syaluna25030630012-054.png)

```
>reset:
```

![](../images/TugasAplikom3Syaluna25030630012-055.png)

Hasil:

Grafik ditampilkan dengan pengaturan font dan ukuran jendela yang telah ditentukan.

Penjelasan:

Perintah setfont digunakan untuk mengatur font pada tampilan grafik, sedangkan window mengatur ukuran jendela. Perintah reset digunakan untuk mengembalikan pengaturan setelah contoh selesai.

### 2.5 Sekumpulan Kurva dengan Satu plot2d

Selain menambahkan grafik satu per satu menggunakan >add, beberapa kurva dapat dibuat sekaligus dalam satu perintah plot2d.

```
>x:=-1:0.01:1;
```

```
>n:=(1:5)';
```

```
>plot2d(x,x^n):
```

![](../images/TugasAplikom3Syaluna25030630012-057.png)

Hasil:

Grafik menampilkan sekumpulan kurva dengan pangkat n=1 sampai n=5 pada interval -1 sampai 1.

Penjelasan:

Variabel x menyimpan nilai dari -1 sampai 1 dengan kenaikan 0,01. Variabel n berisi pangkat 1 sampai 5. Perintah plot2d(x,x^n) digunakan untuk menggambar kumpulan kurva tersebut secara bersamaan.

## BAB III. GRAFIK INTERAKTIF DAN BERBAGAI JENIS KURVA

Pada bab ini dibahas penggunaan EMT untuk membuat grafik interaktif, menggambar kurva parametrik, menggambarkan kurva implisit, serta memvisualisasikan fungsi kompleks pada bidang koordinat.

### 3.1 Grafik Kurva Interaktif

Grafik interaktif memungkinkan pengguna mengubah tampilan grafik secara langsung. EMT menyediakan opsi >user untuk mengaktifkan mode interaktif pada grafik.

**Contoh 1 Grafik Fungsi Kuadrat**

Diberikan fungsi:

$$f(x)=x^2$$

```
>plot2d("x^2",-3,3,>user):
```

![](../images/TugasAplikom3Syaluna25030630012-062.png)

Hasil:

Grafik fungsi kuadrat ditampilkan dalam mode interaktif sehingga tampilan grafik dapat diubah menggunakan kontrol yang tersedia.

Penjelasan:

Opsi >user digunakan untuk membuka grafik dalam mode interaktif. Pengguna dapat mengubah pembesaran dan menggeser tampilan untuk mengamati bagian grafik tertentu.

**Contoh 2 Grafik dengan Parameter**

Diberikan fungsi:

$$y=a+bx+x^2$$

dengan nilai awal a=2 dan b=3.

```
>a:=2;
```

```
>b:=3;
```

```
>plot2d("a+b*x+x^2",a=-3,b=3,>user):
```

![](../images/TugasAplikom3Syaluna25030630012-064.png)

Hasil:

Grafik fungsi kuadrat ditampilkan dalam mode interaktif.

Penjelasan:

Parameter a dan b menentukan bentuk fungsi. Dengan mode interaktif, pengguna dapat mengamati grafik serta mengubah tampilan menggunakan kontrol yang tersedia. Perintah ini merupakan pengembangan dari contoh grafik interaktif sederhana.

### 3.2 Kurva Fungsi Parametrik

Kurva parametrik dinyatakan menggunakan parameter t. Koordinat x dan y masing-masing ditulis sebagai fungsi dari t:

$$x=x(t)$$

$$y=y(t)$$

**Contoh 1 Lingkaran Satuan**

Persamaan parametrik lingkaran satuan adalah:

$$x=\cos t$$

$$y=\sin t$$

dengan:

$$0\leq t\leq 2\pi$$

```
>t:=linspace(0,2*pi,1000);
```

```
>plot2d(cos(t),sin(t),r=1,grid=0,thickness=2):
```

![](../images/TugasAplikom3Syaluna25030630012-071.png)

Hasil:

Grafik membentuk lingkaran berpusat di (0,0) dengan jari-jari 1.

Penjelasan:

linspace(0,2*pi,1000) menghasilkan 1000 nilai parameter dari 0 sampai 2p. Nilai cos(t) menjadi koordinat x, sedangkan sin(t) menjadi koordinat y. Opsi r=1 mengatur skala tampilan agar lingkaran terlihat dengan perbandingan sumbu yang sesuai.

**Contoh 2 Kurva Parametrik Berbentuk Elips**

Diberikan persamaan parametrik:

$$x=2\cos t$$

$$y=\sin t$$

dengan:

$$0\leq t\leq 2\pi$$

```
>t:=linspace(0,2*pi,1000);
```

```
>plot2d(2*cos(t),sin(t),r=2,grid=3,thickness=2):
```

![](../images/TugasAplikom3Syaluna25030630012-075.png)

Hasil:

Grafik membentuk elips yang memanjang secara horizontal.

Penjelasan:

Koordinat x memiliki faktor 2, sedangkan koordinat y tidak. Akibatnya, jangkauan horizontal kurva lebih besar daripada jangkauan vertikalnya.

### 3.3 Kurva Fungsi Implisit

Persamaan implisit menyatakan hubungan antara x dan y tanpa harus menuliskan y sebagai fungsi eksplisit dari x. Salah satu bentuknya adalah:

$$f(x,y)=c$$

**Contoh 1 Lingkaran**

Diberikan:

$$f(x,y)=x^2+y^2$$

Untuk memperoleh lingkaran dengan jari-jari 2 digunakan persamaan:

$$x^2+y^2=4$$

```
>function f(x,y):=x^2+y^2;
```

```
>plot2d("f",a=-3,b=3,c=-3,d=3,level=4,grid=3,thickness=2):
```

![](../images/TugasAplikom3Syaluna25030630012-080.png)

Hasil:

Grafik membentuk lingkaran dengan pusat (0,0) dan jari-jari 2.

Penjelasan:

Fungsi f(x,y) didefinisikan sebagai x^2+y^2. Opsi level=4 meminta EMT menampilkan kurva dengan nilai fungsi sama dengan 4. Dengan demikian, kurva yang terbentuk memenuhi x^2+y^2=4.

**Contoh 2 Kurva Implisit x^y=y^x**

Diberikan:

$$f(x,y)=x^y-y^x$$

Kurva yang dicari memenuhi:

$$x^y=y^x$$

```
>function f(x,y):=x^y-y^x;
```

```
>plot2d("f",a=0,b=5,c=0,d=5,n=100,level=0,>hue,>spectral,contourcolor=red,contourwidth=3):
```

![](../images/TugasAplikom3Syaluna25030630012-083.png)

Hasil:

Grafik menunjukkan kurva level nol dari f(x,y)=x^y-y^x pada daerah yang ditentukan.

Penjelasan:

Karena persamaan yang dicari adalah x^y=y^x, maka x^y-y^x=0. Oleh sebab itu, digunakan level=0. Opsi >hue dan >spectral mengatur tampilan warna, sedangkan contourcolor dan contourwidth mengatur warna serta ketebalan garis kontur.

### 3.4 Kurva Fungsi Kompleks

Bilangan kompleks dapat dinyatakan dalam bentuk:

$$z=a+bi$$

dengan a sebagai bagian real, b sebagai koefisien bagian imajiner, dan i sebagai satuan imajiner yang memenuhi:

$$i^2=-1$$

Fungsi kompleks dapat divisualisasikan dengan menggambarkan hasil pemetaan bilangan kompleks pada bidang kompleks.

**Contoh 1 Fungsi Kompleks w=z^2+z**

Diberikan fungsi:

$$w=z^2+z$$

Dengan titik z pada lingkaran satuan:

$$z=e^{it},\quad 0\leq t\leq 2\pi$$

```
>x:=linspace(0,2*pi,1000);
```

```
>z:=exp(I*x);
```

```
>plot2d(z+z^2,r=2):
```

![](../images/TugasAplikom3Syaluna25030630012-089.png)

Hasil:

Grafik menampilkan hasil transformasi lingkaran satuan oleh fungsi kompleks w=z^2+z.

Penjelasan:

I digunakan sebagai satuan imajiner dalam EMT. Perintah exp(I*x) menghasilkan titik-titik pada lingkaran satuan. Selanjutnya, setiap titik dipetakan melalui fungsi z+z^2 dan hasilnya digambarkan pada bidang kompleks.

**Contoh 2 Fungsi Eksponensial Kompleks**

Sekumpulan bilangan kompleks dibentuk dari nilai real x dan y:

$$z=x+iy$$

Kemudian setiap bilangan kompleks dipetakan menggunakan fungsi:

$$w=e^z$$

```
>x:=-1:0.01:1;
```

```
>y:=x';
```

```
>z:=x+1i*y;
```

```
>plot2d(exp(z),r=3):
```

![](../images/TugasAplikom3Syaluna25030630012-092.png)

Hasil:

Grafik memperlihatkan hasil fungsi eksponensial kompleks untuk sekumpulan bilangan kompleks.

Penjelasan:

Variabel x dan y digunakan untuk membentuk bilangan kompleks z=x+iy. Perintah exp(z) menghitung fungsi eksponensial untuk setiap nilai z. Hasilnya kemudian divisualisasikan menggunakan plot2d.

## BAB IV. DAERAH YANG DIBATASI KURVA DAN SEGI BANYAK

Pada bab ini dibahas cara menggambarkan daerah yang dibatasi oleh beberapa kurva serta cara membentuk segi banyak berdasarkan koordinat titik-titik sudutnya.

### 4.1 Daerah yang Dibatasi Beberapa Kurva

Daerah pada bidang koordinat dapat dibatasi oleh dua atau lebih kurva. EMT dapat menggambarkan kurva-kurva tersebut dan mengisi daerah yang dibatasi oleh lintasannya.

**Contoh 1 Grafik Sinus dan Cosinus**

Diberikan fungsi:

$$y=\sin x$$

$$y=\cos x$$

Kedua grafik ditampilkan pada interval 0 sampai 2p.

```
>aspect(16/9);
```

```
>plot2d("sin(x)",0,2*pi);
```

```
>plot2d("cos(x)",>add):
```

![](../images/TugasAplikom3Syaluna25030630012-098.png)

Hasil:

Grafik sinus dan cosinus ditampilkan pada bidang koordinat yang sama.

Penjelasan:

Perintah aspect mengatur perbandingan tampilan bidang grafik. Opsi >add menambahkan grafik cosinus pada grafik sinus yang telah dibuat.

**Contoh 2 Mengisi Daerah di antara Dua Kurva**

Daerah yang diamati dibatasi oleh:

$$y=\sin x$$

$$y=\cos x$$

pada interval:

$$\frac{\pi}{4}\leq x\leq\frac{5\pi}{4}$$

```
>t:=linspace(pi/4,5*pi/4,1000);
```

```
>plot2d(t|fliplr(t),sin(t)|fliplr(cos(t)),>filled,>add,style="/"):
```

![](../images/TugasAplikom3Syaluna25030630012-102.png)

Hasil:

Daerah di antara kedua kurva pada interval yang ditentukan ditampilkan sebagai daerah terisi.

Penjelasan:

Variabel t berisi nilai dari p/4 sampai 5p/4. Ekspresi t|fliplr(t) membentuk lintasan tertutup dengan menggabungkan urutan titik dan urutan terbaliknya. Ekspresi sin(t)|fliplr(cos(t)) membentuk koordinat vertikal batas daerah. Opsi >filled digunakan untuk mengisi bagian dalam lintasan tersebut.

### 4.2 Segi Banyak

Segi banyak dapat digambarkan dengan memberikan daftar koordinat titik-titik sudutnya. Koordinat x dan y disimpan dalam dua vektor yang bersesuaian. Agar bentuk tertutup, titik pertama dituliskan kembali pada akhir daftar.

**Contoh 1 Segitiga**

Diberikan titik-titik sudut:

$$(0,0),\quad (4,0),\quad (2,3)$$

```
>x:=[0,4,2,0];
```

```
>y:=[0,0,3,0];
```

```
>plot2d(x,y,a=-1,b=5,c=-1,d=4,grid=3,thickness=2):
```

![](../images/TugasAplikom3Syaluna25030630012-105.png)

Hasil:

Grafik membentuk segitiga dengan titik-titik sudut (0,0), (4,0), dan (2,3).

Penjelasan:

Vektor x menyimpan koordinat horizontal, sedangkan vektor y menyimpan koordinat vertikal. Titik awal (0,0) diulangi pada akhir daftar agar sisi terakhir kembali ke titik awal dan membentuk segitiga tertutup.

**Contoh 2 Segi Empat**

Diberikan titik-titik sudut:

$$(0,0),\quad (5,0),\quad (5,3),\quad (1,4)$$

```
>x:=[0,5,5,1,0];
```

```
>y:=[0,0,3,4,0];
```

```
>plot2d(x,y,a=-1,b=6,c=-1,d=5,grid=3,thickness=3):
```

![](../images/TugasAplikom3Syaluna25030630012-107.png)

Hasil:

Grafik membentuk segi empat berdasarkan koordinat titik-titik sudut yang diberikan.

Penjelasan:

Koordinat titik-titik sudut dihubungkan sesuai urutan dalam vektor. Titik awal diulangi pada akhir daftar untuk menutup bentuk. Opsi thickness=3 digunakan untuk mempertebal garis batas segi empat.

## BAB V. MENGGAMBAR GRAFIK TIGA DIMENSI (3D)

Grafik tiga dimensi digunakan untuk memvisualisasikan objek matematika yang melibatkan tiga koordinat, yaitu x, y, dan z. Dalam Euler Math Toolbox (EMT), perintah plot3d digunakan untuk menggambarkan permukaan, kurva, dan objek tiga dimensi lainnya.

Pada bab ini, pembahasan dimulai dari permukaan fungsi dua variabel, dilanjutkan dengan permukaan berbentuk khusus dan kurva parametrik tiga dimensi.

### 5.1 Menggambar Permukaan Fungsi Dua Variabel

Grafik fungsi dua variabel dapat dinyatakan dalam bentuk:

$$z=f(x,y)$$

Nilai z ditentukan oleh pasangan nilai x dan y. Berbeda dengan grafik 2D yang menggunakan dua koordinat, grafik ini menggunakan tiga koordinat sehingga membentuk suatu permukaan dalam ruang.

**Contoh 1 Permukaan Bidang Datar**

Gambarkan grafik fungsi:

$$z=x+y$$

pada daerah:

$$-2\leq x\leq 2,\quad -2\leq y\leq 2$$

```
>plot3d("x+y",a=-2,b=2,c=-2,d=2):
```

![](../images/TugasAplikom3Syaluna25030630012-114.png)

Hasil:

Grafik membentuk permukaan bidang datar dalam ruang tiga dimensi.

Penjelasan:

Fungsi z=x+y menghasilkan nilai z berdasarkan penjumlahan x dan y. Parameter a dan b menentukan batas x, sedangkan c dan d menentukan batas y.

**Contoh 2 Permukaan Paraboloid**

Gambarkan grafik fungsi:

$$z=x^2+y^2$$

pada daerah:

$$-2\leq x\leq 2,\quad -2\leq y\leq 2$$

```
>plot3d("x^2+y^2",a=-2,b=2,c=-2,d=2):
```

![](../images/TugasAplikom3Syaluna25030630012-117.png)

Hasil:

Grafik membentuk permukaan paraboloid yang terbuka ke atas.

Penjelasan:

Karena x^2 dan y^2 selalu bernilai tidak negatif, maka z=x^2+y^2 juga tidak negatif. Nilai minimum z=0 terjadi saat x=0 dan y=0, sehingga titik terendah permukaan berada di (0,0,0).

**Contoh 3 Permukaan Pelana**

Gambarkan grafik fungsi:

$$z=x^2-y^2$$

pada daerah:

$$-2\leq x\leq 2,\quad -2\leq y\leq 2$$

```
>plot3d("x^2-y^2",a=-2,b=2,c=-2,d=2):
```

![](../images/TugasAplikom3Syaluna25030630012-120.png)

Hasil:

Grafik membentuk permukaan pelana yang dikenal sebagai paraboloid hiperbolik.

Penjelasan:

Ketika y=0, persamaan menjadi z=x^2 sehingga penampangnya berbentuk parabola yang terbuka ke atas. Sebaliknya, ketika x=0, persamaan menjadi z=-y^2 sehingga penampangnya berbentuk parabola yang terbuka ke bawah. Perbedaan arah tersebut menghasilkan bentuk menyerupai pelana.

### 5.2 Menggambar Permukaan Parametrik Tiga Dimensi

Permukaan parametrik tiga dimensi dinyatakan menggunakan dua parameter, misalnya x dan y, untuk menentukan tiga koordinat:

$$X=X(x,y),\quad Y=Y(x,y),\quad Z=Z(x,y)$$

Dengan cara ini, suatu permukaan dapat dibentuk dari tiga fungsi koordinat yang bergantung pada parameter yang sama.

**Contoh 1 Permukaan Bola**

Permukaan bola berjari-jari 1 dapat dinyatakan secara parametrik sebagai:

$$X=\cos x\cos y$$

$$Y=\sin x\cos y$$

$$Z=\sin y$$

dengan batas parameter:

$$0\leq x\leq 2\pi$$

$$-\frac{\pi}{2}\leq y\leq\frac{\pi}{2}$$

```
>plot3d("cos(x)*cos(y)","sin(x)*cos(y)","sin(y)",a=0,b=2*pi,c=-pi/2,d=pi/2,>hue,color=blue,light=[1,0,1],<frame,n=90,grid=[18,36],wirecolor=darkgray,zoom=4.5):
```

![](../images/TugasAplikom3Syaluna25030630012-128.png)

Hasil:

Grafik membentuk permukaan bola tiga dimensi.

Penjelasan:

Tiga ekspresi yang diberikan berturut-turut menentukan koordinat X, Y, dan Z. Parameter x dan y digunakan untuk menjangkau permukaan bola. Opsi warna dan pencahayaan membantu memperjelas bentuk permukaan, sedangkan zoom mengatur ukuran objek pada tampilan.

Contoh ini menggunakan bentuk permukaan parametrik yang terdapat dalam dokumentasi EMT.

### 5.3 Menggambar Kurva Parametrik Tiga Dimensi

Kurva parametrik tiga dimensi menggunakan satu parameter untuk menentukan tiga koordinat:

$$x=x(t),\quad y=y(t),\quad z=z(t)$$

Salah satu contoh kurva parametrik tiga dimensi adalah heliks, yaitu kurva yang melingkar sekaligus bergerak sepanjang arah vertikal.

**Contoh 1 Kurva Heliks**

Diberikan persamaan parametrik:

$$x=\sin t$$

$$y=\cos t$$

$$z=\frac{t}{2\pi}$$

dengan:

$$0\leq t\leq 10\pi$$

```
>plot3d("sin(x)","cos(x)","x/(2*pi)",>lines,xmin=0,xmax=10*pi,n=100,>user):
```

![](../images/TugasAplikom3Syaluna25030630012-135.png)

Hasil:

Grafik membentuk kurva heliks yang melingkar sambil bergerak naik sepanjang sumbu vertikal.

Penjelasan:

Koordinat sin(t) dan cos(t) menghasilkan gerakan melingkar pada bidang horizontal, sedangkan koordinat t/(2p) membuat kurva bergerak naik seiring bertambahnya parameter. Opsi >lines digunakan untuk menampilkan kurva sebagai garis, sedangkan >user mengaktifkan tampilan interaktif.

Dalam perintah EMT, variabel x pada ketiga ekspresi berperan sebagai parameter kurva, bukan sebagai koordinat x pada fungsi z=f(x,y).

### 5.4 Mengatur Tampilan Grafik Tiga Dimensi

Tampilan grafik tiga dimensi dapat diatur agar bentuk permukaan atau kurva terlihat lebih jelas. Beberapa parameter yang dapat digunakan antara lain:

1. a, b, c, dan d untuk menentukan batas parameter atau daerah yang digambar.

2. n untuk mengatur jumlah pembagian atau sampel grafik.

3. zoom untuk mengatur ukuran objek pada tampilan.

4. color untuk menentukan warna objek.

5. >user untuk mengaktifkan tampilan interaktif pada grafik yang mendukungnya.

Contoh Mengubah Tampilan Permukaan Paraboloid

Gambarkan kembali permukaan:

$$z=x^2+y^2$$

dengan warna biru dan pengaturan ukuran tampilan.

```
>plot3d("x^2+y^2",a=-2,b=2,c=-2,d=2,color=green,zoom=2):
```

![](../images/TugasAplikom3Syaluna25030630012-138.png)

Hasil:

Permukaan paraboloid ditampilkan dengan warna hijau dan ukuran tampilan yang diatur menggunakan parameter zoom.

Penjelasan:

Perintah plot3d tetap menggunakan fungsi yang sama. Perbedaannya terletak pada penambahan parameter color dan zoom untuk mengatur tampilan grafik.

# KESIMPULAN

Euler Math Toolbox (EMT) dapat digunakan untuk menggambar grafik dua dimensi dan tiga dimensi. Pada grafik 2D, perintah plot2d digunakan untuk menggambarkan fungsi satu variabel, beberapa kurva, kurva parametrik, kurva implisit, serta daerah yang dibatasi kurva.

Pada grafik 3D, perintah plot3d dapat digunakan untuk menggambarkan permukaan fungsi dua variabel, permukaan parametrik, dan kurva parametrik tiga dimensi. Pengaturan batas, warna, pencahayaan, ukuran, serta mode interaktif membantu pengguna mengamati bentuk grafik dengan lebih jelas.

Melalui penggunaan EMT, konsep matematika dapat divisualisasikan sehingga bentuk dan karakteristik fungsi maupun kurva lebih mudah dipahami.

```
>
```
