# TugasApkom7-8Pramitha25030630106
Nama : Pramitha Bunga Angelina


NIM  : 25030630106


Kelas: Matematika F


# Menggambar Plot 3D dengan Euler Math Toolbox (EMT)

Euler menggambar objek 3D menggunakan algoritma pengurutan (sorting
algorithm) untuk menyembunyikan bagian permukaan yang berada di
belakang (hidden surface removal). Secara umum, Euler menggunakan
proyeksi sentral (perspektif). Posisi pandang bawaan (default)
mengarah dari kuadran x-y positif menuju titik asal $(0,0,0)$,
sedangkan angle=0° melihat dari arah sumbu-y negatif. Sudut pandang
(angle) dan ketinggian pandang (height) dapat diubah sesuai kebutuhan.


Euler dapat memvisualisasikan: - Permukaan dengan arsiran cahaya
(shading) dan garis ketinggian (kontur),


 - Kumpulan titik diskrit (point clouds),


 - Kurva dan permukaan parametrik,


 - Permukaan implisit $F(x,y,z) = 0$.


========================================================================
1. MENGGAMBAR GRAFIK FUNGSI DUA VARIABEL DALAM BENTUK EKSPRESI
LANGSUNG
========================================================================


Uraian Teori: Secara matematis, fungsi dua variabel $z = f(x, y)$
memetakan setiap pasangan terurut $(x, y) \in D \subseteq
\mathbb{R}^2$ ke tepat satu nilai bilangan real $z \in \mathbb{R}$.
Grafik fungsi $f$ adalah himpunan titik $\{(x, y, z) \in \mathbb{R}^3
\mid z = f(x, y)\}$ yang membentuk sebuah permukaan (surface) di ruang
tiga dimensi.


Untuk menggambar grafik fungsi dua variabel di EMT, digunakan perintah
plot3d dengan menuliskan ekspresi dalam x dan y secara langsung.
Parameter r mengatur rentang persegi $[-r, r] \times [-r, r]$ di
sekitar titik asal $(0,0)$.


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasApkom7-8Pramitha25030630106-001.png](images/TugasApkom7-8Pramitha25030630106-001.png)

Penjelasan Output:
Perintah di atas mengatur rasio aspek layar menjadi 1.5 dan menggambar permukaan
$z = x^2 + \sin(y)$ pada domain $-5 \le x \le 5$ dan $0 \le y \le 6\pi$. Terlihat bentuk
"talang" parabolik sepanjang sumbu-y yang bergelombang secara periodik oleh fungsi $\sin(y)$.


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasApkom7-8Pramitha25030630106-002.png](images/TugasApkom7-8Pramitha25030630106-002.png)

Penjelasan Output:
Pada fungsi $z = x^2 + x\sin(y)$, amplitudo gelombang $\sin(y)$ dikalikan dengan $x$,
sehingga riak gelombang semakin membesar saat $|x|$ menjauhi sumbu-y ($x=0$).


---

PENYELESAIAN TANTANGAN DOSEN:
"Modifikasi gambar talang bergelombang tersebut agar tidak lurus melainkan
melengkung/melingkar, baik melingkar secara mendatar maupun melingkar
turun/naik (seperti papan peluncur pada kolam renang). Temukan rumusnya."


---

Analisis &amp; Penurunan Rumus (Koordinat Silinder / Parametrik):
Talang lurus sebelumnya memiliki penampang parabolik $z = u^2$ untuk $u \in [-2, 2]$
yang memanjang lurus sepanjang lintasan $v \in [0, 4\pi]$.
Agar talang melengkung melingkar dengan jari-jari utama lintasan $R = 5$:
1) Melingkar Mendatar (Cincin Talang Bergelombang):
   $$X(u,v) = (R + u)\cos(v)$$
   $$Y(u,v) = (R + u)\sin(v)$$
   $$Z(u,v) = u^2 + 0.4\sin(6v)$$
2) Melingkar Turun/Naik (Perosotan Spiral / Heliks Kolam Renang):
   Tambahkan komponen kemiringan linier terhadap sudut putar $v$, misalnya $-0.6v$:
   $$Z(u,v) = u^2 + 0.3\sin(8v) - 0.6v$$
