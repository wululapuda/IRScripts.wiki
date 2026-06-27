# IR Scripts Wiki（中文版）

> **Mod ID：** `irscripts` · **版本：** 1.0.0 · **Minecraft：** 1.12.2 · **依赖：** Immersive Railroading

---

## 目录

1. [简介](#简介)
2. [快速开始](#快速开始)
3. [脚本配置](#脚本配置)
4. [执行模式](#执行模式)
5. [全局对象](#全局对象)
6. [stock 根级 API](#stock-根级-api)
7. [stock.control — 机车控制](#stockcontrol--机车控制)
8. [stock.coupler — 耦合器](#stockcoupler--耦合器)
9. [stock.readout — 读数](#stockreadout--读数)
10. [stock.sound — 音效](#stocksound--音效)
11. [数值约定](#数值约定)
12. [单人模式与多人模式](#单人模式与多人模式)
13. [完整示例](#完整示例)
14. [限制与注意事项](#限制与注意事项)

---

## 简介

**IR Scripts** 为 Immersive Railroading (IR) 车辆提供 JavaScript 脚本支持。脚本通过 Nashorn 引擎运行，**每个列车实例拥有独立的脚本运行时**，互不干扰。

| 项目 | 说明 |
|------|------|
| Mod ID | `irscripts` |
| 版本 | 1.0.0 |
| MC 版本 | 1.12.2 |
| 依赖 | Immersive Railroading、UniversalModCore、TrackAPI |
| 脚本引擎 | Nashorn (JavaScript) |
| 执行端 | **仅服务端** |

---

## 快速开始

### 1. 编写脚本

将 `.js` 文件放入资源包，路径遵循 IR 的 `Identifier` 规则，例如：

```
assets/mypack/scripts/my_train.js
```

对应引用路径：`mypack:scripts/my_train.js`

### 2. 在车辆 JSON 中注册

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

### 3. 脚本结构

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

## 脚本配置

在 IR 车辆定义 JSON 根节点添加 `scripts` 数组：

```json
"scripts": [{
  "path": "<资源路径>",
  "functions": {
    "<函数名>": "<模式>"
  }
}]
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `path` | string | 脚本资源路径，遵循 IR Identifier 规则（如 `mypack:scripts/foo.js`） |
| `functions` | object | 键为 JS 函数名，值为执行模式（见下表） |

---

## 执行模式

| 模式 | 说明 |
|------|------|
| `LOOP` | 列车实例创建后，**每个游戏 tick** 调用一次 |
| `ONCE` | 列车实例创建后，**仅调用一次** |
| `BUTTON` | 不自动执行；在 GUI 左上角显示按钮，玩家点击后调用 |

**BUTTON 按钮显示条件：**

- 玩家正在骑乘该列车
- 打开 IR 车辆背包界面，或按 `E` 打开原版背包界面
- 该车辆定义至少有一个 `BUTTON` 函数

按钮标签默认为函数名。

---

## 全局对象

脚本中自动注入以下全局变量：

### `stock`

当前列车实例的绑定对象，包含所有 API（见下文各节）。

### `print(message)`

输出日志到服务端控制台：

```
[IRScripts:<stock-uuid>:<script-path>] <message>
```

**示例：**

```javascript
print("tick=" + stock.getTickCount());
```

---

## stock 根级 API

| 方法 | 返回类型 | 说明 |
|------|----------|------|
| `getUuid()` | string | 当前列车实例 UUID |
| `getDefinitionId()` | string | 车辆定义 ID（如 `mypack:my_locomotive`） |
| `getTag()` | string | IR 车辆 tag |
| `getTickCount()` | number | 实体存活 tick 数 |
| `getSpeedKmh()` | number | 实际速度（km/h） |
| `getSpeedMps()` | number | 实际速度（m/s） |
| `control` | object | 机车控制 API → [stock.control](#stockcontrol--机车控制) |
| `coupler` | object | 耦合器 API → [stock.coupler](#stockcoupler--耦合器) |
| `readout` | object | 读数 API → [stock.readout](#stockreadout--读数) |
| `sound` | object | 音效 API → [stock.sound](#stocksound--音效) |

---

## stock.control — 机车控制

机车相关控制接口。**所有 setter 仅在服务端生效**；在非机车上调用 setter 会写警告日志并忽略。

### 类型判断

| 方法 | 返回 | 说明 |
|------|------|------|
| `getType()` | string | `"diesel"` / `"steam"` / `"locomotive"` / `"none"` |
| `isLocomotive()` | boolean | 是否为机车 |
| `isDiesel()` | boolean | 是否为内燃机车 |
| `isSteam()` | boolean | 是否为蒸汽机车 |

### 引擎（仅内燃）

| 方法 | 类型 | 范围 | 说明 |
|------|------|------|------|
| `setEngine(value)` | setter | 0 / 1 | `≥ 0.5` 开启，`＜ 0.5` 关闭 |
| `getEngine()` | getter | 0 / 1 | 引擎是否开启 |

### 制动

| 方法 | 类型 | 范围 | 适用 |
|------|------|------|------|
| `setTrainBrake(value)` | setter | 0.0 ~ 1.0 | 内燃、蒸汽 |
| `getTrainBrake()` | getter | 0.0 ~ 1.0 | 内燃、蒸汽 |
| `setIndependentBrake(value)` | setter | 0.0 ~ 1.0 | 内燃、蒸汽 |
| `getIndependentBrake()` | getter | 0.0 ~ 1.0 | 内燃、蒸汽 |

### 节流与换向

| 方法 | 类型 | 范围 | 说明 |
|------|------|------|------|
| `setThrottle(value)` | setter | 0.0 ~ 1.0 | 节流阀 |
| `getThrottle()` | getter | 0.0 ~ 1.0 | 节流阀 |
| `setReverser(value)` | setter | 见下 | 换向器 |
| `getReverser()` | getter | 见下 | 换向器 |

**换向器语义：**

| 车型 | setReverser | getReverser |
|------|-------------|-------------|
| 内燃 (diesel) | `≤ -0.5` → 后退；`≥ 0.5` → 前进；其余 → 空档 | `-1` / `0` / `1` |
| 蒸汽 (steam) | 0.0 ~ 1.0 线性 | 0.0 ~ 1.0 |
| 其他机车 | -1.0 ~ 1.0 | 原始值 |

**示例：**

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
        stock.control.setReverser(1);  // 前进
    }
}
```

---

## stock.coupler — 耦合器

耦合器控制与状态读取。**setter 仅在服务端生效**。

### 类型判断

| 方法 | 返回 | 说明 |
|------|------|------|
| `isCoupleable()` | boolean | 是否支持耦合器 |

### 控制

| 方法 | 类型 | 范围 | 说明 |
|------|------|------|------|
| `setCouplerFront(value)` | setter | 0 / 1 | 前耦合器：`≥ 0.5` 接合，`＜ 0.5` 断开 |
| `setCouplerRear(value)` | setter | 0 / 1 | 后耦合器 |
| `getCouplerFront()` | getter | 0 / 1 | 前耦合器接合状态 |
| `getCouplerRear()` | getter | 0 / 1 | 后耦合器接合状态 |

### 状态

| 方法 | 返回 | 说明 |
|------|------|------|
| `getCoupledFront()` | 0 / 1 | 前方是否已连挂 |
| `getCoupledRear()` | 0 / 1 | 后方是否已连挂 |
| `getSlackFront()` | 0.0 ~ 1.0 | 前耦合器松弛量比例 |
| `getSlackRear()` | 0.0 ~ 1.0 | 后耦合器松弛量比例 |

**示例：**

```javascript
function disconnectRear() {
    if (stock.coupler.isCoupleable()) {
        stock.coupler.setCouplerRear(0);
    }
}
```

---

## stock.readout — 读数

读取 IR GUI overlay 同款数值，**只读**，可在任意车辆类型上使用。返回值均为 `number`（布尔类读数以 `0` / `1` 表示）。

### 通用

| 方法 | 说明 |
|------|------|
| `getLiquid()` | 液体装载百分比；不可装液体时为 `0` |
| `getSpeed()` | 当前速度与最大速度之比（0.0 ~ 1.0） |
| `getTemperature()` | 蒸汽：当前温度/100；内燃：当前温度/150 |
| `getCargoFill()` | 货物装载百分比；不可装货时为 `0` |

### 机车

| 方法 | 说明 |
|------|------|
| `getBoilerPressure()` | 蒸汽锅炉压力与 JSON `maxPSI` 之比 |
| `getEngineRpm()` | 内燃 RPM/节流（相对设定值有延迟） |
| `getTrainBrakeLever()` | 全列刹车杆位置 |
| `getBrakePressure()` | 整列制动压力 |

### 耦合器

| 方法 | 说明 |
|------|------|
| `getCoupledFront()` | 前方是否连挂 (0/1) |
| `getCoupledRear()` | 后方是否连挂 (0/1) |
| `getCouplerSlackFront()` | 前耦合器松弛量比例 |
| `getCouplerSlackRear()` | 后耦合器松弛量比例 |

### 音效状态

| 方法 | 说明 |
|------|------|
| `getBell()` | 铃是否在响 (0/1) |
| `getHorn()` | 汽笛/喇叭是否在响 (0/1) |
| `getWhistle()` | 同 `getHorn()` |

### 转向架 / 机械

| 方法 | 说明 |
|------|------|
| `getFrontBogeyAngle()` | 前转向架偏转角 (0~1) |
| `getRearBogeyAngle()` | 后转向架偏转角 (0~1) |
| `getFrontLocomotiveAngle()` | 前机车架偏转角 (0~1) |
| `getRearLocomotiveAngle()` | 后机车架偏转角 (0~1) |
| `getCylinderDrain()` | 蒸汽汽缸排水阀是否开启 (0/1) |

**示例：**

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

## stock.sound — 音效

在列车位置播放音效。**仅服务端调用**；客户端通过数据包同步播放。

### 方法

| 签名 | 说明 |
|------|------|
| `play(path, volume)` | 播放音效 |
| `play(path, volume, pitch)` | 指定音调 |
| `play(path, volume, pitch, repeat)` | 指定是否循环 |

| 参数 | 类型 | 范围 | 说明 |
|------|------|------|------|
| `path` | string | — | 音频路径（见下方规则） |
| `volume` | number | 0.0 ~ 1.0 | 音量，超出范围自动截断 |
| `pitch` | number | 0.1 ~ 2.0 | 音调，默认 `1.0` |
| `repeat` | boolean | — | 是否循环，默认 `false` |

### 路径规则（与 IR 一致）

| 写法 | 解析结果 |
|------|----------|
| `sounds/horn_1.ogg` | `<车辆定义域>:sounds/horn_1.ogg` |
| `horn_1` | 自动补全为 `sounds/horn_1.ogg` |
| `mypack:sounds/custom.ogg` | 完整 Identifier，原样使用 |

**域解析规则：**

- 若车辆 `definitionId` 含 `:`（如 `mypack:train_a`），域为 `mypack`
- 否则默认 `immersiverailroading`

**示例：**

```javascript
// 使用本包音效
stock.sound.play("sounds/horn_1.ogg", 0.8);

// 指定音调
stock.sound.play("sounds/engine_loop.ogg", 0.5, 1.2);

// 循环播放
stock.sound.play("sounds/idle.ogg", 0.3, 1.0, true);

// 跨包引用
stock.sound.play("othermod:sounds/alarm.ogg", 1.0);
```

---

## 数值约定

| 概念 | 约定 |
|------|------|
| 开关量 | `0` = 关 / 断开 / 否；`1` = 开 / 接合 / 是 |
| 比例量 | 通常 0.0 ~ 1.0，setter 会自动 clamp |
| 服务端限制 | `control.*` setter、`coupler.*` setter、`sound.play` 仅在服务端执行 |
| 日志 | 非法调用会写入 `[IRScripts]` 警告，不会抛异常到脚本 |

---

## 单人模式与多人模式

脚本**不会在客户端逻辑端运行**，单人游戏也不例外。

| 逻辑端 | 脚本是否运行 |
|--------|--------------|
| 集成服务端（`isServer == true`） | ✅ 运行 |
| 客户端（`isServer == false`） | ❌ 不运行 |

**单人模式下**，脚本在本地集成服务端上正常运行，无需专用服务器。

| 项目 | 单人 | 多人 |
|------|------|------|
| 脚本执行端 | 本地集成服务端 | 专用/局域网服务端 |
| 是否在客户端跑 JS | 否 | 否 |
| LOOP / ONCE | 可用 | 可用 |
| BUTTON 点击 | 客户端发包 → 服务端执行 | 同左 |
| `sound.play` | 服务端调用 → 客户端播放 | 同左 |

---

## 完整示例

### 车辆 JSON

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

### 脚本 `assets/mypack/scripts/my_loco.js`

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

    // 超速自动制动
    if (stock.control.isLocomotive() && kmh > 80) {
        stock.control.setTrainBrake(Math.min(1.0, (kmh - 80) / 20));
    }

    // 每 100 tick 打印一次状态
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

## 限制与注意事项

1. **仅服务端执行**：脚本逻辑在服务端运行；客户端只负责 BUTTON 界面与音效播放。
2. **每实例独立引擎**：同一 JSON 定义的多节车各自拥有独立 Nashorn 运行时。
3. **LOOP 性能**：避免在 `LOOP` 函数中做重计算；高频逻辑注意性能。
4. **脚本错误**：函数内异常会被捕获并写入日志，不会崩溃服务器。
5. **尚未提供的 API**（未来可能扩展）：
   - 铃 / 汽笛 / 排水阀的 **setter** 控制
   - 自定义 BUTTON 标签
   - 客户端脚本支持

---

## 建议的 Wiki 页面结构

| Wiki 页面 | 内容 |
|-----------|------|
| Home | 简介、依赖、安装 |
| Getting Started | 快速开始、JSON 配置 |
| Script Modes | LOOP / ONCE / BUTTON 详解 |
| API Reference | 本文档 |
| stock.control | 机车控制专题 |
| stock.readout | 读数对照表 |
| Examples | 更多示例脚本 |
