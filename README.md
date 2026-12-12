# Prediksi Kualitas Udara Beijing Menggunakan Random Forest

## Deskripsi Proyek

Proyek ini merupakan tugas besar mata kuliah Data Mining yang bertujuan melakukan analisis dan prediksi kualitas udara berdasarkan data konsentrasi PM2.5 di Beijing, Tiongkok.

Dataset yang digunakan adalah **Beijing PM2.5 Dataset** dari UCI Machine Learning Repository. Pemodelan utama menggunakan algoritma **Random Forest** untuk mempelajari pola data dan menghasilkan prediksi berdasarkan variabel yang tersedia.

Proyek ini mencakup tahapan pengumpulan data, eksplorasi data, prapemrosesan, pembangunan model, serta evaluasi hasil prediksi.

## Dataset

Dataset yang digunakan:

- **Nama:** Beijing PM2.5 Dataset
- **Sumber:** UCI Machine Learning Repository
- **Periode data:** 1 Januari 2010 – 31 Desember 2014
- **Format:** CSV
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **DOI:** https://doi.org/10.24432/C5JS49

Dataset juga tersedia melalui repositori ini dengan nama:

`PRSA_data_2010.1.1-2014.12.31.csv`

## Struktur Repositori

```text
TugasBesar_DataMining/
│
├── PRSA_data_2010.1.1-2014.12.31.csv
├── Prediksi_Kualitas_Udara_Random_Forest.ipynb
└── README.md
```

## Teknologi dan Pustaka

Proyek ini menggunakan Python dan Jupyter Notebook untuk pengolahan data serta pembangunan model.

Pustaka Python yang digunakan dapat mencakup:

- Pandas – pengolahan dan manipulasi data.
- NumPy – komputasi numerik.
- Matplotlib – visualisasi data.
- Seaborn – visualisasi dan eksplorasi data.
- Scikit-learn – pembangunan dan evaluasi model Machine Learning.

Versi Python dan pustaka yang digunakan mengikuti lingkungan Jupyter Notebook saat proses pengerjaan. Versi aktual dapat dilihat melalui pemeriksaan lingkungan Python.

## Cara Menjalankan Proyek

1. Clone repositori:

   ```bash
   git clone https://github.com/nasywafunnisa/TugasBesar_DataMining.git
   ```

2. Masuk ke folder proyek:

   ```bash
   cd TugasBesar_DataMining
   ```

3. Pastikan Python dan Jupyter Notebook sudah terpasang.

4. Instal pustaka yang diperlukan apabila belum tersedia:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

5. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Buka file `Prediksi_Kualitas_Udara_Random_Forest.ipynb`.

7. Jalankan setiap sel notebook secara berurutan.

Pastikan file dataset CSV berada dalam folder yang sama dengan notebook agar dapat dibaca menggunakan path file yang sesuai.

## Metode

Algoritma utama yang digunakan dalam proyek ini adalah **Random Forest**.

Tahapan umum pengerjaan meliputi:

1. Pengumpulan dan pemuatan dataset.
2. Eksplorasi dan pemahaman karakteristik data.
3. Prapemrosesan data.
4. Pembangunan model menggunakan Random Forest.
5. Evaluasi performa model berdasarkan metrik yang digunakan dalam notebook.

Model pembanding dan metode evaluasi mengikuti implementasi yang terdapat pada notebook proyek.

## Anggota Kelompok dan Pembagian Tugas

| Nama | Kode Peran | Tugas Utama |
|---|---|---|
| Melia Febriani | P1 + P5 | Rumusan masalah, kriteria keberhasilan, ringkasan eksekutif, grafik keputusan, rekomendasi, dan penggabungan laporan. |
| Nasywa Althafunnisa | P2 | Pengumpulan dan eksplorasi data, investigasi anomali, serta pipeline prapemrosesan. |
| Fauziah Az Zahra | P3 | Pelatihan algoritma, validasi silang, penyetelan model, dan log perbaikan. |
| Hafna Ilmy Ghassani Kamil | P4 | Pengujian akhir, interval kepercayaan, analisis kesalahan, keterbatasan, dan etika. |

## Referensi

Chen, S. (2015). *Beijing PM2.5* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5JS49

## Catatan

Repositori ini digunakan sebagai dokumentasi kode dan dataset untuk tugas besar mata kuliah Data Mining. Notebook merupakan berkas utama yang memuat proses analisis dan pemodelan proyek.
