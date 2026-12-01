# M5 Sales Forecasting – Group Project

The M5 (Walmart) sales data, combined into one dataset: the folder `data/m5/` (10 Parquet files, one per store, ~5 MB each, ~46 MB total). Read the folder as a single dataset; you don't need to load the files one by one.

Each row is **one item, at one store, on one day** (59,181,090 rows, 2011-01-29 to 2016-05-22), with that day's calendar info and that week's price already joined on.

## Repo layout

```
data/m5/              # the dataset: CA_1.parquet … WI_3.parquet (read-only, don't overwrite)
load_m5.py            # helper to load it efficiently (use this!)
build_m5.py           # rebuilds the data from the original Kaggle CSVs
notebooks/            # one notebook per person, e.g. notebooks/<name>_eda.ipynb
```

## Loading the data

> ⚠️ Use `load_m5()`, not `pd.read_parquet()`. The plain pandas loader turns the text columns into Python strings and needs 10+ GB of RAM, which crashes Colab. `load_m5()` loads them as categories and uses about 2 GB.

### In Google Colab

Paste this into the first cell. Replace `YOUR-ORG/YOUR-REPO` with this repo's name.

```python
base = "https://raw.githubusercontent.com/YOUR-ORG/YOUR-REPO/main"
stores = ["CA_1", "CA_2", "CA_3", "CA_4", "TX_1", "TX_2", "TX_3", "WI_1", "WI_2", "WI_3"]

!mkdir -p m5
for s in stores:
    !wget -q -O m5/{s}.parquet {base}/data/m5/{s}.parquet
!wget -q {base}/load_m5.py

from load_m5 import load_m5
df = load_m5("m5")   # the whole folder = the whole dataset
df.head()
```

If the repo is **private**, `wget` needs a GitHub token. Add one in Colab's Secrets panel (🔑 icon) as `GITHUB_TOKEN`, then use:

```python
from google.colab import userdata
token = userdata.get("GITHUB_TOKEN")
base = "https://raw.githubusercontent.com/YOUR-ORG/YOUR-REPO/main"
stores = ["CA_1", "CA_2", "CA_3", "CA_4", "TX_1", "TX_2", "TX_3", "WI_1", "WI_2", "WI_3"]

!mkdir -p m5
for s in stores:
    !wget -q --header="Authorization: token {token}" -O m5/{s}.parquet {base}/data/m5/{s}.parquet
!wget -q --header="Authorization: token {token}" {base}/load_m5.py
```

### On your own computer

Either clone the repo (`git clone ...`), or use the green **Code** button → **Download ZIP** and unzip it. That gives you the `data/m5/` folder and `load_m5.py` together. Then:

```bash
pip install pandas pyarrow
```

```python
from load_m5 import load_m5
df = load_m5("data/m5")   # path to the folder of store files
```

### Loading only part of the data

Faster, and uses much less memory. Useful for exploring or on a laptop.

```python
# One store (~6M rows)
df = load_m5("m5", filters=[("store_id", "==", "CA_1")])

# One state
df = load_m5("m5", filters=[("state_id", "==", "TX")])

# One category, recent years only
df = load_m5("m5", filters=[("cat_id", "==", "FOODS"), ("year", ">=", 2015)])

# Only the columns you need
df = load_m5("m5", columns=["item_id", "store_id", "date", "sales", "sell_price"])
```

## Columns

| Column | Type | Description |
|---|---|---|
| `item_id` | category | Product, e.g. `FOODS_1_001` |
| `dept_id` | category | Department, e.g. `FOODS_1` |
| `cat_id` | category | Category: `FOODS`, `HOBBIES`, `HOUSEHOLD` |
| `store_id` | category | Store: `CA_1`–`CA_4`, `TX_1`–`TX_3`, `WI_1`–`WI_3` |
| `state_id` | category | `CA`, `TX`, `WI` |
| `d` | int | Day number, 1–1941 (matches `d_1`…`d_1941` in the original files) |
| `date` | datetime | Calendar date |
| `wm_yr_wk` | int | Walmart week ID (what prices are keyed on) |
| `weekday`, `wday` | category, int | Day name, and day number (1 = Saturday) |
| `month`, `year` | int | |
| `event_name_1`, `event_type_1` | category | Holiday/event that day, if any (blank otherwise) |
| `event_name_2`, `event_type_2` | category | Second event on the same day (rare) |
| `snap` | int (0/1) | SNAP benefits day **for that store's state** |
| `sales` | int | **Units sold – the target** |
| `sell_price` | float | Price that week. Blank = item not yet on sale at that store |

## Notes

- `sell_price` is blank on ~21% of rows. Those are days before an item was first sold at that store, as in the original data. Many people drop those rows before modelling:
  `df = df[df["sell_price"].notna()]`
- The original `id` column (e.g. `FOODS_1_001_CA_1_evaluation`) was dropped because it's just `item_id` + `store_id`. Rebuild it if you need it for a Kaggle submission:
  `df["id"] = df["item_id"].astype(str) + "_" + df["store_id"].astype(str) + "_evaluation"`
- `sales_train_validation.csv` isn't included because it's the same as the evaluation data minus the last 28 days.

## Working together

- **Don't edit or overwrite the files in `data/m5/`.** Save cleaned data or features as a new file (e.g. `data/features_v1.parquet`).
- **One notebook per person** in `notebooks/`. Notebooks don't merge well, so never edit someone else's.
- **Put shared functions in `.py` files** (like `load_m5.py`) so everyone uses the same code.
- Not using git? You can upload your notebook on GitHub via **Add file → Upload files**. Just use a filename that's yours alone, because uploading a file with an existing name replaces it.
