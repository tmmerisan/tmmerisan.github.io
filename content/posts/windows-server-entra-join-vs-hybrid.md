---
title: "Windows Server and Entra ID Join: What Works Today and When Hybrid Join Still Applies"
date: 2026-12-03
draft: false
categories: ["post"]
tags: ["Windows Server", "Microsoft Entra ID", "Intune", "Hybrid Join", "Azure Arc", "Modern Workplace"]
description: "Which routes exist today to give a Windows Server an Entra identity, what the Intune server management preview actually covers, and when a domain-joined server should stay hybrid joined."
---

*Status as of December 3, 2026. Part of this is still in preview and the details will move, so check the references before acting on it.*

Every few months a headline says Windows Server can finally join Entra ID, and every time the details turn out to be narrower than the headline. This round came out of Ignite, so I went to the sources before deciding whether anyone should change anything.

## The short version

- **Intune management of Windows Server is in Insider preview.** It applies to Windows Server Insider Preview builds, and Microsoft's own guidance is to try it in a non-production environment.
- **Entra join for released Windows Server exists, but through specific routes:** Azure VMs, and Azure Arc-enabled servers on Windows Server 2025.
- **Anything that depends on domain services stays domain-joined.** Hybrid join is still the answer for those servers.

I wouldn't redesign a production server fleet around the Intune preview yet.

## What exists today

| Route | What you get | Status |
|---|---|---|
| Windows Server VM in Azure (2019 or later, not Server Core) | Entra sign-in and join through "Login with Microsoft Entra ID" | Established, per Microsoft Q&A guidance |
| Azure Arc-enabled Windows Server 2025, anywhere | Entra join and sign-in. The server can't also be joined to AD, hybrid joined or joined to Entra Domain Services | GA for Server 2025, per a reply from the Windows Server team |
| AD domain-joined server with Entra Connect | Hybrid Entra join, the traditional path | Established |
| Intune management of eligible servers | Policies, apps, compliance and Windows Autopatch for Entra-joined or hybrid-joined servers | Insider preview |

The Intune row is the new one. Microsoft's Ignite post describes it as bringing eligible servers into the same cloud-management workflows as PCs, with edge and branch servers and persistent virtual desktop sessions as the named scenarios. Secondary write-ups cite Windows Server vNext Insider Preview build 29621.1000 or later, Desktop Experience, on physical servers or VMs. Microsoft's announcement doesn't list existing Server 2022 or 2025 installations as eligible.

## When hybrid join (or plain AD) still applies

This part is my own take, not Microsoft's:

- The server hosts or depends on domain services: file shares with AD ACLs, RDS, NPS, SQL with Windows authentication, anything that needs Kerberos or NTLM from the server's side.
- You need Group Policy on that server.
- It's a domain controller or sits right next to the domain infrastructure.
- It runs applications that require domain membership.

For these, Entra join doesn't remove the dependency. It only moves the identity question somewhere else.

## Where Entra join and Intune could simplify things

- Edge and branch servers that only need to be configured, patched and kept compliant, with no AD dependencies.
- Persistent VDI hosts.
- Cloud-first sites with no local AD to maintain.
- Teams that want servers and PCs reported in one place, with Autopatch covering both.

If an Arc-enabled server fits the Server 2025 route, remember the constraint: it can't be AD-joined or hybrid joined at the same time.

## Trying the Intune preview in a lab

Use a test tenant and a non-production server. These steps come from Microsoft's Ignite post and independent walk-throughs of the preview. I haven't run them myself.

1. Register for the Windows Server Insider Program and install an eligible Insider build on a test server.
2. In the Intune admin center, go to Devices > Enrollment > Device platform restriction > Windows restrictions and allow Server devices. Server enrollment is disabled by default.
3. Go to Devices > Enrollment > Windows > Automatic Enrollment and set the MDM user scope to your pilot users.
4. On the server, open Settings > Accounts > Access work or school, add a work or school account and complete the Entra join and enrollment. Hybrid-joined servers use Group Policy auto-enrollment instead.
5. Check that the server shows up in Entra devices with the expected join type, appears in Intune as a Windows Server device, and completes a manual sync.

Reported remote actions on enrolled servers include sync, restart, BitLocker key rotation, local admin password rotation, diagnostics collection and Defender scan and update.

## Before you allow server enrollment

Once servers can enroll, they can be hit by whatever is already assigned in Intune. Review your Windows 11 policies, apps and compliance rules before you change the enrollment restriction, especially anything assigned to all devices or all users. A restart action or an update ring meant for laptops is not what you want landing on a server.

## What I couldn't confirm

- Whether and when Intune management reaches released Windows Server 2022 or 2025 installations. The announcement only mentions Insider builds.
- Licensing terms for the preview.
- How an Entra-only server behaves for file-share access and Kerberos-dependent workloads.

Verify these in the current Microsoft documentation before committing to a design.

## References

- [What's new in Microsoft Intune at Microsoft Ignite](https://techcommunity.microsoft.com/blog/microsoftintuneblog/whats-new-in-microsoft-intune-at-ignite/4570003)
- [AAD join Server 2025 (Windows Server Insiders discussion)](https://techcommunity.microsoft.com/discussions/windowsserverinsiders/aad-join-server-2025/4049834)
- [Get started with Windows Server Insider Preview](https://learn.microsoft.com/en-us/windows-server/get-started/get-started-with-windows-server-insiders-preview)
- [Microsoft Entra join overview](https://learn.microsoft.com/entra/identity/devices/concept-directory-join)
- [Managing Windows Server with Intune in preview (AdminDroid walk-through)](https://blog.admindroid.com/?p=22630)
