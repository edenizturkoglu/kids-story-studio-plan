# 01 · Bare architecture

This is the Kerahat production system with every Kerahat feature removed.
What is left is a small core, a fixed pipeline, and **ports** (sockets).
Every LLM, model, third-party service, storage and hosting choice sits behind a port.
Changing a provider changes one adapter file and one line of config. The core does not change.

## Layers

```
┌──────────────────────────────────────────────────────────────┐
│ UI (web, local first)   project · drawings · rig · story ·   │
│                         scene editor · preview · download     │
├──────────────────────────────────────────────────────────────┤
│ API                     thin HTTP layer over the core         │
├──────────────────────────────────────────────────────────────┤
│ CORE (pure code, no provider imports)                         │
│   Pipeline runner  → fixed stage list, resumable              │
│   Model tasks      → registry: task = {input schema,          │
│                      output schema, prompt(), check()}        │
│   Schema validator → JSON Schema subset                       │
│   Approval gates   → pinned to sha256 of the artefact         │
│   Budget guard     → reserve before every paid call           │
│   Job queue        → one id per job, at-least-once, idempotent│
│   Store            → SQLite (rows) + Storage port (files)     │
├──────────────────────────────────────────────────────────────┤
│ PORTS (interfaces only; see 02-ports.md)                      │
│   LLM · JointProposer · SafetyJudge · TTS · Music · Aligner · │
│   Cutout · Animator · Renderer · ArtSource · Storage ·        │
│   Publisher · Secrets · Clock                                 │
├──────────────────────────────────────────────────────────────┤
│ ADAPTERS (one file each; chosen in config/providers.yaml)     │
│   fake/* for tests · anthropic · openai · google · ollama ·   │
│   local-whisper · local-sam · builtin-engine · ffmpeg · ...   │
└──────────────────────────────────────────────────────────────┘
```

## Where this comes from in Kerahat

| Bare part | Kerahat origin (private repo) | What changed |
|---|---|---|
| Pipeline runner | `ortak/yurutucu.py` with its fixed `ASAMALAR` list and the `Kanal` / `Ortam` boundary | Stage list replaced by the Kids stages. The stages talk to the outside only through the runner's channel, as in Kerahat. |
| Model tasks registry | `ortak/model_gorev.py` (`GOREVLER`: `{input, response, prompt(), check()}`) + `kopru/model.py` (`cagir(task, input, settings)`: validate input → build prompt → choose backend → parse → validate → one retry with the rejection reason → JSONL log) | Kept as is. Backends become `LLM` port adapters. |
| Schema validator | `ortak/sema.py` (small JSON-Schema subset) | Kept. A full JSON Schema library is also fine. |
| Paid provider calls | `kopru/saglayici.py` (allowlist, `prepare` / `send` / `run` with retry and cache) + `ortak/ucret_kapisi.py` | Split into ports. The budget guard wraps every paid adapter. |
| Approval gates | `ortak/onay_asamalari.py` (each approval pinned to a sha256; a mismatch = pending; a gate stops the run, the next run resumes without paying again) | Kept. Gates: rig, script, voice, final. |
| Jobs / runs | `kopru/dongu.py`, `kosu.py`, `isler.py` (poll, claim, detached long jobs, resume) | Replaced by a simple local queue (SQLite). No Mac bridge, no polling of a remote panel. |
| Budget | Studio BLOK `src/harcama/` (reserve the upper amount first; caps in one query; 50 % and 80 % warnings; hourly rate stop; daily settlement) | Kept as a core module. |
| Motion engine | archived `ortak/hareket3.py` (soft bone weights, spring timing, hold frames) | Specified in `06-motion-engine.md`; must be rewritten. Locomotion is new. |
| Render | `ortak/hikaye_video.py`, `arac_ffmpeg.py` (PIL + ffmpeg) | Subtitles replaced by picture-book page text. |

## Fixed stage list

```
project → assets → rig ⟂ → story → safety → script ⟂ → voice ⟂ → music → align → animate → render_preview → (edit loop) → render_final ⟂ → download
```
`⟂` = approval gate. A gate ends the run with state `waiting_approval`. The next run resumes at that stage.
Every stage writes its output to storage with a content hash. A stage is skipped when its input hash has not changed (this is how "only the changed scene is rendered again" works).

## Runtime shape (default)
- One process (API + worker) or two processes (API, worker) in **one container**, CPU only.
- SQLite file + local folder storage. Runs on a laptop, a small VPS, or a container service.
- Hosting is not part of the core. Moving to Cloudflare / Cloud Run / anything else = new `Storage`, `Queue`, `Secrets` adapters.

## Principles kept from Kerahat
1. **Code wherever possible.** An LLM is used only where judgement is needed (directing, joint proposal, safety). Sizes, times, positions, schemas, and motion values are computed by code and are never sent to a model to decide.
2. **The LLM selects; code executes.** Model outputs are structured JSON, validated by schema, with one repair attempt.
3. **Every paid call is reserved from the budget first.** An unknown result counts as spent.
4. **Approvals are pinned to content hashes.** Changing the artefact cancels the approval.
5. **Deterministic and replayable.** Fixed seeds, a `replay` LLM adapter that reads recorded answers, tests without network.
6. **The human evaluates quality.** A judge model score is not proof of quality.
