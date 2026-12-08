# MENGGAMBAR PLOT 3D DENGAN EMT

Nama: Syaluna Alga Saputri  
NIM: 25030630012  
Program Studi: Matematika  
Kelas: E  
Mata Kuliah: Aplikasi Komputer

**PENDAHULUAN**

Grafik tiga dimensi (3D) digunakan untuk memvisualisasikan fungsi dua variabel, data titik dalam ruang, kurva parametrik, dan permukaan implisit. Grafik 3D melibatkan tiga koordinat, yaitu x, y, dan z, sehingga bentuk objek matematika dapat diamati dalam ruang.

Euler Math Toolbox (EMT) menyediakan perintah plot3d untuk menggambar berbagai jenis grafik 3D. Grafik dapat dibuat dari ekspresi fungsi, fungsi yang telah didefinisikan, maupun data koordinat. EMT juga menyediakan pengaturan warna, kontur, pencahayaan, sudut pandang, serta interaksi pengguna untuk membantu pengamatan grafik.

**TUJUAN**

1. Memahami konsep grafik fungsi dua variabel dan visualisasi objek dalam ruang tiga dimensi.

2. Menggunakan EMT untuk menggambar grafik 3D dari berbagai bentuk masukan.

3. Mengatur tampilan, warna, kontur, dan sudut pandang grafik 3D.

4. Memahami hasil visualisasi fungsi, data, kurva parametrik, dan permukaan implisit.

5. Mengenal diagram batang 3D, mode anaglif, serta visualisasi menggunakan Povray.

**1. Menggambar Grafik Fungsi Dua Variabel dalam Bentuk Ekspresi Langsung**

Grafik fungsi dua variabel dapat dinyatakan dalam bentuk:

$$z=f(x,y)$$

Dalam EMT, fungsi dapat langsung dituliskan sebagai ekspresi pada perintah plot3d. Parameter r digunakan untuk menentukan daerah grafik berbentuk persegi yang berpusat di (0,0), yaitu dari -r sampai r pada arah x dan y.

Gambarkan grafik fungsi berikut dalam ruang tiga dimensi:

$$z=x^2+\sin y$$

dengan batas:

$$-\pi\leq x\leq\pi,\quad -\pi\leq y\leq\pi$$

```
>aspect(1.5);
```

```
>plot3d("x^2+sin(y)",r=pi):
```

![](../images/TugasAplikom4Syaluna25030630012-008.png)

Grafik memperlihatkan permukaan tiga dimensi yang terbentuk dari penjumlahan x^2 dan sin(y). Komponen x^2 membentuk lengkungan parabola, sedangkan sin(y) menghasilkan gelombang sepanjang arah y. Perintah aspect(1.5) mengatur perbandingan ukuran tampilan grafik.

**2. Menggambar Grafik Fungsi Dua Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi**

Rumus fungsi dapat disimpan terlebih dahulu dalam variabel ekspresi. Variabel tersebut kemudian digunakan sebagai masukan pada plot3d. Cara ini memudahkan penggunaan kembali atau penggantian rumus fungsi.

Simpan fungsi berikut ke dalam variabel expr, kemudian gambarkan grafiknya:

$$z=x^2+y^2$$

```
>expr:="x^2+y^2";
```

```
>plot3d(expr,r=2):
```

![](../images/TugasAplikom4Syaluna25030630012-011.png)

Grafik membentuk paraboloid yang terbuka ke atas. Titik terendahnya berada di (0,0,0), karena x^2+y^2 bernilai minimum 0 saat x=0 dan y=0. Rumus disimpan dalam variabel expr sehingga dapat digunakan kembali tanpa mengetik ulang ekspresi.

**3. Menggambar Grafik Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Numerik**

Fungsi numerik didefinisikan menggunakan operator :=. Fungsi ini dapat menerima dua masukan, yaitu x dan y, kemudian menghasilkan nilai z. Nama fungsi tersebut dapat digunakan dalam ekspresi yang diberikan kepada plot3d.

Definisikan fungsi numerik:

$$f(x,y)=x^2-y^2$$

Kemudian gambarkan grafiknya pada daerah:

$$-2\leq x\leq2,\quad -2\leq y\leq2$$

```
>function f(x,y):=x^2-y^2;
```

```
>plot3d("f(x,y)",a=-2,b=2,c=-2,d=2):
```

![](../images/TugasAplikom4Syaluna25030630012-015.png)

