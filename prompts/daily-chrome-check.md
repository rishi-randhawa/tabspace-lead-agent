# Daily Claude in Chrome check

Until the agent runs in the Claude desktop app, Rishi runs this prompt in Claude in Chrome each day and pastes the result back to Claude. It collects the browser-only data: social numbers for evidence, and LinkedIn activity for contacts.

Paste everything below the line into Claude in Chrome, in a normal (not incognito) Chrome window where you're logged in to Instagram, TikTok and LinkedIn.

---

I need you to collect some public numbers for my lead list. Look only: don't like, follow, comment, message, connect or post anything, and don't edit the spreadsheet. Wait a few seconds between pages. Stay under 60 Instagram pages, 60 TikTok pages and 20 LinkedIn pages in total. If any site shows a CAPTCHA, a warning or a login wall, stop using that site and tell me.

Step 1. Open this Google Sheet: https://docs.google.com/spreadsheets/d/1-8ieJEO9aJS5nFyA8YU3QxlNKjjXfFsW3hQ1z5SZYbU/edit
- On the Leads tab, list every brand whose Evidence column is empty. Skip L-001, it's an example.
- On the Contacts tab, list every person whose "LinkedIn last active" column is empty or says "Not checked". Skip C-001.

Step 2. For each brand from the Leads tab:
- Find their official Instagram and TikTok. If the brand has an account for the country in the Leads row (for example a Malaysia or UAE account), use that one, and say which you used.
- Look at their last 20 to 30 videos (Reels on Instagram, videos on TikTok). Note the view count on each, and the date range they cover.
- Work out: how many videos a week they post, their average views, and which kind of video beats their average (a format, topic, product, person or style). Say how many videos are in that group, their average views, and how many times the overall average that is.
- List their top 3 videos by views, with the link, the view count and one line on what each shows.
- If view counts are hidden or the account is private, say so. Don't guess.

Step 3. For each person from the Contacts tab, open their LinkedIn profile (the URL is in the sheet) and note the date of their most recent post, comment or repost, worked out from LinkedIn's "2w", "3mo" and similar labels.

Step 4. Give me two tables.

Table A, one row per brand:
Lead ID | Brand | Account used (platform and handle) | Videos checked (number and date range) | Videos per week | Average views | Best-performing kind of video | Its average views (and number of videos) | Times the overall average | Top 3 videos (link, views, what it shows) | Notes

Table B, one row per person:
Contact ID | Name | Last LinkedIn activity (approximate date) | Notes

Then tell me roughly how many pages you opened on each site, and close any tabs you opened.
