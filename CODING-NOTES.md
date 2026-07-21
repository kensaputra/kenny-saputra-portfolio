# 🚀 Coding Notes - Panduan & Referensi Cepat

> **Action Prompt:** `/Action: Explain the selected code or concept in simple terms`

---

## 📌 Cara Menggunakan Action Prompt

```
/Action: Explain the selected code or concept in simple terms (see below for action prompt)
```

**Fungsi:** Menjelaskan kode atau konsep yang dipilih secara sederhana. Cocok digunakan saat:
- Ingin memahami baris kode yang tidak dimengerti
- Butuh penjelasan tentang cara kerja suatu fungsi
- Ingin tahu konsep di balik suatu teknik coding

**Cara pakai:** Sorot kode / tulis judul konsep, lalu sertakan prompt di atas.

---

## 📂 HTML (Struktur Halaman)

| Elemen | Fungsi | Contoh |
|--------|--------|--------|
| `<div>` | Container / pembungkus elemen | `<div class="card">...</div>` |
| `<section>` | Bagian halaman (biasanya 1 tema) | `<section id="about">` |
| `<h1> - <h6>` | Judul (level 1 = terbesar) | `<h1>Kenny Saputra</h1>` |
| `<p>` | Paragraf teks | `<p>Halo, saya IT Support</p>` |
| `<a>` | Link (bisa ke halaman lain) | `<a href="#home">Beranda</a>` |
| `<img>` | Gambar | `<img src="profile.jpg">` |
| `<ul> / <li>` | List tidak berurutan | `<ul><li>Item 1</li></ul>` |
| `<form>` | Form input data | `<form action="/submit">` |
| `<button>` | Tombol klik | `<button>Kirim</button>` |
| `<span>` | Teks inline (tanpa baris baru) | `<span class="label">Nama</span>` |
| `<nav>` | Navigasi menu | `<nav><a href="#home">Home</a></nav>` |
| `<footer>` | Bagian bawah halaman | `<footer>© 2026</footer>` |

---

## 🎨 CSS (Styling & Tampilan)

### CSS Selectors

| Selector | Target | Contoh |
|----------|--------|--------|
| `.class` | Elemen dengan class tertentu | `.hero-card { }` |
| `#id` | Elemen dengan ID unik | `#navbar { }` |
| `element` | Semua elemen tag tsb | `h1 { }` |
| `.parent .child` | Anak di dalam induk | `.hero-card .stat { }` |
| `:hover` | Saat mouse di atas elemen | `.btn:hover { }` |

### CSS Properties Umum

| Property | Fungsi | Nilai Contoh |
|----------|--------|-------------|
| `color` | Warna teks | `#ffffff`, `red` |
| `background` | Warna/gambar latar | `#0a0e27`, `linear-gradient(...)` |
| `font-size` | Ukuran teks | `1.4rem`, `16px` |
| `padding` | Ruang di dalam elemen (atas kanan bawah kiri) | `1rem 2rem` |
| `margin` | Ruang di luar elemen | `0 auto` (tengah) |
| `width / max-width` | Lebar / lebar maksimal | `100%, 900px` |
| `height` | Tinggi | `500px`, `auto` |
| `display` | Cara elemen ditampilkan | `flex`, `grid`, `none` |
| `border` | Garis tepi | `1px solid #ccc` |
| `border-radius` | Membuat sudut melengkung | `12px`, `50%` (lingkaran) |
| `box-shadow` | Bayangan | `0 4px 10px rgba(0,0,0,0.3)` |
| `transition` | Animasi halus | `all 0.3s ease` |
| `transform` | Memutar / memindah / memperbesar | `rotate(10deg)`, `scale(1.1)` |
| `opacity` | Transparansi (0-1) | `0.5` (50% transparan) |
| `z-index` | Urutan tumpukan (mana di depan) | `1000` |
| `overflow` | Apa yang terjadi jika konten kelebihan | `hidden`, `scroll` |
| `position` | Posisi elemen | `fixed`, `relative`, `absolute` |
| `flexbox` | Tata letak fleksibel | `display: flex; justify-content: center` |
| `grid` | Tata letak grid | `display: grid; grid-template-columns: 1fr 1fr` |

