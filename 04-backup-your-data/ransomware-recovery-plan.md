# 🔒 Ransomware Recovery Plan

**What to do if your files get encrypted by ransomware.**

---

## Why This Matters

Ransomware is malicious software that locks (encrypts) all your files and demands payment to unlock them. Small non-profits are common targets because they often lack backups and IT support.

**The good news:** If you have working backups (see [Simple Backup Strategy](./simple-backup-strategy.md)), you can recover without paying anything.

**Time to read:** 15 minutes
**When to use:** The moment you suspect ransomware

---

## How to Recognize Ransomware

Signs you might be infected:

- Files won't open and have strange new extensions (like `.locked` or `.encrypted`)
- A ransom note appears on your screen or as a text file demanding payment
- Your computer is suddenly very slow
- You can't access folders you could open yesterday

---

## The Most Important Rule: Don't Pay

**Law enforcement and security experts strongly advise against paying the ransom:**

- There's no guarantee you'll get your files back
- Paying marks you as willing to pay, inviting future attacks
- The money funds criminal activity

**If you have backups, you don't need to pay.** Follow the steps below instead.

---

## Step 1: Isolate the Infected Device (First 5 Minutes)

**Goal:** Stop the infection from spreading to other computers or network drives.

1. **Disconnect from the network immediately:**
   - Turn off WiFi
   - Unplug the network cable
   - Turn off Bluetooth
2. **Do NOT turn off the computer** — keep it on so you can see the ransom note and preserve evidence
3. **Unplug shared drives** — external hard drives and network storage can also be infected
4. **Alert your team** — tell others not to open shared files or drives until the situation is understood

---

## Step 2: Assess the Damage (15 minutes)

Answer these questions:

| Question | Notes |
|----------|-------|
| Which computers are affected? | Write them down |
| What files are encrypted? | Donor data? Financial? Documents? |
| When did it start? | Check file "last modified" times |
| When was your last clean backup? | Critical — see [Simple Backup Strategy](./simple-backup-strategy.md) |
| Are your backups also infected? | Check the backup drive from a clean computer |

**Tip:** Don't connect a possibly-infected backup drive to a clean computer. Check it from a clean machine first.

---

## Step 3: Restore from Backup (1-4 hours)

If your backups are clean, you can recover.

### Cloud backup (Google Drive)

1. From a clean computer, sign in to [drive.google.com](https://drive.google.com)
2. Check that your files are intact and not encrypted
3. Download or re-sync them to the cleaned computer (see Step 5)

### External drive (Time Machine / File History)

1. On a clean computer, connect the backup drive
2. Restore files using Time Machine (Mac) or File History (Windows)
3. Verify the restored files open correctly

**If your backups are also encrypted or missing**, contact the FBI Internet Crime Complaint Center at [ic3.gov](https://www.ic3.gov) before considering any payment, and call a professional for help.

---

## Step 4: Report the Incident (Same Day)

1. **FBI Internet Crime Complaint Center (IC3)** — file a report at [ic3.gov](https://www.ic3.gov)
2. **Your cyber insurance** — call your provider (if you have coverage)
3. **State Attorney General / data authority** — if donor or beneficiary personal data was involved, you may have notification obligations. See the [Incident Response Plan](../05-keep-good-records/incident-response-plan.md) for the 72-hour GDPR rule.

---

## Step 5: Rebuild the Infected Computer (1-2 hours)

Do **not** try to clean and keep using an infected machine — it's safer to wipe and start fresh.

**Windows:**

1. Open **Settings** → **System** → **Recovery**
2. Click **Reset PC** → **Remove everything**
3. Follow the prompts to reinstall Windows
4. Re-run your [Windows Laptop Security](../03-protect-your-devices/windows-laptop-security.md) setup

**Mac:**

1. Restart and hold **Command + R** to enter Recovery Mode
2. Choose **Disk Utility** → select your disk → **Erase**
3. Exit Disk Utility and choose **Reinstall macOS**
4. Re-run your [Mac Laptop Security](../03-protect-your-devices/mac-laptop-security.md) setup

---

## Step 6: Prevent It From Happening Again

After you've recovered, do these so it doesn't happen twice:

- [ ] Verify backups are working and tested (see [Simple Backup Strategy](./simple-backup-strategy.md))
- [ ] Confirm automatic updates are on for all devices
- [ ] Run antivirus (Windows Defender / Malwarebytes) on every computer
- [ ] Remind everyone how ransomware usually arrives: **email attachments and fake download links** — see [Volunteer Training Guide](../02-secure-your-email/volunteer-training-guide.md)
- [ ] Re-take the [Security Assessment](../SECURITY_ASSESSMENT.md) and fix any Critical findings

---

## Emergency Contact List

Fill this in now, before you need it:

```
RANSOMWARE EMERGENCY CONTACTS

IT support / tech volunteer: ____________________
Cyber insurance provider:     ____________________
Insurance policy number:      ____________________
FBI IC3 report site:          https://www.ic3.gov
State data authority:         ____________________
Board chair:                  ____________________
```

---

## Next Steps

- **[Simple Backup Strategy](./simple-backup-strategy.md)** — Make sure your backups are in place
- **[Incident Response Plan](../05-keep-good-records/incident-response-plan.md)** — The full playbook for security incidents

---

**[← Back to Backup Your Data](./README.md)**
