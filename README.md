<div align="center">

<img src="docs/images/home-ink-day.png" alt="见微主页" width="860">

# 见微 · 高考学习舱

**把刷题、实验、课件、新闻和倒计时，装进一个 Windows 桌面程序。**

*Jianwei — a Windows desktop study cockpit for China's Gaokao: animated past-paper walkthroughs, 67 interactive science labs, AI problem analysis checked by real solvers, a slide player with pens and a blackboard, a daily news reader and a desktop countdown.*

[![最新版本](https://img.shields.io/github/v/release/ShenShangUtopia/jianwei?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&sort=semver&color=c8402a)](https://github.com/ShenShangUtopia/jianwei/releases/latest)
![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%20%2F%2011-2b5f78)
![技术](https://img.shields.io/badge/Python-PySide6%20%2F%20Qt%206-3c7a5a)
![免安装](https://img.shields.io/badge/%E5%85%8D%E5%AE%89%E8%A3%85-%E8%A7%A3%E5%8E%8B%E5%8D%B3%E7%94%A8-555)

[**下载最新版**](https://github.com/ShenShangUtopia/jianwei/releases/latest) · [全部版本](VERSIONS.md) · [功能一览](#功能一览) · [快速开始](#快速开始)

</div>

---

## 为什么做见微

高三的一天被切成很多碎片：一道题要看懂过程，一个实验课本上只有一张图，老师的课件要再翻一遍，新闻素材要攒，离高考还有多少天要心里有数。
见微把这些放在**同一个窗口、同一个托盘图标**里——打开就能用，不联网也能用，数据只留在自己电脑上。

## 功能一览

| 模块 | 能做什么 |
| --- | --- |
| **习题台** | 206 道 2023–2026 高考题（九科），每题一张图、分步播放讲解；知识卡、错题本、三级提示、导出图片；可导入自己的题、自己搭物理场景 |
| **实验室** | 67 个教材实验（数学 17 · 物理 23 · 化学 12 · 生物 15），全部可拖、可调、会动；另有 6 个自由工作台：化学、力学与电磁场、电路、几何画板、物理场景搭建、生物 |
| **析题** | 粘贴一道题：AI 读题列式，**程序再独立算一遍并逐项核对**，对不上就打回重做；17 类常见题型有程序求解和分步图解（抛体、斜面、碰撞、电路、透镜、函数、圆锥曲线、立体几何、概率、数列、化学平衡、遗传……）。没有密钥时用离线读题器 |
| **课件** | 导入 PPT / Word / PDF / 图片直接放映，保留动画；笔、荧光笔、激光笔、套索；框选一块内容带进黑板或联网查询；黑板可分屏、可放到第二块屏 |
| **观澜** | 每天自动筛出 7 条世界线索，配一位人物、几句金句、一个格局词条；可做成桌面浮窗；每晚 22:20 全屏「暮省」回看这一天 |
| **时间胶囊** | 贴在桌面上的高考倒计时：一把从开学走到考试日的时间尺，可加一模、二模等节点，鼠标移上去看任意一天 |
| **AI 课堂** | 0.3 起整合开源项目 OpenMAIC，在本机跑一间多智能体互动课堂 |
| **考试** | 导入试卷（PDF / Word / 图片 / 文字）或从题库组卷，限时作答，可打字也可用数位板手写；AI 评分；考情分析找出薄弱知识点，一键加入复习 |
| **专注** | 番茄钟和温和的专注监督（只在本机）；按天 / 周拖动排计划，长期目标、每日提醒；AI 根据考情和学习记录生成计划 |
| **背诵** | 内置 3699 个高考词、23 篇必背古诗文，可导入自己的词表；默写逐字判分，学会的排进间隔复习 |
| **问 AI** | 接 DeepSeek 等多家 AI；PDF、Word、PPT、图片、文字拖进来提问或分析；回答带动作按钮，一键打开题目、加入复习、排进计划 |
| **读文** | 文言文、英语逐字精读：字词、句式、翻译逐层展开，可接进课件 |
| **强基** | 双周循环：在家复盘、排计划、按薄弱点从自己下载的资料里组卷，打印打卡表带去学校；成绩分析、督学记录、强基校测专题与面试题库、局域网手机页；可接 Gemini，没有密钥时用规则版 |

另外：间隔复习队列、学习记录、单文件备份与恢复、全局快捷搜索（`Ctrl+K`）。

## 截图

<table>
<tr>
<td width="50%"><img src="docs/images/studio.png" alt="习题台"><br><sub><b>习题台</b> · 206 道真题，按科目筛选、全文搜索</sub></td>
<td width="50%"><img src="docs/images/lab.png" alt="实验室"><br><sub><b>实验室</b> · 67 个教材实验 + 6 个自由工作台</sub></td>
</tr>
<tr>
<td><img src="docs/images/workspace-night.png" alt="工作台布局 · 夜间"><br><sub><b>工作台布局 · 夜间</b> · 模块随意拖放、拼成自己的桌面</sub></td>
<td><img src="docs/images/guanlan-paper.png" alt="观澜 · 宽版报纸"><br><sub><b>观澜 · 宽版报纸</b> · 焦点、线索、人物金句一眼看全</sub></td>
</tr>
</table>

### 三种风格 × 昼夜 × 三种页面布局

<table>
<tr>
<td width="50%"><img src="docs/images/home-celadon-day.png" alt="青瓷 · 白天"><br><sub><b>青瓷</b> · 白天</sub></td>
<td width="50%"><img src="docs/images/home-doodle-night.png" alt="手绘 · 夜间"><br><sub><b>手绘</b> · 夜间</sub></td>
</tr>
</table>

风格：**水墨**（默认）/ **青瓷** / **手绘**；主题：白天 / 夜间 / 跟随时间；页面布局：**经典页面** / **模块桌面** / **工作台**；疏密：标准 / 紧凑。

### 桌面上的两个小东西

<img src="docs/images/capsule-layouts.png" alt="时间胶囊的四种版式" width="100%">
<sub><b>时间胶囊</b> · 横尺 / 迷你 / 方块 / 竖条四种版式，每种都跟随三种风格和深浅底色</sub>

<br><br>

<img src="docs/images/guanlan-card.png" alt="观澜 · 新闻卡片" width="420"> <img src="docs/images/guanlan-strip.png" alt="观澜 · 标题横条" width="420">

<sub><b>观澜</b> · 除了侧栏面板和宽版报纸，还能缩成一张自动轮换的卡片，或一条滚动标题的细横条</sub>

## 快速开始

1. 打开 [Releases](https://github.com/ShenShangUtopia/jianwei/releases/latest)，下载 `jianwei-green-<日期>-<版本>.zip`；
2. 解压到任意文件夹（`Jianwei.exe` 要和 `_internal` 文件夹放在一起）；
3. 双击 `Jianwei.exe`。第一次运行如果出现「Windows 已保护你的电脑」，点 **更多信息 → 仍要运行**（程序没有代码签名）。

启动后右下角托盘会多一个「见微」图标；关掉主窗口只是收进托盘，彻底退出用托盘菜单。

**AI 功能（可选）**：析题、考试评分、问 AI、AI 排计划都要用到。在设置里选 DeepSeek 或其他服务商，粘贴自己的密钥；密钥只保存在本机 `%LOCALAPPDATA%\Jianwei\` 下，不随程序打包。

**系统要求**：Windows 10 / 11 64 位，屏幕 1366×768 以上，支持触屏和手写笔。

<details>
<summary><b>常用快捷键</b></summary>

| 场景 | 按键 |
| --- | --- |
| 全局 | `Ctrl+K` 快速打开 · `Alt+Shift+G` 呼出 / 收起观澜 |
| 习题台 | `← →` 上一步 / 下一步 · `空格` 播放 · `R` 重播 · `A` 答案 · `S` 加入错题 · `1 2 3` 提示 · `Ctrl+E` 导出图片 · `?` 全部快捷键 |
| 课件 | `← →` 翻页 · `P` 笔 · `H` 荧光笔 · `E` 橡皮 · `L` 激光笔 · `S` 框选 · `G` 目录 · `Ctrl+Z` 撤销 · `Esc` 逐层退出 |
| 观澜 | `1–4` 切页 · `← →` 换一条 · `R` 重新筛选 · `Ctrl+P` 自动播放 / 轮换 · `Esc` 收起 |

</details>

<details>
<summary><b>数据放在哪 · 怎么卸载</b></summary>

所有设置、错题、笔迹、新闻档案都在 `%LOCALAPPDATA%\Jianwei\`。
备份：设置里的「单文件备份」，或直接拷走这个文件夹。
卸载：删掉程序文件夹和这个数据文件夹即可，不写注册表、不装服务。

</details>

## 它是怎么做的

- **Python + PySide6（Qt 6）**，学习界面全部用 QPainter 原生绘制：题目图解、实验、工作台、观澜、胶囊都不依赖浏览器内核。0.2 起从「网页套壳」改写成原生程序，安装包从约 400 MB 降到几十 MB。
- **AI 只读题、程序算数**：析题时 AI 负责理解题意、写出方程模型，答案由程序解方程 / 数值积分 / 守恒量独立复算；两边不一致就让 AI 重新检查，界面上逐项对照。
- **实验是模型不是动画**：物理用数值积分推进，化学有配平和平衡计算，生物的酶、光合、细胞分裂按规则推出读数。0.4.3 起物理、化学由自研的纯 Python 内核计算（常数和数据都标了出处），可以在「课本口径」和「精确物理」之间切换，默认课本。
- 用 PyInstaller 打包成免安装的绿色版；0.3 版本因为附带 AI 课堂的本地运行环境（Node + PostgreSQL），体积较大。

## 版本历程

| 阶段 | 版本 | 时间 | 主要变化 |
| --- | --- | --- | --- |
| 起步 | v0.1.0 – v0.1.7 | 2026-11-03 → 11-05 | 桌面托盘 + 观澜 + 倒计时 + 网页版习题台与格物实验台；AI 题目分析与程序复算 |
| 原生化 | v0.2.0 – v0.2.17 | 2026-11-05 → 11-09 | 全部改写为原生界面；课件放映与黑板、框选查询、青瓷美术、析题讲解舞台、学习闭环与备份 |
| 课堂与外观 | v0.3.0 – v0.3.5 | 2026-11-10 → 11-12 | 整合 OpenMAIC 课堂；性能优化；水墨 / 青瓷 / 手绘三种风格；三种页面布局 |
| 测试版 | v0.3.5-layouts-test | 2026-11-13 | 时间胶囊、观澜各新增三种版式（仅绿色版） |
| 内容与打磨 | v0.3.6 – v0.3.14 | 2026-11-15 → 11-21 | 读文；观澜素材库与收藏；函数作图、多家 AI；预习单与讲解视频；物理台、几何画板提速；习题台先做后看、判分重写 |
| 考试与计划 | v0.3.15 – v0.3.22 | 2026-11-22 → 11-26 | 限时考试与考情分析；番茄钟与专注监督；单词诗词背诵；问 AI；计划细化与每日提醒；AI 生成计划；新界面统一风格；函数性质按老师写法、背诵词库扩到 3699 词 |
| 强基冲刺 | v0.4.0 | 2026-12-11 | 双周循环、成绩分析、督学、学科网资料库与针对性组卷、校测与面试、手机页；接入 Gemini |
| 自研内核 | v0.4.3 | 2026-12-15 | 物理、化学计算换成自研的纯 Python 内核；课本 / 精确物理两种口径可切换；集体自律与教室大屏、今晚作业黑板、手表联动（v0.4.1、v0.4.2 未单独发布，改动并入本版） |

每个版本的下载和对应源码见 [**VERSIONS.md**](VERSIONS.md)。

## 仓库结构

这个仓库是见微的**完整版本归档**：

| 位置 | 内容 |
| --- | --- |
| [`source/`](source) | 45 个源码快照（`见微-源码-<日期>-<版本>.zip`），v0.1.0 → v0.4.3，每个公开发布的版本都在 |
| [Releases](https://github.com/ShenShangUtopia/jianwei/releases) | 46 个绿色版，一个版本一个 Release（tag 即版本号）。构建产物单个 31–274 MB，超过 GitHub 仓库单文件 100 MB 上限，所以放在 Release 附件里 |
| [`VERSIONS.md`](VERSIONS.md) | 版本索引：日期、体积、源码文件名、对应 Release |
| [`SHA256SUMS`](SHA256SUMS) | 全部源码包的校验和 |

<details>
<summary><b>取用某个版本的源码 · 校验完整性</b></summary>

```bash
git clone https://github.com/ShenShangUtopia/jianwei.git
cd jianwei
unzip "source/见微-源码-2026-11-12-v0.3.5.zip" -d jianwei-v0.3.5
```

```bash
sha256sum -c SHA256SUMS                 # Linux / macOS
```

```powershell
Get-FileHash source\*.zip               # Windows，逐条和 SHA256SUMS 比对
```

几点说明：

- 每个 zip 是那一刻的完整目录树，不是逐次提交的 Git 历史；想看两版之间改了什么，解开相邻两版做 diff。
- 同一天常有多个补丁版（如 `v0.2.12 → v0.2.12.1 → v0.2.12.2`），都保留了。
- 源码包在 v0.2.0 处从约 13 MB 降到约 1.5 MB：v0.1.x 的包里带了构建产物和依赖，v0.2.0 起是纯源码。

</details>

## 致谢

- [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)（MIT）——AI 课堂部分
- [DeepSeek](https://www.deepseek.com/)——析题与识图使用的模型接口
- [VeloΦ](https://github.com/Stevenzhang543/VeloPhi)——「AI 读题、程序算数、逐步校验」思路的启发

---

<div align="center"><sub>个人项目，暂未附开源许可证；如需使用或转载请先联系作者。</sub></div>
