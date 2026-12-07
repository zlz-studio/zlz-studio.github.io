---
layout: docs
title: ToonRampShade
last_modified_at: 2026-12-07
---

## ToonRampShade

<div class="compare-container">
  <div class="compare-base">
    <img src="../images/ToonRampSmooth-1.webp" alt="ToonRampSmooth-1">
  </div>

  <div class="compare-overlay">
    <img src="../images/ToonRampSmooth-0.webp" alt="ToonRampSmooth-0">
  </div>

  <div class="compare-handle"></div>

  <div class="compare-label before">ToonRampSmooth : 1</div>
  <div class="compare-label after">ToonRampSmooth : 0</div>
</div>

![toonrampshade](../images/toonrampshade.webp)

Controls how light turns into shadow: how sharp the edge is, the shadow color, and whether the shadow side has one tone or two.

### Shadow Steps

- ***1 Shadow* :** Light and shadow, the classic cel look
- ***2 Shadows* :** Adds a second, deeper shadow where the surface turns further from the light, for more volume

### Parameters

- **ToonRampSmooth :** Softness of the light/shadow edge *(0 = hard cel edge / higher = smoother)*
- **Shadow Color :** Color of the shadow side

**2 Shadows only** (2 Shadows will be added in Version 2.3.0.)

- **Second Shadow Color :** Color of the second shadow, used exactly as set (not mixed with Shadow Color)
- **Second Shadow Threshold :** How far the surface must turn from the light before the second shadow starts *(0 = right after the light edge / higher = only the far side)*
- **Second Shadow Smooth :** Softness of the edge between the two shadows
- **Debug Shadows :** Shows light / shadow / second shadow as flat greys, useful while tuning the Threshold
- **Shadow Edge :** Darker band along the light/shadow boundary. See [Shadow Edge](../ShadowEdge/)
- **Soft Gradient :** One soft shading layer over the whole character. See [Soft Gradient](#soft-gradient)

### Second Shadow on the Face

On [Face Shadow](../faceshadow/) materials the second shadow comes from the Face Texture, so its shape is hand-drawn like the first:

- **R / G :** First shadow *(G = R mirrored)*
- **B / A :** Second shadow *(A = B mirrored)*

If you enable the Face Shadow Property feature, the Second Shadow adjustment will be hidden.

### Soft Gradient

![Soft Gradient](../images/SoftGradient_Explained.webp)

Adds one soft shading layer on top of the toon shading. You pick a single color and the shader spreads it over the character by itself: strongest where the surface faces away from the light, fading out where it faces the light.

The layer is multiplied over Base Color, Shadow Color and the second shadow together, so the cel edge and the shadow steps stay visible underneath. This gives a clean toon edge and a wide, soft sense of volume at the same time, with no ramp texture and no gradient painted into the character textures.

*(Soft Gradient will be added in Version 2.8.0.)*

Turn on **Soft Gradient** at the bottom of the ToonRampShade section.

**Soft Gradient parameters**

- **Gradient Color :** The color multiplied over the character where the layer is strongest *(white = no effect / darker = deeper shading)*
- **Gradient Intensity :** Strength of the layer *(0 = no change)*
- **Gradient Range :** How far the layer reaches from the side facing away, toward the light *(1 = the whole character / 0.5 = ends at the shadow edge)*
- **Debug Gradient :** Shows the layer alone as a grey *(white = no change / black = full Gradient Color)*

**How it combines with other features**

- **2 Shadows / Shadow Edge :** The layer sits on top. Both keep their own colors and edges
- **[Face Shadow](../faceshadow/) :** The shadow shape still comes from the Face Texture and stays sharp. The gradient is added over it
- **Halftone :** The pattern follows the colors after Soft Gradient, so darker areas take more ink
- **Hair Highlight / Specular / Rim Light / MatCap :** These sit above the layer and keep their full brightness
- **Additional lights :** Not darkened by the layer, which follows the main light only

### Tips

- If the second shadow covers too much, raise **Second Shadow Threshold**
- If the two steps look like one, give **Second Shadow Color** more contrast against Shadow Color
- If the step edges flicker at a distance, raise **ToonRampSmooth** or **Second Shadow Smooth** slightly
- If the character looks dull with Soft Gradient on, use a lighter **Gradient Color** or lower **Gradient Intensity**
- If you want the lit side to stay flat and only the shadow side to gain depth, lower **Gradient Range** toward 0.5
- Soft Gradient follows the surface normals of the mesh. If the face shows too much shading around the nose and cheeks, lower **Gradient Intensity** on the face material only
- For a softer, painted look, combine Soft Gradient with a higher **ToonRampSmooth**

### Performance

2 Shadows costs a few arithmetic operations per pixel and no extra texture sample.

Soft Gradient is the same: a few arithmetic operations per pixel, no texture sample, and no cost while it is turned off.

---
