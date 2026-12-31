# From raw data to clean data: LinkedIn job postings

[Notebook](PASTE-NOTEBOOK-LINK-HERE)

## Context and goal

I wanted to find which skills, places and job levels appear most in job postings. The data came as three files: postings, skills and summaries. Before counting anything, I needed one clean table.

## Approach and reasoning

**Join.** All three files share a `job_link` column, so I used an inner join to keep only jobs found in all three.

**Check.** I looked for missing values, repeated jobs, data types and date ranges.

**Clean.**

| Field | Decision | Reason |
|---|---|---|
| Title | Remove extra spaces, use title case, fix short forms (ML, ETL) | Same title, same spelling |
| Location | Remove extra spaces, fill the missing value with "Unknown" | Keeps state codes like NY correct |
| Skills | Lowercase, split into a list, remove blanks and repeats | Count each skill once per job |
| Skills | Merge "communication skills" into "communication", and "data analytics" into "data analysis" | Treated as the same skill |
| Missing skills | Use an empty list and leave out of skill counts | Avoids a fake skill called "nan" |

I did not use the `search_position` column. It is the search term used to find a posting, and it can differ a lot from the real job.

## Evidence

```python
df = postings.merge(skills, on="job_link").merge(summary, on="job_link")

same_skill = {"communication skills": "communication", "data analytics": "data analysis"}

def clean_skills(text):
    names = [s.strip() for s in text.lower().split(",") if s.strip()]
    names = [same_skill.get(s, s) for s in names]
    return list(dict.fromkeys(names))   # remove repeats, keep order

df["skill_list"] = df["job_skills"].fillna("").apply(clean_skills)
```

| Check | Result |
|---|---|
| Rows after the join | 12,217 (the same as each file) |
| Columns after the join | 17 |
| Missing locations | 1 |
| Missing skill lists | 5 |
| Repeated job links | 0 |
| Records processed | 19 to 21 January 2024 |

## Results and limitations

The result is one table of 12,217 postings, with a tidy title, location and skill list for each.

- The dates show when records were collected or processed, over a few days, so the data cannot show trends.
- Skills were extracted automatically, and I merged only two pairs of names. Other skills may still be written in several ways.
- Many common titles are data roles, so the results do not describe the whole job market.
- Only two job levels appear (Associate and Mid senior), and over 99% of postings are labelled onsite.

## Key lessons

- Check the row count after a join to confirm that no jobs were lost.
- A missing value needs a decision, or it can turn into a false category.
- Know what a column really records before using it.
