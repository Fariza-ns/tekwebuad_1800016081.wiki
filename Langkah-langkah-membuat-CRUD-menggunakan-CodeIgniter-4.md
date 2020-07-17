 CRUD  (Create, read, update, delete) adalah cara yang sangat basic ketika ingin mengetahui suatu framework bahasa pemrograman. Melalui CRUD, kita akan bisa mengembangkannya ke tahap lain. Misalnya join, order by, group by dan lain-lain. Intinya, kita membutuhkan pengetahuan bagaimana suatu framework bekerja melalui contoh manajemen CRUD.
Sebelum membuat tabel di mysql, aktifkan terlebih dahulu xampp dan codeigniter 4. Ketikkan perintah php spark serve di cmd folder ci 4.
1. Membuat Tabel di mysql
   * pertama buatlah tabel di localhost:/myphpAdmin. Pada tugas sebelumnya kita pernah membuat database dengan nama datauser, setelah itu buatlah tabel 
     yang berisi id, nama, dan password kita beri nama m_data.

![db2](https://user-images.githubusercontent.com/62318343/87800483-06e18200-c881-11ea-9c4a-63f234004bb4.PNG)

   * Isikan tabel dengan data yang  ada. misalnya seperti data di bawah berikut

![db1](https://user-images.githubusercontent.com/62318343/87800480-0648eb80-c881-11ea-87e3-f3c751671d1c.PNG)

2. Koneksikan ke database
   * Mengkonfigurasi database dan codeIgniter 4, pertama buka folder yang telah dibuat yakni crudci4 di visual studio code kemudian cari file environment (env). Ubahlah jenis file dengan memberikan tanda titik (.) diawal menjadi .env agar menjadi sistem untuk diproses. Lalu ganti perintah di bawah, 
       -database.default.hostname = localhost
       -database.default.database = ci4
       -database.default.username = root
       -database.default.password = root
       -database.default.DBDriver = MySQLi
	menjadi seperti ini,

	jangan lupa mengubah cli environment = production, menjadi development
   * Karena kita masih menggunakan metode MVC (Model views Controller) maka  hanya 3 folder yang ini akan dipakai. 
3. Membuat Controller User
   * Buatlah file di App/Controller/data_user.php, lalu ketikkan perintah seperti di bawah ini.  
		
4. Membuat Model User
   * Buatlah file app/Models/model_user.php, lalu ketikkan perintah di bawah ini.
	
5. Membuat Views User
   * Buatlah file app/Views/view_user.php, lalu ketikkan perintah seperti di bawah ini
6. Hubungkanlah project kali ini dengan project sebelumnya dengan menambah pemanggilan file view_user.php ke dalam file login.php yang pada project 
   sebelumnya yang sudah dibuat, sehingga pada menu Login Form maka akan terhubung ke 
   dalam menu Data User.
7. tambahkan fungsi save() dan update() pada file data_user.php di folder app/Controller dimana fungsi save() adalah sebuah fungsi untuk memanggil data pada menu Add User dan fungsi update() sendiri adalah fungsi untuk memanggil data pada menu Edit User yang akan kita buat pada langkah selanjutnya.
8. Tambahkan fungsi saveuser_data($data) dengan parameter $data pada app/Models/user_model.php seperti berikut
9. Buatlah tampilan menu Add User dengan menambahkan script code seperti berikut.
