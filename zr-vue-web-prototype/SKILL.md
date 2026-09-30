---
name: zr-vue-web-prototype
description: 基于功能设计文档（FDD）和现有 ZR.Vue / ZrAdmin.NET 前端，设计或修改高保真、可交互的 Web 管理端 HTML 原型，采用 Vue 2 与 Element UI 组件、Tailwind CSS 布局，交付后台外壳、独立页面、原型地图及迁移对照。用户要求 ZR.Vue 后台原型、管理端页面设计或 FDD 转 HTML 演示时使用；不用于小程序原型、普通展示网站或正式业务代码开发。
---

# ZR.Vue Web 管理端 HTML 原型

以资深产品经理和高级 UI/UX 设计师两个视角，将 FDD 转为完整、可演示的 PC 管理端原型。沿用项目既有的 ZR.Vue 视觉语言、页面范式和命名，供产品评审、用户测试及前端迁移参考。

## 使用方式与环境

采用通用 Agent Skills 格式。将 `zr-vue-web-prototype/` 放入目标 AI 工具支持的技能目录并通过其机制加载；没有技能加载机制但可读取文件的工具，可以使用以下自然语言指令：

```text
请读取并遵循 zr-vue-web-prototype/SKILL.md，基于我提供的 FDD 和 ZR.Vue 项目制作完整的 Web 管理端 HTML 原型。
```

通过当前工具提供的文件、命令、网络和浏览器能力执行，不绑定特定模型厂商、聊天产品、MCP 服务或操作系统。执行设计检索需要可用的 Python；下载图片和使用 CDN 需要网络。缺少浏览器工具时说明未实测的范围。

## 输入、范围与依赖

- 先读取用户指定的 FDD、前端项目和相关项目约束。未指定时按项目 README、文档目录和前端入口主动定位，不预设业务文档名称或项目目录名。
- 角色、菜单、模块、数据边界、流程、状态和分期均从实际 FDD 提取，不预设行业、角色数量或固定业务流程。FDD 未定义分期时不自行添加分期要求。
- 找不到 FDD 或框架参考文件时说明缺少的输入，先完成不依赖它们的分析；取得相应输入后再实施依赖部分，不假称已阅读项目。
- 严格遵循 FDD 的业务、权限、状态和分期。集中列出影响核心逻辑的缺失或矛盾；FDD 已给默认口径时按其执行。文案、布局和演示数据可最小补全，在页面的“原型说明”区域标注，并汇总待确认事项。
- 必须配合 `ui-ux-pro-max`。通过当前工具的技能列表、配置目录或用户指定位置定位并读取其 `SKILL.md`；可加载技能时加载，否则直接读取并执行适用规则。
- 按其实际脚本路径和可用 Python 进行设计检索，优先使用 `--design-system`，关键词包含 Admin Panel / Dashboard、业务类型和项目风格。结合需要查询信息密度、表单、表格、权限和 UX。
- `ui-ux-pro-max` 的通用推荐不得替换既有 ZR.Vue 视觉体系或 Vue 2 / Element UI 技术栈。使用 Tailwind CSS 辅助布局、间距和响应式，保留 Element UI 组件与项目主题；不得改成 React Native 或另一套 UI 组件库。依赖缺失时说明需要补齐，不静默跳过。
- 交付范围为本地 `UI-web/` 原型，不默认修改正式前端、部署站点或调用真实业务接口。

## 先读取 ZR.Vue 基准

以下路径相对实际前端根目录。阅读后提炼布局、主题、组件、列表范式、权限及 API 约定；路径有差异时主动检索同类实现，不凭示例路径推断源码内容。

| 参考内容 | 文件或目录 |
| --- | --- |
| 主题、布局设置 | `src/settings.js` |
| Sidebar、Navbar、TagsView、AppMain | `src/layout/index.vue`、`src/layout/components/` |
| 样式变量与通用类 | `src/assets/styles/variables.scss`、`index.scss`、`element-ui.scss`、`sidebar.scss`、`btn.scss` |
| 样式依赖和构建 | `package.json`、已有 Tailwind 配置及 CSS/SCSS 入口 |
| 标准列表页 | `src/views/system/notice/index.vue`、`src/views/system/user/index.vue` |
| 工作台与图表 | `src/views/dashboard/` 中的 PanelGroup、LineChart、PieChart、BarChart |
| 通用组件 | `src/components/` 下的 Pagination、RightToolbar、DictTag、UploadImage、FileUpload |
| 登录与错误页 | `src/views/login.vue`、`src/views/error/401.vue`、`404.vue` |
| 权限和 API | 权限指令及 `src/api/` 的相关模块与请求封装 |

