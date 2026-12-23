# Public Objection Analysis Dashboard

**Organization:** eSetu Solutions Pvt. Ltd.  
**Project:** Public Objection Analysis  
**Status:** Draft – Preliminary Analysis

## 1. Project Overview

This project analyses public discussions about alternative numeral systems to identify recurring objections, sentiment patterns, and potential barriers to adoption.

## 2. Objectives

- Identify common objections to alternative numeral systems.
- Categorise comments using a defined coding framework.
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

## 5. Preliminary Observations

The initial automated coding identified these recurring themes:

| Objection category | Tags |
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
- Matplotlib
- Seaborn
- Excel
- GitHub

## 7. Limitations

- Data is currently from one platform.
- Discussions concern alternative numeral systems broadly, not exclusively Gole or base-100.
- Keyword-based classification may misinterpret context, sarcasm, or mixed opinions.
- Findings should not be generalised to the entire population.

## 8. AI Assistance Disclosure

AI assistance was used for workflow guidance, coding support, and preliminary analysis. Automated labels require human review before being treated as final findings.

## 9. Project Files

- `public_objection_comments_120.csv` – Selected comment dataset
- `Public_Objection_Dashboard.xlsx` – Excel dashboard
- `Public_Objection_Analysis_Brief.pdf` – Project brief
- `coding_scheme.csv` – Objection category definitions
- `charts/` – Dashboard visualisations

---

**Prepared as a draft analytical exercise for eSetu Solutions Pvt. Ltd.**
