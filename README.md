# CodeAlpha Task 2: Exploratory Data Analysis

Internship: CodeAlpha Data Analytics
Author: Odekunle Quadri Bolaji

## Objective
Explore the dataset of 1,000 books scraped in Task 1 to understand its structure, summarize prices and categories, and check whether star rating is related to price.

## Dataset
Scraped from [Books to Scrape](https://books.toscrape.com/): 1,000 books in 50 categories, with title, category, price (£) and star rating.

## Tools
Microsoft Excel (tables, formulas and pivot tables)

## What the workbook contains
| Sheet | Content |
|---|---|
| Books EDA | The dataset as an Excel table, with prices converted to numbers |
| PT | Pivot tables: books per category, average price per category, and price by star rating |
| Note | Summary statistics: average price £35.07, median £35.98, cheapest £10.00, most expensive £59.99, and the correlation between rating and price (0.028) |

## Key Findings
- Prices range from £10.00 to £59.99, with an average of £35.07 and a median of £35.98
- The number of books per category varies from 1 to 152, so averages for very small categories are not reliable
- The correlation between star rating and price is 0.028, which is close to zero: no meaningful link

## Data Issues
- Prices were stored as text with a £ sign and were converted to numbers
- The availability column ("In stock" for every book) carried no information and was removed
- "Default" and "Add a comment" are not real genres

## Planned Improvements
- Add the p-value and an outlier check to the Excel summary
- Exclude non-genre categories and categories with fewer than 10 books from the average price pivot

## Files
- `Books_EDA.xlsx`: Excel workbook with the data, pivot tables and summary
