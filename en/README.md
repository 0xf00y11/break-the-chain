---
title: "Break the Chain — English overview"
---


# Break the Chain

### Incident Response Across the Full Cycle

This is the English overview of a book being written in Chinese, in public, in drafts. The chapters themselves are in Chinese; links below go to them.

## What the book is

An attack is a chain: get in, land, escalate, move, take what you came for, leave. I don't believe anyone keeps attackers outside the door forever — there are too many doors. What defenders actually do is find out where the chain broke: at the door is best; in the middle costs less; at the end, at least the evidence and the people are still there. Incident response is that work.

The book walks the whole cycle — before, during, after — and stays honest about the parts that are judgement calls rather than checkboxes.

## Who it is for

- Someone who got the 2 a.m. call for the first time and doesn't know what to do first.
- Someone who has done this for years and wants the process in their hands straightened out.

I have worked both sides of this — offense and defense — and I am not a famous name. This is not a textbook written from ten thousand feet; it is a record of nights spent, mistakes made, and what looked obvious only afterwards.

## Rules the book is written by

- **Order:** explain it first, then the craft, then the cases — Science, Method, Practice.
- **Every chapter opens with a story:** what happened, what the call was at the time. Then the breakdown, then a one-page checklist you can copy.
- **No false first-person:** where a story is a composite built from typical cases rather than a case I worked, it is marked as such.
- **A "mechanics and maths" section in each part:** why it works, and where the reasoning breaks.
- **Every chapter ends with "What changes in the AI era":** which steps can go to a model, and which still need a human signature.

## Contents

### Part 1 — Science: the full cycle (9 chapters)

| # | Chapter | What it covers | Status |
|---|---|---|---|
| 01 | The alert goes off: what incident response really is | grading, roles and chain of command, alerts as a probability problem, MTTD/MTTA/MTTR | draft |
| 02 | The full cycle: before, during, after | five frameworks side by side (NIST SP 800-61, SANS PICERL, PDCERF, WPDRRC), attack graphs and min-cut, turning risk into money | draft |
| 03 | Before: how attackers get in | exposure, three entry types, ATT&CK order, traces in logs, entropy and anomaly detection | draft |
| 04 | During: one night inside a case | hour-by-hour from 23:40 to 06:00: what to ask first, what was got wrong, where it could have stopped earlier | draft |
| 05 | During: where the evidence is | evidence classes and order of volatility, host / application / network sources, forensic pitfalls | to write |
| 06 | During: keep the business or keep the scene | the stop-loss decision tree, ways to isolate, how to talk to the business side | to write |
| 07 | During: contain, block, clean, restore | containment vs eradication, confirm the entry before cleaning, verify first, reopen last | to write |
| 08 | After: who reads the report | the management version and the post-mortem version, fact vs inference, "not found" is not "did not happen" | to write |
| 09 | After: from one incident to one line of defense | the review meeting, improvements in monitoring / baselines / permissions, detection rules, drills | to write |

### Part 2 — Method (by phase)

- Assets and exposure: know what you own (CTEM; EPSS / KEV; CBOM; post-quantum)
- Logging and monitoring: collect what matters, quiet the noise (OCSF, Sigma, EWMA / CUSUM)
- Playbooks, drills and authorization boundaries (ATT&CK, D3FEND, purple team, FAIR)
- Host triage: processes, startup items, scheduled tasks, traces in history (ATT&CK IDs, causal partial order)
- Log analysis: system, web, database (graph correlation, Bayesian confidence)
- Evidence collection and preservation: what to take first, how to keep the chain (SHA-256, hash chains / Merkle trees)
- Memory and disk forensics: when you must (entropy, steganography, timestamps)
- Traffic and connection analysis without a packet capture (DNS entropy, beacon periodicity, JA3 / JA4)
- Malware triage (fuzzy hashing, embedding clusters, YARA)
- Containment and isolation (min-cut, Stackelberg game)
- AI-assisted analysis: what can go to a model and what cannot (PR evaluation, prompt injection, MCP)
- Recovery and verification: verify first, ramp up, then reopen traffic (RPO / RTO, control charts)
- After-action review: cause vs correlation, Pareto
- Reporting and communication: to engineers, to management, to customers (ALE / FAIR, Monte Carlo)
- Detection rule iteration and alert tuning (Sigma, FDR, shadow mode)

### Part 3 — Practice: 24 cases across the whole cycle

- Boundary and web: webshell to full-site takeover; deserialization through one login endpoint; upload and file inclusion; unauthenticated middleware admin; credential stuffing; API authorization bypass and crawling
- Endpoint, persistence and ransomware: ransomware from detection to chain-break and recovery; double extortion; cryptomining from CPU alert to cleanup; fileless attacks (memory-resident shells, process injection); a webshell that stayed for three years
- Internal networks, identity and edge: lateral movement from one host to a subnet; domain controller compromise (Kerberos tickets, golden ticket); edge devices as the door (VPN, firewall); outsourced and shadow IT
- Cloud, containers and supply chain: cloud credentials leaked to GitHub (AK/SK); Kubernetes from exposed dashboard to cluster loss; supply-chain poisoning in npm / PyPI; CI/CD abuse
- Phishing, deepfakes and AI: phishing from one email to an internal spread; BEC and deepfakes on a video call; AI incidents (prompt injection, agent overreach, model call chains)
- Data and insiders: exposed buckets and databases; the insider who bulk-exports before leaving

## Read the chapters (Chinese)

- [01 The alert goes off](../part1-science/01-what-is-incident-response.md)
- [02 The full cycle](../part1-science/02-full-lifecycle.md)
- [03 Before: how attackers get in](../part1-science/03-how-attackers-get-in.md)
- [04 During: one night inside a case](../part1-science/04-one-night.md)
- [Part 1 index (with per-chapter outline)](../part1-science/README.md)

## Status

Part 1: 4 of 9 chapters drafted. Parts 2 and 3: outlined only.

The Chinese text is the source. There is no full English edition yet — this page is the overview, and a translation of Part 1 may come after Part 1 is finished.

Corrections are welcome: open an issue on GitHub.

## Licence

CC BY-NC-SA 4.0. Attribution, non-commercial, share-alike. Please credit the author and link back; for commercial use, contact the author.