(a) Talang Bergelombang Melingkar Mendatar:


\>u = linspace(-2, 2, 40); v = linspace(0, 2\*pi, 100)';

\>R = 5;

\>X = (R + u) \* cos(v);

\>Y = (R + u) \* sin(v);

\>Z = u^2 + 0.4 \* sin(6\*v);

\>plot3d(X, Y, Z, \>hue, color=cyan, scale=1, title="Talang Bergelombang Melingkar Mendatar"):


![images/TugasApkom7-8Pramitha25030630106-003.png](images/TugasApkom7-8Pramitha25030630106-003.png)

Penjelasan Output (a):
Talang parabolik kini membentuk lintasan melingkar tertutup (cincin) berjari-jari 5
pada bidang datar dengan dasar talang yang bergelombang secara periodik.
(b) Talang Bergelombang Melingkar Turun (Papan Peluncur Kolam Renang / Spiral):


\>u = linspace(-1.5, 1.5, 40); v = linspace(0, 4\*pi, 160)';

\>R = 4;

\>X = (R + u) \* cos(v);

\>Y = (R + u) \* sin(v);

\>Z = u^2 + 0.25 \* sin(10\*v) - 0.5 \* v;

\>plot3d(X, Y, Z, \>hue, color=blue, angle=35°, height=25°, scale=1, title="Talang Peluncur Kolam Renang Spiral"):


![images/TugasApkom7-8Pramitha25030630106-004.png](images/TugasApkom7-8Pramitha25030630106-004.png)

Penjelasan Output (b):
Dengan suku $-0.5v$ pada koordinat $Z$, talang berputar sebanyak dua putaran penuh ($4\pi$)
sambil menurun secara mulus menyerupai perosotan kolam renang (water slide) dengan tekstur
bergelombang di bagian dasarnya.
========================================================================
2. VARIASI GRAFIK FUNGSI DUA VARIABEL (VARIABEL EKSPRESI, FUNGSI NUMERIK &amp; SIMBOLIK)
========================================================================


Uraian Teori:
Untuk menggambar grafik fungsi dua variabel $z = f(x, y)$ di EMT, kita dapat menggunakan:
- Ekspresi aljabar langsung dalam x dan y,


 - Variabel string yang menyimpan rumus ekspresi,


 - Nama fungsi numerik maupun fungsi simbolik dua variabel,


 - Atau matriks data koordinat $(X, Y, Z)$.


Tampilan bawaan adalah jaring kawat terisi (filled wire grid) dengan warna berbeda pada
kedua sisi permukaan. Jumlah garis kisi bawaan adalah 10, tetapi permukaan dibangun dari
$40 \times 40$ persegi panjang kecil. Parameter ini dapat diatur:
- n=40 atau n=[40,40]: jumlah subinterval pembentuk permukaan di tiap arah


 - grid=10 atau grid=[10,10]: jumlah garis jaring koordinat yang ditampilkan.


\>plot3d("x^2+y^2"):


![images/TugasApkom7-8Pramitha25030630106-005.png](images/TugasApkom7-8Pramitha25030630106-005.png)

Penjelasan Output:
Menampilkan grafik paraboloida eliptik $z = x^2 + y^2$ menggunakan pengaturan standar
n=40 dan grid=10. Titik minimum berada di $(0,0,0)$.
(a) Rumus Disimpan dalam Variabel Ekspresi:


\>rumuspelana = "x^3 - 3\*x\*y^2";

\>plot3d(rumuspelana, r=2, \>hue, color=orange):


![images/TugasApkom7-8Pramitha25030630106-006.png](images/TugasApkom7-8Pramitha25030630106-006.png)

Penjelasan Output:
Rumus monkey saddle $f(x,y) = x^3 - 3xy^2$ disimpan ke dalam variabel string
rumus_pelana terlebih dahulu, lalu dipanggil oleh plot3d.
(b) Fungsi Didefinisikan sebagai Fungsi Numerik:


\>function fnum(x,y) := sin(sqrt(x^2+y^2+0.01))/sqrt(x^2+y^2+0.01);

\>plot3d("fnum", r=10, n=80, \>hue, color=green):


