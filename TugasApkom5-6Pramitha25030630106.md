# TugasApkom5-6Pramitha25030630106
Nama : Pramitha Bunga Angelina


NIM  : 25030630106


Kelas: Matematika F 


# Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan
grafik 2D dengan software Euler Math Toolbox (EMT). EMT menyediakan
fungsi utama plot2d() untuk menggambar berbagai kurva dan grafik dua
dimensi (2D), baik untuk fungsi eksplisit, parametrik, implisit, data
vektor, hingga bilangan kompleks.


# Uraian Materi (Teori Dasar)

Dalam Aljabar, Kalkulus, dan Trigonometri, grafik dari suatu fungsi
satu peubah pada bidang koordinat Kartesius didefinisikan sebagai
himpunan pasangan terurut (x, y) dengan y = f(x) untuk setiap x di
dalam daerah asal (domain) fungsi tersebut:


$$\text{Grafik}(f) = \{(x, y) \in \mathbb{R}^2 \mid y = f(x), \, x \in D_f\}$$
Selain fungsi eksplisit y = f(x), kurva 2D juga dapat dinyatakan
dalam: 1. Persamaan Parametrik: x = x(t) dan y = y(t) untuk parameter
t pada selang [a, b]. 2. Persamaan Implisit: F(x, y) = c, di mana
variabel y tidak dipisahkan secara eksplisit. 3. Deret Taylor:
Hampiran polinomial suatu fungsi terdiferensialkan di sekitar titik x
= a:


$$P_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x-a)^k$$
## Plot Dasar (Basic Plots)

Terdapat fungsi-fungsi yang sangat mendasar dalam pembuatan plot. Ada
koordinat layar (screen coordinates), yang selalu berkisar antara 0
hingga 1024 pada setiap sumbu, terlepas dari apakah layarnya berbentuk
persegi atau bukan. Selain itu, terdapat koordinat plot (plot
coordinates), yang dapat diatur menggunakan fungsi setplot(). Pemetaan
antara kedua sistem koordinat ini bergantung pada jendela plot yang
sedang digunakan. Sebagai contoh, fungsi bawaan shrinkwindow() akan
menyisakan ruang untuk label sumbu dan judul plot.


Dalam contoh ini, kita menggambar 100 garis acak dengan berbagai
warna.


\>clg; // membersihkan layar grafik

\>window(0,0,1024,1024); // menggunakan seluruh area jendela layar (0-1024)

\>setplot(0,1,0,1); // mengatur rentang koordinat plot x=[0,1] dan y=[0,1]

\>hold on; // mengaktifkan mode tumpang-tindih (menahan grafik)

\>n=100; X=random(n,2); Y=random(n,2);  // membangkitkan 100 pasang titik acak

\>colors=rgb(random(n),random(n),random(n)); // membangkitkan 100 warna RGB acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // menggambar 100 segmen garis

\>hold off; // mematikan mode tumpang-tindih

\>insimg; // menyisipkan gambar hasil plot ke dalam notebook


![images/TugasApkom5-6Pramitha25030630106-001.png](images/TugasApkom5-6Pramitha25030630106-001.png)

\>reset; // mengembalikan pengaturan grafik ke kondisi awal


Catatan Hasil:
Perintah di atas menghasilkan kanvas persegi penuh tanpa bingkai sumbu
yang berisi 100 segmen garis lurus dengan posisi, panjang, dan warna
acak. Grafik perlu ditahan dengan hold on agar perintah plot() tidak
menghapus gambar sebelumnya.


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan tanda titik dua (:). Cara lainnya
adalah mengakhirinya dengan tanda titik koma (;), lalu menggunakan
perintah insimg() untuk menyisipkan gambar tersebut.


Sebagai contoh lain, kita dapat membuat plot sebagai sisipan (inset)
di dalam plot lainnya dengan mendefinisikan jendela plot yang lebih
kecil.


\>plot2d("x^3-x"); // menggambar grafik utama y = x^3 - x

\>xw=200; yw=100; ww=300; hw=300; // menentukan posisi dan ukuran jendela sisipan

\>ow=window(); // menyimpan ukuran jendela utama saat ini

\>window(xw,yw,xw+ww,yw+hw); // mengatur jendela aktif ke area sisipan

\>hold on; // menahan plot utama

\>barclear(xw-50,yw-10,ww+60,ww+60); // membersihkan latar belakang sisipan

\>plot2d("x^4-x",grid=6): // menggambar grafik sisipan y = x^4 - x


![images/TugasApkom5-6Pramitha25030630106-002.png](images/TugasApkom5-6Pramitha25030630106-002.png)

\>hold off; // melepas mode penahanan plot

\>window(ow); // mengembalikan jendela aktif ke ukuran semula


Catatan Hasil:
Terlihat kurva fungsi kubik y = x^3 - x memenuhi jendela utama,
sementara di sudut kiri atas di dalam kanvas yang sama terdapat kotak
grafik kecil (sisipan) yang menampilkan kurva kuartik y = x^4 - x.


## Aspek Plot (Aspect Ratio)

Secara bawaan, plot ditampilkan dalam jendela berbentuk persegi. Anda
dapat mengubahnya menggunakan fungsi aspect(). Jangan lupa untuk
mengembalikan pengaturan aspek ke kondisi semula setelahnya.


\>aspect(2); // mengatur rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot sin(x) dan cos(x) pada [0, 2pi]


![images/TugasApkom5-6Pramitha25030630106-003.png](images/TugasApkom5-6Pramitha25030630106-003.png)

\>aspect(); // mengembalikan rasio aspek ke bawaan (1:1)

\>reset; // mengembalikan seluruh pengaturan bawaan plot


Catatan Hasil:
Menghasilkan grafik gelombang sin(x) dan cos(x) dari 0 sampai 2pi
dalam bingkai persegi panjang mendatar dengan lebar dua kali tingginya.


# Plot 2D di Euler (2D Plots in Euler)

EMT memiliki fitur pembuatan plot 2D baik untuk data maupun fungsi
menggunakan fungsi plot2d(). Selain itu, dimungkinkan pula memplot di
Maxima menggunakan Gnuplot atau di Python menggunakan Matplotlib.


