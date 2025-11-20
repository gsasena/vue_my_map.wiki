# Detail Fungsionalitas Aplikasi

Aplikasi Peta Koperasi menawarkan sejumlah fitur inti yang berfokus pada visualisasi data yang efisien:

## 1. Peta Tematik Interaktif (Choropleth Map)

Fitur utama adalah peta tematik yang menampilkan sebaran jumlah koperasi di 19 kecamatan Kabupaten Semarang. Skema pewarnaan (color grading) digunakan untuk memvisualisasikan kepadatan koperasi.

Saat pengguna mengarahkan kursor ke sebuah kecamatan:

* Sebuah *tooltip* akan muncul, menampilkan data spesifik **Koperasi Aktif** dan **Tidak Aktif**.
* Fungsi ini memungkinkan pengguna untuk membandingkan statistik antar wilayah dengan cepat.

## 2. Struktur Data

Data geografis dan metrik koperasi dimuat dari *file* **GeoJSON** statis yang tersimpan lokal (atau melalui endpoint API di *backend* jika ada). Aplikasi memastikan bahwa data yang ditampilkan selalu *real-time* dengan sumber data yang digunakan.

## 3. Komponen Frontend

Proyek ini dibangun di atas kerangka kerja **Vue.js**, memanfaatkan komponen reaktif untuk pembaruan UI yang dinamis dan efisien, terutama saat berinteraksi dengan peta.