# Limit 
MySQL menyediakan klausa LIMIT yang digunakan untuk menentukan jumlah record yang akan dikembalikan.
Klausa LIMIT memudahkan pengkodean hasil multi halaman atau penomoran halaman dengan SQL, dan sangat berguna pada tabel besar. Mengembalikan sejumlah besar rekaman dapat memengaruhi kinerja.

Sytax:
> SELECT * FROM Orders LIMIT 30";
Saat kueri SQL di atas dijalankan, ini akan mengembalikan 30 catatan pertama.

> SELECT * FROM Orders LIMIT 10 OFFSET 15";
> SELECT * FROM Orders LIMIT 15, 10";
Kueri SQL di bawah ini mengatakan "hanya mengembalikan 10 catatan, mulai dengan catatan 16 (OFFSET 15)"

# Order By
Dalam perintah SQL untuk menampilkan data pada suatu tabel kita menggunakan klausa SELECT. Hasil data yang ditampilkan akan diurutkan berdasarkan id. Namun jika kita ingin mengurutkan data berdasarkan urutan field tertentu kita bisa menggunakan klausa ORDER BY. Pada pengurutan menggunakan ORDER BY terdapat dua parameter yaitu Ascending (ASC) dan Descending (DESC).

ASC digunakan untuk mengurutkan data secara menaik dari yang terkecil sampai yang terbesar atau dari karakter pertama sampai abjad karakter yang terakhir. Secara default ORDER BY menggunakan parameter ASC. Artinya jika kita tidak menggunakan parameter setelah ORDER BY maka data yang dihasilkan akan diurutkan secara ASC. DESC digunakan untuk mengurutkan data secara menurun kebalikan dari ASC.