# 跑酷游戏模块架构说明

## 1. 模块总览

跑酷游戏模块位于 [ParkourPage.tsx](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx)，是一个基于 HTML5 Canvas 的 2D 横向卷轴跑酷游戏。玩家控制角色在屋顶、窄巷、菜市场三种场景中穿梭，通过跳跃躲避障碍物并收集金色碎片来解锁城市故事。

### 核心模块职责划分

| 模块 | 职责 | 关键代码位置 |
|------|------|--------------|
| 游戏状态管理 | 控制 idle/playing/paused 状态流转 | [ParkourPage.tsx#L48](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L48-L52) |
| 渲染循环 | 驱动每一帧的物理更新与画面绘制 | [ParkourPage.tsx#L121-L304](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L121-L304) |
| 物理引擎 | 重力、跳跃、快速下落、地面判定 | [ParkourPage.tsx#L130-L147](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L130-L147) |
| 碰撞检测 | 玩家-障碍、玩家-碎片的 AABB 判定 | [ParkourPage.tsx#L109-L119](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L109-L119) |
| 实体生成 | 障碍物与碎片的动态生成与回收 | [ParkourPage.tsx#L76-L107](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L76-L107) |
| 场景管理 | 三种场景的循环切换与视觉表现 | [ParkourPage.tsx#L40-L44](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L40-L44)、[L152-L155](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L152-L155) |
| 输入系统 | 键盘与移动端触控事件处理 | [ParkourPage.tsx#L323-L342](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L323-L342) |
| 故事解锁 | 碎片收集 → 故事解锁的数据流 | [useAppStore.ts#L49-L54](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/store/useAppStore.ts#L49-L54) |

---

## 2. 渲染循环与帧更新机制

### 2.1 循环驱动方式

采用浏览器原生 `requestAnimationFrame` API 实现帧同步渲染，由 `useEffect` 根据游戏状态启动/终止循环。

### 2.2 完整帧更新流程

```
useEffect 监听 gameState
    ↓ (gameState === 'playing')
requestAnimationFrame(gameLoop)  ←──┐
    ↓                              │
每帧执行顺序：                      │
  1. 输入处理（跳跃/下落按键）      │
  2. 物理更新（重力 + 位置）        │
  3. 地面碰撞校正                  │
  4. 卷轴推进 scrollX += 4         │
  5. 分数更新（每帧 +1）            │
  6. 场景切换判定（每 3000px）      │
  7. 障碍/碎片位置更新与回收        │
  8. 生成新实体（spawnEntities）    │
  9. 玩家-障碍碰撞处理             │
 10. 玩家-碎片碰撞（收集）          │
 11. 场景背景绘制（视差层）         │
 12. 地面/装饰线绘制               │
 13. 障碍物绘制                    │
 14. 碎片绘制（脉冲动画）           │
 15. 玩家角色绘制（压缩拉伸）       │
    ↓                              │
requestAnimationFrame(gameLoop)  ───┘
```

### 2.3 关键实现细节

**循环启停控制** — [ParkourPage.tsx#L306-L321](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L306-L321)

```typescript
useEffect(() => {
  if (gameState !== 'playing') {
    cancelAnimationFrame(animationRef.current)  // 非 playing 状态立即终止
    return
  }
  // ...初始化 canvas 尺寸
  animationRef.current = requestAnimationFrame(gameLoop)
  return () => cancelAnimationFrame(animationRef.current)  // 卸载清理
}, [gameState, gameLoop])
```

**帧回调自注册** — [ParkourPage.tsx#L303](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L303)

```typescript
animationRef.current = requestAnimationFrame(gameLoop)  // 尾部自递归调度下一帧
```

**性能注意事项**

- 所有高频变化数据存储在 `useRef` 中（player、obstacles、fragments、scrollX、keys），避免 React re-render 干扰帧速率
- 仅 `score`、`collected`、`sceneIndex`、`showUnlocked` 等需 UI 展示的字段使用 `useState`
- `gameLoop` 通过 `useCallback` 包装，依赖项变更时重新构建闭包

---

## 3. 碰撞检测系统

### 3.1 判定算法

采用 **AABB (Axis-Aligned Bounding Box)** 轴对齐包围盒算法，即矩形相交检测。

**判定函数** — [ParkourPage.tsx#L109-L119](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L109-L119)

```typescript
checkCollision(rect1, rect2) {
  return (
    rect1.x < rect2.x + rect2.width &&   // A 的左边 < B 的右边
    rect1.x + rect1.width > rect2.x &&   // A 的右边 > B 的左边
    rect1.y < rect2.y + rect2.height &&  // A 的上边 < B 的下边
    rect1.y + rect1.height > rect2.y     // A 的下边 > B 的上边
  )
}
```

四条不等式需**同时满足**才判定为碰撞。

### 3.2 碰撞精度与边界

**实体尺寸定义** — [ParkourPage.tsx#L32-L38](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L32-L38)

| 实体类型 | 碰撞盒尺寸 (w×h) | 视觉表现 | 精度说明 |
|---------|-----------------|---------|---------|
| 玩家 | 40×40 px | 圆形 + 压缩拉伸 | 碰撞盒为正方形，视觉圆为近似，存在轻微"边角吃判定" |
| 箱子 (box) | 50×60 px | 棕色木箱 | 碰撞盒与视觉完全匹配 |
| 遮阳篷 (awning) | 80×30 px | 粉色带波浪边 | 波浪下摆(+8px) 不参与碰撞，仅矩形主体判定 |
| 推车 (cart) | 50×80 px | 青色小车 | 碰撞盒与视觉完全匹配 |
| 碎片 | 30×30 px | 金色脉冲圆 (半径15±5) | 碰撞盒为正方形，脉冲动画仅视觉效果不影响判定 |

**边界判定逻辑**

- **地面边界**：`GROUND_Y = 320`，玩家脚底 y 坐标不得超过此值
- **世界边界**：障碍物 x 坐标 `< -50` 时回收，碎片同理
- **玩家水平位置**：锁定在 x=80，仅世界向左滚动

### 3.3 玩家-障碍碰撞处理

[ParkourPage.tsx#L167-L180](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L167-L180)

```typescript
for (const obstacle of obstaclesRef.current) {
  if (checkCollision(playerRect, obstacle)) {
    player.y = obstacle.y - PLAYER_SIZE          // 将玩家"钉"在障碍顶部
    if (player.y < GROUND_Y - PLAYER_SIZE) {     // 判定是否为"高台"
      player.onGround = true                     // 站上高台，允许二次跳跃
      player.vy = 0                              // 清除垂直速度
    }
  }
}
```

**关键特性**

- 碰撞后**强制校正 y 坐标**到障碍顶部，实现"站上"效果
- 仅当障碍顶低于主地面时才标记 `onGround = true`，防止主地面上的误判
- **无死亡/掉血机制**：碰到障碍物仅被"推到顶部"，无游戏失败逻辑

### 3.4 玩家-碎片碰撞处理

[ParkourPage.tsx#L182-L202](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L182-L202)

```typescript
if (!fragment.collected && checkCollision(playerRect, fragmentRect)) {
  fragment.collected = true
  setCollected((c) => {
    if (!c.includes(fragment.storyId)) {      // 去重：同一故事只解锁一次
      unlockStory(fragment.storyId)            // 写入全局持久化 store
      setShowUnlocked(fragment.storyId)        // 触发 UI 提示
      setTimeout(() => setShowUnlocked(null), 2500)  // 2.5s 后自动隐藏
      return [...c, fragment.storyId]
    }
    return c
  })
}
```

---

## 4. 场景切换与碎片生成时序

### 4.1 场景系统

**场景配置** — [ParkourPage.tsx#L40-L44](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L40-L44)

| 索引 | 名称 | 背景色 | 强调色 | 对应故事主题 |
|------|------|--------|--------|-------------|
| 0 | 屋顶 | `#E85D2B` (橙红) | `#F4E4C1` (米白) | 屋顶语文课 / 屋顶菜园 |
| 1 | 窄巷 | `#1B4332` (深绿) | `#4ECDC4` (青绿) | 窄巷足球队 / 楼道美术课 |
| 2 | 菜市场 | `#8B5A2B` (棕褐) | `#FF6B9D` (粉红) | 菜市场早读 / 深夜公用电话 |

**切换触发逻辑** — [ParkourPage.tsx#L152-L155](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L152-L155)

```typescript
const newSceneIndex = Math.floor(scrollXRef.current / 3000) % sceneColors.length
if (newSceneIndex !== sceneIndex) {
  setSceneIndex(newSceneIndex)
}
```

每前进 **3000 像素**切换到下一场景，采用取模循环（屋顶 → 窄巷 → 菜市场 → 屋顶...）

### 4.2 实体生成时序

**生成入口** — [ParkourPage.tsx#L76-L107](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L76-L107)

**生成间隔判定**

```typescript
if (scrollX - lastSpawnRef.current > 300) {   // 每前进 300px 触发一次生成窗口
  lastSpawnRef.current = scrollX

  // 障碍生成：70% 概率
  if (Math.random() < 0.7) { ... }

  // 碎片生成：60% 概率（独立判定，可与障碍同时生成）
  if (Math.random() < 0.6) { ... }
}
```

**每 300px 窗口内的概率矩阵**

| 情况 | 概率 | 计算 |
|------|------|------|
| 仅障碍 | 28% | 0.7 × (1-0.6) |
| 仅碎片 | 18% | (1-0.7) × 0.6 |
| 障碍+碎片 | 42% | 0.7 × 0.6 |
| 都不生成 | 12% | (1-0.7) × (1-0.6) |

### 4.3 时序关系总览

```
scrollX (px)   0    300    600    900   1200   ...  3000   3300
               │      │      │      │      │           │      │
生成窗口:      ├──────┼──────┼──────┼──────┼─  ...  ───┼──────┼─
               ▼      ▼      ▼      ▼      ▼           ▼      ▼
场景:          │← 屋顶 (0)                →│← 窄巷 (1)  →│← 菜市场...
               │                           │             │
场景切换点:    0                          3000          6000
```

**关键时序约束**

1. **场景切换与生成窗口独立**：场景在 3000px 边界切换，实体生成每 300px 判定，两者互不耦合
2. **实体"属于"生成时的场景**：障碍类型随机，不绑定当前场景，因此视觉上各场景会混合出现多种障碍
3. **碎片故事池全局共享**：从 `cityStories` 数组中均匀随机选取，不按场景过滤（扩展点 ①）

---

## 5. 游戏状态管理

### 5.1 状态定义

```typescript
type GameState = 'idle' | 'playing' | 'paused'
```

> **注意**：代码中未显式使用 `'paused'` 字符串，但行为上存在"暂停"语义——游戏运行中点击"暂停"按钮实际设置 `gameState = 'idle'`

### 5.2 状态转换表

| 起始状态 | 触发条件 | 目标状态 | 副作用 |
|---------|---------|---------|--------|
| idle | 初次加载 / 页面挂载 | idle | 渲染开始遮罩，animation loop 未启动 |
| idle (score=0) | 点击「开始跑酷」按钮 | playing | `resetGame()` → 启动 rAF 循环 |
| idle (score>0) | 点击「继续」按钮 | playing | **不重置**游戏数据 → 恢复 rAF 循环 |
| playing | 点击「暂停」按钮 | idle | `cancelAnimationFrame()` 终止循环，保留所有状态 |
| playing (any) | 点击「重来」按钮 | idle | `resetGame()` 清空全部数据，循环已在状态变更时终止 |
| idle (any) | 点击「重来」按钮 | idle | `resetGame()` 清空全部数据 |
| 任意 | 组件卸载 | (销毁) | useEffect cleanup → `cancelAnimationFrame()` |

### 5.3 转换副作用详解

**启动游戏 (idle → playing)**

按钮逻辑 — [ParkourPage.tsx#L403-L411](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L403-L411)

```typescript
onClick={() => {
  if (gameState === 'idle' && score === 0) resetGame()  // 仅全新开局才重置
  setGameState('playing')                                // 触发 useEffect 启动循环
}}
```

**暂停游戏 (playing → idle)**

按钮逻辑 — [ParkourPage.tsx#L390-L398](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L390-L398)

```typescript
onClick={() => setGameState('idle')}  // useEffect 内 cancelAnimationFrame 生效
```

**重置游戏 (resetGame)**

[ParkourPage.tsx#L65-L74](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L65-L74)

```typescript
resetGame = () => {
  playerRef.current    = { x: 80, y: GROUND_Y - PLAYER_SIZE, vy: 0, onGround: true }
  obstaclesRef.current = []         // 清空障碍数组
  fragmentsRef.current = []         // 清空碎片数组
  scrollXRef.current   = 0          // 卷轴归零
  lastSpawnRef.current = 0
  setScore(0)                       // 距离/分数归零
  setCollected([])                  // 本局已收集故事归零
  setSceneIndex(0)                  // 回到屋顶场景
}
```

> **注意**：`resetGame` 不清空全局持久化的 `cityStories.unlocked` 状态，解锁进度跨局保留。

### 5.4 状态判定与 UI 表现

**开始遮罩显示条件** — [ParkourPage.tsx#L438](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L438)

```typescript
gameState === 'idle' && score === 0   // 仅 idle+零分时显示"准备好了吗？"
```

这意味着：

- 暂停后 (idle + score>0) 不显示遮罩，直接看到静止的画面
- 「重来」按钮需设置 `score > 0` 才可见 — [ParkourPage.tsx#L413](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L413)

---

## 6. 关键数据流

### 6.1 碎片收集 → 故事解锁 数据流

```
                         ┌──────────────────────────────────┐
                         │  cityStories (全局持久化数据)    │
                         │  来源: cityStories.ts 初始值     │
                         │  存储: zustand + localStorage   │
                         └─────────────┬────────────────────┘
                                       │
          ┌────────────────────────────┤
          │                            │
          ▼                            ▼
  ParkourPage 读取                StoriesPage 读取
  (生成碎片时随机抽样)            (渲染故事列表)
          │                            │
          ▼                            ▼
  fragmentsRef 活跃碎片池        cityStories.unlocked 标志
  (x, y, storyId, collected)         │
          │                            │
     碰撞检测                          │
          │                            │
          └───────────► unlockStory(storyId) ◄───────────┘
                              │
                              ▼
                     set({ cityStories: map(s => 
                       s.id===storyId ? {...s, unlocked:true} : s) })
```

**全局 Store 接口** — [useAppStore.ts#L13-L61](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/store/useAppStore.ts#L13-L61)

```typescript
interface AppState {
  cityStories: CityStory[]            // 故事列表 + 解锁状态
  unlockStory: (storyId: string) => void  // 解锁动作
  // ... 其他跨页面状态
}
```

持久化配置：`persist(..., { name: 'street-museum-storage' })`，所有状态写入 `localStorage`。

### 6.2 输入数据流

```
键盘事件 (window)              移动端触控 (DOM)
    │                                │
    ├─ keydown ──► keysRef[key]=true ◄── onTouchStart/onMouseDown
    ├─ keyup   ──► keysRef[key]=false ◄── onTouchEnd/onMouseUp/onMouseLeave
    │
    ▼
  gameLoop 每帧读取 keysRef
    ├─ 'ArrowUp' | ' ' | 'w'  → 跳跃（仅 onGround 时生效）
    └─ 'ArrowDown' | 's'       → 快速下落（仅空中时生效）
```

输入事件监听器注册 — [ParkourPage.tsx#L323-L338](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L323-L338)

> **设计特点**：输入状态写入 `useRef`，不触发 React 渲染，直接在 gameLoop 中同步读取，避免键盘事件与帧不同步。

---

## 7. 核心常量与调参入口

[ParkourPage.tsx#L32-L38](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L32-L38)

| 常量 | 值 | 含义 | 调整效果 |
|------|----|------|---------|
| `GAME_WIDTH` | 800 | Canvas 逻辑宽度 | 影响可视范围与生成位置 |
| `GAME_HEIGHT` | 400 | Canvas 逻辑高度 | 影响跳跃空间 |
| `PLAYER_SIZE` | 40 | 玩家碰撞盒边长 | 碰撞判定敏感性 |
| `GRAVITY` | 0.8 | 每帧重力加速度 (px/frame²) | 增大=跳跃更矮更短 |
| `JUMP_FORCE` | -15 | 跳跃初速度 (px/frame) | 增大=跳得更高 |
| `GROUND_Y` | 320 | 地面 y 坐标 | 地面位置 |
| `SCROLL_SPEED` | 4 | 每帧卷轴速度 (px/frame) | 增大=游戏更快 |

**其他可调参数**

- 生成间距：`300px` — [ParkourPage.tsx#L79](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L79)

- 障碍生成概率：`0.7` — [ParkourPage.tsx#L82](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L82)

- 碎片生成概率：`0.6` — [ParkourPage.tsx#L95](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L95)

- 场景切换间距：`3000px` — [ParkourPage.tsx#L152](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L152)

- 解锁提示时长：`2500ms` — [ParkourPage.tsx#L195](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L195)

---

## 8. 现有扩展点标注

以下位置已为功能扩展预留了代码结构或存在明确的扩展潜力：

### 扩展点 ①：场景与障碍/碎片的绑定

**位置**

- 实体生成：[ParkourPage.tsx#L76-L107](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L76-L107)

- 场景定义：[ParkourPage.tsx#L40-L44](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L40-L44)

- 故事类型：[types/index.ts#L54-L60](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/types/index.ts#L54-L60) 中 `CityFragment.type` 已定义 `'屋顶' | '窄巷' | '菜市场'` 但未使用

**扩展方向**

根据当前 `sceneIndex` 决定生成的障碍类型与故事池，例如：

- 屋顶场景只生成 `box`（堆放在屋顶的箱子）
- 窄巷场景生成 `awning`（两侧的遮阳篷）
- 菜市场场景生成 `cart`（小推车）
- 碎片从对应场景的故事子集中抽样（使用 `CityStory.location` 或增加分类字段）

### 扩展点 ②：游戏失败/生命值系统

**位置**

- 碰撞处理：[ParkourPage.tsx#L167-L180](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L167-L180)

**扩展方向**

当前碰到障碍会被"顶上去"，可增加以下逻辑：

- 添加 `lives` 状态与生命值显示
- 从侧面撞到障碍（`player.x + PLAYER_SIZE - 5 < obstacle.x` 判定方向）时 `lives--`
- `lives === 0` 时进入 `'gameover'` 状态
- 游戏结束画面展示本局收集、距离、解锁的新故事

### 扩展点 ③：暂停状态语义化

**位置**

- 状态定义：[ParkourPage.tsx#L48](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L48)

- 暂停按钮：[ParkourPage.tsx#L390-L398](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L390-L398)

**扩展方向**

引入显式 `'paused'` 状态，区别于初始态 `'idle'`：

| 状态 | 显示内容 |
|------|---------|
| idle + score=0 | 开始遮罩（准备好了吗？） |
| paused + score>0 | 暂停遮罩 + "继续"按钮 |
| playing | 游戏画面 |

### 扩展点 ④：左右移动（预留键位）

**位置**

- 输入提示：[ParkourPage.tsx#L515-L520](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L515-L520) 标注 ArrowLeft/ArrowRight 为「预留」

**扩展方向**

在 gameLoop 中添加水平移动逻辑

```typescript
if (keysRef.current['ArrowLeft'])  player.x = Math.max(20, player.x - 3)
if (keysRef.current['ArrowRight']) player.x = Math.min(200, player.x + 3)
```

允许玩家在屏幕左右 20~200px 范围内调整位置，增加躲避操作深度。

### 扩展点 ⑤：帧率无关的时间步长

**位置**

- gameLoop：[ParkourPage.tsx#L121-L304](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L121-L304)

**扩展方向**

当前所有位移基于「每帧固定像素」，在 60fps 与 144fps 显示器上游戏速度不同。可引入 deltaTime：

```typescript
let lastTime = performance.now()
const gameLoop = (now: number) => {
  const dt = Math.min((now - lastTime) / 16.67, 2)  // 以 60fps 为基准
  lastTime = now
  player.y += player.vy * dt
  scrollXRef.current += SCROLL_SPEED * dt
  // ...所有物理量乘以 dt
}
```

### 扩展点 ⑥：碎片视觉差异化

**位置**

- 碎片绘制：[ParkourPage.tsx#L262-L278](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L262-L278)

**扩展方向**

当前所有碎片统一为金色圆形，可根据 `fragment.storyId` 映射不同图标/颜色，或根据场景使用不同强调色脉冲，提升辨识度与收集满足感。

### 扩展点 ⑦：无障碍碰撞类型区分

**位置**

- 玩家-障碍碰撞：[ParkourPage.tsx#L167-L180](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx#L167-L180)

**扩展方向**

`awning`（遮阳篷，高度仅 30px）位于玩家头顶上方，理论上是"从下方穿过会撞到"，但当前 AABB 检测与箱子逻辑相同。可给 obstacle 增加 `passable` 字段，标记遮阳篷为"仅头顶碰撞，侧面可穿过"。

---

## 9. 跨页面交互

跑酷模块与以下页面存在数据交互：

| 页面 | 关联方式 | 关键数据 |
|------|---------|---------|
| [StoriesPage.tsx](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/StoriesPage.tsx) | 路由 `/parkour/stories`，共享 `cityStories` 全局状态 | 解锁进度 `cityStories[i].unlocked` |
| [StoriesPage → 城市故事数据](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/data/cityStories.ts) | 静态数据源，6 个城市故事 | `id / title / location / content / unlocked` |

---

## 10. 文件索引

| 文件路径 | 角色 |
|---------|------|
| [src/pages/ParkourPage.tsx](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/ParkourPage.tsx) | 跑酷游戏主页面（核心逻辑全部在此） |
| [src/pages/StoriesPage.tsx](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/pages/StoriesPage.tsx) | 城市故事集展示页（跑酷收集成果的展示） |
| [src/store/useAppStore.ts](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/store/useAppStore.ts) | 全局状态管理（zustand + persist） |
| [src/data/cityStories.ts](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/data/cityStories.ts) | 城市故事初始数据（6 条） |
| [src/types/index.ts](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/types/index.ts) | TypeScript 类型定义（CityStory 等） |
| [src/components/PageWrapper.tsx](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/components/PageWrapper.tsx) | 页面通用布局（入场动画） |
| [src/components/Tape.tsx](file:///Users/zqj/Desktop/zqj-62/zqj-62-代码理解-27/zqj-62-27/src/components/Tape.tsx) | 装饰胶带组件（贴纸风格 UI） |
