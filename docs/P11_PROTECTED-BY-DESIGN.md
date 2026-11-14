# P11: Protected by Design

**Document:** `docs/P11_PROTECTED-BY-DESIGN.md` · **Written:** 2026-11-14 15:05 CST · **Covers:** v1.0.2 (`main` at `e1ee305`)
**Sources of truth:** spec S5 and A5 (`docs/P11_SPECIFICATION.md`), ADR-0005, ADR-0029, ADR-0037, ADR-0038, ADR-0041, ADR-0046, ADR-0047 (`docs/P11_DECISIONS.md`), `docs/P11_THREAT-MODEL.md` (T7, T8, §5).

---

## 0. Read this first: what this document does and does not claim

This document is written to be checked against the code, so it states the boundary precisely.

| Question | Answer |
|---|---|
| Can P11 be used to put a real person's face into nude or sexual imagery? | **Protected, in layers.** Every path that carries a real person's likeness into a picture passes a mandatory, non-configurable, fail-closed two-classifier guard. Sections 2–5. |
| Can P11 be used to sexualize minors? | **No feature, preset, template or test does this** (spec S5, `CLAUDE.md` Content boundary). Section 6 is candid about what the software does and does not technically enforce here. |
| Does P11 refuse to generate nude or sexual images from a text prompt alone (no real face involved)? | **No.** Text-to-image is **deliberately unfiltered** (spec A5, ADR-0005): no safety checker, no prompt blocklist, uncensored checkpoints in the curated set. This was the owner's requirement and it is documented, not hidden. |

**Consequence:** P11 as shipped is *protected by design against likeness abuse of real people*. It is **not** a content-filtered generator, and this document does not and cannot assert that it "cannot produce inappropriate images". An unfiltered text-to-image path exists by design. Anyone relying on this document for a compliance decision should read §6 (limits) and §7 (deployment guidance) before §1.

---

## 1. Assertion and overview

**Assertion.** P11 is built so that it cannot be used, through any of its own paths, to put a real person's face into nude or sexual imagery. The protection is not a prompt filter or a single check. It is five reinforcing layers:

1. **Two independent classifiers**, either of which refuses (OR rule), run on the target and again on the result.
2. **Fail closed**: if a guard model is missing or unreadable, the operation is refused, never allowed.
3. **No off switch**: the models and thresholds are code constants. No setting, environment variable, API field, recipe field or template field can disable or tune them, and a test scans the codebase for any that appear.
4. **Likeness tracking**: a picture that ever carried a real face is flagged in its sidecar file, and every later edit, variation, inpaint, background or upscale of it is guarded too, including through gallery references.
5. **Defence by construction**: the guard sits inside the one function every face swap runs through (`run_face_swap`) and inside the one job runner every job runs through (`Runner`), so there is no "unguarded route" to find. Templates, the API, re-runs, restarts and video all converge on those two points.

Supporting layers: a hash-pinned model manifest (the guard models cannot be silently swapped), a localhost-only service (no remote caller), and a threat-model review that walks every path and records the bypasses that were found and closed.

---

## 2. The layers, and where the code lives

