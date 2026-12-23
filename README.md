# E-Commerce Price & Stock Scraper

A Python-based web scraping tool that collects product titles, prices, stock availability, and page indexes across multiple catalog pages and exports the results into a clean Excel spreadsheet.

## Key Features
- **Multi-Page Crawling:** Iterates through all 50 catalog pages (`1,000` items) automatically.
- **Structured Data Extraction:** Parses HTML elements using `BeautifulSoup` to capture page number, product title, price, and stock status.
- **Excel Export:** Generates a ready-to-share `all_product_prices.xlsx` report via `pandas` and `openpyxl`.
- **Progress Tracking:** Prints live page-by-page extraction progress in the terminal.

## Tech Stack
- **Language:** Python 3
- **HTTP Requests:** `requests`
- **HTML Parsing:** `BeautifulSoup4` (`bs4`)
- **Data Processing & Export:** `pandas`, `openpyxl`

## Demo Video
<img width="1366" height="768" alt="screenshot png" src="https://github.com/user-attachments/assets/31eb4403-7b6e-4f5c-8b08-c53751c29846" />


https://github.com/user-attachments/assets/55a8231d-6ef2-44a6-b326-aa8bcb6b303e



