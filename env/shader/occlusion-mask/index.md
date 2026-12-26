---
layout: docs
title: Occlusion Mask
last_modified_at: 2026-12-26
published: true
---

# Occlusion Mask

> **New in v2.3.0.**

![OcclusionMask](../occlusion-mask/OcclusionMask.png)

**See characters behind walls.** When scenery hides a character, the hidden part stays readable: a coloured silhouette, a line around it, and optionally the wall itself opens so the real character shows through.

Made for top-down, isometric and third-person games where a wall, a pillar or a tree regularly comes between the camera and the player.

- **Characters can use any shader.** They are marked with a component or a layer, nothing is changed on their materials
- **Line and Fill work over any scenery**, whatever its shader
- **Holes** open the scenery itself, on materials that use ZLZ Env Shader
- **Groups** give each kind of character its own look, for example blue for the player and red for enemies
- **Every setting lives on the Renderer Feature**, so it is set once and works in every scene
- **Always on, or switched from game code** with a fade in and a fade out
- Supports Orthographic cameras

## Showcase Occlusion Mask
{% include video.html src="/env/shader/occlusion-mask/OcclusionMask_Showcase.mp4" %}

---

## Concept : Three Effects, One Mask

The feature draws up to three things where a character is behind scenery. Each group switches them on and off separately, so they can be combined freely.

| Effect | What you see | Works on |
|---|---|---|
| **Fill** | The hidden part of the character painted in one colour | Any scenery, any shader |
| **Line** | An outline around the hidden part | Any scenery, any shader |
| **Holes** | The scenery opens in the shape of the character, and the real character shows through | Materials using ZLZ Env Shader with **Occlusion Mask** switched on |

Typical combinations :

- **Fill + Line, no Holes** : a clean coloured silhouette. The cheapest option, and it needs nothing on the scenery
- **Holes + Line** : the real character is visible through the wall, with a line that keeps its shape readable
- **Holes + a half transparent Fill** : the character shows through, tinted with the group colour

A part of the character that is not hidden is left completely alone.

---

## Setup

### 1. Renderer Feature

**`ZLZ Env Occlusion Mask`** is installed together with the other ZLZ Env features, on every Quality Level, and is switched on from the start. If it was removed, the **Occlusion Mask** section of the Dashboard shows an `Install Occlusion Mask Feature` button. `Open Settings` in the same section selects the URP Renderer that holds the settings.

With no marked character in view the feature draws nothing and costs nothing.

### 2. Mark the characters

There are two ways, and they can be mixed. Pick whichever fits how your project is organised.

| | **Component** | **Layers** |
|---|---|---|
| **How** | Add **`ZLZ_Env Occlusion Target`** to the root of the character and pick a **Group** | Tick the layers in the group's **Layers** field on the Renderer Feature |
| **Fits** | Prefabs, and projects where layers are already used for something else | Projects that already keep characters and enemies on their own layers |
| **Per character switch** | Enable or disable the component | Move the object to another layer |

The component is found at `Add Component > ZLZ > Environment Shader > ZLZ_Env Occlusion Target`. It covers every mesh below the object it sits on, and it travels with the Prefab.

### 3. Scenery that should open (Holes only)

![Material_OcclusionMask](../occlusion-mask/Material_OcclusionMask.png)

On each scenery material that should open, turn on **Occlusion Mask** in the Features grid. There is no section to tune in the material : how much it opens is set per group on the Renderer Feature.

Skip this step if you only want Fill and Line.

> Turn it on only on the materials that really hide characters, such as walls, pillars and roofs. Every material that has it on does a little extra work per pixel, so a floor or a distant backdrop gains nothing from it.

### 4. Scenery that should never count (optional)

Low steps, stairs or a ledge the character stands behind can trigger a line or a fill where you do not want one. Add **`ZLZ_Env Occlusion Ignore`** to that object, or to a parent, and no line and no fill appear where its meshes are in front. It works with any shader.

---

## Parameters : Renderer Feature

![RenderFeature_OcclusionMask](../occlusion-mask/RenderFeature_OcclusionMask.png)

Open the URP Renderer asset and find **ZLZ Env Occlusion Mask**.

### Activation

- **Activation** (default `Always`)
    - ***Always* :** the effect works all the time
    - ***By Script* :** the effect is hidden when the game starts, until a script calls `ZLZ_EnvOcclusion.Show()`. Outside Play Mode it is shown, so the look can be tuned
- **Fade Settings** (By Script only) : the asset holding the duration and curve of the fade in and the fade out. `New` creates one next to the renderer. Left empty, the fade takes a quarter of a second and is eased
- **Test** (By Script only) : `Show` and `Hide` play the fade in the Game view, in Edit Mode and in Play Mode. They are a preview and are not saved

### Groups

One entry per kind of character, up to `8`. The package starts with **Character** and **Enemy**. Where two groups overlap on screen, the later entry wins.

- **Name** : the name a `ZLZ_Env Occlusion Target` picks in its Group dropdown
- **Enabled** : switches the whole group off without deleting it
- **Layers** : optional. Everything on these layers joins the group without a component
- **Hole Amount** (`0–1`, default `0.5`) : how much of the scenery opens in front of a hidden member. `0` = no holes, `0.5` = every second pixel, `0.75` = three pixels in four, `1` = fully open
- **Outline** : draws the line around the hidden part
- **Outline Color** : the line colour. Alpha is its opacity
- **Outline Width** (`1–4`, default `2`) : the line width in pixels
- **Fill** : colours the hidden part
- **Fill Color** : the silhouette colour. Alpha is its opacity : `1` = solid silhouette, `0.5` = mixed with what shows through the holes

