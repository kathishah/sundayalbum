# Plan: Bria restoration, glare removal, and upscaling (2026-12-26)

## Goal and status

Evaluate Bria on three independent photo-processing tasks before deciding whether
any capability belongs in the shared production pipeline:

1. Old-photo restoration using `POST /v2/image/edit/restore`.
2. Glare removal using instruction-based `POST /v2/image/edit`.
3. Optional 2x finishing upscale using `POST /v2/image/upscale/exact`.

The owner approved this experimental scope and reported adding a Bria key to the
project-root, gitignored `secrets.json`. Its field name and API access have not yet
been verified. No Bria request has been made, no images have been uploaded, and
no quality, latency, or cost results exist yet.

Work is on `feature/bria-integration`, created from `dev` at `4c90ff1`. Initial
repository cleanup pruned eight stale worktree records, removed the clean security
worktree and 30 ancestry-merged local branches, and updated local `main` to
`origin/main`. Remote branches were untouched. Three historical patch-equivalent
or squash-merged branches were retained. The rollout-notes commit on `dev` was
preserved.

## Scope boundaries

Start with a local, opt-in evaluation workflow using frozen individual photo
crops. Do not change production defaults, add AWS resources, deploy anything, or
wire new controls into the web/macOS apps during this experiment.

Keep HEIC/DNG decoding, page detection, photo splitting, orientation, and geometric
transforms unchanged. Do not evaluate Bria segmentation, background replacement,
colorization, relighting, or creative Enhance in this first pass. Upscale Exact is
the selected upscale candidate; Enhance is a different, more creative endpoint.

Evaluate each operation independently before trying combinations. Avoid attributing
an improvement to Bria when the input crop, orientation, color chain, or upstream
glare output also changed.

## Pipeline changes and selected Bria candidates

The comparison is anchored to the existing numbered pipeline, not a separate
end-to-end Bria rewrite. Steps 1–6 and step 8 remain unchanged. For each comparison,
show the shared step input, the standard output, and the Bria output side by side.
Keep the two output branches separate; do not feed one candidate into the other.

| Existing step | Standard baseline | Selected Bria candidate | Planned change |
|---|---|---|---|
| **7 — `glare_remove`** | OpenAI `gpt-image-2.5-sunburst`, with the current resolved production parameters and prompt | **Fibo 2 Image Edit**, `POST /v2/image/edit`, one image plus a glare-removal instruction | Add a Bria comparison arm at the step-7 boundary. Both arms receive the exact same upright step-6 output and scene description. The standard path remains the default. |
| **9 — `color_restore`** | Existing local white balance → deyellowing → adaptive fade restoration → luminance sharpening | **Bria Restore Old Images**, `POST /v2/image/edit/restore` | Add a Bria comparison arm that replaces the whole step-9 chain for evaluation. Both arms receive the exact same post-geometry step-8 input. Do not apply the standard color chain before or after Bria in the initial comparison. |
| **New 10 — `upscale`** | No upscale: retain the selected step-9 output unchanged | **FIBO 2 Upscale Exact**, `POST /v2/image/upscale/exact`, `upscale_factor: 2` | Add an optional, default-off per-photo finishing step after color restoration and before finalization. Compare the same step-9 output without upscale versus Bria 2x. |
| **Existing 10 → 11 — `finalize`** | Collect and export the processed photos | No Bria model | Finalize uses the upscale output when explicitly enabled and successful; otherwise it uses the step-9 output when upscale is disabled. An enabled-but-failed upscale must be reported, not silently presented as a successful upscale. |

### Model-selection decisions

- **Step 7: Fibo 2 Image Edit.** Bria documents this model family for instruction-
  based image editing and supports a surgical glare-removal prompt. There is no
  dedicated glare-removal model documented. Start unmasked to compare the existing
  standard behavior directly; masks are a later, separately labelled variant.
- **Step 9: Restore Old Images.** Choose Bria's specialized old-photo restoration
  route rather than Colorize (which invents colors) or Relight (which changes scene
  lighting). The standard baseline is a deterministic algorithm chain, **not an AI
  model**. Restore explicitly targets noise, scratches, and blur; whether it also
  matches our fade/yellowing corrections is precisely what this comparison tests.
  Its current request schema exposes no model selector: identify it by provider,
  endpoint, and returned metadata, not an invented/pinned model ID. Do not silently
  substitute general editing if Restore performs poorly.
- **New step 10: FIBO 2 Upscale Exact at 2x.** Prefer it to creative Enhance because
  it is designed to match source colors/content while enlarging. Fine detail is
  still reconstructed, so identity and texture must be reviewed.

Bria's managed endpoint implementations can change. Record the endpoint, request
parameters, date, and any returned model/version information; a documented family
name is not a guarantee of an immutable model revision.

### Why upscale is step 10 rather than step 11

