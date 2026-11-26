# Multilevel_Thresholding

**Multilevel Thresholding Segmentation of Satellite Color Images Using Remora Optimization Algorithm (ROA)**

Implementasi **Remora Optimization Algorithm (ROA) 18 Dimensi** (`3 kanal RGB × 6 ambang`) untuk segmentasi citra satelit berwarna menggunakan fungsi objektif **Otsu RGB** (*between-class variance*) dan **Kapur RGB** (*Shannon entropy*), dievaluasi pada 20 citra satelit (**10 DeepGlobe Road Extraction** & **10 Google Maps**).

## Fitur Utama
- **Optimasi Simultan 18 Dimensi (`ROAv2.ipynb`):** Mengoptimasi 6 ambang per kanal warna (`R, G, B`) secara serentak dalam satu vektor posisi dengan mekanisme perbaikan & pengurutan per blok kanal (`_perbaiki_dan_sortir`).
- **Dua Fungsi Objektif RGB:** `otsu_fitness_rgb` dan `kapur_fitness_rgb` berbasis vektor probabilitas histogram 256-bin per kanal.
- **Mekanisme ROA Lengkap:** Eksplorasi global (*Sailfish Optimizer / SFO*), eksploitasi lokal (*Whale Optimization Algorithm / WOA*), *Experience Attack* dengan faktor penyusutan adaptif `C = 1 - (t / max_iter)`, dan seleksi *greedy* (*Host Switching*).
- **Reproducible & Portabel:** Menggunakan `SEED = 42`, pembersihan urutan `import`, dukungan mode Google Colab maupun lokal, serta ekspor otomatis metrik **PSNR**, **SSIM**, **FSIM**, dan waktu komputasi ke `results.csv`.

## Ringkasan Hasil Evaluasi (20 Citra Satelit, 512 × 512 px)

| Dataset | Fungsi Objektif | Mean PSNR (dB) | Mean SSIM | Mean FSIM | Mean Time (s) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| DeepGlobe (10 Citra) | Kapur RGB | **28.046** | 0.809 | 0.677 | 2.412 |
| DeepGlobe (10 Citra) | Otsu RGB | 27.127 | **0.841** | **0.787** | **2.376** |
| Google Maps (10 Citra) | Kapur RGB | 27.453 | 0.837 | 0.729 | **2.306** |
| Google Maps (10 Citra) | Otsu RGB | **27.811** | **0.871** | **0.799** | 2.443 |
| **Overall Mean (20 Citra)** | **Kapur RGB** | **27.749** | 0.823 | 0.703 | **2.359** |
| **Overall Mean (20 Citra)** | **Otsu RGB** | 27.469 | **0.856** | **0.793** | 2.410 |

## Struktur Repositori
```text
Multilevel_Thresholding/
├── ROAv2.ipynb              # Notebook utama (sudah diperbaiki & terstruktur)
├── figures/                 # Visualisasi 300 DPI untuk paper JSI UI 2024
├── requirements.txt         # Dependensi Python
├── .gitignore               # Abaikan dataset besar & file sementara
└── README.md                # Dokumentasi proyek
```

## Cara Menjalankan
1. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
2. Buka dan jalankan `ROAv2.ipynb` di **Google Colab** atau **Jupyter Notebook** lokal.

## Penulis
- **I Kadek Bisma Yoga** (`2308561006`) — Program Studi Informatika, FMIPA, Universitas Udayana
- **I Komang Galih Agustan** (`2308561060`) — Program Studi Informatika, FMIPA, Universitas Udayana
