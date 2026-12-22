# ✅ Security Audit Checklist

**A regular review to make sure your security measures are still working.**

---

## Why This Matters

Security is not a one-time project. Accounts get added, volunteers leave, settings drift, and new threats emerge. A short, scheduled review catches problems before they become breaches.

**Time:** 1 hour per quarter
**Who should do it:** Whoever manages technology decisions
**Frequency:** Quarterly recommended, at minimum twice a year

---

## How to Use This Checklist

Work through each section. For any "No," note it in the action items at the end and fix it soon. Re-take the full [Security Assessment](../SECURITY_ASSESSMENT.md) every 6 months alongside this.

---

## 1. Accounts & Access

- [ ] All admin accounts have two-factor authentication (2FA) turned on
- [ ] Everyone uses the [password manager](../01-protect-your-people/password-manager-setup.md)
- [ ] Former volunteers/staff have been removed (see [Offboarding Checklist](../01-protect-your-people/volunteer-offboarding-checklist.md))
- [ ] No shared passwords are sitting in email, chat, or sticky notes
- [ ] Access levels match current roles (no "just in case" admin rights)

## 2. Email Security

- [ ] SPF, DKIM, and DMARC are still configured (see [Stop Phishing Attacks](../02-secure-your-email/stop-phishing-attacks.md))
- [ ] No unexpected email forwarding rules exist
- [ ] Phishing training was completed this year (see [Volunteer Training Guide](../02-secure-your-email/volunteer-training-guide.md))
- [ ] Someone reviewed DMARC reports this quarter

## 3. Devices

- [ ] Automatic updates are on for all computers and phones
- [ ] Antivirus is running (Windows Defender / built-in protection)
- [ ] Full-disk encryption is on (BitLocker / FileVault)
- [ ] Find My Device / Find My Mac is enabled
- [ ] Old devices were wiped before disposal

## 4. Backups

- [ ] Critical files are backed up automatically (see [Simple Backup Strategy](../04-backup-your-data/simple-backup-strategy.md))
- [ ] A test restore was done this quarter
- [ ] Backups are stored in at least two places (including one off-site)
- [ ] The [Ransomware Recovery Plan](../04-backup-your-data/ransomware-recovery-plan.md) is current

## 5. Documentation & Compliance

- [ ] [Asset inventory](./asset-tracking-template.md) is up to date
- [ ] [Vendor contact sheet](./vendor-contact-sheet.md) is current
- [ ] Data Processing Agreements are on file for critical vendors (see [Vendor Security Assessment](./vendor-security-assessment.md))
- [ ] Privacy notice is posted and current (see [Compliance Quick Guide](./compliance-quick-guide.md))
- [ ] Data retention schedule is being followed

## 6. Monitoring & Response

- [ ] Security logs were reviewed this month (see [Security Monitoring Guide](./security-monitoring-guide.md))
- [ ] Login alerts are configured
- [ ] [Incident Response Plan](./incident-response-plan.md) is up to date and someone knows how to lead it
- [ ] Emergency contact list is current

## 7. Physical Security

- [ ] Doors, windows, and cabinets are locked when unattended
- [ ] Visitor sign-in is being used
- [ ] Sensitive documents are shredded, not trashed (see [Physical Security Guide](./physical-security-guide.md))

---

## Action Items

| # | Finding | Owner | Due Date | Done |
|---|---------|-------|----------|------|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

---

## Audit Record

| Date | Completed By | Items Flagged | Items Fixed |
|------|--------------|---------------|-------------|
| | | | |
| | | | |

---

## Next Steps

- **[Security Assessment](../SECURITY_ASSESSMENT.md)** — The full 15-minute assessment
- **[Security Monitoring Guide](./security-monitoring-guide.md)** — Weekly and monthly review routines
- **[Incident Response Plan](./incident-response-plan.md)** — What to do if this audit finds a problem

---

**[← Back to Keep Good Records](./README.md)**
