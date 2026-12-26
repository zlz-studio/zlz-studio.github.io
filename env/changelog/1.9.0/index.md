---
layout: docs
title: v1.9.0 — Hotfix › Modified Materials
last_modified_at: 2026-12-26
---

[&larr; All versions](/env/changelog/)

# v1.9.0 — Hotfix &rsaquo; Modified Materials

### Bug Fixes

- Water materials are no longer marked as modified every time a scene with ZLZ Env Water is opened
- Grass materials are no longer marked as modified when the Ground Color capture camera turns on or off, for example when opening or closing a scene, entering or exiting Play Mode, or after a script reload
- Grass Type preset values (Height Offset, Ground Color mode) are written to the grass material only when they actually change
