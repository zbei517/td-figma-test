# TDesign 设计稿规范化整理指南（Figma 专用）

>  ****目标：**** 在 Figma 中对现有设计稿进行规范化整理，使其符合 TDesign 设计体系标准，同时 100% 保持原始视觉效果不变。

>  ****适用范围：**** 本指南****专注于 Figma 设计稿****的图层命名、结构组织、组件提取，****不涉及任何代码实现****。

---

## ✅ 核心原则（必须严格遵守）

### 1. 视觉完全一致性 🔒

#### ✅ 必须保持的内容

- 所有 UI 元素的视觉外观 100% 不变
- 位置、尺寸、颜色、字体、间距完全一致
- 所有图标、图片、装饰元素必须保留
- 边框、阴影、圆角、透明度等效果必须保持原样
- ****所有交互状态（hover、active、selected、disabled、focus）的设计稿必须完整保留****
- 所有图层特效（描边、内阴影、外阴影、模糊等）必须保持不变

#### ❌ 不允许的操作

- ❌ 删除、合并或简化任何图层
- ❌ 修改任何元素的样式属性（颜色、字体、尺寸、圆角、阴影等）
- ❌ 调整布局或间距（绝对定位、Auto Layout 参数等）
- ❌ 替换图标或图片资源
- ❌ 改变图层的堆叠顺序（Z-index/图层顺序）
- ❌ 省略任何视觉状态的画板
- ❌ 修改 Auto Layout、约束（Constraints）等布局属性

---

### 2. 结构规范化 📦

****仅对以下内容进行整理（不改变视觉效果）：****

#### A. Figma 图层命名规范

将 Figma 自动生成的命名（如 `Frame 123`、`Group 456`、`Rectangle 789`）改为符合 TDesign 语义化命名。

##### ✅ 推荐命名示例

****容器类（Frame/Group）：****

- `Container`, `Wrapper`, `Layout`, `ContentArea`, `Section`

****导航类：****

- `Header`, `Navigation`, `Sidebar`, `Breadcrumb`, `Menu`, `MenuItem`, `Footer`

****内容区：****

- `MainContent`, `ContentSection`, `Panel`, `Card`

****卡片类：****

- `Card`, `CardHeader`, `CardBody`, `CardFooter`, `CardTitle`

****表格类：****

- `Table`, `TableHeader`, `TableRow`, `TableCell`, `DataTable`, `TableFooter`

****按钮类：****

- `Button`, `ButtonPrimary`, `ButtonSecondary`, `ButtonText`, `ButtonLink`, `IconButton`

****输入类：****

- `Input`, `InputText`, `Select`, `Dropdown`, `Checkbox`, `Radio`, `DatePicker`, `SearchBox`

****列表类：****

- `List`, `ListItem`, `MenuList`, `DropdownList`

****分页类：****

- `Pagination`, `PageJumper`, `PageSizeSelector`, `PageInfo`

****图标类（Vector/Shape）：****

- `Icon-[功能名]`，如 `IconSearch`, `IconClose`, `IconArrowDown`, `IconUser`

****文本类（Text）：****

- `Title`, `Subtitle`, `Label`, `Description`, `Placeholder`, `ErrorMessage`

****背景/装饰类（Rectangle/Ellipse）：****

- `Background`, `Divider`, `Separator`, `Border`, `Shadow`

****状态变体：****

- `[组件名]-Default`, `[组件名]-Active`, `[组件名]-Hover`, `[组件名]-Disabled`, `[组件名]-Focus`
- 示例：`Button-Default`, `Button-Hover`, `MenuItem-Active`

##### 🏷️ Figma 命名规则

