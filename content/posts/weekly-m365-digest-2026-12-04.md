---
title: "Weekly M365 Admin Digest: November 27 to December 4, 2026"
date: 2026-12-04
draft: false
categories: ["post"]
tags: ["Weekly Digest", "Microsoft 365", "Message Center", "Intune", "Exchange Online", "Entra ID"]
description: "This week's Microsoft 365 admin changes, with the urgent items first: what is already in effect, what lands in the next two weeks, and a shorter list of things worth doing."
---

Each Friday I go through the Microsoft 365 admin changes that landed or got closer that week, and sort them by how much they can hurt if you ignore them.

The first section is the urgent one: things already in effect or due within two weeks. I checked each of those against the Message Center archive, except one, which I flag below. The second section is a plain list of things worth doing, with no ranking. Those come from third-party summaries and I haven't verified them, so confirm every date in your own Message Center before acting.

## Act first

| When | Item | What to do |
|---|---|---|
| Now | Windows 11 build revisions reach five digits (MC1575953, not confirmed) | Find OS version limits ending in .9999 |
| Dec 1 (in effect) | Exchange Online Admin API v2.0 permissions (MC1540345) | Move apps to the new permissions |
| Dec 8 | Microsoft 365 Copilot in Power BI on by default (MC1546429) | Review the setting, update user guidance |
| Dec 9 | Claude models in Copilot enabled by default for EU and EFTA tenants (MC1546438) | Decide before Microsoft decides for you |
| Dec 14 | OneDrive stops syncing new node_modules folders (MC1558030) | Decide whether to keep the default |
| Dec 15 | Properties blocked in New-Mailbox -Migration (MC1511071) | Check migration scripts |
| Dec 16 | Calendar, People and Files companion apps stop working (MC1474111) | Remove them from managed devices |

### Windows 11 build revisions reaching five digits

I couldn't find MC1575953 in any source I checked, so treat this one as unconfirmed and look for it in your own Message Center. The premise is plausible, though. Microsoft's release information put Windows 11 25H2 at build 26200.9278 in the August 2026 optional update, so revision numbers have been closing in on 9999 for a while.

The risk is simple. If a compliance policy, enrollment restriction, assignment filter, dynamic group or script has a maximum OS version ending in .9999, devices with a five-digit revision can fall outside it and turn noncompliant. With Conditional Access in front of that, noncompliant means blocked.

The check costs nothing: search those places for upper limits ending in .9999. The summary I worked from suggests raising the ceiling to something like 10.0.26200.65535. Confirm the right value against the actual notice before changing production policies.

### Exchange Online Admin API permissions

Microsoft deprecated the old permissions on December 1 for worldwide tenants. The endpoints, API version and supported operations don't change. Only the permission names do:

- Exchange.ManageV2 is replaced by Exchange.AdminAPI.Manage
- Exchange.ManageAsAppV2 is replaced by Exchange.AdminAPI.ManageAsApp

An app that only has the old permissions loses access to the API. To fix it, find the app registrations that use the old permissions, add the new ones, grant admin consent, confirm the Exchange RBAC roles (they still apply, so a missing role gives a 403 even with a valid token), test, and then remove the old permissions. Ask vendors about third-party apps. Government clouds reportedly get more time, until January 1, 2027, but that detail comes from a secondary source.

### Power BI, December 8

On December 8, Microsoft 365 Copilot in Power BI and Fabric, which is still a preview, turns on by default. The standalone Copilot preview retires in January 2027, and the notice says both early and mid-January in different places. Review the tenant settings now and update any user guidance or internal docs that point at the standalone entry points.

### Claude in Copilot, December 9

If you haven't made a selection for Anthropic in the admin center, EU and EFTA tenants get Claude enabled for all users on December 9. The option that allowed it only in Microsoft 365 apps is retired and moves to All users. I wrote this one up separately in [Claude in Copilot Turns On for EU Tenants on December 9](/posts/claude-in-copilot-eu-data-boundary-dec-9/).

### OneDrive and node_modules, December 14

From December 14, OneDrive for Windows and Mac excludes new folders named node_modules from sync by default. Folders that already sync keep syncing, and rollout runs until mid-January. Users get no prompt, so developers who keep projects in synced locations, including through Known Folder Move, may only notice when a dependency folder doesn't show up in OneDrive.

