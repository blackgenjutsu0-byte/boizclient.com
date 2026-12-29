# BoizLauncher automatic updates

BoizLauncher checks a `version.json` on your website at every start. When it advertises a newer
version, the launcher shows what is new, downloads the new EXE with progress and retry/resume,
verifies it against the SHA-256 in `version.json`, and hands it to `BoizUpdater.exe`, which closes
the old build safely, keeps `BoizLauncher.exe.bak`, swaps in the verified EXE and restarts the
launcher. Users never download installers by hand: **you upload the new EXE + `version.json` and
they get the new version on their next start (or immediately via the update card).**

The existing UI, accounts, settings, mods, skin and launch logic are untouched; the updater only
adds the sidebar update card (it already existed) and an update dialog in the same Boiz style.

## 1. What is in the box

| File | Role |
|---|---|
| `src\Updater.cs` | `Updater` state machine: feed fetch, version compare, trusted-HTTPS checks, resumable download, SHA-256/size/PE verification, hand-off to the helper. Also holds the 3 settings below. |
| `src\UpdaterHelper.cs` | `BoizUpdater.exe` (separate executable, also embedded in `BoizLauncher.exe`): waits for the launcher to exit, backs up, installs, verifies, relaunches, rolls back on failure. |
| `src\NovaMainForm.cs` | Update prompt (`Update available` â†’ `Downloading %` â†’ `Ready to install` / `Update failed`), sidebar card states, `Update Now` / `Later` / `Retry` / `Restart & Update` / `Hide` handling. |
| `src\Program.cs` | Recognises `--updated` and `--update-failed` on start-up (toast + log line). |
| `build.ps1` | Now also builds `dist\BoizUpdater.exe` and embeds it into `dist\BoizLauncher.exe` as `BoizUpdater.exe`. |
| `tools\publish-update.ps1` | One command that turns `dist\BoizLauncher.exe` into the two upload files (`BoizLauncher-<version>.exe` + `version.json`). |
| `tests\run-update-tests.ps1` | Automated end-to-end suite: drives the real window, a local HTTPS copy of the update site, and the real helper through 16 scenarios (incl. failed downloads, tampering, redirects, rollback, two consecutive updates). |
| `tests\mock-update-server.ps1` | The local HTTPS server used by the suite (Range support, cut-connection, 500s, redirects, slow mode). |
| `tests\report\` | Generated `REPORT.md`, per-test logs and screenshots. |

## 2. Settings (top of `src\Updater.cs`)

```csharp
public const string VersionUrl = "https://theboizgamerz.github.io/BoizLauncher/version.json";
static readonly string[] TrustedHosts = new string[] { "theboizgamerz.github.io" };
public const string CurrentVersion = "1.1.0";
```

* **Assumption:** your site was not named in the request, so the feed defaults to the GitHub Pages
  address that matches the existing README ("TheBoizGamerz"). If your real site differs, change
  `VersionUrl` and `TrustedHosts` (host only, no `https://`, no path) and rebuild.
* `VersionUrl` **must** be `https://` on a host that is in `TrustedHosts`. Everything else is
  rejected before a single byte is downloaded.
* `CurrentVersion` is the version of the build inside the EXE. **Bump it for every build you
  publish**, then rebuild. `publish-update.ps1` refuses to publish when it does not match `-Version`.

## 3. `version.json` on your website

Put `version.json` at `https://theboizgamerz.github.io/BoizLauncher/version.json` (for GitHub
Pages: commit it to the `BoizLauncher` folder of the `theboizgamerz.github.io` repo). The update
EXE sits next to it.

```json
{
  "version": "1.2.0",
  "url": "BoizLauncher-1.2.0.exe",
  "sha256": "8a27f9d303b8e8194b66749cdbe0888d51911e74c9827fb0eeb43be50d171865",
  "size": 787456,
  "notes": "What's new in 1.2.0:\n- Automatic updates\n- Bug fixes"
}
```