![images/TugasApkom7-8Pramitha25030630106-007.png](images/TugasApkom7-8Pramitha25030630106-007.png)

Penjelasan Output:
Fungsi numerik f_num(x,y) mendefinisikan gelombang radial teredam (sinc 2D).
Penambahan 0.01 mencegah pembagian dengan nol di titik asal $(0,0)$.
(c) Fungsi Didefinisikan sebagai Fungsi Simbolik (Maxima):


\>function fsim(x,y) &= exp(-(x^2+y^2)/3)\*cos(2\*x);

\>plot3d("fsim", r=3, \>spectral):


![images/TugasApkom7-8Pramitha25030630106-008.png](images/TugasApkom7-8Pramitha25030630106-008.png)

Penjelasan Output:
Operator &amp;= mendefinisikan f_sim secara simbolik di Maxima sebagai paket gelombang
Gaussian teredam, lalu EMT merendernya dengan gradasi warna spektral.
========================================================================
3. GRAFIK 3D INTERAKTIF, SKALA, DAN PENGATURAN SUDUT PANDANG
========================================================================


Interaksi pengguna diaktifkan dengan parameter &gt;user. Pengguna dapat menekan tombol:
- panah kiri, kanan, atas, bawah: memutar sudut pandang


 - +, -: memperbesar (zoom in) atau memperkecil (zoom out)


 - a: menghasilkan tampilan anaglif 3D merah-sian


 - l: mengaktifkan pengaturan arah sumber cahaya dengan tombol panah


 - spasi: mengembalikan posisi ke pengaturan awal (default)


 - enter (return): mengakhiri mode interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Putar dengan tombol panah (tekan Enter untuk selesai)"):


    Interrupt
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        k=key(pr);

Penjelasan Output:
Menampilkan permukaan pelana eksponensial $z = e^{-x^2+y^2}$ dalam mode interaktif.
Rentang domain grafik fungsi dapat ditentukan dengan:
- a, b: batas rentang sumbu-x ($a \le x \le b$)


 - c, d: batas rentang sumbu-y ($c \le y \le d$)


 - r: persegi simetris $[-r, r] \times [-r, r]$ di sekitar $(0,0)$


 - n: jumlah subinterval pembentuk grafik.


Parameter skala dan bingkai:
- fscale: menskalakan nilai fungsi (bawaan &lt;fscale)


 - scale: bilangan atau vektor 1x2 untuk menskalakan arah x dan y


 - frame: jenis bingkai koordinat (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasApkom7-8Pramitha25030630106-009.png](images/TugasApkom7-8Pramitha25030630106-009.png)

Penjelasan Output:
Menampilkan permukaan lonceng Gaussian dengan kehalusan tinggi (n=80), penskalaan
vertikal fscale=4, serta model bingkai kotak penuh (frame=3).
Sudut pandang dapat diubah dengan parameter:
- distance: jarak pandang kamera ke objek


 - zoom: faktor perbesaran


 - angle: sudut azimut terhadap sumbu-y negatif (dalam radian atau derajat)


 - height: sudut ketinggian/elevasi pandang (dalam radian atau derajat).
Fungsi view() menampilkan atau mengubah keempat parameter bawaan tersebut.


\>view


    [5,  2.6,  2,  0.4]

Jarak pandang yang lebih dekat membutuhkan nilai zoom yang lebih kecil (efek lensa lebar).
Pada contoh berikut, angle=pi/2 dan height=0 melihat tepat dari arah sumbu horizontal.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasApkom7-8Pramitha25030630106-010.png](images/TugasApkom7-8Pramitha25030630106-010.png)

Grafik selalu diarahkan ke pusat kubus plot. Titik pusat pandang dapat digeser
menggunakan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasApkom7-8Pramitha25030630106-011.png](images/TugasApkom7-8Pramitha25030630106-011.png)

Secara bawaan grafik diskalakan agar pas di dalam kubus satuan. Jika dimatikan dengan
&lt;scale (scale=false), jarak pandang, zoom, dan center harus disesuaikan secara manual.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasApkom7-8Pramitha25030630106-012.png](images/TugasApkom7-8Pramitha25030630106-012.png)

