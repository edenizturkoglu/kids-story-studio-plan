# 06 · Motion engine (2D skeletal animation, CPU only)

The engine is behind the `Animator` port (see `02-ports.md`). Two adapters are planned:

1. `builtin` — our own engine, described below. It reimplements the ideas of the archived Kerahat joint engine (`hareket3.py`, "Zincir / Beden / Sira" classes). The Kerahat code is private and is **not** copied here; this file is the specification.
2. `animated_drawings` — Meta's open-source *Animated Drawings* project as an alternative. It is closest to the Kids method (cutout, joints, ready motions). It only supports human-shaped figures and has no story or sound. **Check its license before use.**

Start with whichever passes KD0 (`10-milestones.md`) on more drawings. The core must not know which one is used.

## Inputs
- `rig` JSON (`schemas/rig.schema.json`): cutout image, mask, skeleton type, joints, bones.
- one scene from the scene script (`schemas/scene-script.schema.json`).
- format (width, height), fps.

## Output
- a transparent frame sequence or a video per scene, and a JSON report (frame count, max joint error, tears detected).

## Algorithm of the `builtin` adapter

### 1. Skinning without cutting limbs
The drawing is one piece. Do not ask the user to cut arms and legs.
- For each bone (segment between two joints), compute for every pixel in the mask the distance to the segment.
- Bone weight = `exp(-(d / sigma)^2)`, normalised over all bones. `sigma` ≈ 5 px at 1080p (parameter `joint_softness`).
- This gives soft bending at the joint.

### 2. Warp
- Forward kinematics gives each bone a rigid transform per frame.
- Each output pixel is the weighted blend of the bone transforms, applied **inversely** (solve the inverse map with 3–4 fixed-point iterations) and sampled with `cv2.remap`.
- Result: large angles bend at the joint and do not tear.
- Tear check: count transparent holes inside the warped silhouette; report them. Target: 0.

### 3. Timing: gesture curve + spring
- A gesture is a list of beats `[(start_s, end_s), ...]`. Each beat goes 0 → 1 → 0 with `sin(pi * u^shape)^2` (`shape < 1` = fast in, slow out).
- Each joint angle follows the gesture through a **second-order spring–damper filter** (`omega ≈ 10`, `zeta ≈ 0.45–0.5`) with a small delay per child joint.
  Effect: the wrist comes later than the elbow, overshoots slightly, then settles (follow-through).
- Loops are closed: all drivers are periodic over the clip; the last frame equals the first.

### 4. "Hold" for a hand-drawn feel
- The figure updates on every 2nd frame (12 fps inside a 25 fps video). Parameter `hold`, default 2.

### 5. Locomotion (new; the old engine did not have it)
- The figure must move across the scene, enter and leave.
- Root translation follows a path (`from`, `to`, `easing`). Walk cycle: right leg with left arm, left leg with right arm. Keep leg shape.
- Direction change = horizontal mirror (there is no back side).
- Auto-follow camera option: the camera follows the walking figure and keeps the walk direction at a cut.

### 6. Scene composer
- Layer order: background → props → characters (z by `y` or explicit `z`) → page text.
- Camera: pan, zoom, and a transition between scenes (cut, fade, slide).
- The same scene must render in 9:16, 16:9 and 1:1 without overflow. Positions in the script are normalised (0–1) on a "safe stage"; the composer maps them to each format.

### 7. Ambient layers without joints (optional)
- Wind sway, water ripple, smoke, light flicker on background regions. Pure code (noise + remap).

## Motion library
Named, versioned motions **per skeleton type**. The director LLM can only pick from this list.

| Motion | human | quadruped | bird | free |
|---|---|---|---|---|
| idle (breathe) | ✓ | ✓ | ✓ | ✓ |
| walk | ✓ | ✓ | ✓ (hop) | — |
| run | ✓ | ✓ | — | — |
| jump | ✓ | ✓ | ✓ | ✓ (bounce) |
| wave | ✓ | — | ✓ (wing) | — |
| sit | ✓ | ✓ | — | — |
| turn (mirror) | ✓ | ✓ | ✓ | ✓ |
| dance | ✓ | — | — | ✓ (wiggle) |
| fly | — | — | ✓ | ✓ (float) |
| swim | ✓ | ✓ | — | ✓ |
| happy | ✓ | ✓ | ✓ | ✓ |
| sad | ✓ | ✓ | ✓ | ✓ |

Each motion file: `motions/<skeleton>/<name>@<version>.json` with beats, per-bone angle amplitudes, spring parameters, allowed parameter ranges (`speed`, `amplitude`, `repeat`). The code validates the LLM's parameters against these ranges.

## Tests (no model, no network)
- Same input → byte-identical frames (fixed seeds).
- Loop closure: frame 0 == last frame for looping motions.
- Tear count == 0 on the 10 KD0 drawings for every motion in the library.
- Render time per 10 s scene on CPU is measured and logged.
