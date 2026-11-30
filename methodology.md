---
title: "Methodology: how the startup hiring benchmarks are measured and checked"
description: >-
  How Hiring Pulse measures startup hiring: daily reads of 21,000+ public job boards, how opened and closed roles and days-to-fill are defined, daily checks.
permalink: /methodology/
seo_title: "Methodology: how the benchmarks are measured"
---
# Methodology

This page tells you where every number on the site comes from, what each term means, how the collection checks itself,
[whether you can rely on it](#can-you-rely-on-it), and what the numbers cannot tell you. If you want to quote a figure or
build on the data, read this first.

## Where the numbers come from

- **Company job boards.** Most startups run their careers page on job-board software: {{ site.coverage.vendors }}.
  We call those six systems the *vendors*. Each vendor publishes a public list of a company's open roles, the same list
  the company's careers page is built from. We read that list once a day for every company we track. No login, no
  pages behind a login, no personal data.
- **Which companies.** The list of companies is built from public accelerator directories and public web indexes,
  refreshed monthly, and every board is checked against the company name before it enters the list. Since
  {{ site.coverage.companies_since | date: "%-d %B %Y" }} it holds {{ site.coverage.companies }} companies ({{ site.coverage.companies_before }} from
  {{ site.coverage.daily_since | date: "%-d %B %Y" }} to {{ site.coverage.companies_since | date: "%-d %B %Y" }}, on Greenhouse, Lever and Ashby). Of these,
  {{ site.coverage.with_industry }} are Y Combinator companies with industry, sub-industry, batch and team size
  from the public YC directory; that is where the industry and company-size breakdowns come from.

## What each term means

- **Daily read.** The set of open roles on a company's board at the time we read it that day (called a *snapshot* in the column names of the data). A role is identified by
  the vendor's job id, so a retitled role is still the same role. A company on this site is one job board; a company
  with several boards counts once per board. A role taken down and posted again under a new job id counts as one closure
  and one opening, and its age starts again.
- **Opened and closed.** A role is *opened* the first day it appears and *closed* the first day it is gone. If a board
  returns an empty list after having had roles, we keep the previous day's list and record no closures, so a vendor
  outage cannot show up as a mass closure of roles.
- **Days-to-fill.** How many days a posting stayed up: the age of a role on the day it closes, counted from the
  posting date the job board publishes (Greenhouse may give only a last-updated date), or, where it publishes none, from
  the first day we read the role. The figure is the median over the closed roles. We do not know whether a closed role was filled or withdrawn, so "days-to-fill" is the posting's
  lifetime, not the hiring time. While the history is short, the two origins behave differently. An age counted from our
  first read cannot exceed the days we have read that board; a published posting date can be up to a year old. The early
  medians therefore lean on the boards that publish dates. Roles older than 365 days at closure are left out as evergreen postings.
- **Growth and the 30-day window.** In the weekly report, growth, roles opened and roles closed compare today with 30
  days earlier for the same companies. While the history is shorter than 30 days, the report says which span it measured
  (for example "16 days earlier"). The daily files carry two growth figures: `growthPct`, the change in open roles since
  the previous day's read as a share of that read, and `trend30dPct`, the change against the earliest read within the
  last 30 days.
- **Figures that need history, and figures that do not.** Open roles, functions, AI/ML share, remote share and
  seniority need only today's read, so they cover every company read in the last 3 days. Growth, roles opened and
  closed, days-to-fill and the movers need history, so they cover companies with at least 14 days of daily reads:
  until {{ site.coverage.flows_from | date: "%-d %B %Y" }} that is mostly the Y Combinator subset read daily since {{ site.coverage.yc_subset_since | date: "%-d %B %Y" }}
  (each edition gives the exact count),
  from then on every company.
- **Signal.** One word per company per day, set by the same rule for every company, so you can filter on it without
  reading the numbers. In the daily files: *accelerating* when the board opened 3 or more roles since the previous read
  and its open roles grew by 20% or more; *contracting* when its open roles fell to 70% or less of the previous read and
  none opened; *flat* when no role opened or closed; *steady* otherwise. In the weekly report, a company counts as
  accelerating when its open roles rose by a fifth or more over the window with at least 3 roles opened, and as
  contracting when they fell by a fifth or more; the report gives both shares among the companies with 14 or more days
  of history. "Adding roles" and "closing roles" in a heading mean any net change; "accelerating" and "contracting"
  always mean these thresholds. Because accelerating also needs 3 roles opened and contracting does not, a small board
  reaches contracting more easily than accelerating; read the two shares with that in mind.
- **Since previous edition.** Each Monday edition is compared with the one before it on the same definitions; the
  trend chart gains one point per edition. When the job-title rules or a figure's definition changes (last on 27 November
  2026: revised title rules, and days-to-fill taken over closed roles instead of across companies), the figures they
  affect are not compared with the edition before, and the report says so. When the set of companies changes size, the report says so next to the number.
