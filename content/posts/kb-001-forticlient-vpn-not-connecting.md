---
title: "KB-001 - FortiClient VPN Not Connecting - Troubleshooting"
date: 2026-05-17
draft: false
tags: ["VPN", "FortiClient", "Troubleshooting", "Modern Workplace"]
categories: ["kb"]
description: "KB-001 · Symptom, causes and step-by-step resolution"
aliases: ["/posts/kb-001-forticlient-vpn-no-conecta/"]
---

## Symptom

The user opens FortiClient, enters their credentials and cannot connect to the corporate VPN. The most common error is:

> *"Unable to connect to server"*

## Troubleshooting

**1. Check the gateway configuration**
This is the most frequent cause. In FortiClient, go to *Edit connection* and confirm that the server name and port are correct. The port is almost always **443**.

**2. Check the internet connection**
Confirm that the device has network access before going any further.

**3. Validate the corporate credentials**
Check that the user's password has not expired. Verify it in Entra ID or Active Directory, depending on the environment.

**4. Check MFA**
If the environment uses multifactor authentication, confirm that the user has access to their configured verification method and that the approval completes successfully.

**5. Review the FortiClient logs**
Open the logs from the FortiClient interface. They show the exact error and help identify where the connection fails. Official documentation: [docs.fortinet.com](https://docs.fortinet.com)

**6. Close and reopen FortiClient**
Sometimes the client gets stuck in an inconsistent state. Closing it completely and starting it again fixes the problem.

**7. Reinstall FortiClient**
Last resort. Uninstall it completely and reinstall it from the corporate software repository.

## Possible causes

- **Misconfigured gateway**: wrong server or port in the client.
- **Expired password**: the user cannot authenticate.
- **MFA issue**: the second factor is unavailable or does not complete.
- **Client in an inconsistent state**: fixed by closing and reopening it.
- **Corrupted client**: requires a clean reinstall.

## Validation

The user connects to the VPN successfully and can reach corporate resources.
