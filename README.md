# Nepal Corporate Training Research – Company Web Scraper

A reusable, Python-based web scraper that collects publicly available information from selected Nepal-based company websites and organizes it into a compact Excel workbook for corporate training research and preliminary lead analysis.

The notebook is designed to help identify possible training needs from public website content, find publicly listed contact details, and keep source URLs available for manual review.

## Project Overview

The scraper visits a list of company websites, checks whether crawling is permitted by each site's `robots.txt`, and collects a limited number of relevant pages from the same domain.

It extracts:
- Company and webpage metadata, including page titles, descriptions, and headings.
- Public email and phone number candidates.
- Text evidence matching predefined corporate training and business-growth keywords.
- Source URLs so findings can be checked manually.

The results are consolidated into three sheets in one Excel workbook.

## Features

- **Reusable company list:** Add or remove companies by editing the company ID, name, and website.
- **Same-domain crawling:** Follows relevant internal links only.
- **Robots.txt check:** Checks crawling permissions before visiting pages. If `robots.txt` cannot be verified, the company crawl is skipped.
- **Polite request handling:** Uses request timeouts, retry handling, and a delay between page requests.
- **Metadata extraction:** Collects page title, meta description, main heading, and page headings.
- **Contact discovery:** Finds publicly visible email and phone candidates, including `mailto:` and `tel:` links.
- **Training-need signals:** Searches page text for predefined keywords and groups matches into training categories.
- **Compact Excel output:** Consolidates results by company instead of exporting every page-level record.

## Tools and Libraries

- Python
- Jupyter Notebook
- `requests` – HTTP requests
- `BeautifulSoup4` – HTML parsing and text extraction
- `pandas` – data cleaning and consolidation
- `openpyxl` – Excel workbook export
- Python standard libraries: `re`, `time`, `urllib`, `collections`, and `datetime`

## Project File

```text
Company_web_scraper.ipynb
```

The notebook contains the complete workflow, from installing dependencies and configuring companies to running the crawler, previewing the results, and exporting the workbook.

## Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install the required libraries

Run this command in a terminal or in a Jupyter Notebook cell:

```bash
pip install requests beautifulsoup4 pandas openpyxl
```

### 3. Open the notebook

Start Jupyter:

```bash
jupyter notebook
```

Open `Company_web_scraper.ipynb`.

## Configuration

In **Step 3 – Company list and settings**, update `companies_to_research` with the companies you want to research.

Example:

```python
companies_to_research = [
    {
        "company_id": "C001",
        "company_name": "Example Company",
        "website": "https://www.example.com/"
    }
]
```

Each company should have a unique ID and a valid website URL.

The current notebook settings are:

| Setting | Current value | Purpose |
|---|---:|---|
| `MAX_PAGES_PER_COMPANY` | `4` | Maximum number of pages to collect per company |
| `REQUEST_DELAY_SECONDS` | `1.5` | Delay between page requests |
| `REQUEST_TIMEOUT_SECONDS` | `20` | Maximum wait time for a request |
| `MAX_TEXT_EXCERPT_CHARS` | `700` | Maximum length of the stored page text excerpt |

You can adjust these values in the configuration section of the notebook.

## Training Signal Categories

The scraper searches for keywords in the following categories:

| Category | Example keywords |
|---|---|
| Data & AI | Data analyst, data analytics, Power BI, Python, SQL, machine learning, generative AI |
| Digital / Cybersecurity | Digital transformation, digital banking, cybersecurity, cloud computing, automation |
| Sales & Customer Service | Sales training, relationship manager, customer service, customer experience |
| Leadership & Management | Leadership, management development, project management, Agile, Scrum |
| HR & Professional Development | Learning and development, employee development, capacity building |
| Hiring / Growth Signals | Careers, vacancies, recruitment, hiring, expansion, new branch, growth |

These keyword matches are indicators for further research. They do not confirm that a company has an actual training requirement.

## How to Run

Execute the notebook cells in order:

1. Install the required packages.
2. Import the libraries.
3. Configure the company list and crawl settings.
4. Define the helper functions.
5. Define the reusable crawler.
6. Run the scraper across the company list.
7. Preview the consolidated results.
8. Export the Excel workbook.

The notebook continues to the next company if an individual company crawl fails.

## Output

After the final cell runs, the notebook creates:

```text
nepal_corporate_training_research.xlsx
```

The workbook contains three sheets:

### 1. Companies

One row per company, including:
- Company ID and name
- Website
- Homepage title and description
- Number of pages checked
- Crawl status and notes

### 2. Contacts

One summarized row per company, including:
- Public email candidates
- Public phone candidates
- Source pages
- Verification status

Contact details are candidates extracted from public pages and must be manually checked before use.

### 3. Lead Analysis

One summarized row per company, including:
- Possible training-need categories
- Up to two evidence snippets
- Source URLs
- Suggested training field for manual completion
- Lead score field
- Priority field

The current notebook does not calculate a numeric lead score. The workbook marks the score as **Not scored** and the priority as **Needs review** so a person can assess the evidence.

## Important Limitations

- The scraper only checks a limited number of pages per company, so it may not find all relevant information.
- Websites may block automated requests, change their page structure, or return content that the scraper cannot parse.
- JavaScript-rendered content may not be available in the HTML retrieved by `requests`.
- Email and phone extraction can produce incomplete results or false positives.
- Keyword matches are preliminary signals, not proof of a company's training needs.
- The scraper does not verify contact details, make business decisions, or assign a numeric lead score.
- Results should be reviewed against the linked source pages before contacting a company.

## Responsible Use

Use the scraper only for legitimate research. Check each website's `robots.txt`, terms of use, and applicable laws before collecting information. Keep request volumes low, respect access restrictions, and do not use collected contact details for unsolicited or otherwise inappropriate outreach.

The notebook skips a company when its `robots.txt` file cannot be verified. A missing `robots.txt` file is treated separately; it is not a substitute for checking the website's terms or applicable requirements.

## Future Improvements

Possible next steps include:
- Add more companies and refine the page-selection keywords.
- Improve phone and email validation.
- Add configurable training keyword lists.
- Add a manual review workflow for evidence and contact details.
- Develop a transparent, documented lead-scoring method.
- Add tests and structured logging for more reliable runs.

## Disclaimer

This project is an educational research tool. It collects publicly accessible website content and produces preliminary research indicators. It does not guarantee completeness, accuracy, or the existence of a training opportunity. Always verify findings from the original source before taking action.
