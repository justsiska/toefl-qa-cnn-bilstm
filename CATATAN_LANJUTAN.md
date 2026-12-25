# Catatan Lanjutan

## Yang berhasil dan yang gagal
- Gagal: versi awal kode membuat semua model menghasilkan akurasi sama (26,42%) dan loss tetap ln 4, sehingga model tidak belajar.
- Berhasil: membaca dataset lengkap langsung dari GitHub dan memisahkan encoder cerita dan pilihan jawaban.

- Gagal: model usulan CNN-BiLSTM (28,69%) kalah dari baseline (41,80%); model yang lebih dalam cepat overfitting.

## Keterbatasan
- Data latih hanya 717 soal, sehingga model mudah overfitting.
- Embedding dilatih dari nol, tanpa embedding pralatih.
- Memakai transkrip teks saja, tidak memakai audio.
- Satu seed, sehingga variasi hasil antar-run belum diukur.
- Cerita diringkas dengan global pooling, tanpa attention terhadap pertanyaan.

## Tiga ide skripsi
1. Fine-tuning model pralatih (BERT/RoBERTa) untuk multiple-choice QA, dibandingkan dengan CNN dan BiLSTM.
2. Menambahkan attention antara pertanyaan dan cerita agar model memilih kalimat yang relevan, sekaligus bisa dijelaskan.
3. Memakai audio: transkripsi otomatis (ASR), lalu mengukur pengaruh kesalahan transkripsi terhadap akurasi.
