Nama: Syaluna Alga Saputri  
NIM: 25030630012  
Program Studi: Matematika  
Kelas: E  
Mata Kuliah: Aplikasi Komputer  
Tugas: Pekan 13-14

**ANALISIS DAN VISUALISASI DATA STATISTIKA DENGAN EMT**

## BAB I PENGELOLAAN DATA: MATRIKS, BERKAS, DAN INTERNET

### 1.1 Pengertian Matriks Data

Data statistika disusun dalam baris dan kolom. Di EMT susunan ini disimpan dalam bentuk matriks: satu baris mewakili satu pengamatan dan satu kolom mewakili satu peubah. EMT hanya memiliki matriks (dua dimensi). Vektor adalah matriks dengan satu baris.

### 1.2 Membuat Matriks dan Vektor

Tanda koma memisahkan kolom, tanda titik koma memisahkan baris. Operator titik dua membuat barisan dengan bentuk awal:langkah:akhir.

```
>A=[1,2,3;4,5,6;7,8,9]
```
```text
        1         2         3
        4         5         6
        7         8         9
```

```
>x=1:10
```
```text
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

```
>0:0.5:3
```
```text
[0,  0.5,  1,  1.5,  2,  2.5,  3]
```

Vektor dapat digabung dengan menaruhnya dalam kurung siku (pengganti fungsi c() pada R).

```
>v=[10.4, 5.6, 3.1, 6.4, 21.7]; [v,0,v]
```
```text
[10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]
```

Ukuran matriks diketahui dengan size.

```
>size(A)
```
```text
[3,  3]
```

### 1.3 Mengakses Elemen Matriks

- A[2,3]: elemen baris 2 kolom 3.
- A[,2]: seluruh kolom 2.
- A[1,]: seluruh baris 1.
- A[,2:3]: kolom 2 sampai 3.

```
>A[2,3]
```
```text
6
```

```
>A[,2]
```
```text
        2
        5
        8
```

```
>A[1,]
```
```text
[1,  2,  3]
```

```
>A[,2:3]
```
```text
        2         3
        5         6
        8         9
```

Indeks negatif dihitung dari belakang. Berbeda dengan R, v[-2] adalah elemen kedua dari belakang, bukan "tanpa elemen kedua". Perilaku R diperoleh dengan fungsi drop.

```
>v, v[1:3], v[-2]
```
```text
[10.4,  5.6,  3.1,  6.4,  21.7]
[10.4,  5.6,  3.1]
6.4
```

```
>drop(v,2)
```
```text
[10.4,  3.1,  6.4,  21.7]
```

Indeks boleh berulang.

```
>v[[1,2,2,1]]
```
```text
[10.4,  5.6,  5.6,  10.4]
```

Vektor logika berisi 0 dan 1. Untuk memilih elemen yang memenuhi syarat, gunakan nonzeros.

```
>v>5
```
```text
[1,  1,  0,  1,  1]
```

```
>v[nonzeros(v>5)]
```
```text
[10.4,  5.6,  6.4,  21.7]
```

EMT tidak mengenal nama untuk indeks. Fungsi sel berikut meniru hal tersebut.

```
>function pilih (v,i,s) := v[indexof(s,i)]
```

```
>s=["pertama","kedua","ketiga","keempat","kelima"];
```

```
>pilih(v,["pertama","ketiga"],s)
```
```text
[10.4,  3.1]
```

### 1.4 Transpos, Penggabungan Kolom, dan Operasi Matriks

Tanda petik tunggal (') adalah transpos. Tanda "|" menggabungkan kolom, sedangkan "_" menggabungkan baris.

```
>y=[2,3,1,5,6,3,7,8,9,8];
```

```
>D=x'|y'
```
```text
            1             2
            2             3
            3             1
            4             5
            5             6
            6             3
            7             7
            8             8
            9             9
           10             8
```

```
>A'
```
```text
            1             4             7
            2             5             8
            3             6             9
```

Perkalian matriks memakai titik, sedangkan "*" mengalikan elemen demi elemen.

```
>A.A
```
```text
           30            36            42
           66            81            96
          102           126           150
```

```
>A*A
```
```text
            1             4             9
           16            25            36
           49            64            81
```

Hasil kali luar (outer product) didapat dengan mengalikan vektor kolom dan vektor baris.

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

Pada matriks, mean() menghitung rata-rata setiap BARIS.

```
>mean(A)
```
```text
            2
            5
            8