- ****使用英文****，采用 ****PascalCase（大驼峰）**** 命名
- ****避免数字编号****（如 `Button1`, `Button2`），除非确实需要序号
- ****体现图层的功能或用途****，而非视觉特征
- ✅ 推荐：`NavigationBar`, `SearchInput`, `UserAvatar`
- ❌ 避免：`BlueBar`, `BigBox`, `Circle1`
- ****保持命名简洁清晰****，一般不超过 3 个单词
- ****状态组件需标注状态****，使用 `-` 连接符或 `/` 分隔符
- 方式1：`MenuItem-Active`, `Button-Hover`
- 方式2：`MenuItem/Active`, `Button/Hover`
- ****重复元素使用一致的命名模式****
- 示例：`TableRow-1`, `TableRow-2`（必要时可用序号）

---

#### B. Figma 图层分组结构

在 Figma 中按照功能模块合理组织图层层级（使用 ****Frame**** 进行分组）：

##### 📐 推荐的 Figma 图层结构

```
📄 Page: 外部舆情系统  
|  
└─ 🖼️ Frame: 案例库页面 (1440×900)  
|  
├─ 📁 Frame: Header（顶部导航区）  
│ ├─ 🎨 Logo（图片/SVG）  
│ ├─ 📁 Frame: Navigation  
│ │ ├─ Text: 菜单项1  
│ │ └─ Text: 菜单项2  
│ └─ 📁 Frame: UserInfo  
│ ├─ Avatar（图片/组件）  
│ └─ Text: 用户名  
|  
├─ 📁 Frame: Sidebar（侧边栏）  
│ ├─ 📁 Frame: MenuGroup-Level1  
│ │ ├─ MenuItem-1  
│ │ └─ MenuItem-2  
│ └─ 📁 Frame: MenuGroup-Level2  
│ ├─ MenuItem-3  
│ └─ MenuItem-4  
|  
├─ 📁 Frame: ContentArea（主内容区）  
│ |  
│ ├─ 📁 Frame: FilterBar（筛选栏）  
│ │ ├─ SearchInput  
│ │ ├─ DatePicker  
│ │ └─ Button-Search  
│ |  
│ ├─ 📁 Frame: Statistics（数据统计卡片）  
│ │ ├─ StatCard-1  
│ │ └─ StatCard-2  
│ |  
│ ├─ 📁 Frame: DataTable（数据表格）  
│ │ ├─ 📁 Frame: TableHeader  
│ │ │ ├─ TableCell-Header-1  
│ │ │ └─ TableCell-Header-2  
│ │ ├─ 📁 Frame: TableBody  
│ │ │ ├─ TableRow-1  
│ │ │ └─ TableRow-2  
│ │ └─ 📁 Frame: TableFooter（如有）  
│ |  
│ └─ 📁 Frame: Pagination（分页器）  
│ ├─ Button-Previous  
│ ├─ PageNumbers  
│ └─ Button-Next  
|  
└─ 📁 Frame: Footer（页脚，可选）  
├─ Text: 版权信息  
└─ Links  
```

##### 📐 Figma 分组原则

1. ****使用 Frame 进行逻辑分组****

- 顶层画板必须是 Frame（不是 Group）
- 功能模块使用 Frame 包裹（支持 Auto Layout）
- 仅当需要快速组合元素时使用 Group

2. ****按功能模块分组****

- 将相关的 UI 元素放在同一个 Frame 中
- 例如：所有导航相关的元素放在 `Navigation` Frame
- 表格的表头、表体、表尾分别分组

3. ****避免过深嵌套****

- 建议图层嵌套****不超过 4-5 层****
- 过深嵌套会导致 Figma 文件难以维护

4. ****同类元素归为一组****

- 所有菜单项归入 `MenuGroup`
- 所有筛选器归入 `FilterBar`
- 所有表格行归入 `TableBody`

5. ****分组命名清晰体现功能****

- ✅ 推荐：`FilterBar`, `DataTable`, `Sidebar`
- ❌ 避免：`Group 1`, `Frame 123`, `Container`

6. ****保持图层顺序与视觉层级一致****

- 顶部的元素（如 Header）在图层面板中也应位于顶部
- Z-index 高的元素在图层列表中位于下方（Figma 特性）

---

#### C. Figma 组件化规范

识别可复用的设计元素，在 Figma 中创建 ****Components**** 和 ****Variants****。

