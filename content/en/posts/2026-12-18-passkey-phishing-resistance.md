---
title: "AI Makes Phishing Look Real. Passkeys Stop Asking Humans to Tell the Difference"
date: 2026-12-18T08:00:00+08:00
slug: passkey-phishing-resistance
categories:
- Cryptography
tags:
- Cryptography
- Passkey
- WebAuthn
- Security
- AI
---

A few years ago there were reliable rules for spotting a phishing email: clumsy wording, a greeting like "Dear user," a link with an odd spelling in the domain. Those rules are wearing out. A language model can write a fluent email in seconds that mentions your company and your coworkers by name. Cloning a login page takes minutes. Even your boss's voice and face can be faked.

The traditional defense against phishing is to teach people to recognize scams. As fakes get closer to the real thing, that approach has less and less room to work.

Passkeys take a different approach: **they don't ask the user to decide whether a site is real. The browser checks the domain, and if it doesn't match, the credential is never used at all.** AI can make text, pages and voices convincing, but it can't change the domain you are actually on.

This post has five parts: why phishing is so hard to stop; how passkeys work; why they resist phishing; what they don't protect against; and what users and developers should do.

<!--more-->

| Question | Short answer |
|---|---|
| What is a passkey? | A public-key login credential that replaces passwords, built on FIDO2 / WebAuthn |
| Why does it resist phishing? | It is bound to a domain and the browser enforces that; the signature also records the page's origin, so relaying doesn't work |
| Aren't SMS codes enough? | No. A user can type a code into a fake site, which relays it to the real one in real time |
| Does it stop everything? | No. Account recovery, help desks, consent phishing and session theft after login are outside its scope |
| Should I turn it on? | For email, Apple/Google accounts, banking and work accounts, yes, wherever it's offered |

## 1. Why phishing is so hard to stop

Phishing comes down to one step: **getting you to hand a real site's secret to a fake site.**

A password is a secret. So is an SMS code, and so is the six-digit number in an authenticator app (TOTP). They all have one thing in common: the user can see them and type them, which means the user can be tricked into typing them somewhere else.

Many people assume two-factor authentication makes them safe. In practice, attackers have had mature tools for one-time codes for years. Reverse-proxy phishing, popularized by the open-source tool Evilginx, works like this:

1. The attacker runs a fake site. It isn't a static copy; it relays the real site's content to you live.
2. The page looks identical to the real one, because it is the real site's content.
3. You enter your password, and the fake site forwards it. The real site asks for a code; you enter it, and the fake site forwards that too.
4. Login succeeds. The attacker now holds the logged-in session, so it no longer matters that the code was single-use.

The only place in this flow where anything looks wrong is the domain in the address bar, and catching it depends on a human looking closely.

### AI makes that step harder

Attackers used to be limited by how convincing they could be. Tailored phishing took research effort per target, and mass emails were easy to spot. Generative AI removes that trade-off:

- **Text**: personalized emails at scale, written naturally, referencing the right projects, coworkers and recent events.
- **Pages**: cloning and tweaking a site is now very cheap.
- **Voice and video**: in early 2024, an employee at the Hong Kong office of engineering firm Arup joined a video call in which the "CFO" and several "colleagues" were all deepfakes. The employee then transferred about HK$200 million (roughly US$25 million).

The conclusion is simple: **defenses that rely on people spotting fakes are getting weaker.** People haven't become worse at judging; the fakes have become better.

## 2. How passkeys work

Passkeys use public-key cryptography. Think of it as a lock and a key.

**When you register**, your device (a phone, a computer or a hardware key like a YubiKey) generates a key pair just for that site:

- The **private key** is the key, and it stays with you: in the device's secure hardware, or in a sync service such as iCloud Keychain or Google Password Manager.
- The **public key** is the lock, and the site stores it.

**When you sign in**:

