# Sampora 官网项目对话与执行记录

> 用途：作为 GitHub 仓库中的项目沟通记录、产品规划记录与页面执行记录。
> 说明：本文件根据当前 ChatGPT 对话中可见内容整理。部分早期对话在系统上下文中已被压缩为 `Skipped messages`，因此无法逐字恢复全部历史原文；这里保留的是当前可见对话中的核心需求、决策、修改方向和交付记录。

---

## 1. 项目背景

项目名称：**Sampora**

产品定位：面向海外 B2B，尤其是印度市场的调研供应运营平台。

核心方向：

- 不是普通问卷工具；
- 重点解决样本供应、供应商协作、质检替换、财务结算、审计证据、印度本地化上线等问题；
- 官网风格定位为深色 B2B SaaS / Operations Console / 科技控制台风格；
- 多语言支持：英文、中文、Hindi；
- 品牌名称从 SurveySaas / SurveySaaS 统一替换为 Sampora。

---

## 2. 首页阶段主要需求与决策

### 2.1 品牌与命名

用户要求将代码文件中的所有 SurveySaas / SurveySaaS 名称和缩写统一改为：

- Sampora
- Sampora Operations Console

### 2.2 首页视觉风格

首页采用：

- 深色 navy 背景；
- cyan 作为主要信号色；
- amber 作为供应商、回退、风险提示色；
- lime 作为成功状态色；
- 细网格背景；
- 控制台卡片；
- 拓扑图；
- 数据 KPI；
- 审计动态。

### 2.3 首页右侧拓扑图

用户要求右侧拓扑图支持：

- 点击放大；
- 弹窗查看；
- 放大后内容不能缺失；
- 拓扑图文字、节点、线条都要保留；
- 弹窗点击外部或 Esc 关闭。

后续根据产品语境，将原本不合理的 `RIVER_04` 改为更符合业务的供应商节点表达，例如 `SUP_04` / partner source / fallback 等逻辑。

### 2.4 首页标题与文案

首页标题经历多次调整，最终方向强调：

- 用一个实时层管理调查供应；
- 可见化样本供应；
- 谁在供样；
- 哪些通过质检；
- 哪些需要替换；
- 哪些可以进入财务结算。

核心价值表达：

> Sampora helps panel providers, fieldwork teams and sample suppliers control every project run: who is supplying, what passed QC, what needs replacement, and what is ready for finance.

中文方向：

> Sampora 帮助 Panel、实地执行和样本供应团队管住每个项目：谁在供样、什么通过质检、哪里需要替换、哪些可以进入财务结算。

---

## 3. 多语言系统

页面支持三种语言：

- English
- 中文
- हिन्दी

主要要求：

- 切换语言后，页面内容必须跟随切换；
- 刷新后保留用户选择的语言；
- Hindi 状态下尽量完整显示 Hindi；
- 保留品牌名和行业缩写：
  - Sampora
  - Panel
  - Supplier Network
  - Enterprise
  - QC
  - KPI
  - CPI
  - DPDP
  - GDPR
  - INR
  - GST
  - PROJECT 编号等。

曾修复的问题：

- 语言切换后部分文本没有变化；
- Hindi 页面仍残留过多英文；
- 拓扑图、控制台、KPI、Footer、FAQ、按钮等没有完全跟随语言切换；
- 刷新后语言回到英文；
- 页面文本节点被一次性替换后无法恢复。

最终方向：

- 使用统一翻译字典；
- 使用 `data-i18n` 或统一渲染函数；
- 避免直接修改不可逆文本；
- localStorage 保存语言状态。

---

## 4. 字体系统

用户要求全部字体改成免费可商用字体。

最终建议：

- 英文 / 拉丁文：Inter
- 中文：Noto Sans SC
- Hindi：Noto Sans Devanagari
- 控制台数字 / 项目编号 / 状态码：JetBrains Mono

---

## 5. 首页 Footer

根据用户提供的中国区网页截图，加入底部 Footer 信息：

### Product support

- Help documents
- Guide manual
- Feedback

### Company info

- About us
- Development history
- Contact us

### Access center

- Trial application
- Join us
- Information updates

### 联系信息

- 电话：400-660-0224
- 邮箱：jiayu@surveysaas.com
- 地址：中国安徽省六安市恒阳光城A座1506
- 版权：© 2024-2025 安徽省嘉禹企业服务有限公司版权所有
- 备案：皖ICP备2024045814号-2

Footer 风格：

- 深色卡片；
- cyan 图标点缀；
- 分隔线；
- 响应式布局；
- 多语言支持。

---

## 6. 顶部导航演进

顶部导航经过多次调整。

最初结构接近：

- Platform
- Solutions
- Workflow
- Product
- Customers
- Plans

后续方案建议为：

- Product / 产品
- Solutions / 解决方案
- Resources / 资源
- Pricing / 定价
- Book a demo / 预约演示

曾尝试过 Product 大型下拉菜单，类似 Calendly mega menu，但用户后续要求：

- 去除 Product 展开大菜单功能；
- 去除 Product 的跳转逻辑；
- 只保留顶部导航名称；
- 右侧新增“解决方案、资源、定价”三个导航名称；
- 暂时不做这三个页面。

---

## 7. 第二页面：解决方案页

