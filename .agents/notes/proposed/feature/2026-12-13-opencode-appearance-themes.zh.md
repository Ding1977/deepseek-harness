# Agent Note: 面向 DSH 的 OpenCode 兼容外观设置与配色主题

Status: proposed

[English](2026-12-13-opencode-appearance-themes.md) | 中文

## 问题

DSH Web 客户端提供浅色、深色、跟随系统三种偏好、三种字体角色和按角色区分的字号，但没有配色主题。OpenCode 提供 47 个具名配色主题，以及一个把配色方案、主题、字体、缩放和减弱动态效果放在一起的外观页。在两个产品之间切换的用户会期待同样的主题选择。

当前 [`ui-theme`](../../../../packages/client/ui-theme/README.zh.md) 模型把两个维度混在一起。`preference` 既是浅色、深色、跟随系统的选择，在第三方主题出现时又是主题 id；`setTheme` 只写入内置偏好，第三方主题 id 不会进入 Host 设置 schema。因此选中的第三方主题无法跨重启保留，Host 渲染 index 时无从得知，两个浏览器窗口也无法保持一致。直接加一个主题选择器，要么丢失持久化，要么引入第二套相互竞争的主题存储。

DSH 的颜色体系也与 OpenCode 不同。DSH 在静态色阶之上拥有 135 个语义 alias，详见 [Web styling](../../../../docs/web-styling.zh.md)；其中很多 alias 为边框、hover、菜单、语法高亮、JSON 树和 diff 写死了 rgba 值。OpenCode 主题提供 11 个调色板种子和按 token 的 override，并期待 OpenCode 自己的推导引擎。没有桥接层就把种子搬进 DSH，会让界面的大片区域继续停留在 DSH 蓝色上。

因此这个功能需要一等公民的配色主题维度、一份明确的 OpenCode 到 DSH 桥接规则，以及一条与运行时使用同一套 materialize 结果的首屏路径，同时逐字节保留 DSH 默认配色。

## 提案

在 `@deepseek-ai/dsh-client-ui-theme` 中新增 **主题 family** 维度：

- `preference` 保持当前含义：`light | dark | system`。
- 新增 Host 侧 `theme` 设置，存储主题 family id，默认 `dsh`。
- 内置 `dsh` 是由现有 `light` 与 `dark` 定义组成的 family，token 为空；选择它不产生任何变化。
- 每个 OpenCode 主题注册为两个共享同一 `family` 的 `ThemeDefinition`；选择器只显示一行，运行时按解析后的方案取对应变体。
- OpenCode 主题数据以 JSON 形式 vendor，经同一套桥接 materialize，并同时供 Host index 注入和客户端运行时使用。
- 第一阶段在现有外观分组中新增“主题”行。独立的“外观”设置分区、全局缩放、减弱动态效果开关和自定义主题导入属于后续阶段。

本提案刻意不做完整 OpenCode 移植。DSH 保留自己的组件结构、字体排印、层级、图标和交互；只有颜色 token 改变。

## 设置模型与运行时

`ThemeSettings` 新增 `theme: string`，默认 `'dsh'`，最长 64 个字符，并沿用现有 `ui-theme` namespace 持久化。Host `Config` 新增 `theme: Volatile<string>`。缺少该字段的既有设置文档仍然有效，schema default 会补齐。

`ThemeDefinition` 新增可选的 `name` 和 `family` 元数据：

```ts
interface ThemeDefinition {
  id: string
  name?: string
  family?: string
  colorScheme: 'light' | 'dark'
  tokens: ThemeTokens
  icons?: IconReplacements
}
```

缺少 `family` 时，family 等于定义自身的 id，因此现有第三方 `register()` 调用继续有效。运行时按三步解析当前定义：

1. 把 `preference` 解析为 `light` 或 `dark`，`system` 使用 `prefers-color-scheme`。
2. 收集 `family ?? id` 等于 `themeId` 的定义。
3. 优先选择 `colorScheme` 与解析结果一致的定义。如果该 family 只有一个定义，就使用它，并让 `active.colorScheme` 跟随该定义。如果 family 不存在，使用内置 `dsh` 的对应变体。

