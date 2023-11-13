TUGAS 5 PRAKTIKUM DBD-SQL
> Widya Kharisma Ningrum/225150600111008/DBD-SQL-A

# FUNGSI SKALAR DAN FUNGSI AGREGASI
## 1. Fungsi Skalar
### a. String Function
#### - Concat
Fungsi CONCAT digunakan untuk menggabungkan semua argumen/input, NULL
value akan diabaikan.
```
select concat_ws(' ',ID, NAME) as PROFIL
from student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/ae318a90-bdfa-4f55-8b92-7a35cdaa8e32)
Membuat kolom baru bernama "PROFIL" yang berisi gabungan nilai kolom "ID" dan "NAME" dari tabel "student".

#### - SUBSTR_INDEX
Fungsi SUBSTRING_INDEX hanya menampilkan string yang telah dipisah
bedasarkan delimiter tertentu
```
select substring_index(dept_name,' ',1) as department_index
from department;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/bc403380-b4f6-4049-b8bf-593c9fe41414)
membuat kolom baru "department_index" yang berisi bagian pertama dari nilai kolom "dept_name" sebelum spasi.

#### - SUBSTR
Fungsi ini akan menampilkan string berdasarkan string yang diinginkan.
```
select substr(dept_name,1,3) as KARAKTER
from department;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/df70fe98-74f0-4e1c-bb2e-273fbe68c927)
mengambil karakter-karakter dari posisi 1 hingga 3 dari "dept_name" dan memberikan nama alias "KARAKTER" pada hasilnya. 

#### - LENGTH
Fungsi LENGTH() digunakan untuk menghitung banyak nya karakter pada tiap
data di suatu kolom.
```
select name,length (name) as TOTAL_CHAR
from student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/16c7e542-5c84-4873-a554-b06a77c17e7a)
menghitung jumlah karakter dalam setiap nilai kolom "name". Hasilnya akan menampilkan dua kolom: "name" (nama siswa) dan "TOTAL_CHAR"

#### - REPLACE
Sesuai namanya, fungsi replace() akan menggantikan sebuah text dengan text
yang diinginkan.
```
select name, replace (name,'Manber','BUDI') as NAMA_BARU
from student ;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/d4625b8b-c9a7-43db-b864-8897a160aaf6)
 menggantikan setiap kemunculan teks "Manber" dalam kolom "name" dengan teks "BUDI"

### b. Numeric Function (Math)
#### - ABS
Fungsi abs singkatan dari absolute. Sesuai namanya, fungsi ini akan
mengembalikan nilai absolut dari nilai input.
```
SELECT ABS(salary)
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/274de2ea-72bb-45bf-ade2-a6cc791e362c)
menampilkan nilai absolut dari setiap nilai dalam kolom "salary"

#### - CEILING
Fungsi CEILING digunakan untuk mengembalikan nilai integer terbesar dari nilai
input tersebut.
```
SELECT CEILING(tot_cred)
FROM student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/0bde1b31-3435-4528-84bd-f0412f9cb5b7)
menghasilkan nilai pembulatan ke atas dari setiap nilai dalam kolom "tot_cred"

#### - FLOOR
Kebalikan dari CEILING, FLOOR akan mengembalikan nilai integer terkecil
yang terdekat dari nilai input.
```
SELECT FLOOR(tot_cred)
FROM student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/b2de6a6b-c985-4081-a43a-d6bf00bb333e)
menghasilkan nilai pembulatan ke bawah dari setiap nilai dalam kolom "tot_cred" 

#### - ROUND
Fungsi ROUND akan mengembalikan nilai pembulatan dari suatu nilai desimal.
```
SELECT ROUND(salary)
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/d3790685-f705-418b-917c-cb1b11b703ca)

#### - SQRT
Fungsi SQRT akan mengembalikan nilai akar kuadrat dari nilai input.
```
SELECT SQRT(salary)
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/a04d400b-2724-4f8a-9148-ac9917296e7f)
menghasilkan nilai yang sudah dibulatkan dari setiap nilai dalam kolom "salary" 

