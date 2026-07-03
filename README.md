# Web_Scrapping

## 📌 Project Overview
A dynamic labor market analytics tool that scrapes data science and analytics job descriptions across online platforms. By cross-referencing requested technical skill sets with offered salary tiers, this tool provides clear, data-driven career market intelligence.

## 🛠️ Tech Stack & Core Skills
* **Language:** Python
* **Libraries:** `BeautifulSoup`, `requests`, `pandas`, `numpy`, `re`
* **Core Competencies:** Web Scraping, Automated Data Extraction, Text Feature Parsing, Labor Market Analytics

## 🏗️ System Workflow
1. **Targeted Extraction:** Automated scrapers loop through targeted job boards to extract job titles, company names, location data, salary ranges, and raw descriptions.
2. **Text Feature Processing:** Custom Regex rules parse dense paragraphs of text to search for specific keyword tokens (e.g., *Python, SQL, AWS, Tableau, Power BI*).
3. **Normalization:** Standardizes highly fragmented compensation data (converting hourly, monthly, or text-based salary statements into uniform annual brackets).

## 📊 Key Analytical Deliverables
* **The Skill Demand Curve:** Visualizations mapping which software skills appear most frequently in senior vs. junior roles.
* **Premium Skill Drivers:** Identifying which combination of tech stacks correlates with the highest salary tiers.