##### ✅ 应该创建 Figma Component 的元素

****重复出现的 UI 元素：****

- 按钮（多种样式、状态）→ `Button` 组件
- 表格行 → `TableRow` 组件
- 菜单项 → `MenuItem` 组件
- 输入框 → `Input` 组件
- 卡片 → `Card` 组件
- 标签、徽章 → `Badge`, `Tag` 组件
- 图标（如果是自定义的）→ `Icon` 组件

****交互状态（必须作为 Variants）：****

- ⚠️ ****每个组件必须包含所有视觉状态****
- `Default` - 默认态
- `Hover` - 悬停态
- `Active` / `Selected` - 选中态
- `Disabled` - 禁用态
- `Focus` - 聚焦态（如适用）
- `Error` - 错误态（如适用）

##### 📌 Figma 组件命名规范

****方式1：使用 Figma 组件变体（Component Variants）【推荐】****

在 Figma 中创建一个主组件，然后添加变体属性：

```
📦 Component: Button  
├─ 🔘 Variant: Type=Primary, State=Default  
├─ 🔘 Variant: Type=Primary, State=Hover  
├─ 🔘 Variant: Type=Primary, State=Disabled  
├─ 🔘 Variant: Type=Secondary, State=Default  
├─ 🔘 Variant: Type=Secondary, State=Hover  
└─ 🔘 Variant: Type=Secondary, State=Disabled



📦 Component: MenuItem  
├─ 🔘 Variant: Level=1, State=Default  
├─ 🔘 Variant: Level=1, State=Active  
├─ 🔘 Variant: Level=1, State=Hover  
├─ 🔘 Variant: Level=2, State=Default  
├─ 🔘 Variant: Level=2, State=Active  
└─ 🔘 Variant: Level=2, State=Hover



📦 Component: Input  
├─ 🔘 Variant: State=Default  
├─ 🔘 Variant: State=Focus  
├─ 🔘 Variant: State=Disabled  
└─ 🔘 Variant: State=Error  
```

****方式2：使用斜杠命名（传统方式）****

如果不使用变体功能，可以用斜杠分隔组件名：

```
Components/  
├─ Button/Primary  
├─ Button/Secondary  
├─ Button/Text  
├─ Button/Primary-Hover  
├─ Button/Primary-Disabled  
|  
├─ Input/Default  
├─ Input/Focus  
├─ Input/Disabled  
├─ Input/Error  
|  
└─ MenuItem/Level1-Default  
└─ MenuItem/Level1-Active （⚠️ 选中态必须定义）  
└─ MenuItem/Level2-Default  
└─ MenuItem/Level2-Active  
```

##### 🎯 Figma 组件提取步骤

1. ****识别重复元素****

- 在设计稿中找到至少出现 2 次的相同 UI 元素
- 检查它们的样式是否完全一致

2. ****创建主组件（Main Component）****

- 选中一个元素 → 右键 → "Create Component" (Ctrl/Cmd + Alt + K)
- 或使用顶部菜单：Create Component

3. ****命名组件****

- 使用语义化命名，如 `Button`, `MenuItem`, `Card`
- 如果有多个变体，使用斜杠分隔，如 `Button/Primary`

4. ****创建变体（Variants）****

- 选中多个相似组件 → 右键 → "Combine as Variants"
- 设置变体属性（Property），如 `Type`, `State`, `Size`

5. ****替换实例（Instances）****

- 将设计稿中的重复元素替换为组件实例
- 保持位置、尺寸不变

6. ****组织到组件页面****

- 在 Figma 文件中创建专门的 `Components` 页面
- 将所有主组件整理到该页面

##### ⚠️ 组件化注意事项

- ****不要丢失任何状态****：每个组件的所有视觉状态都必须创建对应的变体
- ****保持视觉一致性****：组件实例的样式必须与主组件完全一致
- ****使用 Auto Layout****：为组件添加 Auto Layout，便于后续调整
- ****设置约束（Constraints）****：确保组件在不同尺寸下正确显示

---

