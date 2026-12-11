---
title: "Contact Agilityy Research: data access, API interest, research"
description: "Ask Agilityy Research for access to the Hiring Pulse data, a feed or an API, or a research brief. Corrections and press questions too. We reply within two days."
permalink: /contact/
seo_title: "Contact Agilityy Research"
---
# Contact

Write to us about access to the data for your organization, a feed or an API into your systems, a research brief, a
correction or a press question. We answer within two working days. Journalists and researchers usually get a cut of the history free, with
attribution.{% if site.beta_signup_action != "" %} Beta subscribers can also reply to any of the daily e-mails.{% endif %}

{% if site.contact_form_action != "" -%}
<div class="beta card" id="contact-form">
<form action="{{ site.contact_form_action }}" method="post" id="contact">
<label><span>Your name</span><input type="text" name="name" maxlength="120" autocomplete="name"></label>
<label><span>Work e-mail</span><input type="email" name="email" autocomplete="email" required></label>
<label><span>Organization</span><input type="text" name="organization" maxlength="120" autocomplete="organization"></label>
<label><span>What is it about?</span><select name="topic" id="contact-topic" required>
<option value="">Choose one</option>
<option value="data">Data access: the history, a cut, or files for my team</option>
<option value="api">A feed or an API: the data into our own systems</option>
<option value="research">Research: a study, a brief, or a recurring report</option>
<option value="correction">A correction or a question about a figure</option>
<option value="press">Press</option>
<option value="other">Something else</option>
</select></label>
<label class="wide"><span id="contact-use-label">What would you use it for?</span><textarea name="intended_use" id="contact-use" rows="3" maxlength="2000" required placeholder="One or two lines is plenty."></textarea></label>
<label class="wide" id="contact-req-wrap"><span>What would you need? <small class="muted">(rough is fine)</small></span><textarea name="requirements" id="contact-req" rows="3" maxlength="2000" placeholder="Which companies, industries or tables; how often; how far back the history should go; how it should arrive."></textarea></label>
<input type="text" name="_gotcha" tabindex="-1" autocomplete="off" aria-hidden="true" style="position:absolute;left:-10000px;width:1px;height:1px;overflow:hidden">
<input type="hidden" name="_t" id="contact-t" value="">
<input type="hidden" name="_subject" id="contact-subject" value="Hiring Pulse: contact">
<input type="hidden" name="_next" id="contact-next" value="{{ '/contact/sent/' | absolute_url }}">
<button type="submit" class="btn">Send</button>
<p class="muted small" id="contact-note" role="alert" hidden></p>
<noscript><p class="muted small">This form needs JavaScript turned on to send.</p></noscript>
</form>
<p class="muted small">Your answers go to the form service and from there to us; nothing else is collected. <a href="{{ '/privacy/' | relative_url }}">Privacy</a>.</p>
</div>
<script>
(function () {
  var f = document.querySelector("form#contact"), sel = document.getElementById("contact-topic"), use = document.getElementById("contact-use"),
      useLabel = document.getElementById("contact-use-label"), req = document.getElementById("contact-req-wrap"), subj = document.getElementById("contact-subject"),
      next = document.getElementById("contact-next");
  if (!f) return;
  var sent = location.origin + "{{ '/contact/sent/' | relative_url }}";
  next.value = sent;
  var SUBJECTS = {data: "Hiring Pulse: data access", api: "Hiring Pulse: feed or API interest", research: "Hiring Pulse: research",
                  correction: "Hiring Pulse: correction", press: "Hiring Pulse: press", other: "Hiring Pulse: contact"};
  var USE = {correction: ["What did you see?", "The page, the figure, and what you expected instead."],
             press: ["What is the story?", "The angle and your deadline."],
             other: ["Your message", ""]};
  function apply() {
    var t = sel.value, u = USE[t] || ["What would you use it for?", "One or two lines is plenty."];
    useLabel.textContent = u[0]; use.placeholder = u[1];
    req.hidden = !(t === "data" || t === "api" || t === "research" || t === "");
    subj.value = SUBJECTS[t] || SUBJECTS.other;
  }
  var q = new URLSearchParams(location.search).get("topic");
  if (q && SUBJECTS[q]) sel.value = q;
  sel.addEventListener("change", apply); apply();
  if (!window.fetch) return;
  // The form endpoint stamps the time the page opened; a message sent within seconds of that, or without it, is not delivered.
  var stamp = document.getElementById("contact-t"), stampAt = 0;
  function getStamp() {
    return fetch(f.action + "?stamp").then(function (r) { return r.json(); })
      .then(function (j) { if (j && j.t) { stamp.value = j.t; stampAt = Date.now(); } }).catch(function () {});
  }
  getStamp();
  var plain = false, note = document.getElementById("contact-note");
  f.addEventListener("submit", function (ev) {
    if (plain) return;
    ev.preventDefault(); var b = f.querySelector("button"); b.disabled = true; b.textContent = "Sending…"; note.hidden = true;
    (stamp.value ? Promise.resolve() : getStamp()).then(function () {
      return new Promise(function (ok) { setTimeout(ok, stamp.value ? Math.max(0, stampAt + 3500 - Date.now()) : 0); });
    }).then(function () { return fetch(f.action, {method: "POST", body: new FormData(f), headers: {"Accept": "application/json"}}); }).then(function (r) {
      return r.json().catch(function () { return null; }).then(function (j) {
        if (r.ok && !(j && j.ok === false)) { location.href = sent; return; }
        // The endpoint answered with a reason (a limit, a missing field): show it here and keep the form as it is.
        note.textContent = (j && j.error) || "The message could not be sent. Please try again in a minute.";
        note.hidden = false; b.disabled = false; b.textContent = "Send";
      });
    }).catch(function () { plain = true; b.disabled = false; b.textContent = "Send"; f.submit(); });
  });
})();
</script>
{%- else -%}
<p class="card" id="contact-address"><b>Write to us:</b> <span id="contact-mail" data-u="data" data-d="agilityy.com">turn on scripts to see the address</span>.
Say what it is about (data access, a feed or an API, research, a correction, press), what you would use it for, and roughly what you need.
<noscript>data [at] agilityy [dot] com</noscript></p>
<script>(function(){var e=document.getElementById("contact-mail");if(!e)return;var a=e.getAttribute("data-u")+"@"+e.getAttribute("data-d");var l=document.createElement("a");l.href="mailto:"+a+"?subject=Hiring%20Pulse";l.textContent=a;e.replaceWith(l);})();</script>
{%- endif %}

## What to expect

- **Data access.** The daily history goes back to {{ site.coverage.daily_since | date: "%-d %B %Y" }}. Cuts
  by company, industry or day, or the whole history as files, are arranged by reply; terms are on
  [get the data]({{ '/get-the-data/' | relative_url }}#terms-for-the-data).
- **A feed or an API.** Neither exists yet. Telling us you would want one, and how, is what decides whether we build it.
- **Research.** A study on a question, a brief for a team, or a recurring report built on the data. We say what the
  history can and cannot support before anything is agreed.

## Before you write

- **The daily data** is free by e-mail during the beta: [get the data]({{ '/get-the-data/' | relative_url }}).
- **How every figure is measured**, and the checks that run each morning: [methodology]({{ '/methodology/' | relative_url }}).
- **Columns, a free sample and loading notes**: [for data teams]({{ '/for-data-teams/' | relative_url }}).
