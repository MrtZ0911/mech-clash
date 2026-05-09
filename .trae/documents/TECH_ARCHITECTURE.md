# 像素风机甲对战游戏 - 技术架构文档

## 1. 系统概述

### 1.1 项目背景
本项目是一款基于HTML5 Canvas的2D像素风格双人机甲对战游戏，无需外部依赖，单文件实现。

### 1.2 技术选型
- **渲染引擎**: HTML5 Canvas 2D API
- **编程语言**: JavaScript (ES6+)
- **样式方案**: 内联CSS
- **文件结构**: 单HTML文件
- **目标帧率**: 60 FPS

---

## 2. 系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────┐
│              GameContainer                    │
│  ┌─────────────────────────────────────┐    │
│  │         GameEngine                   │    │
│  │  ┌─────────┐  ┌──────────────────┐  │    │
│  │  │InputMgr │  │ StateManager    │  │    │
│  │  └─────────┘  └──────────────────┘  │    │
│  │  ┌─────────┐  ┌──────────────────┐  │    │
│  │  │Physics  │  │ CollisionSystem  │  │    │
│  │  └─────────┘  └──────────────────┘  │    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │         GameObjects                  │    │
│  │  ┌───────────┐  ┌───────────────┐  │    │
│  │  │  Player1  │  │   Player2     │  │    │
│  │  │ (MECH_RED)│  │ (MECH_BLUE)   │  │    │
│  │  └───────────┘  └───────────────┘  │    │
│  │  ┌─────────────────────────────────┐│    │
│  │  │    Platforms[] + Particles[]   ││    │
│  │  └─────────────────────────────────┘│    │
│  └─────────────────────────────────────┘    │
│  ┌─────────────────────────────────────┐    │
│  │         UI Layer                     │    │
│  │  ┌─────────┐  ┌────────┐  ┌──────┐ │    │
│  │  │  HUD    │  │ Screens│  │Effects│ │    │
│  │  └─────────┘  └────────┘  └──────┘ │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

### 2.2 核心模块说明

#### GameEngine (游戏引擎)
```javascript
class GameEngine {
  - canvas: HTMLCanvasElement
  - ctx: CanvasRenderingContext2D
  - lastTime: number
  - deltaTime: number
  - gameState: GameState
  
  + init(): void
  + update(deltaTime): void
  + render(): void
  + gameLoop(timestamp): void
  + start(): void
  + reset(): void
}
```

#### InputManager (输入管理)
```javascript
class InputManager {
  - keys: Map<string, boolean>
  - player1Keys: Object
  - player2Keys: Object
  
  + init(): void
  + handleKeyDown(event): void
  + handleKeyUp(event): void
  + isKeyPressed(player, action): boolean
}
```

#### PhysicsEngine (物理引擎)
```javascript
class PhysicsEngine {
  - gravity: number = 0.8
  - friction: number = 0.9
  
  + applyGravity(entity): void
  + updatePosition(entity): void
  + checkPlatformCollision(entity, platforms): void
  + checkAttackCollision(attacker, defender): CollisionResult
}
```

#### StateManager (状态管理)
```javascript
enum GameState {
  MENU,
  PLAYING,
  PAUSED,
  GAME_OVER
}

class StateManager {
  - currentState: GameState
  - transition(newState): void
}
```

---

## 3. 游戏对象设计

### 3.1 Player (玩家机甲)

```javascript
class Player {
  // 位置与尺寸
  x: number
  y: number
  width: number = 64
  height: number = 80
  
  // 运动属性
  velocityX: number
  velocityY: number
  speed: number = 5
  jumpForce: number = 15
  isGrounded: boolean
  facingRight: boolean
  
  // 战斗属性
  health: number = 100
  maxHealth: number = 100
  isAttacking: boolean
  isDefending: boolean
  isHurt: boolean
  attackCooldown: number = 0
  defendCooldown: number = 0
  specialCooldown: number = 0
  
  // 动画状态
  currentAnimation: AnimationType
  animationFrame: number
  animationTimer: number
  
  // 颜色方案
  colorScheme: ColorScheme
  
  // 方法
  + update(deltaTime, input, platforms): void
  + move(direction): void
  + jump(): void
  + attack(): void
  + defend(): void
  + specialAttack(): void
  + takeDamage(amount): void
  + render(ctx): void
  + getHitbox(): Rectangle
}
```

