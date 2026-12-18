# n8n Job Finder

A set of 10 n8n workflows that find remote developer jobs for me every morning. They search job boards, company career pages and community posts, use AI to check each job against my resume, and deliver the best matches to a Google Sheet and my inbox. The search I used to do by hand now runs on its own every day.

<!-- Add a screenshot of the main workflow canvas here -->
<!-- ![Remote Job Finder canvas](screenshots/remote-job-finder.png) -->

## How it works

1. **Collect.** Each source workflow runs on a daily schedule and pulls new job posts.
2. **Filter.** A rules step keeps only posts from the last 7 days that are remote, open to the Philippines and match my tech stack.
3. **AI fit check.** An OpenAI step scores each job against my resume and gives a verdict.
4. **Track.** Matches are added to their own tab in a Google Sheet, skipping duplicates.
5. **Deliver.** The Daily Job Inbox workflow merges every tab, keeps jobs that score 60 or higher and are easy to apply for (email, a simple form or the company site), and emails me the top 15.

## Workflows

| Workflow | Schedule | What it does |
| --- | --- | --- |
| Remote Job Finder (Full Stack) | Daily | Pulls from Remote OK, Remotive, We Work Remotely, Himalayas, Jobicy, Working Nomads, Arbeitnow and Real Work From Anywhere |
| Google Jobs (SerpApi) | Daily | Searches Google Jobs for remote roles that can be applied for directly, not through LinkedIn, Indeed or JobStreet |
| Hacker News Who Is Hiring | Daily | Reads the latest "Ask HN: Who is hiring?" thread through the HN Algolia API |
| Startup Jobs | Daily | Finds startup roles from HN job posts and startup.jobs |
| Reddit Hiring Posts | Daily | Finds hiring posts in r/forhire, r/remotejs, r/jobbit and r/reactnative, and flags red flags |
| Email Job Alerts | Daily | Reads LinkedIn, JobStreet and Wellfound alert emails and has AI extract the jobs in them |
| Company Discovery | Weekly | Finds companies hiring in my stack on Greenhouse, Lever and Ashby and adds them to a watchlist |
| Company Careers Watcher | Daily | Checks every watchlist company's career page for new matching roles |
| Company Careers Watcher: batch | Sub-workflow | Fetches company job boards in batches of about 20 to keep memory use low |
| Daily Job Inbox | Daily | Merges all sources, removes duplicates, checks how easy each job is to apply for and emails the top matches |

## Tech used

- n8n Cloud: schedule triggers, HTTP Request, Code (JavaScript), Merge, If, sub-workflows and Data Tables
- OpenAI for job extraction and resume fit scoring
- Google Sheets as the job tracker, and Gmail for alerts and the daily email
- Firecrawl for web search, and SerpApi for Google Jobs
- Public job board APIs and RSS feeds

## Using these workflows

1. In n8n, create a new workflow, open the **⋯** menu, choose **Import from File** and select a JSON file from `workflows/`.
2. Connect your own credentials: Google Sheets, Gmail, OpenAI, Firecrawl and SerpApi (query auth).
3. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_DATA_TABLE_ID`, `YOUR_BATCH_WORKFLOW_ID` and `you@example.com` with your own values.
4. Change the tech stack keywords and resume text in the filter and AI steps to match yours.

All credentials, sheet IDs and personal details have been removed from these files.
