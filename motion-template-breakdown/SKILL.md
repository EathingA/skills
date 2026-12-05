---
name: motion-template-breakdown
description: >-
  Use this when analyzing a reference motion-graphics/AE template video, frame
  by frame, to replicate or beat it (for example best-selling stock templates).
---
# Breaking down a motion template video

Goal: reverse-engineer a reference video precisely, then build an original version that matches or beats it. Work from a downloaded copy and step frame by frame. Reference clips are for internal analysis only; never reuse their pixels.

## 0. Triage first (adapt, don't apply everything)

Watch the video once and classify it, then choose which sections below actually matter:
- **Text and graphic packaging** (titles, lower thirds, slideshows): typography, easing and beat sync dominate. Effects are light.
- **Light, particle and 3D FX pieces** (launch ceremonies, energy, tech backgrounds): the material and lighting look, layering of glow, particle behavior and camera move dominate. Typography may be irrelevant.
- **Loops and backgrounds:** loop seam, motion speed, depth layers and color. There are no beats or transitions.
- **Photo or video slideshows:** placeholder structure, transition library and timing.

Then decide honestly whether we can match or beat it with our strengths:
- **Strengths:** Blender 3D, photoreal materials, procedural particles and glow, precise frame analysis by script, alpha element packs, and image generation (GPT Bot first) for textures and backgrounds.
- **Weaknesses:** heavy 3rd-party AE plugin looks that need a 2D workflow, hand-drawn or character animation, and anything needing licensed fonts or footage.
- Skip or flag pieces outside these strengths.

## 1. Automated measurement (use tools, not eyes)

- Extract frames: `ffmpeg -i in.mp4 frames/%04d.png`, and record fps and duration.
- Find cuts and transitions with scene-change detection (ffmpeg `select='gt(scene,0.3)'`), and fades with per-frame mean luminance.
- Find music beats and onsets in the audio (librosa or aubio) to build a beat map.
- Build a dominant color palette per section, and sample colors for text and UI.
- Make a contact sheet of keyframes at each cut and beat.

## 2. Time structure

Build a table of frame-exact section starts and ends, transitions, element in/out frames and beats. For each element record:
- the animation type: slide, scale, fade or settle
- the duration
- the easing: linear, ease-out, ease-in or overshoot (measure position per frame on key elements to plot the curve)

## 3. Layer and depth structure

- Every independent mover is a layer.
- Things that move in sync are probably parented or precomped.
- For 3D pieces, note the camera path, focal length, depth of field and depth layers instead.

## 4. Look development (critical for FX pieces)

Record:
- material types (glass, metal, emissive)
- light setup
- glow structure (core, halo, streaks)
- particle count, size spread and lifetime
- haze or fog
- grain
- color grade
- motion blur

Compare 1:1 crops against our test renders.

## 5. Typography (only if it matters)

- **Font:** identify it with a font-ID tool on the sharpest frame; never guess.
- **Size:** as a % of frame height.
- **Tracking and leading.**
- **Color and stroke.**
- Deliver a textless version plus a free-commercial font recommendation.

## 6. Effects, transitions and beat sync

- Map each look to its likely technique, and our Blender or AE equivalent.
- Classify each transition (cut, fade, slide, scale, mask wipe, flash or light sweep) with its exact duration.
- Note what happens on each beat.

## Output

A concise plan doc for approval:
- the triage verdict and why we can beat it
- the timeline and beat map
- the layer or scene structure
- the look spec
- annotated stills
- our upgrade ideas
- an asset list (what to model, what images to generate)
- an effort and render-time estimate

Build only after approval. Order: timeline skeleton, then layout and scene, then animation and easing, then look and effects, then grade and beat alignment, checking against the reference at each step.
