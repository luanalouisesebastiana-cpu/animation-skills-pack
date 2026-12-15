---
name: video-motion-macpaint-1984
description: "Video motion design style 'MacPaint 1984' (gssartori/skills): A one-bit black-and-white film: striped windows and stippled portraits from early paint software. Use when the user asks for an animated film/video in the MacPaint 1984 / macpaint-1984 style, or picks this model from the video-motion-design collection."
argument-hint: "[video topic/script]"
---

# MacPaint 1984 — video-motion-design

From https://github.com/gssartori/skills/tree/main/video-motion-design/macpaint-1984
License CC BY 4.0 — credit to Gabriel Sartori (see LICENSE.md and README-origem.md).

## How to use
1. Read `prompt.md` in this folder IN FULL before producing — it is the complete style specification (identity, primitives, grammar, transitions, camera, sound, hero frame, style check, and the reference Motion/MotionSound engine in JS).
2. The user's brief decides topic, facts, on-screen language and duration; this style decides only how it draws, moves and sounds.
3. Deliver an animated film in code (HTML/canvas 1920x1080 with sound, unless asked otherwise), frame 0 already active, and check frames at 0/10/25/50/75/95% against the style check in prompt.md before delivering.
