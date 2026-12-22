# 📱 Phone Security

**Secure iPhones and Android phones for your volunteers.**

---

## Why This Matters

Phones hold email, contacts, photos, and often work apps. Because they're small and portable, they're also the most likely device to be lost or stolen. Most non-profits can't issue phones, so volunteers use their personal devices (Bring Your Own Device, or BYOD). A few free settings make a lost phone a minor inconvenience instead of a data breach.

**Time:** 15-20 minutes per phone
**Cost:** $0
**Difficulty:** Easy

---

## Quick Security Checklist

**For every phone:**
- [ ] Strong screen lock (PIN/password, not a pattern)
- [ ] Automatic updates turned on
- [ ] Find My iPhone / Find My Device enabled
- [ ] Bitwarden installed (see [Password Manager Setup](../01-protect-your-people/password-manager-setup.md))
- [ ] Review app permissions (Location, Camera, Microphone)

---

## The Basics for Every Phone

### 1. Use a Strong Screen Lock

- **Don't** use "swipe to unlock" or a simple 4-digit code like 1234
- **Do** use a 6-digit (or longer) PIN, a strong password, or biometrics (Face ID / fingerprint)
- Biometrics are convenient **and** secure — but keep a PIN as a backup

### 2. Turn On Automatic Updates

- Updates fix security holes. Turn on automatic OS and app updates so you don't have to remember.

### 3. Enable Find My Phone

- This lets you locate, lock, or erase a lost phone remotely. It's the single most important setting for a lost device.

### 4. Review App Permissions

- Apps shouldn't have access to your Location, Camera, Microphone, or Contacts unless they genuinely need it.
- Set Location access to **"While Using"** instead of **"Always"** where possible.

---

## iPhone (iOS)

### Set a Strong Passcode

1. Open **Settings**
2. Tap **Face ID & Passcode** (or **Touch ID & Passcode**)
3. Tap **Turn Passcode On** (or **Change Passcode**)
4. Tap **Passcode Options** and choose **Custom Numeric Code** or **Custom Alphanumeric Code**
5. Enter a 6+ digit code or a strong password

### Turn On Automatic Updates

1. Open **Settings** → **General** → **Software Update**
2. Tap **Automatic Updates**
3. Turn on **Download iOS Updates** and **Install iOS Updates**

### Enable Find My iPhone

1. Open **Settings** → tap your **name/Apple ID** at the top
2. Tap **Find My** → **Find My iPhone**
3. Turn on **Find My iPhone** and **Find My network**

### Review App Permissions

1. Open **Settings** → **Privacy & Security**
2. Go through **Location Services**, **Camera**, **Microphone**, and **Contacts**
3. For each app, ask: does it need this? Set Location to **While Using** or **Never** where appropriate.

### Turn On iCloud Backup (Optional but Recommended)

1. Open **Settings** → tap your **name** → **iCloud** → **iCloud Backup**
2. Turn on **Back Up This iPhone**

---

## Android

### Set a Strong Screen Lock

1. Open **Settings** → **Security** (or **Security & privacy**)
2. Tap **Screen lock** (or **Device lock**)
3. Choose **PIN** or **Password** (avoid Pattern — it's easier to guess from smudges)
4. Enter a 6+ digit PIN or strong password

### Turn On Automatic Updates

1. Open **Settings** → **System** → **System update**
2. Enable automatic updates (name varies by device)
3. Also open the **Google Play Store** → tap your profile → **Settings** → **Network preferences** → **Auto-update apps** → choose **Over any network**

### Enable Find My Device

1. Open **Settings** → **Google** → **Find My Device**
2. Turn on **Use Find My Device**

### Verify Encryption

Modern Android phones are encrypted by default. To confirm:

1. Open **Settings** → **Security** → **Encryption**
2. It should say the device is **Encrypted**. If it offers to encrypt, do it (with the phone plugged in).

### Review App Permissions

1. Open **Settings** → **Privacy** → **Permission manager**
2. Go through **Location**, **Camera**, **Microphone**, and **Contacts**
3. Revoke permissions from apps that don't need them.

---

## Lost or Stolen Phone: What to Do

**Within the first hour:**

1. **Locate or erase it** — Sign in to [icloud.com/find](https://www.icloud.com/find) (iPhone) or [google.com/android/find](https://www.google.com/android/find) (Android) from another device
2. **Change your passwords** — Start with email, then banking, then work accounts. Use your [password manager](../01-protect-your-people/password-manager-setup.md).
3. **Revoke sessions** — Log the lost device out of your Google/Apple account
4. **Tell your supervisor** — See the [Incident Response Plan](../05-keep-good-records/incident-response-plan.md)

**Within 24 hours:**

5. **Report to police** if stolen (get a report number — your insurance may need it)
6. **Check for suspicious activity** in your accounts
7. **Contact your mobile carrier** to suspend service and block the SIM

---

## Bring Your Own Device (BYOD) Policy

If volunteers use personal phones for work, set clear expectations. Ask them to confirm:

- [ ] Screen lock enabled (PIN/password)
- [ ] Automatic updates on
- [ ] Find My Phone on
- [ ] Work email only through official apps (Gmail/Outlook), not forwarded to personal accounts
- [ ] Sensitive files stay in cloud storage (Google Drive), not downloaded to the phone

**When a volunteer leaves:** remove work accounts from their device and revoke app access — see the [Volunteer Offboarding Checklist](../01-protect-your-people/volunteer-offboarding-checklist.md).

---

## How to Verify It Worked

✅ **Checklist:**
- [ ] Screen lock requires a PIN/password or biometrics
- [ ] Automatic updates are on
- [ ] Find My iPhone / Find My Device is on
- [ ] Bitwarden is installed and working
- [ ] App permissions have been reviewed

**Test it:** Lock the phone, then unlock it — you should be asked for your PIN or biometrics.

---

## Next Steps

- **[Windows Laptop Security](./windows-laptop-security.md)** — Secure Windows computers
- **[Mac Laptop Security](./mac-laptop-security.md)** — Secure macOS computers
- **[Backup Your Data](../04-backup-your-data/)** — Protect against data loss

---

**[← Back to Protect Your Devices](./README.md)**
