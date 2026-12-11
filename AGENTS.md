# Instructions for the implementing LLM

You will build the app described in this repository. Read in this order:
`PLAN.md` → `docs/01-architecture.md` → `docs/02-ports.md` → `docs/03-kids-pipeline.md` → `docs/06-motion-engine.md` → the rest.
`schemas/` and `config/providers.example.yaml` are normative.

## Hard rules
1. The core (`core/`) never imports a provider SDK. Providers live only in `adapters/<port>/<name>.py`.
2. Every port has a `fake` adapter. `make test` must pass with no network and no API key.
3. Every paid call goes through the budget guard. No direct SDK call anywhere else.
4. The LLM only selects and parameterises (scene script, joint proposal, safety check). Code computes motion, layout, timing and sizes. Do not ask a model for numbers that code can compute.
5. Model output is JSON, validated against a schema, with at most one repair call that includes the validation errors.
6. No AI image generation in the default path. The `image_model` art source exists only as an optional adapter, off by default.
7. Child data (drawings, voice) is never logged in plain text, never sent to a provider without `sends_child_data: true` + adult consent, never used for training.
8. Secrets come from the `Secrets` port (`.env` by default). Never commit `.env`, keys, data, or media. Keep `.gitignore` strict.
9. Deterministic tests: fixed seeds; the `replay` LLM adapter reads recorded answers from `tests/recordings/`.
10. Do not claim quality from a judge model. The parent evaluates the video.

## Suggested layout
```
core/        pipeline.py  tasks.py  schema.py  budget.py  approvals.py  queue.py  store.py  channel.py
ports/       llm.py tts.py music.py aligner.py cutout.py joints.py safety.py animator.py renderer.py storage.py secrets.py publisher.py
adapters/    <port>/<name>.py  (+ fake.py for each port)
engine/      skinning.py  warp.py  timing.py  locomotion.py  composer.py  pagetext.py
motions/     <skeleton>/<name>@<version>.json
api/         app.py (FastAPI or similar)
ui/          minimal web UI (upload, joint editor, story, scene list, preview, download)
schemas/     *.schema.json
tests/       unit, adapter recordings, golden frames, end-to-end with fakes
```

## Way of working
- Follow the milestones in `docs/10-milestones.md`. Finish M0 with fakes first. Then **KD0**, and stop for the human's decision.
- Small commits; each milestone ends with tests green and a short report: what was built, test results, what was not verified.
- Write prompts and rules in simple English (ASD-STE100 style): short sentences, one instruction per sentence.
