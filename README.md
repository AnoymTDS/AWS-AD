# LabCorp — Enterprise IT Lab

**Built by Oluwatobiloba (Tobi) Opikhara, Croydon, London**

A hands-on enterprise IT environment I designed, built and operated to build corporate IT support skills end to end. Rather than studying each tool in isolation, I wired cloud networking, Active Directory, security monitoring, ITIL service desk practice and asset management into one working environment — then hardened the integrations instead of taking insecure shortcuts.

> This is a personal lab, not production. Screenshots are redacted (instance IDs, IP addresses, serial numbers and account identifiers removed). Scope and limitations are stated honestly at the end.

## Architecture overview

```text
                         ┌─────────────────────────────────────────────┐
                         │  AWS VPC (labcorp-vpc, eu-north-1)          │
                         │                                             │
                         │   DC01                  CLIENT01            │
                         │   Windows Server 2025   Windows Server 2025 │
                         │   Domain controller     Domain-joined host  │
                         │   labcorp.local AD      GLPI agent          │
                         │   DNS, Group Policy                         │
                         │        │                    │               │
                         │        │ LDAPS (636)        │ OAuth 2.0     │
                         │        │ read-only bind     │ inventory     │
                         │        ▼                    ▼               │
                         │   LabCorp-GLPI (Ubuntu, Apache/LAMP)        │
                         │   ITAM / CMDB + helpdesk, AD-backed RBAC    │
                         └─────────────────────────────────────────────┘

   Microsoft Entra Cloud Sync agent on DC01 ──► Microsoft Entra ID
   Microsoft Sentinel (brute-force rule, MITRE T1110)
        └──► Azure Logic Apps ──► Jira incident ticket (SOAR)
   ServiceNow ── tiered 1st/2nd line queues, 4-hour P1 resolution SLA
```

![DC01 and CLIENT01 running in AWS EC2](portfolio-images/01-aws-ec2-instances.png)

## What I built, phase by phase

### Phases 1–5 — Cloud networking and Active Directory

- Provisioned a private AWS VPC and deployed **DC01** (domain controller) and **CLIENT01** (domain-joined host), both Windows Server 2025 Datacenter.
- Built the `labcorp.local` Active Directory domain with an OU structure separating users (Finance, HR, IT), groups and workstations, plus Group Policy and DNS.
- Created dedicated accounts, including a separate IT admin account rather than using the built-in Administrator day to day, and a Finance test user to validate share permissions — including verifying that an unauthorised user is correctly denied.
- Installed the Microsoft Entra Cloud Sync agent on DC01 so on-premises identities synchronise to Entra ID.

![Active Directory OU structure](portfolio-images/02-active-directory-ou-structure.png)
![Entra Cloud Sync agent active on DC01](portfolio-images/03-entra-cloud-sync-agent.png)

### Phase 6 — Security operations and SOAR automation

- Wrote a Microsoft Sentinel analytics rule detecting brute-force login attempts (MITRE ATT&CK T1110, Credential Access), summarising failed logons with a KQL threshold and running every five minutes.
- Connected Sentinel to Jira through Azure Logic Apps so a detection automatically creates an incident ticket for the service desk — fixing JSON schema and field-mapping mismatches between the Sentinel payload and Jira's issue requirements along the way.

![Sentinel brute-force analytics rule](portfolio-images/04-sentinel-brute-force-rule.png)
![Jira ticket automatically created from a Sentinel detection](portfolio-images/05-jira-ticket-from-sentinel.png)

### Phase 7 — Enterprise service desk and ITIL incident management

- Configured ServiceNow with tiered 1st Line / 2nd Line assignment groups and corrected the ticket views so required fields are visible during triage.
- Defined a **4-hour P1 resolution SLA** with start, pause and stop conditions, then tested the incident lifecycle from logging and triage through escalation and resolution, with work notes and a published knowledge-base article.

![ServiceNow P1 4-hour resolution SLA completed](portfolio-images/06-servicenow-p1-sla.png)

### Phase 8 — IT asset management, CMDB and OAuth 2.0 automation

- Deployed GLPI on a dedicated Ubuntu EC2 instance (Apache/LAMP) inside the VPC, with security groups restricting internal agent traffic to the VPC.
- Enabled GLPI's High-Level API (legacy API left disabled) and created a **least-privilege OAuth 2.0 client** for inventory agents: client-credentials grant only, inventory scope only — I removed the unnecessary authorization-code grant after spotting it was still enabled.
- Deployed the GLPI Agent unattended via PowerShell/MSI parameters to DC01 and CLIENT01, verifying the service and registry configuration afterwards.
- Confirmed automated hardware, OS and software discovery for both hosts in the CMDB, defined lifecycle statuses (In Use as the automatic default, In Stock, In Repair, Decommissioned) and a cloud location, and validated ITSM-to-CMDB traceability: a helpdesk ticket linked to CLIENT01 with timestamped status transitions (In Use → In Repair → In Use) in the asset audit history.

