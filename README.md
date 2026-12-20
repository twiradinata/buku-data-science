# Data Science: From Statistical Foundations to Machine Learning Deployment — Dataset Pendamping

Repositori ini berisi dataset yang digunakan dalam buku ajar

> Wiradinata, T., & Soekamto, Y. S. (2027). *Data Science: From Statistical Foundations to Machine Learning Deployment*. [Penerbit]. ISBN [ ].

Dataset disimpan di sini agar latihan pada buku tetap dapat direproduksi, karena versi pada sumber asli dapat berubah atau dihapus oleh pemiliknya. Setiap file mempertahankan lisensi aslinya. Rincian sumber, lisensi, perubahan, dan checksum setiap file tercantum di [`DATA_SOURCES.md`](DATA_SOURCES.md).

## Struktur

```
buku-data-science/
├── README.md
├── DATA_SOURCES.md      # sumber, lisensi, dan checksum setiap dataset
├── LICENSE              # lisensi kode contoh (menyusul setelah perjanjian dengan penerbit)
├── LICENSE-DATA         # CC BY 4.0 untuk dataset buatan penulis
└── data/
    ├── online_training_employee_productivity_ordinal_200.csv
    ├── fish-weight.csv
    ├── selling_price.csv
    ├── social_network_ads.csv
    ├── student_sleep_alertness_multi_raw.csv
    ├── student_sleep_alertness_multi_clean.csv
    ├── coffee_shop_dataset.csv
    ├── coffee_shop_test.csv
    ├── dry_bean_dataset.csv
    ├── car_evaluation.csv
    ├── uc_cafe_daily_orders.csv
    ├── bike_sharing_day.csv
    └── penguins.csv
```

## Cara menggunakan

Bacalah file langsung dari GitHub:

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/twiradinata/buku-data-science/main/data/"
df = pd.read_csv(BASE + "uc_cafe_daily_orders.csv")
```

Atau unduh file, simpan di folder notebook, lalu baca dengan `pd.read_csv("nama_file.csv")` sesuai instruksi di buku.

Beberapa dataset **tidak** disediakan di repositori ini karena ketentuan penggunaannya tidak mengizinkan penyebaran ulang (misalnya data kompetisi Kaggle). Unduh dataset tersebut langsung dari sumber resminya; tautannya tercantum di buku dan di `DATA_SOURCES.md`.

## Memeriksa versi file

Setiap file memiliki checksum SHA-256 di `DATA_SOURCES.md`. Untuk memastikan file Anda sama dengan versi yang dipakai buku:

```bash
# macOS / Linux
shasum -a 256 data/uc_cafe_daily_orders.csv

# Windows (PowerShell)
Get-FileHash data\uc_cafe_daily_orders.csv -Algorithm SHA256
```

## Lisensi

- **Dataset buatan penulis** (ditandai "Penulis" di `DATA_SOURCES.md`): Creative Commons Attribution 4.0 International (CC BY 4.0). Lihat `LICENSE-DATA`.
- **Dataset pihak ketiga**: tetap mengikuti lisensi aslinya sebagaimana tercantum di `DATA_SOURCES.md`. Cantumkan atribusi kepada pembuat aslinya, bukan hanya kepada repositori ini.
- **Kode contoh**: [MIT / sesuai perjanjian dengan penerbit].

Dataset buatan penulis bersifat **sintetis** dan dibuat untuk tujuan pembelajaran. Data tersebut tidak menggambarkan individu, organisasi, atau kondisi nyata dan tidak boleh dijadikan dasar klaim kesehatan, bisnis, atau kebijakan.

## Mengutip

Jika menggunakan dataset buatan penulis, kutip:

> Wiradinata, T., & Soekamto, Y. S. (2027). *Dataset pendamping buku Data Science: From statistical foundations to machine learning deployment* [Data set]. GitHub. https://github.com/twiradinata/buku-data-science

Untuk dataset pihak ketiga, gunakan kutipan asli yang tercantum di `DATA_SOURCES.md`.

## Kontak

Laporkan file rusak, tautan mati, atau masalah lisensi melalui *Issues* di repositori ini.
