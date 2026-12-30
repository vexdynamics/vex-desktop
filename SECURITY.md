# Security

## This is a beta

VEX uses established cryptographic libraries, but how it uses them has **not been reviewed by anybody independent**. It has no security certification. Do not use it where the exposure or loss of what you write could hurt you.

## What is protected

- **Private communities and direct messages** are end-to-end encrypted. The server that carries them cannot read them.
- **Everything you publish is signed** by you, so that others notice changes to it.
- **Connections** to a server are encrypted.
- **On your computer**, a passphrase encrypts your key and the message database.
- **Backups** of your identity are encrypted with their passphrase.

## What is not

- **Open communities** are not end-to-end encrypted: their server and everybody who joins can read them. The **feed** is not encrypted either: everybody who may use the same server can read your posts and your profile.
- **The server sees** who writes in which community, when, and how much, and your internet address. It also sees the names of communities and channels, and who is in them, private ones included.
- **No forward secrecy.** Somebody who gets your key can read what it could decrypt before, not only what follows.
- **No protection against future quantum computers.**
- **What others have, they have.** Members of a private community can copy what they read. Deleting a message asks other apps to forget it, and cannot force them.
- **A computer that somebody else controls** can read along while VEX is open. Without a passphrase, whoever can read your files can become you.
- **Lost or stolen keys** cannot be replaced. Keep a backup, and keep it safe.
- **Packages are not signed** in this beta. Compare their checksums.
- **Addons** run in a sandbox and ask for what they need. Install only those you trust.

## Reporting a vulnerability

Please do not open a public issue. Use [Report a vulnerability](https://github.com/vexdynamics/vex-desktop/security/advisories/new): only VexDynamics sees it. Say what you did, what happened, and with which version. Never send your private key, a backup or a passphrase.

Only the newest beta gets fixes.
