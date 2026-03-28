# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in RIPsum, please report it responsibly.

**Do not open a public GitHub issue for security vulnerabilities.**

Email: **security@ripsum.app**

Include in your report:
- A description of the vulnerability and its potential impact
- Steps to reproduce or proof-of-concept
- Affected version(s) and platform(s)

We aim to acknowledge reports within **48 hours** and provide an initial assessment within **7 days**.

## Scope

The following are in scope:

- RIPsum desktop application (macOS, Windows)
- [ripsum.app](https://ripsum.app) website and any associated APIs
- Automatic dependency download mechanism (yt-dlp, ffmpeg)

The following are **out of scope**:

- Vulnerabilities in yt-dlp, ffmpeg, or other third-party tools bundled or downloaded by RIPsum (report these to their respective projects)
- Social engineering attacks
- Denial of service against ripsum.app

## Verifying Release Integrity

Each release includes SHA-256 checksums for all downloadable binaries. You can verify your download before installing:

**macOS:**
```sh
shasum -a 256 RIPsum_<version>_universal.dmg
```

**Windows (PowerShell):**
```powershell
Get-FileHash RIPsum_<version>_Setup.exe -Algorithm SHA256
```

Compare the output against the checksum published in the [release notes](https://github.com/PLATHAUS/ripsum-releases/releases).

## Supported Versions

Only the latest release receives security fixes. We recommend always running the most recent version.

| Version | Supported |
|---------|-----------|
| Latest  | Yes       |
| Older   | No        |

## Disclosure Policy

We follow coordinated disclosure. Once a fix is released, we will publicly acknowledge the reporter (unless anonymity is requested) in the release notes.
