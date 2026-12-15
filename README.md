# Stroke Prediction Using Supervised Learning (UTS)

Repository ini berisi proyek **Ujian Tengah Semester (UTS)** mata kuliah **Machine Learning** untuk memprediksi risiko stroke menggunakan pendekatan *supervised learning* berdasarkan dataset klinis dan demografis pasien.

## Ringkasan Kasus & Dataset
- **Jenis Tugas:** *Supervised learning* — Klasifikasi biner pada target `stroke` (`0` = tidak stroke, `1` = terindikasi stroke).
- **Dataset:** *Stroke Prediction Dataset* (`healthcare-dataset-stroke-data.csv`) dari Kaggle (5.110 baris data dengan fitur seperti `gender`, `age`, `hypertension`, `heart_disease`, `ever_married`, `work_type`, `Residence_type`, `avg_glucose_level`, `bmi`, dan `smoking_status`).
- **Karakteristik Data:** Terdapat nilai kosong (*missing values*) pada `bmi` serta ketimpangan kelas (*class imbalance*) karena proporsi kasus `stroke = 1` jauh lebih kecil daripada `stroke = 0`. Oleh karena itu, evaluasi model memperhatikan *Precision*, *Recall*, *F1-Score*, dan *ROC-AUC* selain *Accuracy*.

## Referensi Paper Rujukan
- [1] A. Tashkova, S. Eftimov, B. Ristov, and S. Kalajdziski, "Comparative Analysis of Stroke Prediction Models Using Machine Learning," *arXiv preprint arXiv:2505.09812*, 2025. [Online]. Available: https://arxiv.org/pdf/2505.09812
- [2] M. Sutcu et al., "Predicting Stroke Risk Using Machine Learning: A Data-Driven Approach," *PubMed Central (PMC12640753)*, 2025. [Online]. Available: https://pmc.ncbi.nlm.nih.gov/articles/PMC12640753/

## Struktur Proyek
```text
aids-virus-infection-prediction-uts/
├── notebook/
│   └── 01_uts_supervised_learning.ipynb   # EDA, preprocessing pipeline, training & evaluasi
├── reports/
│   └── figures/                           # penyimpanan aset/grafik hasil eksperimen (opsional)
├── .gitignore                             # mengabaikan dataset CSV, cache, dan environment lokal
├── requirements.txt                       # daftar dependensi Python
└── README.md                              # dokumentasi proyek