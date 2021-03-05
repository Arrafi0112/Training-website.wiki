# Apa itu MySQL Wildcard?
Karakter pengganti MySQL adalah karakter yang membantu pencarian data yang cocok dengan kriteria kompleks. Karakter pengganti digunakan bersama dengan operator perbandingan LIKE atau dengan operator perbandingan TIDAK SUKA.

# Mengapa menggunakan WildCard?
Jika Anda terbiasa menggunakan SQL, Anda mungkin berpikir bahwa Anda dapat mencari data kompleks apa pun menggunakan klausa SELECT dan WHERE. Lalu mengapa menggunakan Wildcard?
penggunaan wildcard dalam pencarian informasi yang diinginkan menjadi lebih mudah karena menyederhanakan kueri jadi seperti penggunaan skrip.

> SELECT * FROM barang
WHERE harga LIKE '50%';
Menemukan nilai apa pun yang dimulai dengan 50.

> SELECT * FROM barang
WHERE harga LIKE '%00%';
Menemukan nilai apa pun yang memiliki 00 di posisi mana pun.

> SELECT * FROM barang
WHERE harga LIKE '%_00%';
Menemukan nilai apa pun yang memiliki 00 di posisi kedua dan ketiga.

> SELECT * FROM barang
WHERE harga LIKE '5_%_%';
Menemukan nilai apa pun yang dimulai dengan 5 dan setidaknya memiliki panjang 3 karakter.

> SELECT * FROM barang
WHERE harga LIKE '%5';
Menemukan nilai apa pun yang diakhiri dengan 5.

> SELECT * FROM barang
WHERE harga LIKE '_3%5';
Menemukan nilai apa pun yang memiliki 3 di posisi kedua dan diakhiri dengan 5.