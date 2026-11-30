---
title: "Free sample: daily hiring signals for 200 startups (CSV)"
description: >-
  Download a free sample of the Hiring Pulse daily_signals table: 200 companies from one day of collection, the 24 core columns, as CSV. Open roles, roles opened and closed, growth, days-to-fill, remote and AI/ML share, function mix.
permalink: /samples/daily-signals/
jsonld: dataset
dataset_name: "Hiring Pulse daily_signals sample: 200 companies, one day, 24 columns"
---
# Free sample: one day of hiring signals for 200 companies

One line per company for 22 November 2026, the first day the full set of {{ site.coverage.companies }} companies was read, with the first 24 columns of the daily files, in the same order and with the same names; the daily files add location and pay columns after them.
The 200 companies are a plain cut of that day's file, not the biggest or the fastest-growing. No sign-up.

<p><a class="btn" href="{{ '/samples/daily_signals_sample.csv' | relative_url }}" download>Download daily_signals_sample.csv</a> <span class="muted small">24 columns, 200 rows, 108 KB</span></p>

## The columns

| Column | What it holds |
|---|---|
| `snapshotAt`, `company`, `provider`, `slug`, `careersUrl` | when the board was read, and which board |
| `signal` | accelerating, steady, flat or contracting, set from the change since the previous day's read; the rule is in the [methodology]({{ '/methodology/' | relative_url }}) |
| `openRoles`, `previousOpenRoles`, `newRoles`, `closedRoles`, `netChange`, `growthPct` | the day's count and the change since the day before |
| `trend30dPct`, `rolesOpened30d`, `rolesClosed30d`, `medianDaysToFill` | the 30-day view; in this sample still flat, as collection had run for two days |
| `remoteSharePct`, `aiRoles`, `aiRoleSharePct` | share of open roles flagged remote; roles with AI/ML in the title |
| `snapshotsRecorded` | how many days this company has been read |
| `functions`, `seniorityMix`, `topDepartments`, `topLocations` | JSON arrays of `{name, count}` |

The three tables and their loading notes are on the [For data teams]({{ '/for-data-teams/' | relative_url }}) page.
The companion table, the roles opened and closed on the same day, is the [job events sample]({{ '/samples/job-events/' | relative_url }}).

## The full data

{% if site.beta_signup_action != "" %}During the beta, every tracked company's files arrive free by e-mail each morning:
[sign up]({{ '/get-the-data/' | relative_url }}#beta). {% endif %}For the history, a cut, or the data in your own systems,
[request data access]({{ '/contact/' | relative_url }}?topic=data).