#### D. Figma 画板（Frame）整理

在 Figma 中，画板（Frame）是页面的最外层容器。

##### 📐 画板规范

- ****画板尺寸****

- 保持原始设计尺寸（如 1440×900px、375×812px）

- 不要随意改变宽高比

- 响应式设计应创建多个不同尺寸的画板（Desktop、Tablet、Mobile）

- ****画板命名****

- 使用清晰的页面功能描述

- ✅ 推荐：`外部舆情-案例库`, `用户管理-列表页`, `登录页`

- ❌ 避免：`Frame 1`, `设计稿`, `最终版`

- ****画板背景****

- 保留原始背景色

- 如果有背景图片或渐变，必须保持不变

- ****画板位置与排列****

- 在 Figma 画布上整齐排列画板

- 相关页面放在一起（如：列表页、详情页、编辑页）

- 建议水平排列，间距 100-200px

- ****响应式设计的画板组织****  

  ```
  📄 Page: 案例库  
  ├─ 🖼️ Desktop (1440×900)  
  ├─ 🖼️ Tablet (768×1024)  
  └─ 🖼️ Mobile (375×812)  
  ```

##### 📄 Figma 页面（Page）组织

在 Figma 文件中，使用页面（Page）来组织不同的内容：

```
📁 Figma 文件: 外部舆情系统  
|  
├─ 📄 Page: 1. 封面与说明  
│ └─ 项目信息、设计规范说明  
|  
├─ 📄 Page: 2. 设计规范（Design Tokens）  
│ ├─ 颜色色板（Color Palette）  
│ ├─ 字体规范（Typography）  
│ ├─ 间距规范（Spacing）  
│ └─ 圆角、阴影规范  
|  
├─ 📄 Page: 3. 组件库（Components）  
│ ├─ Button 组件及变体  
│ ├─ Input 组件及变体  
│ ├─ Table 组件及变体  
│ └─ 其他可复用组件  
|  
├─ 📄 Page: 4. 案例库页面  
│ ├─ Desktop 视图  
│ ├─ Tablet 视图（可选）  
│ └─ Mobile 视图（可选）  
|  
└─ 📄 Page: 5. 其他页面  
├─ 用户管理页面  
└─ 数据分析页面  
```

##### ⚠️ 画板整理注意事项

- 不要删除任何原始画板
- 不要修改画板的布局模式（Frame/Auto Layout）
- 保持画板的约束（Constraints）设置

---

## 📋 Figma 整理步骤

### Step 1: 备份原始设计稿 💾

****操作：****

- 在 Figma 中复制整个页面（Duplicate Page）
- 命名为 `[原始] 案例库页面 - Backup`
- 或导出 `.fig` 文件到本地作为备份

****目的：**** 确保在整理过程中出现问题时，可以随时恢复到原始状态。

---

### Step 2: 分析所有视觉状态 🔍

****操作：****

- ****仔细检查设计稿中的所有状态画板****
- 查找是否有 `Default`, `Hover`, `Active`, `Disabled` 等状态的设计
- 检查不同状态下的颜色、阴影、边框变化
- ****记录关键设计参数****
- 使用 Figma 的 Inspect 功能，记录精确的颜色值、尺寸、间距
- 例如：选中态背景色 `#005ed9`，默认态 `#232a35`
- ****截图保存****
- 对每个状态截图，便于后续对比验证
- ****创建设计规范文档****
- 在 Figma 的专门页面（如 `Design Tokens`）记录颜色、字体、间距规范

****目的：**** 确保在整理过程中不会遗漏任何视觉状态，所有参数有据可查。

---

### Step 3: 图层命名重构 🏷️

****操作：****

- ****自上而下重命名所有图层****
- 从最外层的 Frame 开始，逐层命名
- 将 `Frame 123` 改为 `Header`
- 将 `Rectangle 456` 改为 `Background`
- 将 `Text 789` 改为 `Title`
- ****使用语义化命名****
- 体现元素的功能，而非视觉特征
- ✅ 推荐：`NavigationBar`, `SearchInput`, `UserAvatar`
- ❌ 避免：`BlueBox`, `BigText`, `Circle1`
- ****保持命名一致性****
- 相同类型的元素使用相同的命名模式
- 例如：所有按钮都叫 `Button-[类型]`

