# IR Scripts Wiki (English)

> **Mod ID:** `irscripts` · **Version:** 1.0.0 · **Minecraft:** 1.12.2 · **Requires:** Immersive Railroading

---

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Script Configuration](#script-configuration)
4. [Execution Modes](#execution-modes)
5. [Global Objects](#global-objects)
6. [stock Root API](#stock-root-api)
7. [stock.control — Locomotive Control](#stockcontrol--locomotive-control)
8. [stock.coupler — Couplers](#stockcoupler--couplers)
9. [stock.readout — Readouts](#stockreadout--readouts)
10. [stock.sound — Sound](#stocksound--sound)
11. [Value Conventions](#value-conventions)
12. [Single-Player vs Multiplayer](#single-player-vs-multiplayer)
13. [Full Example](#full-example)
14. [Limitations](#limitations)

---

## Overview

**IR Scripts** adds JavaScript scripting support for Immersive Railroading (IR) rolling stock. Scripts run via the Nashorn engine. **Each train instance gets its own isolated script runtime.**

| Item | Detail |
|------|--------|
| Mod ID | `irscripts` |
| Version | 1.0.0 |
| MC Version | 1.12.2 |
| Dependencies | Immersive Railroading, UniversalModCore, TrackAPI |
| Script Engine | Nashorn (JavaScript) |
| Execution Side | **Server only** |

---

## Quick Start

### 1. Write a script

Place `.js` files in your resource pack using IR Identifier paths, e.g.:

```
assets/mypack/scripts/my_train.js
```

Reference path: `mypack:scripts/my_train.js`

### 2. Register in stock JSON

```json
{
  "scripts": [{
    "path": "mypack:scripts/my_train.js",
    "functions": {
      "onTick": "LOOP",
      "onSpawn": "ONCE",
      "playHorn": "BUTTON"
    }
  }]
}
```

### 3. Script structure

```javascript
function onTick() {
    print("speed=" + stock.getSpeedKmh());
}

function onSpawn() {
    print("spawned: " + stock.getUuid());
}

function playHorn() {
    stock.sound.play("sounds/horn_1.ogg", 0.8);
}
```

---

## Script Configuration

Add a `scripts` array to the root of an IR stock definition JSON:

```json
"scripts": [{
  "path": "<resource path>",
  "functions": {
    "<functionName>": "<mode>"
  }
}]
```

| Field | Type | Description |
|-------|------|-------------|
| `path` | string | Script resource path (IR Identifier, e.g. `mypack:scripts/foo.js`) |
| `functions` | object | Keys are JS function names; values are execution modes |

---

## Execution Modes

| Mode | Description |
|------|-------------|
| `LOOP` | Called **every game tick** after the stock instance is created |
| `ONCE` | Called **once** after the stock instance is created |
| `BUTTON` | Not auto-run; shown as a GUI button. Executed when the player clicks |

**BUTTON visibility requirements:**

- Player is riding the stock
- IR stock inventory GUI is open, **or** vanilla inventory (`E`) is open while riding
- The stock definition has at least one `BUTTON` function

Button labels default to the function name.

---

## Global Objects

These are injected automatically into every script:

### `stock`

Bindings for the current rolling stock instance. See sections below.

### `print(message)`

Logs to the server console:

```
[IRScripts:<stock-uuid>:<script-path>] <message>
```

Example:

```javascript
print("tick=" + stock.getTickCount());
```

---

## stock Root API

| Method | Returns | Description |
|--------|---------|-------------|
| `getUuid()` | string | Instance UUID |
| `getDefinitionId()` | string | Definition ID (e.g. `mypack:my_locomotive`) |
| `getTag()` | string | IR stock tag |
| `getTickCount()` | number | Entity age in ticks |
| `getSpeedKmh()` | number | Actual speed (km/h) |
| `getSpeedMps()` | number | Actual speed (m/s) |
| `control` | object | Locomotive control → [stock.control](#stockcontrol--locomotive-control) |
| `coupler` | object | Coupler API → [stock.coupler](#stockcoupler--couplers) |
| `readout` | object | Readout API → [stock.readout](#stockreadout--readouts) |
| `sound` | object | Sound API → [stock.sound](#stocksound--sound) |

---

## stock.control — Locomotive Control

Locomotive control API. **All setters are server-side only.** Calling setters on non-locomotives logs a warning and is ignored.

### Type Checks

| Method | Returns | Description |
|--------|---------|-------------|
| `getType()` | string | `"diesel"` / `"steam"` / `"locomotive"` / `"none"` |
| `isLocomotive()` | boolean | Is a locomotive |
| `isDiesel()` | boolean | Is a diesel locomotive |
| `isSteam()` | boolean | Is a steam locomotive |

### Engine (diesel only)

| Method | Type | Range | Description |
|--------|------|-------|-------------|
| `setEngine(value)` | setter | 0 / 1 | `≥ 0.5` on, `< 0.5` off |
| `getEngine()` | getter | 0 / 1 | Engine on/off |

### Brakes

| Method | Type | Range | Applies to |
|--------|------|-------|------------|
| `setTrainBrake(value)` | setter | 0.0 ~ 1.0 | Diesel, steam |
| `getTrainBrake()` | getter | 0.0 ~ 1.0 | Diesel, steam |
| `setIndependentBrake(value)` | setter | 0.0 ~ 1.0 | Diesel, steam |
| `getIndependentBrake()` | getter | 0.0 ~ 1.0 | Diesel, steam |

### Throttle & Reverser

| Method | Type | Range | Description |
|--------|------|-------|-------------|
| `setThrottle(value)` | setter | 0.0 ~ 1.0 | Throttle |
| `getThrottle()` | getter | 0.0 ~ 1.0 | Throttle |
| `setReverser(value)` | setter | See below | Reverser |
| `getReverser()` | getter | See below | Reverser |

**Reverser semantics:**

| Stock type | setReverser | getReverser |
|------------|-------------|-------------|
| Diesel | `≤ -0.5` reverse; `≥ 0.5` forward; else neutral | `-1` / `0` / `1` |
| Steam | 0.0 ~ 1.0 linear | 0.0 ~ 1.0 |
| Other locomotive | -1.0 ~ 1.0 | Raw value |

**Example:**

```javascript
function autoBrake() {
    if (!stock.control.isLocomotive()) return;

    var speed = stock.getSpeedKmh();
    if (speed > 60) {
        stock.control.setTrainBrake(1.0);
    } else if (speed < 5) {
        stock.control.setTrainBrake(0.0);
    }
}

function startDiesel() {
    if (stock.control.isDiesel()) {
        stock.control.setEngine(1);
        stock.control.setThrottle(0.3);
        stock.control.setReverser(1);  // forward
    }
}
```

---

## stock.coupler — Couplers

Coupler control and status. **Setters are server-side only.**

### Type Check

| Method | Returns | Description |
|--------|---------|-------------|
| `isCoupleable()` | boolean | Supports couplers |

### Control

| Method | Type | Range | Description |
|--------|------|-------|-------------|
| `setCouplerFront(value)` | setter | 0 / 1 | Front coupler: `≥ 0.5` engaged, `< 0.5` disengaged |
| `setCouplerRear(value)` | setter | 0 / 1 | Rear coupler |
| `getCouplerFront()` | getter | 0 / 1 | Front coupler engaged state |
| `getCouplerRear()` | getter | 0 / 1 | Rear coupler engaged state |

### Status

| Method | Returns | Description |
|--------|---------|-------------|
| `getCoupledFront()` | 0 / 1 | Coupled at front |
| `getCoupledRear()` | 0 / 1 | Coupled at rear |
| `getSlackFront()` | 0.0 ~ 1.0 | Front coupler slack ratio |
| `getSlackRear()` | 0.0 ~ 1.0 | Rear coupler slack ratio |

**Example:**

```javascript
function disconnectRear() {
    if (stock.coupler.isCoupleable()) {
        stock.coupler.setCouplerRear(0);
    }
}
```

---

## stock.readout — Readouts

Read-only values matching IR GUI overlay readouts. Works on any stock type. Boolean-like values use `0` / `1`.

### General

| Method | Description |
|--------|-------------|
| `getLiquid()` | Liquid fill ratio; `0` if not liquid-capable |
| `getSpeed()` | Current speed / max speed (0.0 ~ 1.0) |
| `getTemperature()` | Steam: temp/100; Diesel: temp/150 |
| `getCargoFill()` | Cargo fill ratio; `0` if not cargo-capable |

### Locomotive

| Method | Description |
|--------|-------------|
| `getBoilerPressure()` | Steam boiler pressure / JSON `maxPSI` |
| `getEngineRpm()` | Diesel RPM/throttle (lagged vs setting) |
| `getTrainBrakeLever()` | Train brake lever position |
| `getBrakePressure()` | Train brake pressure |

### Couplers

| Method | Description |
|--------|-------------|
| `getCoupledFront()` | Front coupled (0/1) |
| `getCoupledRear()` | Rear coupled (0/1) |
| `getCouplerSlackFront()` | Front coupler slack ratio |
| `getCouplerSlackRear()` | Rear coupler slack ratio |

### Sound State

| Method | Description |
|--------|-------------|
| `getBell()` | Bell ringing (0/1) |
| `getHorn()` | Horn/whistle active (0/1) |
| `getWhistle()` | Same as `getHorn()` |

### Bogeys / Mechanics

| Method | Description |
|--------|-------------|
| `getFrontBogeyAngle()` | Front bogey yaw (0~1) |
| `getRearBogeyAngle()` | Rear bogey yaw (0~1) |
| `getFrontLocomotiveAngle()` | Front locomotive frame yaw (0~1) |
| `getRearLocomotiveAngle()` | Rear locomotive frame yaw (0~1) |
| `getCylinderDrain()` | Steam cylinder drain valve open (0/1) |

**Example:**

```javascript
function monitor() {
    var r = stock.readout;
    print("speedRatio=" + r.getSpeed()
        + " kmh=" + stock.getSpeedKmh()
        + " boiler=" + r.getBoilerPressure()
        + " brake=" + r.getBrakePressure());
}
```

---

## stock.sound — Sound

Play sounds at the stock position. **Server-side calls only**; clients receive a packet to play audio.

### Methods

| Signature | Description |
|-----------|-------------|
| `play(path, volume)` | Play sound |
| `play(path, volume, pitch)` | With pitch |
| `play(path, volume, pitch, repeat)` | With loop flag |

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| `path` | string | — | Sound path (see rules below) |
| `volume` | number | 0.0 ~ 1.0 | Clamped automatically |
| `pitch` | number | 0.1 ~ 2.0 | Default `1.0` |
| `repeat` | boolean | — | Loop; default `false` |

### Path Rules (IR-compatible)

| Input | Resolved |
|-------|----------|
| `sounds/horn_1.ogg` | `<stock domain>:sounds/horn_1.ogg` |
| `horn_1` | Auto → `sounds/horn_1.ogg` |
| `mypack:sounds/custom.ogg` | Full Identifier, used as-is |

**Domain resolution:**

- If `definitionId` contains `:` (e.g. `mypack:train_a`), domain is `mypack`
- Otherwise defaults to `immersiverailroading`

**Examples:**

```javascript
stock.sound.play("sounds/horn_1.ogg", 0.8);
stock.sound.play("sounds/engine_loop.ogg", 0.5, 1.2);
stock.sound.play("sounds/idle.ogg", 0.3, 1.0, true);
stock.sound.play("othermod:sounds/alarm.ogg", 1.0);
```

---

## Value Conventions

| Concept | Convention |
|---------|------------|
| On/off | `0` = off / disengaged / false; `1` = on / engaged / true |
| Ratios | Usually 0.0 ~ 1.0; setters clamp automatically |
| Server-only | `control.*` setters, `coupler.*` setters, `sound.play` run on server only |
| Errors | Invalid calls log `[IRScripts]` warnings; scripts do not crash the server |

---

## Single-Player vs Multiplayer

Scripts **never run on the client logical side**, including single-player.

| Side | Scripts run? |
|------|--------------|
| Integrated server (`isServer == true`) | Yes |
| Client (`isServer == false`) | No |

In **single-player**, scripts run on the local integrated server — no dedicated server needed.

| Feature | Single-player | Multiplayer |
|---------|---------------|-------------|
| Script execution | Local integrated server | Remote/dedicated server |
| Runs on client | No | No |
| LOOP / ONCE | Yes | Yes |
| BUTTON click | Client UI → packet → server executes | Same |
| `sound.play` | Server → client plays | Same |

---

## Full Example

### Stock JSON

```json
{
  "name": "My Custom Locomotive",
  "scripts": [{
    "path": "mypack:scripts/my_loco.js",
    "functions": {
      "mainLoop": "LOOP",
      "init": "ONCE",
      "horn": "BUTTON"
    }
  }]
}
```

### Script `assets/mypack/scripts/my_loco.js`

```javascript
function init() {
    print("Loco spawned: " + stock.getDefinitionId());
    if (stock.control.isDiesel()) {
        stock.control.setEngine(1);
    }
}

function mainLoop() {
    var r = stock.readout;
    var kmh = stock.getSpeedKmh();

    if (stock.control.isLocomotive() && kmh > 80) {
        stock.control.setTrainBrake(Math.min(1.0, (kmh - 80) / 20));
    }

    if (stock.getTickCount() % 100 === 0) {
        print("kmh=" + kmh
            + " throttle=" + stock.control.getThrottle()
            + " temp=" + r.getTemperature());
    }
}

function horn() {
    stock.sound.play("sounds/horn_1.ogg", 0.9, 1.0);
    print("Horn! tick=" + stock.getTickCount());
}
```

---

## Limitations

1. **Server-only execution** — script logic runs on the server; the client only handles BUTTON UI and sound playback.
2. **Per-instance runtime** — each stock instance has its own Nashorn engine.
3. **LOOP performance** — avoid heavy work in LOOP functions.
4. **Script errors** — caught and logged; they do not crash the server.
5. **Not yet available** (possible future additions):
   - Setters for bell / horn / cylinder drain
   - Custom BUTTON labels
   - Client-side script support

---

## Suggested Wiki Page Structure

| Page | Content |
|------|---------|
| Home | Overview, dependencies, installation |
| Getting Started | Quick start, JSON config |
| Script Modes | LOOP / ONCE / BUTTON |
| API Reference | This document |
| stock.control | Locomotive control details |
| stock.readout | Readout reference table |
| Examples | More sample scripts |
