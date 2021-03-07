# Limit 
MySQL menyediakan klausa LIMIT yang digunakan untuk menentukan jumlah record yang akan dikembalikan.
Klausa LIMIT memudahkan pengkodean hasil multi halaman atau penomoran halaman dengan SQL, dan sangat berguna pada tabel besar. Mengembalikan sejumlah besar rekaman dapat memengaruhi kinerja.

Sytax:
> SELECT * FROM Orders LIMIT 3;

[[https://1.bp.blogspot.com/-sLlVoIRCBHU/YEOyfAzov6I/AAAAAAAANCs/o3VGdRQzBoEu14YVlUdBL0crAq9g-0yhwCLcBGAsYHQ/s320/Screenshot_1.jpg]]

Saat kueri SQL di atas dijalankan, ini akan mengembalikan 3 catatan pertama.

> SELECT * FROM Orders LIMIT 3 OFFSET 2;

[[https://1.bp.blogspot.com/-nOwWqZ9EO-4/YEPDLMgJ69I/AAAAAAAANDQ/uLEAk63f1_AwrW8s3i_UysNYn8Fs389VQCLcBGAsYHQ/s0/Screenshot_5.png]]

> SELECT * FROM Orders LIMIT 2, 3;
Kueri SQL di bawah ini mengatakan "hanya mengembalikan 10 catatan, mulai dengan catatan 16 (OFFSET 15)"

[[https://1.bp.blogspot.com/-RhZFbWjYoTk/YEPDLPqcPbI/AAAAAAAANDU/iDEjNAKQvK4Gx9nC_Drmb5qAZchRgoFHwCLcBGAsYHQ/s0/Screenshot_6.png]]

# Order By
Dalam perintah SQL untuk menampilkan data pada suatu tabel kita menggunakan klausa SELECT. Hasil data yang ditampilkan akan diurutkan berdasarkan id. Namun jika kita ingin mengurutkan data berdasarkan urutan field tertentu kita bisa menggunakan klausa ORDER BY. Pada pengurutan menggunakan ORDER BY terdapat dua parameter yaitu Ascending (ASC) dan Descending (DESC).

ASC digunakan untuk mengurutkan data secara menaik dari yang terkecil sampai yang terbesar atau dari karakter pertama sampai abjad karakter yang terakhir. Secara default ORDER BY menggunakan parameter ASC. Artinya jika kita tidak menggunakan parameter setelah ORDER BY maka data yang dihasilkan akan diurutkan secara ASC. DESC digunakan untuk mengurutkan data secara menurun kebalikan dari ASC.

### Syntax
* Ascending
> SELECT * FROM PPDB

> ORDER BY nama;

[[https://1.bp.blogspot.com/-CgbHCGez8ZU/YEOyfLr77HI/AAAAAAAANC0/9QXU7aYLSz4MYzvFGAB8o-gmFD6A4O_zACLcBGAsYHQ/s0/Screenshot_2.jpg]]

Pada kasus ini data akan diurutkan berdasarkan urutan abjad dan apabila ada nama yang serupa maka pengurutan ditentukan menggunakan ID

> SELECT * FROM PPDB

> ORDER By nhun;

[[https://1.bp.blogspot.com/-hM5ebXEaVG4/YEOyf6vNYqI/AAAAAAAANC8/CQguAuwxy8AWih0CP_JUeZznnnHuYA8yQCLcBGAsYHQ/s320/Screenshot_5.jpg]]

Jika datanya adalah angka maka data akan diurutkan berdasarkan angka depan data bukan jumlah total data.

> SELECT * FROM PPDB

> ORDER BY nama, nhun;

[[https://1.bp.blogspot.com/-kSEt1eAFFAQ/YEPG4oZcLHI/AAAAAAAANDg/c7DiczLSXEQT4LudJSZgL0nlLVF82DGOQCLcBGAsYHQ/s320/Screenshot_7.png]]

Pada kasus ini proses pengurutan berdasarkan 2 kondisi yaitu pada nama dan nhun.

* Descending

> SELECT * FROM PPDB

> ORDER BY nama desc;

[[https://1.bp.blogspot.com/-qJ89dnvnRfQ/YEOyfFc1dLI/AAAAAAAANCw/pCAjMDdejvMUh08Mqg2Td1bkPgAIHgvxgCLcBGAsYHQ/s0/Screenshot_3.jpg]]

pada penggunaan descending hanya berbeda pada pengurutan datanya karena descending mengurutkan dari paling bawah ke atas.