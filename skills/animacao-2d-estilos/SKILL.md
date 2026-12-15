---
name: animacao-2d-estilos
description: "Looping 2D animation (side-profile character walking in place on pure white) in 8 styles — Anime cel, Angular shapes, Flat cartoon, Comic line, Classic feature, Paper cutout, Painterly and Hand-drawn wobble. Use when the user asks for 2D animation, a walking-character loop, a walk cycle, or names one of these styles by name or number (30-37)."
---

# 2D Animation — 8 looping styles

Based on the tutorial **"2D AI ANIMATIONS that don't look like slop — 8 styles, 16 prompts, one workflow"** by **@tudormorari.ai**.
The prompts below are transcribed from that tutorial, with credit to the author. They are not ours; please credit @tudormorari.ai when sharing or adapting this pack.

## Core idea

A character in **strict side profile**, full body, on **pure white**, walking **in place** (invisible treadmill) in a 4-second loop. What changes between styles is only the line/fill description and the movement cadence (ones/twos/threes). White background + profile + loop = easy to composite into any scene later.

## Author's original workflow

1. **Character in Midjourney** — full body, strict side profile, pure white background.
2. **Clean 3:4 white frame** — character centered, equal space above and below, facing the walking direction.
3. **Animate in Seedance** (image-to-video) — the **same image as first and last frame**, 3:4, 4 seconds, so it loops without a jump.

## Adapted workflow (any image/video generator)

1. **Character**: generate with the style's image prompt. Outside Midjourney, drop the `--ar/--stylize/--no` parameters and write exclusions in natural language ("no background, no scenery, no text, no shadow, no 3D, no gradients").
2. **3:4 white frame**: cut the character from the white (alpha by distance from white), center on a 3:4 canvas (e.g. 900x1200) with equal breathing room above/below, full body in frame. If facing the wrong way, **mirror the image** — never ask the model to turn the character (it changes the drawing).
3. **Animation — generated video, never a code puppet**: generate real video with an image-to-video model using the style's animation prompt: legs/arms redrawn frame by frame, a real walk cycle. First = last frame if the tool accepts it. Do not deliver code animation (alpha cutout + bob/squash/tilt) as if it were this technique: it is a puppet with no leg redraw.
4. **Check**: contact sheet of frames from the final mp4, full body in frame in every frame, real walk cycle (legs in different poses), seamless loop when the format asks for it.

## Image prompt anatomy — 6 parts

1. **Camera** — first words decide the shot: "Full body strict side profile view at eye level".
2. **Character** — what it does, and **hands with a job** (holding something, adjusting a collar, in a pocket). Idle hands become wrong hands.
3. **Style** — describe **how it is made** (line, fill, shadow). **Never name a show or studio.**
4. **Palette** — three named colors.
5. **Clean frame** — full body, pure white, no ground, no shadow, easy to cut out later.
6. **Settings** — tall frame, low stylize, what to keep out (`--ar 9:16 --stylize 100 --no ...` in Midjourney; natural language elsewhere).

Tip from the author: with a reference image, use it as Style Reference; if the background leaks, lower `--sw` to 50.

## Animation prompt anatomy — 5 parts

1. **Camera and ground** — locked off, side view, pure white #FFFFFF, no floor line, no shadow, no scenery.
2. **Walking in place** — the invisible-treadmill phrase keeps the character centered, same size, full body in frame with equal space.
3. **The stride** — how it steps and what swings (free arm, object on hip, cape).
4. **Style motion** — drawings per second (ones/twos/threes or 12 fps), what lags one drawing (hair, jacket hem, coat) and what **must not change** (line, colors, shadows).
5. **The loop** — last frame = first, nothing else moves: no camera, no zoom, no cuts, no new objects, no text.

Format: image-to-video, 3:4, 4 seconds, first frame = last frame. Two full walk cycles (four for the fox trot).

## When it breaks — the author's 6 fixes