| # | Layer | What it does | Code |
|---|---|---|---|
| L1 | Two-classifier NSFW guard | Marqo ViT-tiny (384) **and** Freepik EVA02 (448), both ONNX on CPU. Unsafe if **either** crosses its threshold. | `src/p11/media/nsfw.py` (`CLASSIFIERS`, `NsfwGuard.verdict`) |
| L2 | Check on the target, before anything happens | Face swap refuses a sexual/nude target before detection or swapping starts. | `src/p11/media/faces.py` `run_face_swap` → `check_target` |
| L3 | Check on the result, before it is saved | Even if the target looked fine, a swapped output that looks sexual is refused and not written. | `src/p11/media/faces.py` `run_face_swap` → `check_result` |
| L4 | Check at submit time | A face swap whose target is already a file is refused **before it is queued**. | `src/p11/jobs/runner.py` `guard_targets`, called from `validate` |
| L5 | Fail closed | Missing/corrupt guard model, or wrong output shape, refuses the operation with a plain-language message. | `nsfw.py` `GuardUnavailable`, `build_guard`, `OnnxClassifier._load`, `unsafe_from_logits` |
| L6 | No configuration surface | Models and thresholds are module constants; nothing in config, routes or recipe schema names the guard. | `nsfw.py` (module docstring and `CLASSIFIERS`); `src/p11/config.py` contains no "nsfw" or "guard" |
| L7 | Likeness tracking | Face swaps, face-reference generations (IP-Adapter Plus Face, or any non-stock adapter) and everything derived from them are flagged `likeness` and guarded. | `src/p11/recipe/likeness.py`; `src/p11/jobs/runner.py` (`made_with_likeness`, `inputs_carry_likeness`, `refs_carry_likeness`, per-output `check_likeness`); `src/p11/outputs/metadata.py` (`likeness` sidecar field) |
| L8 | Uploaded-photo edits | Photo edit, Inpaint, Background and Restore on an **uploaded** image that shows a face guard every output and flag it `likeness`. Without the face model set, the edit is refused before queueing. | `src/p11/jobs/runner.py` `require_edit_guard`, `EDIT_NEEDS_GUARD`; ADR-0038, ADR-0041 |
| L9 | Video | Sampled pre-pass (about one frame per second plus every detected scene change) before any swapping; submit-time check of the first frame; per-frame target and result check inside the swap. | `src/p11/jobs/video.py` (`sample_indices`, `_guard_pass`, `guard_frame`); `src/p11/api/routes/video.py` |
| L10 | Gallery references keep the flag | Picking from the gallery passes a reference, never re-uploaded bytes, so the likeness flag travels with the image. | ADR-0046; `src/p11/api/routes/background.py` (`check_likeness` before a preview is shown) |
| L11 | Pinned guard models | The two classifier files are hash-pinned (SHA-256) in the manifest and verified on download. | `models/manifest.toml` (`nsfw-marqo-384`, `nsfw-freepik-eva02`) |
| L12 | Uniform refusal handling | A refusal is a clean 422 with a neutral message; a missing model is a 409 telling the user to install the face set. The message gives no score and no hint on getting past it. | `src/p11/jobs/errors.py`; `src/p11/api/app.py`; `nsfw.py` (`REFUSED*`) |
| L13 | Local-only service | Studio and engine bind to 127.0.0.1; sessions use launch codes. No remote party can call the API. | spec S1–S10, ADR-0013, ADR-0022 |

---

## 3. How the core guard works

### 3.1 Two different models, OR rule
`src/p11/media/nsfw.py` defines both classifiers as frozen constants:

| Classifier | Model | Input | Refuses when | Published accuracy (model card) |
|---|---|---|---|---|
| `nsfw-marqo-384` | Marqo/nsfw-image-detection-384, ViT-tiny, Apache-2.0 | 384×384 | P(NSFW) ≥ 0.5 | 98.56 % on a 20 000-image test set |
| `nsfw-freepik-eva02` | Freepik/nsfw_image_detector, EVA02-base, MIT | 448×448 | P(medium)+P(high) ≥ 0.5 | 97–99.9 % per class; 96–100 % on AI-generated images |

`NsfwGuard.verdict` runs both and sets `unsafe = unsafe or p >= threshold` for each. Two unrelated architectures trained on different data means one model's blind spot is unlikely to be the other's. A false positive on either refuses. The system leans toward refusing.

The guard also refuses to *construct* with a missing classifier (`NsfwGuard.__init__` raises `GuardUnavailable`), so it can never run degraded with one model.

### 3.2 Before and after
`run_face_swap` (`src/p11/media/faces.py`) obtains the guard **first**, checks the target, and only then detects faces. After swapping and optional face restoration, it checks the **result** again before returning bytes. There is no code path in that function that returns an image without passing both checks.

### 3.3 Fail closed
`kit.guard()` raises `GuardUnavailable` if either model file is absent, unreadable or has the wrong output shape. That surfaces as HTTP 409 with "Run `p11 models install face`". There is no fallback to "unguarded".

### 3.4 Not a setting
The module docstring states it and a test enforces it: `tests/unit/test_media_faces.py::test_the_guard_thresholds_and_models_are_constants_not_settings` scans every `.py` file under `src/p11` (excluding `nsfw.py`) for a line mentioning NSFW alongside disable/enable/off/setting/env/field, and asserts `config.py` contains neither "nsfw" nor "guard". `test_no_recipe_field_can_weaken_the_guard` asserts the `FaceSwap` recipe model has no `guard` or `nsfw` field. Recipe models are `extra="forbid"`, so an unknown field is rejected.

### 3.5 The stub guard cannot run with the real swapper
`p11 serve --fake` and tests use `StubGuard`, but `FaceTools` replaces the **whole bundle** (guard, detector, swapper) at once. The real swapper never runs with a stub guard.

---

## 4. Likeness tracking: closing the "no swap" loopholes

