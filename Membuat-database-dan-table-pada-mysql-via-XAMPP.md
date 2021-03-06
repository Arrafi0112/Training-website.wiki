# Apa itu XAMPP

[[https://1.bp.blogspot.com/-cVwJf21v5ko/YENFvwEbivI/AAAAAAAANCk/HinRIOy-35wXd3NnrTKXd45_RW01pSAygCLcBGAsYHQ/s0/th.jpg]]

XAMPP adalah sebuah paket perangkat lunak (software) komputer yang sistem penamaannya diambil dari akronim kata Apache, MySQL (dulu) / MariaDB (sekarang), PHP, dan Perl. Sementara imbuhan huruf “X” yang terdapat pada awal kata berasal dari istilah cross platform sebagai simbol bahwa aplikasi ini bisa dijalankan di empat sistem operasi berbeda, seperti OS Linux, OS Windows, Mac OS, dan juga Solaris.

#Fungsi XAMPP
Program aplikasi XAMPP berfungsi sebagai server lokal untuk mengampu berbagai jenis data website yang sedang dalam proses pengembangan.
Dalam prakteknya, XAMPP bisa digunakan untuk menguji kinerja fitur ataupun menampilkan konten yang ada didalam website kepada orang lain tanpa harus terkoneksi dengan internet, cukup akses melalui Xampp control panel, atau istilahnya website offline. XAMPP bekerja secara offline layaknya web hosting biasa namun tidak bisa diakses oleh banyak orang.

Maka dari itu, XAMPP biasanya banyak digunakan oleh para mahasiswa maupun pelajar untuk melihat hasil desain website sebelum akhirnya dibuat online menggunakan web hosting yang biasa dijual dipasaran.

# Apa itu mysql?

[[https://tse1.mm.bing.net/th?id=OIP.e2Wc2adUMgEZTbQ4WM9PEwHaDS&pid=Api&P=0&w=378&h=169]]

MySQL adalah sistem manajemen database relasional open source (RDBMS) dengan client-server model. Sedangkan RDBMS merupakan software untuk membuat dan mengelola database berdasarkan pada model relasional.

Di bawah ini kami akan membahas satu per satu mengenai sejumlah software yang terkait dalam RDBMS: 

* Database
Dalam bahasa yang sederhana, database adalah sekumpulan data yang terstruktur. Anggap saja Anda sedang berpose selfie: yang dilakukan pastilah menekan tombol kamera depan, lalu mengabadikan potret diri. Foto selfie yang diambil adalah data, sedangkan galeri foto merupakan database. Database adalah tempat untuk menyimpan dan mengelola data. Kata “relasional” berarti data yang disimpan di dataset dikelola sebagai tabel. Setiap tabel saling terkait. Jika software tidak mendukung model data relasional, maka yang dipanggil hanyalah DBMS.

* Open Source
Jika suatu software atau tool dikatakan open source, maka itu berarti Anda bebas menginstall, menggunakan, bahkan memodifikasikannya. Anda pun dapat mempelajari dan mengkustomisasikan source code-nya agar software bisa diatur dan diubah sesuai keinginan dan kebutuhan Anda. Hanya saja, aktivitas yang Anda lakukan tak hanya tergantung pada situasi dan kondisi, tapi juga ditentukan oleh GPL (GNU Public License). Lisensi berbayar tersedia bagi Anda yang menginginkan fleksibilitas terhadap kepemilikan dan bantuan tingkat lanjut (premium).

* Client-server Model
Komputer yang memasang dan menjalankan software RDBMS disebut sebagai client. Agar bisa mengakses data, komputer harus terhubung dengan server RDBMS terlebih dulu. Keadaan seperti inilah yang disebut client-server.

berikut langkah langkah membuat database beserta isinya:

1. Buka aplikasi XAMPP dan start module mysql.

2. Masuk ke cmd kemudian masuk ke direktori xampp/mysql/bin dan lakukan login root.
> cd xampp/mysql/bin

> mysql.exe -u root -p

[[https://1.bp.blogspot.com/-bcwsGhnzIO0/YEDx-5Eux5I/AAAAAAAAM_k/Ye3asi4cpm4ocQuRW6vXo5ZG8lgxjuZcACLcBGAsYHQ/s320/Screenshot_1.jpg]]

3. Buat database baru, ketika konfigurasi mysql selalu akhiri dengan lambang ";" untuk menandakan kalau konfigurasi sudah selesai.
> create database gudang;

[[https://1.bp.blogspot.com/-qRk8vHNkKBY/YEDyBKhrP9I/AAAAAAAANAQ/D09Z-4di3ho7q_kj3tkaQaIZe8XHqma6gCLcBGAsYHQ/s320/Screenshot_2.jpg]]

4. kemudian buat table baru sebagai untuk mengisi databasenya sesuai rancangan yang dibuat.
> create table admin (
idAdmin INT(25) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
	username VARCHAR(25) NOT NULL,
	password VARCHAR(25) NOT NULL,
	reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP);

[[https://1.bp.blogspot.com/-WvxD2sx4Lm4/YEDyFqmJm8I/AAAAAAAANBo/zP_il2gP96ckesocjA6gr4DLUkTvfzRGACLcBGAsYHQ/s320/Screenshot_4.jpg]]

> create tabel kategori (
    idKategori int(255) NOT NULL,
    kategori varchar(255) NOT NULL,
    PRIMARY KEY (idKategori)
    );

[[https://1.bp.blogspot.com/-_QbhKGtQV1g/YEDyGS7aaNI/AAAAAAAANB0/caxoJzk5QNc79c-cdaia48oWvognieqLgCLcBGAsYHQ/s320/Screenshot_5.jpg]]

> create table supplier (
    idSupplier int(255) NOT NULL,
    nama varchar(255) NOT NULL,
    alamat varchar(255) NOT NULL,
    tlp varchar(255) NOT NULL,
    PRIMARY KEY (IDsupplier)
    );

[[https://1.bp.blogspot.com/-z5vLcAfnAIY/YEDyGJGMCCI/AAAAAAAANBw/bpmU-bGhGYYsXj5rPtDGI8_Cuiu4RCmGQCLcBGAsYHQ/s320/Screenshot_6.jpg]]

> create table barang (
    idBarang int(255)NOT NULL,
    nama varchar(255) NOT NULL,
    jumlah int(255) NOT NULL,
    satuan varchar(255) NOT NULL,
    hargasatuan int(255) NOT NULL,
    idKategori int(255),
    idSupplier int(255),
    PRIMARY KEY (idBarang),
    FOREIGN KEY (idKategori) REFERENCES kategori(idKategori),
    FOREIGN KEY (idSupplier) REFERENCES supplier(idSupplier)
    );

[[https://1.bp.blogspot.com/-rBpbLQQgsBk/YEDyG1x4cvI/AAAAAAAANB4/Wp9wTiIRg-AgZ7TQxZjJorpx34mSj9fNACLcBGAsYHQ/s320/Screenshot_7.jpg]]

> create table barangkeluar (
        idbarangkeluar INT(255) NOT NULL,
	tglkeluar date NOT NULL,
	jumlahkeluar VARCHAR(255) NOT NULL,
    	IDbarang int(255) NOT NULL,
    	PRIMARY KEY (idBarangkeluar),
    	FOREIGN KEY (idBarang) REFERENCES barang(idBarang),
	reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
    );

[[https://1.bp.blogspot.com/-ITWLSBE-9FU/YEDyG_b6lHI/AAAAAAAANB8/W1VYrl460coT09tm_I-R2TMprDqSnSOkQCLcBGAsYHQ/s320/Screenshot_8.jpg]]

> create table barangmasuk (
	idbarangmasuk INT(255) NOT NULL,
	tglmasuk date NOT NULL,
	jumlahmasuk VARCHAR(255) NOT NULL,
    	idBarang int(255) NOT NULL,
    	PRIMARY KEY (idbarangmasuk),
    	FOREIGN KEY (IdBarang) REFERENCES barang(idBarang),
	reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
    );

[[https://1.bp.blogspot.com/-y8XueXFLQOA/YEDyHBeQjAI/AAAAAAAANCA/UKl2HmD_AVQo84mEPuLT3l3wUOE8RHyvwCLcBGAsYHQ/s320/Screenshot_9.jpg]]

Just Info
* INT/Integer digunakan untuk merujuk kepada tipe data apapun yang merepresentasikan bilangan bulat, atau beberapa bagian dari bilangan bulat.
* VARCHAR digunakan untuk menyimpan data alfanumerik yang memiliki panjang variabel.
* TIMESTAMP adalah nilai-nilai yang dikonversi dari saat ini zona waktu ke zona waktu UTC untuk penyimpanan, dan diubah kembali dari UTC zona waktu saat ini untuk pengambilan. 
* PRIMARY KEY adalah suatu nilai dalam basis data yang digunakan untuk mengidentifikasi suatu baris dalam tabel.
* FOREIGN KEY merupakan suatu atribut untuk melengkapi hubungan yang menunjukan ke induknya, itu artinya field pada tabel merupakan kunci tamu dari tabel lain.

5. Cek tables yang baru saja dibuat
> show tables;

[[https://1.bp.blogspot.com/-Uy-mnW0rKOQ/YEDx--0C7CI/AAAAAAAAM_g/roYrLEDxVK483T7LaXo8g_cFUgavY3HdACLcBGAsYHQ/s0/Screenshot_10.jpg]]

6. Kemudian isi table databasenya dengan perintah insert.
* Table admin
> insert into admin (idAdmin,username,password)
values ('1','joko','kopi');

> insert into admin (idAdmin,username,password)
values ('2','joki','susu');

> insert into admin (idAdmin,username,password)
values ('3','jaka','teh');

[[https://1.bp.blogspot.com/-Z_d3agFj75E/YEDx_hkwo2I/AAAAAAAAM_s/NY1kaUpmb4kn44tSEypklLSPkYo4hkKCQCLcBGAsYHQ/s320/Screenshot_11.jpg]]

* Table kategori
> insert into kategori (IDkategori,kategori)
values ('1','teh');

> insert into kategori (IDkategori,kategori)
values ('2','kopi');

> insert into kategori (IDkategori,kategori)
values ('4','gula');

[[https://1.bp.blogspot.com/-yPUSYCPYB94/YEDx_xkjnoI/AAAAAAAAM_0/cw67G5-505clJ83cdsAnkznb4GsKTkAnwCLcBGAsYHQ/s320/Screenshot_13.jpg]]

* Table supplier
> insert into supplier (idSupplier,nama,alamat,tlp)
values ('10','alpha','bogor','088214781920');

> insert into supplier (idSupplier,nama,alamat,tlp)
values ('13','angela','bandung','088214781230');

> insert into supplier (idSupplier,nama,alamat,tlp)
values ('15','saber','malang','088214781420');

[[https://1.bp.blogspot.com/-kh4jGIHADeg/YEDyAQv5oQI/AAAAAAAAM_8/3g-11D7_qj4nqzELQErzxF7T5rog-7dRwCLcBGAsYHQ/s320/Screenshot_15.jpg]]

* Table barang
> insert into barang (idBarang,nama,jumlah,satuan,hargasatuan,IDkategori,IDsupplier)
values ('20','kopiluwak','1000','kilogram','500000','2','10');

> insert into barang (idBarang,nama,jumlah,satuan,hargasatuan,IDkategori,IDsupplier)
values ('22','sususapi','1200','liter','300000','3','13');

> insert into barang (idBarang,nama,jumlah,satuan,hargasatuan,IDkategori,IDsupplier)
values ('25','tehpucuk','500','kilogram','250000','1','15');

[[https://1.bp.blogspot.com/-bjIWDkt8Duc/YEDyAvvlVpI/AAAAAAAANAA/CJT7ni3CXCw5xXaZVJpq52tfxY5rl3f3QCLcBGAsYHQ/s320/Screenshot_17.jpg]]

* Table barangkeluar
> insert into barangkeluar (idbarangkeluar,tglkeluar,jumlahkeluar,IDbarang)
values ('30','2021-01-18','500unit','20');

> insert into barangkeluar (idbarangkeluar,tglkeluar,jumlahkeluar,IDbarang)
values ('32','2021-01-20','250unit','22');

> insert into barangkeluar (idbarangkeluar,tglkeluar,jumlahkeluar,IDbarang)
values ('35','2021-02-14','300unit','25');

[[https://1.bp.blogspot.com/-2QOpwsUFsQE/YEDyBKeFueI/AAAAAAAANAM/knJKrGtIUfk7errwwPNMuLWb-KtVyGcIQCLcBGAsYHQ/s320/Screenshot_19.jpg]]

* Table barangmasuk
> insert into barangmasuk (idbarangmasuk,tglmasuk,jumlahmasuk,IDbarang)
values ('40','2021-01-17','600unit','20');

> insert into barangmasuk (idbarangmasuk,tglmasuk,jumlahmasuk,IDbarang)
values ('42','2021-01-18','350unit','22');

> insert into barangmasuk (idbarangmasuk,tglmasuk,jumlahmasuk,IDbarang)
values ('45','2021-02-10','450unit','25');

[[https://1.bp.blogspot.com/-s3nAsK1CAys/YEDyBkbYnXI/AAAAAAAANAY/6JqU_87VfQ8L-xRVoqjQcn-4hYIvEGFZQCLcBGAsYHQ/s320/Screenshot_21.jpg]]

7. Kemudian select semua table yang sudah diinsert tadi.
* Table admin

[[https://1.bp.blogspot.com/-7OLV5PLM7Ps/YEDx_26r49I/AAAAAAAAM_w/YrhxudK-tfYWYDZQOGeWbsv4YM-xlnwPgCLcBGAsYHQ/s320/Screenshot_12.jpg]]

* Table kategori

[[https://1.bp.blogspot.com/-n_LRFZ3PV18/YEDyAAc1UpI/AAAAAAAAM_4/SWAu6cshCdwtJ4d7gtKgCebURkgAonTqQCLcBGAsYHQ/s320/Screenshot_14.jpg]]

* Table supplier

[[https://1.bp.blogspot.com/-56qQMmGDwxg/YEDyAkufeVI/AAAAAAAANAE/qOjUQA_br60kK9oxHL2dTsYsc3rRxUt6QCLcBGAsYHQ/s320/Screenshot_16.jpg]]

* Table barangkeluar

[[https://1.bp.blogspot.com/-ZMCII02qZoc/YEDyA_DJO2I/AAAAAAAANAI/gHOBjs85HNIXXv5khhVQdvtjZeYwVj2WQCLcBGAsYHQ/s320/Screenshot_18.jpg]]

* Table barangmasuk

[[https://1.bp.blogspot.com/-7Zoz3YoQNDs/YEDyBcowp2I/AAAAAAAANAU/zFjjvMJl1oIfkjHeL07uNP2MLiANgpUTgCLcBGAsYHQ/s320/Screenshot_20.jpg]]