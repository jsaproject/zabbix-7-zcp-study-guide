# Zabbix 7.0 Certified Professional (ZCP 7.0) — Study Guide

Concise exam notes, domain weights, and quick revision checklist for the **Zabbix 7.0 Certified Professional (ZCP 7.0)** exam.

> Looking to test yourself before booking? Try **[20 free ZCP 7.0 practice questions on PassIT](https://passitstudy.com/en/certifications/zcp_70/)** (no sign-up, instant explanations and domain score breakdown). Also available in [Spanish](https://passitstudy.com/certifications/zcp_70/) and [Portuguese](https://passitstudy.com/pt-br/certifications/zcp_70/).

## Exam Snapshot

| Field | Details |
| :--- | :--- |
| Exam | Zabbix 7.0 Certified Professional (`ZCP 7.0`) |
| Questions | 75 |
| Time limit | 90 minutes |
| Passing score | 60% |
| Official training page | [zabbix.com/training_professional](https://www.zabbix.com/training_professional) |

## Domain Weights

Preprocessing and Low-Level Discovery make up a third of the exam on their own. Plan your study time around the actual weights rather than reading every manual chapter equally.

| Domain | Weight | Focus Areas |
| :--- | :---: | :--- |
| Advanced Preprocessing and Low-Level Discovery | 33% | Dependent items, JSONPath, JavaScript steps, discard unchanged, LLD macros, filters, overrides |
| Autoregistration, Network Discovery, Host Prototypes and VMware | 11% | Active agent autoregistration metadata, discovery actions, VMware collectors and hypervisor/VM prototypes |
| Zabbix Server Configuration | 10% | `zabbix_server.conf` caches, pollers, trappers, history syncers, timeouts, debug levels |
| Advanced Proxy: High Availability and Load Balancing | 9% | Proxy groups (new in 7.0), active vs passive proxies, failover delay, offline buffer modes |
| Zabbix Container Images | 7% | Official Docker images, environment variable mapping, persistent volumes, Compose stacks |
| Frontend Scripts and Communication Encryption | 7% | Global scripts, webhook scripts, PSK vs X.509 certificates across server/proxy/agent |
| Zabbix Introduction and Installation | 6% | Architecture, package repos, DB setup (PostgreSQL/TimescaleDB, MySQL), upgrade order |
| Advanced Agent and Restricting Checks | 5% | Zabbix agent 2 plugins, `AllowKey` / `DenyKey` order of evaluation, UserParameters |
| Zabbix Internals and Performance Tuning | 5% | Internal `zabbix[...]` metrics, queue diagnostics, value cache vs history cache saturation |
| Event Correlation (Trigger-Based and Global) | 4% | Event tags, closing old vs new problems, global correlation conditions |
| Zabbix API | 3% | JSON-RPC 2.0, Bearer token auth (7.0), `host.get`, `item.create`, `history.get` |

See [CHEATSHEET.md](./CHEATSHEET.md) for quick reference parameters, CLI flags, and configuration rules.

## High-Yield Topics for Zabbix 7.0

1. **Master item + dependent items pattern**: Fetch a single JSON/XML payload once (HTTP agent or script item), then fan out dependent items using JSONPath and JavaScript preprocessing. Know how `Discard unchanged with heartbeat` reduces database write load.
2. **LLD overrides vs filters**: Filters decide which discovered entities get created; overrides alter prototype properties (severity, update interval, enabled state, tags) conditionally based on LLD macro values.
3. **Proxy groups (Zabbix 7.0)**: Understand minimum online proxies, failover period, and how hosts are automatically rebalanced across proxies inside a group without manual reassignment.
4. **Agent key restrictions**: `AllowKey` and `DenyKey` are evaluated top to bottom; the first match wins. Always place `AllowKey` rules before a catch-all `DenyKey=*`.
5. **TLS precedence and fallback**: Active checks use `TLSConnect`; passive checks use `TLSAccept`. Unencrypted, PSK, and certificate modes must match on both ends.
6. **Internal self-monitoring**: Watch `zabbix[wcache,values]`, `zabbix[process,history syncer,avg,busy]`, `zabbix[queue]`, and `zabbix[vcache,cache,pfree]`.

## Quick Self-Check Questions

### 1. Proxy High Availability in Zabbix 7.0
Which feature introduced in Zabbix 7.0 provides built-in high availability and automatic host load balancing across multiple proxies?

- A) Server HA cluster node mode
- B) Proxy groups
- C) Distributed node monitoring
- D) Passive proxy chaining

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Proxy groups.**

