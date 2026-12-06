# Visualisasi dan Perhitungan Geometri dengan EMT
Nama : Pramitha Bunga Angelina


NIM  : 25030630106


Kelas: Matematika F




Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
 setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
 setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
 plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
 plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
 plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
 plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
 plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
 turnLeft(v):   memutar vektor v ke kiri  
 turnRight(v):  memutar vektor v ke kanan  
 normalize(v): normal vektor v  
 crossProduct(v, w): hasil kali silang vektorv dan w.  
 lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
 lineWithDirection(A,v): garis melalui A searah vektor v  
 getLineDirection(g): vektor arah (gradien) garis g  
 getNormal(g): vektor normal (tegak lurus) garis g  
 getPointOnLine(g):  titik pada garis g  
 perpendicular(A, g):  garis melalui A tegak lurus garis g  
 parallel (A, g):  garis melalui A sejajar garis g  
 lineIntersection(g, h):  titik potong garis g dan h  
 projectToLine(A, g):   proyeksi titik A pada garis g  
 distance(A, B):  jarak titik A dan B  
 distanceSquared(A, B):  kuadrat jarak A dan B  
 quadrance(A, B): kuadrat jarak A dan B  
 areaTriangle(A, B, C):  luas segitiga ABC  
 computeAngle(A, B, C):   besar sudut &lt;ABC  
 angleBisector(A, B, C): garis bagi sudut &lt;ABC  
 circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
 getCircleCenter(c):  pusat lingkaran c  
 getCircleRadius(c):  jari-jari lingkaran c  
 circleThrough(A,B,C):  lingkaran melalui A, B, C  
 middlePerpendicular(A, B): titik tengah AB  
 lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
 circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
 planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
 getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
 sisi positif (kanan/atas) garis  
 quad(A,B): kuadrat jarak AB  
 spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
 alpha sudut yang menghadap sisi a.  
 crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
 triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
 doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik lalu gambar titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian gambar tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran.
Format untuk garis adalah [a,b,c], yang menyatakan garis dengan
persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus BC yang melalui A.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Lalu titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambar titik tersebut.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasApkom11-12Pramitha25030630106-001.png](images/TugasApkom11-12Pramitha25030630106-001.png)

Hitung luas ABC:


$$L_{\triangle ABC}= \frac{1}{2}AD.BC.$$
\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasApkom11-12Pramitha25030630106-002.png](images/TugasApkom11-12Pramitha25030630106-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasApkom11-12Pramitha25030630106-003.png](images/TugasApkom11-12Pramitha25030630106-003.png)

\>load geometry


    Numerical and symbolic geometry.

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


# Jawaban Latihan Visualisasi dan Perhitungan Geometri dengan EMT

# Bagian A: Latihan Contoh 1 (Segitiga ABC)

Kita definisikan ulang segitiga dan semua objek dari Contoh 1, supaya
bagian ini bisa dijalankan sendiri (tidak tergantung bagian lain).


\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>A=[1,0]; B=[0,1]; C=[2,2];

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,"c"); plotSegment(B,C,"a"); plotSegment(A,C,"b");


Lingkaran luar dan lingkaran dalam seperti pada Contoh 1.


\>cl=circleThrough(A,B,C); R=getCircleRadius(cl); O=getCircleCenter(cl);

\>l=angleBisector(A,C,B); g=angleBisector(C,A,B);

\>P=lineIntersection(l,g); r=norm(P-projectToLine(P,lineThrough(A,B)));

\>color(5); plotLine(l); plotLine(g); color(1);

\>plotPoint(O,"O"); plotPoint(P,"P");

\>plotCircle(cl,"Lingkaran luar"); plotCircle(circleWithCenter(P,r),"Lingkaran dalam"):


![images/TugasApkom11-12Pramitha25030630106-004.png](images/TugasApkom11-12Pramitha25030630106-004.png)

## Soal 1: Titik singgung lingkaran dalam dengan sisi-sisi segitiga

Titik singgung adalah proyeksi pusat lingkaran dalam P pada masing-masing sisi.


\>T1=projectToLine(P,lineThrough(B,C)) // titik singgung pada sisi BC


    [0.632456,  1.31623]

\>T2=projectToLine(P,lineThrough(A,C)) // titik singgung pada sisi AC


    [1.31623,  0.632456]

\>T3=projectToLine(P,lineThrough(A,B)) // titik singgung pada sisi AB


    [0.5,  0.5]

Hasil yang diharapkan: T1 = [0.632456, 1.316228], T2 = [1.316228, 0.632456],
T3 = [0.5, 0.5].


\>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3"):


![images/TugasApkom11-12Pramitha25030630106-005.png](images/TugasApkom11-12Pramitha25030630106-005.png)

## Soal 2: Segitiga dengan titik sudut ketiga titik singgung

\>plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T3,T1,""):


![images/TugasApkom11-12Pramitha25030630106-006.png](images/TugasApkom11-12Pramitha25030630106-006.png)

Periksa panjang sisi-sisinya untuk menentukan jenis segitiga.


\>distance(T1,T2), distance(T2,T3), distance(T3,T1)


    0.966999966873
    0.826905214631
    0.826905214631

Hasil yang diharapkan: 0.967, 0.8269, 0.8269.
Dua sisi sama panjang, jadi segitiga singgung ini adalah SEGITIGA SAMA KAKI
(puncaknya di T3). Ini masuk akal karena segitiga ABC sendiri sama kaki
(CA = CB), sehingga seluruh gambar simetris terhadap garis y=x.
Secara umum, segitiga singgung hanya sama sisi jika ABC sama sisi.


