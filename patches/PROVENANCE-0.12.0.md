# RPCS3 GTK Edition — 0.12.0 provenance (0.11.0 re-pinned to the rewritten upstream)

`etk-rpcs3-gtk-edition-0.12.0-dev.patch` = a cumulative diff on **upstream `RPCS3/rpcs3` @
`fecb84e14`** ("Fix sceNpLookupNpIdAsync not setting result", 2026-10-29). Apply exactly one.
Self-identifies as `GTK Edition v0.12.0 (rpcs3-fecb84e14)`.

| | base | lineage |
|---|---|---|
| 0.6–0.8.x | `a1deb2921` (v0.0.41-19638) | upstream RPCS3 |
| 0.9.0–0.10.2 | `a74a0f3e0` → `8290349e5` (ARMSX3 1.0.4) | ARMSX3 fork |
| 0.11.0 | `b19cedaaf` | upstream RPCS3 |
| **0.12.0** | **`fecb84e14`** (tree `ab71fe46688e…` = `b19cedaaf`'s) | **upstream RPCS3** |

## Why a re-pin

Upstream rewrote master's history after `62d32ab45` (2026-06-04, "Update SDL to 3.4.10").
`b19cedaaf` is now off every upstream ref, so a fresh node cannot provision the 0.11.0 base.
`fecb84e14` is the same-subject commit on today's master and carries the byte-identical tree
`ab71fe46688eaa8e4ea1ee534c461511fd811eba`. "Why this base" is unchanged from
PROVENANCE-0.11.0.md: the last commit before kd-11's RSX re-architecture.

The 0.12.0 kit's second core is 0.10.1 (v0.11.0's published default, on ARMSX3), not 0.11.0 (minted
2026-11-03, forge run `20261103-210330`, never published). Reason: Skate 3 (BLUS30464) on car12 ended
in a panic exit in 7 of 7 sessions on 0.11.0/0.12.0, and in 0 of 6 on 0.10.1/0.10.2. Cause open.

## Delta from 0.11.0

Parent: `etk-rpcs3-gtk-edition-0.11.0-dev.patch`. Two changes:

1. `rpcs3/rpcs3_version.cpp`: the self-identify literal `v0.11.0 (rpcs3-b19cedaaf)` →
   `v0.12.0 (rpcs3-fecb84e14)`, plus two comment lines that say why (hunk `+50,19` → `+50,21`).
   No other version literal exists in the patch. (That file's `index` line was stale in the
   first 0.12.0 patch; regenerated with `git diff`, the hunks are unchanged.)
2. `rpcs3/Emu/RSX/VK/VKDraw.cpp`, **Split Injection** (`GTK_SPLIT_INJECTION`; its working name until
   2026-12-21 was Rolling start, `GTK_ROLLING_START`, the switch in mint `881ddb8e`): at the end of
   `VKGSRender::end()`, submit the primary command buffer every N draws (`flush_command_queue()`,
   the call `scaled_image_from_memory` already makes mid-frame), skipped while flushing or
   uninterruptible. **On by default:** unset = every 100 draws (the measured setting),
   `GTK_SPLIT_INJECTION=0` = stock behaviour, `=N` = every N draws. Read once at the first draw and
   logged (`GTK_SPLIT_INJECTION: submit every N draws`). Why: the VK backend
   submits only at sync points, so GT5P reaches the GPU in about 5 batches a frame; the GPU
   idles while RSX records, and the game thread then spins in `imp_flush` until the GPU catches
   up. Evidence (car12, hunt core m04 = the same hunk behind a runtime switch): GT5P BCUS98158
   whole saved replays ABBA, Daytona 20.4 → 22.9 fps, High Speed Ring 17.6 → 20.0 (+12–14%),
   game-thread stall 0.21–0.30 → 0.09–0.16 s/s; live, driven by the operator: GT5P Fuji
   25.5 → 28.8 fps, GT HD Concept 46.5 → 49.8, GT6 11.9 → 12.7 (etk dossier
   `SessionHandoff_20261203_ElasticityAndJitMapHunt.md` §9, §11, §14, §15).
   **Default-on is the operator's call (2026-12-04), overruling the freeze gate's pre-set rule
   (§13: one on-arm emulation stop → off by default).** The record behind it: emulation stops
   on this car came with it off as well (3 off-arm, 2 on-arm; one on-arm stop, GT5, had no GPU
   fault at all), the share of play frozen was lower with it on (replays 0.9% vs 2.1%, Fuji 1.3%
   vs 2.8%), and it was never slower on any title measured. Open risk: on replays, recovered GPU
   hangs ran 58/h on vs 30/h off (live: Fuji 24/h on vs 51/h off). Not run on any non-GT title.

Component verdicts otherwise: PROVENANCE-0.11.0.md, unchanged.

Proof: `git apply --check` passes on a clean `fecb84e14` worktree. Without `VKDraw.cpp`, the
0.12.0 tree on `fecb84e14` and the 0.11.0 tree on `b19cedaaf` differ in `rpcs3_version.cpp`
only, and only in those lines.

## Gates

- `scripts/verify-markers.sh` on this patch: PASS (lineage `rpcs3`, base `rpcs3-fecb84e14`). The
  script now fails any patch whose literal names a retired base (`rpcs3-b19cedaaf`), which
  includes the 0.11.0 patch.
- Not compiled on the host; the first compile is the forge lane.
- Car12 (plan P5 step 4), against BOTH 0.11.0 and CERT 0.10.1 on the same kernel/Turnip/config:
  GT5P block-survive and `perfect_pct`, GT6 (the dropped GT6 fixes), HD Concept audio crunch
  (`GTK_AUDIO_CONCEAL`), RR7 boot rate, Pitlink (all eleven tools), PPU/SPU cache rebuild time.
  With 0.11.0 the expected delta is nil (same tree); a difference there is a build or node
  difference, not code.

## Mint notes (operator)

- The node tree's remote is `armsx3`; the lane does no fetch, so `fecb84e14` must be fetched into
  `~/rpcs3` from upstream first (`provision_node.sh` adds an `rpcs3` remote for this).
- Submodules: the same 11 pointers as 0.11.0 (same tree). `.ci/build-linux-aarch64.sh` runs
  `git submodule update --init` itself (all but llvm, SDL, curl, zlib, which the build takes from
  the image). Plan fact 8: the 12-01 fetch could not reach `3rdparty/llvm/llvm` at `4421bdee3`;
  check that on the node before minting.
- The lane bundles `verify-markers.sh` from the fork checkout's CURRENT branch: mint from a branch
  carrying the retired-base check.
- Environment: `FORGE_RPCS3_BASE=fecb84e14`,
  `FORGE_RPCS3_PATCH=etk-rpcs3-gtk-edition-0.12.0-dev.patch`,
  `FORGE_RPCS3_ARTIFACT=rpcs3-etk_gtk-edition-0.12.0_rpcs3-fecb84e14_linux_aarch64.AppImage`.
