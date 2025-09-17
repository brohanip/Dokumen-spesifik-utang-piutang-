
# 📌 Dokumen Spesifikasi Perangkat Lunak

## 1. Product Requirement Document (PRD)
**Judul Produk:** Aplikasi Catatan Utang/Piutang  
**Platform:** Mobile (Android, offline)  
**Tujuan:**  
- Membantu pengguna mencatat utang dan piutang secara praktis.  
- Menyediakan laporan ringkas jumlah utang dan piutang.  
- Mengurangi resiko lupa mencatat transaksi.  

**Fitur Utama (MVP):**  
- Tambah catatan utang/piutang.  
- Daftar semua catatan.  
- Edit/Hapus catatan.  
- Ringkasan total utang & piutang.  
- Backup data ke file lokal (opsional).  

**Target Pengguna:**  
- UMKM  
- Individu  

---

## 2. ERD (Entity Relationship Diagram)

```
+-------------------+
|      User         |
+-------------------+
| user_id (PK)      |
| nama              |
| pin_login         |
+-------------------+
          |
          | 1
          |---< M
+-------------------+
|    Transaksi      |
+-------------------+
| transaksi_id (PK) |
| user_id (FK)      |
| tipe (utang/piut) |
| nama_orang        |
| jumlah            |
| tanggal           |
| catatan           |
+-------------------+
```

---

## 3. Software Requirement Specification (SRS)

### 3.1. Functional Requirements
1. Sistem harus bisa menambah, mengedit, dan menghapus catatan transaksi.  
2. Sistem harus menyimpan data transaksi secara lokal (SQLite/NoSQL local).  
3. Sistem harus menampilkan ringkasan total utang dan piutang.  
4. Sistem harus menyediakan autentikasi sederhana (PIN).  

### 3.2. Non-Functional Requirements
- **Usability:** UI sederhana dan mudah dipakai semua usia.  
- **Reliability:** Data tetap tersimpan meskipun aplikasi ditutup.  
- **Performance:** Proses input ≤ 1 detik.  
- **Security:** Aplikasi harus menggunakan PIN untuk membuka aplikasi.  

### 3.3. Constraints
- Aplikasi berjalan offline (tanpa internet).  
- Platform utama: Android 8.0+  

---

## 4. Software Design Document (SDD)

### 4.1. Arsitektur
- **Client-side:** Flutter (UI + Logic)  
- **Database:** SQLite lokal  
- **State Management:** Provider / Riverpod  

### 4.2. Modul
1. **Auth Module** → Login PIN.  
2. **Transaksi Module** → CRUD catatan utang/piutang.  
3. **Summary Module** → Total utang, total piutang.  
4. **Export/Backup Module** (opsional).  

### 4.3. UI Mockup (sketsa sederhana)
- **Halaman Login** → Input PIN.  
- **Dashboard** → Ringkasan total utang/piutang + tombol tambah.  
- **Form Transaksi** → Nama, jumlah, tipe (utang/piutang), tanggal, catatan.  
- **Daftar Transaksi** → List + opsi edit/hapus.  

---

## 5. Checklist Timeline Sprint MVP

| Sprint | Task |
|--------|------|
| Sprint 1 (1 minggu) | Setup project Flutter, Desain UI dasar (Login, Dashboard, Form transaksi) |
| Sprint 2 (1 minggu) | Implementasi database SQLite, CRUD transaksi |
| Sprint 3 (1 minggu) | Ringkasan total utang/piutang, Fitur edit/hapus transaksi |
| Sprint 4 (1 minggu) | Autentikasi PIN, Testing & Bug fixing |
| Sprint 5 (opsional) | Export/Backup data ke file lokal, Polishing UI |
