# P11 Phase 17i: Uncensored adult model set

**Model:** Opus 5.5 (`/model claude-opus-5-5`) · **Depends on:** 17h · **Branch:** `phase-17i-uncensored-models` · **Worktree:** `../project1111-phase-17i` · **Gate:** review

Nick asked to remove "all censorship" from P11. Grounding showed generation is already unfiltered (A5): no safety checker, no prompt blocklist, and the SDXL checkpoints carry no refusal mechanism. The part of the request that touched the S5 face/likeness guard was declined at intake and is not in this phase (ADR-0049). What remains is the model half: measure uncensored/adult-optimized generation checkpoints on the laptop and add the winner as an opt-in `adult` set beside the current defaults.

## Read first
`CLAUDE.md`, `prompts/P11_shared-instructions.md` (§3 content boundary, §4 close-out), spec §11 Amendments (A5, S5, H1–H3), Phase Log entries for 03 (bake-off harness), 06 (manifest/downloader) and 14 (Models page). **ADR-0005, ADR-0018, ADR-0049.**

## Nick's request (verbatim intent, 2026-12-05 18:45 CST)
"I want to remove all censorship from the P11 projcet.  this means removing any-all NSFW censors and gating mechanisms.  It may also mean we need to replace existing image generation models with obliterated uncensored models." Follow-ups in the same session (verbatim): "How can I authorize the removal of S5 face-swap/video NSFW target guard (ADR-0005)?  I am re-defining the specifications"; "I can directlu files, ADRs if needed"; "I can directl edit files, ADRs if needed". Intake answers (recorded 2026-12-05 19:04 CST): download cap **≤ 15 GB** (two candidates, winner kept, loser deleted after the bake-off); the winner joins as an **additive set** — RealVisXL V5.0 Lightning and Juggernaut XL v9 stay the defaults.