`ThemeSnapshot` 新增 `themeId: string`；`active`、`themes`、字体和 revision 保持现有形状。`themeId` 报告存储的选择，`active` 报告实际生效的定义，因此 family 缺失时选择器仍能看到存储的 id，而渲染回退到 `dsh`。选择器从 `themes` 按 `family ?? id` 推导 family，不引入第二套注册表。

运行时暴露两个写入口：

```ts
setColorScheme(preference: ThemePreference): void
setTheme(themeId: string): void
```

`setColorScheme` 写入 `preference`；`setTheme` 写入 `theme`，并对没有注册 family 的 id 抛错，与当前未知 id 行为一致。在一个版本内，`setTheme('light' | 'dark' | 'system')` 路由到 `setColorScheme`，因此现有调用方和当前外观行继续工作；新代码使用两个显式方法。升级指南记录这次拆分。

两个字段的写入共用现有的 pending-write 与 adoption 保护：Host 回声不能覆盖更新的本地选择，写入结束后才采纳持久 section。

## 主题目录与引入

目录放在 `ui-theme`，因为该包拥有颜色 token。目录分两部分：

- `themes/opencode/*.json`：vendor 的 OpenCode 主题文件，附带来源与许可。
- `src/theme-catalog.ts`：类型化元数据和 `dsh` family，由 vendor 文件生成或校验。

初始来源为 OpenCode Desktop 2.5.1：46 个主题 JSON 文件，加上以 vendor JSON 形式捕获的内置 `oc-2` 默认主题。同步脚本记录来源版本或 commit，按接受的 schema 校验每个文件，并生成带每个主题内容哈希的目录。vendor JSON 与生成目录不一致时，仓库检查失败。主题 id 为 `opencode:<file.id>`，显示名保留 OpenCode 名称，`dsh` 始终排在最前。OpenCode 的默认 `oc-2` 以 `opencode:oc-2` 提供，而不是作为 DSH 默认。

OpenCode 以 MIT 许可分发这些主题定义；vendor 评审在主题派生自上游项目时记录逐主题来源，包的第三方声明注明 OpenCode 与固定来源。功能不在运行时抓取主题。

## OpenCode 到 DSH 的桥接

桥接是一个纯函数：

```ts
materializeOpenCodeTheme(theme: OpenCodeThemeFile, scheme: 'light' | 'dark'): ThemeTokens
```

它合并三层，后面的层覆盖前面的层。

### 调色板种子到 DSH 静态色阶

第一层从 OpenCode 种子重建 DSH 静态色阶。引用 `--dsw-static-*` 的 DSH alias 随后自动跟随。

| OpenCode 种子 | DSH 静态族 | 预期用途 |
|---|---|---|
| `neutral` | `neutral-bluish-*`、`neutral-*` | 背景、层、卡片、菜单、滚动条 |
| `ink` | 中性色阶端点、文本与边框锚点 | 主文本、反色表面、边框 |
| `interactive` | `deepseek-*`、`blue-*` | 主操作、链接、焦点、选中 |
| `primary` | 强调与高亮步进 | 标题、强调、品牌强调色 |
| `accent` | `violet-*` | 完成态、图表、装饰强调 |
| `success` | `green-*` | 成功态与 diff 新增 |
| `warning` | `amber-*` | 警告态 |
| `error` | `red-*` | 错误态与 diff 删除 |
| `info` | 蓝或青方向 | 信息态 |
| `diffAdd`、`diffDelete` | diff 填充、gutter 与 marker alias | 代码 diff |

