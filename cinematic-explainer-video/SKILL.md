---
name: cinematic-explainer-video
description: >-
  Use before making any narrated animated explainer / knowledge short video
  (e.g. Xiaohongshu #vibe知识大赏): pipeline, 3D cinematic look, anti-boring rules,
  caption safe band, and QC gates.
---
# Cinematic explainer video

MANDATORY: load this before planning or rendering any explainer film. Reference skills (read the relevant SKILL.md files, don't just skim) live in `/workspace/video-skills/skills-extracted/`; research summary in `/workspace/video-skills/REPORT.md`.

## 0. Setup (once per box)
- Install a real code-video toolchain: Node + Remotion (`npx create-video@latest` / `npx skills add remotion-dev/skills`), plus Three.js / React Three Fiber for 3D scenes. Fall back to Playwright+ffmpeg (HyperFrames/Canvas/WebGL) only if Remotion fails; log why.
- Read in full: `anything2explainer`, `tiktok-video-skills` (caption-animation, short-form-video), `remotion-dev-skills` (captions, voiceover), `video-talkcraft`, `xilo-opus-video`, `opus-remotion-animation-rules/CLAUDE.md`. Use `manim-skill` only for equations/diagrams.
- Copy `opus-remotion-animation-rules/CLAUDE.md` craft rules into the project root.

## 1. Pipeline (never one-shot)
narration -> TTS -> word-level timestamps (Whisper) -> written shot list -> 3 look plans with keyframe stills -> owner picks (skip only if the owner says go straight) -> build -> stills QA -> full render -> mux -> contact sheet -> QC -> deliver.

## 2. Look: 3D, depth, shot language (flat/static = rejected)
- Real 3D space: depth of field, parallax layers, volumetric light, reflections, atmosphere particles.
- Shot list with varied framing (wide / medium / close / macro / overhead) and motivated camera moves (dolly, orbit, crane, rack focus, push-in). Cut on semantic beats, not every sentence.
- Near-black cinematic palette with one accent (e.g. gold) unless the brief says otherwise; one line of on-screen text per screen, keyword highlighted.
- One hero per shot; light follows the hero. No slide-deck layouts, no stacked cards/bubbles/progress bars.

## 3. Anti-boring
- Hook in the first 1-3 s: strongest visual + on-screen line that puts the viewer in the scene.
- Pattern interrupt every 2-4 s (cut, punch-in, camera move, SFX hit). No dead stillness > 3 s, no fake floating.
- New strong metaphor scene every 10-20 s; chapter boundaries need setup/payoff hooks.
- Motion: spring() entrances, never linear; animate transform + opacity; clamp interpolations; fps-derived timing.
- Narration lands on the viewer's own life throughout, not only at the end.

## 4. Captions (must never cover content)
- Reserve an exclusive caption band; no graphics or motion paths enter it. For 1080x1440 vertical: band around 58-68% height, keep top ~10% and bottom ~15% and side ~8% clear for platform UI.
- Word-level timed, short Chinese chunks (<=16 chars), bold sans with stroke + shadow.
- Automated per-frame overlap check; fail the build on any collision.

## 5. QC before delivery
- Stills at hook / mid / end plus contact sheet; motion-stillness check; ffprobe duration/resolution; listen to full VO.
- Self-review against sections 2-4; fix before sending.
- Deliver film + cover + post copy to the owner for approval; never pass to publishing until they approve.
