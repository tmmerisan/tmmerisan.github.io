---
title: "Claude in Copilot Turns On for EU Tenants on December 9: Make the Call Before Then"
date: 2026-11-16
draft: false
categories: ["post"]
tags: ["Microsoft 365", "Copilot", "Anthropic", "EU Data Boundary", "Compliance", "Admin"]
description: "On December 9, 2026, Microsoft enables Claude models in Copilot by default for eligible EU and EFTA tenants that never made a selection. What changes, where the setting lives, and what to settle with compliance first."
---

Microsoft is about to flip a switch in a lot of European tenants. On December 9, 2026, Claude models in Microsoft Copilot get enabled for every eligible EU and EFTA tenant that never made a selection for Anthropic. If you haven't chosen, Microsoft picks "All users" for you.

This comes from Message Center notice MC1546438, published on November 10 with an act-by date of December 9. Until now Claude has been off by default in these regions, and plenty of organizations kept it that way because the EU Data Boundary didn't cover it. That's the part that's changing, and it's the reason the default is changing with it.

## What changes

- **Early December:** processing for Claude models in Copilot moves into the EU Data Boundary. Before that, Claude isn't covered by the boundary commitment.
- **December 9:** tenants with no Anthropic selection get Claude enabled for all users.
- **The "only in Copilot in Microsoft 365 apps" option is retired.** Tenants using it move to All users on the same date.
- **Choices you already made are kept.** All users, No users and Specific users and groups all stay as they are.
- **If you already use Claude,** your assignments don't change. Processing moves into the boundary on its own once it's available.
- **Anthropic models with Data Retention** have a separate setting and aren't part of this change.

Users who get access can use Claude across Copilot experiences and in Copilot Studio.

Two things deserve attention here. First, not choosing is now a choice, and a fairly big one. Second, if you picked the Microsoft 365 apps option as a middle ground, that middle ground disappears and your tenant widens to All users unless you change it first.

## Where the setting lives

In the Microsoft 365 admin center, go to Copilot > Settings > View all > AI providers operating as Microsoft subprocessors > Anthropic. Pick No users or Specific users and groups, then save. You need the AI Administrator or Global Administrator role to change it.

After December 9 you can change the selection whenever you like, so nothing here is a one-way door. Microsoft also asks you to tell your helpdesk and compliance teams about the change, which is worth doing whatever you decide.

## What I'd settle before choosing

**Is the boundary coverage enough for your workloads?** Coverage starts in early December, not before. One community blog warns that features in preview or Frontier probably still run outside the boundary. Microsoft's notice doesn't say that, so treat it as an open question for Microsoft, especially if you handle regulated data.

**Anthropic is still a Microsoft subprocessor.** Microsoft's Product Terms and Data Protection Addendum apply, but the notice doesn't walk through how that fits GDPR. Whoever owns compliance or data protection should say whether your subprocessor register or impact assessment needs an update.

**Copilot Studio is included.** Access covers agents built in Copilot Studio. Anyone who builds agents could start using Claude without you having decided anything.

## The three options

| Option | Makes sense when | If you get it wrong |
|---|---|---|
| No users | Compliance hasn't ruled yet | Nobody gets Claude. Easy to reverse |
| Specific users and groups | There's real interest and you want a pilot, for example a small IT group | A small group is exposed |
| All users | Compliance signed off and support knows it's coming | Everyone has it, including agent builders |

My take: if compliance hasn't answered by December 9, set No users explicitly and reopen the question afterwards. It's reversible, and it turns a default someone else picked into a decision you can defend. If people are asking for it, a small pilot group is the sensible next step.

If you manage tenants for other organizations, ask the owner before touching the setting. It's their data and their compliance call.

A separate notice, MC1546435, covers UK tenants. Check its dates for any tenant you run there.

## Sources

- [MC1546438: Claude models in Copilot are coming into the EU Data Boundary and will be enabled by default](https://mc.merill.net/message/MC1546438)
- [Bringing Claude models in Microsoft Copilot into the EU Data Boundary](https://www.microsoft.com/en-us/copilot/blog/2026/11/05/bringing-claude-models-in-microsoft-copilot-into-the-eu-data-boundary)
- [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor)
- [EU Data Boundary](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn)
- [Claude in Copilot is coming into the EU Data Boundary (Future Work blog)](https://futurework.blog/2026/11/06/claude-in-eudb/)
- [MC1546435: UK notice](https://mwpro.co.uk/blog/2026/11/10/mc1546435-microsoft-copilot-enables-claude-models-by-default-in-the-uk-and-retires-limited-access-option/)
