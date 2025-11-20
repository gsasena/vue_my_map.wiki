# Persiapan Lingkungan dan Instalasi Lokal

Panduan ini akan memandu Anda melalui langkah-langkah yang diperlukan untuk meng-*clone* dan menjalankan aplikasi Peta Koperasi di mesin lokal Anda.

## Prasyarat Wajib

Pastikan Anda telah menginstal perangkat lunak berikut:

* **Node.js dan NPM:** Versi stabil terbaru.
* **Git:** Untuk mengelola kontrol versi.

## Langkah Instalasi

Ikuti perintah ini secara berurutan di *terminal* atau *command prompt* Anda:

1.  **Menggandakan Repositori (Clone):**
    ```bash
    git clone [https://www.andarepository.com/](https://www.andarepository.com/)
    ```
2.  **Masuk ke Direktori Proyek:**
    ```bash
    cd [nama-folder-proyek]
    ```
3.  **Instal Dependensi:**
    ```bash
    npm install
    ```
4.  **Menjalankan Aplikasi dalam Mode Pengembangan:**
    ```bash
    npm run dev
    ```

Aplikasi kini seharusnya dapat diakses melalui *browser* Anda di alamat `http://localhost:5173`.
