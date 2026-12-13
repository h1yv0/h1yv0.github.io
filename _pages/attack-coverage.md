---
permalink: /attack-coverage/
title: "MITRE ATT&CK Coverage"
author_profile: true
---

{% include base_path %}
{% assign cov = site.data.coverage %}
{% assign total = cov.techniques | size %}
{% assign n_validated = cov.techniques | where: "status", "validated" | size %}
{% assign n_tested = cov.techniques | where: "status", "tested" | size %}
{% assign n_partial = cov.techniques | where: "status", "partial" | size %}
{% assign n_gap = total | minus: n_validated | minus: n_tested | minus: n_partial %}

Every technique that appears in my projects, in one table, with an honest status. A technique that was only simulated, or that a rule missed, is listed as such rather than counted as covered.

Techniques follow MITRE ATT&CK Enterprise. Where two projects touch the same technique, each gets its own row because the evidence is different.

<div class="stats">
  <div class="stat"><span class="stat__num">{{ n_validated | plus: n_tested }}</span><span class="stat__label">Rows with a validated or tested rule</span></div>
  <div class="stat"><span class="stat__num">{{ n_partial }}</span><span class="stat__label">Rule logic only (partial)</span></div>
  <div class="stat"><span class="stat__num">{{ n_gap }}</span><span class="stat__label">Gaps: simulated, missed or out of scope</span></div>
</div>

## Status definitions

<ul class="legend">
{% for s in cov.statuses %}<li><span class="status status--{{ s[0] }}">{{ s[1].label }}</span>{{ s[1].meaning }}</li>
{% endfor %}</ul>

## Coverage by tactic

{% include coverage-table.html %}

## How to read this

- **Endpoint vs network.** Endpoint rows come from Sysmon events in Elastic SIEM; network rows come from Suricata EVE JSON. T1046 is the one Discovery technique seen from the network side, because a scan touches many hosts but leaves little on any single one.
- **Biggest gaps.** Initial access (phishing, user execution) is simulated but not detected, and nothing yet covers credential access on Windows. Those are the next detection targets.
- **Team work is labelled.** Two Suricata scenarios (T1021.002, T1071.004) were written by a teammate and are marked as such.
