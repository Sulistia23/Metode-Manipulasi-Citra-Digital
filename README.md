# 📸 Metode Manipulasi Citra: Operasi Smoothing/Blurring

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Selamat datang di proyek demonstrasi teknik dasar manipulasi citra! 🎉 Proyek ini menggunakan Python dan OpenCV untuk menunjukkan operasi smoothing atau blurring pada gambar. Dengan notebook Jupyter `OperasiAreaSmoothingBlurring.ipynb`, Anda dapat melihat langsung implementasi tiga jenis filter blurring: Gaussian Blur, Median Blur, dan Mean Blur (Box Filter).

## ✨ Apa itu Manipulasi Citra?

Manipulasi citra adalah seni dan ilmu mengubah gambar digital untuk keperluan tertentu. Operasi smoothing/blurring membantu:
- 🔇 Mengurangi noise (gangguan) pada gambar
- 🧹 Menghaluskan detail yang tidak diinginkan
- 📊 Mempersiapkan gambar untuk analisis lebih lanjut

Berguna untuk aplikasi seperti pengolahan gambar medis, visi komputer, atau editing foto profesional!

## 🚀 Fitur Utama

- **🌟 Gaussian Blur**: Filter cerdas yang memberikan bobot berbeda berdasarkan jarak piksel – hasilnya lebih natural!
- **📐 Median Blur**: Ahli mengatasi noise salt-and-pepper, mengganti piksel dengan nilai median tetangga.
- **📊 Mean Blur (Box Filter)**: Sederhana dan cepat, menggunakan rata-rata piksel sekitar untuk penghalusan.

## 📋 Persyaratan Sistem

- 🐍 Python 3.8 atau lebih baru
- 📦 Library: OpenCV, NumPy, Matplotlib

## 🛠️ Instalasi

1. **Pastikan Python sudah terinstal** di sistem Anda. Jika belum, download dari [python.org](https://www.python.org/).
2. **Instal dependensi** dengan perintah berikut:

   ```bash
   pip install opencv-python numpy matplotlib
   ```

3. **Clone atau download** repository ini ke komputer Anda.

## 🎯 Cara Menggunakan

1. **Buka Notebook**: Jalankan `OperasiAreaSmoothingBlurring.ipynb` dengan Jupyter Notebook atau JupyterLab.
2. **Siapkan Gambar**: Pastikan file gambar tersedia di path yang benar (contoh: `foto1/foto.jpeg`).
3. **Jalankan Sel demi Sel**: Lihat transformasi gambar dari asli ke berbagai jenis blur!

### 💡 Contoh Kode Singkat

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Muat gambar
image = cv2.imread('foto1/foto.jpeg')
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Tampilkan asli
plt.imshow(image)
plt.title('Gambar Asli')
plt.show()

# Gaussian Blur
blurred = cv2.GaussianBlur(image, (5, 5), 0)
plt.imshow(blurred)
plt.title('Gaussian Blur')
plt.show()
```

## 📁 Struktur Proyek

```
MetodeManipulasiCitra/
├── 📓 OperasiAreaSmoothingBlurring.ipynb  # Notebook utama
├── 🖼️ foto1/foto.jpeg                     # Gambar contoh
└── 📖 README.md                           # Dokumentasi ini
```

## 📜 Lisensi

Proyek ini untuk tujuan edukasi dan bebas digunakan. Ingat untuk patuhi lisensi library terkait (OpenCV, NumPy, Matplotlib).

## 🤝 Kontribusi

Ingin berkontribusi? Bagus! Silakan buat pull request atau laporkan issue. Ide-ide baru selalu diterima! 💡

## 📞 Kontak

Ada pertanyaan atau saran? Hubungi pemilik proyek. Mari diskusikan dunia citra bersama! 🌍
