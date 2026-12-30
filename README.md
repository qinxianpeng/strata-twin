# 地脉 StrataTwin · 综采面地质数字孪生原型

[![Deploy static site to GitHub Pages](https://github.com/qinxianpeng/strata-twin/actions/workflows/pages.yml/badge.svg)](https://github.com/qinxianpeng/strata-twin/actions/workflows/pages.yml)
[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-qinxianpeng.github.io%2Fstrata--twin-35e3c1)](https://qinxianpeng.github.io/strata-twin/)

**在线体验：[https://qinxianpeng.github.io/strata-twin/](https://qinxianpeng.github.io/strata-twin/)**  
**GitHub 仓库：[https://github.com/qinxianpeng/strata-twin](https://github.com/qinxianpeng/strata-twin)**

**v0.8 · 单文件静态演示 · Canvas 2D · 离线可运行**

> **智慧矿山 · 煤矿智能化 · 综采工作面数字孪生 · 液压支架 · 采煤机 · 过断层设计 · 地质可视化**

面向 3101 大倾角综放工作面的采场数字孪生交互原型：把工作面空间位置、支架姿态与阻力、采煤机、断层设计、方案预演、计划协同与内部历史经验放在同一条可追溯的演示链上。

> **重要边界**：本项目全部数据为合成演示数据，不是实测数据，不是批准设计，不构成生产决策依据；页面不自动控制、不自动下发。真实生产使用前必须接入本矿实测数据、完成本矿机型与措施核定。

---

<p align="center">
  <img src="docs/social-preview.png" alt="地脉 StrataTwin 综采工作面数字孪生原型封面：智慧矿山、煤矿智能化、液压支架、采煤机、过断层设计" width="100%">
</p>

## 产品特性速览

- **不是大屏堆图，而是连续工作流**：总览 → 支架阵列 → 采煤机 → 方案预演 → 过断层设计 → 进度计划 → 协同管理 → 历史经验 → 数据底座；
- **数据关系可见**：128 台支架共享选中键，选架联动彩条、前视图、详情、趋势、散点与采煤机作用带；
- **能解释“为什么”**：状态归因明确显示阻力、相对走向偏角、沿面倾角中是哪一项触发高值/关注；
- **主动联动**：默认“跟随采煤机”，点击支架自动切为手动定位；点击采煤机对应支架可重新跟随；
- **把安全边界做成产品能力**：过断层三方案分层为“当前不满足前提 / 备选 · 需专项论证 / 建议先做 1:1 校核”，不写“推荐采用/已批准”；
- **单文件、离线、零外部依赖**：约 480 KB 单 HTML，双击即用，可放 GitHub Pages、内网或随邮件传阅。

更完整的产品特性和用户分析见 [docs/PRODUCT_ANALYSIS.md](docs/PRODUCT_ANALYSIS.md)；可直接复制的推广文案与关键词见 [docs/PROMOTION.md](docs/PROMOTION.md)。

---

## 界面预览

<p align="center">
  <img src="docs/screenshots/01-overview.png" alt="采场总览" width="900">
</p>

<p align="center"><sub>采场总览：空间位置、传感响应与前方地质放在同一张态势图上</sub></p>

<p align="center">
  <img src="docs/screenshots/02-supports.png" alt="支架阵列 · 128 支架前视图与推进动态" width="900">
</p>

<p align="center"><sub>支架阵列：128 支架沿面正视图、跟随采煤机、推进动态与状态归因</sub></p>

<p align="center">
  <img src="docs/screenshots/03-fault-compare.png" alt="过断层设计 · 三方案对比" width="900">
</p>

<p align="center"><sub>过断层设计：三方案同屏对比、平面叠加与五行比较矩阵</sub></p>

---

## 它包含什么

| 模块 | 内容 |
|---|---|
| **采场总览** | 3101 工作面平面、当前面、F12 影响带、30 d 预测、风险研判与风险项入口 |
| **支架阵列** | 128 台液压支架彩条与沿面正视图、虚拟沿面地质剖面、工作阻力/倾角着色、单架详情、趋势、散点 |
| **支架—采煤机联动** | 采煤机位置与对应支架、作用带高亮、跟随采煤机、状态归因、推进动态（0–60 m） |
| **采煤机** | 沿面位置、牵引、截割、滚筒电流、邻架压力、工况说明与支架联动 |
| **方案预演** | 推进情景、参数、关键时间窗、预演回放与不确定性提示 |
| **过断层设计** | 方案对比、地质剖切、1:1 通行校核、8 步工序监测与只读传感叠加 |
| **进度计划** | 甘特视图、周节点、任务依据、F12 预测任务与过断层设计入口 |
| **协同管理** | 待办、确认、记录与专业协同流程 |
| **历史经验** | 内部历史工况、处理方案与实际结果；不含外部文章、论文或来源卡 |
| **数据底座** | 数据链路、版本与合成数据说明 |

### 主要交互

- 支架阵列支持 **跟随采煤机** 自动选架；点击任意支架切为手动定位；
- 点击前视图/彩条/散点可联动单架详情、60 s 趋势和压力—偏角散点；
- 支架状态不是只看压力：明确给出阻力、走向偏角、沿面倾角的**状态归因**；
- 工作面推进与 F12 距离联动：+0 m → 距影响带 63.6 m，+60 m → 3.6 m；
- 过断层设计三方案状态分层：缩面绕采“当前不满足前提”、停采跳采“备选 · 需专项论证”、设计过渡段“建议先做 1:1 校核”；
- 导水通道图层默认关闭，开启后标注“演示假设 · 未实测”；
- 工序监测可播放/暂停、逐步切换，只读复用现有 128 架状态带；
- 支持键盘 `←` / `→` 逐架查看支架，`Shift + ←/→` 跳 8 架，`Home` / `End` 首尾；
- 支持 URL 参数直达：`?view=fault&ftab=check`、`?view=fault&ftab=geology`、`?view=fault&ftab=sequence&fstep=4` 等。

---

## 快速打开

### 在线访问

[打开 GitHub Pages 在线演示](https://qinxianpeng.github.io/strata-twin/)

常用直达入口：

- [过断层通行校核](https://qinxianpeng.github.io/strata-twin/?view=fault&ftab=check)
- [过断层地质剖切](https://qinxianpeng.github.io/strata-twin/?view=fault&ftab=geology)
- [过断层工序监测](https://qinxianpeng.github.io/strata-twin/?view=fault&ftab=sequence&fstep=4)

### 直接打开

解压/克隆后，双击根目录的 `index.html` 即可。页面不依赖外部 CDN、字体、图片、脚本或接口。

### 本地 HTTP

```powershell
cd StrataTwin_GitHub_v0.8
python -m http.server 4173
# 浏览器打开 http://127.0.0.1:4173/
```

推荐使用本机现代浏览器：Edge / Chrome / Chromium。最低桌面宽度建议 1280 px。

---

## 发布到 GitHub Pages

本仓库已经改成 GitHub 结构：

- 移除了 Netlify 的 `netlify.toml`；
- 新增 `.github/workflows/pages.yml`（GitHub Actions 自动发布 Pages）；
- 新增 `.nojekyll`；
- 新增 `README.md`、`CHANGELOG.md`、`docs/`、`.gitignore`。

### 方式 A：使用内置 Actions 工作流（推荐）

1. 在 GitHub 新建仓库，例如 `strata-twin`；
2. 把本目录内容上传到仓库根目录：
   - `index.html`
   - `README.md`
   - `CHANGELOG.md`
   - `.nojekyll`
   - `.gitignore`
   - `.github/workflows/pages.yml`
   - `docs/screenshots/...`
3. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**；
4. 提交到 `main` 或在 **Actions** 中手动运行 `Deploy static site to GitHub Pages`；
5. 完成后访问：

   `https://<你的 GitHub 用户名>.github.io/<仓库名>/`

> 这是纯静态单文件项目，所有资源使用相对路径或内联内容，能够直接在 `/<仓库名>/` 子路径下运行，无需配置 base path。

### 方式 B：从分支直接发布

如果不想用 Actions：

1. **Settings → Pages → Build and deployment → Source** 选 **Deploy from a branch**；
2. Branch 选 `main`，目录选 `/ (root)`；
3. 保存后等待 Pages 生成 URL。

> GitHub Free 账号通常需要把仓库设为 **Public** 才能使用 Pages；私有仓库的 Pages 能力取决于你的 GitHub 套餐。

### 自定义域名

需要品牌域名时，在 **Settings → Pages → Custom domain** 填写域名，并按 GitHub 提示配置 DNS 与 HTTPS。中国大陆访问速度与备案要求按域名/托管线路实际条件确认。

---

## 数据与证据边界

- 所有工作面、支架压力/姿态、采煤机、地质剖面、F12、设备限值、工序动作与方案结果均为**合成演示数据**；
- 页面已经明确标识“合成演示 / 非批准设计 / 占位 / 待本矿机型核定 / 未测”等边界；
- 不把 F12 写成已证实导水断层；
- 不出现“推荐采用 / 已批准 / 安全可控 / 零风险”等结论；
- 不自动下发控制，不自动执行；
- 运行时无网络请求，无 `fetch` / `XMLHttpRequest` / 外部图片 / 外部字体 / 第三方统计；
- 请勿在公开演示页面填写任何真实人员、设备或生产敏感信息。

真实接入时需要替换：本矿 F12 实测倾角/导水性/瓦斯/含水层资料、支架与采煤机真实遥测、设备厂家限值、经批准的 1:1 几何与施工措施。

---

## 验证情况

源工作区保留的验收脚本（未随本产品包发布）均通过：

- `verify_v2.cjs`：原有交互回归；
- `verify_v5.cjs`：历史经验、无外部资料、跨模块回归；
- `verify_v6.cjs`：过断层四页签、三方案、图层、1:1 校核、8 步工序；
- `verify_v7.cjs`：128 支架前视图、推进动态、采煤机协同；
- `verify_v8.cjs`：跟随采煤机、状态归因、推进—剖面—F12 联动、键盘操作；
- 390 / 768 / 1100 / 1440 / 1600 px 页面无横向溢出；
- 独立无头浏览器检查：0 运行时异常。

---

## 推广与关键词

项目定位关键词：**智慧矿山、煤矿智能化、综采工作面、长壁综放、液压支架、采煤机、过断层设计、F12 断层、地质剖切、煤矿地质、数字孪生、工业数据可视化、Canvas 2D、单文件 Web 原型**。

English keywords: **smart mining, coal mine digital twin, longwall mining, hydraulic support, shearer loader, fault crossing, geological visualization, mining safety, industrial visualization, canvas 2d, single-file web app**.

推广文案、标题备选、朋友圈/公众号/LinkedIn/X 版本见 [docs/PROMOTION.md](docs/PROMOTION.md)。

---

## 版本记录

详细见 [CHANGELOG.md](CHANGELOG.md)。

- **v0.8**：数据关系驱动的交互优化：跟随采煤机、状态归因、推进—虚拟剖面—F12 距离联动、键盘选架。
- **v0.7**：128 支架沿面正视图 + 虚拟地质剖面、推进动态、采煤机协同。
- **v0.6**：过断层设计四页签融入现有产品，方案三态与跨模块联动。
- **v0.5**：历史经验改为内部工况库，移除外部资料/来源卡。

---

## 目录结构

```text
.
├─ index.html                     # 完整可运行原型（v0.8 单文件）
├─ README.md
├─ CHANGELOG.md
├─ .gitignore
├─ .nojekyll
├─ .github/
│  └─ workflows/
│     └─ pages.yml                # GitHub Pages 自动部署
└─ docs/
   ├─ PRODUCT_ANALYSIS.md         # 产品特性、用户、壁垒与限制
   ├─ PROMOTION.md                # 推广文案、标题、Hashtag 与关键词
   ├─ social-preview.png          # GitHub 社交分享封面
   └─ screenshots/                # README 使用的界面截图
      ├─ 01-overview.png
      ├─ 02-supports.png
      └─ 03-fault-compare.png
```

`index.html` 内联了样式、脚本、数据与 favicon；不需要构建命令。

---

## 使用与授权

本仓库用于作品展示、方案评审与技术交流。**未附开源许可证，默认保留所有权利**；未经作者/权利人书面许可，不授予复制、修改、商用或再分发许可。若需开源或商用，请先补充相应许可证与授权文件。

---

**StrataTwin v0.8** · 合成演示数据 · 非批准设计 · 不自动下发控制
