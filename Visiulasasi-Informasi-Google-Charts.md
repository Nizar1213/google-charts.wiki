Visualisasi Informasi

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

Kali ini merupakan dokumentasi proses pembuatan aplikasi laporan penjualan dengan tampilan kurang lebih seperti gambar dibawah ini.

![1,](https://user-images.githubusercontent.com/62318506/80783889-71015980-8ba5-11ea-812d-c31eb9836a88.png)


Untuk Apa Visualisasi Data? Manfaat dari visualisasi data diantaranya adalah:

Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus. Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses. Membantu pengguna untuk menentukan keputusan.

Framework yang digunakan pada visualisasi data ini adalah:

* Codeigniter v3.1.11 (PHP Framework)
* Uikit v3.4.0 (UI Framework)
* Google Charts (Visualization Framework)

**Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:

1. Unduh file master Codeigniter v3.1.11

2. Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. Nama folder yang kita gunakan adalah visin-gcharts.

3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

![16](https://user-images.githubusercontent.com/62318506/80784325-d0ac3480-8ba6-11ea-9b5d-0fedb7e0d980.PNG)


**Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.

Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.

Setelah itu menambah helper url di autoload agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url().

![3](https://user-images.githubusercontent.com/62318506/80783791-1cf67500-8ba5-11ea-8cce-4f77de87b6d0.PNG)


Membuat file views bernama visin.php

![4](https://user-images.githubusercontent.com/62318506/80783792-1e27a200-8ba5-11ea-8086-1d9de36fa0ce.PNG)


Setelah itu membuat controller bernama Visin.php (nama controller di codeigniter diawali dengan huruf kapital)

![17](https://user-images.githubusercontent.com/62318506/80784492-65af2d80-8ba7-11ea-93db-0b997cba6dd2.PNG)


Update file application/config/routes.php dengan mengganti default_controller menjadi seperti gambar dibawah ini

![6](https://user-images.githubusercontent.com/62318506/80783800-21229280-8ba5-11ea-9f6b-19d4fb850ad4.PNG)


Kemudian buka localhost/visin-gcharts hasilnya akan seperti dibawah ini

![7](https://user-images.githubusercontent.com/62318506/80783802-22ec5600-8ba5-11ea-9e92-fcca4bbb050c.PNG)


**Instalasi Google Charts**

Import librari Javascript google charts pada elemen head di file views visin.php

![8](https://user-images.githubusercontent.com/62318506/80783803-241d8300-8ba5-11ea-85bb-5c891baf338d.PNG)


Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter.

![9](https://user-images.githubusercontent.com/62318506/80783804-267fdd00-8ba5-11ea-85bf-f7018007baf6.PNG)


Buka localhost/visin-gcharts dan hasilnya akan seperti dibawah ini

![10](https://user-images.githubusercontent.com/62318506/80783810-28e23700-8ba5-11ea-9530-ce996b35860a.PNG)


**Menyiapkan Data dalam File JSON**

Mengunduh data json dari repository github
**Membaca File JSON**

Update file application/controllers/Visin.php menjadi seperti berikut ini:

![18](https://user-images.githubusercontent.com/62318506/80784805-6e543380-8ba8-11ea-918f-870eb021844d.PNG)


Menentukan Layout Visualisasi

Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita akan menentukan 5 grafik tersebut dalam layout berikut:

![19](https://user-images.githubusercontent.com/62318506/80784885-bd01cd80-8ba8-11ea-9f43-c6833a7790f7.png)


Update file visin.php menjadi seperti kode berikut:

![20](https://user-images.githubusercontent.com/62318506/80785061-4e713f80-8ba9-11ea-91ab-674fa90962f3.PNG)


**Algoritma Konversi**

Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.
Algoritma diatas dikonversi dalam PHP:

![21](https://user-images.githubusercontent.com/62318506/80785558-e6bbf400-8baa-11ea-9981-235b4fa337dc.PNG)


**Visualisasi**

Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:

![22](https://user-images.githubusercontent.com/62318506/80785728-719cee80-8bab-11ea-853e-0ae4f2f210b4.PNG)


Selanjutnya update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:

![23](https://user-images.githubusercontent.com/62318506/80785857-e839ec00-8bab-11ea-975a-b60586b11987.PNG)


Jalankan browser maka akan terlihat tampilan seperti berikut:

![24](https://user-images.githubusercontent.com/62318506/80785950-4797fc00-8bac-11ea-8483-c9ea33c74960.png)


**Data Penjualan Berdasarkan Sales**

Untuk membuat visualisasi penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:

![25](https://user-images.githubusercontent.com/62318506/80786045-947bd280-8bac-11ea-90ec-c5a8626afc61.PNG)


kemudian edit bagian function index

![26](https://user-images.githubusercontent.com/62318506/80786113-cdb44280-8bac-11ea-8527-6fc7a9a0fe57.PNG)


Update juga file view/visin.php menjadi seperti kode berikut:

![27](https://user-images.githubusercontent.com/62318506/80786196-048a5880-8bad-11ea-8e35-02a2816ce005.PNG)


Hasilnya akan seperti dibawah ini

![28](https://user-images.githubusercontent.com/62318506/80786266-3e5b5f00-8bad-11ea-95b9-4c40edd28dbc.PNG)

**Data Penjualan Berdasarkan Produk**

Update file controllers/Visin.php

![29](https://user-images.githubusercontent.com/62318506/80786697-a3638480-8bae-11ea-981e-cd5170a34508.PNG)


kemudian edit bagian function index

![26](https://user-images.githubusercontent.com/62318506/80786113-cdb44280-8bac-11ea-8527-6fc7a9a0fe57.PNG)


Update file views/visin.php

![30](https://user-images.githubusercontent.com/62318506/80786921-3ef4f500-8baf-11ea-89ba-ae2edd853c90.PNG)


Maka hasilnya akan seperti gambar dibawah ini

![31](https://user-images.githubusercontent.com/62318506/80786976-6b107600-8baf-11ea-9661-ba4975f226be.png)


**Data Penjualan Berdasarkan Bulan di Tahun Tertentu**

Update file controllers/Visin.php:

![32](https://user-images.githubusercontent.com/62318506/80787123-c9d5ef80-8baf-11ea-95f5-c2b251c144a9.PNG)

kemudian edit bagian function index

![26](https://user-images.githubusercontent.com/62318506/80786113-cdb44280-8bac-11ea-8527-6fc7a9a0fe57.PNG)

Selanjutnya, update juga file views/visin.php:

![33](https://user-images.githubusercontent.com/62318506/80787326-73b57c00-8bb0-11ea-821e-15c0672f03a5.PNG)


Maka hasilnya akan seperti dibawah ini

![34](https://user-images.githubusercontent.com/62318506/80787410-ac555580-8bb0-11ea-91ae-2a9fae0ed86f.PNG)


**Total Biaya Produk**

Update file controllers/Visin.php:

![35](https://user-images.githubusercontent.com/62318506/80787541-05bd8480-8bb1-11ea-8cd0-93d9a090f2b5.PNG)


kemudian edit bagian function index

![26](https://user-images.githubusercontent.com/62318506/80786113-cdb44280-8bac-11ea-8527-6fc7a9a0fe57.PNG)


Selanjutnya, update juga file views/visin.php:

![36](https://user-images.githubusercontent.com/62318506/80787782-ac098a00-8bb1-11ea-9973-bade59f2aed9.PNG)


Maka hasilnya akan seperti dibawah ini

![37](https://user-images.githubusercontent.com/62318506/80787803-b9267900-8bb1-11ea-9080-a77033cc8752.PNG)


Biaya @Produk Region

Update file controllers/Visin.php:

![38](https://user-images.githubusercontent.com/62318506/80787974-1fab9700-8bb2-11ea-82ad-d3bacbf2cf5f.PNG)


kemudian edit bagian function index

![26](https://user-images.githubusercontent.com/62318506/80786113-cdb44280-8bac-11ea-8527-6fc7a9a0fe57.PNG)


Selanjutnya, update juga file views/visin.php:

![39](https://user-images.githubusercontent.com/62318506/80788000-3356fd80-8bb2-11ea-9930-37e7b41a7183.PNG)


Maka hasilnya akan seperti dibawah ini

![37](https://user-images.githubusercontent.com/62318506/80787803-b9267900-8bb1-11ea-9080-a77033cc8752.PNG)
