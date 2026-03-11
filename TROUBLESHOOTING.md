# RIPsum Troubleshooting

## "python3" permission popup on macOS

**Symptom:** A macOS dialog keeps appearing asking about `python3` access or permissions.

**Cause:** RIPsum uses a Python-based download engine. macOS security (Gatekeeper) may prompt you to approve this.

**Fix:**
1. Open **System Settings > Privacy & Security**
2. Scroll down and look for a message about `python3` or `RIPsum` being blocked
3. Click **"Allow Anyway"** or **"Open Anyway"**
4. If prompted again, click **Open** in the confirmation dialog
5. You may also need to grant RIPsum access under **Files and Folders** and **Full Disk Access**

If the popup persists:
1. Quit RIPsum completely
2. Open **Terminal** and run: `xattr -cr /Applications/RIPsum.app`
3. Relaunch RIPsum

## Downloads show as "unknown"

**Symptom:** After pasting a URL and downloading, the file appears as "unknown" with no proper name or format.

**Cause:** This is usually caused by the python3 permission issue above. When macOS blocks the download engine, it cannot fetch media metadata (title, format), so the result falls back to "unknown".

**Fix:**
1. First, resolve the python3 permission issue above
2. Delete and redownload the failed files
3. Try pasting the URL again

If downloads still show as "unknown" after fixing permissions:
1. Make sure you are using a supported URL (YouTube, SoundCloud, etc.)
2. Check that your internet connection is stable
3. Try quitting and relaunching the app
4. If the issue persists, delete the app and reinstall from the [Releases page](https://github.com/PLATHAUS/ripsum-releases/releases)

## App won't open after download

1. Right-click the app and select **Open** (instead of double-clicking)
2. Click **Open** in the security dialog
3. If that doesn't work, run in Terminal: `xattr -cr /Applications/RIPsum.app`

## Still need help?

Report issues at [github.com/PLATHAUS/ripsum-releases/issues](https://github.com/PLATHAUS/ripsum-releases/issues)
