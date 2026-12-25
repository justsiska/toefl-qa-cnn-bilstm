# Analisis Perbandingan Arsitektur Deep Learning (CNN dan BiLSTM) untuk Klasifikasi Jawaban TOEFL Listening Comprehension

Proyek UAS Deep Learning. Tugas: memilih 1 dari 4 jawaban berdasarkan transkrip cerita dan pertanyaan.

## Dataset
[TOEFL-QA](https://github.com/iamyuanchung/TOEFL-QA): 963 soal (717 train, 124 dev, 122 test).
Dataset dibaca langsung dari GitHub saat notebook dijalankan dan tidak disalin ke repositori ini.
Sitasi: Tseng et al. (2016) dan Chung et al. (2018), lihat README dataset.

## Cara menjalankan
1. Buka `toefl_qa_cnn_bilstm.ipynb` di Google Colab (File > Upload notebook).
2. Runtime > Change runtime type > T4 GPU.
3. Runtime > Run all.
4. Hasil terunduh sebagai `hasil_eksperimen.zip`.

Menjalankan di komputer sendiri: `pip install -r requirements.txt jupyter`, lalu buka notebook.

## Model
| Nama | Susunan |
|---|---|
| baseline | Embedding, average pooling, output |
| usulan | Embedding, Conv1D, BiLSTM, Dense |
| var1_tanpa_conv | Embedding, BiLSTM, Dense |
| var2_tanpa_bilstm | Embedding, Conv1D, Dense |
| var3_bilstm_jadi_conv | Embedding, Conv1D, Conv1D, Dense |

## Pengaturan
Seed 42, batch 16, maksimum 20 epoch, early stopping (patience 6, akurasi dev), Adam 0.001.
Data test hanya dipakai untuk evaluasi akhir. Hasil di GPU bisa sedikit berbeda antar-run.

## Hasil
Lihat folder `hasil/` (tabel, grafik, tabel arsitektur, contoh salah, versi library).

Ringkasan (data test): baseline 41,80%, usulan 28,69%, tanpa Conv1D 31,15%, tanpa BiLSTM 40,98%, BiLSTM diganti Conv1D 23,77% (accuracy).

## Penggunaan alat AI
Claude (Anthropic) dipakai untuk menulis dan memperbaiki kode, mencari referensi, menganalisis hasil, dan menyusun draf naskah.

## Lisensi
MIT (kode). Dataset mengikuti ketentuan pemiliknya.