## Soal 3: Luas segitiga singgung

\>LT=abs(areaTriangle(T1,T2,T3))


    0.324341649025

Hasil yang diharapkan: 0.324342.
Pemeriksaan dengan rumus: luas = L*r/(2R), dengan L luas ABC.


\>areaTriangle(A,B,C)\*r/(2\*R)


    0.324341649025

## Soal 4: Garis bagi sudut ketiga juga melalui pusat lingkaran dalam

Garis bagi sudut di titik B.


\>m=angleBisector(A,B,C);


Garis berbentuk [a,b,c] artinya ax+by=c. Substitusikan P: selisihnya harus 0.


\>m[1]\*P[1]+m[2]\*P[2]-m[3]


    0

Hasil yang diharapkan: 0 (atau sangat kecil, sekitar 1e-16, karena galat pembulatan).


\>color(3); plotLine(m,"garis bagi B"); color(1):


![images/TugasApkom11-12Pramitha25030630106-007.png](images/TugasApkom11-12Pramitha25030630106-007.png)

Cara lain: jarak P ke ketiga sisi harus sama dengan r.


\>distance(P,T1), distance(P,T2), distance(P,T3), r


    0.509653732104
    0.509653732104
    0.509653732104
    0.509653732104

## Soal 5: Gambar jari-jari lingkaran dalam

\>color(2); plotSegment(P,T1,""); plotSegment(P,T2,""); plotSegment(P,T3,""); color(1):


![images/TugasApkom11-12Pramitha25030630106-008.png](images/TugasApkom11-12Pramitha25030630106-008.png)

## Soal 6: Luas lingkaran luar dan lingkaran dalam

\>Lluar=pi\*R^2, Ldalam=pi\*r^2


    4.36332312999
    0.81601903655

Hasil yang diharapkan: 4.3633 dan 0.8160. Luas segitiga ABC = 1.5.
Hubungan yang dapat diperiksa:
- Perbandingan luas kedua lingkaran sama dengan (R/r)^2.
- Luas segitiga L = r*s dengan s keliling/2, dan R = a*b*c/(4*L).


\>a=distance(B,C); b=distance(A,C); c=distance(A,B); s=(a+b+c)/2;

\>r\*s, a\*b\*c/(4\*areaTriangle(A,B,C))


    1.5
    1.17851130198

Hasil yang diharapkan: r*s = 1.5 (sama dengan luas ABC) dan R =
1.1785. Jadi tidak ada rasio konstan antara luas lingkaran dan luas
segitiga; hubungannya lewat r dan R, bukan lewat luas langsung. Kurang
yakin apakah dosen mengharapkan rumus tertentu, mungkin hubungan di
atas yang dimaksud.


# Contoh 2: Geometri Smbolik

Kita dapat menghitung geometri secara eksak dan simbolik menggunakan
Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak
lagi) di dalam Maxima. Namun, sekarang kita dapat menggunakan
perhitungan simbolik.


\> A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja sama seperti fungsi-fungsi Euler,
tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat dengan mudah memperoleh persamaan suatu garis.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)

\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC

\>$distance(A,Q) // jarak AQ

\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C

\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari

\>$computeAngle(A,C,B) // nilai <ACB

\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB

\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut

\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat memotongkan garis dengan lingkaran, dan lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan garis dengan lingkaran menghasilkan dua titik dan
banyaknya titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasApkom11-12Pramitha25030630106-009.png](images/TugasApkom11-12Pramitha25030630106-009.png)

Hal yang sama dilakukan di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasApkom11-12Pramitha25030630106-010.png](images/TugasApkom11-12Pramitha25030630106-010.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasApkom11-12Pramitha25030630106-011.png](images/TugasApkom11-12Pramitha25030630106-011.png)

Selanjutnya, kita lakukan hal yang sama di Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk titik-titik potongnya cukup rumit. Tetapi kita dapat
menyederhanakannya jika kita selesaikan untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


Ini memang sama dengan garis sumbu (middle perpendicular), yang dihitung dengan
cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)

\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$
Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$
atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$
Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$
Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$
\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasApkom11-12Pramitha25030630106-012.png](images/TugasApkom11-12Pramitha25030630106-012.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

Ambil solusi untuk y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ysol &amp;= y with sol[2][2]; $'y=sqrt(factor(ysol^2)) ...
                            ^

Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)

\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


Tentu saja, setiap segitiga siku-siku adalah kasus yang sudah sangat dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


     6

Dan juga jelas bahwa ini adalah segitiga dengan luas maksimal
dengan dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


Kasus umumnya juga bisa dikerjakan.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


Sekarang mari kita cari himpunan semua titik yang memenuhi b+c=d untuk suatu konstanta d.
Sudah diketahui bahwa himpunan ini adalah sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


Dan buat fungsi dari hasil ini.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


Sekarang kita dapat menggambar himpunan tersebut. Sisi b bervariasi dari 1 sampai 4.
Sudah diketahui bahwa hasilnya adalah sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


Kita dapat memeriksa persamaan umum untuk elips ini, yaitu


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1,$$
dengan (xm,ym) adalah pusatnya, dan u dan v adalah setengah sumbu (sumbu semi).


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


Kita lihat bahwa tinggi, dan dengan demikian luas segitiga, maksimal
untuk x=0. Jadi luas segitiga dengan a+b+c=d maksimal jika segitiga
tersebut sama sisi. Kita ingin menurunkannya secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


Kita mendapatkan beberapa nilai minimum, yang berkaitan dengan segitiga dengan satu sisi 0,
dan solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


