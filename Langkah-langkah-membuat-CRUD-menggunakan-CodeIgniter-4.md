 CRUD  (Create, read, update, delete) adalah cara yang sangat basic ketika ingin mengetahui suatu framework bahasa pemrograman. Melalui CRUD, kita akan bisa mengembangkannya ke tahap lain. Misalnya join, order by, group by dan lain-lain. Intinya, kita membutuhkan pengetahuan bagaimana suatu framework bekerja melalui contoh manajemen CRUD.
Sebelum membuat tabel di mysql, aktifkan terlebih dahulu xampp dan codeigniter 4. Ketikkan perintah php spark serve di cmd folder ci 4.
1. Membuat Tabel di mysql
   * pertama buatlah tabel di localhost:/myphpAdmin. Pada tugas sebelumnya kita pernah membuat database dengan nama datauser, setelah itu buatlah tabel 
     yang berisi id, nama, dan password kita beri nama m_data.

![db1](https://user-images.githubusercontent.com/62318343/87800480-0648eb80-c881-11ea-87e3-f3c751671d1c.PNG)

   * Isikan tabel dengan data yang  ada. misalnya seperti data di bawah berikut
![db2](https://user-images.githubusercontent.com/62318343/87800483-06e18200-c881-11ea-9c4a-63f234004bb4.PNG)


2. Koneksikan ke database
   * Mengkonfigurasi database dan codeIgniter 4, pertama buka folder yang telah dibuat yakni crudci4 di visual studio code kemudian cari file environment (env). Ubahlah jenis file dengan memberikan tanda titik (.) diawal menjadi .env agar menjadi sistem untuk diproses. Lalu ganti perintah di bawah, 
       -database.default.hostname = localhost
       -database.default.database = ci4
       -database.default.username = root
       -database.default.password = root
       -database.default.DBDriver = MySQLi
	menjadi seperti ini,

![ENV](https://user-images.githubusercontent.com/62318343/87802031-2a0d3100-c883-11ea-87bc-cd7e148719f6.PNG)

	jangan lupa mengubah cli environment = production, menjadi development
   * Karena kita masih menggunakan metode MVC (Model views Controller) maka  hanya 3 folder yang ini akan dipakai. 

3. Membuat Controller User
   * Buatlah file di App/Controller/data_user.php, lalu ketikkan perintah seperti di bawah ini.  

![data_user](https://user-images.githubusercontent.com/62318343/87800469-03e69180-c881-11ea-90ca-4fae5fadfd59.png)

![data_user2](https://user-images.githubusercontent.com/62318343/87800478-05b05500-c881-11ea-9894-0d66408c8e97.PNG)

4. Membuat Model User
   * Buatlah file app/Models/model_user.php, lalu ketikkan perintah di bawah ini.
![model_user](https://user-images.githubusercontent.com/62318343/87800486-077a1880-c881-11ea-935b-d932259b7fc9.PNG)

![model_user2](https://user-images.githubusercontent.com/62318343/87800487-0812af00-c881-11ea-8edc-f5f1205bf564.PNG)

5. Membuat Views User
   * Buatlah file app/Views/view_user.php, lalu ketikkan perintah seperti di bawah ini

6. Hubungkanlah project kali ini dengan project sebelumnya dengan menambah pemanggilan file view_user.php ke dalam file login.php yang pada project 
   sebelumnya yang sudah dibuat, sehingga pada menu Login Form maka akan terhubung ke 
   dalam menu Data User.

![view_user](https://user-images.githubusercontent.com/62318343/87800489-0812af00-c881-11ea-8b56-56fa5720caf9.PNG)

![view_user2](https://user-images.githubusercontent.com/62318343/87800492-08ab4580-c881-11ea-8c67-93bcafb9cccd.PNG)

![view_user3](https://user-images.githubusercontent.com/62318343/87800496-0943dc00-c881-11ea-984b-531c6c2aece4.PNG)

7. tambahkan fungsi save() dan update() pada file data_user.php di folder app/Controller dimana fungsi save() adalah sebuah fungsi untuk memanggil data pada menu Add User dan fungsi update() sendiri adalah fungsi untuk memanggil data pada menu Edit User yang akan kita buat pada langkah selanjutnya.

8. Tambahkan fungsi saveuser_data($data) dengan parameter $data pada app/Models/user_model.php

![view_user4](https://user-images.githubusercontent.com/62318343/87800497-09dc7280-c881-11ea-9f0a-023f142d72d6.PNG)

9. Buatlah tampilan menu Add User dengan menambahkan script code seperti berikut.
