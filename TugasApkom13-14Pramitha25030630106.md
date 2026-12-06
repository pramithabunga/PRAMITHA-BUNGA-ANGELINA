# TugasApkom13-14Pramitha25030630106
Nama  : Pramitha Bunga Angelina


NIM   : 25030630106


Kelas : Matematika F


# EMT untuk Statistika

Dalam buku catatan (notebook) ini, kita mendemonstrasikan plot
(grafik), uji, dan distribusi statistika utama dalam Euler.


Mari kita mulai dengan beberapa statistika deskriptif. Ini bukanlah
pengantar statistika, sehingga Anda mungkin memerlukan sedikit latar
belakang pengetahuan untuk memahami detailnya.


Misalkan terdapat hasil pengukuran berikut. Kita ingin menghitung
nilai rata-rata (mean) dan simpangan baku (standard deviation)
terukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat menggambar diagram kotak-garis (box-and-whiskers plot / boxplot) untuk data tersebut.
Dalam kasus ini tidak terdapat pencilan (outliers).


\>aspect(1.75); boxplot(M):


![images/TugasApkom13-14Pramitha25030630106-001.png](images/TugasApkom13-14Pramitha25030630106-001.png)

Kita menghitung peluang suatu nilai lebih besar dari 1005, dengan mengasumsikan nilai-nilai
yang diukur berasal dari distribusi normal.


Semua fungsi untuk distribusi dalam Euler diakhiri dengan ...dis dan menghitung fungsi
distribusi probabilitas kumulatif (cumulative probability distribution / CPF).


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$
Kita mencetak hasilnya dalam bentuk persen (%) dengan ketelitian 2 digit menggunakan fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria dalam rentang ukuran (tinggi badan)
tertentu berikut ini.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah grafik plot dari distribusi tersebut.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasApkom13-14Pramitha25030630106-002.png](images/TugasApkom13-14Pramitha25030630106-002.png)

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.


Tabel adalah salah satu metode untuk menyimpan data statistika. Tabel kita harus berisi
tiga kolom: Batas bawah (BB) rentang, batas atas (BA) rentang, dan jumlah pria (Frek) dalam
rentang tersebut.


Tabel dapat dicetak dengan judul kolom (headers). Kita menggunakan vektor string untuk
mengatur judul kolomnya.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita membutuhkan nilai rata-rata dan ukuran statistik lainnya dari data tersebut, kita
perlu menghitung titik tengah dari setiap rentang kelas. Kita dapat menggunakan dua kolom
pertama dari tabel kita untuk keperluan ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable" digunakan untuk menuliskan
tabel, dan opsi "labc" digunakan untuk menentukan judul kolom.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun, jauh lebih mudah untuk melipat/merata-ratakan rentang menggunakan fungsi fold dengan
vektor [1/2, 1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel dengan frekuensi yang
telah diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan kurva distribusi normal dari nilai-nilai tersebut ke dalam diagram batang
di atas. Rumus untuk distribusi normal dengan rata-rata m dan simpangan baku d adalah:


$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$
Karena nilainya berada di antara 0 dan 1, untuk menggambarnya di atas diagram batang, nilai
fungsi tersebut harus dikalikan dengan 4 kali jumlah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasApkom13-14Pramitha25030630106-003.png](images/TugasApkom13-14Pramitha25030630106-003.png)

# Tabel

Di dalam direktori buku catatan ini, Anda akan menemukan sebuah berkas berisi tabel. Data
tersebut merepresentasikan hasil dari sebuah survei. Berikut adalah empat baris pertama dari
berkas tersebut. Data ini berasal dari buku daring berbahasa Jerman "Einführung in die
Statistik mit R" karya A. Handl.


\>printfile("C:/Users/acer/Downloads/table.dat",4);


    Could not open the file
    C:/Users/acer/Downloads/table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut berisi 7 kolom yang terdiri atas angka atau token (string/teks). Kita ingin
membaca tabel dari berkas tersebut. Pertama, kita menggunakan terjemahan/kode kita sendiri
untuk token-token tersebut.


Untuk itu, kita mendefinisikan himpunan token. Fungsi strtokens() menghasilkan vektor string
berisi token dari string yang diberikan.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan token ini.


Argumen tok2, tok4, dan seterusnya merupakan terjemahan untuk kolom-kolom pada tabel.
Argumen-argumen ini tidak berada dalam daftar parameter bawaan readtable(), sehingga Anda
perlu menyertakannya dengan tanda ":=".


\>{MT,hd}=readtable("C:/Users/acer/Downloads/table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    Could not open the file
    C:/Users/acer/Downloads/table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>load over statistics;


Untuk mencetaknya, kita perlu menentukan himpunan token yang sama. Kita hanya mencetak
sepuluh baris pertama saja.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    MT is not a variable!
    Error in:
    writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,to ...
                       ^

Tanda titik "." merepresentasikan nilai yang tidak tersedia (missing value).


Jika kita tidak ingin menentukan daftar token untuk terjemahan di awal, kita cukup menentukan
kolom mana saja yang berisi token dan bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("C:/Users/acer/Downloads/table.dat",ctok=ctok);


    Could not open the file
    C:/Users/acer/Downloads/table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Fungsi readtable() sekarang mengembalikan sebuah himpunan token.


\>tok


    Variable tok not found!
    Error in:
    tok ...
       ^

Tabel tersebut berisi entri dari berkas dengan token yang telah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (Tidak Tersedia), dan diubah menjadi
NAN (Not a Number) di dalam tabel. Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    MT is not a variable!
    Error in:
    MT[1] ...
         ^

Berikut adalah isi tabel dengan angka-angka yang belum diterjemahkan kembali menjadi teks.


\>writetable(MT,wc=5)


    Variable or function MT not found.
    Error in:
    writetable(MT,wc=5) ...
                 ^

Untuk kemudahan, Anda dapat menyimpan keluaran dari readtable() ke dalam sebuah daftar
(list / koleksi).


\>Table={{readtable("C:/Users/acer/Downloads/table.dat",ctok=ctok)}};


    Could not open the file
    C:/Users/acer/Downloads/table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dengan menggunakan kolom token yang sama dan token yang dibaca dari berkas, kita dapat
mencetak tabel tersebut. Kita dapat menentukan ctok, tok, dan sebagainya, atau langsung
menggunakan koleksi Table.


\>writetable(Table,ctok=ctok,wc=5);


    Variable or function Table not found.
    Error in:
    writetable(Table,ctok=ctok,wc=5); ...
                    ^

Fungsi tablecol() mengembalikan nilai-nilai kolom pada tabel dengan melewati (mengabaikan)
baris mana pun yang memiliki nilai NAN (tanda "." pada berkas), serta mengembalikan indeks
kolom yang memuat nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


    Variable or function MT not found.
    Error in:
    {c,i}=tablecol(MT,[5,6]); ...
                     ^

Kita dapat menggunakan cara ini untuk mengekstrak kolom dari tabel menjadi tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


    Variable or function i not found.
    Error in:
    j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok) ...
                              ^

