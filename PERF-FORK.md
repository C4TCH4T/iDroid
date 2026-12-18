# perf/xiaomi17 — performance branch on top of tiann/iDroid

A thin performance branch based on upstream `main` (v0.10) for the Xiaomi 17
(SM8850 / Adreno 840). Everything here is either an open upstream PR,
cherry-picked with attribution, or a small port from a public fork. The app
still builds with `scripts/build-apk.sh` and the repo's GitHub Actions
workflow; no upstream file is rewritten beyond the merges needed to combine
the patches.

## What is on the branch

### Upstream PRs cherry-picked (open PRs against `main`)

| PR | Title |
| --- | --- |
| #2617 | gpu: tell of each swap in its frame's turn, and time only one present's image |
| #2618 | gpu: put iOS's frame threads under the host's performance hint |
| #2872 | app, kernel: fix live refresh-rate transitions and cache power state |
| #2900 | iokit: avoid temporary allocations for GPU method arguments and replies |
| #2876 | kernel/iosurface: skip orphan collection in reset_after_fork |
| #2818 | app: offer experimental SwiftUI GPU acceleration on full iPhone GPU boots |
| #1803 | gpu: bound shadow Held lists per mip level and coalesce mip barriers |
| #2496 | gpu: avoid unnecessary full-frame work in scissored glass passes (merged onto the newer split-instances / DiscardMask code) |
| #2714 | gpu: fix horizontal streaks in repeated vector fills on Adreno 840 |
| #2371 | gpu, ikernel: add Android Shared pool host over AHardwareBuffer BLOBs |
| #2198 | gpu: lower uncovered BGRA10_XR blends in the fragment shader |
| #2915 | kernel: limit early extension shedding to the excess above the trigger |

Merges needed to combine them: `kernel/gpu.{cpp,h}` and `kernel/gpu_link.h`
(#2617 ↔ #2618: both add GPU-link operations; `kShown = 16`, new
`kFrameThread = 17`), and the `gpu/patches/*/series` manifests (new patch
files appended in order; `scripts/gpu-sources.sh save` normalizes the applied
patch contents). PR #2688 was deferred: it overlaps #2900's IOKit allocation
refactor. PR #2496 (scissored glass passes) was merged onto the newer
split-instances / `DiscardMask` logic; the older #2307 empty-pass patch was
dropped in its favour. `ci/perf-debug.keystore` is a fixed fork signing key so
subsequent APK updates install over the previous build without wiping data.

### Ported from forks

- **MapleDroid-Next** (`FengQiuFQ/MapleDroid-Next`, SM8850/Adreno 840 120 Hz work):
  - `app: hand iOS each touch sample as the screen reports it` (cherry-picked)
  - `gpu-host: batch display producer completion notifications` (ported onto the current display-ring code: snapshot signal prefix, advance events under one lock, notify after unlock)
- **520Yui940/iDroid** (`feat/mt6993-mali-g1-ultra`):
  - Low-memory mode: new *Low-memory mode (next boot)* switch in Settings that disables five unused resident iOS daemons in `launchd`'s `disabled.plist` (`com.apple.geod`, `replayd`, `mobilerepaird`, `safetyalertsd`, `sleepd`, measured at ~0.6 GB RSS together). Toggling it off restores exactly the stock keys.

### CI

`APK` and `Test` workflows also trigger on pushes to `perf/xiaomi17`;
`workflow_dispatch` works too. A build on this branch uploads an
`iDroid-<sha>.apk` artifact (signed with a per-run key unless the repo has an
`ANDROID_KEYSTORE` secret). Because the signing key differs from the official
release, installing over the official app either needs a data-backup swap or a
different package id.

## Ideas still to harvest

- MapleDroid-Next: explicit 120 Hz cap, live-refresh ADPF targets, early hint
  for validated pending swaps, display refresh publication.
- SukiDroid: iOS display resolution / UI scale setting (custom, iPhone sizes).
- iHyper: ADPF/P-core thread tiering, WidgetRenderer isolation.
- upstream PR #2688 (IOSurface indexing) once #2900 lands.
