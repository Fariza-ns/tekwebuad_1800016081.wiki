1. Download CodeIgniter 4 dengan cara manual, melalui …. Lalu pindahkan CI yang sudah diunduh ke dalam htdocs yang berada di xampp. Aktifkan dengan cara mengetik perintah c:\xampp\php\php spark serve. 

![image](https://user-images.githubusercontent.com/62318343/87228509-91445600-c356-11ea-9132-a095fd3cbf6d.png)

2. Tes instalasi dengan membuka http://localhost:8080, jika sudah terinstalasi maka muncul tampilan di bawah

![image](https://user-images.githubusercontent.com/62318343/87228513-986b6400-c356-11ea-8057-1a55c4ea1365.png)

3. Masuk ke localhost, lalu buat Database dan beri nama User untuk tabelnya. Tabel User berisi id, Email, firsname, lastname, dan password

![image](https://user-images.githubusercontent.com/62318343/87228523-a0c39f00-c356-11ea-971e-a6b6995d326d.png)

4.Masukkan identitas ke database, untuk email dan password yang ada di laman login.

![image](https://user-images.githubusercontent.com/62318343/87228529-a91bda00-c356-11ea-9819-f10f5ccb531c.png)

5.Buka CI pada visual studio, pilih App>Config> App.php.  Ganti Base URL dengan url yang baru, yakni http://localhost/ci/public/;  lalu hapus index.php yang ada di $IndexPage.
 
![image](https://user-images.githubusercontent.com/62318343/87228537-b20cab80-c356-11ea-9fa5-142ae4425543.png)

6.Buka database yang ada di file Database.php, ganti username = ‘root’ dan database = ‘sistem_login’

![image](https://user-images.githubusercontent.com/62318343/87228550-d4062e00-c356-11ea-8607-f61673b423d4.png)

7.Buka .env atau Environtment, kemudian ganti CI seperti pada gambar di bawah.

![image](https://user-images.githubusercontent.com/62318343/87228563-e3857700-c356-11ea-9145-059ca56ae971.png)
 
8.Buat file Content.php, Reader.php, footer.php, dan wrap.php di file Templates yang berisi bootstrap dari Stisla Master.

![image](https://user-images.githubusercontent.com/62318343/87228568-ea13ee80-c356-11ea-8b46-64cb8f6b214f.png)
 
9. Buat file login dan register pada folder view yang merupakan penghubung atau user interface antara user dengan computer.
 
10.Salin isi file yang ada di template auto login, pindahkan ke file header.php  yang ada di templates untuk header laman loginnya, kemudian footernya pindahkan ke file footer.php. isinya pindahkan ke file login.php

![image](https://user-images.githubusercontent.com/62318343/87228573-f1d39300-c356-11ea-86e0-f22a89af7301.png)

11.Tulis pada file content.php perintah di bawah ini.
 
![image](https://user-images.githubusercontent.com/62318343/87228580-06b02680-c357-11ea-8242-6b363a5f2a6b.png)

12. Ketikkan perintah pada file wrapper.php

 ![image](https://user-images.githubusercontent.com/62318343/87228582-0ca60780-c357-11ea-9f54-f3a58f3086e4.png)

13. Ketikkan perintah berikut di user.php

 ![image](https://user-images.githubusercontent.com/62318343/87228587-129be880-c357-11ea-8fbc-b6bb4f0c99a8.png)

14. Buka http://localhost/ci/public maka akan muncu tampilan seperti ini. 

![image](https://user-images.githubusercontent.com/62318343/87228588-1a5b8d00-c357-11ea-9b6e-a4479180905e.png)
 
15. Setelah diketikkan email dan password

![image](https://user-images.githubusercontent.com/62318343/87228591-1fb8d780-c357-11ea-8e92-b233cb65a76e.png)
