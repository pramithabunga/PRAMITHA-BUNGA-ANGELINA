# TUGAS EULER MATH TOOLBOX (EMT) - MATERI ALJABAR
LAPORAN EKSPLORASI DAN PENYELESAIAN SOAL ALJABAR MENGGUNAKAN EMT


Nama : Pramitha Bunga Angelina


NIM  : 25030630106


Kelas: Matematika F


Dokumen notebook ini disusun sebagai hasil praktik mandiri dan
eksplorasi fitur komputasi aljabar pada Euler Math Toolbox (EMT).
Pembahasan mencakup konsep dasar, sintaks numerik maupun simbolik
(Maxima), visualisasi grafik, penyelesaian soal latihan buku, serta
pengecekan hasil perhitungan.


# DAFTAR ISI MATERI

A. Pengantar Antarmuka &amp; Aturan Operasi Dasar EMT


 B. Eksponen Negatif &amp; Konversi Notasi Ilmiah (Latihan R.2)


 C. Operasi Polinom &amp; Pemfaktoran Aljabar (Latihan R.3 &amp; R.4)


 D. Penyelesaian Persamaan &amp; Pecahan Rasional (Latihan R.5 &amp; R.6)


 E. Fungsi, Komposisi Fungsi, &amp; Visualisasi Grafik (Latihan 2.3)


 F. Operasi Bilangan Kompleks (Latihan 3.1)


 G. Persamaan Kuadrat &amp; Analisis Titik Potong Kurva (Latihan 3.2)


 H. Pertidaksamaan &amp; Nilai Mutlak (Latihan 3.5)


 I. Sistem Persamaan Linear, Vektor, &amp; Matriks (Latihan 9.2 &amp; 9.6)


 J. Penerapan Aljabar &amp; Matematika Keuangan (Latihan R.2)


 K. Eksplorasi Fitur Tambahan EMT &amp; Bentuk Akar (Latihan R.7)


 L. Kesimpulan &amp; Daftar Pustaka


# A. PENGANTAR ANTARMUKA DAN ATURAN OPERASI DASAR EMT

Euler Math Toolbox (EMT) mengintegrasikan perhitungan numerik presisi
tinggi, visualisasi grafik 2D/3D, serta sistem aljabar komputer (CAS)
berbasis Maxima untuk manipulasi bentuk simbolik.


Beberapa aturan penulisan sintaks dasar di EMT:


 - Operator aritmetika standar: + (tambah), - (kurang), * (kali
elemen),   / (bagi), dan ^ (pangkat).


 - Operator titik (.) digunakan khusus untuk perkalian matriks.


 - Tanda := dipakai untuk mendefinisikan nilai variabel atau fungsi.


 - Tanda titik koma (;) di akhir baris berfungsi menyembunyikan
keluaran.


 - Perintah yang diawali tanda &amp; akan dieksekusi secara simbolik oleh
Maxima.


 - Tanda % memanggil kembali hasil evaluasi dari baris perintah
sebelumnya.


 latex: a^{m} \cdot a^{n} = a^{m+n}, \quad (a^{m})^{n} = a^{mn}, \quad
a^{-n} = \frac{1}{a^n} \ (a \ne 0)


## Contoh Praktik Dasar & Eksplorasi Awal

\>a:=3; b:=5; pi\*a^2\*b/3


    47.1238898038

Perhitungan volume kerucut dengan jari-jari a=3 dan tinggi b=5 menghasilkan 47.1238898038.


\>2/5 + 3/8, fraction %


    0.775
    31/40

EMT menampilkan hasil desimal 0.775 dan mengubahnya menjadi pecahan 31/40 melalui perintah fraction.


\>sin(pi/3), cos(pi/6), sqrt(144), 6!


    0.866025403784
    0.866025403784
    12
    720

Nilai fungsi trigonometri (dalam radian), akar kuadrat, dan faktorial berturut-turut adalah 0.866025, 0.866025, 12, dan 720.


\>&expand((2\*x-5)^2)


    
                                  2
                               4 x  - 20 x + 25
    

\>&factor(x^2-25)


    
                               (x - 5) (x + 5)
    

Perintah expand menjabarkan bentuk kuadrat, sedangkan factor menguraikan kembali selisih dua kuadrat.


## Eksplorasi Bentuk Aljabar Berpangkat dari Notebook Contoh

$$6x^{-3}y^5 \cdot (-7x^2y^{-9}) = -\frac{42}{xy^4}$$
\>&6\*x^(-3)\*y^5\*(-7)\*x^2\*y^(-9)


    
                                       42
                                    - ----
                                         4
                                      x y
    

Dengan syarat x dan y tidak sama dengan nol, pangkat variabel dijumlahkan sehingga menghasilkan pangkat negatif yang diubah ke penyebut.


\>&expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9)))


    
                              2  5   1      6     42
                         - 7 x  y  - -- - ----- - --
                                      4    3  9   x
                                     y    x  y
    

Perkalian dua suku aljabar dijabarkan menggunakan sifat distributif.


# B. EKSPONEN NEGATIF DAN KONVERSI NOTASI ILMIAH

