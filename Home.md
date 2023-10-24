# TUGAS 3 DML 

Dibawah ini merupakan langkah pengerjaan praktikum serta hasil screenshot pengerjaan Praktikum Modul 3 saya mengenai DML

## Langkah Pengerjaan

1. Penggunaan Create database tugas2 dan use tugas2
Perintah create database tugas2; digunakan untuk membuat database baru dengan nama "tugas2". Database ini akan menjadi ruang kerja untuk tabel-tabel yang akan dibuat selanjutnya. Perintah use tugas2; digunakan untuk memilih database "tugas2" agar dapat digunakan.
`create database tugas2;
use tugas2;`

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/85d5b917-a948-463b-aedd-0a6a812c536a)

2. Pembuatan table pada database tugas2
pembuatan table ini akan selalu menggunakan kunci "create table (nama table).ditugas ini akan dibuat 6 table yaitu sebagai berikut 
* Tabel FAKULTAS: Membuat tabel dengan kolom ID_fakultas dan fakultas.
* Tabel STRATA: Membuat tabel dengan kolom ID_Strata, singkat, dan strata.
* Tabel SELEKSI_MASUK: Membuat tabel dengan kolom ID_seleksimasuk, singkat, dan seleksi_masuk.
* Tabel JURUSAN: Membuat tabel dengan kolom ID_Jurusan, ID_fakultas, dan jurusan.
* Tabel PROGRAM_STUDI: Membuat tabel dengan kolom id_program_studi, id_strata, id_jurusan, dan program_studi.
* Tabel MAHASISWA: Membuat tabel dengan kolom NIM, id_seleksimasuk, id_program_studi, nama, angkatan, tgl_lahir, kota_lahir, dan jenis_kelamin.

Syntaxnya sebagai berikut : 
`create table FAKULTAS(
	ID_fakultas smallint primary key,
	fakultas varchar(45)
);

create table strata(
	ID_Strata smallint primary key,
	singkat varchar(10),
	strata varchar (45)
);

create table seleksi_masuk(
	ID_seleksimasuk smallint primary key,
	singkat varchar(12),
	seleksi_masuk varchar (45)
);

create table jurusan(
	ID_Jurusan smallint primary key,
	ID_fakultas smallint references FAKULTAS(ID_fakultas),
	jurusan varchar (45)
);

create table program_studi(
	id_program_studi smallint primary key,
	id_strata smallint references strata (id_strata),
	id_jurusan smallint references jurusan(id_jurusan),
	program_studi varchar (60)
);

create table mahasiswa(
	NIM varchar (15) primary key,
	id_seleksimasuk smallint references seleksi_masuk (id_seleksimasuk),
	id_program_studi smallint references program_studi (id_program_studi),
	nama varchar(45),
	angkatan smallint,
	tgl_lahir date,
	kota_lahir varchar (60),
	jenis_kelamin char(1)
);`

<img width="960" alt="image" src="https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/84e8f285-c36f-4303-8cd7-da03f0b99ade">

3. Pengecekan tabel 
setelah semua tabel di buat kita bisa cek tabel yang kita buat dengan cara klik kanan pada database lalu pilih view diagram seperti gambar dibawah. lalu pastikan tabel sudah sesuai dengan contoh yang diberikan
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/3ff85258-2f0c-446f-b92e-ff707d50f2e7)

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/e9e2558c-42c0-4c20-a4f6-019fdb18a35a)


4. Penggunaan Insert data
pada bagian ini kita akan menggunakan kata kunci insert into (nama tabel) value (value yang akan diinputkan). insert sendiri befungsi untuk menambahkan atau menyisipkan data dalam tabel yang telah dibuat. disini saya menambahkan value dari semua tabel yaitu fakultas, jurusan, strata, program_studi, seleksi_masuk, dan mahasiswa seperti contoh yang diberikan

syntaxnya sebagai berikut : 

`insert into fakultas values
(1,'Ekonomi & Bisnis'),
(2,'Ilmu Komputer');

insert into jurusan values
(21,2,'informatika'),
(22,2,'sistem informasi'),
(23,2,'teknik komputer');

insert into strata values 
(1,'D1','Diploma'),
(2,'S1','Sarjana'),
(3,'S2','Magister');

insert into program_studi values
(211,2,21,'teknik informatika'),
(212,2,21, 'teknik komputer'),
(219,3,21,'magister ilmu komputer');

insert into seleksi_masuk values
(1,'SNMPTN','SELEKSI NASIONAL MAHASISWA PTN'),
(2, 'SBMPTN', 'SELEKSI BERSAMA MAHASISWA PTN');

insert into mahasiswa values
('155150400',1,211,'JONI',2015,'1997-1-1','Malang','W'),
('155150401',2,212,'JONO',2015,'1997-10-2','Situbondo','P');`

<img width="960" alt="image" src="https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/da851ee0-aa82-43d8-b473-94465ed96269">

5. Pembaruan Data
kita dapat memperbarui data pada tabel dengan menggunaakan pernyataan atau kata kunci update nama_tabel set nama_kolom = nilai where kriteria.
penggunaan `select * from nama_tabel;` untuk menampilkan data tabel yang telah diperbarui
`update mahasiswa set nama = 'DERA' where nama = 'jono';

select * from mahasiswa;

update mahasiswa set nama = 'JONO' where nama ='DERA';

select * from mahasiswa ;`

<img width="960" alt="image" src="https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/9b8c419f-8a53-49fb-8d13-5399a24fe694">

6. Penghapusan data
penghapusan data menggunakan pernyataan atau kata kunci `delete nama_tabel where kriteria;` digunakan untuk menghapus kolom/value tabel yang ingin dihapus. penggunaan `select * from nama_tabel;` untuk menampilkan data tabel yang telah diperbarui setelah ada value yang dihapus.
syntaxnya : `delete from mahasiswa where nama = 'JONI';

select * from mahasiswa ;`

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/3c7142f4-dfc7-4de7-8492-0fb9262b4f67)

ss keseluruhan:
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/48e472b3-6d76-4e1f-bad5-462784779872)
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/5e2652c5-7e26-4d50-aa20-0af5ac41e88c)