| Field | Required | Rules |
|---|---|---|
| `version` | yes | 1â€“4 numeric parts, optional leading `v` (`1.2`, `1.2.0`, `1.2.0.3`). Compared numerically with `CurrentVersion`; non-numeric values (`1.2.0-beta`) are rejected. |
| `url` | yes | Absolute `https://` URL or relative to `version.json`. Host must be in `TrustedHosts`; plain `http`, other hosts, `user:pass@` URLs and redirects to untrusted hosts are refused. |
| `sha256` | yes | Exactly 64 hex chars. Download is rejected unless the file hashes to this value. |
| `size` | yes | Exact byte count, `> 0` (also capped at 256 MB). A mismatch aborts/restarts the download. |
| `notes` | no | Shown in the prompt under "WHAT'S NEW IN vX". Plain text, `\n` allowed, trimmed to 1200 chars. |

Only `version` greater than the installed `CurrentVersion` triggers an update. A missing or invalid
feed is **not** fatal: the launcher stays on the current version, the sidebar card turns red and
the reason is written to `launcher.log`. The check never blocks the UI and never downloads anything
until the user presses **Update Now**.

## 4. One-time setup

1. Edit `src\Updater.cs` if needed (`VersionUrl`, `TrustedHosts`, `CurrentVersion = "1.1.0"`).
2. Build:
   ```powershell
   cd BoizLauncher
   powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1
   ```
   Produces `dist\BoizLauncher.exe`, `dist\BoizUpdater.exe`, `dist\BoizSkinServer.exe`.
3. Publish the first updater-aware build:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File tools\publish-update.ps1 -Version 1.1.0 -Notes "First build with automatic updates"
   ```
   Creates `publish\BoizLauncher-1.1.0.exe` and `publish\version.json`.
4. Upload both files to `https://theboizgamerz.github.io/BoizLauncher/` (GitHub Pages: commit to the
   site repo; plain hosting: drop them in the same folder). Upload the EXE first, `version.json`
   last so nobody reads a feed pointing at a file that is not there yet.
5. **Existing v1.0 users** (the build without any updater) must install this 1.1.0 build once
   manually (e.g. send them the same `BoizLauncher-1.1.0.exe`). Every version from here on updates
   itself automatically. Hosting the file online for them to download once is enough.
6. If your host sends HTML instead of 404, still check that
   `https://theboizgamerz.github.io/BoizLauncher/version.json` returns your JSON in a browser.
   For custom domains, serving the files with `Cache-Control: no-cache` on `version.json` avoids
   stale CDN copies (the launcher already appends a cache-busting query and sends `no-cache`).

## 5. Every future release

