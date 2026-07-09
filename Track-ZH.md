[EN](Track-EN) | **中文**

[< 目录](Handbook-ZH)

---

# track API

与 `stock` 同级的全局对象。只读查询 IR 轨道几何，**不修改** IR 原生轨道加载。

**仅服务端**有效。

---

## 几何查询

```javascript
var info = track.here();           // 当前列车所在方块
var info = track.at([x, y, z]);    // 指定世界坐标
```

返回对象字段：

| 字段 | 说明 |
|------|------|
| `type` | `STRAIGHT` / `SLOPE` / `TURN` / `SWITCH` / `CUSTOM` / `TURNTABLE` |
| `trackId` | 轨道定义 ID |
| `gauge` / `gaugeScale` | 轨距 |
| `direction` | 弯道左右：`NONE` / `LEFT` / `RIGHT` |
| `switchDirection` | **道岔走行方向**：`NONE` / `STRAIGHT`（直向）/ `TURN`（侧向） |
| `switchForced` | 道岔锁定：`NONE` / `STRAIGHT` / `TURN` |
| `start` / `end` | 端点 `{position, normal}` |
| `branch1` / `branch2` | 道岔直向/侧向分支端点 |
| `controls` | Bézier 控制点世界坐标 |
| `usesNative` | 该类型是否走 IR 原生 |
| `scriptPath` | 注册的 JS 路径（无则 null） |

---

## 轨道 JSON 脚本注册

在轨道定义 JSON 根节点添加 `scripts`（6 种类型**均可空缺**）：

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

| 键 | IR 类型 |
|----|---------|
| `straight` | 直线 |
| `slope` | 坡道 |
| `curve` | 弯道 |
| `switch` | 道岔 |
| `customcurve` | 自定义曲线 |
| `turntable` | 转台 |

- 有值 → 解析为 `domain:scripts/xxx.js`
- `""` 或省略 → 该类型用 **IR 原生**加载

---

## 注册查询 API

```javascript
track.script(trackId, "straight");   // 路径，未注册返回 ""
track.hasScript(trackId, "switch");  // boolean
track.usesNative(trackId, "curve");  // boolean
track.scriptTypes();                 // 全部 6 种键名
```

> **注意：**
> 当前实现为**注册与查询**；轨道放置时执行对应 JS 尚未接入。