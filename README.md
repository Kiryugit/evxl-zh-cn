# EVXL 中文化

把 `https://beta.evxl.app/`（以及 `evxl.app`）界面实时汉化为简体中文的 Chrome / Edge 浏览器扩展（Manifest V3）。启用后站内任意跳转、弹窗、下拉菜单、登录/主题面板等动态内容都会实时显示中文；关掉开关即恢复英文原文。

## 安装（Chrome / Edge，加载已解压扩展）

1. 打开浏览器扩展页：Chrome 地址栏输入 `chrome://extensions/`（Edge 为 `edge://extensions/`）。
2. 打开右上角「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择仓库里的 `evxl-zh-cn` 文件夹。
   - 从 GitHub 克隆：`git clone https://github.com/Kiryugit/evxl-zh-cn.git`，然后选择克隆目录下的 `evxl-zh-cn/`。
   - 或直接下载 `evxl-zh-cn.zip`：先解压，再选择解压出来的 `evxl-zh-cn` 文件夹。
4. 打开或刷新 `https://beta.evxl.app/`，页面即显示中文。工具栏的「汉」字图标可打开开关面板。

## 使用说明

- 插件安装后默认开启。
- 点击工具栏图标可查看状态并一键开关：关闭立即恢复英文，开启立即恢复中文，无需刷新。
- 已打开的旧标签页如果安装前就存在，刷新一次即可生效；之后在站内点击链接（SPA 跳转）会自动实时翻译，无需刷新。
- 弹窗面板会显示当前页面的汉化状态与已翻译处数。

## 覆盖范围

- **页面**：首页、基准排行榜、场景排行榜、玩家评分（含「玩家排行榜 / 场景分值 / 最有价值的成绩 / 工作原理」标签页，其中「工作原理」的评分机制全文与公式旁文案会整体翻译并保留 KaTeX 公式）、分析（Analyse）、优惠合作、支持者/订阅、隐私政策、服务条款、基准详情页、瞄准社群分组页、KovaaK's / Aimlabs / Aimbeast 基准构建器、主题创建器面板、玩家个人资料页（含最佳段位、成就、名次分布、最强与最弱、最佳成绩、技能图表、基准列表与筛选器）。
- **动态内容**：登录弹窗、主题面板、搜索框（Ctrl+K）、下拉菜单、筛选器、分页、提示/校验文案、通知（MutationObserver 持续监听 DOM 变化）。
- **属性**：`placeholder`、`title`、`aria-label`、按钮 `value`、`<title>` 与 `<html lang>`。
- **动态规则**：标题模板（`X | evxl`）、排行榜/无障碍标签（`Show X leaderboard`、`Add X to favorites`、`Open X leaderboard`、`X color` 等）、灵敏度分布（`cm/360, median: …`）、相对时间（`2m ago`）、日期（`Jul 07, 25`）、统计数字（`… players.`、`… outliers excluded.`）、个人资料页（`Last player X`、`Active Nov 2021 to 6 Dec 2026`、`N results placed 2–10`、`#65 on X's leaderboard`、`Explorer, Silver 3. View all tiers`、`Novice: Not played` 等）、评分机制页（`Step N:` 及 7 个含行内 KaTeX 公式的整段模板，公式节点原地保留不破坏排版）、构建器校验（`N to fix`、`Add the KovaaK's benchmark ID for X.`）等 100 余条正则规则。

## 保持原文的内容（有意不翻）

- 玩家用户名、头像字母、Steam ID、邮箱地址。
- 基准 / 场景 / 训练方案 / 社群 / 品牌的专有名称（如 Voltaic S5、KovaaK's、Aimlabs、Jade Palace Air、1wall 6targets small）及基准标题内的段位专名（如 Voltaic S3 Advanced: Jade）；个人资料页的难度与段位状态（如 Gold C.、Lavender C.、Silver 3、Not played）会译为中文。
- 代码与 JSON：基准构建器里的 JSON 示例、生成的 JSON 预览保持原样，避免破坏可复制的配置。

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
├─ dict-extra.js      # 词库：无障碍标签 / 主题创建器 / 零散文案
├─ translator.js      # 词典查询 + 100 余条动态正则规则 + 7 个含公式整段翻译模板
├─ content.js         # DOM 翻译引擎（TreeWalker + MutationObserver，支持开关还原）
├─ popup.html / popup.css / popup.js  # 工具栏开关面板
└─ icons/             # 16 / 32 / 48 / 128 图标
```

## 维护 / 补充词条

- 界面出现新英文：在对应 `dict-*.js` 里加一行 `"英文原文": "中文译文",` 即可；带变量的句子在 `translator.js` 的 `RULES` 里加正则规则。
- 当前词库：约 1415 条规范化词条 + 100 余条正则规则 + 7 个含行内公式的整段模板。
- 想让某个区域永不被翻译：给元素加 `translate="no"` 或 `class="notranslate"`，或在 `content.js` 的 `isSkipped` / `inSkippedContext` 中加选择器。

## 已验证记录（本地无头 Chromium 加载扩展实测）

- 首页：标题、导航、统计、近期升段、页脚全部中文（`html lang=zh-CN`）。
- 首页 → 点击导航进入排行榜（SPA 内跳转，未刷新）：实时中文。
- 登录弹窗、主题创建器面板：实时中文。
- 场景排行榜、玩家评分、分析、优惠合作、支持者、隐私政策、服务条款、基准详情页、社群分组页、基准构建器：标题与正文均为中文。
- 玩家评分页 `ratings?tab=method`「工作原理」（2026-12-28 补全）：已在无头 Chromium 与 Edge 实机（扩展 1.0.2）验证；标题、致谢、引言、第 1–6 步、经验/巅峰/全能/平均表现四节的正文与行内 KaTeX 公式衔接全部为中文，公式、变量、数学符号与链接地址保持原样，未出现断句、错位或 DOM 报错；Step 5 括号内链接间的英文逗号和句号 `, ` `)` 保留为原字符。
- 弹窗开关：关闭后页面恢复英文（`lang=en`、标题恢复英文），重新开启后恢复中文。
- 个人资料页 `/u/KiryuZ`（2026-12-28 补全）：已在 Edge 实机安装并验证，导航、最佳段位、成就、名次分布、最强与最弱、最佳成绩、技能图表、成就详情弹层、基准列表、筛选器与设置项均为中文；剩余英文仅为用户名、基准/场景/社群专名、基准标题内的段位名（如 `Voltaic S3 Advanced: Jade`）、测量值（如 `46.7 cm/360`），以及雷达图 Canvas 内部绘制的 7 个技能类别标签（Static / Dynamic / Evasive / Speed / Precise / Reactive / Movement，图例已汉化）。
- 说明：无头 Chromium 打开个人资料页仍可能崩溃（与扩展无关）；该页以 Edge 实机验证为准。