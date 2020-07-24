Nama : David Edy Kuncoro

NIM : 1800016058

Kelas Praktikum : E 

Kelas Teori : C

JAWABAN UJIAN TEKNOLOGI WEB LANJUT 

# Membuat Login Menggunakan Angular

Pertama Kita buat terlebih dahulu folder angular, dengan perintah “ng new admin-apl” seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442667-8fdb5900-ce3f-11ea-9005-133acfa99d74.png)

Setelah itu kita buat folder dan file module manager dan module karyawan, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442676-99fd5780-ce3f-11ea-8703-5b607a6dfcc1.png)

![image](https://user-images.githubusercontent.com/62317435/88442680-9ec20b80-ce3f-11ea-9003-aee1ef39b8b4.png)

Lalu buka editor dan cek, pastikan isinya sama seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442682-a2ee2900-ce3f-11ea-9118-2e35d02994c4.png)

Membuat file login lengkap, dengan code “ng g c login”, nanti akan membuat file dalam bentuk html, css, ts, dan spec.ts. Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442690-a84b7380-ce3f-11ea-9ba7-e3e4b34fcc9f.png)

Hasilnya berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442696-ada8be00-ce3f-11ea-9541-a7b89537414d.png)

Melengkapi file dalam folder manager, dengan code “ng g c manager”, disini akan menambahkan file dalam bentuk html, css, ts, dan spec.ts. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/88442708-b4373580-ce3f-11ea-9542-da235b36c47a.png)

Sekarang membuat folder daftar-karyawan dalam folder manager. Dengan menambahkan code “ng g c manager/daftar-karyawan”, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442742-d4ff8b00-ce3f-11ea-9f3d-0cd3a0faea7c.png)

Sekarang membuat folder detail-karyawan dalam folder manager. Dengan menambahkan code “ng g c manager/detail-karyawan”, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442774-f5c7e080-ce3f-11ea-9e1c-f74587b9bd79.png)

Hasilnya akan muncul 2 folder seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/88442780-fbbdc180-ce3f-11ea-92f5-4c865d28d1f8.png)

Membuat file karyawan lengkap, dengan code “ng g c karyawan”, nanti akan membuat file dalam bentuk html, css, ts, dan spec.ts. Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442784-024c3900-ce40-11ea-835c-2622e7c25d5f.png)

Hasilnya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442788-08421a00-ce40-11ea-866f-fbde90c745e9.png)

Sekarang membuat folder daftar-pekerjaan dalam folder manager. Dengan menambahkan code “ng g c manager/daftar-pekerjaan”. Dan membuat folder detail-pekerjaan dalam folder manager, dengan menambahkan code “ng g c manager/detail-pekerjaan”, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442800-0ed09180-ce40-11ea-9a53-7851a26a8d33.png)

Hasilnya akan muncul 2 folder seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442809-14c67280-ce40-11ea-9d69-8e80cf116a7b.png)

Berikut adalah struktur file lengkap yang telah kita buat tadi : 

![image](https://user-images.githubusercontent.com/62317435/88442818-1c861700-ce40-11ea-8151-ff9dd4848216.png)

Kemudian kita menginstall material, dengan code “ng add @angular/material”, seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/88442848-34f63180-ce40-11ea-8288-6988538fd2b9.png)

Buat folder material, lalu buat file material.ts dalam folder material seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442875-52c39680-ce40-11ea-94dc-1b7213efaad6.png)

Kemudian tambahkanlah code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442879-59520e00-ce40-11ea-97e2-8f2721ffbd81.png)

![image](https://user-images.githubusercontent.com/62317435/88442893-5f47ef00-ce40-11ea-906a-74777a0bee8c.png)

Kemudian buka file app.module.ts lalu tambahkanlah code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442908-666efd00-ce40-11ea-83e8-33b5d42e8dbe.png)

Buka file app.component.html lalu tambahkanlah code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442918-6d960b00-ce40-11ea-8118-8e10765caf7c.png)

Buka file app-routing-module.ts lalu sesuaikan code hingga menjadi seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442926-74bd1900-ce40-11ea-8d92-c1ade544efde.png)

Jalankan aplikasi maka akan muncul tampilan berikut:

![image](https://user-images.githubusercontent.com/62317435/88442933-7dadea80-ce40-11ea-9db0-ace444981ab2.png)

Kemudian tambahkanlah code pada file app-routing.module.ts hingga menjadi seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442941-830b3500-ce40-11ea-9c47-face17e69798.png)

Lalu tambahkan code berikut ini kedalam file manager.module.ts hingga menjadi seperti ini :

![image](https://user-images.githubusercontent.com/62317435/88442952-93bbab00-ce40-11ea-9d44-d89be36e3758.png)

Lalu tambahkan code berikut ini kedalam file manager.module.ts hingga menjadi seperti ini :

![image](https://user-images.githubusercontent.com/62317435/88442963-9fa76d00-ce40-11ea-94af-f669f0b7591a.png)

Buka file manager.component.html lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442968-a504b780-ce40-11ea-8b7d-cb5bbd3ab5f2.png)

Buka file login.component.ts lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442982-b64dc400-ce40-11ea-97f7-9f3c61fc9172.png)

Buka file login.component.html lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88442991-bc43a500-ce40-11ea-9b9b-72d9b757f428.png)

Import { FormsModule } seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/88442995-c2398600-ce40-11ea-929d-475cd6abdecb.png)

Kemudian jalankan program dan akan muncul tampilan berikut : 

![image](https://user-images.githubusercontent.com/62317435/88443000-c82f6700-ce40-11ea-9954-63eb192a97fe.png)

Buka file manager.component.html lalu tambahkan code hingga menjadi seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88443005-d087a200-ce40-11ea-8a4a-a5f6b0c71252.png)

Buka file manager.component.css lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88443008-d7161980-ce40-11ea-9f2a-44a3eaa5ced5.png)

Import { ManagerModule } dan { KaryawanModule } seperti berikut ini 

![image](https://user-images.githubusercontent.com/62317435/88443025-e1381800-ce40-11ea-9d88-079f5483ad95.png)

Buka file daftar-karyawan.component.html lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88443032-ebf2ad00-ce40-11ea-9823-a5447f8bd7d3.png)

Buka file manager.module.ts lalu tambahkan code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88443037-f14ff780-ce40-11ea-8dd4-c2075a6af57d.png)

Buka file detail-karyawan.component.ts lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88443043-f8770580-ce40-11ea-9533-78630c6d2710.png)

Buka file detail-karyawan.component.html lalu tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/88443050-fe6ce680-ce40-11ea-8137-a9a14756f34d.png)

Jalankan dan hasilnya akan menjadi seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/88443059-03ca3100-ce41-11ea-8d47-21c2b20d4583.png)