### c. Date function
#### - CURDATE
Fungsi CURDATE() mengembalikan tanggal saat ini.
* Tanggal dikembalikan sebagai "YYYY-MM-DD" (string) atau sebagai
YYYYMMDD (numerik).
* Fungsi ini sama dengan fungsi CURRENT_DATE() .
```
SELECT CURDATE()as tanggal_sekarang ;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/4c430063-98fc-4d93-b79b-a76ff9831cb6)
menampilkan satu kolom dengan nama "tanggal_sekarang" yang berisi tanggal saat kode tersebut dijalankan.

#### - CURTIME
Fungsi CURTIME() mengembalikan waktu saat ini.
* Waktu dikembalikan sebagai "HH-MM-SS" (string) atau sebagai
HHMMSS.uuuuuu (numerik).
* Fungsi ini sama dengan fungsi CURRENT_TIME() .
```
SELECT CURTIME()as waktu_sekarang ;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/00ab2a92-cacf-4d06-bc19-7674544d16c2)
menampilkan satu kolom dengan nama "waktu_sekarang" yang berisi waktu saat kode tersebut dijalankan.

#### - TIMESTAMP
Fungsi TIMESTAMP() mengembalikan nilai datetime berdasarkan tanggal atau
nilai datetime.
```
SELECT TIMESTAMP("2017-07-23") as tanggal_waktu;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/cdae9939-1c40-465a-bd77-5e07b24af4c3)
 membuat nilai tanggal dan waktu dari string yang diberikan ("2017-07-23") pada kolom "tanggal_waktu" 

## 2. Fungsi Agregasi
fungsi agregat dalam SQL digunakan untuk melakukan perhitungan pada sekelompok nilai dan kemudian mengembalikan nilai tunggal.
#### - SUM dan AVG
Digunakan untuk menjumlahkan sekelompok nilai dalam satu kolom. Sedangkan AVG digunakan untuk menghitung rata-rata nilai data dari suatu kolom yang bertipe data numeric
```
SELECT AVG(salary) as rata_rata , SUM (salary) as jumlah
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/644839fe-c024-4214-a434-9000d079bfd8)
menghitung rata-rata (AVG) dan jumlah (SUM) dari kolom "salary" dalam tabel "instructor". Hasilnya akan menampilkan dua kolom dengan nama alias "rata_rata" untuk rata-rata gaji dan "jumlah" untuk total gaji (jumlah seluruh nilai dalam kolom "salary").

#### - COUNT
Digunakan untuk menghitung banyak nya baris di suatu kolom.
Fungsi Aggregate COUNT()
```
SELECT COUNT(salary)
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/0f739fa3-2087-4fa9-bab6-233c9013623a)
menghitung jumlah baris (rekord) yang memiliki nilai tidak null pada kolom "salary" dalam tabel "instructor". Hasilnya akan menampilkan satu kolom dengan nama "COUNT(salary)" yang berisi jumlah baris yang memiliki nilai tidak null pada kolom "salary".

#### - Penggunaan fungsi agregasi menggunakan klausa group by dan klausa Having
Klausa GROUP BY merupakan bagian dari klausa yang ada pada query SELECT yang digunakan untuk menentukan scope pengelompokan Result Set kembalian dari klausa SELECT yang memanggil Fungsi Agregasi ( COUNT(), MIN(), MAX() ). Klausa HAVING merupakan bagian dari klausa yang ada pada query SELECT yang digunakan untuk memberikan Seleksi Kondisi terhadap Kolom Result Set kembalian yang menggunakan Fungsi Agregasi.
```
select AVG(BUDGET) 
as RATA2_BUDGET, DEPT_NAME as NAMA_DEPARTMEN from department  
group by DEPT_NAME 
having AVG(BUDGET)> 2;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/6ac59784-bbc1-445b-a638-1f65c3699d51)
menghitung rata-rata (AVG) dari kolom "BUDGET" dalam tabel "department" untuk setiap departemen (dikelompokkan berdasarkan "DEPT_NAME") hasilnya akan menampilkan dua kolom: "RATA2_BUDGET" (rata-rata anggaran) dan "NAMA_DEPARTMEN" (nama departemen), tetapi hanya untuk departemen yang memenuhi kondisi rata-rata anggaran di atas 2.
