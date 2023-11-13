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

#### - SUBSTR_INDEX
Fungsi SUBSTRING_INDEX hanya menampilkan string yang telah dipisah
bedasarkan delimiter tertentu
```
select substring_index(dept_name,' ',1) as department_index
from department;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/bc403380-b4f6-4049-b8bf-593c9fe41414)

#### - SUBSTR
Fungsi ini akan menampilkan string berdasarkan string yang diinginkan.
```
select substr(dept_name,1,3) as KARAKTER
from department;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/df70fe98-74f0-4e1c-bb2e-273fbe68c927)

#### - LENGTH
Fungsi LENGTH() digunakan untuk menghitung banyak nya karakter pada tiap
data di suatu kolom.
```
select name,length (name) as TOTAL_CHAR
from student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/16c7e542-5c84-4873-a554-b06a77c17e7a)

#### - REPLACE
Sesuai namanya, fungsi replace() akan menggantikan sebuah text dengan text
yang diinginkan.
```
select name, replace (name,'Manber','BUDI') as NAMA_BARU
from student ;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/d4625b8b-c9a7-43db-b864-8897a160aaf6)

### b. Numeric Function (Math)
#### - ABS
Fungsi abs singkatan dari absolute. Sesuai namanya, fungsi ini akan
mengembalikan nilai absolut dari nilai input.
```
SELECT ABS(salary)
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/274de2ea-72bb-45bf-ade2-a6cc791e362c)

#### - CEILING
Fungsi CEILING digunakan untuk mengembalikan nilai integer terbesar dari nilai
input tersebut.
```
SELECT CEILING(tot_cred)
FROM student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/0bde1b31-3435-4528-84bd-f0412f9cb5b7)

#### - FLOOR
Kebalikan dari CEILING, FLOOR akan mengembalikan nilai integer terkecil
yang terdekat dari nilai input.
```
SELECT FLOOR(tot_cred)
FROM student;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/b2de6a6b-c985-4081-a43a-d6bf00bb333e)

#### - ROUND
Fungsi ROUND akan mengembalikan nilai pembulatan dari suatu nilai desimal.
```
SELECT ROUND(salary)
FROM instructor;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/d3790685-f705-418b-917c-cb1b11b703ca)