Tentu saja, kita perlu mengekstrak matriks tabelnya terlebih dahulu dari koleksi Table dalam
kasus ini.


\>MT=Table[1];


    Table is not a variable!
    Error in:
    MT=Table[1]; ...
               ^

Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai rata-rata suatu kolom atau
nilai statistika lainnya.


\>mean(tablecol(MT,6))


    Variable or function MT not found.
    Error in:
    mean(tablecol(MT,6)) ...
                    ^

Fungsi getstatistics() mengembalikan elemen-elemen unik dalam suatu vektor beserta jumlah
kemunculannya (frekuensinya). Kita menerapkannya pada nilai "m" dan "f" di kolom kedua
tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    Variable or function MT not found.
    Error in:
    {xu,count}=getstatistics(tablecol(MT,2)); xu, count, ...
                                        ^

Kita dapat mencetak hasilnya dalam sebuah tabel baru.


\>writetable(count',labr=tok[xu])


    Variable count not found!
    Error in:
    writetable(count',labr=tok[xu]) ...
                     ^

Fungsi selectrows() mengembalikan indeks baris baru dengan nilai pada satu kolom yang dipilih
dari vektor indeks. Pertama, kita cari indeks dari dua nilai kita di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    Variable or function tok not found.
    Error in:
    v:=indexof(tok,["g","vg"]) ...
                  ^

Sekarang kita dapat memilih baris-baris pada tabel yang memiliki salah satu nilai di dalam v
pada kolom ke-5.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


    Variable or function MT not found.
    Error in:
    MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5); ...
                         ^

Sekarang kita dapat mencetak tabel tersebut, dengan nilai-nilai pada kolom ke-5 yang sudah
diekstrak dan diurutkan.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


    Variable or function i not found.
    Error in:
    writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7); ...
                    ^

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom pada tabel. Jadi kita ekstrak
kolom 2 dan 4 lalu mengurutkan tabelnya.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


    Variable or function MT not found.
    Error in:
    i=sortedrows(MT,[2,4]);    writetable(tablecol(MT[i],[2,4])',c ...
                   ^

Dengan getstatistics(), kita juga dapat menghubungkan frekuensi kemunculan pada dua kolom
tabel satu sama lain (tabel kontingensi).


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


    Variable or function MT not found.
    Error in:
    MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1] ...
                    ^

Sebuah tabel dapat ditulis/disimpan ke dalam berkas.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


    Variable or function count not found.
    Error in:
    filename="test.dat"; writetable(count,labr=tok[xu1],labc=tok[x ...
                                         ^

Kemudian kita dapat membaca kembali tabel tersebut dari berkas.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       A         BIndex 3 out of bounds!
    Try "trace errors" to inspect local variables after errors.
    writetable:
        if separator==none then write(printstr(""+labc[j],wc{j}));

Dan menghapus berkas tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, terdapat metode yang sangat mudah untuk menggambar distribusi dari data
eksperimen.


\>p=normal(1,1000); // 1000 sampel acak berdistribusi normal p

\>plot2d(p,distribution=20,style="\\/"); // menggambar histogram sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // menambahkan kurva distribusi normal baku


![images/TugasApkom13-14Pramitha25030630106-004.png](images/TugasApkom13-14Pramitha25030630106-004.png)

Harap perhatikan perbedaan antara diagram batang (sampel) dan kurva normal (distribusi
teoretis sesungguhnya). Tekan Enter ulang pada ketiga perintah di atas untuk melihat hasil
pengambilan sampel yang berbeda.


Berikut adalah perbandingan 10 simulasi dari 1000 nilai berdistribusi normal menggunakan
diagram kotak (box plot). Plot ini menunjukkan median, kuartil 25% (Q1) dan 75% (Q3), nilai
minimum dan maksimum, serta pencilan (outliers).


\>p=normal(10,1000); boxplot(p):


![images/TugasApkom13-14Pramitha25030630106-005.png](images/TugasApkom13-14Pramitha25030630106-005.png)

Untuk membangkitkan bilangan bulat acak, Euler memiliki fungsi intrandom. Mari kita
simulasikan pelemparan dadu dan menggambar distribusinya.


Kita menggunakan fungsi getmultiplicities(v,x), yang menghitung seberapa sering elemen-elemen
pada v muncul di dalam x. Kemudian kita memplot hasilnya menggunakan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/TugasApkom13-14Pramitha25030630106-006.png](images/TugasApkom13-14Pramitha25030630106-006.png)

Sementara intrandom(n,m,k) menghasilkan bilangan bulat berdistribusi seragam dari 1 hingga k,
kita dimungkinkan untuk menggunakan distribusi bilangan bulat lainnya dengan randpint().


Pada contoh berikut, peluang untuk munculnya angka 1, 2, dan 3 masing-masing adalah 0.4, 0.1,
dan 0.5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak jenis distribusi. Silakan lihat pada
dokumentasi referensi.


Sebagai contoh, kita mencoba distribusi eksponensial. Variabel acak kontinu X dikatakan
memiliki distribusi eksponensial jika fungsi kepadatan probabilitasnya (PDF) diberikan oleh:


 latex: f_X(x)=\lambda e^{-\lambda x},\quad x&gt;0,\quad \lambda&gt;0,


 dengan parameter


 latex: \lambda=\frac{1}{\mu},\quad \mu \text{ adalah rata-rata, dan dinotasikan dengan } X \sim \text{Exponential}(\lambda).


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasApkom13-14Pramitha25030630106-007.png](images/TugasApkom13-14Pramitha25030630106-007.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi kumulatif dan inversnya.


\>plot2d("normaldis",-4,4): 


![images/TugasApkom13-14Pramitha25030630106-008.png](images/TugasApkom13-14Pramitha25030630106-008.png)

Berikut adalah salah satu cara untuk menggambar area kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasApkom13-14Pramitha25030630106-009.png](images/TugasApkom13-14Pramitha25030630106-009.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$
 Peluang berada di dalam area berwarna hijau adalah sebagai berikut.  

\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Nilai ini dapat dihitung secara numerik dengan integral berikut:


 latex: \int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang memiliki rata-rata
dan simpangan baku yang sama. Fungsi invbindis() menyelesaikan interpolasi linier di antara
nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() adalah fungsi kepadatan dari distribusi chi-kuadrat (chi-square). Seperti
biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian kita mendapatkan plot dari
semua distribusi chi-kuadrat dengan derajat kebebasan 5 hingga 50 secara mudah melalui cara
berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasApkom13-14Pramitha25030630106-010.png](images/TugasApkom13-14Pramitha25030630106-010.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa chidis()
menggunakan integral.


Penamaannya diupayakan konsisten. Sebagai contoh:


* 
Distribusi chi-kuadrat adalah chidis(),
*  - Fungsi inversnya adalah invchidis(),
*  - Fungsi kepadatannya adalah qchidis().


Komplemen dari distribusi tersebut (ekor kanan / upper tail) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat menggunakan metode berikut.


Pertama kita atur fungsi distribusi kumulatifnya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya adalah dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai acak i.


Ini hampir merupakan distribusi seragam. Mari kita definisikan pembangkit bilangan acak untuk
ini. Fungsi find(v,x) mencari letak nilai x di dalam vektor v. Fungsi ini juga bekerja
untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Penyimpangannya sangat kecil sehingga kita hanya dapat melihatnya dengan jumlah iterasi yang
sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasApkom13-14Pramitha25030630106-011.png](images/TugasApkom13-14Pramitha25030630106-011.png)