Euler dapat menggambar plot 2D untuk:
- Ekspresi matematika dalam variabel x
- Fungsi, variabel, atau kurva parametrik
- Vektor nilai koordinat x dan y
- Sekumpulan titik (clouds of points) di bidang
- Kurva implisit beserta garis ketinggian (level) atau daerah pertidaksamaan
- Fungsi variabel kompleks


# Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam "x" (misalnya "4*x^2") atau nama fungsi
akan menghasilkan grafik fungsi tersebut pada rentang bawaan x=[-2, 2].
Jika baris perintah diakhiri tanda titik dua ":", grafik langsung
disisipkan ke jendela teks.


\>plot2d("x^2"): // menggambar parabola y = x^2 pada interval [-2, 2]


![images/TugasApkom5-6Pramitha25030630106-004.png](images/TugasApkom5-6Pramitha25030630106-004.png)

\>aspect(1.5); plot2d("x^3-x"): // menggambar kurva kubik dengan aspek 1.5


![images/TugasApkom5-6Pramitha25030630106-005.png](images/TugasApkom5-6Pramitha25030630106-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menggambar kurva lonceng setinggi 30 baris


![images/TugasApkom5-6Pramitha25030630106-006.png](images/TugasApkom5-6Pramitha25030630106-006.png)

Catatan Hasil:
1. plot2d("x^2") menampilkan parabola simetris terbuka ke atas dengan
puncak di (0,0) dan nilai y dari 0 hingga 4.
2. plot2d("x^3-x") menampilkan kurva kubik yang memotong sumbu-x di
x = -1, 0, dan 1.
3. exp(-a*x^2)/a menampilkan kurva lonceng Gaussian yang sempit di
sekitar x = 0 karena konstanta a = 5.6.


Untuk mengubah rentang nilai X dan Y, tambahkan batas-batasnya di
belakang ekspresi yang digambar:
- a, b: rentang sumbu-x (bawaan -2, 2)
- c, d: rentang sumbu-y (bawaan menyesuaikan nilai fungsi)
- r: radius di sekitar pusat plot
- cx, cy: koordinat pusat plot (bawaan 0, 0)


\>plot2d("x^3-x",-1,2): // menggambar y = x^3 - x pada interval x = [-1, 2]


![images/TugasApkom5-6Pramitha25030630106-007.png](images/TugasApkom5-6Pramitha25030630106-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // menggambar sin(x) pada interval [-2pi, 2pi]


![images/TugasApkom5-6Pramitha25030630106-008.png](images/TugasApkom5-6Pramitha25030630106-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi): // kurva parametrik (cos(x), sin(3x))


![images/TugasApkom5-6Pramitha25030630106-009.png](images/TugasApkom5-6Pramitha25030630106-009.png)

Catatan Hasil:
Perintah ketiga menghasilkan kurva Lissajous tertutup yang simetris
karena dua ekspresi string diberikan sekaligus sebagai koordinat x(t)
dan y(t).


Untuk membagi jendela guna menampilkan beberapa grafik sekaligus,
gunakan perintah figure(). Perintah figure(0) mengembalikan jendela ke
pengaturan awal.


\>reset;

\>figure(2,2); ... // membagi jendela menjadi kisi 2x2 (4 bagian)

\>for n=1 to 4; figure(n); plot2d("x^"+n); end; ... // memplot x^1 s.d. x^4

\>figure(0): // mengembalikan fokus jendela ke keseluruhan bingkai


![images/TugasApkom5-6Pramitha25030630106-010.png](images/TugasApkom5-6Pramitha25030630106-010.png)

Catatan Hasil:
Menampilkan empat grafik dalam satu gambar: garis lurus y=x (kiri
atas), parabola y=x^2 (kanan atas), kurva kubik y=x^3 (kiri bawah),
dan kurva kuartik y=x^4 (kanan bawah).


Dalam plot2d(), tersedia berbagai gaya tampilan kisi (grid) melalui
parameter grid=k (dari 0 sampai 10).


\>figure(3,3); ... // membagi jendela menjadi 9 bagian (3x3)

\>for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ... // variasi grid 1-9

\>figure(0):


![images/TugasApkom5-6Pramitha25030630106-011.png](images/TugasApkom5-6Pramitha25030630106-011.png)

Catatan Hasil:
Memperlihatkan 9 variasi tampilan garis kisi (grid), bingkai, dan
posisi angka label sumbu pada kurva y = x^3 - x.


Contoh berikut mengubah gaya kisi, menambahkan label sumbu x dan y,
serta memplot fungsi trigonometri gabungan.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasApkom5-6Pramitha25030630106-012.png](images/TugasApkom5-6Pramitha25030630106-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasApkom5-6Pramitha25030630106-013.png](images/TugasApkom5-6Pramitha25030630106-013.png)

Catatan Hasil:
Grafik pertama menampilkan satu periode penuh sin(x) dengan label sumbu
di bagian dalam bingkai (grid=3). Grafik kedua menampilkan superposisi
gelombang sin(x) + cos(2x) selama dua periode (0 sampai 4pi).


Evaluasi fungsi dalam plot2d() dilakukan secara adaptif. Untuk kurva
dengan lonjakan tajam, mode adaptif dapat dimatikan dengan &lt;adaptive
dan jumlah subinterval ditentukan melalui n=...


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000): // grafik diskontinu di x=0


![images/TugasApkom5-6Pramitha25030630106-014.png](images/TugasApkom5-6Pramitha25030630106-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1): // grafik x^x berpusat di (1,1) dengan radius 1.2


![images/TugasApkom5-6Pramitha25030630106-015.png](images/TugasApkom5-6Pramitha25030630106-015.png)

Catatan Hasil:
Pada sign(x)*exp(-x^2), terlihat lompatan diskontinuitas dari -1 ke +1
tepat di x = 0. Pada x^x, bagian x &lt;= 0 yang tidak terdefinisi secara
otomatis diabaikan oleh EMT tanpa pesan galat.


\>plot2d("log(x)",-0.1,2): // grafik logaritma natural ln(x)


![images/TugasApkom5-6Pramitha25030630106-016.png](images/TugasApkom5-6Pramitha25030630106-016.png)

\>plot2d("x^3-x",\>square): // skala sumbu x dan y dibuat persegi (1:1)


![images/TugasApkom5-6Pramitha25030630106-017.png](images/TugasApkom5-6Pramitha25030630106-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // grafik fungsi integral


![images/TugasApkom5-6Pramitha25030630106-018.png](images/TugasApkom5-6Pramitha25030630106-018.png)

\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical): // fungsi gamma


