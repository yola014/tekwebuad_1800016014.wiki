Welcome to the tekwebuad_1800016014 wiki!
- Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.

Untuk mengeksekusi Javascript sebagai bahasa server diperlukan engine yang cepat dan mempunyai performansi yang bagus. Engine Javascript dari Google bernama V8-lah yang dipakai oleh Node.js yang juga merupakan engine yang dipakai oleh browser Google Chrome.

- ekosistem sistem operasi perangkat saya menggunakan win7, intel(R)core 2, RAM 2gb, system type 32bit

-  langkah-langkah untuk melakukan istalasi NodeJS pada sistem operasi komputer 
1.  Download node.js
Bagi pengguna Windows, NodeJS Installer tersedia pada situs resmi NodeJS, yakni dialamat https://nodejs.org/download/. Pilih Windows Installer dan jangan lupa untuk menyesuaikan kondisi versi Windows pembaca, apakah sistem dengan 32 bit atau 64 bit.

2. Memasang node.js
Pada praktik ini menggunakan OS Windows 7. Berikut adalah detail langkah-langkah yang perlu pembaca ketahui :

*Lakukan instalasi step by step seperti biasa.
*Sesampai pada bagian Custom Setup, pembaca perlu berhenti sejenak dan memahami bahwa Installer NodeJS akan melakukan pengesetan otomatis Path NPM / Node pada environment variable Windows.

3.Cek instalasi node js
Untuk melakukan verifikasi apakah NodeJS / NPM telah terpasang dengan sempurna di Windows, pembaca hanya cukup membuka CMD (Command Line) Windows dan mengetikkan perintah npm  kemudian Enter

4.Mengetes service node js
Buat folder baru di dalam folder Documents user dengan nama NodeTest atau apapun.

Simpan di dalam folder yang tadi telah pembaca buat dengan nama index.js atau terserah pembaca (dengan catatan harus berekstensi .js).
Buka CMD dan masuklah ke folder yang telah pembaca buat melalui Command CMD (Asumsikan bahwa default folder saat CMD dibuka pertama kali adalah C:\User\[Computer Name]\) :

Setelah berhasil masuk ke dalam foder NodeTest kemudian ketik perintah berikut :
node index.js
Buka browser dan masuklah ke alamat http://127.0.0.1:9001 atau http://localhost:9001

- Cantumkan hasil instalasi berupa screenshot versi nodejs dan npm yang berhasil dipasang
