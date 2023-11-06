TUGAS 4 PRAKTIKUM DBD-SQL
> Widya Kharisma Ningrum/225150600111008/DBD-SQL-A

# MODUL 8: SQL JOIN
## Soal
Mengacu pada data berikut https://drive.google.com/drive/folders/1PP6tSH-
XIAokt00jeOhxXxTc3rQ26Ra2?usp=sharing

Silakan download dan jalankan, kemudian lakukan perintah soal berikut :
1. Tampilkan semua nama Mahasiswa beserta nama department.
2. Tampilkan semua nama student beserta nama department yang memiliki total SKS
(total credit) lebih dari 100.
3. Tampilkan nama student dan nama instructor yang bekerja pada department yang
sama

## 1. Menampilkan semua nama Mahasiswa beserta nama department.
untuk Menampilkan semua nama  Mahasiswa beserta nama department menggunakan perintah berikut: 
```
SELECT student.name AS student_name, department.dept_name AS department_name
FROM student
JOIN department ON student.dept_name = department.dept_name;
```
> ![1ss](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/28ffb052-9ab7-48d9-b14e-1b67d7999eda)
> ![2](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/435f78af-a989-4c4f-b729-55d723222157)

* **SELECT student.name AS student_name, department.dept_name AS department_name**: bagian dari perintah SELECT yang menentukan kolom-kolom mana yang akan diambil dari tabel. Yang mana pada perintah di atas kita mengambil kolom nama dari tabel student dan mengambil kolom dept_name dari tabel departemen.
* **FROM student**: Menunjukkan bahwa kita akan mengambil data dari tabel bernama student.
* **JOIN department ON student.dept_name = department.dept_name;**: JOIN yang menghubungkan dua tabel yaitu student dan department Dengan kata lain, kita menggabungkan data mahasiswa dengan data departemen berdasarkan nama departemen.

## 2. Menampilkan semua nama student beserta nama department yang memiliki total SKS (total credit) lebih dari 100.
Untuk menampilkan semua nama student beserta nama department yang memiliki total SKS
(total credit) lebih dari 100. menggunakan perintah berikut: 
```
SELECT student.name AS student_name, department.dept_name AS department_name
FROM student
JOIN department ON student.dept_name = department.dept_name
WHERE student.tot_cred > 100;

```
> ![3](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/f72e14e8-a130-42a2-8242-d35193e03e23)
> ![4](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/e5de9d96-312c-4195-804f-95002a0635fb)


* **SELECT student.name AS student_name, department.dept_name AS department_name**: bagian dari perintah SELECT yang menentukan kolom-kolom mana yang akan diambil dari tabel. Yang mana pada perintah di atas kita mengambil kolom nama dari tabel student dan mengambil kolom dept_name dari tabel departemen.
* **FROM student**: Menunjukkan bahwa kita akan mengambil data dari tabel bernama student.
* **JOIN department ON student.dept_name = department.dept_name;**: JOIN yang menghubungkan dua tabel yaitu student dan department Dengan kata lain, kita menggabungkan data mahasiswa dengan data departemen berdasarkan nama departemen.
* **WHERE student.tot_cred > 100;** : WHERE digunakan untuk menyaring hasil. Di yang mana pada perintah diatas hanya akan mengambil data mahasiswa yang memiliki total kredit (tot_cred) lebih dari 100.

## 3. Menampilkan nama student dan nama instructor yang bekerja pada department yang sama.
Untuk Menampilkan nama student dan nama instructor yang bekerja pada department yang
sama menggunakan perintah berikut: 
```
SELECT student.name AS student_name, instructor.name AS instructor_name, student.dept_name AS department_name
FROM student
JOIN instructor ON student.dept_name = instructor.dept_name;

```
> ![5](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/40d2e481-608e-40f6-a9a9-f6ae45945786)
> ![6](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/e9f617a8-2f96-4fd2-a345-1c028bba3076)


* **SELECT student.name AS student_name, instructor.name AS instructor_name, student.dept_name AS department_name**: perintah SELECT yang menentukan kolom-kolom yang akan diambil.yang mana pada perintah di atas mengambil kolom name dari tabel student, mengambil kolom name dari tabel instructor serta mengambil dept_name dari tabel student.
* **FROM student**: Menunjukkan bahwa kita akan mengambil data dari tabel student. 
* **JOIN instructor ON student.dept_name = instructor.dept_name;**: JOIN menghubungkan data mahasiswa dengan data instruktur berdasarkan kesamaan nilai di kolom dept_name.


 