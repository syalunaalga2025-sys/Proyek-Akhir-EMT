Nama: Syaluna Alga Saputri  
NIM: 25030630012  
Program Studi: Matematika  
Kelas: E  
Mata Kuliah: Aplikasi Komputer  
Tugas: Pekan 11-12

**VISUALISASI DAN PERHITUNGAN GEOMETRI DENGAN EMT**

## BAB I. PENGENALAN FUNGSI GEOMETRI PADA EMT

### 1.1 Pengertian Geometri pada EMT

MT menyediakan fungsi untuk melakukan visualisasi dan perhitungan geometri secara numerik maupun analitik. Fungsi-fungsi tersebut tersimpan dalam file geometry.e sehingga harus dipanggil sebelum digunakan.

### 1.2 Memanggil Fungsi Geometri

Perintah load geometry digunakan untuk memanggil file geometry.e.

### 1.3 Mengatur Bidang Koordinat

Bidang koordinat digunakan sebagai tempat menggambar objek geometri. Semua objek akan digambar pada bidang koordinat yang sama sampai didefinisikan bidang koordinat baru. Fungsi:

- setPlotrange(x1,x2,y1,y2): mengatur rentang sumbu x dan y secara terpisah.
- setPlotRange(r): mengatur batas sumbu x dan y dari -r sampai r dengan pusat (0,0).

### 1.4 Fungsi untuk Menggambar Objek Geometri

- plotPoint(P,"P"): menggambar titik P.
- plotSegment(A,B,"AB"): menggambar ruas garis AB.
- plotLine(g,"g"): menggambar garis g.
- plotCircle(c,"c"): menggambar lingkaran c.
- plotLabel(label,P,V,d): menuliskan label pada posisi P.

### 1.5 Fungsi Geometri Analitik

- lineThrough(A,B): menentukan garis melalui titik A dan B.
- lineWithDirection(A,v): menentukan garis melalui A dengan arah vektor v.
- getLineDirection(g): menentukan vektor arah garis.
- getNormal(g): menentukan vektor normal garis.
- perpendicular(A,g): menentukan garis tegak lurus g melalui A.
- parallel(A,g): menentukan garis sejajar g melalui A.
- lineIntersection(g,h): menentukan titik potong dua garis.
- projectToLine(A,g): menentukan proyeksi titik A pada garis g.
- distance(A,B): menghitung jarak dua titik.
- areaTriangle(A,B,C): menghitung luas segitiga.
- computeAngle(A,B,C): menghitung besar sudut ABC.
- angleBisector(A,B,C): menentukan garis bagi sudut ABC.

### 1.6 Fungsi Lingkaran

- circleWithCenter(A,r): membentuk lingkaran dengan pusat A dan jari-jari r.
- getCircleCenter(c): menentukan pusat lingkaran.
- getCircleRadius(c): menentukan jari-jari lingkaran.
- circleThrough(A,B,C): membentuk lingkaran melalui tiga titik.
- lineCircleIntersections(g,c): menentukan titik potong garis dan lingkaran.
- circleCircleIntersections(c1,c2): menentukan titik potong dua lingkaran.

### 1.7 Fungsi Geometri Simbolik

- getLineEquation(g,x,y): menentukan persamaan garis dalam x dan y.
- getHesseForm(g,x,y,A): menentukan bentuk Hesse garis.
- quad(A,B): menghitung kuadrat jarak AB.
- spread(a,b,c): menghitung spread segitiga.
- crosslaw(a,b,c,sa): hubungan tiga quad dan satu spread.
- triplespread(sa,sb,sc): hubungan tiga spread dalam segitiga.
- doublespread(sa): menentukan spread sudut rangkap.

```
>load geometry
```
```text
Numerical and symbolic geometry.
```

### 1.8 Contoh Menggambar Titik dan Ruas Garis

Menentukan tiga titik A, B, dan C, kemudian menggambarkan titik serta ruas garis yang menghubungkannya.

```
>setPlotRange(-0.5,2.5,-0.5,2.5);
```

```
>A=[1,0]; plotPoint(A,"A");
```

```
>B=[0,1]; plotPoint(B,"B");
```

```
>C=[2,2]; plotPoint(C,"C");
```

```
>plotSegment(A,B,"c");
```

```
>plotSegment(B,C,"a");
```

```
>plotSegment(A,C,"b"):
```

![](../images/TugasAplikom6Syaluna25030630012-003.png)

## BAB II. LUAS, LINGKARAN LUAR, DAN LINGKARAN DALAM SEGITIGA

### 2.1 Menentukan Titik dan Menggambar Segitiga

Segitiga dibentuk dari tiga titik sudut A, B, dan C. Setiap titik ditentukan menggunakan koordinat [x,y], kemudian dihubungkan dengan ruas garis.

### 2.2 Menghitung Luas Segitiga

Luas segitiga dapat dihitung menggunakan fungsi areaTriangle(A,B,C). Rumus:

$$L=\frac{1}{2}\times alas\times tinggi$$

Fungsi:

$$L=areaTriangle(A,B,C)$$

### 2.3 Menghitung Besar Sudut Segitiga

Fungsi computeAngle(A,B,C) digunakan untuk menentukan besar sudut ABC.

Untuk menampilkan hasil dalam derajat, gunakan degprint().

### 2.4 Menentukan Lingkaran Luar Segitiga

Lingkaran luar adalah lingkaran yang melalui ketiga titik sudut segitiga. Fungsi:

- circleThrough(A,B,C): membentuk lingkaran luar.
- getCircleCenter(c): menentukan titik pusat O.
- getCircleRadius(c): menentukan jari-jari R.

### 2.5 Menentukan Lingkaran Dalam Segitiga

Lingkaran dalam adalah lingkaran yang menyinggung ketiga sisi segitiga. Titik pusatnya merupakan titik potong garis-garis bagi sudut segitiga. Langkah:

