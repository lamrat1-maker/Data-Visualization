# Cleaned data

The versions of the data after each cleaning step. The original files (v1) are in `raw/`.

| File | Description |
|---|---|
| `listings-v2.csv.gz` | 25,338 listings with the prices as numbers. |
| `listings-v3.csv.gz` | The same listings with the current neighbourhood in two new columns, `id_nil` and `nil`. Used for Q2 and Q3. |
| `reviews-v2.csv.gz` | 1,167,891 reviews, each counted once. Used for Q1. It is too big for GitHub: run `03_clean_review.ipynb` to make it. |
