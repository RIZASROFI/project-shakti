# Shakti Fanny Pratama Seya - Personal Portfolio Website

Website profil pribadi untuk mahasiswa Pendidikan Jasmani menggunakan Django framework.

## Deskripsi

Website statis yang menampilkan profil, pendidikan, keahlian, pengalaman, dan informasi kontak Shakti Fanny Pratama Seya sebagai mahasiswa Pendidikan Jasmani.

## Fitur

- Desain modern dan responsif menggunakan Bootstrap 5
- Navbar sticky dengan smooth scrolling
- Animasi hover dan scroll
- Layout yang clean dan profesional
- Tema sporty sesuai dengan karakter mahasiswa pendidikan jasmani

## Struktur Halaman

1. **Home** - Hero section dengan foto dan tagline
2. **About Me** - Tentang diri dan passion dalam olahraga
3. **Pendidikan** - Riwayat pendidikan
4. **Keahlian** - Keahlian di bidang olahraga, kepelatihan, dan kerja tim
5. **Pengalaman** - Pengalaman dalam bidang olahraga dan kepelatihan
6. **Kontak** - Informasi kontak

## Teknologi yang Digunakan

- Django (framework backend)
- HTML5
- CSS3
- JavaScript (ES6+)
- Bootstrap 5
- Font Awesome (untuk ikon)

## Cara Menjalankan

1. Pastikan Python dan Django sudah terinstall
2. Clone atau download project ini
3. Masuk ke direktori project
4. Jalankan migrasi (meskipun tidak menggunakan database):
   ```
   python manage.py migrate
   ```
5. Jalankan server development:
   ```
   python manage.py runserver
   ```
6. Buka browser dan akses `http://127.0.0.1:8000/`

## Struktur File

```
personal_profile/
├── personal_profile/          # Konfigurasi Django project
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── portfolio/                 # Django app
│   ├── views.py
│   ├── urls.py
│   └── apps.py
├── templates/                 # Template HTML
│   ├── base.html
│   └── index.html
├── static/                    # File statis
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/                # Tempat untuk gambar
├── manage.py
└── README.md
```

## Penambahan Gambar

Untuk melengkapi website, tambahkan gambar berikut ke folder `static/images/`:

1. `profile.jpg` - Foto profil (ukuran 200x200px atau persegi)
2. `about.jpg` - Gambar untuk section About Me
3. Gambar lainnya sesuai kebutuhan

## Kustomisasi

- Edit konten di `templates/index.html`
- Sesuaikan styling di `static/css/style.css`
- Tambahkan interaktivitas di `static/js/script.js`
- Update informasi pribadi sesuai kebutuhan

## Catatan

Website ini dibuat sebagai website statis menggunakan Django template engine tanpa menggunakan database atau sistem autentikasi, sesuai permintaan.

## Lisensi

Website ini dibuat untuk keperluan personal dan edukasi.
