# MEMBUAT APLIKASI CRUD
***
Pertama-tama kita menghubungkan localhost dengan cara buka cmd lalu masuk ke folder nya yaitu `xampp > htdocs > ci4App` kemudian tulis perintah `php spark serve`

![image](https://user-images.githubusercontent.com/62320821/87800779-0513c080-c879-11ea-90a9-c992c02447cc.png)

Lalu jangan lupa menghidupkan `xampp `terlebih dahulu

![image](https://user-images.githubusercontent.com/62320821/87800821-165ccd00-c879-11ea-86ce-122862d75473.png)

### Menampilkan data 
Membuat fungsi untuk menampilkan data yang ada di dalam database, Didalam `M_user` kita tambahkan fungsi `get_user`

![image](https://user-images.githubusercontent.com/62320821/87800916-33919b80-c879-11ea-908b-0defad1fb59f.png)

### Membuat Controller user
Kemudian buat controller untuk menampilkan viewnya, lalu buat dengan nama `user`, seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/87800940-39877c80-c879-11ea-938f-32dd753bde57.png)

Kode diatas berfungsi untuk menampilkan data yang sudah kita buat di database ke dalam view `user_view` yang akan kita buat.

### Menambahkan Data baru / Halaman User View 
Buka folder `Views` buat file dengan nama `user_view`, kemudian ikuti seperti gambar ini:

![image](https://user-images.githubusercontent.com/62320821/87801830-84ee5a80-c87a-11ea-8bb1-b479a9774645.png)
![image](https://user-images.githubusercontent.com/62320821/87801854-8ddf2c00-c87a-11ea-9989-a22b4348a9df.png)

Terdapat fungsi `hapusData` dengan parameter id yang akan dikirm ke dalam `button delete`. Jika `button delete` di klik maka akan muncul dialog `konfirmasi`, jika `OK` di klik maka akan mengarah ke controller user method delete dan membawa parameter id sesuai data yang di pilih. Kemudian di atribut buttonnya di tambahkan `onclick="hapusData(<?= $row['user_id']; ?>)" ` untuk memanggil fungsi yang ada pada `javascript` tersebut.

![image](https://user-images.githubusercontent.com/62320821/87801933-a6e7dd00-c87a-11ea-97f1-cc97a9b9711c.png)

### Halaman data
![image](https://user-images.githubusercontent.com/62320821/87803190-5bcec980-c87c-11ea-84e2-b2db5a40a527.png)

Bila diperhatikan atribut formnya yaitu `action="/user/save" method="POST"` artinya ketika tombol `save` di klik maka akan diarahkan dengan controller user dan memanggil fungsi save yang akan kita buat nanti dan juga menggunakan `method POST` untuk `mengirim data.`

### Halaman Edit data
![image](https://user-images.githubusercontent.com/62320821/87803216-61c4aa80-c87c-11ea-9ce5-bc3710f74c39.png)

### Membuat fungsi untuk menambahkan data pada model
![image](https://user-images.githubusercontent.com/62320821/87803354-8c166800-c87c-11ea-87cb-f3f0fd5a2504.png)

### Membuat fungsi untuk menghapus data pada model
![image](https://user-images.githubusercontent.com/62320821/87803368-90428580-c87c-11ea-99b6-5cc0fcf7e56d.png)

### Membuat fungsi untuk update data pada model
![image](https://user-images.githubusercontent.com/62320821/87803425-a4868280-c87c-11ea-9ce1-ecac03985466.png)

### Membuat fungsi tambah data di controller user
![image](https://user-images.githubusercontent.com/62320821/87803438-a94b3680-c87c-11ea-92aa-4993bbb461eb.png)

### Membuat fungsi Delete
![image](https://user-images.githubusercontent.com/62320821/87803457-afd9ae00-c87c-11ea-8500-a466fa6c2e49.png)

### Fungsi Edit dan Update data
![image](https://user-images.githubusercontent.com/62320821/87803548-ced84000-c87c-11ea-963a-4922becbc604.png)

### Hasil

Login :

![image](https://user-images.githubusercontent.com/62320821/87805148-18c22580-c87f-11ea-95b8-ad85e1f87d97.png)

Jika `Email` dan `Password` salah maka ada pemberitahuan nya

![image](https://user-images.githubusercontent.com/62320821/87805162-1e1f7000-c87f-11ea-9eae-9b4a474a9177.png)

Tampilan Halaman user Ketika berhasil login dan Menampilkan Data user :

![image](https://user-images.githubusercontent.com/62320821/87806744-8bcc9b80-c881-11ea-89bb-27ce617b40b7.png)

Ketika tombol tambah data di klik, akan mengarah ke halaman untuk menambah data user :

![image](https://user-images.githubusercontent.com/62320821/87806765-9424d680-c881-11ea-92b7-2d5eb84f9053.png)

Kembali ke halaman user setelah tombol save di klik dan menampilkan data termasuk yang sudah ditambahkan :

![image](https://user-images.githubusercontent.com/62320821/87806834-a6067980-c881-11ea-991b-a410d2b8b4bd.png)

Menampilkan dialog konfirmasi ketika tombol delete di klik untuk menghapus data :

![image](https://user-images.githubusercontent.com/62320821/87806846-ab63c400-c881-11ea-8c17-9b73ae53cde3.png)

Menampilkan halaman edit data ketika tombol edit di klik dan melakukan edit data pada form :

![image](https://user-images.githubusercontent.com/62320821/87806855-af8fe180-c881-11ea-9356-a89a53d9ed6c.png)

Tampilan ketika data sudah berhasil di edit :

![image](https://user-images.githubusercontent.com/62320821/87806867-b4ed2c00-c881-11ea-8df3-27deed2ff6de.png)


