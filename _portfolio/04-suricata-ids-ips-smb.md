---
title: "Deploying and Tuning Suricata IDS/IPS for SMB Networks"
excerpt: "Network security course project: a Suricata 8 sensor on a pfSense span port that sees East-West traffic the firewall misses. Custom T1046 scan rules with threshold and suppress tuning cut alerts from 2986 to 2 without losing the true positive; rule updates roll back automatically on failure."
collection: portfolio
status: done
tools: ["Suricata 8", "pfSense", "Ubuntu Server", "AF_PACKET", "EVE JSON", "Wazuh", "Bash", "Scapy", "MITRE ATT&CK"]
order: 4
domain: network
redirect_from:
  - /portfolio/04-snort-suricata-smb/
facts:
  - { label: "Type", value: "Network security course project (team), PTIT, 11/2026 - 12/2026" }
  - { label: "My part", value: "Lab build (pfSense bridge and span port), sensor deployment and tuning (chapter 4), scenario 2: East-West scan detection (T1046), sensor resource measurement" }
  - { label: "Question", value: "Can a small business get useful, low-noise network detection from open-source tools on modest hardware?" }
  - { label: "Telemetry", value: "Suricata EVE JSON (alert, flow, stats) from a mirrored port; alerts forwarded to Wazuh" }
  - { label: "Result", value: "Scan alerts 2986 -> 2 (lab), true positive kept, benign SMB false positives 5 -> 0; peak CPU 3.6%, 0% kernel drops" }
  - { label: "Evidence level", value: "Validated: lab measurements plus an offline PCAP test anyone can rerun" }
links:
  - { label: "Repository", url: "https://github.com/h1yv0/smb-ids-ips-optimization" }
  - { label: "Test results (KB2)", url: "https://github.com/h1yv0/smb-ids-ips-optimization/blob/main/evidence/kb2/RESULTS.md" }
  - { label: "Rules", url: "https://github.com/h1yv0/smb-ids-ips-optimization/blob/main/rules/local.rules" }
  - { label: "Runbook (Vietnamese)", url: "https://github.com/h1yv0/smb-ids-ips-optimization/blob/main/docs/08-runbook-tu-dau-den-cuoi.md" }
---

## Overview

A perimeter firewall only sees traffic that crosses it. Once an attacker controls one workstation, the next step, scanning other machines on the same LAN, never touches the firewall. This project puts a Suricata sensor on a mirrored port so that **East-West** traffic becomes visible, then does the work that makes an IDS usable in a small business: tuning it so that it raises a handful of meaningful alerts instead of thousands.

<div class="stats">
  <div class="stat"><span class="stat__num">2986 → 2</span><span class="stat__label">Scan alerts before / after tuning (lab)</span></div>
  <div class="stat"><span class="stat__num">0%</span><span class="stat__label">Kernel packet drops in every test phase</span></div>
  <div class="stat"><span class="stat__num">6/6</span><span class="stat__label">Rule-update rollback tests passed</span></div>
</div>

## Lab architecture