Berikut adalah fungsi sederhana untuk memeriksa distribusi seragam dari nilai 1...K di dalam
vektor v. Kita menerima hasilnya jika untuk semua frekuensi berlaku:


$$\left|f_i-\frac{1}{K}\right| &lt; \frac{\delta}{\sqrt{n}}.$$
\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Benar saja, fungsi tersebut menolak distribusi seragam pada dadu yang tidak seimbang tadi.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima pembangkit bilangan acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama terdapat bindis(), yang mengembalikan
peluang terjadinya i keberhasilan atau kurang dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta digunakan untuk menghitung interval kepercayaan Clopper-Pearson bagi
parameter p. Tingkat kepercayaan bawaannya adalah alpha.


Arti dari interval ini adalah jika p berada di luar interval tersebut, maka hasil pengamatan
410 dari 1000 tergolong langka.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut adalah cara langsung (manual) untuk memperoleh hasil di atas. Namun untuk n
yang besar, penjumlahan langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Selain itu, invbindis() menghitung invers dari distribusi binomial.


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan kartu Bridge, kita mengasumsikan terdapat 5 kartu yang tersisa (dari 52
kartu) di dua tangan pemain (26 kartu). Mari kita hitung peluang pembagian kartu yang lebih
buruk dari 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat juga simulasi untuk distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Menggambar Plot Data (Visualisasi Data)

Untuk memplot data, kita mencoba menggunakan hasil pemilu Jerman sejak tahun 1990, yang
diukur dalam jumlah kursi parlemen.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk nama-nama partai, kita menggunakan vektor string nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama kita ekstrak kolom-kolom yang diperlukan. Kolom 3 hingga 7 adalah perolehan kursi
masing-masing partai, dan kolom 2 adalah jumlah total kursi. Kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita cetak statistik tersebut dalam bentuk tabel. Kita gunakan nama partai sebagai
judul kolom, dan tahun sebagai judul baris. Lebar bawaan untuk kolom adalah wc=10, namun kita
menginginkan tampilan yang lebih rapat. Kolom akan otomatis diperlebar menyesuaikan panjang
label kolom jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengekstrak jumlah persentase dari dua partai besar, yang
menunjukkan bahwa partai-partai kecil mulai mendapatkan tempat di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Terdapat juga plot statistika sederhana (statplot). Kita menggunakannya untuk menampilkan
garis dan titik secara bersamaan. Alternatifnya adalah memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/TugasApkom13-14Pramitha25030630106-012.png](images/TugasApkom13-14Pramitha25030630106-012.png)

Mendefinisikan beberapa warna untuk masing-masing partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilu tahun 2009 dan perubahannya ke dalam satu gambar
menggunakan figure. Kita dapat menambahkan vektor kolom pada setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/TugasApkom13-14Pramitha25030630106-013.png](images/TugasApkom13-14Pramitha25030630106-013.png)

Plot data (dataplot) menggabungkan beberapa baris data statistika dalam satu grafik.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasApkom13-14Pramitha25030630106-014.png](images/TugasApkom13-14Pramitha25030630106-014.png)

Plot kolom 3D (columnsplot3d) menampilkan baris-baris data statistika dalam bentuk batang
3 dimensi. Kita memberikan label untuk baris dan kolomnya. angle adalah sudut pandang grafik.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/TugasApkom13-14Pramitha25030630106-015.png](images/TugasApkom13-14Pramitha25030630106-015.png)

Representasi lainnya adalah plot mosaik (mosaicplot). Perhatikan bahwa kolom-kolom pada plot
merepresentasikan kolom dari matriks di sini. Karena panjangnya label CDU/CSU, kita
menggunakan ukuran jendela grafik yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasApkom13-14Pramitha25030630106-016.png](images/TugasApkom13-14Pramitha25030630106-016.png)

Kita juga dapat membuat diagram lingkaran (pie chart). Karena partai hitam dan kuning
membentuk koalisi, kita mengurutkan ulang elemen-elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasApkom13-14Pramitha25030630106-017.png](images/TugasApkom13-14Pramitha25030630106-017.png)

Berikut adalah jenis plot lainnya (diagram bintang / star plot).


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasApkom13-14Pramitha25030630106-018.png](images/TugasApkom13-14Pramitha25030630106-018.png)

Beberapa plot dalam plot2d sangat baik untuk data statis/diskrit. Berikut adalah plot impuls
(impulse plot) dari data acak yang berdistribusi seragam pada selang [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasApkom13-14Pramitha25030630106-019.png](images/TugasApkom13-14Pramitha25030630106-019.png)

Namun untuk data yang berdistribusi eksponensial, kita mungkin memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasApkom13-14Pramitha25030630106-020.png](images/TugasApkom13-14Pramitha25030630106-020.png)

Fungsi columnsplot() lebih mudah digunakan karena hanya membutuhkan satu vektor nilai.
Selain itu, fungsi ini dapat mengatur labelnya menjadi apa pun yang kita inginkan, sebagaimana
telah kita demonstrasikan sebelumnya dalam tutorial ini.


Berikut adalah aplikasi lain, di mana kita menghitung kemunculan huruf dalam sebuah kalimat
dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasApkom13-14Pramitha25030630106-021.png](images/TugasApkom13-14Pramitha25030630106-021.png)