****Figma 快捷键：****

- 选中图层后按 `Cmd/Ctrl + R` 快速重命名

****目的：**** 让图层结构清晰易懂，便于团队协作和后续维护。

---

### Step 4: 图层分组整理 📦

****操作：****

- ****创建功能模块 Frame****
- 选中相关元素 → 右键 → "Frame Selection" (Ctrl/Cmd + Alt + G)
- 或使用快捷键 `Ctrl/Cmd + Alt + G`
- ****按功能模块分组****
- 将顶部导航相关元素归入 `Header` Frame
- 将侧边栏相关元素归入 `Sidebar` Frame
- 将表格相关元素归入 `DataTable` Frame
- ****建立清晰的层级结构****
- 参考本指南 [B. Figma 图层分组结构] 部分
- 避免过深嵌套（不超过 4-5 层）
- ****使用 Auto Layout（推荐）****
- 对于需要响应式调整的 Frame，添加 Auto Layout
- 快捷键：`Shift + A`

****目的：**** 建立清晰的图层层级，便于后续修改和团队协作。

---

### Step 5: 提取可复用组件 🔧

****操作：****

****5.1 识别重复元素****

- 在设计稿中找到重复出现的 UI 元素
- 例如：多个相同样式的按钮、表格行、菜单项

****5.2 创建主组件（Main Component）****

- 选中一个元素 → 右键 → "Create Component" (Ctrl/Cmd + Alt + K)
- 命名组件，如 `Button/Primary`, `MenuItem/Level1`

****5.3 创建状态变体（Variants）****

- 为每个状态创建独立的组件
- `Button/Primary-Default`
- `Button/Primary-Hover`
- `Button/Primary-Disabled`
- 选中多个相似组件 → 右键 → "Combine as Variants"
- 设置变体属性（Property）：
- 例如：`State` 属性，值为 `Default`, `Hover`, `Disabled`

****5.4 替换为组件实例****

- 将设计稿中的重复元素删除
- 从组件面板（Assets）拖入组件实例
- 调整实例的位置、尺寸，确保与原始设计一致

****5.5 组织组件到专门页面****

- 创建一个新页面：`Components`
- 将所有主组件移动到该页面
- 按类别整理（Button、Input、Table 等）

****⚠️ 重要提醒：****

- 确保每个组件包含****所有视觉状态****（Default、Hover、Active、Disabled）
- 不要遗漏选中态（Active/Selected）

****目的：**** 提高设计稿的可维护性，确保设计一致性。

---

### Step 6: 视觉校验 👁️

****操作：****

- ****像素级对比****
- 将整理后的画板导出为 PNG
- 将原始设计稿导出为 PNG
- 使用 Figma 的对比功能或外部工具（如 Photoshop）进行像素级对比
- ****检查所有交互状态****
- 逐个检查每个组件的所有状态（Default、Hover、Active、Disabled）
- 确认颜色、阴影、边框等效果完全一致
- ****使用 Figma Inspect****
- 选中元素，查看右侧 Inspect 面板
- 对比整理前后的颜色值、尺寸、间距是否一致
- ****团队 Review****
- 邀请设计团队成员 Review 整理后的设计稿
- 确认视觉效果无误

****目的：**** 确保整理后的设计稿与原始设计 100% 一致。

---

### Step 7: 规范性检查 ✅

****操作：****

- ****检查图层命名****
- 所有图层都使用语义化命名
- 无 `Frame 123`, `Rectangle 456` 等自动生成的名称
- ****检查图层结构****
- 图层按功能模块清晰分组
- 嵌套深度合理（≤4-5 层）
- ****检查组件完整性****
- 所有重复元素都已提取为组件
- 每个组件都包含所有状态变体
- ****检查画板组织****
- 画板命名清晰
- 画板位置整齐排列
- ****检查页面结构****
- 不同内容分别组织到不同页面（Components、Pages 等）

