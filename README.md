# Public Objection Analysis Dashboard

## Project Overview

This project analyses public comments discussing alternative numeral systems, including the Gole number system. The objective is to identify common objections, examine public sentiment, and present the findings through an Excel dashboard and visualisations.

## Dataset

- **Total comments collected:** 120
- **Relevant comments retained:** 115
- **Irrelevant comments excluded:** 5
- **Source platform:** Hacker News
- **Collection method:** Hacker News API
- **Source URLs and dates:** Recorded in the cleaned dataset.
- **Privacy:** Usernames and personally identifying information were excluded.

All 115 relevant comments came from Hacker News (100% of the relevant sample). The findings describe this sample only and are not representative of all public opinion.

## Methodology

The analysis followed these steps:

1. Collected 120 public comments using the Hacker News API.
2. Stored comment IDs, comment text, source URLs, and dates.
3. Removed usernames and personally identifying information.
4. Reviewed relevance and excluded 5 unrelated records.
5. Applied an eight-category objection coding framework (C1–C8).
6. Classified sentiment as Positive, Neutral, or Negative.
7. Calculated objection-tag frequencies and sentiment distribution.
8. Created charts and an Excel dashboard.
9. Prepared a one-page findings brief.

A comment could receive multiple objection codes when it expressed more than one objection.

## Coding Framework

Eight objection categories were used.

| Code | Category | Definition | Illustrative example (not a dataset quotation) |
|---|---|---|---|
| C1 | Learning curve | Difficult to learn or remember | People would need time to learn the new digits. |
| C2 | Standards | Existing decimal conventions are established | Decimal is already the standard everywhere. |
| C3 | Practicality | Limited real-world usefulness | I don't see where this would be useful. |
| C4 | Efficiency | Another base may be mathematically better | Another number base may be more convenient. |
| C5 | Readability | Symbols or digits may confuse users | The symbols could be difficult to distinguish. |
| C6 | Compatibility | Difficult to integrate with existing systems | Existing software would need to support it. |
| C7 | Evidence | Benefits are not sufficiently demonstrated | There is not enough evidence that it is better. |
| C8 | Adoption | Resistance to changing familiar habits | People are unlikely to change what they already use. |

The examples are explanatory illustrations, not direct quotations from collected comments. Detailed definitions are also available in `coding_scheme.csv`.

### Coding Rule

A comment can be relevant without expressing a specific objection covered by C1–C8. Such comments are retained with a blank `Objection_Codes` field. A blank field does not mean the comment is missing or automatically irrelevant.

## Sentiment Classification

Each relevant comment was assigned one of three sentiment labels:

- **Positive:** The comment expresses a favourable opinion.
- **Negative:** The comment expresses an unfavourable opinion.
- **Neutral:** The comment is informational, factual, mixed, or does not express a clear positive or negative opinion.

Sentiment classification used keyword-based rules. It is preliminary and may not fully capture context, sarcasm, or mixed opinions. It should not be interpreted as a definitive measurement of public sentiment.

## Final Results

The following results are based on the 115 relevant comments.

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

**Key observation:** Standards, compatibility, and readability were the three most frequently recorded objection categories.

Counts represent objection tags, not unique comments. Since a comment may receive multiple codes, the total number of objection tags can exceed the number of relevant comments.

### Top Three Findings

1. **Standards (C2 – 80 tags):** The most frequently recorded concern relates to established decimal conventions. This suggests that explanations should clearly address how an alternative numeral system relates to familiar decimal practices.

2. **Compatibility (C6 – 60 tags):** Comments raised concerns about integration with existing software, tools, formats, and systems. Practical demonstrations of compatibility would help address this concern.

3. **Readability (C5 – 30 tags):** Comments raised concerns about understanding and distinguishing unfamiliar symbols. Readability testing and clear visual examples could help evaluate this issue.

These recommendations are based on observed frequency. Practical severity was not independently measured.

### Sentiment Distribution