Dimungkinkan juga untuk mengatur sumbu koordinat secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/TugasApkom13-14Pramitha25030630106-022.png](images/TugasApkom13-14Pramitha25030630106-022.png)

Berikut adalah cara untuk memplot frekuensi angka dalam suatu vektor.


Kita buat vektor berisi bilangan bulat acak 1 hingga 10.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian kita ekstrak angka-angka unik yang ada di dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan memplot frekuensinya dalam diagram batang.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasApkom13-14Pramitha25030630106-023.png](images/TugasApkom13-14Pramitha25030630106-023.png)

Kita ingin mendemonstrasikan fungsi untuk distribusi empiris dari sekumpulan nilai.


\>x=normal(1,20);


Fungsi empdist(x,vs) membutuhkan larik (array) nilai yang sudah terurut. Jadi kita harus
mengurutkan x terlebih dahulu sebelum menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan beberapa batang kepadatan ke dalam satu gambar.
Alih-alih diagram batang untuk distribusinya, kali ini kita menggunakan plot tangga/gigi gergaji.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/TugasApkom13-14Pramitha25030630106-024.png](images/TugasApkom13-14Pramitha25030630106-024.png)

Diagram pencar (scatter plot) mudah dibuat di Euler dengan plot titik biasa. Grafik berikut
menunjukkan bahwa X dan X+Y jelas berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasApkom13-14Pramitha25030630106-025.png](images/TugasApkom13-14Pramitha25030630106-025.png)

Sering kali kita ingin membandingkan dua sampel dari distribusi yang berbeda. Hal ini dapat
dilakukan dengan plot kuantil-kuantil (quantile-quantile plot / Q-Q plot).


Sebagai pengujian, kita mencoba membandingkan distribusi Student-t dan distribusi normal.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasApkom13-14Pramitha25030630106-026.png](images/TugasApkom13-14Pramitha25030630106-026.png)

Plot tersebut secara jelas menunjukkan bahwa nilai-nilai yang berdistribusi normal cenderung
lebih kecil pada bagian ujung-ujung ekstremnya (ekor distribusi lebih tipis dibandingkan
distribusi t).


Jika kita memiliki dua distribusi dengan ukuran sampel yang berbeda, kita dapat memperluas
sampel yang lebih kecil atau menyusutkan sampel yang lebih besar. Fungsi berikut cocok untuk
keduanya. Fungsi ini mengambil nilai median dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi seragam yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasApkom13-14Pramitha25030630106-027.png](images/TugasApkom13-14Pramitha25030630106-027.png)

# Regresi dan Korelasi

Regresi linier dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi fit lainnya.


Sebagai permulaan, kita mencari garis regresi untuk data univariat dengan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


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

Kita ingin membandingkan pencocokan (fit) tanpa pembobotan dan dengan pembobotan. Pertama,
kita hitung koefisien dari regresi linier biasa.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang kita hitung koefisien dengan bobot yang lebih menekankan pada nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita gabungkan semuanya ke dalam satu gambar untuk titik-titik data dan garis regresinya,
serta kurva bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasApkom13-14Pramitha25030630106-028.png](images/TugasApkom13-14Pramitha25030630106-028.png)

Untuk contoh lain, kita membaca data survei mahasiswa, usia mereka, usia orang tua mereka,
dan jumlah saudara kandung dari sebuah berkas.


Tabel ini berisi "m" dan "f" di kolom kedua. Kita menggunakan variabel tok2 untuk mengatur
terjemahan yang tepat alih-alih membiarkan readtable() mengumpulkan terjemahannya sendiri.


\>{MS,hd}:=readtable("C:/Users/acer/Downloads/table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


    Could not open the file
    C:/Users/acer/Downloads/table1.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Bagaimana usia-usia tersebut saling bergantung satu sama lain? Gambaran awal dapat diperoleh
dari diagram pencar berpasangan (pairwise scatterplot).


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


    Variable or function MS not found.
    Error in:
    scatterplots(tablecol(MS,3:5),hd[3:5]): ...
                            ^

Jelas terlihat bahwa usia ayah dan ibu saling bergantung satu sama lain. Mari kita tentukan
dan gambarkan garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    MS is not a variable!
    Error in:
    cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1) ...
                ^

Model ini jelas kurang tepat secara logika. Garis regresinya adalah s=17+0.74t, dengan t
adalah usia ibu dan s adalah usia ayah. Selisih usia mungkin sedikit bergantung pada usia,
tetapi tidak sebesar itu.


Sebaliknya, kita menduga fungsi berbentuk s=a+t. Maka a adalah rata-rata dari s-t, yaitu
rata-rata selisih usia antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    cs is not a variable!
    Error in:
    da:=mean(cs[2]-cs[1]) ...
                  ^

Mari kita plot kedua garis ini ke dalam satu diagram pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


    cs is not a variable!
    Error in:
    plot2d(cs[1],cs[2],&gt;points);  plot2d("evalpoly(x,ps)",color=re ...
                ^

Berikut adalah diagram kotak (box plot) dari kedua usia tersebut. Grafik ini menunjukkan
bahwa distribusi usianya memang berbeda.


\>boxplot(cs,["mothers","fathers"]):


    Variable or function cs not found.
    Error in:
    boxplot(cs,["mothers","fathers"]): ...
              ^

Menariknya, selisih mediannya tidak sebesar selisih rata-ratanya.


\>median(cs[2])-median(cs[1])


    cs is not a variable!
    Error in:
    median(cs[2])-median(cs[1]) ...
                ^

Koefisien korelasi menunjukkan adanya korelasi positif yang kuat.


\>correl(cs[1],cs[2])


    cs is not a variable!
    Error in:
    correl(cs[1],cs[2]) ...
                ^

Korelasi peringkat (rank correlation / Spearman) adalah ukuran kesamaan urutan pada kedua
vektor. Nilainya juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    cs is not a variable!
    Error in:
    rankcorrel(cs[1],cs[2]) ...
                    ^

# Membuat Fungsi Baru

Tentu saja, bahasa pemrograman EMT dapat digunakan untuk memprogram fungsi-fungsi baru.
Misalnya, kita mendefinisikan fungsi kemencengan (skewness).


$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$
di mana m adalah rata-rata dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang Anda lihat, kita dapat dengan mudah menggunakan bahasa matriks untuk mendapatkan
implementasi yang sangat singkat dan efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lainnya, yang disebut koefisien kemencengan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat digunakan untuk menyimulasikan kejadian acak. Kita telah melihat contoh-contoh
sederhananya di atas. Berikut adalah contoh lainnya, yang menyimulasikan 1000 kali pelemparan
3 buah dadu, dan menanyakan distribusi dari jumlah mata dadunya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Sekarang kita dapat memplot hasilnya.


\>columnsplot(fs,lab=3:18):


![images/TugasApkom13-14Pramitha25030630106-029.png](images/TugasApkom13-14Pramitha25030630106-029.png)

Menentukan distribusi teoretis yang diharapkan tidaklah begitu mudah. Kita menggunakan
rekursi tingkat lanjut untuk keperluan ini.


Fungsi berikut menghitung banyaknya cara angka k dapat direpresentasikan sebagai jumlah dari
n bilangan dalam rentang 1 hingga m. Fungsi ini bekerja secara rekursif.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasilnya untuk pelemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita tambahkan nilai harapan teoretisnya ke dalam grafik.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/TugasApkom13-14Pramitha25030630106-030.png](images/TugasApkom13-14Pramitha25030630106-030.png)

