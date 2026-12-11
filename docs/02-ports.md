# 02 · Ports (sockets) and adapters

A **port** is an interface owned by the core. An **adapter** implements a port for one provider.
The core imports only ports. Adapters are loaded by name from `config/providers.yaml`.

Reference language: Python 3.11+ with `typing.Protocol`. (Another language is fine; keep the same contracts.)

## Rules for every port
- Inputs and outputs are plain data (dataclasses / dicts that pass a JSON Schema). No provider types leak into the core.
- Every adapter declares: `name`, `paid: bool`, `sends_child_data: bool`, `estimate_cost(request) -> usd` (upper bound).
- Paid adapters are always called through `BudgetGuard.run(port, request)` (see `08-budget-guard.md`). The guard reserves, calls, settles.
- Every port has a `fake` adapter for tests (deterministic, no network).
- Errors: raise `PortError(kind, retryable, detail)`; kinds: `rate_limit`, `timeout`, `refused`, `invalid_output`, `auth`, `unavailable`.
- A port may list **fallbacks** in config: `[primary, backup, ...]`. The router tries the next one on `retryable` errors or `unavailable`.

## Port list

| Port | Purpose | Paid? | Default adapter | Other adapters |
|---|---|---|---|---|
| `LLM` | text in → structured JSON out (director, story helper, repair) | yes | `anthropic` | `openai`, `google`, `ollama` (local), `openai_compatible` (any base URL: DeepSeek, Qwen, Groq, OpenRouter, Workers AI), `claude_cli`, `replay`, `fake` |
| `JointProposer` | cutout image + skeleton template → joint positions | yes | `vision_llm` (uses an `LLM` adapter that supports images) | `template_bbox` (no model), `pose_model` (local keypoint model), `fake` |
| `SafetyJudge` | text → `{ok, score, reasons}` for a young child | yes/no | `llm_judge` (small LLM with a fixed rubric) | `typesafe_jev`, `keyword_list` (no model), `fake` |
| `TTS` | text + voice + speed → WAV (+ optional word timings) | yes | `google_tts` | `openai_tts`, `elevenlabs`, `azure`, `piper` (local, free), `file` (user upload / recording), `fake` |
| `Music` | mood + duration → audio | yes/no | `library` (local royalty-free folder) | `file`, `lyria`, `suno`-like API, `fake` |
| `Aligner` | audio + text → word timings | no | `faster_whisper` (local) | `tts_timings` (when TTS returns them), `fake` |
| `Cutout` | photo of paper → rectified image + RGBA cutout + mask | no | `opencv_classic` | `sam` (local), `rembg` (local), `fake` |
| `Animator` | rig + scene → frames | no | `builtin` | `animated_drawings`, `fake` |
| `Renderer` | frames + audio + page text → MP4 | no | `ffmpeg` | `fake` |
| `ArtSource` | where pictures come from | depends | `drawing_upload` | `image_model` (off by default; e.g. Gemini/Imagen, OpenAI, SD local) |
| `Storage` | put/get/list/delete files by key | no | `local_fs` | `s3` (R2, S3, MinIO), `gdrive` (archive) |
| `Queue` | enqueue / claim / finish jobs | no | `sqlite` | `redis`, `cloudflare_queues` |
| `Secrets` | read API keys | no | `env` (`.env`, never committed) | `macos_keychain`, `cloud_secret_manager` |
| `Publisher` | publish a finished video (phase 2) | — | `none` | `youtube`, `tiktok`, rented service |
| `Clock` | time and the budget day boundary | no | `system` (timezone from config) | `fake` |

## Contracts (sketch)

```python
class LLM(Protocol):
    name: str; paid: bool; sends_child_data: bool
    def complete_json(self, *, system: str, prompt: str, schema: dict,
                      images: list[bytes] | None = None,
                      max_tokens: int, timeout_s: float) -> LLMResult: ...
    def estimate_cost(self, *, prompt_chars: int, max_tokens: int, images: int) -> float: ...

@dataclass
class LLMResult:
    data: dict           # already parsed JSON
    raw_text: str
    model: str
    usage: dict          # {"input_tokens", "output_tokens", "usd"}

class TTS(Protocol):
    def synthesize(self, *, text: str, voice: str, language: str,
                   speed: float = 0.9) -> TTSResult: ...   # wav bytes, duration_s, word_timings | None

class JointProposer(Protocol):
    def propose(self, *, cutout_png: bytes, mask_png: bytes,
                skeleton: Literal["human","quadruped","bird","free"]) -> dict[str, tuple[float,float]]: ...

class SafetyJudge(Protocol):
    def check(self, *, text: str, audience_age: int) -> SafetyResult: ...   # ok, score 0..1, reasons

class Animator(Protocol):
    def render_scene(self, *, scene: dict, rigs: dict[str, dict], backgrounds: dict[str, str],
                     width: int, height: int, fps: int, quality: Literal["preview","final"]) -> SceneFrames: ...

class Storage(Protocol):
    def put(self, key: str, data: bytes, content_type: str) -> str: ...   # returns sha256
    def get(self, key: str) -> bytes: ...
    def exists(self, key: str) -> bool: ...
    def delete(self, key: str) -> None: ...
    def list(self, prefix: str) -> list[str]: ...
```

## Model tasks sit above the LLM port

The LLM port knows nothing about stories. A **model task** (copied idea from Kerahat `model_gorev.py`) knows the job:

```python
TASKS = {
  "director":     Task(input_schema=..., output_schema="schemas/scene-script.schema.json",
                       prompt=build_director_prompt, check=check_script_against_project),
  "script_repair":Task(...),
  "story_helper": Task(...),
  "joint_propose":Task(...),
}

def call_task(name, input, cfg) -> dict:
    task = TASKS[name]; validate(input, task.input_schema)
    system, prompt = task.prompt(input)
    for attempt in (1, 2):
        res = budget.run(router.llm_for(name), system=system, prompt=prompt, schema=task.output_schema, ...)
        errors = validate(res.data, task.output_schema) + task.check(input, res.data)
        if not errors: log(...); return res.data
        prompt = add_rejection_reason(prompt, errors)     # one retry with the reason
    raise TaskFailed(name, errors)
```

The **routing table** in config chooses which LLM adapter (and model) serves each task, with fallbacks. Example: `director → anthropic:claude-sonnet-5-5, fallback openai:<model>`; `story_helper → ollama:<local model>`.

## Adding a new provider (checklist for the implementing LLM)
1. Create `adapters/<port>/<provider>.py` implementing the port.
2. Add `estimate_cost` (upper bound) and the flags.
3. Add a recorded-response test (no network) and a `@live` test that is skipped unless a key is present.
4. Register the name in `adapters/__init__.py`.
5. Select it in `config/providers.yaml`. No change in `core/`.