Zabbix 7.0 introduced native proxy groups to assign hosts to a pool of proxies rather than a single proxy. When a proxy fails or new proxies join, Zabbix Server automatically redistributes hosts according to the group's failover delay and minimum online proxy threshold.

</details>

### 2. Agent Check Restrictions
On a Zabbix agent configuration file, you want to allow only `system.run[df -h]` and block every other remote command. Which order of parameters works?

- A) `DenyKey=system.run[*]` followed by `AllowKey=system.run[df -h]`
- B) `AllowKey=system.run[df -h]` followed by `DenyKey=system.run[*]`
- C) Only `AllowKey=system.run[df -h]` (other `system.run` keys are blocked by default unless explicitly enabled)
- D) Both B and C produce the expected restriction, with B being explicit

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D (and specifically B for explicit rule ordering).**

`AllowKey` and `DenyKey` rules are evaluated sequentially from top to bottom, stopping at the first match. Putting `DenyKey=system.run[*]` first would block `system.run[df -h]` before the `AllowKey` line is ever checked. In Zabbix 5.0+, `system.run[*]` is disabled by default unless explicitly permitted with `AllowKey`.

</details>

### 3. Preprocessing Pipeline
An HTTP agent item collects a 50 KB JSON response every minute and feeds 25 dependent items. What is the main advantage of attaching `Discard unchanged with heartbeat` to the dependent items instead of the master item?

- A) It prevents the HTTP request from running every minute
- B) Unchanged individual metrics are dropped independently while changing metrics still store history
- C) Dependent items cannot run preprocessing steps
- D) It disables trigger evaluation on the host

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B.**

If one field inside the JSON changes every minute (for example, an uptime timestamp), discarding unchanged values on the master item would never trigger. Applying `Discard unchanged with heartbeat` on each dependent item lets stable metrics skip database writes while volatile ones keep updating normally.

</details>

## Suggested 2-Week Study Plan

- **Days 1–4**: Preprocessing steps, dependent items, LLD rules, LLD macros, filters, and overrides (33% of the exam).
- **Days 5–6**: Autoregistration, network discovery, host prototypes, VMware monitoring.
- **Days 7–8**: `zabbix_server.conf` tuning, internal metrics, value/history/trend caches, pollers vs syncers.
- **Days 9–10**: Zabbix 7.0 proxy groups, encryption (PSK/TLS), agent 2, `AllowKey`/`DenyKey`.
- **Days 11–12**: Containers, global scripts, event correlation, Zabbix JSON-RPC API.
- **Days 13–14**: Full timed 75-question mock exams and reviewing missed domains.

## Practice More

- Explained sample questions (no sign-up): **[Read ZCP 7.0 practice questions](https://passitstudy.com/en/certifications/zcp_70/practice/)** ([ES](https://passitstudy.com/certifications/zcp_70/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/zcp_70/practice/))
- Free 20-question timed mock exam: **[Start free ZCP 7.0 practice exam](https://passitstudy.com/en/demo/zcp_70/#demo)**
- Full ZCP 7.0 blueprint and study pack (743 explained questions, flashcards, cheatsheet, and guide in EN/ES/PT, €2.99 one-time for this certification): **[PassIT ZCP 7.0 page](https://passitstudy.com/en/certifications/zcp_70/)**

## Related Free Study Guides

[IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) · [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide) · [AWS AIF-C01](https://github.com/jsaproject/aws-aif-c01-study-guide) · [AWS AIP-C01](https://github.com/jsaproject/aws-aip-c01-study-guide) · [Anthropic Claude Architect (CCAR-F)](https://github.com/jsaproject/anthropic-claude-architect-study-guide) · [Google Cloud Generative AI Leader](https://github.com/jsaproject/gcp-generative-ai-leader-study-guide) · [NVIDIA NCA-GENL](https://github.com/jsaproject/nvidia-nca-genl-study-guide)