Bilangan berpangkat negatif dapat diubah menjadi bentuk pangkat
positif dengan memindahkan posisi basisnya (pembilang menjadi penyebut
atau sebaliknya). Sementara itu, notasi ilmiah menuliskan bilangan ke
dalam bentuk a x 10^n dengan syarat 1 &lt;= |a| &lt; 10.


## B.1 Penyederhanaan Eksponen Negatif (Latihan R.2)

 Soal 1 — R.2 Tentukan bentuk pangkat positif dari:  
 latex: 3^{-7}  

\>&ratsimp(3^(-7))


    
                                      1
                                     ----
                                     2187
    

Interpretasi: Hasilnya adalah 1/2187 karena pangkat negatif diubah
menjadi pecahan 1/(3^7).


 Soal 3 — R.2 Tentukan bentuk pangkat positif dari:  
 latex: \frac{x^{-5}}{y^{-4}}  

\>&ratsimp(x^(-5)/y^(-4))


    
                                       4
                                      y
                                      --
                                       5
                                      x
    

Interpretasi: Dengan syarat x, y != 0, hasil penyederhanaannya adalah y^4 / x^5.


## Soal 4 — R.2

Tentukan bentuk pangkat positif dari:


 latex: \frac{a^{-2}}{b^{-8}}


\>&ratsimp(a^(-2)/b^(-8))


    
                                       8
                                      b
                                      --
                                       2
                                      a
    

Interpretasi: Dengan syarat a, b != 0, hasil penyederhanaannya adalah b^8 / a^2.


## Soal 5 — R.2

Tentukan bentuk pangkat positif dari:


 latex: \frac{m^{-1}n^{-12}}{t^{-6}}


\>&ratsimp(m^(-1)\*n^(-12)/t^(-6))


    
                                      6
                                     t
                                    -----
                                       12
                                    m n
    

Interpretasi: Dengan syarat m, n, t != 0, hasil penyederhanaannya adalah t^6 / (m * n^12).


## Soal 6 — R.2

Tentukan bentuk pangkat positif dari:


 latex: \frac{x^{-9}y^{-17}}{z^{-11}}


\>&ratsimp(x^(-9)\*y^(-17)/z^(-11))


    
                                      11
                                     z
                                    ------
                                     9  17
                                    x  y
    

Interpretasi: Dengan syarat x, y, z != 0, hasil penyederhanaannya
adalah z^11 / (x^9 * y^17).


## B.2 Konversi ke Notasi Ilmiah (Latihan R.2)

 Soal 51 — R.2 Nyatakan dalam notasi ilmiah: 16.500.000  

\>16500000/(10^7)


    1.65

Interpretasi: Koefisien a = 1.65 dan eksponen n = 7, sehingga ditulis
1,65 x 10^7.


 Soal 52 — R.2 Nyatakan dalam notasi ilmiah: 359.000  

\>359000/(10^5)


    3.59

Interpretasi: Koefisien a = 3.59 dan eksponen n = 5, sehingga ditulis
3,59 x 10^5.


 Soal 53 — R.2 Nyatakan dalam notasi ilmiah: 0,000000437  

\>4.37e-07/(10^-7)


    4.37

Interpretasi: Pergeseran koma 7 langkah ke kanan menghasilkan bentuk
4,37 x 10^(-7).


 Soal 54 — R.2 Nyatakan dalam notasi ilmiah: 0,0056  

\>0.0056/(10^-3)


    5.6

Interpretasi: Pergeseran koma 3 langkah ke kanan menghasilkan bentuk
5,6 x 10^(-3).


 Soal 55 — R.2 Nyatakan dalam notasi ilmiah: 234.600.000.000  

\>234600000000/(10^11)


    2.346

Interpretasi: Koefisien a = 2.346 dan eksponen n = 11, sehingga ditulis 2,346 x 10^11.


# C. OPERASI POLINOM DAN PEMFAKTORAN ALJABAR

Operasi perkalian pada suku banyak (polinom) memanfaatkan sifat
distributif, sedangkan pemfaktoran menguraikan kembali polinom menjadi
perkalian faktor-faktor penyusunnya.


 latex: (a+b)^2 = a^2 + 2ab + b^2, \qquad a^2 - b^2 = (a-b)(a+b)


\>&expand((3\*x-2)\*(x+4))


    
                                  2
                               3 x  + 10 x - 8
    

\>&factor(3\*x^2+10\*x-8)


    
                              (x + 4) (3 x - 2)
    

Perintah expand dan factor menunjukkan bahwa penjabaran dan
pemfaktoran merupakan dua operasi yang saling berkebalikan.


## C.1 Perkalian Polinom (Latihan R.3)

 Soal 20 — R.3: (z + 4)(z - 2)  

\>&expand((z+4)\*(z-2))


    
                                  2
                                 z  + 2 z - 8
    

Interpretasi: Hasil penjabaran distributif adalah z^2 + 2z - 8.


 Soal 21 — R.3: (x + 6)(x + 3)  

\>&expand((x+6)\*(x+3))


    
                                 2
                                x  + 9 x + 18
    

Interpretasi: Hasil penjabaran distributif adalah x^2 + 9x + 18.


 Soal 22 — R.3: (a - 8)(a - 1)  

\>&expand((a-8)\*(a-1))


    
                                  2
                                 a  - 9 a + 8
    

Interpretasi: Hasil penjabaran distributif adalah a^2 - 9a + 8.


 Soal 27 — R.3: (x + 3)^2  

