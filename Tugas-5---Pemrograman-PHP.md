# Modul 4
### Input Form

Input dalam pemrograman web dapat dilakukan melalui form dalam halaman HTML. **Method Post** mengirimkan variabel ke server dalam bentuk environment variabel yang dikirim ke server (tidak muncul di url). **Method Get** mengirimkan variabel ke server dengan menggabungkannya dengan url. 

### Penanganan Input PHP
**PHP** dapat menangani variabel input melalui dua macam environment variabel yaitu **$_GET** dan **$_POST**.

# Latihan
### Bagian 1

Pada latihan dibagian 1 ini, pertama kali yang akan dibuat yaitu membuat form input HTML yang mana kode HTML mencakup beberapa hal berikut ini.
NIM, NAMA, Jenis Kelamin (Laki-laki/Perempuan), Program Studi (Sistem Informasi, Fisika, Biologi, Matematika). Bukalah aplikasi Notepad++ atau Sublime pada PC/Komputer lalu ketikkan kode berikut dan simpan file dengan nama **form.php**.

![2](https://user-images.githubusercontent.com/62317240/84578439-703c2400-adef-11ea-829e-606ee5160f68.JPG)

Berikut output dari kode diatas. 

![7](https://user-images.githubusercontent.com/62317240/84578377-dbd1c180-adee-11ea-8300-ed0f5db268ce.JPG)

Untuk form action merujuk pada file tabel output sedangkan method merujuk pada penamaan alias pada file output. 

Lalu yang kedua membuat penanganan input di **PHP**, dalam hal ini **PHP** dapat menangani variabel input melalui dua macam environment variabel yaitu **$_GET** dan **$_POST**. Pada latihan bagian 1 ini akan menggunakan variabel **$_POST**, ketikkan kode berikut pada Notepad++ lalu simpanlah file dengan nama **output1br.php**.

![3](https://user-images.githubusercontent.com/62317240/84578457-95309700-adef-11ea-9e37-bb5eb29b5d33.JPG)

Berikut output dari kode diatas. 

![8](https://user-images.githubusercontent.com/62317240/84578469-ae394800-adef-11ea-99eb-b38eb073dade.JPG)

Apabila data dari form tidak ter-input maka tampilan dari kode diatas akan seperti berikut. 

![8 copy](https://user-images.githubusercontent.com/62317240/84578479-cc9f4380-adef-11ea-8dff-b7d6b1f85ee4.jpg)

**echo $_POST["nim"] : $_POST** berfungsi untuk memanggil data yang telah diinputkan agar bisa ditampilkan dalam file action. Pemanggilan **method GET** menggunakan **$_GET**. Fungsinya sama dengan **$_POST**, yaitu membuat data agar bisa ditampilkan dalam file action (file tujuan). 

Ketiga yaitu jika kedua file tersebut selesai kita simpan dengan ekstensi file **HTML** dan **PHP**, kemudian menuju ke htdocs yaitu **(LocalDisk(C:)\xampp\htdocs)** lokasinya disesuaikan tempat installasi **XAMPP**. Setelah itu buatlah folder dengan nama **Latihan**, lalu simpan **form.php** dan **output1br.php** pada folder tersebut seperti gambar berikut.

![1](https://user-images.githubusercontent.com/62317240/84578485-ee98c600-adef-11ea-923c-01be900f9671.JPG)

### Bagian 2

Untuk latihan bagian 2, pertama yang akan dibuat yaitu membuat form input **HTML** yang mana kode **HTML** seperti berikut ini : NIM, Nama, Jenis Kelamin (Laki-laki/Perempuan) Alamat <TEXTAREA NAME="ALAMAT" ROWS=2 COLS=50> </TEXTAREA> Program Studi : FISIKA BIOLOGI MATEMATIKA SISTEM INFORMASI Bahasa Pemrograman yang dikuasai (PASCAL/DELPHI, C/C++, Visual Basic). Bukalah aplikasi Notepad++ atau Sublime pada PC/Komputer lalu ketikkan kode berikut dan simpan file dengan nama **formmhs.php**.

![4](https://user-images.githubusercontent.com/62317240/84578503-1425cf80-adf0-11ea-874b-9e4e81ad0d30.JPG)

Berikut output dari kode diatas. 

![IMG_20200614_032102](https://user-images.githubusercontent.com/62317240/84578535-59e29800-adf0-11ea-827e-14585f58ab8f.jpg)

Sama seperti latihan bagian 1, form action merujuk pada file tabel output sedangkan method merujuk pada penamaan alias pada file output.

Kedua yaitu membuat penanganan input di **PHP**, dalam hal ini **PHP** dapat menangani variabel input melalui dua macam environment variabel yaitu **$_GET** dan **$_POST**. Kali ini kita akan menggunakan variabel **$_POST**, ketikkan kode berikut pada Notepad++ lalu simpanlah file dengan nama **mhs.php**.

![5](https://user-images.githubusercontent.com/62317240/84578547-7e3e7480-adf0-11ea-9a20-377ce7e3a2dc.JPG)

![6](https://user-images.githubusercontent.com/62317240/84578553-8bf3fa00-adf0-11ea-806c-275f8c60a914.JPG)

Berikut output dari kode diatas. 

![11](https://user-images.githubusercontent.com/62317240/84578560-9ca47000-adf0-11ea-9335-16dd9616df81.jpg)

Untuk penjelasannya, **echo $_POST["nim"]; : $_POST** sendiri berfungsi untuk memanggil data yang telah diinputkan agar bisa ditampilkan di file action. Pemanggilan **method GET** menggunakan **$_GET**. Fungsinya sama dengan **$_POST**, yaitu membuat data agar bisa ditampilkan dalam file action (file tujuan).

**Sekian & Terima Kasih**