# 小朋友下樓梯 (Kids Descend Stairs)

> Last updated | 上次更新: 2026-04-13
> Analysis version | 分析版本: 1.0

---

## 📁 Project Overview | 專案概覽

| Item | 項目 | Details | 詳情 |
|------|------|---------|------|
| **Type** | 類型 | Single-file HTML5 Game | 單檔 HTML5 遊戲 |
| **Files** | 檔案 | `index.html` (1000 lines) | `index.html` (1000 行) |
| **Tech Stack** | 技術堆疊 | Pure HTML/CSS/JS, Canvas API, Google Fonts | 純 HTML/CSS/JS、Canvas API、Google Fonts |
| **Status** | 狀態 | Complete, playable game | 已完成、可遊玩 |

---

## 🎮 Game Features | 遊戲特色

### Core Gameplay | 核心玩法

- **Objective** | 目標: Descend through 10 floors while collecting coins, defeating enemies, and surviving | 穿越 10 層樓梯，收集金幣、擊敗敵人並存活下來
- **Controls** | 控制:
  - `←` `→` / `A` `D`: Move left/right | 左右移動
  - `↑` / `W` / `Space`: Jump | 跳躍
  - `↓`: Kick enemies (when on ground) | 踢擊敵人（站立時）

### Game Mechanics | 遊戲機制

| Feature | 功能 | Description | 說明 |
|---------|------|-------------|------|
| **Scoring** | 分數 | Coins (+100), enemies (+100-150), floor bonus (+500), remaining lives bonus | 金幣 (+100)、敵人 (+100-150)、樓層獎勵 (+500)、剩餘生命獎勵 |
| **Lives** | 生命 | 3 lives, hearts displayed in UI | 3 條生命，UI 顯示心形 |
| **Floor progression** | 樓層進度 | 10 floors total, procedural generation | 共 10 層，隨機生成 |
| **Power-ups** | 道具 | Heart (extra life), Star (invincibility 10s), Clock (time extension) | 心型 (額外生命)、星星 (無敵 10 秒)、時鐘 (時間延長) |

### Visual Style | 視覺風格

