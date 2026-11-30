## Dataset Rencana Riset Kecil

## Link Dataset
 
| Dataset | Kegunaan | Link |
| --- | --- | --- |
| Rice Leaf Disease Image Samples | Dataset utama (citra daun padi) | https://data.mendeley.com/datasets/fwcj7stb8r/1 |
| RiceSeg-5932 | *Mask* lesi untuk evaluasi Grad-CAM | https://data.mendeley.com/datasets/92jc6w6mcy/1 |

### 1. Sumber Data

| Keterangan | Isi |
| --- | --- |
| Dataset utama | *Rice Leaf Disease Image Samples* [1], [2] |
| Sumber | [Mendeley Data](https://data.mendeley.com/datasets/fwcj7stb8r/1) (DOI 10.17632/fwcj7stb8r.1) |
| Jumlah | 5.932 citra daun padi, 4 kelas |
| Asal citra | Lahan sawah di Odisha, India |
| Dataset pendukung | *Mask* lesi RiceSeg-5932 [3] dari [Mendeley Data](https://data.mendeley.com/datasets/92jc6w6mcy/1), dipakai untuk evaluasi Grad-CAM |

### 2. Distribusi Kelas

| Kelas | Jumlah Citra | Proporsi |
| --- | --- | --- |
| Hawar daun bakteri (*bacterial blight*) | 1.584 | 26,7% |
| Blas (*blast*) | 1.440 | 24,3% |
| Bercak cokelat (*brown spot*) | 1.600 | 27,0% |
| Tungro | 1.308 | 22,0% |
| **Total** | **5.932** | **100%** |

Jumlah citra antarkelas relatif seimbang, sehingga tidak diperlukan *oversampling*.

### 3. Rencana Pengolahan Data
 
1. Citra yang rusak dibuang, lalu citra yang hampir sama dicari dengan *perceptual hash* (pHash).
2. Data dibagi 70% latih, 15% validasi, dan 15% uji per kelas. Citra yang hampir sama selalu masuk ke bagian yang sama agar tidak terjadi kebocoran data.
3. Citra diubah ke 224 × 224 piksel. Data latih diberi augmentasi berupa *crop*, *flip*, rotasi, dan perubahan kecerahan ringan.

### 4. Rencana Degradasi Citra (hanya untuk data uji)
 
| Jenis | Tingkat 1 → 5 | Kondisi Lapangan |
| --- | --- | --- |
| Gaussian *noise* | σ = 0,08 → 0,38 | Kamera saat cahaya kurang |
| *Defocus blur* | radius = 3 → 10 | Fokus kamera meleset |
| *Motion blur* | radius = 10 → 20 | Tangan atau daun bergerak |
| Kompresi JPEG | kualitas = 25 → 7 | Foto dikirim lewat aplikasi pesan |
| Terlalu terang | +0,1 → +0,5 | Terik matahari |
| Terlalu gelap | γ = 1,5 → 3,5 | Pagi, sore, atau area teduh |

## Daftar Pustaka
 
[1] P. K. Sethy, N. K. Barpanda, A. K. Rath, and S. K. Behera, "Deep feature based rice leaf disease identification using support vector machine," *Comput. Electron. Agric.*, vol. 175, Art. no. 105527, 2020, doi: 10.1016/j.compag.2020.105527.
 
[2] P. K. Sethy, "Rice leaf disease image samples," Mendeley Data, V1, 2020, doi: 10.17632/fwcj7stb8r.1.
 
[3] K. M. S. Zinsou and V. R. Houndji, "RiceSeg-5932: Complete pixel-level segmentation masks for rice leaf disease images samples," Mendeley Data, V1, 2025, doi: 10.17632/92jc6w6mcy.1.
