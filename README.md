# Laporan Praktikum UTS Pemrograman Web: Eksperimen Keamanan Web (XSS)

**Nama:** Anggriani Hermawan  
**Kelas:** I241B 
**Topik:** Keamanan Web - Cross-Site Scripting (XSS)

---

## Deskripsi Proyek
Proyek ini adalah simulasi praktikum untuk memahami kerentanan **Cross-Site Scripting (XSS)** pada aplikasi web berbasis PHP. Eksperimen dilakukan dengan membuat fitur pencarian sederhana dan mendemonstrasikan bagaimana skrip berbahaya dapat dieksekusi oleh browser jika input tidak disanitasi.

##  Langkah Eksperimen

### 1. Skenario Kode Rentan (Vulnerable)
Pada tahap ini, aplikasi menerima input pencarian dan langsung menampilkannya ke layar tanpa filter.
- **File:** `search.php`
- **Payload Serangan:** `<script>alert('Celah XSS Ditemukan!');</script>`

**Hasil Serangan:**
Browser mengeksekusi skrip dan memunculkan *pop-up alert*. Ini adalah bukti visual bahwa celah keamanan berhasil dieksploitasi.

<img width="1920" height="1080" alt="Cuplikan layar 2026-04-28 115242" src="https://github.com/user-attachments/assets/9bb23b32-84fe-46fb-ade9-cc7334576a3c" />


### 2. Skenario Kode Aman (Mitigasi)
Untuk menutup celah tersebut, saya menerapkan fungsi `htmlspecialchars()` pada PHP. Fungsi ini mengubah karakter khusus HTML menjadi teks biasa agar tidak terbaca sebagai kode program.

**Cuplikan Perbaikan:**
```php
$keyword_bersih = htmlspecialchars($_GET['keyword'], ENT_QUOTES, 'UTF-8');
```
<img width="1920" height="1080" alt="Cuplikan layar 2026-04-28 115454" src="https://github.com/user-attachments/assets/1cb72882-21a5-4e19-909b-0527ec33532d" />
Hasil Mitigasi:
Setelah perbaikan, payload yang sama hanya muncul sebagai teks biasa di layar. Pop-up tidak lagi muncul, menandakan sistem sudah aman.

### Kesimupulan
Dari eksperimen ini, saya belajar bahwa sanitasi input adalah langkah wajib dalam pengembangan web. Mengabaikan filter sederhana seperti ```htmlspecialchars()``` dapat membahayakan keamanan sistem dan data pengguna.