The existing reference has nine image-processing stages followed by step 10,
`finalize`, which exports outputs and marks the web job complete. Upscaling belongs
**before** that completion boundary. The proposed displayed order is therefore:

`7 glare_remove → 8 geometry → 9 color_restore → 10 upscale (optional) → 11 finalize`

Use the stable step ID `upscale` in code/configuration; display numbers are not
storage artifact prefixes. Do not renumber existing `07`, `10`, or `14` debug keys.
The new upscale output needs its own non-colliding artifact key.

### Concrete implementation boundaries

The first deliverable remains local side-by-side evaluation, with no production
behavior changes. It exercises the current standard step implementations rather
than reimplementing approximations of their algorithms. Freeze stage inputs once
and record effective baseline settings so each result isolates one changed step.

If results are accepted, the later shared-pipeline integration would touch:

- **Step 7:** `packages/pipeline/src/steps/glare_remove.py` and its provider adapter;
  introduce explicit standard-versus-Bria selection while retaining the existing
  OpenAI default and existing OpenCV fallback behavior for the standard path.
- **Step 9:** `packages/pipeline/src/steps/color_restore.py`; select either the
  existing full local chain or Bria Restore. Preserve a common final-image contract
  while keeping Bria outputs distinct from local WB/deyellow debug artifacts.
- **New upscale step:** add an `upscale` step and configuration with default off
  and initial factor 2. Both step-9 variants feed the same upscale interface.
- **Orchestration/export:** the current CLI writes final output inside
  `color_restore.py`; an enabled upscale must become the final output for the CLI,
  not merely a debug image. The web `services/handlers/finalize.py` currently
  collects step-9 enhanced images and must instead collect the selected final
  artifacts. Preserve existing exports when upscale is disabled.
- **Registration and surfaces:** register the new step in the CLI/shared pipeline;
  a later web rollout would also need the handler, Step Functions/CDK routing,
  progress/reprocess handling, and app step presentation updated consistently.
  Those deployment/UI changes remain outside the initial local experiment.

## Existing implementation to reuse

`evals/model-upgrade/` already provides approved frozen crop manifests, input
hash validation, dry-run planning, versioned run records, explicit credentials,
attempt caps, resume checks, local image outputs, and human review artifacts.
Its current adapters and runner support only Anthropic orientation and OpenAI
glare removal; Bria cannot be selected by a config-only change today.

Extend this local harness rather than create a competing evaluation system.
Preserve existing commands and historical run readability. Changes will likely
involve provider dispatch, task/config validation, fixture roles, asynchronous job
state, pricing metadata, and task-appropriate review/summary generation. Confirm
those interfaces in detail before implementation; do not force restoration or
upscaling into glare-specific settings or metrics.

Relevant starting points:

- `evals/model-upgrade/providers.py` — explicit clients, selected-key loading,
  provider adapters, response/error handling.
- `evals/model-upgrade/runner.py` — task support, effective configurations,
  dry-run and execution guards.
- `evals/model-upgrade/fixtures.py` and `records.py` — frozen inputs and run state.
- `evals/model-upgrade/evaluation.py`, `review.py`, and `summary.py` — labelled
  comparison pages, preferences, and operational summaries.
- `tests/evals/` — offline verification for the harness.

## Experiment design

### A. Step 9 — color restore versus Bria Restore

Use the exact frozen step-8 geometry output as the common input. Compare the existing
local color-restoration/sharpening chain against Bria Restore on exactly those
bytes. Include the common input in the review so both outputs can be checked
against the source. Prepare and hash these stage inputs separately; do not run
upstream model steps implicitly during evaluation.

Restore explicitly targets noise, scratches, and blur. Its effectiveness on fade,
yellowing, and white balance is an open question, not an assumed feature. Include
an owner-selected damaged/faded portrait if one is available; the current glare
corpus alone may not adequately test restoration.

The initial comparison replaces step 9 as a whole; no stacked Restore-plus-local-
chain variant is included. Any later combined-processing experiment needs its own
explicit scope and labels.

### B. Step 7 — standard OpenAI versus Bria Fibo 2 glare editing

Use the existing approved upright glare-stage crops, keeping scene descriptions
and input bytes fixed. Compare the current resolved OpenAI glare configuration
against Bria editing with a glare-specific preservation instruction. Record each
provider's actual request independently rather than copying unsupported OpenAI
parameters into Bria requests.

Begin with unmasked editing. Evaluate masked editing as a separate variant only
after reviewing the masks. Existing OpenCV glare detection can supply draft masks,
but bright sky, white clothing, and natural water reflections are known false
positive risks. Freeze and hash any accepted masks with the associated image.

The prompt should request removal of sleeve/print glare while preserving identity,
facial features, text, composition, original lighting, and natural reflections.
Such instructions do not guarantee fidelity. Bria describes masked editing as
regenerating the selected region, not recovering the hidden original pixels.

