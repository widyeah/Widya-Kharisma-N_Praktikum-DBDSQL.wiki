TUGAS 3 PRAKTIKUM DBD-SQL
> Widya Kharisma Ningrum/225150600111008/DBD-SQL-A

# MODUL 7: Data Manipulation Language(DML)
## Melakukan Insert data ke dalam tabel
sesuai gambar berikut:

![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/105e9013-9444-4ff8-bbfa-29de2340ba84)
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/88a2c75d-764b-4828-b80f-f9f6dfed6f31)
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/81573c5b-bee9-4a4a-9009-d579573629d1)

## Langkah-Langkah

### 1. Membuat Database "akademika"
Pertama, mari kita mulai dengan membuat database baru dengan nama "akademika"
Perintah create database akademika; digunakan untuk membuat database baru dengan nama "akademika".Setelah perintah dijalankan, database "akademika" akan tercipta dan siap digunakan.
>![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/9429f5b4-95b4-47b4-acf9-3967df3b9f62)

### 2. Memilih Database "akademika"
kita perlu memilih database yang telah dibuat sebelum kita dapat melakukan operasi lain seperti membuat tabel atau memasukkan data. Perintah use akademika; digunakan untuk memilih database "akademika". Ini berarti semua operasi selanjutnya akan berlaku pada database ini.
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/4e1bd402-5734-48ab-a90a-2ead3b24d812)

### 3. Membuat Tabel "fakultas"
Perintah create table fakultas(...) digunakan untuk membuat tabel "fakultas" dengan kolom-kolom "ID_FAKULTAS" dan "FAKULTAS". Kolom "ID_FAKULTAS" adalah kunci utama (primary key) yang unik untuk setiap entri, sementara kolom "FAKULTAS" akan berisi nama fakultas.
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/b7232a23-0583-4289-aa79-f109580b96e6)

### 4. Membuat Tabel "jurusan"
Tabel "jurusan" memiliki tiga kolom: "ID_JURUSAN", "ID_FAKULTAS", dan "JURUSAN". Kolom "ID_JURUSAN" adalah kunci utama yang akan membedakan setiap jurusan. Kolom "ID_FAKULTAS" adalah foreign key yang merujuk ke kolom "ID_FAKULTAS" di tabel "fakultas". 
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/be5760c2-48d9-4d03-9be7-883426a2d454)

### 5. Membuat Tabel "strata"
Tabel "strata" memiliki tiga kolom: "ID_STRATA", "SINGKAT", dan "STRATA". "ID_STRATA" adalah kunci utama yang unik, sedangkan "SINGKAT" dan "STRATA" akan berisi informasi singkat dan lengkap tentang tingkat strata pendidikan.
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/fd8be24a-cd5b-434b-873f-96810812ee20)

### 6. Membuat Tabel "program_studi"
Tabel "program_studi" memiliki empat kolom: "ID_PROGRAM_STUDI", "ID_STRATA", "ID_JURUSAN", dan "PROGRAM_STUDI". 
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/a1c1a63c-b827-4adc-b221-08c818879297)

### 7. Membuat Tabel "seleksi_masuk"
Tabel "seleksi_masuk" memiliki tiga kolom: "ID_SELEKSI_MASUK", "SINGKAT", dan "SELEKSI_MASUK". "ID_SELEKSI_MASUK" adalah kunci utama yang unik, sedangkan kolom lainnya berisi informasi tentang seleksi masuk.
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/babb5622-5a9c-4a7e-95c3-2f6aeeb4b724)

### 8. Membuat Tabel "mahasiswa"
Tabel "mahasiswa" memiliki delapan kolom yang mencakup informasi penting tentang mahasiswa. Kolom "NIM" adalah kunci utama yang akan membedakan setiap mahasiswa.
> ![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/221800f2-49dc-4cc6-bf0a-e6bb64d23ff3)

### 9. Memasukkan Data ke Tabel- Tabel yang telah dibuat di atas
Setelah kita berhasil membuat struktur tabel, selanjutnya adalah memasukkan data ke dalamnya. menggunakan perintah **"insert into"** untuk memasukkan data ke dalam tabel
#### Tabel "fakultas"
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/f641313b-ccbe-49e9-a9eb-e39ea9697b06)
#### Tabel "jurusan"
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/465b2964-395b-4e65-acbd-00da8159f515)
#### Tabel "strata"
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/d18f0f4b-aeaf-4902-9b58-edb701a94bc0)
#### Tabel "program_studi"
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/06dd21b4-bd13-449b-b6e4-19f648401813)
#### Tabel "seleksi_masuk"
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/cf26d0c6-45e4-420e-aed2-ceef2c0b78c6)
#### Tabel "mahasiswa"
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/be8bb0f4-fd1e-4cc1-8c41-cc7ed4cd33f9)

### 10. Menampilkan Data yang telah di masukkan ke tabel
Menggunakan perintah **select * from (nama tabel);** untuk menampilkan seluruh data dari tabel tersebut.
#### Syntax menampilkan data tabel
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/dc05b454-e80a-4a61-b3a0-cc38e103a342)
#### Data Tabel jurusan
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/9eb4084c-8440-48f8-845b-6e89117137d0)
#### Data Tabel fakultas
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/64408c98-4824-4070-80f6-948e39cf7f93)
#### Data Tabel Strata
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/e50d8556-4fe4-4bb2-9b02-55a21445b1df)
#### Data Tabel Program studi
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/0cb0856c-a6d4-4fcc-9de8-7fae8e8bd456)
#### Data Tabel Seleksi masuk
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/3ccf74a2-3a64-4e52-ad77-8c0b76225f8b)
#### Data Tabel Mahasiswa
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/0c0e71f5-03c8-4dc8-aa72-4059d439db40)



 