1. Tentukan dua garis bagi sudut.

2. Cari titik potong kedua garis tersebut sebagai pusat lingkaran dalam.

3. Tentukan jari-jari dengan menghitung jarak pusat ke salah satu sisi segitiga.

4. Gambar lingkaran dalam.

Menggambar Segitiga dan Menghitung Luas serta Sudutnya

```
>setPlotRange(-0.5,2.5,-0.5,2.5);
```

```
>A=[1,0]; plotPoint(A,"A");
```

```
>B=[0,1]; plotPoint(B,"B");
```

```
>C=[2,2]; plotPoint(C,"C");
```

```
>plotSegment(A,B,"c"):
```

![](../images/TugasAplikom6Syaluna25030630012-007.png)

```
>plotSegment(B,C,"a"):
```

![](../images/TugasAplikom6Syaluna25030630012-008.png)

```
>plotSegment(A,C,"b"):
```

![](../images/TugasAplikom6Syaluna25030630012-009.png)

```
>areaTriangle(A,B,C):
```

![](../images/TugasAplikom6Syaluna25030630012-010.png)

```
>degprint(computeAngle(B,C,A))
```
```text
36°52'11.63''
```

Menentukan Lingkaran Luar Segitiga

```
>c=circleThrough(A,B,C);
```

```
>R=getCircleRadius(c);
```

```
>O=getCircleCenter(c);
```

```
>plotPoint(O,"O");
```

```
>plotCircle(c,"Lingkaran luar segitiga ABC"):
```

![](../images/TugasAplikom6Syaluna25030630012-011.png)

```
>O
```
```text
[1.16667,  1.16667]
```

```
>R
```
```text
1.17851130198
```

Menentukan Lingkaran Dalam Segitiga

```
>l=angleBisector(A,C,B);
```

```
>g=angleBisector(C,A,B);
```

```
>P=lineIntersection(l,g);
```

```
>color(5); plotLine(l); plotLine(g); color(1); plotPoint(P,"P");
```

```
>r=norm(P-projectToLine(P,lineThrough(A,B)));
```

```
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"):
```

![](../images/TugasAplikom6Syaluna25030630012-012.png)

## BAB III. GEOMETRI SIMBOLIK

### 3.1 Pengertian Geometri Simbolik

Geometri simbolik adalah perhitungan geometri menggunakan simbol atau variabel. Dengan demikian, koordinat titik dapat dinyatakan dalam bentuk bilangan maupun variabel. Perhitungan simbolik dilakukan menggunakan Maxima. Fungsi garis dan lingkaran dapat digunakan seperti pada geometri sebelumnya.

### 3.2 Persamaan Garis

Persamaan garis dapat ditentukan berdasarkan dua titik yang dilalui garis tersebut. Fungsi:

- `lineThrough(A,B)` : menentukan garis melalui titik A dan B.
- `getLineEquation(g,x,y)` : menentukan persamaan garis g.

Contoh:

Diketahui titik A(1,0), B(0,1), dan C(2,2). Tentukan persamaan garis BC.

$$c=BC$$

```
>A &=[1,0];
```

```
>B &=[0,1];
```

```
>C &=[2,2];
```

```
>c &= lineThrough(B,C);
```

```
>$getLineEquation(c,x,y), $solve(%,y)| expand
```

### 3.3 Garis Tegak Lurus

Garis tegak lurus adalah dua garis yang berpotongan dan membentuk sudut 90°. Fungsi:

perpendicular(A,g) : menentukan garis yang melalui titik A dan tegak lurus terhadap garis g.

Contoh:

Diketahui titik A(1,0), B(0,1), dan C(2,2). Tentukan garis yang melalui A dan tegak lurus terhadap BC. Syarat dua garis dengan gradien m_1 dan m_2 saling tegak lurus:

$$m_1m_2=-1$$

```
>h&= perpendicular(A,lineThrough(B,C));
```

```
>h
```
```text
                              [2, 1, 2]
```

### 3.4 Titik Potong Dua Garis

Titik potong dua garis adalah titik pertemuan antara kedua garis tersebut. Fungsi:

lineIntersection(g,h): menentukan titik potong garis g dan h.

Contoh:

Tentukan titik potong garis BC dengan garis h yang melalui A dan tegak lurus BC.

```
>Q&=lineIntersection(c,h);
```

```
>$Q
```

### 3.5 Proyeksi Titik pada Garis

Proyeksi titik pada garis adalah titik hasil penarikan garis tegak lurus dari suatu titik menuju garis tertentu. Fungsi:

projectToLine(A,g): menentukan proyeksi titik A pada garis g. Contoh: Tentukan proyeksi titik A pada garis BC.

```
>$projectToLine(A,lineThrough(B,C))
```

### 3.6 Jarak Dua Titik

Jarak dua titik adalah panjang ruas garis yang menghubungkan kedua titik tersebut. Fungsi:

distance(A,B): menghitung jarak antara titik A dan B. Contoh: Tentukan jarak titik A dan Q.

```
>$distance(A,Q)
```

### 3.7 Lingkaran melalui Tiga Titik

Lingkaran melalui tiga titik adalah lingkaran yang melewati ketiga titik yang tidak segaris. Fungsi:

- circleThrough(A,B,C): menentukan lingkaran melalui titik A, B, dan C.
- getCircleRadius(c): menentukan jari-jari lingkaran.
- getCircleCenter(c): menentukan titik pusat lingkaran. Contoh: Tentukan lingkaran yang melalui titik A, B, dan C, kemudian tentukan jari-jarinya.

```
>cc &= circleThrough(A,B,C);
```

```
>$cc
```

Menentukan jari-jari lingkaran

```
>r&= getCircleRadius(cc);
```

```
>$r
```