色阶使用 DSH 现有步进锚点和 `color-mix(in oklab, ...)` 表达式，不新增颜色引擎。浅色与深色色阶分别把 `neutral` 锚定在背景步、把 `ink` 锚定在前景步，从而保持现有 `bg-base`/`label-primary` 关系。`green-500-a08` 这类 alpha 变体由同一种子生成，避免字面量 alpha token 继续停留在 DSH 绿色上。绝对锚点保持绝对：演示舞台仍为黑色，彩色背景上的标签仍为白色，由第二层重新钉住，而不是继承主题化后的中性端点。

桥接不得把 OpenCode `primary` 直接映射到 `--dsw-alias-brand-primary`：DSH 的 `brand-primary` 是黑白单色品牌 token。OpenCode 的操作色是 `interactive`；该种子映射到 `brand-primary-new-color`、`link`、`state-business-*` 和主按钮 token。

### DSH 字面量 alias 补丁

第二层覆盖不引用静态色阶的 alias。它们包括 `border-l1` 到 `border-l4`、交互 hover 与 active 填充、遮罩、菜单表面、hovercard、toast、tooltip 表面、滚动条颜色、JSON 树颜色、文件 diff 填充、图表颜色和外观选中填充。这一层还把 `--dsw-alias-bg-presentation-stage` 与 `--dsw-alias-label-on-color` 重新钉回绝对黑白约定。每个补丁都是桥接层中的具名条目，而不是开放式 token 遍历，因此漏掉 alias 会在评审中可见。

菜单材质保留现有透明度与 backdrop-filter 约定；主题改变颜色，不改变模糊或层级。除非主题自身的 override 另有规定，toast、tooltip 和 hovercard 在两种配色下都保持深色表面。

### OpenCode overrides

第三层映射作者显式意图：

- `text-strong`、`text-base`、`text-weak`、`text-weaker` 映射到 primary、secondary、tertiary 和 caption 标签。
- `border-weak-base`、`border-weaker-base` 映射到最弱的两级边框。
- `surface-base`、`surface-raised-base` 映射到 base 和 layer-1 背景。
- `syntax-comment`、`syntax-keyword`、`syntax-string`、`syntax-primitive`、`syntax-property`、`syntax-type`、`syntax-constant` 映射到对应 `--shiki-token-*` 变量。
- `syntax-diff-add`、`syntax-diff-delete` 映射到代码 diff alias。

`v2Overrides` 不是第二套公开 token 词汇。桥接只消费少量在 DSH 中有直接对应项的键，例如对比表面色；其余 `v2-*` 条目忽略。未知 override 名称同样忽略，不会作为任意 CSS 变量注入。

### 默认恒等与对比度

`dsh` 不调用 `materializeOpenCodeTheme`；`dsh` family 使用空 token。快照测试断言选择 `dsh` 不产生任何 token 覆盖。

每个 materialize 后的浅色/深色对在进入目录前都通过对比度检查：primary 与 secondary 标签在 base 和 layer-1 背景上，状态色在对应表面上，语法色在代码背景上。失败的主题会被排除或修正桥接条目；检查不按主题豁免。

## 首屏与持久化

Host 从实时设置中得知选中的 `theme`。渲染 index 时，它查找 family，按当前 `preference` materialize 变体，并把 token 声明注入 head style：

- 固定 `light` 或 `dark`：为该变体写入一个 `body { ... }` 块；
- `system`：写入浅色块，再写入深色变体的 `@media (prefers-color-scheme: dark)` 块。

body bootstrap 脚本在应用模块运行前写入 `data-ds-theme-id` 并切换 `data-ds-dark-theme`。客户端运行时读取 `data-ds-theme-id`，用它初始化 `themeId`，并 materialize 同一套 token；因此首次应用的快照与首屏一致，不会先闪 DSH 配色。

index 只包含选中主题的 token，而不是全部 47 套。Host 按 `(themeId, preference)` 缓存 materialize 后的 CSS。未知或已移除的主题 id 回退到 `dsh`；下一次被接受的设置写入会替换过期 id，使 index 与客户端重新一致。

主题选择仍按已认证浏览器保存，沿用现有 [Host 偏好策略](../../implemented/bug-fix/2026-09-15-authenticated-browser-host-preferences.zh.md)。不引入新的跨设备同步。

