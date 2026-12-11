# Dataset
 
Rice Leaf Disease Image Samples, 5.932 citra daun padi dengan 4 kelas penyakit, ditambah *mask* lesi RiceSeg-5932 untuk evaluasi Grad-CAM.
 
- Sumber: Mendeley Data, "Rice Leaf Disease Image Samples" oleh P. K. Sethy — https://data.mendeley.com/datasets/fwcj7stb8r/1
- Sumber asli: P. K. Sethy, N. K. Barpanda, A. K. Rath, and S. K. Behera, "Deep feature based rice leaf disease identification using support vector machine," *Comput. Electron. Agric.*, vol. 175, 2020, doi: 10.1016/j.compag.2020.105527
- *Mask* lesi: Mendeley Data, "RiceSeg-5932" oleh K. M. S. Zinsou dan V. R. Houndji — https://data.mendeley.com/datasets/92jc6w6mcy/1
- Format: citra berwarna, sebagian besar berukuran 300 × 300 piksel, dikelompokkan dalam folder per kelas. Data dibagi 70:15:15 per kelompok citra hampir duplikat (pHash), sehingga salinan satu citra tidak masuk ke data latih dan data uji sekaligus.
- File zip dataset (±171 MB) tidak diunggah karena terlalu besar. Pembagian data tersimpan di `split_manifest.csv`.
 
| Kelas | Latih | Validasi | Uji | Total |
| --- | --- | --- | --- | --- |
| Hawar daun bakteri | 1.109 | 238 | 237 | 1.584 |
| Blas | 1.007 | 217 | 216 | 1.440 |
| Bercak cokelat | 1.120 | 240 | 240 | 1.600 |
| Tungro | 916 | 196 | 196 | 1.308 |
| **Total** | **4.152** | **891** | **889** | **5.932** |