### 3.8 Sudut dan Garis Bagi Sudut

Sudut dapat ditentukan menggunakan tiga titik, dengan titik kedua sebagai titik sudut. Fungsi:

- computeAngle(A,B,C): menghitung besar sudut ABC.
- angleBisector(A,B,C): menentukan garis bagi sudut ABC. Garis bagi sudut adalah garis yang membagi sudut menjadi dua bagian sama besar. Contoh: Tentukan besar sudut ACB dan persamaan garis bagi sudut ACB.

```
>$computeAngle(A,B,C)
```

Menentukan persamaan garis bagi sudut ABC

```
>$solve(getLineEquation(angleBisector(A,B,C),x,y),y)[1]
```

Menentukan titik potong dua garis bagi sudut

```
>P&=lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A));
```

```
>$P
```

### 3.9 Titik Potong Garis dan Lingkaran

Titik potong garis dan lingkaran adalah titik yang terletak pada garis sekaligus lingkaran. Fungsi:

lineCircleIntersections(g,c): menentukan titik potong garis g dan lingkaran c. Hasil fungsi terdiri atas dua titik potong dan banyaknya titik potong. Contoh:

Diketahui:

- Lingkaran berpusat di A(1,0) dengan jari-jari 4.
- Garis l melalui B(1,2) dan C(2,1).

Tentukan titik potong garis dan lingkaran tersebut.

```
>A &:= [1,0];
```

```
>c = circleWithCenter(A,4);
```

```
>B &:= [1,2];
```

```
>C &:= [2,1];
```

```
>l = lineThrough(B,C);
```

```
>{P1,P2,f}=lineCircleIntersections(l,c);
```

```
>P1
```
```text
[4.64575,  -1.64575]
```

```
>P2
```
```text
[-0.645751,  3.64575]
```

### 3.10 Sudut Keliling

Sudut-sudut keliling yang menghadap busur yang sama memiliki besar sudut yang sama. Contoh: Dua titik C dipilih pada lingkaran yang sama. Sudut P1CP2 dan P1C'P2 dibandingkan untuk menunjukkan bahwa keduanya sama besar.

$$\angle P_1CP_2=\angle P_1C'P_2$$

```
>C=A+normalize([-4,-3])*4;
```

```
>plotPoint(C);
```

```
>plotSegment(P1,C);
```

```
>plotSegment(P2,C);
```

```
>degprint(computeAngle(P1,C,P2))
```
```text
69°17'42.68''
```

Kedua perhitungan menghasilkan sudut yang sama, yaitu:

$$69°17'42.68''$$

Jadi, sudut-sudut keliling yang menghadap busur yang sama memiliki besar sudut yang sama.

3.11Garis Sumbu Ruas Garis

Garis sumbu ruas garis AB merupakan garis yang melalui titik tengah AB dan tegak lurus terhadap AB. Langkah-langkah konstruksi:

1. Gambar lingkaran berpusat di A dan melalui B.

2. Gambar lingkaran berpusat di B dan melalui A.

3. Hubungkan kedua titik potong lingkaran.

Garis yang terbentuk merupakan garis sumbu AB.

```
>A=[2,2];
```

```
>B=[-1,-2];
```

```
>c1=circleWithCenter(A,distance(A,B));
```

```
>c2=circleWithCenter(B,distance(A,B));
```

```
>{P1,P2,f}=circleCircleIntersections(c1,c2);
```

```
>l=lineThrough(P1,P2);
```

```
>setPlotRange(5);
```

```
>plotCircle(c1);
```

```
>plotCircle(c2);
```

```
>plotPoint(A);
```

```
>plotPoint(B);
```

```
>plotSegment(A,B);
```

```
>plotLine(l):
```

![](../images/TugasAplikom6Syaluna25030630012-027.png)

Pembuktian secara simbolik menggunakan koordinat umum:

$$A=(a_1,a_2)$$

$$B=(b_1,b_2)$$

Bentuk dua lingkaran dengan pusat A dan B serta jari-jari yang sama, yaitu jarak AB. Tentukan kedua titik potong lingkaran, yaitu P1 dan P2.

```
>A &= [a1,a2];
```

```
>B &= [b1,b2];
```

```
>c1 &= circleWithCenter(A,distance(A,B));
```

```
>c2 &= circleWithCenter(B,distance(A,B));
```

```
>P &= circleCircleIntersections(c1,c2);
```

```
>P1 &= P[1];
```

```
>P2 &= P[2]:
```

![](../images/TugasAplikom6Syaluna25030630012-030.png)

Menentukan persamaan garis yang melalui P1 dan P2, kemudian menyelesaikannya terhadap y.

```
>g &= getLineEquation(lineThrough(P1,P2),x,y);
```

```
>$solve(g,y)
```

Membandingkan hasil tersebut dengan persamaan garis sumbu yang diperoleh menggunakan fungsi middlePerpendicular.

```
>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)
```

Kedua persamaan garis yang diperoleh sama. Jadi, garis yang melalui kedua titik potong lingkaran merupakan garis sumbu ruas garis AB.

## BAB IV GEOMETRI ANALITIK LANJUTAN

### 4.1 Rumus Heron

Rumus Heron digunakan untuk menentukan luas segitiga jika panjang ketiga sisinya diketahui.

Misalkan panjang sisi segitiga adalah a, b, dan c. Semiperimeter (setengah keliling) didefinisikan sebagai:

$$s=\frac{a+b+c}{2}$$

Luas segitiga:

$$L=\sqrt{s(s-a)(s-b)(s-c)}$$

Bentuk lainnya:

$$L=\frac{1}{4}\sqrt{(a+b+c)(-a+b+c)(a-b+c)(a+b-c)}$$

Pemodelan Segitiga

Untuk membuktikan Rumus Heron, dimisalkan:

$$C=(0,0),\quad B=(a,0),\quad A=(x,y)$$

