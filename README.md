# PCD Segmentasi

Project ini berisi implementasi dasar segmentasi citra menggunakan Python + OpenCV pada gambar `dataset/fruits.jpg`.

## Isi Project

- `Modul_04_Segmentasi.ipynb`: notebook utama untuk proses segmentasi.
- `dataset/fruits.jpg`: gambar input.
- `requirements.txt`: daftar dependency.

## Fitur yang Diimplementasikan

Di notebook, alur yang digunakan meliputi:

1. Load image dan konversi ke grayscale.
2. Smoothing dengan Gaussian Blur.
3. Thresholding (termasuk Otsu).
4. Edge detection dengan Canny.
5. Contour detection.
6. Estimasi jumlah objek berdasarkan contour.
7. Segmentasi warna menggunakan K-Means (`K=3`).

## Prasyarat

- Python 3.10+ (disarankan)
- pip

## Instalasi

```bash
# (opsional) buat virtual environment
python -m venv venv
source venv/bin/activate

# install dependency
pip install -r requirements.txt
```

## Cara Menjalankan

```bash
jupyter notebook Modul_04_Segmentasi.ipynb
```

Lalu jalankan sel secara berurutan.

## Output

Notebook akan menampilkan beberapa visualisasi, seperti:

- Citra grayscale dan hasil smoothing
- Hasil threshold/edge
- Hasil contour pada gambar
- Hasil segmentasi K-Means
- Jumlah objek terdeteksi (berdasarkan contour)

## Catatan

- Pastikan path gambar tetap: `dataset/fruits.jpg`.
- Jika gambar tidak ditemukan, notebook akan melempar error assertion.
