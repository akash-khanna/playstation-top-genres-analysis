# PlayStation Game Genre Trends

Exploratory and explanatory data analysis project examining trends in **PlayStation game genre popularity** from **January 2021 to June 2025**. Data gathering methods - web-scraping and API usage.


## Overview

This project analyses monthly **PlayStation Store** download rankings to understand which **game genres** dominate downloads across regions (US/Canada and EU).
The workflow combines **web scraping**, **API integration**, and **data analysis** to produce insights on genre frequency and average ranking performance over time.


## Project Workflow

### 1. Data Collection
* **Dataset 1:** Top downloaded PS5 games from the *PlayStation Blog* (Jan 2021 – Jun 2025)
  * Scraped using `requests` and `BeautifulSoup`
  * Extracted ranking tables from each monthly blog post

* **Dataset 2:** Game genre metadata from the *RAWG Video Games Database API*
  * Queried for each title retrieved from Dataset 1

### 2. Data Cleaning & Preparation
* Normalised inconsistent table headers and game name formats
* Merged both datasets into a unified table
* Validated data integrity, handled missing or inconsistent genre values

### 3. Analysis
* Counted **genre frequencies** among top monthly downloads
* Calculated **average rank per genre** to measure relative performance
* Compared genre trends between **US/Canada** and **EU**


## Key Findings

* **Action** is the most common genre across all top downloads (Jan 2021 – Jun 2025).
* **Sports** games (e.g. FIFA, NBA) have the **lowest average rank**, meaning when they appear, they often rank near the top.
* Different genres dominate in **different ways** — Action for volume, Sports for top placement.


## Tools & Libraries

* **Python**
* `requests`, `BeautifulSoup` — web scraping
* `pandas` — data wrangling
* `matplotlib`, `seaborn` — data visualisation
* `json`, `re`, `time` — data processing


## Reflection

If extended further:

* Explore **genre trends over time** (e.g. rising/falling genres by year)
* Compare **regional preferences** between US/Canada and EU
* Analyse **genre co-occurrence** to uncover dependencies (e.g. Action + RPG hybrids)


## Files

* `playstation_top_genres.ipynb` — Full analysis notebook
* `data/` — Contains datasets - raw and cleaned


## Skills Demonstrated

* Web scraping & data collection from HTML
* API integration (RAWG)
* Data cleaning and wrangling
* Exploratory data analysis (EDA)
* Data storytelling & insight communication