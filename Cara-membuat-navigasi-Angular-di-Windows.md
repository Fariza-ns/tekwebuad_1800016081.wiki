1. Buka tugas pada minggu lalu pada notepad yakni file Halaman – utama.html, kemudian ketikkan script seperti pada gambar
   di bawah ini.


2. Masuk ke CMD untuk mengaktifkan Angular yang sudah diinstal. Sebelumnya masuk dulu ke direktori yang menyimpan file 
   tersebut. Ketikkan perintah cd **tekweb1800016081**, lalu ketikkan perintah ng serve. Maka akan muncul inisialisasi 
   seperti di bawah ini.

3. Masuk ke Agular dengan localhost:4200 maka akan muncul tampilan seperti berikut

4. Jika sudah, masuk ke  direktori sebelumnya,  kemudian buka **Git Bash** untuk membuat halaman baru 
    yakni **Home, Student, dan Teacher**. Ketikkan perintah,** ng generate component pages/home** – untuk 
    halaman Home. Maka muncul tampilan seperti pada gambar. 

5. Masuk ke direktori App, lalu buka **app.component.ts ** dan **app.module.ts** di notepad. App.module.ts 
   ini mengolah/mengimport  pages baru yang sudah dibuat dengan cara membuat deklarasi dan url. 
   Pada sript yang ada di app.module sudah ada url import yang diimport dari home menuju ke module
   ini. sedangkan pada App.component hanya memastikan bahwa template websitenya dan export 
   classnya  sesuai 

6. Buka direktori **Home > home.component.html** di Notepad lalu muncul tulisan Home Works! Yang artinya halaman ini sudah
   berhasil dibuat. Namun bisa juga diganti dengan tulisan yang lain

7. Buka **App-routing.module.ts **yang ada di direktori App  kemudian impor url halaman Home tadi. 
   Ketikkan perintah **import { HomeComponent } from './pages/home/home.component';** bisa disalin 
   dari app.module.ts. Kemudian buka laman utama dan berikan link. Ketikkan perintah seperti pada 
   gambar.

8. Ketikkan localhost:4200/home maka akan muncul tulisan yang ada di home.component dan navigasi pada pojok kiri laman web 
   seperti tampilan berikut.

9. untuk membuat laman Student dan Teacher tahapnya sama seperti membuat laman Home di atas. **Selamat mencoba^^**