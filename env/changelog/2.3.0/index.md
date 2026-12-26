---
layout: docs
title: v2.3.0 — Occlusion Mask
last_modified_at: 2026-12-26
---

[&larr; All versions](/env/changelog/)

# v2.3.0 — Occlusion Mask

**Latest version**

### New Features

- Added **[Occlusion Mask](/env/shader/occlusion-mask/)**: see characters behind walls
- Works with any character shader
- Set up by selecting a Layer, or by adding the `ZLZ_Env Occlusion Target` component to the character
- GameObjects that share a layer with characters but should not be affected can use `ZLZ_Env Occlusion Ignore`
- Fade In and Fade Out can be adjusted with Animation Curves