> **Hole Amount and Fill alpha work against each other.** A solid Fill covers the character that the holes reveal. If you want to see the real character, lower the Fill alpha or switch Fill off. If you want a flat silhouette, Hole Amount can stay at `0`.

> Holes are a dot pattern, not real transparency. A lower Hole Amount keeps more of the wall and reads as a soft see-through. A higher one shows more of the character, and the dots are easier to notice up close. Anti-aliasing such as TAA softens the pattern.

### Shared settings

- **Depth Bias** (default `0.3`) : the scenery has to be at least this many metres nearer to the camera than the character before it counts as hiding it. This stops a floor or a wall the character is touching from opening or drawing a line. Raise it if the effect appears around the feet, lower it if thin cover close to the character is being skipped
- **Downsample** (`1–4`, default `1`) : the resolution divider of the mask. `1` = screen resolution. `2` = half, which is cheaper and makes the edges one pixel coarser
- **Scene View** (default off) : also shows the effect in the Scene view. Off keeps scene editing undisturbed

> **Each Quality Level has its own URP Renderer**, and each renderer keeps its own copy of these settings. A colour changed on one tier does not change the others.

---

## Fade Settings

![FadeSettings_OcclusionMask](../occlusion-mask/FadeSettings_OcclusionMask.png)

Used when Activation is By Script. Create the asset with the `New` button on the Renderer Feature, or from `Create > ZLZ > FX Settings > Env Occlusion Fade Settings`.

- **Fade In Duration** (default `0.25`) : seconds
- **Fade In Curve** : the strength over the fade in, from `0` to `1`
- **Fade Out Duration** (default `0.25`) : seconds
- **Fade Out Curve** : the strength over the fade out, from `1` to `0`

Holes, line and fill fade together. One asset can be shared by every renderer.

---

## Scripting

Set **Activation** to `By Script` on the Renderer Feature, add `using ZLZ.EnvironmentShader;`, then call :

```csharp
// Fade in and out (uses the Fade Settings)
ZLZ_EnvOcclusion.Show();
ZLZ_EnvOcclusion.Hide();
ZLZ_EnvOcclusion.SetShown(true);

// No fade
ZLZ_EnvOcclusion.Show(instant: true);
ZLZ_EnvOcclusion.Hide(instant: true);

// Check state
bool shown  = ZLZ_EnvOcclusion.IsShown;
bool fading = ZLZ_EnvOcclusion.IsFading;
```

The calls are global : they switch the effect for every group at once. The fade runs on real time, so it also plays while the game is paused with `Time.timeScale = 0`. While hidden, nothing is drawn.

> With By Script the effect starts **hidden**. If it should be visible from the first frame, call `ZLZ_EnvOcclusion.Show(instant: true)` when the scene starts. With Activation set to `Always`, these calls are ignored.

### Example : show it only while the player is indoors

```csharp
void OnTriggerEnter(Collider other)
{
    if (other.CompareTag("Player")) ZLZ_EnvOcclusion.Show();
}

void OnTriggerExit(Collider other)
{
    if (other.CompareTag("Player")) ZLZ_EnvOcclusion.Hide();
}
```

### Switching one character

Enable or disable its `ZLZ_Env Occlusion Target`. This works with both Activation modes.

```csharp
enemy.GetComponent<ZLZ_EnvOcclusionTarget>().enabled = false;   // this enemy is no longer revealed
```

### Characters that change at runtime

The component collects the meshes below it when it is enabled. After adding or removing meshes under the character, such as equipping a weapon or swapping an outfit, call :

```csharp
character.GetComponent<ZLZ_EnvOcclusionTarget>().Refresh();
```

---

## Demo Scene

`ZLZ_Env_Demo_OcclusionMask` shows two groups behind walls. Press **Space** in Play Mode to show and hide the effect with its fade.

The scene uses a small demo script, `ZLZ_EnvOcclusionDemo`, which switches the Renderer Feature to By Script while it runs and puts the original value back afterwards. In your own game, set Activation on the Renderer Feature instead.

---

## Limits

- **Holes need the material's own switch.** Scenery without **Occlusion Mask** turned on does not open. Line and Fill still appear over it
- **Holes need ZLZ Env Shader on the scenery.** Scenery using another shader gets Line and Fill only
- **A character that uses ZLZ Env Shader should leave Occlusion Mask off on its own materials.** With it on, the character opens for the characters standing behind it
- **Transparent character materials are skipped.** Transparent helpers such as a contact shadow quad or an aura stay out, so they do not add their shape to the silhouette
- **Alpha-clipped character parts use the full shape of their mesh.** A cut-out card, such as hair or a skirt drawn on a flat quad, is seen as the whole quad and not as the clipped picture
- **Shadows are not opened.** A wall with holes still casts its full shadow
- **Baked Occlusion Culling can remove a fully hidden character before it is drawn**, and then there is nothing to see through the holes. If you use baked Occlusion Culling together with Holes, turn off **Dynamic Occlusion** on the character's renderers
- **Only the main view shows the effect.** Cameras that render into a Render Texture, such as a minimap or a portrait, and Overlay cameras of a camera stack keep solid scenery
- **VR is not supported.** The feature stays off for XR cameras