****参考检查清单：**** 见本指南 [✨ 验收标准] 部分

****目的：**** 确保整理后的设计稿符合 TDesign 规范。

---

### Step 8: 文档输出（可选）📄

****操作：****

- ****创建设计规范页面****
- 在 Figma 中创建 `Design Tokens` 页面
- 记录颜色、字体、间距、圆角、阴影等规范
- ****导出组件库****
- 如果项目需要，可以将组件发布为 Figma Library
- Team Library → Publish
- ****生成交付文档****
- 使用 Figma 的 Dev Mode 查看代码参数
- 或使用插件（如 Figma to Code）导出开发文档

****目的：**** 便于开发团队理解设计规范，提高设计到开发的交付效率。

---

## 🚫 Figma 整理中的禁止操作

### 1. ❌ 不要删除任何图层或元素

- 即使某个图层看起来是空的或多余的，也可能影响视觉效果
- 某些图层可能是用于占位、间距控制或遮罩效果
- ****如果确实需要简化，必须先与原设计师确认****

### 2. ❌ 不要修改任何样式属性

****禁止修改的属性包括：****

- 颜色（Fill、Stroke）
- 字体、字号、字重、行高、字间距
- 尺寸（Width、Height）
- 位置（X、Y 坐标）
- 间距（Padding、Gap）
- 圆角（Corner Radius）
- 阴影（Drop Shadow、Inner Shadow）
- 模糊（Blur）
- 透明度（Opacity）
- 混合模式（Blend Mode）

****除非：**** 整理过程中需要修改以适配新的组件结构，但必须确保****最终视觉效果 100% 一致****。

### 3. ❌ 不要简化或合并图层

- 不要将多个图层合并为一个
- 不要删除"看起来多余"的 Frame 或 Group
- 保持原有的图层结构和数量

****原因：**** Figma 的图层结构可能隐藏了设计师的意图（如响应式布局、组件嵌套等）

### 4. ❌ 不要调整布局和位置

- 元素的绝对位置（X、Y）必须保持不变
- 元素的对齐方式（Align、Distribute）必须保持不变
- Auto Layout 的参数（Direction、Padding、Gap、Alignment）必须保持不变
- Constraints 约束必须保持不变

****例外：**** 在创建组件时，可以适当调整内部布局，但必须确保最终视觉效果一致。

### 5. ❌ 不要替换图标、图片、SVG 资源

- 所有图标必须使用原始资源
- 所有图片必须使用原始图片
- 所有 SVG 矢量图形必须保持不变

****原因：**** 替换资源可能导致视觉细节差异，如图标粗细、风格不一致。

### 6. ❌ 不要修改画板尺寸

- 画板的宽度、高度必须保持原始尺寸
- 不要改变宽高比
- 不要随意裁剪画板内容

****例外：**** 如果原始设计尺寸不规范（如 1439×899），可以调整为标准尺寸（1440×900），但必须确认内容不受影响。

### 7. ❌ 不要省略任何视觉状态

- 如果原始设计稿包含多个状态（Default、Hover、Active、Disabled），必须全部保留
- 在创建组件时，必须为每个状态创建对应的变体
- ****选中态（Active/Selected）是最容易遗漏的状态****，必须特别注意

### 8. ❌ 不要破坏原有的组件关联

- 如果原始设计稿已经使用了组件（Component Instance），不要断开组件关联
- 如果需要修改组件，应该修改主组件（Main Component），而不是单独修改实例

### 9. ❌ 不要修改图层的堆叠顺序（Z-index）

- 保持图层在列表中的顺序
- 不要随意调整元素的前后关系

****例外：**** 在分组整理时，可以调整 Frame 的顺序，但内部元素的堆叠顺序必须保持不变。

### 10. ❌ 不要修改文本内容

- 保持原始的文本内容（除非是占位文本需要统一）
- 不要修改文本的换行、对齐方式

