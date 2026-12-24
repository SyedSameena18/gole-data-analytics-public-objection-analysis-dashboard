# Public Objection Analysis Dashboard

## Project Overview

This project analyses public comments discussing alternative numeral systems, including the Gole number system. The objective is to identify common objections, understand sentiment, and present the findings through an Excel dashboard.

## Dataset

- **Comments collected:** 120
- **Relevant comments retained:** 115
- **Irrelevant comments excluded:** 5
- **Source platform:** Hacker News
- **Source URLs and dates:** Included in the cleaned dataset.
- **Privacy:** Usernames and personally identifying information were excluded.

The analysis uses comments from Hacker News only. Therefore, the findings represent this collected sample and should not be treated as representative of all public opinion.

## Methodology

1. Collected 120 public comments using the Hacker News API.
2. Stored comment text, source URLs, dates, and comment IDs.
3. Removed personally identifying information.
4. Reviewed relevance and excluded 5 unrelated comments.
5. Applied an eight-category objection coding framework.
6. Classified sentiment as Positive, Neutral, or Negative.
7. Analysed objection frequencies and sentiment.
8. Created an Excel dashboard to visualise the results.

Multiple objection codes could be assigned to one comment.

## Coding Framework

| Code | Objection Category |
|---|---|
| C1 | Learning curve |
| C2 | Standards |
| C3 | Practicality |
| C4 | Efficiency |
| C5 | Readability |
| C6 | Compatibility |
| C7 | Evidence |
| C8 | Adoption |

Detailed definitions are available in `coding_scheme.csv`.

## **Coding rule:** 

A comment can be relevant to the discussion without expressing a specific objection covered by C1–C8. Such comments are retained with a blank `Objection_Codes` field. A blank field does not mean the comment is missing or automatically irrelevant.

## Final Results

### Objection Frequency

| Code | Objection | Count |
|---|---|---:|
| C2 | Standards | 80 |
| C6 | Compatibility | 60 |
| C5 | Readability | 30 |
| C4 | Efficiency | 27 |
| C8 | Adoption | 13 |
| C7 | Evidence | 12 |
| C1 | Learning curve | 9 |
| C3 | Practicality | 8 |

Counts represent objection tags, not unique comments. A comment may contain multiple tags.

### Sentiment Distribution

| Sentiment | Comments |
|---|---:|
| Neutral | 77 |
| Positive | 27 |
| Negative | 11 |

## Dashboard

The Excel dashboard contains three visualisations:

- Objection frequency
- Sentiment distribution
- Source distribution

PNG chart exports are also included in the repository.

## Repository Files

| File | Description |
|---|---|
| `gole_final_cleaned_comments.csv` | Cleaned comment dataset |
| `coding_scheme.csv` | Objection categories and definitions |
| `Public_Objection_Dashboard.xlsx` | Excel dashboard |
| `Public_Objection_Analysis_Brief.pdf` | Summary of key findings |
| `objection_frequency.png` | Objection frequency chart |
| `sentiment_distribution.png` | Sentiment chart |
| `source_distribution.png` | Source distribution chart |

## Notebook

Google Colab notebook:

https://colab.research.google.com/drive/1k8qdUJIvSYC45XlLKsEomQbSdIAzEYoM?usp=sharing

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Regular Expressions
- Matplotlib
- Excel
- Hacker News API

## Limitations

- The dataset contains comments from only one platform.
- Keyword-based coding may miss context, sarcasm, or indirect objections.
- Sentiment classification is preliminary and may require further manual validation.
- The sample should not be considered representative of the wider population.

## AI Assistance

AI tools were used to assist with coding, analysis, documentation, and interpretation. Results were reviewed and corrected during the analysis process.

## Project Status

**Completed – Preliminary Public Comment Analysis**

The findings are intended for research and analysis purposes and should be treated as preliminary.