Ada juga metode Lagrange, yaitu memaksimalkan H(a,b,c)^2 terhadap a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


     
                          d      d                d             d
             [[a = 0, b = -, c = -, la = 0], [a = -, b = 0, c = -, la = 0], 
                          2      2                2             2
                                                                                             3
                                       d      d                       d      d      d       d
                                  [a = -, b = -, c = 0, la = 0], [a = -, b = -, c = -, la = ---]]
                                       2      2                       3      3      3       108
     

Kita dapat membuat gambar dari situasi ini


Pertama tentukan titik-titik di Maxima.


\>A &= at([x,y],sol[2]); $A

\>B &= [0,0]; $B, C &= [a,0]; $C


Kemudian atur rentang gambar, dan gambar titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


Hitung garis sumbu di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan pusat lingkaran luar.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus untuk jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


Mari kita tambahkan ini ke gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


Dengan menggunakan geometri, kita turunkan rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r$$
untuk jari-jari tersebut. Kita dapat memeriksa dengan Maxima apakah ini benar. Maxima hanya
akan memfaktorkannya jika kita kuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sebarang segitiga yang tidak sama sisi. Garis ini
merupakan garis pusat segitiga, dan melalui beberapa titik penting yang ditentukan dari
segitiga tersebut, antara lain ortosentrum (titik tinggi), pusat lingkaran luar, titik berat,
titik Exeter, dan pusat lingkaran sembilan titik segitiga.


Sebagai demonstrasi, kita hitung dan gambar garis Euler pada sebuah segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita gunakan definisi yang
terlihat dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek-objek geometri, kita siapkan area gambar, dan tambahkan titik-titik
ke dalamnya. Semua gambar objek geometri ditambahkan ke gambar yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


Berikut luas segitiga, menggunakan rumus determinan. Tentu saja, kita harus
mengambil nilai mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


Kita dapat menghitung koefisien-koefisien sisi c.


\>c &= lineThrough(A,B)


     
                                            [- 1, 3, - 2]
     

Dan juga mendapatkan rumus untuk garis ini.


\>$getLineEquation(c,x,y)


Untuk bentuk Hesse, kita perlu menentukan sebuah titik, sehingga titik tersebut
berada pada sisi positif bentuk Hesse. Memasukkan titik tersebut menghasilkan
jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


Sekarang kita hitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)

\>O &= getCircleCenter(LL); $O


Gambar lingkaran dan pusatnya. Cu dan U bersifat simbolik. Kita evaluasi
ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


Kita dapat menghitung perpotongan garis-garis tinggi pada ABC (ortosentrum)
secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


Sekarang kita dapat menghitung garis Euler segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


Tambahkan ke gambar kita.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


Titik berat seharusnya berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]

\>plotPoint(M(),"M"): // titik berat


Teori mengatakan MH=2*MO. Kita perlu menyederhanakan dengan radcan untuk mendapatkannya.


\>$distance(M,H)/distance(M,O)|radcan


Fungsi-fungsi geometri ini juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


     60Â°15'18.43''

Persamaan untuk pusat lingkaran dalam tidak terlalu bagus (rumit).


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r

\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke gambar.


\>color(5); plotCircle(LD()):


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


