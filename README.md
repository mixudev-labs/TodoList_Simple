<div align="center">

# Daftar Barang — Simple To-Do List

Aplikasi daftar tugas & catatan barang ultra-ringan berbasis **single-file HTML**, tanpa dependency eksternal, cepat dibuka di desktop maupun mobile.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-1f3a5f?style=for-the-badge)](ToDoList.html)

</div>

---

## Ringkasan

**Daftar Barang** dirancang dengan pendekatan minimalis yang fokus pada kecepatan input dan kenyamanan penggunaan sehari-hari. Seluruh antarmuka, gaya visual, dan logika penyimpanan berjalan dalam satu berkas `ToDoList.html` (~4.8 KB) sehingga dapat langsung dibuka lewat browser tanpa build step, server, atau koneksi internet.

---

## Fitur Utama

| Fitur | Keterangan |
| :--- | :--- |
| **Single-File App** | HTML, CSS, dan JavaScript tergabung dalam `ToDoList.html`. |
| **Penyimpanan Lokal** | Data tersimpan otomatis di `localStorage` (`todo-barang-v3`). |
| **Pengurutan Otomatis** | Item yang belum selesai tetap berada di atas, item selesai turun ke bawah. |
| **Penghitung Progres** | Menampilkan rasio progres secara real-time (`X / Y selesai`). |
| **Pembersihan Cepat** | Hapus satu per satu atau bersihkan seluruh item selesai sekaligus. |
| **Mobile-Ready & Safe Area** | Responsif dengan dukungan `env(safe-area-inset-*)` dan `enterkeyhint="done"`. |
| **Zero Dependencies** | Tanpa framework atau aset eksternal — instan dimuat. |

---

## Cara Menjalankan

### 1. Buka Langsung di Browser
Clone repositori ini lalu buka `ToDoList.html` langsung di browser:

```bash
git clone https://github.com/mixudev-labs/TodoList_Simple.git
cd TodoList_Simple
```

Klik dua kali `ToDoList.html` atau jalankan lewat terminal:

```bash
# Windows
start ToDoList.html

# macOS
open ToDoList.html

# Linux
xdg-open ToDoList.html
```

### 2. Jalankan via Local Server (Opsional)
```bash
npx serve .
```

---

## Struktur Proyek

```text
TodoList_Simple/
├── ToDoList.html   # Aplikasi utama (markup, styling, dan state management)
└── README.md       # Dokumentasi proyek
```

---

## Kustomisasi Singkat

Seluruh konfigurasi visual dan state dapat diubah langsung di `ToDoList.html`:

- **Tema Warna**: Ubah CSS variables pada `:root` (`--bg`, `--card`, `--ink`, `--mute`, `--line`, `--accent`, `--ok`, `--del`).
- **Item Bawaan (`DEFAULTS`)**: Isi array `DEFAULTS` di dalam tag `<script>` untuk menambahkan daftar awal permanen.
- **Storage Key**: Ubah konstanta `KEY` (`"todo-barang-v3"`) bila ingin memisahkan penyimpanan untuk instance berbeda.

---

<div align="center">

Dibuat untuk kesederhanaan dan kecepatan penggunaan sehari-hari · **[mixudev-labs](https://github.com/mixudev-labs)**

</div>