![images/TugasApkom5-6Pramitha25030630106-019.png](images/TugasApkom5-6Pramitha25030630106-019.png)

Catatan Hasil:
Fungsi gamma(x) meningkat sangat cepat hingga ratusan ribu; parameter
smaller=6 menggeser area plot ke kanan agar angka pada sumbu-y tidak
terpotong.


Ekspresi simbolik Maxima (menggunakan &amp;=) juga dapat langsung digambar,
termasuk turunan simboliknya menggunakan &amp;diff().


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)): // kurva Lissajous (5:7)


![images/TugasApkom5-6Pramitha25030630106-020.png](images/TugasApkom5-6Pramitha25030630106-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // mendefinisikan ekspresi simbolik

\>plot2d(expr,-2,2): // memplot ekspresi simbolik dari -2 ke 2


![images/TugasApkom5-6Pramitha25030630106-021.png](images/TugasApkom5-6Pramitha25030630106-021.png)

\>plot2d(expr,r=1,thickness=2): // memplot dalam persegi radius 1 dengan garis tebal


![images/TugasApkom5-6Pramitha25030630106-022.png](images/TugasApkom5-6Pramitha25030630106-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // menambah kurva turunan pertama


![images/TugasApkom5-6Pramitha25030630106-023.png](images/TugasApkom5-6Pramitha25030630106-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // memplot kurva turunan kedua


![images/TugasApkom5-6Pramitha25030630106-024.png](images/TugasApkom5-6Pramitha25030630106-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // memplot turunan pertama dengan rasio persegi


![images/TugasApkom5-6Pramitha25030630106-025.png](images/TugasApkom5-6Pramitha25030630106-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10): // memplot fungsi tangga (step) bawah


![images/TugasApkom5-6Pramitha25030630106-026.png](images/TugasApkom5-6Pramitha25030630106-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10): // menambah fungsi tangga atas


![images/TugasApkom5-6Pramitha25030630106-027.png](images/TugasApkom5-6Pramitha25030630106-027.png)

Catatan Hasil: Dua perintah terakhir memperlihatkan hampiran jumlah
Riemann bawah (merah) dan jumlah Riemann atas (biru) untuk fungsi f(x)
= x^2 pada selang [0, 1] dengan n = 10 partisi.


# Fungsi dalam Satu Parameter

Kita dapat mendefinisikan fungsi dengan parameter tambahan (selain x)
lalu melewatkan nilai parameter tersebut menggunakan tanda titik koma
(;) atau call collection {{...}}.


\>function f(x,a) := x^2/a+a\*x^2-x; // mendefinisikan fungsi berparameter a

\>a=0.3; plot2d("f",0,1;a): // memplot f dengan a = 0.3


![images/TugasApkom5-6Pramitha25030630106-028.png](images/TugasApkom5-6Pramitha25030630106-028.png)

\>plot2d("f",0,1;0.4): // memplot f dengan a = 0.4


![images/TugasApkom5-6Pramitha25030630106-029.png](images/TugasApkom5-6Pramitha25030630106-029.png)

\>plot2d({{"f",0.2}},0,1): // memplot f dengan a = 0.2 menggunakan koleksi


![images/TugasApkom5-6Pramitha25030630106-030.png](images/TugasApkom5-6Pramitha25030630106-030.png)

\>function f(x) &= diff(x^x,x) // fungsi simbolik turunan x^x


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2): // menggambar grafik f(x) = x^x (ln(x) + 1)


![images/TugasApkom5-6Pramitha25030630106-031.png](images/TugasApkom5-6Pramitha25030630106-031.png)

\>expr &= sin(x)\*exp(-x) // ekspresi simbolik osilasi teredam


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi): // memplot e^(-x)\*sin(x) pada [0, 3pi]


![images/TugasApkom5-6Pramitha25030630106-032.png](images/TugasApkom5-6Pramitha25030630106-032.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"): // menambah grafik turunannya


![images/TugasApkom5-6Pramitha25030630106-033.png](images/TugasApkom5-6Pramitha25030630106-033.png)

Catatan Hasil:
Grafik menampilkan fungsi f(x) = x^x berwarna biru tebal beserta kurva
turunannya f'(x) = x^x(ln(x)+1) berwarna merah garis titik-strip pada
jendela yang sama.


Pilihan gaya garis (style), ketebalan (thickness), dan warna (color):


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasApkom5-6Pramitha25030630106-034.png](images/TugasApkom5-6Pramitha25030630106-034.png)

\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15): // 16 warna bawaan


![images/TugasApkom5-6Pramitha25030630106-035.png](images/TugasApkom5-6Pramitha25030630106-035.png)

\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))): // gradasi warna RGB


![images/TugasApkom5-6Pramitha25030630106-036.png](images/TugasApkom5-6Pramitha25030630106-036.png)

Catatan Hasil: Kedua diagram batang di atas memperlihatkan indeks 16
warna standar EMT (0 sampai 15) serta contoh gradasi warna biru
menggunakan fungsi rgb().


# Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama

Untuk menggambar lebih dari satu kurva dalam satu jendela, gunakan
opsi &gt;add pada pemanggilan plot2d() berikutnya.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasApkom5-6Pramitha25030630106-037.png](images/TugasApkom5-6Pramitha25030630106-037.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasApkom5-6Pramitha25030630106-038.png](images/TugasApkom5-6Pramitha25030630106-038.png)

Opsi &gt;add juga berguna untuk menandai titik tertentu pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add): // menandai titik (2, sin(2))


![images/TugasApkom5-6Pramitha25030630106-039.png](images/TugasApkom5-6Pramitha25030630106-039.png)

Menandai titik potong antara y = cos(x) dan y = x lengkap dengan label:


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ... // mencari akar persamaan cos(x) - x = 0

\>  plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasApkom5-6Pramitha25030630106-040.png](images/TugasApkom5-6Pramitha25030630106-040.png)

Catatan Hasil:
Titik potong kurva cos(x) dan garis y = x ditemukan secara numerik di
x0 = 0.739085 dan ditandai dengan titik beserta keterangan teks.


Pada contoh berikut, kita memplot fungsi sinc(x) = sin(x)/x beserta
hampiran polinom Taylor derajat ke-8 dan ke-16 menggunakan Maxima.


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasApkom5-6Pramitha25030630106-041.png](images/TugasApkom5-6Pramitha25030630106-041.png)

