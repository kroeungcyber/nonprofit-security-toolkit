# 💾 Simple Backup Strategy

**A "set it and forget it" backup plan using the 3-2-1 rule.**

---

## Why This Matters

If your laptop dies, is stolen, or gets hit by ransomware, your only way back is a backup. Without one, years of donor records, financial history, and grant documents can disappear in an instant.

**The good news:** A solid backup plan takes about an hour to set up and then runs on its own.

**Time:** 1 hour
**Cost:** $0 (using free cloud tiers) or ~$60 (if you add an external hard drive)
**Difficulty:** Easy

---

## The 3-2-1 Rule

The gold standard for backups is easy to remember:

| Number | What It Means | Example |
|--------|---------------|---------|
| **3** | Keep **3 copies** of important data | Your computer + cloud + external drive |
| **2** | Use **2 different types** of storage | Cloud storage + external hard drive |
| **1** | Keep **1 copy off-site** | Cloud storage counts |

**Why three copies?** If your computer dies (copy 1 gone) and your office is flooded (copy 2 gone), the cloud copy (copy 3) still saves you.

---

## What to Back Up

**Critical (must back up):**
- Donor database and contact lists
- Financial records (QuickBooks, spreadsheets)
- Grant applications and reports
- Email archives
- Website files and databases
- Legal documents (bylaws, IRS 501(c)(3) paperwork)

**Important (should back up):**
- Marketing materials and photos
- Meeting minutes and board documents
- Program files and curriculum

**Skip:** anything you can re-download or recreate easily.

---

## Step 1: Cloud Backup with Google Drive (30 minutes)

**What it does:** Keeps your working files synced to the cloud automatically, giving you an off-site copy.

**For Windows/Mac — Google Drive for Desktop:**

1. Go to [google.com/drive/download](https://www.google.com/drive/download)
2. Download and install **Google Drive for Desktop**
3. Sign in with your organization's Google Workspace account
4. During setup, choose which folders to sync:
   - Choose **Documents** and **Desktop**
   - Or select **My Drive** and pick specific folders
5. Click **Save** and let it sync

**For phones:** enable backup in the Drive app (see [Phone Security](../03-protect-your-devices/phone-security.md)).

**Verify:** Drop a test file into a synced folder, then check it appears at [drive.google.com](https://drive.google.com).

---

## Step 2: Local Backup with an External Drive (20 minutes)

**What it does:** Gives you a full, offline copy you control. This protects against cloud account lockout or cloud service outage.

**You'll need:** An external hard drive ($50-100, buy once, use for years).

### Mac — Time Machine

1. Plug in the external drive
2. When prompted, click **Use as Backup Disk**
3. If not prompted: Apple menu → System Settings → General → Time Machine → **Add Backup Disk**
4. Select your external drive
5. Time Machine backs up automatically every hour

### Windows — File History

1. Plug in the external drive
2. Open **Settings** → **System** → **Storage** → **Advanced storage settings** → **Backup options**
3. Click **Add a drive** and select the external drive
4. Turn on **Automatically back up my files**

**Tip:** Keep the external drive somewhere separate from the computer when not in use (a locked drawer or off-site). A backup sitting next to the computer doesn't help in a fire or theft.

---

## Step 3: Test That Restore Works (10 minutes)

A backup you've never tested is a backup you can't trust.

**To test:**

1. Pick a non-critical file you can safely play with
2. Delete it (or move it somewhere odd)
3. Restore it:
   - **Google Drive:** go to drive.google.com → Trash → right-click → Restore
   - **Time Machine:** open the folder, then click the Time Machine icon and go back in time
   - **File History:** right-click the file → Restore previous versions
4. Confirm the file is back

**Schedule:** Repeat this test once a month. See the [Security Monitoring Guide](../05-keep-good-records/security-monitoring-guide.md) for a monthly reminder checklist.

---

## What to Do When You Get a New Computer

1. Install Google Drive for Desktop and sign in — files come back automatically
2. Point Time Machine/File History at your external drive
3. Verify your key files are present before deleting the old machine

---

## Troubleshooting

### "My cloud storage is full"

- Delete old drafts and duplicates first
- Free tiers (15 GB Google) are usually enough for documents and spreadsheets
- Large photos/videos may need a paid tier or an external drive

### "I keep forgetting to plug in the external drive"

- Set a recurring calendar reminder (e.g., every Friday)
- Keep the drive in a visible, routine spot so it's easy to grab

### "Backups are slow the first time"

- The first sync copies everything, so it can take hours. Let it run overnight.

---

## Next Steps

- **[Ransomware Recovery Plan](./ransomware-recovery-plan.md)** — What to do if you're hit despite backups
- **[Security Monitoring Guide](../05-keep-good-records/security-monitoring-guide.md)** — Verify backups monthly

---

**[← Back to Backup Your Data](./README.md)**
