# Sumber dan Lisensi Dataset

Dokumen ini mencatat asal, lisensi, perubahan, dan checksum setiap dataset yang digunakan dalam buku *Data Science: From Statistical Foundations to Machine Learning Deployment*.

**Status**
- ✅ Tersedia di repositori ini
- 🔗 Hanya ditautkan; unduh dari sumber resmi (tidak boleh/tidak perlu disebarkan ulang)
- 📄 Tercetak langsung sebagai tabel di buku
- ⚠️ Perlu tindakan sebelum terbit (lihat bagian akhir)

Checksum adalah SHA-256 dari file sebagaimana tersimpan di repositori. Baris "[hitung]" diisi setelah file final diunggah.

---

## Ringkasan

| Bab | Dataset | File | Asal | Lisensi | Status |
|---|---|---|---|---|---|
| 1 | Online Training and Employee Productivity | `online_training_employee_productivity_ordinal_200.csv` | Penulis (sintetis) | CC BY 4.0 | ✅ |
| 2 | Copier Sales | — | Diadaptasi dari Lind et al. (2021) | Hak cipta penerbit; dicetak dengan atribusi | 📄 |
| 2 | Years of Experience and Annual Salary | — | Penulis (sintetis) | CC BY 4.0 | 📄 |
| 2 | House Prices: Advanced Regression Techniques | — | Kaggle / De Cock (2011) | Aturan kompetisi Kaggle | 🔗 |
| 3 | Heating Cost Prediction | — | Diadaptasi dari Lind et al. (2021) | Hak cipta penerbit; dicetak dengan atribusi | 📄 |
| 3 | Advertising | — | James et al. (ISLR) | Tidak dinyatakan | 🔗 |
| 3 | Fish Market | `fish-weight.csv` | Aung Pyae (Kaggle) | Perlu verifikasi | ⚠️ |
| 4 | E-Commerce Retail Selling Price | `selling_price.csv` | Penulis (sintetis) | CC BY 4.0 | ✅ |
| 4, 8 | Titanic | — | Kaggle | Competition & academic, non-commercial | 🔗 |
| 5 | T-Shirt Size | — | Penulis (sintetis) | CC BY 4.0 | 📄 |
| 5 | Social Network Ads | `social_network_ads.csv` | Tidak jelas | Perlu verifikasi | ⚠️ |
| 5 | Student Sleep Alertness (raw) | `student_sleep_alertness_multi_raw.csv` | Penulis (sintetis) | CC BY 4.0 | ✅ |
| 6 | Student Sleep Alertness (clean) | `student_sleep_alertness_multi_clean.csv` | Penulis (sintetis) | CC BY 4.0 | ✅ |
| 6 | Dry Bean | `dry_bean_dataset.csv` | Koklu & Ozkan (UCI) | CC BY 4.0 | ✅ |
| 7 | Play Tennis | — | Quinlan (1986); Mitchell (1997) | Contoh klasik (14 baris) | 📄 |
| 7 | Iris | — (`sklearn.datasets.load_iris`) | Fisher (1936), UCI | CC BY 4.0 | 🔗 |
| 7 | Coffee Shop Business Growth | `coffee_shop_dataset.csv`, `coffee_shop_test.csv` | Penulis (sintetis) | CC BY 4.0 | ✅ |
| 8 | Car Evaluation | `car_evaluation.csv` | Bohanec (UCI) | CC BY 4.0 | ✅ |
| 9 | Moving Average (tabel latihan) | — | Penulis (sintetis) | CC BY 4.0 | 📄 |
| 9 | UC Campus Café Daily Orders | `uc_cafe_daily_orders.csv` | Penulis (sintetis) | CC BY 4.0 | ✅ |
| 9 | Bike Sharing (day.csv) | `bike_sharing_day.csv` | Fanaee-T (UCI) | CC BY 4.0 | ✅ |
| 10 | Palmer Penguins | `penguins.csv` | Horst et al.; Gorman et al. | CC0 1.0 | ✅ |

