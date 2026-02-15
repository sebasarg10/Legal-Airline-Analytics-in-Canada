# Legal Airline Analytics in Canada

Web Scraping, Text Analytics & Classification of Canadian Transportation Agency (CTA) Decisions.

## Overview

This project scrapes 590 CTA rulings for 13 Canadian airlines, applies text analytics (keyword lexicon classification, LDA topic modelling, MDS visualisation), and trains a logistic regression model to predict whether an airline will lose a complaint ruling.

## Files

| File | Description |
|------|-------------|
| `cta_decisions_analysis.ipynb` | Main Jupyter notebook with the full pipeline |
| `CTA_Project_WriteUp.docx` | 3-5 page project write-up (Word) |
| `CTA_Project_WriteUp.pdf` | Project write-up (PDF) |
| `data/processed/cta_airline_decisions_analysis.csv` | Final analysis dataset (590 decisions) |
| `data/raw/cta_decisions.jsonl` | Raw scraped data |

## Key Findings

- 590 decisions analysed across 13 airlines
- 66% of complaints are dismissed; 15% result in an order to pay
- Median compensation when ordered to pay: $686
- Logistic regression identifies which complaint characteristics predict airline losses

## Tools

Python, requests, BeautifulSoup, pandas, NLTK, scikit-learn (LDA, MDS, Logistic Regression), matplotlib, seaborn
