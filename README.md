# MochiTree

MochiTree — 挂着 64 只麻薯青蛙的 3D 空间装置页。单文件 three.js 场景，另配一首背景音乐。

- 原作者：[xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)（AGPL/MIT 见 LICENSE）
- 本仓库版本：把 three.js / canvas-confetti / MediaPipe Hands 全部本地化（不再依赖任何 CDN），并加入可开关的背景音乐与自动播放逻辑

## 在线访问

https://<你的用户名>.github.io/<仓库名>/

> 打开即自动播放背景音乐（浏览器若拦截，点一下页面任意处开始）；右上角音符按钮可随时静音。

## 本地运行

```powershell
python -m http.server 8899 --directory .
```

然后浏览器打开 http://127.0.0.1:8899/ 。直接双击 index.html 也可以，但手势识别需要 HTTP(S)。

## 目录

```
index.html                 页面本体（场景、配色坞、BGM 引擎）
libs/three.min.js          three.js r128
libs/confetti.browser.js   撒花
libs/hands/                MediaPipe Hands（可选手势，23MB）
music/bgm.mp3              背景音乐
```
