<div align="center">

# Lexica

**Admission-test English, practised.**
Flashcards and mini tests across eight subjects, with secure accounts that sync your progress to any device.

![Questions](https://img.shields.io/badge/questions-3%2C271-12786a?style=flat-square)
![Subjects](https://img.shields.io/badge/subjects-8-12786a?style=flat-square)
![Frontend](https://img.shields.io/badge/frontend-vanilla%20JS-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Backend](https://img.shields.io/badge/backend-Google%20Apps%20Script-4285f4?style=flat-square&logo=google&logoColor=white)
![Hosting](https://img.shields.io/badge/hosting-GitHub%20Pages-181717?style=flat-square&logo=github)
![Dependencies](https://img.shields.io/badge/dependencies-none-success?style=flat-square)

[Live site](https://shuv0-otg.github.io/Lexica/) · [Report a bug](../../issues) · [Security notes](SECURITY-NOTES.md)

</div>

---

## Overview

Lexica is a free, fast study app for English admission tests. Every subject has **learn** mode (flashcards), **practice** mode and timed **mini tests**, with your known words, favourites and mistakes tracked for you. There is no framework, no build step and no database server: the site is plain HTML, CSS and JavaScript, and the account system runs on a free Google Apps Script backed by a Google Sheet.

## Features

- **Eight subjects and a mixed test.** 3,271 questions in total. Draw one random test from any combination of topics.
- **Learn, practise, test.** Flashcards, favourites, a "known" list, a mistake bank, custom marking and random tests of any length.
- **Progress that follows you.** Sign in on any device and your progress is restored. Changes are saved automatically and conflicts are merged safely.
- **Guest mode.** Try everything with no account. Progress stays on the device and can be kept by signing up later.
- **Profile.** Display name, picture and avatar colour, plus account settings: username, password and email.
- **Four themes.** Light, Dark, Vivid and Studio, with a built-in hint that suggests a lighter theme on slower devices.
- **Mobile first.** Built for phones, with a bottom navigation bar and safe-area support.
- **Bangla support.** Translation practice and a place to write your own Bangla meaning for a word.

## Subjects

| Subject | Questions | What you practise |
|---|---:|---|
| Mixed Random Test | 3,271 | One test drawn from all eight subjects |
| Synonym & Antonym | 1,155 | Meanings and opposites of admission-test words |
| Phrase & Idiom | 603 | Idioms and phrases, and the right phrase for the gap |
| Translation & Proverbs | 445 | Bangla and English translation, and proverb meanings |
| Spelling | 303 | The correct spelling and the misspelt word |
| Analogy | 276 | The word pair with the same relationship |
| Literature | 171 | Authors, poems, plays and literary terms |
| Group Verb | 168 | Phrasal verbs and the right preposition |
| One Word Substitution | 150 | The single word for a whole phrase |

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>HTML · CSS · JS<br/>(GitHub Pages)"] -- "POST JSON" --> A["Google Apps Script<br/>auth + sync API"]
    A --> S[("Google Sheet<br/>Users · Otps · Sessions · Progress")]
    A --> M["Gmail<br/>verification codes"]
```

- **Frontend:** static pages hosted on GitHub Pages. `auth.js` is loaded first on every page. It guards the page, syncs progress, and shows the profile button.
- **Backend:** one Apps Script web app (`backend/Code.gs`). It stores data in a Google Sheet and sends codes through Gmail.
- **Cost:** free.

## Project structure

```
.
├── backend/
│   └── Code.gs                         # Auth + sync API (Google Apps Script)
├── index.html                          # Home: subject list and progress
├── login.html                          # Log in, sign up, forgot password, guest entry
├── profile.html                        # Profile and account settings
├── auth.js                             # Page guard, sync engine, password rules
├── lexica-mixed.html                   # Mixed random test
├── lexica-synonym-antonym.html
├── lexica-phrase-idiom.html
├── lexica-analogy.html
├── lexica-spelling.html
├── lexica-group-verb.html
├── lexica-translation-proverbs.html
├── lexica-one-word.html
├── lexica-literature.html
└── lexica-studio.html                  # Card-stack "Studio" experience
```

## Getting started

### 1. Backend (Google Apps Script)

1. Create a new **Google Sheet**.
2. Open **Extensions → Apps Script** and replace the default code with `backend/Code.gs`.
3. Select the `setup` function and click **Run**. Approve the permissions. This creates the sheets and a private secret key for hashing.
4. Click **Deploy → New deployment → Web app**.
   - *Execute as:* **Me**
   - *Who has access:* **Anyone**
5. Copy the web app URL. It ends in `/exec`.
6. *(Optional)* Add a daily time-driven trigger for `cleanup` to keep the sheet tidy.

> **Updating later:** use **Deploy → Manage deployments → ✏️ → New version** so the URL stays the same.

### 2. Frontend

1. Open `auth.js` and set `API_URL` to your `/exec` URL.
2. Push the site files to a GitHub repository.
3. Enable **Settings → Pages** and choose your branch.

### 3. Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Security

Lexica treats the backend as hostile territory. Highlights:

| Area | What is in place |
|---|---|
| **Passwords** | 10–100 characters with upper and lower case, a number and a symbol. Common passwords, keyboard runs, repeated characters, the site name, and the user's own username or email are rejected. Checked in the browser and again on the server. |
| **Storage** | Passwords are salted and hashed with a server-side secret. Session tokens and email codes are stored only as hashes. |
| **Login** | Email code on every login, 5 attempts per code, lockout after repeated wrong passwords, identical errors for unknown users. |
| **Unique accounts** | Usernames are unique ignoring case and underscores. Reserved names are blocked. One inbox cannot be registered twice (`+tags` and Gmail dots are normalised). |
| **Abuse limits** | Request size cap, site-wide request and sign-up rate limits, account cap, per-address email limits, reset and username-change limits, capped progress storage, limited live logins per user. |
| **Input safety** | Every field must be plain text. Saved progress must be valid JSON. Sheet cells are written as text, so formula injection is not possible. |
| **Browser** | Content-Security-Policy, no referrer leakage, `noopener noreferrer` on external links, anti-clickjacking guard, no `eval`. |

Details, limits and honest caveats are in [SECURITY-NOTES.md](SECURITY-NOTES.md).

### Email sending limits

Verification codes are sent with Gmail through Apps Script, so Google's own daily limits apply: about **100 recipients per day** on a free Gmail account and about **1,500 per day** on Google Workspace. When the limit is reached, sending fails and people see "Could not send the email right now". It resets on its own. If you grow beyond the limit, run the script from a Workspace account.

## Backend API

All calls are `POST` with a JSON body and an `action` field.

| Action | Purpose |
|---|---|
| `register`, `login` | Start a sign-up or login and email a code |
| `verify`, `resend` | Finish with the emailed code, or ask for a new one |
| `me`, `logout` | Check or end a session |
| `forgot_start`, `reset_password` | Reset a forgotten password |
| `change_username`, `change_password` | Account settings (password required) |
| `pw_otp_start`, `pw_otp_confirm` | Change the password with an emailed code |
| `email_change_start`, `email_change_verify` | Change email, confirmed at the new address |
| `pull`, `push` | Download and save progress |

## Customising

- **Colours and themes:** edit the CSS variables at the top of each page.
- **Limits and rules:** change the `CFG` block in `backend/Code.gs` (session length, rate limits, password length and more).
- **Email design:** edit `sendCode_` in `backend/Code.gs`.

## Contributing

Bug reports and ideas are welcome. Open an issue first to discuss larger changes. Please do not post security problems publicly. Contact the maintainer directly instead.

## License

© 2026 Shuvo Khandakar. All rights reserved.
Replace this section if you want to publish the project under an open-source license.
