# 🔥 坦克大战 (Tank Battle)

一个用纯 HTML + CSS + JavaScript 实现的经典坦克大战游戏。

## 🎮 在线游玩

直接在浏览器中打开 `index.html` 即可开始游戏！

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `空格` | 发射子弹 |
| `P` | 暂停/继续 |

## 🎯 游戏规则

- 控制绿色坦克消灭所有红色敌方坦克
- 保护基地（金色星星）不被摧毁
- 每关需要消灭一定数量的敌人才能进入下一关
- 随着关卡提升，敌人速度和数量会增加
- 共有 3 条生命

## 🏗️ 技术栈

- HTML5 Canvas
- 原生 JavaScript（ES6+）
- CSS3

## 📁 文件结构

```
tank-battle/
├── index.html    # 主游戏文件（包含所有代码）
└── README.md     # 项目说明
```

## 🚀 本地运行

```bash
# 克隆仓库
git clone https://github.com/你的用户名/tank-battle.git

# 进入目录
cd tank-battle

# 用浏览器打开
open index.html
```

或者使用本地服务器：

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

然后访问 `http://localhost:8080`

## 📝 特性

- ✅ 经典坦克大战玩法
- ✅ 智能敌人 AI（自动寻路、追踪玩家）
- ✅ 多种地形（砖墙、钢墙、水域、草地）
- ✅ 粒子爆炸特效
- ✅ 关卡递进系统
- ✅ 暂停功能
- ✅ 响应式操作支持

## 📄 License

MIT License - 自由使用和修改。
