# 🖋️ Web Quotes Scraper

A Python-based utility that extracts inspirational quotes and their authors from [Quotes to Scrape](https://quotes.toscrape.com). This project demonstrates core web scraping techniques, including HTTP requests, HTML parsing, and structured data export.

## ✨ Features
* **Automated Extraction:** Scrapes the main page to gather all available quote text and author names.
* **Structured Data:** Organizes raw HTML into a Python list of dictionaries for clean processing.
* **CSV Export:** Automatically generates a `quotes.csv` file with proper UTF-8 encoding to handle special characters.
* **Terminal Feedback:** Provides real-time status updates and a success summary upon completion.

---

## 🛠️ Technical Stack
* **Python 3.x**
* **Requests:** For handling HTTP GET requests.
* **BeautifulSoup4:** For navigating and searching the HTML tree.
* **CSV Module:** For persistent data storage.

---

## 📋 Installation and Setup

1. Install the tools: `pip install requests beautifulsoup4`
2. Run the script: `quote_scraper.py`
3. Check the CSV file for the results (See quotes_example.csv if curious)
