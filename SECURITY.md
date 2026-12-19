# Security Policy

## Reporting a vulnerability

Report a security vulnerability through GitHub's private vulnerability
reporting: open this repository's **Security** tab and choose **Report a
vulnerability**, or go directly to

> https://github.com/Arcusfoundry/update-arbiter/security/advisories/new

Your report stays private to the people who maintain this repository until a
fix is published.

**Please do not open a public issue for a suspected vulnerability.** If you have
found an exposed credential, describe where it appears rather than pasting the
credential itself.

## Scope

Update Arbiter changes how Windows 11 applies updates, and its components run
with elevated privileges. The PowerShell at the root of this repository
(`UpdateArbiter.ps1`, `UpdateArbiterTray.ps1`, `update-arbiter-1.0.0.ps1`) and
the released binaries (`UpdateArbiter.exe`, `UpdateArbiterTray.exe`) are
therefore security-relevant.

We are particularly interested in two things:

- anything that lets a user without administrative rights influence what runs
  elevated, or what the scheduled components execute
- anything that suppresses a **security update** rather than deferring a
  **reboot**, since the tool's stated purpose is to defer the reboot while
  letting security updates flow

The most recent release publishes `SHA256SUMS.txt`; please check a download
against it before reporting a corrupted file.

## What to include

- what the problem is, and the release or version you found it in
- the steps needed to reproduce it
- what someone could do with it

A proof of concept helps. Please do not test against machines or accounts that
are not your own.

Report against the most recent release where you can, so we are not chasing
something already fixed.

## What happens next

We will acknowledge your report, investigate it, and tell you what we find. If
we accept it, we will fix it and credit you in the published advisory unless you
would rather we did not. If we decline it, we will tell you why.

This policy sets out how to reach us, and does not state a response time.
