# Kalkulus dengan Euler Math Toolbox (EMT)
Nama : Pramitha Bunga Angelina


NIM  : 25030630106


Kelas: Matematika F


Materi Kalkulus mencakup tujuh topik utama: 1. Fungsi (aljabar,
trigonometri, eksponensial, logaritma, komposisi fungsi): definisi,
kurva, dan sifat-sifatnya; 2. Limit Fungsi: definisi limit kiri, limit
kanan, limit di satu titik, limit tak hingga, dan visualisasi limit;
3. Turunan Fungsi: definisi limit turunan, visualisasi dan kurva
fungsi turunan, sifat-sifat, dan aplikasinya; 4. Integral Tak Tentu:
definisi antiderivatif, kurva antiderivatif, sifat-sifat, dan
rumus-rumus integral tak tentu; 5. Integral Tentu: definisi jumlah
Riemann, Teorema Dasar Kalkulus, visualisasi, sifat-sifat, dan
aplikasi (luas, volume benda putar, panjang kurva, kurvatur); 6.
Barisan dan Deret: definisi, visualisasi, deret berhingga, deret tak
hingga, limit barisan, kekonvergenan, dan deret Taylor; 7. Fungsi
Multivariabel: definisi, grafik permukaan 3D dan kontur, turunan
parsial, gradien, optimasi, dan integral lipat dua.


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
kalkulus, baik secara numerik (menghasilkan bilangan desimal) maupun
simbolik/analitik (menghasilkan bentuk eksak).


==============================================================================
* BAB 1: FUNGSI DAN GRAFIKNYA
==============================================================================


## 1.1 Uraian Materi (Teori)

Secara matematis, suatu fungsi f dari himpunan A (daerah asal/domain)
ke himpunan B (daerah kawan/kodomain) adalah aturan yang memasangkan
setiap elemen x di A dengan tepat satu elemen y = f(x) di B.
Jenis-jenis fungsi utama dalam kalkulus meliputi: - Fungsi Aljabar:
polinomial, rasional, dan fungsi akar. - Fungsi Trigonometri: sin(x),
cos(x), tan(x), beserta inversnya. - Fungsi Eksponensial dan
Logaritma: f(x) = a^x (dengan basis e adalah exp(x)) dan inversnya
log(x) (logaritma natural ln(x) pada EMT/Maxima). - Komposisi Fungsi:
(f o g)(x) = f(g(x)), yang terdefinisi jika daerah hasil g beririsan
dengan daerah asal f.


## 1.2 Cara Mendefinisikan Fungsi pada EMT

Terdapat beberapa cara mendefinisikan fungsi pada EMT: - nama_fungsi
:= rumus_fungsi (fungsi numerik) - nama_fungsi &amp;= rumus_fungsi (fungsi
simbolik Maxima, sekaligus dapat dievaluasi secara numerik) -
nama_fungsi &amp;&amp;= rumus_fungsi (fungsi simbolik murni) - Fungsi sebagai
program EMT (menggunakan blok function ... endfunction, tambahkan kata
kunci "map" agar mendukung input vektor).


Contoh 1.1: Fungsi Numerik dan Evaluasi Titik


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik gabungan aljabar, eksponensial, dan trigonometri

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Penjelasan: Pada x=0 diperoleh 2(0)+e^0 = 1. Pada x=1 diperoleh 2+e^sin(1) = 4.3198. Pada x=pi diperoleh 2*pi^2+1 = 20.7392.


Contoh 1.2: Daerah Asal (Domain) Fungsi Akar


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3), g(0)


    0
    0

Penjelasan: Pada x=3 dan x=0, nilai di dalam akar adalah 0 sehingga g(3)=0 dan g(0)=0. Jika kita menghitung g(1), akan muncul "Floating point error!" karena x^2-3x = -2 &lt; 0 (di luar domain bilangan riil).


Contoh 1.3: Komposisi Fungsi dan Evaluasi Vektor


\>f(g(5)), g(f(5)) // komposisi f(g(5)) dan g(f(5))


    2.20920171961
    0.950898070639

\>function h(x) := f(g(x)) // mendefinisikan fungsi komposisi h = f o g

\>h(5) // hasilnya identik dengan f(g(5))


    2.20920171961

\>f(0:10) // mengevaluasi f(x) pada vektor bilangan bulat 0 sampai 10


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // perintah fmap menerapkan fungsi f ke setiap elemen vektor secara otomatis


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

Contoh 1.4: Fungsi Sepenggal (Piecewise Function)
Misalkan didefinisikan fungsi:


$$f(x) = egin{cases} x^3, &amp; x &gt; 0 \ x^2, &amp; x \le 0 \end{cases}$$
Karena memuat percabangan, fungsi ini dibuat sebagai program EMT dengan kata kunci "map".


\>function map f(x) ...


    if x>0 then return x^3;
    else return x^2;
    endif;
    endfunction
</pre>
\>f(1), f(-2), f(-5:5)


    1
    4
    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasApkom9-10Pramitha25030630106-001.png](images/TugasApkom9-10Pramitha25030630106-001.png)

Penjelasan: Grafik memperlihatkan kurva parabola y=x^2 pada selang [-5,0] yang tersambung mulus di (0,0) dengan kurva kubik y=x^3 pada selang (0,5].


Contoh 1.5: Fungsi Simbolik dan Komposisi Simbolik


\>function f(x) &= 2\*E^x // fungsi eksponensial simbolik


    
                                        x
                                     2 E
    

\>function g(x) &= 3\*x+1 // fungsi linear simbolik


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)); $h(x) // komposisi simbolik (f o g)(x) = 2\*e^(3x+1)


## 1.3 Latihan Bab 1: Eksplorasi 5 Jenis Fungsi dari Buku Kalkulus

