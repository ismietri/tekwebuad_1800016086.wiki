1. Buka command prompt lalu masuk ke folder project yang akan ditambahkan Navigasi. Untuk menjalankan aplikasinya dengan menggunakan perintah **ng serve** . Saat menjalankan aplikasi, command prompt tidak boleh ditutup.

![](![1](https://user-images.githubusercontent.com/62318609/78127744-ebbc4500-743e-11ea-83d1-2bf1e9dfbf21.JPG))

2. Buka folder app dari project yang dibuat, kemudian pada file **halaman-utama.html** buat URL untuk di arahkan kehalaman navigasi, buat URL dengan nama **Home** dan **Student**.

![2](https://user-images.githubusercontent.com/62318609/78127746-ec54db80-743e-11ea-8266-b894abf19ba4.JPG)

3. Buka GitBush untuk membuat pages dari home, dengan perintah **ng g component pages/home**. Kemudian secara otomatis file-file yang dibutuhkan akan muncul.

![3](https://user-images.githubusercontent.com/62318609/78127748-eced7200-743e-11ea-8ae8-e63635c4deec.JPG)

![4](https://user-images.githubusercontent.com/62318609/78127749-ed860880-743e-11ea-8d89-a32bd0b735a1.JPG)

4. Atur Routing agar ketika **HOME** diklik akan muncul tampilan home. Atur routing pada file app-routing.modules.ts, kemudian tambahkan objek baru yaitu **path:'home'** dan **component:HomeComponent** lalu copy dari file app.module.ts **import { HomeComponent } from './pages/home/home.component';**

![4,1](https://user-images.githubusercontent.com/62318609/78131022-89fed980-7444-11ea-9b0f-f4c69f268502.JPG)

5. Cek apakah sudah berhasil, dengan membuka Google Chrome lalu ketik **localhost:4200/home** lalu enter. Maka akan keluar tambahan **home works!**

![5](https://user-images.githubusercontent.com/62318609/78127751-ee1e9f00-743e-11ea-91f4-c591de0fbb94.JPG

6. Buat Router untuk mengarahkan Home ke halaman masing-masing, dengan menambahkan perintah **routerLink="/home"**

![6](https://user-images.githubusercontent.com/62318609/78127752-eeb73580-743e-11ea-9d0d-c0b973402b0e.JPG)

7. Cek apakah sudah berhasil, dengan me-refresh web lalu klik HOME.

![7](https://user-images.githubusercontent.com/62318609/78127753-eeb73580-743e-11ea-9bda-c92c31960a11.JPG)

![8](https://user-images.githubusercontent.com/62318609/78127755-ef4fcc00-743e-11ea-9373-7d439bbc98ae.JPG)

8. Membuat pages secara manual. Pada folder tekweb1800016086\src\app\pages , buat 1 folder baru dengan nama **student** kemudian copy isi dari folder home lalu paste ke folder student. Maka file-file yang dibutuhkan sudah bisa diedit.

![9](https://user-images.githubusercontent.com/62318609/78127757-efe86280-743e-11ea-9a74-9aef8e3fcbea.JPG)

![10](https://user-images.githubusercontent.com/62318609/78127758-f080f900-743e-11ea-8c6b-f6dff83ac3c0.JPG)

![11](https://user-images.githubusercontent.com/62318609/78127761-f1198f80-743e-11ea-8ba4-ae1a243c5efe.JPG)

9. Kemudian ganti nama file, disesuaikan dengan nama folder. Pada setiap file, isi diganti dengan yang sebelumnya **home** diganti menjadi **student**.

![12](https://user-images.githubusercontent.com/62318609/78127762-f1b22600-743e-11ea-8d66-04332ef06a68.JPG)

![13](https://user-images.githubusercontent.com/62318609/78127764-f24abc80-743e-11ea-8613-126115abb1b1.JPG)

10. Atur Routing agar ketika **STUDENT** diklik akan muncul tampilan student. Atur routing pada file app-routing.modules.ts, kemudian tambahkan objek baru yaitu **path:'student'** dan **component:StudentComponent** lalu copy dari file app.module.ts **import { StudentComponent } from './pages/student/student.component';**

![14](https://user-images.githubusercontent.com/62318609/78127768-f2e35300-743e-11ea-99cb-0011fc4abff8.JPG)

![15](https://user-images.githubusercontent.com/62318609/78127771-f37be980-743e-11ea-9473-117fcef82589.JPG)

11. Masukkan **import { StudentComponent } from './pages/student/student.component';** pada file **app.module.ts** dan tambahkan pada **declaration** **StudentComponent**.

![16](https://user-images.githubusercontent.com/62318609/78127772-f4148000-743e-11ea-90da-796d08829680.JPG)

12. Cek apakah sudah berhasil, dengan mengetik **localhost:4200/student** lalu enter. Maka akan keluar tambahan **student works!**

![17](https://user-images.githubusercontent.com/62318609/78127776-f4ad1680-743e-11ea-91e8-10627349a342.JPG)

13. Buat Router untuk mengarahkan Home ke halaman masing-masing, dengan menambahkan perintah **routerLink="/student"**

![18](https://user-images.githubusercontent.com/62318609/78127777-f545ad00-743e-11ea-9c72-28dd1f7c178e.JPG)

14. Cek apakah sudah berhasil, dengan me-refresh web lalu klik STUDENT.

![19](https://user-images.githubusercontent.com/62318609/78127778-f5de4380-743e-11ea-867a-b4364ca86801.JPG)

![20](https://user-images.githubusercontent.com/62318609/78127780-f676da00-743e-11ea-8899-7bd7a4943a63.JPG)

15. Buka GitBush untuk membuat pages dari teacher, dengan perintah **ng g component pages/teacher**. Kemudian secara otomatis file-file yang dibutuhkan akan muncul.

![21](https://user-images.githubusercontent.com/62318609/78127781-f676da00-743e-11ea-8f9e-365698a56e55.JPG)

![22](https://user-images.githubusercontent.com/62318609/78127782-f70f7080-743e-11ea-93d0-72a1eb37fa58.JPG

16. Atur Routing agar ketika **TEACHER** diklik akan muncul tampilan home. Atur routing pada file app-routing.modules.ts, kemudian tambahkan objek baru yaitu **path:'teacher'** dan **component:TeacherComponent** lalu copy dari file app.module.ts **import { TeacherComponent } from './pages/teacher/teacher.component';**

![22,1](https://user-images.githubusercontent.com/62318609/78136872-8708e680-744e-11ea-8782-9d4f306661dd.JPG)

17. Cek apakah sudah berhasil, dengan mengetik **localhost:4200/teacher** lalu enter. Maka akan keluar tambahan **teacher works!**

![23](https://user-images.githubusercontent.com/62318609/78127783-f7a80700-743e-11ea-8fb4-8be2bb8037d7.JPG)

18. Buat Router untuk mengarahkan Teacher ke halaman masing-masing, dengan menambahkan perintah **routerLink="/teacher"**

![24](https://user-images.githubusercontent.com/62318609/78127787-f8409d80-743e-11ea-9397-ce6b7f6e023f.JPG)

19. Cek apakah sudah berhasil, dengan me-refresh web lalu klik TEACHER.

![25](https://user-images.githubusercontent.com/62318609/78127791-f8d93400-743e-11ea-8c3b-4abfe149572c.JPG)

![26](https://user-images.githubusercontent.com/62318609/78127792-f971ca80-743e-11ea-88d9-25da20e13e5d.JPG)

**PUSH KE GITHUB**
![27](https://user-images.githubusercontent.com/62318609/78127794-fa0a6100-743e-11ea-8f92-e210b31576be.JPG)

![28](https://user-images.githubusercontent.com/62318609/78127734-e8c15480-743e-11ea-84a8-924d4ae23a94.JPG)

![29](https://user-images.githubusercontent.com/62318609/78127740-ea8b1800-743e-11ea-8463-d108b1b42efb.JPG)

![30](https://user-images.githubusercontent.com/62318609/78127741-eb23ae80-743e-11ea-893e-26e573c6416f.JPG)