---

## Rincian per dataset

### Dataset buatan penulis

Semua dataset berikut dibuat oleh penulis untuk pembelajaran, bersifat sintetis, dan dilisensikan CC BY 4.0.

| File | Baris | Keterangan | SHA-256 |
|---|---|---|---|
| `online_training_employee_productivity_ordinal_200.csv` | 200 | Sengaja berisi duplikat dan missing values untuk latihan Bab 1. Sebelumnya di Google Drive. | [hitung] |
| `selling_price.csv` | 168 | Pengganti dataset sebelumnya; harga jual dan status terjual (0/1). | `70d1b272b81b59e5274a3b023aa762f0781cd40dddcafec4087901f5534e0daa` |
| `student_sleep_alertness_multi_raw.csv` | 241 | Sengaja berisi 1 duplikat, 40 missing values, 3 nilai screen time negatif, dan kategori tidak konsisten. | `d597d243034fda6988b5c9241182b812d1b46663479018972daf1515337de2ea` |
| `student_sleep_alertness_multi_clean.csv` | 240 | Versi bersih dari file raw. | `432c34fc6012d0999bbcc60521f0469422a41259a0fab09aa27ae25437cd9801` |
| `coffee_shop_dataset.csv` | 500 | Target `Next_Quarter_Growth` (4 kelas). Sebelumnya di Google Drive. | [hitung] |
| `coffee_shop_test.csv` | [ ] | Observasi tanpa label untuk prediksi tambahan. Sebelumnya di Google Drive. | [hitung] |
| `uc_cafe_daily_orders.csv` | 730 | Data harian 2023-12-02 s.d. 2025-11-30. | `f8545cdac5b3a1eedc83409d24f6bd840eb89344030f8a99d89444620bffe62f` |

Tabel kecil yang tercetak di buku (Experience and Salary, T-Shirt Size, Moving Average) juga buatan penulis dan berlisensi sama.

### Dry Bean
- **Sumber:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **DOI:** 10.24432/C50S4B
- **Lisensi:** CC BY 4.0
- **Kutipan:** Koklu, M., & Ozkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. *Computers and Electronics in Agriculture, 174*, 105507. https://doi.org/10.1016/j.compag.2020.105507
- **Perubahan:** dikonversi dari Excel (.xlsx) ke CSV; isi tidak diubah.
- **Baris:** 13.611
- **SHA-256:** `bad0a2fbfb1fc7d88c1172fb330bd34414e38f28f49589bad7db4b5dd7b12dd2`

