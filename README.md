# Tugas 3 - Klasifikasi Sentimen Ulasan E-Commerce (SIF301 Natural Language Processing)

**Nama:** Amalul Azhari
**NIM:** 24146078

## Deskripsi
Klasifikasi sentimen (positif/negatif) pada ulasan e-commerce berbahasa Indonesia menggunakan ekstraksi fitur TF-IDF dan tiga model: Naive Bayes (MultinomialNB), Logistic Regression, dan Support Vector Machine (LinearSVC).

## Isi Repository
- `sentimen.ipynb` - notebook lengkap (preprocessing, split 80/20, TF-IDF, training, evaluasi, confusion matrix, validasi silang, analisis kesalahan)
- `dataset_sentimen_kompleks.csv` - dataset (98 ulasan: 49 positif, 49 negatif)
- `Laporan_Tugas3_Analisis_Sentimen.pdf` - laporan

## Hasil Singkat
Data uji (20 sampel):

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Naive Bayes | 0.85 | 0.8182 | 0.90 | 0.8571 |
| Logistic Regression | 0.85 | 0.8182 | 0.90 | 0.8571 |
| SVM (LinearSVC) | 0.85 | 0.8182 | 0.90 | 0.8571 |

Validasi silang (5-fold x 10 ulangan), rata-rata Accuracy / F1-Score: Naive Bayes 0.7399 / 0.7387, Logistic Regression 0.7440 / 0.7336, SVM 0.7533 / 0.7411.

Model terbaik: **SVM (LinearSVC)** berdasarkan validasi silang, dengan selisih yang sangat tipis (tidak signifikan).

## Cara Menjalankan
```
pip install pandas scikit-learn matplotlib seaborn
jupyter notebook sentimen.ipynb
```
Pastikan `dataset_sentimen_kompleks.csv` berada di folder yang sama dengan notebook.
