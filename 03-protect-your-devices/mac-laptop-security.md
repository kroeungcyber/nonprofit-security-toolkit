# 🍎 Mac Laptop Security

**Secure macOS computers for your non-profit.**

---

## Why This Matters

Macs are generally secure out of the box, but the default settings still leave room for trouble. A stolen Mac with an unencrypted drive can expose your donor database, financial records, and email. A few free, built-in settings close those gaps.

**Time:** 30-45 minutes per computer
**Cost:** $0 (using built-in macOS security)
**Difficulty:** Easy

---

## Quick Security Checklist

**Do these first (15 minutes):**
- [ ] Turn on FileVault (full-disk encryption)
- [ ] Enable the built-in firewall
- [ ] Set the screen to lock after 5 minutes
- [ ] Turn on automatic updates
- [ ] Enable Find My Mac

**Then do these (15-30 minutes):**
- [ ] Turn off remote login and file sharing
- [ ] Confirm System Integrity Protection is on
- [ ] Harden your web browser
- [ ] Review privacy settings

---

## Step 1: Turn On FileVault (Full-Disk Encryption) (10 minutes)

**What it does:** Scrambles everything on your hard drive so it can't be read without your password. If your Mac is stolen, the data is useless to the thief.

**How to enable:**

1. Click the **Apple menu** (top-left) → **System Settings**
2. Click **Privacy & Security**
3. Click **FileVault**
4. Click **Turn On**
5. Choose how to unlock if you forget your password:
   - **Allow my iCloud account to unlock my disk** (recommended)
   - **Create a recovery key** — write this down and store it somewhere safe
6. Click **Continue**
7. Your Mac will restart and begin encrypting. You can keep working while it finishes.

**Verify:** Return to **Privacy & Security > FileVault** and confirm it says "FileVault is turned on."

---

## Step 2: Enable the Firewall (5 minutes)

**What it does:** Blocks unwanted incoming connections from other computers.

**How to enable:**

1. Click the **Apple menu** → **System Settings**
2. Click **Network**
3. Click **Firewall**
4. Turn **Firewall** to **On**
5. Click **Options**
6. Turn on **Enable stealth mode** (makes your Mac harder to find on a network)
7. Click **OK**

---

## Step 3: Set the Screen to Lock Automatically (5 minutes)

**What it does:** Requires a password after you step away, so nobody can wander over and read your files.

**How to set:**

1. Click the **Apple menu** → **System Settings**
2. Click **Lock Screen**
3. Set **Start Screen Saver when inactive** to **5 minutes**
4. Set **Require password after screen saver begins or display is turned off** to **Immediately**

**Quick lock:** Press **Control + Command + Q** anytime to lock the screen immediately. Make this a habit.

---

## Step 4: Turn On Automatic Updates (5 minutes)

**What it does:** Installs security patches automatically so known holes get closed quickly.

**How to enable:**

1. Click the **Apple menu** → **System Settings**
2. Click **General** → **Software Update**
3. Click the **ⓘ** (info) button next to "Automatic Updates"
4. Turn on **all** of these:
   - Check for updates
   - Download new updates when available
   - Install macOS updates
   - Install Security Responses and system files (if shown)
5. Click **Done**

---

## Step 5: Turn Off Remote Login and Sharing (5 minutes)

**What it does:** Stops people from remotely logging into your Mac or accessing shared folders. Most non-profits don't need these, and leaving them on is an unnecessary risk.

**How to disable:**

1. Click the **Apple menu** → **System Settings**
2. Click **General** → **Sharing**
3. Turn **OFF** anything you don't actively use:
   - **Remote Login** (off)
   - **Remote Management** (off)
   - **File Sharing** (off unless you genuinely need it)
   - **Screen Sharing** (off)
   - **Media Sharing** (off)

If you don't recognize a service, leave it off.

---

## Step 6: Confirm System Integrity Protection Is On (2 minutes)

**What it is:** A built-in macOS safeguard that protects critical system files from being changed, even by malware running as an administrator.

**How to check:**

1. Open **Terminal** (Applications > Utilities > Terminal, or search "Terminal" in Spotlight)
2. Type this and press Return:
   ```
   csrutil status
   ```
3. It should say **"System Integrity Protection status: enabled."**

If it says "disabled," someone turned it off. Restart into Recovery Mode and run `csrutil enable` to turn it back on.

---

## Step 7: Enable Find My Mac (5 minutes)

**What it does:** Helps you locate, lock, or erase a lost or stolen Mac.

**How to enable:**

1. Click the **Apple menu** → **System Settings**
2. Click your **name/Apple ID** at the top
3. Click **iCloud**
4. Find **Find My Mac** and turn it **On**
5. Allow location access if prompted

**If your Mac goes missing:** Sign in at [icloud.com/find](https://www.icloud.com/find) from another device to locate, lock, or erase it.

---

## Step 8: Harden Your Browser (5 minutes)

**Safari:**

1. Open Safari → **Safari** menu → **Settings**
2. Click **Privacy**
3. Turn on **Prevent cross-site tracking**
4. Under **General**, turn **OFF** "Open 'safe' files after downloading" (so downloads don't auto-open)

**Chrome or Edge:**

1. Open the browser → three-dot menu → **Settings** → **Privacy and security**
2. Set **Security** to **Standard protection** or **Enhanced protection**
3. Enable **Always use secure connections**
4. Set **Third-party cookies** to **Block third-party cookies**

---

## Ongoing Maintenance

**Weekly:**
- Let automatic updates install when prompted (don't keep clicking "Remind me tomorrow")

**Monthly:**
- Check **System Settings > Privacy & Security** for anything unexpected
- Review apps with **Full Disk Access** or **Accessibility** permissions and remove anything unfamiliar

**If something seems wrong:**
- Run a malware scan (free options include **Malwarebytes** for Mac)
- Review recently installed apps: Apple menu → System Settings → General → Storage → Applications

---

## Troubleshooting

### "FileVault is grayed out"

- You may be using a managed device or a non-admin account. Check with your IT person.
- Some older Macs don't support FileVault. Keep a strong password and use Find My Mac instead.

### "I forgot my FileVault password or lost my recovery key"

- If you chose iCloud recovery, use your Apple ID to reset.
- If you only have a recovery key and lost it, the data may be unrecoverable — this is why we said to store it safely.

### "The firewall keeps turning itself off"

- Some VPN or security software manages the firewall. Check that software's settings.

---

## Next Steps

- **[Windows Laptop Security](./windows-laptop-security.md)** — If you also have Windows computers
- **[Phone Security](./phone-security.md)** — Secure mobile devices
- **[Backup Your Data](../04-backup-your-data/)** — Protect against data loss

---

**[← Back to Protect Your Devices](./README.md)**
