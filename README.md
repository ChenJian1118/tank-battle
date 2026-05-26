# 坦克大战 Tank Battle

一个用纯 HTML5 Canvas + 原生 JS 写的单文件坦克大战，无构建、无依赖，双击 `index.html` 直接玩。

## 在线试玩

把仓库部署到 GitHub Pages 即可：仓库 Settings → Pages → Branch 选 `main` / root，访问 `https://<用户名>.github.io/<仓库名>/`。

## 操作

| 按键 | 作用 |
|------|------|
| ↑ ↓ ← → | 移动 |
| 空格 | 射击 |
| P | 暂停 / 继续 |
| R | 重新开始 |

## 玩法

- 保护底部的金色基地，干掉所有敌方坦克即过关。
- 砖墙可被打掉，钢墙挡子弹，水域无法穿过，草丛可隐藏。
- 玩家最多同时存在 2 颗子弹，敌人只能 1 颗。
- 三关循环，敌人速度随关卡递增。

## 文件结构

```
index.html   游戏全部代码（HTML + CSS + JS 单文件）
README.md
```

## 本地运行

直接用浏览器打开 `index.html` 即可，不需要任何服务器。

## License

MIT
