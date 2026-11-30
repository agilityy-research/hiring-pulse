---
title: "Free sample: daily hiring signals for 200 startups (CSV)"
description: >-
  Download a free sample of the Hiring Pulse daily_signals table: 200 companies from one day of collection, all 24 columns, as CSV. Open roles, roles opened and closed, growth, days-to-fill, remote and AI/ML share, function mix.
permalink: /samples/daily-signals/
jsonld: dataset
dataset_name: "Hiring Pulse daily_signals sample: 200 companies, one day, 24 columns"
---
# Free sample: one day of hiring signals for 200 companies

One line per company for 2026-11-22, the first day the full set of {{ site.coverage.companies }} companies was read, with every column the daily files carry.
The 200 companies are a plain cut of that day's file, not the biggest or the fastest-growing. No sign-up.

<p><a class="btn" href="{{ '/samples/daily_signals_sample.csv' | relative_url }}" download>Download daily_signals_sample.csv</a> <span class="muted small">24 columns, 200 rows, 108 KB</span></p>

## The columns

| Column | What it holds |
|---|---|
| `snapshotAt`, `company`, `provider`, `slug`, `careersUrl` | when the board was read, and which board |
| `signal` | accelerating, steady, flat or contracting, from the 30-day trend |
| `openRoles`, `previousOpenRoles`, `newRoles`, `closedRoles`, `netChange`, `growthPct` | the day's count and the change since the day before |
| `trend30dPct`, `rolesOpened30d`, `rolesClosed30d`, `medianDaysToFill` | the 30-day view; in this sample still flat, as collection had run for two days |
| `remoteSharePct`, `aiRoles`, `aiRoleSharePct` | share of open roles flagged remote; roles with AI/ML in the title |
| `snapshotsRecorded` | how many days this company has been read |
| `functions`, `seniorityMix`, `topDepartments`, `topLocations` | JSON arrays of `{name, count}` |

The same columns, defined one by one with their loading notes, are on [for data teams]({{ '/for-data-teams/' | relative_url }}).
The companion table, the roles opened and closed on the same day, is the [job events sample]({{ '/samples/job-events/' | relative_url }}).

## The full data

{% if site.beta_signup_action != "" %}During the beta, every tracked company's files arrive free by e-mail each morning:
[sign up]({{ '/get-the-data/' | relative_url }}#beta). {% endif %}For the history, a cut, or the data in your own systems,
[request data access]({{ '/contact/' | relative_url }}?topic=data).