1. The site sends a random value called a challenge. In effect: "Prove you have the key."
2. Your device confirms it's really you: fingerprint, face or device PIN.
3. The device signs the challenge with the private key and sends the signature back.
4. The site checks the signature with the public key. If it verifies, the other side holds the private key.

Two common misunderstandings:

- **Your fingerprint and face are never sent to the site.** They only unlock the private key locally. The site receives just the signature.
- **The private key never leaves your control.** Synced passkeys are encrypted and synced between your own devices, but they are never given to the site.

So in the whole sign-in flow there is nothing the user can type, and therefore nothing to be tricked into typing on a fake site.

## 3. Why passkeys resist phishing

"Nothing to type" is only part of the story. What really makes passkeys phishing-resistant is the following design.

### The credential is bound to a domain, and the browser checks it

Every passkey is bound to the site's domain when it's created (the standard calls this the RP ID). At sign-in, **a web page can't choose which domain's credentials to use. The browser only offers passkeys that match the current page's domain.**

Suppose your passkey was registered on `example.com`, and you've been lured to `examp1e.com`:

- The fake site asks for a passkey sign-in. The browser looks for credentials belonging to `examp1e.com` and finds none.
- Your `example.com` passkey never even appears in the list.

However convincing the page looks, it doesn't matter. A person might not notice `1` versus `l`, but the browser compares every character.

### The signature records where it was made

What about the reverse proxy from earlier? Could an attacker relay the real site's challenge to you, get you to sign it, and relay the signature back?

No. When the browser signs, it includes the current page's origin (for example `https://examp1e.com`) in the signed data. The real site checks that origin, sees it isn't its own, and rejects the sign-in. The attacker can't edit that field either, because changing it breaks the signature.

### A database breach doesn't help the attacker

The site stores only public keys. Public keys are meant to be public; stealing them doesn't let anyone sign in. This also fixes an old problem: credential stuffing, where passwords leaked from one site are tried on others. That doesn't work with passkeys, because every site gets a different key pair.

### Compared with other methods

| Method | Can it be typed into a fake site? | Can a real-time relay bypass it? | Useful to attackers after a site breach? |
|---|---|---|---|
| Password | Yes | Yes | Yes (credential stuffing) |
| SMS code | Yes | Yes | N/A |
| Authenticator app (TOTP) | Yes | Yes | Yes, if the seed leaks |
| Push approval | Yes (tapping "Approve") | Yes | N/A |
| **Passkey / hardware key** | **No** | **No** | **No** |

This isn't just theory. Google has required hardware security keys for all employees since 2017 and later said it had seen no successful phishing takeovers of employee accounts since. In 2022, employees at Cloudflare and Twilio received the same wave of phishing texts. Some Cloudflare employees did enter their credentials on the fake site, but because the company required hardware keys, the attackers couldn't sign in. Twilio didn't have that layer and was breached.

## 4. What passkeys don't protect against

Passkeys close one door: being tricked at sign-in. Attackers will look for other doors, and AI makes those easier too.

**1. Account recovery and human support.** If you enable a passkey but the site still lets you "reset your account with an SMS code," attackers will go that way. Worse are the human steps: calling customer support or the company IT help desk, impersonating an employee, and asking for an account reset or a new device. The 2023 breach of MGM Resorts began with a phone call to the IT help desk. With voice cloning now mature, these attacks will only get harder to detect.

**2. Consent phishing.** Some phishing doesn't steal your credentials at all; it gets you to click "Authorize" on a real site. For example, granting a malicious third-party app access to your mailbox, or entering a "device code" on Microsoft's genuine sign-in page, which hands the session to the attacker's device. You're on the real domain, so the passkey has nothing to block.

**3. Session theft after login.** If your computer is infected with an infostealer, the session cookies in your browser can be stolen and reused directly. The attacker never needs to sign in.

**4. The sync account itself.** Passkeys stored in iCloud Keychain or Google Password Manager are ultimately only as safe as that account. If your Apple ID or Google account is compromised, the synced passkeys go with it.

