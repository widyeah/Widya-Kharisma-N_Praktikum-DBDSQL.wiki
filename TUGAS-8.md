TUGAS 8 PRAKTIKUM DBD-SQL
> Widya Kharisma Ningrum/225150600111008/DBD-SQL-A

# MODUL 11: UNION & SUBQUERY
## Soal
1. Lakukan perintah Insert seperti yang ada pada Perintah 6.7 untuk menambahkan
data pada table Mahasiswa
```
INSERT INTO AKADEMIK.MAHASISWA
VALUES('155150404', 1,212,'JESSY',2016,'1999-2-10','BANDUNG','F'),
('155150405', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','M');
```

2. Lakukan perintah DDL seperti yang ada pada Perintah 6.8 untuk membuat sebuah table baru
Mahasiswa_Pindahan
```
CREATE TABLE AKADEMIK.MAHASISWA_PINDAHAN(
NIM VARCHAR(15) NOT NULL PRIMARY KEY,
ID_SELEKSI_MASUK SMALLINT,
FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES
AKADEMIK.SELEKSI_MASUK(ID_SELEKSI_MASUK),
ID_PROGRAM_STUDI SMALLINT,
FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES
AKADEMIK.PROGRAM_STUDI(ID_PROGRAM_STUDI),
NAMA VARCHAR(45),
ANGKATAN SMALLINT,
TGL_LAHIR DATE,
KOTA_LAHIR VARCHAR(60),
JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('M','F'))
);
``````


3. Lakukan perintah Insert seperti yang ada pada Perintah 6.9 untuk menambahkan data pada table Mahasiswa_Pindahan
```
INSERT INTO AKADEMIK.MAHASISWA_PINDAHAN
VALUES ('155150500', 1 ,211,'BUDI', 2015,'1997-3-3','BANYUWANGI','M'),
('155150501', 2,212,'ANDI',2015,'1997-2-21','JAKARTA','M'),
('155150502', 2 ,211,'DIMAS', 2015,'1998-4-11','SURABAYA','M'),
('155150503', 2 ,211,'DIDIN',2015,'1997-2-26','BANDUNG','M');
```

4. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa yang
memiliki Kota Lahir dengan inisial B dan dari Mahasiswa_Pindahan yang memiliki Nama
dengan inisial D. Urutkan berdasarkan NIM.
5. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa
Angkatan 2015 dan dari Mahasiswa_Pindahan tetapi kecuali Mahasiswa_Pindahan yang
memiliki Kota Lahir dengan inisial M urutkan berdasarkan NIM.

## LATIHAN
1. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang
sama dengan Mahasiswa Pindahan dengan nama BUDI
2. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang
sama dengan seluruh Mahasiswa Pindahan

## JAWABAN SOAL
### 1. Melakukan perintah Insert seperti yang ada pada Perintah 6.7 untuk menambahkan
data pada table Mahasiswa
```
INSERT INTO AKADEMIK.MAHASISWA
VALUES('155150404', 1,212,'JESSY',2016,'1999-2-10','BANDUNG','F'),
('155150405', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','M');
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/9d938aaa-730c-4349-9166-9ce95f2a8a51)

### 2. Melakukan perintah DDL seperti yang ada pada Perintah 6.8 untuk membuat sebuah table baru Mahasiswa_Pindahan
```
CREATE TABLE AKADEMIK.MAHASISWA_PINDAHAN(
NIM VARCHAR(15) NOT NULL PRIMARY KEY,
ID_SELEKSI_MASUK SMALLINT,
FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES
AKADEMIK.SELEKSI_MASUK(ID_SELEKSI_MASUK),
ID_PROGRAM_STUDI SMALLINT,
FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES
AKADEMIK.PROGRAM_STUDI(ID_PROGRAM_STUDI),
NAMA VARCHAR(45),
ANGKATAN SMALLINT,
TGL_LAHIR DATE,
KOTA_LAHIR VARCHAR(60),
JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('M','F'))
);
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/aceba773-b9df-4c27-baff-4bf559d00301)


### 3. Melakukan perintah Insert seperti yang ada pada Perintah 6.9 untuk menambahkan data pada table Mahasiswa_Pindahan
```
INSERT INTO AKADEMIK.MAHASISWA_PINDAHAN
VALUES ('155150500', 1 ,211,'BUDI', 2015,'1997-3-3','BANYUWANGI','M'),
('155150501', 2,212,'ANDI',2015,'1997-2-21','JAKARTA','M'),
('155150502', 2 ,211,'DIMAS', 2015,'1998-4-11','SURABAYA','M'),
('155150503', 2 ,211,'DIDIN',2015,'1997-2-26','BANDUNG','M');
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/8a19d509-f0b5-4bd0-9925-23ab694c3231)


### 4. Menampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa yang
memiliki Kota Lahir dengan inisial B dan dari Mahasiswa_Pindahan yang memiliki Nama
dengan inisial D. Urutkan berdasarkan NIM.
```
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa
WHERE KOTA_LAHIR LIKE 'B%'
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa_Pindahan
WHERE NAMA LIKE 'D%'
ORDER BY NIM;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/e05038d8-8230-4201-8201-e3834ab7a940)

### 5. Menampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa
Angkatan 2015 dan dari Mahasiswa_Pindahan tetapi kecuali Mahasiswa_Pindahan yang
memiliki Kota Lahir dengan inisial M urutkan berdasarkan NIM.
```
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa
WHERE ANGKATAN = 2015
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa_Pindahan
WHERE ANGKATAN = 2015 AND KOTA_LAHIR NOT LIKE 'M%'
ORDER BY NIM;
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/54e7847c-9004-44b9-9491-17f727dc4b0f)


## JAWABAN LATIHAN
### 1. Menampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang
sama dengan Mahasiswa Pindahan dengan nama BUDI
```
SELECT M.NIM, M.NAMA, M.ANGKATAN
FROM Mahasiswa M
JOIN Mahasiswa_Pindahan MP ON M.KOTA_LAHIR = MP.KOTA_LAHIR
WHERE MP.NAMA = 'BUDI';
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/fbd68640-40be-4e94-a0cd-2afcbd05e117)

### 2. Menampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang
sama dengan seluruh Mahasiswa Pindahan
```
SELECT M.NIM, M.NAMA, M.ANGKATAN
FROM Mahasiswa M
WHERE M.KOTA_LAHIR IN (SELECT KOTA_LAHIR FROM Mahasiswa_Pindahan);
```
![image](https://github.com/widyeah/Widya-Kharisma-N_Praktikum-DBDSQL/assets/128489060/f0c8c22e-8415-494c-9fe0-312313045cd9)




