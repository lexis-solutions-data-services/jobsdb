## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.7` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `jobsdb` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


# JobsDB Scraper Actor

![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/jobsdb.png)

🔎 **What is the JobsDB Scraper Actor?**

The JobsDB Scraper Actor is a web scraping tool designed to collect job listings from JobsDB across multiple regions (Hong Kong, Singapore, and Thailand). Using a set of predefined filters, the actor extracts detailed job information and aggregates it efficiently.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-kCKuoE3Goq9pNqvdF-jnhzPfzukA-jobsdb-icon-filled-256.png" alt="Jobsdb.com Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/jobsdb" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


🧾 **What Data Can the JobsDB Scraper Actor Extract?**

The actor extracts the following data from JobsDB search results:

- **Job ID**
- **Title**
- **Company**
- **Location**
- **Salary**
- **Job Type**
- **Posted Date**
- **Description**
- **Source**
- **URL**

💼 **What Use Cases Does the JobsDB Scraper Actor Support?**

The JobsDB Scraper Actor is perfect for:

- **Job Aggregation Services:** Combine job listings from different regions into a single, up-to-date database.
- **Market Research:** Analyze job trends, salary benchmarks, and industry demands across Asia.
- **Recruitment Intelligence:** Gain insights into competitors’ hiring patterns and job requirements.
- **HR and Talent Acquisition:** Streamline recruitment processes with programmatic access to fresh job data.
- **Custom Data Extraction:** Build tailored dashboards, reports, and analysis tools for labor market research.

📖 **How to Use the JobsDB Scraper Actor**

1. **Create a Free Apify Account:** Sign up on the Apify platform.
2. **Open the JobsDB Scraper Actor:** Navigate to your actor’s page.
3. **Input Your Query:** Provide a search term or filters such as location, date range, salary range, and job type.
4. **Start the Run:** Click "Start" to launch the scraping process.
5. **Download Your Results:** Access the data in JSON, CSV, or via the Apify API.

📥 **Input**

You can run the actor by providing either a search URL or using filter inputs. Example parameters:

- **Search Query:** A keyword for job titles (e.g., "software engineer")
- **Location:** Specify the region (e.g., "Hong Kong")
- **Date Range:** Filter by days (e.g., "7")
- **Salary Range:** Set minimum and maximum values (e.g., "20000" to "50000")
- **Salary Type:** Choose from monthly, annual, or hourly
- **Job Type:** Select full-time, part-time, contract, or casual
- **Maximum Items:** Limit the number of jobs to scrape (use 0 for unlimited)

Example Input:
```json
{
  "keyword": "software engineer",
  "location": "Hong Kong",
  "daterange": "7",
  "minsalaryrange": "20000",
  "maxsalaryrange": "50000",
  "salarytype": "monthly",
  "jobType": "full-time",
  "maxJobs": 100
}
```
📤 Output

The results are stored in the default dataset associated with the actor. Each job listing includes:
```json
{
  "jobId": "123456",
  "title": "Software Engineer",
  "company": "TechCorp",
  "location": "Hong Kong",
  "salary": "30000 - 50000",
  "jobType": "Full-time",
  "postedDate": "2025-04-05",
  "description": "Job description details...",
  "source": "JobsDB",
  "url": "https://jobsdb.com/job/123456"
}
```

## How Many Results Can I Scrape?

The actor supports an infinite scroll pagination mechanism. This means it continuously fetches new job listings until it either reaches the last available result or fulfills the maximum number specified in the input.

## Need to scrape other job boards in Europe?

- UK 🇬🇧

  - [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper)

- France 🇫🇷

  - [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper)

- Germany 🇩🇪

  - [Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper)

- Netherlands 🇳🇱

  - [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper)

- Sweden 🇸🇪

  - [Arbetsformedlingen Scraper](https://apify.com/lexis-solutions/arbetsformedlingen-se-scraper)


### FAQ

**Is Scraping JobsDB Legal?**
The JobsDB Scraper Actor only retrieves public data that is openly available on JobsDB. We recommend reviewing JobsDB’s Terms of Service before running the actor.

**Who Should Use This Actor?**
This tool is ideal for developers, data analysts, and recruitment professionals who need up-to-date job data from multiple regions.

**How Fast is the Scraper?**
Designed for efficiency, the actor includes built-in delays to prevent overloading target servers while maintaining quick data retrieval.

👀 **p.s.**
For custom extensions, feature requests, or support, please contact the actor maintainer via email or LinkedIn.

Happy Scraping!
