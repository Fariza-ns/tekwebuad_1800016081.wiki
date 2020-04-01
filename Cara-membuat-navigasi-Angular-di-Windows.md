1. Buka tugas pada minggu lalu pada notepad yakni file Halaman – utama.html, kemudian ketikkan script seperti pada gambar
   di bawah ini.

![image](https://user-images.githubusercontent.com/62318343/78160870-c7785c80-746e-11ea-9063-5e0dc1294f39.png)

2. Masuk ke CMD untuk mengaktifkan Angular yang sudah diinstal. Sebelumnya masuk dulu ke direktori yang menyimpan file 
   tersebut. Ketikkan perintah cd **tekweb1800016081**, lalu ketikkan perintah ng serve. Maka akan muncul inisialisasi 
   seperti di bawah ini.

![image](https://user-images.githubusercontent.com/62318343/78161057-1a521400-746f-11ea-8405-873790c79312.png)

3. Masuk ke Agular dengan localhost:4200 maka akan muncul tampilan seperti berikut

![image](https://user-images.githubusercontent.com/62318343/78161098-263dd600-746f-11ea-853c-ca194e9ea34a.png)

4. Jika sudah, masuk ke  direktori sebelumnya,  kemudian buka **Git Bash** untuk membuat halaman baru 
    yakni **Home, Student, dan Teacher**. Ketikkan perintah,** ng generate component pages/home** – untuk 
    halaman Home. Maka muncul tampilan seperti pada gambar. 

![image](https://user-images.githubusercontent.com/62318343/78161121-2f2ea780-746f-11ea-9996-b305daf45e7d.png)

5. Masuk ke direktori App, lalu buka **app.component.ts ** dan **app.module.ts** di notepad. App.module.ts 
   ini mengolah/mengimport  pages baru yang sudah dibuat dengan cara membuat deklarasi dan url. 
   Pada sript yang ada di app.module sudah ada url import yang diimport dari home menuju ke module
   ini. sedangkan pada App.component hanya memastikan bahwa template websitenya dan export classnya  sesuai 

![image](https://user-images.githubusercontent.com/62318343/78161147-3655b580-746f-11ea-93a4-cc1f4bb177a2.png)

6. Buka direktori **Home > home.component.html** di Notepad lalu muncul tulisan Home Works! Yang artinya halaman ini sudah
   berhasil dibuat. Namun bisa juga diganti dengan tulisan yang lain

![image](https://user-images.githubusercontent.com/62318343/78161173-3f468700-746f-11ea-88e8-169259b2ff0c.png)

7. Buka **App-routing.module.ts **yang ada di direktori App  kemudian impor url halaman Home tadi. 
   Ketikkan perintah **import { HomeComponent } from './pages/home/home.component';** bisa disalin 
   dari app.module.ts. Kemudian buka laman utama dan berikan link. Ketikkan perintah seperti pada 
   gambar.

![image](https://user-images.githubusercontent.com/62318343/78161197-49688580-746f-11ea-94a7-aa8d9a770265.png)

![image](https://user-images.githubusercontent.com/62318343/78161212-508f9380-746f-11ea-9bfb-42cf071060a2.png)


8. Ketikkan localhost:4200/home maka akan muncul tulisan yang ada di home.component dan navigasi pada pojok kiri laman web 
   seperti tampilan berikut.

![image](https://user-images.githubusercontent.com/62318343/78161242-5b4a2880-746f-11ea-8a3c-48e99dc8d77c.png)

![image](https://user-images.githubusercontent.com/62318343/78161267-64d39080-746f-11ea-8049-a9703ea82754.png)


9. untuk membuat laman Student dan Teacher tahapnya sama seperti membuat laman Home di atas. **Selamat mencoba^^**