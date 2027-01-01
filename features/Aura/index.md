---
layout: docs
title: Aura FX Runtime
last_modified_at: 2027-01-01
---

## Aura FX Runtime

![Aura](../Aura/Aura.webp)

A glow with rising flames around the characters you choose. With five characters on screen, only the ones that play an aura get one, and each of them can have its own colors, flame shape and size.

{% include youtube-loop.html id="fytUTTs_RzM" %}

---

### Demo Aura Runtime
![Demo_Aura](../Aura/Demo_Aura.webp)

---

### Overview

- Pick the characters by script, Animation Event, Timeline or UI Button
- Fade In, Loop and Fade Out are driven by Animation Curves in a Settings asset
- No extra camera, no Canvas and no layer setup
- Sizes are set in metres, so the aura looks the same at every resolution, aspect ratio and camera distance
- The aura follows the character and its animation, and is hidden behind walls and other objects in front of the character
- Drawn before post-processing, so Bloom picks it up
- Costs nothing while no character is playing an aura

---

### Auto Setup

Done in a single step, just click **Setup VFX Features** in the Character Dashboard.

![Aura_Dashboard](../Aura/Aura_Dashboard.webp)

Setup adds the **ZLZ Character Aura** Renderer Feature to the URP Renderer and puts a default **Aura Settings** asset in the **Aura** field.

![Aura_Character_VFX](../Aura/Aura_Character_VFX.webp)

In the **Character Dashboard**, open **ZLZ VFX Features** and use the **Aura** row:

- **Aura :** The Aura Settings asset this character uses. With an empty field the character has no aura
- **Preview :** Shows the aura in the Scene and Game views without entering Play Mode. Edits to the Settings asset show up at once, and nothing is saved to the scene or the prefab
- **Preview Fade :** Appears while Preview is on. Drag it to check the fade by hand *(0 = start of Fade In / 1 = fully shown)*
- **Play / Stop :** Replaces Preview in Play Mode

> Added a weapon or an accessory to the character after Setup? The Dashboard shows a warning on **ZLZ VFX Features**. Click **Setup VFX Features** again so the new mesh gets the aura too.

---

### Usage

The look of an aura lives in an **Aura Settings** asset. Characters that share one asset share one look. Give a character a different asset and it gets a different aura, even when both are on screen together.

Ready-made assets are in **ZLZ / AnimeShader / FX_Settings**:

- **ZLZ_AuraSettings :** Default blue aura
- **ZLZ_AuraSettings_Fire :** Tall, fast flames
- **ZLZ_AuraSettings_Outline :** Clean glowing band, no flames
- **ZLZ_AuraSettings_Rainbow :** Colors that run from the feet to the head and keep moving
- **ZLZ_AuraSettings_Shadow :** Heavy, slow flames with a strong wobble

To make your own, duplicate one of them or use **Create > ZLZ > FX Settings > Aura Settings**.

### Parameters

![Aura_Settings](../Aura/Aura_Settings.webp)

**Aura**

- **Gradient (HDR) :** Colors of the aura, read from left to right. Any number of colors can be used, and the alpha row fades parts of the aura out
- **Gradient Mapping :** What the gradient follows
    - ***Distance* :** Left = next to the body / right = the tips of the flames
    - ***Height* :** Left = the feet / right = the top of the head
- **Gradient Repeat :** How many times the gradient repeats along its mapping
- **Gradient Scroll :** Moves the colors along the gradient over time *(0 = still)*
- **Inner Brightness :** Height mapping only. Brightness of the aura next to the body
- **Outer Brightness :** Height mapping only. Brightness at the outer edge and the tips of the flames
- **Intensity :** Overall brightness. Values above 1 give more Bloom
- **Core Width :** Thickness of the band that hugs the whole body, in metres
- **Flame Length :** How far the flames reach away from the body, in metres *(0 = the core band only)*

**Flames**

- **Flame Amount :** How much of the outline grows a flame *(0 = none / 1 = flames all around the body)*
- **Flame Size :** Size of one flame, in metres. Small = many thin flames / large = a few wide ones
- **Flame Speed :** How fast the flames rise, in metres per second
- **Distortion :** How strongly the outline of the aura wobbles *(0 = a clean, steady outline)*
- **Softness :** *0* = crisp cartoon edge / *1* = soft glow
- **Flame Texture :** Tiling texture that shapes the flames
- **Outside Only :** On = the aura is drawn only around the character / off = it also lies over the body
- **Blend :**
    - ***Alpha* :** Keeps the color solid on bright backgrounds
    - ***Additive* :** Only brightens. Good for light and energy on dark scenes

