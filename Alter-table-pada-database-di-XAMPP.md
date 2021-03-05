# Apa itu alter table?
Alter table merupakan perintah untuk merubah atau memodifikasi tabel yang sudah ada atau sebelumnya pernah kita buat, baik itu menambahkan kolom baru, modifikasi kolom ataupun menghapus kolom.

# Fungsi alter table
digunakan untuk mengubah struktur table pada suatu database. Pernyataan ALTER TABLE digunakan untuk menambahkan, menghapus, atau memodifikasi kolom dalam tabel yang ada. Pernyataan ALTER TABLE juga digunakan untuk menambah dan menghilangkan berbagai kendala pada tabel yang ada.

Macam-macam alter table:

1. Add
Alter table ini berfungsi untuk menambahkan sebuah field pada table.
> alter table barang add ketegori varchar(255);

2. Add & after
Alter table ini sama dengan Add tetapi menambahkan field setelah nama field yang telah ditentukan karena pada dasarnya alter table add akan menempatkan field baru dipaling belakang.
> alter table barang add kurir varchar(255) after nama_barang; 

3. Change
Alter table untuk mengubah nama field, pada alter table ini menggunakan after pada konfigurasinya.
> alter table barang change kurir petugas varchar(255) after nama_barang;

4. Modify
Alter table yang memiliki fungsi untuk mengubah tipe data pada sebuah field.
> alter table barang modify petugas int(255) after nama_barang;

5. Drop
Alter table untuk menghapus field dari sebuah table.
> alter table barang drop kategori;

