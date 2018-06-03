# Selamat datang di Docker Fundamental by KLAS wiki!
Wiki ini ditulis untuk menjelaskan langkah-langkah yang terdapat pada berkas [Docker Cheatsheet En](../blob/master/docker-cheatsheet-en) dalam **Bahasa Indonesia**.

## Virtualisasi
Virtualisasi merupakan sebuah teknik untuk menyembunyikan karakteristik fisik dari sumber daya komputer dari bagaimana cara sistem lain, aplikasi atau pengguna berinteraksi dengan sumber daya tersebut. Hal ini termasuk membuat sebuah sumber daya tunggal (seperti server, sebuah sistem operasi, sebuah aplikasi, atau peralatan penyimpanan terlihat berfungsi sebagai beberapa sumber daya logikal atau dapat juga termasuk definisi untuk membuat beberapa sumber daya fisik (seperti beberapa peralatan penyimpanan atau server) terlihat sebagai satu sumber daya logikal<sup>[[1](http://blog.stimednp.ac.id/rifaldi/2015/01/14/pengertian-virtualisasi/)]</sup>.
### Level Virtualisasi
1. Level perangkat keras<br>
Jenis virtualisasi ini benar-benar langsung mengena kepada perangkat keras. Contohnya adalah arsitektur dari prosesor yang digunakan akan berpengaruh terhadap hal ini. Hardware Level memiliki 2 macam tipe yaitu Full Virtualization & Bare Metal Virtualization.<br><br>
1.1 Full Virtualization<br>
Virtualisasi ini kita menjalankan aplikasi virtualisasi di atas sistem operasi yang sedang berjalan. Tipe virtualisasi ini cocok untuk teman-teman yang sedang belajar.<br><br>
1.2 Bare Metal Virtualization<br>
Tidak ada Host OS yang berjalan, dalam kata lain sistem oeprasinya adalah aplikasi virtualisasi itu sendiri. Dengan begini maka seluruh resource dari komputer dikendalikan oleh Aplikasi tersebut.<br><br>
2. Level sistem operasi<br>
Tipe virtualisasi ini sering juga disebut dengan OS Container. Dimana aplikasi virtualisasi menggunakan kernel dari sistem operasi yang sedang digunakan pada komputer HOST.
3. Level aplikasi<br>
Tipe virtualisasi ini sering disebut dengan Application Container. Jika pada OS Level si aplikasi virtualisasi mengambil kernel dari sistem operasi yang digunakan pada host maka application level mengambil sebuah aplikasi berserta library, konfigurasi, dan semua hal yang dibutuhkan. Tipe virtualisasi seperti ini sering digunakan oleh seorang Developer untuk mempermudah pekerjaan. Contoh dari tipe virtualisasi ini adalah Docker.

## Pengenalan Docker
Docker merupakan layanan berbasis kontainer yang dapat memudahkan pengembang untuk membangun aplikasi, menyimpannya kedalam kontainer dan mendistribusikannya ke berbagai macam mesin. Docker dikembangkan dibawah naungan lisensi [Apache versi 2.0](https://www.apache.org/licenses/LICENSE-2.0.html).


Aplikasi yang berjalan dengan kontainer masuk pada kategori virtualisasi aplikasi.
