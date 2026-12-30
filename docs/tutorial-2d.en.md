# 2D Workshop guide

One transparent PNG in, a pet that walks, gestures and throws particles out. Work through the tabs left to right and save on every page.

[中文版 →](tutorial-2d.md)

> **Where to find it**: Right-click the pet → radial menu → 2D Workshop (window title "Pet Workshop")

[← Back to download page](../README.en.md) · Website tutorial: https://pet.stormyz.cn/tutorials/2d

![Workshop interface](../images/workshop-2d.png)

## Before you start

Prepare a transparent PNG body image. Add a closed-eye and an open-mouth image if you want blinking and talking. Split arms, hair and tail into separate images if they must move independently. Duplicating the built-in cat template is the quickest way to learn the flow.

## Interface regions

| Region | What it is |
| --- | --- |
| ① Title bar | Window name on the left, Pin / Minimize / Maximize / Close on the right. Pin the window before comparing screenshots. |
| ② Seven tabs | Model · Bones · Animation · Effects · Events · Dance · Clips, ordered the way you build a pet. |
| ③ Tool row | Model tab only: Import model / Export current model / Action settings (which idle actions the pet may perform on the desktop). |
| ④ Stage preview | Always on the left. Top bar has − + 100% zoom; the Animation tab adds Rotate (R) / Move (P) / Scale (S) handles. The checkerboard marks transparency. |
| ⑤ Right inspector | Swaps content per tab and scrolls. If you cannot find a setting, scroll this column first. |
| ⑥ Main button | The purple Save Pet button writes the page to disk and applies it to the desktop pet immediately. |
| ⑦ Status line | The grey line at the bottom reports what just happened, including errors. Read it first when something fails. |

## Steps

### 1. Model: give the pet a body

Load the artwork, name the pet and pick a walk style, or the animation will look like sliding.

![Model: give the pet a body](../images/guide/2d-1-model.webp)

- Choose Import model and pick a transparent PNG. Existing pets load from the drop-down with Edit selected.
- Set the pet name (it appears on the desktop, in the store and on share cards) and choose Pet type / Walk style; keep Auto when unsure.
- Open Action settings to tick the idle actions the pet may perform on its own (sleep, yawn, stretch).
- Press Save pet and wait for the status line to confirm.

**Check when done**: The full character shows in the preview, the save is confirmed, and the desktop pet uses the new artwork.

### 2. Bones: place the 16 anchors

Anchors define where the pet stands, looks and opens its mouth; walking and mouse tracking depend on them.

![Bones: place the 16 anchors](../images/guide/2d-2-bones.webp)

- Drag the coloured dots: centre line is head pivot · nose · mouth · body · waist · tail root · ground, with paired eye / shoulder / hand / wrist / foot anchors.
- Fine-tune a selected anchor with the arrow keys (1 px), and press Alt to show or hide that part’s white pivot.
- If the cut-out edge keeps background colour, tune Tolerance and Feather, then press Re-cut.
- For blinking and talking pick a Facing first, then import the closed-eye and open-mouth images, align the mouth anchor and set their sizes.

**Check when done**: Feet sit on the floor, eye and mouth anchors match the face, and sprites stay aligned when you switch facing.

### 3. Animation: actions and keyframes

An action is what the pet does; keyframes decide how it moves.

![Animation: actions and keyframes](../images/guide/2d-3-animation.webp)

- Pick a built-in action on the left, start from an action template, or press New to create your own.
- Use Rotate (R) / Move (P) / Scale (S) in the preview and drag bones into a pose.
- Put the playhead at the start and press Add frame, move to the next time, pose again, add another frame, then press Play to check the blend.
- On the right set Loop and Daily random with weight and cooldown (how often the pet performs it unprompted), or bind it as a dance or to an effect.

**Check when done**: Keyframe diamonds appear on the timeline and playback runs the whole action without jumps.

### 4. Effects: particles and sound

This page supplies the sparkle: particles plus audio make an action feel alive.

![Effects: particles and sound](../images/guide/2d-4-effects.webp)

- Pick a built-in effect on the left (names starting with Shared work for every pet) or create your own.
- On the right tune particle shape, motion, count, colour and bind position (center / mouth / feet / screen / corners).
- Press Preview effect; press Save shared effect to reuse it on other pets.
- For sound use the audio row: choose a WAV / OGG / MP3, then set volume (dB), pitch and sound cooldown.

**Check when done**: Preview reproduces both particles and audio, and settings survive switching tabs.

### 5. Events: when the pet acts on its own

Events connect a trigger to a reaction so the pet reacts on the desktop.

![Events: when the pet acts on its own](../images/guide/2d-5-events.webp)

- Press New in the event list; an empty list only means this pet has no events yet.
- Pick an event type (click, double click, drag, key, weather, volume threshold, dropped file, launch, live comment, daily, random time window, note, alarm, reminder…), fill match value / threshold / comment keyword, then cap the rate with chance and cooldown.
- Under Then run, tick what happens: floating bubble text, effect, action, sound.
- Save and trigger it once on the real desktop.

**Check when done**: The configured bubble, effect, action and sound all fire when the trigger occurs.

### 6. Dance: a dance is a chain of actions

Dances are what the stage and live mode use.

![Dance: a dance is a chain of actions](../images/guide/2d-6-dance.webp)

- Choose Create dance from action as the source and name the dance.
- Add actions to the binding list and press Preview dance while you build it.
- Press Set as current dance, then save so the performance can select it.
- For finer choreography use video pose extraction or import a pose JSON.

**Check when done**: The preview plays the whole dance and the list marks it as the current dance.

### 7. Clips: assemble a show

Lay actions, expressions, effects and audio on one timeline to produce a finished routine.

![Clips: assemble a show](../images/guide/2d-7-clips.webp)

- Switch the library to Actions / Hair / Expressions / Audio and drag entries onto the matching track, or click to insert at the playhead.
- Select a clip on the timeline to edit start, duration, loop, easing, effect, expression and strength.
- Press Play for a full preview; adjusting strength during playback records keyframes.
- Press Save pet when happy, or Export action to reuse the routine elsewhere.

**Check when done**: All five tracks (body, braid, expression, effects, audio) carry clips and the routine plays through smoothly.

## Messages and fixes

### Please import a main image.

Why: No body image on the Model tab yet.  Fix: Import a transparent PNG as the body.

### Please import the front image first…

Why: Four-view pets need a front image before other facings.  Fix: Import the front image, then add the other directions.

### Save the new pet on the Model tab first…

Why: Physics belong to a saved pet.  Fix: Press Save pet, then apply.

### Some generated actions have no keyframes.

Why: The action is produced by code.  Fix: Press Edit action, then add keyframes.

### Re-cut done.

Why: Background removal was re-run.  Fix: Zoom in and check the edges; tune tolerance and feather if needed.

## Common pitfalls

Some built-in actions are generated by code, so they open without draggable keyframes. Press Edit action first and make sure the timeline has the track you intend to edit. The status line at the bottom of the window is always the first place to look when something fails.

---

Download the client: https://github.com/firstleave/nuonuo-mochi/releases/latest