### 3.2 Platform (平台)

```javascript
class Platform {
  x: number
  y: number
  width: number
  height: number = 20
  
  + render(ctx): void
  + getBounds(): Rectangle
}
```

### 3.3 Particle (粒子效果)

```javascript
class Particle {
  x: number
  y: number
  vx: number
  vy: number
  life: number
  maxLife: number
  color: string
  size: number
  
  + update(deltaTime): void
  + render(ctx): void
  + isDead(): boolean
}
```

### 3.4 DamageNumber (伤害数字)

```javascript
class DamageNumber {
  x: number
  y: number
  value: number
  life: number
  vy: number
  
  + update(deltaTime): void
  + render(ctx): void
}
```

---

## 4. 精灵渲染系统

### 4.1 机甲绘制策略

使用Canvas API直接绘制像素风格机甲：

```javascript
// 绘制单个像素块
function drawPixelBlock(ctx, x, y, size, color) {
  ctx.fillStyle = color;
  ctx.fillRect(Math.floor(x), Math.floor(y), size, size);
}

// 机甲颜色方案
const MECH_COLORS = {
  RED: {
    primary: '#8B0000',      // 深红
    secondary: '#FF4500',     // 橙红
    accent: '#FFD700',        // 金色
    highlight: '#FF6347',     // 浅红
    dark: '#4A0000'           // 暗红
  },
  BLUE: {
    primary: '#00008B',      // 深蓝
    secondary: '#4169E1',     // 皇家蓝
    accent: '#C0C0C0',        // 银色
    highlight: '#00CED1',     // 青色
    dark: '#00004B'           // 暗蓝
  }
};
```

### 4.2 机甲结构绘制

```javascript
// 机甲部件绘制顺序
function drawMech(ctx, player) {
  // 1. 腿部
  drawLegs(ctx, player);
  // 2. 躯干
  drawTorso(ctx, player);
  // 3. 手臂
  drawArms(ctx, player);
  // 4. 头部
  drawHead(ctx, player);
  // 5. 特效层
  if (player.isDefending) drawShield(ctx, player);
  if (player.isAttacking) drawAttackEffect(ctx, player);
}
```

### 4.3 动画帧定义

```javascript
const ANIMATIONS = {
  IDLE: {
    frames: 4,
    duration: 250, // ms per frame
    data: [...] // 位置偏移数据
  },
  WALK: {
    frames: 6,
    duration: 100,
    data: [...]
  },
  ATTACK: {
    frames: 4,
    duration: 80,
    data: [...]
  },
  DEFEND: {
    frames: 3,
    duration: 50,
    data: [...]
  },
  HURT: {
    frames: 3,
    duration: 100,
    data: [...]
  },
  JUMP: {
    frames: 4,
    duration: 50,
    data: [...]
  }
};
```

---

## 5. 碰撞检测系统

### 5.1 AABB碰撞检测

```javascript
function checkAABBCollision(rect1, rect2) {
  return (
    rect1.x < rect2.x + rect2.width &&
    rect1.x + rect1.width > rect2.x &&
    rect1.y < rect2.y + rect2.height &&
    rect1.y + rect1.height > rect2.y
  );
}
```

### 5.2 平台碰撞检测

```javascript
function checkPlatformCollision(player, platforms) {
  player.isGrounded = false;
  
  for (const platform of platforms) {
    // 仅在下落时检测平台碰撞
    if (player.velocityY >= 0) {
      const playerBottom = player.y + player.height;
      const playerBottomPrev = playerBottom - player.velocityY;
      
      if (
        playerBottomPrev <= platform.y &&
        playerBottom >= platform.y &&
        player.x + player.width > platform.x &&
        player.x < platform.x + platform.width
      ) {
        player.y = platform.y - player.height;
        player.velocityY = 0;
        player.isGrounded = true;
        break;
      }
    }
  }
}
```

