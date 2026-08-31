# Simulated phishing incident response
Simulated SOC investigation: phishing attack traced from credential theft to domain compromise, with full incident response and remediation


## Summary
Investigated a simulated phishing attempt against a financial services business, where an employee's credentials were obtained using a fake login page. The attacker's actions were traced from the initial compromise through multi-layered persistence (Domain Admin account, local admin account, and a registry-based backdoor). All three attack vectors were controlled and remediated, with each remedy validated independently.



## Environment
- Windows Server (Active Directory Domain Controller)
- Windows 10 workstation
- pfSense firewall (external/internal)
- Kibana/ELK stack (SIEM)

## Attack Timeline
| Time | Event |
|---|---|
| 11:32 | Phishing email received (typosquatted domain, fake HR survey) |
| 11:34 | Employee reports suspicious email via helpdesk ticket, confirms credential entry |
| 11:36 | Local persistence account created (added to local Administrators) |
| 11:38 | Domain Admin-level persistence account created using stolen credentials |



## Investigation Process
1. **Initial triage** — analyzed the phishing email for IOCs: typosquatted 
   sender domain, mismatched signature domain, unencrypted HTTP link to 
   an external IP.
2. **Log analysis** — used Windows Event Viewer, filtered Security logs 
   by Event ID 4720 (account creation) and 4728 (privileged group 
   membership) to surface two attacker-created accounts within minutes 
   of the compromise.
3. **Registry analysis** — identified a Run key persistence mechanism 
   disguised as a legitimate Windows Update process, pointing to an 
   executable in the user's Downloads folder.
4. **Hypothesis testing** — evaluated credential theft vs. malware-based 
   compromise; ruled out malware due to absence of any dropped executable 
   or unauthorized process prior to the credential-linked account creation.


   ## Remediation
- Blocked all traffic to/from attacker infrastructure at the firewall 
  (identified and corrected an initial protocol misconfiguration that 
  left ICMP traffic unblocked)
- Removed both unauthorized accounts (Domain Admin and local admin)
- Removed the malicious registry persistence entry and its associated 
  executable
- Validated each action independently (ping tests, `Get-ADUser`/
  `Get-LocalUser` verification, registry inspection)

## Key Takeaways
- A single successful phishing click escalated to domain-wide privileged 
  access within six minutes — underscoring the need for rapid detection 
  and layered account monitoring.
- Attackers often build redundant persistence (multiple accounts + 
  registry backdoor) so that discovering one mechanism doesn't fully 
  evict them — investigations need to look for *all* footholds, not stop 
  at the first one found.

## Screenshots

### The Attack Vector — Phishing Email
Spoofed domain, urgency-based social engineering, and a malicious link 
disguised as a mandatory employee survey.

![Phishing email showing spoofed domain and social engineering tactics](Screenshots/01-phishing-email.png)

### Investigation — Attacker Account Creation
Windows Event Viewer, filtered by Security Event ID 4720, revealing an 
unauthorized account created using the compromised employee's credentials 
just minutes after the phishing email was received.

![Event ID 4720 showing creation of the svc_backup account](Screenshots/03-event-4720-svcbackup.png)

### Root Cause — Registry-Based Persistence
A malicious Registry Run key disguised as a legitimate Windows Update 
process, configured to execute a file from the user's Downloads folder 
at every system startup — a classic persistence technique.

![Malicious registry key disguised as Windows Update](Screenshots/05-registry-key.png)

### Validation — Remediation Confirmed
After correcting an initial firewall rule misconfiguration, a ping test 
to the attacker's IP address confirms the block is fully effective.

![Ping test showing request timed out, confirming firewall block](Screenshots/07-ping-confirmation.png)


  ## Screenshots
See `/screenshots` for evidence captured throughout the investigation, 
including the phishing email, event log entries, firewall configuration, 
and validation of each remediation step.
