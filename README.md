# Autoencoder Dokumen

Proyek ini mengimplementasikan Convolutional Autoencoder untuk kompresi dan rekonstruksi dokumen digital.

## Kategori Dokumen
- **Ijazah** - Dokumen ijazah pendidikan
- **KK** - Kartu Keluarga
- **Surat Kelahiran** - Akta / surat kelahiran
- **SKHUN** - Surat Keterangan Hasil Ujian Nasional
- **Sertifikat** - Sertifikat penghargaan / keahlian

## Struktur Folder

```
Autoencoder_Dokumen/
├── dataset/          # Dataset gambar dokumen per kategori
├── csv/              # Metadata dataset dalam format CSV
├── model/            # Model autoencoder yang sudah dilatih (.pth)
├── output/
│   ├── compressed/   # Hasil gambar terkompresi
│   ├── reconstructed/# Hasil rekonstruksi gambar
│   └── comparison/   # Perbandingan sebelum dan sesudah
├── graph/            # Grafik metrik evaluasi
└── Autoencoder_Dokumen.ipynb  # Notebook utama
```

## Instalasi

```bash
pip install -r requirements.txt
```

## Cara Penggunaan

Jalankan notebook `Autoencoder_Dokumen.ipynb` secara berurutan untuk:
1. Load dan preprocessing dataset
2. Membangun arsitektur autoencoder
3. Training model
4. Evaluasi (PSNR, SSIM, MSE, Compression Ratio)
5. Visualisasi hasil

## Metrik Evaluasi
- **Loss** - Training & validation loss
- **PSNR** - Peak Signal-to-Noise Ratio
- **SSIM** - Structural Similarity Index
- **MSE** - Mean Squared Error
- **Compression Ratio** - Rasio kompresi ukuran file
