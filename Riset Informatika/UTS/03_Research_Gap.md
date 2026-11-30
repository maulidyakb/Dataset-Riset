## Research Gap
 
| Kode | Celah Penelitian | Kontribusi Penelitian Ini |
| --- | --- | --- |
| G1 | Perbandingan CNN dan *transformer* pada padi hasilnya berlawanan dan ukuran modelnya tidak setara [1], [2] | Membandingkan ConvNeXt-Tiny dan DeiT-Small yang ukurannya setara dengan pengaturan pelatihan yang sama |
| G2 | Model hanya diuji pada citra bersih; uji ketahanan baru ada pada daun mangga [3] | Menguji ketahanan pada 6 jenis degradasi × 5 tingkat |
| G3 | Grad-CAM hanya ditampilkan sebagai gambar [4] | Mengukur ketepatan Grad-CAM terhadap *mask* lesi RiceSeg-5932 [5] |
| G4 | Belum diketahui apakah Grad-CAM tetap stabil saat citra rusak | Membandingkan Grad-CAM citra bersih dan citra rusak |

**Kebaruan penelitian:** evaluasi tiga sisi sekaligus, yaitu akurasi, ketahanan, dan ketepatan penjelasan model, yang diterapkan secara setara pada CNN dan *transformer*.

## Daftar Pustaka
 
[1] R. A. Al-Falluji and M. A. Albahar, "Enhancing green AI through explainable deep learning-based multi-model for automated rice leaf disease classification," *Discover Comput.*, vol. 28, no. 1, 2025, doi: 10.1007/s10791-025-09799-5.
 
[2] S. Mehnaz and M. T. Islam, "Rice leaf disease detection: A comparative study between CNN, transformer and non-neural network architectures," 2025, *arXiv:2501.06740*.
 
[3] G. V. de Andrade, S. R. dos Santos, I. P. C. A. da Silva, E. A. M. Pereira, and E. de A. Barboza, "From code to field: Evaluating the robustness of convolutional neural networks for disease diagnosis in mango leaves," 2025, *arXiv:2512.13641*.
 
[4] M. N. Rahaman *et al.*, "Global-local feature-based rice leaf disease classification using two-stream deep neural network feature fusion," *Computers*, vol. 15, no. 8, Art. no. 528, 2026, doi: 10.3390/computers15080528.
 
[5] K. M. S. Zinsou and V. R. Houndji, "RiceSeg-5932: Complete pixel-level segmentation masks for rice leaf disease images samples," Mendeley Data, V1, 2025, doi: 10.17632/92jc6w6mcy.1.