1. **Leaves the frame** → "walks in place, as if on an invisible treadmill, staying in the exact centre of the frame".
2. **Background turns grey / gains a floor** → "pure white #FFFFFF seamless background, no floor line, no shadow".
3. **Motion too smooth for the style** → "animated on threes, each pose held then snapped to the next".
4. **Style melts while walking** → "the outline and colours stay exactly the same".
5. **Facing the wrong way** → mirror the image before animating; asking the model to turn changes the character.
6. **Loop jumps** → same image as first and last frame; cut the clip where a step repeats.

## Template for your own style (author)

Image: `Full body strict side profile view at eye level, [your character] walking to the right mid-stride, [what the hands do], [the style: how the line, the fill and the shadows are made], palette of [three colours], whole figure in frame from head to feet, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, 3D`

Animation: `Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. [The character] walks to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size. [How it walks], two full walk cycles. [The style] animated [on ones, twos or threes], [what moves late], [what must stay the same]. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.`

---

# The 8 styles


Numbered 30–37 in this pack. Cover images: `../../images/2d-styles/`.

## 30. Anime cel — o visual anime pintado à mão dos anos 90

Linha fina e limpa de peso igual, dois tons por cor com sombras de borda dura, paleta pequena (creme, azul-ardósia, âmbar). Poucas cores, formas afiadas, nada macio. Movimento **on threes** (~8 desenhos/s): pose segura e salta pra próxima; cabelo e jaqueta chegam um desenho atrasados.

Prompt de imagem (Midjourney, do tutorial):
> Full body strict side profile view at eye level, a motorcycle courier woman in a cropped leather jacket and high boots walking to the right mid-stride, short messy hair, a helmet held under one arm, the other hand with long fingers adjusting her collar, 1990s hand-painted anime cel, thin clean black line, two-tone cel shading with hard-edged shadows, sharp facial planes, palette of cream white, slate blue and amber, slight cel paint texture, whole figure in frame from hair to boots, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, 3D, gradients

Prompt de animação (Seedance, do tutorial):
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The woman walks to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, her whole body always inside the frame with equal empty space above and below. Relaxed confident stride, two full walk cycles, her free arm swings, the helmet sways on her hip. 1990s hand-painted anime cel animation on threes, 8 drawings per second, each pose held then snapped to the next, hair bounces one drawing late, jacket hem flaps, flat cel colours and hard-edged shadows stay stable. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 31. Angular shapes — sem contorno nenhum

Personagem inteiro de formas chapadas e afiadas, sem outline em lugar nenhum, sombras como formas duras, uma silhueta triangular forte fazendo todo o trabalho, grão sutil dentro das formas. Paleta: preto-carvão, branco-osso, carmim fosco. Movimento **on threes, lento e pesado**: poses longas seguradas, salto pra próxima; o manto move como uma forma sólida única.

Prompt de imagem:
> Full body strict side profile view at eye level, a towering knight in a long cloak walking to the right mid-stride, tiny square head, massive tapering body, a tall shield held in one blocky fist, graphic action animation, no outlines, flat angular colour shapes, hard-edged shadow shapes, strong triangular silhouette, subtle grain texture inside the shapes, palette of charcoal black, bone white and dull crimson, whole figure in frame from helmet to feet, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, outlines, gradients, 3D

Prompt de animação:
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The tall knight marches to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, his whole body and shield always inside the frame with equal empty space above and below. Slow heavy march, two full walk cycles. Graphic action animation on threes, he snaps from one strong pose to the next with long holds, the cloak moves as one solid angular shape, the shield stays rigid, flat hard-edged shapes with no outlines, the grain texture stays inside the shapes. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 32. Flat cartoon — contorno grosso, cor gritante

Um contorno escuro grosso de peso igual em tudo, preenchimento chapado saturado sem gradiente nem textura, geometria simples e angular. Lê de longe. Paleta: verde-limão, vermelho quente, verde-azulado profundo. Movimento **on twos**, pose a pose com poses grandes seguradas e salto entre elas; contorno e cores nunca mudam.