\>&expand((x+3)^2)


    
                                  2
                                 x  + 6 x + 9
    

Interpretasi: Menggunakan rumus kuadrat binomial, diperoleh x^2 + 6x +
9.


 Soal 37 — R.3: (n + 6)(n - 6)  

\>&expand((n+6)\*(n-6))


    
                                    2
                                   n  - 36
    

Interpretasi: Menggunakan pola selisih dua kuadrat, diperoleh n^2 -
36.


## C.2 Pemfaktoran Bentuk Kuadrat (Latihan R.4)

 Soal 19 — R.4: w^2 - 7w + 10  

\>&factor(w^2-7\*w+10)


    
                               (w - 5) (w - 2)
    

Interpretasi: Dua bilangan yang jumlahnya -7 dan hasil kalinya 10
adalah -5 dan -2, sehingga faktornya (w - 5)(w - 2).


 Soal 20 — R.4: p^2 + 6p + 8  

\>&factor(p^2+6\*p+8)


    
                               (p + 2) (p + 4)
    

Interpretasi: Faktornya adalah (p + 2)(p + 4).


 Soal 21 — R.4: x^2 + 6x + 5  

\>&factor(x^2+6\*x+5)


    
                               (x + 1) (x + 5)
    

Interpretasi: Faktornya adalah (x + 1)(x + 5).


 Soal 22 — R.4: x^2 - 8x + 12  

\>&factor(x^2-8\*x+12)


    
                               (x - 6) (x - 2)
    

Interpretasi: Faktornya adalah (x - 6)(x - 2).


 Soal 23 — R.4: t^2 + 8t + 15  

\>&factor(t^2+8\*t+15)


    
                               (t + 3) (t + 5)
    

Interpretasi: Faktornya adalah (t + 3)(t + 5).


# D. PENYELESAIAN PERSAMAAN DAN PECAHAN RASIONAL

EMT memiliki dua pendekatan utama untuk mencari akar persamaan:
penyelesaian eksak/simbolik menggunakan &amp;solve(...) dan pendekatan
numerik menggunakan solve("ekspresi", tebakan_awal).


\>&solve(x^2-5=0,x)


    
                         [x = - sqrt(5), x = sqrt(5)]
    

\>solve("x^2-5",2)


    2.2360679775

Penyelesaian simbolik menghasilkan -sqrt(5) dan sqrt(5), sedangkan
penyelesaian numerik dengan tebakan awal 2 menghasilkan 2.2360679775.


## D.1 Persamaan Linear dan Kuadrat (Latihan R.5)

 Soal 1 — R.5: x - 5 = 7  

\>&solve(x-5=7,x)


    
                                   [x = 12]
    

Interpretasi: Diperoleh solusi x = 12.


 Soal 3 — R.5: 3x + 4 = -8  

\>&solve(3\*x+4=-8,x)


    
                                  [x = - 4]
    

Interpretasi: Diperoleh solusi x = -4.


 Soal 5 — R.5: 5y - 12 = 3  

\>&solve(5\*y-12=3,y)


    
                                   [y = 3]
    

Interpretasi: Diperoleh solusi y = 3.


 Soal 13 — R.5: 8x + 48 = 3x - 12  

\>&solve(8\*x+48=3\*x-12,x)


    
                                  [x = - 12]
    

Interpretasi: Diperoleh solusi x = -12.


 Soal 35 — R.5: x^2 + 3x - 28 = 0  

\>&solve(x^2+3\*x-28=0,x)


    
                               [x = 4, x = - 7]
    

Interpretasi: Diperoleh dua akar penyelesaian, yaitu x = 4 atau x =
-7.


## D.2 Penyederhanaan Pecahan Aljabar & Syarat Domain (Latihan R.6)

Dalam menyederhanakan pecahan rasional P(x)/Q(x), syarat domain tetap
mengacu pada bentuk awal sebelum faktor persekutuan dicoret (penyebut
awal tidak boleh bernilai nol).


 Soal 9 — R.6: (x^2 - 4)/(x^2 - 4x + 4)  

\>&ratsimp((x^2-4)/(x^2-4\*x+4))


    
                                    x + 2
                                    -----
                                    x - 2
    

Interpretasi: Bentuk sederhananya (x + 2)/(x - 2) dengan syarat domain
x != 2.


 Soal 10 — R.6: (x^2 + 2x - 3)/(x^2 - 9)  

\>&ratsimp((x^2+2\*x-3)/(x^2-9))


    
                                    x - 1
                                    -----
                                    x - 3
    

Interpretasi: Bentuk sederhananya (x - 1)/(x - 3) dengan syarat domain
x != -3 dan x != 3.


 Soal 11 — R.6: (x^3 - 6x^2 + 9x)/(x^3 - 3x^2)  

\>&ratsimp((x^3-6\*x^2+9\*x)/(x^3-3\*x^2))


    
                                    x - 3
                                    -----
                                      x
    

Interpretasi: Bentuk sederhananya (x - 3)/x dengan syarat domain x !=
0 dan x != 3.


 Soal 12 — R.6: (y^5 - 5y^4 + 4y^3)/(y^3 - 6y^2 + 8y)  