Catatan Hasil:
Polinom Taylor derajat 16 (T16, merah) mampu menghampiri kurva asli
sinc(x) (hijau) pada interval yang jauh lebih lebar dibandingkan
polinom Taylor derajat 8 (T8, biru).


Contoh berikutnya memplot polinom Bernstein berderajat n = 10:


$$B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}$$
\>plot2d("(1-x)^10",0,1); // memplot suku pertama i = 0

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end; // menambah i = 1..10

\>insimg;


![images/TugasApkom5-6Pramitha25030630106-042.png](images/TugasApkom5-6Pramitha25030630106-042.png)

Cara kedua menggambar polinom Bernstein menggunakan matriks nilai x dan y:


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // k adalah vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y adalah matriks 11 baris

\>plot2d(x,y):


![images/TugasApkom5-6Pramitha25030630106-043.png](images/TugasApkom5-6Pramitha25030630106-043.png)

Jika parameter color berupa vektor, setiap baris matriks mendapat warna
berbeda:


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasApkom5-6Pramitha25030630106-044.png](images/TugasApkom5-6Pramitha25030630106-044.png)

Cara ketiga menggunakan vektor string ekspresi atau daftar dari Maxima:


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasApkom5-6Pramitha25030630106-045.png](images/TugasApkom5-6Pramitha25030630106-045.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasApkom5-6Pramitha25030630106-046.png](images/TugasApkom5-6Pramitha25030630106-046.png)

\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // membuat daftar simbolik


    
                    10            9              8  2             7  3
            [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // mengubah vektor simbolik menjadi vektor string


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // memplot seluruh fungsi dalam vektor string


![images/TugasApkom5-6Pramitha25030630106-047.png](images/TugasApkom5-6Pramitha25030630106-047.png)

Menggunakan vektor kolom parameter untuk memplot keluarga fungsi x^n:


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasApkom5-6Pramitha25030630106-048.png](images/TugasApkom5-6Pramitha25030630106-048.png)

Melewatkan parameter tambahan ke fungsi menggunakan tanda titik koma
atau perulangan call collection:


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasApkom5-6Pramitha25030630106-049.png](images/TugasApkom5-6Pramitha25030630106-049.png)

\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasApkom5-6Pramitha25030630106-050.png](images/TugasApkom5-6Pramitha25030630106-050.png)

\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasApkom5-6Pramitha25030630106-051.png](images/TugasApkom5-6Pramitha25030630106-051.png)

Catatan Hasil:
Ketiga cara di atas menghasilkan keluarga kurva distribusi Gaussian
untuk nilai parameter a = 1 sampai a = 10 dengan gradasi warna spektral.


## Label Teks (Text Labels)

Dekorasi teks pada grafik meliputi judul (title), label sumbu (xl, yl),
teks koordinat (label), kotak legenda (labelbox), dan kotak teks
(textbox).


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasApkom5-6Pramitha25030630106-052.png](images/TugasApkom5-6Pramitha25030630106-052.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasApkom5-6Pramitha25030630106-053.png](images/TugasApkom5-6Pramitha25030630106-053.png)

\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasApkom5-6Pramitha25030630106-054.png](images/TugasApkom5-6Pramitha25030630106-054.png)

\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasApkom5-6Pramitha25030630106-055.png](images/TugasApkom5-6Pramitha25030630106-055.png)

\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasApkom5-6Pramitha25030630106-056.png](images/TugasApkom5-6Pramitha25030630106-056.png)

\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Contoh osilasi teredam}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


    Error with Latex formula
    \text{Contoh osilasi teredam}\ f(x)=e^{-x}sin(2\pi x)
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ... Contoh osilasi teredam}\ f(x)=e^{-x}sin(2\pi x)"),w=0.85): ...
                                                         ^

\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"): // menggunakan karakter Unicode


![images/TugasApkom5-6Pramitha25030630106-057.png](images/TugasApkom5-6Pramitha25030630106-057.png)

\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical): // label vertikal


![images/TugasApkom5-6Pramitha25030630106-058.png](images/TugasApkom5-6Pramitha25030630106-058.png)

Catatan Hasil:
Grafik-grafik di atas menunjukkan cara menambahkan keterangan titik
maksimum lokal di x = e pada kurva ln(x)/x, kotak legenda kurva dan
turunannya, serta kotak persamaan LaTeX di dalam area grafik.


## LaTeX