Microsoft says admins can turn the exclusion off with existing OneDrive sync policies. The one to look at is DisableDefaultODIgnoreList, introduced in the August sync release notes. It switches off the whole default exclusion list, not only this entry, so decide whether you want that before using it.

### Exchange migration properties, December 15

Selected properties stopped being returned by Get-Mailbox -Migration and New-Mailbox -Migration in mid-November. On December 15 they can no longer be configured through New-Mailbox -Migration. Check any script or tool that uses the Migration parameter against the property list in Microsoft's documentation, particularly if you run mailbox migration projects.

### Companion apps, December 16

The Calendar, People and Files companion apps stop working on December 16, and Microsoft says they may stop earlier. Remove them from managed devices. No Microsoft 365 data goes with them, and the same information stays available through Outlook, Teams, File Explorer, SharePoint and OneDrive.

## Worth doing, no particular order

These come from third-party summaries and I haven't verified them. Treat them as suggestions.

**Identity**

- Microsoft-provided SMS and voice MFA retires on February 1, 2027. The plan is in [Entra Passkeys by Default and SMS/Voice Retirement](/posts/entra-passkeys-default-sms-voice-retirement/).
- Entra's monthly roundup for November covers the Ignite announcements. Worth reading to see what moved to GA and what is still preview.

**Exchange Online and Defender for Office 365**

- The Exchange Online PowerShell -Credential parameter is listed for retirement in December. Move scripts to app-only, managed identity or interactive sign-in.
- Upgrade the ExchangeOnlineManagement module to 3.10.1 or later before March 26, 2027 (MC1483974).
- .msix and .msixbundle attachments are being blocked in all OWA mailbox policies in early December (MC1488841).
- Defender for Office 365 policies are moving from AND to OR across recipient types. New policies follow it now and existing ones when edited, so review scope before editing (MC1546447).
- SMTP AUTH Basic is being disabled by default for existing tenants and can be re-enabled. Inventory printers, scanners and apps that still depend on it and move them to OAuth. The date is unclear, see below.

**Teams**

- New builds for iOS and iPadOS 17 end in mid-December (MC1556088). Find affected devices and allow upgrades.
- A "Who can record and transcribe" policy arrives in targeted release in mid-December (MC1560924).
- Meeting impersonation warnings roll out mid to late December (MC1530613). Tell users and security.

**Intune**

- Available DDM VPP and line-of-business apps can now be installed from the iOS and iPadOS Company Portal. Company Portal itself has to be deployed as a DDM-managed app.

**Purview and security**

- Priority Cleanup gains a permanent delete that overrides retention and holds (MC1261587). Review who holds those permissions.
- Endpoint DLP restricts file extensions to a predefined list in mid-December (MC1384415).
- The DLP "Instances" location retires on January 6, 2027 (MC1429010). Recreate policies with the dedicated app locations.
- Restricted SharePoint Search and the MDE and XDR Advanced Hunting APIs retire on January 31, 2027 (MC1395311, MC1220762). Plan the move to Restricted Content Discovery and the Graph Security API.

## Dates that conflict

- **SMTP AUTH Basic:** one aggregator says end of December, another says January 2027.
- **Power BI standalone Copilot:** the notice itself says both early and mid-January 2027.
- **Teams retention and Copilot:** mid-January in one source, March 8, 2027 in a Message Center change log (MC1481313).
- **Power BI Q&A retirement:** now February 2027. Some lists still show the old December 2026 date.

## References

- [MC1540345: Update permissions for Exchange Online Admin API](https://mc.merill.net/message/MC1540345)
- [MC1546429: Power BI retiring standalone Copilot experiences](https://mc.merill.net/message/MC1546429)
- [MC1546438: Claude models in Copilot and the EU Data Boundary](https://mc.merill.net/message/MC1546438)
- [MC1558030: OneDrive node_modules excluded from sync by default](https://mc.merill.net/message/MC1558030)
- [MC1511071: Property changes for Exchange Online migration scenarios](https://mc.merill.net/message/MC1511071)
- [MC1474111: Retirement of Microsoft 365 companion apps](https://mc.merill.net/message/MC1474111)
- [Changes to Get-Mailbox and New-Mailbox with the Migration parameter](https://learn.microsoft.com/en-us/exchange/get-new-mailbox-migration)
- [OneDrive sync app release notes](https://learn.microsoft.com/en-us/sharepoint/sync-release-notes)
- [Windows 11 release information](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information)
