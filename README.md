# Faktor Penentu Kepuasan Dompet Digital Mahasiswa Teknik

Repository ini berisi material analisis untuk proyek akhir (*Project Based Learning*) mata kuliah **Statistika**, Program Studi Informatika, Fakultas Teknik, Universitas Sultan Ageng Tirtayasa.

## Anggota Kelompok 10 (Kelas A26)
1. **Aditiya Abimanyu** — NIM: `3337260061`
2. **`[Nama Anggota 2]`** — NIM: `[Isi NIM]`
3. **`[Nama Anggota 3]`** — NIM: `[Isi NIM]`
4. **`[Nama Anggota 4]`** — NIM: `[Isi NIM]`
5. **`[Nama Anggota 5]`** — NIM: `[Isi NIM]`

## Struktur Material Analisis
* `kuesioner_penelitian.pdf` : Instrumen kuesioner online (Google Form) dengan 15 butir pernyataan skala Likert 1–5.
* `analisis_regresi.ipynb` : Notebook Python (Google Colab) berisi analisis deskriptif, uji validitas, reliabilitas, regresi linear berganda, uji asumsi klasik, transformasi refleksi-akar, estimasi *robust standard error* (HC3), serta evaluasi data uji.
* `data/` : Berisi dataset survei dan skor variabel.
  * `data/data_survei.csv` : Data mentah hasil survei dari $n = 75$ responden mahasiswa Fakultas Teknik.
  * `data/skor_variabel.csv` : Data skor rata-rata tiap variabel ($X_1, X_2, X_3, Y$) dan hasil transformasi ($Y_t$).
* `hasil/` : Berisi seluruh tabel keluaran statistik (`.csv`) dan grafik visualisasi poster (`gambar1_scatter_poster.png`).

## Variabel Penelitian
* **$X_1$ (Kemudahan Penggunaan):** 4 item indikator ($\alpha = 0,911$)
* **$X_2$ (Keamanan dan Keandalan):** 3 item indikator ($\alpha = 0,845$)
* **$X_3$ (Biaya, Promo, dan Manfaat):** 4 item indikator ($\alpha = 0,860$)
* **$Y$ (Kepuasan Pengguna):** 4 item indikator ($\alpha = 0,912$), ditransformasi menjadi $Y_t = \sqrt{6 - Y}$ untuk memenuhi asumsi homoskedastisitas.

## Ringkasan Hasil Utama
* **Uji Simultan:** $F(3, 71) = 68,42$; $p < 0,001$; $R^2 = 0,743$ ($R^2_{\text{adj}} = 0,732$).
* **Faktor Paling Dominan:** Biaya, promo, dan manfaat ($X_3$) merupakan pendorong utama kepuasan dan satu-satunya prediktor yang konsisten signifikan pada model transformasi ($p < 0,001$) maupun uji sensitivitas *robust* HC3 ($p < 0,001$).

## Cara Menjalankan Kode
1. Buka file `analisis_regresi.ipynb` melalui Google Colab.
2. Unggah file `data/data_survei.csv` saat diminta pada sel pemuatan data.
3. Jalankan seluruh sel (*Runtime → Run all*).
