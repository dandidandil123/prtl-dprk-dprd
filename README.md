# 🏛️ Portal Data DPR (Express.js + SQLite)

Aplikasi ini adalah portal data anggota DPRK / DPRD berbasis **Express.js** dengan **SQLite**. Frontend dibangun dengan Tailwind CSS, sedangkan backend menggunakan API Express.js yang cepat dan ringan.

⚠️ **Disclaimer:**  
Data anggota DPR RI yang digunakan di sini **berasal dari hasil leak / data farm** yang tersebar di internet. Data ini **bisa valid** atau **sudah tidak valid**. Proyek ini **dibuat semata-mata untuk pembelajaran developer**, **bukan untuk tujuan komersial atau penyalahgunaan data pribadi**.

---

## 📂 Struktur Folder
```
.
├── public/
│   ├── index.html
│   ├── dashboard.html
├── server.js
├── package.json
├── render.yaml
├── dpr_data.db            # Database SQLite siap pakai
├── dpr_data_clean.csv     # Data mentah (hasil leak/farm)
```

---

## 🚀 Menjalankan Secara Lokal

### 1. Clone repository
```bash
git clone https://github.com/dandidandil123/prtl-dprk-dprd.git
cd prtl-dprk-dprd
```

### 2. Install dependencies
Pastikan sudah terinstall Node.js & npm/yarn.
```bash
npm install
# atau
yarn install
```

### 3. Jalankan server
```bash
npm start
# atau
node server.js
```

Server akan berjalan di `http://localhost:3000`.

### 4. Akses aplikasi
Buka browser ke `http://localhost:3000` untuk melihat frontend.  
API tersedia di `http://localhost:3000/api/...`

---

## 📸 Screenshots Aplikasi

### 1. Terminal Startup
![Terminal Startup](screenshots/terminal.png)

### 2. Homepage - Landing Page
![Homepage](screenshots/home.png)

### 3. Dashboard - Analitics data
![Dashboard](screenshots/dashboard.png)

### 4. Result Search - Hasil Pencarian
![Search Result](screenshots/result_search.png)

### 5. Detail Anggota DPR
![Member Detail](screenshots/detail.png)

### 6. Statistics Page
![Statistics](screenshots/statistik.png)

### 7. Mobile Responsive View
![Mobile View](screenshots/mobile_view.png)

### 8. Export/Download Data
![Export Data](screenshots/11_export_data.png)

---

## 📊 Database & Data Mentah

- **`dpr_data.db`** adalah database SQLite siap pakai. Server otomatis akan menggunakan file ini.
- **`dpr_data_clean.csv`** adalah data mentah hasil leak/farm.  
  Jika Anda ingin mengisi ulang database dari CSV ini, buat skrip import sendiri sesuai kebutuhan.

> ⚠️ **Catatan:** Data di file CSV maupun database berasal dari **hasil leak / data farm**. Data ini bisa valid atau sudah tidak valid. Proyek ini dibuat hanya untuk **pembelajaran developer**.

---

## ☁️ Deploy ke Render