## 外观设置 UI

第一阶段在现有外观卡片之后新增一个 `settings.general.item` 行：

```text
Theme
Choose a color theme; the DSH default palette stays unchanged    ● ● ●  Dune  v
```

该行使用主题 store 和其他外观行相同的 locale seat。点击后打开 `MenuSurface`，包含搜索框和两个分组：DSH 与 OpenCode。每个选项显示三色 swatch（背景、前景、强调色）和主题名。选择立即生效，写入 `theme`，并关闭菜单。键盘行为包括方向键、Enter、Escape 和 type-ahead；触发器暴露 `aria-expanded`，列表暴露当前选项。

`system` 下的 swatch 使用当前解析出的方案。选择器从不读取 `active.colorScheme` 来决定持久值；它读取 `themeId`。搜索无结果时显示简短空状态。视口宽度不超过 767 CSS px 时，该行把标题、描述和控件纵向堆叠，与现有字体行一致。

独立外观设置分区、hover 预览和全局缩放不属于第一阶段。hover 预览后续可以复用 `ctx.theme.overrideTokens('theme-preview', { light, dark })`：同一套 materialize 变体叠加在当前主题之上，离开时释放，点击时用 `setTheme` 提交。现有覆盖层约定已经支持这种做法，不需要第二套预览状态。

## 自定义主题导入

自定义 OpenCode 主题 JSON 是后续工作，不属于首个版本。可接受的路径是 Host 拥有的目录或显式导入动作，对主题做规范化、校验，并注册 `user:<id>` family。校验拒绝超过 64 KiB 的文件、超过 256 个 token 条目、非颜色值、未解析的 `var()` 引用、控制字符和 CSS 注入序列。导入主题还必须通过同一套对比度门禁。桥接与目录的设计让导入只增加数据来源，不增加第二套渲染器。

## 兼容与迁移

- 现有 `ui-theme` 文档通过 schema default 获得 `theme = 'dsh'`；加载时不需要写入。
- `setTheme('light' | 'dark' | 'system')` 通过兼容路径继续工作；`setTheme(familyId)` 选择配色主题。
- 现有第三方 `register()` 定义仍是单方案 family，可选元数据为空；除选中的 id 现在可以持久化外，行为不变。
- 不涉及 Session、工具或线上格式变更。设置保存在现有 Host 用户设置文档中。
- 实现会更新包 README、生成的 [config catalog](../../../../docs/config-catalog.zh.md)，并在升级指南记录 `setTheme` 拆分和 `theme` 字段。
- 不修改 DSH 默认 token。默认选项在选择器中保持第一，并作为未知 id 的回退。

## 备选方案

**独立插件加 localStorage。** 新客户端插件可以注册 OpenCode 定义，并用 `localStorage` 记住选择。这会失去 Host 设置边界：两个窗口可能不一致，重启后 index 注入没有持久真相，首屏也无从得知主题。已否决。

**移植 OpenCode 的完整主题引擎。** 复制推导引擎可以产生 OpenCode 的精确 token 值。但它仍然需要 DSH 映射层，会给仓库增加一大块需要维护的第三方代码，并让 DSH 颜色依赖一套为另一个 token 体系设计的算法。桥接保留种子和作者 override，同时把 DSH 语义写清楚。已否决。

**只映射核心 alias。** 只改背景、文本、主色和状态色范围小得多，但菜单、hover、代码高亮、JSON 树和 diff 会继续使用 DSH 颜色，主题看起来只应用了一半。作为目标形态已否决；如果完整桥接延期，它可以作为降级方案。

**把 OpenCode 默认主题设为 DSH 默认。** 这能立刻得到 OpenCode 的外观，但违背保留 DSH 配色的要求，并改变所有现有用户的首屏。已否决。

**用主题 CSS class 代替 token 快照。** 按 body 属性加载每套主题样式很容易编写，但会绕过 `ThemeSnapshot`，形成第二套颜色权威，并让 canvas、图表和 JavaScript 消费者拿不到主题值。已否决。

