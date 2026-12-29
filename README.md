# Biostatistika

Kumpulan studi kasus biostatistika dengan Python (Google Colab): dari eksplorasi data, uji hipotesis, hingga regresi logistik, dengan penekanan pada interpretasi hasil dalam bahasa klinis.

Disusun oleh **Syifa Ul Khaira**, lulusan Statistika Universitas Syiah Kuala, Banda Aceh.

## Daftar proyek

| No | Proyek | Metode | Data | Status |
| --- | --- | --- | --- | --- |
| 01 | [Prediksi diabetes](01-diabetes/) | Regresi logistik, odds ratio, kurva ROC | [Pima Indians Diabetes](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) | Selesai |
| 02 | [Faktor risiko penyakit jantung](02-penyakit-jantung/) | Uji bivariat, regresi logistik multivariabel, seleksi variabel (AIC), VIF | [Heart Disease UCI](https://archive.ics.uci.edu/dataset/45/heart+disease) | Dalam pengerjaan |
| 03 | [Faktor risiko stroke](03-stroke/) | Data tidak seimbang, imputasi, class weight, PR-AUC | [Stroke Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) | Dalam pengerjaan |

## Ringkasan temuan

### 01. Prediksi diabetes

- Glukosa, BMI, jumlah kehamilan, dan riwayat keluarga berkaitan secara signifikan dengan diabetes. Tekanan darah dan usia tidak signifikan setelah variabel lain dikontrol.
- Riwayat keluarga memiliki odds ratio terbesar per kenaikan satu unit skor (OR 2,366; 95% CI 1,324 sampai 4,228).
- Model memiliki kemampuan membedakan yang baik (AUC 0,82), tetapi sensitivitasnya 52% pada ambang 0,5 (spesifisitas 84%), sehingga sekitar separuh kasus diabetes tidak terdeteksi.
- Laporan lengkap: [01-diabetes/laporan.pdf](01-diabetes/laporan.pdf)

## Struktur repository

```
biostatistika/
├── README.md
├── 01-Diabetes/
│   ├── Analisis.ipynb
│   └── Laporan.pdf
├── 02-Penyakit-Jantung/
│   ├── Analisis.ipynb
│   └── README.md
└── 03-stroke/
    ├── Analisis.ipynb
    └── README.md
```

## Cara menjalankan

1. Buka notebook proyek yang diinginkan di GitHub, lalu klik tombol **Open in Colab** (atau unduh file `.ipynb` dan unggah ke [Google Colab](https://colab.research.google.com)).
2. Jalankan semua sel dari atas ke bawah (**Runtime → Run all**).
3. Proyek 01 dan 02 membaca data langsung dari internet. Proyek 03 meminta unggahan file CSV dari Kaggle (petunjuknya ada di README proyek).

Notebook proyek 01 bisa langsung dibuka di Colab:
[![Buka di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/syifaulkhaira/BIOSTATISTIKA/blob/main/01-Diabetes/Analisis.ipynb)

## Alat yang dipakai

Python, pandas, NumPy, statsmodels, scikit-learn, SciPy, seaborn, matplotlib, tableone.

## Catatan

Seluruh analisis bersifat latihan metodologi pada data publik. Hasilnya menggambarkan asosiasi pada data tersebut dan tidak dimaksudkan sebagai dasar keputusan klinis.

## Kontak

- GitHub: [syifaulkhaira](https://github.com/syifaulkhaira)
- [syifaulkhaira31@gmail.com]
