# Python untuk Data — Kurikulum & Template Repository

Repository ini dirancang untuk pembelajaran **Python untuk Data** (fokus: pandas & numpy) dengan target: mampu mengimpor CSV, membersihkan data (cleaning), menganalisis, dan menghasilkan insight yang bisa dilaporkan. Semua materi, skrip, notebook, dan latihan disimpan rapi. 
## 📚 Ringkasan

* **Topik utama:** Python dasar untuk data, penggunaan `pandas` & `numpy`, import/export CSV, cleaning data, transformasi, agregasi, visualisasi ringan (opsional), pipeline sederhana, testing data.
* **Environment:** Python 3.10+ (disarankan), virtualenv / venv / conda.
* **Output akhir:** Jupyter notebooks berisi analisis, script Python (`.py`) untuk ETL sederhana, dokumentasi README, dan folder `exercises/` untuk latihan.

---

## 🎯 Learning goals (hasil belajar)

1. Meng-setup environment Python untuk analisis data.
2. Memahami struktur `numpy` arrays dan operasi dasar.
3. Membaca/menulis file CSV dengan `pandas`.
4. Membersihkan data: menangani missing values, duplikat, tipe data, outlier, dan normalisasi kolom.
5. Melakukan eksplorasi data (EDA): summary statistics, distribusi, korelasi sederhana.
6. Transformasi data: merge, reshape (melt/pivot), groupby + agregasi.
7. Membuat pipeline reproducible (script + notebook) untuk analisis dataset publik.
8. Menyimpan hasil (CSV / Parquet) dan membuat README dengan insight.
9. Menulis unit tests minimal untuk fungsi pembersihan data.

---

## ✅ Prasyarat

* Python dasar (variabel, fungsi, loop, list/dict)
* Git & GitHub
* Editor teks (VSCode direkomendasikan)
* Dasar terminal/command line

---

## 📁 Struktur repository (template)

```
python-for-data/
├─ README.md
├─ requirements.txt
├─ environment.yml         # optional for conda
├─ dataset/                # CSV dataset (jika lisensi memperbolehkan)
│  └─ sample_dataset.csv
├─ notebooks/              # Jupyter notebooks (exploratory + final report)
│  ├─ 01-eda.ipynb
│  └─ 02-cleaning-and-feature-engineering.ipynb
├─ src/
│  ├─ __init__.py
│  ├─ data_io.py           # fungsi baca/tulis data
│  ├─ cleaning.py          # fungsi pembersihan data
│  ├─ transform.py         # fungsi transformasi/feature engineering
│  └─ utils.py             # utilitas umum
├─ scripts/
│  ├─ run_etl.py          # contoh script yang menjalankan pipeline
│  └─ generate_report.py  # script untuk menghasilkan CSV/summary
├─ tests/
│  └─ test_cleaning.py
├─ examples/               # contoh output atau screenshot
├─ exercises/              # soal latihan + expected_results (CSV)
└─ .github/workflows/      # CI action (opsional)
```

---

## 🔧 Setup cepat

### 1) Virtual environment & dependencies

```bash
# pake venv
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.\.venv\Scripts\activate  # Windows PowerShell

# install
pip install -r requirements.txt
```

Contoh `requirements.txt` minimal:

```
pandas>=2.0
numpy>=1.25
jupyterlab
pytest
python-dotenv
pyarrow  # untuk menyimpan Parquet (opsional)
```

Atau gunakan `environment.yml` untuk conda.

### 2) Menjalankan Jupyter

```bash
jupyter lab  # atau jupyter notebook
```

---

## 🧩 Contoh fungsi penting (src/)

> **Catatan**: simpan fungsi-fungsi ini di `src/data_io.py`, `src/cleaning.py`, dan impor di notebook atau script `scripts/run_etl.py`.

### src/data_io.py

```python
import pandas as pd
from pathlib import Path

DATA_DIR = Path(__file__).resolve().parents[1] / "dataset"

def read_csv(name: str, **kwargs) -> pd.DataFrame:
    path = DATA_DIR / name
    return pd.read_csv(path, **kwargs)

def to_csv(df: pd.DataFrame, name: str, index: bool = False):
    out = DATA_DIR / name
    df.to_csv(out, index=index)
```

### src/cleaning.py