```

```
>mean(A')
```
```text
            4
            5
            6
```

### 1.5 Mengubah Bentuk Matriks

Fungsi redim(v,m,n) mengubah vektor menjadi matriks m baris dan n kolom.

```
>X=redim(1:20,4,5)
```
```text
            1             2             3             4             5
            6             7             8             9            10
           11            12            13            14            15
           16            17            18            19            20
```

Nilai pada beberapa posisi sekaligus diubah dengan sebuah fungsi. Matriks diteruskan sebagai referensi, sehingga X asli ikut berubah.

```
>function setmatrixvalue (M, i, j, v) ...
loop 1 to max(length(i),length(j),length(v))
  M[i{#},j{#}] = v{#};
end;
endfunction
```

```
>setmatrixvalue(X,1:3,3:-1:1,0); X
```
```text
            1             2             0             4             5
            6             0             8             9            10
            0            12            13            14            15
           16            17            18            19            20
```

### 1.6 Menampilkan Matriks sebagai Tabel

writetable menampilkan matriks sebagai tabel. Opsi labc memberi judul kolom, labr memberi judul baris, wc mengatur lebar kolom, dan dc mengatur banyak desimal.

```
>writetable(D,labc=["x","y"])
```
```text
         x         y
         1         2
         2         3
         3         1
         4         5
         5         6
         6         3
         7         7
         8         8
         9         9
        10         8
```

### 1.7 Daftar (Collection)

Daftar bertipe collection memuat beberapa jenis data, diakses dengan nomor urut.

```
>L={{"Fred","Flintstone",40,[1990,1992]}}
```
```text
Fred
Flintstone
40
[1990,  1992]
```

```
>(L[4])[2]
```
```text
1992
```

### 1.8 Menulis dan Membaca Matriks pada Berkas

- writematrix(M,file): menulis matriks ke berkas.
- readmatrix(file): membaca matriks dari berkas.
- printfile(file): menampilkan isi berkas.
- fileremove(file): menghapus berkas.

Vektor acak ditulis sebagai kolom, sehingga setiap baris berkas berisi satu angka.

```
>a=random(1,100); mean(a), dev(a)
```
```text
0.474656416958
0.273269044817
```

```
>filename="test.dat";
```

```
>writematrix(a',filename);
```

```
>a=readmatrix(filename)';
```

```
>fileremove(filename);
```

```
>mean(a), dev(a)
```
```text
0.474656416958
0.273269044817
```

Rata-rata dan simpangan baku sama dengan sebelum disimpan.

### 1.9 Berkas CSV

Berkas CSV dengan pemisah koma dapat dibuka langsung di Excel pada sistem berbahasa Inggris.

```
>file="test.csv";
```

```
>M=random(3,3); writematrix(M,file);
```

```
>printfile(file)
```
```text
0.3851948295447791,0.1647187219937757,0.2364193238763337
0.9453990805702851,0.4486039858923009,0.1322563836545649
0.05854203737158011,0.1896780734521506,0.7775279023171736
```

```
>readmatrix(file)
```
```text
     0.385195      0.164719      0.236419
     0.945399      0.448604      0.132256
     0.058542      0.189678      0.777528
```

Beberapa matriks dapat ditulis dalam satu berkas, dipisahkan baris kosong.

```
>open(file,"w"); writematrix(M); writematrix(M'); close();
```

```
>open(file); A=readmatrix(); B=readmatrix(); A==B, close();
```
```text
            1             0             0
            0             1             0
            0             0             1
```

```
>fileremove(file);
```

Pada Excel berbahasa Indonesia atau Jerman, pemisah kolom adalah titik koma dan tanda desimal adalah koma. Berkas excel-data.csv adalah contohnya.

```
>printfile("excel-data.csv")
```
```text
0;1000;1000
1;1051,271096;1072,508181
2;1105,170918;1150,273799
3;1161,834243;1233,67806
4;1221,402758;1323,129812
5;1284,025417;1419,067549
6;1349,858808;1521,961556
7;1419,067549;1632,31622
8;1491,824698;1750,6725
9;1568,312185;1877,610579
10;1648,721271;2013,752707
```

Parameter >comma menggantikan koma desimal dengan titik desimal saat membaca.

```
>M=readmatrix("excel-data.csv",>comma)
```
```text
            0          1000          1000
            1       1051.27       1072.51
            2       1105.17       1150.27
            3       1161.83       1233.68
            4        1221.4       1323.13
            5       1284.03       1419.07
            6       1349.86       1521.96
            7       1419.07       1632.32
            8       1491.82       1750.67
            9       1568.31       1877.61
           10       1648.72       2013.75
```

```
>plot2d(M'[1],M'[2:3],>points,color=[red,green]'):
```

![](../images/TugasAplikom7Syaluna25030630012-003.png)

Matriks juga dapat ditulis dengan pemisah titik koma agar bisa dibuka di Excel Indonesia.

```
>file="test.csv";
```

```
>writematrix(random(5,3),file=file,separator=",");
```

```
>fileremove(file);
```

### 1.10 Membaca Angka dengan Fungsi Dasar

Angka dapat dibaca baris demi baris dengan getvectorline setelah berkas dibuka. Fungsi berikut berhenti di akhir berkas atau di baris kosong.

```
>file="test.csv"; M=random(3,3); writematrix(M,file);
```

```
>function myload (file) ...
open(file);
M=[];
repeat
  until eof();
  v=getvectorline(3);
  if length(v)>0 then M=M_v; else break; endif;
end;
close();
return M;
endfunction
```

```
>myload(file)
```
```text
     0.262956      0.993804      0.901832
     0.240796      0.635967      0.151086
     0.251504      0.333971      0.761139
```

Semua angka dapat dibaca sekaligus sebagai satu vektor dengan getvector.

```
>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)
```
```text
     0.262956      0.993804      0.901832
     0.240796      0.635967      0.151086
     0.251504      0.333971      0.761139
```

```
>fileremove(file);
```

### 1.11 Membaca Tabel dengan Judul dan Teks

Berkas table1.dat berisi hasil survei mahasiswa: jenis kelamin, umur, umur ibu, umur ayah, dan banyak saudara. Kolom 2 berisi teks m dan f yang diterjemahkan dengan argumen tok2. Argumen ini diberikan dengan tanda ":=".

```
>printfile("table1.dat",4)
```
```text
Person Sex Age Mother Father Siblings
1 m 29 58 61 1
2 f 26 53 54 2
3 m 24 49 55 1
```

```
>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);
```

```
>writetable(MS,labc=hd,tok2:=["m","f"])
```
```text
    Person       Sex       Age    Mother    Father  Siblings
         1         m        29        58        61         1
         2         f        26        53        54         2
         3         m        24        49        55         1
         4         f        25        56        63         3
         5         f        25        49        53         0
         6         f        23        55        55         2
         7         m        23        48        54         2
         8         m        27        56        58         1
         9         m        25        57        59         1
        10         m        24        50        54         1
        11         f        26        61        65         1
        12         m        24        50        52         1
        13         m        29        54        56         1
        14         m        28        48        51         2
        15         f        23        52        52         1
        16         m        24        45        57         1
        17         f        24        59        63         0
        18         f        23        52        55         1
        19         m        24        54        61         2
        20         f        23        54        55         1
```

Berkas table.dat berisi survei lain. Titik (.) berarti data tidak tersedia dan dibaca sebagai NAN. Kolom yang berisi teks disebutkan dengan ctok, dan EMT mengembalikan daftar teksnya (tok).

```
>printfile("table.dat",4)
```
```text
Person Sex Age Titanic Evaluation Tip Problem
1 m 30 n . 1.80 n
2 f 23 y g 1.80 n
3 f 26 y g 1.80 y
```

```
>ctok=[2,4,5,7];
```

```
>{MT,hd,tok}=readtable("table.dat",ctok=ctok);
```

```
>tok
```
```text
m
n
f
y
g
vg
```

```
>MT[1]
```
```text
[1,  1,  30,  2,  NAN,  1.8,  2]
```

```
>writetable(MT[1:6],labc=hd,ctok=ctok,tok=tok,wc=7)
```
```text
 Person    Sex    Age Titanic Evaluation    Tip Problem
      1      m     30       n          .    1.8       n
      2      f     23       y          g    1.8       n
      3      f     26       y          g    1.8       y
      4      m     33       n          .    2.8       n
      5      m     37       n          .    1.8       n
      6      m     28       y          g    2.8       y
```

Hasil readtable dapat disimpan sebagai daftar agar mudah dicetak ulang.

```
>Table={{readtable("table.dat",ctok=ctok)}};
```

```
>writetable(Table,ctok=ctok,wc=5)
```
```text
 Person  Sex  Age Titanic Evaluation  Tip Problem
      1    m   30       n          .  1.8       n
      2    f   23       y          g  1.8       n
      3    f   26       y          g  1.8       y
      4    m   33       n          .  2.8       n
      5    m   37       n          .  1.8       n
      6    m   28       y          g  2.8       y
      7    f   31       y         vg  2.8       n
      8    m   23       n          .  0.8       n
      9    f   24       y         vg  1.8       y
     10    m   26       n          .  1.8       n
     11    f   23       y         vg  1.8       y
     12    m   32       y          g  1.8       n
     13    m   29       y         vg  1.8       y
     14    f   25       y          g  1.8       y
     15    f   31       y          g  0.8       n
     16    m   26       y          g  2.8       n
     17    m   37       n          .  3.8       n
     18    m   38       y          g    .       n
     19    f   29       n          .  3.8       n
     20    f   28       y         vg  1.8       n
     21    f   28       y          m  2.8       y
     22    f   28       y         vg  1.8       y
     23    f   38       y          g  2.8       n
     24    f   27       y          m  1.8       y
     25    m   27       n          .  2.8       y
```

Berkas CSV dengan judul kolom pada baris pertama dibaca dengan opsi >clabs.

```
>printfile("sample.csv",4)
```
```text
female,read,write,math,hon,femalexmath
0,57,52,41,0,0
1,68,59,53,0,53
0,44,33,54,0,0
```

```
>{S,hs}=readtable("sample.csv",>clabs);
```

```
>writetable(S[1:5],labc=hs)
```
```text
    female      read     write      math       hon femalexmath
         0        57        52        41         0           0
         1        68        59        53         0          53
         0        44        33        54         0           0
         0        63        44        47         0           0
         0        47        52        57         0           0
```

### 1.12 Memecah dan Menganalisis Satu Baris Data

strtokens memecah teks menjadi token. Token dihitung dengan getmultiplicities.

```
>s1:="f m m f m m m f f f m m f"; s2:="f f f m m f f";
```

```
>tok:=["f","m"]
```
```text
f
m
```

```
>M:=getmultiplicities(tok,strtokens(s1))_getmultiplicities(tok,strtokens(s2));
```

```
>writetable(M,labc=tok,labr=1:2,wc=8)
```
```text
               f       m
       1       6       7
       2       5       2
```

Satu baris dengan tanggal, hari, dan angka berpemisah ribuan:

```
>line="2020-11-03,Tue,1'114.05"
```
```text
2020-11-03,Tue,1'114.05
```

```
>vt=strtokens(line)
```
```text
2020-11-03
Tue
1'114.05
```

```
>day(vt[1]), indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), strrepl(vt[3],"'","")()
```
```text
738162
2
1114.05
```

Ekspresi reguler (regular expression) dipakai untuk mengambil angka dari baris HTML.

```
>line="<tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>"
```
```text
<tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>
```

```
>{pos,s,vt}=strxfind(line,">([^<>]+)<.+?>([^<>]+)<");
```

```
>for k=1:length(vt); vt[k](), end;
```
```text
1145.45
5.6
```

Fungsi berikut membaca semua isi antara <td> dan </td>.

```
>function readtd (line) ...
v=[]; cp=0;
repeat
  {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
  until pos==0;
  if length(vt)>0 then v=v|vt[1]; endif;
  cp=pos+strlen(s);
end;
return v;
endfunction
```

```
>readtd(line+"<td>non-numerical</td>")
```
```text
1145.45
5.6
-4.5
non-numerical
```

### 1.13 Membaca Data dari Internet

EMT dapat membuka halaman web dan membacanya baris demi baris.

- urlopen(alamat): membuka alamat web.
- urleof(): memeriksa apakah halaman sudah habis.
- urlgetline(): membaca satu baris.
- urlclose(): menutup koneksi.

Fungsi berikut mengambil nomor versi EMT dari situs resminya. Komputer harus terhubung ke Internet.

```
>function readversion () ...
urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
repeat
  until urleof();
  s=urlgetline();
  k=strfind(s,"Version ",1);
  if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
end;
urlclose();
endfunction
```

```
>readversion
```
```text
Version 2024-01-12
```

Untuk data tabel di Internet, baca barisnya dengan urlgetline, pecah dengan strtokens, ubah menjadi angka, lalu susun menjadi matriks. 1

.14 Menyimpan Variabel dan Hasil ke Berkas

writetable dapat menulis ke berkas. writevar menulis variabel sebagai definisi EMT, yang dapat dimuat kembali dengan load.

```
>file="test.dat"; open(file,"w");
```

```
>writeln("A,B,C"); writematrix(random(3,3));
```

```
>close();
```

```
>printfile(file)
```
```text
A,B,C
0.4101190650184269,0.5586998134336826,0.7113081484386663
0.08434731707420291,0.3202409265658254,0.3533112015721631
0.4332551573527457,0.4248850131943944,0.02207403531125421
```

```
>L=readtable(file,>list);
```

```
>writetable(L,wc=10,dc=5)
```
```text
         A         B         C
   0.41012    0.5587   0.71131
   0.08435   0.32024   0.35331
   0.43326   0.42489   0.02207
```

```
>fileremove(file);
```

Menyimpan tabel dengan judul kolom lalu membacanya kembali:

```
>file="test.tab"; M=random(3,3);
```

```
>open(file,"w"); writetable(M,separator=",",labc=["one","two","three"]); close();
```

```
>printfile(file)
```
```text
one,two,three
      0.84,      0.43,      0.14
      0.21,      0.79,      0.64
      0.26,      0.52,      0.44
```

```
>{M2,headings}=readtable(file,>clabs);
```

```
>writetable(M2,labc=headings)
```
```text
       one       two     three
      0.84      0.43      0.14
      0.21      0.79      0.64
      0.26      0.52      0.44
```

```
>fileremove(file);
```

Menyimpan variabel sebagai definisi EMT:

```
>writevar(pi,"mypi");
```
```text
mypi = 3.141592653589793;
```

```
>file="test.e"; writevar(random(2,2),"M",file);
```

```
>printfile(file,3)
```
```text
M = [ ..
0.4210741518956157, 0.6707178629054773;
0.8270473253443011, 0.7620605196688064];
```

```
>load(file); show M
```
```text
M =
     0.421074      0.670718
     0.827047      0.762061
```

Menambah variabel ke berkas yang sudah ada dengan mode "a".

```
>open(file,"a"); writevar(random(2,2),"M1"); writevar(random(3,1),"M2"); close();
```

```
>load(file); show M1; show M2;
```
```text
M1 =
     0.473647      0.770606
     0.590967     0.0638119
M2 =
     0.165065
     0.796324
     0.718715
```

```
>fileremove(file);
```

## BAB II DATA ACAK, DISTRIBUSI PROBABILITAS, DAN SIMULASI

### 2.1 Fungsi Pembangkit Data Acak

- random(n,m): bilangan acak seragam pada [0,1].
- normal(n,m): bilangan acak normal baku.
- intrandom(n,m,k): bilangan bulat acak 1 sampai k.
- randpint(n,m,p): bilangan bulat acak dengan peluang p yang ditentukan.
- randexponential(n,m,mu): bilangan acak eksponensial.
- randmultinomial(n,m,p): bilangan acak multinomial.
- randt(n,m,df), randnormal(n,m,rata-rata,simpangan baku): distribusi t dan normal umum.

Karena dibangkitkan acak, hasil tiap pengguna berbeda.

### 2.2 Distribusi Normal

Sampel 1000 bilangan normal baku digambar sebagai histogram, lalu kurva normal baku (qnormal) ditambahkan. Histogram sampel tidak persis sama dengan kurva distribusi sebenarnya.

```
>p=normal(1,1000);
```

```
>plot2d(p,distribution=20,style="\/");
```

```
>plot2d("qnormal(x,0,1)",add=1):
```

![](../images/TugasAplikom7Syaluna25030630012-005.png)

Rumus kerapatan normal dengan rata-rata m dan simpangan baku d:

$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$

### 2.3 Simulasi Lemparan Dadu

intrandom(1,6000,6) mensimulasikan 6000 lemparan. getmultiplicities(v,x) menghitung berapa kali setiap nilai v muncul dalam x. Secara teori tiap sisi muncul sekitar 1000 kali.

```
>k=intrandom(1,6000,6);
```

```
>getmultiplicities(1:6,k)
```
```text
[1016,  975,  1003,  976,  978,  1052]
```

```
>columnsplot(getmultiplicities(1:6,k));
```

```
>ygrid(1000,color=red):
```

![](../images/TugasAplikom7Syaluna25030630012-007.png)

### 2.4 Distribusi Diskret dengan Peluang Sendiri

randpint membangkitkan bilangan bulat dengan peluang 0.4, 0.1, 0.5 untuk 1, 2, 3.

```
>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)
```
```text
[395,  111,  494]
```

### 2.5 Distribusi Eksponensial

Peubah acak X berdistribusi eksponensial jika kerapatannya:

$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\ \lambda>0,\qquad \lambda=\frac{1}{\mu}$$

```
>plot2d(randexponential(1,1000,2),>distribution):
```

![](../images/TugasAplikom7Syaluna25030630012-009.png)

### 2.6 Distribusi Multinomial

Tiap baris adalah satu simulasi 1000 percobaan dengan tiga kategori.

```
>randmultinomial(10,1000,[0.4,0.1,0.5])
```
```text
          410           118           472
          405            88           507
          379           107           514
          420           104           476
          430            91           479
          388           105           507
          418            98           484
          394           103           503
          393           116           491
          401            79           520
```

### 2.7 Fungsi Distribusi, Kerapatan, dan Inversnya

Penamaan fungsi di EMT konsisten.

Untuk distribusi chi-kuadrat:

- chidis(): fungsi distribusi kumulatif (CDF).
- invchidis(): inversnya.
- qchidis(): fungsi kerapatan.
- chicdis(): komplemen (ekor atas).

Semua fungsi distribusi berakhiran ...dis dan menghitung peluang kumulatif.

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$

```
>plot2d("normaldis",-4,4):
```

![](../images/TugasAplikom7Syaluna25030630012-011.png)

Peluang antara x=2 dan x=5 pada normal dengan rata-rata 1 dan simpangan baku 1.5 (luas daerah berwarna di bawah kurva kerapatan):

```
>plot2d("qnormal(x,1,1.5)",-4,6);
```

```
>plot2d("qnormal(x,1,1.5)",a=2,b=5,>add,>filled):
```

![](../images/TugasAplikom7Syaluna25030630012-012.png)

```
>normaldis(5,1,1.5)-normaldis(2,1,1.5)
```
```text
0.248662156979
```

Nilai yang sama diperoleh dengan integral numerik.

```
>gauss("qnormal(x,1,1.5)",2,5)
```
```text
0.248662156979
```

Pemeriksaan fungsi chidis dengan integral dari kerapatannya:

```
>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
```
```text
0.527633447259
0.527633447259
```

Kurva kerapatan chi-kuadrat dengan derajat kebebasan 5, 10, ..., 50 digambar sekaligus karena EMT memetakan vektor ke fungsi.

```
>plot2d("qchidis(x,(5:5:50)')",0,50):
```

![](../images/TugasAplikom7Syaluna25030630012-013.png)

### 2.8 Distribusi Binomial

bindis(i,n,p) memberi peluang paling banyak i keberhasilan dari n percobaan dengan peluang p.

```
>bindis(410,1000,0.4)
```
```text
0.751401349654
```

Dengan penjumlahan langsung (kurang akurat dan lambat untuk n besar):

```
>p=0.4; i=0:410; n=1000; sum(bin(n,i)*p^i*(1-p)^(n-i))
```
```text
0.751401349655
```

invbindis adalah inversnya, dan bisa dibandingkan dengan pendekatan normal yang sama rata-rata dan simpangan bakunya.

```
>invbindis(0.75,1000,0.4)
```
```text
409.932733047
```

```
>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
```
```text
525.516721219
526.007419394
```

Selang kepercayaan Clopper-Pearson untuk parameter p jika diamati 410 dari 1000.

```
>clopperpearson(410,1000)
```
```text
[0.37932,  0.441212]
```

Diagram batang distribusi binomial dengan n=10 dan p=0.4, lengkap dengan sumbu dan label.

```
>n=10; p=0.4; i=0:n; x=bin(n,i)*p^i*(1-p)^(n-i);
```

```
>columnsplot(x,lab=i,width=0.05,<frame,<grid);
```

```
>yaxis(0,0:0.1:1,style="->",>left); xaxis(0,style=".");
```

```
>label("p",0,0.25), label("i",11,0);
```

```
>textbox(["Binomial distribution","with p=0.4"]):
```

![](../images/TugasAplikom7Syaluna25030630012-014.png)

### 2.9 Distribusi Hipergeometrik

Dalam permainan Bridge, 5 kartu tersisa (dari 52) terbagi pada dua tangan (26 kartu). Peluang pembagian yang lebih buruk dari 3:2 (yaitu 0:5, 1:4, 4:1, atau 5:0):

```
>2*hypergeomsum(1,5,13,26)
```
```text
0.321739130435
```

### 2.10 Distribusi Diskret Buatan dan Pemeriksaan Keseragaman

Fungsi distribusi hampir seragam dibuat sebagai berikut. Nilai i muncul dengan peluang

$$wd[i+1]-wd[i].$$

```
>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6
```
```text
[0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]
```

```
>function wrongdice (n,m) := find(wd,random(n,m))
```

Kesalahannya sangat kecil, sehingga baru tampak pada jutaan lemparan.

```
>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):
```

![](../images/TugasAplikom7Syaluna25030630012-016.png)

Fungsi berikut memeriksa keseragaman nilai 1..K pada v. Hasil diterima jika semua frekuensi memenuhi

$$|f_i - 1/K| < delta/sqrt(n).$$

```
>function checkrandom (v, delta=1) ...
K=max(v); n=cols(v);
fr=getfrequencies(v,1:K);
return max(fr/n-1/K)<delta/sqrt(n);
endfunction
```

```
>checkrandom(wrongdice(1,1000000))
```
```text
0
```

```
>checkrandom(intrandom(1,1000000,6))
```
```text
1
```

### 2.11 Simulasi Monte Carlo

Simulasi 1000 kali pelemparan 3 dadu dan distribusi jumlah matanya (3 sampai 18).

```
>ds:=sum(intrandom(1000,3,6))'; fs=getmultiplicities(3:18,ds)
```
```text
[5,  13,  27,  45,  67,  86,  117,  140,  131,  115,  102,  57,  47,
33,  11,  4]
```

```
>columnsplot(fs,lab=3:18):
```

![](../images/TugasAplikom7Syaluna25030630012-018.png)

Distribusi teoritis dihitung dengan rekursi: banyak cara bilangan k dapat ditulis sebagai jumlah n bilangan pada 1 sampai m.

```
>function map countways (k; n, m) ...
if n==1 then return k>=1 && k<=m
else
  sum=0;
  loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
  return sum;
end;
endfunction
```

```
>cw=countways(3:18,3,6)
```
```text
[1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
1]
```

Nilai harapan ditambahkan pada diagram batang.

```
>columnsplot(fs,lab=3:18);
```

```
>plot2d(cw/6^3*1000,>add); plot2d(cw/6^3*1000,>points,>add):
```

![](../images/TugasAplikom7Syaluna25030630012-019.png)

Simpangan baku rata-rata n peubah normal baku adalah 1/sqrt(n). Cek dengan simulasi untuk n=10.

```
>longformat; 1/sqrt(10)
```
```text
0.316227766017
```

```
>M=normal(10000,10); dev(mean(M)')
```
```text
0.311336246354
```

```
>plot2d(mean(M)',>distribution):
```

![](../images/TugasAplikom7Syaluna25030630012-020.png)

Median dari 10 bilangan normal baku memiliki simpangan baku lebih besar.

```
>dev(median(M)')
```
```text
0.368170044376
```

```
>shortformat;
```

### 2.12 Proses Wiener

Jalan acak dapat dipakai untuk mensimulasikan proses Wiener. Diambil 1000 langkah dari 1000 proses. Rata-rata langkah ke-n diharapkan 0 dan simpangan bakunya sqrt(t) (garis merah).

```
>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m));
```

```
>t=(1:n)/n; figure(2,1);
```

```
>figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,>add);
```

```
>figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,>add);
```

```
>figure(0):
```

![](../images/TugasAplikom7Syaluna25030630012-021.png)

### 2.13 Uji Pembangkit Bilangan Acak

Dibangkitkan sepuluh juta bilangan acak pada [0,1]. Jarak antar bilangan yang kurang dari 0.05 dihitung, lalu dibandingkan dengan nilai harapan (merah).

```
>n:=10000000; r:=random(1,n);
```

```
>a:=0.05; d:=differences(nonzeros(r<a));
```

```
>m=getmultiplicities(1:100,d); plot2d(m);
```

```
>plot2d("n*(1-a)^(x-1)*a^2",color=red,>add):
```

![](../images/TugasAplikom7Syaluna25030630012-022.png)

```
>remvalue n;
```

## BAB III STATISTIKA DESKRIPTIF DAN TABEL DATA

### 3.1 Ukuran Pemusatan dan Penyebaran

- mean(x): rata-rata.
- median(x): median.
- dev(x): simpangan baku sampel.
- min(x), max(x): nilai terkecil dan terbesar.

$$\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i,\qquad s=\sqrt{\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2}$$

Contoh: hasil sepuluh kali pengukuran.

```
>M=[1000,1004,998,997,1002,1001,998,1004,998,997];
```

```
>mean(M), median(M), dev(M)
```
```text
999.9
999
2.7264
```

```
>min(M), max(M), max(M)-min(M)
```
```text
997
1004
7
```

### 3.2 Kuartil

Kuartil dihitung dengan median dan argumen persentase p: p=0.25 untuk Q1, p=0.5 untuk median, dan p=0.75 untuk Q3.

```
>median(M,p=[0.25,0.5,0.75])
```
```text
[998,  999,  1001.8]
```

### 3.3 Distribusi Frekuensi

Banyak laki-laki pada setiap interval tinggi badan: r adalah batas interval, v adalah frekuensi.

```
>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];
```

Tabel terdiri dari tiga kolom: batas bawah (BB), batas atas (BA), dan frekuensi.

```
>T:=r[1:8]'|r[2:9]'|v'; writetable(T,labc=["BB","BA","Frek"])
```
```text
        BB        BA      Frek
     155.5     159.5        22
     159.5     163.5        71
     163.5     167.5       136
     167.5     171.5       169
     171.5     175.5       139
     175.5     179.5        71
     179.5     183.5        32
     183.5     187.5         8
