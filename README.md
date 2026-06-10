# 🎮 坦克大战 (Tank Battle)

经典 FC 坦克大战的 HTML5 复刻版，纯前端实现，无需任何依赖。

## 🎯 游戏特性

- 🎨 Canvas 渲染，流畅的像素风格画面
- 🕹️ 键盘操控，支持方向键和 WASD
- 🧱 可破坏的砖墙和不可破坏的钢墙
- 💧 水域地形（阻挡坦克，子弹可飞过）
- 🦅 守护基地（鹰标），基地被摧毁则游戏结束
- 🤖 多种敌人：普通坦克、快速坦克、装甲坦克（2条命）
- 📈 多个关卡，难度递增
- 💥 击杀特效和爆炸动画
- ❤️ 生命系统（3条命）
- ⏸️ 暂停功能

## 🕹️ 操作方式

| 按键 | 功能 |
|------|------|
| `↑ ↓ ← →` / `W A S D` | 移动坦克 |
| `空格` / `J` | 发射子弹 |
| `P` | 暂停/继续 |
| `R` | 游戏结束后重新开始 |

## 🚀 快速开始

直接用浏览器打开 `index.html` 即可开始游戏！

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/tank-battle.git
cd tank-battle

# 用浏览器打开
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux

# 或者直接用 Python 启动本地服务器
python -m http.server 8000
# 访问 http://localhost:8000
```

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（HTML + CSS + JS）
└── README.md     # 项目说明
```

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- CSS3

## 📝 游戏规则

1. 消灭所有敌方坦克即可过关
2. 每关20辆敌方坦克
3. 保护下方的鹰标基地不被摧毁
4. 玩家有3条生命
5. 击杀不同类型敌人获得不同分数：
   - 普通坦克：100分
   - 快速坦克：200分
   - 装甲坦克：300分

🤖 Generated with [Claude Code](https://claude.com/claude-code)