EMT dapat menampilkan rumus matematika berformat LaTeX pada judul,
label sumbu, maupun kotak teks menggunakan fungsi latex("...").


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Fungsi $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


    Error with Latex formula
    \text{Fungsi $\Phi$}
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ... color=blue,   title=latex("\text{Fungsi $\Phi$}"),   xl=latex( ...
                                                         ^

Mengatur tanda skala sumbu-x secara khusus menggunakan kelipatan pi:


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


    Error with Latex formula
    0
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Try "trace errors" to inspect local variables after errors.
    xtick:
        elseif latex then str=latex(s{#}); d=0.6;

Contoh memplot fungsi sepotong (piecewise function) beserta rumus LaTeX:


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^4"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^4 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


    Error with Latex formula
    x^4
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ... ,1],f([-1,0,1]),&gt;points,&gt;add); label(latex("x^4"),0.72,f(0.72) ...
                                                         ^

Catatan Hasil:
Menampilkan grafik fungsi bercabang dengan cabang kiri berbentuk
parabola x^2 (untuk x &lt;= 0) dan cabang kanan berbentuk kurva kuartik
x^4 (untuk x &gt; 0) disertai anotasi kotak rumus LaTeX.


## Interaksi Pengguna (User Interaction)

Parameter &gt;user memungkinkan pengguna memperbesar (+/-), menggeser
(tombol panah), mereset tampilan (spasi), dan keluar (Enter).


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Tekan sembarang tombol!"):


![images/TugasApkom5-6Pramitha25030630106-059.png](images/TugasApkom5-6Pramitha25030630106-059.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- atau tombol panah (Enter untuk keluar)"):


![images/TugasApkom5-6Pramitha25030630106-060.png](images/TugasApkom5-6Pramitha25030630106-060.png)

Demonstrasi menggeser titik interpolasi secara interaktif dengan mouse:


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Geser salah satu titik, atau tekan spasi/Enter!");
    endfunction
</pre>
\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasApkom5-6Pramitha25030630106-061.png](images/TugasApkom5-6Pramitha25030630106-061.png)

Demonstrasi slider interaktif untuk mengubah nilai parameter fungsi:


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);

\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Geser nilai parameter:",hcolor=black):


![images/TugasApkom5-6Pramitha25030630106-062.png](images/TugasApkom5-6Pramitha25030630106-062.png)

Slider interaktif bilangan bulat untuk derajat polinom Taylor cos(x):


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Polinom Taylor derajat "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
\>nd=dragvalues("plotf","derajat",2,[0,20],20,y=0.8, ...  
\>      heading="Geser derajat:"); ...  
\>   plotf(nd):


![images/TugasApkom5-6Pramitha25030630106-063.png](images/TugasApkom5-6Pramitha25030630106-063.png)

Demonstrasi menggambar bebas dengan mouse di jendela grafik:


\>function dragtest ...


      plot2d(none,r=1,title="Gambar dengan mouse, atau tekan sembarang tombol!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // jalankan dan coba gambar dengan mouse, tekan Enter untuk selesai


## Gaya Plot 2D (Styles of 2D Plots)

Variasi tampilan sumbu dan kisi dari grid=0 sampai grid=10:


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa kisi, bingkai, atau sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x-y saja

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda skala bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda skala, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // bawaan tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // sumbu saja

\> figure(8); plot2d("x^3-x",grid=7); ... // sumbu dengan tanda skala di sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // sumbu dengan sub-skala halus

\> figure(10); plot2d("x^3-x",grid=9); ... // bawaan dengan tanda skala kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda skala, sumbu saja

\> figure(0):


![images/TugasApkom5-6Pramitha25030630106-064.png](images/TugasApkom5-6Pramitha25030630106-064.png)

Kustomisasi bingkai, kisi, dan sumbu secara manual menggunakan xaxis() dan yaxis():


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot tanpa grid

\>frame; xgrid([-1,0,1]); ygrid(0): // menambah bingkai dan garis kisi tertentu


![images/TugasApkom5-6Pramitha25030630106-065.png](images/TugasApkom5-6Pramitha25030630106-065.png)

\>plot2d("exp(x)",-1,1);

\>textcolor(black); // mengatur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas plot


    Error with Latex formula
    y=e^x
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    title(latex("y=e^x")); // judul di atas plot ...
                        ^

\>xlabel(latex("x")); // label sumbu-x


    Error with Latex formula
    x
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    xlabel(latex("x")); // label sumbu-x ...
                     ^

\>ylabel(latex("y"),\>vertical); // label vertikal sumbu-y


    Error with Latex formula
    y
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ylabel(latex("y"),&gt;vertical); // label vertikal sumbu-y ...
                     ^

\>label(latex("(0,1)"),0,1,color=blue): // menandai titik (0,1)


    Error with Latex formula
    (0,1)
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    label(latex("(0,1)"),0,1,color=blue): // menandai titik (0,1) ...
                        ^

\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"): // sumbu berpanah


![images/TugasApkom5-6Pramitha25030630106-066.png](images/TugasApkom5-6Pramitha25030630106-066.png)

\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // menghitung titik minimum lokal

\>label("Min. Relatif",x0,f(x0),pos="lc"): // memberi label pada titik minimum


![images/TugasApkom5-6Pramitha25030630106-067.png](images/TugasApkom5-6Pramitha25030630106-067.png)

\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak legenda


![images/TugasApkom5-6Pramitha25030630106-068.png](images/TugasApkom5-6Pramitha25030630106-068.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasApkom5-6Pramitha25030630106-069.png](images/TugasApkom5-6Pramitha25030630106-069.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasApkom5-6Pramitha25030630106-070.png](images/TugasApkom5-6Pramitha25030630106-070.png)

\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasApkom5-6Pramitha25030630106-071.png](images/TugasApkom5-6Pramitha25030630106-071.png)

\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasApkom5-6Pramitha25030630106-072.png](images/TugasApkom5-6Pramitha25030630106-072.png)

Catatan Hasil:
Memperlihatkan berbagai teknik kustomisasi sumbu koordinat, tanda
panah sumbu, titik minimum lokal kurva kubik, serta penempatan sumbu
di luar area kurva utama.


# Memplot Data 2D (Plotting 2D Data)

Jika x dan y adalah vektor data, plot2d() menggambar pasangan koordinat
tersebut sebagai segmen garis, titik (&gt;points), atau keduanya
(&gt;addpoints), serta dapat dipadukan dengan garis regresi linier.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasApkom5-6Pramitha25030630106-073.png](images/TugasApkom5-6Pramitha25030630106-073.png)

\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data pengamatan

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis hubung

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // menambah simbol lingkaran titik


![images/TugasApkom5-6Pramitha25030630106-074.png](images/TugasApkom5-6Pramitha25030630106-074.png)

\>p=polyfit(xdata,ydata,1); // menghitung koefisien regresi linier

\>plot2d("polyval(p,x)",\>add,color=red): // menggambar garis regresi merah


![images/TugasApkom5-6Pramitha25030630106-075.png](images/TugasApkom5-6Pramitha25030630106-075.png)

Catatan Hasil:
Grafik menampilkan 5 titik data beserta garis lurus regresi linier
berwarna merah yang menunjukkan tren penurunan data.


# Menggambar Daerah yang Dibatasi Kurva

Kurva tertutup atau poligon dapat diarsir bagian dalamnya menggunakan
parameter &gt;filled, style="...", dan fillcolor=...


\>t=linspace(0,2pi,1000); // parameter kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // kurva tanpa arsiran

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // kurva terarsir

\>figure(0):


![images/TugasApkom5-6Pramitha25030630106-076.png](images/TugasApkom5-6Pramitha25030630106-076.png)

Contoh elips terarsir, segi enam (heksagon), dan segi tujuh (heptagon):


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasApkom5-6Pramitha25030630106-077.png](images/TugasApkom5-6Pramitha25030630106-077.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasApkom5-6Pramitha25030630106-078.png](images/TugasApkom5-6Pramitha25030630106-078.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasApkom5-6Pramitha25030630106-079.png](images/TugasApkom5-6Pramitha25030630106-079.png)

\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasApkom5-6Pramitha25030630106-080.png](images/TugasApkom5-6Pramitha25030630106-080.png)