```

Titik tengah tiap interval dihitung dari kolom 1 dan 2.

```
>(T[,1]+T[,2])/2
```
```text
    157.5
    161.5
    165.5
    169.5
    173.5
    177.5
    181.5
    185.5
```

Cara singkatnya dengan fold, yaitu menjumlahkan tiap dua nilai berurutan dikali 1/2.

```
>M=fold(r,[0.5,0.5])
```
```text
[157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]
```

Rata-rata dan simpangan baku data berkelompok:

```
>{m,d}=meandev(M,v); m, d
```
```text
169.9
5.9891
```

Histogram dan kurva normalnya. Kurva dikali jumlah data dan lebar interval (4).

```
>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\/"):
```

![](../images/TugasAplikom7Syaluna25030630012-025.png)

```
>plot2d("qnormal(x,m,d)*sum(v)*4",xmin=min(r),xmax=max(r),thickness=3,add=1):
```

![](../images/TugasAplikom7Syaluna25030630012-026.png)

### 3.4 Frekuensi pada Interval

getfrequencies(x,batas) menghitung banyak data pada tiap interval antar batas.

```
>x=normal(1,500)*10;
```

```
>getfrequencies(x,-50:10:50)
```
```text
[0,  0,  14,  70,  176,  158,  70,  12,  0,  0]
```

histo menghitung frekuensi untuk interval tertentu. Agar luas histogram sama dengan 1, frekuensi dibagi jumlah data dan lebar interval.

```
>{xh,yh}=histo(x,v=-55:10:55); yh=yh/sum(yh)/differences(xh);
```

```
>plot2d(xh,yh,>bar,style="/"):
```

![](../images/TugasAplikom7Syaluna25030630012-027.png)

### 3.5 Korelasi

Koefisien korelasi mengukur hubungan linear dua peubah (-1 sampai 1).

$$r=\frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum (x_i-\bar{x})^2\sum (y_i-\bar{y})^2}}$$

Data umur ibu dan ayah dari table1.dat:

```
>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);
```

```
>cs:=MS[,4:5]';
```

```
>correl(cs[1],cs[2])
```
```text
0.75883
```

Korelasi peringkat mengukur apakah kedua data memiliki urutan yang sama.

```
>rankcorrel(cs[1],cs[2])
```
```text
0.75893
```

Selisih median tidak sebesar selisih rata-rata.

```
>median(cs[2])-median(cs[1])
```
```text
1.5
```

### 3.6 Membuat Fungsi Baru: Kemencengan

Fungsi skew dibuat berdasarkan rumus:

$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$

```
>function skew (x:vector) ...
m=mean(x);
return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
endfunction
```

```
>data=normal(1,100);
```

```
>skew(data)
```
```text
0.074118
```

Koefisien kemencengan Pearson:

```
>function skew1 (x) := 3*(mean(x)-median(x))/dev(x)
```

```
>skew1(data)
```
```text
-0.41043
```

### 3.7 Tabel Data (Data Frame)

Fungsi yang digunakan:

- writetable(T,labc=...,labr=...): menampilkan tabel dengan judul.
- tablecol(T,kolom): mengambil kolom, melewati baris bernilai NAN.
- getstatistics(x): nilai-nilai berbeda dan banyaknya.
- selectrows dan sortedrows: memilih dan mengurutkan baris.

Rata-rata kolom 6 (Tip) pada table.dat:

```
>ctok=[2,4,5,7];
```

```
>{MT,hd,tok}=readtable("table.dat",ctok=ctok);
```

```
>mean(tablecol(MT,6))
```
```text
2.175
```

Tabel baru dari kolom 1, 5, dan 6 (baris tanpa NAN):

```
>{c,i}=tablecol(MT,[5,6]);
```

```
>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)
```
```text
    Person Evaluation       Tip
         2          g       1.8
         3          g       1.8
         6          g       2.8
         7         vg       2.8
         9         vg       1.8
        11         vg       1.8
        12          g       1.8
        13         vg       1.8
        14          g       1.8
        15          g       0.8
        16          g       2.8
        20         vg       1.8
        21          m       2.8
        22         vg       1.8
        23          g       2.8
        24          m       1.8