| Component | Role |
|---|---|
| pfSense CE | Router and firewall; LAN members bridged so a **span port** can copy all LAN traffic |
| Ubuntu Server sensor (4 vCPU, 8 GB) | Suricata 8. Two NICs: management (SSH, log shipping) and a monitoring NIC with **no IP address** |
| Windows server (DC) and client | Targets, each on its own internal network so traffic must pass the bridge |
| Kali Linux | Attacker for the test scenarios (isolated lab only) |
| Wazuh | Receives Suricata alerts and update-failure syslog (teammate's part) |

```
Kali (LAN-CLI) ──┐
                 ├── pfSense bridge ── span port ──> sensor NIC (no IP, promiscuous)
DC   (LAN-SRV) ──┘                                         │
                                                  Suricata (AF_PACKET, workers)
                                                           │ EVE JSON
                                                           v
                                                         Wazuh
```

A detail that cost the most time: if two lab machines share one virtual network, VirtualBox delivers frames directly and they never reach pfSense, so the sensor sees nothing. Each LAN host therefore sits on its own internal network.

## Scenarios and ATT&CK mapping

The three scenarios form one chain: a compromised workstation scans the LAN, moves to the domain controller over SMB, then talks to its C2 over DNS.

| Scenario | Tactic | Technique | Rules | Owner |
|---|---|---|---|---|
| **KB2: East-West scan** | Discovery (TA0007) | **T1046** Network Service Discovery | SID 1000201 (TCP SYN sweep), 1000202 (ICMP sweep) | **Me** |
| KB3: SMB admin share | Lateral Movement (TA0008) | T1021.002 SMB/Windows Admin Shares | SID 1000301, 1000302 | Teammate |
| KB1: DNS tunneling | Command and Control (TA0011) | T1071.004 Application Layer Protocol: DNS | SID 1000101 | Teammate |

Every rule carries `mitre_tactic_id` and `mitre_technique_id` metadata so the SIEM can group alerts by technique. Detecting the chain at **T1046** has the highest value: scanning has to happen before lateral movement, and it is also the noisiest step, which is exactly where tuning matters.

## Detection logic (T1046)

```
alert tcp $HOME_NET any -> $HOME_NET any (msg:"LOCAL East-West TCP SYN sweep (T1046)";
  flow:stateless; flags:S,12;
  threshold:type both, track by_src, count 50, seconds 10;
  classtype:attempted-recon; sid:1000201; rev:1;
  metadata:mitre_tactic_id TA0007, mitre_technique_id T1046;)
```

- `$HOME_NET -> $HOME_NET` targets internal-to-internal traffic. Most ET Open rules are written `$EXTERNAL_NET -> $HOME_NET` and stay silent here, and a wrong `HOME_NET` is the most common reason rules never fire.
- `flags:S,12` matches a pure SYN and ignores the two ECN bits, so `nmap -sS` still matches.
- `threshold: both, 50 in 10 s` needs enough SYNs to look like a scan, then reports **once** per source per 10-second window. A scan lasting about 20 seconds therefore produces 2 alerts.

## Tuning: the decision rule

Each noisy rule goes through the same decision, in this order:

1. Not relevant to this network? **Disable** the rule group (`disable.conf`).
2. Noise from one verified, legitimate source? **Suppress** that exact SID and IP pair.
3. Correct behavior, but repeated too often? **Threshold** it.
4. Otherwise keep it as is.

Tuning lives in `threshold.config` and the `suricata-update` config files, never in the rule files, so the nightly ruleset update cannot overwrite it. Every suppress entry records a reason, an approver and a next review date. For example, the internal vulnerability scanner is exempted **only** from the two scan rules, and is still watched by every other rule.

## Results

Offline test on a reproducible PCAP (7,289 packets, 52 s), three configurations:

| Source | A: no threshold | B: threshold | C: threshold + suppress |
|---|---:|---:|---:|
| Attacker (.50), SID 1000201 | 2997 | 2 | 2 |
| Allow-listed scanner (.250), SID 1000201 | 999 | 1 | 0 |
| Legitimate SMB host (.60), SID 1000201 (negative test) | 5 | 0 | 0 |
| Attacker (.50), SID 1000202 ICMP sweep | 254 | 1 | 1 |
| **Total alerts** | **4255** | **4** | **3** |

On the live lab the same rule went from **2986 to 2** alerts for the attacker. The two remaining alerts are 10 seconds apart, as the threshold intends.

Sensor load, measured per phase as deltas of `kernel_packets` and `kernel_drops`:

| Phase | Avg CPU | Peak CPU | RAM | Kernel drops |
|---|---:|---:|---:|---:|
| Baseline | 0.3% | 0.8% | 430 MB | 0% |
| KB1 DNS tunneling | 0.3% | 1.2% | 440 MB | 0% |
| KB2 nmap of a /24 | 2.3% | 3.1% | 432 MB | 0% |
| KB3 SMB ADMIN$ | 3.0% | 3.6% | 441 MB | 0% |

Configuration: AF_PACKET with mmap and TPACKET_V3, `runmode: workers`, `threads: 2` (one core left for the OS), `cluster_flow`, NIC offloads (GRO/LRO/TSO/GSO) disabled on the monitoring interface.

## Keeping the ruleset healthy

A nightly job (02:30) runs **backup → suricata-update → rule-count check → `suricata -T` → hot reload → health check**. Any failure triggers a rollback and a syslog message to Wazuh. The earlier version only logged "keeping old ruleset" after a failed test, even though `suricata-update` had already overwritten the rules file, so the next restart would have loaded a broken ruleset. The new version restores the backup. Tests: good update applied, failed `suricata -T` rolled back, empty ruleset rolled back (6/6 pass).

## Limitations

- Lab traffic is small. The results show the approach works on modest hardware; they do not represent a network with 100+ users.
- The live-lab packet counter reported in the course report looks too low for a full /24 scan and should be re-measured per phase with the provided script.
- The sensor ran in passive IDS mode on a span port; inline IPS mode was not deployed.
- Only my scenario (T1046) has a published offline test; the other two scenarios belong to a teammate.

## What I learned

- **Visibility first.** A rule cannot fire on traffic the sensor never receives; check the span port and `HOME_NET` before blaming the rule.
- **Tune outside the rule.** `threshold.config` survives updates, and a threshold entry there *replaces* the threshold in the rule. I confirmed that with a test rather than assuming it.
- **Every exception needs an owner and an expiry.** An allow-list with no review date grows into a blind spot.
- **Automation needs a rollback.** An update job that can break the sensor at 02:30 is worse than no automation.

## ATT&CK coverage of this project

{% include coverage-table.html project="suricata" %}
