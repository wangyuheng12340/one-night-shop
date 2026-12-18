# 街角，有一家只开一晚的小店 🎂

> 一家只开一晚的蛋糕店，一位只来一次的客人。

一个**纯前端、零依赖、零后端**的叙事互动网页（单页 HTML + Canvas + Web Audio），是一份可以亲手走完的生日礼物模板。整页只有 `index.html` + `config.js` 加 8 个本地素材（`assets/`），可以直接托管在 **GitHub Pages / 腾讯云静态网站托管 / Cloudflare Pages**，也方便别人 **Fork** 或 **Use this template** 后换成自己的故事。文末有 30 秒上手清单。

![首屏预览](docs/preview.png)

| 01 · 两个异乡人 | 07 · 六颗许愿星 | 结尾 · 长信 |
| --- | --- | --- |
| ![路线](docs/journey.png) | ![星星](docs/stars.png) | ![信](docs/letter.png) |

> 这是**脱敏模板版**：文中人物使用占位名「小满」（寿星 / 对方）与「阿舟」（作者 / 送礼的人），信件、回忆、日期、照片和音乐全部是示例内容，可以直接替换成你自己的。

## ⚡ 30 秒上手

1. 点右上角 **Fork**（或 **Use this template → Create a new repository**）；
2. 打开 `config.js`，把用不上的章节改成 `false`；
3. 在 `index.html` 里 `Ctrl+H` 全局替换 `小满` / `阿舟` / `A ZHOU` / `A Zhou`；
4. 用你自己的照片和 mp3 同名覆盖 `assets/` 里的占位文件；
5. 按需改信与各章文案（见下方「改成你自己的版本」），推送后在 **Settings → Pages** 选 `main / (root)` 即可。

## ✨ 里面有什么

一次完整的「进店 → 读信 → 许愿 → 烟花」旅程，共 9 个章节 + 结尾：

| 章节 | 玩法 |
| --- | --- |
| 封面 · 只开一晚的蛋糕店 | 夜色里的猫店员递来神秘订单（右上角可开关音乐） |
| 01 · 两个异乡人 | 拖动小飞机从「北方的家」飞到「南方的城」，解锁相遇的那天 |
| 02 · 收藏夹 | 拆 4 个回忆包裹（第 1 个是拆信封彩蛋） |
| 03 · 雪地回信 | 左右滑动「拂开积雪」，两场雪、两个名字 |
| 04 · 星光工坊 | 按顺序采集花瓣 / 星光 / 月牙，给小猫搭三套配色礼服 |
| 05 · 夜间巡逻 | 点走 5 只小虫，护送蛋糕 |
| 06 · 友情年报 | 年报、年度最幸运事件 |
| 07 · 午夜烘焙 | 翻牌找回三对食材（记忆小游戏） |
| 08 · 亲手叠蛋糕 | 叠层 → 摆 8 颗装饰 → 转蛋糕（背面有彩蛋）→ 点蜡烛 → 许愿（不上传、不保存）→ 吹蜡烛 |
| 09 · 生日烟花 | 海面、月亮、纸船、随机烟花（四款花型）+ 生日曲 |
| 信 & 六颗星 | 一封长信、六颗许愿星、告别页 |

技术点：

- **主体单文件**：`index.html` 约 54 KB（HTML + CSS + JS 全内联），章节开关独立在 `config.js`，8 个素材拆到 `assets/`，改素材不用动代码；
- **0 依赖、0 构建**：没有框架、没有打包步骤、没有 CDN，双击 `index.html` 就能预览；`file://` 下浏览器会按 CORS 拦截 `fetch` 读取的终章生日曲，页面会自动退回 `<audio>` 播放（有声，但不与烟花爆裂声混音），完整效果请部署到 http(s) 或用 `python -m http.server` 本地预览；
- **隐私友好**：生日愿望只留在输入框里，不发送任何请求；无统计、无追踪；
- **手机优先**：适配刘海屏安全区，指针 / 触摸事件双兼容，支持 `prefers-reduced-motion` 降级。

## 🌐 在线体验

本模板已部署在 GitHub Pages，可以直接打开试玩：

👉 **https://wangyuheng12340.github.io/one-night-shop/**

自己 Fork / Use this template 后，部署地址形如：

```
https://<你的GitHub用户名>.github.io/one-night-shop/
```

隐藏直达入口：在地址末尾加 `#cake` 可直接进入叠蛋糕章节（演示 / 调试用）。

## 🚀 部署到 GitHub Pages

### 方式一：网页操作（无需装软件）

1. 登录 GitHub → 右上角 **+ → New repository**；
2. Repository name 填 `one-night-shop`，可见性选 **Public**，不要勾选任何初始化文件 → **Create repository**；
3. 在新仓库页面点 **uploading an existing file**，把本文件夹里的 `index.html`、`config.js`、`assets`、`docs`、`README.md`、`LICENSE`、`robots.txt` 整体拖进去 → **Commit changes**；
4. 进入仓库 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 **main / (root)** → **Save**；
5. 等 1–2 分钟，页面顶部会出现 `Your site is live at https://<用户名>.github.io/one-night-shop/`。