Plot koordinat polar juga tersedia dengan parameter &gt;polar. Fungsi tetap ditulis
dalam variabel x dan y.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasApkom7-8Pramitha25030630106-013.png](images/TugasApkom7-8Pramitha25030630106-013.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasApkom7-8Pramitha25030630106-014.png](images/TugasApkom7-8Pramitha25030630106-014.png)

Penjelasan Output:
Kedua perintah di atas memplot fungsi simetris radial dalam sistem koordinat polar
sehingga garis-garis kisi membentuk lingkaran konsentris dan jari-jari.
========================================================================
4. MENGGAMBAR PERMUKAAN BENDA PUTAR (PARAMETER ROTATE &amp; KURVA PUTAR)
========================================================================


Uraian Teori:
Jika kurva $y = f(x)$ pada interval $[a, b]$ diputar mengelilingi sumbu koordinat,
terbentuk permukaan benda putar (surface of revolution). Di EMT, parameter rotate
memutar fungsi satu variabel $f(x)$:
- rotate=1 (atau true): memutar kurva mengelilingi sumbu-x


 - rotate=2: memutar kurva mengelilingi sumbu-z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasApkom7-8Pramitha25030630106-015.png](images/TugasApkom7-8Pramitha25030630106-015.png)

Penjelasan Output:
Kurva parabola $y = x^2 + 1$ pada $[-1, 1]$ diputar mengelilingi sumbu-x membentuk
permukaan menyerupai hiperboloida/kumparan berpinggang sempit di tengah.


\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasApkom7-8Pramitha25030630106-016.png](images/TugasApkom7-8Pramitha25030630106-016.png)

Penjelasan Output:
Kurva yang sama diputar mengelilingi sumbu-z (rotate=2), menghasilkan mangkuk
paraboloida terbuka ke atas dengan dasar rata berjari-jari 1.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasApkom7-8Pramitha25030630106-017.png](images/TugasApkom7-8Pramitha25030630106-017.png)

Penjelasan Output:
Seperempat lingkaran $y = \sqrt{25-x^2}$ pada $[0, 5]$ diputar mengelilingi sumbu-x,
membentuk permukaan setengah bola (hemisphere) berjari-jari $R = 5$.


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasApkom7-8Pramitha25030630106-018.png](images/TugasApkom7-8Pramitha25030630106-018.png)

Penjelasan Output:
Kurva $y = x\sin(x)$ diputar mengelilingi sumbu-z menghasilkan permukaan gelombang
konsentris berjenjang yang membesar ke arah luar.
Kita juga dapat memplot tiga fungsi sekaligus dalam satu bidang ruang 3D:


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasApkom7-8Pramitha25030630106-019.png](images/TugasApkom7-8Pramitha25030630106-019.png)

Permukaan Benda Putar Bentuk Hati (Kurva Implisit 2D yang Diputar):


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasApkom7-8Pramitha25030630106-020.png](images/TugasApkom7-8Pramitha25030630106-020.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


Untuk memutar kurva hati mengelilingi sumbu-y, kita ubah ke koordinat polar
$x = r\cos(a), \quad y = r\sin(a)$:


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


Mencari akar r untuk setiap sudut a menggunakan metode bagi dua (bisect):


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasApkom7-8Pramitha25030630106-021.png](images/TugasApkom7-8Pramitha25030630106-021.png)

Bentuk hati 3D secara implisit dengan rotasi terhadap sumbu-z:


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
    endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasApkom7-8Pramitha25030630106-022.png](images/TugasApkom7-8Pramitha25030630106-022.png)

Penjelasan Output:
Menghasilkan bangun ruang berbentuk hati tiga dimensi berwarna merah dengan
tampilan irisan melintang dan efek anaglif 3D.
========================================================================
5. MENAMPILKAN KONTUR DAN BIDANG KONTUR PERMUKAAN 3D (CONTOUR PLOTS)
========================================================================


