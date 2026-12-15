---
name: video-motion-crayon-fridge
description: "Video motion design style 'Crayon Fridge' (gssartori/skills): A film drawn in childhood crayons: scribbles outside the lines, a strip of sky and a sun in the corner. Use when the user asks for an animated film/video in the Crayon Fridge / crayon-fridge style, or picks this model from the video-motion-design collection."
argument-hint: "[video topic/script]"
---

# Crayon Fridge — video-motion-design

From https://github.com/gssartori/skills/tree/main/video-motion-design/crayon-fridge
License CC BY 4.0 — credit to Gabriel Sartori (see LICENSE.md and README-origem.md).

## How to use
1. Read `prompt.md` in this folder IN FULL before producing — it is the complete style specification (identity, primitives, grammar, transitions, camera, sound, hero frame, style check, and the reference Motion/MotionSound engine in JS).
2. The user's brief decides topic, facts, on-screen language and duration; this style decides only how it draws, moves and sounds.
3. Deliver an animated film in code (HTML/canvas 1920x1080 with sound, unless asked otherwise), frame 0 already active, and check frames at 0/10/25/50/75/95% against the style check in prompt.md before delivering.