**5. Scams that have nothing to do with login.** In the HK$200 million deepfake case above, the victim leaked no credentials; they made the transfer themselves, following "instructions from above." That kind of fraud needs process defenses, such as confirming large transfers through a separate channel.

So the accurate statement is: **passkeys make credential theft at sign-in largely unworkable, and attacks shift to recovery flows, authorization and people.** That's still a big improvement, because credential phishing is currently the most common and cheapest attack.

## 5. What to do

### For everyone

- **Turn on passkeys for these accounts first**: your main email, your Apple ID or Google account (they are the recovery key for everything else), banking and payments, work accounts, and developer accounts like GitHub.
- **After enabling, check your recovery options.** Remove SMS recovery where the site allows it, and at minimum make sure your recovery email is itself protected by a passkey.
- **Protect your sync account**: put a passkey or hardware key on your Apple ID and Google account, and set up recovery contacts or a recovery key.
- **Consider a hardware key as a backup** for important accounts. It doesn't depend on your phone, so losing your phone doesn't lock you out.
- **If "support" or "IT" calls and asks you to do anything with your account, hang up and call back on the official number.** That's the part passkeys can't cover.

### For developers

If you're building a product with sign-in:

- **Support passkey sign-in.** Every major language has a mature WebAuthn library, and browser and OS support is now complete. You don't need to start from cryptographic primitives.
- **Design account recovery carefully.** Passkey-only sign-in combined with SMS reset is no stronger than SMS. The strength of the recovery flow sets the strength of the account.
- **Re-verify for high-risk actions**: changing the email address, adding a new passkey, large payments and data exports should require a fresh passkey confirmation, not just a valid session.
- **Shorten the lifetime of sensitive sessions** to limit the damage if cookies are stolen.

### The industry is moving this way

In 2022, Apple, Google and Microsoft jointly committed to supporting the passkey standard. Since then, Google has made passkeys the default sign-in option for personal accounts, and in 2025 Microsoft made new personal accounts passwordless by default. On the policy side, the US Cybersecurity and Infrastructure Security Agency (CISA) explicitly recommends phishing-resistant multi-factor authentication and identifies FIDO/WebAuthn as the only widely available option of that kind. NIST's digital identity guideline SP 800-63B-4, finalized in 2025, also defines and sets requirements for phishing-resistant authentication.

## Closing

AI is making forgery nearly free. Text, pages, voices and video can all be made to look more and more real. In that environment, any defense that depends on a person noticing that something is off will struggle more every year.

The value of passkeys isn't that the cryptography is sophisticated. It's that they take the question "is this site real?" away from people and hand it to the browser, which can't be persuaded and doesn't misread.

They aren't the whole answer: account recovery, authorization and social engineering remain weak points. But closing the most common door first forces attackers onto harder, more expensive paths.

## References

- W3C, "Web Authentication: An API for accessing Public Key Credentials", W3C Recommendation
- FIDO Alliance, "Passkeys" overview page
- FIDO Alliance, "Apple, Google and Microsoft Commit to Expanded Support for FIDO Standard to Accelerate Availability of Passwordless Sign-Ins", May 5, 2022
- CISA, "Implementing Phishing-Resistant MFA", October 2022
- NIST, "SP 800-63B-4: Digital Identity Guidelines — Authentication and Authenticator Management", 2025
- Cloudflare Blog, "The mechanics of a sophisticated phishing scam and how we stopped it", August 2022
- Brian Krebs, "Google: Security Keys Neutralized Employee Phishing", KrebsOnSecurity, July 2018
- Google Blog, "Passkeys are now the default sign-in option for Google Accounts", October 2023
- Microsoft Security Blog, "Pushing passkeys forward: Microsoft's latest updates for simpler, safer sign-ins", May 2025
- Microsoft Threat Intelligence, "Storm-2372 conducts device code phishing campaign", February 2025
- Kuba Gretzky, Evilginx project page
- CNN, "Finance worker pays out $25 million after video call with deepfake 'chief financial officer'", February 2024