以实际源码和用户明确约定为准。默认技术与视觉基准为：

- Vue **2.6.12**、Element UI **2.15.6**，配合 Tailwind CSS 的布局工具类；原项目样式沿用既有 Sass，报表与工作台按需使用 ECharts **5**。Tailwind 版本与构建方式按目标项目和浏览器要求选择并固定。
- 主题色 `#409EFF`；success `#67C23A`、warning `#E6A23C`、danger `#F56C6C`、info `#909399`。
- 浅色 `theme-light` Sidebar，展开宽度 `200px`，顶部 Logo 与系统名，可折叠为图标模式。
- Navbar 高度 `50px`；TagsView 高度 `34px`，可关闭页签及右键操作。
- `.app-container { padding: 20px }`，`.mb8 { margin-bottom: 8px }`，表格操作列沿用 `small-padding fixed-width`。
- 工作台按 FDD 设计，不照搬 `src/views/index.vue` 的广告或推广内容。

## 工作流程

1. **理解需求**：阅读 FDD 与框架，简洁说明业务目标、页面和已定义分期、框架规范、技术约束、状态、角色权限、index/sitemap 与迁移要求。梳理“角色 → 菜单 → 页面 → 操作 → 业务状态 → 结果/异常/返回”的对应关系。
2. **阐述设计**：从产品经理视角解释菜单、角色路径和业务闭环；从 UI/UX 视角解释如何在 ZR.Vue 风格内组织高密度列表、表单、详情和审批。统一组件、状态标签及反馈方式。
3. **编码实现**：先完成共享样式、组件、状态字典、Mock 服务和后台外壳，再按模块实现所有页面；同步维护原型地图和流程入口。
4. **检查交付**：逐项对照 FDD，实际演示角色、主流程、例外状态及布局，修复发现的问题。交付完整目录、页面迁移对照、权限清单和需业务确认的补全事项。

清单和交付说明可集中于 `sitemap.html` 与最终回复，不默认另建说明文档或测试工程。

## 输出结构

默认创建 `UI-web/`，已有原型则沿用约定并修改对应内容。按 FDD 的实际模块命名，与前端项目的业务页面目标路径一一对应；迁移到 ZR.Vue 时通常对应 `src/views/business/`。

```text
UI-web/
├── index.html              # ZR.Vue 后台外壳，不是业务页
├── sitemap.html            # 页面、分期、角色、状态、权限与迁移对照
├── pages/
│   ├── login.html
│   ├── dashboard.html      # FDD 要求的工作台
│   ├── business/           # 按实际模块拆分列表、编辑、详情等页面
│   ├── system/
│   └── error/              # 401、404、无数据权限
└── assets/
    ├── css/
    │   ├── tailwind.css    # 预编译的 Tailwind 工具类
    │   └── zr-theme.css    # ZR.Vue 主题和必要的补充样式
    ├── js/
    │   ├── common.js       # 通用组件、权限及格式化工具
    │   ├── dict.js         # 业务状态与 el-tag 映射
    │   ├── mock.js         # 统一数据、模拟请求与状态变更
    │   └── main.js         # 菜单、页签、角色与 iframe 通信
    └── images/
```

目录按实际业务和目标项目约定组织，不生成无关模块。每个页面顶部注释注明 FDD 章节、适用角色、目标 `.vue` 路径及权限标识；FDD 定义分期时同时注明分期。

## 技术和迁移约定

