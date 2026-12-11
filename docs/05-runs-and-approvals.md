# 05 · Runs, jobs and approval gates

## Run
- A run executes the fixed stage list for one project (`01-architecture.md`).
- The runner is the only code that calls ports (through model tasks and the budget guard). Stages get a `Channel` object:
  `progress(msg)`, `task(name, input)`, `paid(port, request)`, `put(key, bytes)`, `get(key)`, `wait_approval(gate, target, sha256)`.
  (Same idea as Kerahat's `Kanal` boundary: stages never import a provider.)
- Each stage computes `input_hash` from its inputs (JSON canonical form + file hashes + engine version). If a `stage_output` row with the same hash exists, the stage is skipped. This gives resume and "re-render only the changed scene".

## Jobs
- Long work (render) is a job in the `Queue` port. One id per job, at-least-once delivery, idempotent handlers (`idempotency_key`).
- Max 3 attempts, then the job goes to the dead letter state and the run is `failed` with the reason.
- A failed job releases its budget reservation.

## Approval gates
Gates: `rig` (per character), `script`, `voice`, `final`.
- An approval stores the sha256 of the approved artefact.
- At the gate the runner compares the current sha256. Missing or different = pending → run state `waiting_approval`, stop.
- The next run resumes at that stage and does not pay again for approved work.
- A rejection with a note:
  - `script`: note is sent to `script_repair` task (LLM) with the current script; result is validated again.
  - `voice`: re-synthesise only the rejected scenes.
  - `rig`: back to the joint fix screen.
- A small "correction" note in free text may be mapped to scene operations by an LLM task (`correction`), with a code fallback for simple patterns ("make scene 3 longer" → `{s03: {duration_s: +2}}`).

## States shown in the UI
`queued → running(stage) → waiting_approval(gate) → running → done` or `failed(reason)`.
Show cost so far for the run (from the ledger).