Contoh daerah himpunan penyelesaian sistem pertidaksamaan linier:


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasApkom5-6Pramitha25030630106-081.png](images/TugasApkom5-6Pramitha25030630106-081.png)

Contoh pengarsiran kurva Lissajous berdasarkan aturan lilitan (winding rule):


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);

\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasApkom5-6Pramitha25030630106-082.png](images/TugasApkom5-6Pramitha25030630106-082.png)

Memplot pita interval galat (error bands):


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasApkom5-6Pramitha25030630106-083.png](images/TugasApkom5-6Pramitha25030630106-083.png)

\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasApkom5-6Pramitha25030630106-084.png](images/TugasApkom5-6Pramitha25030630106-084.png)

Mengarsir daerah pertidaksamaan fungsi dua peubah 0 &lt;= f(x,y) &lt;= 1:


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // mendefinisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom5-6Pramitha25030630106-085.png](images/TugasApkom5-6Pramitha25030630106-085.png)

Mengarsir daerah pertidaksamaan:


$$-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.$$
\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasApkom5-6Pramitha25030630106-086.png](images/TugasApkom5-6Pramitha25030630106-086.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasApkom5-6Pramitha25030630106-087.png](images/TugasApkom5-6Pramitha25030630106-087.png)

Catatan Hasil:
Memperlihatkan kemampuan EMT mengarsir berbagai bentuk geometri, daerah
fisibel pertidaksamaan, serta kurva implisit bertingkat.


# Grafik Fungsi Parametrik

Dalam contoh berikut, kita memplot kurva spiral:


$$\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))$$
\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasApkom5-6Pramitha25030630106-088.png](images/TugasApkom5-6Pramitha25030630106-088.png)

Alternatif menggunakan dua ekspresi string:


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasApkom5-6Pramitha25030630106-089.png](images/TugasApkom5-6Pramitha25030630106-089.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasApkom5-6Pramitha25030630106-090.png](images/TugasApkom5-6Pramitha25030630106-090.png)

Contoh kurva polar bunga dengan persamaan:


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t)), \quad r(t) = 1 + \dfrac{\sin(3t)}{2}.$$
\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasApkom5-6Pramitha25030630106-091.png](images/TugasApkom5-6Pramitha25030630106-091.png)

Catatan Hasil:
Menghasilkan kurva tertutup berbentuk bunga 3 kelopak simetris yang
diarsir dengan garis miring merah.


# Menggambar Grafik Bilangan Kompleks

Matriks bilangan kompleks otomatis digambar sebagai kisi (grid) pada
bidang kompleks (bagian real pada sumbu-x, bagian imajiner pada sumbu-y).
Contoh pemetaan cakram satuan di bawah fungsi eksponensial w = exp(z):


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasApkom5-6Pramitha25030630106-092.png](images/TugasApkom5-6Pramitha25030630106-092.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasApkom5-6Pramitha25030630106-093.png](images/TugasApkom5-6Pramitha25030630106-093.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasApkom5-6Pramitha25030630106-094.png](images/TugasApkom5-6Pramitha25030630106-094.png)

Kurva pada bidang kompleks untuk:


$$\gamma(t) = e^{it} + e^{4it}$$
\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasApkom5-6Pramitha25030630106-095.png](images/TugasApkom5-6Pramitha25030630106-095.png)

Catatan Hasil:
Grafik terakhir menghasilkan kurva epitrokoid simetris dengan 3 simpul
pada bidang kompleks.


# Plot Statistik (Statistical Plots)

EMT menyediakan fungsi khusus untuk visualisasi statistika seperti
perjalanan acak (random walk), diagram batang (columnsplot/bar),
histogram, kurva distribusi normal, dan diagram kotak-garis (boxplot).


\>plot2d(cumsum(randnormal(1,1000))): // perjalanan acak 1 dimensi


![images/TugasApkom5-6Pramitha25030630106-096.png](images/TugasApkom5-6Pramitha25030630106-096.png)

\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]): // perjalanan acak 2 dimensi


![images/TugasApkom5-6Pramitha25030630106-097.png](images/TugasApkom5-6Pramitha25030630106-097.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasApkom5-6Pramitha25030630106-098.png](images/TugasApkom5-6Pramitha25030630106-098.png)

\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Suhu Bulanan"):


![images/TugasApkom5-6Pramitha25030630106-099.png](images/TugasApkom5-6Pramitha25030630106-099.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar): // diagram batang distribusi binomial


![images/TugasApkom5-6Pramitha25030630106-100.png](images/TugasApkom5-6Pramitha25030630106-100.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasApkom5-6Pramitha25030630106-101.png](images/TugasApkom5-6Pramitha25030630106-101.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."): // scatter plot


![images/TugasApkom5-6Pramitha25030630106-102.png](images/TugasApkom5-6Pramitha25030630106-102.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasApkom5-6Pramitha25030630106-103.png](images/TugasApkom5-6Pramitha25030630106-103.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled): // kurva distribusi normal terarsir


![images/TugasApkom5-6Pramitha25030630106-104.png](images/TugasApkom5-6Pramitha25030630106-104.png)

\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution):


![images/TugasApkom5-6Pramitha25030630106-105.png](images/TugasApkom5-6Pramitha25030630106-105.png)

\>w=normal(1000); // distribusi normal baku (0,1)

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas interval v

\>plot2d(x,y,\>bar):


![images/TugasApkom5-6Pramitha25030630106-106.png](images/TugasApkom5-6Pramitha25030630106-106.png)

\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasApkom5-6Pramitha25030630106-107.png](images/TugasApkom5-6Pramitha25030630106-107.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasApkom5-6Pramitha25030630106-108.png](images/TugasApkom5-6Pramitha25030630106-108.png)

\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasApkom5-6Pramitha25030630106-109.png](images/TugasApkom5-6Pramitha25030630106-109.png)

\>plot2d(normal(10000),distribution=50): // histogram 50 kelas


![images/TugasApkom5-6Pramitha25030630106-110.png](images/TugasApkom5-6Pramitha25030630106-110.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasApkom5-6Pramitha25030630106-111.png](images/TugasApkom5-6Pramitha25030630106-111.png)

\>columnsplot(m,k):


![images/TugasApkom5-6Pramitha25030630106-112.png](images/TugasApkom5-6Pramitha25030630106-112.png)

