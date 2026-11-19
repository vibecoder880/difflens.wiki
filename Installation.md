# Installation

DiffLens ships as unsigned-but-verifiable installers built entirely in GitHub Actions from clean checkouts. Grab the artifacts for your platform from the [releases page](https://github.com/vibecoder880/difflens/releases). There is **no account, no license key, no server** — nothing to configure before your first diff.

## System requirements

| Requirement | Minimum | Notes |
|---|---|---|
| OS | Windows 10/11 x64, macOS 14+ (Apple Silicon), Linux x64 | Intel Macs are **not** supported in v1 |
| RAM | 8 GB recommended | The e5 embedding model runs comfortably in ~500 MB. The optional Qwen3-4B explanation model wants ≥ 8 GB RAM; the Qwen2.5-3B fallback fits in 6 GB. |
| Disk | ~300 MB for the app | Plus ~118 MB for the required embedding model, ~65 MB for `llama-server`, and 2.0–2.5 GB for an optional GGUF explanation model (your choice). |
| Display | Any desktop environment | A standard Tauri 2 (WebKit/WebView2/WebKitGTK) window. |

## Windows 10/11 x64

1. Download the `.msi` (or the NSIS `.exe`) from the latest release.
2. **SmartScreen** shows an unsigned-installer warning because v1 has no Authenticode certificate. Click **More info → Run anyway**.
3. Follow the installer. The `.msi` installs per-machine; the NSIS `.exe` is the same app with a wizard UI.

## macOS 14+ (Apple Silicon)

1. Download the `.dmg` (aarch64) and open it.
2. Drag DiffLens to `Applications` and launch it. Because the build is unsigned (no Apple Developer ID for v1), Gatekeeper blocks the first attempt.
3. **Right-click the app → Open**, then confirm in the dialog. This is needed once; afterwards macOS remembers your choice.
4. Intel Macs: not supported in v1 — there is no x86_64 macOS build.

## Linux x64

Two artifacts are published:

- **`.AppImage`** — make it executable first, then run it. It needs FUSE (on Debian/Ubuntu: `sudo apt-get install libfuse2`).
  ```bash
  chmod +x DiffLens_1.0.1_amd64.AppImage
  ./DiffLens_1.0.1_amd64.AppImage
  ```
- **`.deb`** — installs system-wide:
  ```bash
  sudo dpkg -i difflens_1.0.1_amd64.deb   # or: sudo apt install ./difflens_1.0.1_amd64.deb
  ```

(RPM builds are not published in v1; AppImage or extract-the-deb are the options on Fedora/openSUSE.)

## Why "unsigned" is safe here

- Every installer is built by the public [release workflow](https://github.com/vibecoder880/difflens/blob/main/.github/workflows/release.yml) on GitHub-hosted runners from a clean checkout — the full build log is public.
- All third-party GitHub Actions in that workflow are pinned to commit SHAs (supply-chain hardening added in v1.0.1).
- Every release publishes SHA-256 checksums, so you can prove the bytes you downloaded are the bytes the workflow produced (next section).

## SHA-256 verification walkthrough

Each release page lists a `checksums.txt` (or per-artifact hashes in the release notes) produced during the build.

### Linux / macOS

```bash
# Option A — one-shot check (file names in checksums.txt must match your downloads)
sha256sum -c checksums.txt

# Option B — manual compare
sha256sum DiffLens_1.0.1_amd64.AppImage
# compare the output to the published hash:
grep AppImage checksums.txt
```

On macOS use `shasum -a 256 <file>` in place of `sha256sum`.

### Windows (PowerShell)

```powershell
# One file
Get-FileHash .\DiffLens_1.0.1_x64-setup.exe -Algorithm SHA256

# Compare against checksums.txt line by line
Get-Content checksums.txt | ForEach-Object {
  $expected, $name = ($_ -split '\s+', 2) | ForEach-Object { $_.Trim() }
  $actual = (Get-FileHash $name -Algorithm SHA256).Hash.ToLower()
  if ($actual -ne $expected.ToLower()) { "MISMATCH: $name" } else { "OK: $name" }
}
```

A hash mismatch means the download was corrupted or tampered with — delete it and re-download; if it persists, open an issue.

## After install: the Downloads screen

The installer is deliberately small. On first use DiffLens asks to download, through its in-app **Downloads** screen, the components it needs — each SHA-256-verified against a manifest pinned at compile time:

| Component | Size | Required? | License |
|---|---|---|---|
| multilingual-e5-small (ONNX, quantized) | ~118 MB | Yes (for semantic alignment) | MIT |
| `llama-server` sidecar (llama.cpp `b12503`) | ~13–25 MB per OS | Only for AI explanations | MIT |
| Qwen3-4B-Instruct-2507 GGUF (Q4_K_M) | ~2.4 GB | No — primary explanation model | Apache-2.0 |
| Qwen2.5-3B-Instruct GGUF (Q4_K_M) | ~2.0 GB | No — low-RAM fallback | Apache-2.0 |

Downloads are resumable (`.part` files) and cancellable. Details: [[AI-Explanations-Setup]]. What is **not** needed: no account, no telemetry opt-in, no API keys from any cloud provider, no server.
