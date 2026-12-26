---
layout: docs
title: v2.0.0 — Hotfix › Fog Order (Unity 6)
last_modified_at: 2026-12-26
---

[&larr; All versions](/env/changelog/)

# v2.0.0 — Hotfix &rsaquo; Fog Order (Unity 6)

### Bug Fixes

- Moved the **ZLZ Env Fog** and underwater fog pass to render one step after Screen Space Reflection
- Reflections are now always covered by the fog together with the surfaces, whatever the order of the Renderer Features in the list
- No changes in Unity 2022