1. Bump `CurrentVersion` in `src\Updater.cs` (e.g. `"1.1.0"` â†’ `"1.2.0"`).
2. Rebuild: `powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1`.
3. Publish:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File tools\publish-update.ps1 -Version 1.2.0 -Notes "What's new..."
   ```
4. Upload `publish\BoizLauncher-1.2.0.exe`, then `publish\version.json` (overwrite it last).
5. Nothing else. Users still on 1.1.0 see the prompt on next start; users on an older version than
   the latest download the latest directly.

Keep old `BoizLauncher-<version>.exe` files online until no one can still be on an older
`version.json`; they are never needed for rollback (rollback uses the local `.bak`).

## 6. What the user sees

1. Start â†’ background check (`GET version.json`). Up to date â†’ nothing changes (subtle toast
   "You're on the latest version" only when they triggered the check themselves).
2. New version â†’ **Update available** dialog in the launcher with **current version**, **latest
   version**, release notes, file size and **Update Now** / **Later** (also `Esc` / `Ã—`).
   *Later* closes the dialog; the sidebar card keeps showing "Update vX â€” Update available Â· click"
   and reopens it. On the next launcher start it asks again.
3. **Update Now** â†’ progress view: phase, percentage, `0.25 MB / 0.75 MB`, gradient progress bar,
   bytes/status, **Hide** (download continues in the background, sidebar card shows the same
   percent) and auto-reopen when download finishes. Windows Firewall prompts do not appear because
   the launcher only makes outbound HTTPS connections.
4. Download end â†’ "Verifying SHA-256 checksum" â†’ **Ready to install** dialog with **Restart &
   Update** / **Later**. Dismissing keeps the verified EXE staged; clicking the cyan sidebar card
   ("Update ready") comes back to it; after a restart the file is re-verified and reused if valid.
5. **Restart & Update** â†’ launcher closes â†’ `BoizUpdater.exe` waits for exit, backs up the old EXE,
   copies the staged EXE in, re-verifies the installed file, starts it with `--updated`.
   The new launcher shows "Updated to BoizLauncher vX" and runs the normal startup check.
6. Failures keep the old build working:
   * check/network/download/checksum errors â†’ **Update failed** dialog with the exact reason and
     **Retry** / **Later** (or a red sidebar card if the prompt was closed);
   * install/backup problems â†’ helper restores `BoizLauncher.exe.bak` (verified by hash) and
     relaunches the old build with `--update-failed`, which shows "Update failed Â· kept the
     previous version".

## 7. Security model

* **HTTPS + host allow-list**: feed and file URLs are parsed and checked (`https`, no userinfo,
  host exactly in `TrustedHosts`). Redirects are followed manually, at most 5 hops, and every hop
  is validated again; a redirect to `http://` or another host is blocked. The default
  `ServicePointManager.ServerCertificateValidationCallback` is left untouched, so the OS certificate
  store validates the TLS chain.
* **Integrity**: `sha256` and `size` in `version.json` are mandatory; a file is only unpacked from
  staging after size, SHA-256 and a PE (`MZ`/`PE\0\0`) header check. The hash is checked again
  before hand-off, **again in `BoizUpdater.exe` before it touches `BoizLauncher.exe`**, and again
  on the installed file after the swap. Nothing unverified is ever started or executed.
* **Fail-safe swap**: the running EXE is never overwritten in place; the helper writes
  `BoizLauncher.exe.new`, checks its hash, swaps it in, and keeps `BoizLauncher.exe.bak` (hash
  verified on rollback).
* **Feed is data, not instructions**: the updater only reads the five fields above. Missing,
  oversized or malformed feeds are errors, never fallbacks to other sources.
* **Integrity vs. authenticity**: SHA-256 protects against corrupted/tampered downloads and a
  compromised CDN, but the trusted `sha256` itself comes from your HTTPS site. Whoever can rewrite
  `version.json` on your host can serve an update â€” protect the site account with 2FA/strong
  password. For defence in depth, signing `version.json` with an offline key (e.g. Ed25519/ECDSA
  via `System.Security.Cryptography` or an Authenticode signature checked with WinVerifyTrust) is
  the next step; it was not added because it would require you to manage a private signing key for
  every release.

## 8. Local files touched

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\BoizLauncher\update\BoizLauncher-<ver>.exe` | staged, verified download (removed on next start, on re-check, or after install) |
| `%LOCALAPPDATA%\BoizLauncher\update\BoizUpdater.exe` | helper extracted from the launcher for this install |
| `%LOCALAPPDATA%\BoizLauncher\update\update-job.json` | job description for the helper (deleted on next start) |
| `<folder of BoizLauncher.exe>\BoizLauncher.exe.bak` | previous working build, kept after every update; used for rollback |
| `%LOCALAPPDATA%\BoizLauncher\logs\launcher.log` | `updater:` lines for checks, downloads, rejections, hand-off |
| `%LOCALAPPDATA%\BoizLauncher\logs\updater.log` | step-by-step helper log (backup, install, verify, relaunch, rollback) |

Accounts, `launcher.cfg`, skins, mods and `.minecraft` are never modified by the updater.
`BoizUpdater.exe` exits by itself once the new launcher is started.

## 9. Build requirements

Windows 10/11 x64 with .NET Framework 4.x (`csc.exe` 4.8 from `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319`).
No Visual Studio, SDK, NuGet or admin rights needed to build.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1
```

