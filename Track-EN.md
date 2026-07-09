[ZH](Track-ZH) | **EN**

[< Contents](Handbook-EN)

---

# track API

Root-level global. Read-only IR track geometry — does not alter native track loading.

**Server-side only.**

---

## Geometry query

```javascript
var info = track.here();
var info = track.at([x, y, z]);
```

| Field | Description |
|-------|-------------|
| `type` | `STRAIGHT` / `SLOPE` / `TURN` / `SWITCH` / `CUSTOM` / `TURNTABLE` |
| `trackId` | Track definition ID |
| `direction` | Curve handedness: `NONE` / `LEFT` / `RIGHT` |
| `switchDirection` | Active routing: `NONE` / `STRAIGHT` / `TURN` |
| `switchForced` | Forced lock: `NONE` / `STRAIGHT` / `TURN` |
| `branch1` / `branch2` | Switch straight / turn branch endpoints |
| `controls` | Bézier control points (world coords) |
| `usesNative` | Type uses IR native loading |
| `scriptPath` | Registered JS path or null |

---

## Track JSON script registry

Optional `scripts` block in track JSON — all 6 types can be empty:

```json
"scripts": {
  "straight": "abab",
  "slope": "cdcd",
  "curve": "",
  "switch": "",
  "customcurve": "",
  "turntable": ""
}
```

Empty or missing key → **IR native** for that type.  
Non-empty → `domain:scripts/xxx.js`

---

## Registry query

```javascript
track.script(trackId, "straight");
track.hasScript(trackId, "switch");
track.usesNative(trackId, "curve");
track.scriptTypes();
```

> **Note**
> Registration and query only — execution on track placement not yet wired.