\>&ratsimp((y^5-5\*y^4+4\*y^3)/(y^3-6\*y^2+8\*y))


    
                                    3    2
                                   y  - y
                                   -------
                                    y - 2
    

Interpretasi: Bentuk sederhananya (y^3 - y^2)/(y - 2) dengan syarat
domain y != 0, y != 2, dan y != 4.


 Soal 13 — R.6: (6y^2 + 12y - 48)/(3y^2 - 9y + 6)  

\>&ratsimp((6\*y^2+12\*y-48)/(3\*y^2-9\*y+6))


    
                                   2 y + 8
                                   -------
                                    y - 1
    

Interpretasi: Bentuk sederhananya (2y + 8)/(y - 1) dengan syarat
domain y != 1 dan y != 2.


# E. FUNGSI, KOMPOSISI FUNGSI, DAN VISUALISASI GRAFIK

Fungsi dapat didefinisikan di EMT memakai format function nama(x) :=
ekspresi. Operasi komposisi (f o g)(x) = f(g(x)) mengevaluasi fungsi
bagian dalam terlebih dahulu sebelum disubstitusikan ke fungsi bagian
luar.


\>flat(glat(2))


    Function glat not found.
    Try list ... to find functions!
    Error in:
    flat(glat(2)) ...
                ^

\>&flat(glat(x))


    
                                flat(glat(x))
    

\>plot2d("flat(glat(x))", -5, 5)

\>insimg


## E.1 Evaluasi Komposisi Fungsi (Latihan 2.3)

 Soal 1 — 2.3: (f o g)(-1)  

\>flat(glat(-1))


    -8

Interpretasi: g(-1) = -3, selanjutnya f(-3) = -8.


 Soal 2 — 2.3: (g o f)(-2)  

\>glat(flat(-2))


    29

Interpretasi: f(-2) = -5, selanjutnya g(-5) = 29.


 Soal 3 — 2.3: (h o f)(1)  

\>hlat(flat(1))


    64

Interpretasi: f(1) = 4, selanjutnya h(4) = 64.


 Soal 4 — 2.3: (g o h)(1/2)  

\>glat(hlat(1/2))


    -6.234375

Interpretasi: h(1/2) = 1/8, selanjutnya g(1/8) = -6.234375 (atau
-399/64).


 Soal 5 — 2.3: (g o f)(5)  

\>glat(flat(5))


    218

Interpretasi: f(5) = 16, selanjutnya g(16) = 218.


## E.2 Plot Grafik Fungsi Linear, Kuadrat, dan Rasional

\>function flin(x) := 3\*x-2 


Grafik garis lurus memiliki kemiringan (gradien) 3 dan memotong sumbu-y di titik (0,-2).


\>plot2d("x^2-2\*x-3",-2,4,c=-5,d=8,grid=6,title="Grafik Parabola y = x^2 - 2x - 3"):


Parabola terbuka ke atas dengan titik puncak (1,-4) serta memotong sumbu-x di x = -1 dan x = 3.


\>plot2d("(x+2)/(x-2)",-5,1.9,c=-12,d=12,grid=6,title="Grafik Rasional (Interval Kiri x < 2)"):

\>plot2d("(x+2)/(x-2)",2.1,7,c=-12,d=12,grid=6,title="Grafik Rasional (Interval Kanan x \> 2)"):


Pemisahan rentang plot di kiri dan kanan x = 2 mencegah EMT menarik
garis vertikal semu yang menembus asimtot tegak x = 2.


# F. OPERASI BILANGAN KOMPLEKS

Bilangan kompleks berbentuk z = a + bi dengan satuan imajiner i^2 =
-1. Pada sistem simbolik Maxima di EMT, satuan imajiner ditulis dengan
huruf kapital I, dan fungsi rectform() dipakai untuk merapikan hasil
ke bentuk standar bagian riil dan bagian imajiner.


## F.1 Penjumlahan Bilangan Kompleks (Latihan 3.1)

 Soal 11 — 3.1: (-5 + 3i) + (7 + 8i)  

\>&rectform((-5+3\*I)+(7+8\*I))


    
                                   11 I + 2
    

Interpretasi: Hasilnya adalah 2 + 11i.


 Soal 12 — 3.1: (-6 - 5i) + (9 + 2i)  

\>&rectform((-6-5\*I)+(9+2\*I))


    
                                   3 - 3 I
    

Interpretasi: Hasilnya adalah 3 - 3i.


 Soal 13 — 3.1: (4 - 9i) + (1 - 3i)  

\>&rectform((4-9\*I)+(1-3\*I))


    
                                   5 - 12 I
    

Interpretasi: Hasilnya adalah 5 - 12i.


 Soal 14 — 3.1: (7 - 2i) + (4 - 5i)  

\>&rectform((7-2\*I)+(4-5\*I))


    
                                   11 - 7 I
    

Interpretasi: Hasilnya adalah 11 - 7i.


 Soal 15 — 3.1: (12 + 3i) + (-8 + 5i)  

\>&rectform((12+3\*I)+(-8+5\*I))


    
                                   8 I + 4
    

Interpretasi: Hasilnya adalah 8i + 4


## F.2 Perkalian Konjugat dan Pembagian Bilangan Kompleks

\>&rectform((5+2\*I)\*(5-2\*I))


    
                                      29
    

