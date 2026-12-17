# Acreetium -- part of the one unified Chromium LTS build

Directed by Natalie, 2026-12-16.

Acreetium is not a separate Chromium build. It is the Android
WebView/browser output of the SAME unified build as Fluorite: one
Chromium source tree, one LTS pin, everything included. What differs
is only the patch layer and the target settings -- Acreetium applies
the Vanadium + LineageOS + Cromite + Acreetium patch layers
(`patches/0001..9000`) and builds `system_webview_apk` +
`chrome_public_apk` for Android. See the Fluorite repo's
`build/LTS.md` for the full policy.

## The LTS pin for this patch layer

- LTS channel milestone: **M150**, branch **7871** -- same as
  everything else. The serving LTS release is 150.0.7871.290
  (Google VersionHistory API, channel=lts, verified 2026-12-16).
- BUT the Vanadium patch layer only exists for the Chromium point
  releases Vanadium actually shipped. The last Vanadium release on
  the LTS branch is **150.0.7871.124.0** (2026-07-14, GrapheneOS
  release notes: "Vanadium version 150.0.7871.124.0 released"),
  i.e. Chromium **150.0.7871.124**.
- So `trigger-build.txt` pins `vanadium_version=150.0.7871.124.0`,
  and `build.sh` derives Chromium 150.0.7871.124 from it. That is
  inside the pinned LTS branch -- it is not tracking Stable.
- The gap between .124 (patch base) and .290 (current LTS point) is
  a patch-rebase task, stated plainly: nobody has rebased the
  Vanadium/Lineage/Cromite/Acreetium layers onto 150.0.7871.290.
  Until that is done, Acreetium builds the LTS branch at .124.

## What this repo cannot honestly do today

`build.sh` is an Android build script: `target_os="android"` is
hardcoded in its GN args, its targets are Android APKs, and its
patch layers are Android patch sets. There is no Linux/Windows/macOS
output hiding in it. The desktop outputs of the unified build are
produced from the shared tree in the Fluorite pipeline
(`build-unified.yaml` + the OBS recipe for Linux). A desktop
Acreetium would need a desktop patch layer that does not exist yet;
it is not faked here.

## Build modes (GitHub Actions, `.github/workflows/build.yml`)

- `mode=verify-pin` -- the Vanadium tag exists upstream, the pin
  sits on the LTS branch (7871), and every patch layer is present.
  This is the strongest check that fits a GitHub-hosted runner
  (standard runners have a 14 GB SSD; even a Chromium sync does
  not fit -- the workflow says so in its own comments, and does
  not pretend a gn-gen happened when it did not).
- `mode=full` -- the complete build. Needs a runner with a real
  disk (larger runner or self-hosted); on a standard runner it
  will run out of disk, and the workflow does not pretend otherwise.

Release naming (2026-12-11 rule):
`acreetium-<version>-<commit>.apk`.