**第一阶段就建独立外观设置分区。** 把现有外观与字体行搬进新分区能更早匹配 OpenCode 页面，但这是与配色主题无关的信息架构变更。第一阶段保留现有 General 分组；分区迁移可以和缩放、减弱动态效果一起发布。本阶段否决，而不是产品层面否决。

## 验收标准

- 没有存储 `theme` 时，客户端渲染当前 DSH 配色，token 零差异。
- 选择 `opencode:dune` 后，两种方案下的背景、文本、边框、菜单、hover、代码高亮、JSON 树和 diff 都改变；选择在重启和第二个窗口后保留。
- 在 `system` 模式下，同一 family 随系统方案在浅色与深色变体之间切换。
- Host index 在应用脚本运行前包含选中主题的 token，且观察不到 DSH 配色的首屏闪烁。
- 选择器列出 `dsh` 加所有通过对比度门禁的 OpenCode 主题（最多 47 个），支持搜索和键盘选择，并在窄宽度下正确堆叠。
- 未知或已移除的主题 id 回退到 `dsh`，不抛异常。
- 每个发布主题通过对比度检查；每个 materialize 值通过颜色与注入校验；覆盖测试把每个 `--dsw-alias-*` 标记为静态色阶支撑、显式补丁或有意继承，新 alias 不能悄悄逃出主题化范围。
- 现有外观卡片、字体行和 `setTheme` 旧调用继续工作。
- `pnpm run verify-agent-note-format`、`pnpm run verify-translation-pairing`、包的单元与 Web 快照测试以及相关文档门禁通过；包 README、config catalog 和升级指南已更新。

## 风险

**保真度。** DSH 的语义 alias 与 OpenCode 的推导 token 无法做到像素一致。目标是 DSH 结构下的可识别主题身份；代表主题需要设计评审，提案不承诺复现 OpenCode 截图。

**token 覆盖。** 漏掉一个字面量 alias 会让某个组件停留在 DSH 配色上。桥接把字面量补丁放在一张具名表里，默认主题快照防止意外的全局漂移。

**对比度。** 部分调色板的强调色或状态色对比度偏低。对比度门禁可以排除主题或要求调整桥接；发布全部 47 套以通过检查为前提。

**首屏体积。** 选中主题会给每个 index 响应增加数 KB。只序列化一个变体，Host 缓存结果，不向不使用主题的客户端发送主题数据。

**安全。** 用户导入的主题是不可信 CSS 输入。后续导入路径使用严格颜色语法、固定 token 名、长度与数量限制，并禁止 `url()`、`var()` 和破坏声明的字符。首个版本只发布经过评审的 vendor JSON。

**维护。** OpenCode 可能改变主题 schema 或主题集合。Vendor 固定版本，同步脚本校验并重新生成目录，仓库检查在未记录的漂移上失败。

**API 变动。** 把 `preference` 与 `theme` 拆开改变了外部调用方对 `setTheme` 的理解。兼容路径在一个版本内覆盖方案 id，升级指南会写明新方法。

**包体积与启动成本。** 预先生成全部 47 个 family 会增加不必要的工作。目录按需 materialize 选中 family，并按 family 与方案缓存；选择器只需要元数据和 swatch。

## 交付阶段

1. **模型与运行时：** `theme` 设置、family 元数据、解析、持久化、首屏参数、兼容路径、默认恒等测试。
2. **桥接与目录：** vendor 的 OpenCode 2.5.1 主题、同步与检查脚本、materializer、对比度与注入测试、`dsh` 恒等。
3. **选择器与首屏：** 主题行、搜索、swatch、locale key、Host index 注入、少量代表主题的快照与视觉覆盖。
4. **完整目录：** 全部 47 套主题、搜索打磨、设计评审、升级指南。
5. **延后的外观工作：** 全局缩放、显式减弱动态效果开关、独立外观设置分区、自定义主题导入。