用户提供 SaaS 版本命名方向，要求基于三种概念做第二页面。

最终判断：

这个页面不应是传统 Pricing 页面，而应是 **解决方案 / Solutions** 页面。

核心分为三种运营模式：

1. Panel Operations / 自有样本库方案
2. Supplier Network Operations / 供应商网络方案
3. Enterprise Operations / 企业运营方案

### 7.1 页面定位

原始方向：

> 按照你的样本供应运营方式设计解决方案。

优化后建议：

> Turn sample supply, QC and settlement into one visible delivery loop.  
> 把样本供应、质检与结算变成一条可见交付链路。  
> नमूना आपूर्ति, QC और सेटलमेंट को एक स्पष्ट डिलीवरी लूप में बदलें।

### 7.2 页面重点

解决方案页需要回答：

- 我是哪类团队？
- 我该选择哪种方案？
- Sampora 帮我控制哪条流程？
- 最终我能看到什么结果？
- 为什么适合印度和海外 B2B 市场？

### 7.3 三种方案

#### Panel Operations

适合拥有自有受访者资产的团队。

能力包括：

- 会员管理；
- 会员组；
- 会员等级；
- 调查站；
- 调查记录；
- 财务日志；
- 我的账单；
- 激励与支付。

#### Supplier Network Operations

适合协调外部样本供应商的团队。

能力包括：

- 供应商路由；
- 外部供应商协作；
- 项目分发；
- 配额监控；
- QC 记录审查；
- 替换与回退；
- 财务记录；
- 结算台账；
- 供应商账单。

这是主推方案，应标注：

- Recommended
- Best for supplier-led delivery
- 海外 B2B 首推方案

#### Enterprise Operations

适合同时需要供应控制和企业治理的机构。

能力包括：

- Panel + Supplier Network；
- 租户；
- 超管；
- 角色权限；
- 组织架构；
- 域名；
- 区域；
- 数据字典；
- 首选货币；
- 汇率表；
- 审计证据；
- 结算导出；
- 企业级交付管理。

---

## 8. 解决方案页右侧动态拓扑图

用户希望参考首页右侧动态拓扑图风格，为解决方案页生成类似动态视觉。

已设计方向：

- 右侧是一个深色 Operations Console 控制台；
- 顶部有运行状态和方案标签；
- 中部是动态拓扑图；
- 三种方案 Panel / Supplier Network / Enterprise 可切换；
- 动态线路根据当前方案高亮；
- cyan 表示主路径；
- amber 表示供应商 / fallback / ledger 路径；
- 控制节点和证据节点跟随切换；
- 支持多语言。

后续用户要求删除拓扑图下方指标卡和审计动态区域，因此保留更简洁的拓扑视觉。

---

## 9. 解决方案页优化方案

最终优化方向：

### 9.1 文案升级

从“概念型解决方案页”升级为“销售型解决方案页”。

核心标题建议：

- EN：Turn sample supply, QC and settlement into one visible delivery loop.
- 中文：把样本供应、质检与结算变成一条可见交付链路。
- Hindi：नमूना आपूर्ति, QC और सेटलमेंट को एक स्पष्ट डिलीवरी लूप में बदलें।

### 9.2 强化 Supplier Network

Supplier Network 是海外 B2B 的主推方案，应强化：

- 供应商路由；
- 配额；
- QC；
- 替换；
- 财务；
- 结算；
- 供应商协作；
- 审计证据。

### 9.3 新增 India-ready 板块

建议增加：

- DPDP-ready workflow
- INR / GST settlement path
- Hindi-ready experience
- Domain and rollout checklist

中文：

- DPDP-ready 工作流；
- INR / GST 结算路径；
- Hindi-ready 体验；
- 域名与区域上线清单。

### 9.4 产品证据区

将“产品能力”改成更具体的“客户能在后台看到什么”：

- Project list
- Quota status
- QC records
- Termination records
- Finance logs
- Bills
- Audit export
- Supplier workspace
- Survey station
- Admin setup console

---

## 10. 当前交付文件记录

对话中曾生成/修改过多个 HTML 文件，包括：

- 首页优化版；
- 首页多语言修复版；
- 首页 Footer 增强版；
- 首页 Product 菜单版；
- 首页去除 Product 下拉版；
- 解决方案动态拓扑替换版；
- 解决方案动态拓扑细节优化版；
- 解决方案删除标注区域版；
- 解决方案标题间距与拓扑留白优化版；
- 解决方案销售文案与印度本地化优化版。

当前最近文件：

- `解决方案_销售文案与印度本地化优化版.html`

---

## 11. 后续建议

### 11.1 GitHub 仓库结构建议

```text
sampora-website/
├── README.md
├── docs/
│   ├── conversation-log.md
│   ├── product-strategy.md
│   ├── solutions-page-plan.md
│   └── localization-notes.md
├── pages/
│   ├── solutions.html
│   ├── resources.html
│   └── pricing.html
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── index.html
```

### 11.2 建议提交信息

```text
docs: add Sampora website planning and conversation record
```

或者：

```text
feat: add Sampora solutions page and multilingual website notes
```

---

## 12. 备注

本文件用于上传到 GitHub，记录 Sampora 官网项目从首页搭建、视觉优化、多语言、导航设计、Footer、解决方案页规划到动态拓扑图设计的主要过程。

