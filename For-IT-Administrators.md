# For IT administrators

The rest of this wiki is for the people who use the app. This page is for whoever has to
deploy it.

> **The step-by-step instructions are in
> [docs/ADMIN.md](https://github.com/Bhairav-Pardiwala/PromptRedactionStudio/blob/main/docs/ADMIN.md)**,
> in the repository, so they stay in step with the code. This page is the ten-minute
> orientation you read first.

## What you are deploying

One server, and a desktop app on each person's machine.

- **The server** is a container. It holds the language models and does the detection. It
  keeps nothing: the mapping that would undo a redaction lives in memory for an hour, and
  the desktop app doesn't even ask the server to remember that much.
- **The desktop app** sits in the system tray. Copy text anywhere, press a hotkey, paste
  the redacted version. Press the other hotkey on the model's reply to put the real values
  back.

No AI model is ever called, and the server makes no outbound connections. That second
claim is enforced by a test in the build that intercepts every network call and fails if
anything reaches off the machine.

## Choose a setup

| | **Setup A — shared key** | **Setup B — single sign-on** |
|---|---|---|
| Sign-in | one key, shared by everyone | each person's own account |
| Choose it when | the server is on a private network or VPN | the server is reachable from wherever your users are |
| You need | a server and HTTPS | a server, two app registrations, two proxy containers |
| Who did what | not recorded | per user |
| Removing someone | rotate the key for everyone | disable their account |

Both keep the desktop app working. Setup B has been tested end to end with Microsoft Entra
ID; any OIDC provider works the same way.

One thing to check early if you already have a reverse proxy: **it must be able to accept
bearer tokens.** The desktop app is not a browser and can't complete an interactive login
in the middle of a hotkey press, so a proxy left on cookie-session defaults will turn it
away. The guide lists which proxies do what.

## Configuring everyone's machine

Drop a `managed.json` file onto each machine with the tooling you already use — Intune,
Group Policy, Jamf, Ansible. No installer integration needed.

| | Path |
|---|---|
| Windows | `%ProgramData%\PromptRedactionTray\managed.json` |
| macOS | `/Library/Application Support/PromptRedactionTray/managed.json` |
| Linux | `/etc/promptredactiontray/managed.json` |

Anything you put there overrides what a user sets, is merged field by field, and is never
written back into their own settings file.

## Before a security review

Worth knowing now rather than in the meeting:

- **There is no audit trail.** The server records no history of who redacted or restored
  what. In Setup B, your proxy's logs are the only record.
- **The central redaction policy is advisory.** The desktop app follows it; the server does
  not enforce it, so someone calling the API directly can switch redaction off.
- **The downloads are not code-signed**, so you'll need to sign them or allow-list them.
- **Sign-in tokens are encrypted on Windows only.** On macOS and Linux they sit in a file
  only that user can read.
- **It has not been security-audited.** It is a redaction tool, not a compliance product —
  it does not make you GDPR- or HIPAA-compliant on its own. See
  [Privacy and Data Handling](Privacy-and-Data-Handling) for what it does and does not
  promise.

## Next

- **[docs/ADMIN.md](https://github.com/Bhairav-Pardiwala/PromptRedactionStudio/blob/main/docs/ADMIN.md)** — the setup steps, every setting, and troubleshooting
- **[Privacy and Data Handling](Privacy-and-Data-Handling)** — what is stored, where, and for how long
- **[Using the Desktop App](Using-the-Desktop-App)** — what to send your users once it's deployed
