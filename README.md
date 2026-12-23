# Elvvo Pathways: data analysis tasks

Three Python projects from my Elvvo Pathways internship: customer segmentation, exploratory analysis and web scraping.

| Project | Question | Result |
|---|---|---|
| [Customer segmentation](customer_segmentation.ipynb) | Which customers are loyal, and which are slipping away? | 4,338 customers sorted into 9 RFM segments |
| [Titanic survival analysis](Titanic_Analysis/Titanic_Analysis_.ipynb) | Who was more likely to survive? | 74% of women survived, against 19% of men |
| [Wuzzuf job scraper](Web_Scraping/wuzzuf_job_scraping.ipynb) | What AI jobs are listed on Wuzzuf? | 15 listings with title, company, location and workplace |

## Customer segmentation

Cleans the Online Retail dataset (541,909 rows), removes cancelled invoices and rows with no customer ID, then scores each customer from 1 to 5 on recency, frequency and monetary value. Segments are assigned from the recency and frequency scores.

| Segment | Customers |
|---|---:|
| Hibernating | 1,071 |
| Loyal Customers | 752 |
| Champions | 684 |
| At Risk | 593 |
| Need Attention | 390 |
| About to Sleep | 352 |
| Promising | 312 |
| Loyal But Inactive | 121 |
| Can't Lose Them | 63 |

## Titanic survival analysis

Fills missing ages and ports, then compares survival by sex, class, port, age and fare. First-class passengers survived at 63%, third-class at 24%. More detail is in the [project README](Titanic_Analysis/README.md).

## Wuzzuf job scraper

Requests a Wuzzuf search page for AI jobs, parses it with BeautifulSoup and builds a pandas DataFrame. It reads one results page, and it depends on Wuzzuf's current CSS class names, so it needs updating when the site changes.

## Run it

```bash
pip install pandas numpy matplotlib seaborn openpyxl requests beautifulsoup4 lxml kagglehub jupyter
jupyter notebook
```

- **Segmentation:** put `Online Retail.xlsx` next to the notebook and skip the Google Colab upload cell. The file is not included here.
- **Titanic:** the notebook downloads the dataset from Kaggle.