| Sentiment | Number of Comments |
|---|---:|
| Neutral | 77 |
| Positive | 27 |
| Negative | 11 |
| **Total** | **115** |

Neutral comments form the largest sentiment category in this sample.

### Source Distribution

All 115 relevant comments came from Hacker News.

- Hacker News: 115 comments (100%)

### Measurement Notes

- **120 records collected:** Measured from the collected dataset.
- **115 relevant comments:** Measured after relevance screening.
- **5 irrelevant records:** Calculated as 120 minus 115.
- **Objection frequencies:** Calculated from assigned objection tags.
- **Sentiment counts:** Calculated from the 115 relevant comments.
- **Source distribution:** Calculated from the source records.
- **Practical severity:** Not independently measured.

## Dashboard

The Excel dashboard contains five worksheets:

1. **Comments** – Relevant comment records and classifications.
2. **Objection_Frequency** – Frequency of each objection category.
3. **Sentiment** – Positive, Neutral, and Negative sentiment distribution.
4. **Source_Split** – Distribution of comments by source.
5. **Coding_Scheme** – Objection codes, categories, and definitions.

Three PNG chart exports are included:

- `objection_frequency.png`
- `sentiment_distribution.png`
- `source_distribution.png`

## Repository Files

| File | Description |
|---|---|
| `gole_final_cleaned_comments.csv` | All 120 collected records, including the Relevant flag. |
| `coding_scheme.csv` | Eight objection categories and their definitions. |
| `docs/Public_Objection_Dashboard.xlsx` | Excel dashboard with five worksheets. |
| `docs/Public_Objection_Analysis_Brief.pdf` | One-page findings brief. |
| `docs/objection_frequency.png` | Objection frequency chart. |
| `docs/sentiment_distribution.png` | Sentiment distribution chart. |
| `docs/source_distribution.png` | Source distribution chart. |
| `README.md` | Project description, methodology, results, and setup instructions. |
| `LICENSE` | MIT License. |

## Google Colab Notebook

[Open the Google Colab Notebook](https://colab.research.google.com/drive/1k8qdUJIvSYC45XlLKsEomQbSdIAzEYoM?usp=sharing)

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Regular Expressions (`re`)
- Matplotlib
- Openpyxl
- Microsoft Excel
- Hacker News API

## Gole Packages

No Gole packages or fonts were used in this project because the analysis focused on public comments and did not display or convert Gole numerals.

Therefore, no Gole package installation or Gole font attribution was required.

## Setup and Requirements

### Environment and Package Versions

| Requirement | Version |
|---|---|
| Python | 3.13.18 |
| Pandas | 2.2.3 |
| Matplotlib | 3.10.0 |
| Openpyxl | 3.1.5 |
| Platform | Google Colab |

### Install Required Packages

```bash
pip install pandas==2.2.3 matplotlib==3.10.0 openpyxl==3.1.5
```

### Run the Project

1. Open the Google Colab notebook using the link above.
2. Make the cleaned CSV dataset available in the Colab environment.
3. Run the notebook cells in sequence.
4. Review the cleaned dataset, objection frequencies, and sentiment results.
5. Generate the visualisations and Excel dashboard.

The Excel dashboard and PDF brief are included as final project outputs in the `docs/` folder.

## Limitations

- The dataset contains comments from only one platform, Hacker News.
- The sample is not representative of the wider population.
- Objection coding uses keyword-based classification and may miss context, sarcasm, or indirect objections.
- Sentiment classification is preliminary and may not capture complex or mixed opinions.
- Independent second-coder validation was not completed.
- Practical severity of objections was not independently measured.

The findings should therefore be interpreted as preliminary descriptive results.

## AI Assistance

AI tools assisted with Python coding, data analysis, documentation, and interpretation. The outputs were reviewed and corrected during the project.

## Project Status

**Completed – Preliminary Public Comment Analysis**

This project is intended for research and analysis purposes. It describes the collected sample and should not be interpreted as a population-level conclusion.

**DRAFT – Preliminary findings.**