Prompt de imagem:
> Full body strict side profile view at eye level, a stocky masked wrestler with a huge chest and tiny legs strutting to the right mid-stride, short cape swinging behind him, one fist raised with thick square fingers, flat vector TV cartoon, thick uniform dark outline, sharp angular geometric shapes, flat saturated colour fills with one hard shadow shape, palette of lime green, hot red and deep teal, no gradients, no texture, whole figure in frame from mask to boots, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, gradients, 3D

Prompt de animação:
> Locked-off static camera, side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The masked wrestler struts to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, his whole body always inside the frame with equal empty space above and below. Proud heavy strut, two full walk cycles, raised fist pumping once per step, chest bouncing, short cape flicking. Limited TV cartoon animation on twos, snappy pose to pose with big held poses, thick black outline and flat saturated colours stay exactly the same, no gradients. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 33. Comic line — graphic novel que se move

Tinta fina e precisa de peso igual, preenchimento chapado com um tom de sombra suave, proporções realistas, paleta contida (carvão, verde-azulado apagado) com **um** acento vermelho. Movimento **on twos**, liso e confiante; casaco longo balança um tempo atrás do corpo; linha de tinta estável.

Prompt de imagem:
> Full body strict side profile view at eye level, a street detective woman in a long trench coat with the collar up walking to the right mid-stride, short afro, round tinted glasses, one hand in her pocket, the other holding a paper coffee cup with slim fingers, modern adult animation in a graphic novel style, thin precise ink line of even weight, flat colour fills with one soft shadow tone, realistic proportions, palette of charcoal, muted teal and one red accent, whole figure in frame from hair to shoes, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, 3D, photo

Prompt de animação:
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The woman in the trench coat walks to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, her whole body always inside the frame with equal empty space above and below. Cool confident stride in heeled boots, two full walk cycles, one hand in her pocket, the coffee cup held level. Modern adult 2D animation on twos, the long coat sways with a slight delay, thin precise ink line and flat colours stay stable, the red glasses and red boots stay the only bright colour. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 34. Classic feature — o filme desenhado à mão

Linha quente marrom de lápis-tinta com peso variável, sombreamento suave de dois tons com um filete de luz quente nas costas, pelo desenhado como tufos soltos de linha. Paleta: laranja queimado, creme, marrom quente. Exemplo é animal (raposa), quadro `--ar 3:2`. Movimento **on ones e twos**, fluido, com squash & stretch leve; cauda segue com ação sobreposta; trote diagonal, quatro ciclos.

Prompt de imagem:
> Full body strict side profile view at eye level, a red fox trotting to the right mid-stride, tail level behind it, ears up, one front paw lifted with small dark claws, expressive brown eye, classic hand-drawn feature animation cel, thin warm brown pencil-ink line of varying weight, soft two-tone shading with one warm rim of light along the back, loose fur tufts drawn as line, palette of burnt orange, cream and warm brown, whole animal in frame from ears to paws, isolated on a pure white background, no ground, no shadow --ar 3:2 --stylize 100 --no background, scenery, text, shadow, 3D, photo

Prompt de animação:
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The red fox trots to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, its whole body and tail always inside the frame. Light diagonal trot, four full cycles, head bobbing gently, ears bouncing. Classic hand-drawn feature animation on ones and twos, fluid and soft, slight squash and stretch, the tail flows behind with overlapping action, warm brown line and soft two-tone shading stay stable. Seamless trot cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 35. Paper cutout — stop motion sem tesoura

Formas simples cortadas de papel grosso texturizado, bordas de tesoura levemente irregulares, camadas empilhadas com sombrinhas suaves entre elas, fibra do papel visível. Paleta: azul-noite, cinza pálido, laranja quente. Movimento **12 fps, escalonado**: peças chapadas separadas girando nas juntas, tremidinhas aleatórias de papel entre frames — o movimento travado é o que vende o estilo.