Dengan panjang sisi:

$$AC=b,\quad AB=c,\quad BC=a$$

Luas segitiga ABC adalah:

$$L=\frac{1}{2}ay$$

Nilai x dan y diperoleh dari sistem persamaan:

$$x^2+y^2=b^2$$

$$(x-a)^2+y^2=c^2$$

```
>setPlotRange(-1,10,-1,8);
```

```
>plotPoint([0,0],"C(0,0)");
```

```
>plotPoint([5.5,0],"B(a,0)");
```

```
>plotPoint([7.5,6],"A(x,y)");
```

```
>plotSegment([0,0],[5.5,0],"a",25);
```

```
>plotSegment([5.5,0],[7.5,6],"c",15);
```

```
>plotSegment([0,0],[7.5,6],"b",25);
```

```
>plotSegment([7.5,6],[7.5,0],"y",25):
```

![](../images/TugasAplikom6Syaluna25030630012-042.png)

Dari sistem persamaan diperoleh:

$$x=\frac{a^2+b^2-c^2}{2a}$$

Selanjutnya, substitusikan nilai x ke persamaan pertama:

$$y=\sqrt{b^2-\left(\frac{a^2+b^2-c^2}{2a}\right)^2}$$

Karena y merupakan tinggi segitiga, digunakan nilai akar positif.

```
>ysol &= sqrt(b^2-((a^2+b^2-c^2)/(2*a))^2);
```

```
>$'y=sqrt(factor(ysol^2))
```

Membentuk Fungsi Heron

Luas segitiga:

$$L=\frac{1}{2}ay$$

Dengan memasukkan nilai y, diperoleh fungsi H(a,b,c) yang menyatakan luas segitiga berdasarkan panjang ketiga sisinya.

```
>function H(a,b,c) &= sqrt(factor((ysol*a/2)^2));
```

```
>$'H(a,b,c)=H(a,b,c)
```

**Contoh 1. Diketahui panjang sisi segitiga:**

$$a=2,\quad b=5,\quad c=6$$

Luas segitiga dihitung menggunakan fungsi H(a,b,c).

```
>$'Luas=H(2,5,6)
```

**Contoh 2. Diketahui panjang sisi segitiga:**

$$a=3,\quad b=4,\quad c=5$$

Luas segitiga dihitung menggunakan Rumus Heron.

```
>H(3,4,5)
```
```text
6
```

Grafik Luas Segitiga

Selanjutnya, dibuat grafik luas segitiga dengan panjang dua sisi tetap, yaitu 3 dan 4, sedangkan panjang sisi ketiga dinyatakan dengan x.

Interval panjang sisi ketiga:

$$1\leq x\leq 7$$

Grafik menunjukkan perubahan luas segitiga terhadap panjang sisi ketiga.

```
>aspect(1.5);
```

```
>plot2d(&H(3,4,x),1,7):
```

![](../images/TugasAplikom6Syaluna25030630012-052.png)

Menentukan Luas Maksimum

Untuk mencari luas maksimum, fungsi luas dikuadratkan agar proses diferensiasi lebih sederhana.

$$\frac{d}{dc}\left(H(a,b,c)^2\right)=0$$

Hasil penyelesaian memberikan:

$$c=\sqrt{a^2+b^2},\quad c=-\sqrt{a^2+b^2},\quad c=0$$

Untuk segitiga dengan sisi 3 dan 4, nilai sisi ketiga yang menghasilkan luas maksimum adalah:

$$c=5$$

```
>$solve(diff(H(a,b,c)^2,c)=0,c)
```

Luas Maksimum jika Keliling Tetap

Misalkan keliling segitiga tetap sebesar d.

$$a+b+c=d$$

Dengan demikian:

$$c=d-a-b$$

Luas maksimum dicari dengan menurunkan kuadrat fungsi luas terhadap a dan b, kemudian menyelesaikan sistem persamaannya. Hasilnya menunjukkan bahwa luas maksimum diperoleh ketika:

$$a=b=c=\frac{d}{3}$$

Jadi, untuk keliling tetap, segitiga dengan luas maksimum adalah segitiga sama sisi.

```
>eqns &=[diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0];
```

```
>$solve(eqns,[a,b])
```

Metode Pengali Lagrange

Selain menggunakan turunan parsial, luas maksimum juga dapat dicari menggunakan metode pengali Lagrange. Fungsi yang dimaksimumkan:

$$H(a,b,c)^2$$

Dengan kendala:

$$a+b+c=d$$

Syaratnya:

$$\frac{\partial H^2}{\partial a}=\lambda$$

$$\frac{\partial H^2}{\partial b}=\lambda$$

$$\frac{\partial H^2}{\partial c}=\lambda$$

Hasilnya memberikan

$$a=b=c=d/3$$

sebagai kondisi luas maksimum.

```
>$solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la,diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,d,la])
```

Menggambar Segitiga Secara Simbolik

Untuk menggambarkan segitiga dengan panjang sisi tertentu, digunakan koordinat:

$$B=(0,0),\quad C=(a,0)$$

Titik A diperoleh dari hasil penyelesaian sistem persamaan sebelumnya.

```
>A &= [(a^2+b^2-c^2)/(2*a),ysol];
```

```
>$A
```

```
>B &=[0,0];
```

```
>C &= [a,0];
```

Contoh

nilai panjang sisi:

$$a=4,\quad b=3,\quad c=2$$

Kemudian titik A, B, dan C digambar beserta sisi-sisi segitiga.

```
>a=4; b=3; c=2;
```

```
>setPlotRange(0,5,-2,3);
```

```
>plotPoint(mxmeval("B"),"B");
```

```
>plotPoint(mxmeval("C"),"C");
```

```
>plotPoint(mxmeval("A"),"A");
```