> 小提示：网页上传时，`.gitignore`、`.gitattributes`、`.nojekyll` 这类以点开头的文件可能被系统隐藏或忽略，漏了不影响访问；用命令行推送（方式二）不会漏。

### 方式二：命令行（git）

本文件夹已经 `git init` 并完成了第一次提交，只差加远程地址和推送：

```bash
cd one-night-shop
git remote add origin https://github.com/<你的GitHub用户名>/one-night-shop.git
git branch -M main
git push -u origin main
```

然后在仓库 **Settings → Pages** 按上面第 4 步开启即可。

### 以后改了内容怎么更新

```bash
git add -A
git commit -m "更新文案"
git push
```

GitHub Pages 会自动重新发布（约 1 分钟）。

## 🛠️ 改成你自己的版本（别人怎么用）

可以 **Fork** 本仓库，或者点 **Use this template → Create a new repository**，然后按下面三步改：**换素材 → 改文字 → 用 `config.js` 关掉不合身的章节**。不需要动任何游戏逻辑。

### 1）先换素材（`assets/`）

同名覆盖即可，建议尺寸与现文件一致：

| 文件 | 用途 | 建议规格 |
| --- | --- | --- |
| `assets/audio/bgm.mp3` | 小店阶段的背景音乐（循环播放） | 任意 mp3，建议 < 1 MB |
| `assets/audio/birthday.mp3` | 烟花阶段播放的「生日曲」（Web Audio 解码后与烟花爆裂声混音，循环播放；`file://` 下自动退回 `<audio>` 直接播放） | 任意 mp3，建议 < 2 MB |
| `assets/img/memory-0.jpg` ~ `memory-3.jpg` | 收藏夹里的 4 张照片 | 约 800×480，压缩到 100 KB 内 |
| `assets/img/snow-winter.jpg` | 雪地第一张（对方写下的名字） | 4:3，例如 960×720 或 1280×960 |
| `assets/img/snow-reply.jpg` | 雪地第二张（自己写回去的名字） | 4:3，同上 |

> 现仓库里的 4 张回忆图和 2 张雪地照都是自动生成的**占位图**（米色底 + 提示文字），两首 mp3 也是程序合成的占位八音盒旋律，听感一般，请务必换成你自己的。
> 雪地照片不需要自己 P 字：页面会用 Canvas 直接在照片上叠「名字」和落款（见下方 `snow()`），你只要放一张干净的雪地 / 纸面照片即可。

### 2）再改文字（`index.html`）

最省事的方式：在 VS Code 里按 `Ctrl+H` 全局替换两个占位名——

| 占位 | 含义 | 建议替换为 |
| --- | --- | --- |
| `小满` | 寿星 / 收礼的人 | TA 的名字或昵称 |
| `阿舟` | 送礼的人 / 你的昵称 | 你的名字或昵称 |
| `A ZHOU` / `A Zhou` | 抬头与署名的英文写法 | 你昵称的英文 / 拼音 |

然后逐处改这些带「具体日期和私事」的地方（用编辑器搜索左列关键词定位，无需记行号）：

| 位置（搜索关键词） | 改什么 |
| --- | --- |
| `<title>`、`og:title`、`meta description` | 浏览器标题 / 分享标题与描述 |
| `<header><span>` | 右上角抬头 `A ZHOU / 给小满` |
| `<h1>小满，生日快乐！`、`.sub` | 首屏大标题和副标题 |
| `<article>` … `.sign` | 整封长信（示例 13 段）和署名 `阿舟 ✧` |
| `birthdayStars()` 里的 `wishes` | 六颗星的六条祝福 |
| `finishStory` 的告别页文案 | 告别语和落款 |
| `badges` | 蛋糕丝带上的两行字 |
| `advance()` 中 `mode===2` 的标题 / 烛光文案 / 许愿文案 | 「小满，生日快乐！」、点蜡烛台词、许愿提示 |
| `journey()` 的 `北方的家` / `南方的城` | 起点 / 终点地名和副标题 |
| `journey()` 解锁后的标题与文案 | 「相遇的那天」那段话 |
| `const snapshots=[` | 收藏夹 4 张图片路径（素材同名可不动） |
| `const notes=[` … `]` | 4 条回忆的日期标签、标题、摘要 |
| `snow()` 画布叠字 | 两张雪地照上的名字、落款与台词 |
| `snow()` 两场雪的标题 / 文案 | 雪地章节的标题与旁白 |
| `dress()` 三种配色名 `桃花云 / 海盐蓝 / 月光金` | 礼服配色名和对应颜色值 |
| `bugs()` 小虫文案 | 巡逻章节台词里的称呼 |
| `report()` / `lucky()` | 年报数据、年度最幸运事件 |
| 结尾告别页 `screen('晚安 · 街角', …)` | 最后一句和落款 |
| `location.hash==='#cake'` | 隐藏直达入口，不需要可删 |

改完保存，刷新浏览器（或 `git push`）即可生效。

### 3）按需关闭章节（`config.js`）

