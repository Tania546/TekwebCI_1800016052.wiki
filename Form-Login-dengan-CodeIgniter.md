CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka.

***
`Langkah - langkah pembuatan Form Login dengan franework CI antara lain sebagai berikut :`

Buat Teman – teman yang belom menginstal php, supaya instal terlebih dahulu. Jika sudah instal, kita bisa mengecek nya dengan membuka command prompt (cmd) dengan perintah `php -v` maka kalo sudah terinstal hasil nya seperti di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87161631-ff553280-c2ee-11ea-81b6-e7efdc0ed119.png)

Lalu kita menginstal codeigniter 4, dengan cara buka browser kemudian cari codeigniter lalu klik download yang v4.0.3

![image](https://user-images.githubusercontent.com/62320821/87161783-31ff2b00-c2ef-11ea-85f5-69f89129447e.png)

Kemudian extract file hasil download, lalu pindahkan file yang tadi ke htdocs setelah itu kita buat folder baru di dalam htdocs dengan nama folder `ci4App`

![image](https://user-images.githubusercontent.com/62320821/87161970-7b4f7a80-c2ef-11ea-8fa9-badc3a74f4c4.png)

Setelah kita buat folder ci4App maka kita coppy paste data yang tadi di download. Maka Seperti gambar di bawah ini : 

![image](https://user-images.githubusercontent.com/62320821/87162111-b0f46380-c2ef-11ea-9b81-64846b87ac17.png)

Selanjutnya kita buka cmd baru, kemudian untuk mejalankan nya kita bisa tulis perintah `php spark serve`

![image](https://user-images.githubusercontent.com/62320821/87162167-c23d7000-c2ef-11ea-8fb2-442ac4382eb4.png)

Untuk mengetes hasil instalasi gunakan browser dan buka alamat: `http://localhost:8080`

![image](https://user-images.githubusercontent.com/62320821/87162993-e5b4ea80-c2f0-11ea-8ddc-324a3c010ea7.png)

selanjutnya kita membuat `form login` dengan menggunakan CodeIgniter 4. Sebelumnya kita harus mempersiapkan database terlebih dahulu. Jangan lupa menghidupkan xampp terlebih dahulu

![image](https://user-images.githubusercontent.com/62320821/87163018-eea5bc00-c2f0-11ea-8d9d-044894487238.png)

Kemudian masuk ke browser ketik `localhost/phpMyAdmin `atau kalian juga bisa buat di `sqlyog`. Lalu kita membuat database, disini saya sudah membuat database dengan nama database nya yaitu praktikum. Kemudian di dalam nya ada tabel user. 