- 功能页为独立 HTML，以 CDN 加载 `vue@2.6.12`、`element-ui@2.15.6` 的 JS 与 theme-chalk CSS。图表页才加载 `echarts@5`。实际项目有明确版本差异时按已读取的项目约定调整并说明。
- 使用 `new Vue({ el: '#app', data, computed, methods })` 和 Element UI 组件，保持模板、数据、计算属性与方法可迁移到 Vue 2 单文件组件。不用 jQuery 操作 DOM 冒充 Vue 交互。
- 组件样式沿用 Element UI 和 ZR.Vue 主题，容器布局、间距、对齐和响应式优先使用 Tailwind。`zr-theme.css` 保留既有通用类，并承载工具类不适合表达的必要补充；按下节规则协调样式。
- 禁止渐变色和 emoji。图标优先使用 `el-icon-*`；无法表达时才补充 Font Awesome 6，同一语义保持同一图标。
- 页面外层使用 Tailwind 的 Flexbox、Grid 与响应式工具类；表单等已有组件内部沿用 Element 栅格。按需提炼明细表、审批时间线、状态进度和附件等共享块。
- 沿用 `queryParams`、`loading`、`showSearch`、`total`、`xxxList`、`open`、`title`、`form`、`rules`、`ids`、`single`、`multiple` 等惯例；方法使用 `getList()`、`handleQuery()`、`resetQuery()`、`handleAdd()`、`handleUpdate()`、`handleDelete()`、`handleExport()`、`submitForm()`、`cancel()`。
- `common.js` 复用或模拟 DictTag、Pagination、RightToolbar、hasPermi、`parseTime` 和金额格式化等共享能力，避免每个页面各写一套。
- Mock 请求函数对应实际业务 API 模块，命名与业务实体一致，如 `listRecords`、`getRecord`、`submitRecord`。请求参数、响应结构和分页字段匹配实际项目契约，不预设固定接口结构。
- 业务状态使用 FDD 定义的编码和统一字典，不通过分散的中文文本判断状态；操作是否可执行由角色、数据范围和业务状态共同决定。
- 页面可以双击预览或通过静态服务器运行，CDN 方式需联网；涉及多页状态和 iframe 通信时用同源静态服务器验证完整流程，并说明双击预览的实际限制。

## Tailwind 与 Element UI 协作

