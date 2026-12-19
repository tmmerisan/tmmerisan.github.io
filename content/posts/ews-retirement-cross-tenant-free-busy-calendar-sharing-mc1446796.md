---
title: "EWS Retirement: Cross-Tenant Free/Busy, MailTips and Calendar Sharing (MC1446796)"
date: 2026-12-19
draft: false
categories: ["post"]
tags: ["Exchange Online", "EWS", "Calendar Sharing", "Cross-Tenant Access Policy", "Message Center", "MC1446796"]
description: "Exchange Web Services is being switched off in stages. If your tenant shares free/busy, MailTips or calendars with other Microsoft 365 tenants, this is what to check and when."
---

## Summary

Exchange Web Services (EWS) in Exchange Online is being disabled gradually, and the final shutdown is **April 1, 2027**. Sharing free/busy, MailTips and calendars with another Microsoft 365 tenant through an Organization Relationship or Sharing Policy depends on EWS, so it has to move to the **Microsoft 365 Cross-Tenant Access Policy**.

Microsoft tracks this in Message Center item **MC1446796**, last updated on December 15, 2026.

## What changes

- **Cross-tenant free/busy and MailTips** (for example out-of-office messages) were planned to move to the new policy by September 2026.
- **Calendar Sharing** was delayed several times. The latest update puts its availability in early December 2026, with government clouds (GCC High and DoD) finishing around mid-January 2027.
- **EWS itself** has been disabled gradually since October 1, 2026. Cross-tenant sharing built on the old configuration can stop working as the change reaches your tenant.

## Who is affected

Any tenant that shares free/busy, MailTips or calendars with another Microsoft 365 organization using these Exchange Online objects:

- Organization Relationships
- Availability Address Spaces
- Sharing Policies

Relationships created by a Multi-Tenant Organization (MTO) appear in the same output, and they need to be migrated like any other.

If you only share calendars inside your own tenant, this item is not about you.

## Check your tenant

Run these read-only checks in Exchange Online PowerShell:

```powershell
Get-OrganizationRelationship | Format-List
Get-SharingPolicy | Format-List
Get-AvailabilityAddressSpace | Format-List
Get-OrganizationConfig | Select-Object EwsEnabled
```

If the first three return nothing, you have no EWS-based cross-tenant sharing to migrate. If they return entries, note which partner tenants they point to.

## What to do

1. **List who you share with.** Use the output above and confirm with each partner organization that the sharing is still needed.
2. **Migrate to the Cross-Tenant Access Policy.** Follow the migration guidance Microsoft links from MC1446796.
3. **Coordinate with the other side.** For two-way sharing, both tenants must configure the new policy and disable the old sharing configuration. One side doing it alone will not work in both directions.
4. **Test.** Check free/busy lookups, MailTips and a shared calendar in both directions before you remove anything old.

## If you cannot migrate yet

Microsoft documents a way out: set `EWSEnabled = True`, which keeps the current sharing alive until the final shutdown on **April 1, 2027**.

Treat it as a safety net, not a plan. It ends on that date, and after the final shutdown administrators can no longer turn EWS back on. Also be careful with the setting: since October, `EWSEnabled = True` with an empty allow list of applications blocks EWS access for apps, while cross-tenant calendar sharing is handled separately from that allow list.

## Dates to remember

- **October 1, 2026:** EWS starts being disabled in Exchange Online.
- **Early December 2026:** Calendar Sharing via Cross-Tenant Access Policy, per the latest update.
- **Mid-January 2027:** expected completion in GCC High and DoD.
- **April 1, 2027:** final EWS shutdown.

Dates in this message have moved before, so check the Message Center item for your own tenant.

## Sources

- Microsoft Message Center, MC1446796, *Migrate Free/Busy, MailTips, and Calendar Sharing before EWS deprecation* (updated December 15, 2026), via [Message Center Archive](https://mc.merill.net/message/MC1446796)
- Microsoft Q&A, [Is Multi Tenant Organization impacted by EWS deprecation](https://learn.microsoft.com/en-us/answers/questions/5998403/is-multi-tenant-organization-impacted-by-ews-depre)
