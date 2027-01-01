# 极速狂飙 · 巴黎计时赛（网页版 paris-web-20270101-r2r3）

雨后蓝调巴黎环线计时赛，点链接直接玩。横屏双指（方向/漂移/小喷/氮气/刹车），电脑可用键盘（←→ 转向、空格漂移、↓ 刹车、N 氮气、X 小喷）。

- 游戏核心：`paris-cloud/src/lib` 最新源码（R1/R2 街景模块 + R3 c03-detail/car-rig/lap-game），与抖音兴趣卡草稿同源
- 页面外壳/UI/操控：沿用旧网页版（ee59022 还原版）
- 车模：C03 珍珠白车库/比赛双版，本地 base64（garage1.js/garage2.js/race.js），不依赖平台 CDN
- 音效：本地 WAV 真实录音内联，点「开启声音」后播放；无 BGM（与兴趣卡一致，宿主音乐不叠播）

构建：`node build/build.mjs`（esbuild+three 取自 `../paris-web/perf/node_modules`；适配层见脚本头注释）
验证：`node build/verify.mjs`（无头 Chromium：车库→发车→转向冒烟，截图在 build/verify-*.png）
版本标记：页面注释与 `window.__PARIS_WEB_VERSION__` 均为 `paris-web-20270101-r2r3`

当前进度见 [PROGRESS.md](PROGRESS.md)。
