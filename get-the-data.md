---
title: "Get the data: every company's daily hiring numbers"
description: "Every tracked company's open roles, roles opened and closed, growth, pay and work mode, as files each morning. The data behind Hiring Pulse, free by e-mail during the beta."
permalink: /get-the-data/
jsonld: dataset
dataset_name: "Hiring Pulse daily hiring signals and job events"
seo_title: "Get the daily hiring data"
---
# The daily files

The weekly report is one view of what we collect. Underneath it is a daily record of every tracked company: how many
roles it has open, which ones it opened and closed, and whether it is growing or cutting. This page is how you get it.

{% if site.beta_signup_action != "" %}
<p id="beta-thanks" class="beta-thanks card"><b>Thanks.</b> Check your inbox for the confirmation e-mail and click its link; the next morning's files arrive before the US workday starts. Nothing there? Look in the spam folder, or sign up again below.</p>

## Free during the beta: every company, every day, by e-mail

Until {{ site.beta_end | date: "%-d %B %Y" }}, the whole daily record is free. Sign up with a work e-mail, your role and one line on
what you would use it for, confirm the address from the e-mail we send, and every morning before the US workday starts you get:

- **Who moved.** The companies that added and cut the most roles since the day before, with their open-role counts.
- **Two files for the day**, as CSV (opens in Excel or Google Sheets). *daily_signals*: one line per tracked company,
  with its open roles, roles opened and closed, growth, how long its roles stay open, its mix of functions and seniority,
  its AI/ML and remote shares, its pay fields, and a one-word signal for the change since the day before (accelerating,
  steady, flat or contracting; the thresholds are in the [methodology]({{ '/methodology/' | relative_url }})).
  *job_events*: one line per role opened or closed, with its title, department, location, remote flag and posting URL.
  Both files start with the columns of the [free samples]({{ '/for-data-teams/' | relative_url }}#free-sample); the pay
  columns and the city, country and work-mode columns follow.
- **The six days before**, linked in the same e-mail. Every link works for 7 days, so a missed morning costs nothing.

Each e-mail ends with one question. Replies reach a person, and what you say shapes the paid version. After the
beta the daily files become a paid subscription; we will write two weeks before the end date with the terms, and nothing
is charged unless you choose to subscribe then.

{% include beta-signup.html short=true %}

{% endif %}
{%- if site.stripe_payment_link != "" %}
## Hiring Pulse Daily: everything, every day, $99 a month

For teams that want the whole benchmark every morning: a flat plan, billed by Stripe,
cancel any time.

- Every tracked company, every day: `daily_signals` (one row per company per day) and `job_events` (one row per role
  opened or closed), the latest day plus the previous 30 days, as CSV and JSON, the same columns as the
  [free sample]({{ '/for-data-teams/' | relative_url }}#free-sample).
- New files every morning, before the US workday starts. One URL per file with your key, for `curl`, Python, a scheduled job or a Google Sheet
  (`IMPORTDATA`). The key is shown once after checkout; the welcome page has copy-paste examples.
- Card, invoices and cancellation in the Stripe customer portal, linked from the welcome page.

<p><a class="btn" href="{{ site.stripe_payment_link }}">Subscribe to Hiring Pulse Daily, $99 a month</a></p>

{% endif %}
## Something else: the whole history or a custom cut

Daily history starts on {{ site.coverage.daily_since | date: "%-d %B %Y" }} ({{ site.coverage.companies_before }} companies) and {{ site.coverage.companies_since | date: "%-d %B %Y" }} (the full {{ site.coverage.companies }}), and grows by one day every day. If you need it as files
in your own storage, a regular feed into your warehouse, or a cut of particular companies, industries or days,
say what it is for and roughly what you need. Journalists and researchers usually get a cut free, with attribution.
The column list and loading notes are on [For data teams]({{ '/for-data-teams/' | relative_url }}).

<p><a class="btn" href="{{ '/contact/' | relative_url }}?topic=data">Ask for the history or a custom cut</a> <a class="btn alt" href="{{ '/contact/' | relative_url }}?topic=api">I would want a feed or an API</a> <a class="btn alt" href="{{ '/contact/' | relative_url }}?topic=research">Discuss a research brief</a></p>

A feed into your warehouse and an API do not exist yet. Which teams ask for them, and how they would use them, decide
whether we build them; the daily files and history cuts are what you can have today.

## Free samples, no sign-up needed

- [Daily signals sample]({{ '/samples/daily-signals/' | relative_url }}): 200 companies from one day of collection, the first 24 columns of the daily file (the files add location and pay columns after them).
- [Job events sample]({{ '/samples/job-events/' | relative_url }}): the roles opened and closed on the same day.
- The [weekly reports]({{ '/reports/' | relative_url }}) themselves are the best preview of what the history supports.


## Terms for the data

- **Custom deliveries** (history cuts, files, a warehouse share) are licensed for internal use by the buying organization. Raw rows may not be
  redistributed or resold; aggregates and derived metrics may be published with attribution to Agilityy Research.
{%- if site.beta_signup_action != "" %}
- **Free beta files** (by e-mail, until {{ site.beta_end | date: "%-d %B %Y" }}) are licensed on the same terms, for internal use by the
  subscriber's organization. Provided as is, read from public job boards once a day, with no guarantee that every
  board answered on a given day. Unsubscribe at any time from any e-mail.
{%- endif %}
- **Support**: replies within two working days; a private channel on request.
{%- if site.stripe_payment_link != "" %}
- **Hiring Pulse Daily subscribers**: the files are licensed for internal use by the subscribing organization; raw rows
  may not be redistributed or resold, aggregates and derived metrics may be published with attribution. Cancel any time
  in the customer portal; access runs to the end of the paid month. The data is provided as is, read from public job
  boards once a day, with no guarantee that every board answered on a given day; the daily quality checks are on the
  methodology page. Support within two working days.
{%- endif %}

## Next

{% if site.beta_signup_action != "" -%}
<p><a class="btn" href="#beta">Get the daily files free</a> <a class="btn alt" href="{{ '/contact/' | relative_url }}">Ask for something else</a></p>
{%- elsif site.stripe_payment_link != "" -%}
<p><a class="btn" href="{{ site.stripe_payment_link }}">Subscribe to Hiring Pulse Daily, $99 a month</a> <a class="btn alt" href="{{ '/contact/' | relative_url }}">Ask for something else</a></p>
{%- else -%}
<p><a class="btn" href="{{ '/contact/' | relative_url }}">Ask for the data</a></p>
{%- endif %}

Loading the files into a warehouse, or need the column list first? See [For data teams]({{ '/for-data-teams/' | relative_url }}).