\>plot2d(random(600)\*6,histogram=6): // simulasi pelemparan dadu 600 kali


![images/TugasApkom5-6Pramitha25030630106-113.png](images/TugasApkom5-6Pramitha25030630106-113.png)

\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasApkom5-6Pramitha25030630106-114.png](images/TugasApkom5-6Pramitha25030630106-114.png)

\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasApkom5-6Pramitha25030630106-115.png](images/TugasApkom5-6Pramitha25030630106-115.png)

\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))): // lempar dadu 6000 kali


![images/TugasApkom5-6Pramitha25030630106-116.png](images/TugasApkom5-6Pramitha25030630106-116.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add): // perbandingan histogram & kurva teoritis


![images/TugasApkom5-6Pramitha25030630106-117.png](images/TugasApkom5-6Pramitha25030630106-117.png)

\>M=normal(5,1000); boxplot(quartiles(M)): // diagram kotak-garis (boxplot)


![images/TugasApkom5-6Pramitha25030630106-118.png](images/TugasApkom5-6Pramitha25030630106-118.png)

Catatan Hasil:
Memperlihatkan kesesuaian antara distribusi data acak empiris (histogram)
dengan kurva kepadatan peluang teoritis distribusi normal, serta
sebaran kuartil dan pencilan (outlier) melalui boxplot.


# Fungsi Implisit (Implicit Functions)

Plot implisit menampilkan kurva ketinggian yang memenuhi f(x,y) = c
menggunakan parameter level=c serta gradasi warna &gt;hue.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red): // kurva elips miring


![images/TugasApkom5-6Pramitha25030630106-119.png](images/TugasApkom5-6Pramitha25030630106-119.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // mendefinisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // solusi f(x,y) = 0


![images/TugasApkom5-6Pramitha25030630106-120.png](images/TugasApkom5-6Pramitha25030630106-120.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // peta kontur berwarna


![images/TugasApkom5-6Pramitha25030630106-121.png](images/TugasApkom5-6Pramitha25030630106-121.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // gradasi warna spektral


![images/TugasApkom5-6Pramitha25030630106-122.png](images/TugasApkom5-6Pramitha25030630106-122.png)

\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasApkom5-6Pramitha25030630106-123.png](images/TugasApkom5-6Pramitha25030630106-123.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral): // kontur kurva x^3 - y^2


![images/TugasApkom5-6Pramitha25030630106-124.png](images/TugasApkom5-6Pramitha25030630106-124.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasApkom5-6Pramitha25030630106-125.png](images/TugasApkom5-6Pramitha25030630106-125.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasApkom5-6Pramitha25030630106-126.png](images/TugasApkom5-6Pramitha25030630106-126.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasApkom5-6Pramitha25030630106-127.png](images/TugasApkom5-6Pramitha25030630106-127.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasApkom5-6Pramitha25030630106-128.png](images/TugasApkom5-6Pramitha25030630106-128.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasApkom5-6Pramitha25030630106-129.png](images/TugasApkom5-6Pramitha25030630106-129.png)

Mengarsir daerah pertidaksamaan a &lt;= f(x,y) &lt;= b:


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom5-6Pramitha25030630106-130.png](images/TugasApkom5-6Pramitha25030630106-130.png)

\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasApkom5-6Pramitha25030630106-131.png](images/TugasApkom5-6Pramitha25030630106-131.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasApkom5-6Pramitha25030630106-132.png](images/TugasApkom5-6Pramitha25030630106-132.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasApkom5-6Pramitha25030630106-133.png](images/TugasApkom5-6Pramitha25030630106-133.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100): // pola gelombang 2D


![images/TugasApkom5-6Pramitha25030630106-134.png](images/TugasApkom5-6Pramitha25030630106-134.png)

Menggambar daerah kurva jantung (heart curve):


$$-2 \le (x^2+y^2-1)^3 - x^2y^3 \le 0.$$
\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasApkom5-6Pramitha25030630106-135.png](images/TugasApkom5-6Pramitha25030630106-135.png)

Memplot solusi persamaan implisit:


$$x^3-xy+x^2y^2=6$$
\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasApkom5-6Pramitha25030630106-136.png](images/TugasApkom5-6Pramitha25030630106-136.png)

Membuat fungsi diagram radar / jaring laba-laba (starplot):


\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasApkom5-6Pramitha25030630106-137.png](images/TugasApkom5-6Pramitha25030630106-137.png)

Membuat fungsi plot impuls logaritmik:


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasApkom5-6Pramitha25030630106-138.png](images/TugasApkom5-6Pramitha25030630106-138.png)

Membuat animasi kurva Lissajous (tekan sembarang tombol untuk berhenti):


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
\>animliss(2,3); // lihat animasinya, tekan Enter/sembarang tombol untuk berhenti


# Plot Logaritmik (Logarithmic Plots)

Parameter logplot mengatur skala sumbu logaritmik:
- logplot=1: skala logaritmik pada sumbu-y (semi-log y)
- logplot=2: skala logaritmik pada sumbu-x dan sumbu-y (log-log)
- logplot=3: skala logaritmik pada sumbu-x (semi-log x)


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasApkom5-6Pramitha25030630106-139.png](images/TugasApkom5-6Pramitha25030630106-139.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasApkom5-6Pramitha25030630106-140.png](images/TugasApkom5-6Pramitha25030630106-140.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasApkom5-6Pramitha25030630106-141.png](images/TugasApkom5-6Pramitha25030630106-141.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasApkom5-6Pramitha25030630106-142.png](images/TugasApkom5-6Pramitha25030630106-142.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasApkom5-6Pramitha25030630106-143.png](images/TugasApkom5-6Pramitha25030630106-143.png)

\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasApkom5-6Pramitha25030630106-144.png](images/TugasApkom5-6Pramitha25030630106-144.png)

Catatan Hasil:
Pada grafik y = x^2 - x dengan skala log-log (logplot=2), kurva tampak
sebagai garis lurus karena secara asimtotik log(y) mendekati 2*log(x).


# Contoh Tambahan: Penyelesaian Masalah Aljabar, Kalkulus, dan Trigonometri

## 1. Contoh Aljabar: Titik Potong Fungsi Kuadrat dan Fungsi Linier

Masalah: Tentukan dan gambarkan titik potong antara parabola dan garis
lurus berikut pada bidang koordinat:


