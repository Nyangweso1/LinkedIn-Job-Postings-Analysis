# Which skills do job postings ask for, and can a model tell roles apart?

[Code on GitHub](https://github.com/Nyangweso1/LinkedIn-Job-Postings-Analysis)

## Context and goal

I studied 12,217 LinkedIn job postings, processed in January 2024. I wanted to know which skills appear most, and whether a model could predict a posting's role family from its text.

## Approach and reasoning

**Insight.** I counted each skill once per posting.

**Labels.** I grouped postings into ML / AI Engineer, Data Scientist, Data Engineer, Data Analyst and Other, using keywords in the job title. The model was not given the title field, and I removed the exact title from the summary.

**Fair test.** I used an 80/20 stratified split with a fixed random seed (42), and the text features were learned from the training set only.

**Models.** The baseline was TF-IDF on the summary with logistic regression. The improvement added the skills list, word pairs, class weights and a linear SVM tuned on the training data.

## Evidence

![Top 10 skills](chart1_skills.png)

Python appears in 38.9% of postings with skills, SQL in 37.0%, data analysis in 35.5% and communication in 34.2%.

```python
train_idx, test_idx = train_test_split(
    df.index, test_size=0.2, stratify=df["family"], random_state=RANDOM_STATE)
```

| Model | Accuracy | Macro F1 |
|---|---|---|
| Always guess the most common class | 0.331 | 0.100 |
| Baseline | 0.832 | 0.832 |
| Improvement | 0.865 | 0.866 |

![Macro F1 by model](chart5_f1.png)

![Confusion matrices](chart4_confusion.png)

## Results and limitations

- Python and SQL each appear in nearly four in ten postings.
- The five biggest locations hold only about 9% of postings.
- The improved model raised macro F1 from 0.83 to 0.87.
- It made 329 errors on 2,444 test postings. 236 of them involved "Other", a class that mixes many kinds of job.
- Hybrid titles, such as Data Engineer/Analyst, caused some errors.
- The labels come from title keywords, and some title words may remain in the summaries, so the score is probably higher than it would be on hand-labelled data.
- Several changes were made at once, so I cannot say which one helped most.

## Key lessons

- Compare with a simple baseline, or a score means little.
- Look at the wrong predictions, not only the total score.
- A model is only as trustworthy as its labels.