![GLPI CMDB showing DC01 and CLIENT01 in use](portfolio-images/07-glpi-cmdb-computers.png)
![CLIENT01 audit trail with ticket link and lifecycle transitions](portfolio-images/08-glpi-asset-audit-trail.png)

### Phase 9 — Hardened Active Directory LDAPS integration and RBAC

The integration I am most proud of, because the easy fix was the wrong one:

1. I created a dedicated, read-only AD service account for GLPI to bind with, instead of handing a web application Domain Admin credentials.
2. The first connection test failed: Windows Server 2025 enforces LDAP signing, and the bind was rejected with **"Strong(er) authentication required(8)"**.
3. Rather than weakening the domain controller, I upgraded the integration to **LDAPS (TCP 636)**: issued a TLS server-authentication certificate for the domain controller, trusted it in Ubuntu's system CA store, restricted the security group, and kept certificate verification on.
4. GLPI's LDAP diagnostics then passed **5/5** (TCP, base DN, URI, bind, search). I imported the IT admin and Finance test users from AD and enforced role-based access: the Finance user lands on the Self-Service helpdesk portal, the IT admin on the Super-Admin dashboard — verified with live logins for both.

![LDAP bind rejected because signing is enforced](portfolio-images/09-ldaps-signing-enforced.png)
![LDAPS diagnostics passing 5 of 5](portfolio-images/10-ldaps-tests-5-of-5.png)
![Finance user on the Self-Service portal](portfolio-images/11-glpi-self-service-rbac.png)
![IT admin on the Super-Admin dashboard](portfolio-images/12-glpi-super-admin-dashboard.png)

## Security decisions

- **Least privilege everywhere:** inventory-only OAuth scope, client-credentials grant only, read-only LDAP bind account, dedicated admin account, legacy API disabled.
- **Fix the protocol, not the policy:** when LDAP signing was enforced, I moved to LDAPS with proper CA trust instead of disabling signing or certificate verification.
- **Verify outcomes, not assumptions:** agent service and registry checks after deployment, 5/5 connection diagnostics, live RBAC logins, and audit-trail inspection after status changes.
- **Cost and exposure discipline:** instances are stopped when the lab is not in use; screenshots in this portfolio are redacted and no credentials, addresses or account identifiers are published.

## Troubleshooting stories

**The silent MSI failure.** The GLPI Agent appeared to install silently, but no service or registry keys existed. The cause was a combination of elevated PowerShell starting in `System32` (breaking relative paths) and the installer having been downloaded under a different account. I resolved installer paths dynamically, used `Start-Process -Wait -PassThru` to capture exact MSI exit codes, validated with a visible install mode, and verified the `glpi-agent` service and registry keys directly. Lesson: silent success is not success until you check the end state — and run `hostname` before making changes on a remote server, after an early deployment landed on the wrong host.

**LDAPS signing enforcement.** Covered in Phase 9 above: a failed bind became a lesson in Windows Server 2025 hardening, PKI/TLS trust between Windows and Linux, and resisting the insecure workaround.

**OAuth least privilege.** The inventory client initially held both client-credentials and authorization-code grants. A machine-to-machine agent only needs the former, so I removed the extra grant and scoped the client to inventory only.

**Sentinel → Jira schema mismatches.** Wiring the SOAR pipeline meant aligning Sentinel alert payloads with Jira's required fields through Azure Logic Apps until detections reliably became tickets.

## Skills this demonstrates

**For 1st line / service desk roles:** Active Directory account and OU administration, Group Policy, DNS troubleshooting, Entra ID synchronisation, ServiceNow incident lifecycle and SLA discipline, knowledge-base writing, asset lifecycle management, methodical fault diagnosis with logs and exit codes.

**For junior SOC roles:** Sentinel analytics rules and KQL, MITRE ATT&CK mapping, SOAR automation into ITSM, least-privilege identity design, LDAPS/TLS hardening, security-group network restriction.

**Platforms:** AWS (VPC, EC2, security groups), Windows Server 2025, Active Directory, Microsoft Entra ID, Microsoft Sentinel, Azure Logic Apps, ServiceNow, Jira, GLPI, Ubuntu/Apache, PowerShell.

## Honest scope and limitations

- This is a two-host lab built for learning; it is not production scale and CLIENT01 runs Windows Server 2025 rather than a desktop OS.
- GLPI web access in the lab runs over HTTP inside the VPC; HTTPS for GLPI and Group Policy-based agent rollout are identified next steps, not completed work.
- Some earlier-phase automation (for example joiner/mover/leaver scripting) is part of my wider lab practice; the evidence in this portfolio focuses on the integrations I can show end to end.
- I do not yet hold a vendor certification; this project is the practical evidence I am pairing with certification study.

## About me

I'm Tobi Opikhara, based in Croydon, London, targeting entry-level IT support / 1st line service desk roles within reasonable travel, preferably 9am–5pm or morning shifts, with junior SOC as a secondary direction. My background combines 1st line service desk experience at Workspace Group — high-volume ServiceNow tickets, mostly password resets and network issues — with customer-facing service experience at ASDA. This lab is how I built the enterprise side: identity, ticketing, asset management and security operations, wired together and verified.