```

Banyaknya laki-laki (m) dan perempuan (f):

```
>{xu,count}=getstatistics(tablecol(MT,2)); writetable(count',labr=tok[xu])
```
```text
         m        12
         f        13
```

Memilih baris yang nilai kolom 5-nya g atau vg, lalu mengurutkannya menurut kolom 5.

```
>v:=indexof(tok,["g","vg"])
```
```text
[5,  6]
```

```
>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);
```

```
>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7)
```
```text
 Person    Sex    Age Titanic Evaluation    Tip Problem
      2      f     23       y          g    1.8       n
      3      f     26       y          g    1.8       y
      6      m     28       y          g    2.8       y
     18      m     38       y          g      .       n
     16      m     26       y          g    2.8       n
     15      f     31       y          g    0.8       n
     12      m     32       y          g    1.8       n
     23      f     38       y          g    2.8       n
     14      f     25       y          g    1.8       y
      9      f     24       y         vg    1.8       y
      7      f     31       y         vg    2.8       n
     20      f     28       y         vg    1.8       n
     22      f     28       y         vg    1.8       y
     13      m     29       y         vg    1.8       y
     11      f     23       y         vg    1.8       y
```

Tabel kontingensi dari dua kolom (jenis kelamin dan jawaban Titanic):

```
>MT24=tablecol(MT,[2,4]);
```

```
>{xu1,xu2,count}=getstatistics(MT24[1],MT24[2]);
```

```
>writetable(count,labr=tok[xu1],labc=tok[xu2])
```
```text
                   n         y
         m         7         5
         f         1        12