- **Theme** | 主題: Retro pixel art aesthetic with "Press Start 2P" font | 復古像素藝術風格，使用 "Press Start 2P" 字體
- **Color palette** | 配色: Purple/indigo gradient background (#1a0a2e → #2d1b69), gold accents (#FFD700) | 紫/靛藍漸變背景 (#1a0a2e → #2d1b69)，金色點綴 (#FFD700)
- **Rendering** | 渲染: Canvas 2D with pixel-art style (image-rendering: pixelated) | Canvas 2D 搭配像素藝術風格 (image-rendering: pixelated)

### Characters & Entities | 角色與實體

1. **Player** | 玩家: Little girl with dress (24x32px) | 穿洋裝的小女孩 (24x32px)
   - Walking animation | 行走動畫
   - Kicking animation | 踢擊動畫
   - Invincibility flash | 無敵閃爍效果
   - Star mode glow effect | 星星模式發光效果

2. **Enemies** | 敵人:
   - **Turtle** | 烏龜: Green shell, slower (100 pts) | 綠色龜殼，速度較慢 (100 分)
   - **Crab** | 螃蟹: Red body with claws, faster (150 pts) | 紅色身體帶鉗子，速度較快 (150 分)
   - Can be kicked or jumped on | 可被踢或踩

3. **Collectibles** | 收集物:
   - Gold coins (animated shine) | 金幣 (動態閃爍)
   - Hearts, Stars, Clocks (power-ups) | 心型、星星、時鐘 (道具)

4. **Platforms** | 平台:
   - Main floor per level (800x20px) | 每層主地面 (800x20px)
   - Random floating platforms (80-200x16px) | 隨機浮動平台 (80-200x16px)
   - Gradient shading with highlight | 漸變陰影搭配高光

### Screens | 畫面

- **Title Screen** | 標題畫面: Game title, instructions, "Press Space to Start" | 遊戲標題、操作說明、「按空格開始」
- **Game Over Screen** | 遊戲結束畫面: Final score display | 最終分數顯示
- **Win Screen** | 勝利畫面: Congratulations with bonus points | 祝賀訊息與獎勵分數

---

## 🔧 Technical Architecture | 技術架構

### Game Loop | 遊戲迴圈

```
requestAnimationFrame → update() → draw()
```

### Core Functions | 核心函數

| Function | 函數 | Purpose | 用途 |
|----------|------|---------|------|
| `startGame()` | 初始化遊戲狀態，生成第一層 |
| `generateFloor(n)` | 隨機生成平台、敵人、金幣、道具 |
| `update()` | 處理輸入、物理、碰撞、鏡頭、進度 |
| `draw()` | 渲染所有遊戲元素到畫布 |
| `checkCollision(a, b)` | AABB 碰撞檢測 |
| `loseLife()` | 處理玩家死亡、重生或遊戲結束 |
| `spawnXYZParticles()` | 視覺效果 |

### Physics Constants | 物理常數

```
GRAVITY = 0.5
JUMP_FORCE = -13
MOVE_SPEED = 5
MAX_FALL_SPEED = 15
FLOOR_HEIGHT = 120
TOTAL_FLOORS = 10
```

---

## 📝 Modification Log | 修改日誌

> Automatic tracking | 自動追蹤: See below for hook setup | 請參考下方 hook 設定

| Date | 日期 | Version | 版本 | Description | 說明 |
|------|------|---------|------|-------------|------|
| 2026-04-13 | 2026-04-13 | 1.0 | 1.0 | Initial analysis and documentation | 初始分析與文件 |

---

## 🔗 Hook Setup (Auto-update) | Hook 設定（自動更新）

### Option 1: Git Hooks (Recommended) | 選項 1：Git Hooks（推薦）

If you initialize a git repository, you can use a post-commit hook to auto-update this log: | 如果你初始化 git 仓库，可使用 post-commit hook 自動更新此日誌:

```bash
# Initialize git
git init
git add .
git commit -m "Initial commit"

# Create post-commit hook
mkdir -p .git/hooks
```

Create `.git/hooks/post-commit`: | 建立 `.git/hooks/post-commit`:
```bash
#!/bin/bash
# Auto-update PROJECT.md modification log
date +"%Y-%m-%d" | xargs -I {} sed -i "s/Last updated:.*/Last updated: 2026-04-13{}/" PROJECT.md
```

### Option 2: File Watcher (VS Code Extension) | 選項 2：檔案監聽（VS Code 擴充）

Install "File Watcher" extension or use approach: | 安裝 "File Watcher" 擴充或使用以下方式:

1. **VS Code**: Use `File Watcher` extension | 使用 `File Watcher` 擴充
2. **Setup**: Watch `index.html` changes → append to modification log | 監聽 `index.html` 變更 → 附加到修改日誌

### Option 3: Manual (Simplest) | 選項 3：手動（最簡單）

Just manually update this log when making changes. Recommended workflow: | 變更時手動更新日誌。建議流程:
1. Make your changes to `indexhtml` | 對 `index.html` 進行修改
2. Update the modification log above with date and description | 在上方修改日誌中更新日期與說明

---

## 🚀 Future Enhancements | 未來優化

Possible improvements to consider: | 可考慮的優化項目:
- [ ] Add sound effects / background music | 新增音效 / 背景音樂
- [ ] Add level persistence (save/load) | 新增關卡儲存功能
- [ ] Add difficulty levels | 新增難度等級
- [ ] Add mobile touch controls | 新增手機觸控
- [ ] Split into multiple files (CSS, JS separation) | 拆分為多個檔案 (CSS、JS 分離)
- [ ] Add unit tests for game logic | 新增遊戲邏輯單元測試

---

*End of Documentation | 文件結束*