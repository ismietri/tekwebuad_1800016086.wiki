1. Buka command prompt, kemudian cek terlebih dahulu apakah angular sudah terinstal dengan mengetik **ng --version**. Jika belum terinstal ketik **npm install -g @angular/cli** , tunggu sampai proses instalasi selesai.
![install](![1](https://user-images.githubusercontent.com/62318609/77816025-1716fb00-70f2-11ea-843a-a13ddfa0f42e.JPG))

2. Cek kembali untuk memastikan bahwa angular telah terinstal dengan mengetik **ng --version** . Disini sistem operasi saya menggunakan Angular versi 9.1.0
![2](https://user-images.githubusercontent.com/62318609/77816048-462d6c80-70f2-11ea-9a59-e21f3f2ec3ad.JPG)

3. Buat project baru pada lokal komputer D: dengan mengetik **ng new tekweb1800016086** , kemudian pilih Stylesheet CSS. Tunggu sampai proses selesai.
![4](https://user-images.githubusercontent.com/62318609/77816067-5b0a0000-70f2-11ea-9611-09e0fa692115.JPG)

![5](https://user-images.githubusercontent.com/62318609/77816069-5ba29680-70f2-11ea-937e-d24e45a93deb.JPG)

4. Untuk mengecek apakah folder project sudah terbuat, dengan melihatnya pada D: . Didalam folder project tekweb1800016086 terdapat 3 folder yaitu e2e, node_mudoles, dan src. Di node_modules berisi file-file yang digunakan untuk developing. Sedangkan file-file aplikasi yang akan dituliskan code-nya berada di folder src.
![6](https://user-images.githubusercontent.com/62318609/77816070-5d6c5a00-70f2-11ea-9d7e-0a86b3980ce4.JPG)

5. Kembali ke command prompt. Kemudian masuk ke folder projek yang telah dibuat dengan mengetik **cd tekweb1800016086**. Untuk menjalankan aplikasinya dengan menggunakan perintah **ng serve** . Saat menjalankan aplikasi, command prompt tidak boleh ditutup.
![7](https://user-images.githubusercontent.com/62318609/77816071-5e04f080-70f2-11ea-83f6-c84cb23a5502.JPG)

![8](https://user-images.githubusercontent.com/62318609/77816073-5e9d8700-70f2-11ea-9378-202aa5badca1.JPG)

6. Untuk menjalankan aplikasi dengan mengakses localhost yang didapat, localhost yang saya dapat yaitu **localhost:4200**. Untuk membukanya dengan membuka google crome lalu mengetik **localhost:4200**. Maka akan keluar tampilan aplikasi seperti pada gambar.
![9](https://user-images.githubusercontent.com/62318609/77816076-5f361d80-70f2-11ea-93d5-5bd667af9016.JPG)

7. Kemudian pada folder project, buka folder **src** kemudian klik **index.html** . **index.html** merupakan file utama yang digunakan pada aplikasi yang sedang digunakan.
![10](https://user-images.githubusercontent.com/62318609/77816077-5fceb400-70f2-11ea-8544-94141022bae2.JPG)

![11](https://user-images.githubusercontent.com/62318609/77816078-60674a80-70f2-11ea-98c4-30c06a35651e.JPG)

8. Kemudian buka semua file yang ada di folder **app** yang terdapat dalam folder **src**. Kemudian membuatlah file baru dengan nama **halaman-utama.html**. Isi file seperti pada gambar. Lalu simpan pada folder **app**.
![12](https://user-images.githubusercontent.com/62318609/77816080-60ffe100-70f2-11ea-9e05-5a3941e639f3.JPG)

![13](https://user-images.githubusercontent.com/62318609/77816082-60ffe100-70f2-11ea-8802-bb6f7dc51e15.JPG)

9. Buka file **app.component.ts** , ubah pada bagian **templateUrl**, file **app.component.html** diganti dengan file yang telah dibuat. Lalu kemudian simpan.
![14](https://user-images.githubusercontent.com/62318609/77816083-61987780-70f2-11ea-918a-42c7edce407b.JPG)

10. Secara otomatis laman **localhost:4200** akan ter-refresh, dan akan keluar tampilan baru yang sudah dibuat.
![15](https://user-images.githubusercontent.com/62318609/77816064-59403c80-70f2-11ea-8245-8b57c1939b23.JPG)