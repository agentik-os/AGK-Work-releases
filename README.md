# AGK WORK

Keep the brief, the decisions and the people doing the work in one channel. Bring an agent into the discussion when you need a hand.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/preview-dark.gif">
  <img src="assets/preview-light.gif" width="1200" alt="A sample team switches between a project channel, the Workspace Director and keyboard shortcuts.">
</picture>

_A sample team switches between a project channel, the Workspace Director and keyboard shortcuts._

## Desktop client

For teams running a WORK server. The desktop client connects to `127.0.0.1:5180` by default. Ask your workspace administrator for the team configuration before installing. This package does not provision a server or create an account.

**[Download AGK WORK 0.1.0 for Apple silicon](https://github.com/agentik-os/AGK-Work-releases/releases/download/v0.1.0/AGK-Work-0.1.0-mac-arm64.pkg)** · [SHA-256](https://github.com/agentik-os/AGK-Work-releases/releases/download/v0.1.0/SHA256SUMS) · [Release history](https://github.com/agentik-os/AGK-Work-releases/releases)

The application has an ad hoc signature. The installer has no Developer ID signature or Apple notarization. macOS or your organization may block it. Follow your organization’s installation policy.

### Install from Terminal

Quit the previous desktop client. Keep its application data. This command downloads the current user package, verifies the file and starts the macOS installer.

```sh
p="$(mktemp -d)/AGK-Work.pkg" && curl -fsSL https://github.com/agentik-os/AGK-Work-releases/releases/download/v0.1.0/AGK-Work-0.1.0-mac-arm64.pkg -o "$p" && echo "e8114cad0e998d22e8a01b5ee10118bf437d3130b2e0d3874540fda8db9bb6e1  $p" | shasum -a 256 -c - && /usr/sbin/installer -pkg "$p" -target CurrentUserHomeDirectory
```

Open **AGK WORK** from your home Applications folder. When the team server becomes available, the waiting window reconnects automatically. Sign in with the account your team uses. If you see the waiting screen, check with your administrator that the server is running at the displayed address.

Windows and hosted sign-up are not available in this release.

## Agentik OS

[AGK WORK](https://work.agentik-os.com) · [Agentik OS](https://agentik-os.com) · [AGK Code](https://github.com/agentik-os/AGK-Code-releases)

This repository contains public product material. The application source is private.