Uraian Teori:
Kurva ketinggian (level curves / garis kontur) dari fungsi $z = f(x, y)$ adalah
himpunan titik $(x, y)$ di mana fungsi bernilai konstan, $f(x, y) = k$. Secara
geometris, garis kontur merupakan irisan permukaan $z = f(x, y)$ oleh bidang
horizontal $z = k$.
- &gt;hue: mengaktifkan arsiran pencahayaan halus pengganti jaring kawat


 - &gt;contour: menampilkan garis kontur otomatis pada permukaan


 - level=...: menentukan nilai-nilai ketinggian garis kontur


 - &gt;spectral: menggunakan skema gradasi warna spektral (biru ke merah).


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasApkom7-8Pramitha25030630106-023.png](images/TugasApkom7-8Pramitha25030630106-023.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasApkom7-8Pramitha25030630106-024.png](images/TugasApkom7-8Pramitha25030630106-024.png)

\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasApkom7-8Pramitha25030630106-025.png](images/TugasApkom7-8Pramitha25030630106-025.png)

Menentukan nilai garis kontur secara spesifik (misal dari -1 sampai 1 dengan langkah 0.1):


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasApkom7-8Pramitha25030630106-026.png](images/TugasApkom7-8Pramitha25030630106-026.png)

Menampilkan dua pita rentang ketinggian (level bands) menggunakan matriks batas:


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasApkom7-8Pramitha25030630106-027.png](images/TugasApkom7-8Pramitha25030630106-027.png)

Memplot himpunan penyelesaian persamaan $f(x,y) = x^y - y^x = 0$ sebagai garis kontur tunggal:


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasApkom7-8Pramitha25030630106-028.png](images/TugasApkom7-8Pramitha25030630106-028.png)

Penjelasan Output:
Garis kontur merah menunjukkan kurva solusi $x^y = y^x$, yang terdiri atas garis
lurus $y = x$ dan kurva lengkung yang berpotongan di titik $(e, e) \approx (2.718, 2.718)$.
Menampilkan bidang proyeksi kontur di bawah permukaan (&gt;cp = contour plane):


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasApkom7-8Pramitha25030630106-029.png](images/TugasApkom7-8Pramitha25030630106-029.png)

Perbandingan 4 gaya tampilan kontur dan transparansi dalam satu jendela:


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/TugasApkom7-8Pramitha25030630106-030.png](images/TugasApkom7-8Pramitha25030630106-030.png)

Variasi 9 skema warna spektral bawaan EMT (spectral=1 sampai 9):


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasApkom7-8Pramitha25030630106-031.png](images/TugasApkom7-8Pramitha25030630106-031.png)

Pengaturan arah cahaya (light), cahaya lingkungan (amb), warna RGB, efek pelangi
(color=0), dan permukaan transparan (&gt;transparent):


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Tekan l dan tombol panah untuk arah cahaya (Enter untuk keluar)"):


![images/TugasApkom7-8Pramitha25030630106-032.png](images/TugasApkom7-8Pramitha25030630106-032.png)

\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasApkom7-8Pramitha25030630106-033.png](images/TugasApkom7-8Pramitha25030630106-033.png)

\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasApkom7-8Pramitha25030630106-034.png](images/TugasApkom7-8Pramitha25030630106-034.png)

\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasApkom7-8Pramitha25030630106-035.png](images/TugasApkom7-8Pramitha25030630106-035.png)

========================================================================
6. MENGGAMBAR FUNGSI IMPLISIT TIGA DIMENSI (IMPLICIT PLOTS)
========================================================================


Uraian Teori:
Permukaan implisit di $\mathbb{R}^3$ adalah himpunan titik $(x, y, z)$ yang memenuhi
persamaan $F(x, y, z) = 0$. Euler membangun visualisasi permukaan implisit melalui
irisan-irisan penampang sejajar bidang koordinat:
- implicit=1: irisan sejajar bidang y-z


 - implicit=2: irisan sejajar bidang x-z


 - implicit=4: irisan sejajar bidang x-y


 (Nilai dapat dijumlahkan, misalnya implicit=3 = 1+2 menggabungkan irisan y-z dan x-z).


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasApkom7-8Pramitha25030630106-036.png](images/TugasApkom7-8Pramitha25030630106-036.png)

Penjelasan Output:
Menampilkan permukaan implisit $x^2 + y^3 + zy = 1$ dengan irisan penampang
sejajar bidang y-z dan x-z (implicit=3).


