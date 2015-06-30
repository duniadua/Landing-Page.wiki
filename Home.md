TUTORIAL INSTALASI PROGRAM LANDING PAGE VERSI 01

Extract File zip yang diberikan
Klik kanan pada file ‘landingpage_ver1.zip’ dan pilih ‘Extract Here’. Setelah di extract akan terdapat 2 file, yaitu 1 file bertipe .sql dan 1 file pertipe .zip seperti yang ditunjukan pada gambar di bawah ini :

Mengupload data aplikasi di Cpanel
Buka halaman Cpanel anda dan masuk ke dalamnya. Klik icon ‘File Manager’ seperti yang ditunjukkan gambar di bawah ini :

Lalu, pastikan struktur folder yang ada di dalam Cpanel seperti yang ditunjukan oleh gambar di bawah ini :

Double click pada ‘public_html’ dan klik icon ‘Upload’ yang berada di top bar halaman Cpanel anda. Upload kan file landingpage.v01.zip di dalam folder ‘public_html’. Setelah itu, klik kanan pada file landingpage.v01.zip dan klik Extract seperti ditunjukan pada gambar di bawah ini :

Setelah itu, maka file-file yang berada di dalam folder landingpage_ver1.zip akan muncul. Dan file aplikasi telah berhasil terupload ke dalam Cpanel anda.
Setelah seluruh data berhasil di extract maka anda akan mendapatkan struktur folder seperti yang tunjukkan pada gambar di bawah ini :

Jika anda melakukan double klik pada ‘public_html’ maka, anda akan mendapatkan tampilan seperti di bawah ini :


Membuat database di dalam Cpanel 
Pergi ke halaman utama Cpanel anda, lalu klik MySQL® Databases seperti ditunjukan pada gambar di bawah ini :

Lalu buatlah database anda dalam kolom ‘Create New Database’ seperti yang ditunjukan pada gambar di bawa ini :

Lalu klik lah ‘Create Database’. Setelah selesai pergilah ke halaman utama Cpanel anda dan klik ‘phpMyadmin’ seperti yang ditunjukan pada gambar di bawah ini :

Setelah itu anda akan melihat database anda terdapat disana dalam keadaan kosong. Klik import pada bagian top bar, dan import database harigin1_dblanding.sql, sehingga anda akan mendapatkan tampilan seperti di bawah ini :


Mensetting Email Acount di Cpanel
Masuk ke halaman depan Cpanel anda dan lihat pada bagian Email – Accounts seperti yang ditunjukan di gambar yang ada di bawah ini :

Klik pada menu ‘Account’ dan anda akan mendapatkan tampilan seperti di bawah ini:


Pada menu ‘Add Email’ ini anda dapat membuat akun email anda yang akan digunakan di dalam program aplikasi yang dibuat.
Lalu anda dapat men scroll mouse ke arah bawah dan terdapat menu ‘Email Accounts’ seperti ditunjukkan pada gambar di bawah ini :

Pada menu ini anda dapat mensetting akun email yang telah dibuat, dengan cara klik pada button ‘More’ dan pilih ‘Configure Mail Client’. Di halaman tersebut anda dapat mensetting pengaturan email sesuai dnegan yang anda butuhkan. Jika anda menscroll mouse ke arah bawah, maka anda akan menemukan ‘Manual Setting’. Pada ‘Manual Setting’ inilah terdapat informasi-informasi seperti yang ditunjukkan pada gambar di bawah ini :


Pada gambar di atas terdapat informasi mengenai Non – SSL Settings, yang nantinya harus disamakan pada pengaturan landing page menggunakan landing page creator yang dijelaskan pada point ke lima.

Mensetting di Landing Page Creator
Bukalah browser anda, dan ketikkan alamat berikut ini :
http://www.hariginibaumulut.com/index.php/contributor
Setelah itu anda akan mendapatkan tampilan seperti yang ditunjukkan oleh gambar di bawah ini :

Login dengan username : ADMIN dan password : *******
Pada side bar terdapat beberapa menu, mari kita bahas satu persatu.
Mengeset Landing Page
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini anda dapat mengatur setup halaman depan untuk tema atau topik bahasan yang nantinya akan tampil di landing page anda. Pilih lah title yang diinginkan lalu klik ‘Save’.
Daftar Landing Page
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini anda dapat mengetahui mengenai daftar landing page yang ada.
Afiliasi
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini anda dapat menambahkan data distributor secara manual dan menghapus akun distributor yang sekiranya sudah tidak aktif secara manual juga.
Aktifasi Registered Member
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini anda dapat mengaktivasi akun-akun distributor yang ingin membuat landing page mereka masing-masing. 
Mengeset Parameter
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini lah yang terpenting, karena pada sub menu ‘Settingan Email’ anda harus menyamakan pengaturan yang telah dibuat pada ‘Email Accounts’ di Cpanel anda. Persamaan yang harus disamakan diantaranya :
Mailist Account  disamakan dengan  Nama Account (Domain atau username) di Cpanel
Smtp_host  disamakan dengan  Outgoing server di Cpanel
Smtp_pwd  disamakan dengan Password ‘Email Accounts’ di Cpanel
Smtp_port  disamakan dengan  SMTP Port di Cpanel
Private key  Khusus untuk private key dapat merequestnya ke team K-Link.
Lalu klik ‘Save’.
FTP Parameter
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini anda dilarang mengubahnya jika tidak benar-beanr mengerti. Biarkan saja isiannya, jangan ada yang dirubah.
Membuat User
Ketika anda mengklik menu ini, maka anda akan mendapatkan tampilan seperti yang ada pada gambar di bawah ini :

Pada menu ini anda dapat menambah account sebagai admin dalam landing page creator ini.
　　　　~ Sekian tutorial ini disampaikan, terima kasih ~
