# LAPORAN PRAKTIKUM DAN EKSPLORASI EULER MATH TOOLBOX (EMT)
Latihan, dan Eksplorasi Lanjutan


Nama : Pramitha Bunga Angelina


NIM  : 25030630106


Kelas: Matematika F


# 1. Pendahuluan dan Pengenalan Cara Kerja EMT

Euler Math Toolbox (disingkat EMT atau Euler) merupakan sistem
komputasi matematika terintegrasi yang memadukan kernel numerik Euler
dengan sistem aljabar komputer (CAS) Maxima.


* 
Kernel Numerik &amp; GUI: Dikembangkan oleh Prof. R. Grothmann dari
* Universitas EichstÃ¤tt, Jerman, menggunakan bahasa matriks yang sangat
* efisien untuk perhitungan numerik, aljabar linear, statistika, serta
* grafik 2D dan 3D. - Komputasi Simbolik (Maxima): Terintegrasi langsung
* di latar belakang untuk perhitungan aljabar eksak, penyederhanaan
* ekspresi, pemfaktoran, limit, turunan, integral simbolik, dan
* aritmatika bilangan bulat presisi tak terbatas. - Dukungan Eksternal:
* Dapat dihubungkan dengan LaTeX (penulisan formula matematis), Povray
* (rendering grafik 3D fotorealistik), Tiny C Compiler (kompilasi kode C
* cepat), dan Python.


Pintasan Keyboard Utama di EMT: [F1] membuka jendela bantuan (Help),
[F5] mengedit teks komentar, [F9] membuka editor internal, [F11]
mengatur tata letak jendela, [Ctrl]+[G] menyembunyikan jendela grafik,
[TAB] beralih antara jendela teks dan grafik, serta
[Shift]+[Ctrl]+[Enter] menyisipkan baris perintah baru.


# 2. Baris Perintah dan Penggunaan Variabel

EMT berorientasi pada baris perintah yang diawali tanda prompt '&gt;'.
Tanda titik koma (;) digunakan untuk menyembunyikan hasil output,
sedangkan tanda koma (,) atau akhir baris mencetak hasil perhitungan
ke layar. Pemisah desimal wajib menggunakan tanda titik (.).


\>r=1.25; pi\*r^2, 2\*pi\*r


    4.90873852123
    7.85398163397

\>r := 1.25 // Menggunakan := sebagai operator assignment


    1.25

## Latihan 1: Perhitungan Aritmatika Dasar dan Penggunaan Variabel

Menghitung luas permukaan dan volume tabung dengan jari-jari r = 7 cm dan
tinggi t = 15 cm menggunakan perintah multibaris (...), serta menguji
prioritas operator perpangkatan:


\>r := 7; t := 15; ...  
\>   luas\_permukaan := 2 \* pi \* r \* (r + t), ...  
\>   volume\_tabung := pi \* r^2 \* t


    Variable luas not found!
    Error in:
    r := 7; t := 15; luas_permukaan := 2 * pi * r * (r + t), volum ...
                                    ^

\>(25 \* 4 + 18) / 2 - 3^3, 2^(3^2), (2^3)^2


    32
    512
    64

# 3. Fungsi Matematika dan Operator Referensi (%)

Fungsi trigonometri di EMT bekerja dalam satuan radian. Untuk menggunakan
satuan derajat, tambahkan simbol derajat (Â°) atau tombol [F7]. Tanda '%'
merujuk pada hasil perhitungan sebelumnya dalam satu baris perintah yang sama.


\>sin(45Â°), cos(pi), log(sqrt(E))


    Variable Â not found!
    Error in degree
    Error in:
    sin(45Â°), cos(pi), log(sqrt(E)) ...
            ^

\>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0


    1.61803398875
    2

## Latihan 2: Eksplorasi Fungsi-Fungsi Matematika (Help -> Reference)