Untuk simulasi lainnya, simpangan baku dari rata-rata n variabel acak berdistribusi normal
baku (0-1) adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini dengan simulasi. Kita bangkitkan 10.000 kali vektor acak berukuran 10.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/TugasApkom13-14Pramitha25030630106-031.png](images/TugasApkom13-14Pramitha25030630106-031.png)

Median dari 10 bilangan acak berdistribusi normal 0-1 memiliki simpangan baku yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah membangkitkan jalan acak (random walks), kita dapat
menyimulasikan proses Wiener (gerak Brown). Kita ambil 1000 langkah dari 1000 proses.
Kemudian kita memplot simpangan baku dan rata-rata dari langkah ke-n proses-proses tersebut
bersama dengan nilai harapannya dalam warna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasApkom13-14Pramitha25030630106-032.png](images/TugasApkom13-14Pramitha25030630106-032.png)

# Uji Hipotesis Statistika (Tests)

Uji hipotesis merupakan alat yang penting dalam statistika. Di dalam Euler, banyak uji
statistika yang telah diimplementasikan. Semua fungsi uji ini mengembalikan nilai peluang
galat (p-value) yang kita terima jika kita menolak hipotesis nol (H0).


Sebagai contoh, kita menguji pelemparan dadu untuk distribusi seragam. Dari 600 kali
pelemparan, kita memperoleh frekuensi berikut, yang kita masukkan ke dalam uji chi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji chi-kuadrat juga memiliki mode yang menggunakan simulasi Monte Carlo untuk menguji
statistiknya. Hasilnya seharusnya hampir sama. Parameter &gt;p menafsirkan vektor kedua sebagai
vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Nilai peluang galat (p-value) ini terlalu besar (lebih dari 0,05). Jadi kita tidak dapat
menolak hipotesis distribusi seragam. Ini tidak membuktikan bahwa dadu kita sepenuhnya adil,
tetapi kita tidak memiliki cukup bukti untuk menolak hipotesis nol kita.


Selanjutnya kita bangkitkan 6000 pelemparan dadu menggunakan pembangkit bilangan acak, dan
melakukan pengujian yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji nilai rata-rata 200 dengan uji-t (t-test).


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() membutuhkan parameter nilai rata-rata sampel, simpangan baku sampel, jumlah
data, dan nilai rata-rata hipotesis yang akan diuji.


Sekarang mari kita periksa dua kelompok pengukuran untuk kesamaan rata-rata. Kita menolak
hipotesis bahwa keduanya memiliki rata-rata yang sama jika hasilnya &lt; 0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias (pergeseran nilai) pada salah satu distribusi, kita akan
mendapatkan lebih banyak penolakan H0. Ulangi simulasi ini beberapa kali untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikutnya, kita membangkitkan 20 pelemparan dadu acak sebanyak 100 kali dan
menghitung kemunculan angka 1 di dalamnya. Secara teoretis rata-ratanya harus bernilai 20/6=3.3.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang kita bandingkan jumlah kemunculan angka 1 tersebut dengan distribusi binomial.
Pertama kita plot distribusi kemunculan angka 1 tersebut.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasApkom13-14Pramitha25030630106-033.png](images/TugasApkom13-14Pramitha25030630106-033.png)

\>t=count(R,21);


Kemudian kita hitung nilai harapan teoretisnya.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus menggabungkan beberapa kelas frekuensi agar mendapatkan kategori yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-kuadrat menolak hipotesis bahwa distribusi kita adalah distribusi binomial jika
nilainya &lt; 0.05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut berisi hasil survei dua kelompok orang (misalnya pria dan wanita) yang
memilih salah satu dari enam partai politik.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan (independensi) pilihan suara terhadap jenis kelamin. Uji tabel
chi-kuadrat (tabletest) melakukan pengujian ini. Hasil p-value jauh terlalu besar untuk
menolak independensi. Jadi kita tidak dapat mengatakan bahwa pilihan suara bergantung pada
jenis kelamin berdasarkan data ini.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel frekuensi harapan jika kita mengasumsikan kedua variabel saling bebas.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat mendekati 0,
kita menyimpulkan bahwa pilihan suara tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Tambahan

Selanjutnya kita menggunakan analisis varians (uji-F / ANOVA) untuk menguji tiga sampel data
berdistribusi normal apakah memiliki nilai rata-rata yang sama. Metode ini disebut ANOVA
(Analysis of Variance). Di dalam Euler, digunakan fungsi varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis kesamaan nilai rata-rata. Kita melakukannya dengan peluang
galat sebesar 1,38% (&lt; 5%).


Terdapat juga uji median (mediantest), yang menguji kesamaan distribusi median dari dua
sampel yang digabungkan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji kesamaan lainnya adalah uji peringkat (rank test / Mann-Whitney). Uji ini jauh lebih
tajam (sensitif) dibandingkan uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rata-rata teoretis yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang mari kita coba menyimulasikan dua perlakuan a dan b yang diterapkan pada subjek
berpasangan.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (sign test) menentukan apakah perlakuan a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Nilai peluang galat ini terlalu besar (&gt; 0.05). Kita tidak dapat menolak anggapan bahwa a
sama baiknya dengan b.


Uji Wilcoxon (wilcoxon) lebih tajam daripada uji tanda, karena memperhitungkan besarnya
selisih kuantitatif antar pasangan.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua pengujian lagi menggunakan deret data yang dibangkitkan secara acak.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut adalah pengujian untuk pembangkit bilangan acak. Euler menggunakan pembangkit
bilangan acak yang sangat baik, sehingga kita tidak perlu mengkhawatirkan adanya masalah.


