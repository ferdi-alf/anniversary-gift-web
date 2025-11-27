# Anniversary Website 🎉

Website anniversary interaktif yang menampilkan galeri foto, kenangan, puzzle, dan surat spesial.

## Fitur

- 📸 Galeri foto otomatis
- 💭 Koleksi kenangan
- 🧩 Puzzle interaktif
- 💌 Surat spesial

## Instalasi

### 1. Install Dependencies

```bash
npm install
```

### 2. Konfigurasi Environment

Copy file environment example:

```bash
cp .env.example .env.local
```

Lalu edit file `.env.local` dan sesuaikan `APP_KEY` dengan kebutuhan kamu:

```env
APP_KEY=111124
```

> **Note:** Ganti 6 angka di `APP_KEY` sesuai dengan preferensi kamu (misalnya tanggal anniversary).

### 3. Jalankan Development Server

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser kamu.

## Cara Penggunaan

Website ini bekerja secara otomatis dengan membaca foto dari folder yang tersedia. Kamu hanya perlu menambahkan foto ke folder yang sesuai:

### Struktur Folder

```
/public
  /images
    /gallery    # Untuk foto galeri umum
    /memories   # Untuk foto kenangan spesial
    /puzzle     # Untuk foto puzzle
    /surat      # Untuk gambar/foto surat
```

### Menambahkan Foto

1. Siapkan foto yang ingin ditampilkan
2. Masukkan foto ke folder yang sesuai di `/public/images/[nama-folder]`
3. Foto akan **otomatis tampil** di website tanpa perlu konfigurasi tambahan!

**Format foto yang didukung:** JPG, JPEG, PNG, GIF, WEBP

## Build untuk Production

```bash
npm run build
npm start
```

## Catatan

- Pastikan ukuran foto tidak terlalu besar untuk performa optimal
- Website akan otomatis mendeteksi semua foto di folder yang telah ditentukan
- Tidak perlu mengubah kode untuk menambah/mengurangi foto
