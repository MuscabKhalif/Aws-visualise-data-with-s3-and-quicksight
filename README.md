# Visualise Data with Amazon S3 and QuickSight

A simple AWS data pipeline: a CSV dataset stored in **Amazon S3** and turned into interactive dashboards in **Amazon QuickSight**.

## How it works

1. Uploaded the Amazon bestseller dataset (`Amazon-Bestseller-Dataset.csv`) to an S3 bucket.
2. Created a `manifest.json` that tells QuickSight where the file is and how to read it.
3. Connected QuickSight to S3 using the manifest and imported the data.
4. Built charts and a dashboard to explore the data.

## Files

| File | What it is |
|---|---|
| `Amazon-Bestseller-Dataset.csv` | The dataset |
| `manifest.json` | Points QuickSight at the file in S3 |

## Dashboard

![Dashboard](https://github.com/user-attachments/assets/95aaccb2-8eab-4298-a4df-9146baa1e6ef)

## What I learned

- Storing data in S3 and controlling access to it
- How QuickSight uses a manifest file to read data from S3
- Building visuals and dashboards from a raw CSV