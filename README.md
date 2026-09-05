# Job Portal Web Scrapping

## Overview
A small scraper that pulls open data-related job postings from AngelList's Lever-hosted listings page and parses each one into structured fields.
 
## What it does
- Scrapes job category, title, location, work type, and commitment/shift from AngelList's job board using BeautifulSoup
- Structures the results into a Pandas DataFrame
- Filters and charts postings by salary range and by remote/on-site type

## What it's built on right now — and its main limitation 
AngelList doesn't publish salary figures on this listings page, so the current notebook fills the `Job Salary` column with **randomly generated placeholder values** (`random.randint(30000, 400000)`) rather than real compensation data. That's flagged directly in the code with a comment explaining why. It means the salary-vs-skill charts in this version are a working demo of the pipeline and chart logic, not a real compensation analysis — I'm not treating the "premium skill" conclusions as valid until that's fixed.
 
## Next steps to make this a real compensation analysis
- Swap in a source that actually publishes salary ranges (e.g., listings that include pay bands, or a source like Levels.fyi / Glassdoor where permitted) instead of AngelList's Lever page
- Scrape more than one job board so the sample isn't limited to a single company's listings
- Use regex/NLP on the job description text to extract requested skills (Python, SQL, AWS, Tableau, etc.) and only then correlate skill mentions with real salary data

## Tools
Python, BeautifulSoup, requests, Pandas, Matplotlib.