\>&rectform((4-3\*I)/(2+I))


    
                                   1 - 2 I
    

Perkalian bilangan kompleks dengan sekawannya (konjugat) menghasilkan
bilangan riil positif (29), sedangkan pembagian dilakukan dengan
merasionalkan penyebutnya sehingga diperoleh 1 - 2i.


# G. PERSAMAAN KUADRAT DAN ANALISIS TITIK POTONG KURVA

Akar-akar persamaan kuadrat ax^2 + bx + c = 0 berkaitan langsung
dengan titik potong grafik parabola y = ax^2 + bx + c terhadap sumbu
mendatar (sumbu-x).


 latex: x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}, \qquad \Delta = b^2 -
4ac


## G.1 Menentukan Pembuat Nol Fungsi Kuadrat (Latihan 3.2)

 Soal 63 — 3.2: f(x) = x^2 + 6x + 5  

\>&solve(x^2+6\*x+5=0,x)


    
                              [x = - 5, x = - 1]
    

Interpretasi: Akar-akarnya adalah x = -5 dan x = -1.


 Soal 64 — 3.2: f(x) = x^2 - x - 2  

\>&solve(x^2-x-2=0,x)


    
                               [x = 2, x = - 1]
    

Interpretasi: Akar-akarnya adalah x = -1 dan x = 2.


 Soal 65 — 3.2: f(x) = x^2 - 3x - 3  

\>&solve(x^2-3\*x-3=0,x)


    
                          3 - sqrt(21)      sqrt(21) + 3
                     [x = ------------, x = ------------]
                               2                 2
    

Interpretasi: Akar eksaknya adalah (3 - sqrt(21))/2 dan (3 +
sqrt(21))/2, atau sekitar -0.791 dan 3.791.


 Soal 66 — 3.2: f(x) = 3x^2 + 8x + 2  

\>&solve(3\*x^2+8\*x+2=0,x)


    
                         - sqrt(10) - 4      sqrt(10) - 4
                    [x = --------------, x = ------------]
                               3                  3
    

Interpretasi: Akar eksaknya adalah (-4 - sqrt(10))/3 dan (-4 +
sqrt(10))/3, atau sekitar -2.387 dan -0.279.


 Soal 67 — 3.2: f(x) = x^2 - 5x + 1  

\>&solve(x^2-5\*x+1=0,x)


    
                          5 - sqrt(21)      sqrt(21) + 5
                     [x = ------------, x = ------------]
                               2                 2
    

Interpretasi: Akar eksaknya adalah (5 - sqrt(21))/2 dan (5 + sqrt(21))/2, atau sekitar 0.209 dan 4.791.


## G.2 Konfirmasi Visual Titik Potong Sumbu-x

\>plot2d("x^2+6\*x+5",-7,1,c=-5,d=10,grid=6,title="Kurva f(x) = x^2 + 6x + 5 (Soal 63)"):


Grafik memotong sumbu-x tepat pada koordinat (-5,0) dan (-1,0).


\>plot2d("x^2-3\*x-3",-2,5,c=-6,d=12,grid=6,title="Kurva f(x) = x^2 - 3x - 3 (Soal 65)"):


Grafik memotong sumbu-x di dekat x = -0.791 dan x = 3.791 dengan sumbu simetri di x = 1.5.


\>plot2d("3\*x^2+8\*x+2",-5,2,c=-6,d=15,grid=6,title="Kurva f(x) = 3x^2 + 8x + 2 (Soal 66)"):


Kurva menghadap ke atas dengan titik balik minimum berada pada absis x = -4/3.


# H. PERTIDAKSAMAAN DAN NILAI MUTLAK

Untuk menyelesaikan pertidaksamaan linear pada Maxima, digunakan paket
tambahan fourier_elim yang dipanggil terlebih dahulu.


 latex: |x| &lt; k \iff -k &lt; x &lt; k, \qquad |x| \ge k \iff (x \le -k) \lor (x \ge k)


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

## H.1 Pertidaksamaan Nilai Mutlak (Latihan 3.5)

 Soal 33 — 3.5: |x| &lt; 7  

\>&fourier\_elim([-7<x,x<7],[x])


    
                               [- 7 &lt; x, x &lt; 7]
    

Interpretasi: Himpunan penyelesaian dalam notasi interval terbuka
adalah (-7, 7).


 Soal 34 — 3.5: |x| &lt;= 9/2  

\>&fourier\_elim([-9/2<=x,x<=9/2],[x])


    
                        9            9        9          9
                   [x = -] or [x = - -] or [- - &lt; x, x &lt; -]
                        2            2        2          2
    

Interpretasi: Himpunan penyelesaian dalam notasi interval tertutup
adalah [-9/2, 9/2].


 Soal 35 — 3.5: |x| &lt;= 2  

\>&fourier\_elim([-2<=x,x<=2],[x])


    
                   [x = 2] or [x = - 2] or [- 2 &lt; x, x &lt; 2]
    

Interpretasi: Himpunan penyelesaian dalam notasi interval tertutup
adalah [-2, 2].


 Soal 36 — 3.5: |x| &lt; 3  

\>&fourier\_elim([-3<x,x<3],[x])


    
                               [- 3 &lt; x, x &lt; 3]
    

