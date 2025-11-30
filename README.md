📌 Data Analyst Job Scraper Using Python

A simple and efficient web scraping project built using Python to collect Data Analyst job postings from the web.
It extracts key job details and stores them in a structured CSV file, making it useful for analysis, dashboards, or automation.

🎯 Aim

To build a Python-based web scraper that:

Fetches Data Analyst job postings from a public website/API

Extracts relevant information such as:
✔ Job Title
✔ Company Name
✔ Location
✔ Skills
✔ Experience
✔ Salary (if available)

Stores the extracted data in a clean CSV file

Helps users analyze job trends easily

🛠️ Technologies Used

Python 3

Requests (to call API / fetch webpage data)

BeautifulSoup (if scraping HTML)

JSON (for processing API responses)

Pandas (to store scraped data in CSV)

📂 Project Structure
📁 Data Analyst Job Scraper Using Python
│
├── scraper.ipynb            # Main Jupyter Notebook with all code
├── jobs.csv                 # Output file containing scraped job data
├── README.md                # Project Documentation

🚀 How It Works

Send a GET request to the job listing API / webpage

Parse the JSON / HTML response

Extract job details from each listing

Store all results in a Pandas DataFrame

Save the cleaned data as jobs.csv

📜 Features

Works using public JSON API (no JavaScript required)

Handles missing/empty fields safely

Automatically saves clean & structured data

Beginner-friendly implementation

Can be extended to other job roles easily

📊 Sample Output Fields

The CSV contains:

Job Title

Company Name

Location

Experience

Skills Required

Job Description

URL

Posted Date

Future Improvements

Add pagination support

Add selenium-based dynamic scraping

Visualize job trends using Matplotlib/Power BI

Deploy as real-time scraper using Flask API

🤝 Contribute

Pull requests are welcome. For major changes, open an issue first to discuss what you’d like to change.