## 10. Tests

`tests\run-update-tests.ps1` builds everything from source, hosts a local HTTPS copy of
`https://theboizgamerz.github.io/BoizLauncher/` on 127.0.0.1:443 (temporary `hosts` line + trusted
self-signed certificate â€” **needs an elevated PowerShell**), launches the real v1.1.0 launcher and
clicks the real UI through Win32 window messages, and restores the machine at the end.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run-update-tests.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run-update-tests.ps1 -Only "T10*"   # subset
```

Covered scenarios (see `tests\report\REPORT.md` for the latest run, logs and screenshots):

| Test | What it proves |
|---|---|
| T01 | equal version â†’ no prompt, sidebar manual re-check, no EXE request |
| T02 | notification shows current/latest; `Later` closes; sidebar reopens; `Update Now` downloads + verifies + stages |
| T03 | connection cut mid-download â†’ automatic Range resume â†’ 206 â†’ SHA-256 verified |
| T04 | server ignores `Range` (answers 200 with full body) â†’ partial discarded, clean re-download |
| T05 | progress prompt, `Hide` keeps downloading, sidebar reopens live progress |
| T06 | malformed `sha256` rejected before download; wrong `sha256` â†’ download rejected twice, nothing staged, helper never starts |
| T07 | tampered payload (same size, different bytes) rejected by SHA-256; old version untouched |
| T08 | `http://`, foreign host, look-alike host, protocol-relative and `user:pass@` URLs rejected before any request |
| T09 | redirects: untrusted host / downgrade to HTTP blocked for feed and EXE; redirects staying on the trusted HTTPS host are followed |
| T10 | HTTP 500 ×8 → clean error, no leftovers; connections cut every 100 KB → Range resumes (206, 6 per run) then clean error; feed 500 → quiet error → sidebar card re-check recovers |
| T11 | 10 malformed/incomplete `version.json` variants rejected, zero EXE requests; valid feed recovers |
| T12 | `BoizUpdater.exe` invoked directly with a tampered staged file refuses (exit 2), doesn't touch the EXE, relaunches old build |
| T13 | backup step blocked (directory squatting on `.bak`) â†’ helper exits 4, v1.1.0 untouched, relaunched with `--update-failed` |
| T14 | full update v1.1.0 â†’ v1.2.0 after an interrupted download: backup, swap, verify, relaunch, staged cleanup, new launcher up to date |
| T15 | second release v1.2.0 â†’ v1.3.0 in the same session via sidebar re-check |
| T16 | version comparison: lower (1.0.9) and equal (1.1) â†’ up to date; higher (v999.0.0.0) â†’ prompt |

The suite's `tests\mock-update-server.ps1` can also be run by hand for manual poking; point
`-DocRoot` at a folder containing `BoizLauncher\version.json` and the EXE files.

## 11. Troubleshooting

* **"Update check failed"** â€” open `https://theboizgamerz.github.io/BoizLauncher/version.json` in a
  browser. 404 = file not uploaded at that path; HTML = host rewrote the 404; DNS/hosting issue
  otherwise. Details are in `%LOCALAPPDATA%\BoizLauncher\logs\launcher.log` (`updater:` lines).
* **"rejected update: ... sha256 / size / url"** â€” `version.json` is missing a field or the host is
  not in `TrustedHosts`. Re-run `tools\publish-update.ps1` instead of editing the JSON by hand.
* **"Couldn't check ... for updates"** with a host message â€” `VersionUrl` host must match
  `TrustedHosts` exactly.
* **`Update failed Â· launcher folder is not writable`** â€” the launcher is in a read-only location
  (e.g. `Program Files` for a non-admin user). Keep `BoizLauncher.exe` in a user-writable folder.
* **Helper log** â€” `%LOCALAPPDATA%\BoizLauncher\logs\updater.log` shows every step with timestamps;
  `BoizLauncher.exe.bak` next to the EXE is always the last working build.