Grafik membentuk permukaan pelana. Pada y=0, fungsi menjadi z=x^2, sedangkan pada x=0, fungsi menjadi z=-y^2. Kedua arah memiliki kelengkungan yang berlawanan sehingga permukaan tidak seluruhnya terbuka ke atas atau ke bawah.

**4. Menggambar Grafik Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Simbolik**

Fungsi simbolik didefinisikan menggunakan operator &=. Bentuk simbolik memungkinkan rumus fungsi disimpan sebagai ekspresi matematika. Fungsi tersebut kemudian dapat digunakan untuk menggambar permukaan 3D melalui plot3d.

Definisikan fungsi simbolik:

$$f(x,y)=\sin x+\cos y$$

Kemudian gambarkan grafiknya pada daerah:

$$-\pi\leq x\leq\pi,\quad -\pi\leq y\leq\pi$$

```
>function f(x,y)&=sin(x)+cos(y);
```

```
>plot3d("f(x,y)",a=-pi,b=pi,c=-pi,d=pi):
```

![](../images/TugasAplikom4Syaluna25030630012-019.png)

Grafik membentuk permukaan bergelombang. Fungsi sin(x) menghasilkan perubahan nilai sepanjang arah x, sedangkan cos(y) menghasilkan perubahan sepanjang arah y. Kombinasi keduanya menghasilkan permukaan dengan puncak dan lembah.

Perbedaan utama kedua definisi fungsi adalah operatornya: := digunakan untuk fungsi numerik, sedangkan &= digunakan untuk fungsi simbolik.

**5. Menggambar Data x, y, z pada Ruang Tiga Dimensi**

Selain menggunakan ekspresi fungsi, EMT dapat menggambar permukaan dari data koordinat. Untuk membentuk permukaan, data x, y, dan z dapat disusun dalam bentuk matriks yang mewakili titik-titik pada suatu kisi.

Perintah plot3d dapat menerima tiga matriks koordinat. Setiap posisi yang bersesuaian pada ketiga matriks membentuk satu titik (x,y,z).

Buat data koordinat untuk fungsi:

$$z=xy$$

pada daerah:

$$-1\leq x\leq1,\quad -1\leq y\leq1$$

Kemudian gambarkan permukaannya.

```
>t=-1:0.01:1;
```

```
>s=(-1:0.1:1)';
```

```
>plot3d(t,s,t*s,grid=10):
```

![](../images/TugasAplikom4Syaluna25030630012-023.png)

Vektor t menyimpan nilai x, sedangkan vektor s menyimpan nilai y dalam bentuk vektor kolom. Perkalian t*s membentuk matriks nilai z=xy. Grafik menghasilkan permukaan pelana. Opsi grid=10 menampilkan garis kisi dengan 10 interval pada setiap arah.

**6. Grafik 3D Interaktif dan Animasi Grafik 3D**

Grafik interaktif memungkinkan pengguna mengubah sudut pandang atau memperbesar dan memperkecil tampilan secara langsung. Pada plot3d, opsi >user mengaktifkan interaksi pengguna.

Tombol yang dapat digunakan antara lain:

- Tombol panah: mengubah sudut pandang.
- + dan -: memperbesar atau memperkecil tampilan.
- Spasi: mengembalikan tampilan ke posisi awal.
- Enter: mengakhiri interaksi.

Animasi dapat dibuat dengan menghasilkan serangkaian tampilan grafik yang berubah, misalnya melalui fungsi rotate yang tersedia pada EMT.

Gambarkan fungsi:

$$z=e^{-x^2+y^2}$$

Aktifkan interaksi agar sudut pandang grafik dapat diubah.

```
>plot3d("exp(-x^2+y^2)",>user,title="Gunakan tombol panah untuk memutar grafik"):
```

![](../images/TugasAplikom4Syaluna25030630012-026.png)

Grafik menampilkan permukaan fungsi eksponensial. Setelah tampilan interaktif aktif, tombol panah dapat digunakan untuk mengubah sudut pandang, sedangkan tombol + dan - mengatur pembesaran. Tekan Enter untuk mengakhiri interaksi.

Buat fungsi untuk menggambar permukaan, kemudian gunakan rotate untuk menghasilkan perubahan sudut pandang.

```
>function testplot():= plot3d("x^2+y^2");
```

```
>rotate("testplot");
```

```
>testplot():
```

![](../images/TugasAplikom4Syaluna25030630012-027.png)

Fungsi testplot menggambar permukaan paraboloid. Perintah rotate("testplot") menggunakan fungsi tersebut untuk membuat rangkaian tampilan dengan perubahan sudut pandang. Perintah testplot() di bagian akhir menampilkan kembali grafik.