### Car Evaluation
- **Sumber:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/19/car+evaluation
- **DOI:** 10.24432/C5JP48
- **Lisensi:** CC BY 4.0
- **Kutipan:** Bohanec, M. (1988). Car evaluation [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5JP48
- **Perubahan:** file `car.data` dikonversi ke CSV dengan header `buying, maint, doors, persons, lug_boot, safety, class`.
- **Baris:** 1.728
- **SHA-256:** `0023b86e0dd3502aaa0e4a610ef4d8aebbba7ff40f53fa7c2f0543c68bee5114`

### Bike Sharing (day.csv)
- **Sumber:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
- **DOI:** 10.24432/C5W894 [verifikasi]
- **Lisensi:** CC BY 4.0. Data mentah berasal dari sistem Capital Bikeshare, Washington, D.C.
- **Kutipan:** Fanaee-T, H., & Gama, J. (2014). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence, 2*(2–3), 113–127. https://doi.org/10.1007/s13748-013-0040-3
- **Perubahan:** tidak ada; nama file diubah dari `day.csv`.
- **Baris:** 731
- **SHA-256:** `a6bcf826782d3c0fbfdcbeead17cd0884185a0dafe8ff10cd48a874ee7ba18be`

### Palmer Penguins
- **Sumber:** https://allisonhorst.github.io/palmerpenguins/ (file `inst/extdata/penguins.csv`)
- **Lisensi:** CC0 1.0 Universal
- **Kutipan:**
  - Horst, A. M., Hill, A. P., & Gorman, K. B. (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data* [R package]. https://doi.org/10.5281/zenodo.3960218
  - Gorman, K. B., Williams, T. D., & Fraser, W. R. (2014). Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus *Pygoscelis*). *PLoS ONE, 9*(3), e90081. https://doi.org/10.1371/journal.pone.0090081
- **Perubahan:** tidak ada.
- **Baris:** 344
- **SHA-256:** `f204db2c753b0937caac3cb35258562c14f073e4bbc76be24b4c51ce22767a93`

### Iris
- **Sumber:** dimuat dari scikit-learn (`load_iris`); asal UCI, https://archive.ics.uci.edu/dataset/53/iris
- **DOI:** 10.24432/C56C76
- **Lisensi:** CC BY 4.0
- **Kutipan:** Fisher, R. A. (1936). The use of multiple measurements in taxonomic problems. *Annals of Eugenics, 7*(2), 179–188. https://doi.org/10.1111/j.1469-1809.1936.tb02137.x

### Copier Sales dan Heating Cost Prediction
- **Sumber:** diadaptasi dari contoh Copier Sales dan biaya pemanasan dalam Lind, D. A., Marchal, W. G., & Wathen, S. A. (2021). *Statistical techniques in business and economics* (18th ed.). McGraw-Hill Education.
- **Catatan:** nilai pada Tabel 2.6 dan Tabel 3.4 diadaptasi dan tidak didistribusikan sebagai file di repositori ini.

### Play Tennis
- **Sumber:** Quinlan, J. R. (1986). Induction of decision trees. *Machine Learning, 1*(1), 81–106. https://doi.org/10.1007/BF00116251; Mitchell, T. M. (1997). *Machine learning*. McGraw-Hill (Tabel 3.2).
- **Catatan:** 14 baris contoh klasik yang tercetak di buku dengan atribusi.

### Dataset yang hanya ditautkan

| Dataset | Unduh dari | Alasan tidak disalin |
|---|---|---|
| House Prices | https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data | Data kompetisi Kaggle; tunduk pada aturan kompetisi. Data aslinya Ames Housing: De Cock, D. (2011). Ames, Iowa: Alternative to the Boston housing data as an end of semester regression project. *Journal of Statistics Education, 19*(3). https://doi.org/10.1080/10691898.2011.11889627 |
| Titanic | https://www.kaggle.com/competitions/titanic/data | Aturan kompetisi: "Competition Use and Academic, Non-Commercial Use Only". |
| Advertising | https://www.statlearning.com/s/Advertising.csv | Lisensi tidak dinyatakan. Kutip: James, G., Witten, D., Hastie, T., Tibshirani, R., & Taylor, J. (2023). *An introduction to statistical learning: With applications in Python*. Springer. |

---

## ⚠️ Perlu tindakan sebelum terbit

1. **`fish-weight.csv` (Bab 3): verifikasi lisensi** di https://www.kaggle.com/datasets/aungpyaeap/fish-market. Jika lisensinya terbuka (misalnya CC BY / CC0 / GPL), catat di sini dan kutip pembuatnya. Penulis memutuskan tetap memakai dataset ini.
2. **`social_network_ads.csv` (Bab 5): verifikasi asal dan lisensi.** Dataset ini beredar luas tanpa sumber yang jelas (kemungkinan dari materi kursus *Machine Learning A–Z*). Penulis memutuskan tetap memakai dataset ini; cantumkan asal dan lisensinya setelah diverifikasi.
3. **Unggah file dari Google Drive** (Bab 1 dan Bab 7) ke folder `data/`; tautan di naskah sudah diperbarui.
4. **Hitung checksum** untuk baris "[hitung]" setelah file final diunggah.
