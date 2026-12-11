# Kode dan Hasil

- `Colab_ConvNeXt_DeiT_Daun_Padi.ipynb` : notebook Google Colab. Unggah zip dataset Sethy dan RiceSeg-5932 ke Google Drive folder `Riset Informatika`, aktifkan GPU T4, lalu jalankan semua sel.
- `hasil/` : keluaran eksperimen akhir (seed 42, maksimal 30 epoch), terdiri atas `klasifikasi/`, `ketahanan/`, dan `gradcam/`. `ringkasan_ketahanan.csv` dan `ringkasan_lokalisasi.csv` adalah sumber tabel ketahanan dan Grad-CAM pada paper.

## Ringkasan hasil

| Model | F1 bersih (%) | mCF1 (%) | RR | Energi Grad-CAM di lesi (%) | Kestabilan Grad-CAM (Pearson) |
| --- | --- | --- | --- | --- | --- |
| ConvNeXt-Tiny | 99,67 | 91,84 | 0,921 | 14,98 | 0,709 |
| DeiT-Small | 99,45 | 93,71 | 0,942 | 4,14 | 0,482 |
