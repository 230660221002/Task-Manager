📅 Task Manager - Manajemen Tugas Interaktif  
## 🎯 Tema & Deskripsi Aplikasi

**Task Manager – Aplikasi Manajemen Tugas Interaktif**

**Deskripsi Singkat:**  
Task Manager merupakan aplikasi manajemen tugas berbasis web yang dirancang untuk meningkatkan produktivitas dan efisiensi pengguna dalam mengatur aktivitas harian. Aplikasi ini terinspirasi dari antarmuka Google Manager serta mengadopsi gaya desain minimalis modern seperti platform Gumroad. Dengan tampilan yang bersih dan responsif, Task Manager mendukung pengelolaan tugas secara interaktif melalui fitur-fitur cerdas yang mudah digunakan.

**Fitur utama:**

- 🗓️ Menambahkan tugas dengan judul, deskripsi, dan tanggal deadline.
- 🔥 Menentukan prioritas tugas: **Penting**, **Normal**, atau **Santai**.
- ✅ Menandai tugas sebagai selesai atau belum.
- 🔍 Mencari tugas secara real-time melalui fitur pencarian.
- 🎵 Memutar musik dari YouTube atau Spotify sebagai teman saat bekerja.
- 🔔 Fitur pengingat tugas berbasis waktu (reminder).
- 📝 Edit tugas melalui form dinamis dan pop-up konfirmasi.
- 🧹 Hapus tugas dengan konfirmasi dialog.
- 📊 Progress bar otomatis sesuai jumlah tugas selesai.
- 📂 Filter & sortir tugas berdasarkan status, deadline, dan prioritas.
- 📤 Export tugas ke file JSON untuk backup.
- 📥 Import tugas dari file JSON untuk memulihkan data.
- 🌙 Dark Mode dengan toggle switch dan penyimpanan preferensi di localStorage.
- 📱 Desain responsif untuk desktop & mobile.
- 💾 Penyimpanan data menggunakan `localStorage` agar data tidak hilang saat browser ditutup.

### 🗃 Struktur Data

Setiap tugas disimpan dalam format objek JavaScript berikut:

```js
{
  id: Number,           // ID unik berbasis timestamp
  title: String,        // Judul tugas
  date: String,         // Deadline (format: YYYY-MM-DD)
  description: String,  // Deskripsi tugas
  reminderTime: String, // Waktu notifikasi (opsional, format: HH:MM)
  done: Boolean,        // Status selesai atau belum
  priority: String      // Kategori tugas: 'penting', 'normal', atau 'santai'
}
```

## 📁 Struktur Direktori

```
task-manager/
├── public/             # File statis yang disalin langsung saat build
│ └── vite.svg

├── src/                # Folder kode utama aplikasi (source code)
│ ├── assets/           # (Opsional) Gambar, ikon, font
│ ├── components/       # Komponen UI modular
│ │ ├── Footer.jsx
│ │ ├── Header.jsx
│ │ ├── SearchBar.jsx
│ │ └── ...
│ ├── App.jsx           # Komponen utama aplikasi
│ └── App.css           # Gaya khusus untuk App.jsx
│ ├── main.jsx          # Entry point utama ReactDOM.render()
│ └── index.css         # File CSS/Tailwind utama

├── index.html          # Template HTML utama untuk Vite
├── package.json        # Konfigurasi proyek dan dependencies
├── package-lock.json   # Lock file untuk versi dependency (otomatis)
├── vite.config.js      # Konfigurasi build Vite
├── tailwind.config.cjs # Konfigurasi Tailwind CSS
├── postcss.config.cjs  # Konfigurasi PostCSS
├── eslint.config.js    # Aturan linting JavaScript
└── README.md           # Dokumentasi proyek
```

## 🚀 Cara Menjalankan Proyek

### 1. Clone Repository & Masuk ke Folder
```bash
cd task-manager
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Jalankan di Mode Development
```bash
npm run dev
```
Kemudian buka URL yang ditampilkan, biasanya:
```
http://localhost:5173/
```

### 4. Build untuk Produksi
```bash
npm run build
```
Output akan ada di folder `dist/`.

### ⚠️ Catatan untuk Windows (PowerShell)
Jika muncul error:
```
File C:\\Program Files\\nodejs\\npm.ps1 cannot be loaded because running scripts is disabled on this system.
```
Ada beberapa solusi:

1. **Gunakan Command Prompt (CMD):**
   ```bash
   npm run dev
   ```

2. **Atur Execution Policy di PowerShell (Run as Administrator):**
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
   ```
   Kemudian jalankan ulang `npm run dev`.

---

## 📤📥 Export & Import Data

- **Export JSON** → Menyimpan semua tugas ke file `tasks.json`. Cocok untuk backup atau pindah perangkat.
- **Import JSON** → Memulihkan semua tugas dari file `tasks.json` yang sudah ada sebelumnya. Cocok setelah reset browser atau saat berbagi data antar pengguna.

Contoh isi file hasil export:
```json
[
  {
    "id": 1693472812345,
    "title": "Belajar React",
    "date": "2025-09-05",
    "description": "Menyelesaikan modul useState & useEffect",
    "reminderTime": "",
    "done": false,
    "priority": "penting"
  },
  {
    "id": 1693472823456,
    "title": "Kerjakan Tugas Kuliah",
    "date": "2025-09-07",
    "description": "Pemrograman Front End",
    "reminderTime": "",
    "done": true,
    "priority": "normal"
  }
]
```

---

🌐 Link Aplikasi Live
```
https://taskflow-manager-app.netlify.app/
```