\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user):


![images/TugasApkom7-8Pramitha25030630106-037.png](images/TugasApkom7-8Pramitha25030630106-037.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasApkom7-8Pramitha25030630106-038.png](images/TugasApkom7-8Pramitha25030630106-038.png)

Penjelasan Output:
Memvisualisasikan permukaan kubik implisit $x^2 + y^2 + 4xz + z^3 = 0$ secara utuh
menggunakan opsi &gt;implicit.
========================================================================
7. MENGGAMBAR DATA (x, y, z), FUNGSI PARAMETRIK, TITIK 3D &amp; MODUS ANAGLIF
========================================================================


Uraian Teori:
Permukaan parametrik di ruang $\mathbb{R}^3$ dinyatakan oleh fungsi vektor dua parameter:
$$\gamma(t, s) = \big(x(t,s),\, y(t,s),\, z(t,s)\big)$$
Dengan memanfaatkan operasi matriks di EMT, kisi parameter $(t, s)$ dipetakan menjadi
tiga matriks koordinat $X, Y, Z$.
Contoh 1: Parametrisasi Permukaan Bola dengan Penandaan Garis Lintang Kutub:


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasApkom7-8Pramitha25030630106-039.png](images/TugasApkom7-8Pramitha25030630106-039.png)

Contoh 2: Memplot Matriks Data $(X, Y, Z)$ dari Permukaan Pelana $z = t \cdot s$ dan $x = y \cdot z$:


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasApkom7-8Pramitha25030630106-040.png](images/TugasApkom7-8Pramitha25030630106-040.png)

\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasApkom7-8Pramitha25030630106-041.png](images/TugasApkom7-8Pramitha25030630106-041.png)

Contoh 3: Bola Terdistorsi (Modulasi Harmonik Sferis):


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasApkom7-8Pramitha25030630106-042.png](images/TugasApkom7-8Pramitha25030630106-042.png)

Menggambar Titik Diskrit (Point Cloud) di Ruang 3D (points=true):


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasApkom7-8Pramitha25030630106-043.png](images/TugasApkom7-8Pramitha25030630106-043.png)

Penjelasan Output:
Memplot 500 titik acak berdistribusi normal standar di ruang 3D sebagai awan titik.
Menggambar Kurva Ruang Parametrik 3D (wire=true):


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasApkom7-8Pramitha25030630106-044.png](images/TugasApkom7-8Pramitha25030630106-044.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasApkom7-8Pramitha25030630106-045.png](images/TugasApkom7-8Pramitha25030630106-045.png)

Penjelasan Output:
Kedua perintah menggambar kurva heliks melingkar $\mathbf{r}(t) = \langle \cos t, \sin t, \frac{t}{2\pi} \rangle$
sebagai kurva kawat 3D di ruang.
Menggambar Grafik 3D dalam Modus Anaglif (Kacamata 3D Merah-Sian):


\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasApkom7-8Pramitha25030630106-046.png](images/TugasApkom7-8Pramitha25030630106-046.png)

\>plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasApkom7-8Pramitha25030630106-047.png](images/TugasApkom7-8Pramitha25030630106-047.png)

\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasApkom7-8Pramitha25030630106-048.png](images/TugasApkom7-8Pramitha25030630106-048.png)

Pita Mobius (Mobius Strip) dalam Modus Anaglif:


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasApkom7-8Pramitha25030630106-049.png](images/TugasApkom7-8Pramitha25030630106-049.png)

Simpul Torus Parametrik dalam Modus Anaglif:


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>   z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasApkom7-8Pramitha25030630106-050.png](images/TugasApkom7-8Pramitha25030630106-050.png)

========================================================================
8. MENGGAMBAR DIAGRAM BATANG 3D &amp; GRAFIK STATISTIKA (STATISTICAL PLOTS)
========================================================================


Uraian Teori:
Diagram batang 3D (bar=true) memvisualisasikan matriks nilai $Z_{n \times n}$ sebagai
balok-balok vertikal pada bidang kisi persegi panjang. Vektor $x$ dan $y$ masing-masing
memiliki $n+1$ elemen sebagai batas tepi setiap balok.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasApkom7-8Pramitha25030630106-051.png](images/TugasApkom7-8Pramitha25030630106-051.png)

