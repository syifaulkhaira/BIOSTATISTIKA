# Analisis Faktor Risiko Penyakit Jantung

Analisis statistik untuk mengidentifikasi faktor klinis yang berkaitan dengan penyakit jantung koroner, memakai uji bivariat dan regresi logistik multivariabel di Python.

## Pertanyaan penelitian

Faktor klinis apa saja (usia, jenis kelamin, tipe nyeri dada, tekanan darah, kolesterol, detak jantung maksimum, dan lainnya) yang berkaitan dengan adanya penyakit jantung, dan seberapa besar pengaruhnya setelah faktor lain dikontrol?

## Data

- Sumber: [Heart Disease UCI (Cleveland)](https://archive.ics.uci.edu/dataset/45/heart+disease)
- 303 pasien. Enam pasien dengan data hilang dikeluarkan, sehingga 297 pasien dianalisis.
- Variabel hasil `target`: 1 = ada penyakit jantung (137 pasien, 46,1%), 0 = tidak ada (160 pasien, 53,9%). Pada data asli, tingkat keparahan 1 sampai 4 digabung menjadi 1.
- Kandidat prediktor (10 variabel): usia, jenis kelamin (`sex`: 1 = laki-laki), tipe nyeri dada (`cp`: 1 angina tipikal, 2 angina atipikal, 3 nyeri non-angina, 4 tanpa gejala), tekanan darah saat istirahat (`trestbps`), kolesterol (`chol`), fasting blood sugar (`fbs`), detak jantung maksimum (`thalach`), angina akibat olahraga (`exang`), depresi segmen ST (`oldpeak`), dan jumlah pembuluh darah utama berwarna pada fluoroskopi (`ca`, 0 sampai 3).
- Variabel `restecg`, `slope`, dan `thal` tidak dimasukkan ke analisis.

## Metode

1. Tabel karakteristik pasien menurut status penyakit jantung (paket `tableone`).
2. Uji bivariat: chi-square untuk variabel kategorik dan uji-t Welch untuk variabel numerik.
3. Regresi logistik multivariabel dengan seleksi variabel backward berdasarkan AIC.
4. Pengecekan multikolinearitas (VIF) dan evaluasi model dengan AUC.

Alat: Python, pandas, statsmodels, scipy, scikit-learn, tableone (Google Colab).

## Hasil

### Perbandingan antara pasien dengan dan tanpa penyakit jantung

| Variabel | Tanpa penyakit (n = 160) | Penyakit jantung (n = 137) | p |
| --- | --- | --- | --- |
| Usia (tahun), rerata (SD) | 52,6 (9,6) | 56,8 (7,9) | < 0,001 |
| Tekanan darah saat istirahat (mm Hg) | 129,2 (16,4) | 134,6 (18,9) | 0,009 |
| Kolesterol (mg/dL) | 243,5 (53,8) | 251,9 (49,7) | 0,165 |
| Detak jantung maksimum (bpm) | 158,6 (19,0) | 139,1 (22,7) | < 0,001 |
| Oldpeak | 0,6 (0,8) | 1,6 (1,3) | < 0,001 |
| Laki-laki, n (%) | 89 (55,6) | 112 (81,8) | < 0,001 |
| Nyeri dada tipe 4, n (%) | 39 (24,4) | 103 (75,2) | < 0,001 |
| Angina akibat olahraga, n (%) | 23 (14,4) | 74 (54,0) | < 0,001 |
| fasting blood sugar, n (%) | 23 (14,4) | 20 (14,6) | 1,000 |

Pasien dengan penyakit jantung lebih tua, lebih sering laki-laki, memiliki detak jantung maksimum lebih rendah, dan lebih sering mengalami angina akibat olahraga. Kolesterol dan fasting blood sugar tidak berbeda secara signifikan antara kedua kelompok.

### Regresi logistik multivariabel

Seleksi backward AIC (AIC akhir 237,2) mempertahankan 8 dari 10 kandidat prediktor. Usia dan gula darah puasa dikeluarkan.

| Variabel | Odds ratio | 95% CI | p |
| --- | --- | --- | --- |
| Laki-laki (dibanding perempuan) | 6,376 | 2,695 sampai 15,089 | < 0,001 |
| Nyeri dada tipe 2 (dibanding tipe 1) | 2,319 | 0,563 sampai 9,548 | 0,244 |
| Nyeri dada tipe 3 (dibanding tipe 1) | 1,211 | 0,352 sampai 4,163 | 0,762 |
| Nyeri dada tipe 4 (dibanding tipe 1) | 8,070 | 2,375 sampai 27,421 | 0,001 |
| Angina akibat olahraga (ya dibanding tidak) | 2,385 | 1,067 sampai 5,331 | 0,034 |
| Tekanan darah saat istirahat (per 1 mm Hg) | 1,023 | 1,003 sampai 1,043 | 0,027 |
| Kolesterol (per 1 mg/dL) | 1,006 | 0,999 sampai 1,014 | 0,087 |
| Detak jantung maksimum (per 1 bpm) | 0,975 | 0,957 sampai 0,993 | 0,007 |
| Oldpeak (per 1 unit) | 1,761 | 1,212 sampai 2,560 | 0,003 |
| Jumlah pembuluh darah (per 1 pembuluh) | 2,909 | 1,881 sampai 4,498 | < 0,001 |

Multikolinearitas: seluruh nilai VIF di bawah 5 (tertinggi 4,22 pada nyeri dada tipe 4).

## Temuan utama

- Jumlah pembuluh darah utama berwarna, jenis kelamin laki-laki, nyeri dada tipe 4, oldpeak, angina akibat olahraga, dan tekanan darah istirahat berkaitan signifikan dengan peningkatan odds penyakit jantung. Detak jantung maksimum yang lebih tinggi berkaitan dengan odds yang lebih rendah.
- Setiap tambahan satu pembuluh darah utama berwarna berkaitan dengan odds penyakit jantung sekitar 2,9 kali lebih besar (OR 2,909; 95% CI 1,881 sampai 4,498), dengan variabel lain dikontrol.
- Laki-laki memiliki odds sekitar 6,4 kali lebih besar dibanding perempuan (OR 6,376; 95% CI 2,695 sampai 15,089), dengan variabel lain dikontrol.
- Nyeri dada tipe 2 dan tipe 3 tidak berbeda signifikan dari tipe 1. Kolesterol tidak signifikan (p = 0,087) walau dipertahankan oleh seleksi AIC.
- Model akhir menghasilkan AUC 0,918. Angka ini dihitung pada seluruh data yang dipakai membangun model, sehingga cenderung terlalu optimis.

## Keterbatasan

- AUC dihitung pada data yang sama dengan data pembangun model (tanpa data uji atau validasi silang), jadi kinerja pada data baru kemungkinan lebih rendah.
- Seleksi variabel otomatis (stepwise) bisa menghasilkan model yang kurang stabil dan perlu ditimbang dengan pertimbangan klinis.
- Interval kepercayaan untuk jenis kelamin dan nyeri dada tipe 4 sangat lebar, jadi besar pengaruh pastinya kurang presisi.
- Nyeri dada tipe 4 (tanpa gejala) memiliki odds lebih tinggi dibanding angina tipikal. Hasil ini tampak berlawanan dengan intuisi klinis dan perlu ditafsirkan dengan hati-hati.
- Data berasal dari satu pusat (Cleveland) dengan ukuran sampel kecil, jadi hasilnya belum tentu berlaku untuk populasi lain.
- Data bersifat potong lintang: hubungan yang ditemukan adalah asosiasi, bukan sebab-akibat.

## Isi folder

```
02-Penyakit-Jantung/
├── Analisis.ipynb    # kode dan hasil lengkap
└── README.md
```

Buka notebook di Google Colab, lalu jalankan semua sel dari atas ke bawah.