9 个章节不是每个人都用得上——比如对方不喜欢玩游戏、你没有合适的照片，就可以直接把对应章节关掉，页面会自动跳过它、接到下一个开启的章节：

```js
// config.js
window.CHAPTERS = {
  journey: true, // 01 两个异乡人：拖小飞机（异地 / 奔赴）
  mail:    true, // 02 收藏夹：拆 4 段回忆
  snow:    true, // 03 雪地回信：滑动拂雪 + 两场雪
  garden:  true, // 04 星光工坊：采集 + 给小猫换装配色
  bugs:    true, // 05 夜间巡逻：点走 5 只小虫
  report:  true, // 06 友情年报：年报 + 年度最幸运事件
  match:   true  // 07 午夜烘焙：翻牌找回三对食材
};
```

- `cake`（叠蛋糕 → 许愿 → 生日烟花）是结尾主线，始终开启；
- 每个章节彼此独立，全部关掉也会保留 封面 → 叠蛋糕 → 烟花 → 信；
- 关掉章节后，进度条格数与章节编号会按开启顺序自动重排；信里提到该章节的句子、烟花提示语、年报里的“雪”也会自动隐藏或替换，不需要手动删。

### 4）想让它更个性化（可选）

- **配色**：`screen()` 函数里的色值数组有 10 个章节主色，改它即可换每章背景色。
- **标题**：首屏 `screen('One night only','只开一晚的蛋糕店', …)`（脚本末尾）。
- **英文小标题**：各章节的 `01 / The first page`、`02 / Memory inbox` 等是 `screen()` 的第一个参数，可按喜好翻译成中文。
- **祝福语**：烟花章节里的 `notes` 数组（点三次夜空时出现的三句话）。

## 📁 目录结构

```
one-night-shop/
├── index.html              # 页面本体（HTML + CSS + JS 全内联，约 54 KB）
├── config.js               # 章节开关（把不想用的章节改为 false 即可自动跳过）
├── assets/
│   ├── audio/
│   │   ├── bgm.mp3         # 小店阶段背景音乐（占位音频）
│   │   └── birthday.mp3    # 烟花阶段生日曲（占位音频）
│   └── img/
│       ├── memory-0.jpg … memory-3.jpg   # 收藏夹 4 张占位图
│       ├── snow-winter.jpg # 雪地占位图①
│       └── snow-reply.jpg  # 雪地占位图②
├── docs/
│   ├── preview.png         # 首屏截图
│   ├── journey.png         # 01 两个异乡人
│   ├── stars.png           # 07 六颗许愿星
│   └── letter.png          # 长信
├── README.md
├── LICENSE                 # MIT
├── robots.txt              # Disallow 全部抓取（模板默认不被搜索引擎收录）
├── .gitattributes          # 统一 LF 换行
├── .gitignore
└── .nojekyll               # 告诉 GitHub Pages 不要用 Jekyll 处理
```

## 🔐 隐私与使用提醒

- 本仓库为**公开模板**：页面里的人物名、信件、回忆、日期、照片、音频全部是占位内容，不含真实个人信息。
- 页面默认带 `<meta name="robots" content="noindex, nofollow">` 和 `robots.txt`，尽量不被搜索引擎收录；**但这不等于页面无法被访问**——公开仓库里的 `index.html` 任何人都能查看。
- 如果你把自己的真实信件、照片、聊天细节写进公开仓库，它们就会公开可见，也可能被 GitHub 搜索或他人 Fork 带走。**真实内容建议放在 Private 仓库**，或只放在腾讯云静态托管等不公开源码的地方；公开仓库只放模板。
- 别人使用本模板时，请换成自己的文案和素材，不要复用不必要的个人信息。
- 想让页面被搜索引擎收录：删掉 `robots.txt` 和 `index.html` 里的 `<meta name="robots" content="noindex, nofollow">` 这一行即可。

## 📡 微信里打开 & 国内访问

- GitHub Pages 在国内（尤其微信内置浏览器）访问**不稳定，可能很慢或打不开**，这是 GitHub Pages 本身的问题，不是页面代码的问题。
- 建议：**腾讯云静态托管作为发给微信好友的主链接**，GitHub 仓库作为源码备份 / 作品集；如需绑定自己的域名，可在仓库 `Settings → Pages → Custom domain` 填写，并在 DNS 加一条 CNAME 记录。
- 页面用到的资源全部同源（仅 8 个本地文件），不依赖任何外链 / CDN，首次加载完成后离线也能完整游玩。

## 📄 License

本仓库采用标准 [MIT License](LICENSE)（LICENSE 文件为纯 MIT 正文，GitHub 可自动识别为 MIT）。

- **覆盖范围**：代码（HTML / CSS / JS）、模板文案，以及 `assets/` 中的占位图片与占位音乐（均专为本模板生成）。
- **不覆盖**：你替换进去的自己的照片、音乐和文字，版权归你自己，不随本仓库的 MIT 许可自动授权给第三方。
- 复用本模板时，请换成你自己的内容，不要沿用不必要的个人信息。