Soal 1 (Fungsi Rasional): Diberikan fungsi rasional


$$f_1(x) = rac{x^2 - 4}{x - 2}$$
\>function f1(x) := (x^2-4)/(x-2)

\>f1(0), f1(3), f1(-2:2:4)


    2
    5
    Floating point error!
    Try "trace errors" to inspect local variables after errors.
    f1:
        useglobal; return (x^2-4)/(x-2) 
    Error in:
    f1(0), f1(3), f1(-2:2:4) ...
                            ^

\>plot2d("f1(x)",-4,4):


![images/TugasApkom9-10Pramitha25030630106-002.png](images/TugasApkom9-10Pramitha25030630106-002.png)

Penjelasan: Secara aljabar f1(x) = x + 2 untuk x != 2, sehingga grafiknya berupa garis lurus dengan diskontinuitas titik (lubang) di x = 2.


Soal 2 (Fungsi Trigonometri): Diberikan fungsi teredam


$$f_2(x) = e^{-0.2x} \cos(2x)$$
\>function f2(x) := exp(-0.2\*x)\*cos(2\*x)

\>f2(0), f2(pi/2), f2(0:0.5:2)


    1
    -0.730402691049
    [1,  0.488886,  -0.340712,  -0.733404,  -0.43815]

\>plot2d("f2(x)",0,4\*pi):


![images/TugasApkom9-10Pramitha25030630106-003.png](images/TugasApkom9-10Pramitha25030630106-003.png)

Penjelasan: Grafik menunjukkan gelombang kosinus yang amplitudonya meluruh secara eksponensial seiring bertambahnya nilai x.


Soal 3 (Fungsi Eksponensial &amp; Hiperbolik): Diberikan fungsi katenari


$$f_3(x) = rac{e^x + e^{-x}}{2} = \cosh(x)$$
\>function f3(x) := (exp(x)+exp(-x))/2

\>f3(0), f3(1), f3(-2:2)


    1
    1.54308063482
    [3.7622,  1.54308,  1,  1.54308,  3.7622]

\>plot2d("f3(x)",-3,3):


![images/TugasApkom9-10Pramitha25030630106-004.png](images/TugasApkom9-10Pramitha25030630106-004.png)

Penjelasan: Kurva berbentuk simetris terhadap sumbu-y dengan titik minimum global di (0, 1).


Soal 4 (Fungsi Logaritma): Diberikan fungsi logaritma natural tergeser


$$f_4(x) = \ln(x^2 + 1)$$
\>function f4(x) := log(x^2+1)

\>f4(0), f4(1), f4(-3:3)


    0
    0.69314718056
    [2.30259,  1.60944,  0.693147,  0,  0.693147,  1.60944,  2.30259]

\>plot2d("f4(x)",-5,5):


![images/TugasApkom9-10Pramitha25030630106-005.png](images/TugasApkom9-10Pramitha25030630106-005.png)

Penjelasan: Karena x^2 + 1 &gt;= 1 untuk semua bilangan riil x, fungsi ini terdefinisi di seluruh bilangan riil dan bernilai non-negatif dengan minimum 0 di x = 0.


Soal 5 (Komposisi Fungsi Akar dan Trigonometri): Diberikan


$$f_5(x) = \sqrt{2 + \sin(x)}$$
\>function f5(x) := sqrt(2+sin(x))

\>f5(0), f5(pi/2), f5(0:pi/2:2\*pi)


    1.41421356237
    1.73205080757
    [1.41421,  1.73205,  1.41421,  1,  1.41421]

\>plot2d("f5(x)",-2\*pi,2\*pi):


![images/TugasApkom9-10Pramitha25030630106-006.png](images/TugasApkom9-10Pramitha25030630106-006.png)

Penjelasan: Karena -1 &lt;= sin(x) &lt;= 1, nilai di dalam akar selalu berada pada selang [1, 3], sehingga kurva periodik dan kontinu di mana-mana.


==============================================================================
* BAB 2: LIMIT FUNGSI
==============================================================================


## 2.1 Uraian Materi (Teori)

Limit fungsi f(x) untuk x mendekati c sama dengan L, ditulis:


$$\lim_{x 	o c} f(x) = L$$
berarti bahwa nilai f(x) dapat dibuat sedekat mungkin ke L dengan mengambil x cukup dekat ke c (tetapi x != c).
Limit dua arah ada jika dan hanya jika limit kiri dan limit kanan ada serta bernilai sama:


$$\lim_{x 	o c^-} f(x) = \lim_{x 	o c^+} f(x) = L$$
Pada EMT, perintah Maxima limit(ekspresi, variabel, titik, [arah]) menghitung limit secara eksak. Opsi arah menggunakan "plus" (limit kanan) atau "minus" (limit kiri), dan titik tak hingga ditulis "inf" atau "minf".


## 2.2 Contoh Perhitungan dan Visualisasi Limit pada EMT

Contoh 2.1: Limit Fungsi Rasional (Bentuk Tak Tentu 0/0)


\>$showev('limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3))


    

\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasApkom9-10Pramitha25030630106-007.png](images/TugasApkom9-10Pramitha25030630106-007.png)

Penjelasan: Substitusi langsung x=3 menghasilkan 0/0. Setelah pemfaktoran (x-3)^2, diperoleh nilai limit -4/5. Lingkaran kosong pada grafik di (3, -0.8) menunjukkan diskontinuitas yang dapat dihapus.


Contoh 2.2: Limit Fungsi Trigonometri


\>$showev('limit(2\*x\*sin(x)/(1-cos(x)),x,0))


    

\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):