```

### 3.8 Faktor dan Rata-rata per Kategori

Berikut kode 30 wilayah dan pendapatan masing-masing. Rata-rata per wilayah dihitung seperti fungsi tapply pada R.

```
>austates=["tas","sa","qld","nsw","nsw","nt","wa","wa","qld","vic","nsw","vic","qld","qld","sa","tas","sa","nt","wa","vic","qld","nsw","nsw","wa","sa","act","nsw","vic","vic","act"];
```

```
>incomes=[60,49,40,61,64,60,59,54,62,69,70,42,56,61,61,61,58,51,48,65,49,49,41,48,52,46,59,46,58,43];
```

Indeks tiap wilayah dalam daftar wilayah terurut:

```
>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)
```
```text
[6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]
```

Fungsi tappl menghitung fungsi f$ untuk data x yang kategorinya sama dengan i.

```
>function map tappl (i; f$:call, cat, x) ...
u=sort(unique(cat));
f=indexof(u,cat);
return f$(x[nonzeros(f==indexof(u,i))]);
endfunction
```

```
>tappl(auterr,"mean",austates,incomes)
```
```text
[44.5,  57.333,  55.5,  53.6,  55,  60.5,  56,  52.25]
```

```
>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)
```
```text
    act    nsw     nt    qld     sa    tas    vic     wa
   44.5  57.33   55.5   53.6     55   60.5     56  52.25