Catatan: proses animasi dapat bergantung pada dukungan tampilan dan versi EMT yang digunakan.

**7. Menggambar Fungsi Parametrik Tiga Dimensi**

Kurva parametrik tiga dimensi dinyatakan melalui tiga koordinat yang bergantung pada satu parameter t:

$$x=x(t),\quad y=y(t),\quad z=z(t)$$

Parameter t menentukan posisi titik pada kurva. Dalam EMT, koordinat kurva dapat dihitung terlebih dahulu sebagai vektor, kemudian digambarkan dengan plot3d dan opsi >wire.

Gambarkan kurva parametrik:

$$x=\sin t,\quad y=\cos t,\quad z=\frac{t}{10}$$

dengan:

$$0\leq t\leq8\pi$$

```
>t=linspace(0,8*pi,500);
```

```
>plot3d(sin(t),cos(t),t/10,>wire,zoom=3):
```

![](../images/TugasAplikom4Syaluna25030630012-032.png)

Grafik membentuk kurva heliks. Koordinat x dan y menghasilkan gerakan melingkar, sedangkan z meningkat seiring bertambahnya t sehingga kurva bergerak naik. Perintah linspace menghasilkan 500 nilai parameter untuk membentuk kurva dengan lebih halus.

**8. Menggambar Fungsi Implisit Tiga Dimensi**

Permukaan implisit dinyatakan dalam bentuk:

$$F(x,y,z)=0$$

Berbeda dengan fungsi eksplisit z=f(x,y), permukaan implisit tidak harus dituliskan dengan z sebagai subjek. EMT dapat memvisualisasikan himpunan titik yang memenuhi persamaan tersebut melalui fitur implicit pada plot3d.

Gambarkan permukaan bola yang memenuhi persamaan:

$$x^2+y^2+z^2-4=0$$

```
>plot3d("x^2+y^2+z^2-4",r=2,>implicit,zoom=2.5):
```

![](../images/TugasAplikom4Syaluna25030630012-036.png)

Persamaan tersebut setara dengan:

$$x^2+y^2+z^2=4$$

Grafik yang dihasilkan adalah permukaan bola berpusat di (0,0,0) dengan jari-jari 2. Opsi >implicit mengaktifkan visualisasi permukaan implisit. Parameter r menentukan rentang simetris awal untuk tampilan grafik.

**9. Menggambar Titik pada Ruang Tiga Dimensi**

Sebuah titik dalam ruang tiga dimensi dinyatakan dengan koordinat:

$$P=(x,y,z)$$

Koordinat x menunjukkan posisi pada arah x, y pada arah y, dan z pada arah z. EMT dapat menampilkan sekumpulan titik menggunakan tiga vektor koordinat dan opsi points=true.

Gambarkan titik-titik berikut pada ruang tiga dimensi:

$$P_1=(0,0,0),\quad P_2=(1,1,2)$$

$$P_3=(-1,1,1),\quad P_4=(0,-1,3)$$

```
>x=[0,1,-1,0];
```

```
>y=[0,1,1,-1];
```

```
>z=[0,2,1,3];
```

```
>plot3d(x,y,z,points=true,style="."):
```

![](../images/TugasAplikom4Syaluna25030630012-042.png)

Grafik menampilkan empat titik sesuai dengan koordinat yang diberikan. Vektor x, y, dan z menyimpan koordinat dari setiap titik secara berurutan. Opsi points=true digunakan untuk menampilkan data sebagai titik, bukan sebagai permukaan.

**10. Mengatur Tampilan, Warna, dan Sudut Pandang Grafik 3D**

Tampilan grafik 3D dapat diubah melalui beberapa parameter:

- angle: mengatur sudut pandang horizontal.
- height: mengatur ketinggian sudut pandang.
- zoom: mengatur pembesaran tampilan.
- color: menentukan warna permukaan.
- >spectral: menggunakan gradasi warna spektral.
- >hue: mengaktifkan pewarnaan dengan pencahayaan.
- frame: mengatur bingkai grafik.

Parameter tersebut membantu memperjelas bentuk dan posisi permukaan dalam ruang.

Gambarkan fungsi:

$$z=x^2+y^2$$

Gunakan warna spektral, garis kontur, dan sudut pandang tertentu.

```
>plot3d("x^2+y^2",r=2,>spectral,>contour,n=100,angle=45°,zoom=3):
```

