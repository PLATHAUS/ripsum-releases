# RIPsum Downloads

Download the latest version of RIPsum from the [Releases](https://github.com/PLATHAUS/ripsum-releases/releases) page.

Visit [ripsum.app](https://ripsum.app) for more info.

## Verifying Downloads

Each release includes SHA-256 checksums. Verify your installer before running it:

**macOS:**
```sh
shasum -a 256 RIPsum_<version>_universal.dmg
```

**Windows (PowerShell):**
```powershell
Get-FileHash RIPsum_<version>_Setup.exe -Algorithm SHA256
```

Compare the output against the checksum listed in the release notes.

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md). Do not open a public issue for security problems.
