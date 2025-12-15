#  Customer Segmentation Using RFM & K-Means Clustering

##  Deskripsi Singkat Proyek
Proyek ini bertujuan untuk melakukan **segmentasi pelanggan** pada data transaksi ritel menggunakan pendekatan **Data Science end-to-end**.  
Metodologi yang digunakan meliputi:

- Exploratory Data Analysis (EDA)
- Feature Engineering menggunakan **RFM (Recency, Frequency, Monetary)**
- Normalisasi data
- Clustering menggunakan algoritma **K-Means**
- Evaluasi kualitas cluster menggunakan **Silhouette Score**

Hasil segmentasi pelanggan digunakan sebagai dasar untuk **pengambilan keputusan bisnis berbasis data**, seperti strategi retensi pelanggan, peningkatan nilai transaksi, dan reaktivasi pelanggan yang berisiko churn.

Seluruh proses analisis dan pemodelan diimplementasikan menggunakan **Python** dalam bentuk **Jupyter Notebook** dan dijalankan pada platform **Google Colab**.

---

##  Dataset
Dataset yang digunakan berasal dari Kaggle:

 https://www.kaggle.com/datasets/vijayuv/onlineretail

Dataset tidak disertakan langsung di repository ini karena keterbatasan ukuran dan lisensi.  
Silakan unduh dataset secara mandiri melalui tautan di atas sebelum menjalankan notebook.

---

##  Petunjuk Setup Environment

### 1. Persiapan Awal
- Pastikan memiliki akun **Google**
- Gunakan **Google Colab** untuk menjalankan notebook (direkomendasikan)

### 2. Library yang Digunakan
Proyek ini menggunakan library Python berikut:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

## Cara Menjalankan Aplikasi (Notebook)

### 1. Buka file notebook .ipynb melalui Google Colab

### 2. Upload dataset OnlineRetail.csv

### 3. Jalankan notebook secara berurutan dari atas ke bawah

### 4. Notebook akan melakukan proses:

- Data cleaning & preprocessing

- Perhitungan fitur RFM

- Normalisasi data

- Clustering pelanggan

- Evaluasi hasil clustering

- Visualisasi dan analisis cluster

Tidak diperlukan konfigurasi tambahan atau file environment khusus.

---

## Model Machine Learning

Proyek ini menggunakan algoritma K-Means Clustering sebagai metode segmentasi pelanggan.

Karena K-Means merupakan metode unsupervised learning, model tidak disimpan dalam bentuk file terpisah (.pkl).
Proses pelatihan dan prediksi cluster dilakukan langsung di dalam notebook.

Tidak diperlukan proses load model eksternal.

---

## Hasil Clustering

Berdasarkan evaluasi dan pertimbangan bisnis, dipilih 4 cluster pelanggan, yaitu:

- Cluster 0 – Active Low-Spenders

Pelanggan yang masih aktif bertransaksi namun memiliki nilai pembelian relatif kecil.
Berpotensi ditingkatkan melalui promo atau bundling produk.

- Cluster 1 – Inactive / Low-Value Customers

Pelanggan dengan tingkat aktivitas dan nilai transaksi rendah.
Memiliki risiko churn yang tinggi dan cocok untuk strategi reaktivasi.

- Cluster 2 – High-Value Customers (VIP)

Pelanggan terbaik dengan frekuensi dan nilai transaksi sangat tinggi serta recency rendah.
Merupakan kontributor pendapatan terbesar dan prioritas utama bisnis.

- Cluster 3 – Loyal Mid-Value Customers / Potential High-Value

Pelanggan loyal dengan nilai transaksi menengah dan potensi besar untuk naik ke segmen VIP.

---

## Deployment

Proyek ini tidak di-deploy sebagai aplikasi web.
Seluruh proses analisis dan pemodelan dilakukan dalam bentuk Jupyter Notebook yang dijalankan menggunakan Google Colab.

Notebook dapat dijalankan langsung tanpa proses deployment tambahan.

---

Jika dijalankan secara lokal, install dependensi dengan perintah:
```bash
pip install -r requirements.txt
