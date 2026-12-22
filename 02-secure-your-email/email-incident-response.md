# 🚨 Email Incident Response

**What to do when an email account is compromised or someone clicks a phishing link.**

---

## Why This Matters

A compromised email account is often the first step in a bigger attack. Attackers use it to:

- Read your private communications
- Reset passwords for your other accounts
- Send convincing fake emails to your donors, volunteers, and vendors
- Steal money or sensitive data

**The faster you respond, the less damage they can do.**

**Time to read:** 10 minutes
**When to use:** The moment you suspect an account is compromised

---

## How to Recognize a Compromised Email Account

Signs to watch for:

- Emails in your "Sent" folder you didn't send
- Password reset requests you didn't make
- Contacts receiving odd messages "from you"
- Forwarding rules you didn't create (see Step 2)
- Login alerts from unusual locations or devices
- Your signature or reply-to address changed

---

## Step 1: Secure the Account Immediately (First 5 Minutes)

Do these in order, as fast as you can:

1. **Change the password** — Log in to the account and change it to a new, strong, unique password (use your [password manager](../01-protect-your-people/password-manager-setup.md) to generate one)
2. **Turn on two-factor authentication (2FA)** — If not already on, enable it now. See [Two-Factor Authentication](../01-protect-your-people/two-factor-authentication.md)
3. **Sign out all other sessions** — Most services let you "sign out of all devices"
   - **Gmail:** scroll to the bottom of the inbox → "Last account activity: Details" → "Sign out all other sessions"
   - **Microsoft/Outlook:** Security settings → "Sign out everywhere"
4. **Recover the account if locked out** — If you can't log in, use the provider's account recovery (e.g., Google's "Forgot password" flow with a recovery email/phone)

---

## Step 2: Check for Unauthorized Changes (10 minutes)

Attackers often set up rules to stay in your account even after you change the password.

**Check and remove forwarding rules:**

- **Gmail:** Settings (gear) → See all settings → **Forwarding and POP/IMAP** → remove any forwarding you didn't create
- **Outlook/Microsoft 365:** Settings → Mail → **Forwarding** → turn off unexpected forwarding

**Check other changes:**

- **Reply-to address** — make sure it's still yours
- **Signature** — remove anything the attacker added
- **Delegated access** — remove accounts you don't recognize
- **Connected apps** — review third-party apps with access and revoke unfamiliar ones
- **Filters/rules** — delete rules that hide or forward mail

---

## Step 3: Notify the Right People (15 minutes)

1. **Tell your supervisor or Incident Commander** — see the [Incident Response Plan](../05-keep-good-records/incident-response-plan.md)
2. **Warn anyone who may have received a fake email from you** — send a brief note from a different, trusted channel
3. **If money or donor data was involved**, follow the notification steps in the [Incident Response Plan](../05-keep-good-records/incident-response-plan.md) (including the GDPR 72-hour rule)

---

## Step 4: Investigate and Recover (Same Day)

1. **Review sent items** — understand what the attacker did
2. **Check other accounts** — if this email was used to reset passwords elsewhere, change those too (start with banking, donor database, social media)
3. **Scan for malware** — if the user clicked a link or opened an attachment, run a full antivirus scan (see [Windows Laptop Security](../03-protect-your-devices/windows-laptop-security.md))
4. **Document what happened** — use the incident log in the [Incident Response Plan](../05-keep-good-records/incident-response-plan.md)

---

## Step 5: Prevent It From Happening Again

- [ ] Confirm 2FA is on for **all** email accounts
- [ ] Run phishing refresher training — see [Volunteer Training Guide](./volunteer-training-guide.md)
- [ ] Review who has access to shared mailboxes and remove anyone who left
- [ ] Enable login alerts so you find out about unusual sign-ins faster

---

## Quick Reference Card

Print and keep handy:

```
EMAIL COMPROMISED? DO THIS NOW:

1. Change the password (use Bitwarden)
2. Turn on 2FA
3. Sign out all other sessions
4. Remove forwarding rules and filters
5. Review reply-to, signature, delegated access
6. Notify your supervisor / Incident Commander
7. Warn people who got fake emails from you
8. Change passwords on linked accounts
9. Scan for malware
10. Document the incident

When in doubt, ask for help — don't wait.
```

---

## Next Steps

- **[Stop Phishing Attacks](./stop-phishing-attacks.md)** — Set up SPF, DKIM, and DMARC to prevent spoofing
- **[Volunteer Training Guide](./volunteer-training-guide.md)** — Teach your team to spot phishing
- **[Incident Response Plan](../05-keep-good-records/incident-response-plan.md)** — The full playbook for all incidents

---

**[← Back to Secure Your Email](./README.md)**