```

Untuk meniru R sepenuhnya, faktor disimpan dalam sebuah collection berisi data, kategori, dan indeks.

```
>function makef (t) ...
u=sort(unique(t));
return {{t,u,indexofsorted(u,t)}};
endfunction
```

```
>statef=makef(austates);
```

```
>function tapply (t:vector,tf,f$:call) ...
uf=tf[2]; f=tf[3]; x=zeros(length(uf));
for i=1 to length(uf);
  ind=nonzeros(f==i);
  if length(ind)==0 then x[i]=NAN;
  else x[i]=f$(t[ind]);
  endif;
end;
return {{x,uf}};
endfunction
```

```
>writetable(tapply(incomes,statef,"mean"),wc=7)
```
```text
    act    nsw     nt    qld     sa    tas    vic     wa
   44.5  57.33   55.5   53.6     55   60.5     56  52.25
```

## BAB IV GRAFIK STATISTIKA, REGRESI, DAN KORELASI

### 4.1 Diagram Kotak (Boxplot)

Diagram kotak menunjukkan median, kuartil bawah dan atas, nilai minimum dan maksimum, dan pencilan.

```
>M=[1000,1004,998,997,1002,1001,998,1004,998,997];
```

```
>aspect(1.75); boxplot(M):
```

![](../images/TugasAplikom7Syaluna25030630012-031.png)

Sepuluh simulasi 1000 data normal dibandingkan dalam satu diagram.

```
>p=normal(10,1000); boxplot(p):
```

![](../images/TugasAplikom7Syaluna25030630012-032.png)

Umur ibu dan ayah dari table1.dat:

```
>boxplot(cs,["ibu","ayah"]):
```

![](../images/TugasAplikom7Syaluna25030630012-033.png)

### 4.2 Diagram Batang dan Diagram Impuls

```
>columnsplot([20,35,15,30],["A","B","C","D"]):
```

![](../images/TugasAplikom7Syaluna25030630012-034.png)

Frekuensi nilai-nilai dalam vektor:

```
>v=intrandom(1,10,10); vu=unique(v)
```
```text
[1,  4,  5,  6,  7,  8,  10]
```

```
>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):
```

![](../images/TugasAplikom7Syaluna25030630012-035.png)

Diagram impuls data acak seragam. Untuk data eksponensial lebih cocok skala logaritmik.

```
>plot2d(makeimpulse(1:10,random(1,10)),>bar):
```

![](../images/TugasAplikom7Syaluna25030630012-036.png)

```
>logimpulseplot(1:10,-log(random(1,10))*10):
```

![](../images/TugasAplikom7Syaluna25030630012-037.png)

Frekuensi huruf pada sebuah kalimat:

```
>v=strtochar("the quick brown fox jumps over the lazy dog");
```

```
>w=ascii("a"):ascii("z"); x=getmultiplicities(w,v);
```

```
>cw=[]; for k=w; cw=cw|char(k); end;
```

```
>columnsplot(x,lab=cw,width=0.05):
```

![](../images/TugasAplikom7Syaluna25030630012-038.png)

### 4.3 Diagram Lingkaran dan Diagram Bintang

```
>piechart([20,35,15,30],lab=["A","B","C","D"]):
```

![](../images/TugasAplikom7Syaluna25030630012-039.png)

```
>starplot(normal(1,10)+4,lab=1:10,>rays):
```

![](../images/TugasAplikom7Syaluna25030630012-040.png)

### 4.4 Data Hasil Pemilu Jerman

Perolehan kursi parlemen Jerman sejak 1990. Kolom: tahun, total kursi, lalu kursi lima partai.

```
>BW:=[1990,662,319,239,79,8,17; 1994,672,294,252,47,49,30; 1998,669,245,298,43,47,36; 2002,603,248,251,47,55,2; 2005,614,226,222,61,51,54; 2009,622,239,146,93,68,76; 2013,631,311,193,0,63,64];
```

```
>P:=["CDU/CSU","SPD","FDP","Gr","Li"];
```

Kolom 3 sampai 7 adalah kursi tiap partai. Diubah menjadi persentase dan dicetak per tahun.

```
>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';
```

```
>writetable(BT*100,wc=6,dc=0,>fixed,labc=P,labr=YT)
```
```text
       CDU/CSU   SPD   FDP    Gr    Li
  1990      48    36    12     1     3
  1994      44    38     7     7     4
  1998      37    45     6     7     5
  2002      41    42     8     9     0
  2005      37    36    10     8     9
  2009      38    23    15    11    12
  2013      49    31     0    10    10