Interpretasi: Himpunan penyelesaian dalam notasi interval terbuka
adalah (-3, 3).


 Soal 37 — 3.5: |x| &gt;= 9/2  

\>&fourier\_elim([x<=-9/2],[x])


    
                                   9            9
                            [x = - -] or [x &lt; - -]
                                   2            2
    

\>&fourier\_elim([x\>=9/2],[x])


    
                                   9      9
                              [x = -] or [- &lt; x]
                                   2      2
    

Interpretasi: Gabungan dua interval penyelesaiannya adalah (-tak hingga, -9/2] U [9/2, tak hingga).


## H.2 Daerah Penyelesaian Sistem Pertidaksamaan & Grafik Mutlak

$$x + y \le 6, \quad x - y \ge 2, \quad x \ge 0, \quad y \ge 0$$
\>&fourier\_elim([x+y<=6,x-y\>=2,x\>=0,y\>=0],[x,y])


    
            [x = 2, y = 0] or [x = 6, y = 0] or [y = 0, 2 &lt; x, x &lt; 6]
     or [x = 4, y = 2] or [x = y + 2, 0 &lt; y, y &lt; 2]
     or [x = 6 - y, 0 &lt; y, y &lt; 2] or [y + 2 &lt; x, x &lt; 6 - y, 0 &lt; y, y &lt; 2]
    

\>plot2d(["6-x","x-2"],0,6,c=-1,d=6,grid=6,title="Garis Pembatas Sistem Pertidaksamaan"):


Daerah himpunan penyelesaian berbentuk segitiga dengan titik-titik sudut pada (2,0), (6,0), dan (4,2).


\>plot2d(["abs(x)","7"],-8,8,c=0,d=9,grid=6,title="Perpotongan Kurva y = |x| dan Garis y = 7"):


Grafik y = |x| berada di bawah garis y = 7 pada selang -7 &lt; x &lt; 7, sesuai dengan hasil Soal 33.


# I. SISTEM PERSAMAAN LINEAR, VEKTOR, DAN MATRIKS

Sistem persamaan linear AX = b dapat diselesaikan secara efisien di EMT
menggunakan operator backslash (A\b) tanpa perlu menghitung invers
matriks secara manual.


\>MatA:=[2,1;5,3]; vekB:=[4;11]; MatA.vekB, MatA\\vekB, det(MatA), inv(MatA)


               19 
               53 
                1 
                2 
    1
                3            -1 
               -5             2 

MatA.vekB adalah hasil perkalian matriks, MatA\vekB menghasilkan solusi sistem [1; 2], determinan bernilai 1, dan inv(MatA) menampilkan inversnya.


\>MatA.MatA, MatA^2, power(MatA,2)


                9             5 
               25            14 
                4             1 
               25             9 
                9             5 
               25            14 

Operator ^2 mengkuadratkan tiap elemen matriks, sedangkan power(MatA,2) setara dengan perkalian matriks MatA.MatA.


\>u1:=[2,3,4]; u2:=[5,1,2]; sum(u1\*u2)


    21

Hasil kali titik (dot product) kedua vektor adalah 2(5) + 3(1) + 4(2)
= 21.


## I.1 Sistem Persamaan Linear Tiga Variabel (Latihan 9.2)

 Soal 1 — 9.2  

\>A1:=[1,1,1;6,-4,5;5,2,2]; b1:=[2;31;13]; A1\\b1


                3 
               -2 
                1 

\>&solve([x+y+z=2,6\*x-4\*y+5\*z=31,5\*x+2\*y+2\*z=13],[x,y,z])


    
                          [[x = 3, y = - 2, z = 1]]
    

Interpretasi: Diperoleh solusi tunggal x = 3, y = -2, dan z = 1.


 Soal 2 — 9.2  

\>A2:=[1,6,3;2,1,2;3,-2,1]; b2:=[4;3;0]; A2\\b2


               -2 
               -1 
                4 

\>&solve([x+6\*y+3\*z=4,2\*x+y+2\*z=3,3\*x-2\*y+z=0],[x,y,z])


    
                         [[x = - 2, y = - 1, z = 4]]
    

Interpretasi: Diperoleh solusi tunggal x = -2, y = -1, dan z = 4.


 Soal 3 — 9.2  

\>A3:=[1,-1,2;1,2,3;2,1,1]; b3:=[-3;4;-3]; A3\\b3


               -3 
                2 
                1 

\>&solve([x-y+2\*z=-3,x+2\*y+3\*z=4,2\*x+y+z=-3],[x,y,z])


    
                          [[x = - 3, y = 2, z = 1]]
    

Interpretasi: Diperoleh solusi tunggal x = -3, y = 2, dan z = 1.


 Soal 4 — 9.2  

\>A4:=[1,1,1;2,-1,-1;1,-2,3]; b4:=[6;-3;6]; A4\\b4


                1 
                2 
                3 

\>&solve([x+y+z=6,2\*x-y-z=-3,x-2\*y+3\*z=6],[x,y,z])


    
                           [[x = 1, y = 2, z = 3]]
    

Interpretasi: Diperoleh solusi tunggal x = 1, y = 2, dan z = 3.


 Soal 5 — 9.2  

\>A5:=[1,2,-1;2,-4,1;3,2,2]; b5:=[5;0;3]; A5\\b5


                2 
              0.5 
               -2 