```python
import pandas as pd
import numpy as np

def drop_duplicate_rows(df: pd.DataFrame) -> pd.DataFrame:
    return df.drop_duplicates()

def fill_missing_with_mode(df: pd.DataFrame, column: str) -> pd.DataFrame:
    mode = df[column].mode()
    if mode.empty:
        return df
    df[column] = df[column].fillna(mode[0])
    return df

def convert_date(df: pd.DataFrame, column: str, fmt: str = None) -> pd.DataFrame:
    df[column] = pd.to_datetime(df[column], format=fmt, errors='coerce')
    return df

def drop_high_null_columns(df: pd.DataFrame, threshold: float = 0.5) -> pd.DataFrame:
    # drop columns with more than threshold fraction missing
    keep = df.columns[df.isnull().mean() <= threshold]
    return df[keep]
```

### src/transform.py

```python
import pandas as pd

def add_price_per_km(df: pd.DataFrame, price_col: str = 'price', mileage_col: str = 'mileage') -> pd.DataFrame:
    df = df.copy()
    df['price_per_km'] = df[price_col] / df[mileage_col].replace({0: pd.NA})
    return df

def top_n_by_group(df: pd.DataFrame, group_col: str, agg_col: str, n: int = 3):
    return (
        df.groupby(group_col)[agg_col]
          .mean()
          .sort_values(ascending=False)
          .head(n)
          .reset_index()
    )
```

---

## 🧪 Testing minimal (tests/test_cleaning.py)

```python
import pandas as pd
from src.cleaning import drop_duplicate_rows, fill_missing_with_mode


def test_drop_duplicates():
    df = pd.DataFrame({'a': [1,1,2]})
    out = drop_duplicate_rows(df)
    assert len(out) == 2


def test_fill_mode():
    df = pd.DataFrame({'city': ['A', None, 'A']})
    out = fill_missing_with_mode(df, 'city')
    assert out['city'].isnull().sum() == 0
    assert out['city'].iloc[1] == 'A'
```

Jalankan `pytest` untuk memastikan fungsi dasar bekerja.

---

## ✍️ Notebook & Exploratory Data Analysis (notebooks/01-eda.ipynb)

Notebook EDA harus berisi:

1. Ringkasan dataset (`df.info()`, `df.describe()`, `df.head()`)
2. Distribusi variabel penting (histogram, value_counts)
3. Heatmap korelasi (opsional)
4. Deteksi missing & duplicates
5. Beberapa insight awal (mis. top brands, average price)

---

## 🧪 Exercises (latihan)

1. Baca file `sample_dataset.csv`. Buat ringkasan statistik untuk setiap kolom numerik.
2. Bersihkan kolom tanggal agar menjadi `datetime`.
3. Hapus baris yang duplikat dan kolom yang lebih dari 40% kosong.
4. Buat kolom baru `age_of_car = current_year - year`.
5. Hitung rata-rata `price` per `brand` dan tampilkan 5 teratas.
6. Simpan hasil agregasi ke `dataset/agg_by_brand.csv`.

Sediakan `expected_results/` untuk tiap soal agar mudah dibandingkan.

---

## 📈 Project mini (ide untuk capstone)

* **Analisis dataset penjualan mobil**: impor dataset, bersihkan, buat KPI (average price by year, top models, distribution of mileage). Hasilkan notebook final dan summary CSV.
* **Pipeline ETL sederhana**: `scripts/run_etl.py` membaca CSV, menjalankan fungsi cleaning/transform, menyimpan versi bersih dan ringkasan.

---

## 🔍 Tips & Best Practices

* Gunakan `pd.Categorical` untuk kolom kategori jika cardinality kecil.
* Hindari chaining yang terlalu panjang bila ingin debugable code.
* Simpan intermediate dataset sebagai Parquet untuk efisiensi I/O (`df.to_parquet`).
* Dokumentasikan setiap fungsi dengan docstring.
* Jangan commit dataset berlisensi; berikan instruksi download di README.

---

## 📎 Resource (tempat cari dataset & referensi)

* Kaggle, UCI ML Repo, data.gov, portal open data pemerintah
* Pandas docs: [https://pandas.pydata.org/docs/](https://pandas.pydata.org/docs/)
* Numpy docs: [https://numpy.org/doc/](https://numpy.org/doc/)

---

