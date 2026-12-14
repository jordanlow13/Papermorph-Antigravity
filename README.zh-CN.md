<p align="center">
  <a href="https://papermorph.diamonddoge.org/">
    <img src="img/readme/bookshelf.webp" alt="Papermorph 书架：上方一排展示阿波罗 13 号的四种形态，下方桦木书架陈列互动课程、绘本、纪录片与交互探索页面" width="420">
  </a>
</p>

<p align="center">
  <strong>一个能把教材 PDF 变成带配音的互动网页课程、<br>把故事变成纸偶动画绘本、把书籍与想法变成纪录片、竖屏短视频和可探索交互页面的 Agent Skill。</strong>
</p>

<p align="center">
  <a href="https://papermorph.diamonddoge.org/">打开在线书架 →</a>
  ·
  <a href=".agents/plugins/papermorph/skills/papermorph/SKILL.md">阅读 Skill 文档 →</a>
  ·
  <a href="https://papermorph.diamonddoge.org/work/">与我们合作</a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

所有成果都是纯静态网页：无需服务器、无需数据库、无需账号。每本书都是一个可以托管在任何地方的文件夹。

## 书架示例

### 同一篇文章，四种形态

源自同一篇维基百科条目 [Apollo 13](https://en.wikipedia.org/w/index.php?title=Apollo_13&oldid=1386441839)（CC BY-SA 4.0），耗时两天制作成一部纪录片、三支竖屏短视频、一条可交互的地月航线探索页，以及一篇滚动叙事页面。四者呈现的事实完全一致，均对照 NASA 官方原始文件逐一核验；变化的只是叙事节奏、画幅与互动主导权。Codex 负责搜集与核查史料，Claude 使用本 Skill 制作四种形态，再由 Codex 审核每一处修改；[制作过程纪实页](https://papermorph.diamonddoge.org/one-source/)展示了同一份资料如何演化为四种呈现形态。
[纪录片](https://papermorph.diamonddoge.org/apollo-13/)（5 分钟）· [三支短视频](https://papermorph.diamonddoge.org/apollo-13/#shorts)（每支均在 100 秒以内）· [地月航线探索](https://papermorph.diamonddoge.org/apollo-13-explore/)（8 个节点，可拖动任务时钟）· [滚动叙事](https://papermorph.diamonddoge.org/apollo-13-scroll/)（20 个步骤）

<p align="center">
  <a href="https://papermorph.diamonddoge.org/apollo-13/ch01/"><img src="img/readme/apollo-13.webp" alt="《阿波罗 13 号》纪录片：休斯顿任务控制中心画面，将“登月”划去改为“把三个人带回家”" width="73%"></a>
  <a href="https://papermorph.diamonddoge.org/apollo-13-shorts/ch01/"><img src="img/readme/apollo-13-short.webp" alt="《阿波罗 13 号》竖屏短视频：电力与氧气耗尽，登月舱成为救生艇" width="23%"></a>
</p>
<p align="center">
  <a href="https://papermorph.diamonddoge.org/apollo-13-explore/"><img src="img/readme/apollo-13-explore.webp" alt="《阿波罗 13 号》地月航线：任务时钟播放并在爆炸和救生艇节点停顿，点击打开各站卡片" width="49%"></a>
  <a href="https://papermorph.diamonddoge.org/apollo-13-scroll/"><img src="img/readme/apollo-13-scroll.webp" alt="《阿波罗 13 号》滚动叙事：随着读者滚动页面，先呈现向休斯顿的呼叫，再展示受损服务舱照片" width="49%"></a>
</p>

### 互动课程（源自教材 PDF）

公式、图示与场景随着旁白讲解逐步变化，内置随堂小测与章节练习，按数学等价性而非字符串字面值判题。
[初等代数](https://papermorph.diamonddoge.org/elementary-algebra/)（68 章）· [线性代数](https://papermorph.diamonddoge.org/linear-algebra/)（40 章，支持 3D 拖拽平面）· [初等数学](https://papermorph.diamonddoge.org/math-notebook/)（23 章）· [初等物理](https://papermorph.diamonddoge.org/science/)（9 章）

<p align="center">
  <a href="https://papermorph.diamonddoge.org/linear-algebra/ch12/"><img src="img/readme/linear-algebra.webp" alt="《线性代数》：三个方程逐一绘制成三维空间中的三个平面" width="49%"></a>
  <a href="https://papermorph.diamonddoge.org/science/ch12/"><img src="img/readme/physics.webp" alt="《初等物理》：定滑轮改变拉力方向，动滑轮组将所需拉力减半" width="49%"></a>
</p>

### 动画绘本（源自故事、笑话或童话）

纸偶角色在代码绘制或图像模型绘就的布景前演出，配有角色配音、字幕、音效、配乐与运镜。面向尚未识字的儿童时，影片会停下进入互动游戏：角色一次只问一样东西，孩子点击画面中对应的物体，永远不会被判“错误”。扫描版图画书也可以直接复用原书插画：从书页中裁出人物、场景与手写文字，作为纸偶驱动。
[小马过河](https://papermorph.diamonddoge.org/little-horse/) · [小红帽](https://papermorph.diamonddoge.org/little-red-riding-hood/) · [一百万只猫](https://papermorph.diamonddoge.org/millions-of-cats/)（Wanda Gág，1928 年，直接从原书扫描页裁切制作）· [笑话集](https://papermorph.diamonddoge.org/joke-collection/)（7 集）

<p align="center">
  <a href="https://papermorph.diamonddoge.org/little-horse/ch01/"><img src="img/readme/little-horse.webp" alt="《小马过河》：河边小马询问小鸟在哪里；点到老牛会读出“老牛”，点到小鸟即可找到它" width="49%"></a>
  <a href="https://papermorph.diamonddoge.org/little-red-riding-hood/ch01/"><img src="img/readme/red-riding-hood.webp" alt="《小红帽》：戴着外婆帽子和眼镜的狼随每次提问步步逼近，随后猛扑" width="49%"></a>
</p>

### 纪录片与竖屏短视频（源自书籍或创意）

使用公共领域版画、画作、地图与数据图表，紧扣人声节奏动态演绎并配合配乐。长纪录片还可以重新剪辑为适合手机信息流的竖屏系列短视频。
[疯癫与文明](https://papermorph.diamonddoge.org/madness/)（10 分钟，含 4 支短视频）· [新冠疫情](https://papermorph.diamonddoge.org/pandemic/)（7 分钟，6 支短视频及 1 篇滚动叙事）· [阿波罗 13 号](https://papermorph.diamonddoge.org/apollo-13/)（5 分钟，3 支短视频、1 个交互航线与 1 篇滚动叙事）

<p align="center">
  <a href="https://papermorph.diamonddoge.org/pandemic/ch01/"><img src="img/readme/pandemic.webp" alt="《新冠疫情》纪录片：随着 Delta 毒株波峰上升展示世界地图及病例死亡折线图" width="73%"></a>
  <a href="https://papermorph.diamonddoge.org/pandemic-shorts/ch01/"><img src="img/readme/pandemic-short.webp" alt="《新冠疫情》竖屏短视频：时钟与计数器跳动，记录武汉十点关闭通道" width="23%"></a>
</p>

### 可上手交互的页面

影片可以停下来把下一步交给读者，地图可以按年份逐年推演，故事也可以随页面滚动自然展开。本 Skill 同样支持这三种形式：可探索地图与滚动叙事均自带独立起步模板。
[射象](https://papermorph.diamonddoge.org/shooting-an-elephant/)（奥威尔散文改编，由你亲手举枪瞄准）· [可探索地图](https://papermorph.diamonddoge.org/maps/)：[魔法师的时代](https://papermorph.diamonddoge.org/time-of-the-magicians/)（1919–1929 年欧洲，四位哲学家的行迹）与 [重绘地图](https://papermorph.diamonddoge.org/meiji/)（1868–1878 年日本）· [新冠疫情滚动叙事版](https://papermorph.diamonddoge.org/pandemic-scroll/) · 阿波罗 13 号的[地月航线任务时钟版](https://papermorph.diamonddoge.org/apollo-13-explore/)与[滚动叙事版](https://papermorph.diamonddoge.org/apollo-13-scroll/)

<p align="center">
  <a href="https://papermorph.diamonddoge.org/shooting-an-elephant/"><img src="img/readme/elephant.webp" alt="《射象》：先选择瞄准部位，随后切入步枪准星视角，点击开火" width="49%"></a>
  <a href="https://papermorph.diamonddoge.org/time-of-the-magicians/"><img src="img/readme/magicians.webp" alt="《魔法师的时代》：1919 年欧洲地图，四位哲学家沿着各自的轨迹前行" width="49%"></a>
</p>

## 快速开始

Papermorph 以标准 Antigravity 工作区插件的形式发布在 [`.agents/plugins/papermorph/`](.agents/plugins/papermorph/plugin.json)，内置 `papermorph` Skill、常驻规则（`rules/AGENTS.md`）以及三个专用子代理（`papermorph-builder`、`papermorph-checker`、`papermorph-director`）：

```bash
git clone https://github.com/jordanlow13/Papermorph-Antigravity.git
cd Papermorph-Antigravity
```

在 Antigravity 中打开克隆后的仓库目录即可自动加载该工作区插件；也可将 `.agents/plugins/papermorph/` 复制到其他项目的 `.agents/plugins/` 目录（或全局插件目录：Unix 下为 `~/.gemini/config/plugins/`，Windows 下为 `%USERPROFILE%\.gemini\config\plugins\`）。随后直接让 Papermorph 制作一本书或某一章即可——它会自动在项目中查找 PDF（或请你提供故事/主题），判断书籍类型、建议先试做的章节与所需的动画密度，并在每一步通过 `ask_question` 提供推荐选项。你的所有偏好都会保存在 `style.json` 中，后续章节将严格沿用同一风格。

运行环境需要 [uv](https://docs.astral.sh/uv/)、ffmpeg 以及 Playwright 浏览器（`uv run --with playwright playwright install chromium firefox`）。语音合成默认免费使用 Edge TTS（在线）或 Kokoro（本地）。少数可选增强步骤为付费能力，需要自行配置 API Key：绘本和纪录片的角色演绎配音（ElevenLabs）、静态图转视频片段（[OpenRouter](https://openrouter.ai/)），以及绘本背景绘制（OpenRouter 或 OpenAI）。近期制作的新绘本单集配音成本均低于 \$0.45。

## 工作原理

每本书都是先规划、后绘制：先确定章节或分幕，再写脚本与分镜表。旁白合成时会记录每一个词的时间戳，画面动作精准卡点到这些时间戳上。随后模型会亲自“观看”自己的输出（分镜接触表、遮挡与空白帧检测、端到端浏览器测试，以及由独立导演对照已批准章节进行审片），发现问题立即修复。大型章节会由多代理团队分工协作，每一步运行在你选定的模型档位上（`pro`、`inherit`、`flash`、`flash_lite`；详见 [core/team.md](.agents/plugins/papermorph/skills/papermorph/references/core/team.md)）。书架上的示例作品主要采用 Opus 5.5、GPT-6.1-Sol 与 Sonnet 5.5 制作；一章插画丰富的物理课约消耗 \$10–18 的模型用量。

所有书籍共用同一个播放器：支持随时暂停、逐帧或按拍前后步进、倍速播放、字幕开关、键盘快捷键，以及按书独立保存学习进度；界面语言支持英文、俄文、中文、日文与阿拉伯语（从右到左排版）。播放器核心位于 [`engine/`](engine)，每本书在自身目录中保留一份独立副本，因此引擎升级不会破坏既有书籍；执行 `scripts/engine.py site` 可从最新发布版同步更新（或通过 `--from you/your-fork@main` 指向你自己的分支）。

任意章节或剧集均可按照课程时钟逐帧渲染导出为带 `.srt` 字幕的 1080p MP4 视频（`scripts/export.py`），也可以将课程打包为兼容 LMS 平台的 SCORM 包（`scripts/scorm.py`，见 [courses.md](.agents/plugins/papermorph/skills/papermorph/references/lessons/courses.md)）。

## 路线图

第一阶段路线图已经完成：数学教材、科学教材、绘本、按步骤自选模型、纪录片以及竖屏短视频均已实现。面向学龄前儿童的绘本也已落地：分层纸艺布景、四足动物纸偶以及“听音找物”互动游戏（见《小马过河》与新版《小红帽》）；还有直接从扫描书页裁切复原的绘本《一百万只猫》。一路上还诞生了狙击步枪交互、可探索历史地图与滚动叙事页，如今本 Skill 也已内置地图与滚动页面模板。同时验证了“一源四形”：《阿波罗 13 号》同一篇维基百科条目已并排产出纪录片、三支短视频、探索航线与滚动叙事（[制作纪实](https://papermorph.diamonddoge.org/one-source/)）。下一步计划：

- **更深入地利用扫描绘本原图。** 《一百万只猫》把原画中的角色裁成纸偶；接下来将支持点击画中物体发声读出名称，以及多图层视差漂移。可用于你自己的原创图书或出版社授权书目；我们仓库中的示例仅使用公版书或自行绘制的插图。
- **使用全新原创例题的互动课程。** 原教材仅决定教学内容、顺序与难度；本 Skill 将全新编写例题与练习题，并通过代码计算校验答案，确保不照搬原书任何文字或题目。
- **重制《初等物理》**，把新版本引擎与制作流程积累的能力全部应用进去。

## 与我们合作

在线书架展示了一系列标杆形态：适用于数学课、语言课、儿童绘本或纪录片的不同表现形式，且同一素材可以衍生多种形态（如《阿波罗 13 号》同时做成了影片、短视频、探索航线与滚动故事）。面向出版社、学校与内容工作室，我们可以围绕你的自有书目与视觉风格定制整套生产管线。详情请见[合作页面](https://papermorph.diamonddoge.org/work/)，或发邮件至 [a972848363@gmail.com](mailto:a972848363@gmail.com) 说明你的选题、目标读者与预期体量。

## 常见问题

**它和 Claude Motion 有什么区别？** [Claude Motion](https://claude.com/resources/articles/dashboards-and-motion) 侧重制作单支动态讲解视频。Papermorph 面向整本书籍与系列作品：几十个章节保持统一风格、内置可判题的互动测验、本地保存阅读进度，并且产出的是完全归你所有、可随处部署的静态网站。

**我可以用任意 PDF 制作一本书吗？** 自用完全可以。成书包含全新的讲解与重绘的插图，不会直接嵌入原 PDF 页面；但如果你打算公开发布基于他人受版权保护教材改编的书籍，请自行评估并承担版权合规责任。

## 参与贡献

欢迎提交针对本 Skill 与播放器的修复。请勿提交包含受版权保护的书籍、其 PDF 原件或据此生成的课程的 Pull Request。环境配置、校验运行与提交流程见 [CONTRIBUTING.md](CONTRIBUTING.md)；AI 代理修改本仓库前请先阅读 [AGENTS.md](AGENTS.md)。

本地预览全部书架示例：

```bash
git clone --depth 1 https://github.com/jordanlow13/Papermorph-Antigravity.git
cd Papermorph-Antigravity
python3 .agents/plugins/papermorph/skills/papermorph/scripts/serve.py 8765 site   # 随后在浏览器打开 http://localhost:8765/
```

在 Windows PowerShell 中，请使用 `python .agents\plugins\papermorph\skills\papermorph\scripts\serve.py 8765 site`。

## 开源协议

本项目代码采用 [MIT](LICENSE) 协议开源。内置的 MathJax（`engine/vendor/mathjax`）采用 Apache License 2.0 协议。`site/` 目录下的图片、音频与数据集保留各自原有的开源/公版许可，均在对应目录旁注明（例如 `site/pandemic/img/SOURCES.md`）；经调色处理的 CC BY-SA 图片仍保持 CC BY-SA 协议。
