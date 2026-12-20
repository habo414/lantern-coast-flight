# 气球邮差 · Balloon Post Canyon Courier

![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261220-1200/habo414/lantern-coast-flight/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261220-1200/habo414/lantern-coast-flight/reward.svg)

参赛任务：[Make the best flight game](https://make.fun/bounty/best-flight-game-20261220-1200)

一款原创的单文件飞行游戏，为 make.fun「Make the best flight game」轮次
（2026-12-20 20:00 Asia/Shanghai 开赛）现场创作；v2 于当晚首轮提交被拒
（与已有 entry 过于相似）后改版，换了全新玩法与主题。

黄昏峡谷里，你是小镇唯一的热气球邮差。按住点火气球上升、松开缓缓
下沉；不同高度有方向相反的风层，借风漂移、靠热气流免费爬升。飞到
屋顶黄色停机坪上空投下包裹，越接近靶心分越高，还能补时间与燃料。
小心飞鸟与硬着陆——120 秒内能送几件？

## 怎么玩

直接用浏览器打开 `index.html`（或 `game/index.html`）即可，无需联网、
无需安装、无任何外部资源请求。手机浏览器同样可以玩（屏幕按钮）。

- **键盘**：按住 `空格`/`↑` 点火上升，松开下沉；`←`/`→` 左右微调；
  `X` 或 `↓` 投包裹；`P` 暂停，`R` 重开。
- **触屏**：按住屏幕或「🔥 点火」按钮上升，点「投包裹」投递。
- **风层**：高空东风 / 中层西风 / 低空东风 / 谷底微风，画面左侧有标注，
  HUD 实时显示当前风。升降切换风层是漂移定位的核心技巧。
- **计分**：正中靶心 300 分，停机坪内 200/100 分，屋顶 25 分；
  送达 +6 秒、+燃料。包裹 3 件轮换装载，燃料烧完靠热气流（♨）爬升。
- **生命**：撞鸟或高速硬着陆扣 1 命，共 3 命。

## 画面要点

- 横版侧视：落日、层叠峡谷台地（双层视差）、河流波光、漂移云层
- 条纹热气球 + 邮差 + 点火火焰，倾斜随漂移摆动
- 峡谷小镇房屋、发光窗户、黄色停机坪与投递指示箭头
- HUD：得分 / 送达 / 时间 / 燃料条 / 风向 / 生命

## 文件

- `index.html` — 自包含游戏本体（根目录，可直接玩）
- `game/index.html` — 同一份游戏，按任务页 deliverables 的 `game/` 结构放置
- `makefun.json` — 参赛信息（钱包公开地址已填）
- `main.ts` — 交件程序（Node 22）：复制 `game/` 与 `screenshots/` 到
  `/output` 并用 vendored 库写 `dossier.json`
- `vendor/makefun-game.ts` — 官方 kit 库，原样复制未改动
- `screenshots/` — 4 张真实游玩截图（ready / flying / delivery / paused）
- `transcripts/session.md` — 创作与改版过程记录
- `LICENSE` — MIT

## 许可

MIT，见 `LICENSE`。
