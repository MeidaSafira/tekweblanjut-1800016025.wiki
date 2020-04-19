<h2>Langkah-langkah mengerjakan project buku alamat, sebagai berikut:</h2><br>
<h2><b>A. Instal Angular</b></h2><br>
Instal angular terlebih dahulu dengan mengetikkan perintah pada cmd NodeJs dengan mengetikkan <b> npm install -g @angular/cli di command promt </b><br>



![aaaaaaaaaaaaaa](https://user-images.githubusercontent.com/62318532/79678135-51237a80-8222-11ea-8490-f1f2f2e6956b.jpg)

Untuk melihat versi angular yang terinstal ketikkan perintah <b>ng –version</b>, maka akan muncul tampilan seperti berikut ini:<br>
![2 jpg](https://user-images.githubusercontent.com/62318532/79412142-f219f780-7fce-11ea-9da0-979ad1611682.png)<br><br>
<b>catatan:</b><br>
* Solusi saat gagal instal angularnya pertama coba instal saat koneksi jaringan stabil<br>
* Solusi kedua adalah uninstal npm lalu instal lagi<br>
* Solusi ke tiga, adalah uninstal npm lalu update yang versi terbaru<br>
untuk lebih jelasnya bisa baca di https://stackoverflow.com/questions/45293505/angular-cli-is-not-installed-in-windows<br><br><br>
<h2><b>B. Memulai Angular</b></h2>
<p align="justify">Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows dengan menuliskan perintah <b>ng new bukualamat</b>. Perintah tersebut akan menghasilkan output <b>Would you like to add Angular routing? (y/N). </b>Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.Selanjutnya akan muncul pertanyaan <b>Which stylesheet format would you like to use?</b>. <b>Pilihlah CSS</b> untuk membuat pengaturan style desain menggunakan CSS.<br></p>



![3 jpg](https://user-images.githubusercontent.com/62318532/79412211-1e357880-7fcf-11ea-8e1b-e76aaa62fb66.png)<br><br>
Untuk membuat project baru buku alamat caranya adalah dengan mengetikkan perintah <b>ng new bukualamat</b><br>
![4 jpg](https://user-images.githubusercontent.com/62318532/79412302-5046da80-7fcf-11ea-8c3e-b9fe3c4200f7.png)<br><br>

<h2><b>C. Struktur File Angular</b></h2><br>
<p align="justify">Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:<br></p>




![5 jpg](https://user-images.githubusercontent.com/62318532/79412438-b5023500-7fcf-11ea-9f0a-c447c271e476.png)<br><br>
<b>keterangan</b><br>
a. app-routing-module.ts untuk mengatur navigasi.<br>
b. app.component.css untuk membuat style desain user interface<br>
c. app.component.html untuk membuat desain user interface.<br>
d. app.component.spec.ts<br>
e. app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.<br>
f. app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.<br>

<h2><b>D. Memasang Template</b></h2>
<p align="justify">Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.<br>
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah <b>ng add @angular/material</b><br></p>


![6 jpg](https://user-images.githubusercontent.com/62318532/79412710-57221d00-7fd0-11ea-826f-bb2a69734e88.png)<br><br>

<p align="justify">MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.<br></p>

<h2><b>E. Menerapkan Template dalam Aplikasi</b></h2>
a. Memasukkan modul komponen Material Desain kedalam modul app.module.ts<br>
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:<br>


![7 JPG](https://user-images.githubusercontent.com/62318532/79413246-93a24880-7fd1-11ea-93c2-61befdc9a731.png)<br><br>

b. Memasukkan komponen desain pada app.component.html<br>
<p align="justify">Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:<br></p>

![8](https://user-images.githubusercontent.com/62318532/79413483-38bd2100-7fd2-11ea-8968-8a73296d3911.jpg)<br><br>

<p align="justify">Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).<br></p>

<h2><b>F. Membuat Desain UI </b></h2><br>
Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:<br>


![9 jpg](https://user-images.githubusercontent.com/62318532/79414014-c0eff600-7fd3-11ea-86de-b70fe4872d2a.png)<br><br>

<p align="justify">Pembuatan desain UI seperti tampilan diatas adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.<br></p>

Alur aktivitas yang akan kita buat adalah sebagai berikut:<br>

* Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.<br>
* Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.<br>

<h2><b>G. Membuat Toolbar </b></h2><br>
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:<br>
1. Tambahkan CSS pada file app.component.css dengan kode berikut ini:<br>

![10 jpg](https://user-images.githubusercontent.com/62318532/79414217-407dc500-7fd4-11ea-8f17-5e4b93b82f66.png)<br><br>

2. Tambahkan modul komponen Button pada app.module.ts<br>

![111 jpg](https://user-images.githubusercontent.com/62318532/79414271-686d2880-7fd4-11ea-8389-b0a4358ed3ec.png)
<br><br>
3. Tambahkan button pada app.component.html didalam Toolbar<br>

![12 jpg](https://user-images.githubusercontent.com/62318532/79414372-a23e2f00-7fd4-11ea-9454-2c7e8919d22f.png)<br><br>

<h2><b>H. Membuat Card Daftar Alamat</h2></b></h2><br>
a. Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.<br>

![13](https://user-images.githubusercontent.com/62318532/79414845-f1d12a80-7fd5-11ea-8dd1-46b5269ff362.jpg)<br><br>

b. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.<br>
![14](https://user-images.githubusercontent.com/62318532/79414857-f85fa200-7fd5-11ea-97d7-feff5dc4b0f3.jpg)<br><br><br>
![15 jpg](https://user-images.githubusercontent.com/62318532/79414946-33fa6c00-7fd6-11ea-984d-a70c6f808402.png)<br><br>

c. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.<br>
![16 jpg](https://user-images.githubusercontent.com/62318532/79414953-378df300-7fd6-11ea-8ed5-f81be230226d.png)<br><br>
hasilnya seperti ini:<br>
![9 jpg](https://user-images.githubusercontent.com/62318532/79414014-c0eff600-7fd3-11ea-86de-b70fe4872d2a.png)<br><br>

<h2><b>I. Membuat List Menu</h2></b><br>
<p align="justify">List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.<br></p>

![17](https://user-images.githubusercontent.com/62318532/79415263-17aaff00-7fd7-11ea-8f9d-3738ee3f2517.png)<br><br>
Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:<br>
1. Pada <b>app.module.ts</b>

![19](https://user-images.githubusercontent.com/62318532/79415336-593baa00-7fd7-11ea-8090-aefd5cb8842e.png)<br><br>
2. Pada <b>app.component.html</b><br>


![20](https://user-images.githubusercontent.com/62318532/79415338-5b9e0400-7fd7-11ea-8781-c462dbdfb3bd.png)<br><br>

<h2><b>J. Dialog Penambahan Alamat</h2></b><br>
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:<br>


![21](https://user-images.githubusercontent.com/62318532/79415581-f39bed80-7fd7-11ea-868d-e434739a7df7.png)<br><br>

Untuk menambahkan dialog ikuti langkah berikut:<br>
1. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts<br>
![22](https://user-images.githubusercontent.com/62318532/79415649-20e89b80-7fd8-11ea-8abf-f2c37e3a23b8.png)<br><br>
2. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:<br>
![23](https://user-images.githubusercontent.com/62318532/79415796-73c25300-7fd8-11ea-8d13-39cf0e8c9743.png)<br><br>

3. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:<br>
![24](https://user-images.githubusercontent.com/62318532/79415939-b8e68500-7fd8-11ea-814b-d725abdf0985.png)<br><br>

4. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.<br>
![25](https://user-images.githubusercontent.com/62318532/79415959-bedc6600-7fd8-11ea-8da7-864b30d6eb1a.png)<br><br>

5. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:<br>
![26](https://user-images.githubusercontent.com/62318532/79416089-111d8700-7fd9-11ea-89f7-24b5ad6fc3ac.png)<br><br>

6. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.<br>
![27](https://user-images.githubusercontent.com/62318532/79416096-1549a480-7fd9-11ea-9b68-f40a4c127db8.png)<br><br>

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.<br>
<p align="justify">Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.<br></p>

![31](https://user-images.githubusercontent.com/62318532/79478696-eb729b00-8035-11ea-8e5e-fdc86f5951b5.png)<br><br>
<br><br>

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.<br>


![32](https://user-images.githubusercontent.com/62318532/79479245-aef36f00-8036-11ea-82af-886d228486a7.png)<br><br>

<h2><b>K. Dialog Detail Alamat</h2></b><br>

![33](https://user-images.githubusercontent.com/62318532/79479500-098ccb00-8037-11ea-8f6a-c2d3c8bec28b.JPG)<br><br>

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:<br>
1. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.<br>

![34](https://user-images.githubusercontent.com/62318532/79479652-4658c200-8037-11ea-938c-e22de8371703.png)<br><br>
2. Tambahkan kode HTML berikut ini pada detail-alamat.component.html:<br>

![35](https://user-images.githubusercontent.com/62318532/79479803-7ef89b80-8037-11ea-8395-25588c55a65f.png)<br><br>
3. Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.<br>

![36](https://user-images.githubusercontent.com/62318532/79480589-80769380-8038-11ea-94ff-fe130534f644.png)<br><br>
4. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.<br>

![37](https://user-images.githubusercontent.com/62318532/79480781-c5022f00-8038-11ea-9853-ee5d6e3af0cb.png)<br><br>
Hasil Dialog Detail Alamat<br><br>

![33](https://user-images.githubusercontent.com/62318532/79479500-098ccb00-8037-11ea-8f6a-c2d3c8bec28b.JPG)<br><br>

<h2><b>L. Membuat Dialog Konfirmasi Hapus Data</h2></b><br>

![38](https://user-images.githubusercontent.com/62318532/79481546-da2b8d80-8039-11ea-9c9e-aa56edadc1d5.JPG)<br><br>
<p align="justify">Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.<br></p>

1. Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.<br>
![39](https://user-images.githubusercontent.com/62318532/79481792-2971be00-803a-11ea-99c3-cd5351ba928f.png)
<br><br>

2.  Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.<br>
![40](https://user-images.githubusercontent.com/62318532/79482111-8a999180-803a-11ea-93d3-59c4e7b36c7f.png)<br><br><br>
![41](https://user-images.githubusercontent.com/62318532/79482136-9422f980-803a-11ea-9e5e-6721295a34b1.png)<br><br><br>

3. Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.<br>
![42](https://user-images.githubusercontent.com/62318532/79482392-fc71db00-803a-11ea-8adf-8e86d491e750.png)<br><br><br>

4. menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.<br>
![43](https://user-images.githubusercontent.com/62318532/79482589-3e9b1c80-803b-11ea-9fde-0077baf79842.png)<br><br>
![44](https://user-images.githubusercontent.com/62318532/79482608-4490fd80-803b-11ea-82f9-a8812c5c58c8.png)<br><br>

<p align="justify">kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.<br></p>


<h2><b>M. Membuat Dialog Edit Data</b></b><br>
<p align="justify">Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.<br></p>


<h2><b>N.Komunikasi Angular dengan Server</h2></b><br>
<p align="justify">Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.
Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.<br></p>

<h2><b>O. Membuat API menggunakan Codeigniter</h2></b><br>
<p align="justify">Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.</p><br>

<p align="justify">API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)<br></p>

<h2><b>Instalasi Codeigniter</b></h2>
<p align="justify">Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.</p><br>

<p align="justify">saya menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.</p><br>

![45](https://user-images.githubusercontent.com/62318532/79483476-8f5f4500-803c-11ea-8055-371658d2e77b.png)<br><br>

Pastikan isi folder rest-api adalah seperti berikut ini:<br>

![46](https://user-images.githubusercontent.com/62318532/79483713-d3524a00-803c-11ea-9678-cdc6f436f4e1.png)

<b>Mengatur Koneksi HTTP Angular</b>
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.<br>

a. Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:<br>

![47](https://user-images.githubusercontent.com/62318532/79484037-4c51a180-803d-11ea-9dc1-1d41a30b4fd4.png)<br><br><br>
b. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.<br>

![48](https://user-images.githubusercontent.com/62318532/79484242-8e7ae300-803d-11ea-8fcb-b9df65968f48.png)<br><br><br>
c. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.<br>

![49](https://user-images.githubusercontent.com/62318532/79484417-cb46da00-803d-11ea-8504-5a625a2425d7.png)
<br><br><br>
d. Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:<br>

![50](https://user-images.githubusercontent.com/62318532/79484592-1660ed00-803e-11ea-8899-7d1efde11488.png)<br><br><br>
e. Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.<br>

![52](https://user-images.githubusercontent.com/62318532/79484914-9dae6080-803e-11ea-8015-550b59852f84.png)<br><br><br>

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.<br>

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:<br>

![53](https://user-images.githubusercontent.com/62318532/79485097-e0703880-803e-11ea-8eed-eff72b2a055c.png)<br><br><br>
Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.<br><br>


<h2><b>P. Menampilkan Data Server</b></h2><br>
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.<br>

Menyediakan Data pada API<br>
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:<br>

a. Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.<br>

![54](https://user-images.githubusercontent.com/62318532/79485455-76a45e80-803f-11ea-9ba9-554a0b327d27.png)<br><br><br>

b. Buatlah data sample dengan mengeksekusi kode sql berikut ini:<br>
![56](https://user-images.githubusercontent.com/62318532/79485792-ff22ff00-803f-11ea-97e9-04e545cf0ae1.png)<br><br><br>


c. Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.<br>

![57](https://user-images.githubusercontent.com/62318532/79486138-76f12980-8040-11ea-98ee-1e0439ba261a.png)<br><br><br>

d. Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.<br>
![58](https://user-images.githubusercontent.com/62318532/79486328-bcadf200-8040-11ea-9a9b-965f246ff8ce.png)<br><br><br>

<p align="justify">Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.</p><br>

<h2><b>Q. Menampilkan Data pada Aplikasi Angular</h2></b><br>
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:<br>
1. update file api.service.ts sehingga menjadi seperti kode berikut:<br>

![59](https://user-images.githubusercontent.com/62318532/79486759-5ecdda00-8041-11ea-8195-a0c7c58c8255.png)<br><br><br>

2. Update file app.component.ts.<br>
![60](https://user-images.githubusercontent.com/62318532/79487338-5033f280-8042-11ea-9453-24a216d323ba.png)<br><br><br>

3. update file app.component.html sehingga seperti pada kode berikut:<br>
![61](https://user-images.githubusercontent.com/62318532/79487652-cafd0d80-8042-11ea-9f13-41527f1be2b9.png)
<br><br><br>

<p align="justify">Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.<br>
sebelum</p><br>

![62](https://user-images.githubusercontent.com/62318532/79488142-7c9c3e80-8043-11ea-867b-af21329466ba.png)<br>
<br><br>
sesudah<br>
![63](https://user-images.githubusercontent.com/62318532/79488047-55de0800-8043-11ea-80b2-133350a60491.png)<br>
<br><br>


<h2><b>R. Menambahkan Data Baru</h2></b><br>
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:<br>

a. Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:<br>


![64](https://user-images.githubusercontent.com/62318532/79488504-064c0c00-8044-11ea-89bb-347e1c10c49c.JPG)<br><br><br>
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.<br>

b. buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:<br>
 
![65](https://user-images.githubusercontent.com/62318532/79488814-84a8ae00-8044-11ea-94a5-e30a1747b32a.png)<br><br><br>

<p align="justify">ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).</p><br>

<p align="justify">Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.</p><br>

c. buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
![66](https://user-images.githubusercontent.com/62318532/79489071-f4b73400-8044-11ea-91b2-3bb4d7314fc9.png)<br><br><br>

<p align="justify">Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).</p><br>
Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).<br>

d. tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:<br>

![67](https://user-images.githubusercontent.com/62318532/79489353-55467100-8045-11ea-837e-94c4d35e97a6.png)<br><br><br>

<h2><b>S. Membuat List Daftar Alamat Otomatis Diperbarui</h2></b><br>
<p align="align">Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:</p><br>

![69](https://user-images.githubusercontent.com/62318532/79626451-7cdb2d80-815a-11ea-8045-182d9cc78932.JPG)<br><br>

<h2><b>Menampilkan Data</h2></b><br>
<p align="align">Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:</p><br>
a. Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.<br>

![a](https://user-images.githubusercontent.com/62318532/79626674-17883c00-815c-11ea-9fe2-eb1767d2cd1f.png)<br><br>
<p align="align">Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).</p><br>

b. Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:<br>

![b](https://user-images.githubusercontent.com/62318532/79626746-a5642700-815c-11ea-8250-719731d59860.png)<br><br>
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data. <br>
c. buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:<br>

![c](https://user-images.githubusercontent.com/62318532/79626779-df352d80-815c-11ea-92bf-3c43312b2da2.png)<br><br>
Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.
d. buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:<br>

![d](https://user-images.githubusercontent.com/62318532/79626808-3804c600-815d-11ea-9edf-7889ee764d1e.png)<br><br>
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.<br><br>

<h2><b>Memperbarui Data</h2></b><br>
<p align="align">Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:</p>
a. buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).<br>

![e](https://user-images.githubusercontent.com/62318532/79626851-c1b49380-815d-11ea-8f8d-fe089dc643f2.png)<br><br>
b. sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:<br>

![f](https://user-images.githubusercontent.com/62318532/79626879-06d8c580-815e-11ea-8a72-0b8ca67cd428.png)<br><br>

<p align="align">Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.</p>

c. sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:<br>

![g](https://user-images.githubusercontent.com/62318532/79626927-620ab800-815e-11ea-8c41-f3b94133a87a.png)<br><br>

d. Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:<br>

![h](https://user-images.githubusercontent.com/62318532/79626994-e9582b80-815e-11ea-954f-18a2ceeaeb51.JPG)<br><br>
<p align="align">Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.</p><br><br>

<h2><b>Menghapus Data</h2></b><br>
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

![i](https://user-images.githubusercontent.com/62318532/79627112-bfebcf80-815f-11ea-9752-96b0b3e4fde9.png)<br><br>
Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.<br>


![j](https://user-images.githubusercontent.com/62318532/79627213-a6975300-8160-11ea-8080-a847f0ec31d8.png)<br><br><br><br>

<h2><b>Mendistribusikan Aplikasi ke Website</h2></b><br>
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:<br>

![k](https://user-images.githubusercontent.com/62318532/79627548-84eb9b00-8163-11ea-9830-aae319ccea41.JPG)<br><br>

Perintah tersebut akan menciptakan folder dist pada proyek Angular.<br>

![l](https://user-images.githubusercontent.com/62318532/79627838-f6c4e400-8165-11ea-8699-224b3028a3ff.JPG)<br><br>
<p align="align">File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.</p>

![jadi](https://user-images.githubusercontent.com/62318532/79627968-e8c39300-8166-11ea-8288-231b54c31a3e.JPG)<br><br>
File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.<br><br><br>

<h2><b>TAMPILAN PROJECT</h2></b><br>
* Mengubah data <br><br>

![edit](https://user-images.githubusercontent.com/62318532/79677492-33531700-821c-11ea-973b-655d971a2fde.JPG)<br><br>

* Hasil pengubahan data<br><br>

![stlhedit](https://user-images.githubusercontent.com/62318532/79677502-4e258b80-821c-11ea-8611-36e3dc7f849c.JPG)<br><br>

* Saat menanmbahkan alamat baru<br><br>
![tambah alamat baru](https://user-images.githubusercontent.com/62318532/79628025-78694180-8167-11ea-9b6b-683afa1da67c.JPG)<br><br>
* Saat selesai klik tombol simpan <br><br>
![setelah ditambah alamat baru](https://user-images.githubusercontent.com/62318532/79628085-13fab200-8168-11ea-857b-a72d312c0bea.JPG)<br><br>
* Tampilan menu detail<br><br>
![detail](https://user-images.githubusercontent.com/62318532/79628137-91bebd80-8168-11ea-9232-7ee72df7fc1e.png)<br><br>
* Tampilan hapus data<br><br>
![hapus s](https://user-images.githubusercontent.com/62318532/79628153-c03c9880-8168-11ea-9992-2526165e48ea.JPG)<br><br>
* Data setelah dihapus<br><br><br>
![ss hapus](https://user-images.githubusercontent.com/62318532/79628166-d0ed0e80-8168-11ea-8d18-b542d4896afa.JPG)<br><br>


<h2><b>Selanjutnya cara push project bukualamat di github</h2><br>
1. Pertama kita klik kanan pada folder project bukualamat, lalu klik “Git Bash Here”.<br>

![satu](https://user-images.githubusercontent.com/62318532/79677133-16b4e000-8218-11ea-97d7-0e0f794ed529.jpg)<br><br>

2. Maka akan tampil command git bash seperti dibawah ini, dan ketik perintah <b>git init</b><br>
![dua](https://user-images.githubusercontent.com/62318532/79677134-1caac100-8218-11ea-9cd4-694e407d32f0.jpg)<br><br>

3. Lanjut ketik perintah <b> git add</b><br>
![tiga jpg](https://user-images.githubusercontent.com/62318532/79677296-ebcb8b80-8219-11ea-8a1f-e11d8c0b9113.png)<br><br>
![empat jpg](https://user-images.githubusercontent.com/62318532/79677301-f25a0300-8219-11ea-9a5e-1f54acbb11c8.png)<br><br>

4. Bila anda baru pertama kali menggunakan software git, silahkan config user name anda, dengan mengetik <b>git config –global user.email "meida1800016025@webmail.uad.ac.id</b><br>
![lima jpg](https://user-images.githubusercontent.com/62318532/79677322-34834480-821a-11ea-96c5-94477a7bd42c.png)<br><br>

5. Selanjutnya ketik: <b>git commit –m bukualamat</b><br>
![enam jpg](https://user-images.githubusercontent.com/62318532/79677326-3b11bc00-821a-11ea-8a1b-d134a267b28c.png)<br><br>
![tujuh](https://user-images.githubusercontent.com/62318532/79677330-42d16080-821a-11ea-88b4-c19235cb080c.png)<br><br>

6. Berikutnya ketik perintah <b>git remote add origin https://github.com/MeidaSafira/tekweblanjut-1800016025.git
</b><br>
![delapan jpg](https://user-images.githubusercontent.com/62318532/79677354-9b086280-821a-11ea-9079-22cfeb341e9d.png)<br><br>

7. Ketikkan <b>git status</b><br>
![gitstatus jpg](https://user-images.githubusercontent.com/62318532/79677422-529d7480-821b-11ea-9b22-06d2a3150f6c.png)<br><br>

8. Lalu ketik <b>git push origin master</b>. Sampai disini, akan tampil jendela login keakun github, silahkan masukan username dan password github<br>

9. Sesaat kemudian, proses upload pun berlangsung.<br>
![sembilan](https://user-images.githubusercontent.com/62318532/79677355-9e9be980-821a-11ea-9663-57dcdfd23a5e.png)<br><br>

10. Hasilnya dapat dilihat pada guthub, seprti tampilan dibawah ini<br>
![sepuluh](https://user-images.githubusercontent.com/62318532/79677378-d4d96900-821a-11ea-8535-fa6b80188477.png)<br><br>

<h3>Sekian dari saya, Terima Kasih :)</h3>
<h3>By Meida Safira (1800016025)</h3>