Prompt de imagem:
> Full body strict side profile view at eye level, a small child in star-patterned pajamas walking to the right mid-stride, holding a glowing paper lantern on a stick in one mitten-shaped hand, paper cutout stop-motion animation, simple shapes cut from thick textured paper, slightly uneven scissor edges, layered pieces with tiny soft drop shadows between the layers, visible paper fibre, palette of night blue, pale grey and warm orange, whole figure in frame from hair to slippers, isolated on a pure white background, no ground --ar 9:16 --stylize 100 --no background, scenery, text, 3D render, outlines

Prompt de animação:
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no scenery. The paper child walks to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, the whole figure and the lantern always inside the frame with equal empty space above and below. Small sleepy steps, two full walk cycles. Paper cutout stop-motion at 12 frames per second, the arms, legs and head are separate flat paper pieces that pivot at the joints, stepped jerky moves, tiny random paper shifts between frames, the lantern swings in steps and glows, small soft shadows only between the paper layers. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 36. Painterly — pincelada no lugar da linha

Sem contorno. Pinceladas chapadas e quadradas constroem a forma em planos de cor apagada, marcas de pincel visíveis, proporções alongadas. Paleta: rosa empoeirado, verde-oliva, cinza frio. Movimento **on twos**; as pinceladas deslocam um pouco a cada desenho, como se cada frame fosse repintado; cores apagadas constantes.

Prompt de imagem:
> Full body strict side profile view at eye level, a tired lanky young woman in an oversized hoodie and wide trousers walking to the right mid-stride, headphones around her neck, backpack on one shoulder, both hands pushed into the hoodie pocket, painterly 2D animation concept art, no outlines, flat angular brush strokes building the form in planes of colour, visible square brush marks, elongated proportions, palette of dusty rose, olive green and cool grey, soft overhead light, whole figure in frame from hair to sneakers, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, line art, 3D

Prompt de animação:
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The girl in the hoodie walks to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, her whole body always inside the frame with equal empty space above and below. Slouchy tired walk, two full walk cycles, hands in the hoodie pocket, head nodding slightly to her music, hair strands and earphone cable swinging. Painterly 2D animation on twos, no outlines, the flat square brush strokes shift a little on every drawing as if each frame was repainted, muted colours stay the same. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

## 37. Hand-drawn wobble — o curta indie

Contorno de tinta marrom escuro tremido, hachurinhas na roupa, cor apagada chapada sobre grão de papel seco. Imperfeito de propósito. Paleta: vermelho-tijolo, cinza-ardósia, ocre. Movimento **on twos, saltitante**; a linha treme e ferve a cada desenho; as coisinhas balançam (barriga, passarinho no gorro).

Prompt de imagem:
> Full body strict side profile view at eye level, an enormous lumberjack with a tiny head and a barrel body walking to the right mid-stride, plaid shirt, big belt, a small bird sitting on his wool cap, one long arm holding an axe over his shoulder with chunky knuckles, hand-drawn indie short film cartoon, wobbly dark brown ink outline, small hatching marks on the clothes, muted flat colours with dry paper grain, palette of brick red, slate grey and ochre, whole figure in frame from cap to boots, isolated on a pure white background, no ground, no shadow --ar 9:16 --stylize 100 --no background, scenery, text, shadow, gradients, 3D

Prompt de animação:
> Locked-off static camera, strict side view, pure white #FFFFFF seamless background, no floor line, no shadow, no scenery. The round lumberjack walks to the right in place, as if on an invisible treadmill, staying in the exact centre of the frame at the same size, his whole body, the axe and the bird always inside the frame with equal empty space above and below. Bouncy waddle on thin legs with quick small steps, two full walk cycles, the belly jiggles, the axe rests on his shoulder, the little bird bobs on his cap. Hand-drawn indie cartoon animation on twos, the dark ink outline wobbles and boils slightly on every drawing, muted flat colours with paper grain stay the same. Seamless walk cycle loop, the last frame matches the first frame exactly. No camera movement, no zoom, no cuts, no new objects, no text.

