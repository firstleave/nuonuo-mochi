# 3D Workshop guide

Import a rigged model, get it standing correctly on the desktop, then add clips, sequences and effects.

[中文版 →](tutorial-3d.md)

> **Where to find it**: Right-click the pet → radial menu → 3D Workshop (window title "3D Pet Workshop")

[← Back to download page](../README.en.md) · Website tutorial: https://pet.stormyz.cn/tutorials/3d

![Workshop interface](../images/workshop-3d.png)

## Before you start

Prepare an FBX / GLB / glTF with textures, bones and skin weights (OBJ is static only). If you have no clips, the workshop can generate the missing ones; external animations from Mixamo work after you align bone names on the Mapping page.

## Interface regions

| Region | What it is |
| --- | --- |
| ① Section rail | Six entries: Model · Animation · Bind… · Mapping · Sequence · Effects. The highlighted entry is the current section. |
| ② 3D preview | Left-drag to orbit, middle-drag to pan, wheel to zoom; Hide bones collapses the skeleton overlay. |
| ③ Right inspector | The title follows the section (Model and files / Animation clips / Bone transform / Actions and comments / Bone mapping / Sequence / Effects and sound); every parameter lives here. |
| ④ Main buttons | Save stores without switching; Save and enable stores and swaps the desktop pet immediately. |
| ⑤ Status line | Progress and errors, for example "Exporting GLB model…" or "Pet saved.". |
| Note: Bind… is two pages | The first click opens Bone transform, the next click moves on to Actions and comments. Read the inspector title to know where you are. |

## Steps

### 1. Model and files: import and align

Wrong scale, facing or ground contact makes every later animation look off.

![Model and files: import and align](../images/guide/3d-1-model.webp)

- Choose New 3D pet or Import .pet package and pick an FBX / GLB / glTF file.
- Use Reset preview angle to inspect textures, then adjust Model front facing (°), Model vertical offset (px) and the separate desktop size so the character faces you with feet on the floor.
- If you need mouth expressions, use Auto mouth (detect or force) and tune size and colours, then Preview open mouth.
- Press Save and enable.

**Check when done**: Textures look right, the model stands upright facing forward, and the desktop already shows the 3D pet.

### 2. Animation clips: prepare the actions

Clips are the unit you preview, edit and bind.

![Animation clips: prepare the actions](../images/guide/3d-2-animation.webp)

- Import a clip, or copy an embedded model animation for editing.
- When you have nothing yet, Generate missing actions fills in idle and walk; New blank animation starts from scratch.
- Select a clip, then set playback speed, start / end time and loop on the right, and preview it.
- Mark important clips as performance dances so the stage can use them.

**Check when done**: The clip list holds the idle, walk and other actions you need, and each one previews correctly.

### 3. Bone transform: fix arms and angles

Generated actions often leave arms glued to the body; this page fixes that.

![Bone transform: fix arms and angles](../images/guide/3d-3-bones.webp)

- Click a bone in the preview to select it and drag its rotation handle; drag empty space to orbit, wheel to zoom.
- Enable character-level angle correction to write handle edits into every action at once, or apply to the current clip only.
- When arms hug the torso, set left / right upper-arm abduction, then press Regenerate automatic actions.
- After changing mappings, always Update generated automatic actions before saving.

**Check when done**: Arms clear the torso and idle or walk clips no longer intersect the body.

### 4. Actions and comments: decide when it plays

Bindings decide which situation plays a clip.

![Actions and comments: decide when it plays](../images/guide/3d-4-bind.webp)

- Select a clip as the binding target.
- Pick a desktop action (idle, walk, typing, drag…) and press Bind to selected action.
- For comment triggers, type a keyword and press Bind comment keyword; once the live bridge is connected, matching comments play the clip.
- To hang the pet on a screen edge, use the 3D edge preview, choose a side and Edit edge pose for that side.

**Check when done**: The desktop plays your clip when the bound action happens or a matching comment arrives.

### 5. Bone mapping: align external animations

When an imported animation uses different bone names, fix it here.

![Bone mapping: align external animations](../images/guide/3d-5-mapping.webp)

- Use Search target bone to find the model’s bone names, copying them if needed.
- Map every required part (head, hands, feet, spine…). For bulk alignment use Advanced import override (source = target, one line each).
- Press Reset bone binding to start over if the table gets messy.
- If importing reports that no model bones matched, come back here and complete the mapping.

**Check when done**: After mapping, importing the animation succeeds and the correct parts move.

### 6. Sequence: chain clips into a routine

Sequences turn separate clips into one complete performance.

![Sequence: chain clips into a routine](../images/guide/3d-6-sequence.webp)

- Select clips under Available actions and press Add selected action; the right side shows the play order.
- Reorder with Move up / Move down / Remove, and set speed, one-shot duration (0 uses clip speed) and repeat count, then Update selected clip settings.
- Name the sequence, press New sequence, then Generate or update sequence clip.
- The result appears in the clip list, ready to mark as a performance dance or bind to comments.

**Check when done**: A clip named after your sequence appears in the list and plays the clips in your order.

### 7. Effects and sound: attach to clips

Effects and audio must hang on a clip so they appear with the motion.

![Effects and sound: attach to clips](../images/guide/3d-7-effects.webp)

- Import 3D effects and sounds first.
- Go back to Animation clips and select the target clip, then return here.
- Fill Anchor bone (empty follows the model) or press Use selected bone as anchor, set duration, then Bind selected asset at playhead.
- Use Delete selected binding to clear a wrong binding, and Preview selected asset to check it first.

**Check when done**: Playing the clip shows the effect at the right spot with its sound, and other clips stay unaffected.

## Messages and fixes

### The current model has no bones.

Why: The mesh is static.  Fix: Add a skeleton in Blender or Mixamo and export with skinning.

### The file contains animation but no matching bones.

Why: Animation bone names differ from the model.  Fix: Align names on the Mapping page or use the advanced override list.

### Bone mapping changed. Update generated actions…

Why: Existing automatic actions are stale.  Fix: Press Update generated automatic actions, then save and enable.

### Select an animation clip and an effect or sound first.

Why: The Effects page has no target clip.  Fix: Pick a clip on Animation clips, then bind.

### Anchor bone not found.

Why: The anchor bone name is misspelled.  Fix: Use Use selected bone as anchor, or check the bone list.

## Common pitfalls

If the model shows but imported clips do nothing, confirm skin weights and check that animation tracks match bone names. Floating feet usually mean the model offset or root motion needs fixing. "Anchor bone not found" simply means the anchor name is misspelled — Use selected bone as anchor is the safe path.

---

Download the client: https://github.com/firstleave/nuonuo-mochi/releases/latest