### CSS Units

| Unit | Keterangan | Contoh Penggunaan |
|------|-----------|------------------|
| `px` | Pixel (ukuran tetap) | `font-size: 16px` |
| `rem` | Relatif terhadap root font-size (biasanya 16px) | `1rem = 16px` |
| `em` | Relatif terhadap font-size elemen induk | `1.5em` |
| `%` | Persen dari elemen induk | `width: 100%` |
| `vw` | Persen dari lebar viewport | `5vw = 5% lebar layar` |
| `vh` | Persen dari tinggi viewport | `100vh = setinggi layar` |
| `clamp()` | Ukuran responsif (min, ideal, max) | `clamp(1rem, 5vw, 3rem)` |

### CSS Variables (Custom Properties)

```css
:root {
  --warna-utama: #00d4ff;
  --ukuran-judul: 2rem;
}

h1 {
  color: var(--warna-utama);
  font-size: var(--ukuran-judul);
}
```

### CSS Animations

```css
/* Keyframe */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Pakai */
.my-element {
  animation: fadeIn 1s ease-out;
}
```

---

## 💡 JavaScript (Interaktivitas)

### Dasar JavaScript

| Syntax | Fungsi | Contoh |
|--------|--------|--------|
| `const` | Variabel tetap (tidak bisa diubah) | `const nama = "Kenny"` |
| `let` | Variabel bisa diubah | `let usia = 25` |
| `function` | Membuat fungsi / perintah | `function halo() { ... }` |
| `if / else` | Kondisi | `if (x > 5) { } else { }` |
| `for` | Perulangan | `for (let i=0; i<5; i++)` |
| `forEach` | Loop untuk array | `items.forEach(item => ...)` |
| `addEventListener` | Mendengarkan event (klik, dll) | `btn.addEventListener('click', ...)` |
| `querySelector` | Cari elemen CSS | `document.querySelector('.hero')` |
| `querySelectorAll` | Cari semua elemen | `document.querySelectorAll('.card')` |
| `classList` | Tambah/hapus class CSS | `el.classList.add('active')` |
| `style` | Ubah CSS langsung | `el.style.color = 'red'` |
| `setTimeout` | Jalankan setelah delay | `setTimeout(() => {...}, 1000)` |
| `setInterval` | Jalankan berulang | `setInterval(() => {...}, 2000)` |
| `innerHTML` | Ubah isi HTML | `el.innerHTML = '<h1>Baru</h1>'` |
| `textContent` | Ubah teks saja | `el.textContent = 'Halo'` |
| `arrow function` | Fungsi singkat | `() => { }` |
| `template literal` | String dengan variabel | `Halo ${nama}` |
| `try / catch` | Tangani error | `try { ... } catch(e) { }` |
| `async / await` | Kode async (tunggu) | `await fetch(url)` |
| `Promise` | Janji (proses async) | `new Promise((resolve) => ...)` |

### DOM Manipulation (Memodifikasi Halaman)

```javascript
// Ambil elemen
const judul = document.querySelector('h1');
const semuaKartu = document.querySelectorAll('.card');

// Ubah konten
judul.textContent = 'Judul Baru';
judul.innerHTML = '<span>Judul</span>';

// Ubah style
judul.style.color = 'blue';
judul.style.fontSize = '2rem';

// Tambah class
judul.classList.add('active');
judul.classList.remove('active');
judul.classList.toggle('active');

// Buat elemen baru
const div = document.createElement('div');
div.textContent = 'Halo';
document.body.appendChild(div);

// Hapus elemen
div.remove();

// Event listener
button.addEventListener('click', (e) => {
  console.log('Diklik!');
  console.log(e.target); // elemen yang diklik
});
```

### ES6+ Modern JavaScript

```javascript
// Destructuring
const { nama, usia } = user;

// Spread operator
const baru = [...lama, itemBaru];

// Optional chaining (aman dari error)
user?.alamat?.jalan;

// Nullish coalescing
const nama = input ?? 'Default';
```

### Fetch API (Ambil data dari internet)

