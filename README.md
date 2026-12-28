# EVXL 中文化

把 `https://beta.evxl.app/`（以及 `evxl.app`）界面实时汉化为简体中文的 Chrome / Edge 浏览器扩展（Manifest V3）。启用后站内任意跳转、弹窗、下拉菜单、登录/主题面板等动态内容都会实时显示中文；关掉开关即恢复英文原文。

当前版本：**v1.0.3**（已覆盖 evxl.app 2026-12 新功能：玩家基准详情页、玩家评分明细页 / 成绩 / 历史）。

## 安装（Chrome / Edge，加载已解压扩展）

1. 打开浏览器扩展页：Chrome 地址栏输入 `chrome://extensions/`（Edge 为 `edge://extensions/`）。
2. 打开右上角「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择仓库里的 `evxl-zh-cn` 文件夹。
   - 从 GitHub 克隆：`git clone https://github.com/Kiryugit/evxl-zh-cn.git`，然后选择克隆目录下的 `evxl-zh-cn/`。
   - 或直接下载 `evxl-zh-cn.zip`：先解压，再选择解压出来的 `evxl-zh-cn` 文件夹。
4. 打开或刷新 `https://beta.evxl.app/`，页面即显示中文。工具栏的「汉」字图标可打开开关面板。

> 桌面版 EVXL Dashboard 已内置这个扩展：设置 → 插件 → 一键安装，并会显示本机是否已安装 / 已启用。

## 使用说明

- 插件安装后默认开启。
- 点击工具栏图标可查看状态并一键开关：关闭立即恢复英文，开启立即恢复中文，无需刷新。
- 已打开的旧标签页如果安装前就存在，刷新一次即可生效；之后在站内点击链接（SPA 跳转）会自动实时翻译，无需刷新。
- 弹窗面板会显示当前页面的汉化状态与已翻译处数。

## 覆盖范围

- **页面**：首页、基准排行榜、场景排行榜、玩家评分（含「玩家排行榜 / 场景分值 / 最有价值的成绩 / 工作原理」标签页，其中「工作原理」的评分机制全文与公式旁文案会整体翻译并保留 KaTeX 公式）、分析（Analyse）、优惠合作、支持者/订阅、隐私政策、服务条款、基准详情页、瞄准社群分组页、KovaaK's / Aimlabs / Aimbeast 基准构建器、主题创建器、玩家个人资料页（含最佳段位、成就、名次分布、最强与最弱、最佳成绩、技能图表、基准列表与筛选器）。
- **玩家基准详情页**（`/u/<玩家>/<基准>/<难度>`，1.0.3 新增）：场景分数 / 进度 / 段位阈值 / 能量表、能量（vt-energy）计算说明、四个图表页（表现总览 / 段位分布 / 场景段位热力图 / 统计分布）、图表切换控件、表格设置面板（布局、密度、段位显示、进度条、字体、文字、附加项、成绩历史）、成绩编辑、与 Steam ID 对比、导出电子表格、复制链接 / 截图 / 分享码、返回 / 播放列表 / 排行榜工具栏；Viscose Benchmarks 的 Intro 指南。
- **玩家评分明细页**（`/u/<玩家>/ratings`，1.0.3 新增）：概述 / 巅峰 / 全能 / 经验 / 成绩 / 历史 / 工作原理 七个标签页，含技能侧边栏、柱状图 / 雷达图与技能 / 子技能 / 按类别 / 合并布局切换、各成绩得分与贡献者、按技能统计、按名次区间筛选、成绩列表（筛选 / 排序 / 搜索 / 分页）、历史日历热力图、月度趋势、年度统计卡片、巅峰明细与技能明细。
- **动态内容**：登录弹窗、主题面板、搜索框（Ctrl+K）、下拉菜单、筛选器、分页、提示/校验文案、通知（MutationObserver 持续监听 DOM 变化）。
- **属性**：`placeholder`、`title`、`aria-label`、按钮 `value`、`<title>` 与 `<html lang>`；图表内 SVG 文本与无障碍描述。
- **动态规则**：标题模板（`X | evxl`、`X's KovaaK's benchmarks`、`X's KovaaK's ratings`）、排行榜/无障碍标签（`Show X leaderboard`、`Add X to favorites`、`Open X leaderboard`、`X color` 等）、相对时间（`2m ago`）、日期（`Jul 07, 25`、`Apr 2023`、`10 Aug 2026`）、进度（`84% to Master`、`Lavender Complete`、`Seal Complete`、`Bronze_2`）、统计与排名（`of 478,459`、`#630 · Top 2.83%`、`#65 of 157,703 · Top 0.041%`、`Static clicking: #604 of 476,078 players, Top 0.13%`）、灵敏度分布、个人资料页、评分机制页（7 个含行内 KaTeX 公式的整段模板，公式节点原地保留不破坏排版）、玩家评分明细页（`If X matched your current average…`、历史日标签等）、基准详情页（`Every benchmark table / N custom settings`、`Show top N results`、`Edit score N`、`View scores for X`、`Collapse <段位>` 等）、基准构建器校验等。

## 保持原文的内容（有意不翻）