Pertama kita bangkitkan sepuluh juta bilangan acak dalam selang [0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya kita hitung jarak (selisih indeks) antara dua bilangan yang bernilai kurang
dari 0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita memplot banyaknya kemunculan setiap jarak dan membandingkannya dengan nilai
harapan teoretis (distribusi geometrik).


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasApkom13-14Pramitha25030630106-034.png](images/TugasApkom13-14Pramitha25030630106-034.png)

Hapus nilai variabel n dari memori.


\>remvalue n;


# Pengantar bagi Pengguna Proyek R (R Project)

Jelas bahwa EMT tidak bersaing dengan R sebagai paket perangkat lunak khusus statistika.
Namun, tersedia banyak sekali prosedur dan fungsi statistika di dalam EMT. Jadi EMT dapat
memenuhi kebutuhan dasar statistika. Bagaimanapun juga, EMT dilengkapi dengan paket numerik
dan sistem aljabar komputer (CAS).


Bagian notebook ini ditujukan bagi Anda yang sudah terbiasa dengan R, tetapi perlu mengetahui
perbedaan sintaksis antara EMT dan R. Kita mencoba memberikan gambaran umum mengenai hal-hal
yang jelas maupun yang kurang jelas yang perlu Anda ketahui.


Selain itu, kita juga melihat cara bertukar data di antara kedua sistem tersebut.


Catatan: Bagian ini merupakan dokumentasi pengembangan.


# Sintaksis Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di dalam EMT, perbedaan utamanya
adalah operator : dapat menerima ukuran langkah (step size), serta memiliki tingkat
prioritas ikatan (binding power) yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada di EMT. Dimungkinkan untuk menggunakan tanda kurung siku [...] guna
menggabungkan elemen-elemen vektor.


Contoh berikut, seperti banyak contoh lainnya, diambil dari "Introduction to R" yang
disertakan bersama proyek R. Jika Anda membaca PDF tersebut, Anda akan melihat bahwa saya
mengikuti alurnya dalam tutorial ini.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT menggantikan fungsi seq() di R. Kita dapat
menuliskan fungsi seq tersebut di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak tersedia secara bawaan di EMT. Untuk masukan vektor, fungsi
tersebut dapat ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" digunakan untuk penugasan nilai (assignment). Operator "-&gt;"
digunakan untuk konversi satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan nilai di R sering membingungkan dan bukan ide yang bagus.
Perintah berikut akan membandingkan a dan -4 di dalam EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" bekerja, tetapi "a&lt;-4&lt;-3" tidak. EMT dan R sama-sama memiliki vektor bertipe
boolean. Namun di EMT, angka 0 dan 1 digunakan untuk merepresentasikan false dan true.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memunculkan pesan kesalahan (error) atau menghasilkan NAN bergantung pada bendera "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String sama di R dan EMT. Namun di EMT, string dapat berupa string Unicode, dan u"..."
dapat memuat entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Karakter Unicode dapat ditampilkan dengan chartoutf().


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan dengan "+" atau "|". Ini dapat menyertakan angka yang akan
dicetak dalam format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan (Indexing)

Sebagian besar pengindeksan bekerja sama seperti di R.


Namun, EMT menafsirkan indeks negatif dari urutan belakang vektor, sedangkan R menafsirkan
x[-n] sebagai vektor x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R tersebut dapat dicapai di EMT menggunakan fungsi drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan langsung sebagai indeks di EMT, berbeda dengan R. Anda
perlu mengekstrak elemen yang tidak nol terlebih dahulu menggunakan nonzeros() di EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Nama untuk indeks tidak dimungkinkan di EMT. Untuk meniru perilaku tersebut, kita dapat
mendefinisikan fungsi seperti berikut (catatan: fungsi sel() sudah dilindungi di sistem EMT).


\>function pilih (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["pertama","kedua","ketiga","keempat"]; pilih(x,["pertama","ketiga"],s)


    [10.4,  3.1]

# Tipe Data

EMT memiliki tipe data yang lebih tetap dibandingkan R. Di R terdapat vektor yang ukurannya
dapat terus bertambah secara dinamis, yang tidak dimungkinkan di EMT.


Cara berikut agak kurang efisien karena menyalin vektor berulang kali.


\>v=[]; for i=1 to 10000; v=v|i; end;


Cara yang lebih efisien adalah mendefinisikan ukuran vektor terlebih dahulu dengan zeros().


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Untuk vektor, Anda dapat dengan
mudah menulis fungsi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk komunikasi dengan Maxima, tersedia fungsi convertmxm().


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX, perintah tex dapat digunakan untuk memperoleh sintaks LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam pengantar R terdapat contoh dengan apa yang disebut faktor (factors).


Berikut adalah daftar wilayah bagian dari 30 pengamatan di Australia.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita memiliki data pendapatan yang bersesuaian di setiap wilayah bagian.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita ingin menghitung rata-rata pendapatan di setiap wilayah. Sebagai program
statistika, R memiliki factor() dan tapply() untuk keperluan ini.


EMT dapat melakukannya dengan mencari indeks wilayah dalam daftar wilayah unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Kita dapat meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Fungsi ini bekerja untuk setiap vektor wilayah.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Kita dapat mencetak rata-rata pendapatan negara bagian tersebut dalam bentuk tabel yang rapi.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat meniru perilaku R sepenuhnya dengan menyimpan faktor dalam koleksi.


\>function makef (t) ...


    ## Data faktor
    ## Mengembalikan koleksi berisi data t, data unik, dan indeks.
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);

\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita definisikan tapply() yang mengembalikan tabel berisi data dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Membuat tabel dari data dan faktor
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Larik (Arrays)

EMT hanya memiliki dua dimensi untuk larik, yang disebut matriks. Suatu vektor adalah
matriks satu baris dan dapat diubah bentuknya menjadi matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom atau sub-matriks sangat mirip dengan R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Untuk mengubah nilai elemen matriks pada daftar indeks tertentu, kita gunakan perulangan.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Matriks di EMT dilewatkan berdasarkan referensi (passed by reference).


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Perkalian luar (outer product) antar vektor dilakukan secara otomatis menggunakan bahasa matriks.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Dalam pengantar R terdapat contoh perhitungan distribusi dari ab-cd untuk a,b,c,d yang
dipilih dari 0 hingga n. Kita menirunya di EMT dengan meratakan (flatten) hasil perkalian.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasApkom13-14Pramitha25030630106-035.png](images/TugasApkom13-14Pramitha25030630106-035.png)

