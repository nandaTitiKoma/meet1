
# TRPL AI Capstone — Week 1

## Judul Proyek
Prediksi keberhasilan UMKM Indonesia berbasis profil bisnis dan lingkungan menggunakan AI untuk mendukung pengambilan keputusan strategi bisnis UMKM.

## Problem Statement
UMKM di Indonesia sering menghadapi tantangan dalam menilai potensi kesuksesan usaha mereka di tengah persaingan dan keterbatasan sumber daya. Dengan menganalisis data profil UMKM (jenis, lokasi, modal, sektor), model AI dapat membantu pelaku usaha, pemerintah, dan pendamping UMKM dalam memetakan faktor kunci keberhasilan dan memberikan rekomendasi strategi berbasis data yang relevan dan kontekstual. Solusi ini diharapkan dapat mengurangi risiko kegagalan usaha serta mendukung pertumbuhan ekonomi lokal.

## Scope
- In-scope: Analisis dan klasifikasi keberhasilan UMKM berdasarkan data profil, visualisasi faktor kunci sukses, rekomendasi sederhana untuk pelaku UMKM dan stakeholder.
- Out-of-scope: Prediksi detail omzet atau profit bulanan, integrasi data keuangan riil eksternal, sistem rekomendasi otomatis yang real time, pengujian di luar data Kaggle.

## Metrik & Target
- Klasifikasi: Accuracy ≥75% pada prediksi keberhasilan usaha (baseline: 65%)
- Precision/Recall/F1: Evaluasi kelas sukses/gagal (target F1 ≥70%)
- Latensi p95 (ms): <200 ms per request
- Biaya per 1k request: <Rp5.000 (simulasi local inference, tidak explicit API)

## Data
- Sumber: [Kaggle MSME_Profile_DB](https://www.kaggle.com/datasets/eskobar/msme-dataset) (open license, tanpa data PII sensitif)
- Catatan PII: Minimisasi atribut personal, hanya gunakan data publik, optimalkan retensi data sebatas riset, tidak menyimpan detail identitas.

## Arsitektur Ringkas
![diagram](docs/arsitektur.png)

## Roadmap (Mingguan)
- M1: Definisi masalah, scope, metrik, repo initial
- M2: EDA, visualisasi dan baseline model klasifikasi 
- M3: Feature engineering, model tunning
- M4: Evaluasi akhir, dokumen, etika privasi

## Etika & Privasi (Risiko & Mitigasi)
- Risiko: Bias data label, potensi inference keliru pada segmen minority, kebocoran atribut sensitif bila dataset eksternal digabungkan, hallucination rekomendasi.
- Mitigasi: Anonimisasi data, evaluasi subset adil, validasi hasil human-in-the-loop, audit log eksperimen, serta transparansi pada report dan dokumentasi.

