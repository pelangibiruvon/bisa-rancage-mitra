# SURUHAN TUGAS — Pembuatan Web Mitra BISA RANCAGE (Sukang & Suteh)

Dokumen ini berisi instruksi lengkap (*task prompt*) yang siap diunggah ke **Antigravity** bersama paket kode `bisa-rancage-mitra-antigravity.zip` untuk membangun dan men-deploy **Portal Web Mitra (POV Sukang & Suteh)** pada **repositori & tautan (link) GitHub Pages terpisah** dari web pelanggan.

---

## 1. Identitas & Ruang Lingkup Proyek
- **Nama Platform (di UI):** `BISA RANCAGE — Mitra` *(jangan menampilkan nama PT atau badan hukum di antarmuka)*
- **Target Pengguna:** Mitra pekerja lapangan **Sukang (Super Kang)** dan **Suteh (Super Teh)** di Kota Bandung, Kecamatan Jatinangor, Kabupaten Bandung, dan Kabupaten Sumedang.
- **Ruang Lingkup:** **Khusus Antarmuka Mitra (Partner Web App)** pada tautan terpisah dari web pelanggan.
- **Gaya Desain:** Gaya aplikasi modern ala **GoPartner / Gojek Driver** tanpa kotak-kotak kaku: header melengkung bermotif **Batik Sogan** (`#2C1A12` & `#B87D52`), area konten **putih bersih** (`#FFFFFF`) dengan pemisah tipis (`#EFE9E2`), navigasi bawah 4 tab (*Orderan*, *Dompet*, *SOP & CS*, *Profil*), dan **tanpa footer tulisan kecil di paling bawah**.

---

## 2. Fitur Utama POV Mitra yang Wajib Ada
1. **Status Online / Siap Terima Order:**
   - Sakelar (*toggle*) besar di header untuk mengubah status **Aktif (Terima Order)** atau **Istirahat (Offline)**.
2. **Antrean Order Masuk & Negosiasi Harga Balik:**
   - Menampilkan detail pesanan: kategori (**Tugas Personal** / **Tugas Keahlian +10%**), layanan, durasi (**Mudah 1–2 jam**, **Sedang 3–5 jam**, **Sulit 6–10 jam**), lokasi/jarak, catatan pelanggan, total tarif pelanggan, dan **estimasi upah bersih mitra (90%)**.
   - 3 aksi mitra: **Terima Order**, **Ajukan Harga Balik** (menunggu persetujuan pembeli), atau **Tolak Order**.
3. **Order Aktif: GPS 2 Arah, Live Chat & Layar Unggah Bukti Pengerjaan:**
   - Peta interaktif penuh (*full-bleed* Leaflet / Maps API) + **Live Chat dalam browser** dengan tombol balasan cepat.
   - **Antarmuka Khusus Setelah Mengerjakan Tugas (Upload Bukti):** Setelah mitra menyelesaikan pekerjaan, tampilkan layar khusus untuk **mengunggah foto bukti pengerjaan tugas** (dengan pratinjau foto), mengisi catatan penyelesaian singkat, dan konfirmasi sebelum dana 90% masuk ke Dompet Gaji (verifikasi 1×24 jam).
4. **Dompet Gaji & Transparansi 90% Hak Mitra:**
   - Saldo Siap Tarik, Dana Verifikasi 1 × 24 Jam (*countdown* real-time), rincian 90% hak bersih vs 10% potongan platform, dan tombol tarik saldo.
5. **Tab Peraturan SOP & Customer Service (SOP & CS):**
   - **Peraturan SOP Mitra:** Atribut wajib, etika pelayanan & privasi kos/lansia, larangan transaksi di luar platform (*bypass*), larangan tugas ilegal/di luar lencana, kewajiban upload bukti hasil kerja, dan aturan sanksi *suspend*.
   - **Customer Service Mitra:** Akses bantuan langsung untuk mitra (lapor kendala lapangan, pelanggan tidak merespons, sengketa/komplain) lengkap dengan form pesan cepat & balasan CS.
6. **Profil Mitra, Verifikasi Terenkripsi, Lencana & OTP/PWA:**
   - Status verifikasi **KTP / SKCK / SIM Terenkripsi**, **Lulus Pelatihan SOP Gratis**, **Lencana Keahlian**, **BPJS BPU**, jenjang karier, verifikasi OTP (demo `123456`), dan pintasan PWA (`manifest.json` & `sw.js`).

---

## 3. Instruksi untuk Agent di Antigravity
> *"Pelajari `SURUHAN_TUGAS_MITRA_ANTIGRAVITY.md` dan `index.html`. Pastikan aplikasi khusus Mitra ini tetap memakai gaya modern tanpa kotak-kotak kaku (curved Batik Sogan header + kanvas putih bersih), tanpa nama PT dan tanpa footer kecil, memiliki **layar khusus upload bukti penyelesaian tugas** setelah pekerjaan selesai, serta tab **SOP & CS** yang berisi peraturan SOP dan layanan Customer Service mitra."*
