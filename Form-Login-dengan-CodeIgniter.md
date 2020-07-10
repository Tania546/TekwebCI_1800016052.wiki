CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka.

***
`Langkah - langkah pembuatan Form Login dengan franework CI antara lain sebagai berikut :`

Buat Teman – teman yang belom menginstal php, supaya instal terlebih dahulu. Jika sudah instal, kita bisa mengecek nya dengan membuka `command prompt (cmd)` dengan perintah `php -v` maka kalo sudah terinstal hasil nya seperti di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87161631-ff553280-c2ee-11ea-81b6-e7efdc0ed119.png)

Lalu kita menginstal codeigniter 4, dengan cara buka browser kemudian cari CodeIgniter lalu klik `download v4.0.3`

![image](https://user-images.githubusercontent.com/62320821/87161783-31ff2b00-c2ef-11ea-85f5-69f89129447e.png)

Kemudian extract file hasil download, lalu pindahkan file yang tadi ke `htdocs` , setelah itu kita buat folder baru di dalam `htdocs` dengan nama folder `ci4App`

![image](https://user-images.githubusercontent.com/62320821/87161970-7b4f7a80-c2ef-11ea-8fa9-badc3a74f4c4.png)

Setelah kita buat folder `ci4App` maka kita coppy paste data yang tadi di download. Maka Seperti gambar di bawah ini : 

![image](https://user-images.githubusercontent.com/62320821/87162111-b0f46380-c2ef-11ea-9b81-64846b87ac17.png)

Selanjutnya kita buka cmd baru, kemudian untuk mejalankan nya kita bisa tulis perintah `php spark serve`

![image](https://user-images.githubusercontent.com/62320821/87162167-c23d7000-c2ef-11ea-8fb2-442ac4382eb4.png)

Untuk mengetes hasil instalasi gunakan browser dan buka alamat: `http://localhost:8080`

![image](https://user-images.githubusercontent.com/62320821/87162993-e5b4ea80-c2f0-11ea-8ddc-324a3c010ea7.png)

selanjutnya kita membuat `form login` dengan menggunakan CodeIgniter 4. Sebelumnya kita harus mempersiapkan database terlebih dahulu. Jangan lupa menghidupkan `xampp` terlebih dahulu

![image](https://user-images.githubusercontent.com/62320821/87163018-eea5bc00-c2f0-11ea-8d9d-044894487238.png)


Kemudian masuk ke browser ketik `localhost/phpMyAdmin `atau kalian juga bisa buat di `sqlyog`. Lalu kita membuat database, disini saya sudah membuat database dengan nama database nya yaitu `loginform`. Kemudian di dalam nya ada tabel user. 

![image](https://user-images.githubusercontent.com/62320821/87164456-fd8d6e00-c2f2-11ea-9ca6-c4adbde635f4.png)

![image](https://user-images.githubusercontent.com/62320821/87173322-c3769900-c2ff-11ea-9dab-31e369f92f9b.png)

Lalu kita buka kode editor di sini saya menggunakan `Sublime text`, kemudian kita pindahkan `ci4App` yang sudah kita download tadi dengan di drag ke Sublime text. Setelah itu buka folder `app > config > database.php `, Lalu kita isi data dari database yang sudah kita buat tadi, jangan sampai keliru nama database nya.

![image](https://user-images.githubusercontent.com/62320821/87164575-2150b400-c2f3-11ea-9465-c6afefb9363e.png)

Setelah di konfigurasikan, kita akan membuat `model` terlebih dahulu. `Klik kanan > new file.` Kita beri nama file nya `M_user.php` lalu save. Disini kita mengisi strukturnya  dengan codingan di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87164869-85737800-c2f3-11ea-80cb-3821154e4ac7.png)

Selanjutnya kita akan membuat `Controllers`, kemudian `klik kanan pada Controllers > new file`, lalu kita buat nama file nya dengan nama `Login.php.` 

![image](https://user-images.githubusercontent.com/62320821/87165023-bf447e80-c2f3-11ea-8336-65d5f7ba6876.png)

Kemudian kita buat views nya terlebih dahulu, dengan `klik kanan pada views > new file > user_form.php.` disini kita bisa menggunakan boostrap yaitu `form`, kemudian kita bisa coppy form nya sesuai yang di inginkan. Lalu kita tinggal edit codingannya

![image](https://user-images.githubusercontent.com/62320821/87165053-cc616d80-c2f3-11ea-9b40-6f8a1b368093.png)

![image](https://user-images.githubusercontent.com/62320821/87165186-003c9300-c2f4-11ea-909f-89842f514e5f.png)

Untuk mengakses data yang sudah kita buat tadi, buka `cmd` dan pastikan berada di dalam `htdocs` , nama projek kalian. Kemudian tuliskan perintah `php spark serve `

![image](https://user-images.githubusercontent.com/62320821/87165273-1ea28e80-c2f4-11ea-9065-4ea5d974fb54.png)

Cara mengakses views yang kita buat, kemudian kita bisa buka browser lalu` http://localhost:8080/Login` Maka ini tampilan `form` yang kita buat tadi, seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87165295-26623300-c2f4-11ea-88cd-7655de7fa236.png)

Kemudian kita buat function di dalam `Login`

![image](https://user-images.githubusercontent.com/62320821/87166345-a76dfa00-c2f5-11ea-94ef-2b386f32d672.png)

Lalu kita buat views nya terlebih dahulu , `views > new file > user_view.php.` disini kita bisa menggunakan bootstarp yaitu `jumbotron`

![image](https://user-images.githubusercontent.com/62320821/87166421-bf457e00-c2f5-11ea-8f71-40c96cf5cc14.png)

Kemudian kita buat controllers nya dengan cara `klik kanan pada controllers > new file > User.php`

![image](https://user-images.githubusercontent.com/62320821/87166443-ca98a980-c2f5-11ea-9b32-1ce7b3f05f14.png)

Maka kita lihat hasilnya dengan buka browser lalu ketik `http://localhost:8080/User` kemudian views dari `user` nya sudah tampil, seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87166508-df753d00-c2f5-11ea-86b9-bdb5ae35909c.png)

Kemudian kita membuat `fungsi logout`, dengan mengganti tulisan `Learn more` menjadi `Logout`,seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87166552-ee5bef80-c2f5-11ea-82b2-121760dca841.png)

![image](https://user-images.githubusercontent.com/62320821/87166589-00d62900-c2f6-11ea-9f8d-f142e4e3a98e.png)

Kemudian kita akan mencoba `Login` , disini kita cek terlebih dahulu email dan password. Maka buka di browser `localhost:8080/login`

![image](https://user-images.githubusercontent.com/62320821/87171241-9b396b00-c2fc-11ea-80c6-86d3f7c46eb1.png)

Maka kita membuat gagal Login. Kita masuk di bagian `Login.php` , maka jika gagal kita beri session. Ketika gagal maka akan muncul pemberitahuan `Username / password salah`

![image](https://user-images.githubusercontent.com/62320821/87171749-53ffaa00-c2fd-11ea-95fa-76e49978d4d6.png)