**Animation**

- **Loop Count :** *0* = hold until Stop is called / *1 or more* = fade out by itself after that many loops
- **Intro Duration / Intro Curve :** Length and shape of the Fade In
- **Loop Period / Loop Curve :** Length and shape of one pulse while the aura is held *(Loop Period 0 = steady, no pulse)*
- **Outro Duration / Outro Curve :** Length and shape of the Fade Out

### Flame Texture

- Starter textures are in **ZLZ / AnimeShader / Textures** *(ZLZ_AuraFlameNoise, and the Bubbles, Ribbons, Swirl and Wisps variants)*
- To use your own: a tiling texture, **Wrap Mode Repeat**. Red picks where flames grow, Green bends the outline
- An evenly balanced cloud texture gives the most predictable **Flame Amount**

### Renderer Feature

Open **Universal Renderer Data** and find **ZLZ Character Aura**. These options are shared by every aura.

![Aura_Renderer_Feature](../Aura/Aura_Renderer_Feature.webp)

- **Silhouette Resolution :** *Full* keeps the edge of the aura steady while the camera moves. *Half* and *Quarter* are cheaper, with an edge that shimmers a little in motion
- **Max Screen Reach :** Upper limit of how far the aura reaches on screen. Keeps a character that walks right up to the camera from filling the view with flames
- **Min Screen Width :** Lower limit of the core thickness on screen. Keeps the aura readable around a character that is far from the camera
- **Occlusion Bias :** How far in front of the character, in metres, an object has to be before it hides the aura

### Tips

- Want a clean selection-style glow? Set **Flame Length** and **Flame Amount** to 0 and keep only **Core Width**
- For a seamless **Gradient Scroll**, end the gradient on the color it starts with
- If the aura washes out on a bright background, use **Blend : Alpha**. If it looks too heavy on a dark scene, try **Additive**
- If the aura is hard to see on distant characters, raise **Min Screen Width** in the Renderer Feature
- Open **ZLZ_Demo_AuraCharacter** scene to try it. Press *Space* for all characters, or *1*, *2*, *3* for one character at a time

### Things to Know

- Up to 16 characters can play an aura on screen at the same time
- Up to 8 different Flame Textures can be on screen at the same time. Auras beyond that use the first texture
- Where two auras overlap, both are drawn on top of each other

### Performance

The feature adds no passes while no aura is playing. While at least one aura plays, the playing characters are drawn once more into a silhouette buffer and one fullscreen pass blends the glow, so the cost grows with the number of playing characters and not with the number of characters in the scene. On lower-end targets, set **Silhouette Resolution** to *Half*.

---

### Scripting

Add using ZLZ.AnimeShader; and get a reference to ZLZ_CharacterVFX, then access the Aura block:  

```
// Animated (recommended) - plays Intro → Loop → Outro  
vfx.Aura.Play();  
vfx.Aura.Stop();  
vfx.Aura.ToggleAura();  
vfx.Aura.SetInstant(1f);   // direct value (no animation)  
  
// Check state  
bool active = vfx.Aura.IsActive();  
```

Example - power-up on key press:  

```
void Update()  
{  
    if (Input.GetKeyDown(KeyCode.Q))  
    GetComponent<ZLZ_CharacterVFX>().Aura.ToggleAura();  
}
```

Example - aura only on the character that casts a skill:  

```
void OnSkillStart(GameObject caster)  
{  
    caster.GetComponent<ZLZ_CharacterVFX>()?.Aura.Play();  
}  
  
void OnSkillEnd(GameObject caster)  
{  
    caster.GetComponent<ZLZ_CharacterVFX>()?.Aura.Stop();  
}
```

### Without Code

ZLZ_CharacterVFX also has one-call methods that can be picked by name, no script needed:

- **PlayAura :** Fade in, then hold
- **StopAura :** Fade out

Use them from:

- **UI Button / UnityEvent :** Drag the character into the event and pick *ZLZ_CharacterVFX > PlayAura*
- **Timeline :** Add a Signal Receiver to the character and point the signal at *PlayAura* or *StopAura*
- **Animation Event :** Type *PlayAura* or *StopAura* as the function name. ZLZ_CharacterVFX must be on the same GameObject as the Animator