### 1. Setup Render
1. Buat akun di [Render](https://render.com)
2. Buat **New Web Service**
3. Hubungkan ke repository GitHub Anda
4. Pilih branch (misalnya `main`)

### 2. Environment Configuration
Pada bagian **Environment**:
- `Build Command`: `npm install`
- `Start Command`: `node server.js`

### 3. Auto Deploy
Render otomatis membaca file `render.yaml` jika ada, sehingga setting lebih mudah.

Setelah deploy, aplikasi bisa diakses di URL Render yang diberikan, misalnya `https://nama-project.onrender.com`.

---

## 🔗 API Endpoints

| Endpoint | Method | Deskripsi |
|----------|--------|-----------|
| `/api/health` | GET | Cek kesehatan server |
| `/api/members` | GET | Ambil semua anggota DPR |
| `/api/search` | POST | Cari anggota DPR (dengan pagination & filter) |
| `/api/members/:id` | GET | Ambil detail anggota DPR by ID |
| `/api/stats` | GET | Statistik anggota DPR |
| `/api/filters` | GET | Opsi filter (fraksi, partai, agama, dll.) |
| `/api/export` | GET | Ekspor data / Download data |

---

## 🔧 Cara Penggunaan

### Web Interface
1. **Homepage**: Akses `http://localhost:3000` untuk halaman utama
2. **Dashboard**: Navigasi ke dashboard untuk melihat daftar anggota
3. **Search**: Gunakan fitur pencarian dengan berbagai filter
4. **Detail**: Klik anggota untuk melihat informasi lengkap
5. **Export**: Download data dalam format CSV/JSON

### API Usage
```bash
# Health check
curl http://localhost:3000/api/health

# Get all members
curl http://localhost:3000/api/members

# Search members
curl -X POST http://localhost:3000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query": "nama", "page": 1, "limit": 10}'

# Get member by ID
curl http://localhost:3000/api/members/1

# Get statistics
curl http://localhost:3000/api/stats

# Get filter options
curl http://localhost:3000/api/filters

# Export data
curl http://localhost:3000/api/export
```

---

## 🛠️ Troubleshooting

### Error: Port already in use
```bash
# Cari proses yang menggunakan port 3000
lsof -i :3000

# Kill proses
kill -9 <PID>

# Atau gunakan port lain
PORT=3001 node server.js
```

### Error: Database not found
```bash
# Pastikan file database ada
ls -la dpr_data.db

# Jika tidak ada, buat database baru dari CSV
node scripts/import-csv.js  # (jika ada script import)
```

### Error: Module not found
```bash
# Install ulang dependencies
rm -rf node_modules package-lock.json
npm install

# Atau dengan yarn
rm -rf node_modules yarn.lock
yarn install
```

### Error: SQLite connection
```bash
# Install sqlite3
npm install sqlite3

# Cek database
sqlite3 dpr_data.db ".tables"
```

---

## 📱 Features

### Frontend Features
- ✅ Responsive design dengan Tailwind CSS
- ✅ Search dan filter anggota DPR
- ✅ Pagination untuk navigasi data
- ✅ Detail view anggota
- ✅ Export data functionality
- ✅ Statistics dashboard
- ✅ Mobile-friendly interface

### Backend Features
- ✅ Express.js REST API
- ✅ SQLite database integration
- ✅ Search dengan multiple filters
- ✅ Pagination support
- ✅ Data export (CSV/JSON)
- ✅ Health monitoring
- ✅ CORS enabled
- ✅ Error handling

### Deployment Features
- ✅ Render.com ready
- ✅ Environment configuration
- ✅ Auto-deploy dengan GitHub
- ✅ Production optimized
- ✅ Static file serving

---

## 🔄 Update dan Maintenance

### Update Dependencies
```bash
# Cek outdated packages
npm outdated

# Update semua packages
npm update

# Update package tertentu
npm install express@latest

# Save updated versions
npm install --save
```

### Database Maintenance
```bash
# Backup database
cp dpr_data.db dpr_data_backup.db

# Vacuum database (optimize)
sqlite3 dpr_data.db "VACUUM;"

# Check database integrity
sqlite3 dpr_data.db "PRAGMA integrity_check;"
```

### Log Monitoring
```bash
# Jalankan dengan logging
DEBUG=app:* node server.js

# Dengan PM2 (production)
npm install -g pm2
pm2 start server.js --name "dpr-portal"
pm2 logs dpr-portal
```

---

## 📊 Database Schema

```sql
-- Contoh struktur tabel (sesuaikan dengan data aktual)
CREATE TABLE members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nama TEXT NOT NULL,
    partai TEXT,
    fraksi TEXT,
    daerah_pemilihan TEXT,
    agama TEXT,
    jenis_kelamin TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Index untuk optimasi pencarian
CREATE INDEX idx_nama ON members(nama);
CREATE INDEX idx_partai ON members(partai);
CREATE INDEX idx_fraksi ON members(fraksi);
```

## 📞 Bantuan Teknis

Jika mengalami masalah:

1. **Cek log server** di terminal
2. **Pastikan Node.js version** 14+ 
3. **Verifikasi database** file ada dan accessible
4. **Cek port availability**
5. **Pastikan dependencies** terinstall lengkap

---

© 2025 Portal Data DPRK / DPRD -- Express.js Version
