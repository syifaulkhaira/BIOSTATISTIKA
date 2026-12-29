# Faktor Risiko Stroke pada Data Tidak Seimbang

Analisis faktor risiko stroke dan model prediksi dengan regresi logistik, dengan fokus pada penanganan data yang sangat tidak seimbang dan data hilang, di Python.

## Pertanyaan penelitian

1. Faktor apa saja (usia, hipertensi, penyakit jantung, kadar glukosa, BMI, kebiasaan merokok) yang berkaitan dengan kejadian stroke?
2. Seberapa baik model dapat mengenali pasien stroke ketika kasusnya sangat jarang, dan apa konsekuensi memilih ambang klasifikasi yang berbeda?

## Data

- Sumber: [Stroke Prediction Dataset (Kaggle)](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)
- 5.109 pasien dianalisis, setelah satu pasien dengan jenis kelamin "Other" dikeluarkan.
- Hanya 4,9% pasien yang mengalami stroke.
- Data hilang pada variabel BMI (201 pasien).
- Variabel: usia, jenis kelamin, hipertensi, penyakit jantung, status menikah, jenis pekerjaan, tempat tinggal, kadar glukosa rata-rata, BMI, dan status merokok.

## Tantangan utama

Hanya sekitar 1 dari 20 pasien yang mengalami stroke. Model yang selalu menebak "tidak stroke" akan benar sekitar 95% dan tetap tidak berguna. Karena itu akurasi bukan ukuran utama di proyek ini.

## Metode

1. Eksplorasi data dan pengecekan distribusi kelas.
2. Pembagian data 75% latih dan 25% uji dengan stratifikasi menurut status stroke (random_state = 42).
3. Praproses di dalam pipeline: imputasi BMI dengan `IterativeImputer` (padanan `mice` di R) dan standardisasi untuk variabel numerik, serta one-hot encoding untuk variabel kategorik. Karena dilakukan di dalam pipeline, imputasi dan standardisasi hanya belajar dari data latih.
4. Regresi logistik dengan `class_weight="balanced"` supaya kelas minoritas tidak diabaikan.
5. Evaluasi dengan ROC-AUC, PR-AUC, sensitivitas, dan spesifisitas pada beberapa ambang klasifikasi (0,3 sampai 0,7).
6. Regresi logistik statsmodels pada data dengan BMI lengkap untuk menghitung odds ratio dan interval kepercayaan sebagai bahan interpretasi klinis.

Alat: Python, pandas, scikit-learn, statsmodels (Google Colab).

## Hasil

### Kinerja model pada data uji

ROC-AUC 0,845 dan PR-AUC 0,259. Sebagai pembanding, PR-AUC model yang menebak acak setara proporsi kasus stroke, yaitu sekitar 0,049.

| Ambang | Sensitivitas | Spesifisitas | Akurasi |
| --- | --- | --- | --- |
| 0,3 | 0,871 | 0,585 | 0,599 |
| 0,4 | 0,839 | 0,660 | 0,669 |
| 0,5 | 0,790 | 0,731 | 0,734 |
| 0,6 | 0,758 | 0,803 | 0,800 |
| 0,7 | 0,710 | 0,853 | 0,846 |

Menaikkan ambang membuat akurasi tampak membaik, tetapi sensitivitas turun, artinya lebih banyak pasien stroke yang terlewat.

### Odds ratio (regresi logistik, data dengan BMI lengkap)

| Variabel | Odds ratio | 95% CI | p |
| --- | --- | --- | --- |
| Usia (per 1 tahun) | 1,072 | 1,060 sampai 1,084 | < 0,001 |
| Glukosa rata-rata (per 1 mg/dL) | 1,005 | 1,002 sampai 1,007 | < 0,001 |
| BMI (per 1 kg/m²) | 1,004 | 0,981 sampai 1,027 | 0,754 |
| Hipertensi (ya dibanding tidak) | 1,677 | 1,191 sampai 2,360 | 0,003 |
| Penyakit jantung (ya dibanding tidak) | 1,443 | 0,966 sampai 2,157 | 0,074 |
| Pernah menikah (ya dibanding tidak) | 0,893 | 0,556 sampai 1,436 | 0,641 |
| Mantan perokok (dibanding status "Unknown") | 1,297 | 0,802 sampai 2,096 | 0,289 |
| Tidak pernah merokok (dibanding status "Unknown") | 1,222 | 0,778 sampai 1,919 | 0,385 |
| Perokok aktif (dibanding status "Unknown") | 1,788 | 1,068 sampai 2,995 | 0,027 |

## Temuan utama

- Usia, kadar glukosa, dan hipertensi berkaitan signifikan dengan stroke. Setiap pertambahan usia 1 tahun berkaitan dengan peningkatan odds stroke sebesar 7,2% (OR 1,072; 95% CI 1,060 sampai 1,084), atau sekitar 2 kali lipat untuk setiap 10 tahun, dengan variabel lain dikontrol.
- Hipertensi berkaitan dengan odds stroke sekitar 1,7 kali lebih besar (OR 1,677; 95% CI 1,191 sampai 2,360), dengan variabel lain dikontrol.
- BMI dan status menikah tidak signifikan. Penyakit jantung hampir signifikan (p = 0,074) dan interval kepercayaannya mencakup 1.
- Model membedakan pasien dengan baik (ROC-AUC 0,845), tetapi karena kasus stroke jarang, PR-AUC hanya 0,259.
- Pada ambang 0,5, model mengenali sekitar 79% pasien stroke (sensitivitas) dan 73% pasien tanpa stroke (spesifisitas). Karena kasusnya jarang, sekitar 13% dari pasien yang ditandai berisiko benar-benar mengalami stroke, sedangkan sisanya alarm palsu.

## Keterbatasan

- Kategori pembanding untuk status merokok adalah "Unknown", bukan "tidak pernah merokok". Jadi odds ratio perokok aktif (1,788) membandingkan perokok dengan pasien yang status merokoknya tidak diketahui, bukan dengan bukan perokok.
- `class_weight="balanced"` membuat probabilitas yang dihasilkan model tidak dapat dibaca langsung sebagai risiko stroke. Probabilitas itu hanya dipakai untuk menentukan ambang.
- Hanya satu kali pembagian data latih dan uji. Dengan jumlah kasus stroke yang sedikit di data uji, estimasi sensitivitas kurang stabil. Validasi silang berstrata akan memberi gambaran yang lebih andal.
- Odds ratio dihitung dari pasien dengan BMI lengkap, sehingga 201 pasien dengan BMI hilang tidak ikut.
- Data bersifat potong lintang: hubungan yang ditemukan adalah asosiasi, bukan sebab-akibat.
- Asal-usul pengumpulan datanya tidak dijelaskan rinci di Kaggle, jadi hasilnya cocok sebagai latihan metodologi, bukan sebagai dasar keputusan klinis.

## Isi folder

```
03-Stroke/
├── Analisis.ipynb    # kode dan hasil lengkap
└── README.md
```

Buka notebook di Google Colab, unggah file CSV dari Kaggle ketika diminta, lalu jalankan semua sel dari atas ke bawah.