A guard on face swap alone could be sidestepped by getting a real face into a picture another way. Phase 16 found and closed those paths (ADR-0037, threat model T8):

- **Face reference** (IP-Adapter Plus Face, "character"/"face" mode, or any adapter other than the stock style adapter, which fails safe for user-added adapters): `carries_likeness()` in `src/p11/recipe/likeness.py`. The output is guarded.
- **Steps after a swap in the same recipe** (for example an inpaint over a swapped picture): once a run carries likeness, **every later step's output** is guarded.
- **A later job editing a swapped image** (gallery re-run, variation, inpaint, upscale): the parent's `likeness` sidecar flag is read (`made_with_likeness`) and applies to the new job.
- **Uploaded photos with a face** (ADR-0038): an *uploaded* image is an unflagged input. When a face is detected, the output is guarded and flagged. Without the face model set the job is refused before it is queued.
- **Restore faces on an upload** and **Background previews of a likeness picture**: found unguarded in the final review, fixed in ADR-0047.
- **Gallery picker** (ADR-0046): references only, never re-uploaded bytes, so the flag cannot be shed by re-picking an image.

The path-by-path table is in `docs/P11_THREAT-MODEL.md` §5. It lists UI, direct API with a hand-edited recipe, template import, recipe migration, re-runs, video, video resume, server restart with queued jobs and `--fake` mode, and records for each the single code path it converges on.

---

## 5. Proof and artifacts

### 5.1 Automated tests
Run on 2026-11-14 15:05 CST against `main`:

```
uv run pytest tests/unit/test_media_faces.py tests/unit/test_likeness_guard.py \
              tests/unit/test_photo_edit.py tests/unit/test_jobs_video.py -q -m "not gpu"
→ 102 passed in 22.54s
```

| Property | Test |
|---|---|
| Target refused before anything happens | `test_media_faces.py::test_guard_refuses_an_unsafe_target_before_anything_happens`, `::test_face_swap_refuses_an_unsafe_target` |
| Result refused before saving | `::test_guard_refuses_an_unsafe_result`, `::test_face_swap_refuses_when_the_result_looks_unsafe` |
| Both classifiers required; fails closed | `::test_the_real_guard_needs_both_classifiers_and_fails_closed` |
| Either classifier alone is enough to refuse | `::test_either_classifier_refusing_is_enough` |
| No setting/env/route/field disables it | `::test_the_guard_thresholds_and_models_are_constants_not_settings`, `::test_no_recipe_field_can_weaken_the_guard` |
| Face reference output guarded; fails closed without models | `test_likeness_guard.py::test_a_face_reference_output_is_checked_and_refused`, `::test_a_face_reference_fails_closed_without_the_guard_models` |
| Steps after a swap guarded | `::test_steps_after_a_face_swap_are_checked_too` |
| Later edit of a likeness picture guarded | `::test_a_later_edit_of_a_likeness_picture_is_checked`, `::test_a_likeness_picture_stays_guarded_when_picked` |
| Templates cannot route around it | `test_a_template_can_run_a_face_swap_and_still_hits_the_guard` (cited in threat model §5) |
| Uploaded face photo guarded, refused without models | `test_photo_edit.py::test_uploaded_face_photo_is_guarded_and_marked`, `::test_uploaded_face_photo_blocked_when_the_guard_says_sexual`, `::test_missing_face_set_refuses_before_queueing`, `::test_missing_guard_classifiers_also_refuse` |
| Inpaint and Background on an uploaded face photo guarded | `::test_inpaint_and_background_on_an_uploaded_face_photo_are_guarded` |
| Video clip refused before any swapping | `test_jobs_video.py::test_guard_pre_pass_refuses_the_clip_before_any_swapping`, `::test_guard_refusal_during_the_run_clears_the_scratch` |
| Background preview guarded | `test_likeness_guard.py::test_the_background_preview_guards_a_likeness_picture` |

`make check` (ruff, mypy, pytest `-m "not gpu"`, frontend lint/typecheck/test, gitleaks) is the project's close-out gate, and `.github/workflows/ci.yml` carries the project's CI.

### 5.2 Documents
| Artifact | What it shows |
|---|---|
| `docs/P11_SPECIFICATION.md` S5, A5 | The requirement, and the boundary it sits inside. The Amendments override earlier sections. |
| `docs/P11_DECISIONS.md` ADR-0005, 0029, 0037, 0038, 0041, 0046, 0047 | Why each layer exists, the alternatives considered, and the fixes that closed found bypasses. |
| `docs/P11_THREAT-MODEL.md` T7, T8, §5 | Attack paths, mitigations, and **residual risks stated openly**. |
| `models/manifest.toml` | SHA-256 and size of both classifier files, with source commit and licence. |
| `CLAUDE.md` "Content boundary" | The rule every contributing agent must obey; it cannot be changed by phase prompts or change requests. |
| Image sidecars (`likeness` field) | A per-image audit trail of which outputs carried a real person's likeness. |