```

Jumlah persentase dua partai besar (perkalian matriks dengan vektor [1;1;0;0;0]):

```
>BT1:=(BT.[1;1;0;0;0])'*100
```
```text
[84.29,  81.25,  81.166,  82.753,  72.964,  61.897,  79.873]
```

```
>statplot(YT,BT1,"b"):
```

![](../images/TugasAplikom7Syaluna25030630012-041.png)

Warna tiap partai, lalu hasil 2009 dan perubahannya dari 2005 dalam satu jendela.

```
>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];
```

```
>figure(2,1);
```

```
>figure(1); columnsplot(BW[6,3:7],P,color=CP);
```

```
>figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);
```

```
>figure(0):
```

![](../images/TugasAplikom7Syaluna25030630012-042.png)

Data beberapa baris dalam satu grafik (dataplot) dengan kotak keterangan (labelbox).

```
>dataplot(YT,BT',color=CP);
```

```
>labelbox(P,colors=CP,styles="[]",>points,w=0.2,x=0.3,y=0.4):
```

![](../images/TugasAplikom7Syaluna25030630012-043.png)

Diagram batang tiga dimensi dan diagram mosaik.

```
>columnsplot3d(BT,scols=P,srows=YT,angle=30°,ccols=CP):
```

![](../images/TugasAplikom7Syaluna25030630012-044.png)

```
>shrinkwindow(>smaller);
```

```
>mosaicplot(BT',srows=YT,scols=P,color=CP,style="#");
```

```
>shrinkwindow():
```

![](../images/TugasAplikom7Syaluna25030630012-045.png)

Diagram lingkaran hasil 2009. Urutan diubah agar partai koalisi berdekatan.

```
>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):
```

![](../images/TugasAplikom7Syaluna25030630012-046.png)

### 4.5 Diagram Titik dan Diagram Garis

```
>x=normal(1,100); plot2d(x,x+rotright(x),>points,style=".."):
```

![](../images/TugasAplikom7Syaluna25030630012-047.png)

```
>x=1:10; y=[2,3,1,5,6,3,7,8,9,8];
```

```
>statplot(x,y,"b"):
```

![](../images/TugasAplikom7Syaluna25030630012-048.png)

### 4.6 Distribusi Empiris

empdist(x,vs) membutuhkan data terurut. Fungsi distribusi empiris digambar bersama histogram.

```
>x=normal(1,20); xs=sort(x);
```

```
>figure(2,1);
```

```
>figure(1); plot2d("empdist",-4,4;xs);
```

```
>figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));
```

```
>figure(0):
```

![](../images/TugasAplikom7Syaluna25030630012-049.png)

### 4.7 Diagram Kuantil-Kuantil (Q-Q Plot)

Dua sampel dari distribusi berbeda dibandingkan: distribusi t dan normal dengan rata-rata dan simpangan baku yang sama. Titik menyimpang dari garis pada ujung-ujungnya.

```
>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x));
```

```
>plot2d("x",r=6,style="--",yl="normal",xl="student-t",>vertical);
```

```
>plot2d(sort(x),sort(y),>points,color=red,style="x",>add):
```

![](../images/TugasAplikom7Syaluna25030630012-050.png)

Untuk dua sampel berbeda ukuran, sampel yang lebih besar diperkecil dengan median.

```
>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1))
```

```
>x=random(1000); y=random(400);
```

```
>plot2d("x",0,1,style="--");
```

```
>plot2d(sort(medianexpand(x,400)),sort(y),>points,color=red,style="x",>add):
```

![](../images/TugasAplikom7Syaluna25030630012-051.png)

### 4.8 Regresi Linear

Garis regresi

$$y=a_0+a_1*x$$

dicari dengan polyfit(x,y,1), yang mengembalikan [a0, a1].

```
>x=1:10; y=[2,3,1,5,6,3,7,8,9,8];
```

```
>writetable(x'|y',labc=["x","y"])
```
```text
         x         y
         1         2
         2         3
         3         1
         4         5
         5         6
         6         3
         7         7
         8         8
         9         9
        10         8