Praktik berbagai fungsi trigonometri, hiperbolik, logaritma, eksponensial,
pembulatan, serta kombinatorika dan teori bilangan:


\>tan(60Â°), sin(30Â°)^2 + cos(30Â°)^2, arctan(1) \* 4


    Variable Â not found!
    Error in degree
    Error in:
    tan(60Â°), sin(30Â°)^2 + cos(30Â°)^2, arctan(1) * 4 ...
            ^

\>sinh(1), cosh(1), cosh(1)^2 - sinh(1)^2


    1.17520119364
    1.54308063482
    1

\>log10(1000), log(E^3), exp(2)


    3
    3
    7.38905609893

\>round(pi, 4), floor(3.89), ceil(3.12), mod(29, 5)


    3.1416
    3
    4
    4

\>bin(10, 3), gcd(48, 180), lcm(12, 18) // Kombinasi C(10,3), FPB, dan KPK


    120
    12
    36

# 4. Konversi Satuan, Format Tampilan Nilai, dan Manajemen Variabel

EMT mengenali berbagai satuan fisika dan mengonversinya otomatis ke Sistem
Internasional (SI), atau ke satuan tertentu menggunakan operator '-&gt;'. Selain
itu, presisi tampilan bilangan dapat diatur dengan short, long, longest,
maupun fraction.


\>1miles, 4km -\> miles, 4inch -\> " mm"


    1609.344
    2.48548476895
    101.6 mm

\>longest pi, short pi, fraction pi


          3.141592653589793 
    3.1416
    312689/99532

\>1/7+1/4, fraction %


    0.392857142857
    11/28

Perintah listvar digunakan untuk memeriksa daftar variabel aktif di memori,
dan remvalue digunakan untuk menghapus variabel tertentu:


\>a=4; b=15; c=2; D=sqrt(b^2/(a^2\*4)-c/a); -b/(2\*a)+D, -b/(2\*a)-D


    -0.138444501319
    -3.61155549868

\>remvalue a,b,c,D


# 5. Matriks, Vektor, dan Bilangan Kompleks

Vektor dan matriks didefinisikan menggunakan kurung siku [...], koma (,)
sebagai pemisah kolom, dan titik koma (;) sebagai pemisah baris. Bilangan
imajiner dituliskan dengan huruf kapital I.


\>v=[4,5,6,3,2,1]; c=1:5; w=0:0.1:1; mean(w^2)


    0.35

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

\>z=2+3\*I, re(z), im(z), conj(z), deg(arg(z))


    2+3i
    2
    3
    2-3i
    56.309932474

\>sqrt(complex(-1))


    0+1i

# 6. Matematika Simbolik dengan Maxima

Perintah simbolik di EMT diawali dengan tanda '&amp;' (ekspresi simbolik), '::'
(modus kompatibilitas Maxima), atau ':::' (sintaks asli Maxima). Penyimpanan
ekspresi simbolik ke variabel menggunakan '&amp;=' dan substitusi nilai
menggunakan kata kunci 'with'.


\>&expand((a+b)^2), &factor(x^2+5\*x+6)


    
                                2            2
                               b  + 2 a b + a
    
    
                               (x + 2) (x + 3)
    

\>&solve(a\*x^2+b\*x+c,x) // Rumus abc simbolik


    
                         2                         2
                 - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a
    

\>p1 &= (x^3+1)/(x+1); &ratsimp(p1), &p1 with x=3


    
                                   2
                                  x  - x + 1
    
    
                                      7
    

\>&diff(p1,x), &integrate(p1,x)


    
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    
    
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
    

# 7. Penyelesaian Soal Matematika dan Eksplorasi Lanjutan EMT

Bagian ini merupakan hasil pengerjaan soal-soal matematika serta eksplorasi
fitur lanjutan berdasarkan dokumentasi Panduan EMT (euler_en.pdf), mencakup
aljabar, sistem persamaan linear, kalkulus, aljabar linear matriks, serta
visualisasi grafik 2D dan 3D.