```javascript
async function ambilData() {
  try {
    const response = await fetch('https://api.contoh.com/data');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

---

## 🌐 Responsive Design (Biar bagus di HP & Desktop)

### Media Queries

```css
/* HP (max 768px) */
@media (max-width: 768px) {
  .container { flex-direction: column; }
}

/* Tablet (768px - 1024px) */
@media (min-width: 768px) and (max-width: 1024px) {
  .grid { grid-template-columns: 1fr 1fr; }
}

/* Desktop (min 1024px) */
@media (min-width: 1024px) {
  .grid { grid-template-columns: 1fr 1fr 1fr; }
}
```

### Flexible Layout Tips

```css
/* Biar elemen otomatis menyesuaikan */
.container { width: 100%; max-width: 1200px; margin: 0 auto; }
.flex-wrap { display: flex; flex-wrap: wrap; }
.grid-auto { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); }
```

---

## ⚡ Cheat Sheet Cepat

### Membuat Tombol Keren
```css
.btn {
  padding: 0.8rem 2rem;
  border-radius: 50px;
  background: linear-gradient(135deg, blue, purple);
  color: white;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}
.btn:hover { transform: translateY(-2px); box-shadow: 0 5px 20px rgba(0,0,255,0.4); }
```

### Membuat Card (Kartu)
```css
.card {
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 20px;
  padding: 2rem;
  transition: all 0.3s ease;
}
.card:hover { box-shadow: 0 10px 40px rgba(0,212,255,0.2); }
```

### Glassmorphism (Efek Kaca)
```css
.glass {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}
```

### Gradient Teks
```css
.gradient-text {
  background: linear-gradient(135deg, cyan, blue);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

### Animasi Fade In
```css
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate { animation: fadeInUp 0.8s ease-out; }
```

### 3D Tilt Card (Kartu Miring)
```javascript
card.addEventListener('mousemove', (e) => {
  const rect = card.getBoundingClientRect();
  const x = (e.clientX - rect.left) / rect.width - 0.5;
  const y = (e.clientY - rect.top) / rect.height - 0.5;
  card.style.transform = `perspective(1000px) rotateY(${x * 10}deg) rotateX(${y * -10}deg)`;
});
card.addEventListener('mouseleave', () => {
  card.style.transform = 'perspective(1000px) rotateX(0) rotateY(0)';
});
```

---

## 🔍 Troubleshooting Umum

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| CSS tidak terpakai | Selector salah / typo | Cek nama class di HTML & CSS |
| JavaScript error | Variabel belum didefinisikan | Cek console (F12) untuk error |
| Layout berantakan | Overflow / lebar tidak pas | Tambah `box-sizing: border-box` |
| Gambar tidak muncul | Path salah | Cek nama file & folder |
| Animasi tidak jalan | Nama keyframe beda | Cek ejaan `@keyframes` |
| Halaman kosong | File tidak ditemukan | Cek path di tag `<link>` atau `<script>` |
| Tombol tidak berfungsi | Belum ada event listener | Tambah `.addEventListener('click', ...)` |

---

## 📖 Istilah Penting

| Istilah | Arti Sederhana |
|---------|----------------|
| **HTML** | Kerangka / struktur halaman |
| **CSS** | Pakaian / styling halaman |
| **JavaScript** | Otak / logika halaman |
| **DOM** | Representasi HTML sebagai objek |
| **API** | Cara program berbicara satu sama lain |
| **JSON** | Format data (mirip object JS) |
| **Responsive** | Tampilan menyesuaikan ukuran layar |
| **Framework** | Kode siap pakai (bootstrap, react) |
| **Library** | Kumpulan fungsi siap pakai |
| **Bug** | Error / masalah dalam kode |
| **Debug** | Mencari dan memperbaiki bug |
| **Deploy** | Mempublikasikan website online |
| **Repo** | Repository / tempat menyimpan kode |
| **Commit** | Menyimpan perubahan kode (git) |
| **Branch** | Cabang kode (untuk fitur terpisah) |
| **Pull Request** | Menggabungkan kode dari branch lain |

---

> **Tip:** Kapan saja butuh penjelasan, gunakan: `/Action: Explain the selected code or concept in simple terms`
