# POS Tagger Bahasa Indonesia dengan Algoritma Viterbi

Proyek ini mengimplementasikan sistem **Part-of-Speech (POS) Tagging** untuk bahasa Indonesia menggunakan **Hidden Markov Model (HMM)** dengan algoritma **Viterbi**.

## Deskripsi

Sistem ini mampu:
- Melakukan tagging pada kata-kata dalam kalimat bahasa Indonesia
- Mengidentifikasi 24 jenis tag POS (kata benda, kata kerja, kata sifat, dll.)
- Menangani kata-kata yang tidak dikenal (Out of Vocabulary) dengan heuristik berbasis suffix
- Mencapai akurasi **93.08%** pada dataset testing

## Struktur File

```
562764_Mohd_Azhima_POSTagger/
|
+-- viterbi_pos.ipynb    # Notebook utama berisi implementasi lengkap
+-- README.md             # File dokumentasi ini
+-- Laporan Mohd Azhima.pdf # Laporan detail proyek
```

## Cara Menjalankan Sistem

### Prasyarat

Pastikan Anda telah menginstall:
- Python 3.7+
- Jupyter Notebook
- Library yang dibutuhkan:
  ```bash
  pip install numpy
  ```

### Langkah-langkah

1. **Buka Notebook**
   ```bash
   jupyter notebook viterbi_pos.ipynb
   ```

2. **Siapkan Data**
   - Download dataset `Data_POS-Tag-ID.tsv` 
   - Letakkan di folder yang sama dengan notebook
   - Update path di cell pertama jika perlu:
   ```python
   path = "Data_POS-Tag-ID.tsv"
   ```

3. **Jalankan Notebook**
   - Eksekusi semua cell secara berurutan
   - Atau gunakan menu: `Cell > Run All`

### Fungsi Utama

#### 1. `load_data(filepath)`
Membaca file TSV format: `kata\ttag`

#### 2. `viterbi_algorithm(sentence_words, tags, pi, trans_prob, emit_prob, vocab)`
Algoritma utama untuk POS tagging dengan HMM-Viterbi

#### 3. `predict_sentence(raw_sentence, tags, pi, trans_prob, emit_prob, vocab)`
Interface untuk tagging kalimat baru:
```python
kalimat = "saya sedang makan nasi"
hasil = predict_sentence(kalimat, tags, pi, trans_prob, emit_prob, vocab)
print(hasil)
# Output: [('saya', 'PRP'), ('sedang', 'MD'), ('makan', 'VB'), ('nasi', 'VB')]
```

## Dataset

Menggunakan dataset berbahasa Indonesia dengan:
- **10,030 kalimat** total
- **80% data training** (8,024 kalimat)
- **20% data testing** (2,006 kalimat)
- **24 tag POS** unik
- **15,879 kata** unik dalam vocabulary

## Tag POS yang Didukung

| Tag | Keterangan | Contoh |
|-----|------------|--------|
| NN  | Kata Benda | pemerintah, tahun |
| VB  | Kata Kerja | melakukan, makan |
| JJ  | Kata Sifat | baik, baru |
| PRP | Kata Ganti | saya, mereka |
| IN  | Preposisi | di, untuk |
| CC  | Konjungsi | dan, atau |
| DT  | Determiner | ini, tersebut |
| ... | ... | ... |

## Fitur Unggulan

### 1. Penanganan Unknown Words
Menggunakan heuristik berbasis suffix:
- Akhiran `-kan`, `-i`, `-an` -> cenderung kata kerja (VB)
- Akhiran `-nya` -> cenderung kata benda (NN) atau ganti (PR)

### 2. Smoothing Techniques
- **Laplace Smoothing** untuk transisi
- **K-smoothing** untuk emisi
- **Log probabilities** untuk menghindari underflow

## Performa

- **Akurasi Overall**: 93.08%
- **Total Token Test**: 50,195
- **Token Benar**: 46,721
- **Processing Time**: ~1-2 menit untuk evaluasi 2,006 kalimat

## Contoh Penggunaan

```python
# Input kalimat baru
kalimat = "pemerintah sedang melakukan koordinasi"

# Prediksi POS tags
hasil = predict_sentence(kalimat, tags, pi, trans_prob, emit_prob, vocab)

# Tampilkan hasil
print("Hasil POS Tagging:")
for kata, tag in hasil:
    print(f"  {kata} -> {tag}")
```

Output:
```
Hasil POS Tagging:
  pemerintah -> NN
  sedang -> MD
  melakukan -> VB
  koordinasi -> NN
```

## Author

**Mohd Azhima**  
Proyek POS Tagger Bahasa Indonesia dengan HMM-Viterbi

## License

Proyek ini untuk keperluan akademis dan penelitian.