### C. New step 10 — optional 2x Upscale Exact

Use one frozen step-9 output image per case. Compare that original with a 2x Bria
output, optionally including conventional local resizing as a reference. Both
upscale arms must receive the same source image; do not compare outputs produced
by different glare/restoration chains as if upscaling were the only variable.

Inspect equal-display-size previews and native-resolution detail crops. Record
input/output dimensions and check the expected 2x size. Bria's current docs list
an input minimum of 256 px per side, at most 16,777,216 input pixels, and at most
70 million output pixels; validate the selected fixtures against the current API
limits before submitting.

Upscale Exact redraws fine detail and matches source colors. It is not
pixel-preserving and cannot recover historical detail lost during capture or an
upstream generative edit. Larger outputs are not automatically more accurate.

## Implementation sequence

1. **Fixtures and contracts:** inspect the existing harness interfaces, identify
   actual local crop files (catalog names can be aliases), validate hashes, and
   agree the small pilot set. Version any new fixture roles/config schemas without
   rewriting old manifests or results. Confirm the secret field name without
   exposing its value.
2. **Bria adapter:** choose the existing suitable HTTP dependency or an established
   SDK after checking dependencies and current docs. Use explicit credentials and
   official API URLs. Encode supported image bytes locally; no public source-image
   hosting is needed. Implement async submission, bounded polling, terminal-error
   handling, validated result download, and source/output metadata capture.
3. **Evaluation wiring:** add independent restoration, cross-provider glare, and
   upscale configurations. Keep dry run as the default; require explicit execution,
   approved selected inputs, attempt caps, and dated cost planning before paid
   submissions. Make comparison pages work for unequal image resolutions.
4. **Offline tests:** verify payloads/auth redaction, network-free dry runs, task
   validation, mask/size validation, async success/failure/timeout, download failure,
   attempt caps, and resume behavior. Run the existing eval tests as regressions.
5. **Small live pilots:** present selected cases, expected submissions, current
   pricing/retention terms, and the proposed budget for owner confirmation. Run one
   case per task first. Only expand to the agreed comparison set after successful
   technical checks and human inspection.
6. **Review and decision:** record Baseline/Candidate/Tie preferences alongside
   fidelity concerns and operational results. Decide separately for each task:
   reject, investigate further, or propose opt-in pipeline integration. Production
   integration and rollout require a subsequent explicit change.

Persist a returned Bria request ID before polling so an interrupted process can
resume the existing job rather than blindly submit a duplicate paid request.
A submission timeout without a request ID is ambiguous: report it and require an
explicit retry decision. Polls/downloads must not be confused with new paid image
submissions. Failed submissions and retries count against the attempt cap.

## Pilot coverage and acceptance

Choose actual available files representing sleeve glare, curved-print glare in a
dark/warm cave, genuine harbor reflections, and bright sky. Add a damaged/faded
portrait for restoration where available. These are proposed scenarios, not yet a
validated new fixture set.

Human review should check faces/identity, eyes/hands, lettering, scene geometry,
natural highlights, original mood, grain, invented texture, and overprocessing.
A clear fidelity regression is a reason to reject a result even if it looks sharper.
No automatic production promotion or aggregate-score-only acceptance is planned.

Record input/output hashes and sizes, endpoint, prompt/structured instruction when
returned, requested/returned seed where supported, returned model identity if
available, request ID, latency, errors, and dated cost estimates. Do not invent a
resolved model ID or treat missing usage as zero cost. Provider bills/account
usage are distinct from local estimates. A local budget guard is not a provider-
enforced billing ceiling.

Keep source crops, outputs, review artifacts, and credentials out of Git. Preserve
original output bytes separately from previews. Review provider retention terms
before sending personal photos. Redact credentials and signed URLs from persistent
logs/reports; never forward the API token to an arbitrary result-download host.

## Documentation consulted and open checks

The capability review used the following official Bria pages. Recheck request
schemas, account access, prices, and retention terms immediately before live work:

- [Restore](https://docs.bria.ai/image-editing/editing/restore.md)
- [Image editing](https://docs.bria.ai/image-editing/editing/edit-image.md)
- [Upscale Exact](https://docs.bria.ai/image-editing/editing/upscale-exact.md)
- [Editing best practices](https://docs.bria.ai/image-editing-best-practices)

Restore/edit/upscale accept JPEG/PNG/WEBP inputs, not the source HEIC/DNG files.
Upscale Exact is asynchronous-only. The exact integration surface, fixture choices,
account pricing, and retention policy remain implementation/preflight checks.

## Session outcome

This entry records the agreed direction and proposed execution plan only.
Implementation, offline tests, live pilots, quality review, and any deployment are
still pending.
