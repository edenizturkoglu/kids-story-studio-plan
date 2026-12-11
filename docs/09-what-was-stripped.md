# 09 · What was removed from Kerahat, and why

Kerahat is a Turkish horror folk-tale video channel with a production pipeline, a web control panel ("Stüdyo"), a Mac bridge and social media agents. For this project, all of the following is **removed**. Do not rebuild it.

| Removed | Reason |
|---|---|
| Horror story archive, folk-tale research, literature notes | Content-specific |
| Period / region / lighting art direction, horror dramaturgy beats, TV look, night grade, film grain, fade-out defaults | Horror style |
| AI image generation of every frame, character portraits, frame acceptance by measurement, image prompt lint | Kids decision: the drawing is animated, no generated images (optional `ArtSource` adapter only) |
| Depth, inpainting and layer separation models (Depth Anything, LaMa) for realistic frames | Not needed: the character is drawn separately, nothing must be filled behind it |
| Object / museum catalogue research, period catalogue, place inventory | Content-specific |
| Horror sound library (screams, well echo), horror SFX planner | Replaced by a calm music library; SFX optional later |
| Multi-voice cast for adult characters | Phase 1: one narrator (often a parent's recorded voice) |
| Turkish pronunciation dictionary for narration | Optional; add per language only if TTS mispronounces |
| Mac bridge (poll, claim, Keychain, detached processes), Stüdyo panel, R2/D1 sync, GitHub Actions deploy gates | Replaced by one local-first app with ports |
| Social media agents (YouTube, TikTok, Instagram, Facebook, X), scheduling, comments, metrics, learning | Phase 1 has no publishing. `Publisher` port exists for later |
| Agent CLI runners (Claude CLI, Codex), multi-agent review | The app calls models through the `LLM` port only |
| Typed judge (Jev) for frame checks | Only used optionally as a `SafetyJudge` adapter |
| Rule management UI, STE rule sets per story, versioned rules | Replaced by a small "preferences learned from repeated fixes" list (later) |

## Kept (as ideas, rewritten)
Fixed resumable pipeline · model task registry with schemas and one retry · provider allowlist behind ports · budget guard · hash-pinned approvals · scene splitting · TTS + alignment · ffmpeg render · the joint motion engine (as a specification).

## Lesson to keep
Kerahat's image model often refused prompts with "child / baby / kid" and the code had to soften them. A kids product that turns on the optional `image_model` art source will meet the same refusals. This is one more reason the default is drawing-based.
