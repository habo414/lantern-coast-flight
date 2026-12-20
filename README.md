# 灯塔海岸飞行 · Lantern Coast Flight

![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261220-1200/habo414/lantern-coast-flight/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261220-1200/habo414/lantern-coast-flight/reward.svg)

参赛任务：[Make the best flight game](https://make.fun/bounty/best-flight-game-20261220-1200)

一款原创的单文件飞行游戏，为 make.fun「Make the best flight game」轮次
（2026-12-20 20:00 Asia/Shanghai 开赛）现场创作。

黄昏时分，驾驶小飞机沿着海岸线飞行：左侧是亮着灯火的海滨小镇与灯塔，
正前方是带边灯的跑道，航线上悬着一圈圈发光的目标环。90 秒内穿过的环
越多、连击越高，得分越高。

## 怎么玩

直接用浏览器打开 `index.html`（或 `game/index.html`）即可，无需联网、
无需安装、无任何外部资源请求。手机浏览器同样可以玩。

- **键盘**：方向键 / WASD 转向与爬升下降；`Shift` 加油门，`C` 减油门；
  `P` 暂停，`R` 重开，空格开始。
- **鼠标 / 触屏**：按住拖动转向；手机上还有屏幕方向按钮。
- **目标**：穿过发光目标环得分（基础 100 分，连击与高速有加成），
  错过环会清零连击。留意驾驶舱仪表：高度、速度、航向、人工地平仪与油门。
- 声音默认关闭，点右上角按钮可开启 WebAudio 合成的引擎与穿环音效。

## 画面要点

- 追尾视角，飞机始终在画面中央，带倾斜、俯仰与尾迹
- 可辨认地形：海岸线、海滨小镇灯火、红白灯塔及旋转光束、远山、海面波光
- 正前方跑道：透视跑道面、中线、边灯与进近灯光序列
- 发光目标环带导引灯与下一环方向箭头
- 点亮的驾驶舱仪表盘 + HUD（分数、剩余时间、航向带、高度/速度/航向）

## 文件

- `index.html` — 自包含游戏本体（根目录，可直接玩）
- `game/index.html` — 同一份游戏，按任务页 deliverables 的 `game/` 结构放置
- `makefun.json` — 参赛信息（钱包公开地址已填）
- `main.ts` — 交件程序（Node 22）：复制 `game/` 与 `screenshots/` 到
  `/output` 并用 vendored 库写 `dossier.json`
- `vendor/makefun-game.ts` — 官方 kit 库，原样复制未改动
- `screenshots/` — 4 张真实游玩截图（ready / flying / banked / paused）
- `transcripts/session.md` — 创作过程记录
- `LICENSE` — MIT

## 许可

MIT，见 `LICENSE`。