- **Segments.** An industry, company-size bucket or vendor is reported only when it has at least 5 companies. Growth is
  computed on the segment's total open roles; days-to-fill is the median over its closed roles and remote share the median across its companies.
- **Function, seniority, AI/ML.** Function comes from the job title, or from the posting's department when the title
  names no function; seniority and AI/ML come from the title. All use one fixed list of keywords, the same every week and the
  same in the daily files, so numbers compare week to week; the level words are listed on the salaries page, and the
  function and AI/ML words are sent on request from the contact page. "AI/ML roles" means the title names AI, machine learning, LLMs,
  generative AI, deep learning, NLP, computer vision, or an applied or research scientist role. A data scientist title
  on its own is not counted, nor is a software engineer who will use AI tools, an employer tagline such as "(AI x
  Greentech)" or an AI-training gig ("AI Trainer").
- **Remote share.** Two measures appear on this site and they do not count the same roles. In the weekly report and on
  the front page a role is remote when its location text or the board's remote flag says so, counted over all open
  roles. On the data pages a role is remote when its posting states a work mode and that mode is remote, counted over
  the roles that state one. That is a higher share of a smaller base. The two rules read different fields, so they
  count different roles. Each page says which measure it uses.

## How the collection checks itself

The checks are automatic: the collection measures itself at the end of every run and writes a quality record for the day. A
monitoring job turns the thresholds below into alerts, and a run that fails them is repaired or re-run before the
next report.

