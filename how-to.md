# Instruksi untuk Pelatihan Named Entity Recognition (NER) dengan spaCy

[![PyPI - Python 3.12.9](https://img.shields.io/badge/python-3.12.9-blue)](https://www.python.org/downloads/release/python-3129/)

Dokumentasi ini menjelaskan cara mengatur lingkungan pengembangan untuk pelatihan Named Entity Recognition (NER) menggunakan spaCy dengan CPU. Pastikan Anda mengikuti langkah-langkah berikut untuk memulai.

## Prerequisites

Pastikan Anda telah menginstal Python 3.12.9 di sistem Anda. Anda dapat mengunduhnya dari [situs web resmi Python](https://www.python.org/downloads/release/python-3129/).

## Buat Virtual Environment

```bash
py -3.12 -m venv .venv
source .venv/Scripts/activate
```

## Instal Package yang Diperlukan

```bash
pip install -r requirements.txt
```

## Step

1. Jalankan program python nomor 1
2. Buat file konfigurasi `base_config.cfg` untuk pelatihan NER.

a. Tambahkan baris berikut di bagian training:

```bash
[training]
...
seed = 50
gpu_allocator = null
eval_frequency = 200
```

b. Ubah konfigurasi untuk model embed di bagian components.tok2vec.model.embed:

```bash
[components.tok2vec.model.embed]
...
include_static_vectors = false
```

3. Lakukan tagging dari setiap descriptions
4. Export hasil tagging lalu simpan ke folder annotations. Rename file menjadi `annotations_x.json`. Angka x adalah nomor urut dari file tersebut.
5. Ulangi langkah 3 dan 4 sampai semua atau dirasa cukup dari file descriptions sudah ditagging.
6. Jalankan program python nomor 2 untuk menggabungkan semua file annotations yang sudah dibuat menjadi satu file `annotations.json`.
7. Buat file `training_data.spacy` dengan menjalankan program python nomor 3
8. Jalankan pelatihan NER dengan perintah berikut:

```bash
python -m spacy train base_config.cfg --output ./training_result --paths.train training_data.spacy --paths.dev training_data.spacy
```

9. Setelah pelatihan selesai, Anda akan menemukan model yang telah dilatih di dalam folder `training_result`.
10. Untuk menguji model yang telah dilatih dengan perubahan yang dapat dilihat, Anda dapat menggunakan program python nomor 4.
11. Untuk menguji model yang telah dilatih dengan hasil akhir tanpa debug, Anda dapat menggunakan program python nomor 5.