****例外：**** 如果文本内容是测试数据（如"测试测试测试"），可以替换为更符合实际场景的内容，但必须保持文本长度和格式一致。

---

## ✨ 验收标准

### 视觉一致性检查 ✓

- [ ] 导出原始设计稿和整理后设计稿的PNG，像素级对比无差异
- [ ] 所有UI元素位置精确匹配
- [ ] 颜色值完全一致（使用 Figma Inspect 验证）
- [ ] 字体、字号、行高、字重完全一致
- [ ] 阴影、圆角、边框、透明度等效果完全一致
- [ ] 图标、图片等资源完全一致
- [ ] ****所有交互状态（Default/Hover/Active/Disabled）视觉效果正确****

### 规范性检查 ✓

- [ ] 所有图层都有语义化命名（无 `Frame 123`、`Rectangle 456` 等）
- [ ] 图层按功能模块合理分组
- [ ] 图层层级清晰，嵌套深度适中（≤4-5层）
- [ ] 重复元素已提取为 Figma Component
- [ ] 组件命名符合 TDesign 规范
- [ ] 组件包含所有状态变体（Default、Hover、Active、Disabled 等）
- [ ] 画板命名清晰，尺寸正确
- [ ] 页面结构合理（Components、Pages 分开）

### 完整性检查 ✓

- [ ] 没有丢失任何UI元素
- [ ] 没有删除任何图层
- [ ] 所有交互状态（Hover、Active、Disabled）的设计稿都保留
- [ ] 所有变体和样式都保留
- [ ] ****特别检查：选中态（Active/Selected）画板是否存在****
- [ ] 所有图标、图片资源都保留

### 可维护性检查 ✓

- [ ] 组件已发布到 Team Library（如适用）
- [ ] 设计规范已记录到 Design Tokens 页面
- [ ] 图层结构清晰，易于团队协作
- [ ] 命名规范统一，便于后续维护

---

## 📊 整理前后对比

| 项目             | 整理前                   | 整理后                                            |
| ---------------- | ------------------------ | ------------------------------------------------- |
| ****图层命名**** | `Frame 123`, `Group 456` | `Navigation`, `Sidebar`, `ContentArea`            |
| ****图层结构**** | 扁平化，无分组           | 按功能模块清晰分组                                |
| ****组件化****   | 无组件，重复绘制         | 提取为可复用组件（含所有状态）                    |
| ****状态管理**** | 状态可能遗漏             | 所有状态完整保留（Default/Hover/Active/Disabled） |
| ****页面组织**** | 所有内容在一个页面       | Components、Pages 分开管理                        |
| ****视觉效果**** | ✅ 原始设计               | ✅ ****100% 一致****                               |

---

## 💡 TDesign 设计规范参考

- ****设计语言：**** 遵循 TDesign 设计价值观（包容、多元、进化、连接）
- ****组件命名：**** 使用 TDesign 官方组件库的命名体系
- ****间距规范：**** 遵循 8px 栅格系统（如适用）
- ****颜色体系：**** Brand、Error、Warning、Success 等语义化颜色
- ****字体规范：**** PingFang SC（中文）、英文字体规范
- ****组件库：**** 参考 TDesign Figma 官方组件库

---

## 🎯 最终目标

> 一个命名规范、结构清晰、组件完整、符合 TDesign 标准，且与原始设计视觉效果 ****100% 一致****（包括所有交互状态）的 Figma 设计稿。

---

## 📚 相关资源

- [TDesign 官方文档](https://tdesign.tencent.com/)
- [TDesign Figma 组件库](https://www.figma.com/@tdesign)
- [TDesign 设计价值观](https://tdesign.tencent.com/about/values)
- [Figma 官方文档](https://help.figma.com/)
- [Figma 组件变体指南](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants)

---

****📝 版本：**** v3.0 - Figma 专用版  
****🗓️ 更新日期：**** 2025-11-05  
****✏️ 更新内容：**** 完全去除代码相关内容，专注于 Figma 设计稿整理规范  