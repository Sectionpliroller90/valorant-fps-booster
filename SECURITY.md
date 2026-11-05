# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please do not open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/Sectionpliroller90/valorant-fps-booster/security/advisories/new).

We aim to acknowledge reports within 48 hours and ship a fix for confirmed critical issues within 7 days.

## Official downloads only

FPS Booster for Valorant is distributed only through [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases), winget and Scoop.
Every installer is code-signed and published with a SHA-256 checksum. "FPS boosters" with the same name on other sites may contain malware.

## What the app can access

The app reads and writes the game's settings file, changes a small set of Windows settings and reads frame-time events through PresentMon. It does not access the game process or its memory, and it has no telemetry. If you find a build that does more than this, report it.