```
>plotSegment(mxmeval("A"),mxmeval("C"));
```

```
>plotSegment(mxmeval("B"),mxmeval("C"));
```

```
>plotSegment(mxmeval("B"),mxmeval("A")):
```

![](../images/TugasAplikom6Syaluna25030630012-071.png)

Menentukan Pusat Lingkarang Luar

Pusat lingkaran luar segitiga merupakan titik potong garis sumbu dari dua sisi segitiga. Misalkan:

$$h=\text{garis sumbu }AB$$

$$g=\text{garis sumbu }BC$$

Pusat lingkaran luar adalah titik potong kedua garis tersebut.

```
>h &= middlePerpendicular(A,B);
```

```
>g &= middlePerpendicular(B,C);
```

```
>U &= lineIntersection(h,g);
```

Jari-jari lingkaran luar diperoleh dari jarak pusat U ke salah satu titik sudut segitiga.

$$R=distance(U,B)$$

Dengan menggunakan perhitungan simbolik, diperoleh:

$$R=\frac{abc}{\sqrt{(a+b+c)(-a+b+c)(a-b+c)(a+b-c)}}$$

```
>&assume(a>0);
```

```
>$distance(U,B) | radcan
```

Hubungan Jari-Jari dan Sudut Segitiga

Dari hubungan geometri segitiga, diperoleh rumus jari-jari lingkaran luar:

$$R=\frac{a}{2\sin\alpha}$$

dengan a merupakan panjang sisi yang berhadapan dengan sudut

$$\alpha.$$

```
>$c^2/sin(computeAngle(A,B,C))^2 | factor
```

### 4.2 Garis Euler dan Parabola

4.2.1 Garis Euler

Garis Euler merupakan garis yang melalui beberapa titik penting pada segitiga, antara lain:

1. Titik berat (centroid).

2. Pusat lingkaran luar (circumcenter).

3. Titik tinggi (orthocenter).

4. Pusat lingkaran sembilan titik (nine-point circle).

Garis Euler berlaku untuk segitiga yang bukan segitiga sama sisi.

Menentukan Titik Sudut Segitiga

Diberikan segitiga ABC dengan titik sudut:

$$A=(-1,-1)$$

$$B=(2,0)$$

$$C=(1,2)$$

Titik-titik tersebut digunakan untuk menentukan garis Euler.

```
>A::=[-1,-1];
```

```
>B::=[2,0];
```

```
>C::=[1,2];
```

```
>setPlotRange(3);
```

```
>plotPoint(A,"A");
```

```
>plotPoint(B,"B");
```

```
>plotPoint(C,"C");
```

```
>plotSegment(A,B,"");
```

```
>plotSegment(B,C,"");
```

```
>plotSegment(C,A,""):
```

![](../images/TugasAplikom6Syaluna25030630012-083.png)

Menghitung Luas Segitiga

Luas segitiga dapat dihitung menggunakan rumus determinan:

$$L=\frac{1}{2}\left|\begin{vmatrix}x_A&y_A&1\\x_B&y_B&1\\x_C&y_C&1\end{vmatrix}\right|$$

Hasil perhitungan luas segitiga ABC adalah:

$$L=\frac{7}{2}$$

```
>$areaTriangle(A,B,C)
```

Menentukan Persamaan Salah Satu Sisi Segitiga

Garis yang melalui titik A dan B dinyatakan dengan:

$$c=lineThrough(A,B)$$

Persamaan garis diperoleh menggunakan fungsi getLineEquation.

```
>c &= lineThrough(A,B);
```

```
>$getLineEquation(c,x,y)
```

Bentuk Hesse

Bentuk Hesse digunakan untuk menentukan jarak bertanda suatu titik terhadap garis. Untuk garis AB dan titik C, jarak bertanda dihitung dengan fungsi getHesseForm.

```
>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])
```

Menentukan Lingkaran Luar

Lingkaran luar segitiga merupakan lingkaran yang melalui ketiga titik sudut A, B, dan C. Persamaan lingkaran diperoleh menggunakan fungsi circleThrough(A,B,C). Pusat lingkaran diperoleh menggunakan fungsi getCircleCenter.

```
>LL &= circleThrough(A,B,C);
```

```
>$getCircleEquation(LL,x,y);
```

```
>O &= getCircleCenter(LL);
```

```
>$O
```

Lingkaran luar dan pusatnya kemudian digambarkan pada bidang koordinat.

```
>plotCircle(LL());
```

```
>plotPoint(O(),"O"):
```

![](../images/TugasAplikom6Syaluna25030630012-092.png)

Menentukan Titik Tinggi

Titik tinggi atau orthocenter adalah titik potong ketiga garis tinggi segitiga. Untuk menentukan titik tinggi, dicari titik potong dua garis yang masing-masing tegak lurus terhadap sisi di hadapannya.

```
>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),perpendicular(B,lineThrough(A,C)));
```

```
>$H
```

Menentukan Garis Euler

Garis Euler melalui titik tinggi H dan pusat lingkaran luar O.

Persamaan garis Euler diperoleh dari:

$$el=lineThrough(H,O)$$

Garis tersebut kemudian digambarkan bersama segitiga.

```
>el &= lineThrough(H,O);
```

```
>$getLineEquation(el,x,y);
```

```
>plotPoint(H(),"H");
```

```
>plotLine(el(),"Garis Euler"):
```

![](../images/TugasAplikom6Syaluna25030630012-095.png)

Menentukan Titik Berat

Titik berat segitiga merupakan rata-rata koordinat ketiga titik sudutnya.

$$M=\frac{A+B+C}{3}$$

Titik berat terletak pada garis Euler.

```
>M &= (A+B+C)/3;
```

```
>$getLineEquation(el,x,y) with [x=M[1],y=M[2]];
```

```
>plotPoint(M(),"M"):
```

