# Public Objection Analysis Dashboard

**Organization:** eSetu Solutions Pvt. Ltd.  
**Project:** Public Objection Analysis

## 1. Project Overview

This project analyses public discussions about alternative numeral systems to identify recurring objections, sentiment patterns, and potential barriers to adoption.

## 2. Objectives

- Identify common objections to alternative numeral systems.
- Categorise public comments using a defined coding framework.
- Examine preliminary sentiment patterns.
- Present findings through an Excel dashboard.

## 3. Data Collection

- **Platform:** Hacker News
- **Records selected:** 120
- **Collection method:** Public Hacker News API
- **Fields:** Comment ID, comment text, source, source URL, date, objection codes, and sentiment.

The sample was selected using keyword-based filtering. It is not a representative sample of all public opinion.

## 4. Methodology

1. Retrieved public comments using Python.
2. Filtered comments using relevant keywords.
3. Applied preliminary objection categories using keyword-based rules.
4. Assigned preliminary sentiment labels.
5. Analysed objection frequencies and sentiment distributions.
6. Created visualisations using Python and Excel.

### Objection Coding Framework

| Code | Category | Description |
|---|---|---|
| C1 | Learning curve | Difficulty in learning or remembering |
| C2 | Standards | Existing decimal conventions are established |
| C3 | Practicality | Limited real-world usefulness |
| C4 | Efficiency | Mathematical efficiency of alternative bases |
| C5 | Readability | Symbols or digits may confuse users |
| C6 | Compatibility | Difficulty integrating with existing systems |
| C7 | Evidence | Benefits are not sufficiently demonstrated |
| C8 | Adoption | Resistance to changing familiar habits |

Multiple objection categories may apply to one comment.

## 5. Preliminary Observations

The initial automated coding identified these recurring themes:

| Objection Category | Tags |
|---|---:|
| Standards (C2) | 82 |
| Compatibility (C6) | 59 |
| Readability (C5) | 37 |
| Efficiency (C4) | 22 |
| Evidence (C7) | 11 |
| Adoption (C8) | 11 |
| Learning curve (C1) | 10 |
| Practicality (C3) | 9 |

*Counts represent tags, not unique comments. Multiple categories may apply to one comment. These are preliminary automated results requiring manual validation.*

## 6. Tools Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Microsoft Excel
- GitHub

## 7. Setup and Requirements

The analysis was developed using Google Colab and Python.

### Required Libraries

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

### Project Files

The repository contains the following deliverables:

- `public_objection_comments_120.csv` – Selected public comment dataset
- `coding_scheme.csv` – Objection category definitions
- `Public_Objection_Dashboard.xlsx` – Excel dashboard and analysis
- `Public_Objection_Analysis_Brief.pdf` – Project summary
- `objection_frequency.png` – Objection frequency chart
- `sentiment_distribution.png` – Sentiment distribution chart
- `source_distribution.png` – Source distribution chart
- `LICENSE` – MIT License

The analysis notebook was developed in Google Colab and is not included in this repository.

## 8. Limitations

- Data is currently from one platform.
- Discussions concern alternative numeral systems broadly, not exclusively Gole or base-100.
- Keyword-based classification may misinterpret context, sarcasm, or mixed opinions.
- Sentiment labels are preliminary and require manual validation.
- Findings should not be generalised to the entire population.

## 9. AI Assistance Disclosure

AI assistance was used for workflow guidance, coding support, and preliminary analysis.
