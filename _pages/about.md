---
permalink: /
title: "Vo Quoc Huy - Information Security Student | Aspiring SOC Analyst"
hide_title: true
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<div class="hero">
  <p class="hero__eyebrow">// SOC · DETECTION ENGINEERING · NETWORK MONITORING</p>
  <h1 class="hero__title">Hi, I'm <span>Võ Quốc Huy</span></h1>
  <p class="hero__lead">Information Security student at PTIT, looking for a <strong>SOC Analyst internship</strong>. I build detections on two kinds of telemetry, <strong>endpoint</strong> (Sysmon to Elastic SIEM) and <strong>network</strong> (Suricata), test them against simulated attacks mapped to <strong>MITRE ATT&amp;CK</strong>, and report what they miss as clearly as what they catch.</p>
  <div class="hero__cta">
    <a class="btn btn--primary" href="{{ site.baseurl }}/portfolio/">View projects</a>
    <a class="btn btn--inverse" href="{{ site.baseurl }}/attack-coverage/">ATT&amp;CK coverage</a>
    <a class="btn btn--inverse" href="https://www.linkedin.com/in/huyvo13032005/" target="_blank" rel="noopener">LinkedIn</a>
    <a class="btn btn--inverse" href="https://github.com/h1yv0" target="_blank" rel="noopener">GitHub</a>
  </div>
</div>

<div class="terminal">
  <div class="terminal__bar"><span></span><span></span><span></span></div>
<pre><code><span class="t-prompt">$</span> whoami
vo-quoc-huy  # PTIT, Information Security, 2023 - present
<span class="t-prompt">$</span> ./status --projects
<span class="t-prompt">[done]</span>    Insider threat detection     Sysmon + Elastic, 6-phase kill chain
<span class="t-prompt">[done]</span>    Sideload Sentinel            T1129 detection, false-negative analysis, SOAR
<span class="t-prompt">[done]</span>    Suricata IDS/IPS for SMB     T1046 East-West, alerts 2986 -> 2
<span class="t-run">[running]</span> Pentest engagement system    findings / evidence / report modules
<span class="t-plan">[next]</span>    Windows credential-access detections, QRadar lab ingestion</code></pre>
</div>

## SOC capability map

Each SOC function below is backed by a project you can open. The NIST CSF 2.0 column shows where the work sits in a standard framework.

