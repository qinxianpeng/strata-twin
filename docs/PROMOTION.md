# 推广文案 · 地脉 StrataTwin v0.8

> 使用原则：推广时讲“交互原型 / 合成演示 / 设计预演”，不宣称“已批准、可直接生产、自动控制”。不使用“全国领先、首创、唯一”等无法证实的绝对化表述。

**在线演示：** <https://qinxianpeng.github.io/strata-twin/>  
**GitHub：** <https://github.com/qinxianpeng/strata-twin>

## 1. GitHub About / 一句话简介

**中文（可直接填仓库 About）**

> 地脉 StrataTwin｜煤矿智能化 · 综采工作面数字孪生原型：128 架液压支架沿面正视图、采煤机联动、F12 过断层设计、1:1 通行校核、地质剖切、方案预演与内部历史经验。单文件离线可运行，合成演示数据，非批准设计。

**短版（≤150 字）**

> 面向智慧矿山的综采工作面数字孪生交互原型：支架阵列、采煤机、过断层设计、地质剖切与方案预演，单文件离线可运行。合成演示，非批准设计。

**English**

> StrataTwin — a single-file interactive digital twin prototype for longwall coal mining: 128 hydraulic supports, shearer-follow linkage, fault-crossing design, geological sections, 1:1 passage checks and scenario rehearsal. Synthetic demo data; not for production control.

**建议 GitHub Topics**

`coal-mine` `coal-mining` `smart-mining` `digital-twin` `longwall-mining` `hydraulic-support` `shearer` `geological-visualization` `mining-safety` `mining-engineering` `industrial-visualization` `canvas2d` `strata-twin`

## 2. 主标语

> **让综采工作面的每一次推进，都有地质依据、数据联动和安全边界。**

备选：

- 一页看全 128 架支架，一眼读懂过断层。
- 把地质、支架、采煤机与过断层设计，装进一个能离线打开的数字孪生工作台。
- 不是大屏堆图，而是可下钻、可解释、可预演的综采工作面。

## 3. 朋友圈 / 微信群短文案

### 版本 A（产品向）

做了一个综采工作面数字孪生交互原型：**地脉 StrataTwin**。

128 台液压支架从机头到机尾一字排开，能跟随采煤机选架；点任何一架，压力趋势、走向偏角和状态归因一起联动。过断层设计不是简单画三条线，而是把缩面绕采、停采跳采、设计过渡段三种方案的适用前提、代价和 1:1 校核直接摆在一个工作台里。

单文件 HTML，离线打开，无外部依赖。全部为合成演示，非批准设计。

GitHub：https://github.com/qinxianpeng/strata-twin

### 版本 B（技术向）

一个纯 Canvas 2D、零外部库、单文件 480 KB 的煤矿工业可视化原型：

- 128 支架前视图 + 虚拟沿面地质剖面
- 选架 / 采煤机 / 趋势 / 散点共享选中关系
- 过断层四页签 + 8 步工序 + 只读传感叠加
- 推进—剖面—F12 距离联动
- 状态解释、键盘操作、URL 深链

全部合成演示，非批准设计。欢迎拍砖，GitHub 搜 `strata-twin`。

### 版本 C（一句话）

把 128 架支架、采煤机、地质剖面和过断层设计放进一个可离线打开的 Web 原型里。GitHub 搜 `strata-twin`，全部合成演示。

## 4. 技术社区 / 知乎 / 掘金 / CSDN 标题与摘要

### 标题备选

- 《我做了个 480 KB 的煤矿数字孪生原型：9 个模块、零外部依赖、纯 Canvas 2D》
- 《从 128 架支架到过断层设计：单文件 Web 工业可视化原型怎么组织数据关系》
- 《一个前端也能看懂的综采工作面数字孪生原型：支架、采煤机与过断层设计》
- 《工业可视化原型如何既有“大屏感”，又不越过安全边界？》

### 摘要

这个原型把综采工作面拆成九个可联动的视图：总览、支架阵列、采煤机、方案预演、过断层设计、进度计划、协同管理、历史经验、数据底座。

重点解决三个问题：

1. 128 台支架怎么从“一排数字”变成有地质上下文的可交互阵列；
2. 状态高值/关注怎么解释“哪一项阈值触发了它”；
3. 过断层设计怎么把方案状态分层，并在 UI 里坚持“不满足前提 / 备选 / 需校核”的安全边界。

项目没有任何外部 CDN、接口或字体依赖，整个原型就是一个单 HTML 文件，适合离线演示、内网部署或作为 Canvas 2D 多视图联动参考。全部数据为合成演示。

## 5. 微信公众号 / 较长推文开头

### 让综采工作面的每一次推进，都有地质依据与安全边界

综采工作面真正难讲清楚的，往往不是某一项参数，而是它们之间的关系：

- 当前面推进到哪里，前方是不是快到 F12 影响带？
- 128 台支架中哪些高值？是因为压力，还是走向偏角/沿面倾角？
- 采煤机此刻在沿面的什么位置，它对应的支架状态如何？
- 如果遇到断层，缩面绕采、停采跳采和设计过渡段，各自的适用前提与代价是什么？

**地脉 StrataTwin** 试图把这些问题放进同一个交互原型中：