Penjelasan Output:
Menggambar permukaan paraboloida $z = x^2 + y^2$ dalam bentuk susunan balok-balok
diskrit 3D (histogram 2 peubah).
Memecah permukaan menjadi beberapa bagian terpisah dengan parameter disconnect:


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasApkom7-8Pramitha25030630106-052.png](images/TugasApkom7-8Pramitha25030630106-052.png)

Penskalaan otomatis matriks data acak menggunakan &gt;zscale:


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasApkom7-8Pramitha25030630106-053.png](images/TugasApkom7-8Pramitha25030630106-053.png)

Diagram kolom 3D berkelompok (columnsplot3d) untuk frekuensi simulasi dadu:


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasApkom7-8Pramitha25030630106-054.png](images/TugasApkom7-8Pramitha25030630106-054.png)

========================================================================
9. PLOT 3D KHUSUS &amp; ANIMASI GRAFIK 3D (SPECIAL PLOTS &amp; ANIMATION)
========================================================================


Menggabungkan dua objek permukaan (paraboloida dan bidang singgungnya) menggunakan
holding(1) dan framedplot():


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ...
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasApkom7-8Pramitha25030630106-055.png](images/TugasApkom7-8Pramitha25030630106-055.png)

Menampilkan bidang kontur manual di bawah permukaan dengan plotcontourplane():


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/TugasApkom7-8Pramitha25030630106-056.png](images/TugasApkom7-8Pramitha25030630106-056.png)

Animasi Rotasi Grafik 3D:
Fungsi rotate() memutar sudut pandang grafik secara otomatis dengan merekam
frame menggunakan addpage() lalu memutarnya sebagai animasi.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasApkom7-8Pramitha25030630106-057.png](images/TugasApkom7-8Pramitha25030630106-057.png)

========================================================================
10. MENGGAMBAR GRAFIK 3D DENGAN POVRAY DI EMT
========================================================================


Uraian Teori:
Dengan bantuan pustaka povray.e, Euler dapat menghasilkan berkas skrip POV-Ray
(Persistence of Vision Raytracer) untuk merender grafik 3D fotorealistis lengkap
dengan bayangan lembut, pantulan cahaya (Phong shading), dan transparansi.
Pastikan perangkat lunak POV-Ray sudah terpasang di komputer Anda.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Perbandingan plot3d standar dengan render ray-tracing pov3d pada fungsi $z = x^2 + y^2$:


\>plot3d("x^2+y^2",zoom=2):


![images/TugasApkom7-8Pramitha25030630106-058.png](images/TugasApkom7-8Pramitha25030630106-058.png)

\>pov3d("x^2+y^2",zoom=3);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Permukaan transparan di POV-Ray dengan garis kontur dan modus anaglif:


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Memplot himpunan titik pada bidang kompleks di mana hasil kali jarak ke 1 dan -1 sama dengan 1:


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Memplot benda putar di POV-Ray menggunakan koordinat matriks:


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Gelombang teredam dengan penambahan objek bola merah (povsphere):


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penghalusan permukaan POV-Ray menggunakan vektor normal analitik dari Maxima:


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);

\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Simpul Trefoil (Trefoil Knot) dengan vektor normal analitik:


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);

\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);

\>dn &= crossproduct(dx,dy);

\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';

\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kisi 3D dan kurva spiral di POV-Ray dengan povgrid():


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Objek Konstruktif Solid (CSG): Irisan Tiga Silinder (Steinmetz Solid):


\>povstart(zoom=4);

\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>   writeln(povintersection([c1,c2,c3]));

\>povend;


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Fraktal Spons Menger (Menger Sponge) Rekursif di POV-Ray:


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Operasi Selisih Dua Kubus (povdifference):


\>povstart(light=[5,-5,5],fade=10);

\>povdefine("mycube",povbox(-1,1));

\>c1=povobject("mycube",povlook(red));

\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);

\>writeln(povdifference(c1,c2));

\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Permukaan Implisit di POV-Ray:


\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=70°,height=50°,zoom=4);