![](../images/TugasAplikom6Syaluna25030630012-097.png)

Hubungan antara titik berat, titik tinggi, dan pusat lingkaran luar adalah:

$$MH=2MO$$

Artinya, titik berat membagi ruas garis yang menghubungkan titik tinggi dan pusat lingkaran luar dengan perbandingan 2:1.

```
>$distance(M,H)/distance(M,O)|radcan
```

Menghitung Sudut Segitiga

Besar sudut segitiga dapat dihitung menggunakan fungsi computeAngle.

Sudut yang dibentuk oleh titik A, C, dan B dihitung dengan:

$$\angle ACB=computeAngle(A,C,B)$$

```
>$computeAngle(A,C,B), degprint(%())
```

Menentukan Pusat Lingkaran Dalam

Pusat lingkaran dalam merupakan titik potong garis bagi sudut segitiga.

Pusat lingkaran dalam diperoleh dari perpotongan dua garis bagi sudut:

$$Q=lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))$$

Jari-jari lingkaran dalam merupakan jarak titik Q ke salah satu sisi segitiga.

```
>Q &= lineIntersection(
```
```text
angleBisector(A,C,B),
angleBisector(C,B,A)
)|radcan;
```

```
>$Q
```

```
>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp;
```

```
>$r
```

```
>LD &= circleWithCenter(Q,r);
```

```
>plotCircle(LD()):
```

4.2.2 Parabola

Parabola merupakan tempat kedudukan titik-titik yang memiliki jarak sama terhadap sebuah titik tetap (fokus) dan sebuah garis tetap (direktriks). Pada contoh ini, akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama terhadap titik C dan garis AB. Syaratnya:

$$distance(T,C)=distance(T,AB)$$

```
>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C);
```

```
>$p='0
```

Persamaan tempat kedudukan diperoleh dari selisih jarak titik terhadap garis AB dan titik C yang sama dengan nol. Persamaan tersebut digambarkan sebagai kurva pada bidang koordinat.

```
>plot2d(p,level=0,add=1,contourcolor=6):
```

Menentukan Persamaan Parabola

Persamaan sebelumnya memuat bentuk akar sehingga penyelesaian langsung terhadap y tidak dapat diperoleh dengan mudah. Untuk memperoleh bentuk fungsi, kedua ruas dikuadratkan. Hasilnya dapat memunculkan solusi tambahan (solusi semu), sehingga hasil harus diperiksa kembali ke persamaan awal.

```
>akar &= solve(
```
```text
getHesseForm(lineThrough(A,B),x,y,C)^2
-distance([x,y],C)^2,y
);
```

```
>akar
```
```text
        [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26,
                              y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
```

Diperoleh dua kemungkinan penyelesaian. Salah satu cabang persamaan yang digunakan adalah:

$$y=-3x-\sqrt{70}\sqrt{9-2x}+26$$

Persamaan tersebut menggambarkan parabola yang telah mengalami rotasi.

```
>plot2d(&rhs(akar[1]),add=1):
```

Membentuk Fungsi Parabola

Cabang pertama persamaan parabola dibentuk menjadi fungsi:

$$g(x)=-3x-\sqrt{70}\sqrt{9-2x}+26$$

Fungsi ini digunakan untuk menentukan titik-titik pada kurva parabola.

```
>function g(x) &= rhs(akar[1]);
```

```
>$'g(x)=g(x)
```

Memeriksa Kesamaan Jarak

Diambil titik T pada kurva parabola dengan absis x=-1.

$$T=(-1,g(-1))$$

Selanjutnya, dihitung jarak titik T ke titik C.

```
>T &=[-1,g(-1)];
```

```
>dTC &= distance(T,C);
```

```
>$fullratsimp(dTC)
```

```
>$float(%)
```

Berikutnya, ditentukan proyeksi titik T pada garis AB.

$$U=projectToLine(T,lineThrough(A,B))$$

Jarak titik T ke garis AB dihitung melalui jarak T ke titik proyeksinya, yaitu U.

```
>U &= projectToLine(T,lineThrough(A,B));
```

```
>$U
```

```
>dU2AB &= distance(T,U);
```

```
>$fullratsimp(dU2AB)
```

```
>$float(%)
```

Hasil perhitungan menunjukkan:

$$distance(T,C)=distance(T,AB)$$

Dengan demikian, titik T memenuhi syarat sebagai titik pada parabola, yaitu memiliki jarak yang sama terhadap titik C dan garis AB. Pemeriksaan yang sama dapat dilakukan dengan memilih titik T lain pada kurva tersebut.

## BAB V TRIGONOMETRI RASIONAL

### 5.1 Trigonometri Rasional

Trigonometri rasional menggunakan dua konsep utama:

1. Quadrance (q): kuadrat dari jarak

$$q=d^2$$

2. Spread (s): kuadrat sinus sudut antara dua garis

$$s=\sin^2\theta$$

Teorema Pythagoras

$$a+b=c$$

Cross Law:

$$(b+c-a)^2=4bc(1-s_a)$$

Keterangan:

, b, c adalah quadrance sisi segitiga dan s_a adalah spread sudut A.

```
>load geometry;
```

```
>a &= 3^2;
```

```
>b &= 4^2;
```

```
>c &= 5^2;
```

```
>&a+b=c
```
```text
                               25 = 25
```

```
>sa &= a/c;
```

```
>$sa
```

```
>$crosslaw(a,b,c,sa)
```

```
>$spread(a,b,c)
```

### 5.2 Rumus Heron

Rumus Heron digunakan untuk menentukan luas segitiga berdasarkan panjang ketiga sisinya. Dalam trigonometri rasional, kuadrat luas segitiga diperoleh dari hasil perkalian quadrance sisi-sisinya dan spread.

$$L^2=\frac{(a+b+c)(-a+b+c)(a-b+c)(a+b-c)}{16}$$

