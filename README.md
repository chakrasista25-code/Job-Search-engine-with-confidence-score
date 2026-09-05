gentic Job Search Agent

An AI-powered job search tool that fetches live roles, scores them against your profile, and decides autonomously whether to research a company before scoring.

Built with Claude API + Adzuna API. Runs entirely in Google Colab — no local setup needed.

What it does
Fetches live AI PM roles from Adzuna across London, Bristol, Cambridge, and Oxford
Scores each role against your candidate profile using Claude
Decides whether to research an unfamiliar company before scoring
Remembers company research to avoid duplicate lookups
Checks how old each posting is and flags stale listings
Lets you log your own assessment against Claude's score to find patterns
What you get as output

For each job:

Match score (0–100) and tier (Strong / Good / Weak / Skip)
Why it's a fit — three specific reasons against your profile
Gaps — two honest concerns Claude identified
One-line verdict
Direct URL to the posting
Posting age flag if the listing may be outdated

Results saved to CSV with token usage and cost per call included.
