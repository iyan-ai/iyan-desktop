# Security policy

## Reporting a vulnerability

Email **security@iyan.ai** with a description, the version of the app (Profile,
"App version"), your system, and steps to reproduce. Please do not open a
public issue for a vulnerability. We will tell you when a fix is released.

## Supported versions

Only the latest release is supported. The app offers the update by itself; it
is also on the [releases
page](https://github.com/iyan-ai/iyan-desktop/releases/latest).

## What an update must pass

The app replaces itself only with a download whose SHA-256 matches the
release's `SHA256SUMS` and, on the Mac, that is signed with the Apple Developer
ID of PontSys Inc. (team `23H46BMB5M`, identifier `ai.iyan.mobapp`) and that
Gatekeeper accepts as notarized. A download that fails one of these is
discarded. On the Mac, the signed app must also carry the version of that
release, newer than the installed one.