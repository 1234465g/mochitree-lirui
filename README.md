# MochiTree

MochiTree 是一个挂着 64 只麻薯角色的 3D 圣诞树娱乐页面。

## 本次节日更新

- 所有树上角色加入 3D 圣诞帽。
- 点击奶龙角色会触发大笑和弹跳反馈。
- 点击奶蛋会进行更高的跳跃。
- 点击豆奶会播放“豆包来啦”的中文语音反馈。
- 右上角切歌按钮可在环境音乐与周杰伦《圣诞星》曲目槽位之间切换。
- 如果仓库里没有放入授权的 `music/christmas-star.mp3`，页面会继续使用生成式环境音，并提示官方音乐入口。

## 在线访问

https://1234465g.github.io/mochitree-lirui/

## 本地运行

```powershell
python -m http.server 8899 --directory .
```

然后打开 http://127.0.0.1:8899/ 。

## 目录

```
index.html                 页面本体与互动逻辑
libs/                      three.js、confetti 和手势识别依赖
music/bgm.mp3              环境音乐
music/README.md            《圣诞星》曲目说明
ASSET-SOURCES.md           角色素材来源与使用提醒
```

原项目来源：[xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)。