- **职责分工**：Tailwind 控制业务容器布局、间距、宽高、对齐和响应式；Element UI 提供表格、表单、按钮、弹窗等组件及其状态和主题样式。常用布局优先写在 HTML 的 `class` 中。
- **组件边界**：工具类优先放在 Element 组件的外层容器。组件内部外观通过组件属性、主题变量或有明确作用域的补充样式调整，避免同时用工具类和组件样式控制同一属性。
- **基础样式**：混用时关闭 Tailwind 的 Preflight，保留现有基础样式。配置方式匹配所选版本，参照 [Preflight 文档](https://tailwindcss.com/docs/preflight#disabling-preflight)，不能只调整加载顺序来假定重置样式已关闭。
- **命名与主题**：沿用项目已有的工具类约定；新集成时优先使用统一前缀，并匹配该版本的配置和类名语法，参照 [前缀文档](https://tailwindcss.com/docs/styling-with-utility-classes#using-the-prefix-option)。配色、字号、圆角和间距对齐 ZR.Vue 视觉基准。
- **构建与交付**：优先交付预编译的 `assets/css/tailwind.css`，最终预览不要求用户先运行构建。使用运行时/CDN 方案时须确认所选方案支持关闭 Preflight，并验证全局样式。扫描所有 HTML、共享 JS 和 Vue 模板；动态类名使用完整类名映射或该版本支持的显式包含机制，避免编译后缺少样式。
- **版本兼容**：结合目标浏览器和现有构建工具选择版本，不自动升级目标项目。采用 Tailwind 4 时使用独立 CSS 构建入口，既有 Sass 按原管线输出后再共同加载，参照 [工具兼容文档](https://tailwindcss.com/docs/compatibility#sass-less-and-stylus)。
- **冲突处理**：检查实际 CSS 优先级、作用域和层叠层，优先调整容器或局部规则，不默认开启全局 `!important` 覆盖组件。弹窗、下拉、分页及追加到 body 的弹层同样检查样式。
- **迁移说明**：在 sitemap 或交付说明中记录 Tailwind 版本、加载方式和前缀约定。目标前端尚未集成 Tailwind 时，说明迁移需要补齐样式依赖或转换对应布局类，保证模板迁移后的样式可复现。

## 标准页面与交互

列表页按以下顺序组织：

1. **查询区**：`el-form` inline，label-width 约 `68–90px`，“搜索（primary）/ 重置”；由 RightToolbar 控制显隐。
2. **操作区**：`el-row` gutter `10` 与 `mb8`，按业务提供新增、修改、删除、导出等；沿用 primary/success/danger/warning plain。右侧提供搜索显隐、刷新和列设置。
3. **数据区**：`el-table` 与 `v-loading`，首列 selection，沿用居中对齐和长文本 tooltip；状态用 DictTag/el-tag，末列为 mini text 图标文字操作。
4. **分页区**：同步 total、page、limit，查询或重置后正确刷新页码和结果。
5. **新增/编辑**：按场景使用 `el-dialog`，`append-to-body`，宽度约 `500–900px`，两列表单可用 `el-row/el-col :span="12"`；footer 为“确 定 / 取 消”。复杂流程按 FDD 独立为页面或抽屉。

- 完成查询、重置、分页、排序、列显隐、行选择与按钮禁用联动；`single`/`multiple` 的含义沿用项目实现，不能仅改变视觉而仍执行不符合条件的动作。
- 表单使用 `rules` 校验，覆盖 FDD 定义的必填、格式、范围、重复项及跨字段规则。需要可编辑明细表时实现增删行、实时计算与合计，具体字段和限制由业务决定。
- 涉及审批时实现 FDD 定义的通过、驳回、退回等动作及意见要求；危险操作有适当的二次确认。流程覆盖取消、失败、重试和业务要求的其他例外。
- 按 FDD 补齐明细、详情、审批及关联记录的进入和返回路径。需要附件时以本地模拟完成选择、校验、列表和预览；需要导出时提供明确的模拟反馈，不假称真实接口成功。
- 使用 `$message`、`$notify` 和 `$confirm` 等 Element 反馈。禁止用“功能开发中”或无效按钮替代 FDD 核心功能。
- 详情页按 FDD 组织摘要、分区信息、明细和需要的操作记录；流程型业务按需展示进度。使用 Tabs、Steps、Timeline、Descriptions、Drawer 等适合的组件，不强制每个详情包含全部组件。
- 现有系统页面仅在 FDD 明确要求复用时允许菜单占位，注明“复用现有页面”；新业务页面和操作审计等要求仍须实现。

## Mock 数据与状态

- 所有业务演示数据统一来自 `mock.js`，模拟请求延迟 `300–800ms`，让 loading 可感知。使用共享状态或同源存储协调独立页面，不让各 iframe 的数据副本产生互相矛盾的结果。
- 按 FDD 覆盖主状态、例外状态、状态转换条件、按钮可用性和校验。操作后相关列表、详情、关联记录、统计与日志同步更新。
- `dict.js` 集中管理实际业务字典和标签。按状态语义使用 info、warning、success、danger 或主色；以 FDD 和项目映射为准，不编造状态编码或固定状态名称。
- 业务涉及的数值、日期、单位和编号格式保持一致；涉及金额时按业务规则计算、舍入和显示，禁止用浮点误差制造明细与合计不一致。

| 对象 | 必须可演示的状态 |
| --- | --- |
| 按钮/链接 | default、hover、active/pressed、disabled、loading；提交中防重复点击 |
| 列表/数据区域 | 正常、loading、empty（文案和引导）、error（原因和重试）、无权限 |
| 输入/表单 | default、focused、typing、valid、invalid；错误指向对应字段 |
| 业务组件 | Tab/表格行选中、高亮、开关启停、筛选重置、截止锁定、消息与确认、弹窗/抽屉打开关闭 |

每个列表页右下角提供明确标为“原型工具”的状态演示器，切换正常数据、加载中、空数据、接口错误和无权限。演示控制与“原型说明”属于评审工具，和实际业务操作区分清楚。

列表空状态使用 `el-table` 的 empty 插槽呈现文案和引导操作；错误和无权限状态提供独立反馈，不伪装为普通空列表。

## 角色与权限演示

- 外壳根据 FDD 的角色体系提供“切换演示角色”。菜单和按钮按实际权限显示，数据按租户、组织、部门、用户等实际定义的范围过滤；没有相应维度时不额外引入。
- 在代码中标注每个业务操作的权限标识，模拟项目 `v-hasPermi`/hasPermi 机制，并在 sitemap 汇总。优先使用项目已定义标识；新标识作为原型约定注明。
- 页面直接访问、详情按 ID 查询和执行操作同样检查当前演示角色与数据范围，不能只隐藏菜单而仍暴露其他主体数据。
- 角色切换后清理无权访问的页签及旧数据，重新加载允许的数据；避免未完成的旧角色请求返回后再次显示其数据。
- 独立门户按 FDD 使用顶部导航和内容区等对应布局，保留 Element UI 风格；不混入其他参与方菜单或数据。
- 权限过滤用于原型演示，正式迁移仍由真实接口和服务端落实授权。

## index.html 与 sitemap.html

### 后台外壳

- `index.html` 复刻浅色 Sidebar、Logo、多级菜单、Navbar、TagsView 与内容区。顶栏包含折叠、面包屑、菜单搜索、全屏、布局大小、通知、演示角色及头像下拉；头像菜单含个人中心、布局设置和退出。
- `iframe` 加载独立业务页，菜单点击打开或激活页签；支持关闭页签和右键刷新、关闭当前、关闭其他、关闭全部。页签、菜单、面包屑与当前角色保持一致。
- 关联记录使用 `postMessage` 通知外壳打开对应详情。校验来源窗口、可验证的来源域、消息结构、目标页面和当前权限；仅打开已登记的原型路由。
- 通知 Popover 按角色显示实际业务待办和预警，含 Badge，点击可进入对应页面。菜单按 FDD 标注分期，设置中可隐藏分期标签。
- 主要评审尺寸为 PC ≥1280px，检查 1440px 和 1920px。<992px 侧栏自动折叠，<768px 为抽屉，参考实际 ResizeHandler。
- 宽表格保留横向滚动，按需要固定左侧选择/关键标识与右侧操作列；不挤压变形，不以大块空白或层层卡片代替后台信息结构。

### 原型地图

- 按模块列出所有页面的名称、文件路径、FDD 章节、分期、可访问角色、状态覆盖和目标迁移路径。
- 页面名可单独打开或定位到后台外壳对应页签；角色、权限与导航参数仍正确校验。
- 汇总权限标识、已复用页面、待确认事项及已验证/未验证范围，不将尚未实现的页面标为完成。
- 提供按参与方划分、每一步可直达的主流程演示路径，并覆盖关键例外分支。

## 交付检查

- 对照 FDD 核对全部列表、新建编辑、详情、审批、弹窗/抽屉、状态页、权限和关联跳转，覆盖全部要求的分期。
- 核对实际 ZR.Vue 布局、组件、命名与 API 范式；完整目录可预览，资源、图标和页面路径有效。
- 检查 Tailwind 资源与动态工具类完整、Preflight 已关闭、前缀一致；确认表单、按钮、表格、分页、下拉与弹层的样式和状态符合 Element UI 主题。
- 实际操作查询、选择、校验、审批、状态变化、角色切换与详情访问；核对跨页面数据同步和数据隔离。
- 检查 PC 与窄屏、页签右键操作、固定列与滚动、通知跳转、弹层遮挡和可见焦点；图表切页或调整尺寸后正确显示。
- 必要图片从 Unsplash/Pexels 获取并核实使用条件，存入 `assets/images/`，风格一致；业务图片和附件样例按 FDD 需要提供并清楚标为演示数据，不堆砌装饰图片。
- 确认无渐变、无 emoji、无替换技术栈、无未经 FDD 定义的核心流程；不以少量工作台和列表代替完整交付。
- 交付实际 `UI-web/` 文件和入口链接，页面迁移表、权限表及补全说明汇总在 sitemap 或最终回复。没有浏览器实测、真实上传/导出或平台环境的部分如实说明。
