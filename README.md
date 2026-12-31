# p3c-extended (Arch PKGBUILD) — room map branch

> **This branch (`FL`) adds the room map / relocalization work.** It builds
> [Lian-Hu-Agent/p3cExtended-FL](https://github.com/Lian-Hu-Agent/p3cExtended-FL) at
> `0e9b8a1` (branch `main`, linear history on upstream v0.3.2 with upstream Monado ring, room-setup Capture and Envision code retained), which includes `p3c-roommap`, the Monado
> `PIMAX_ANCHOR` / `PIMAX_ROOMMAP_FRAMES` hooks and the Envision start hook.
> Build it with `makepkg -si`; the resulting package installs
> `/usr/bin/p3c-roommap` next to the usual stack.
> Usage guide (Chinese): [docs/ROOM-MAP.zh-CN.md](https://github.com/Lian-Hu-Agent/p3cExtended-FL/blob/main/docs/ROOM-MAP.zh-CN.md).

[Arch Linux](https://archlinux.org) packaging for
[p3cExtended](https://github.com/DByte308/p3cExtended): the Pimax Crystal
(P3C) stack for Linux — patched Monado runtime with the `pimax_p3c` Rust
driver, Basalt SLAM, the OpenXR test/calibration tools and Envision with the
Pimax pages.

The PKGBUILD records exact component revisions and applies the `patches/local/`
series from the pinned p3cExtended revision, so the result matches what
`scripts/install.sh --system` produces, but managed by pacman. Package release
117 includes the complete Monado 0001–0011 and Envision 0001–0007 series:
confirmed-pose fusion handoff, HMD host-stall recovery, calibrated controller
IMU, fast-motion/multi-view recovery, profile-aware lab defaults, and effective
environment-priority fixes. Release 118 pins the controller optimization
exhaustion audit and adds Monado 0012, holding the last valid controller pose
for at most 250 ms across an empty fusion-reset output interval while clearing
tracked/velocity flags. Release 119 adds Monado 0013, raising the independent
rescue post-association minimum from four to five matched blobs after full-chain
replay reduced long-session right-hand gap time and IMU-inconsistent candidates.
Release 120 adds Monado 0014: six final rescue blobs, 75% Pimax gyro noise
densities, and speed-selected coast damping with static/dynamic occlusion replay.
Release 121 adds Monado 0015–0017 for multiview coverage, 40°/40 cm prior-gate
thresholds and gap-lock ambiguity 5. It also records the six-axis 729-cell coast
search and 189 seven-scene candidate replays, which found no dynamically safe
improvement and retained the 0014 coast defaults. Release 122 adds Monado 0018:
transient HID read errors now retry instead of ending the status threads, and
controller input continues to publish when IMU clock conversion is unavailable.
Release 123 adds Envision 0008: a one-click Lab header reset restores all 21
experimental options to their individual defaults and saves the resulting global
environment values. Release 124 adds Monado 0019 and Envision 0009: raw-peak
fallback at threshold 75 and exact P3P result caching are enabled by default,
with explicit `0` fallbacks and matching Lab/reset defaults. Unset and
explicit-on P3P replay produce byte-identical accepted output. Release 125 adds
Envision 0010 with background Set center and manual Relocalize buttons, and
retries transient head-ring writer states in p3c-roommap. Release 126 allows
duplicate client timestamps during the setup standing window while continuing
to reject backwards time. Release 127 adds Envision 0011: optional width/depth
controls provide an explicit safe-area fallback when automatic inference fails.
Release 128 requires local support from 12 keyframes in each 7.5 cm voxel before
stereo endpoints count as persistent obstacles, filtering scattered triangulation
noise while preserving isolated-obstacle checks. Release 129 separates
initial-centre support (12 keyframes) from four-side boundary coverage (six per
side), so valid walls are not rejected by the stricter centre filter. Release 130
applies Basalt 0001, isolating optical-flow IMU calibration and interpolation from
VIO's shared samples to prevent time-order aborts and duplicate bias correction.
Release 131 pins the 2026-12-15 audit fixes (including Monado 0020 rescue
thread-safety and reset handoff) and adds Monado 0021: SLAM dead-reckoning
prediction applies the driver IMU calibration while the SLAM backend keeps raw
samples, and the Pimax Basalt JSON bias sign is corrected to prevent 25 Hz
head-pose sawtooth jitter. The shared Pimax Rust suite passes 47/47 and CTest
`constellation|clock|inertial` passes 8/8 on the shared tree.
Release 132 syncs upstream p3cExtended's eye-tracking work (two-wave
wandering-dot calibration, `PIMAX_EYE_SOURCE`, and XR5 status notes), adds the
installer's `--no-basalt` path, and moves the Monado pin to `dc10f8f5b` with
the local Monado 0001-0021 series migrated. The migrated target build passes, CTest
`constellation|clock|inertial` passes 8/8, and the full-chain Pimax Rust suite
passes 59/59.
Release 133 pins the new `p3c-capture-ab` isolated Monado config fix and Monado
0022: SensorFusion keeps an orientation-only IMU attitude across fusion resets
and, after a prior-less gap of at least `CONSTELLATION_PRIOR_LOST_TIMEOUT_MS`,
uses it to reject wrong re-acquisition candidates and allow gyro-corroborated
confirmed jumps beyond the 90 degree no-prior ceiling. Chain recovery tests pass
8 cases / 81 assertions, shared CTest `constellation|clock|inertial` passes 8/8,
and production-chain replay A/B is byte-identical except for small removed
suspect-tick episodes on `session-20261208-132734` and the 2026-12-15 capture.
Release 134 pins Monado 0023: timeout-inflated priors (rotation sigma above
`CONSTELLATION_JUMP_IMU_MAX_SIGMA_DEG`) keep the orientation fallback armed as
a 90 degree flip guard instead of disabling the gyro veto, blocking the
108-173 degree confirmed flips seen in the 2026-12-15 13:53 log. Chain recovery
tests pass 9 cases / 87 assertions, shared CTest `constellation|clock|inertial`
passes 8/8, and all 14 deterministic replay outputs stay byte-identical to 0022.
Release 135 pins Monado 0024: untrusted-but-confident fused priors (for example
after a prior-lost fusion reset or rejection-streak stand-down) now also keep
the orientation fallback armed as the 90 degree flip guard instead of skipping
both gyro vetoes and the no-prior ceiling. This blocks the 178 degree confirmed
flip in the 2026-12-15 15:38 log that preceded a 45.6 s left-controller lockout.
Chain recovery tests pass 9 cases / 93 assertions. Existing recordings already
exercise this path: 12 of 14 deterministic replay outputs change by rejecting
fallback-disagreeing accepted flips, with per-scene coverage/gap tradeoffs
documented in the tracking results; real-headset A/B remains pending.
Release 136 pins Monado 0025: untrusted fused priors now also require confirmed
jumps to agree with the orientation fallback, and the prior-independent rescue
path uses the fallback when the fused prior is missing or the rescue is stuck.
Fast, rescue and escape anti-steal checks may allow a nearby recovery when the
fallback corroborates its orientation, addressing the 2026-12-15 16:46 log's
~89 s device 0 and ~85 s device 1 losses. Chain recovery tests pass 11 cases /
102 assertions; 3 of 14 deterministic replay outputs stay byte-identical to
0024 and 11 change with documented coverage/gap tradeoffs; real-headset A/B
remains pending.
Release 137 pins Monado 0026: the orientation fallback is dropped after an IMU
silence or query age above `CONSTELLATION_ORIENTATION_FALLBACK_GAP_MS` (default
250 ms) instead of stretching a gyro sample over the gap, and confirmed jumps
inside the 6 cm other-controller exclusion radius use the same fallback/trusted-
prior exemption as fast/rescue re-acquisitions. Chain recovery tests pass 13
cases / 111 assertions; 13 of 14 deterministic replay outputs stay byte-identical
to 0025, with only `live-ab-20261209-101406-off` showing a small device 0 gap
tradeoff. Real-headset A/B remains pending.
Release 138 pins Monado 0027: the orientation fallback is discarded once its last
accepted optical anchor is older than `CONSTELLATION_ORIENTATION_FALLBACK_MAX_AGE_MS`
(default 15000 ms), even while IMU samples keep arriving. This targets the
2026-12-16 12:56 session log's 112 s device 0 loss with a stale optical anchor.
Chain recovery tests pass 14 cases / 114 assertions; all 14 deterministic replay
outputs stay byte-identical to 0026 at the adopted 15 s default. Real-headset A/B
remains pending.
Release 140 syncs upstream p3cExtended v0.3.2: XR5 120 Hz 2D pupil tracking and 12-term quadratic eye calibration, controller Pi/Menu button remapping with mute_mic and single-eye PNG screenshots, quad-view gating, optical-engine query retry, and new Monado/Envision pins. Local Monado 0001–0026 now applies to Monado `9696615` and local Envision 0001–0011 applies to Envision `2f01504`; conflicts kept the local head-ring/frame-tap and room-map controls while integrating upstream button/optical-flow UI. Envision `cargo test --offline` passes 42/42 and the Monado driver `cargo check` passes; no full package build was performed.
Release 141 fixes the Envision conflict resolution: upstream's `Floor & room center` setup row, saved summary/status and handlers are retained; its Capture action uses the local configured room-map command path and explicit width/depth settings, while the local manual relocalization row remains without a duplicate Set center button. Envision `cargo test --offline` passes 42/42.
Release 143 keeps upstream's new Monado head-ring and frame-tap parity implementation and adapts the local IR frame tap reader to the even slot-seq +2 protocol; the local Manual room controls row also retains Set center/Relocalize while upstream's Floor & room center Capture remains untouched. Driver cargo check passes and both Envision cargo test (42/42) and IR capture self-test (4/4) pass.
Release 144 repins p3cExtended to the cleaned upstream-sync merge commit `2cebd67`: the sync and follow-up patch adaptations (releases 140–143) are consolidated into one merge commit with the same final source tree and patches, and the old history is preserved in the `backup/pre-history-cleanup-20261217` branch. No patch content changed; no package rebuild was performed for this history cleanup.
Release 145 repins p3cExtended to `4d4c43b`, which rewrites `main` as three linear commits on top of upstream v0.3.2 (no merge commit): the old local history and sync are squashed into `14a229b`, and Envision 0010–0011 now adapt the upstream Floor & room center Capture (configured `PIMAX_ROOMMAP_BIN/_MAP/_CALIB` paths, local Relocalize, optional `--width`/`--depth`) instead of keeping a duplicate Set center. Old history and the pre-squash snapshot remain in `backup/pre-history-squash-20261217`. Clean Envision `0001–0011` apply, `cargo test --offline` 42/42, `msgfmt --check` and adapted-tree `git diff --check` pass; no package rebuild was performed.
Release 146 repins p3cExtended to `0fe1b15`, which records the redundant-branch cleanup in `记录.md`: 17 stale local branches (15 `feat/*` and the 2 `backup/pre-history-*` backups), 10 old `.tower` worktrees and 5 old `origin` branches were deleted, leaving only `main`. No code, patch or test changed; no package rebuild was performed.
Release 147 repins p3cExtended to `4af1424`, which adds Envision `0012` to translate the remaining untranslated Simplified Chinese UI strings (72 missing catalog entries added or refreshed, 814 translated messages; clean Envision `0001–0012` apply, `cargo test --offline` 42/42, `msgfmt --check` and `git diff --check` pass). No package rebuild was performed.
Release 148 repins p3cExtended to `262b9d0`, which adds Monado `0027` controller visible-jump guards: continuously tracked orientation-verified translations beyond 90 cm from a plausible prior require independent-exposure confirmation (re-acquisition and already-flown priors stay immediate), and the One-Euro output filter holds raw steps over 20 cm or 1 rad until the same pose persists for 20 ms. Chain recovery passes 15 cases / 120 assertions, Rust pose-filter tests pass 5/5 with test-only FFI stubs, and 9 of 14 deterministic replays remain byte-identical to `0026`. No package rebuild was performed.
Release 149 repins p3cExtended to `492bb66`, which records real-headset validation of Monado `0021`: package 148 returned 919/919 valid head poses with the corrected Basalt bias signs, and same-data replay over 251 stationary visual intervals reduced median orientation/position corrections by 75.75%/37.49%. The version attribution distinguishes the old `2026.12.17-1` jitter session from the subsequently installed fixed package. CTest `constellation|clock|inertial` passes 8/8; no package rebuild was performed.
Release 150 repins p3cExtended to `cffa478`, which adds Envision `0013` to remove the Environment page's Lab menu and reset controls while preserving driver features, saved experimental environment values, managed-key auditing and room-map GTK coverage. Clean Envision `0001–0013` apply, `cargo test --offline` 35/35 and `msgfmt --check` pass. No package rebuild was performed.
Release 151 repins p3cExtended to `2ff25f0`, adding Monado `0028` and Envision `0014`: a default-on Experimental tracking optimizations switch below Controller tracker now controls independent default-on experiments, while options already managed by Pimax Extended remain exclusively under that tracker profile and default-off experiments keep independent environment controls. Full-chain recovery passes 16 cases / 125 assertions by default and 5/5 assertions for the disabled/profile-separation path; Envision passes 35/35 and the Rust driver cargo check passes. No package rebuild was performed.
Release 152 repins p3cExtended to `0697d9a`, consolidating the Envision patch series from `0001–0014` to three net-change patches (`0001` environment/managed keys and Simplified Chinese without the retired Lab UI, `0002` configured room-map Capture/Relocalize/dimensions, `0003` experimental tracking optimizations toggle) with the final source tree unchanged. The consolidated chain applies cleanly to upstream `2f01504`, passes cargo test 30/30 after `0001`, 35/35 after `0002` and 35/35 at the final tree, and `msgfmt --check` reports 817 translated messages. Monado `0001–0028` is unchanged. No package rebuild was performed.
Release 153 repins p3cExtended to `e00401b`, adding Monado `0029`: stale translation coast damping after vision loss is reduced from `0.20` to `0.75 s`, the distance bound uses the full `speed * tau` scale (`0.5→1.0`) with a `100 cm` ceiling, and `POSITION_TRACKED` grace extends to `5.0 s` while retaining the low-speed `0.05 s@<0.1 m/s` damping. A new dead-reckon regression brings chain recovery to 17 cases / 131 assertions; 0.5 s dynamic masked replay improves `33.42→24.46 mm` RMS and reaches `100%` tracked, while static error is unchanged and natural accepted output stays byte-identical on 9/10 sessions (one timestamp shifted 239.85 ms with identical poses). Real-headset A/B remains pending. No package rebuild was performed.
Release 154 repins p3cExtended to `99925c1`, adding Monado `0030`: the `0026` optical-anchor age bound still stops the orientation-only fallback from vetoing re-acquisition after 15 s, but a new corroboration query keeps the continuous IMU attitude for positive evidence only (confirmed prior-less >90° jumps and close-hands/steal exemptions) while a disagreeing expired fallback still refuses. The new regression brings chain recovery to 18 cases / 152 assertions, and all 10 natural replays and 27 mask scenarios remain byte-identical to `0029`. Real-headset A/B remains pending. No package rebuild was performed.
Release 155 repins p3cExtended to `506bd7b`, adding Monado `0031`: the camera fast/slow workers now wait only while their single-slot sample queue is empty, so a sample queued while the worker is busy is drained instead of sleeping until the next enqueue logs and replaces it; solves older than the device's last accepted optical pose are refused before `pushPose`/`rescueAcceptBest` can overwrite tracker state. The new worker-wakeup and stale-solve regressions bring chain recovery to 20 cases / 160 assertions, CTest `constellation|clock|inertial` passes 8/8, and all 37 deterministic replay scenarios remain byte-identical to `0030`. Real-headset A/B remains pending. No package rebuild was performed.
Release 156 repins p3cExtended to `5777dcc`, fixing `p3c-capture-ab` so it keeps the real `XDG_CONFIG_HOME`: Envision's OpenXR/OpenVR runtime files and Steam/tool configs remain in the normal user config, allowing VR games launched from the desktop to connect and preserving application configuration. Only conflicting saved capture environment keys in `envision.json` are temporarily overridden and restored on exit (including failures/signals). Four fake-Envision scenarios and a copy of the real config pass; no real-headset capture rerun or package rebuild was performed.
Release 157 repins p3cExtended to `5734ecb`, adding Monado `0032`: a confirmed jump accepted after an untrusted prior, or after a prior-less gap longer than the prior-lost timeout past the last optical fix, now resets fusion before the accepted exposure seeds it, preserving the old timeout-inflated reset and short-startup behavior. Far prior-less re-acquisitions of an already-acquired controller now keep the beyond-arm's-reach head confirmation instead of using the start-up seed shortcut. Two new regressions bring chain recovery to 22 cases / 171 assertions, CTest `constellation|clock|inertial` passes 8/8, and 21 of 37 deterministic replay scenarios remain byte-identical to `0031`; the other 16 reduce device 1 accepted ≥200 ms gap time by up to 16.99 s, with a 0.36 s device 0 tradeoff on 142102. The 12:18 capture's 21.307 s right-hand gap is a visibility/occlusion limitation; real-headset A/B remains pending. No package rebuild was performed.
Release 158 repins p3cExtended to `995d449`, adding Monado `0033`: distant orientation-verified re-acquisitions now use the existing independent-exposure position guard, fresh jump holds cannot be bypassed by same-exposure rescue, confirmed catastrophic corrections retain fusion reset, and final optical commits reject stale poses under a per-device lock. The output filter also preserves stable state across invalid flags, confirms large steps after long query gaps and expires stale pending candidates. Recovery passes 25 cases / 184 assertions, CTest `constellation|clock|inertial` passes 8/8, Rust pose-filter tests pass 8/8, and 26 of 29 replay scenarios with available inputs remain byte-identical to `0032`. Three 132734 variants change, including a documented 2.159 s dynamic-mask accepted-gap tradeoff while rejecting an IMU-inconsistent anchor; eight manual inputs are absent. No package rebuild or real-headset A/B was performed.
Release 168 repins p3cExtended to `ec42679`, adding Monado `0044`–`0046`: the disabled-only fusion reanchor experiment and its rejected replay result, the uncorroborated first-seed fallback and stuck-rescue fix (`0045`), and robust delayed HMD report handling plus SLAM reset anchor preservation (`0046`). `0046` keeps delayed HMD reports mapped with the low-latency estimate instead of raising or rebasing the shared clock, and prevents a post-reset flight from becoming the next SLAM world anchor. Rust status tests pass 6/6, clock tracker tests pass 6 cases / 30,555 assertions, cargo check and the modified SLAM tracker compile pass, and clean `0001–0046` applies. No package rebuild or real-headset A/B was performed.
Release 178 repins p3cExtended to `422ca52`, consolidating the Monado local patch series from 54 files (`0001–0054`) into seven functional net-change patches (`0001` Constellation core recovery, `0002` Constellation recovery/fusion/tuning, `0003` clock tracking, `0004` SLAM calibration/prediction, `0005` SolarXR, `0006` Pimax P3C driver/output, `0007` tests and replay). The final tree is byte-identical to the former `0001–0054` chain and applies cleanly to Monado `61fda93`; no source, default, test or Envision/Basalt change. No package rebuild was performed.

Release 179 repins p3cExtended to `80434de`, adding Monado `0008` for controller re-acquisition latency: a stalled pending jump reaches the existing stuck rescue after `ESCAPE_STUCK_S`, re-acquiring comparisons use the configured 800 cm/s / 2000°/s fast-hand allowance, and a prior-less ≥6-blob, RMS ≤1.5 px, arm's-reach pose confirmed over independent exposures after `ESCAPE_STUCK_S` can bypass the stale fallback/no-prior ceiling. Fused-prior and anti-steal/cross-model/cross-camera guards are unchanged; no new environment variable. `tests_constellation_recovery` passes 42 cases / 285 assertions, CTest `constellation|clock|inertial` 8/8, and the retained `live-ab-20261222-163740-on` replay is byte-identical to the previous 145,339-accepted-row baseline (SHA `7dc5c2ae…`); a 5-blob trial changed 85 accepted rows and was rejected. No real-headset A/B has been performed.

Release 180 repins p3cExtended to `54555e9`, adding session world-drift correction: the Envision room-map hook keeps running after the startup relocalization, re-checking the saved map every 30 s by default (`PIMAX_ROOMMAP_DRIFT_INTERVAL_S`, 5–300 s; disable with `PIMAX_ROOMMAP_DRIFT_FIX=0`), skipping <3 cm/<0.5° noise and refusing >300 cm/>45° bad matches. Environment → Room & Tracking adds **Correct world drift during use**, **Drift correction interval (s)** and **Last drift correction** with Simplified Chinese translations. Accepted offsets carry `smooth 1`; Monado `0009` blends them at ≤0.15 m/s and ≤6°/s over ≥0.5 s for head, controllers and gaze while legacy/manual offsets stay immediate. Roommap tests pass 126 (1 ignored), Envision 37/37, anchor tests 5/5 in a standalone harness, package-tree CTest 8/8; package 180 was built incrementally. Real-headset long-session A/B remains pending.

Release 181 repins p3cExtended to `48eb370`, adding room-relocalization precision guards and map format v2: drift checks fit one `room_from_slam` jointly across the capture window using per-frame exposure-time SLAM poses, require 95% uncertainty within position 1 cm / yaw 0.15° and split-half agreement, and only accept maps with at least 100 multi-view-refined landmarks. Monado `0010` upgrades the frame tap to version 2 so each frame carries the raw SLAM head pose at its exposure time; offline tracking poses are interpolated at frame time. Layout and frame-ring versions both changed, so the Monado driver and roommap must be updated together and the room map must be rebuilt; old version-1 maps load for startup/manual use but never trigger automatic drift correction. Automatic drift writes remain disabled unless `PIMAX_ROOMMAP_DRIFT_PRECISION_ACK=1` is set for real-headset acceptance. Roommap library tests pass 136 (1 ignored), integration tests pass 8/8, Monado `0001–0010` applies cleanly and `cargo check` passes for the Pimax driver; no package rebuild or real-headset A/B was performed.

Release 182 repins p3cExtended to `8a560bb`, fixing map-build failures and shortening live capture. Exposure-time pose quaternions are normalized in both Monado `0010` and the roommap frame parser, and an invalid tracker pose now skips its frame instead of failing the whole map save (`keyframe pose rotation is not orthonormal`). Per-camera ORB extraction and multi-view landmark refinement run in parallel, and `live-build --seconds` is a ceiling: after at least 15 s it stops early once at least 8 keyframes, 200 multi-view candidates, six 30° heading bins and 0.4 m of keyframe span are available. The final build line reports total and refinement time. Roommap library tests pass 139 (1 ignored), integration tests pass 8/8; no package rebuild or real-headset A/B was performed.

Release 183 repins p3cExtended to `eb1a5e7`, fixing Floor & room center setup failures after an early-stopped map. `live-build` now stops early only when the accumulated map can already detect the floor and infer an obstacle-bounded play area from the latest keyframe; otherwise it keeps capturing to the `--seconds` ceiling. Envision now displays the exact `setup capture` error in the Floor & room center row instead of silently restoring the old status; if automatic play-area inference fails, measured play-area width/depth values can be entered and Capture retried without deleting the map. Roommap library tests pass 139 (1 ignored); Envision local `0001`–`0004` apply cleanly on the pinned base. Existing package 182 maps can use explicit width/depth immediately; rebuilding the map with this package avoids needing automatic-area fallback. No package rebuild or real-headset A/B was performed.

Release 184 repins p3cExtended to `8f6d0e3`, removing the temporary `PIMAX_ROOMMAP_DRIFT_PRECISION_ACK` acceptance lock. Periodic world-drift correction is now controlled only by Envision's **Correct world drift during use** switch; passing the joint 95% precision gate, split-half agreement, 3 cm/0.5° deadband, 300 cm/45° maximum range and v2 multi-view map eligibility is still required before an offset is written. No hidden environment variable remains. Roommap library tests pass 139 (1 ignored); no package rebuild or real-headset A/B was performed.

Release 185 repins p3cExtended to `ae3d6ce`, adding Monado `0011`: the controller orientation fallback now records cumulative calibrated gyro rotation since the last accepted optical anchor, and a high-quality fast-swing reacquisition (≥6 blobs, RMS ≤1.5 px, within arm's reach and within 90° of the stale prior) can enter independent-exposure confirmation instead of waiting for the 2 s stuck timer. The confirming pair must match in position and in optical-vs-IMU relative rotation within 30°; only then does it skip the stale absolute residual and reset fusion before seeding. Single exposures, >90° residuals, relative-rotation mismatch, quality/ownership/head-limit failures and the legacy 2 s rescue remain unchanged. Recovery passes 46 cases / 346 assertions, CTest `constellation|clock|inertial` 8/8 and the `0011` patch applies on the `0001`–`0010` chain; no replay input was retained and no package rebuild or real-headset A/B was performed.

Release 186 repins p3cExtended to `0e9b8a1`, syncing upstream Monado `47273a9` and Envision `6f261073` (Dream Air SE ≥90 Hz auto-upscaling, custom-code audit fixes, `70-*` udev rules with legacy `99-*` cleanup, install dependency checks and run-time prefix fallback). Local Monado `0006`/`0009` and Envision `0001`/`0002` were adapted to the upstream audit changes; the full chains apply 11/11 and 4/4 on clean exports, incremental Monado build and CTest 10/10 pass, Rust driver tests 78/78 pass and Envision tests pass 37/37. No package rebuild, installation or real-headset A/B was performed.
The pinned p3cExtended revision supplies all patches and the tracking-result documentation.

All source revisions are pinned by full commit and fetched from public remotes.
`makepkg` only fetches advertised refs, so every pin must remain reachable from
its remote. Envision uses upstream base `2f01504` from DByte308; `prepare()`
applies the complete downstream series from the pinned p3cExtended checkout.
No additional Envision fork, machine-specific source path or pre-existing
mirror is needed.

## Build and install

```bash
git clone -b FL https://github.com/Menaed/p3c-extended-arch-FL.git
cd p3c-extended-arch-FL
makepkg -si
```

Or drop `PKGBUILD` and `p3c-extended.install` into any directory and run
`makepkg -si` there.

`makepkg` needs network access during `build()`: the Rust driver's
`pimax-protocol` dependency is a `git` crate pinned in its `Cargo.toml`.

## After installing

As your desktop user, once:

```bash
p3c-extended-setup
```

This copies the headset display/controller JSONs into
`~/.config/monado/pimax_p3c/` (Monado only reads the per-user config dir) and
symlinks the `xr*` tools into `~/.local/bin`, which is where Envision's Pimax
pages look for them.

Then log out and back in so `/usr/lib/environment.d/90-vr-pimax.conf` is
loaded, and start **Envision (Pimax)** from the menu using its **System**
profile (it runs `/usr/bin/monado-service`).

Other OpenXR apps need the runtime manifest; Envision writes and deletes
`~/.config/openxr/1/active_runtime.json` on start/stop. To set it for other
apps:

```bash
p3c-extended-setup --runtime
```

## What goes where

| Path | Contents |
|---|---|
| `/usr/bin/monado-service`, `/usr/lib/libopenxr_monado.so`, `/usr/lib/libmonado.so` | Monado runtime (system install, so Envision's System profile works) |
| `/usr/lib/libbasalt.so` | Basalt VIO (`VIT_SYSTEM_LIBRARY_PATH`) |
| `/usr/bin/xr*`, `pimax-gaze`, `pimax-et-calibrate` | OpenXR tools, live gaze, eye-tracking calibration |
| `/usr/bin/p3c-capture-ab`, `/usr/bin/p3c-tracking-metrics` | Controller on/off capture and final-pose log analysis |
| `/usr/share/steamvr-monado` | SteamVR driver |
| `/opt/envision-pimax`, `/usr/bin/envision-pimax` | Envision with the Pimax pages |
| `/usr/share/p3c-extended` | headset configs copied by `p3c-extended-setup` |
| `/usr/lib/udev/rules.d/70-pimax-evo.rules` | USB/HID permissions (applied by pacman's udev hook) |
| `/usr/share/wireplumber/wireplumber.conf.d/51-pimax-crystal-audio.conf` | Pimax audio profile |
| `/usr/lib/environment.d/90-vr-pimax.conf` | Monado/Basalt/OpenXR environment |

The shared-P3P cache and slow-path profiler are opt-in through
`CONSTELLATION_P3P_CACHE=1` and `CONSTELLATION_SLOW_PROFILE=1`. The offline
replay executable is built for verification but is not installed.

## Notes

- **NVIDIA stereo**: 2Heads1OR needs the `nvkms` patch from
  `p3cExtended/patches/nvidia` applied to the open kernel modules and the
  module rebuilt. Without it the left eye is shown in both eyes.
  AMD works with `PIMAX_GPU=amd` (the driver patch is in this package).
- **Refresh rate**: `PIMAX_REFRESH_HZ` selects 72/90/120 Hz when the headset
  EDID lists it; Crystal Super defaults to 90 Hz, Crystal Light to the driver
  default. If the panel stays black while tracking works, check the direct-mode
  mode list in the log first (`XRT_LOG=debug monado-service`).
- **Uninstall**: `sudo pacman -R p3c-extended`. The per-user files created by
  `p3c-extended-setup` (`~/.config/monado/pimax_p3c`, links in
  `~/.local/bin`) are intentionally left behind; delete them by hand.
- Regenerate `.SRCINFO` after editing the PKGBUILD:
  `makepkg --printsrcinfo > .SRCINFO`.
