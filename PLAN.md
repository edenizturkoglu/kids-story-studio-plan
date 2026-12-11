# PLAN · Kids story studio (bare Kerahat + Kids module)

## Goal
A parent and a 5–6-year-old child make short animated stories together.
The child draws characters and backgrounds on paper. The parent photographs them.
The parent (or child, with help) writes a story. The app turns it into a 60–90 second animated video with page text, narration and music, and the parent downloads the MP4.

## Non-goals (phase 1)
- No AI-generated images in the default path.
- No social publishing, no accounts for other families, no payments.
- No mouth/face animation, no 3D, no character turning its back.

## Shape
- Bare architecture of the Kerahat production system: fixed resumable pipeline, model task registry, schema validation, hash-pinned approvals, budget guard (`docs/01-architecture.md`).
- Every LLM, model and third-party service is an adapter behind a port (`docs/02-ports.md`). Change a provider in `config/providers.yaml`.
- The production line is the Kids module (`docs/03-kids-pipeline.md`): drawing → cutout → rig → story → safety → scene script → animation → page text → voice/music → preview → MP4.
- One CPU container, SQLite and local file storage by default. Hosting is replaceable.

## Steps
| # | Milestone | Done when |
|---|---|---|
| M0 | Core with fake adapters | End-to-end run with fakes produces an MP4; tests pass offline |
| KD0 | Engine proof test on 10 real drawings | **Parent decides** the motion quality is acceptable |
| KD1 | Drawing upload, cutout, rig editor, joint proposal | New drawing plays a test motion in ~2 min of user time |
| KD2 | Engine + 11 motions + composer + 3 formats | Same scene in 3 formats, no overflow, 0 tears |
| KD3 | Story, safety check, director LLM, script editor, page text | Story → valid script; unknown motion reported |
| KD4 | Voice, music, alignment, final render, download | 60–90 s MP4 downloads; budget released on failure |
| KD5 | (later) publishing via `Publisher` port | — |

Details and acceptance: `docs/10-milestones.md`.

## First choices to make (by the person who runs this build)
1. LLM provider for the director (default Anthropic; any adapter works).
2. Narration: parent's own recording (free, recommended for a 5-year-old) or a TTS provider.
3. Music: own files / a CC0 library, or a model.
4. Engine: `builtin` vs `animated_drawings` after KD0.
5. Where to run: laptop, small VPS, or a container service.

## Unknowns (not verified)
- The joint engine has never been tested on child drawings (KD0 answers this).
- CPU render speed in a container is not measured.
- Turkish letter support and licences of children's-book fonts; Animated Drawings licence.
- Cost and time targets are goals from the source plan, not measurements.

## Sources
- Kerahat production system (private repository) — architecture reduced in `docs/01`, removed parts in `docs/09`.
- "Kids Studio BLOK" module, Studio BLOK final architecture (29 Nov 2026), referenced by Jira KRH-124.