\>&solve([x+2\*y-z=5,2\*x-4\*y+z=0,3\*x+2\*y+2\*z=3],[x,y,z])


    
                                       1
                          [[x = 2, y = -, z = - 2]]
                                       2
    

Interpretasi: Diperoleh solusi tunggal x = 2, y = 0.5 (1/2), dan z =
-2.


## I.2 Determinan Matriks Ordo 2x2 (Latihan 9.6)

 Soal 1 — 9.6  

\>det([5,3;-2,-4])


    -14

Interpretasi: Determinan = -14 (matriks non-singular).


 Soal 2 — 9.6  

\>det([-8,6;-1,2])


    -10

Interpretasi: Determinan = -10 (matriks non-singular).


 Soal 3 — 9.6  

\>det([4,-7;-2,3])


    -2

Interpretasi: Determinan = -2 (matriks non-singular).


 Soal 4 — 9.6  

\>det([-9,-6;5,4])


    -6

Interpretasi: Determinan = -6 (matriks non-singular).


 Soal 5 — 9.6  

\>det([-2,-25;-25,3])


    -631

Interpretasi: Determinan = -631 (matriks non-singular).


## I.3 Matriks Simetris & Determinan Simbolik

\>Msim:=[4,2;2,4]; Msim', det(Msim), inv(Msim), Msim.inv(Msim)


                4             2 
                2             4 
    12
         0.333333     -0.166667 
        -0.166667      0.333333 
                1             0 
                0             1 

