# Public Objection Analysis Dashboard

## Project Overview

This project analyses public comments discussing alternative numeral systems, including the Gole number system. The objective is to identify common objections, understand public sentiment, and present the findings through an Excel dashboard and visualisations.

## Dataset

- **Total comments collected:** 120
- **Relevant comments retained:** 115
- **Irrelevant comments excluded:** 5
- **Source platform:** Hacker News
- **Data collection method:** Hacker News API
- **Source URLs and dates:** Recorded in the cleaned dataset.
- **Privacy:** Usernames and personally identifying information were excluded.

The analysis uses comments from Hacker News only. Therefore, the findings represent this collected sample and should not be treated as representative of all public opinion.

## Methodology

The analysis followed these steps:

1. Collected 120 public comments using the Hacker News API.
2. Stored comment IDs, comment text, source URLs, and dates.
3. Removed usernames and personally identifying information.
4. Reviewed comment relevance and excluded 5 unrelated records.
5. Applied an eight-category objection coding framework (C1–C8).
6. Classified sentiment as Positive, Neutral, or Negative.
7. Calculated objection-tag frequencies and sentiment distribution.
8. Created charts and an Excel dashboard to present the results.
9. Prepared a one-page findings brief summarising the main observations.

Multiple objection codes could be assigned to one comment when it expressed more than one objection.

## Coding Framework

Eight objection categories were used:

| Code | Category | Definition |
|---|---|---|
| C1 | Learning curve | Difficult to learn or remember |
| C2 | Standards | Existing decimal conventions are established |
| C3 | Practicality | Limited real-world usefulness |
| C4 | Efficiency | Another base may be mathematically better |
| C5 | Readability | Symbols or digits may confuse users |
| C6 | Compatibility | Difficult to integrate with existing systems |
| C7 | Evidence | Benefits are not sufficiently demonstrated |
| C8 | Adoption | Resistance to changing familiar habits |

Detailed definitions are available in `coding_scheme.csv`.

### Coding Rule

A comment can be relevant to the discussion without expressing a specific objection covered by C1–C8. Such comments are retained with a blank `Objection_Codes` field. A blank field does not mean the comment is missing or automatically irrelevant.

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

Counts represent objection tags, not unique comments. A comment may receive multiple objection codes, so the total number of tags can exceed the number of relevant comments.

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

## Dashboard

The Excel dashboard contains five worksheets:

1. **Comments** – Relevant comment records and their classifications.
2. **Objection_Frequency** – Frequency of each objection category.
3. **Sentiment** – Positive, Neutral, and Negative sentiment distribution.
4. **Source_Split** – Distribution of comments by source.
5. **Coding_Scheme** – Objection codes, categories, and definitions.

Three PNG chart exports are also included:

- `objection_frequency.png`
- `sentiment_distribution.png`
- `source_distribution.png`

## Repository Files

| File | Description |
|---|---|
| `gole_final_cleaned_comments.csv` | All 120 collected records, including the Relevant flag; 115 retained and 5 excluded. |
| `coding_scheme.csv` | Eight objection categories and their definitions. |
| `Public_Objection_Dashboard.xlsx` | Excel dashboard with five worksheets and three charts. |
| `Public_Objection_Analysis_Brief.pdf` | One-page summary of the main findings. |
| `objection_frequency.png` | Objection frequency chart. |
| `sentiment_distribution.png` | Sentiment distribution chart. |
| `source_distribution.png` | Source distribution chart. |
| `README.md` | Project description, methodology, results, and setup instructions. |
| `LICENSE` | MIT License. |

## Google Colab Notebook

The analysis notebook is available here:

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

Run the following command if the packages are not already installed:

```bash
pip install pandas==2.2.3 matplotlib==3.10.0 openpyxl==3.1.5
```

### Run the Project

1. Open the Google Colab notebook using the link above.
2. Ensure the cleaned CSV dataset is available in the Colab environment.
3. Run the notebook cells in sequence.
4. Review the cleaned dataset, objection frequencies, and sentiment results.
5. Generate the visualisations and Excel dashboard.

The Excel dashboard and PDF brief are provided in this repository as final project outputs.

## Limitations

- The dataset contains comments from only one platform, Hacker News.
- The sample is not representative of the wider population.
- Objection coding uses keyword-based classification and may miss context, sarcasm, or indirect objections.
- Sentiment classification is preliminary and may not capture complex or mixed opinions.
- Independent second-coder validation was not completed; the coding framework would benefit from further validation.
- Practical severity of objections was not independently measured.

The findings should therefore be interpreted as preliminary descriptive results.

## AI Assistance

AI tools were used to assist with Python coding, data analysis, documentation, and interpretation. The outputs were reviewed and corrected during the project.

## Project Status

**Completed – Preliminary Public Comment Analysis**

The findings are intended for research and analysis purposes. They describe the collected sample and should not be interpreted as population-level conclusions.