```
>&remvalue(a,b,c,sb,ha);
```

```
>$spread(b^2,c^2,a^2), $factor(%*c^2*a^2/4)
```

### 5.3 Aturan Triple Spread

Tiga spread dalam suatu segitiga memenuhi aturan

$$(s_a+s_b+s_c)^2=2(s_a^2+s_b^2+s_c^2)+4s_as_bs_c$$

Aturan ini digunakan untuk menentukan hubungan antara tiga spread, termasuk ketika sudut dijumlahkan atau dibagi.

```
>$triplespread(sa,sb,sc)
```

```
>$solve(triplespread(x,x,x),x)
```

```
>$triplespread(x,y,1)
```

```
>$solve(%,x)
```

### 5.4 Garis Bagi Sudut

Garis bagi sudut membagi suatu sudut menjadi dua sudut yang sama besar. Spread sudut hasil pembagian dapat ditentukan menggunakan aturan triple spread. Selanjutnya, panjang garis bagi dapat dihitung menggunakan spread law.

```
>C&:=[0,0];
```

```
>A&:=[4,0];
```

```
>B&:=[0,3];
```

```
>$triplespread(x,x,a/(a+b))
```

```
>$solve(%,x)
```

### 5.5 Sudut Tali Busur (Chord Angle)

Chord Angle Theorem menyatakan bahwa spread sudut keliling sama dengan setengah spread sudut pusat yang menghadap tali busur yang sama. Hubungan spread

$$s_{\text{keliling}}=\frac{1}{4r}$$

dengan r merupakan quadrance jari-jari lingkaran.

```
>$spread(b,a,c)*rabc | ratsimp
```

```
>$doublespread(b/(4*r))-spread(b,r,r) | ratsimp
```

### 5.6 Jarak Minimal pada Bidang

Jarak minimal dicari dengan menentukan titik yang menghasilkan jumlah jarak terkecil terhadap beberapa titik tetap.

- Satu titik: minimum berada di titik tersebut.
- Dua titik: minimum berada pada ruas garis penghubung kedua titik.
- Tiga titik: jika salah satu sudut segitiga lebih dari 120°, minimum berada di titik sudut tersebut. Jika semua sudut kurang dari 120°, minimum berada di titik Fermat.
- Empat titik: titik minimum dapat dicari menggunakan optimasi numerik.

Fungsi EMT:

- d1, d2, d3, d4: fungsi jumlah jarak.
- fcontour(): menggambar garis kontur.
- plot3d(): menggambar permukaan.
- neldermin(): mencari titik minimum numerik.

```
>A=[-1,-1];
```

```
>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)
```

```
>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):
```

```
>B=[1,-1];
```

```
>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)
```

```
>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):
```

```
>C=[-4,1];
```

```
>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)
```

```
>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4):
```

### 5.7 Bola Dandelin dengan Povray

Bola Dandelin merupakan bola yang menyinggung kerucut dan bidang potongnya. Perhitungan dilakukan dengan:

1. Menentukan garis pembentuk kerucut dan bidang potong.

2. Menghitung jarak titik terhadap garis.

3. Menentukan pusat dan jari-jari bola dari kesamaan jarak.

4. Membuat visualisasi tiga dimensi menggunakan Povray.

Visualisasi memerlukan program Povray yang telah terpasang.

```
>load geometry;
```

```
>g1 &= lineThrough([0,0],[1,a]);
```

```
>g2 &= lineThrough([0,0],[-1,a]);
```

```
>g &= lineThrough([-1,0],[1,1]);
```

```
>P &= [0,u];
```

```
>d1 &= distance(P,projectToLine(P,g1));
```

```
>d &= distance(P,projectToLine(P,g));
```

```
>sol &= solve(d1^2=d^2,u);
```

```
>$sol
```

### 5.8 Geometri Bumi

Geometri bumi menggunakan geometri bola untuk menentukan posisi, jarak, arah, dan luas pada permukaan bumi. Koordinat geografis dinyatakan dalam radian:

- Lintang utara bernilai positif dan selatan negatif.
- Bujur timur bernilai positif dan barat negatif.

Fungsi EMT:

- sposprint(): menampilkan koordinat geografis.
- svector(): menghitung arah dan jarak pada bola ideal.
- esdist(): menghitung perkiraan jarak di bumi.
- esdir(): menghitung arah perjalanan.
- esarea(): menghitung luas segitiga pada bumi.
- saddvector() dan esadd(): menambahkan vektor ke posisi.
- navigate(): menentukan titik-titik lintasan perjalanan.

Lintasan terpendek di permukaan bumi mengikuti lingkaran besar. Karena itu, arah perjalanan perlu disesuaikan sepanjang perjalanan.

```
>load "spherical.e";
```

```
>FMIPA=[rad(-7,-46.467),rad(110,23.05)];
```

```
>Solo=[rad(-7,-34.333),rad(110,49.683)];
```

```
>sposprint(FMIPA)
```
```text
S 7°46.467' E 110°23.050'
```

```
>br=svector(FMIPA,Solo);
```

```
>degprint(br[1])
```
```text
65°20'26.60''
```

```
>br[2]*rearth(7)->km
```
```text
53.8192923514
```

```
>esdist(FMIPA,Solo)->" km"
```
```text
53.8940045493 km
```

```
>sdegprint(esdir(FMIPA,Solo))
```
```text
     65.34°
```

### 5.9 Latihan

1. Menggambar Segi-n Beraturan

Diketahui:

- Titik pusat O = (h,k)
- Banyak sisi = n
- Jari-jari lingkaran luar = r

Penyelesaian:

Sudut pusat setiap sisi:

$$\theta = \frac{360^\circ}{n}$$

Koordinat titik sudut ke-i:

$$x_i = h+r\cos\left(\alpha+i\theta\right)$$

