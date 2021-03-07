# Apa itu MySQL Wildcard?
Karakter pengganti MySQL adalah karakter yang membantu pencarian data yang cocok dengan kriteria kompleks. Karakter pengganti digunakan bersama dengan operator perbandingan LIKE atau dengan operator perbandingan TIDAK SUKA.

# Mengapa menggunakan WildCard?
Jika Anda terbiasa menggunakan SQL, Anda mungkin berpikir bahwa Anda dapat mencari data kompleks apa pun menggunakan klausa SELECT dan WHERE. Lalu mengapa menggunakan Wildcard?
penggunaan wildcard dalam pencarian informasi yang diinginkan menjadi lebih mudah karena menyederhanakan kueri jadi seperti penggunaan skrip.

> SELECT * FROM barang keluar
WHERE harga LIKE '50%';

[[https://1.bp.blogspot.com/-DgnuTtaP650/YEDyDy9Zz8I/AAAAAAAANBA/4mccHkRBUe8fRb8MxFDFpLHtroDpB9XRACLcBGAsYHQ/s320/Screenshot_31.jpg]]

[[https://1.bp.blogspot.com/-7GfMkj06h3Q/YEDyED36dpI/AAAAAAAANBI/VI8bulz-nXwOziXyAXlfJDheUUvs6mM3gCLcBGAsYHQ/s320/Screenshot_32.jpg]]

Menemukan nilai apa pun yang dimulai dengan 50.

> SELECT * FROM barang keluar
WHERE harga LIKE '%00%';

[[https://1.bp.blogspot.com/-Jof2rDq1nNM/YEDyEQ0k7UI/AAAAAAAANBM/dru2czsdcacL_EsPoWJqGfyU38EJNMj5gCLcBGAsYHQ/s320/Screenshot_33.jpg]]

[[https://1.bp.blogspot.com/-z8vWNfKwzrY/YEDyEsJv1wI/AAAAAAAANBQ/Nh8ITAzCh-kLz4QaAdhTIb3sD8HWFjPYwCLcBGAsYHQ/s320/Screenshot_34.jpg]]

Menemukan nilai apa pun yang memiliki 00 di posisi mana pun.

> SELECT * FROM barang keluar
WHERE harga LIKE '%_00%';

[[https://1.bp.blogspot.com/-77FuFGMirTI/YEDyE0ARItI/AAAAAAAANBU/nhEpcnVLiCUKN9KEICsXJQZrQZH2DRu8ACLcBGAsYHQ/s320/Screenshot_35.jpg]]

Menemukan nilai apa pun yang memiliki 00 di posisi kedua dan ketiga.

> SELECT * FROM barang keluar
WHERE harga LIKE '5_%_%';

[[https://1.bp.blogspot.com/-gzcVeMoVhwI/YEDyFS_fSnI/AAAAAAAANBg/tcEA0tJOpyMNjbm4WFg6HP8Ld8lpuIdZgCLcBGAsYHQ/s320/Screenshot_38.jpg]]

Menemukan nilai apa pun yang dimulai dengan 5 dan setidaknya memiliki panjang 3 karakter.

> SELECT * FROM barang
WHERE harga LIKE '%5';

[[https://1.bp.blogspot.com/-I4RlG72c15Q/YEDyFsO3vlI/AAAAAAAANBk/apxDiLxJ0EghfnPtkvzaQkAn-FhQjDiQwCLcBGAsYHQ/s320/Screenshot_39.jpg]]

Menemukan nilai apa pun yang diakhiri dengan 5.