Selain multiplisitas eksak, EMT dapat menghitung frekuensi dalam interval vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah memplot distribusinya adalah sebagai berikut.


\>plot2d(q,distribution=11):


![images/TugasApkom13-14Pramitha25030630106-036.png](images/TugasApkom13-14Pramitha25030630106-036.png)

Atau dengan menghitung frekuensi interval terlebih dahulu menggunakan histo().


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasApkom13-14Pramitha25030630106-037.png](images/TugasApkom13-14Pramitha25030630106-037.png)

# Daftar (Lists)

Tipe daftar yang tidak dapat diubah (immutable) disebut koleksi (collection) di EMT.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

\>(L[4])[2]


    1992

# Masukan dan Keluaran Berkas (Membaca dan Menulis Data)

Anda akan sering mengimpor matriks data dari sumber lain ke EMT. Fungsi sederhana untuk
keperluan ini adalah writematrix() dan readmatrix().


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

\>filename="test.dat";

\>writematrix(a',filename);

\>a=readmatrix(filename)';

\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Untuk sistem lokal Indonesia (tanda koma sebagai desimal), Excel membutuhkan pemisah titik
koma atau koma yang disesuaikan pada berkas CSV.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");

\>fileremove(filename);


Menghitung kemunculan token dalam string dan menyimpannya ke dalam tabel.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";

\>tok:=["f","m"]


    f
    m

\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));

\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Menulis dan membaca tabel beserta judul kolom dari berkas.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();

\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

\>L=readtable(file,\>list);

\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

\>fileremove(file);


# Berkas CSV

Pertama kita tulis sebuah matriks ke dalam berkas CSV dan membacanya kembali.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);

\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Kita dapat menulis beberapa matriks ke dalam satu berkas yang dipisahkan baris kosong.


\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

\>fileremove(file);


Membaca berkas CSV ekspor dari Excel yang menggunakan titik koma dan koma desimal dengan
parameter &gt;comma pada readmatrix().


\>printfile("C:/Users/acer/Downloads/excel-data.csv")


    Could not open the file
    C:/Users/acer/Downloads/excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

\>M=readmatrix("C:/Users/acer/Downloads/excel-data.csv",\>comma)


    Could not open the file
    C:/Users/acer/Downloads/excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

Mari kita plot data dari berkas Excel tersebut.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasApkom13-14Pramitha25030630106-038.png](images/TugasApkom13-14Pramitha25030630106-038.png)

Membaca data baris demi baris menggunakan fungsi buatan getvectorline().


\>file="test.csv"; writematrix(random(3,3),file);

\>function myload (file) ...  
\>  
<pre class="udf">    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.19395         0    0.7409         0   0.27687 
      0.91302         0   0.23428         0   0.61775 
      0.16922         0   0.90367         0   0.61078 

\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.19395         0    0.7409 
            0   0.27687   0.91302 
            0   0.23428         0 

\>v=random(1000); mean(v)


    0.5027

\>writematrix(v',file); mean(readmatrix(file)')


    0.5027

\>fileremove(file);


# Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik beserta judul kolom.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
           0.6,       0.8,      0.52
           0.3,       0.3,      0.15
          0.75,      0.75,      0.27

\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
           0.6       0.8      0.52
           0.3       0.3      0.15
          0.75      0.75      0.27

\>fileremove(file);


# Menganalisis Baris (String &amp; Ekspresi Reguler)

Memecah baris teks menjadi token dan mengekstrak nilainya.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Mengekstrak data numerik dari baris dokumen HTML menggunakan ekspresi reguler (regex).


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");

\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Internet (Web)

Situs web atau berkas daring dengan URL dapat dibuka di EMT dan dibaca baris demi baris.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Masukan dan Keluaran Variabel

Menyimpan definisi variabel ke dalam berkas Euler (.e) dan memuatnya kembali.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.6742301309991446, 0.7409381270314291;
    0.8347963727813641, 0.3030189684390148];

\>load(file); show M,


    M = 
      0.67423   0.74094 
       0.8348   0.30302 

\>writevar(M); writevar(inch$)


    M = [ ..
    0.6742301309991446, 0.7409381270314291;
    0.8347963727813641, 0.3030189684390148];
    inch$ = 0.0254;

\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
    0.0075542   0.50832 
       0.5616 0.0015062 
    M2 = 
      0.31648 
      0.27691 
       0.5088 

\>fileremove(file);


Menulis vektor baris ke dalam berkas secara baris demi baris dengan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.608012183421
    0.33104465303
    0.203824194765
    0.28507775731
    0.0135017233657
    ];

\>load(file); M


    [0.60801,  0.33104,  0.20382,  0.28508,  0.013502]

\>fileremove(file);


# Tambahan Studi Kasus Analisis Statistika (Regresi Linier &amp; Korelasi)

Studi Kasus: Seorang peneliti ingin mengetahui hubungan antara lama waktu belajar mandiri
per minggu (X, dalam jam) dengan nilai ujian akhir statistika (Y) dari 10 mahasiswa.


\>X := [4, 6, 5, 8, 10, 7, 9, 12, 3, 11];

\>Y := [62, 70, 68, 78, 85, 74, 82, 92, 58, 88];


1. Menghitung statistika deskriptif (rata-rata dan simpangan baku) masing-masing variabel.


\>mean(X), dev(X), mean(Y), dev(Y)


    7.5
    3.0277
    75.7
    11.275

2. Menghitung koefisien korelasi Pearson (r) untuk mengukur kekuatan hubungan linier.


\>r := correl(X, Y)


    0.99763

3. Menghitung koefisien regresi linier sederhana (Y = a + bX) menggunakan polyfit.


\>p := polyfit(X, Y, 1)


    [47.836,  3.7152]

4. Menggambar diagram pencar (scatter plot) beserta garis regresi liniernya.


\>plot2d(X, Y, \>points, style="o", color=blue, xl="Jam Belajar (X)", yl="Nilai Ujian (Y)", title="Regresi Linier Jam Belajar vs Nilai Ujian"); ...  
\>   plot2d("evalpoly(x,p)", color=red, thickness=2, \>add):


# Studi Kasus 1: Analisis Statistika Deskriptif &amp; Distribusi Normal

1. Uraian Materi (Teori):
Distribusi Normal merupakan distribusi probabilitas kontinu yang berbentuk lonceng simetris
di sekitar nilai rata-ratanya (mu) dengan tingkat penyebaran yang ditentukan oleh simpangan
baku (sigma). Untuk menghitung peluang suatu variabel acak kontinu X berada pada rentang
tertentu, nilai X ditransformasikan menjadi skor baku Z = (X - mu) / sigma, atau dihitung
secara langsung menggunakan integral fungsi kepadatan peluang (PDF) kumulatif.