Matriks Msim bersifat simetris (Msim' = Msim) dengan determinan 12, dan perkalian dengan inversnya menghasilkan matriks identitas.


\>Msym &= [k,2;2,k]; &det(Msym), &factor(det(Msym))


    
                                     2
                                    k  - 4
    
    
                               (k - 2) (k + 2)
    

Secara simbolik, determinannya adalah k^2 - 4, sehingga matriks tidak
memiliki invers apabila k = 2 atau k = -2.


# J. PENERAPAN ALJABAR DAN MATEMATIKA KEUANGAN

## J.1 Soal Cerita Perbandingan Satuan & Notasi Ilmiah (Latihan R.2)

 Soal 79 — R.2 (Rata-rata sampah per mil jalan)  

\>51.2\*10^9/(76\*10^6)


    673.684210526

Interpretasi: Terdapat sekitar 673.68 potong sampah per mil jalan.


 Soal 80 — R.2 (Konversi panjang gelombang 360 nm ke meter)  

\>360\*10^(-9)


    3.6e-07

Interpretasi: Karena 1 nm = 10^(-9) m, panjang gelombangnya adalah 3.6
x 10^(-7) meter.


 Soal 81 — R.2 (Estimasi kepadatan penduduk)  

\>38000/0.75


    50666.6666667

Interpretasi: Kepadatan penduduk mencapai sekitar 50,666.67 jiwa per
mil persegi.


 Soal 82 — R.2 (Biaya konstruksi per mil)  

\>210\*10^6/17.6


    11931818.1818

Interpretasi: Rata-rata biaya konstruksi adalah sekitar $11,931,818.18
per mil.


 Soal 83 — R.2 (Konversi jarak bintang 4,22 tahun cahaya ke mil)  

\>4.22\*5.88\*10^12


    2.48136e+13

Interpretasi: Jarak bintang tersebut setara dengan 2.48136 x 10^13
mil.


## J.2 Perhitungan Bunga Majemuk & Rencana Tabungan (Latihan R.2)

Rumus saldo akhir bunga majemuk: A = P(1 + r/n)^(n*t)


 Soal 93 — R.2 (P = $3225, r = 3.1%, n = 2, t = 4 tahun)  

\>3225\*(1+0.031/2)^(2\*4)


    3647.28029996

Interpretasi: Saldo akhir setelah 4 tahun adalah $3,647.28.


 Soal 94 — R.2 (P = $7550, r = 2.8%, n = 2, t = 5 tahun)  

\>7550\*(1+0.028/2)^(2\*5)


    8676.13900787

Interpretasi: Saldo akhir setelah 5 tahun adalah $8,676.14.


 Soal 95 — R.2 (P = $4100, r = 2.3%, n = 4, t = 6 tahun)  

\>4100\*(1+0.023/4)^(4\*6)


    4704.83986814

Interpretasi: Saldo akhir setelah 6 tahun adalah $4,704.84.


 Soal 96 — R.2 (P = $4875, r = 1.8%, n = 4, t = 9 tahun)  

\>4875\*(1+0.018/4)^(4\*9)


    5730.23587197

Interpretasi: Saldo akhir setelah 9 tahun adalah $5,730.24.


 Soal 97 — R.2 (Tabungan rutin $250/bulan, r = 5%, t = 27 tahun)  

\>250\*((1+0.05/12)^(12\*27)-1)/(0.05/12)


    170797.303292

Interpretasi: Total tabungan terkumpul sekitar $170,797.30 (dari total pokok setoran sebesar $81,000).


## J.3 Visualisasi Pertumbuhan Saldo Bunga Majemuk

\>plot2d("3225\*(1+0.031/2)^(2\*x)",0,4,c=3200,d=3700,grid=6,title="Pertumbuhan Saldo Soal 93 (t = 0 s.d. 4 Tahun)"):


Kurva menunjukkan pertumbuhan eksponensial yang melengkung ke atas dari modal awal $3,225 hingga $3,647.28 pada tahun ke-4.


# K. EKSPLORASI FITUR TAMBAHAN EMT DAN BENTUK AKAR

## K.1 Kalkulus Simbolik, Kombinatorika, & Vektorisasi

\>&sqrt(3), &float(sqrt(3))


    
                                   sqrt(3)
    
    
                              1.732050807568877
    

\>&binomial(8,3), 8!/(3!\*5!)


    
                                      56
    
    56

\>&diff(x^4-4\*x^2+5,x)


    
                                     3
                                  4 x  - 8 x
    

\>&integrate(3\*x^2+2\*x,x)


    
                                    3    2
                                   x  + x
    

Perintah diff menghitung turunan pertama (4x^3 - 8x), sedangkan integrate mencari antiturunan/integral tak tentu (x^3 + x^2).


\>function volume\_\_tabung(r,t) := pi\*r^2\*t

\>volume\_\_tabung(4,10)


    502.654824574

Fungsi buatan volume__tabung(4,10) menghasilkan 502.654824574.


\>vecx:=-3:1:3; vecy:=vecx^2+2; vecx, vecy


    [-3,  -2,  -1,  0,  1,  2,  3]
    [11,  6,  3,  2,  3,  6,  11]

EMT menerapkan operasi kuadrat dan penjumlahan secara otomatis pada seluruh elemen vektor vec_x.


\>(1:8)\>4, nonzeros((1:8)\>4)


    [0,  0,  0,  0,  1,  1,  1,  1]
    [5,  6,  7,  8]

Operator logika menghasilkan vektor Boolean (0 dan 1), dan fungsi nonzeros mengambil indeks elemen yang bernilai benar (5, 6, 7, 8).


\>plot2d(["sin(x)","cos(x)"],-2\*pi,2\*pi,c=-1.2,d=1.2,grid=6,title="Perbandingan Kurva Sinus dan Cosinus"):


Kedua kurva berosilasi secara periodik dengan periode 2*pi pada rentang nilai [-1, 1].


\>plot2d(["exp(x)","log(x)"],0.1,3,c=-3,d=20,grid=6,title="Kurva Fungsi Eksponensial dan Logaritma Natural"):


Fungsi log(x) hanya terdefinisi untuk x &gt; 0 dan memotong sumbu-x di
titik (1,0).


## K.2 Penyederhanaan Bentuk Akar (Latihan R.7)

Perintah &amp;radcan(...) di Maxima menyederhanakan bentuk akar dengan
mengeluarkan faktor pangkat sempurna.


 Soal 13 — R.7: sqrt(180)  

\>&radcan(sqrt(180))


    
                                  6 sqrt(5)
    

Interpretasi: Karena 180 = 36 x 5, bentuk sederhananya adalah
6*sqrt(5).


 Soal 14 — R.7: sqrt(48)  

\>&radcan(sqrt(48))


    
                                  4 sqrt(3)
    

Interpretasi: Karena 48 = 16 x 3, bentuk sederhananya adalah
4*sqrt(3).


 Soal 15 — R.7: sqrt(72)  

\>&radcan(sqrt(72))


    
                                       3/2
                                    3 2
    

Interpretasi: Karena 72 = 36 x 2, bentuk sederhananya adalah
6*sqrt(2).


 Soal 16 — R.7: sqrt(250)  

\>&radcan(sqrt(250))


    
                                          3/2
                                 sqrt(2) 5
    

Interpretasi: Karena 250 = 25 x 10, bentuk sederhananya adalah
5*sqrt(10).


 Soal 17 — R.7: akar pangkat tiga dari 54  

\>&radcan(54^(1/3))


    
                                       1/3
                                    3 2
    

Interpretasi: Karena 54 = 27 x 2, bentuk sederhananya adalah 3 * 2^(1/3).


# L. KESIMPULAN DAN DAFTAR PUSTAKA

Kesimpulan:


 1. Euler Math Toolbox (EMT) sangat efektif menggabungkan komputasi
   numerik, aljabar simbolik (Maxima), serta pembuatan grafik 2D dalam
   satu lembar kerja terpadu.


 2. Penggunaan perintah &amp;solve, &amp;expand, &amp;factor, dan &amp;ratsimp
   mempercepat manipulasi bentuk aljabar tanpa kehilangan bentuk eksaknya.


 3. Penyelesaian sistem persamaan linear menggunakan operasi matriks A\b
   memberikan hasil yang cepat dan akurat.


 4. Pemahaman mengenai syarat domain (seperti penyebut tidak nol dan
   domain logaritma) tetap wajib diperhatikan saat menginterpretasikan
   hasil keluaran program.


Daftar Pustaka:


 [1] EMT4aljabar.en, File Notebook Contoh Perkuliahan Aplikasi Komputer.


 [2] Modul Praktikum EMT untuk Perhitungan Aljabar.


 [3] AlgebraExercises.pdf (Kumpulan Latihan R.2 - R.7, 2.3, 3.1, 3.2, 3.5, 9.2, 9.6).


 [4] Panduan Penggunaan &amp; Dokumentasi Bawaan Euler Math Toolbox (Menu Help).