\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Objek Mesh Segitiga &amp; Optimasi Berkendala (Maksimum xy dengan syarat x+y=1):


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);

\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);

\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);

\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));

\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));

\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));

\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Anaglif pada Objek POV-Ray (povanaglyph):


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
\>povanaglyph("myscene",zoom=4.5);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

Mendefinisikan Objek Kustom (Dua Cincin Torus Saling Bertautan):


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
\>t1=povdonat(0.8,0.2);

\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0]);

\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>   povend(h=320,w=480);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Visualisasi Program Linear 3D (Metode Simpleks &amp; Daerah Layak):
Memaksimumkan $c \cdot x$ dengan kendala $Ax \le b, \; x \ge 0$:


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];

\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>   writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));

\>writeln(povarrow(x,c\*0.5,povlook(red)));

\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

========================================================================
11. CONTOH SOAL TAMBAHAN (KALKULUS, ALJABAR, DAN TRIGONOMETRI 3D)
========================================================================


Contoh Soal 1 (Kalkulus Peubah Banyak - Permukaan Kuadrik Hiperboloida Berdaun Satu):
Gambarkan grafik permukaan kuadrik hiperboloida berdaun satu yang memenuhi persamaan:
$$\frac{x^2}{4} + \frac{y^2}{9} - \frac{z^2}{4} = 1$$
pada rentang $-4 \le z \le 4$.


\>plot3d("x^2/4 + y^2/9 - z^2/4 - 1", implicit=true, xmin=-5, xmax=5, ymin=-6, ymax=6, zmin=-4, zmax=4, color=cyan):


![images/TugasApkom7-8Pramitha25030630106-059.png](images/TugasApkom7-8Pramitha25030630106-059.png)

Penjelasan Hasil Soal 1:
Grafik menampilkan permukaan hiperboloida berdaun satu yang simetris terhadap sumbu-z.
Irisan horizontal pada setiap bidang $z = k$ berbentuk elips dengan ukuran minimum pada
bidang $z = 0$ (setengah sumbu $a = 2$ dan $b = 3$) dan melebar ke atas maupun ke bawah.


---

Contoh Soal 2 (Aljabar Linear - Perpotongan Tiga Bidang Datar di Ruang R^3):
Visualisasikan sistem persamaan linear tiga variabel berikut sebagai tiga bidang
yang saling berpotongan di ruang $\mathbb{R}^3$:
$$z_1 = 4 - x - y, \quad z_2 = x - y + 1, \quad z_3 = \frac{1}{2}(x + y)$$


\>plot3d("4-x-y",r=3,color=red,\>hue); plot3d("x-y+1",r=3,color=green,\>hue,\>add); plot3d("0.5\*(x+y)",r=3,color=blue,\>hue,\>add):


![images/TugasApkom7-8Pramitha25030630106-060.png](images/TugasApkom7-8Pramitha25030630106-060.png)

Penjelasan Hasil Soal 2:
Ketiga persamaan linear digambarkan sebagai tiga bidang datar berwarna merah, hijau,
dan biru. Perpotongan ketiga bidang tersebut bertemu tepat pada satu titik potong
tunggal yang merupakan solusi unik sistem persamaan linear tiga variabel tersebut.


---

Contoh Soal 3 (Trigonometri 3D - Superposisi Gelombang Kosinus Dua Peubah):
Gambarkan grafik permukaan fungsi trigonometri dua variabel:
$$z = \cos(x) + \cos(y)$$
pada domain $[-\pi, \pi] \times [-\pi, \pi]$ beserta garis konturnya.


\>plot3d("cos(x) + cos(y)", r=pi, \>spectral, \>contour, level=10):


![images/TugasApkom7-8Pramitha25030630106-061.png](images/TugasApkom7-8Pramitha25030630106-061.png)

Penjelasan Hasil Soal 3:
Grafik membentuk pola bukit dan lembah periodik hasil superposisi gelombang kosinus
arah sumbu-x dan sumbu-y. Puncak maksimum bernilai $z = 2$ terletak di titik asal $(0, 0)$,
sedangkan lembah minimum bernilai $z = -2$ berada di keempat sudut domain $(\pm\pi, \pm\pi)$.