- 玩家用户名、头像字母、Steam ID、邮箱地址。
- 基准 / 场景 / 训练方案 / 社群 / 品牌的专有名称（如 Voltaic S5、KovaaK's、Aimlabs、Jade Palace Air、1wall 6targets small）及基准标题内的段位专名（如 Voltaic S3 Advanced: Jade）；常见段位与状态（Iron / Bronze / Silver / Gold / Platinum / Diamond / Jade / Emerald / Master / Grandmaster / Nova / Astra / Celestial / Lavender / Viscose S2 色名 / Orca / Seal / Mammoth、Gold C.、Lavender C.、Not played 等）会译为中文。
- 基准详情页中的场景名、基准名、算法 ID（如 `vt-energy`、`aimbeast-partial`）以及未内置的社区自定义段位 / 子类别名保持原文。
- 各基准社区作者撰写的长篇 Intro / 指南正文保持原文（Viscose Benchmarks 的 Intro 已翻译）；基准构建器里的 JSON 示例、生成的 JSON 预览与用户输入的动态难度名保持原样，避免破坏可复制的配置。

## 文件结构

```
evxl-zh-cn/          # ← 加载这个文件夹作为扩展
evxl-zh-cn.zip       # 打包下载（解压后也是 evxl-zh-cn/）
screenshots/         # 实测截图
README.md
```

```
evxl-zh-cn/
├─ manifest.json      # MV3 清单
├─ background.js      # 首次安装默认开启
├─ dict-ui.js         # 词库：导航 / 首页 / 排行榜 / 场景 / 评分 / 分析 / 优惠 / 支持者
├─ dict-pages.js      # 词库：构建器 / 登录 / 主题 / 个人资料 / 提示信息
├─ dict-legal.js      # 词库：隐私政策 / 服务条款全文
├─ dict-extra.js      # 词库：无障碍标签 / 主题创建器 / 零散文案 / 基准详情页 / 评分明细页 / 表格设置
├─ translator.js      # 词典查询 + 165 条动态正则规则 + 7 个含公式整段翻译模板
├─ content.js         # DOM 翻译引擎（TreeWalker + MutationObserver，支持开关还原）
├─ popup.html / popup.css / popup.js  # 工具栏开关面板
└─ icons/             # 16 / 32 / 48 / 128 图标
```

## 维护 / 补充词条

- 界面出现新英文：在对应 `dict-*.js` 里加一行 `"英文原文": "中文译文",` 即可；带变量的句子在 `translator.js` 的 `RULES` 里加正则规则。
- 当前词库：约 1729 条规范化词条 + 165 条正则规则 + 7 个含行内公式的整段模板。
- 想让某个区域永不被翻译：给元素加 `translate="no"` 或 `class="notranslate"`，或在 `content.js` 的 `isSkipped` / `inSkippedContext` 中加选择器。

## 已验证记录（本地无头 Edge 加载扩展实测）

- 首页：标题、导航、统计、近期升段、页脚全部中文（`html lang=zh-CN`）；近期升段中的 `Seal Complete` 等已译为「海豹 已完成」。
- 首页 → 点击导航进入排行榜（SPA 内跳转，未刷新）：实时中文。
- 登录弹窗、主题创建器面板：实时中文。
- 场景排行榜、玩家评分、分析、优惠合作、支持者、隐私政策、服务条款、基准详情页、社群分组页、基准构建器：标题与正文均为中文。
- 玩家评分页 `ratings?tab=method`「工作原理」：标题、致谢、引言、第 1–6 步、经验/巅峰/全能/平均表现四节的正文与行内 KaTeX 公式衔接全部为中文，公式、变量、数学符号与链接地址保持原样，未出现断句、错位或 DOM 报错。
- 弹窗开关：关闭后页面恢复英文（`lang=en`、标题恢复英文），重新开启后恢复中文。
- 个人资料页 `/u/KiryuZ`：导航、最佳段位、成就、名次分布、最强与最弱、最佳成绩、技能图表、成就详情弹层、基准列表、筛选器与设置项均为中文；剩余英文仅为用户名、基准/场景/社群专名、基准标题内的段位名与测量值。
- **v1.0.3 · 2026-12-29 新功能页面实测**（无头 Edge 加载 `evxl-zh-cn/` 目录）：
  - `/u/KiryuZ/Voltaic S5/Advanced`（玩家基准详情页）：表格列头、段位名（宗师 / 新星 / 星耀 / 天界）、能量表、四个图表标签与控件、计算说明弹层、表格设置面板、成绩编辑、对比 Steam ID、导出电子表格、返回 / 播放列表 / 排行榜工具栏与无障碍标签均为中文；剩余英文仅为场景名 / 基准名 / 算法 ID；页面错误 0。
  - `/u/KiryuZ/Viscose Benchmarks S2/Medium`、`/u/KiryuZ/Aimbeast Ground/Beginner`：表格与图表页面 UI 全中文；Viscose S2 段位（朱砂 / 朱红 / 藏红 / 青瓷 / 铬绿 / 蔚蓝 / 靛蓝 / 紫红）与 `Lavender Complete` / `Play a scenario in this benchmark…` / `No ranks yet` 已覆盖。
  - `/u/KiryuZ/ratings` 七个标签页：概述 / 巅峰 / 全能 / 经验 / 成绩 / 历史（日历热力图、月度趋势、年度统计卡片、巅峰明细）/ 工作原理 的界面文案、表头、筛选器、分页与无障碍标签均为中文；剩余英文仅为用户名、场景名与专名。
  - `/u/KiryuZ/Viscose Benchmarks/Easier?intro=1`：Viscose 基准的 Intro 欢迎标题与 9 段说明全文中文；其它基准的社区自定义 Intro 正文保留原文。
  - `/groups/kovaaks`、`/benchmark-builder`：页面标题「KovaaK's 基准测试」、`'s ranks`、`View N issues` 等问题已修复；构建器动态难度名按设计保留原文。
- 说明：无头 Chromium 打开个人资料页仍可能崩溃（与扩展无关）；以上验证均以 Edge 无头模式实测为准。