```

```
>p=polyfit(x,y,1)
```
```text
[0.73333,  0.81212]
```

Regresi berbobot dengan bobot yang menekankan nilai-nilai terakhir.

```
>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))
```
```text
[4.7157,  0.38319]
```

Titik data, kedua garis regresi (biru: tanpa bobot, merah: berbobot), dan fungsi bobot.

```
>figure(2,1);
```

```
>figure(1); statplot(x,y,"b",xl="Regression");
```

```
>plot2d("evalpoly(x,p)",>add,color=blue,style="--");
```

```
>plot2d("evalpoly(x,pw)",5,10,>add,color=red,style="--");
```

```
>figure(2); plot2d(w,1,10,>filled,style="/",fillcolor=red,xl=w);
```

```
>figure(0):
```

![](../images/TugasAplikom7Syaluna25030630012-053.png)

### 4.9 Regresi pada Data Survei

Hubungan umur, umur ibu, dan umur ayah dilihat dari diagram titik berpasangan.

```
>scatterplots(tablecol(MS,3:5),hd[3:5]):
```

![](../images/TugasAplikom7Syaluna25030630012-054.png)

Umur ayah dan ibu saling bergantung. Garis regresi dari umur ibu (t) ke umur ayah (s):

```
>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)
```
```text
[17.379,  0.74096]
```

Model ini kurang tepat karena selisih umur tidak banyak bergantung pada umur. Lebih cocok s=a+t, dengan a rata-rata selisih umur ayah dan ibu.

```
>da:=mean(cs[2]-cs[1])
```
```text
3.65
```

```
>plot2d(cs[1],cs[2],>points);
```

```
>plot2d("evalpoly(x,ps)",color=red,style=".",>add);
```

```
>plot2d("x+da",color=blue,>add):
```

![](../images/TugasAplikom7Syaluna25030630012-055.png)

## BAB V UJI STATISTIKA

### 5.1 Cara Membaca Hasil Uji

Semua uji di EMT mengembalikan peluang galat jika hipotesis nol (H0) ditolak, yaitu nilai-p.

- Jika hasil < 0.05, H0 ditolak pada taraf signifikansi 5%.
- Jika hasil >= 0.05, H0 tidak dapat ditolak. Ini belum membuktikan bahwa H0 benar.

### 5.2 Uji Chi-Kuadrat untuk Keseragaman

H0: dadu seimbang. Pada 600 lemparan diperoleh frekuensi berikut, dengan frekuensi harapan 100.

$$\chi^2=\sum_{i}\frac{(O_i-E_i)^2}{E_i}$$

```
>chitest([90,103,114,101,103,89],dup(100,6)')
```
```text
0.49883
```

Nilai-p jauh di atas 0.05, jadi H0 tidak ditolak. Uji yang sama dengan Monte Carlo (>p berarti vektor kedua berisi peluang):

```
>chitest([90,103,114,101,103,89],dup(1/6,6)',>p,>montecarlo)
```
```text
0.509
```

Dengan 1000 lemparan dari pembangkit bilangan acak:

```
>n=1000; t=random([1,n*6]); chitest(count(t*6,6),dup(n,6)')
```
```text
0.34839
```

### 5.3 Uji Kesesuaian dengan Distribusi Binomial

Dua puluh lemparan dadu diulang 100 kali, lalu banyaknya angka satu dihitung. Rata-rata harapannya 20/6 = 3.3.

```
>R=random(100,20); R=sum(R*6<=1)'; mean(R)
```
```text
3.48
```

```
>plot2d(R,distribution=max(R)+1,even=1,style="\/"):
```

![](../images/TugasAplikom7Syaluna25030630012-058.png)

```
>t=count(R,21);
```

Frekuensi harapan dari distribusi binomial, lalu kategori kecil digabung.

```
>n=0:20; b=bin(20,n)*(1/6)^n*(5/6)^(20-n)*100;
```

```
>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]);
```

```
>b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);
```

```
>chitest(t1,b1)
```
```text
0.22635
```

### 5.4 Uji-t untuk Rata-rata

H0: rata-rata populasi sama dengan nilai tertentu.

$$t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}$$

ttest(rata-rata, simpangan baku, banyak data, nilai yang diuji).

```
>s=200+normal([1,100])*10;
```

```
>ttest(mean(s),dev(s),100,200)
```
```text
0.13204
```

### 5.5 Uji-t Dua Sampel

H0: kedua sampel memiliki rata-rata sama. Dua sampel dari distribusi yang sama:

```
>tcomparedata(normal(1,10),normal(1,10))
```
```text
0.10447
```

Jika satu sampel diberi bias 2, nilai-p menjadi sangat kecil dan H0 ditolak.

```
>tcomparedata(normal(1,10),normal(1,10)+2)
```
```text
0
```

### 5.6 Uji Independensi pada Tabel

H0: pilihan partai tidak bergantung pada jenis kelamin.

```
>A=[23,37,43,52,64,74;27,39,41,49,63,76];
```

```
>writetable(A,wc=6,labr=["m","f"],labc=1:6)
```
```text
           1     2     3     4     5     6
     m    23    37    43    52    64    74
     f    27    39    41    49    63    76
```

```
>tabletest(A)
```
```text
0.9907
```

Nilai-p sangat besar, sehingga independensi tidak dapat ditolak. Tabel frekuensi harapan:

```
>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)
```
```text
           1     2     3     4     5     6
     m  24.9  37.9  41.9  50.3  63.3  74.7
     f  25.1  38.1  42.1  50.7  63.7  75.3
```

Koefisien kontingensi yang sangat dekat dengan 0 menunjukkan hampir tidak ada hubungan.

```
>contingency(A)
```
```text
0.042723
```

### 5.7 Analisis Variansi (ANOVA)

H0: ketiga sampel memiliki rata-rata yang sama.

```
>x1=[109,111,98,119,91,118,109,99,115,109,94];
```

```
>x2=[120,124,115,139,114,110,113,120,117];
```

```
>x3=[120,112,115,110,105,134,105,130,121,111];
```

```
>mean(x1), mean(x2), mean(x3)
```
```text
106.55
119.11
116.3
```

```
>varanalysis(x1,x2,x3)
```
```text
0.013805
```

Nilai-p lebih kecil dari 0.05, jadi H0 ditolak. Rata-rata ketiga sampel berbeda.

### 5.8 Uji Median dan Uji Peringkat

```
>a=[56,66,68,49,61,53,45,58,54];
```

```
>b=[72,81,51,73,69,78,59,67,65,71,68,71];
```

```
>mediantest(a,b)
```
```text
0.024172
```

Uji peringkat lebih tajam daripada uji median.

```
>ranktest(a,b)
```
```text
0.0019997
```

Dua sampel dengan rata-rata sama tidak ditolak:

```
>ranktest(random(1,100),random(1,50)*3-1)
```
```text
0.37943
```

### 5.9 Uji Tanda dan Uji Wilcoxon

Dua perlakuan a dan b diberikan pada orang-orang yang sama. Apakah a lebih baik daripada b?

```
>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];
```

```
>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];
```

```
>signtest(a,b)
```
```text
0.054687
```

Nilai-p di atas 0.05, sehingga belum dapat ditolak bahwa a sama baiknya dengan b. Uji Wilcoxon memakai besar selisih sehingga lebih tajam. Nilai-p di bawah 0.05, H0 ditolak.

```
>wilcoxon(a,b)
```
```text
0.029668
```

```
>wilcoxon(normal(1,20),normal(1,20)-1)
```
```text
0.0020226
```

```
>wilcoxon(normal(1,20),normal(1,20))
```
```text
0.65934
```

### 5.10 Peluang Normal untuk Data Pengukuran

Peluang nilai pengukuran melebihi 1005, dengan menganggap data berdistribusi normal dengan rata-rata dan simpangan baku sampel.

```
>M=[1000,1004,998,997,1002,1001,998,1004,998,997];
```

```
>print((1-normaldis(1005,mean(M),dev(M)))*100,2,unit=" %")
```
```text
      3.07 %
```

```
>
```
