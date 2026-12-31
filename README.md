# LinkedIn Job Postings Analysis

An analysis of 12,217 LinkedIn job postings: cleaning, skill insights, a role-family model, and a RAG assistant that cites the postings it uses.

## Write-ups

1. [From raw data to clean data](a.md)
2. [Insight and model](b.md)
3. [Retrieval and RAG](c.md)

## Notebook

[Open the full notebook](https://colab.research.google.com/drive/10CoBwxFaeSeow1MSfMra10tjjEa-NdJs)

## Results

- Python (38.9%) and SQL (37.0%) are the most requested skills.
- The role-family model reached 0.87 macro F1, against 0.83 for the baseline.
- A city filter raised correct answers from 11 to 14 out of 15 test questions.

## How to run

1. Open the notebook in Google Colab.
2. Add a Gemini API key as a Colab secret named `GEMINI_API_KEY`.
3. Choose **Runtime → Run all** and upload `job_postings.csv`, `job_skills.csv` and `job_summary.csv` when asked.

The data files are not in this repository. Data source: [Data Science Job Postings & Skills (2024)](https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills) by asaniczka, on Kaggle.
