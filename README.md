# analisis-kepuasan-dompet-digital-ft
Material Analisis PBL Statistika - Faktor Penentu Kepuasan Dompet Digital Mahasiswa Teknik
# Faktor Penentu Kepuasan Dompet Digital Mahasiswa Teknik

Repository ini berisi material analisis untuk proyek akhir (*Project Based Learning*) mata kuliah **Statistika**, Program Studi Informatika, Fakultas Teknik, Universitas Sultan Ageng Tirtayasa.

## Anggota Kelompok (Kelas A26)
1. **Aditiya Abimanyu** — NIM: `3337260061`
2. **`[Nama Anggota 2]`** — NIM: `[Isi NIM]`
3. **`[Nama Anggota 3]`** — NIM: `[Isi NIM]`
4. **`[Nama Anggota 4]`** — NIM: `[Isi NIM]`
5. **`[Nama Anggota 5]`** — NIM: `[Isi NIM]`

## Struktur Material Analisis
* `kuesioner_penelitian.pdf` : Instrumen kuesioner online (Google Form) dengan 15 butir pernyataan skala Likert 1–5.
* `data_survei.csv` : Data mentah hasil survei dari $n = 75$ responden mahasiswa Fakultas Teknik.
* `analisis_regresi.ipynb` : Kode Python (Google Colab) berisi uji validitas, reliabilitas, regresi linear berganda, uji asumsi klasik, transformasi refleksi-akar, serta estimasi *robust standard error* (HC3).
* `gambar1_scatter_poster.png` : Grafik perbandingan nilai aktual dan prediksi model.

## Variabel Penelitian
* **$X_1$ (Kemudahan Penggunaan):** 4 item indikator ($\alpha = 0,911$)
* **$X_2$ (Keamanan dan Keandalan):** 3 item indikator ($\alpha = 0,845$)
* **$X_3$ (Biaya, Promo, dan Manfaat):** 4 item indikator ($\alpha = 0,860$)
* **$Y$ (Kepuasan Pengguna):** 4 item indikator ($\alpha = 0,912$), ditransformasi menjadi $Y_t = \sqrt{6 - Y}$ untuk memenuhi asumsi homoskedastisitas.

## Ringkasan Hasil Utama
* **Uji Simultan:** $F(3, 71) = 68,42$; $p < 0,001$; $R^2 = 0,743$ ($R^2\text{ adj.} = 0,732$).
* **Faktor Paling Dominan:** Biaya, promo, dan manfaat ($X_3$) merupakan pendorong utama kepuasan dan satu-satunya prediktor yang konsisten signifikan pada model transformasi ($p < 0,001$) maupun uji sensitivitas *robust* HC3 ($p < 0,001$).

## Cara Menjalankan Kode
1. Buka file `analisis_regresi.ipynb` melalui Google Colab.
2. Unggah file `data_survei.csv` ke direktori sesi Colab.
3. Jalankan seluruh sel (*Runtime $\rightarrow$ Run all*).
