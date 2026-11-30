---
title: "Free sample: roles opened and closed at startups (CSV)"
description: "A free sample of the Hiring Pulse job_events table: the roles opened and closed on one day at 200 companies, with title, department, location, remote flag and days open."
permalink: /samples/job-events/
jsonld: dataset
dataset_name: "Hiring Pulse job_events sample: roles opened and closed on one day"
seo_title: "Free sample: roles opened and closed (CSV)"
---
# Free sample: the roles opened and closed on one day

One line per role that opened or closed on 22 November 2026 among the 200 companies of the
[daily signals sample]({{ '/samples/daily-signals/' | relative_url }}). It is short on purpose: on a single day, a
sample of 200 companies produces a handful of events, and the full file has one row per role opened or closed across every tracked company and grows as boards gain history.

<p><a class="btn" href="{{ '/samples/job_events_sample.csv' | relative_url }}" download>Download job_events_sample.csv</a> <span class="muted small">13 columns, 6 rows, 4 KB</span></p>

## The columns

| Column | What it holds |
|---|---|
| `eventType` | `opened` or `closed`; the full files also carry one `baseline` row per role already open on the first day |
| `company`, `provider`, `slug`, `jobId`, `url` | which board, which posting |
| `title`, `department`, `location`, `remote` | as the company published them |
| `firstSeen`, `closedAt`, `daysOpen` | the day the posting appeared, the day it disappeared, and the days between |

Definitions and loading notes are on [For data teams]({{ '/for-data-teams/' | relative_url }}).

## The full data

{% if site.beta_signup_action != "" %}During the beta, every tracked company's files arrive free by e-mail each morning:
[sign up]({{ '/get-the-data/' | relative_url }}#beta). {% endif %}For the history, a cut, or the data in your own systems,
[request data access]({{ '/contact/' | relative_url }}?topic=data).