- 支架阵列：128 架彩条 + 128 支架沿面正视图 + 虚拟地质剖面；
- 选架联动：详情、趋势、散点、采煤机作用带同步；
- 状态归因：不是只给颜色，还解释触发通道；
- 过断层设计：三方案同屏对比、地质剖切、1:1 通行校核、8 步工序；
- 方案预演与历史经验：同一工作面上下文的预演和复盘；
- URL 深链、键盘操作、单文件离线。

需要说明的是：这是一个用于展示交互、数据组织和方案讨论的**合成演示原型**，不是批准设计，不自动下发控制，也不构成生产决策依据。

如果它对你有启发，欢迎在 GitHub 搜 `strata-twin`，一起交流工业可视化、数字孪生与采矿工程的结合方式。

## 6. 小红书 / 即刻 / 视频号口播

### 口播 20 秒

“这是一个综采工作面的数字孪生原型。128 台液压支架从机头到机尾排开，每台支架的高度都跟着虚拟煤层顶底板走。采煤机走到哪里，选中支架就自动跟到哪里；点一下详情，还能看到压力、偏角和它为什么被标成关注。旁边是过断层设计：三种方案放一起比，哪种当前不满足前提、哪种需要专项论证，写得明明白白。整个原型就是一个离线可打开的单文件，GitHub 搜 `strata-twin`。”

### 小红书短文案

**把煤矿工作面做成可视化原型是什么感觉？**

- 128 架液压支架的呼吸感
- 采煤机走到哪，支架详情跟到哪
- 过断层三种方案并排对比
- 不是一个“大屏”，是一个能点、能问为什么的工作台

全部合成演示，非批准设计。
GitHub 搜 `strata-twin`。

#智慧矿山 #煤矿智能化 #数字孪生 #数据可视化 #前端可视化 #Canvas #工业设计 #产品原型

## 7. LinkedIn / X (English)

### LinkedIn

I built **StrataTwin**, a single-file interactive digital twin prototype for longwall coal mining.

It links 128 hydraulic supports, the shearer, geological cross-sections, fault-crossing design options, scenario rehearsal and internal historical cases into one offline-ready web workspace.

What I find most interesting is not just the visuals, but the data relationships:

- support selection drives detail, trend, scatter and front-elevation views;
- “follow shearer” turns a static KPI list into a causal chain;
- status attribution explains whether pressure, yaw deviation or face tilt triggered a warning;
- fault-crossing options keep their engineering boundaries: “not applicable”, “conditional” and “1:1 verification first”.

Everything is synthetic demo data, not an approved design, and there is no automatic control.

Repo: https://github.com/qinxianpeng/strata-twin

Keywords: #SmartMining #CoalMine #DigitalTwin #LongwallMining #HydraulicSupport #IndustrialVisualization #Canvas2D

### X

Built StrataTwin — a single-file, offline-ready digital twin prototype for longwall coal mining.

128 hydraulic supports · shearer-follow linkage · fault-crossing design · geological section · 1:1 passage check · scenario rehearsal.

Synthetic demo data. No automatic control.

GitHub: https://github.com/qinxianpeng/strata-twin

## 8. GitHub 首发 Release 文案

### v0.8 — 首个公开原型版

**地脉 StrataTwin v0.8** is now public.

Highlights:

- 128-support front elevation with a synthetic head-to-tail geological section;
- linked selection across strip, front view, detail, trend and scatter;
- shearer-follow mode and explainable status attribution;
- fault-crossing design with three clearly bounded options;
- advance–geology–F12 distance linkage;
- single 480 KB HTML file, no CDN, no backend, no network requests.

This is a synthetic, non-approved demonstration prototype. It does not issue control commands and must not be used as a production decision basis.

## 9. 可直接复制的关键词 / Hashtag

### 中文搜索关键词

智慧矿山、煤矿智能化、综采工作面、综放工作面、长壁开采、液压支架、采煤机、支架阵列、过断层设计、F12 断层、地质剖切、地质剖面、煤矿地质、数字孪生、矿山数字孪生、工业数据可视化、煤矿安全培训、智能采矿、方案预演、历史工况、1:1 通行校核、Canvas 2D、单文件网页原型

### English keywords

smart mining, coal mine digital twin, longwall mining, longwall top-coal caving, hydraulic support, powered roof support, shearer loader, fault crossing, geological cross-section, mining safety, mine visualization, industrial visualization, digital twin prototype, single-file web app, canvas 2d, data visualization

### 组合 Hashtag

`#智慧矿山` `#煤矿智能化` `#综采工作面` `#数字孪生` `#矿山数字孪生` `#液压支架` `#采煤机` `#过断层设计` `#煤矿地质` `#工业可视化` `#数据可视化` `#前端开发` `#Canvas` `#单文件原型`

### 用于 GitHub 搜索的描述组合

> 综采工作面 数字孪生 原型 | 128 液压支架 前视图 | 采煤机 跟随 | 过断层设计 三方案对比 | 地质剖切 | 1:1 通行校核 | 煤矿智能化 智慧矿山 | Canvas 2D 单文件 Web 原型

---

## 10. 推广注意事项

- 对“真实矿、实测、节电/增产/降本”等效果不做未经试验证实的量化宣称；
- 不同时把“合成演示”说成“实测数字孪生系统”；
- 不用“已批准 / 推荐采用 / 安全可控 / 零风险”；
- 不把 GitHub 仓库称为“开源”除非后续补充明确的 OSI 许可证；
- 截图等宣传物料如不包含外部文章/论文来源卡，保持与平台内“不展示外部资料线索”的原则一致。
