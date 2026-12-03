# Klasifikasi Masukan & Evaluasi Peserta Kegiatan / Layanan (Kelompok 7)

Repositori ini merupakan purwarupa **Sprint 1** untuk mata kuliah *Kecerdasan Buatan Praktis (MK230)*. Proyek ini berfungsi sebagai "otak sistem" (`core.py`) berbasis terminal untuk menginterpretasi, mengklasifikasi, dan mengekstrak umpan balik teks bebas dari peserta kegiatan/layanan menjadi data terstruktur berformat JSON murni.

## 👥 Anggota Kelompok 7
1. [Ahmad Basyaru Latif] - [2024230081] - Ketua Tim / Lead Developer
2. [Fedli Yonaldi Johan] - [2024230068] - Anggota #tidak berpartisipasi
3. [Muhammad Khafid] - [2024230098] - Anggota
4. [Niar Ramadhani] - [2024230079] - Anggota

---

## 🛠️ Alur Skema JSON & Aturan Ekstraksi (Domain Kelompok 7)
Sistem otomatis mengekstrak teks masukan menjadi objek JSON dengan 4 kunci wajib berikut:
- `aspek_utama`: Komponen utama yang disorot (e.g., `Pemateri`, `Konsumsi`, `Fasilitas`, `Sistem Pendaftaran`, `Waktu`, atau `Tidak Diketahui`).
- `jenis_masukan`: Kategori sentimen masukan, terbatas pada pilihan: `Apresiasi`, `Keluhan`, `Saran`, atau `Campuran`.
- `poin_ringkas`: Inti dari masukan dalam 1 kalimat pendek dan padat.
- `perlu_tindak_lanjut`: Indikasi kebutuhan aksi lanjutan oleh penyelenggara, terbatas pada pilihan: `Ya`, `Tidak`, atau `Tidak Diketahui`.

---

## 🚀 Panduan Instalasi & Menjalankan Sistem

Ikuti langkah-langkah di bawah ini untuk memasang lingkungan kerja dan menguji program di komputer lokal Anda:

### 1. Kloning Repositori
Buka terminal/PowerShell Anda, lalu unduh repositori ini:
```bash
git clone https://github.com[username-github]/[nama-repo-anda].git
cd [nama-repo-anda]
```

### 2. Setup Virtual Environment (.venv) & Sterilisasi Lingkungan
Buat dan aktifkan lingkungan terisolasi untuk menghindari konflik pustaka:
```powershell
# Membuat virtual environment
py -m venv .venv

# Mengaktifkan di Windows PowerShell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.venv\Scripts\Activate.ps1
```
*Catatan: Pastikan muncul tanda `(.venv)` di bagian kiri baris perintah terminal Anda.*

### 3. Instalasi Dependensi Pustaka Inti
Pasang semua library pendukung yang tercatat di `requirements.txt`:
```bash
pip install -r requirements.txt
```

### 4. Manajemen Rahasia (Konfigurasi API Key)
Sistem ini menggunakan SDK Google GenAI terbaru (`gemini-3.5-flash-lite`). Demi keamanan data, kredensial wajib disimpan secara lokal:
1. Salin berkas `.env.example` dan ubah namanya menjadi `.env`:
   ```powershell
   cp .env.example .env
   ```
2. Buka berkas `.env` yang baru dibuat, lalu masukkan API Key Gemini Anda yang valid (didapatkan gratis dari Google AI Studio):
   ```text
   API_KEY=AIzaSyA_KodeAPIKeyGeminiAndaDiSini
   ```
*Peringatan: Berkas `.env` telah didaftarkan di `.gitignore` sehingga tidak akan pernah terunggah ke riwayat commit Git.*

---

## 🧪 Panduan Pengujian di Terminal (CLI)

Jalankan perintah berikut untuk mengaktifkan program interaktif berbasis CLI:
```bash
python core.py
```

### Skenario Kasus Uji Evaluasi:
Untuk mengisi Tabel Pencatatan Hasil Kasus Uji pada Lembar Tugas, lakukan 3 skenario berikut di terminal:

1. **U1 (Kasus Normal):** 
   - *Input:* `"Acaranya seru bgt tapi sayang AC ruangan mati"`
   - *Ekspektasi:* Mengekstrak aspek `Fasilitas`, jenis `Campuran`, dan meminta tindak lanjut `Ya`.
2. **U2 (Kasus Parsial):** 
   - *Input:* `"Acaranya keren bgt!"`
   - *Ekspektasi:* Mengekstrak jenis `Apresiasi`, sedangkan kolom kosong otomatis terisi `"Tidak Diketahui"`.
3. **U3 (Kasus Ekstrem/Ambigu):** 
   - *Input:* `"wkwk"` atau `"Halo"`
   - *Ekspektasi:* Sistem tidak crash, tidak mengarang data, dan menghasilkan format struktur JSON utuh.

Ketik `keluar` pada terminal untuk menghentikan jalannya program uji coba.