\>$showev('limit(cot(7\*h)/cot(5\*h),h,0))


    

\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


Penjelasan: Kedua fungsi tidak terdefinisi di 0, namun memiliki limit hingga masing-masing 4 dan 5/7 yang dikonfirmasi oleh titik berlubang pada kurva.


Contoh 2.3: Limit Bentuk Akar dan Limit di Tak Hingga


\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


    

\>plot2d("((x/8)^(1/3)-1)/(x-8)",0,16); plot2d(8,1/24,\>points,style="ow",\>add):

\>$showev('limit(1/(2\*x-1),x,0))

\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))

\>plot2d("(x^2-3\*x-10)/(x-5)",0,8); plot2d(5,7,\>points,style="ow",\>add):

\>$showev('limit(sqrt(x^2+x)-x,x,inf))


Penjelasan: Dengan mengalikan sekawan sqrt(x^2+x)+x, bentuk tak tentu inf - inf berubah menjadi x / (sqrt(x^2+x)+x) yang menuju 1/2 saat x -&gt; inf.


Contoh 2.4: Limit Sepihak (Kiri dan Kanan) serta Limit Khusus


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))

\>$showev('limit(abs(x-1)/(x-1),x,1,plus))

\>plot2d("abs(x-1)/(x-1)",-1,3):


Penjelasan: Limit kiri di x=1 adalah -1 sedangkan limit kanan adalah +1. Karena berbeda, limit dua arah di x=1 tidak ada (terjadi lompatan/jump discontinuity).


\>$showev('limit(sin(x)/x,x,0))

\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):

\>$showev('limit(sin(x^3)/x,x,0))

\>plot2d("sin(x^3)/x",-2,2); plot2d(0,0,\>points,style="ow",\>add):


Contoh 2.5: Limit Bilangan Euler (e) dan Osilasi


\>$showev('limit((1+1/x)^x,x,inf))

\>plot2d("(1+1/x)^x",0,1000):

\>$showev('limit((1+k/x)^x,x,inf))

\>$showev('limit((1+x)^(1/x),x,0))

\>plot2d("(1+x)^(1/x)",-0.5,2); plot2d(0,exp(1),\>points,style="ow",\>add):

\>$showev('limit((x/(x+k))^x,x,inf))

\>$showev('limit((E^x-E^2)/(x-2),x,2))

\>$showev('limit(sin(1/x),x,0)) // menghasilkan "ind" karena berosilasi tak hingga kali antara -1 dan 1

\>$showev('limit(sin(1/x),x,inf)) // menuju sin(0) = 0

\>plot2d("sin(1/x)",-5,5):


## 2.3 Latihan Bab 2: Perhitungan Limit 5 Jenis Fungsi Berbeda

1. Fungsi Polinomial Rasional:


$$\lim_{x 	o 2} rac{x^3 - 8}{x^2 - 4}$$
\>$showev('limit((x^3-8)/(x^2-4),x,2))

\>plot2d("(x^3-8)/(x^2-4)",0,4); plot2d(2,3,\>points,style="ow",\>add):


Penjelasan: Pemfaktoran menghasilkan (x^2+2x+4)/(x+2), sehingga pada x=2 nilainya 12/4 = 3.


2. Fungsi Trigonometri:


$$\lim_{x 	o 0} rac{	an(3x)}{\sin(5x)}$$
\>$showev('limit(tan(3\*x)/sin(5\*x),x,0))

\>plot2d("tan(3\*x)/sin(5\*x)",-0.4,0.4); plot2d(0,3/5,\>points,style="ow",\>add):


Penjelasan: Menggunakan limit dasar trigonometri, diperoleh koefisien 3/5 = 0.6.


3. Fungsi Eksponensial:


$$\lim_{x 	o 0} rac{e^{4x} - 1}{x}$$
\>$showev('limit((E^(4\*x)-1)/x,x,0))

\>plot2d("(exp(4\*x)-1)/x",-1,1); plot2d(0,4,\>points,style="ow",\>add):


Penjelasan: Limit mendekati turunan e^(4x) di x=0, yakni 4*e^0 = 4.


4. Fungsi Logaritma:


$$\lim_{x 	o 0^+} x \ln(x)$$
\>$showev('limit(x\*log(x),x,0,plus))

\>plot2d("x\*log(x)",0.001,2):


Penjelasan: Dengan Aturan L'Hopital (menulis ulang sebagai ln(x)/(1/x)), diperoleh limit kanan bernilai 0.


5. Fungsi Rasional di Tak Hingga:


$$\lim_{x 	o \infty} rac{4x^3 - 2x + 1}{2x^3 + 5x^2 - 7}$$
\>$showev('limit((4\*x^3-2\*x+1)/(2\*x^3+5\*x^2-7),x,inf))

\>plot2d("(4\*x^3-2\*x+1)/(2\*x^3+5\*x^2-7)",1,50):


Penjelasan: Karena derajat pembilang dan penyebut sama-sama 3, limit di tak hingga sama dengan rasio koefisien pangkat tertinggi, yaitu 4/2 = 2 (asimtot datar y = 2).


==============================================================================
* BAB 3: TURUNAN FUNGSI
==============================================================================


## 3.1 Uraian Materi (Teori)

Turunan pertama fungsi f di titik x didefinisikan sebagai limit hasil bagi beda:


$$f'(x) = \lim_{h 	o 0} rac{f(x+h) - f(x)}{h}$$
Secara geometris, f'(x) menyatakan kemiringan (gradien) garis singgung kurva y = f(x) di titik (x, f(x)), sedangkan secara fisis menyatakan laju perubahan sesaat.
Pada EMT, turunan dapat dihitung melalui:
- Definisi limit secara simbolik menggunakan Maxima: limit((f(x+h)-f(x))/h, h, 0)
- Turunan simbolik langsung: diff(f(x), x)
- Turunan numerik: diff(f, x0) menggunakan metode beda pusat standar, dan diffc(f, x0) menggunakan metode beda pusat kompleks/presisi tinggi (menghindari galat pengurangan).


## 3.2 Menentukan Turunan Menggunakan Definisi Limit dan Pembuktiannya

Contoh 3.1: Turunan Fungsi Pangkat f(x) = x^n


\>$showev('limit(((x+h)^n-x^n)/h,h,0))


Pembuktian Analitik: Berdasarkan Teorema Binomial, (x+h)^n = x^n + n*x^(n-1)*h + C(n,2)*x^(n-2)*h^2 + ... + h^n. Jika dikurangi x^n lalu dibagi h, diperoleh n*x^(n-1) + h*(suku sisa). Saat h -&gt; 0, seluruh suku yang mengandung h bernilai 0, sehingga tersisa n*x^(n-1).


Contoh 3.2: Turunan Fungsi Sinus f(x) = sin(x)


\>$showev('limit((sin(x+h)-sin(x))/h,h,0))


Pembuktian Analitik: Menggunakan identitas jumlah sudut sin(x+h) = sin(x)cos(h) + cos(x)sin(h), bentuk limit menjadi sin(x)*((cos(h)-1)/h) + cos(x)*(sin(h)/h). Karena lim_{h-&gt;0} (cos(h)-1)/h = 0 dan lim_{h-&gt;0} sin(h)/h = 1, maka hasilnya adalah sin(x)(0) + cos(x)(1) = cos(x).


Contoh 3.3: Turunan Fungsi Logaritma Natural f(x) = log(x)


\>$showev('limit((log(x+h)-log(x))/h,h,0))


Pembuktian Analitik: Dengan sifat logaritma, (log(x+h)-log(x))/h = (1/h)*log(1 + h/x) = log((1 + h/x)^(1/h)). Substitusi u = h/x (saat h-&gt;0 maka u-&gt;0), ekspresi menjadi (1/x)*log((1+u)^(1/u)). Karena lim_{u-&gt;0} (1+u)^(1/u) = e dan log(e) = 1, maka hasilnya adalah 1/x.


Contoh 3.4: Turunan Fungsi Rasional, Eksponensial, dan Fungsi Pangkat Variabel


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x adalah -1/x^2


Untuk f(x) = e^x, kita faktorkan e^x keluar dari limit agar Maxima dapat menyelesaikannya tanpa menanyakan apakah x bilangan bulat:


\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan e^x adalah e^x


Untuk f(x) = x^x, diperlukan asumsi x &gt; 0 agar fungsi terdefinisi secara riil:


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0))

\>&forget(x\>0) // hapus asumsi setelah selesai


    
                                   [x &gt; 0]
    

Contoh 3.5: Turunan Fungsi Invers Trigonometri, Tangen, dan Hiperbolik


\>$showev('limit((asin(x+h)-asin(x))/h,h,0))

\>$showev('limit((tan(x+h)-tan(x))/h,h,0))

\>function f(x) &= sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)

\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-008.png](images/TugasApkom9-10Pramitha25030630106-008.png)

Penjelasan: Kurva biru adalah f(x) = sinh(x) dan kurva merah adalah turunannya df(x) = cosh(x). Terlihat bahwa kemiringan kurva sinh(x) selalu positif dan minimum di x=0 (bernilai cosh(0) = 1).


## 3.3 Perbandingan diff, diffc, dan Aplikasi Titik Ekstrem

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

\>$showev('diff(f(x),x))

\>$float(% with x=3)


Penjelasan: Perbedaan diff dan diffc terletak pada metode aproksimasi numeriknya. Fungsi diff(f, x) menggunakan beda hingga standar yang rentan terhadap galat pembulatan/pemotongan ketika fungsi berosilasi sangat cepat (seperti sin(3x^5+7)^2 di x=3), menghasilkan 1198.3295. Sebaliknya, diffc(f, x) menggunakan metode turunan langkah-kompleks (complex-step derivative) yang bebas dari galat pengurangan numerik, sehingga menghasilkan 1198.72863721 yang tepat sama dengan nilai analitik eksak.


Contoh 3.6: Mencari Titik Puncak / Ekstrem Lokal


\>function f(x) &= 5\*cos(2\*x)-2\*x\*sin(2\*x)


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &= diff(f(x),x); $df(x)

\>xp=solve("df(x)",1,2,0) // mencari pembuat nol f'(x)=0 pada interval [1,2]


    1.35822987384

\>df(xp), f(xp) // verifikasi f'(xp)=0 dan nilai minimum lokal f(xp)


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-009.png](images/TugasApkom9-10Pramitha25030630106-009.png)

Penjelasan: Pada grafik, setiap kali kurva turunan f'(x) (merah) memotong sumbu-x (bernilai 0), kurva fungsi asli f(x) (biru) tepat mencapai titik puncak (maksimum lokal) atau lembah (minimum lokal), misalnya titik minimum lokal di x = 1.3582 dengan nilai f(xp) = -5.6753.


## 3.4 Latihan Bab 3: Turunan 5 Jenis Fungsi via Definisi Limit & Grafiknya

1. Fungsi Polinomial Kubik: f(x) = x^3 - 3x


\>function f(x) &= x^3-3\*x


    
                                    3
                                   x  - 3 x
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)

\>plot2d(["f(x)","df(x)"],-2.5,2.5,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-010.png](images/TugasApkom9-10Pramitha25030630106-010.png)

Penjelasan: Turunannya adalah 3x^2 - 3, yang bernilai 0 di x = -1 (maksimum lokal) dan x = 1 (minimum lokal).


2. Fungsi Kosinus: f(x) = cos(2x)


\>function f(x) &= cos(2\*x)


    
                                   cos(2 x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)

\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-011.png](images/TugasApkom9-10Pramitha25030630106-011.png)

Penjelasan: Menggunakan limit diperoleh turunan -2*sin(2x), sesuai aturan rantai.


3. Fungsi Akar Kuadrat: f(x) = sqrt(x) (dengan x &gt; 0)


\>function f(x) &= sqrt(x)


    
                                   sqrt(x)
    

\>&assume(x\>0); function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)

\>&forget(x\>0)


    
                                   [x &gt; 0]
    

\>plot2d(["f(x)","df(x)"],0.1,5,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-012.png](images/TugasApkom9-10Pramitha25030630106-012.png)

Penjelasan: Turunannya adalah 1/(2*sqrt(x)). Semakin besar x, gradien kurva semakin landai mendekati 0.


4. Fungsi Eksponensial Umum: f(x) = e^(-x^2) (Kurva Gaussian)


\>function f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)

\>plot2d(["f(x)","df(x)"],-3,3,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-013.png](images/TugasApkom9-10Pramitha25030630106-013.png)

Penjelasan: Turunannya adalah -2*x*e^(-x^2). Titik puncak kurva lonceng terjadi di x = 0 di mana f'(0) = 0.


5. Fungsi Invers Tangen: f(x) = atan(x)


\>function f(x) &= atan(x)


    
                                   atan(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)

\>plot2d(["f(x)","df(x)"],-4,4,color=[blue,red]):


![images/TugasApkom9-10Pramitha25030630106-014.png](images/TugasApkom9-10Pramitha25030630106-014.png)

Penjelasan: Turunannya adalah 1/(x^2 + 1), yang selalu bernilai positif dan mencapai nilai maksimum 1 di x = 0.


==============================================================================
* BAB 4: INTEGRAL TAK TENTU
==============================================================================


## 4.1 Uraian Materi (Teori)

Fungsi F(x) disebut antiderivatif (antiturunan) dari f(x) pada selang I jika F'(x) = f(x) untuk setiap x di I.
Himpunan semua antiderivatif dari f(x) disebut integral tak tentu, ditulis:


$$\int f(x)\,dx = F(x) + C$$
dengan C adalah konstanta integrasi sembarang.
Sifat kelinearan integral tak tentu:


$$\int [a\,f(x) + b\,g(x)]\,dx = a\int f(x)\,dx + b\int g(x)\,dx$$
Pada EMT, Maxima otomatis menghilangkan konstanta + C saat menampilkan hasil perintah integrate(f(x), x).


## 4.2 Contoh Rumus Dasar dan Visualisasi Kurva Antiderivatif

\>$showev('integrate(x^n,x)) // aturan pangkat integral (n != -1)


    Answering "Is n equal to -1?" with "no"

\>$showev('integrate(1/(1+x),x)) // integral fungsi rasional menghasilkan logaritma

\>$showev('integrate(1/(1+x^2),x)) // menghasilkan arctan(x)

\>$showev('integrate(1/sqrt(1-x^2),x)) // menghasilkan arcsin(x)

\>$showev('integrate(x^2\*sqrt(2\*x+1),x)) // integral substitusi aljabar


Visualisasi Keluarga Kurva Antiderivatif (dengan berbagai nilai konstanta C):
Misalkan f(x) = 3x^2 - 2, maka antiderivatifnya adalah F(x) = x^3 - 2x + C.


\>function f(x) &= 3\*x^2-2


    
                                      2
                                   3 x  - 2
    

\>function F(x) &= integrate(f(x),x); $F(x)

\>plot2d(["F(x)-2","F(x)","F(x)+2","F(x)+4"],-2,2,color=1:4):


![images/TugasApkom9-10Pramitha25030630106-015.png](images/TugasApkom9-10Pramitha25030630106-015.png)

Penjelasan: Keempat kurva merupakan pergeseran vertikal satu sama lain sebesar konstanta C, dan memiliki kemiringan garis singgung yang identik pada absis x yang sama.


## 4.3 Latihan Bab 4: Integral Tak Tentu 5 Jenis Fungsi Berbeda

1. Fungsi Polinomial:


$$\int (4x^3 - 6x^2 + 2x - 5)\,dx$$
\>$showev('integrate(4\*x^3-6\*x^2+2\*x-5,x))


Penjelasan: Menghasilkan x^4 - 2x^3 + x^2 - 5x (+ C).


2. Fungsi Trigonometri (Integral Parsial):


$$\int x \cos(x)\,dx$$
\>$showev('integrate(x\*cos(x),x))


Penjelasan: Menggunakan integrasi parsial dengan u = x dan dv = cos(x)dx, diperoleh x*sin(x) + cos(x) (+ C).


3. Fungsi Eksponensial:


$$\int x e^{2x}\,dx$$
\>$showev('integrate(x\*E^(2\*x),x))


Penjelasan: Hasil integrasi parsial adalah ((2x - 1)*e^(2x))/4 (+ C).


4. Fungsi Logaritma:


$$\int \ln(x)\,dx$$
\>$showev('integrate(log(x),x))


Penjelasan: Dengan integrasi parsial (u = ln(x), dv = dx), diperoleh x*ln(x) - x (+ C).


5. Fungsi Pecahan Parsial Rasional:


$$\int rac{1}{x^2 - 1}\,dx$$
\>$showev('integrate(1/(x^2-1),x))


Penjelasan: Dekomposisi pecahan parsial menghasilkan (log(x - 1) - log(x + 1))/2 (+ C).


==============================================================================
* BAB 5: INTEGRAL TENTU DAN APLIKASINYA
==============================================================================


## 5.1 Uraian Materi (Teori)

Integral tentu fungsi f pada selang [a, b] didefinisikan sebagai limit jumlah Riemann:


$$\int_a^b f(x)\,dx = \lim_{n 	o \infty} \sum_{i=1}^n f(x_i^*)\Delta x$$
Berdasarkan Teorema Dasar Kalkulus II, jika f kontinu pada [a, b] dan F adalah antiderivatif dari f, maka:


$$\int_a^b f(x)\,dx = F(b) - F(a)$$
Untuk fungsi yang tidak memiliki antiderivatif elementer (non-elementer), EMT menyediakan metode kuadratur numerik seperti integrate("f(x)", a, b) dan romberg("f(x)", a, b).


## 5.2 Perhitungan Eksak, Aproksimasi Jumlah Riemann, dan Fungsi Non-Elementer

\>$showev('integrate(sin(x),x,0,pi))

\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2)), $ratsimp(%)

\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2)), $factor(%)

\>$showev('integrate(x\*exp(-x),x,0,1))


Contoh 5.1: Integral Non-Elementer (Fungsi Gaussian e^(-x^2))


\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x)) // melibatkan fungsi galat erf(x)

\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasApkom9-10Pramitha25030630106-016.png](images/TugasApkom9-10Pramitha25030630106-016.png)

\>0.1\*sum(f(x+0.1)) // hampiran jumlah Riemann kanan dengan lebar subinterval 0.1


    0.836219610253

\>integrate("f(x)",0,pi) // nilai kuadratur numerik EMT yang jauh lebih akurat


    0.886219059173

\>$showev('integrate(f(x),x,0,inf)) // integral tak wajar pada [0, inf) bernilai eksak sqrt(pi)/2


Penjelasan: Grafik batang hijau memperlihatkan hampiran jumlah Riemann kanan untuk integral Gaussian pada [0, pi]. Dengan lebar subinterval 0.1 diperoleh 0.83622, sedangkan nilai kuadratur presisi tinggi adalah 0.886207.


Contoh 5.2: Integral Non-Elementer Lainnya (x^x dan sin(3x^5+7)^2)


\>function map f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1)) // Maxima tidak dapat menyatakannya dalam fungsi elementer

\>x=0:0.01:1-0.01; 0.01\*sum(f(x+0.01)) // hampiran jumlah Riemann dengan dx = 0.01


    0.783493587903

\>integrate("x^x",0,1) // hasil kuadratur numerik EMT


    0.783430510712

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1) // perhitungan numerik langsung pada EMT


    0.542581176074

## 5.3 Aplikasi Integral Tentu: Luas Daerah di Antara Dua Kurva

Luas daerah yang dibatasi oleh kurva atas y = f(x) dan kurva bawah y = g(x) pada [a, b] adalah:


$$L = \int_a^b [f(x) - g(x)]\,dx$$
\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);

\>b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x);

\>plot2d(x|xi,x^3-x-xi^2,\>filled,style="|",fillcolor=1,\>add):


    Need two matrices of equal size and a flag for polygon!Try "trace errors" to inspect local variables after errors.
    plot2d:
        h1=holding(1); polygon(xx,yy,outline); holding(h1);

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1)


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah numerik


    0.0758191713542

\>sol\_x &= solve((-x^2)-(x^3-x),x); $sol\_x // titik potong eksak


    Variable sol not found!
    Error in:
    sol_x &amp;= solve((-x^2)-(x^3-x),x); $sol_x // titik potong eksak ...
          ^

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)), $float(%)


Penjelasan: Kedua kurva berpotongan di x = 0 dan x = (sqrt(5)-1)/2 (rasio emas konjugat ~ 0.618034). Luas daerah yang diarsir adalah (13 - sqrt(5))/24 atau sekitar 0.075819 satuan luas.


## 5.4 Aplikasi Integral Tentu: Volume Benda Putar

Volume benda putar yang dibentuk dengan memutar daerah di bawah kurva y = f(x) dari x = a sampai x = b mengelilingi sumbu-x (metode cakram) adalah:


$$V = \pi \int_a^b [f(x)]^2\,dx$$
Contoh 5.3: Kurva y = sqrt(x) diputar mengelilingi sumbu-x pada [0, 4] (membentuk paraboloida)


\>function f(x) &= sqrt(x)


    
                                   sqrt(x)
    

\>$showev('integrate(pi\*f(x)^2,x,0,4)) // volume eksak = 8\*pi

\>$float(%)

\>plot2d("sqrt(x)",0,4,ymin=-2.5,ymax=2.5); plot2d("-sqrt(x)",0,4,\>add,color=blue):


    Argument ymin not in parameter list of function plot2d.
    
    Parameters:
    xv, yv, btest, a, b, c, d, xmin, xmax, r, n, logplot, grid,  ..
    frame, framecolor, square, color, thickness, style, auto,  ..
    add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..
    distribution, even, steps, own, adaptive, hue, level, contour,  ..
    nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor,  ..
    contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..
    cgrid, vertical, smaller, dl, niveau, levels
    
    Error in:
    plot2d("sqrt(x)",0,4,ymin=-2.5,ymax=2.5); plot2d("-sqrt(x)",0, ...
                                            ^

Penjelasan: Grafik memperlihatkan penampang melintang paraboloida hasil perputaran y = sqrt(x) terhadap sumbu-x. Volume eksaknya adalah 8*pi ~ 25.1327 satuan volume.


## 5.5 Aplikasi Integral Tentu: Panjang Busur Kurva (Kartesius, Parametrik, Kutub)

Rumus panjang kurva:
- Kartesius y = f(x): S = int_a^b sqrt(1 + (f'(x))^2) dx
- Parametrik (x(t), y(t)): S = int_{t0}^{t1} sqrt(x'(t)^2 + y'(t)^2) dt
- Koordinat Kutub r = r(theta): S = int_{theta0}^{theta1} sqrt(r(theta)^2 + r'(theta)^2) d(theta)


Contoh 5.4: Kurva Kutub r(t) = 1 + sin(3t)/2 pada [0, 2*pi]


\>t=linspace(0,2\*pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t);

\>plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasApkom9-10Pramitha25030630106-017.png](images/TugasApkom9-10Pramitha25030630106-017.png)

\>function r(t) &= 1+sin(3\*t)/2;

\>function fx(t) &= r(t)\*cos(t); function fy(t) &= r(t)\*sin(t);

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $ds(t)

\>integrate("ds(x)",0,2\*pi) // keliling kurva secara numerik = 9.0749


    9.0749467823

Contoh 5.5: Spiral Logaritmik, Parabola, Folium Descartes, Spiral Archimedes, dan Sikloid


\>function fx(t) &= exp(a\*t)\*cos(t); function fy(t) &= exp(a\*t)\*sin(t);

\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $df(t)

\>S &= integrate(df(t),t,0,2\*%pi); $S

\>$S(a=0.1) // panjang spiral logaritmik untuk a=0.1 adalah 8.7882


Panjang busur parabola y = x^2 pada [-1, 1]:


\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1)), $float(%)


Fungsi umum panjangkurva pada EMT:


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // memverifikasi panjang parabola = 2.957886


    2.95788571509

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi) // panjang Spiral Archimedes = 21.256294


    21.2562941482

Panjang Sikloid satu putaran penuh (r = 1, 0 &lt;= t &lt;= 2*pi):


\>ex &= x-sin(x); ey &= 1-cos(x);

\>ds &= trigsimp(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds

\>$showev('integrate(ds,x,0,2\*pi)) // panjang lintasan sikloid = 8 (lebih besar dari keliling lingkaran 2\*pi)


## 5.6 Aplikasi Integral & Turunan: Kurvatur (Kelengkungan) Kurva

Kurvatur kappa mengukur seberapa cepat kurva berbelok di suatu titik, dan merupakan kebalikan dari radius lingkaran oskulasi R (kappa = 1/R).
- Parametrik: kappa(t) = |x'y'' - x''y'| / (x'^2 + y'^2)^(3/2)
- Kartesius y = f(x): kappa(x) = |y''| / (1 + y'^2)^(3/2)
- Implisit F(x,y) = 0: kappa = |Fy^2*Fxx - 2*Fx*Fy*Fxy + Fx^2*Fyy| / (Fx^2 + Fy^2)^(3/2)


Contoh 5.6: Kurvatur Parabola y = x^2 + x + 1 dan Lingkaran Oskulasi di Titik Puncak (-1/2, 3/4)


\>function f(x) &= x^2+x+1;

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $k(x)

\>plot2d(["f(x)","k(x)"],-2,1,color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add);

\>plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2\*pi,\>add,color=blue):


![images/TugasApkom9-10Pramitha25030630106-018.png](images/TugasApkom9-10Pramitha25030630106-018.png)

Penjelasan: Di titik puncak parabola (-1/2, 3/4), kurvatur mencapai nilai maksimum kappa(-1/2) = 2 sehingga jari-jari lingkaran oskulasi adalah R = 1/2 dan pusatnya berada di (-1/2, 3/4 + 1/2) = (-1/2, 5/4).


==============================================================================
* BAB 6: BARISAN DAN DERET
==============================================================================


## 6.1 Uraian Materi (Teori)

* 
Barisan tak hingga {a_n} adalah fungsi yang daerah asalnya himpunan bilangan asli. Barisan dikatakan konvergen ke L jika lim_{n-&gt;inf} a_n = L.

* 
Deret tak hingga sum_{k=1}^inf a_k adalah jumlah suku-suku barisan. Deret konvergen ke S jika barisan jumlah parsial S_n = sum_{k=1}^n a_k konvergen ke S.

* 
Deret Geometri sum_{k=0}^inf a*r^k konvergen ke a/(1-r) jika dan hanya jika |r| &lt; 1.

* 
Deret Taylor fungsi f di sekitar x = a:
*   f(x) = \sum_{k=0}^{\infty} rac{f^{(k)}(a)}{k!}(x - a)^k


## 6.2 Barisan, Iterasi, dan Rekursi pada EMT

\>1:10 // barisan bilangan bulat 1 sampai 10


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30 // barisan aritmetika dengan beda 2


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

\>q=1.05; iterate("x\*q",1000,n=10)' // pertumbuhan majemuk 5% selama 10 periode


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

Simulasi Saldo Tabungan (bunga 0.5%/bulan, pajak 20%, biaya admin 10 ribu/bulan):


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005,a=10] // titik impas saldo = 2500 (ribu)

\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},2500,n=6) // saldo tetap konstan 2500


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Barisan Fibonacci dan Konvergensi ke Rasio Emas:


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasApkom9-10Pramitha25030630106-019.png](images/TugasApkom9-10Pramitha25030630106-019.png)

## 6.3 Kekonvergenan Iterasi Titik Tetap dan Spiral Theodorus

\>iterate("cos(x)",1) // konvergen ke titik tetap cos(x) = x di 0.739085


    0.739085133216

\>function f(x) := (x+2/x)/2 // metode Babilonia / Newton untuk sqrt(2)

\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

\>steffenson("sqrt(x)",2,10) // percepatan konvergensi Steffensen menuju 1


    [1.04888,  1.00028,  1,  1]

Visualisasi Spiral Theodorus (konstruksi segitiga siku-siku rekursif):


\>function g(n) := 1+I/sqrt(n)

\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5);

\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasApkom9-10Pramitha25030630106-020.png](images/TugasApkom9-10Pramitha25030630106-020.png)

## 6.4 Deret Berhingga, Deret Tak Hingga, dan Deret Taylor

\>$'sum(k,k,1,n)=factor(ev(sum(k,k,1,n),simpsum=true)) // jumlah n bilangan asli pertama

\>$'sum(1/x^2,x,1,inf)=ev(sum(1/x^2,x,1,inf),simpsum=true) // deret Basel = pi^2 / 6

\>&assume(abs(x)<1); $'sum(a\*x^k,k,0,inf)=ev(sum(a\*x^k,k,0,inf),simpsum=true); &forget(abs(x)<1)


    
                                [mabs(x) &lt; 1]
    

\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)

\>$d(10)=ev(d(10),simpsum=true), $d(100)=ev(d(100),simpsum=true) // deret teleskopik menuju 1


Deret Taylor dan Visualisasi Hampiran Polinomial:


\>$'e^x=taylor(exp(x),x,0,10)

\>$'log(x)=taylor(log(x),x,1,10)

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret

\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/TugasApkom9-10Pramitha25030630106-021.png](images/TugasApkom9-10Pramitha25030630106-021.png)

Penjelasan: Semakin tinggi derajat polinomial Taylor (orde 1, 2, hingga 3), kurva hampiran semakin berimpit dengan fungsi eksponensial asli e^x (kurva hitam).


==============================================================================
* BAB 7: FUNGSI MULTIVARIABEL
==============================================================================


## 7.1 Uraian Materi (Teori)

Fungsi dua variabel z = f(x, y) memetakan setiap pasangan terurut (x, y) pada daerah asal D di R^2 ke tepat satu bilangan riil z.
- Grafik fungsi dua variabel berupa permukaan di ruang R^3, sedangkan kurva ketinggian f(x, y) = c membentuk peta kontur di bidang R^2.
- Turunan Parsial: fx(x,y) = d/dx f(x,y) (dengan y dianggap konstan) dan fy(x,y) = d/dy f(x,y) (dengan x dianggap konstan).
- Vektor Gradien: grad(f) = &lt;fx, fy&gt;, menunjukkan arah kenaikan tercepat fungsi. Titik kritis terjadi ketika grad(f) = &lt;0, 0&gt;.
- Integral Lipat Dua: int_c^d int_a^b f(x, y) dx dy menyatakan volume bersih di bawah permukaan z = f(x, y) di atas persegi panjang R = [a, b] x [c, d].


## 7.2 Definisi dan Visualisasi Grafik 3D serta Peta Kontur

Contoh 7.1: Paraboloida Elips f(x, y) = x^2 + y^2


\>function f(x,y) &= x^2+y^2


    
                                    2    2
                                   y  + x
    

\>f(2,3) // evaluasi titik pada (2,3) menghasilkan 4 + 9 = 13


    13

\>plot3d("x^2+y^2",xmin=-2,xmax=2,ymin=-2,ymax=2): // grafik permukaan 3D


![images/TugasApkom9-10Pramitha25030630106-022.png](images/TugasApkom9-10Pramitha25030630106-022.png)

\>fcontour("x^2+y^2",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1): // peta kontur lingkaran konsentris


![images/TugasApkom9-10Pramitha25030630106-023.png](images/TugasApkom9-10Pramitha25030630106-023.png)

Contoh 7.2: Fungsi Pelana (Saddle Surface) f(x, y) = x^2 - y^2


\>plot3d("x^2-y^2",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasApkom9-10Pramitha25030630106-024.png](images/TugasApkom9-10Pramitha25030630106-024.png)

\>fcontour("x^2-y^2",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1):


![images/TugasApkom9-10Pramitha25030630106-025.png](images/TugasApkom9-10Pramitha25030630106-025.png)

Penjelasan: Grafik 3D memperlihatkan bentuk pelana kuda dengan titik pelana (saddle point) di (0,0), sementara peta konturnya berupa keluarga hiperbola.


## 7.3 Turunan Parsial dan Titik Kritis Fungsi Dua Variabel

Soal: Tentukan turunan parsial orde pertama, orde kedua, dan titik kritis dari fungsi:


$$f(x,y) = x^3 + y^3 - 3xy$$
\>function f(x,y) &= x^3+y^3-3\*x\*y; $f(x,y)

\>fx &= diff(f(x,y),x); $'fx=fx // turunan parsial terhadap x

\>fy &= diff(f(x,y),y); $'fy=fy // turunan parsial terhadap y

\>fxx &= diff(f(x,y),x,2); $'fxx=fxx // turunan parsial kedua terhadap x

\>fyy &= diff(f(x,y),y,2); $'fyy=fyy // turunan parsial kedua terhadap y

\>fxy &= diff(diff(f(x,y),x),y); $'fxy=fxy // turunan parsial campuran

\>tk &= solve([fx=0,fy=0],[x,y]); $tk // mencari titik kritis


Penjelasan: Diperoleh dua titik kritis riil, yaitu (0, 0) dan (1, 1). Pada (1, 1), determinan Hessian D = fxx*fyy - fxy^2 = (6)(6) - (-3)^2 = 27 &gt; 0 dan fxx = 6 &gt; 0, sehingga (1, 1) merupakan titik minimum lokal dengan nilai f(1, 1) = -1. Pada (0, 0), D = -9 &lt; 0 sehingga merupakan titik pelana.


## 7.4 Integral Lipat Dua dan Aplikasi Volume

Soal: Hitung volume benda pejal di bawah permukaan z = 4 - x^2 - y^2 di atas daerah persegi panjang R = [0, 1] x [0, 1]:


$$V = \int_0^1 \int_0^1 (4 - x^2 - y^2)\,dx\,dy$$
\>$showev('integrate('integrate(4-x^2-y^2,x,0,1),y,0,1))

\>$float(%)

\>plot3d("4-x^2-y^2",xmin=0,xmax=1,ymin=0,ymax=1):


![images/TugasApkom9-10Pramitha25030630106-026.png](images/TugasApkom9-10Pramitha25030630106-026.png)

Penjelasan: Integrasi dalam terhadap x menghasilkan (11/3 - y^2), kemudian integrasi luar terhadap y pada [0, 1] menghasilkan volume eksak 10/3 ~ 3.3333 satuan volume.


