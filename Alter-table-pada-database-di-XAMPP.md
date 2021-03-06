# Apa itu alter table?
Alter table merupakan perintah untuk merubah atau memodifikasi tabel yang sudah ada atau sebelumnya pernah kita buat, baik itu menambahkan kolom baru, modifikasi kolom ataupun menghapus kolom.

# Fungsi alter table
digunakan untuk mengubah struktur table pada suatu database. Pernyataan ALTER TABLE digunakan untuk menambahkan, menghapus, atau memodifikasi kolom dalam tabel yang ada. Pernyataan ALTER TABLE juga digunakan untuk menambah dan menghilangkan berbagai kendala pada tabel yang ada.

Macam-macam alter table:

1. Add
Alter table ini berfungsi untuk menambahkan sebuah field pada table.
> alter table supplier add tlp VARCHAR(255);

[[https://1.bp.blogspot.com/-3DdHcTVAolo/YEDx-7CK9aI/AAAAAAAAM_o/bDLex1KYkzsfFA_8Tf7eYQocZVY4WQR4gCLcBGAsYHQ/s320/Materike4nih.jpg]]

2. Add & after
Alter table ini sama dengan Add tetapi menambahkan field setelah nama field yang telah ditentukan karena pada dasarnya alter table add akan menempatkan field baru dipaling belakang.
> alter table barangmasuk add kode INT(25) after tglmasuk; 

[[https://1.bp.blogspot.com/-mZvgFBV5vjo/YEDyCOm_3GI/AAAAAAAANAk/nr-A7bOninomo7JqshT7NX_UxZ31iTXzQCLcBGAsYHQ/s320/Screenshot_24.jpg]]

3. Change
Alter table untuk mengubah nama field, pada alter table ini menggunakan after pada konfigurasinya.
> alter table barangmasuk change kurir petugas varchar(255) after nama_barang;

[[https://1.bp.blogspot.com/-mVyXbmXvZ10/YEDyCklnjSI/AAAAAAAANAs/WYX8xqYF3LEW-ikvCFUZh6IDqxj-grQ4gCLcBGAsYHQ/s320/Screenshot_26.jpg]]

[[https://1.bp.blogspot.com/-pAIWtieXlrU/YEDyCGHWPtI/AAAAAAAANAo/UtMHOLrM_-IGnHDv3RZNUO5AIEZcHgoJQCLcBGAsYHQ/s320/Screenshot_25.jpg]]

4. Modify
Alter table yang memiliki fungsi untuk mengubah tipe data pada sebuah field.
> alter table barang,asuk modify petugas int(255) after tglmasuk;

[[https://1.bp.blogspot.com/-KN6uE0lHVjI/YEDyDJX_kfI/AAAAAAAANAw/FJbKOYdemgweyKqnxot7nKnQglxtyxaBACLcBGAsYHQ/s320/Screenshot_27.jpg]]

[[https://1.bp.blogspot.com/-H5mGJyG3wZg/YEDyDmMxZ-I/AAAAAAAANA8/iRg5B5DJmB0dLxUxboDlSqlgaGyBfUDYgCLcBGAsYHQ/s320/Screenshot_30.jpg]]

5. Drop
Alter table untuk menghapus field dari sebuah table.
> alter table barangmasuk drop kurir;

