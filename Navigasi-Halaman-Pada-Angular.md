1. Cara membuat navigasi pada angular caranya pertama on server terlebih dahulu dengan cara buka cmd, lalu ng serve
<img width="960" alt="1" src="https://user-images.githubusercontent.com/62325707/77944042-6c1c6200-72e8-11ea-940b-4d7f42fd61db.png">

2. Setelah itu masuk localhost:4200 untuk menampilkan project yang akan kita buat
<img width="960" alt="2" src="https://user-images.githubusercontent.com/62325707/77944055-72aad980-72e8-11ea-8d13-123cb8421f36.png">

3. selanjutnya buka file project kita pada directoy user, lalu klik kanan pilih git bash
<img width="960" alt="3" src="https://user-images.githubusercontent.com/62325707/77943954-455e2b80-72e8-11ea-824a-4d152bf311e9.png">

4. Setelah itu buat folder pages home student sama teacher project ke directory
<img width="960" alt="4" src="https://user-images.githubusercontent.com/62325707/77943978-4f802a00-72e8-11ea-9d28-c320809cb1bc.png">

5. Setelah selesai di buat, maka edit project app.vomponent yang terdapat pada folder src
<img width="960" alt="5" src="https://user-images.githubusercontent.com/62325707/77943987-53ac4780-72e8-11ea-83b5-0f8ae98270dd.png">

6. setelah itu buka app.moduls untuk mencoppy import deklarasinya nya
<img width="960" alt="6" src="https://user-images.githubusercontent.com/62325707/77943993-560ea180-72e8-11ea-9825-ec6064038016.png">

7. Apabila sudah maka lanjut ke app-routing module, buat {path: 'home',component:HomeComponent }, lalu buat sama di ganti namanya student dan teacher
<img width="960" alt="7" src="https://user-images.githubusercontent.com/62325707/77944001-5a3abf00-72e8-11ea-9490-87b17f9f3340.png">

8. Masih di app-routing module, setelah itu jangan lupa masukkan import { TeacherComponent } from './pages/teacher/teacher.component'; jangan lupa home dan studentnya
<img width="960" alt="8" src="https://user-images.githubusercontent.com/62325707/77944010-5dce4600-72e8-11ea-82c2-0a9b13172edc.png">

9. Setelah selesai mengedit di app-routing modul, maka akan di panggil di app.componen dengan
<img width="960" alt="9" src="https://user-images.githubusercontent.com/62325707/77944024-632b9080-72e8-11ea-9cae-4abc2e36ad26.png">

10. Maka hasil tampilannya sebagai berikut di localhost:4200
<img width="960" alt="10" src="https://user-images.githubusercontent.com/62325707/77944029-66268100-72e8-11ea-8d4d-cfaeb97a985f.png">

11. untuk isi per link bisa di isikan pada teacher atau home atau student.component
<img width="960" alt="11" src="https://user-images.githubusercontent.com/62325707/77944036-6888db00-72e8-11ea-8770-5209e39699f8.png">
