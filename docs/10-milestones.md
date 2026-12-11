# 10 · Milestones and acceptance

Order is delivery order, not a calendar. Each milestone ends with: tests green, a short report, and a human check where stated.
Targets below are goals, not measurements.

## M0 · Core skeleton (no model)
- Repo layout, config loader, port registry, `fake` adapters for every port, SQLite store, local file storage, job runner, budget guard.
- **Accept:** `make test` passes with no network and no API key. A full pipeline run with fake adapters produces a valid (ugly) MP4.

## KD0 · Proof test of the motion engine (do this before KD1)
- Ten real child drawings: five humans, three animals, two free figures. Joints are placed by hand.
- Run every library motion on each drawing.
- **Accept (human):** the parent watches and writes how many characters move acceptably and which motions break. Continue only if the result is acceptable. If not, try the `animated_drawings` adapter, then decide.

## KD1 · Drawing and character
- Upload, paper detection, cutout, role, skeleton templates, joint proposal (`JointProposer`), joint fix screen, test motion.
- **Accept:** a new drawing plays a test motion within ~2 minutes of user time. Measure: share of proposed joints accepted without a fix.

## KD2 · Engine and motion library
- CPU container, skinning + warp, locomotion, the first eleven motions, scene composer, three formats.
- **Accept:** the same scene renders in 9:16, 16:9 and 1:1 without overflow; tear count 0.

## KD3 · Story and scene script
- Story editor, optional story helper, `SafetyJudge`, director LLM, schema validation, one repair call, scene edit, page text and fonts (check Turkish letters ç ğ ı İ ö ş ü and the font license).
- **Accept:** a written story becomes a valid script. A motion that is not in the library is reported to the user.

## KD4 · Voice and download
- Narration (file, browser recording, TTS), music (file, library, model), word alignment, ducking, durations from voice, full-resolution MP4 download.
- **Accept:** a 60–90 s video downloads; preview of one scene ~20 s; a failed job does not use up budget (reservation is released).

## KD5 · Later (optional)
- Sharing, publishing, accounts for other families. Use the `Publisher` port; no Kids-specific publishing code.

## Cost targets (from the source plan, not measured)
- Character setup: 0.01–0.05 USD per drawing (vision LLM).
- Video: 0.05–0.30 USD per video without model voice and music.
- Daily cap default: 2 USD per workspace. See `08-budget-guard.md`.