### 5.3 攻击碰撞检测

```javascript
function checkAttackHit(attacker, defender) {
  if (!attacker.isAttacking || attacker.attackFrame < 2) return false;
  
  const attackBox = {
    x: attacker.facingRight ? attacker.x + attacker.width : attacker.x - 50,
    y: attacker.y + 20,
    width: 50,
    height: 40
  };
  
  return checkAABBCollision(attackBox, defender.getHitbox());
}
```

---

## 6. 战斗系统

### 6.1 伤害计算

```javascript
function calculateDamage(attacker, defender, attackType) {
  let baseDamage = 0;
  
  switch(attackType) {
    case 'NORMAL':
      baseDamage = 10;
      break;
    case 'SPECIAL':
      baseDamage = 25;
      break;
  }
  
  if (defender.isDefending) {
    return Math.floor(baseDamage * 0.3); // 防御减伤70%
  }
  
  return baseDamage;
}
```

### 6.2 冷却系统

```javascript
// 冷却时间（毫秒）
const COOLDOWNS = {
  ATTACK: 500,
  DEFEND: 2000,
  DEFEND_DURATION: 1500,
  SPECIAL: 3000
};
```

---

## 7. UI系统

### 7.1 HUD布局

```
┌─────────────────────────────────────────────────────┐
│  [P1血条]                           [P2血条]         │
│  烈焰雷霆                           寒冰守卫          │
│  [技能1][技能2]                     [技能1][技能2]    │
├─────────────────────────────────────────────────────┤
│                                                     │
│                                                     │
│                    [战斗区域]                        │
│                                                     │
│                                                     │
├─────────────────────────────────────────────────────┤
│              ⏱ 99                                   │
└─────────────────────────────────────────────────────┘
```

### 7.2 血条绘制

```javascript
function drawHealthBar(ctx, x, y, width, height, health, maxHealth, color) {
  // 背景
  ctx.fillStyle = '#1a1a1a';
  ctx.fillRect(x, y, width, height);
  
  // 血量
  const healthWidth = (health / maxHealth) * (width - 4);
  const gradient = ctx.createLinearGradient(x, y, x + width, y);
  gradient.addColorStop(0, color);
  gradient.addColorStop(1, shadeColor(color, -30));
  
  ctx.fillStyle = gradient;
  ctx.fillRect(x + 2, y + 2, healthWidth, height - 4);
  
  // 边框
  ctx.strokeStyle = '#ffffff';
  ctx.lineWidth = 2;
  ctx.strokeRect(x, y, width, height);
  
  // 像素装饰
  drawPixelCorners(ctx, x, y, width, height);
}
```

### 7.3 像素字体渲染

```javascript
// 简化的像素字体（5x7点阵）
const PIXEL_FONT = {
  'A': [0x7C, 0x12, 0x11, 0x12, 0x7C],
  'B': [0x7F, 0x49, 0x49, 0x49, 0x36],
  // ... 完整字母表
};

function drawPixelText(ctx, text, x, y, scale = 2, color = '#ffffff') {
  let offsetX = 0;
  for (const char of text.toUpperCase()) {
    const charData = PIXEL_FONT[char];
    if (charData) {
      for (let row = 0; row < 7; row++) {
        for (let col = 0; col < 8; col++) {
          if (charData[row] & (0x80 >> col)) {
            ctx.fillStyle = color;
            ctx.fillRect(
              x + offsetX + col * scale,
              y + row * scale,
              scale,
              scale
            );
          }
        }
      }
    }
    offsetX += 8 * scale;
  }
}
```

---

## 8. 特效系统

### 8.1 粒子系统