![](../images/TugasAplikom4Syaluna25030630012-045.png)

Grafik membentuk paraboloid yang terbuka ke atas. Pewarnaan spektral membantu membedakan ketinggian permukaan, sedangkan garis kontur menunjukkan tingkat ketinggian yang sama. Parameter angle dan height mengubah sudut pandang, zoom mengatur pembesaran, dan n=100 meningkatkan jumlah titik perhitungan sehingga permukaan tampak lebih halus.

**11. Menampilkan Kontur dan Bidang Kontur Permukaan 3D**

Garis kontur menghubungkan titik-titik pada permukaan yang memiliki nilai fungsi sama. Untuk fungsi z=f(x,y), garis kontur pada ketinggian k memenuhi:

$$f(x,y)=k$$

EMT menyediakan opsi >contour untuk menampilkan garis kontur pada permukaan. Opsi >cp digunakan untuk menampilkan bidang kontur di bawah grafik. Nilai kontur tertentu dapat ditentukan menggunakan parameter level.

**Contoh 1 Garis kontur**

Gambarkan fungsi:

$$z=e^{-(x^2+y^2)}$$

Tampilkan permukaan berwarna spektral beserta garis konturnya.

```
>plot3d("exp(-x^2-y^2)",r=2,n=100,>contour,>spectral,angle=45°,height=20°):
```

![](../images/TugasAplikom4Syaluna25030630012-049.png)

Grafik membentuk permukaan berbentuk bukit dengan nilai tertinggi di sekitar titik (0,0). Nilai fungsi semakin kecil ketika jarak dari pusat bertambah. Garis kontur menunjukkan kumpulan titik dengan nilai fungsi yang sama.

**Contoh 2 Bidang kontur**

Gambarkan fungsi:

$$z=x^2+y^2$$

Tambahkan bidang kontur di bawah permukaan.

```
>plot3d("x^2+y^2",r=2,>cp,cpcolor=green,cpdelta=0.2):
```

![](../images/TugasAplikom4Syaluna25030630012-051.png)

Grafik menampilkan permukaan paraboloid beserta bidang kontur di bawahnya. Parameter cpcolor menentukan warna bidang kontur, sedangkan cpdelta mengatur jarak bidang kontur dari permukaan sesuai pengaturan EMT.

**12. Menggambar Grafik 3D dalam Modus Anaglif**

Modus anaglif menghasilkan tampilan grafik dengan dua warna berbeda, umumnya merah dan sian, untuk memberikan kesan kedalaman ketika dilihat menggunakan kacamata anaglif yang sesuai.

Dalam EMT, opsi >anaglyph dapat digunakan untuk mengaktifkan mode tersebut. Tampilan ini membantu memberikan kesan tiga dimensi yang lebih kuat, tetapi untuk melihat efek stereoskopisnya diperlukan kacamata merah-sian.

Gambarkan fungsi:

$$z=x^2+y^3$$

Tampilkan permukaan dengan garis kontur dalam modus anaglif.

```
>plot3d("x^2+y^3",>anaglyph,>contour,angle=30°):
```

![](../images/TugasAplikom4Syaluna25030630012-054.png)

Grafik menampilkan permukaan fungsi dengan garis kontur dan efek anaglif. Opsi >anaglyph menghasilkan tampilan dua warna untuk membantu menciptakan kesan kedalaman. Efek stereoskopis paling jelas jika grafik dilihat menggunakan kacamata merah-sian.

**13. Menggambar Diagram Batang Tiga Dimensi**

Diagram batang 3D digunakan untuk menyajikan nilai data dalam bentuk batang yang memiliki posisi dan tinggi. Pada EMT, diagram batang dapat dibuat menggunakan plot3d dengan parameter bar=true.

Data terdiri atas vektor posisi x, vektor posisi y, dan matriks z yang menyatakan nilai setiap batang.

Buat diagram batang 3D untuk fungsi:

$$z=x^2+y^2$$

pada daerah:

$$-1\leq x\leq1,\quad -1\leq y\leq1$$

```
>x=-1:0.1:1;
```

```
>y=x';
```

```
>z=x^2+y^2;
```

```
>xa=(x|1.1)-0.05;
```

```
>ya=(y_1.1)-0.05;
```

```
>plot3d(xa,ya,z,bar=true):
```

![](../images/TugasAplikom4Syaluna25030630012-058.png)

Grafik menampilkan nilai z dalam bentuk diagram batang tiga dimensi. Tinggi batang mengikuti nilai x^2+y^2, sehingga batang di daerah yang lebih jauh dari pusat cenderung lebih tinggi daripada batang di sekitar pusat.

