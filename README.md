# Indeed & Glassdoor Jobs Scraper - Full Descriptions, Salaries

Indeed (62 countries) and Glassdoor job listings by keyword and location: title, company, salary, posted date, job type, remote flag, links and the FULL description in the same run, plus company rating and logo. Both sites in one run, a job posted on both comes once. No login, no start fee.

**[Run it on Apify](https://apify.com/pomlabs/indeed-jobs-scraper?utm_source=github&utm_medium=readme&utm_campaign=indeed-jobs-scraper)**: no install, free credit on a new Apify account.

Get **Indeed job listings** by keyword, by **Indeed link** (any search or job page) or by **job key** from **62 Indeed sites** (indeed.com, br.indeed.com, uk.indeed.com, de.indeed.com, in.indeed.com...) as clean JSON, and **Glassdoor jobs** in the same format with one switch (`sources`). Each job comes with the title, company, location, salary, posted date, job type, experience level, remote / hybrid flags, Indeed Apply flag, the employer's own apply link, the **full description in the same run**, benefits, shifts, schedules, education, licenses and skills split by kind, plus the company's rating, size, revenue, CEO, address, website, social links and logo.

Optional: the **company's contacts** read from its own website (e-mails, recruiter e-mails, phones, careers page), the **search page signals** (sponsored jobs and their position, hires needed, apply starts, required vs preferred requirements, working hours), a **resume match score**, **monitoring** (only jobs you have not received before) and a free **market summary** per search (salary percentiles, remote share, top companies, benefits and skills).

**No login, no cookies, no start fee. You pay only for jobs delivered.** Searches with no jobs are listed with the reason and never charged.

## Why this one

- **Indeed and Glassdoor in one run:** pick Indeed, Glassdoor or both. Glassdoor jobs come in the same columns, plus the salary range (employer-provided or Glassdoor's estimate), Easy Apply, the company's Glassdoor rating, skills and the full description. A job posted on both sites comes once.
- **Full description included**, at no extra cost and no extra wait: it comes in the same request as the list.
- **More jobs per keyword:** Indeed stops each search at a few hundred jobs. With "Get more jobs per keyword" on (default), the Actor repeats the search with other filters (posted in the last 1/3/7/14 days, each job type) and merges the results without duplicates. In our test, `nurse` in the whole US went from 429 jobs to 2,000+ distinct jobs (4,441 were available).
- **Every Indeed filter:** experience level, remote or hybrid, 11 job types (seasonal, freelance, commission, per diem / PRN, gig included), minimum yearly salary, posted by the employer only, Indeed Apply only or company-site apply only, posted within N days, radius. Or paste an Indeed search link with the filters you set on the site.
- **Look up known jobs:** paste job keys or job links (active or expired) and get the full data, 50 keys per API call.
- **Leads, not only jobs:** one job per company (`uniqueCompanies`), company CEO, phone, address, revenue and website, and the e-mails found on the company's site (`includeContacts`, charged only when an e-mail is found) or in the job description (free, `emailsInDescription`).
- **For job seekers:** `resumeKeywords` scores each job against your skills (0-100) and lists what you match and what you miss; `strictMatch` drops jobs that do not contain your keyword.
- **Monitoring:** `onlyNewJobs` with a monitor name skips every job already delivered in earlier runs. Schedule it and get only new postings.
- **Market summary (free):** `includeSummary` adds one row per search with salary p25 / median / p75 per year by currency, remote, hybrid and Indeed Apply share, levels, top companies, places, benefits and skills.
- **No start fee:** a run of 20 jobs costs 20 jobs.
- **Fast:** 250 jobs in about 4 seconds; 2,000 jobs in about 30 seconds (our tests).

## What you get

For each job:
- Job ID (`jk`), title, normalized title, company (as on the job card), Indeed company page name
- Location as shown, city, state, country, postcode, latitude and longitude
- Salary as text (`$150,000 - $200,000 a year`, `R$ 4.000 – R$ 4.600 por mês`) and parsed: min, max, period, currency, and whether it is Indeed's estimate
- Date posted by the employer and date the job appeared on Indeed (UTC)
- Job types (full-time, part-time, contract, temporary, internship, permanent, per-diem), remote and hybrid flags
- Indeed job link and the employer's apply link
- 300-character snippet, full description as text, and optionally as HTML
- Skills, requirements and benefits tags (`attributes`), occupation categories
- Company rating and review count, logo, website, industry, size and revenue (when Indeed has them)
- Experience level (`entry`, `mid`, `senior`), workplace (`remote`, `hybrid`), Indeed Apply (`isEasyApply`), urgent hire and high-volume hiring flags, repost and latest-post flags, job reference number, job source (e.g. usajobs.gov), expiration date, street address
- `benefits`, `shifts`, `schedules`, `education`, `licenses` and `skillsAndRequirements`: Indeed's tags split by kind
- Company id and tier, CEO name and photo, addresses, short description, phone, header image, Facebook / X / Instagram links (when Indeed has them)
- `emailsInDescription`: e-mail addresses written in the job text
- With `includeContacts`: `contacts` with the company site's e-mails, recruiter e-mails, phones, careers page, social links and online payment processors
- With `includeHiringSignals`: `isSponsored`, `searchIndex`, `hiresNeeded`, `employerResponsive`, `applyStarts`, `workingHours`, `requirements` (with required / preferred), `rankedBenefits`, `isNewJob`, `isNoResumeJob`, `hiringEvent`, `openInterviews`, `postedAgo`
- With `includeSimilarJobs`: the jobs behind Indeed's "View similar jobs" link (same title, same employer, other places), right after the job they belong to, with `similarTo` (that job's key); the job itself gets `similarJobsLink` and `similarJobsFound`
- With `includeCompanyDetails`: `companyFounded`, `companyRevenue`, `companyType`, `companyHeadquarters`, `companySize`, `companyLegalName`, `companyStockTicker`, `companyDescription`, `companyMission`, `companyGlassdoorUrl` (from the employer's Glassdoor profile, exact name match)
- With `resumeKeywords`: `resumeMatchScore`, `resumeMatchedKeywords`, `resumeMissingKeywords`

**Glassdoor jobs also have:** `source: "glassdoor"`, Glassdoor job link, Easy Apply and sponsored flags, salary median, skills, education and years of experience (when listed), Glassdoor company id, rating and logo. Glassdoor answers on its own country sites too: `country: BR` returns Brazilian jobs with salaries in BRL.

## Use cases

- **Job market research:** salaries, skills and demand by city, country or job title.
- **Recruiting and lead generation:** who is hiring, where, and through which apply system.
- **Job boards and aggregators:** feed fresh listings with full descriptions.
- **Alerts:** schedule it with "Only new jobs" on and get only the postings you have not seen.
- **Sales leads:** companies hiring for a role, one row per company, with CEO, phone, website and the e-mails on their site.
- **Job seekers and career tools:** score every job against a resume and see the missing skills.
- **Salary benchmarks:** the free market summary gives salary percentiles per search.

## Input

| Field | Type | Description |
|---|---|---|
| `keywords` | array of strings | Job titles or keywords; each is a separate search. Empty with no links or keys: runs the example `python developer` |
| `startUrls` | array of strings | Indeed search links (with the filters set on the site) or job links, any country site |
| `jobKeys` | array of strings | Job keys (`5e5dafc2a80c214d`) or job links, to get full data of known jobs. `US:<key>` for another country's site |
| `location` | string | City, state, postcode or region, as typed on Indeed. Empty = whole country |
| `country` | string | Indeed site: `US`, `BR`, `GB` (or `UK`), `DE`, `IN`, `CA`... (62 codes). Default `US` |
| `sources` | array | `["indeed"]` (default), `["glassdoor"]` or both. With both, the maximum applies to each site |
| `maxItemsPerKeyword` | integer | Maximum jobs per keyword (and per site). Default `50` |
| `radius` | integer | Distance around the location: miles on the US and UK sites, kilometres elsewhere. Default `25` |
| `postedWithinDays` | string | `0` (any time), `1`, `3`, `7` or `14` |
| `jobType` | string | `all`, `fulltime`, `parttime`, `contract`, `internship`, `temporary`, `permanent`, `seasonal`, `freelance`, `commission`, `perdiem`, `gig` |
| `experienceLevel` | string | `entry`, `mid` or `senior` |
| `workplace` | string | `remote` or `hybrid` (`remoteOnly: true` still works) |
| `minSalary` | integer | Indeed's yearly salary filter, in the country's currency |
| `onlyWithSalary` | boolean | Drop jobs with no salary or estimate |
| `postedBy` | string | `both` (default) or `employer` (posted by the employer itself) |
| `applyType` | string | `any`, `indeed` (Indeed Apply) or `external` (apply on the company's site) |
| `sort` | string | `relevance` (default) or `date` |
| `splitSearches` | boolean | Get more jobs per keyword (see above). Default `true` |
| `includeDescription` | boolean | Full description as text. Default `true` |
| `includeDescriptionHtml` | boolean | Description with its original formatting. Default `false` |
| `deduplicate` | boolean | Skip jobs already returned by an earlier keyword in the same run. Default `true` |
| `uniqueCompanies` | boolean | At most one job per company in the run |
| `strictMatch` | boolean | Only jobs whose title or description contains every word of the keyword |
| `resumeKeywords` | array of strings | Your skills; adds a match score to each job |
| `includeHiringSignals` | boolean | Search page order and signals (extra event per job) |
| `includeSimilarJobs` | boolean | Adds the "View similar jobs" results after each job (charged as normal jobs) |
| `includeCompanyDetails` | boolean | Founding year, revenue, type, headquarters, size, description of the employer (extra event per job, only when found) |
| `includeContacts` | boolean | Company contacts from its own website (extra event only when an e-mail is found) |
| `includeSummary` | boolean | One free market summary row per search |
| `onlyNewJobs` / `monitorName` | boolean / string | Skip jobs already delivered in earlier runs with the same monitor name |

```json
{
  "keywords": ["registered nurse"],
  "location": "Dallas, TX",
  "experienceLevel": "mid",
  "minSalary": 80000,
  "postedBy": "employer",
  "uniqueCompanies": true,
  "includeContacts": true,
  "includeSummary": true,
  "maxItemsPerKeyword": 100
}
```

```json
{
  "keywords": ["enfermeiro", "motorista"],
  "location": "São Paulo, SP",
  "country": "BR",
  "maxItemsPerKeyword": 150,
  "postedWithinDays": "7",
  "radius": 30,
  "sources": ["indeed", "glassdoor"]
}
```

## Output

```json
{
  "id": "cf9ae6ac9732ef98",
  "title": "Junior Data Analyst",
  "company": "ITV",
  "location": "London W12",
  "city": "London",
  "state": "England",
  "country": "GB",
  "postalCode": "W12",
  "latitude": 51.51424,
  "longitude": -0.22889,
  "salaryText": "£30,226 - £35,000 a year",
  "salary": {
    "min": 30226.0,
    "max": 35000.0,
    "period": "year",
    "currency": "GBP",
    "isEstimated": false
  },
  "datePosted": "2026-11-23T06:00:00Z",
  "dateOnIndeed": "2026-11-23T19:28:42Z",
  "jobTypes": [
    "full-time"
  ],
  "isRemote": false,
  "isHybrid": false,
  "url": "https://uk.indeed.com/viewjob?jk=cf9ae6ac9732ef98",
  "applyUrl": "https://careers.itv.com/jobs/junior-data-analyst-in-london.3805",
  "snippet": "Job Reference: 300002962178671 Company: ITV Division: Data & Insights Business Area: Data ...",
  "description": "Job Reference: 300002962178671\nCompany: ITV\nDivision: Data & Insights\nBusiness Area: Data ... (full text)",
  "attributes": [
    "Looker",
    "Record keeping",
    "Sales support",
    "Data visualization software proficiency",
    "Data integration"
  ],
  "occupations": [
    "Data & Database Occupations",
    "Data & Technical Business Analysts",
    "Technology Occupations"
  ],
  "normalizedTitle": "junior data analyst",
  "language": "en",
  "expired": false,
  "companyProfileName": "ITV",
  "companyUrl": "https://uk.indeed.com/cmp/Itv",
  "companyRating": 4,
  "companyReviewCount": 136,
  "companyLogo": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/ea3f68d91f...",
  "companyWebsite": "http://www.itvcareers.com/",
  "companyIndustry": null,
  "companySize": "1,001 to 5,000",
  "companyRevenue": "$1B to $5B (USD)",
  "searchKeyword": "data analyst",
  "searchLocation": "London",
  "searchCountry": "GB",
  "position": 1,
  "status": "ok"
}
```

A keyword with no jobs:

```json
{"searchKeyword": "qwzxkjv", "searchLocation": "Campinas, SP", "searchCountry": "BR", "status": "no_results", "error": "Indeed BR has no jobs for 'qwzxkjv' in Campinas, SP with these filters"}
```

## Pricing

| Event | Free plan | Bronze | Silver | Gold and up |
|---|---|---|---|---|
| Job delivered | $0.0001 | $0.00009 | $0.00008 | $0.00007 |
| Company contacts found (only with `includeContacts`, only when an e-mail is found) | $0.045 | $0.045 | $0.045 | $0.045 |
| Search page signals (only with `includeHiringSignals`) | $0.0009 | $0.0009 | $0.0009 | $0.0009 |
| Company details (only with `includeCompanyDetails`, when found) | $0.0009 | $0.0009 | $0.0009 | $0.0009 |

$0.10 per 1,000 jobs on the free plan, full description, company profile, filters, resume score, monitoring and market summary included, **no start fee**. Set a maximum cost per run in the Apify console, or use `maxItemsPerKeyword`, and the Actor stops cleanly.

## FAQ

**Do I need an Indeed or Glassdoor account?** No.

**How many Glassdoor jobs per keyword?** Glassdoor shows up to 900 jobs per search (30 pages of 30). 300 Glassdoor jobs with full descriptions take about 20 seconds.

**Same price for Glassdoor jobs?** Yes: every job delivered, from either site, is one `job` event.

**Why fewer jobs than the number on Indeed's page?** Indeed's headline count ("2,000 jobs") includes loose matches and old listings; a single search returns a few hundred of the closest matches. Turn on "Get more jobs per keyword", widen the radius, or split by city to get more.

**Can I sort by newest?** Use "Posted within" (last 24 hours, 3, 7 or 14 days). Indeed's own date sort is not strict, so we do not promise it.

**Why does the search page mode bring 40 to 90 jobs, not hundreds?** That mode reads Indeed's search pages for your search, in Indeed's own order, and completes them with variants of it (newest first, posted in the last 1/3/7/14 days, each job type). Search pages are read one by one, so it is slower and may return fewer jobs than the default mode. For hundreds of jobs, leave it off: every other field comes without it.

**Can I get only staffing agencies' jobs?** No: Indeed has a filter for jobs posted by the employer itself (`postedBy: employer`), and none for agencies only.

**Similar jobs?** Yes, with `includeSimilarJobs`: the jobs from the "View similar jobs" link of each search card.

**The company's founding year?** Yes, with `includeCompanyDetails` (from the employer's Glassdoor profile; companies not found there come without it and are not charged).

**Remote jobs in a city come back empty?** Indeed ties few remote jobs to a city. When a remote or hybrid search in a location has none, the Actor searches the whole country and says so in `locationNote`.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. The Actor reads only public job listings that Indeed and Glassdoor show to anyone. You are responsible for how you use the data.

## More Trawlyard Actors

Other Actors from Trawlyard for the same kind of job:

- [Google Maps Scraper](https://apify.com/pomlabs/google-maps-business-leads)
- [LinkedIn Company Scraper (No Cookies)](https://apify.com/pomlabs/linkedin-company-scraper)
- [LinkedIn Profile Scraper (No Cookies)](https://apify.com/pomlabs/linkedin-profile-scraper)
- [Email Verifier](https://apify.com/pomlabs/email-verifier)
- [YouTube Channel Scraper](https://apify.com/pomlabs/youtube-channel-email-scraper)
<!-- /mais-robos -->

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~indeed-jobs-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["python developer"], "startUrls": ["https://www.indeed.com/jobs?q=data+analyst&l=Chicago%2C+IL&fromage=7"], "location": "New York, NY"}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/indeed-jobs-scraper").call(run_input={"keywords": ["python developer"], "startUrls": ["https://www.indeed.com/jobs?q=data+analyst&l=Chicago%2C+IL&fromage=7"], "location": "New York, NY"})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add indeed-jobs-scraper "https://mcp.apify.com?tools=pomlabs/indeed-jobs-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=indeed-jobs-scraper)
