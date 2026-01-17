# fin_d Store

Proyek website toko online sederhana untuk menampilkan produk laptop gaming Razer.

## Deskripsi

Website ini adalah proyek statis yang menampilkan toko online untuk produk laptop gaming Razer. Website ini memiliki beberapa halaman utama: Beranda, Produk, dan Kontak.

## Fitur

-   **Beranda**: Menampilkan pengenalan toko dan produk unggulan
-   **Produk**: Daftar produk laptop dengan gambar, deskripsi, dan harga
-   **Kontak**: Formulir kontak dan informasi kontak dengan tautan sosial

## Teknologi yang Digunakan

-   HTML5
-   CSS3
-   Font Awesome (untuk ikon)

## Cara Menjalankan

1. Unduh atau klon repositori ini
2. Buka file `index.html` di browser web Anda
3. Navigasi antar halaman menggunakan menu navigasi

## Catatan Penting

**Fitur yang Belum Berfungsi:**

-   Tombol "Add to Cart" pada halaman produk belum memiliki fungsi (hanya tampilan)
-   Formulir kontak pada halaman kontak belum dapat mengirim pesan (hanya tampilan)
-   Input pada formulir belum terhubung ke backend atau database

Website ini adalah proyek frontend statis tanpa backend. Untuk implementasi penuh, diperlukan integrasi dengan server-side scripting (seperti PHP, Node.js) dan database.

## Perbaikan dan Panduan Implementasi (ubah file HTML/CSS yang ada — jangan tambahkan file baru)

Catatan: dokumentasi berikut menjelaskan perubahan yang disarankan. Terapkan perubahan ini ke file HTML/CSS yang sudah ada (mis. index.html, product.html, global.css). Jangan menambahkan file baru kecuali memang diperlukan.

1. Navbar: buat navbar fixed di atas halaman

-   HTML (letakkan di header/nav yang sudah ada):

```html
<header class="site-header">
	<nav class="navbar">
		<a class="logo" href="index.html">fin_d Store</a>
		<ul class="nav-links">
			<li><a href="index.html">Home</a></li>
			<li><a href="product.html">Products</a></li>
			<li><a href="contact.html">Contact</a></li>
		</ul>
	</nav>
</header>
```

-   CSS (tambahkan ke global.css):

```css
/* navbar fixed */
.site-wrapper {
	min-height: 100vh;
	display: flex;
	flex-direction: column;
}
.navbar {
	position: fixed;
	top: 0;
	left: 0;
	width: 100%;
	height: 64px; /* sesuaikan tinggi navbar Anda */
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 0 1rem;
	background: #fff;
	z-index: 1000;
	box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
}
/* beri ruang pada konten agar tidak tertutup navbar */
main,
.page-content {
	padding-top: 64px;
}
```

2. Footer: letakkan footer di bawah halaman (tidak fixed) dan tambahkan navigasi footer

-   HTML (footer):

```html
<footer class="site-footer">
	<nav class="footer-nav" aria-label="Footer navigation">
		<a href="index.html">Home</a>
		<a href="product.html">Products</a>
		<a href="contact.html">Contact</a>
		<a href="#">Privacy</a>
	</nav>
	<p>&copy; 2026 fin_d Store</p>
</footer>
```

-   CSS (footer tidak fixed — gunakan layout flex pada wrapper agar footer berada di bawah):

```css
/* footer di bawah, bukan fixed */
.site-footer {
	background: #111;
	color: #fff;
	padding: 1rem;
	text-align: center;
}
.footer-nav {
	display: flex;
	gap: 1rem;
	flex-wrap: wrap;
	justify-content: center;
	margin-bottom: 0.5rem;
}
```

3. Tambahan singkat tentang gambar dari link (tidak diunduh)

-   Jika menggunakan gambar eksternal: tambahkan atribut onerror untuk fallback placeholder seperti:

```html
<img
	src="https://external/site.jpg"
	alt="produk"
	onerror="this.src='images/placeholder.png'"
/>
```

## Gambar dari Link (tidak diunduh)

-   Jika gambar direferensikan menggunakan URL eksternal (mis. <https://example.com/image.jpg>), gambar tersebut TIDAK disertakan dalam repositori saat meng-clone atau mengunduh project. Browser akan memuat gambar langsung dari server sumber.
-   Risiko: gambar eksternal bisa hilang, dipindah, diblokir oleh CORS, atau tidak tersedia saat offline — sehingga tampilan situs menjadi rusak.
-   Rekomendasi:
    -   Unduh gambar yang diperlukan dan simpan di folder proyek (mis. `images/`) lalu gunakan path relatif di HTML.
    -   Pastikan Anda memiliki hak/izin penggunaan gambar (lisensi).
    -   Sediakan fallback/placeholder untuk kasus gambar gagal dimuat.

Contoh penggantian URL eksternal dengan gambar lokal dan fallback:

```html
<!-- gunakan gambar lokal -->
<img src="images/razer-laptop.jpg" alt="Razer Laptop" />

<!-- dengan fallback jika gambar gagal dimuat -->
<img
	src="images/razer-laptop.jpg"
	alt="Razer Laptop"
	onerror="this.src='images/placeholder.png'"
/>
```

## Struktur File

```
fin_d-store/
├── index.html          # Halaman beranda
├── product.html        # Halaman daftar produk
├── contact.html        # Halaman kontak
├── global.css          # Gaya CSS global (tambahkan snippet di atas)
└── README.md           # File ini
```

## Lisensi

Proyek ini dibuat untuk tujuan pembelajaran dan demonstrasi.