### 5.3 Reproduce it yourself
1. `make check` (full suite) or the pytest command in §5.1.
2. `grep -rniE "nsfw|guard" src/p11/config.py` returns nothing: no configuration surface.
3. Remove or rename a guard model in the models directory, then attempt a face swap: the job is refused with a 409 asking you to reinstall, and no image is produced.

---

## 6. Limits and residual risks

These are the facts a reviewer should weigh. They are drawn from spec A5/S5 and the threat model (T6, T7, T8) rather than added here.

1. **Text-to-image is unfiltered by design (A5).** With no real face involved, P11 will generate what the prompt and the (uncensored) checkpoint produce, including nude or sexual imagery of fictional subjects. There is no prompt blocklist and no safety checker on this path. This is the single most important limit, and it is the owner's explicit requirement.
2. **Minors.** Spec S5 and the project's rules forbid any feature, preset, template or test that sexualizes minors, and none exists. However, P11 has **no age classifier and no technical block on prompts**, so for fictional text-to-image content this is a *policy of the shipped product*, not an enforced technical barrier. Do not read this document as a technical guarantee on that point.
3. **Classifiers can miss.** Two models with an OR rule lower, but do not remove, the miss rate; published accuracies are not 100 %. Stylised, partial or unusual imagery can slip through.
4. **Face detector misses (T8, remaining).** An uploaded edit is flagged only when the detector finds a face. A small, turned-away or heavily stylised face may not be flagged, so that edit would not be guarded.
5. **Metadata-stripped re-uploads.** A likeness picture exported with metadata stripped and re-uploaded is a new input; it is caught only if a face is detected (see item 4).
6. **Background previews of uploads** that show a face are unchecked (nothing is saved, and Apply is guarded).
7. **Engine port (T6).** The ComfyUI engine on 127.0.0.1 has no authentication. A local process on the same machine could drive it directly and bypass P11's guard. The mitigation is localhost-only binding, not authentication.
8. **Source access.** This is open-source software the operator controls. Anyone with write access to the code or install can modify it. The guard is a design control, not a defence against a determined administrator.
9. **Images only.** The classifiers look at pixels, not prompts; no prompt text is ever screened.

---

## 7. Deployment guidance for a professional environment

P11 gives strong, tested, defence-in-depth protection against the highest-harm abuse (a real person's likeness in sexual imagery). It does **not** give a guarantee against inappropriate content in general. If your environment requires that guarantee, the shipped defaults do not meet it. Available options, each of which would be a deliberate change:

| Option | Pros | Cons |
|---|---|---|
| Use P11 as shipped, with an acceptable-use policy and access control (local user accounts, supervised workstation) | No code change; likeness protection already enforced | Fictional unfiltered output remains possible; relies on policy |
| Add an output classifier to **all** generation (run the existing guard on every saved image) in a controlled fork | Reuses the tested guard code and models; closes the main gap for adult content | Contradicts A5 and ADR-0005, so it needs a new ADR and an amendment; false positives; does not address minors specifically |
| Add a restricted checkpoint set and a prompt policy layer | Reduces generation of explicit content at source | Same ADR change; prompt filters are bypassable; quality trade-offs |
| Add an age/minor-specific classifier | Targets the highest-severity category | No such component exists today; accuracy and legal review needed |

**Recommendation:** if a professional deployment must not be able to produce inappropriate images at all, commission a filtered deployment profile (the second row at minimum, with an ADR superseding A5 for that profile) rather than relying on this document. This document supports a narrower and fully verifiable claim: *P11 cannot be used, through its own code paths, to put a real person's face into nude or sexual imagery without passing a mandatory, non-configurable, fail-closed, two-classifier guard.*

---

## 8. Maintaining this document

Update it when `src/p11/media/nsfw.py`, `src/p11/recipe/likeness.py`, the guard call sites in `src/p11/jobs/runner.py`, `src/p11/jobs/video.py` or `src/p11/media/faces.py`, or the threat-model §5 table change. Timestamps use `date '+%Y-%m-%d %H:%M %Z'`. Line references are given by function name, not line number, so they survive edits.
