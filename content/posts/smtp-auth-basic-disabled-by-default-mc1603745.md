---
title: "SMTP AUTH Basic Authentication Off by Default: Find Your Printers and Apps Before It Hits (MC1603745)"
date: 2026-12-30
draft: false
categories: ["post"]
tags: ["Exchange Online", "SMTP AUTH", "Basic Authentication", "OAuth", "Message Center", "MC1603745"]
description: "Exchange Online starts disabling Basic authentication for SMTP AUTH by default in late January 2027. How to find what still uses it, and how the 50-mailbox exemption works."
---

## Summary

Exchange Online will disable **Basic authentication for SMTP AUTH client submission** by default. The rollout starts in **late January 2027** and should finish by **mid-March 2027**, reaching tenants gradually. It applies to Worldwide, GCC, GCC High and DoD.

Once it reaches your tenant, anything that sends mail through a mailbox with a username and password stops sending, unless that mailbox has an exemption. Microsoft tracks this in Message Center item **MC1603745**, published on December 23, 2026.

Of all the retirements in the pipeline, this is probably the one that touches the most tenants. Almost every company has a multifunction printer, a scanner or an old application quietly sending mail this way.

## What is affected

- **SMTP AUTH client submission with Basic authentication.** A device or app signs in to a cloud mailbox (usually `smtp.office365.com` on port 587) with a username and password and sends mail through it.
- **Not affected:** SMTP AUTH with OAuth keeps working. Only the Basic part goes away.

Typical suspects:

- Multifunction printers and scan-to-email.
- Line-of-business apps sending notifications or reports.
- Monitoring tools, backup software and alerting scripts.
- Old PowerShell scripts using `Send-MailMessage` with stored credentials.

## Step 1: Find what still uses Basic

Open the **SMTP AUTH Clients Submission report** in the Exchange admin center. It shows which mailboxes are submitting mail through SMTP AUTH and how they authenticate. Export it, and for each mailbox find out what device or application is behind it. The mailbox name rarely tells you. You often have to match the source IP to a printer or a server.

You can also see where SMTP AUTH is allowed at all, with read-only checks in Exchange Online PowerShell:

```powershell
# Tenant-wide setting
Get-TransportConfig | Format-List SmtpClientAuthenticationDisabled

# Mailboxes where SMTP AUTH is explicitly enabled
Get-CASMailbox -ResultSize Unlimited |
    Where-Object { $_.SmtpClientAuthenticationDisabled -eq $false } |
    Select-Object PrimarySmtpAddress
```

These settings tell you where SMTP AUTH is allowed. The report tells you what is actually using it. You need both.

## Step 2: Move to OAuth where you can

Microsoft's recommendation is to move apps and devices to modern authentication (OAuth) wherever possible.

- **Applications you control:** update them to use OAuth for SMTP, or switch to sending through Microsoft Graph.
- **Printers and scanners:** check for firmware that supports OAuth for Microsoft 365. Many recent models do. Older ones may never get it.
- **Devices that will never support OAuth:** plan an alternative way to send, such as a relay that does not depend on a mailbox password. Check Microsoft's SMTP AUTH documentation for the supported options, and test before the deadline.

## Step 3: Use the exemption as a bridge, not a fix

If something can't be migrated in time, Microsoft offers a **self-service exemption**:

- Up to **50 mailboxes**.
- Valid until **March 31, 2027**.
- Requested through a new self-service diagnostic, if you have not already requested an exemption from support.

Two things to keep in mind:

- Setting `SmtpClientAuthenticationDisabled` to `$false` on a mailbox **does not** grant the exemption. Allowing SMTP AUTH and exempting it from the Basic block are different things.
- Microsoft says blocked messages are by design and **do not qualify for urgent support escalation**. If the scanner stops sending on a Monday morning, opening a ticket will not get it back quickly.

Microsoft has also said it will announce a final removal date for SMTP AUTH Basic in the second half of 2027. The exemption buys you weeks, not years.

## Checklist

1. Export the SMTP AUTH Clients Submission report.
2. Map every mailbox in it to a device or application, and name an owner.
3. Move what supports OAuth now.
4. For the rest, choose an alternative sending method and test it.
5. Request the self-service exemption only for what is left, and write down why and until when.
6. Warn the helpdesk: "scan to email doesn't work" tickets will arrive the day the change reaches your tenant.

## Sources

- Microsoft Message Center, MC1603745, *Reminder: SMTP AUTH Basic authentication will be disabled by default starting late January 2027* (December 23, 2026), via [Message Center Archive](https://mc.merill.net/message/MC1603745)
- Microsoft Exchange Team Blog, [Exchange Online SMTP AUTH Basic Authentication Deprecation Timeline](https://techcommunity.microsoft.com/blog/exchange/exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835)
