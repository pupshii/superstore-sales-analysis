# Superstore Sales Analysis (Excel)

A sales KPI summary built in Excel from ~9,800 US retail orders (2015–2018).

![Dashboard](dashboard.png)

## Questions answered
- Which regions and categories drive sales?
- How do sales trend month to month?
- Where should the business focus next?

## Key insights
1. West is the largest region: $710k, about 31% of $2.26M total sales.
2. Technology is the top category: $827k, about 37% of sales.
3. East leads Technology ($263k) even though West leads overall.
4. South is the smallest region: $389k, about 17% of sales.

**Recommendation:** Study what drives East's Technology sales and test it in South.

## Data cleaning
Order dates were stored day-first but Excel read them month-first, so some dates had day and month swapped and others failed as text. I rebuilt them with a formula and checked the result: every order ships 0–7 days after it's placed.

![Date fix](date-fix.png)

## Skills used
Excel tables · XLOOKUP · SUMIFS/COUNTIFS · dynamic arrays (UNIQUE, FILTER, SORTBY, LET) · pivot tables · slicers · charts

## Files
- `superstore-sales-analysis.xlsx` — the workbook
- [Live view on OneDrive](PASTE-YOUR-SHARE-LINK) — interactive, no download needed

Data: Superstore sales dataset from Kaggle.