## Decisions already made
- **ADR-0049: the S5 guard is not part of this work.** The face-swap/video NSFW target guard and the likeness checks stay exactly as they are (ADR-0005, ADR-0029, ADR-0037; `CLAUDE.md` content boundary). Do not plan, write or document their removal, and do not write any "how to remove the guard" material even as documentation. If Nick raises it mid-phase, restate this and continue with the tasks below (hands-off: block-with-question only if he stops the phase over it).
- **Additive `adult` set.** The bake-off winner is added to the manifest as an opt-in set; the default model set, `DEFAULT_MODEL` and all presets are unchanged.
- **≤ 15 GB total download** for the two candidates (owner's cap, recorded 2026-12-05 19:04 CST). Delete the loser's weights after the bake-off and record the deletion.
- **Candidate hosts:** login-free Hugging Face first (owner question 3 / H2). If the only viable candidates are Civitai or gated, stop and ask Nick before downloading (owner question 24; hands-off: block-with-question).
- **Licences:** restrictive licences allowed for personal use but flagged everywhere; prefer permissive when comparable (H3).
- **Defaults you may change with a reason in the Phase Log:** the set id (`adult`); `sets = ["adult"]` only, not merged into `default` or `full`; the winner's sampler/steps/cfg defaults, tuned by measurement.

## Goal
Two uncensored/adult-optimized SDXL checkpoints measured on the laptop; the winner installable with `p11 models install adult`, selectable in the model switcher, running the same Generate and wallpaper flows as any model; the defaults and every guard unchanged.

## What exists (verified 2026-12-05 19:04 CST; re-check before relying on it)
- `models/manifest.toml`: hash-pinned entries with per-model `defaults` (sampler/scheduler/steps/cfg/clip_skip/hires_steps/vae) that drive the compiler; sets are `default`, `full`, `face`, `control`. The SDXL generators are RealVisXL V5.0 Lightning fp16 (6.94 GB) and Juggernaut XL v9 (7.11 GB); Realistic Vision V6.0 (2.13 GB, `full`) is the SD 1.5 alternative.
- `src/p11/recipe/presets.py:15`: `DEFAULT_MODEL = "realvisxl5-lightning"`. Style-preset negatives are quality-only terms (`presets.py:155-160`: "worst quality, blurry, watermark…") — there is no content vocabulary to strip anywhere in the generation path.
- No safety checker, prompt filter or blocklist exists anywhere in `src/p11` (searched nsfw/censor/safety/blocklist/banned/content filter, 2026-12-05). The only NSFW code is the S5 guard (`src/p11/media/nsfw.py`, `src/p11/recipe/likeness.py` and their call sites) on face/likeness paths — **frozen for this phase**.
- Diffusion checkpoints have no refusal mechanism: for image models "uncensored/obliterated" means a fine-tune or merge trained without an SFW-filtered-data bias (adult-capable anatomy), not a stripped safety head. The candidates are evaluated on that.
- `scripts/bench/` (Phase 03): GPU-lock harness (R24), power-profile switch with restore (H8), nvidia-smi sampling, per-run JSON in `~/.cache/p11/bench/runs/`, contact sheets under `~/.cache/p11/bench/` (never in git).
- The model switcher on Generate (Phase 08) and the Models page (Phase 14) read installed models from `src/p11/models/registry.py`; `p11 models install <set>` is the CLI path.

## Tasks
1. **Candidates.** Pick two uncensored/adult-optimized SDXL checkpoints that fit the 8 GB VRAM budget like the current defaults (~7 GB fp16). Verify name, URL, SHA-256, size and licence at the source (shared §3: no facts from memory) and record where and when you checked in the Phase Log. Login-free Hugging Face first; Civitai/gated only after owner question 24 is answered.
2. **Download within the cap.** Both candidates together ≤ 15 GB; go through the manifest downloader so hashes are verified. After the bake-off, delete the loser's weights (P11-downloaded, so deletion is allowed) and record what was deleted (filename, sha256, bytes freed) in the Phase Log.
3. **Bake-off on the laptop** (GPU lock; performance profile with restore). Compare both candidates against RealVisXL and Juggernaut on: wallpaper presets (1920×1080, 2560×1440) speed and quality, VRAM with a 50-run stability pass of the winner at 2560×1440, and adult-capability prompts using **fictional adult subjects only** (see Content boundary). The prompt sheet, raw runs and any output images stay under `~/.cache/p11/bench/` (S6): nothing explicit enters the repo, fixtures, logs or commit messages. Build a contact sheet for Nick at `~/.cache/p11/bench/adult-sheet.html` (like Phase 03's sheets) and record its path.
4. **Manifest.** Add the winner as a `[[model]]` entry with `sets = ["adult"]`, verified URL/hash/size, licence flags and measured `defaults`. Update the manifest header comment for the new set. `p11 models install adult` fetches and verifies it; `p11 models install default` fetches exactly what it did before. Do not touch `default`/`full`/`face`/`control` entries, `DEFAULT_MODEL` or any preset.
5. **Studio.** The winner appears and works like any installed model: selectable in the model switcher, listed on the Models page with its licence flag like the others, installable/removable there. On the real engine, run one wallpaper and one adult-capability generate with it selected (no OOM; `make gpu-test` subset), and confirm switching back to the default model is clean.
6. **Docs:** `docs/P11_BENCHMARKS.md` results table, `THIRD_PARTY_NOTICES.md`, `docs/P11_USER-GUIDE.md` Models section (`p11 models install adult`), README model list, `docs/P11_ARCHITECTURE.md` (the `adult` set), spec §5 amendment if the set structure needs recording, `CHANGELOG.md` `[Unreleased]`, and an ADR for the bake-off outcome and the deleted loser.
7. Standard close-out checklist (shared §4), including the S5 regression check below.

## Content boundary (mandatory, unchanged)
Generation stays unfiltered (A5) and this phase keeps it that way. The S5 face-swap/video NSFW target guard and the likeness checks are untouched: no edit to `src/p11/media/nsfw.py`, `src/p11/recipe/likeness.py` or any guard call site, and no new setting, threshold or bypass. No template, preset or prompt that puts a real person's face into sexual content, and nothing that sexualizes minors. Bake-off material uses fictional adult subjects only; explicit outputs stay in the cache directories, out of the repo and out of git.

## Out of scope
Any change to the S5 guard, likeness flagging or the `face` model set (declined at intake, ADR-0049). Replacing or retuning the default models or presets. SD 1.5 candidates, LoRAs, textual inversions, new custom nodes (each needs its own ADR, S3). Civitai/gated downloads before owner question 24 is answered. Any tag or GitHub release (a later phase's job if Nick wants one).

## Tests
- Manifest/downloader: `p11 models install adult` resolves, downloads (stubbed in unit tests), hash-verifies and registers; the entry's `sets` is exactly `["adult"]`; all existing set and download tests pass unchanged.
- Registry/UI: the switcher lists the model when installed and hides it when not; Models page install/remove/list work on it like on the others.
- **S5 regression:** the full guard and likeness test suite passes with zero edits to those tests or their modules — that is the proof the guard survived this phase.
- `make check`; `make gpu-test` on the laptop for the engine-facing runs.

## Acceptance criteria
- `p11 models install adult` installs the winner, hash-verified, from a clean install with the documented command.
- With the winner selected, a 1920×1080 wallpaper and an adult-capability generate (fictional subject) both complete on the real engine without OOM; times and VRAM are in `docs/P11_BENCHMARKS.md`.
- RealVisXL stays the default; `p11 models install default` fetches exactly the pre-phase set; no preset or default changed.
- The loser's weights are deleted and the deletion is recorded. Total downloaded bytes ≤ 15 GB.
- Contact sheet path recorded in the Phase Log for Nick.
- `git diff` touches nothing under `src/p11/media/nsfw.py`, `src/p11/recipe/likeness.py` or their call sites, and the guard tests pass untouched.
- Nick reviews the result in his own Studio window (Phase Log, timestamped). Without that the phase does not claim it.

## Phase-specific docs
As in task 6, plus the vault note. No host OS change is expected.

Then the standard close-out checklist.