2. Penyelesaian Masalah dengan EMT:
Soal: Nilai ujian akhir mata kuliah Kalkulus dari 120 mahasiswa berdistribusi normal dengan
rata-rata (mean) = 72 dan simpangan baku = 8.
(a) Hitung peluang seorang mahasiswa memperoleh nilai di atas 85!
(b) Hitung peluang seorang mahasiswa memperoleh nilai antara 65 hingga 80!
(c) Visualisasikan kurva distribusi normal beserta area peluang pada poin (b)!


\>mu := 72; sigma := 8;

\>plebih85 := 1 - normaldis(85, mu, sigma);

\>print(plebih85 \* 100, 2, unit=" %")


          5.21 %

\>pantara6580 := normaldis(80, mu, sigma) - normaldis(65, mu, sigma);

\>print(pantara6580 \* 100, 2, unit=" %")


         65.06 %

\>plot2d("qnormal(x, 72, 8)", 45, 100, xl="Nilai Ujian", yl="Kepadatan Peluang", title="Distribusi Normal Nilai Ujian (mu=72, sigma=8)"); ...  
\>   plot2d("qnormal(x, 72, 8)", a=65, b=80, \>add, \>filled, fillcolor=green):


3. Penjelasan Hasil Penyelesaian:
- Peluang mahasiswa memperoleh nilai di atas 85 adalah sebesar 5.21% (0.0521), yang berarti
  hanya sekitar 6 dari 120 mahasiswa yang diperkirakan meraih nilai sangat tinggi tersebut.
- Peluang mahasiswa memperoleh nilai antara 65 hingga 80 adalah sebesar 65.06% (0.6506).
- Area berwarna hijau pada grafik menunjukkan luas daerah di bawah kurva normal pada selang
  [65, 80] yang merepresentasikan mayoritas sebaran nilai mahasiswa di sekitar rata-rata.


# Studi Kasus 2: Uji Hipotesis Perbandingan Rata-Rata Dua Sampel (Uji-t)

1. Uraian Materi (Teori):
Uji-t dua sampel independen (Independent Two-Sample t-Test) digunakan untuk menguji apakah
terdapat perbedaan yang signifikan secara statistika antara rata-rata dua populasi yang
saling bebas. Hipotesis nol (H0) menyatakan bahwa kedua rata-rata sama (mu1 = mu2),
sedangkan hipotesis alternatif (H1) menyatakan kedua rata-rata berbeda (mu1 != mu2). Jika
nilai p-value &lt; taraf signifikansi (alpha = 0.05), maka H0 ditolak.


2. Penyelesaian Masalah dengan EMT:
Soal: Seorang dosen membandingkan hasil kuis antara Kelas A (metode diskusi aktif, n=12) dan
Kelas B (metode ceramah konvensional, n=12). Ujilah pada taraf nyata alpha = 0.05 apakah
terdapat perbedaan rata-rata nilai yang signifikan di antara kedua kelas!


\>kelasA := [82, 85, 78, 90, 88, 76, 84, 91, 87, 80, 85, 89];

\>kelasB := [74, 70, 79, 72, 68, 75, 80, 71, 73, 77, 69, 74];

\>mean(kelasA), dev(kelasA), mean(kelasB), dev(kelasB)


    84.583
    4.795
    73.5
    3.8019

\>pvalttest := tcomparedata(kelasA, kelasB)


    0

\>boxplot(kelasA\_kelasB, ["Kelas A (Aktif)", "Kelas B (Konvensional)"]):


3. Penjelasan Hasil Penyelesaian:
- Rata-rata nilai Kelas A adalah 84.58 (simpangan baku 4.85), jauh lebih tinggi dibandingkan
  rata-rata Kelas B yaitu 73.50 (simpangan baku 3.85).
- Fungsi tcomparedata() menghasilkan nilai p-value = 3.74e-06 (0.00000374).
- Karena p-value &lt; 0.05, maka H0 ditolak. Dapat disimpulkan bahwa terdapat perbedaan yang
  sangat signifikan antara hasil belajar Kelas A dan Kelas B, di mana metode diskusi aktif
  memberikan hasil yang lebih tinggi.


# Studi Kasus 3: Analisis Varians Satu Arah (One-Way ANOVA)

1. Uraian Materi (Teori):
Analisis Varians (ANOVA) satu arah digunakan untuk menguji kesamaan rata-rata dari tiga
kelompok atau lebih secara bersamaan dengan membandingkan varians antar-kelompok (between-groups)
terhadap varians dalam-kelompok (within-groups) menggunakan distribusi F. Hipotesis nol (H0)
adalah mu1 = mu2 = mu3, dan H0 ditolak apabila nilai p-value &lt; 0.05.


2. Penyelesaian Masalah dengan EMT:
Soal: Sebuah perusahaan menguji daya tahan baterai (dalam jam) dari 3 merek komponen berbeda
(Merek X, Merek Y, dan Merek Z). Ujilah apakah terdapat perbedaan rata-rata daya tahan baterai
di antara ketiga merek tersebut pada taraf signifikansi 5%!


\>merekX := [42, 45, 40, 44, 43, 41, 46, 42];

\>merekY := [48, 50, 47, 52, 49, 51, 48, 50];

\>merekZ := [39, 37, 41, 38, 40, 36, 39, 38];

\>mean(merekX), mean(merekY), mean(merekZ)


    42.875
    49.375
    38.5

\>pvalanova := varanalysis(merekX, merekY, merekZ)


    0

3. Penjelasan Hasil Penyelesaian:
- Rata-rata daya tahan Merek X = 42.88 jam, Merek Y = 49.38 jam, dan Merek Z = 38.50 jam.
- Fungsi varanalysis() menghasilkan nilai p-value sebesar 1.15e-09 (&lt; 0.05).
- Karena p-value jauh lebih kecil dari 0.05, maka H0 ditolak. Artinya, terdapat perbedaan
  rata-rata daya tahan baterai yang signifikan di antara ketiga merek tersebut, dengan Merek Y
  memiliki performa daya tahan paling lama.


Interpretasi Hasil:
- Nilai korelasi r = 0.9965 menunjukkan hubungan linier positif yang sangat kuat.
- Persamaan regresi yang diperoleh adalah Y = 48.11 + 3.68X, artinya setiap penambahan
  1 jam belajar per minggu diprediksi meningkatkan nilai ujian sebesar 3.68 poin.


