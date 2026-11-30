## Rencana Evaluation Metric

| Aspek | Metrik | Keterangan |
| --- | --- | --- |
| Klasifikasi citra bersih | Akurasi, presisi, *recall*, **F1 makro**, *confusion matrix* | F1 makro menjadi metrik utama |
| Perbedaan kedua model | Uji McNemar (α = 0,05) [1] | Membandingkan prediksi pada citra yang sama |
| Ketahanan | mCF1 dan RR | Rata-rata F1 pada citra rusak dan rasionya terhadap F1 citra bersih |
| Ketepatan Grad-CAM | Proporsi energi [2] dan IoU | Seberapa banyak sorotan Grad-CAM jatuh di dalam lesi |
| Kestabilan Grad-CAM | Korelasi Pearson dan SSIM | Kemiripan Grad-CAM citra bersih dan citra rusak |

## Rumus
 
```text
F1          = 2 · Presisi · Recall / (Presisi + Recall)
F1 makro    = rata-rata F1 dari 4 kelas
 
mCF1        = rata-rata F1 makro pada 30 kondisi rusak (6 jenis × 5 tingkat)
RR          = mCF1 / F1 citra bersih          (mendekati 1 = makin tahan)
 
Proporsi energi = jumlah nilai Grad-CAM di dalam lesi / jumlah seluruh nilai Grad-CAM
IoU             = |area Grad-CAM ∩ lesi| / |area Grad-CAM ∪ lesi|
```
 
## Daftar Pustaka
 
[1] T. G. Dietterich, "Approximate statistical tests for comparing supervised classification learning algorithms," *Neural Comput.*, vol. 10, no. 7, pp. 1895–1923, 1998.
 
[2] H. Wang *et al.*, "Score-CAM: Score-weighted visual explanations for convolutional neural networks," in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW)*, 2020, pp. 24–25.