| Check | How | Threshold |
|---|---|---|
| Boards answered | Boards that returned a job list, over all boards tracked | alert below 97% |
| Day-to-day stability | Total open roles against the previous day, overall and per vendor | alert on a move of more than ±15% in a day |
| Careers-page agreement | Every run, 25 boards (a fixed sample for the date) are re-counted on the careers page a visitor sees, not the data list; agreement means within ±5% | alert below 90% agreement |
| Closures confirmed | Every run, 10 roles just marked closed are re-fetched at their job URL; confirmed means gone, redirected or no longer naming the role | alert below 90% confirmed |
| Freshness | A day without a quality record | alert after 2 days |
| Suspicious empties | Boards returning zero roles after having some (previous day's list kept) | reviewed when they cluster on one vendor |
| Partial reads | Boards whose job list stopped at a vendor's page cap, counted every run and named in the edition when they affect a figure | reviewed every run |

A healthy day looks like: about 99% of boards answered, open roles within a few percent of yesterday, careers-page
agreement on 23 or more of 25 boards, closures confirmed 10 of 10. The first full day, 22 November 2026, measured 99.5% of
boards answered, 21 of 21 verifiable boards in agreement and 10 of 10 closures confirmed.

## Who is in the benchmark, and who is not

We track every company with a public job board on the six vendors that our monthly refresh can find. That is mostly
venture-backed technology companies, but a public board does not make a startup. **Large employers, staffing and
recruiting agencies, franchise networks, hospitals, universities and public bodies, and vendors' own test boards are
tracked in the daily data but excluded from the benchmark**: the findings, charts, headline numbers and tables. A company
is excluded when our company record tags it with a reason, or, until it is tagged, when its board lists more than 1,000
open roles, a size very few startups reach. Every edition states how many companies were excluded and why; the company count an edition reports (21,598 on 23
November 2026) is the count after these exclusions, and the excluded companies stay in the daily files. The rule was
introduced on 24 November 2026 after the first full edition listed Domino's, AECOM and two staffing agencies among the largest
"startup" boards. The same exclusions apply to the movers in the daily e-mail. The tags come from name rules and from a
list we extend whenever an edition or an e-mail shows a company that does not belong; until a company is tagged, it can
appear. On 29 November 2026 the e-mail's movers included a city government, two retail chains and two listed companies, all
since tagged, and public bodies are now excluded at any size. Editions stay as published, so a table in an earlier edition
can name a company that has since been tagged; the next edition applies the current tags.

{% assign mk = site.data.markets %}{% assign mc = mk.coverage %}
## Can you rely on it?

The short answer: **the figures are exact for the companies we track, and the companies we track are a defined slice of
startup hiring, not all of it.** Here is how to read them.

- **Within a tracked board, the count is complete, not sampled.** We read the whole list of open roles a board
  publishes, every day, and the checks above measure how much of it we got (about 99% of boards answer on a normal day;
  99.5% on 22 November 2026, the first full day). The numbers are therefore facts about those boards, not estimates.
- **Across the market, coverage is partial, and we say where.** Only companies whose careers page runs on
  {{ site.coverage.vendors }} are tracked. Those six systems are the common choice of venture-backed technology companies,
  so that is what the benchmark describes. Companies on Workday, iCIMS, Workable or a custom careers site, and most
  large employers, are not in it. No statement on this site is a statement about "all startups" or "the labor market";
  it is a statement about the {{ site.coverage.companies }} companies tracked, and each figure names its base.
- **The mix is international and US-heavy.** {% if mk.ready and mk.countries.size > 0 %}{{ mk.countries[0].sharePct }}% of
  the {{ mc.rolesT }} open roles in the daily read of {{ mk.dateText }} are in the {{ mk.countries[0].country }}; {{ mk.countries[1].country | replace: "Netherlands", "the Netherlands" | replace: "United Kingdom", "the United Kingdom" | replace: "United States", "the United States" }},
  {{ mk.countries[2].country | replace: "Netherlands", "the Netherlands" | replace: "United Kingdom", "the United Kingdom" | replace: "United States", "the United States" }}, {{ mk.countries[3].country | replace: "Netherlands", "the Netherlands" | replace: "United Kingdom", "the United Kingdom" | replace: "United States", "the United States" }} and {{ mk.countries[4].country | replace: "Netherlands", "the Netherlands" | replace: "United Kingdom", "the United Kingdom" | replace: "United States", "the United States" }} follow with
  {{ mk.countries[1].sharePct }}% to {{ mk.countries[4].sharePct }}% each. {{ mc.countryPct }}% of roles name a country,
  so each country's share of the roles that do is a little higher than these figures.
  {% endif %}A figure for "startups" is therefore weighted to the United States and Western Europe. The city and country
  pages show the base for every row.
- **Every figure stands on a stated base, and small bases are not shown.** A segment needs 5 companies; a city, 5
  companies hiring there; a pay figure, 30 roles from 8 companies with no company supplying more than half. Where a page
  shows a share, it says what it is a share of: {% if mk.ready %}{{ mc.modeKnownPct }}% of open roles state a work mode and
  {{ mc.payPct }}% print a pay range, {% endif %}so the remote share and the salary figures describe those roles, not all
  roles. Pay is printed most where the law requires it, so the salary pages lean to those US states.
- **History is short, and the history-based figures say so.** Daily collection started on
  {{ site.coverage.daily_since | date: "%-d %B %Y" }} for {{ site.coverage.companies_before }} companies and on
  {{ site.coverage.companies_since | date: "%-d %B %Y" }} for the full set; a first group was read earlier. Growth, days-to-fill
  and the movers therefore cover the companies with at least 14 days of daily reads (each edition gives the count) over
  the window it names, not yet 30 days or a quarter. Week-on-week comparisons begin with the second Monday edition and
  gain one point a week. A change over a 16-day window at a few hundred companies is a real change at those companies;
  it is not yet a trend.
- **What the figures support, and what they do not.** Examples of the form a statement takes, with figures from the
  report of 23 November 2026 and the salary page of 27 November 2026.

  | Supported | Not supported |
  |---|---|
  | "Company X has 171 open roles today, 43 more than 16 days ago." | "Company X is hiring 43 people." (A posting is not a hire; one posting can cover several hires, or none.) |
  | "Open roles at the 648 companies with 14 or more days of daily history rose 0.9% over 16 days (1,895 opened, 1,800 closed)." | "Startup hiring rose 0.9%." Or: "Open roles at the 21,598 tracked companies rose 0.9%." (The other 20,950 companies had no 16-day history yet.) |
  | "Among US postings that print a salary, the median Data & AI role offers $203k." | "Data & AI engineers earn $203k." (Only some postings print pay; a posted range is not an accepted offer.) |
  | "16.5% of open roles are flagged remote." | "16.5% of startup jobs are remote." (The base is tracked boards; many postings state no mode.) |
  | "Product roles stayed open a median 85 days before closing." | "Product roles take 85 days to fill." (Closed means withdrawn or filled; we cannot tell which.) |

- **How to check us.** Every figure in a report can be recomputed from the daily files of the same day, which beta
  subscribers receive and which the [sample]({{ '/samples/daily-signals/' | relative_url }}) shows the columns of. Each
  run re-counts 25 boards against the vendor's human careers page and re-fetches 10 closures, and the result is in the
  quality record. Found a figure you cannot reproduce or a company that looks wrong? [Tell us]({{ '/contact/' | relative_url }}?topic=correction);
  a correction is noted on the affected edition with its date, and the next edition carries it.

## Cities, work mode, pay and skills

Since 25 November 2026 every role we read carries the city and country its posting names, its work mode, its advertised
pay range and the skills its description names. The [hiring by city]({{ '/data/cities/' | relative_url }}), [salary benchmarks]({{ '/data/salaries/' | relative_url }})
and [skills in demand]({{ '/data/skills/' | relative_url }}) pages are recomputed each week from one daily read, over the same companies as the benchmark; the date of that read is at the top of each page.

- **City.** Taken from the vendor's structured address where there is one, otherwise from the location text. A role counts
  once, in the first city its posting names. Spellings of one city are merged (NYC and New York City, München and Munich); a
  city written without a country takes the country most of its other roles name. A city is listed only when five or more
  companies are hiring there. "Washington" is Washington, DC: almost all of its postings name DC; the few that give only
  "Washington" are counted with it.
- **Work mode.** Remote, hybrid or on-site from the vendor's field (Lever, Ashby, SmartRecruiters, Recruitee) or, where the
  vendor has none (Greenhouse, Personio), from words in the title or location. Shares are of the roles that state a mode; the
  pages say how many do.
- **New roles.** First seen (or posted, where the vendor publishes a date) in the last seven days, counted only at companies
  we have read for longer than that.
- **Pay.** The range as the posting states it. Postings rarely say whether it is base salary or, as in many sales roles,
  on-target earnings including commission, so the two are not separated; equity is not counted. Where a Greenhouse posting
  lists several ranges (for example by location), the first one is used. Pay is read from Greenhouse, Lever, Ashby and
  Recruitee; SmartRecruiters publishes pay only on each posting's own page, which we do not read yet, and Personio's feed
  carries no pay, so their roles are not in the pay figures. Lever and Ashby ranges written only in the description text
  are not read. Each row shows three figures: the **median** (each role counted at the midpoint of its range), the
  **typical range** (the median posted minimum to the median posted maximum) and the **high end** (one role in ten has
  a range top at or above it; it is not the highest salary posted). The salaries page uses roles located in the United States:
  the posting, or the job board's own country field, places the role in the US (a US city or state, or "Remote US"); a
  remote posting with no country is left out. Each city page, and the city table on the front page, shows pay for the
  roles that name that city, in that country's currency, under the same rule of 30 roles from 8 companies; city figures are never converted or combined with the US figures.
  Hourly rates
  are a separate figure, never converted into salaries. A title and range that one company posts several times counts
  once, after the US filter. Levels come from words in the title and are compared within one function at a time; the
  salaries page lists the main words (for example "Member of Technical Staff" and "Solutions Architect" carry no level,
  "Chief of Staff" is not C-level, and "Associate" is not entry level for lawyers, physicians, dentists and veterinarians, or at a law firm). A figure needs 30 roles
  from 8 companies, and no single company may supply more than half of it. Unreadable or implausible ranges are dropped:
  a yearly figure below $10,000 or above $2 million, or a top more than five times the bottom. Figures are rounded half
  up ($162,500 shows as $163k).
- **Skills.** Each description is matched against one fixed vocabulary of about 480 terms (languages, frameworks, cloud and
  data platforms, business tools, methods, certifications, licenses and spoken languages); short or ambiguous names match
  only in their exact form. The skills page is published once nine in ten descriptions have been read with the vocabulary.

## What the numbers cannot tell you

- Only companies on the six vendors are covered. Companies with a custom careers site, or on Workday, iCIMS,
  Workable and the like, are not tracked daily; the sample leans to venture-backed technology companies.
- A posting is not a hire. Days-to-fill measures how long a role stays advertised.
- Titles and departments are classified by keywords; roles neither one places land in "Other".
- Industry and company-size breakdowns exist only for the Y Combinator subset, where the public directory provides them.
- Pay is what a posting advertises, and only some postings advertise it; cities are the first one a posting names.
- Daily history is short: it starts on {{ site.coverage.daily_since | date: "%-d %B %Y" }} ({{ site.coverage.companies_before }} companies) and
  {{ site.coverage.companies_since | date: "%-d %B %Y" }} (the full {{ site.coverage.companies }}); the YC subset ({{ site.coverage.yc_subset }} companies) has been
  read since {{ site.coverage.yc_subset_since | date: "%-d %B %Y" }}. The history-based figures for every company fill in through December 2026.

## Terms used across the site

- **Tracked, in the benchmark.** A tracked company is one whose board we read every day; the daily files hold one line per
  tracked company, excluded boards included. The benchmark (the report's findings, charts, headline numbers and tables, the
  lists and the data pages) leaves out the tracked companies tagged as large employers, staffing and recruiting agencies,
  franchise networks, hospitals, universities, public bodies and test boards: 284 on 23 November 2026, leaving 21,598 in
  the benchmark. A count on this site is a benchmark count unless it says "tracked"; the edition of 23 November 2026 labels
  its benchmark count of 21,598 "companies tracked", so read that as the benchmark count.
- **Adding roles, closing roles, cuts.** Any net change in a company's open roles over the window named. A closed role was
  filled or withdrawn; we cannot tell which, and nothing on this site is a statement about staff numbers.
- **Accelerating, contracting.** The report's thresholds, set out under Signal above: accelerating when open roles rose by a
  fifth or more over the window and at least 3 roles opened; contracting when they fell by a fifth or more; any smaller
  change is steady. The daily files apply a day-to-day rule with its own thresholds, set out under Signal above.
- **Remote role.** In the report and on the front page, a role whose location or remote flag says remote, counted over all
  open roles. On the data pages, a role whose posting states remote, counted over the roles that state a work mode.
- **Fully remote company.** A company with 10 or more open roles of which 99.5% or more are flagged remote. The fully remote
  list adds an upper limit of 300 open roles, because a fully remote board that size is rarely one startup, so its count
  is a little lower than the report's.
- **Mid (in the report's seniority mix) and "Title names no level" (on the salaries pages).** The same group: a title
  with no level word in it, such as "Software Engineer" or "Account Executive". It spans every level and is not "mid-level".
- **Days-to-fill.** The days a posting stayed up before it came down, as defined above; not the time to hire.

## Quoting the reports

Reports are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite as
"Agilityy Research, Hiring Pulse, 23 November 2026" (the edition date) with a link to the report. Found an error or have a
question about a definition? [Contact us]({{ '/contact/' | relative_url }}).

## Next

- Read [this week's report]({{ '/reports/latest/' | relative_url }}), measured exactly as described here.
- Want the rows behind it, for your own companies and days? See [get the data]({{ '/get-the-data/' | relative_url }}).
