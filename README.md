# CAD-CAM-modul-3

# CAD/CAM SolidWorks – Basic Modeling Tools

Dokumen ini menjelaskan beberapa fitur dasar yang sering digunakan dalam proses pemodelan 3D menggunakan SolidWorks. Tools yang dibahas meliputi:

- Extrude Base
- Revolved Base
- Extrude Cut
- Reference Geometry

Tools ini merupakan dasar dalam pembuatan model 3D sebelum masuk ke tahap assembly maupun proses manufaktur.

---

# 1. Extrude Base

## Pengertian
Extrude Base (atau Boss-Extrude) adalah fitur yang digunakan untuk membuat objek 3D dari sebuah sketch 2D dengan cara mengekstrusi (menarik) sketch tersebut ke arah tertentu sehingga memiliki ketebalan.

## Cara Kerja
1. Buat sketch 2D pada sebuah plane.
2. Tentukan bentuk geometri (rectangle, circle, dll).
3. Gunakan fitur **Extrude Boss/Base**.
4. Tentukan kedalaman ekstrusi.

## Parameter Utama
- Depth (kedalaman ekstrusi)
- Direction (arah ekstrusi)
- End Condition (Blind, Through All, Mid Plane)

## Contoh Penggunaan
- Membuat balok
- Membuat silinder
- Membuat base part suatu komponen mekanik

---

# 2. Revolved Base

## Pengertian
Revolved Base adalah fitur yang membuat objek 3D dengan cara memutar sebuah sketch terhadap suatu sumbu.

Fitur ini sangat cocok untuk membuat komponen yang memiliki bentuk simetris terhadap sumbu putar.

## Cara Kerja
1. Buat sketch profil setengah bentuk objek.
2. Buat garis **centerline** sebagai sumbu putar.
3. Gunakan fitur **Revolved Boss/Base**.
4. Tentukan sudut rotasi (biasanya 360°).

## Contoh Penggunaan
- Poros (shaft)
- Pulley
- Botol
- Roda

---

# 3. Extrude Cut

## Pengertian
Extrude Cut adalah fitur yang digunakan untuk **menghilangkan material** dari sebuah model 3D dengan mengekstrusi sketch ke dalam objek.

Jika Extrude Base menambah material, maka Extrude Cut melakukan kebalikannya yaitu memotong material.

## Cara Kerja
1. Buat sketch pada permukaan objek.
2. Tentukan bentuk potongan (circle, rectangle, dll).
3. Gunakan fitur **Extruded Cut**.
4. Tentukan kedalaman pemotongan.

## Parameter Utama
- Cut depth
- Through All
- Blind
- Up to Surface

## Contoh Penggunaan
- Membuat lubang baut
- Membuat slot
- Membuat rongga pada komponen

---

# 4. Reference Geometry

## Pengertian
Reference Geometry adalah elemen referensi yang digunakan untuk membantu pembuatan dan pengaturan model 3D.

Elemen ini tidak menjadi bagian dari bentuk utama objek tetapi digunakan sebagai acuan.

## Jenis Reference Geometry

### Plane
Bidang tambahan yang digunakan untuk membuat sketch baru.

### Axis
Sumbu referensi untuk proses rotasi atau pattern.

### Point
Titik referensi untuk menentukan posisi fitur.

### Coordinate System
Digunakan untuk referensi posisi dalam assembly atau CAM.

---

# Pentingnya Reference Geometry

Reference Geometry membantu dalam:

- Membuat sketch pada posisi tertentu
- Membuat fitur yang kompleks
- Menjaga konsistensi desain
- Mempermudah proses assembly

Dalam desain profesional, penggunaan reference geometry sangat penting untuk menjaga model tetap parametrik dan mudah dimodifikasi.

---

# Workflow Dasar Modeling di SolidWorks

Urutan umum pembuatan model:

1. Membuat Sketch
2. Menggunakan **Extrude Base** untuk membuat bentuk dasar
3. Menggunakan **Revolve** untuk bentuk simetris
4. Menggunakan **Extrude Cut** untuk membuat lubang atau potongan
5. Menggunakan **Reference Geometry** untuk fitur tambahan

---

# Kesimpulan

Extrude Base, Revolved Base, dan Extrude Cut merupakan fitur utama dalam pembuatan model 3D di SolidWorks. Reference Geometry berfungsi sebagai elemen pendukung yang membantu dalam membuat desain yang lebih kompleks dan presisi.

Dengan memahami keempat tools ini, pengguna dapat membuat berbagai model mekanik secara efisien dan parametrik.
