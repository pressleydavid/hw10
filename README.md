# ST554 HW10: Spark Structured Streaming

This repo contains the solution notebook for HW10 of NC State's ST554 (Analysis of Big Data with Python).

## Contents

- `HW10.ipynb` - solution notebook
- `HW10.pdf` - assignment prompt
- `Streaming_Data_Notebook.ipynb` - course reference notebook
- `bikeDetails_for_fit.csv` - static training data for the Part 2 pipeline
- `bikeDetails_add1.csv` ... `bikeDetails_add5.csv` - CSVs to drop into `bike_csv_files/` one at a time while the Part 2 streaming query runs
- `bike_csv_files/` - watched folder for the streaming CSV reader (empty under version control)

## Running

Open `HW10.ipynb` in Jupyter with PySpark available (JupyterHub works). Run cells top to bottom. The two streaming queries (Part 1 memory sink, Part 2 console sink) need to be started, given time to do work, then stopped interactively.
