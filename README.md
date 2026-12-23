# Public Objection Analysis Dashboard

**Organization:** eSetu Solutions Pvt. Ltd.  
**Project:** Public Objection Analysis

## 1. Project Overview

This project analyses public discussions about alternative numeral systems to identify recurring objections, sentiment patterns, and potential barriers to adoption.

## 2. Objectives

- Identify common objections to alternative numeral systems.
- Categorise public comments using a defined coding framework.
- Examine preliminary sentiment patterns.
- Present findings through an Excel dashboard and visualisations.

## 3. Data Collection

- **Platform:** Hacker News
- **Records selected:** 120
- **Collection method:** Public Hacker News API
- **Data fields:** Comment ID, comment text, source, source URL, date, objection codes, and sentiment.

Comments were collected using keyword-based filtering. The selected sample is not representative of all public opinion.

## 4. Methodology

1. Retrieved public comments using the Hacker News API.
2. Filtered comments using relevant keywords.
3. Selected 120 comments for analysis.
4. Applied preliminary objection categories using Python-based keyword rules.
5. Assigned preliminary sentiment labels.
6. Calculated objection-tag frequencies and sentiment distributions.
7. Created charts and an Excel dashboard.

Multiple objection categories may be assigned to a single comment.

## 5. Coding Framework

| Code | Objection Category | Definition |
|---|---|---|
| C1 | Learning curve | Difficult to learn or remember |
| C2 | Standards | Existing decimal conventions are established |
| C3 | Practicality | Limited real-world usefulness |
| C4 | Efficiency | Another base may be mathematically better |
| C5 | Readability | Symbols or digits may confuse users |
| C6 | Compatibility | Difficult to integrate with existing systems |
| C7 | Evidence | Benefits are not sufficiently demonstrated |
| C8 | Adoption | Resistance to changing familiar habits |

## 6. Preliminary Findings

The initial automated coding identified the following objection-tag frequencies:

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

**Important:** These values represent objection tags, not unique comments. Multiple tags may apply to one comment. They are preliminary automated results and require manual validation.

## 7. Dashboard and Visualisations

The Excel dashboard presents:

- Public objection frequency
- Sentiment distribution
- Source distribution

Individual chart images are also included in the repository.

## 8. Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Microsoft Excel
- GitHub

## 9. Repository Structure

```text
gole-DataAnalytics-public-objection-analysis-dashboard/
│
├── README.md
├── LICENSE
├── public_objection_comments_120.csv
├── coding_scheme.csv
├── Public_Objection_Dashboard.xlsx
├── Public_Objection_Analysis_Brief.pdf
├── objection_frequency.png
├── sentiment_distribution.png
├── source_distribution.png
```

## 10. Setup and Requirements

The analysis was developed using Google Colab.

Required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

To reproduce the analysis:

1. Open Google Colab.
2. Upload the analysis notebook or recreate the analysis using the documented methodology.
3. Install the required libraries.
4. Load the comment dataset.
5. Run the analysis and visualisation steps.

## 11. Limitations

- Data is currently collected from one platform.
- Discussions concern alternative numeral systems broadly, not exclusively Gole or base-100.
- Keyword-based classification may misinterpret context, sarcasm, or mixed opinions.
- The selected sample may contain discussions that are only indirectly related to the research topic.
- Findings should not be generalised to the entire population.
- Manual validation is required before treating the preliminary labels as final results.

## 12. AI Assistance Disclosure

AI assistance was used for workflow guidance, coding support, and preliminary analysis. Automated keyword-based classification was used for initial objection and sentiment labelling. Human review is required to validate the results.

## 13. Project Deliverables

- Anonymised public comment dataset (CSV)
- Objection coding scheme (CSV)
- Excel dashboard
- Three dashboard visualisations (PNG)
- One-page project brief (PDF)
- Project documentation (README)

---

**Prepared as an analytical project for eSetu Solutions Pvt. Ltd.**
