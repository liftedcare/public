---
title: LiftedJobsBot
permalink: /bot/
---

# LIFTEDJOBSBOT

If you've seen `LiftedJobsBot` in your server logs, this page explains what it is and how to reach us.

## Who runs it

LiftedJobsBot is run by Lifted, a UK care recruitment company. You can find out more about us at [lifted-talent.com](https://lifted-talent.com).

## What it does

Once a day, LiftedJobsBot reads the public job adverts on care providers' careers pages and job boards. Most of these are in the West Midlands.

Lifted shows those jobs to carers who are looking for work and helps them apply. This means more care jobs are seen by the people who want them.

## What it doesn't do

- It reads public pages only. It never logs in.
- It doesn't fill in or submit forms.
- It doesn't collect personal data. It reads job adverts, not people.
- It doesn't copy anything beyond the job adverts themselves.

## How it behaves

- It follows robots.txt.
- It makes one request at a time, with a pause between requests.
- It reads a limited number of pages on each site per day.
- It only opens an advert's own page when the advert is new or has changed.

## How to stop it

Add this to your robots.txt file. The bot will stop reading your site on its next run.

```
User-agent: LiftedJobsBot
Disallow: /
```

If you'd rather we stopped another way, email us and we'll take your site off our list.

## How to contact us

Email [james@liftedcare.com](mailto:james@liftedcare.com) to ask a question, report a problem or ask us to stop visiting your site.

To help us find the requests quickly, please tell us:

- your site's address
- the date and time you saw the bot (and your time zone, if you're outside the UK)

We'll reply within two working days.
