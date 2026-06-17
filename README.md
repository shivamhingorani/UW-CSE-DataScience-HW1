# Project 1 — Data Sets

## Overview

An introductory project focused on loading and inspecting a real-world dataset using pandas. The dataset is the Mayor's Food Court health inspection records for Boston restaurants, containing violation codes, descriptions, severity levels, addresses, and inspection timestamps.

## What Was Built

A Jupyter notebook (`bostonRestaurants1.ipynb`) that reads the filtered dataset into a DataFrame and prints the first 10 rows to explore its structure — business names, violation categories, violation severity (`*` vs. `***`), violation status (Fail), and geographic fields.

## Concepts

- Reading CSV files with `pd.read_csv`
- Inspecting DataFrames with `.head()`
- Understanding tabular data structure: rows, columns, and data types

## Repository Structure

```
(1) Data Sets/
├── README.md
└── src/                                        ← Private submodule (code and data)
    ├── bostonRestaurants1.ipynb                ← Data loading and inspection notebook
    └── mayorsfoodcourt_filtered.csv            ← Filtered Boston restaurant inspection records
```
