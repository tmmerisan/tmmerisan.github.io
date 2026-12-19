---
title: "ARTEX: A Technical Review for Defenders"
date: 2026-12-19
draft: false
categories: ["post"]
tags: ["ARTEX", "AI security", "Agentic AI", "Threat detection", "Entra ID", "Microsoft 365"]
description: "How the ARTEX AI pentest framework is built, why it matters, and what it means for anyone defending an Entra and Microsoft 365 tenant. Architecture and detection only, no usage."
---

## Why this post

ARTEX went from an open-source pentest project to a tool used in real intrusions in a few months. I wanted to understand how it is built, because the design says a lot about what defenders will face from this kind of tool, and not only from this one.

This is a review of the architecture and what it means for defense. It is not a guide to running it. I have not run ARTEX or read its original source code. Everything here comes from public analyses, mainly the FBI advisory and Microsoft's write-up, linked at the end.

## Timeline

- **July 2026:** ARTEX is published on GitHub as an autonomous penetration testing framework for authorized testing.
- **Since at least August 2026:** according to the FBI, multiple threat actors use it in real intrusions across finance, government, technology, healthcare and other sectors.
- **October 8, 2026:** the original repository is made unavailable after reports of abuse. Forks and archived copies keep circulating.
- **November 13, 2026:** the FBI publishes FLASH-20261113-001, a TLP:CLEAR advisory on ARTEX. It cites research counting more than 1,600 ARTEX consoles exposed on the internet.
- **November 25, 2026:** Microsoft publishes a detailed breakdown with detection guidance.

## How it is built

ARTEX is not one chatbot suggesting commands. It is a harness that runs a language model in a loop with tools and memory, split into roles:

- **Goals and planner agents.** A natural-language objective is turned into small units of work, often described as "intents".
- **Worker agents.** Specialist agents execute those units with ordinary, well-known security tools.
- **Reporter agent.** Documents each confirmed finding.
- **Memory.** Results are stored as linked graphs of assets and progress, so the planner can decide the next step from what has already been found.
- **Proxy.** Traffic goes through a built-in intercepting proxy that records it, and the agents search those captures later for useful data.
- **Console and storage.** A single Go binary with an embedded Next.js web console and PostgreSQL storage.
- **Model-agnostic.** It does not ship its own model. It connects to whatever LLM the operator configures.

Two details stand out from a design point of view:

1. **Extensibility by design.** Custom tools and MCP servers run as part of the agent. That makes it powerful and it also means that anyone who can reach an exposed console can make it run code. One team reviewing the source also reported a backdoor in prebuilt Docker images, which is a good reminder that "open source" is not the same as "safe to run".
2. **Safeguards that are not enforced.** Scope limits and approval steps in tools like this tend to be optional rather than on by default. Once the human in the loop is removed, nothing technical stops the agent from going beyond what was authorized.

## What actually changes

The techniques are not new. Microsoft states it plainly: ARTEX uses common, existing penetration testing techniques. Scanning, credential testing, privilege escalation, data collection: defenders have known all of it for years.

What changes is **speed and cost**:

- One operator can run many intrusions in parallel.
- The agent retries variations of the same technique in seconds instead of hours.
- A cheap model with weak guardrails is enough, so the skill needed to run a full attack chain drops a lot.

The FBI notes intrusions reaching privileged access in under three hours. A detection that reaches an analyst four hours later was fine against a human operator. It is too late against this.

## What this means for an Entra and Microsoft 365 tenant

**Static indicators age fast.** Known user agents and IP lists from the advisories are worth loading, but Microsoft warns that operators change them to avoid signature-based blocking. Use them as a starting point, not as your detection.

**Behavior is the durable signal.** A wide variety of requests in a short window, many retries of the same action, or a fast jump from discovery to privileged actions. In a tenant, that looks like bursts of Graph or sign-in activity from one identity or one source that no human would produce.

**Valid credentials are the easy path.** Microsoft has also reported agentic tooling, ARTEX included, being used to find exposed secrets and abuse them against Azure and Microsoft 365. An agent that logs in with a working secret does not trigger MFA prompts or phishing alerts. That puts the focus on:

- Service principals and app registrations with long-lived secrets. Rotate them, prefer certificates or managed identities, and remove what nobody owns.
- Secrets in code repositories. Scan for them before someone else does.
- Phishing-resistant MFA and blocking legacy authentication for human accounts.
- Workload identity sign-ins, which many tenants never look at.

**Logs have to be somewhere you can query fast.** Send Entra sign-in and audit logs, including service principal sign-ins, to Log Analytics or your SIEM. Then alert on rate and sequence, not just on single events.

**Containment has to be automatic.** If a response needs a human to wake up and act, it will arrive after the agent has finished. Automated responses such as revoking sessions, disabling a compromised service principal, or requiring reauthentication on high risk are what matches the speed.

Much of this is the same baseline I describe in [Entra Tenant Security Baseline](/posts/entra-tenant-security-baseline/). ARTEX does not make that baseline obsolete. It makes the gaps in it cost more, and faster.

## A thought on defensive design

The same architecture, a planner, workers, memory and a reviewer, can be used in the other direction: read-only agents that audit a tenant's configuration, with the opposite safety defaults. Scope enforced and fail-closed, no write permissions at all, and a step that tries to disprove each finding before a human sees it. The lesson from ARTEX is less "AI agents are dangerous" and more that **safeguards which are optional end up switched off**.

## Sources

- FBI, [FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework](https://www.ic3.gov/CSA/2026/261113.pdf) (November 13, 2026)
- Microsoft Security Blog, [What defenders need to know about ARTEX, the agentic AI framework threat actors abuse](https://microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse) (November 25, 2026)
- Microsoft Security Blog, [Threat actors use agentic AI tooling to find and abuse exposed secrets](https://microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets) (November 5, 2026)
- Upwind, [ARTEX: Dissecting the AI Pentest Agent Attackers Adopted](https://www.upwind.io/blog/deep-dive/artex-dissecting-the-ai-pentest-agent-attackers-adopted)
- Deriv, [ARTEX: Hunting an AI pentest swarm through its own source code](https://derivai.substack.com/p/artex-ai-pentest-threat-hunting)