| SOC function | NIST CSF 2.0 | What I did | Evidence |
|---|---|---|---|
| Log collection and telemetry | DE.CM | Sysmon config with the event IDs each rule needs (added EID 23 File Delete), Elastic Agent via Fleet; Suricata sensor on a pfSense span port with AF_PACKET tuning, 0% kernel drops | [Insider]({{ site.baseurl }}/portfolio/01-insider-threat-detection/), [Suricata]({{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/) |
| Detection engineering | DE.AE | EQL rules per kill-chain phase, EQL sequences, KQL hunts, Sigma; Suricata signatures SID 1000201/1000202 | [Insider]({{ site.baseurl }}/portfolio/01-insider-threat-detection/), [Sideload]({{ site.baseurl }}/portfolio/02-sideload-sentinel-t1129/), [Suricata]({{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/) |
| Alert tuning (false positives) | DE.AE | Parent-process and path exclusions; Suricata threshold and suppress entries, each with reason, approver and review date. Scan alerts cut from 2986 to 2 with the true positive kept | [Insider]({{ site.baseurl }}/portfolio/01-insider-threat-detection/), [Suricata]({{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/) |
| Detection validation | ID.IM | Atomic Red Team and negative test cases; a false negative found and documented; offline PCAP replay that anyone can rerun | [Sideload]({{ site.baseurl }}/portfolio/02-sideload-sentinel-t1129/), [Suricata]({{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/) |
| Correlation and triage | RS.AN | Six-phase kill-chain correlation (same host and user, 2 h window); SSH brute-force investigation write-up | [Insider]({{ site.baseurl }}/portfolio/01-insider-threat-detection/), [QRadar lab](https://github.com/h1yv0/QRadar_SIEM) (early) |
| Response and notification | RS.CO | Webhook to Telegram playbook with SHA-256 and recommended action, under 5 s in the lab | [Sideload]({{ site.baseurl }}/portfolio/02-sideload-sentinel-t1129/) |
| Detection content maintenance | PR.PS | Nightly rule update with backup, rule count check, `suricata -T`, hot reload and automatic rollback (6/6 tests pass) | [Suricata]({{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/) |
| Adversary knowledge | ID.RA | Exploited MS17-010 in a lab; building a system to manage internal pentest engagements | [Labs]({{ site.baseurl }}/portfolio/#supporting-labs), [Pentest system]({{ site.baseurl }}/portfolio/03-pentest-engagement-management/) |

Technique-level detail is on the [ATT&CK coverage]({{ site.baseurl }}/attack-coverage/) page.

## How I build a detection

1. **Threat:** pick the behavior and its ATT&CK technique.
2. **Telemetry:** check which data source sees it, and confirm the event actually arrives in the SIEM before writing anything.
3. **Logic:** write the rule, then add context (parent process, path, signer, threshold) to cut false positives.
4. **Validate:** run positive *and* negative tests; measure timing before choosing a correlation window.
5. **Report:** state coverage, false negatives and untested parts plainly.

## Technical skills

<div class="cards">
  <div class="card">
    <h3 class="card__title"><i class="fas fa-fw fa-shield-halved"></i>Endpoint monitoring and detection</h3>
    <p>Rule authoring, alert triage, false-positive tuning, ATT&amp;CK mapping.</p>
    <span class="chip">Elastic SIEM</span><span class="chip">Elastic Agent / Fleet</span><span class="chip">Sysmon</span><span class="chip">Windows Event Logs</span><span class="chip">EQL</span><span class="chip">KQL</span><span class="chip">Sigma</span>
    <p class="card__used">Used in: <a href="{{ site.baseurl }}/portfolio/01-insider-threat-detection/">Insider</a>, <a href="{{ site.baseurl }}/portfolio/02-sideload-sentinel-t1129/">Sideload</a></p>
  </div>
  <div class="card">
    <h3 class="card__title"><i class="fas fa-fw fa-network-wired"></i>Network security monitoring</h3>
    <p>Sensor placement, signature writing and tuning, packet-level checks.</p>
    <span class="chip">Suricata</span><span class="chip">EVE JSON</span><span class="chip">pfSense</span><span class="chip">Wireshark</span><span class="chip">TCP/IP</span><span class="chip">DNS</span><span class="chip">SMB</span>
    <p class="card__used">Used in: <a href="{{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/">Suricata</a>, pfSense lab</p>
  </div>
  <div class="card">
    <h3 class="card__title"><i class="fas fa-fw fa-bug"></i>Attack simulation</h3>
    <p>Generate realistic telemetry to prove a rule fires, or find out that it does not.</p>
    <span class="chip">Atomic Red Team</span><span class="chip">Nmap</span><span class="chip">Metasploit</span><span class="chip">Kali Linux</span>
    <p class="card__used">Used in: <a href="{{ site.baseurl }}/portfolio/02-sideload-sentinel-t1129/">Sideload</a>, <a href="{{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/">Suricata</a>, MS17-010 lab</p>
  </div>
  <div class="card">
    <h3 class="card__title"><i class="fas fa-fw fa-terminal"></i>Scripting and automation</h3>
    <p>Automate tests, rule updates and notifications.</p>
    <span class="chip">PowerShell</span><span class="chip">Bash</span><span class="chip">Python</span><span class="chip">Docker</span><span class="chip">SQL</span>
    <p class="card__used">Used in: <a href="{{ site.baseurl }}/portfolio/04-suricata-ids-ips-smb/">Suricata</a> (update and test scripts), <a href="{{ site.baseurl }}/portfolio/02-sideload-sentinel-t1129/">Sideload</a> (SOAR), <a href="{{ site.baseurl }}/portfolio/03-pentest-engagement-management/">Pentest system</a></p>
  </div>
</div>

Also familiar with from coursework: Burp Suite, msfvenom, FLARE-VM, NetworkMiner, VPN configuration, C/C++ and Java (basic).

## Training

CompTIA Security+ (SY0-701) program at Academy IPMAC (2026, with labs), Cisco **Security Operations Center** course (2025), Coursera **Foundations of Cybersecurity** (2025). Details on the [Certifications]({{ site.baseurl }}/certifications/) page.

## Contact

<div class="hero__cta">
  <a class="btn btn--primary" href="https://www.linkedin.com/in/huyvo13032005/" target="_blank" rel="noopener">LinkedIn</a>
  <a class="btn btn--inverse" href="https://github.com/h1yv0" target="_blank" rel="noopener">GitHub</a>
  <a class="btn btn--inverse" href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=huyvo9864@gmail.com" target="_blank" rel="noopener">Email me</a>
</div>

You can also write to me directly at **huyvo9864@gmail.com**.
