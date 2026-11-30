## Proposal Penelitian

**Judul:** Analisis Perbandingan ConvNeXt dan Data-efficient Image Transformer (DeiT) untuk Klasifikasi Penyakit Daun Padi dengan Interpretasi Grad-CAM dan Uji Ketahanan terhadap Degradasi Citra

### 1. Latar Belakang

Padi adalah komoditas pangan utama Indonesia. Pada 2025, luas panen padi nasional sekitar 11,32 juta hektare dengan produksi 60,21 juta ton gabah kering giling [1]. Produksi ini terancam oleh penyakit dan hama, yang secara global diperkirakan menurunkan hasil padi rata-rata 30% [2]. Di lapangan, penyakit daun umumnya masih dikenali secara visual oleh petani atau penyuluh. Cara ini lambat dan rawan salah karena gejala beberapa penyakit mirip, misalnya blas dan bercak cokelat pada fase awal.
 
Klasifikasi otomatis berbasis citra daun sudah banyak diteliti. Sethy et al. [3] mencapai F1-score 0,9838 pada 5.932 citra empat penyakit daun padi menggunakan CNN. Saat ini tersedia dua arsitektur modern dengan skala komputasi yang setara, yaitu ConvNeXt (CNN) [4] dan DeiT (*transformer*) [5]. Namun, hasil perbandingan CNN dan *transformer* pada penyakit daun padi belum konsisten [6], [7].
 
Selain itu, ada dua hal yang jarang diuji. Pertama, model hanya dievaluasi pada citra bersih, padahal foto dari ponsel di sawah sering terkena *blur*, *noise*, kompresi, dan pencahayaan buruk yang dapat menurunkan akurasi secara tajam [8]. Kedua, Grad-CAM [9] biasanya hanya ditampilkan sebagai gambar, tanpa diukur apakah area yang disorot benar-benar lesi penyakit [10]. Karena itu, penelitian ini membandingkan ConvNeXt-Tiny dan DeiT-Small dari tiga sisi: akurasi, ketahanan terhadap degradasi citra, dan ketepatan Grad-CAM.

### 2. Rumusan Masalah

1. Bagaimana perbandingan kinerja ConvNeXt-Tiny dan DeiT-Small dalam mengklasifikasikan empat penyakit daun padi pada citra bersih?
2. Bagaimana ketahanan kedua model terhadap degradasi citra (*noise*, *blur*, kompresi JPEG, dan pencahayaan) pada lima tingkat keparahan?
3. Seberapa tepat dan stabil area yang disorot Grad-CAM kedua model terhadap lesi penyakit?


### 3. Tujuan Penelitian

1. Membandingkan akurasi, presisi, *recall*, dan F1-score makro kedua model pada citra uji bersih.
2. Mengukur penurunan kinerja kedua model pada citra yang terdegradasi.
3. Mengukur kesesuaian Grad-CAM dengan *mask* lesi serta kestabilannya saat citra rusak.

## 4. Batasan Masalah

1. Dataset yang digunakan adalah *Rice Leaf Disease Image Samples* (5.932 citra, 4 kelas penyakit, tanpa kelas daun sehat).
2. Model yang dibandingkan adalah ConvNeXt-Tiny dan DeiT-Small dengan bobot *pretrained* ImageNet-1K dan masukan 224 × 224 piksel.
3. Degradasi citra bersifat sintetis dan hanya diterapkan pada data uji.
4. Metode interpretasi yang digunakan hanya Grad-CAM. Penelitian tidak mencakup pembuatan aplikasi.


### 5. Penelitian Terdahulu

| Peneliti | Data | Hasil | Kekurangan |
| --- | --- | --- | --- |
| Lu et al. [11] | 500 citra, 10 penyakit padi | CNN, akurasi 95,48% | Data kecil; tanpa uji ketahanan |
| Sethy et al. [3] | 5.932 citra, 4 penyakit | ResNet50 + SVM, F1 0,9838 | Hanya CNN; tanpa Grad-CAM |
| Wang et al. [12] | 4.523 citra, 7 kelas | ECA-ConvNeXt, akurasi 94,82% | Tanpa pembanding *transformer* |
| Mehnaz dan Islam [7] | 5 penyakit padi | ResNet50 91,50% vs MaxViT 75,00% | Tanpa uji ketahanan dan XAI |
| Al-Falluji dan Albahar [6] | 3 kelas dan 5 kelas | ViT dan ConvNeXt hibrida 100% | Hanya citra bersih; XAI visual |
| Rahaman et al. [10] | 9 kelas dan 12 kelas | Swin + ConvNeXt, akurasi 99,55% | Grad-CAM tanpa ukuran kuantitatif |
| de Andrade et al. [13] | Daun mangga, 19 korupsi × 5 tingkat | Uji ketahanan beberapa CNN | Bukan padi; tanpa *transformer* |