```javascript
class ParticleSystem {
  particles: Particle[]
  
  + emit(x, y, count, config): void
  + emitExplosion(x, y): void
  + emitHit(x, y): void
  + emitDefend(x, y): void
  + update(deltaTime): void
  + render(ctx): void
}

const PARTICLE_CONFIGS = {
  explosion: {
    count: 20,
    speed: 8,
    life: 500,
    colors: ['#FF4500', '#FFD700', '#FF6347', '#FFFFFF'],
    size: 4
  },
  hit: {
    count: 10,
    speed: 5,
    life: 300,
    colors: ['#FFFFFF', '#FFFF00'],
    size: 3
  },
  defend: {
    count: 15,
    speed: 3,
    life: 400,
    colors: ['#00CED1', '#4169E1', '#87CEEB'],
    size: 2
  }
};
```

### 8.2 屏幕震动

```javascript
class ScreenShake {
  intensity: number
  duration: number
  offsetX: number
  offsetY: number
  
  + trigger(intensity, duration): void
  + update(deltaTime): void
  + apply(ctx): void
}
```

---

## 9. 游戏状态流程

### 9.1 状态机

```
┌─────────┐
│  MENU   │ ←──────────────────┐
└────┬────┘                    │
     │ SPACE pressed           │
     ↓                         │
┌─────────┐                    │
│ PLAYING │                    │
└────┬────┘                    │
     │ health <= 0             │
     ↓                         │
┌─────────┐                    │
│ GAME_OVER│ ──── SPACE ────────┘
└─────────┘
```

### 9.2 游戏循环

```javascript
function gameLoop(timestamp) {
  const deltaTime = timestamp - lastTime;
  lastTime = timestamp;
  
  // 清屏
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  // 更新
  if (gameState === 'PLAYING') {
    updateInput();
    updatePlayers(deltaTime);
    updateParticles(deltaTime);
    updateEffects(deltaTime);
    checkGameOver();
  }
  
  // 渲染
  renderBackground();
  renderPlatforms();
  renderPlayers();
  renderParticles();
  renderUI();
  applyPostEffects();
  
  requestAnimationFrame(gameLoop);
}
```

---

## 10. 性能优化策略

### 10.1 渲染优化
- 使用脏矩形渲染（仅更新变化区域）
- 精灵缓存到离屏Canvas
- 批量绘制相同类型的元素

### 10.2 碰撞检测优化
- 空间分区：简单网格划分
- 预过滤：先检查距离再精确碰撞

### 10.3 内存优化
- 对象池：粒子和伤害数字复用
- 避免每帧创建新对象

---

## 11. 文件结构

### 11.1 单文件结构

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>MECH CLASH</title>
  <style>
    /* 基础样式 */
    /* CRT效果 */
    /* 响应式布局 */
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>
  
  <script>
    // ========== 常量定义 ==========
    // ========== 工具函数 ==========
    // ========== 类定义 ==========
    // ========== 游戏逻辑 ==========
    // ========== 初始化 ==========
  </script>
</body>
</html>
```

---

## 12. 验收检查清单

### 功能验收
- [ ] 游戏循环正常 (60 FPS)
- [ ] 键盘输入正确响应
- [ ] 机甲移动流畅
- [ ] 跳跃物理正确
- [ ] 平台碰撞正确
- [ ] 攻击判定正确
- [ ] 防御减伤正确
- [ ] 血量显示正确
- [ ] 游戏结束判定正确
- [ ] 重新开始功能正常

### 视觉验收
- [ ] 像素风格一致
- [ ] 机甲颜色区分明显
- [ ] 动画流畅
- [ ] 特效清晰
- [ ] UI可读

### 性能验收
- [ ] 无内存泄漏
- [ ] 无明显卡顿
- [ ] 响应式良好

---

## 13. 后续扩展方向

1. **音效系统**: Web Audio API 实现音效
2. **联机模式**: WebSocket 实现网络对战
3. **更多机甲**: 不同属性和技能的机甲
4. **关卡系统**: 多个战斗场景
5. **升级系统**: 战斗后升级机甲属性
