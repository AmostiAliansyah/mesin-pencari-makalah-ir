# Mesin Pencari Makalah Sistem Informasi & RPL (TF-IDF + Cosine Similarity)

Proyek mata kuliah **Information Retrieval (IR)** yang membangun mesin pencari multi-field untuk 100 makalah ilmiah topik **Sistem Informasi (SI)** dan **Rekayasa Perangkat Lunak (RPL)** dari OpenAlex API. Sistem membandingkan dua model ranking:

- **Daftar A (Baseline):** hanya mengindeks kolom `abstract`.
- **Daftar B (Multi-Field):** mengindeks gabungan kolom `title`, `authors`, `year`, `keywords`, dan `abstract`.

## Identitas Kelompok
- **Kelompok:** 20
- **Nama / NPM:** Moh. Amosti Aliansyah Junianto / 24081010312, Evan Raditya Putra W / 24081010303

## Struktur File
- `mesin_pencarian_makalah.ipynb` — notebook utama (muat dataset, indexing SQLite, mesin pencari TF-IDF & Cosine Similarity, evaluasi kuesioner, dan visualisasi).
- `dataset_makalah.csv` — dataset 100 makalah ilmiah (SI & RPL) dari OpenAlex API.
- `mesin_pencari_makalah.sqlite` — basis data SQLite hasil penyimpanan dataset.
- `hasil_kuesioner.csv` — data evaluasi relevansi dan kepuasan responden (pemisah `;` atau `,` terdeteksi otomatis).
- `grafik_evaluasi.png` — grafik perbandingan Precision@5 dan skor Likert.
- `teks_gform.txt` — arsip teks daftar hasil ranking dan pertanyaan Google Form (`Q01`–`Q05`).
- `README.md` — dokumentasi repositori.

## Metodologi
1. **Preprocessing:** lowercase, tokenisasi alfanumerik, filter panjang token (`> 1`), dan penghapusan stopword bahasa Indonesia & Inggris.
2. **Pembobotan TF-IDF:** $w_{t,d} = \text{tf}_{t,d} \times \left(1 + \ln\frac{1 + N}{1 + \text{df}_t}\right)$.
3. **Peringkat Cosine Similarity:** menghitung kemiripan kosinus antara vektor query dan vektor dokumen, diurutkan menurun (jika seri, diurutkan `doc_id` menaik).
4. **Query Uji (`Q01`–`Q05`):**
   - `Q01`: `pengembangan sistem informasi`
   - `Q02`: `rekayasa perangkat lunak agile`
   - `Q03`: `pengujian perangkat lunak`
   - `Q04`: `sistem pendukung keputusan`
   - `Q05`: `perancangan basis data`
5. **Evaluasi:** `Precision@5` dan `Recall@5` menggunakan *majority vote* ketat (`> 50%` suara valid menilai `Relevan`), serta rata-rata skala Likert `1–5` (opsi `TM` diabaikan).

## Cara Menjalankan di Google Colab
1. Buka `mesin_pencarian_makalah.ipynb` di Google Colab.
2. Upload `dataset_makalah.csv` dan `hasil_kuesioner.csv` melalui panel **Files** (ikon folder di kiri).
3. Jalankan sel kode (**Run**). Notebook otomatis membuat `mesin_pencari_makalah.sqlite`, mencetak hasil evaluasi, dan menghasilkan `grafik_evaluasi.png`.

## Hasil Evaluasi Sementara (Data Uji)
> **Catatan:** File `hasil_kuesioner.csv` saat ini masih berisi **7 baris uji sementara** (18 baris kosong) dengan skor Likert tercatat pada skala `20–50` yang dinormalisasi otomatis (`÷ 10`) ke skala `1–5`. Hasil ini akan diperbarui setelah minimal **20 responden asli** terkumpul dari Google Form.

| Query | n | P@5 Daftar A | P@5 Daftar B | R@5 Daftar A | R@5 Daftar B | Likert Daftar A | Likert Daftar B |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q01 | 2 | 0,80 | 1,00 | 0,80 | 1,00 | 3,25 | 4,33 |
| Q02 | 2 | 0,80 | 0,80 | 0,80 | 0,80 | 3,50 | 4,83 |
| Q03 | 1 | 0,60 | 0,80 | 0,75 | 1,00 | 3,17 | 4,50 |
| Q04 | 1 | 0,60 | 0,60 | 0,75 | 0,75 | 3,33 | 4,50 |
| Q05 | 1 | 1,00 | 1,00 | 1,00 | 1,00 | 3,33 | 4,67 |
| **Rata-rata makro** | **7** | **76,00%** | **84,00%** | **82,00%** | **91,00%** | **3,32 / 5** | **4,57 / 5** |

**Preferensi responden ("Daftar mana yang lebih membantu?"):**
- Daftar B (Multi-Field): **5 responden**
- Daftar A (Abstrak): **1 responden**
- Keduanya sama membantu: **1 responden**

![Grafik Evaluasi](grafik_evaluasi.png)