---
title: "Job board data for data teams: schema, sample and the daily history"
description: >-
  The daily data behind Hiring Pulse for data teams: daily signals and job events for 21,000+ companies. Schema, free sample, how to load it.
permalink: /for-data-teams/
jsonld: dataset
dataset_name: "Hiring Pulse full history: daily_signals, job_events, companies"
seo_title: "Job board data for data teams"
---
# For data teams: the tables, their schema and a sample

Underneath the weekly report is the daily data: one line per company per day, and one per role opened or closed.
Sales and investing teams use it to see which companies are adding roles; talent teams for how long postings stay up and
which functions are hiring; researchers for the labor market at early-stage companies. No personal data is collected;
the sources are the job boards companies publish for their own careers pages.

{% if site.beta_signup_action != "" %}During the beta, every company's daily files are free by e-mail until
{{ site.beta_end | date: "%-d %B %Y" }}: [sign up here]({{ '/get-the-data/' | relative_url }}#beta). {% endif %}For the
whole history or a regular feed into your own systems, [ask us]({{ '/contact/' | relative_url }}?topic=data). Daily collection began on {{ site.coverage.daily_since | date: "%-d %B %Y" }}, so the history is short today.

## Access for organizations

What you can have today: the daily files, the history since {{ site.coverage.daily_since | date: "%-d %B %Y" }} as files, and cuts by
company, industry or day, licensed for use inside your organization ([terms]({{ '/get-the-data/' | relative_url }}#terms-for-the-data)).
A warehouse feed and an API are not built; tell us if you would want one and how, because that is what decides it.

<p><a class="btn" href="{{ '/contact/' | relative_url }}?topic=data">Ask for the history or a custom cut</a> <a class="btn alt" href="{{ '/contact/' | relative_url }}?topic=api">I would want a feed or an API</a> <a class="btn alt" href="{{ '/contact/' | relative_url }}?topic=research">Discuss a research brief</a></p>

## What is in it

Three tables. `daily_signals` and `job_events` are appended every day from the first day of collection and are the two files in the daily e-mail; `companies` is refreshed monthly and comes with a history delivery.

| Table | One row per | Rows per day | Columns |
|---|---|---|---|
| `companies` | company | one per company, refreshed monthly | key, name, job-board vendor and slug, careers URL, website; for the YC-backed companies ({{ site.coverage.with_industry }}) also industry, sub-industry, team size, batch |
| `daily_signals` | company × day | one per tracked company, {{ site.coverage.companies }} a day | snapshot time, open roles, previous open roles, new and closed roles, net change, growth %, 30-day trend, roles opened and closed in 30 days, median days-to-fill, remote share, AI/ML roles and share, functions, seniority mix, top departments, top locations, snapshots recorded, one-word signal |
| `job_events` | role opened or closed | one per role opened or closed that day; the count grows as more boards gain history | event type, company, vendor, slug, job id, title, department, location, remote flag, URL, first seen, closed at, days open; plus one baseline row per role that was already open when a board entered the history |

Coverage: {{ site.coverage.companies }} companies with a public {{ site.coverage.vendors }} board, daily since
{{ site.coverage.companies_since | date: "%-d %B %Y" }} ({{ site.coverage.companies_before }} companies from {{ site.coverage.daily_since | date: "%-d %B %Y" }}); a
{{ site.coverage.yc_subset }}-company Y Combinator subset (of the {{ site.coverage.with_industry }} YC companies that carry industry data) was collected daily from {{ site.coverage.yc_subset_since | date: "%-d %B %Y" }}. The
30-day fields (growth, trend, roles opened and closed in 30 days, days-to-fill) fill in through December 2026 as the
history passes 14 and 30 days. The weekly benchmark rows (the tables behind the report: per industry, size bucket,
vendor and function) can be added to a custom delivery.

### Schema

The 24 and 13 columns of the samples below come first in the daily files, in the same order and with the same names;
the daily files add the location and pay columns after them. Load by column name and a pipeline built on the sample
reads the full files without changes. Nested fields (`functions`, `seniorityMix`, `topDepartments`, `topLocations`)
are JSON arrays of `{name, count}` in the CSV and JSON objects in the JSON files; load them as VARIANT or JSON columns.
Deduplicate `job_events` on `provider` (the job-board vendor), `slug`, `jobId` and `eventType`.

## Free sample

- [daily_signals_sample.csv]({{ '/samples/daily-signals/' | relative_url }}): 200 companies from
  22 November 2026, the first day the full set of {{ site.coverage.companies }} companies was read (so trends are still flat; the 30-day fields fill in through December).
- [job_events_sample.csv]({{ '/samples/job-events/' | relative_url }}): the role events of the same day.
- The [baseline study of 20 November 2026]({{ '/reports/2026-11-20/' | relative_url }}) is computed from a 14-day history on the
  YC subset; the [weekly reports]({{ '/reports/' | relative_url }}) are the best preview of what the history supports.

## Getting it into a warehouse

{% if site.beta_signup_action != "" %}During the beta the daily files arrive by e-mail as download links; a scheduled
job can fetch them each morning. {% endif %}A delivered history (files in your storage bucket) is set up on request: [ask us]({{ '/contact/' | relative_url }})
and say what it is for. Academic and journalistic use: usually a free cut with attribution.

## Quality

The collection checks itself every day: the share of boards that answered, day-over-day stability, a careers-page
re-count of 25 boards and a re-fetch of 10 closed roles, each with an alert threshold. The checks and a healthy day's
numbers are on the [methodology]({{ '/methodology/' | relative_url }}) page. What you may do with the rows is in the
[terms for the data]({{ '/get-the-data/' | relative_url }}#terms-for-the-data).

## Next

<p>{% if site.beta_signup_action != "" %}<a class="btn" href="{{ '/get-the-data/' | relative_url }}#beta">Get the daily files free</a>
{% endif %}<a class="btn{% if site.beta_signup_action != "" %} alt{% endif %}" href="{{ '/contact/' | relative_url }}">Ask for a history delivery</a></p>

Use the [contact page]({{ '/contact/' | relative_url }}) with your organization, what the data is for, the tables you need and how you
would like them delivered. We reply within two working days.