$$y_i = k+r\sin\left(\alpha+i\theta\right)$$

dengan:

- n ganjil: pilih \alpha = 90^\circ.
- n genap: pilih \alpha = 0^\circ.

Hubungkan seluruh titik secara berurutan hingga membentuk segi-n beraturan.

```
>O := [0,0];
```

```
>n := 5;
```

```
>r := 3;
```

```
>alpha := 90°;
```

```
>theta := 360°/n;
```

```
>P := [];
```

```
>for i=0 to n-1, P = P | (O+r*[cos(alpha+i*theta),sin(alpha+i*theta)]); end;
```

```
>$P
```

2. Menggambar Parabola melalui Tiga Titik

Misalkan diketahui tiga titik:

$$A(x_1,y_1),\ B(x_2,y_2),\ C(x_3,y_3)$$

Bentuk umum parabola:

$$y=ax^2+bx+c$$

Substitusikan ketiga titik:

$$y_1=ax_1^2+bx_1+c$$

$$y_2=ax_2^2+bx_2+c$$

$$y_3=ax_3^2+bx_3+c$$

Selesaikan sistem persamaan tersebut untuk memperoleh a, b, dan c. Persamaan parabola diperoleh dengan memasukkan nilai a, b, dan c ke bentuk umum.

```
>A := [0,1];
```

```
>B := [1,2];
```

```
>C := [2,5];
```

```
>sol &= solve([a*A[1]^2+b*A[1]+c=A[2], a*B[1]^2+b*B[1]+c=B[2], a*C[1]^2+b*C[1]+c=C[2]
```
```text
],[a,b,c]);
```

```
>$sol
```

3. Segi-4 Garis Singgung

Diketahui segi-4 ABCD.

Penyelesaian:

1. Tentukan garis bagi sudut pada setiap titik sudut.

2. Periksa apakah keempat garis bagi tersebut berpotongan di satu titik, yaitu I.

3. Jika berpotongan di satu titik, tentukan jarak titik I ke salah satu sisi sebagai jari-jari lingkaran dalam.

4. Gambarkan lingkaran berpusat di I dengan jari-jari tersebut.

Syarat garis singgung:

$$d(I,AB)=d(I,BC)=d(I,CD)=d(I,DA)=r$$

Catatan:

ada soal tertulis syarat hasil kali panjang sisi-sisi yang berhadapan sama. Namun, untuk segi-4 garis singgung, hubungan yang dikenal adalah jumlah panjang sisi-sisi yang berhadapan sama:

$$AB+CD=BC+DA$$

Hubungan tersebut dikenal sebagai teorema Pitot.

```
>load geometry;
```

```
>A := [0,0];
```

```
>B := [4,0];
```

```
>C := [3,3];
```

```
>D := [0,2];
```

```
>plotPoint(A,"A");
```

```
>plotPoint(B,"B");
```

```
>plotPoint(C,"C");
```

```
>plotPoint(D,"D");
```

```
>plotSegment(A,B);
```

```
>plotSegment(B,C);
```

```
>plotSegment(C,D);
```

```
>plotSegment(D,A);
```

```
>AB := distance(A,B);
```

```
>BC := distance(B,C);
```

```
>CD := distance(C,D);
```

```
>DA := distance(D,A);
```

```
>AB+CD
```
```text
7.16227766017
```

```
>BC+DA
```
```text
5.16227766017
```

Contoh:

Untuk titik A(0,0), B(4,0), C(3,3), dan D(0,2), diperoleh:

$$AB=4$$

$$BC=\sqrt{10}$$

$$CD=\sqrt{10}$$

$$DA=2$$

Perbandingan jumlah sisi berhadapan:

$$AB+CD=4+\sqrt{10}$$

$$BC+DA=2+\sqrt{10}$$

Keduanya tidak sama. Jadi, segi-4 tersebut bukan segi-4 garis singgung.

4. Menggambar Elips

Diketahui dua titik fokus P dan Q. Elips merupakan tempat kedudukan titik-titik yang jumlah jaraknya terhadap kedua fokus selalu konstan.

Persamaan definisi elips:

$$d(X,P)+d(X,Q)=2a$$

dengan:

- P dan Q merupakan titik fokus.
- X merupakan titik pada elips.
- 2a merupakan konstanta jumlah jarak.

Untuk menggambar elips, tentukan beberapa titik X yang memenuhi persamaan tersebut, kemudian hubungkan titik-titiknya.

```
>load geometry;
```

```
>P := [-2,0];
```

```
>Q := [2,0];
```

```
>a := 3;
```

```
>function f(x,y) := sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2)-2*a;
```

```
>fcontour("f",-4,4,-3,3):
```

![](../images/TugasAplikom6Syaluna25030630012-165.png)

5. Menggambar Hiperbola

Diketahui dua titik fokus P dan Q. Hiperbola merupakan tempat kedudukan titik-titik yang selisih jaraknya terhadap kedua fokus selalu konstan.

Persamaan definisi hiperbola:

$$|d(X,P)-d(X,Q)|=2a$$

dengan:

- P dan Q merupakan titik fokus.
- X merupakan titik pada hiperbola.
- 2a merupakan konstanta selisih jarak.

Untuk menggambar hiperbola, tentukan beberapa titik X yang memenuhi persamaan tersebut, kemudian hubungkan titik-titiknya.

```
>load geometry;
```

```
>P:= [-2,0];
```

```
>Q:= [2,0];
```

```
>a:= 1;
```

```
>function f(x,y) := abs(sqrt((x-P[1])^2+(y-P[2])^2)-sqrt((x-Q[1])^2+(y-Q[2])^2))-2*a;
```

```
>fcontour("f",-5,5,-4,4):
```

![](../images/TugasAplikom6Syaluna25030630012-167.png)

```
>
```
