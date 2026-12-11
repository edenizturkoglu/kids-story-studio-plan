# 07 · Child safety and child data

The audience is one child, about 5.5 years old. The user is the parent.

## Accounts
- The account owner is an adult. The child never has an account.
- The child can use the app only beside the adult (drag joints, record voice).

## Data
- Drawings and the child's voice recordings stay in the owner's workspace and storage.
- They are never used for training, never shared between workspaces, never sent to a provider unless that stage needs it **and** the provider is listed in `config/providers.yaml` with `sends_child_data: true` and the adult accepted it once in settings.
- Prefer local adapters for stages that see the drawing (`Cutout`, `Aligner`). The `JointProposer` (vision LLM) sees the cutout: show this to the adult before the first use, and offer the manual (template) path.
- Delete = hard delete of files and rows in the workspace (with confirmation).
- No analytics or third-party trackers in the UI.

## Content
- `SafetyJudge` checks the story text and the final page texts. Output: `{ok: bool, reasons: [...], score: 0..1}`. Advisory: the adult decides.
- Default rules for the director prompt (written in simple English, ASD-STE100 style):
  - Use short sentences. Use words that a 5-year-old knows.
  - Do not show fear, violence, danger to a child, or bad words.
  - End each story in a calm and safe way.
  - One page text has at most 2 short sentences.
- Narration speed for TTS: slower than adult default (e.g. 0.9×). Music volume under the voice (ducking, about −18 dB under speech).

## Legal
- If this becomes a product for other families, the privacy notice and consent texts for a children's product must be written with a lawyer (KVKK/GDPR, COPPA if US). This is out of scope for the first private build.