## 7.1 Aljabar dan Sistem Persamaan Linear

Soal 1: Menentukan akar-akar persamaan kuadrat 2x^2 - 7x + 3 = 0 secara
simbolik maupun numerik, serta memfaktorkan polinomial x^3 - 6x^2 + 11x - 6.


\>&solve(2\*x^2 - 7\*x + 3 = 0, x)


    
                                            1
                                [x = 3, x = -]
                                            2
    

\>polysolve([3, -7, 2])


    [ 0.5+0i ,  3+0i  ]

\>&factor(x^3 - 6\*x^2 + 11\*x - 6)


    
                           (x - 3) (x - 2) (x - 1)
    

Soal 2: Menyelesaikan sistem persamaan linear tiga variabel: 2x + y - z = 8,
-3x - y + 2z = -11, dan -2x + y + 2z = -3.


\>&solve([2\*x + y - z = 8, -3\*x - y + 2\*z = -11, -2\*x + y + 2\*z = -3], [x, y, z])


    
                          [[x = 2, y = 3, z = - 1]]
    

## 7.2 Kalkulus: Limit, Turunan, dan Integral Tentu

Soal 3: Menghitung limit (sin(3x))/x untuk x -&gt; 0, turunan pertama dan
kedua dari f(x) = x^3 e^(-x), serta membandingkan integral tentu simbolik
dan numerik dari (x^2 + 2x) pada interval [0, 3].


\>&limit(sin(3\*x)/x, x, 0)


    
                                      3
    

\>f &= x^3 \* exp(-x);

\>&diff(f, x) // Turunan pertama


    
                                2  - x    3  - x
                             3 x  E    - x  E
    

\>&diff(f, x, 2) // Turunan kedua


    
                         3  - x      2  - x        - x
                        x  E    - 6 x  E    + 6 x E
    

\>&integrate(x^2 + 2\*x, x, 0, 3), integrate("x^2 + 2\*x", 0, 3)


    
                                      18
    
    18

## 7.3 Aljabar Linear dan Operasi Matriks

Soal 4: Menghitung determinan, invers matriks dalam bentuk pecahan, perkalian
matriks M . M^(-1), dan nilai eigen dari matriks M = [4, 2; 1, 3].


\>M := [4, 2; 1, 3]; det(M)


    10

\>fracprint(inv(M))


         3/10      -1/5 
        -1/10       2/5 

\>M . inv(M)


                1             0 
                0             1 

\>re(eigenvalues(M))


    [5,  2]

## 7.4 Visualisasi Grafik 2D dan 3D

Soal 5 (Grafik 2D): Memplot fungsi f(x) = sin(x) dan g(x) = cos(x) pada
interval [0, 2*pi] menggunakan plot2d dan labelbox.
image: grafik_2d_sin_cos.png


\>plot2d("sin(x)", 0, 2\*pi, color=blue, thickness=2, title="Grafik Fungsi Sinus dan Cosinus", xl="x (radian)", yl="y"); ...  
\>   plot2d("cos(x)", \>add, color=red, style="--", thickness=2); ...  
\>   labelbox(["sin(x)", "cos(x)"], colors=[blue, red], styles=["-", "--"]):


![images/TugasApkom2Pramitha25030630106-001.png](images/TugasApkom2Pramitha25030630106-001.png)

Soal 6 (Grafik 3D): Memplot permukaan tiga dimensi f(x, y) = sin(sqrt(x^2 + y^2))
pada domain [-6, 6] x [-6, 6] menggunakan plot3d dengan pewarnaan spektral.
image: grafik_3d_gelombang.png


\>plot3d("sin(sqrt(x^2+y^2))", r=6, \>hue, \>spectral, n=80, title="Grafik 3D Gelombang Melingkar"):


![images/TugasApkom2Pramitha25030630106-002.png](images/TugasApkom2Pramitha25030630106-002.png)

