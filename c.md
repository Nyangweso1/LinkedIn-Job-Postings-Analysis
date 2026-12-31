# Asking questions of LinkedIn job postings: retrieval and RAG

[Notebook](https://github.com/Nyangweso1/LinkedIn-Job-Postings-Analysis/blob/main/Prudence%20Nyangweso%20LinkedIn%20Jobs%20Analysis%20Week3.ipynb)

## Context and goal

I had 12,217 LinkedIn job postings, processed in January 2024, and a search engine built over a random sample of 3,000 of them. My goal was an assistant that answers plain-English questions about those postings and cites the postings it used.

## Approach and reasoning

1. **Chunks.** Summaries are long, so I split them into 180-word chunks with 40 words of overlap (13,748 chunks).
2. **Search.** I embedded each chunk with `all-MiniLM-L6-v2`, a small free model, and compared it with the question using cosine similarity.
3. **Answer.** The top five postings (one chunk each) go to `gemini-3.5-flash-lite`. It is told to use only those postings, cite them by number, and say when they do not hold the answer. It is also told not to give whole-dataset totals, because it only sees five postings.

## Evidence

The fix is a city filter: if a question names a known city, only postings from that city are searched.

```python
named = [c for c in KNOWN_CITIES if re.search(rf"\b{re.escape(c)}\b", question.lower())]
if named:
    scores = np.where(cities.isin(named).to_numpy(), scores, -np.inf)
```

I tested 15 questions on skills, locations, seniority, remote work, whole-dataset counts, a missing fact (average salary) and an off-topic request. A correct refusal counted as a pass.

| Measure | Before the fix | After the fix |
|---|---|---|
| Correct answers (all 15) | 11 | 14 |
| Correct answers (3 location questions) | 0 | 2 |
| Citations pointing to a posting that was not retrieved | 0 | 0 |

**Example.** For "Which companies in Chicago are hiring data engineers?", the first version said the postings did not say. Its sources were mostly from other cities. With the filter, it named Amazon and 84.51˚ and cited both postings.

## Results and limitations

- **The filter fixed two location questions.** Plain similarity search did not reliably respect the city, partly because the city is not part of the embedded text.
- **One location question still fails.** Asked about data scientists in Austin, the assistant answered from data analyst and data engineering postings. The filter checks the city, not the role.
- **A valid citation can still carry a wrong claim.** One answer said a role required SQL, but the posting listed it as preferred, among other options.
- **Not every change came from the fix.** The SQL and salary questions were answered differently although their sources were the same, so the language model varies between runs.
- **Some text is never searched.** 7.7% of chunks are longer than the embedding model's 256-token limit.
- **Narrow sources.** For the model deployment question, four of the five postings came from one employer.
- **Small test.** 3,000 of 12,217 postings, 15 questions, one run each, judged by me.

## Key lessons

- Search quality limits answer quality: the model cannot use a posting that was never retrieved.
- "The postings do not say" is honest, but it can hide a search failure.
- Citations need to be read, not only counted.

**Next step:** filter by job title as well as city, then re-run all 15 questions.
