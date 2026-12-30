# Stage Workshop guide

Give the pet a performance stage: lights, smoke, props, fireworks, spectrum and projection across nine tabs.

[中文版 →](tutorial-stage.md)

> **Where to find it**: Right-click the pet → radial menu → Stage Workshop (window title "Stage Workshop")

[← Back to download page](../README.en.md) · Website tutorial: https://pet.stormyz.cn/tutorials/stage

![Workshop interface](../images/workshop-stage.png)

## Before you start

Lights, props and fireworks ship with the workshop. Prepare PNG images if you want a custom backdrop or floor photo, and pick music with a clear beat to test the reactive lights.

## Interface regions

| Region | What it is |
| --- | --- |
| ① Toolbar | Fullscreen toggle, stage drop-down (current / unsaved stage), New stage, Import .stage, Export .stage, Save and apply, Save as new stage, Restore built-in stage, Delete stage; then Pin / Minimize / Maximize / Close. |
| ② Nine tabs | Stage · Audience and projection · Smoke · Lights · Props · Fireworks · Falling and bubbles · Beams and ripples · Spectrum. |
| ③ Stage preview | The large view on the left is what you get; props and lights can be dragged directly on it. |
| ④ Right inspector | Changes per tab and is very long — scroll to the end before concluding a feature is missing. |

## Steps

### 1. Stage: build the base

The stage page sets backdrop, floor and palette, which everything else sits on.

![Stage: build the base](../images/guide/stage-1-main.webp)

- Choose fullscreen or desktop mode first — each keeps its own stage configuration.
- Press New stage and name it, or start from a venue template.
- For your own look import a backdrop image and a floor photo, then tune backdrop opacity, floor opacity and floor perspective.
- Choose the blank stage template when you want to pick Base colour and Floor colour yourself.

**Check when done**: A complete stage shows in the preview with room left for the pet in the centre.

### 2. Audience and projection: set the viewing feel

This page decides what the audience sees: projection, palette, camera and render quality.

![Audience and projection: set the viewing feel](../images/guide/stage-2-screen.webp)

- Enable the audience and the live pet projection, then tune projection size, screen spacing and height.
- Set stage palette and camera movement; the centre screen can follow the live stream (live edition).
- Before recording or screenshots, set effect quality to High for a cleaner image.
- The same page also governs light count, brightness, smoke density and glow-stick density.

**Check when done**: Audience, projection and palette look right and the centre of the stage stays clear.

### 3. Smoke / Falling / Beams: one emitter pattern, three tabs

All three tabs work identically, so learning one covers all.

![Smoke / Falling / Beams: one emitter pattern, three tabs](../images/guide/stage-3-smoke.webp)

- Click an + effect button (smoke glow, petals or snow, laser or ripples) to add an object.
- Select it in the object drop-down, press Preview, and use Duplicate to clone it nearby — fastest way to build symmetric rows.
- Tune enable, draw in front of pet, trigger mode, start and end colour, position X / Y, width, height, angle, spread, density, opacity, duration and interval.
- Each stage allows at most 24 effects and 24 props; beyond that the workshop warns that the limit is reached.

**Check when done**: All three tabs render their effects in the preview and animate with the beat.

### 4. Lights: the biggest and most important page

Lights decide whether the stage looks clean — add few first.

![Lights: the biggest and most important page](../images/guide/stage-4-light.webp)

- Press Add light and choose a fixture type: top spot, uplight, floor strip, fan laser, smoke glow, beat halo, truss, speaker, LED screen, riser, curtain or glow ring.
- Fast path: apply a combination style (cross X, symmetric fan, ring focus, floor wall, rectangular sweep, chasing run).
- Then refine a single light: base colour, target X / Y, beam width, intensity, reactive source (bass / mid / treble / beat), high-energy colour, colour shift, brightness swing and body / target movement.
- Select group to move several lights together; ungroup when done.

**Check when done**: The centre is lit without glare and lights visibly react to the beat.

### 5. Props: fill the scene

Props sell the concert feel: speakers, trusses, curtains, risers.

![Props: fill the scene](../images/guide/stage-5-props.webp)

- Press Add prop, choose the prop type, then set size and angle.
- For your own artwork use Import image prop and drag it in the preview, tuning image size and rotation.
- Props share the 24-object limit with lights; delete what you do not use.

**Check when done**: Props sit at the sides or back of the stage without covering the pet.

### 6. Fireworks and spectrum: the finishing touches

Fireworks give atmosphere, the spectrum proves the music is driving the scene.

![Fireworks and spectrum: the finishing touches](../images/guide/stage-6-firework.webp)

- On the fireworks page enable the master Play fireworks switch, then set interval and size.
- Add emitters (+ flame jet, + golden waterfall, + launching firework) whose parameters match the smoke page: the master switch decides whether to fire, the emitters decide what and where.
- On the spectrum page pick a shape (row, ring, outward fan, inward fan, box, off) and set base colour, peak colour and colour shift.

**Check when done**: The spectrum jumps with the music and fireworks appear steadily at your interval.

### 7. Apply, export and restore

Saving only stores the file; applying is what shows it during a performance.

![Apply, export and restore](../images/guide/stage-7-spectrum.webp)

- Press Save and apply so performances use this stage; use Save as new stage to keep a copy.
- Export .stage for backup or sharing; import someone else’s file, check the preview, then apply.
- Use Restore built-in stage to return a stage to its factory layout.
- After applying, run one real performance and check lights, smoke, spectrum and pet position.

**Check when done**: The desktop performance uses your stage, and an exported .stage reimports correctly.

## Messages and fixes

### Stage builds respond to simulated beats but not music.

Why: No audio reaching the client, or the custom stage is not applied.  Fix: Confirm music is playing and the pet is performing, then apply the edited stage.

### Each stage allows 24 effects / props.

Why: Object limit reached.  Fix: Delete unused objects and add again.

### Invalid or unsupported stage file.

Why: The .stage was exported by a newer version.  Fix: Export with the same version, or Restore built-in stage.

### Nothing changes after Save.

Why: Saving stores the file but does not apply it.  Fix: Press Save and apply.

## Common pitfalls

If simulated beats work but a real performance does not react, confirm music is playing, the pet is performing, and the applied stage is the custom one you edited. Files from a newer version report an invalid or unsupported stage file — export with the same version or restore the built-in stage.

---

Download the client: https://github.com/firstleave/nuonuo-mochi/releases/latest
