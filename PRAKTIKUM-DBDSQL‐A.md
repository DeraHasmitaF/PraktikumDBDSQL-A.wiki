# Tugas 4 JOIN
Dibawah ini merupakan langkah pengerjaan praktikum serta hasil screenshot pengerjaan Praktikum Modul 8 saya mengenai JOIN

## Langkah Pengerjaan
1. Penggunaan Create database sampel_university dan use sampel_university Perintah create database sampel_university; digunakan untuk membuat database baru dengan nama "sampel_university". Database ini akan menjadi ruang kerja untuk tabel-tabel yang akan dibuat selanjutnya. Perintah use sampel_university; digunakan untuk memilih database "sampel_university" agar dapat digunakan `create database sampel_university; use sampel_university;`
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/429c56d0-6b9b-41a6-9b8b-3a831392831d)


2. Pembuatan table pada database tugas2 pembuatan table ini akan selalu menggunakan kunci "create table (nama table).ditugas ini akan dibuat 10 table yaitu sebagai berikut:
* a. tabel "classroom" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kombinasi dari kolom "building" dan "room_number".
* b.  tabel "department" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kolom "dept_name" dan terdapat batasan (constraint) yang memeriksa apakah nilai di kolom "budget" lebih besar dari 0.
* c. tabel "course" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kolom "course_id" dan terdapat juga kunci asing (foreign key) yang merujuk ke tabel "department" dan mengatur aksi saat terjadi penghapusan data di tabel utama.
* d. tabel "instructor" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kolom "ID" dan terdapat juga kunci asing (foreign key) yang merujuk ke tabel "department" dan mengatur aksi saat terjadi penghapusan data di tabel utama.
* e. tabel "section" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kombinasi dari beberapa kolom, dan terdapat kunci asing (foreign key) yang merujuk ke tabel "course" dan "classroom" dengan penanganan aksi yang berbeda saat terjadi penghapusan data di tabel utama.
* f.  tabel "teaches" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kombinasi dari beberapa kolom, dan terdapat kunci asing (foreign key) yang merujuk ke tabel "section" dan "instructor" dengan penanganan aksi yang berbeda saat terjadi penghapusan data di tabel utama.
* g. tabel "student" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kolom "ID" dan terdapat juga kunci asing (foreign key) yang merujuk ke tabel "department" dan mengatur aksi saat terjadi penghapusan data di tabel utama.
* h.  tabel "takes" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kombinasi dari beberapa kolom, dan terdapat kunci asing (foreign key) yang merujuk ke tabel "section" dan "student" dengan penanganan aksi yang berbeda saat terjadi penghapusan data di tabel utama.
* i. tabel "advisor" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kolom "s_ID" dan terdapat kunci asing (foreign key) yang merujuk ke tabel "instructor" dan "student" dengan penanganan aksi yang berbeda saat terjadi penghapusan data di tabel utama.
* j. tabel "time_slot" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kombinasi dari beberapa kolom, dan terdapat batasan (constraint) pada beberapa kolom terkait waktu.
* h. tabel "prereq" dengan kolom-kolom yang disebutkan, di mana kunci utama (primary key) adalah kombinasi dari beberapa kolom, dan terdapat kunci asing (foreign key) yang merujuk ke tabel "course" dengan penanganan aksi yang berbeda saat terjadi penghapusan data di tabel utama.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/287f89ae-ade4-494e-b89d-16ff7ecf7983)

3. Penggunaan insert data, pada syntax ini menggunakan kata kunci insert into yang merupakan  perintah INSERT yang digunakan untuk memasukkan data ke dalam tabel "time_slot" dan "classroom" sesuai dengan skema yang telah ditentukan sebelumnya. data yang diberikan begitu banyak, contoh beberapa syntax data `insert into time_slot values ( 'A', 'M', 8, 0, 8, 50); insert into time_slot values ( 'A', 'W', 8, 0, 8, 50); insert into time_slot values ( 'A', 'F', 8, 0, 8, 50); insert into time_slot values ( 'B', 'M', 9, 0, 9, 50); insert into time_slot values ( 'B', 'W', 9, 0, 9, 50); insert into classroom values('Lamberton', 134, 10); insert into classroom values('Chandler', 375, 10); insert into classroom values('Fairchild', 145, 27); insert into classroom values('Nassau', 45, 92); insert into classroom values('Grace', 40, 34);`
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/43c3e534-c72c-4a4c-9f46-e963874b153a)

4. semua syntax database di run agar mengetahui ada error atau tidak
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/37b313be-e225-4232-8a3c-f245fb8a3fd9)

5. Peggunaan kata kunci select join untuk menampilkan semua nama Mahasiswa beserta nama department. perintah select ini mengambil nama siswa (student.name) dan nama departemen (department.dept_name) dari tabel siswa dan departemen di mana departemen siswa cocok dengan departemen di tabel departemen. Hal ini dilakukan dengan menggunakan klausul WHERE.
syntax : `select student.name, department.dept_name from student, department where student.dept_name=department.dept_name;`
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/62ef5813-3ddb-4657-a431-db824037f525)
### tabel hasil
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/44dbf7e6-8388-4305-8cb6-132970ee68d3)

6. Penggunaan select join untuk menampilkan semua nama student beserta nama department yang memiliki total SKS (total credit) lebih dari 100. Pernyataan SELECT ini mengambil nama siswa (s.name), nama departemen (d.dept_name), dan total kredit yang diambil siswa (SUM(c.credits)) dari tabel siswa, departemen, mengambil (takes), dan kursus (course). Perintah ini menggunakan operasi JOIN untuk menggabungkan data dari berbagai tabel berdasarkan kriteria yang telah ditentukan. Kemudian, pernyataan GROUP BY digunakan untuk mengelompokkan data berdasarkan nama siswa dan nama departemen. HAVING digunakan untuk memfilter kelompok data yang memiliki jumlah kredit lebih dari 100.

syntax: `SELECT s.name as student_name, d.dept_name as department_name, SUM(c.credits) as total_credit FROM student s JOIN department d ON s.dept_name = d.dept_name JOIN takes t ON s.ID = t.ID JOIN course c ON t.course_id = c.course_id GROUP BY s.name, d.dept_name HAVING SUM(c.credits) > 100;`
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/4e78ccb9-b7d6-4d0d-92ff-77aef297ab03)

### hasil tabel : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/8b801db1-7c4d-4de9-837d-f369c4fbecc6)

7. Penggunaan select join untuk menampilkan nama student dan nama instructor yang bekerja pada department yang sama. pernyataan select ini mengambil nama siswa (s.name) dan nama instruktur (i.name) dari tabel siswa, departemen, dan instruktur. Ini juga menggunakan operasi JOIN untuk menggabungkan data dari tabel-tabel tersebut berdasarkan kriteria yang ditentukan. 

syntax : `SELECT s.name as student_name, i.name as instructor_name FROM student s JOIN department d ON s.dept_name = d.dept_name JOIN instructor i ON d.dept_name = i.dept_name;` 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/ebc8eafe-6853-4181-b378-f356d19b2ac5)

### hasil tabel : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/3dbfaa0e-b351-463a-8558-09b17503bebb)
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/22a18542-ff6d-42c7-8ff5-216af5588ffc)

### screenshot keseluruhan : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/e875b8fa-48b6-4601-8700-14300b5b96c0)
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/44f3803c-1502-437a-89a7-d8f32a1cdea8)
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL-A/assets/148057648/ce9c3f3b-30c7-4a5d-b45d-3e54a45168cc)