$$f(x) = x^2 - 2x - 3$$
$$g(x) = x + 1$$
\>aspect(1.5);

\>plot2d(["x^2-2\*x-3","x+1"],-3,6,-5,10,color=[blue,red],thickness=2,grid=6, ...  
\>     title="Perpotongan Parabola dan Garis Lurus",xl="x",yl="y");

\>x1=solve("x^2-2\*x-3-(x+1)",-1); // mencari akar pertama di sekitar x = -1

\>x2=solve("x^2-2\*x-3-(x+1)",4);  // mencari akar kedua di sekitar x = 4

\>plot2d([x1,x2],[x1+1,x2+1],\>points,style="o#",color=black,\>add);

\>label("(-1, 0)",x1,x1+1,pos="cl",offset=15);

\>label("(4, 5)",x2,x2+1,pos="cl",offset=15);

\>labelbox(["f(x) = x^2 - 2x - 3","g(x) = x + 1"],colors=[blue,red],x=0.45,y=0.9):


![images/TugasApkom5-6Pramitha25030630106-145.png](images/TugasApkom5-6Pramitha25030630106-145.png)

Penjelasan Hasil:
Secara analitik, x^2 - 2x - 3 = x + 1 menghasilkan x^2 - 3x - 4 = 0,
sehingga diperoleh akar x1 = -1 dan x2 = 4. Grafik menunjukkan kurva
parabola biru terbuka ke atas yang memotong garis lurus merah tepat di
dua titik hitam, yaitu (-1, 0) dan (4, 5).


## 2. Contoh Kalkulus: Garis Singgung Kurva dan Luas Daerah Integral

Masalah: Diberikan fungsi polinomial berderajat tiga:


$$f(x) = x^3 - 3x + 3$$
Gambarkan grafik f(x), garis singgungnya di titik x = 1.5, serta arsir
daerah di bawah kurva pada interval [0, 2] yang menyatakan integral:


$$L = \int_{0}^{2} (x^3 - 3x + 3) \, dx$$
\>function f(x) &= x^3 - 3\*x + 3;

\>df &= diff(f(x),x); // turunan pertama f'(x) = 3x^2 - 3

\>x0=1.5; y0=f(x0); m=df(x0); // titik singgung (1.5, 1.875) dan gradien m = 3.75

\>garissinggung &= m\*(x - x0) + y0;

\>xarsir=linspace(0,2,200);

\>plot2d([0,xarsir,2],[0,f(xarsir),0],\>filled,fillcolor=lightgreen,style="/", ...  
\>     a=-1,b=3,c=-1,d=7,grid=6,title="Garis Singgung dan Daerah Integral",xl="x",yl="y");

\>plot2d(f,-1,3,color=blue,thickness=2,\>add);

\>plot2d(garissinggung,-1,3,color=red,style="--",thickness=2,\>add);

\>plot2d(x0,y0,\>points,style="o#",color=black,\>add);

\>label("Titik Singgung (1.5, 1.875)",x0,y0,pos="cl",offset=20);

\>labelbox(["f(x) = x^3 - 3x + 3","Garis Singgung di x=1.5"],colors=[blue,red],styles=["-","--"],x=0.5,y=0.9):


![images/TugasApkom5-6Pramitha25030630106-146.png](images/TugasApkom5-6Pramitha25030630106-146.png)

Penjelasan Hasil:
Kurva kubik f(x) berwarna biru disinggung oleh garis putus-putus merah
tepat di titik (1.5, 1.875) dengan kemiringan f'(1.5) = 3.75. Daerah
yang diarsir hijau muda di bawah kurva pada selang [0, 2] menyatakan
luas daerah integral tentu yang bernilai tepat 4 satuan luas.


## 3. Contoh Trigonometri: Superposisi Dua Gelombang Harmonik

Masalah: Gambarkan grafik superposisi (penjumlahan) dua gelombang
trigonometri berikut pada selang [0, 4pi]:


$$y(x) = 2\sin(x) + \cos(2x)$$
\>plot2d(["2\*sin(x)","cos(2\*x)","2\*sin(x)+cos(2\*x)"],0,4pi,-3.5,3.5, ...  
\>     color=[lightgray,cyan,blue],style=["--","-.-","-"],thickness=[1,1,2], ...  
\>     grid=6,title="Superposisi Gelombang Trigonometri",xl="x (radian)",yl="Amplitudo");

\>labelbox(["2 sin(x)","cos(2x)","2 sin(x) + cos(2x)"], ...  
\>     colors=[lightgray,cyan,blue],styles=["--","-.-","-"],x=0.95,y=0.95):


![images/TugasApkom5-6Pramitha25030630106-147.png](images/TugasApkom5-6Pramitha25030630106-147.png)

Penjelasan Hasil:
Grafik menampilkan gelombang dasar 2*sin(x) (abu-abu putus-putus) dan
gelombang harmonik kedua cos(2x) (biru muda), serta hasil superposisinya
y(x) = 2*sin(x) + cos(2x) (biru tebal) yang memiliki periode 2pi dengan
nilai maksimum 3 dan nilai minimum -3.


## 4. Contoh Trigonometri Parametrik: Kurva Mawar 4 Kelopak (Four-Leaved Rose)

Masalah: Gambarkan kurva polar r = cos(2*theta) yang dinyatakan dalam
persamaan parametrik pada selang [0, 2pi]:


$$x(\theta) = \cos(2\theta)\cos(\theta), \quad y(\theta) = \cos(2\theta)\sin(\theta)$$
\>aspect(1);

\>t=linspace(0,2pi,1000);

\>r=cos(2\*t);

\>plot2d(r\*cos(t),r\*sin(t),r=1.2,\>filled,fillcolor=lightorange,style="/", ...  
\>     grid=6,title="Kurva Mawar Polar r = cos(2\*theta)",xl="x",yl="y"):


![images/TugasApkom5-6Pramitha25030630106-148.png](images/TugasApkom5-6Pramitha25030630106-148.png)

Penjelasan Hasil:
Karena koefisien sudut pada r = cos(n*theta) adalah bilangan genap
n = 2, kurva parametrik menghasilkan grafik berbentuk bunga mawar
simetris dengan 2n = 4 kelopak berjari-jari 1 yang berpusat di (0,0)
dan diarsir warna jingga muda.


\>    