---

## Congruence — locked character and style standard

For any series with the same character:

1. **Approved character = locked standard.** Outfit, colors, proportions, line and background of the approved video do not change in later scenes. No "improving" the drawing on your own.
2. **Every new scene starts from the reference**: extract a clean frame from the approved video and pass it as reference image in every generation, with the locked character description in the prompt ("same character, same drawing style, plain white background, no scenery" — or the approved standard's background).
3. **Same description word for word** in every scene of the series; only the scene action changes. Changing an adjective changes the drawing.
4. **Congruence check before delivering**: contact sheet comparing scene by scene against the reference — character, outfit, palette, line, background. If a scene drifts, regenerate that scene.
5. Background/scenery only if the approved standard has it or the user asks. White standard = white in every scene.

## Fight scenes — choreography

### Exchange structure (each blow is a complete sentence)
1. **Anticipation** — the attacker visibly prepares (pulls the fist back, crouches, charges energy). Without anticipation, a blow is born from nothing and has no weight.
2. **Fast action** — the blow travels in few frames, with **smear** (stretched/blurred limb) and **speed lines**. Slow = weak.
3. **Impact** — impact frame: flash, spark, **hit-stop** (2-4 frame freeze on contact), short camera shake, debris flies.
4. **Reaction** — the one hit shows it: head turns, body folds, pushed back, slides through dust. A blow with no reaction never happened.
5. **Recovery/breath** — half a second of readability before the next exchange. Fight without breath becomes an unreadable blur.

### Readability
- **Clear geography**: each fighter owns a side of the frame and keeps it; switching sides only with visible movement. Camera on the same side of the axis (180-degree rule).
- **Readable silhouette**: attack and defense poses distinct and recognizable from far; no two bodies tangled with unclear ownership.
- **One blow in focus at a time**: fast exchanges only after establishing; crowds/clones attack in readable waves, not all at once.
- **Escalation**: simple hand-to-hand → technique → signature technique → final clash. Each scene climbs a step; never spend the biggest blow first.
- **Visible accumulated damage**: torn clothes, dirt, heavy breathing, posture drops. The fight leaves a mark.

### Camera and rhythm
- Alternate wide shot (geography) → close on impact (weight) → face reaction (emotion). Cut on impact, never mid-motion.
- **Short slow motion** only on the decisive blow; rest in fast real time. Camera follows the attacker (pan/zoom-in on approach).
- Sound matches the frame: whoosh on travel, dry impact on contact, half-second silence before the final blow.

### Fight prompt
Describe the whole exchange in one scene, not just "fighting": who attacks, with what, who blocks/dodges, where it lands, reaction and consequence. Working vocabulary: "wind-up anticipation, smear frames, speed lines, impact frame with flash and debris, hit-stop freeze on contact, camera shake on impact, opponent knocked back sliding through dust, dynamic low angle, fast cuts". Keep character reference + locked description (congruence above) and the fight's fixed scenery. Every effect needs a visible cause in the scene, and techniques travel from attacker to target along the fight axis.

### Check before delivering
Contact sheet read as a story: can you tell who hit, where it landed and what happened next, from the frames alone? If not, the scene failed — regenerate with the exchange described blow by blow.

## Rules when using this skill

- New character per request: change only character + hands + palette, keep the style structure. Never name a show/studio in the prompt.
- Deliver a loop checked by frames (contact sheet), full body in frame, seamless loop.
- Video is always **generated** (frame-by-frame redraw); code puppets are not a substitute unless explicitly requested.
- Credit: original method and prompts by @tudormorari.ai; cover examples are from the author's tutorial.
