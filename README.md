
# TRPL AI Capstone — Week 1

## Judul Proyek
**Sistem Prediksi Dini Kelulusan Mahasiswa Berbasis Absensi dan Performa Kelas (e-Advisor).**
*(Memfasilitasi intervensi akademik proaktif dengan mengidentifikasi mahasiswa berisiko gagal lulus secara real-time berdasarkan Kehadiran, Tugas, dan Partisipasi).*

---

## Problem Statement
Tingkat kegagalan (*drop-out* atau nilai E) pada mata kuliah kritis seringkali terdeteksi terlambat. **Konteks lokal** adalah lingkungan akademik yang menerapkan **aturan tegas mengenai ambang batas absensi** (misalnya, < 75% Kehadiran otomatis Gagal). **Pengguna target** adalah Dosen Pengampu, Dosen Wali, dan Manajemen Akademik. **Nilai** yang ditawarkan adalah **intervensi proaktif** yang meningkatkan retensi mahasiswa dan kualitas kelulusan.

---

## Scope
- In-scope: Pembangunan model klasifikasi biner (**Lulus/Tidak Lulus**) (Logistic Regression), implementasi **Hard Rule** Absensi (< 75% Kehadiran otomatis Gagal), pengembangan antarmuka chatbot CLI sederhana untuk input dan prediksi.
- Out-of-scope: Integrasi dengan sistem akademik kampus (SIAKAD) yang sebenarnya, prediksi nilai kuantitatif spesifik (hanya klasifikasi), pengembangan antarmuka GUI/aplikasi seluler yang kompleks.

---

## Metrik & Target
- Klasifikasi: **Recall** (Kelas 'Tidak Lulus') > 0.85 (prioritas utama: menangkap risiko kegagalan), **Accuracy** > 0.80.
- Latensi p95 (ms): < 500 ms.
- Biaya per 1k request: ~ $0.01 (biaya sangat rendah karena model ringan dan data kecil).

---

## Data
- Sumber: **Data Dummy (Sintetik)** yang dibuat menggunakan `numpy.random`. Data dibuat untuk mereplikasi korelasi akademik logis. (Lisensi: N/A).
- Catatan PII: **Minimisasi** PII. Model hanya menggunakan data numerik anonim (Kehadiran, Tugas, Partisipasi). Nama mahasiswa adalah input sementara untuk personalisasi *chatbot* dan tidak disimpan atau digunakan oleh model ML.

---

## Arsitektur Ringkas
![diagram](docs/arsitektur.png)

Arsitektur yang digunakan adalah *Pipeline* hibrida yang menggabungkan *Hard Rule* (Aturan Keras) dengan model *Machine Learning* (ML):

1.  **Input & Parsing:** Input teks dari *chatbot* $\mathbf{(Nama, K, T, P)}$ diubah menjadi vektor numerik $\mathbf{(1, 3)}$.
2.  **Hard Rule Check (Non-ML):** Vektor $\mathbf{[K, T, P]}$ diverifikasi terhadap ambang batas kehadiran. **Jika $\mathbf{K < 75\%}$, hasil prediksi otomatis $\mathbf{TIDAK\ LULUS}$**.
3.  **ML Pipeline (Hanya jika K $\mathbf{\ge 75\%}$):** Data yang lolos *Hard Rule* diproses berurutan:
    * **StandardScaler:** Normalisasi fitur.
    * **Logistic Regression ($\mathbf{clf}$):** Prediksi probabilitas $\mathbf{P(	ext{Lulus})}$.
4.  **Output & Feedback:** Hasil akhir (dari *Hard Rule* atau $\mathbf{P(	ext{Lulus})}$ Model) disajikan kepada pengguna, disertai logika peringatan (`🚨`, `⚠️`, `✅`).

---

## Roadmap (Mingguan)
- M1: Definisi masalah final, metrik, *setup* repo (Selesai).
- M2: Pembuatan Data Dummy final, EDA (Exploratory Data Analysis), **Baseline Model** (Model ML yang berfungsi).
- M3: Model Iteration (Hyperparameter Tuning), Implementasi **Hard Rule** Absensi.
- M4: Implementasi fungsi *chatbot* interaktif (`chatbot_absensi_keras_rule`) dan *testing* komprehensif. **Demo Fungsional**.

---

## Etika & Privasi (Risiko & Mitigasi)
- Risiko: **Bias Label** (Model mungkin menggeneralisasi terlalu kuat dari data *dummy*), **Kebocoran PII** (Jika menggunakan data nyata), **Over-reliance** (Dosen terlalu bergantung pada prediksi).
- Mitigasi: **Anonymization** (Nama di luar model), **Evaluasi Subset** (Uji pada *edge case* buatan untuk keadilan), **Human-in-the-Loop** (Output selalu dilabeli sebagai **PREDIKSI** dengan Keyakinan (%) dan bukan keputusan final).