Vektor xa dan ya menyesuaikan posisi batang agar terletak di sekitar koordinat data. Matriks z berisi nilai yang menentukan tinggi batang. Contoh ini mengikuti pola diagram batang pada dokumentasi EMT.

**14. Menggambar Permukaan Benda Putar**

Permukaan benda putar terbentuk ketika suatu kurva diputar mengelilingi sumbu tertentu. Untuk kurva dengan jari-jari r(t) yang diputar mengelilingi sumbu z, koordinat permukaannya dapat dituliskan:

$$X=r(t)\cos s$$

$$Y=r(t)\sin s$$

$$Z=t$$

Parameter t menentukan posisi sepanjang sumbu putar, sedangkan s menentukan sudut putaran dari 0 sampai 2p. EMT dapat menggambar permukaan tersebut dengan tiga matriks koordinat menggunakan plot3d.

Bentuk permukaan benda putar dengan jari-jari:

$$r(t)=1+t^2$$

untuk:

$$-1\leq t\leq1,\quad 0\leq s\leq2\pi$$

```
>t=-1:0.05:1;
```

```
>s=linspace(0,2*pi,80)';
```

```
>R=1+t^2;
```

```
>x=cos(s)*R;
```

```
>y=sin(s)*R;
```

```
>z=ones(size(s))*t;
```

```
>plot3d(x,y,z,>hue,<frame,zoom=3):
```

![](../images/TugasAplikom4Syaluna25030630012-065.png)

Grafik membentuk permukaan benda putar yang mengelilingi sumbu z. Jari-jari permukaan mengikuti fungsi 1+t^2, sehingga bagian permukaan di sekitar t=0 memiliki jari-jari lebih kecil daripada bagian di sekitar t=-1 dan t=1.

Matriks X, Y, dan Z menyimpan koordinat permukaan. Opsi >hue digunakan untuk memberikan pewarnaan berdasarkan pencahayaan, sedangkan <frame menyembunyikan bingkai grafik.

**15. Menggambar Grafik 3D dengan Povray di EMT**

Povray merupakan perangkat lunak perenderan grafik yang dapat digunakan melalui antarmuka EMT untuk menghasilkan visualisasi tiga dimensi dengan pencahayaan dan tampilan permukaan yang lebih realistis.

Pada EMT, fungsi pov3d dapat digunakan untuk menggambar permukaan dari fungsi dua variabel atau data koordinat. Penggunaan fitur ini memerlukan Povray yang telah terpasang dan dikonfigurasi agar dapat dijalankan dari EMT.

Gambarkan permukaan:

$$z=x^2+y^2$$

menggunakan Povray melalui EMT.

```
>load povray;
```

```
>defaultpovray="C:/Program Files/POV-Ray/v3.7/bin/pvengine.exe";
```

```
>pov3d("x^2+y^2",zoom=3);
```

![](../images/TugasAplikom4Syaluna25030630012-068.png)

```
>pov3d("x^2+y^3",axiscolor=red,angle=20°,look=povlook(blue,0.2),level=-1:0.5:1,zoom=3.8);
```

![](../images/TugasAplikom4Syaluna25030630012-069.png)

Grafik menghasilkan visualisasi permukaan paraboloid menggunakan antarmuka Povray. Parameter zoom mengatur pembesaran objek dalam tampilan.

Jika perintah tidak dapat dijalankan, periksa apakah Povray sudah terpasang dan apakah lokasi program Povray telah dikenali oleh EMT. Perintah load povray digunakan untuk memuat antarmuka Povray ke dalam EMT.

# KESIMPULAN

EMT menyediakan berbagai fasilitas untuk menggambar grafik tiga dimensi melalui perintah plot3d. Grafik dapat dibuat dari ekspresi langsung, variabel ekspresi, fungsi numerik, fungsi simbolik, data koordinat, kurva parametrik, dan permukaan implisit.

Selain itu, EMT mendukung visualisasi titik 3D, grafik interaktif, animasi sudut pandang, pengaturan warna dan kontur, modus anaglif, diagram batang 3D, serta permukaan benda putar. Untuk menghasilkan visualisasi dengan perenderan yang lebih realistis, EMT juga dapat dihubungkan dengan Povray.

Pemilihan metode dan parameter yang tepat membantu menghasilkan grafik yang sesuai dengan bentuk matematika yang ingin divisualisasikan.

```
>
```