Ini seharusnya berupa suatu fungsi, tetapi solver bawaan Maxima hanya dapat
menemukan solusinya jika persamaan tersebut dikuadratkan. Akibatnya, kita
mendapatkan solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


     
             [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
     

Solusi pertama adalah


maxima: akar[1]


Menambahkan solusi pertama ke gambar menunjukkan bahwa itu memang lintasan yang kita cari.
Teori mengatakan bahwa itu adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas

\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 

\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi dari ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions",
Wildberger mengusulkan untuk mengganti pengertian klasik jarak dan sudut dengan quadrance
dan spread. Dengan keduanya, memang mungkin menghindari fungsi trigonometri pada banyak
contoh, dan tetap "rasional".


Berikut ini, saya memperkenalkan konsep-konsepnya dan menyelesaikan beberapa masalah. Saya
menggunakan perhitungan simbolik Maxima di sini, yang menyembunyikan keunggulan utama
trigonometri rasional, yaitu bahwa perhitungannya dapat dilakukan hanya dengan kertas dan
pensil. Anda dipersilakan memeriksa hasilnya tanpa komputer.


Intinya adalah bahwa perhitungan rasional simbolik sering menghasilkan hasil yang sederhana.
Sebaliknya, trigonometri klasik menghasilkan hasil trigonometri yang rumit, yang hanya
dapat dievaluasi menjadi hampiran numerik.


\>load geometry;


Sebagai pengenalan pertama, kita gunakan segitiga siku-siku dengan
perbandingan Mesir yang terkenal, yaitu 3, 4 dan 5. Perintah-perintah berikut adalah
perintah Euler untuk menggambar geometri bidang yang terdapat di dalam file Euler
"geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


Tentu saja,


$$\sin(w_a)=\frac{a}{c},$$
dengan wa adalah sudut di A. Cara biasa untuk menghitung sudut ini adalah dengan mengambil
invers fungsi sinus. Hasilnya adalah sudut yang "tidak enak dicerna", yang hanya bisa
dicetak secara hampiran.


\>wa := arcsin(3/5); degprint(wa)


     36Â°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Pengertian pertama dalam trigonometri rasional adalah quadrance, yang menggantikan
jarak. Sebenarnya, quadrance hanyalah jarak yang dikuadratkan. Berikut ini,
a, b, dan c menyatakan quadrance dari sisi-sisi segitiga.


Teorema Pythagoras kemudian menjadi sekadar a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


     
                                               25 = 25
     

Pengertian kedua dalam trigonometri rasional adalah spread. Spread mengukur
besar bukaan antara dua garis. Nilainya 0 jika kedua garis sejajar, dan 1 jika kedua garis
saling tegak lurus. Spread adalah kuadrat dari sinus sudut antara kedua garis.


Spread dari garis AB dan AC pada gambar di atas didefinisikan sebagai


$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$
dengan a dan c adalah quadrance dari sebarang segitiga siku-siku dengan satu titik sudut di A.


\>sa &= a/c; $sa


Tentu saja ini lebih mudah dihitung daripada sudutnya. Tetapi Anda kehilangan
sifat bahwa sudut-sudut dapat dijumlahkan dengan mudah.


Tentu saja, kita dapat mengubah nilai hampiran sudut wa menjadi
spread, dan mencetaknya sebagai pecahan.


\>fracprint(sin(wa)^2)


     9/25

Hukum cosinus pada trigonometri klasik diterjemahkan menjadi "hukum silang" (cross law)
berikut.


$$(c+b-a)^2 = 4 b c \, (1-s_a)$$
Di sini a, b, dan c adalah quadrance dari sisi-sisi segitiga, dan sa adalah spread di
titik sudut A. Sisi a, seperti biasa, berhadapan dengan titik sudut A.


Hukum-hukum ini sudah diimplementasikan di dalam file geometry.e yang kita muat ke Euler.


\>$crosslaw(aa,bb,cc,saa)


Pada kasus kita, diperoleh


\>$crosslaw(a,b,c,sa)


Mari kita gunakan crosslaw ini untuk mencari spread di A. Untuk itu, kita
buat crosslaw untuk quadrance a, b, dan c, lalu selesaikan untuk
spread sa yang belum diketahui.


Anda dapat melakukannya dengan mudah secara manual, tetapi saya menggunakan Maxima. Tentu saja, kita mendapatkan
hasil yang sudah kita punya sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


Kita sudah tahu ini. Definisi spread adalah kasus khusus dari
crosslaw.


Kita juga dapat menyelesaikan ini untuk a,b,c umum. Hasilnya adalah rumus
yang menghitung spread suatu sudut dalam segitiga jika diketahui
quadrance dari ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


Kita dapat membuat fungsi dari hasil tersebut. Fungsi seperti itu sudah didefinisikan di dalam file
geometry.e milik Euler.


\>$spread(a,b,c)


Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut suatu segitiga dengan sisi


$$a, \quad a, \quad \frac{4a}{7}$$
Hasilnya rasional, yang tidak mudah diperoleh jika kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


Ini adalah sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


     67Â°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Dengan Pythagoras, mudah menghitung jarak antara dua
titik. Pertama-tama saya gunakan fungsi distance dari file Euler untuk
geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


Euler juga memiliki fungsi untuk menghitung quadrance antara dua
titik.


Pada contoh berikut, karena c+b bukan a, segitiga tersebut bukan
segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


Pertama, mari kita hitung sudut tradisionalnya. Fungsi computeAngle menggunakan cara biasa
berdasarkan hasil kali titik (dot product) dua vektor. Hasilnya berupa hampiran bilangan titik mengambang.


$$A=&lt;1,2&gt;\quad B=&lt;4,3&gt;,\quad C=&lt;0,4&gt;$$
$$\mathbf{a}=C-B=&lt;-4,1&gt;,\quad \mathbf{c}=A-B=&lt;-3,-1&gt;,\quad \beta=\angle ABC$$
$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$
$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$
\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


     32.4711922908

Dengan kertas dan pensil, kita dapat melakukan hal yang sama menggunakan hukum silang. Kita
masukkan quadrance a, b, dan c ke dalam hukum silang lalu selesaikan untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


Itulah yang dilakukan oleh fungsi spread yang didefinisikan di "geometry.e".


\>sb &= spread(b,a,c); $sb


Maxima mendapatkan hasil yang sama menggunakan trigonometri biasa, jika kita memaksanya.
Maxima menyelesaikan suku sin(arccos(...)) menjadi hasil pecahan.
Kebanyakan mahasiswa tidak bisa melakukan ini.


\>$sin(computeAngle(A,B,C))^2


Setelah kita punya spread di B, kita dapat menghitung tinggi ha pada sisi a. Ingat bahwa


$$s_b=\frac{h_a}{c}$$
menurut definisi.


\>ha &= c\*sb; $ha


Gambar berikut dibuat dengan program geometri C.a.R., yang dapat
menggambar quadrance dan spread.


image: (20) Rational_Geometry_CaR.png


Menurut definisi, panjang ha adalah akar kuadrat dari quadrance-nya.


\>$sqrt(ha)


Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita
sedang berurusan dengan quadrance!


\>$sqrt(ha)\*sqrt(a)/2


Rumus determinan biasa menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung spread di B untuk segitiga dengan sisi a, b, dan
c. Kemudian kita hitung luas kuadratnya (disebut "quadrea"?), faktorkan dengan
Maxima, dan kita mendapatkan rumus Heron yang terkenal.


Memang, ini sulit dilakukan dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


## Aturan Triple Spread

Kekurangan spread adalah bahwa spread tidak lagi dijumlahkan begitu saja seperti sudut.


Namun, ketiga spread dari sebuah segitiga memenuhi aturan "triple spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


Aturan ini berlaku untuk sebarang tiga sudut yang jumlahnya 180Â°.


$$\alpha+\beta+\gamma=\pi$$
Karena spread dari


$$\alpha, \pi-\alpha$$
sama, aturan triple spread juga benar jika


$$\alpha+\beta=\gamma$$
Karena spread dari sudut negatif sama dengan spread sudut positifnya, aturan triple spread juga berlaku jika


$$\alpha+\beta+\gamma=0$$
Sebagai contoh, kita dapat menghitung spread sudut 60Â°. Hasilnya 3/4. Namun, persamaannya memiliki
solusi kedua, yaitu ketika semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


Spread sudut 90Â° jelas 1. Jika dua sudut berjumlah 90Â°, spread keduanya
memenuhi persamaan triple spread dengan a,b,1. Dari perhitungan berikut
kita mendapatkan a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


Karena spread dari 180Â°-t sama dengan spread dari t, rumus triple
spread juga berlaku jika satu sudut adalah jumlah atau selisih dari
dua sudut lainnya.


Jadi kita dapat mencari spread dari sudut rangkap. Perhatikan bahwa
lagi-lagi ada dua solusi. Kita jadikan ini sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


     
                                            - 4 (a - 1) a
     

## Garis Bagi Sudut

Ini adalah situasi yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Mari kita hitung panjang garis bagi sudut di A. Tetapi kita ingin
menyelesaikannya untuk a,b,c umum.


\>&remvalue(a,b,c);


Jadi pertama kita hitung spread dari sudut yang dibagi dua di A, menggunakan
rumus triple spread.


Masalah pada rumus ini muncul lagi. Rumus ini memiliki dua solusi. Kita
harus memilih yang benar. Solusi lainnya berkaitan dengan sudut
yang dibagi dua 180Â°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


Mari kita periksa untuk segitiga siku-siku Mesir.


\>$sa2 with [a=3^2,b=4^2]


Kita dapat mencetak sudutnya di Euler, setelah mengubah spread menjadi
radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


     18Â°26'5.82''

Titik P adalah perpotongan garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


     [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


Mari kita periksa sudut-sudutnya pada contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


     0.321750554397
     0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita gunakan teorema sinus pada segitiga APC. Teorema ini menyatakan bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$
berlaku pada sebarang segitiga. Jika dikuadratkan, teorema ini menjadi apa yang disebut "hukum spread"


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$
dengan a,b,c menyatakan quadrance.


Karena spread CPA adalah 1-sa2, dari hukum tersebut kita peroleh bisa/1=b/(1-sa2) sehingga dapat menghitung bisa
(quadrance dari garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


     4.21637021356
     4.21637021356

Kita juga dapat menghitung P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


Nilainya sama dengan yang kita peroleh dengan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


     1.33333333333

## Sudut Tali Busur (Chord Angle)

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


Kita dapat menggunakan Maxima untuk menyelesaikan rumus triple spread untuk sudut-sudut di
pusat O terhadap r. Dengan demikian kita mendapatkan rumus untuk kuadrat jari-jari
lingkaran luar (pericircle) dalam quadrance sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa nol kompleks, yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A,B,C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


     1

Faktanya, spread CBA hanya bergantung pada b dan c. Inilah teorema
sudut tali busur (chord angle theorem).


\>$spread(b,a,c)\*rabc | ratsimp


Sebenarnya spread tersebut adalah b/(4r), dan kita lihat bahwa sudut keliling
yang menghadap tali busur b adalah setengah dari sudut pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang menetapkan, untuk sebuah titik M pada bidang, jarak AM antara sebuah titik
tetap A dan M, memiliki garis-garis tingkat (level lines) yang cukup sederhana: lingkaran-lingkaran
berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


Tentu saja nilai minimum 0 dicapai di A.


## Dua titik

Sekarang kita lihat fungsi MA+MB dengan A dan B adalah dua titik (tetap). Ini adalah
"fakta yang sudah terkenal" bahwa kurva-kurva tingkatnya berupa elips, dengan titik fokus A dan B; kecuali
nilai minimum AB yang konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


## Tiga titik

Sekarang keadaan menjadi kurang sederhana: Sedikit kurang terkenal bahwa MA+MB+MC mencapai nilai
minimumnya di satu titik pada bidang, tetapi menentukannya tidak sesederhana itu:


1) Jika salah satu sudut segitiga ABC lebih dari 120Â° (misalnya di A), maka minimum
dicapai tepat di titik tersebut (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


2) Tetapi jika semua sudut segitiga ABC kurang dari 120Â°,
minimumnya berada di sebuah titik F di bagian dalam segitiga, yaitu satu-satunya
titik yang "melihat" sisi-sisi ABC dengan sudut yang sama (yaitu masing-masing 120Â°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


Merupakan kegiatan yang menarik untuk mewujudkan gambar di atas dengan perangkat lunak geometri;
misalnya, saya tahu sebuah perangkat lunak yang ditulis dalam Java yang memiliki instruksi "garis kontur"...


Semua hal di atas ditemukan oleh seorang hakim Prancis bernama Pierre de Fermat; ia menulis
surat kepada para amatir lainnya seperti pastor Marin Mersenne dan Blaise Pascal yang bekerja
di bagian pajak penghasilan. Jadi titik unik F sehingga FA+FB+FC minimal, disebut titik
Fermat dari segitiga tersebut. Tetapi tampaknya beberapa tahun sebelumnya, orang Italia Torricelli
telah menemukan titik ini lebih dulu daripada Fermat! Bagaimanapun, tradisinya adalah menandai titik ini dengan F...


## Empat titik

Langkah berikutnya adalah menambahkan titik keempat D dan mencoba meminimalkan MA+MB+MC+MD; misalkan
Anda adalah operator TV kabel dan ingin mencari di ladang mana Anda harus memasang antena
agar dapat melayani empat desa dengan panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


Masih ada nilai minimum dan nilai itu dicapai bukan di salah satu titik sudut A,
B, C maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


     [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat titik optimalnya
rasional atau mendekati rasional...


Sekarang jika ABCD adalah persegi, kita harapkan titik optimalnya adalah
pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika Povray sudah terpasang, dan pvengine.exe berada di
path program.


Pertama kita hitung jari-jari bola-bola tersebut.


Jika Anda melihat gambar di bawah, Anda akan melihat bahwa kita membutuhkan dua lingkaran yang menyinggung dua garis
yang membentuk kerucut, dan satu garis yang membentuk bidang yang memotong kerucut.


Kita gunakan file geometry.e milik Euler untuk ini.


\>load geometry;


Pertama dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


     
                                             [- a, 1, 0]
     

\>g2 &= lineThrough([0,0],[-1,a])


     
                                            [- a, - 1, 0]
     

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


     
                                             [- 1, 2, 1]
     

Kita gambar semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


Sekarang kita ambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


     
                                                [0, u]
     

Hitung jaraknya ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


Dan cari pusat kedua lingkaran, yaitu ketika jarak-jaraknya
sama.


\>sol &= solve(d1^2=d^2,u); $sol


Ada dua solusi.


Kita evaluasi solusi-solusi simbolik tersebut, dan temukan kedua pusat, serta kedua
jarak (jari-jari).


\>u := sol()


     [0.333333,  1]

\>dd := d()


     [0.149071,  0.447214]

Gambar lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


## Gambar dengan Povray

Selanjutnya kita gambar semuanya dengan Povray. Perhatikan bahwa Anda dapat mengubah perintah apa pun pada
rangkaian perintah Povray berikut, lalu jalankan ulang semua perintah dengan Shift-Return.


Pertama kita muat fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


     C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur adegan (scene) dengan semestinya.


\>povstart(zoom=11,center=[0,0,0.5],height=10Â°,angle=140Â°);


Selanjutnya kita tuliskan kedua bola ke file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat bidang yang dibatasi pada kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran-lingkaran, yaitu tempat bola-bola menyinggung
kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola-bola menyinggung bidang.
Titik-titik ini adalah fokus-fokus elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita hitung perpotongan P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu, di tempat bola-bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


Untuk mendapatkan Anaglyph dari gambar ini, kita perlu memasukkan semuanya ke dalam sebuah
fungsi scene. Fungsi ini akan digunakan dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/cyan untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10Â°,angle=140Â°);


# Contoh 8: Geometri Bumi

Pada notebook ini, kita ingin melakukan beberapa perhitungan bola (sferis). Fungsi-fungsinya terdapat di dalam
file "spherical.e" di folder examples. Kita perlu memuat file tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita gunakan vektor dengan dua koordinat dalam radian (utara dan
timur, nilai negatif untuk selatan dan barat). Berikut adalah koordinat Kampus
FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


     [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


     S 7Â°46.467' E 110Â°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


     S 7Â°34.333' E 110Â°49.683'
     S 6Â°59.050' E 110Â°24.533'

Pertama kita hitung vektor dari satu titik ke titik lainnya pada bola ideal. Vektor ini adalah
[arah (heading), jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan dengan
jari-jari bumi pada lintang 7Â°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7Â°)-\>km // perkiraan jarak FMIPA-Solo


     65Â°20'26.60''
     53.8945384608

Ini adalah hampiran yang baik. Rutin-rutin berikut menggunakan hampiran yang bahkan lebih
baik. Pada jarak sependek ini hasilnya hampir
sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


     88.0114026318 km

Ada fungsi untuk arah (heading), yang memperhitungkan bentuk elips
bumi. Sekali lagi, kita cetak dengan cara yang lebih lengkap.


\>sdegprint(esdir(FMIPA,Solo))


          65.34Â°

Jumlah sudut suatu segitiga melebihi 180Â° pada bola.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


     180Â°0'10.77''

Ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk segitiga kecil,
hasilnya tidak akurat karena galat pengurangan pada
asum-pi.


\>(asum-pi)\*rearth(48Â°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


     2123.67056312 km^2

Ada fungsi untuk ini, yang menggunakan lintang rata-rata dari
segitiga untuk menghitung jari-jari bumi, dan menangani galat
pembulatan untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


     2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor berisi arah
(heading) dan jarak, keduanya dalam radian. Untuk mendapatkan vektor, kita gunakan svector. Untuk
menambahkan vektor ke sebuah posisi, kita gunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


     S 7Â°34.333' E 110Â°49.683'
     S 7Â°34.333' E 110Â°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Hal yang sama pada bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


     S 7Â°34.333' E 110Â°49.683'
     S 7Â°34.333' E 110Â°49.683'

Mari kita beralih ke contoh yang lebih besar, Tugu Jogja dan Monas Jakarta (menggunakan Google Earth
untuk mencari koordinatnya).


\>Tugu=[-7.7833Â°,110.3661Â°]; Monas=[-6.175Â°,106.811944Â°];

\>sposprint(Tugu), sposprint(Monas)


     S 7Â°46.998' E 110Â°21.966'
     S 6Â°10.500' E 106Â°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan hampiran
yang baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


     431.565659488 km

Arahnya (heading) sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


     294Â°17'2.85''

Namun, kita tidak lagi mendapatkan posisi tujuan yang tepat, jika kita menambahkan
arah dan jarak ke posisi semula. Hal ini terjadi karena kita tidak
menghitung fungsi inversnya secara eksak, melainkan memakai hampiran
jari-jari bumi sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


     S 6Â°10.500' E 106Â°48.717'

Galatnya tidak besar, kok.


\>sposprint(Monas),


     S 6Â°10.500' E 106Â°48.717'

Tentu saja, kita tidak bisa berlayar dengan arah yang sama dari satu tujuan
ke tujuan lain, jika kita ingin menempuh jalur terpendek. Bayangkan Anda terbang ke arah timur laut (NE)
mulai dari sebarang titik di bumi. Maka Anda akan berputar spiral menuju kutub
utara. Lingkaran besar tidak mengikuti arah (heading) yang konstan!


Perhitungan berikut menunjukkan bahwa kita melenceng jauh dari tujuan yang benar,
jika kita menggunakan arah yang sama sepanjang perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh jarak, menggunakan arah ke Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya melenceng jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


     S 6Â°11.250' E 106Â°48.372'
          1.529km

Sebagai contoh lain, mari kita ambil dua titik di bumi pada lintang yang sama.


\>P1=[30Â°,10Â°]; P2=[30Â°,50Â°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran lintang 30Â°,
melainkan jalur yang lebih pendek yang berawal 10Â° lebih ke utara di P1.


\>sdegprint(esdir(P1,P2))


          79.69Â°

Tetapi, jika kita mengikuti pembacaan kompas ini, kita akan berputar spiral menuju kutub
utara! Jadi kita harus menyesuaikan arah di sepanjang jalan. Untuk keperluan kasar,
kita sesuaikan pada setiap 1/10 dari total jarak.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


          79.69Â°
          81.67Â°
          83.71Â°
          85.78Â°
          87.89Â°
          90.00Â°
          92.12Â°
          94.22Â°
          96.29Â°
          98.33Â°

Jaraknya tidak tepat, karena kita menambahkan sedikit galat, jika kita
mengikuti arah yang sama terlalu lama.


\>skmprint(esdist(p,P2))


          0.203km

Kita mendapatkan hampiran yang baik, jika kita menyesuaikan arah kita setiap 1/100 dari total jarak
dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


          0.000km

Untuk keperluan navigasi, kita dapat memperoleh barisan posisi GPS sepanjang lingkaran besar
menuju Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


     S 7Â°46.998' E 110Â°21.966'
     S 7Â°37.422' E 110Â°0.573'
     S 7Â°27.829' E 109Â°39.196'
     S 7Â°18.219' E 109Â°17.834'
     S 7Â°8.592' E 108Â°56.488'
     S 6Â°58.948' E 108Â°35.157'
     S 6Â°49.289' E 108Â°13.841'
     S 6Â°39.614' E 107Â°52.539'
     S 6Â°29.924' E 107Â°31.251'
     S 6Â°20.219' E 107Â°9.977'
     S 6Â°10.500' E 106Â°48.717'

Kita tulis sebuah fungsi yang menggambar bumi, kedua posisi, dan
posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


Atau gunakan plot3d untuk mendapatkan tampilan anaglyph-nya. Ini terlihat sangat keren
dengan kacamata merah/cyan.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke


titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n),
r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang
* melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


- Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya


merupakan garis singgung lingkaran yang sama yakni lingkaran dalam
segi-4 tersebut).


- Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis
bagi sudutnya bertemu di satu titik.


- Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


- Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung
apabila hasil kali


panjang sisi-sisi yang berhadapan sama.




4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat


ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang
jumlah jarak ke P dan


ke Q selalu sama (konstan).




5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


# Bagian B: Latihan Akhir

## Latihan 1: Segi-n beraturan

Fungsi berikut menghasilkan matriks berukuran n x 2 berisi titik-titik
sudut segi-n beraturan dengan pusat O dan jari-jari lingkaran luar r.
Untuk n ganjil, satu titik sudut ada di atas; untuk n genap, dua titik
ada di kanan dan kiri (lurus dengan pusat).


\>function segin (O,n,r) ...


     if mod(n,2)==0 then t0=0; else t0=pi/2; endif;
     t=t0+(0:n-1)*2*pi/n;
     x=O[1]+r*cos(t); y=O[2]+r*sin(t);
     return (x_y)';
    endfunction
</pre>
Fungsi untuk menggambarnya.


\>function gambarsegin (O,n,r) ...


     V=segin(O,n,r);
     setPlotRange(1.5*r);
     plotCircle(circleWithCenter(O,r),"");
     plotPoint(O,"O");
     loop 1 to n; plotSegment(V[#],V[mod(#,n)+1],""); end;
    endfunction
</pre>
Coba untuk segi-5 (pentagon) dengan pusat [0,0] dan r=3.


\>gambarsegin([0,0],5,3):


Coba untuk segi-6, segi-7, dan seterusnya.


\>gambarsegin([0,0],6,3):

\>gambarsegin([0,0],7,3):


Catatan: aku belum bisa menjalankan fungsi ini di EMT. Kalau muncul pesan galat
(misalnya soal V[#] atau plotSegment), kirim pesannya ke aku supaya kuperbaiki.


## Latihan 2: Parabola melalui 3 titik

Misalkan titiknya (-2,1), (1,-2), dan (3,4). Persamaan: y=ax^2+bx+c.
Substitusi tiap titik menghasilkan SPL 3x3.


\>M=[4,-2,1; 1,1,1; 9,3,1]; yy=[1;-2;4];

\>abc=M\\yy


Hasil yang diharapkan: a=0.8, b=-0.2, c=-2.6 (yaitu y=0.8x^2-0.2x-2.6).


\>a=abc[1]; b=abc[2]; c=abc[3];

\>plot2d("a\*x^2+b\*x+c",xmin=-4,xmax=5):

\>plot2d([-2,1,3],[1,-2,4],points=1,add=1):


Versi simbolik dengan Maxima (opsional):


\>&solve([4\*aa-2\*bb+cc=1,aa+bb+cc=-2,9\*aa+3\*bb+cc=4],[aa,bb,cc])


## Latihan 3: Segi-4 garis singgung

Contoh yang segi-4 garis singgung (layang-layang):


\>A=[-2,0]; B=[0,2]; C=[4,0]; D=[0,-2];

\>setPlotRange(-3,5,-3,3);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");


Empat garis bagi sudut (di A, B, C, D).


\>gA=angleBisector(D,A,B); gB=angleBisector(A,B,C);

\>gC=angleBisector(B,C,D); gD=angleBisector(C,D,A);


Titik potong pasangan garis bagi yang bersebelahan. Kalau semuanya sama,
keempat garis bagi bertemu di satu titik.


\>I1=lineIntersection(gA,gB), I2=lineIntersection(gB,gC), I3=lineIntersection(gC,gD), I4=lineIntersection(gD,gA)


Hasil yang diharapkan: semuanya sekitar [0.324555, 0].
Jari-jari lingkaran dalam dan gambarnya:


\>rr=distance(I1,projectToLine(I1,lineThrough(A,B)))


Hasil yang diharapkan: sekitar 1.6437.


\>color(5); plotCircle(circleWithCenter(I1,rr),"Lingkaran dalam"); color(1):


Uji syarat: jumlah sisi berhadapan harus sama (teorema Pitot).


\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A)


Hasil yang diharapkan: keduanya 7.30056.


Contoh yang BUKAN segi-4 garis singgung: A=[0,0], B=[5,0], C=[4,3], D=[0,4].


\>A=[0,0]; B=[5,0]; C=[4,3]; D=[0,4];

\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A)


Hasil yang diharapkan: 9.1231 dan 7.1623 (tidak sama), jadi bukan segi-4 garis
singgung. Garis-garis baginya juga tidak bertemu di satu titik; cek dengan
cara yang sama seperti di atas.


Bukti singkat syarat tersebut (arah "jika garis singgung maka sisi berhadapan
jumlahnya sama"): dari satu titik sudut, dua garis singgung ke lingkaran dalam
sama panjang. Misal panjang garis singgung dari A, B, C, D berturut-turut
p, q, r, s. Maka AB=p+q, BC=q+r, CD=r+s, DA=s+p. Jadi AB+CD=p+q+r+s=BC+DA.
Arah sebaliknya juga benar untuk segi-4 cembung, tetapi buktinya lebih panjang
dan tidak kutulis di sini.


## Latihan 4: Elips dengan fokus P dan Q

Elips: himpunan titik T dengan |TP|+|TQ|=2a (konstan). Misalkan P=[-1,-1],
Q=[3,1], dan jumlah jarak 2a = 8.


\>P=[-1,-1]; Q=[3,1]; s2=8;

\>M=(P+Q)/2; a=s2/2; c=distance(P,Q)/2; b=sqrt(a^2-c^2);

\>u=(Q-P)/distance(P,Q); v=[-u[2],u[1]];

\>t=linspace(0,2\*pi,200);

\>x=M[1]+a\*cos(t)\*u[1]+b\*sin(t)\*v[1]; y=M[2]+a\*cos(t)\*u[2]+b\*sin(t)\*v[2];

\>plot2d(x,y,square=1):

\>plot2d([P[1],Q[1]],[P[2],Q[2]],points=1,add=1):


Hasil yang diharapkan: c=2.236, b=3.3166.
Pemeriksaan: ambil titik sebarang di elips, jumlah jaraknya ke P dan Q harus 8.


\>T=M+a\*cos(1)\*u+b\*sin(1)\*v; distance(T,P)+distance(T,Q)


## Latihan 5: Hiperbola dengan fokus P dan Q

Hiperbola: himpunan titik T dengan | |TP|-|TQ| | = 2a (konstan), dan syaratnya
a &lt; c dengan c=|PQ|/2. Misalkan P=[-1,-1], Q=[3,1], dan selisih jarak 2a = 2.
(Catatan: kalimat soal nomor 5 di notebook asli menulis "ellips", tetapi
yang dimaksud jelas hiperbola karena kata kuncinya "selisih".)


\>P=[-1,-1]; Q=[3,1]; M=(P+Q)/2; a=1; c=distance(P,Q)/2; b=sqrt(c^2-a^2);

\>u=(Q-P)/distance(P,Q); v=[-u[2],u[1]];

\>t=linspace(-2,2,200);


Cabang kanan (dekat Q) dan cabang kiri (dekat P).


\>x1=M[1]+a\*cosh(t)\*u[1]+b\*sinh(t)\*v[1]; y1=M[2]+a\*cosh(t)\*u[2]+b\*sinh(t)\*v[2];

\>x2=M[1]-a\*cosh(t)\*u[1]+b\*sinh(t)\*v[1]; y2=M[2]-a\*cosh(t)\*u[2]+b\*sinh(t)\*v[2];

\>plot2d(x1,y1,xmin=-10,xmax=12,ymin=-10,ymax=10);

\>plot2d(x2,y2,add=1);

\>plot2d([P[1],Q[1]],[P[2],Q[2]],points=1,add=1):


    * Contoh 2: Geometri Smbolik
    
    Kita dapat menghitung geometri secara eksak dan simbolik menggunakan Maxima.
    
    File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak lagi) di dalam Maxima. Namun, sekarang kita dapat menggunakan perhitungan simbolik.

Hasil yang diharapkan: c=2.236, b=2.
Pemeriksaan: selisih jarak titik di cabang kanan ke P dan Q harus 2.