### 6. Metode Penelitian

<img width="713" height="493" alt="alur-penelitian" src="https://github.com/user-attachments/assets/801ff665-84ac-4691-93e0-fcf6aa99c322" />

**Gambar 1.** Alur penelitian
 
1. **Persiapan data.** Citra hampir duplikat dikelompokkan, lalu data dibagi 70% latih, 15% validasi, dan 15% uji.
2. **Pelatihan.** ConvNeXt-Tiny dan DeiT-Small di-*fine-tune* dengan pengaturan yang sama: AdamW, *learning rate* 1e-4, *batch* 32, dan *early stopping* berdasarkan F1 makro validasi.
3. **Uji citra bersih.** Kedua model diuji pada data uji asli.
4. **Uji ketahanan.** Data uji dirusak dengan 6 jenis degradasi × 5 tingkat (30 kondisi).
5. **Evaluasi Grad-CAM.** Peta Grad-CAM dibandingkan dengan *mask* lesi dan dengan peta citra rusak.

Rincian dataset, *research gap*, *mind map*, dan metrik evaluasi ada di file 02 sampai 05.


### Daftar Pustaka

[1] Badan Pusat Statistik, "Luas panen padi pada tahun 2025 mencapai sekitar 11,32 juta hektare dengan produksi padi sebanyak 60,21 juta ton gabah kering giling (GKG)," *Berita Resmi Statistik*, 2 Feb. 2026. [Online]. Available: https://www.bps.go.id/id/pressrelease/2026/02/02/2545/
 
[2] S. Savary, L. Willocquet, S. J. Pethybridge, P. Esker, N. McRoberts, and A. Nelson, "The global burden of pathogens and pests on major food crops," *Nat. Ecol. Evol.*, vol. 3, no. 3, pp. 430–439, 2019, doi: 10.1038/s41559-018-0793-y.
 
[3] P. K. Sethy, N. K. Barpanda, A. K. Rath, and S. K. Behera, "Deep feature based rice leaf disease identification using support vector machine," *Comput. Electron. Agric.*, vol. 175, Art. no. 105527, 2020, doi: 10.1016/j.compag.2020.105527.
 
[4] Z. Liu, H. Mao, C.-Y. Wu, C. Feichtenhofer, T. Darrell, and S. Xie, "A ConvNet for the 2020s," in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR)*, 2022, pp. 11976–11986.
 
[5] H. Touvron, M. Cord, M. Douze, F. Massa, A. Sablayrolles, and H. Jégou, "Training data-efficient image transformers & distillation through attention," in *Proc. 38th Int. Conf. Mach. Learn. (ICML)*, PMLR vol. 139, 2021, pp. 10347–10357.
 
[6] R. A. Al-Falluji and M. A. Albahar, "Enhancing green AI through explainable deep learning-based multi-model for automated rice leaf disease classification," *Discover Comput.*, vol. 28, no. 1, 2025, doi: 10.1007/s10791-025-09799-5.
 
[7] S. Mehnaz and M. T. Islam, "Rice leaf disease detection: A comparative study between CNN, transformer and non-neural network architectures," 2025, *arXiv:2501.06740*.
 
[8] D. Hendrycks and T. Dietterich, "Benchmarking neural network robustness to common corruptions and perturbations," in *Proc. Int. Conf. Learn. Represent. (ICLR)*, 2019.
 
[9] R. R. Selvaraju, M. Cogswell, A. Das, R. Vedantam, D. Parikh, and D. Batra, "Grad-CAM: Visual explanations from deep networks via gradient-based localization," in *Proc. IEEE Int. Conf. Comput. Vis. (ICCV)*, 2017, pp. 618–626.
 
[10] M. N. Rahaman *et al.*, "Global-local feature-based rice leaf disease classification using two-stream deep neural network feature fusion," *Computers*, vol. 15, no. 8, Art. no. 528, 2026, doi: 10.3390/computers15080528.
 
[11] Y. Lu, S. Yi, N. Zeng, Y. Liu, and Y. Zhang, "Identification of rice diseases using deep convolutional neural networks," *Neurocomputing*, vol. 267, pp. 378–384, 2017.
 
[12] X. Wang, Y. Wang, J. Zhao, and J. Niu, "ECA-ConvNeXt: A rice leaf disease identification model based on ConvNeXt," in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW)*, 2023.
 
[13] G. V. de Andrade, S. R. dos Santos, I. P. C. A. da Silva, E. A. M. Pereira, and E. de A. Barboza, "From code to field: Evaluating the robustness of convolutional neural networks for disease diagnosis in mango leaves," 2025, *arXiv:2512.13641*.



