# 🗂 旧版本更新记录归档

本页面汇总了 FlexFox 较早版本的更新记录。  
关于最新版本的更新内容，请参见主仓库的 README。

<a id="updates-top-6.5"></a>
<details>
<summary>📦 <b>v6.5.x 更新记录</b></summary>

**v6.5.7**

* 新增对 Sidebery 导航栏垂直布局的支持。
  * FlexFox 现在会为垂直布局应用专用样式，修复图标未对齐、固定标签页被裁切等问题。
  * 可前往 **Sidebery 设置**（齿轮图标）> **导航栏** > **布局** > **垂直排列** 启用。
  * 根据实际布局，可能还需要启用 `uc.flex.increase-sidebery-expanded-width`。垂直导航栏会占用 44px 的侧边栏展开宽度，使标签页区域变窄，标签页标题可显示的文字减少，固定标签页的列数也可能下降。例如，原本设置为 5 列时可能只能显示 4 列。启用此选项后会增加侧边栏的展开宽度，使标签页区域大致维持原有的可用宽度。  
  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/FlexFox/assets/sidebery-navbar-dark.webp" width="31%">&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/yuuqilin/media-assets/FlexFox/assets/sidebery-navbar-light.webp" width="31%">  
* 修复使用 `uc.flex.style-urlbar = 4` 时，地址栏中的书签星形图标消失的问题。
* 修复启用 `browser.nova.enabled` 时，书签工具栏和 Sidebery 无法展开的问题。
  * Nova UI 仍在开发中，设计和结构可能随时发生变化。FlexFox 目前暂不支持 Nova UI，此项修复仅用于维持基本功能正常运行。
* 修复 Firefox Beta v153 的变更导致 `window.svg` 图标变形的问题。 [Bug 2032240](https://bugzilla.mozilla.org/show_bug.cgi?id=2032240)
* 修复 Firefox Nightly v154 的变更导致多处布局异常的问题。 [Bug 2046942](https://bugzilla.mozilla.org/show_bug.cgi?id=2046942)

## **v6.5.6**

### 更新

* 优化 Sidebery 的交互表现与视觉一致性。

  * 提升 Sidebery 展开、折叠动画的流畅度，并减少布局计算带来的性能消耗。
  * 修复搜索框展开、折叠时的反弹现象，并将其宽度与下方标签页列表对齐。
  * 改进分屏视图下的圆角处理。现在只有与 Sidebery 相邻的网页区域会在相邻一侧使用直角，另一侧分屏网页会保留四个圆角。
  * 调整启用 `uc.flex.sidebery-allow-resizable-width` 后，折叠状态下关闭按钮和树状分支展开按钮的位置，减少在点击标签页图标时误触的可能。
  * 修复启用 `uc.flex.sidebery-allow-resizable-width` 后，折叠状态下无法展开导航栏标签页面板的问题。
  * 修复启用网页区域圆角边距后，Sidebery 的面板设置窗口顶部和侧边边距消失的问题。

* 优化 `uc.flex.enable-rounded-web-content` 的效果，同步调整侧边栏面板的下边距，使其与网页内容区域的高度保持对齐。

### 变更

* 原生垂直标签页在折叠状态下不再显示调整分隔线。现在分隔线只会在侧边栏展开时显示，让折叠状态下的界面更加干净。

### 修复

* 修复 v6.5.0 引入的回退问题：同时启用 `uc.flex.sidebery-allow-resizable-width` 与 `Lock Sidebery` 时，固定标签页无法自动换行。

* 修复 v6.5.3 引入的回退问题：Sidebery 的新建标签页按钮左右两侧会出现阴影溢出。

* 修复 Firefox Beta v153 的变更导致 PDF 工具栏无法自动隐藏的问题。 [Bug 2045670](https://bugzilla.mozilla.org/show_bug.cgi?id=2045670)

* 修复 Firefox Beta v153 的变更导致 `view-opentabs.svg` 图标变形的问题。 [Bug 2032258](https://bugzilla.mozilla.org/show_bug.cgi?id=2032258)

* 修复 Firefox Nightly v154 的变更导致 Sidebery 展开时标签页上下抖动的问题。 [Bug 2048146](https://bugzilla.mozilla.org/show_bug.cgi?id=2048146)

* 为 Firefox Nightly v154 新增的 App 菜单“编辑 PDF...”选项添加图标。 [Bug 2047915](https://bugzilla.mozilla.org/show_bug.cgi?id=2047915)

## **v6.5.5**

![预览：about:config 选项说明](https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/about-config-preference-descriptions.webp)

### 新增

- 改进 `about:config` 页面的使用体验。
  - 将 FlexFox 版本信息居中显示，让版本号更容易识别。
  - 在 FlexFox 选项列表右侧显示对应的简短说明。
  - 选项说明会按照完整的 `uc.flex` 列表对齐显示。若要保持对应关系，请导入 `user.js`，或手动补齐所有 FlexFox 选项。

- 重写 PowerShell 安装脚本。
  - 安装脚本改为 `scripts/install-flexfox.ps1`。
  - 可检测当前已安装的 FlexFox 版本，并仅在需要时下载最新发布版本。
  - 新增下载包 SHA-256 校验。
  - 新增交互式菜单，可从 Firefox 用户配置文件列表中选择，或手动输入指定路径。
  - 新增用于无人值守安装的命令行选项：使用 `-ProfilePath 'path'` 指定配置文件路径，使用 `-Silent` 跳过交互式提示。
  - 详细说明请参阅 [PowerShell Script](https://github.com/yuuqilin/FlexFox#-powershell-script)。

- 更新 Git Pull 自动化脚本。
  - 新增交互式菜单，可从 Firefox 用户配置文件列表中选择，或手动输入指定工作目录。
  - 新增用于无人值守更新的命令行选项：使用 `-ProfilePath 'path'` 指定工作目录，使用 `-Silent` 跳过交互式提示。
  - 改进对用户自定义文件和 Git 冲突的处理。
  - 详细说明请参阅 [Git Pull](https://github.com/yuuqilin/FlexFox#-git-pull)。

### 不兼容变更

- 将 `uc.flex.show-flexfox-version-info-in-about-config` 的选项类型由布尔改为数值。
  - `0`：不显示 FlexFox 版本信息。
  - `1`：仅显示版本信息。
  - `2`：显示版本信息和选项说明。这是默认值。
  - 请先删除旧选项，再使用相同名称重新创建，并将类型设置为“数值”。

### 更新

- 将 `user.js` 从 `scripts` 文件夹移至根目录，以简化安装步骤。

### 移除

- 移除根目录中的 `deploy-userchrome.ps1`。

**v6.5.4**

* 修复启用地址栏文字居中时，地址栏缩放比例按钮周围间距过窄的问题。
* 移除项目中遗留的旧版 Sidebery 样式文件，避免与当前安装和设置流程混淆。
* 重新整理说明文档，使 README 更聚焦，选项说明更容易查找，并补充更实用的使用指南。

**v6.5.3**

* 优化地址栏按钮的尺寸和间距，使整体布局更加整齐美观。
* 修复因 Nightly v153 变更导致地址栏按钮位置偏移的问题。([Bug 2039721](https://bugzilla.mozilla.org/show_bug.cgi?id=2039721))
* 修复因 Nightly v153 变更导致 FlexFox 在原生垂直标签页模式下样式完全失效的问题。([Bug 1904860](https://bugzilla.mozilla.org/show_bug.cgi?id=1904860))
* 修复 v6.0.7 引入的回退：在水平标签页模式下展开 Sidebar Stripe 后，背景消失并变为透明。
* 修复 v6.5.0 引入的回退：在水平标签页模式下使用 `uc.flex.style-sidebar-button = 3` 时，图标会变为灰色。
* 修复 Sidebery 中树状分支线重复显示以及分支线断裂的问题。
* 修复当 Sidebery 样式编辑器中残留旧样式时，导致 `uc.flex.sidebery-disable-icon-scaling` 选项失效的问题。
虽然 FlexFox v6 目前仍兼容旧版本注入到 Sidebery 样式编辑器中的样式，但为了避免未来发生冲突、减少重复样式处理并提升运行性能，建议在升级到 v6 后务必清除这些遗留的旧样式。
打开 Sidebery 导航栏 → 设置（齿轮图标）→ 样式编辑器，然后删除"侧边栏"和"分组页面"两个页面中的所有旧样式。
关于 v6 的不兼容性变更详情，请参阅 v6.0.0 发布日志：
[https://github.com/yuuqilin/FlexFox/releases/tag/v6.0.0](https://github.com/yuuqilin/FlexFox/releases/tag/v6.0.0)

**v6.5.2**

* 添加原生垂直标签页在折叠模式下的布局支持。点击侧栏按钮可切换折叠模式（图标会变为灰阶显示，侧栏保持折叠状态）。
* 新增选项 `uc.flex.sidebery-disable-icon-scaling`。设为 `true` 可禁用 Sidebery 固定标签页和标签面板的图标放大效果。
* 移除 Sidebery 顶层标签页展开时的额外缩进。 (#35)
* 修复 Sidebery 顶层标签页显示双重树状引导线的问题。 (#35)
* 修复 macOS 上 Sidebar Button 图标对齐和间距异常的问题。 (#35)

**v6.5.1**

* 修复了 Beta v152 中引入的问题：书签菜单的背景模糊效果消失，以及面板边框颜色外溢。([Bug 2017979](https://bugzilla.mozilla.org/show_bug.cgi?id=2017979))
* 调整 macOS 下 Sidebar Button 的位置。(#35)

**Credits**

以下资源曾用于 v6.5 更新日志中的 **🎬 Feature Showcase Video**。

由于原更新日志遗漏了相关署名信息，因此在此补充列出，方便有需要的用户查找视频中使用的主题、壁纸、软件和音乐来源。

**Firefox 主题**

* Animated│Geometric Hexagon

  * https://addons.mozilla.org/firefox/addon/animated-geometric-hexagon

* Black Rain (Animated) Night Edition

  * https://addons.mozilla.org/firefox/addon/blk-r-animated-night-edition

**动态壁纸软件**

* Lively Wallpaper

  * https://github.com/rocksdanister/lively

**静态壁纸**

* Opera GX

  * https://www.opera.com/gx

**动态壁纸**

* Summer Village Coastal Live Wallpaper

  * https://moewalls.com/lifestyle/summer-village-coastal-live-wallpaper

**背景音乐**

* Malmen, Joule - "Tomorrow Without You" (XM, 2009) [Oscilloscope Visualization]

  * https://www.youtube.com/watch?v=5kwlIAVPYmg

## 🦊 v6.5.0 系列 – 重大功能更新

### 🎬 功能演示视频

v6.5 新功能演示：

https://github.com/user-attachments/assets/64be5a0e-f97e-4257-aac8-63245791d07b

如需更好的画质，请在 YouTube 观看：

[YouTube Link](https://www.youtube.com/watch?v=lhf1mpXDIOM)

### 🧊 改进：Mica 背景支持所有主题

* 新增 `uc.flex.browser-mica-force-enabled-on-all-themes`：

  * Firefox 默认仅在主题设置为 `系统主题 — 自动` 时启用 Mica 背景。
  * 启用此选项后，Mica 可在所有主题下生效。
  * 可将 Mica 与 Windows 的亮色 / 暗色主题设置解耦，改为使用当前 Firefox 主题配色。
  * 需要同时启用 Firefox 原生选项 `widget.windows.mica`。

### 🖼️ 改进：支持动态壁纸

* 扩展 `uc.flex.browser-wallpaper-enabled`：

  * 壁纸现已支持多种图片格式，包括动态图片。
  * JPG / WebP / PNG / APNG / AVIF / GIF / Animated WebP：

    * 将文件重命名为 `main-image-*.jpg`，其中 `*` 对应索引编号 `1-9`。
    * 文件扩展名统一使用 `.jpg`。
    * 放置于 `../icons/wallpaper/` 目录。
  * SVG：

    * 将文件重命名为 `main-image-*.svg`。
    * 文件扩展名必须为 `.svg`。
    * 需要同时启用 `uc.flex.browser-wallpaper-svg-enabled`。
  * 动态壁纸素材可从 [Motion Backgrounds](https://motionbgs.com/) 下载。
  * 可使用 [FFmpeg](https://ffmpeg.org/) 或 [ScreenToGif](https://github.com/NickeManarin/ScreenToGif/) 将 MP4 转换为动态 WebP 图片。
  * 壁纸默认启用 Acrylic 模糊效果，以模拟 Mica 的视觉效果。
  * 如需显示清晰的壁纸，请启用 `uc.flex.browser-wallpaper-acrylic-disabled`。

### 🖼️ 改进：支持使用当前主题背景作为壁纸

* 扩展 `uc.flex.browser-wallpaper-index`：

  * 数值范围由 `1-9` 扩展为 `0-9`。
  * 默认值改为 `0`。
  * 设置为 `0` 时，将使用当前 Firefox 主题背景图片作为整个浏览器的壁纸。
  * 设置为 `1-9` 时，可使用自定义壁纸搭配当前主题配色。

* 新增 `uc.flex.browser-wallpaper-align-horizontal`：

  * 设置壁纸适应浏览器窗口时的水平对齐方式。
  * 字符串值：

    * `'auto'` 或 `'0'` = 自动（默认）
    * `'left'` 或 `'1'` = 左对齐
    * `'center'` 或 `'2'` = 居中
    * `'right'` 或 `'3'` = 右对齐

### 👁️ 改进：轻量级透明网页修复功能

* 新增快捷键和工具栏按钮 `Solid Page`：

  * 侧边栏和网页内容区域显示 Mica 或壁纸时，需要启用 `browser.tabs.allow_transparent_browser`。
  * 启用后，部分网站会因为缺少实色背景而完全透明，导致内容难以阅读。
  * 这一副作用降低了 Mica 和壁纸功能在日常浏览中的实用性。
  * 使用 [UltimaDark](https://addons.mozilla.org/firefox/addon/ultimadark/) 或 [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) 可以解决这一问题。
  * 不过这些扩展可能会影响页面加载性能。
  * v6.5 新增轻量级修复功能 `Solid Page`。
  * 虽然无法保存网站级设置，但可快速切换实色背景。
  * 对性能没有任何影响。
  * 使用方法：安装 [UserChrome Toggle Extended](https://addons.mozilla.org/firefox/addon/userchrome-toggle-extended/)，并参考下方图片进行配置。
  * 请记得点击左上角的 `Apply changes` 使配置生效。
  * 默认快捷键为 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>6</kbd>，可在齿轮按钮菜单中的 **管理扩展快捷键** 里修改。

    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/userchrome-toggle-extended-solid-page.webp" alt="userchrome-toggle-extended-solid-page.webp" width="50%" />  

* 新增 `uc.flex.browser-solid-page-color-scheme`：

  * 设置 `Solid Page` 的颜色方案。
  * 数值：

    * `0` = 强制深色
    * `1` = 强制浅色（默认）
    * `2` = 跟随 Firefox 的“网站外观”设置

### 📄 改进：增加支持显示 Mica 和壁纸的页面

* 所有 Firefox 内置 `about:` 页面现已支持 Mica 和壁纸。
* 完整列表可通过 `about:about` 查看。
* 新增对 Sidebery Group Page（分组页面）的支持。

### 🛠️ 修复

* 修复 macOS 下红绿灯按钮消失的问题。 (#35)
* 修复 macOS 下侧边栏按钮样式失效的问题。
* 修复 macOS 下水平标签页无法展开的问题。
* 修复多种情况下工具栏和侧边栏展开背景变透明的问题。
* 修复书签工具栏显示模式不是 `始终显示` 时引发的多个布局问题。
* 修复使用水平标签页并启用新版侧边栏时的多个布局问题。
* 修复 v6.0.7 引入的回归问题，导致 Firefox ESR 140 地址栏按钮样式失效。
* 修复 Firefox Beta v152 变更导致的侧边栏按钮样式问题。[Bug 2028947](https://bugzilla.mozilla.org/show_bug.cgi?id=2028947)
* 修复 Firefox Nightly v153 变更导致的 `about:` 页面样式问题。[Bug 1987439](https://bugzilla.mozilla.org/show_bug.cgi?id=1987439)

### ⚡ 优化

* 重构了大量代码，降低复杂度并提高可维护性。
* 但没有明显的性能提升。

<a href="#updates-top-6.5">🔝 返回本段顶部</a>
</details>

<a id="updates-top-6.0"></a>
<details>
<summary>📦 <b>v6.0.x 更新记录</b></summary>

**v6.0.8**

- 修复了因 v150 的变更导致 Custom Wallpaper（自定义壁纸）功能失效的问题。[Bug 2005854](https://bugzilla.mozilla.org/show_bug.cgi?id=2005854)
- 修复了同时启用 `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar = 3` 和 `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs = 1` 时，书签工具栏背景图片错位的问题。
- 调整了新标签页和附加组件管理器的样式。
- 为一个右键菜单项添加了图标。

**v6.0.7**

- 修复了因 v149 的 bug 导致“防止标签页加载过程中出现白色背景闪烁”功能失效的问题。[Bug 2027798](https://bugzilla.mozilla.org/show_bug.cgi?id=2027798)
- 修复了因 v150 的变更导致水平标签页模式下，导航栏展开时丢失主题背景图片的问题。[Bug 1952602](https://bugzilla.mozilla.org/show_bug.cgi?id=1952602)
- 修复了因 v151 的变更导致 Search Mode Switcher 样式失效的问题。[Bug 1998985](https://bugzilla.mozilla.org/show_bug.cgi?id=1998985)
- 修复了因 v151 的变更导致 URL 栏样式失效的问题。[Bug 2008598](https://bugzilla.mozilla.org/show_bug.cgi?id=2008598)
- 修复了因 v151 的变更导致 `uc.flex.menu-item-spacing` 选项失效，以及面板样式失效的问题。[Bug 2019097](https://bugzilla.mozilla.org/show_bug.cgi?id=2019097)
- 修复了因 v152 的变更导致 Findbar 按钮悬停高亮消失的问题。[Bug 2017970](https://bugzilla.mozilla.org/show_bug.cgi?id=2017970)
- 修复了因 v152 的变更导致标签页悬停时的背景颜色过渡动画失效的问题。[Bug 2023619](https://bugzilla.mozilla.org/show_bug.cgi?id=2023619)
- 修复了因 Nightly v152 的变更导致工具栏背景颜色消失，以及主题背景图片错位的问题。[Bug 2034495](https://bugzilla.mozilla.org/show_bug.cgi?id=2034495)
- 修复了水平标签页模式下，书签工具栏展开时底部边框（outline）错位的问题。
- 修复了 `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar = 3` 时，书签工具栏背景图片错位的问题。
- 为多个 Firefox 新版本新增的菜单项添加了图标。

**v6.0.6**

- 改进：启用网页内容外框（`uc.flex.style-web-content-outline = 2`）时，展开自动隐藏的书签栏不再覆盖顶部边框。
- 修复：
  - 原生垂直标签页无法展开。（Nightly v150，[Bug 2013773](https://bugzilla.mozilla.org/show_bug.cgi?id=2013773)）
  - 右键菜单图标无法应用 `uc.flex.style-sidebar-stripe-color` 指定的颜色。（Beta v149，[Bug 2012180](https://bugzilla.mozilla.org/show_bug.cgi?id=2012180)）
  - 恢复分屏视图中“在页面中查找”的复选框。（Release v147，[Bug 1987142](https://bugzilla.mozilla.org/show_bug.cgi?id=1987142)）
- 临时缓解：启用 `uc.flex.enable-rounded-web-content` 时，网页内容无法完全实现圆角。

**v6.0.5**

* 修复由 Firefox v148 变更引入的回退问题，该问题导致新标签页搜索框样式失效。([Bug 2002027](https://bugzilla.mozilla.org/show_bug.cgi?id=2002027))
* 调整启用 `uc.flex.style-urlbar-center-text` 时地址栏文字居中的计算方式。

## v6.0.4

### ✨ 新增（仅限原生垂直标签页和 Sidebery）

![Image](https://github.com/user-attachments/assets/596ef515-6d39-4a00-a7eb-c7e60c13f68d)

* 新增选项 `uc.flex.style-tab-items-add-hover-trail`（布尔值）：

  * 控制标签页悬停时的拖尾效果。
  * 过去该效果仅在 `uc.flex.style-tab-items = 2` 时启用。
  * 现在可以在任意标签样式下独立开启或关闭该效果。
  * 默认启用，设置为 `false` 可关闭。

**v6.0.3**
* 修复启用 `uc.flex.enable-rounded-web-content` 时，阴影显示在错误一侧的问题。

## 🦊 v6.0.2

### ⚠️ 不兼容变更

* 调整了 `uc.flex.style-urlbar` 选项的取值范围及其功能行为。
  * 取值范围由原来的 `0`–`4` 修改为 `1`–`4`。原本数值 `0` 的功能已拆分为新的选项 `uc.flex.auto-hide-urlbar-icons`。
  * 原先包含在数值 `2`–`4` 中的文字居中功能，已拆分为新的选项 `uc.flex.style-urlbar-center-text`。
  * 调整后的取值仅用于控制地址栏的外观：
    * `1` = Flat（默认，与旧版相同）
    * `2` = Inset（嵌入式外观）
    * `3` = Debossed（凹陷式外观）
    * `4` = Seamless（与导航栏完全融合的外观）

### ✨ 新增

* 新增 `uc.flex.auto-hide-urlbar-icons` (布尔值)，此选项默认启用，会自动隐藏地址栏图标，并在鼠标悬停于地址栏时以从左右滑入的动画方式显示。
* 新增 `uc.flex.style-urlbar-center-text` (布尔值)，用于将地址栏文字居中显示。

### 🛠️ 修复

* 修复当 `uc.flex.style-urlbar` 设置为 `4` 时，Trust Panel 图标无法隐藏的问题。
* 修复当 `uc.flex.style-tab-items` 设置为 `2` 时，Sidebery 底部按钮无法显示悬停高亮的问题。 (#31)
* 修复在启用 `uc.flex.show-pin-tabs-separator-in-expanded-state` 时，鼠标悬停展开固定标签页分隔线会导致固定标签页发生偏移的问题。
* 修复因 Firefox Nightly v148 的变更，导致侧栏切换按钮（Firefox 图标）以及查找栏按钮缺失背景颜色和悬停高亮的问题。 ([Bug 2008041](https://bugzilla.mozilla.org/show_bug.cgi?id=2008041))

**v6.0.1**
- 修复了在将 Sidebery 的 **排列方式** 设置为 **默认** 以外选项时出现的布局与样式不一致问题。

## 🦊 v6.0.0 – 重大功能更新

> [!IMPORTANT]
> **本次更新包含不兼容变更。** 部分选项已被废弃或调整，旧的 Sidebery 样式也已不再使用。更新前请仔细阅读本次更新日志。
>
> 更新后，为避免冲突，请务必 **删除 Sidebery 样式编辑器中的旧样式**。
> 打开 **Sidebery 导航栏 → 设置（齿轮图标）→ 样式编辑器**，然后删除 **侧边栏** 和 **分组页面** 两个页面中的所有旧样式。

---

### 🎨 新增：10 种可选颜色主题

![Image](https://github.com/user-attachments/assets/f5b4550d-8bd6-4f41-8206-7114399d69fe)

* 新增选项 `uc.flex.style-sidebar-stripe-color`：

  * 控制侧边栏彩带、侧边栏按钮（Firefox 图标）以及地址栏书签星标的颜色。
  * 在暗色模式下，还会应用于标签页的边框、背景、高亮和 Sidebery 导航图标。
  * 数值：`0` = Classic（与旧版相同，默认值）；`1` = Red；`2` = Orange；`3` = Yellow；`4` = Green；`5` = Cyan；`6` = Blue；`7` = Violet；`8` = Purple；`9` = Pink；`10` = Gray。

* 新增选项 `uc.flex.style-sidebar-stripe-color-apply-to-all-icons`（布尔值）：

  * 将侧边栏彩带颜色应用到所有图标。
  * 在暗色模式下，也会应用于地址栏和网页区域的边框。
  * 当启用 `uc.flex.revert-to-original-bookmark-star-icon` 时，此选项也会覆盖 Firefox 默认的书签星标颜色。

* 新增选项 `uc.flex.style-sidebar-stripe-color-use-gradient`（布尔值）：

  * 根据 `uc.flex.style-sidebar-stripe-color` 选择的颜色应用对应的渐变样式。
  * 渐变颜色会作用于侧边栏彩带、侧边栏按钮图标（Firefox 图标）、地址栏书签星标以及书签文件夹图标。

---

### 🗂 新增：“列出所有标签页”按钮图标

<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/b9f8d20d-aa84-4310-97df-b34506971ac6" />
<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/033c7c53-fb3f-4546-8f04-69ad0f9d7046" />
<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/d0932b40-5608-4797-934e-0e1c86ab6a71" />

* 新增选项 `uc.flex.style-all-tabs-button`：

  * 设置 “列出所有标签页” 按钮的图标。
  * 数值：

    * `0` = Firefox 默认图标
    * `1` = 筛选图标（与旧版相同，默认值）
    * `2` = V 形箭头图标

---

### 📌 新增：Sidebery 收起状态的导航图标

<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/3ed3abf5-b7bb-4dd5-a0e4-99e4060ea7ee" />
<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/166ee87e-4f87-4bff-8989-49f2332e18f8" />
<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/aac5d1da-0b86-4d28-9db0-1e513b55ccea" />

* 新增选项 `uc.flex.style-sidebery-nav-icon`：

  * 设置 Sidebery 收起状态下显示的导航图标。
  * 数值：

    * `0` = 使用当前活动面板图标（新默认值）
    * `1` = Sidebery Logo
    * `2` = V 形箭头图标（旧默认值）

* 新增选项 `uc.flex.style-sidebery-nav-icon-use-active-panel-color`（布尔值）：

  * 让导航图标使用当前活动面板所设置的颜色。

---

### 📑 新增：标签页的边框与背景样式

<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/7f4b1374-a183-46f5-86e3-810a88d5a62a" />
<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/9717eac6-f2d7-4752-95ec-d64b222dc08a" />
<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/99f9f4e6-60d5-4be0-9589-51d108ec199b" />

*(仅限原生垂直标签页和 Sidebery)*

* 新增选项 `uc.flex.style-tab-items`：

  * 设置标签页的外观。
  * 数值：

    * `1` = 固定标签页： 仅显示边框，无背景。亮色模式下边框颜色与地址栏边框一致，暗色模式下与侧边栏彩带一致。（与旧版相同，默认值）

    * `2` = 固定标签页： 仅显示背景，无边框。亮色模式下背景颜色与地址栏背景一致，暗色模式下与侧边栏彩带一致。

      标签页： 所有标签页都带有平滑的悬停过渡动画，其边框和高亮使用侧边栏彩带的颜色。

---

### 🗃 新增：标签页群组样式

![Image](https://github.com/user-attachments/assets/631e6805-63c3-432d-9988-e551c62f01c7)

*(仅限原生垂直标签页)*

* 新增选项 `uc.flex.style-tab-groups`：

  * 设置标签页群组的外观。
  * 数值：

    * `0` = 树状布局，无展开/折叠指示图标
    * `1` = 树状布局，带三角指示图标（与旧版相同，默认值）
    * `2` = 盒子布局，带文件夹图标

* 新增选项 `uc.flex.style-tab-groups-add-transition`：

  * 设置标签页群组展开/折叠时的过渡动画和旋转指示图标的效果。
  * 数值：

    * `0` = 不启用动画
    * `1` = 启用展开/折叠动画
    * `2` = 启用动画 + 旋转指示图标（默认值）

* 新增选项 `uc.flex.style-tab-groups-center-label-text`（布尔值）：

  * 设置标签页群组的标签文字居中显示。

---

### ⚠️ 不兼容变更

#### 已废弃选项

以下选项已废弃且不再生效，请从 Firefox 高级首选项（about:config）中移除：

* `uc.flex.style-tab-group`

  * 功能已由以下选项替代：

    * `uc.flex.style-tab-groups`
    * `uc.flex.style-tab-groups-add-transition`
    * `uc.flex.style-tab-groups-center-label-text`

* `uc.flex.enable-gradient-highlight`

  * 改由 `uc.flex.style-sidebar-stripe-color-use-gradient` 控制

* `uc.flex.revert-to-original-sidebar-icon`

  * 功能已合并至 `uc.flex.style-sidebar-button = 0`

#### 更新选项

* `uc.flex.style-sidebar-button`

  * 数值范围由 `1–4` 更新为 `0–4`
  * `0` = Firefox 默认图标

* `uc.flex.show-tab-count-in-alltabs-button`

  * 数值范围由 `0–4` 更新为 `0–2`
  * `0` = 不显示标签页计数（默认值）
  * `1` = 显示所有标签页数量
  * `2` = 仅显示已加载标签页数量
  * 图标外观由 `uc.flex.style-all-tabs-button` 控制

#### 移除选项

* 旧版通过 `sidebery-styles.json` 导入到 Sidebery 样式编辑器的样式已全部迁移至 `uc-sidebery.css`。从 v6 开始，FlexFox 不再依赖 Sidebery 样式编辑器注入的样式。

  * 升级自旧版本的用户请在更新后删除 Sidebery 样式编辑器中的旧版样式，以避免冗馀的 CSS 负担及样式冲突。
  * v6 及以后版本不再提供 `sidebery-styles.json`，新安装只需导入 `sidebery-settings.json`。
  * 此后用户可以通过 `uc.flex.skip-loading-uc-sidebery.css` 完全停用 FlexFox 默认的 Sidebery 样式，从而更灵活地搭配其他自定义样式。

---

### 🛠 改进与修复

* 多项视觉细节优化和问题修复。
* 为 Nightly v148 新增的地址栏 Trust Panel 功能提供样式支持。该功能由 `browser.urlbar.trustPanel.featureGate` 控制，并将在 v148 中默认启用。
* 修复 Nightly v148 引起的回退：当鼠标移动到原生垂直标签页的固定标签页上时，标签栏无法保持悬停状态并会自动折叠的问题。
  相关： [Bug 2000063](https://bugzilla.mozilla.org/show_bug.cgi?id=2000063)

<a href="#updates-top-6.0">🔝 返回本段顶部</a>
</details>

<a id="updates-top-5.7"></a>
<details>
<summary>📦 <b>v5.7.x 更新记录</b></summary>

**v5.7.5**
* 修复启用 `uc.flex.disable-sidebery-autohide` 或 `Lock Sidebery` 时，标签组的展开 / 折叠动画失效的问题。
* 修复将标签组标题设为居中且未输入文字时，展开 / 折叠指示器未能正确居中的问题。
* 调整 Sidebery 导航栏和固定面板的布局间距，新增对 Sidebery 搜索栏的布局支持，并为搜索栏加入展开 / 折叠动画。

**v5.7.4**
修复了 v5.7.3 中标签组内“分屏视图”背景溢出的问题。

**v5.7.3**
* 修复了 v5.7.1 中出现的“分屏视图”高度显示不正确的问题。
* 为标签组内的“分屏视图”添加了展开和折叠动画效果。动画在 `uc.flex.style-tab-group` 设置为 `2` 或 `4` 时启用。

**v5.7.2**
* 修复了 v5.7.1 中出现的标签组内标签高度显示异常的问题。

**v5.7.1**
* 修复了 v5.5.4 中出现的布局问题。当关闭标签组的展开/折叠动画时，折叠后的标签组下方会出现多余空白，导致标签组与标签页之间的间距不一致。
* 优化标签组的展开和折叠动画，使过渡更加平滑自然。

**v5.7.0**

**新增**

* 新增 `uc.flex.style-web-content-outline`，用于设置网页内容区域的边框（`0`–`2`）：
  * `0` = 无边框（默认）
  * `1` = 在 “分屏视图” 中，仅为当前聚焦的内容区域显示高亮边框
  * `2` = 为所有内容区域显示淡色边框

**变更**

* `uc.flex.revert-to-original-flat-corner-style` 从布尔值改为数值（`0`–`3`）并扩展了作用范围：
  * Firefox v145 将默认圆角从 4px 调整为 8px，此选项可用于恢复旧圆角。
  * 旧版本用户请删除原有选项，并以数值类型重新建立。
  * `0` = URL Bar 与 Search Bar 使用 FlexFox 的圆角（9999px，默认）
  * `1` = 所有元素使用 v145+ 的 8px 圆角样式
  * `2` = 所有元素使用 v145 之前的直角（4px）
  * `3` = URL Bar 与 Search Bar 使用 FlexFox 的圆角，其余使用直角
* 扩展 `uc.flex.style-urlbar` 的范围，由 `1`–`4` 改为 `0`–`4`：
  * `0` = 布局与样式 `1` 相同，但 URL Bar 内的图标不会自动隐藏。
* 扩展 `uc.flex.max-visible-horizontal-pinned-tabs` 的范围，由 `1`–`5` 改为 `0`–`5`：
  * `0` 会停用水平标签模式的自动折叠功能。

**兼容性**

* 新增对 Firefox v146 “分屏视图” 的水平标签模式支持。
  FlexFox 现在在垂直与水平标签模式下都完整支持分屏视图。

**修复**

* 修复 v5.0.2 回退导致在未启用 `uc.flex.enable-rounded-web-content` 时，左上角圆角消失及颜色溢出的问题。
* 修复 Firefox Nightly v147 变更导致的圆角缺失与颜色溢出问题。

**说明**

* v5.6.2 新增的 `uc.flex.enable-translucent-urlbar-popup-and-menus` 可以在未启用 Mica 或自定义壁纸的情况下，让地址栏和菜单使用半透明背景。上一次的更新日志没有说明，这项半透明效果的透明度与启用 Mica 时相同，可以通过 `uc.flex.browser-mica-transparency-level` 调整，数值范围为 `0`–`4`，默认值为 `2`，数值越大背景越透明。

下方视频展示了 v5.7.0 的几个选项，包括网页内容区域的边框效果、还原 v145 之前的直角 UI，以及调整地址栏和菜单的背景透明度。

https://github.com/user-attachments/assets/b9bfb50c-f7e2-45bc-8959-9f6ed51a6a87

**v5.6.2**
* 新增选项 `uc.flex.enable-translucent-urlbar-popup-and-menus`：为地址栏的弹出面板和各类菜单启用半透明和模糊背景。FlexFox 默认只有在启用 Mica 或自定义壁纸时才会应用这些效果，而使用此选项后，即使没有启用 Mica 或壁纸，也能单独启用半透明的弹出面板和菜单。如果你已经启用了 Mica 或自定义壁纸，则无需再设置这个选项。
* 添加对 v146 新功能「预览链接」的支持。
* 为右键菜单的新项目「使用 Google Lens 搜图」、「添加分屏」、「预览链接」、「添加笔记」添加了菜单图标。
* 修复 v146 的变更导致垂直标签页模式下「分屏视图」无法正常工作的问题。
  * 「分屏视图」在 v145 中无法使用。从 v146 开始，可以通过开启原生设置 `browser.tabs.splitView.enabled` 来启用。
  * 由于该功能仍在开发中，v146 与 v147 的界面外观有所不同。FlexFox 以 v147 为主要优化目标，在 v146 上也能使用，但外观可能不够完整。
* 修复因 v146 的变更导致在水平标签页模式下展开侧栏表头时侧栏彩带底部出现黑线的问题。
* 修复 Nightly v147 的变更导致在启用 `uc.flex.enable-rounded-web-content` 时开发者工具的阴影无法显示的问题。

下方视频演示了 v5.6.x 系列新增的功能，包括水平标签页自动隐藏的新模式、地址栏弹出面板和菜单的半透明效果，以及 Tab Split View 的标签样式。

https://github.com/user-attachments/assets/74a7ee92-cc47-4864-9fb2-eaf663f0a160

**v5.6.1**
* 修复了 v5.6.0 中出现的回归问题。在启用 Mica 和垂直标签页时打开标签组预览面板，会导致标签页失去 Mica 背景。
* 新增在 `uc.flex.fully-hide-toolbox`、`Hide Topbar`、`Hide All` 以及全屏模式下显示标签组预览面板的支持。

**v5.6.0**
* 扩展了 `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` 的功能。
  在水平标签页模式下将此选项设为 `3` 时，可启用新的第三种模式。
  此模式的布局与模式 `2` 相同，但将鼠标移动到导航栏上时不会再触发标签栏显示，只有当鼠标移动到屏幕顶部边缘时才会显示标签栏。
  这样可以避免在使用书签栏或操作导航栏时误触发标签栏，导致鼠标位置被迫重新调整。
  触发距离可通过 `--uc-tabstoolbar-hover-trigger-width` 自行调整。
* 为 Firefox v145 新增的 **标签组预览面板** 添加了在水平标签页模式下的支持。
  现在在垂直和水平两种模式中，都可以正常在预览面板中点击和切换标签页。
* 以上功能基于 [firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks)，感谢 **@MrOtherGuy** 的协助。
* 修复启用 Mica 或自定义壁纸时，导航栏通知无法保持书签栏显示，导致内容区域被额外裁切的问题。
* 修复 Firefox v146 的变更导致 Sidebery 的新建标签按钮底部出现缝隙的问题。
* 修复 Firefox v147 的变更导致网页内容区域的圆角与阴影失效的问题。相关问题：[Bug 1941635](https://bugzilla.mozilla.org/show_bug.cgi?id=1941635)

<a href="#updates-top-5.7">🔝 返回本段顶部</a>
</details>

<a id="updates-top-5.5"></a>
<details>
<summary>📦 <b>v5.5.x 更新记录</b></summary>

**v5.5.4**
* 新增对 Firefox v145 引入的 **标签组预览面板** 功能的支持。
  * 可以通过 Firefox 自带的选项 `browser.tabs.groups.hoverPreview.enabled` 关闭此功能。
* 修复在启用 `uc.flex.style-window-controls-shrink-size` 时，Windows 11 上无法显示 Snap 布局悬浮菜单的问题。
* 调整了原生垂直标签页中固定标签、普通标签及标签组的间距，使界面看起来更加精致、协调。
* 新增对 Firefox v146 引入的 **标签分屏视图** 功能的支持。

**v5.5.3**
* 修复在自动隐藏导航栏时 `uc.flex.move-window-controls-to-left` 失效的问题。
* 优化多项窗口相关选项同时启用时的工具栏图标间距。
* 改进任务栏标签的边距与布局（在启用圆角内容或水平标签页时）。
* 为原生标签页右键菜单添加 AI 项目的图标。

**v5.5.2**
* 修复启用 `uc.flex.move-urlbar-popup-to-center` 后，在全屏或 `Hide Topbar` 模式下 URL 栏过渡动画消失的问题。
* 修复在水平标签页布局下，侧栏标题边框颜色与 Sidebery 不一致的问题。
* 下方视频展示了在 v5.5.x 系列中，通过组合多个新增 UI 选项所能实现的界面效果。

https://github.com/user-attachments/assets/76110885-18c4-4667-87b3-bb7f7764d452

**v5.5.1**
* 修复启用 `uc.flex.remove-sidebar-stripe` 时，Sidebery 面板上下边框颜色不一致的问题。
* 修复启用 `uc.flex.move-urlbar-popup-to-center` 并使用水平标签页时，地址栏过渡动画消失的问题。
* 修复因 Nightly v145 更新导致垂直标签页中标签组标题圆角与其他标签页不一致的问题。 [Bug 1989112](https://bugzilla.mozilla.org/show_bug.cgi?id=1989112)
* 修复因 Nightly v145 更新导致地址栏图标圆角消失的问题。 [Bug 1992450](https://bugzilla.mozilla.org/show_bug.cgi?id=1992450)
* 新增选项 `uc.flex.enable-rounded-web-content-at-sidebery-corner`，当启用 `uc.flex.enable-rounded-web-content` 时，也会让网页内容在贴近 Sidebery 彩带的一角显示圆角效果。

**✨ FlexFox v5.5.0 – 多项界面与交互优化**

* 新增 `uc.flex.style-sidebar-button`，可切换侧栏切换按钮图标（`1`–`4`）：
  * `1` = Firefox 主品牌标志（默认，与旧版相同）
  * `2` = Firefox 浏览器标志
  * `3` = Firefox System 1 标志
  * `4` = Mozilla 旗帜符号
* 新增 `uc.flex.style-toolbar-bgcolor`，切换导航栏与侧栏背景色（`1`–`2`）：
  * `1` = Tokyo Night 主题（默认，与旧版相同）
  * `2` = Firefox Acorn Design
* 新增 `uc.flex.style-urlbar`，切换地址栏外观（`1`–`4`）：
  * `1` = Flat（默认，与旧版相同）
  * `2` = Inset（嵌入式外观，文字居中）
  * `3` = Debossed（压印式外观，文字居中）
  * `4` = Seamless（完全融入导航栏，文字居中）
* 新增 `uc.flex.move-urlbar-popup-to-center`，将地址栏弹出窗口移至中央（`0`–`2`）：
  * `0` = 不移动（默认）
  * `1` = 聚焦时居中显示
  * `2` = 仅在输入文字时居中显示
* 更新 `uc.flex.dim-urlbar-popup-backdrop` 的背景暗化效果，以配合新弹窗位置（`0`–`2`）：
  * `0` = 不暗化（默认）
  * `1` = 暗化 35%
  * `2` = 暗化 50%
* 新增 `uc.flex.style-window-controls`，切换窗口控制按钮样式（`1`–`3`）：
  * `1` = 交通灯按钮（默认，与旧版相同）
  * `2` = Yosemite 风格按钮
  * `3` = Yosemite GTK 主题
* 新增 `uc.flex.style-window-controls-shift-up`，轻微上移窗口控制按钮（默认值：`False`）。
* 新增 `uc.flex.style-window-controls-shrink-size`，缩小窗口控制按钮尺寸（默认值：`False`）。
* 新增 `uc.flex.move-window-controls-to-left`，将窗口控制按钮移动到导航栏或水平标签栏左侧（默认值：`False`）。

  * 注意：当启用 `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` 且未启用 `uc.flex.restore-window-controls-on-tabbar` 时，此选项无效。
* 优化地址栏弹窗的阴影效果。
* 改进 Findbar 外观，使尺寸更协调，圆角过渡更自然，新增阴影效果，并优化动画过渡。
* 改进 `uc.flex.enable-colored-bookmarks-folder-icons`，新增对“Other Bookmarks”文件夹的支持。
* 优化 `uc.flex.style-tab-group`，在启用动画时为指示器添加旋转动效。
* 修复 `uc.flex.style-tab-group` = `2` 或 `4` 时，折叠状态下标签页无法显示的问题。
* 修复启用 `uc.flex.remove-sidebar-stripe` 与 `uc.flex.show-tab-count-in-alltabs-button` 时计数不正确的问题。
* 修复当 `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` = `2` 且启用 `uc.flex.show-tab-close-button-on-favicon-hover` 时，图标无法隐藏的问题。
* 修复 Firefox v143 更新导致的地址栏搜索引擎切换按钮样式失效问题（[Bug 1980913](https://bugzilla.mozilla.org/show_bug.cgi?id=1980913)）。
* 多项其他错误修复与细节改进。
* `uc.flex.show-flexfox-version-info-in-about-config` 现在默认启用，若需关闭，请手动设置为 `False`。

**v5.0.3**

* 改进水平标签栏的自动隐藏，在地址栏获得焦点时保持显示。
* 活动标签宽度变化的动画速度现在可以通过 `uc.flex.sidebery-fast-hover-expand` 和 `uc.flex.sidebery-slow-hover-expand` 调整。
* 在启用 `uc.flex.sidebery-allow-resizable-width` 并处于折叠状态时，调整了音量图标的位置。
* 修复在同时启用“悬停时展开侧栏”和 `uc.flex.fully-hide-sidebery` 时，原生垂直标签页无法展开的问题。 (#21)
* 修复原生垂直标签页中，从固定标签进入 DOM 全屏后退出时，标签图标会发生偏移的问题。
* 修复创建标签组时，“完成”和“取消”按钮文字不可见的问题。
* 修复 v5.0.2 引入的回退，当同时启用 `Lock Sidebery` 和 `Hide Sidebery` 时，原生垂直标签页无法展开的问题。
* 修复在启用 `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` 时，鼠标悬停展开标签栏并在标签栏与导航栏之间移动时会导致闪烁的问题。
* 新增两个右键菜单图标：“Copilot”和“将标签添加到新分组”。
* 新增选项 `uc.flex.style-tab-group`，用于调整原生垂直标签页的标签组外观：
  * `1`（默认）：显示展开/折叠指示器，无动画
  * `2`：显示指示器，有展开/折叠动画
  * `3`：标签文字居中，无指示器，无动画
  * `4`：标签文字居中，无指示器，有动画

**v5.0.2**

* **性能优化**: 重构部分代码。原生垂直标签页的展开/收起动画相比 v4.0.5 CPU 占用降低了 40%。性能已与 Firefox 自带的“悬停时展开侧栏”选项持平，但仍是 Sidebery 的两倍。Sidebery 比原生垂直标签页更快、功能更丰富、bug 更少，推荐使用 Sidebery。
* **视觉优化**: 修复启用 Mica 或自定义壁纸时，收起动画出现的拖影问题。
* **新增选项**: 添加 `uc.flex.restore-window-controls-on-tabbar`，启用后可在水平标签页模式下恢复标签栏上的窗口控制按钮。
* **其他**: 修复了多项小问题。

**v5.0.1**

* 改进了 `uc.flex.sidebery-allow-resizable-width` 的实用性
  * 使用侧栏按钮（Firefox Logo）切换到折叠状态时，避免 Sidebery 左右晃动导致画面剧烈变化。
  * 当 Sidebery 宽度变窄时，固定标签页会自动换行，避免超出侧栏无法点击。
* `uc.flex.max-visible-vertical-pinned-tabs` 现在不仅支持原生垂直标签页，也能控制 Sidebery 固定标签页面板的最大高度。
  * 默认值为 `4`（最多显示 4 行，超出时可滚动）。
  * 数值范围扩大为 `2`–`8`。
  * 设置为 `0` 时取消高度限制，面板可无限扩展。
* 修复在 Firefox 的“自定义工具栏”模式下启用 `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` 时，窗口控制按钮在未悬停时会消失的问题。
* 修复 Nightly v144 更新导致的标签组标题样式异常问题。 [Bug 1981197](https://bugzilla.mozilla.org/show_bug.cgi?id=1981197)
* 修复 Nightly v144 更新导致原生垂直标签页切换到折叠状态时宽度塌陷的问题。 [Bug 1985296](https://bugzilla.mozilla.org/show_bug.cgi?id=1985296)
* 修复 Nightly v144 更新导致 `uc.flex.show-tab-count-in-alltabs-button` 的计数器功能失效的问题。 [Bug 1985296](https://bugzilla.mozilla.org/show_bug.cgi?id=1985296)

**✨ v5.0.0 – 主要功能更新**

* 新增 Sidebery 的 2 种布局模式
  * 新增选项 `uc.flex.sidebery-allow-resizable-width`：允许通过拖动分隔线自由调整 Sidebery 宽度。
  * 启用此选项会停用 Sidebery 的自动折叠，但仍可通过侧栏切换按钮（Firefox Logo）展开或折叠侧栏。
  * 如需临时恢复自动折叠，可使用 `Hide Sidebery` 快捷键，或按 <kbd>F1</kbd> 切换为原生垂直标签页。
* 新增水平标签页的 3 种布局模式并进行优化
  * 废弃旧选项 `uc.flex.disable-tabs-toolbar-autohide`。现在在 Sidebery 非活动时，水平标签页默认保持可见。
  * 新增 `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar`：当 Sidebery 非活动时自动隐藏水平标签页，鼠标悬停在导航栏时显示。设置值：`0` = 关闭，`1` = 标签页显示在导航栏下方，`2` = 显示在导航栏上方。
  * 新增 `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs`：当 Sidebery 非活动时自动隐藏导航栏，鼠标悬停在水平标签页时显示。设置值：`0` = 关闭，`1` = 开启。此选项会覆盖前一项的设置。
  * 新增 `uc.flex.disable-tab-close-button-on-inactive-horizontal-tabs`：在水平标签页模式下，FlexFox 默认在非活动标签页悬停时显示关闭按钮。随着标签页数量增加而宽度变窄，关闭按钮会自动缩小并移到右上角以减少误触。启用此选项可以完全移除关闭按钮。
  * 新增 `uc.flex.show-tab-close-button-on-favicon-hover`：在水平标签页模式下，将关闭按钮与网站图标合并以节省空间。关闭按钮仅在鼠标悬停图标时显示。启用此选项后，上述关闭按钮的自动缩小和移位行为会自动停用。
  * 新增 `uc.flex.increase-active-horizontal-tab-min-width`：在水平标签页变窄时保持活动标签页更宽，使其标签在众多标签中仍能清楚区分，便于快速识别。设置值：
    * `0` = 关闭
    * `1` = 最小宽度 1.8 倍，无动画
    * `2` = 最小宽度 1.8 倍，有动画
    * `3` = 最小宽度 2 倍，无动画
    * `4` = 最小宽度 2 倍，有动画
    * 默认值：`1`（开启）。若希望所有标签保持固定宽度，请设为 `0`。
  * 超过可见数量的水平固定标签页会自动折叠。可见固定标签页默认值为 10 个。可通过 `uc.flex.max-visible-horizontal-pinned-tabs` 调整（设置值 `1`–`5` 对应可见 2–10 个）。
* 新增 `uc.flex.auto-hide-window-controls`：自动隐藏导航栏上的窗口控制按钮，鼠标悬停在边缘时显示。
* 新增 `uc.flex.show-tab-count-in-alltabs-button`：在“全部标签页”按钮上显示当前打开标签页的总数。设置值：
  * `0` = 关闭
  * `1` = 图标 + 数字（全部标签页）
  * `2` = 图标 + 数字（仅已加载标签页）
  * `3` = 仅数字（全部标签页）
  * `4` = 仅数字（仅已加载标签页）
* 新增 `uc.flex.show-tab-number-in-tab-label`：在原生标签页标签上显示编号，标签太窄看不到完整标题时可快速定位。
* 改进水平标签页下 Firefox Logo 的显示逻辑，只有在 Sidebery 启用时才会移动和放大。
* 改进原生垂直标签页的音量图标外观，使其更自然。
* 修复在启用 `uc.flex.disable-sidebery-autohide` 且使用 `Hide Sidebery` 时，Mica 背景出现透明的问题。
* 修复全屏时 UI 主题与网页主题相反导致页面圆角未正确取消的问题。
* 重构 Mica 背景与自定义壁纸相关代码，性能提升约 4%。

<a href="#updates-top-5.5">🔝 返回本段顶部</a>
</details>

<a id="updates-top-4.0"></a>
<details>
<summary>📦 <b>v4.x.x 更新记录</b></summary>

**v4.5.1**
* 修复了 Firefox v142 的一个回归问题。当启用「定制侧栏」 → 「悬停时展开侧栏」时，原生垂直标签页会不断展开和收起。 [Bug 1957008](https://bugzilla.mozilla.org/show_bug.cgi?id=1957008)  
  （提示：启用该选项会关闭 FlexFox 的优化，不推荐日常使用时开启。）
* 修正了查找栏在不同文字缩放设置下的宽度异常问题。
* 新增变量，可用于自定义固定标签页与活动标签页的背景色和边框颜色：
  * **原生垂直标签页**：请添加到 `components\uc-user-settings.css`。
    ```css
    /* 固定标签页的边框颜色 */
    --uc-vt-pinned-tab-border-color: light-dark(rgba(0, 0, 0, 0.22), rgba(172, 112, 255, 0.7));
    /* 未加载的固定标签页的边框颜色 */
    --uc-vt-pinned-tab-unloaded-border-color: light-dark(rgba(0, 0, 0, 0.1), rgba(172, 112, 255, 0.28));
    /* 活动标签页的背景颜色 */
    --uc-vt-active-tab-bgcolor: light-dark(#ea4c895e, #9651ff80);
    /* 活动标签页的内边框阴影（轮廓） */
    --uc-vt-active-tab-border-shadow: 0 0 0 1px light-dark(rgba(0, 0, 0, 0.6), rgba(255, 255, 255, 0.467));
    /* 活动标签页下方的投影 */
    --uc-vt-active-tab-drop-shadow: 0 1px 3px -1px light-dark(rgba(0, 0, 0, 0.196), rgba(0, 0, 0, 0.212));
    ```
  * **Sidebery**：请添加到 `content\uc-custom-content.css`。
    ```css
    /* 固定标签页的边框颜色 */
    --uc-sb-pinned-tab-border-color: light-dark(rgba(0, 0, 0, 0.22), rgba(172, 112, 255, 0.7));
    /* 未加载的固定标签页的边框颜色 */
    --uc-sb-pinned-tab-unloaded-border-color: light-dark(rgba(0, 0, 0, 0.1), rgba(172, 112, 255, 0.28));
    /* 活动标签页的背景颜色 */
    --uc-sb-active-tab-bgcolor: light-dark(#ea4c895e, #9651ff80);
    /* 活动标签页的内边框阴影（轮廓） */
    --uc-sb-active-tab-border-shadow: 0 0 0 1px light-dark(rgba(0, 0, 0, 0.6), rgba(255, 255, 255, 0.467));
    /* 活动标签页下方的投影 */
    --uc-sb-active-tab-drop-shadow: 0 1px 3px -1px light-dark(rgba(0, 0, 0, 0.196), rgba(0, 0, 0, 0.212));
    ```
* 调整了未加载标签页的样式，使其与 Sidebery 的表现一致。
  * Firefox 内置了两个相关配置：
    * `browser.tabs.fadeOutExplicitlyUnloadedTabs` —— 控制已卸载的标签页（默认开启）
    * `browser.tabs.fadeOutUnloadedTabs` —— 控制启动时待恢复的标签页（默认关闭）
  * 默认情况下，Firefox 会将未加载标签页的图标转为灰度并淡出，但标签标题保持不变。
  * FlexFox 将其调整为 Sidebery 的方式，图标保持彩色，标签文字和图标同时淡出，整体更统一，也更易识别。
  * 如果需要完全与 Sidebery 一致的效果，请开启这两个配置；若不需要，只需保持关闭即可。

**v4.5.0**
* 重写了 Sidebery 展开/折叠动画，去除抖动，使过渡更顺滑。
* Sidebery 与侧栏按钮居中对齐。
* 优化原生垂直标签页外观：
  * 与 Sidebery 风格统一，切换更自然。
  * 标签组标题背景色调柔和，减少干扰。
  * 声音播放图标与网站图标合并，节省空间。
  * 当前标签页高亮更加明显，便于快速定位。
  * 固定标签页由背景高亮改为细致外框，避免视觉混乱。
* 重构固定标签页面板：
  * 新增 `uc.flex.max-visible-horizontal-pinned-tabs`，用于设置每行可显示的固定标签页数量（2–5，默认值 5）。
  * 适用于 Sidebery 和原生垂直标签页。
  * `uc.flex.max-visible-vertical-pinned-tabs` 新增 `0` 值（不限数量），面板可随标签数自动延长。
* 优化固定标签页与普通标签页之间的分隔线：
  * 需通过 `uc.flex.show-pin-tabs-separator-in-expanded-state` 选项启用（默认关闭）。
  * 分隔线缩短并置于中间，减少视觉干扰。
  * 仅在悬停时才会展开为完整长度，保留高度调整功能，同时不影响日常操作。
* 优化书签星号在悬停和编辑时的逻辑显示，更符合操作直觉。
* 修复当浏览器和网页使用不同明暗主题时，圆角处背景溢出的显示问题。
* 修复 Nightly v144 中导致侧栏工具无法展开的问题。 [Bug 1972629](https://bugzilla.mozilla.org/show_bug.cgi?id=1972629)  
  <p>
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-resize.webp"
         alt="新的原生垂直标签页设计，分隔线处于悬停状态，可拖动调整面板高度"
         height="510" hspace=15 />
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-collapsed.webp"
         alt="新的原生垂直标签页设计，折叠状态下的分隔线外观"
         height="510" hspace=15 />
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-expanded.webp"
         alt="新的原生垂直标签页设计，展开状态下的分隔线外观"
         height="510" hspace=15 />
  </p>

**v4.0.5**
* 支持了 v142 新增的折叠标签组溢出计数器。 [Bug 1949401](https://bugzilla.mozilla.org/show_bug.cgi?id=1949401)
* 调整了标签组的样式，包括尺寸和对齐方式。
* 统一了原生垂直标签页和 Sidebery 的展开宽度，现在二者使用相同的展开宽度。可通过 `uc.flex.increase-sidebery-expanded-width` 选项加宽原生垂直标签页的展开宽度。
* 修复了鼠标悬停在原生垂直标签页时，固定标签宽度过早改变的问题。
* 修复了 v4.0.4 中内置页面半透明效果的显示异常。
* 为 PDF 查看器窗口和菜单添加了半透明背景支持，在启用 Mica 或自定义壁纸并打开 `browser.tabs.allow_transparent_browser` 选项时生效。
* 修复了在不同显示缩放比例下菜单图标位置偏移的问题。
* 修复了在不同显示缩放比例下原生垂直标签页未能正确居中的问题。

**v4.0.4**
* 修复了 Nightly v143 的变更导致内置页面半透明背景失效的问题。 [Bug 1980414](https://bugzilla.mozilla.org/show_bug.cgi?id=1980414)
* 修复了 v141 的变更导致主题背景图在书签工具栏和导航栏之间错位，出现明显断裂的问题。 [Bug 1971941](https://bugzilla.mozilla.org/show_bug.cgi?id=1971941)
* 修复了原生垂直标签页在折叠状态时标签高亮未居中的问题。#17
* 调整了地址栏聚焦时的内凹阴影效果。#17
* 新增以下变量，可自定义 macOS 风格窗口控制按钮的颜色。#17

  ```css
    --uc-osx-ctrls-close-fill
    --uc-osx-ctrls-maximize-fill
    --uc-osx-ctrls-minimize-fill
    --uc-osx-ctrls-close-stroke
    --uc-osx-ctrls-maximize-stroke
    --uc-osx-ctrls-maximize-restore-stroke
    --uc-osx-ctrls-minimize-stroke
  ```

**v4.0.3**
* 修复了 Nightly v143 引起的布局问题，包括启用菜单栏时主题背景图错位，以及启用 `uc.flex.disable-bookmarks-autohide` 后侧边栏条纹位置错误的问题。[Bug 1979014](https://bugzilla.mozilla.org/show_bug.cgi?id=1979014)
* 修复了 Firefox 141 Beta 2 的变动导致水平标签页模式下侧边栏条纹颜色消失的问题。[Bug 1973777](https://bugzilla.mozilla.org/show_bug.cgi?id=1973777)

**v4.0.2**
* 修复了 Nightly v143 的变动导致书签子文件夹的彩色图标无法正常显示的问题。[Bug 1979338](https://bugzilla.mozilla.org/show_bug.cgi?id=1979338)
* 修复了 Nightly v143 的变动导致垂直标签页在折叠状态下底部分隔线丢失的问题。[Bug 1977243](https://bugzilla.mozilla.org/show_bug.cgi?id=1977243)
* 修复了 Nightly v143 的变动引起的垂直标签页在折叠状态下显示错位的问题（标签页和图标未能居中，整体偏向左侧）。[Bug 1936927](https://bugzilla.mozilla.org/show_bug.cgi?id=1936927)

**v4.0.1**
* 使用 Mica 背景或自定义壁纸，并启用 `browser.tabs.allow_transparent_browser` 选项时：
  * 为“设置”、“附加组件管理器”和“新标签页”等内建页面添加了半透明背景。  

    <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/translucent-about-preferences.webp" alt="“设置”页面（`about:preferences`）应用了半透明背景效果" width="96%" />

  * 启用了地址栏下拉菜单和查找栏的背景模糊效果。
  * 在自定义壁纸模式下，下拉菜单在整个区域（包括导航栏上方）都能正确显示模糊效果。
* 自定义壁纸模式下，菜单的透明度现在会根据 `uc.flex.browser-wallpaper-transparency-level` 的设置进行变化，与壁纸保持一致的透明效果。
* 为应用菜单和右键菜单中原本缺少图标的3个项目补充了图标。
* 修复 Firefox Nightly v143 中由于选择器变更导致地址栏样式失效的问题（[Bug 1980372](https://bugzilla.mozilla.org/show_bug.cgi?id=1980372)）。

**🧊 v4.0.0 – 主要功能更新**
* 支持 Windows 11 的 **Mica 背景效果**。
  * 要启用 Mica，必须在 `about:config` 中设置以下项目：
    ```
    widget.windows.mica = true
    widget.windows.mica.popups = 2
    widget.windows.mica.toplevel-backdrop = 2
    browser.tabs.allow_transparent_browser = true
    uc.flex.browser-mica-transparency-level = 2
    ```
  * 请将主题设置为 `系统主题 — 自动`，否则 Mica 效果将无法生效。
  * **需要重启 Firefox 浏览器。**
  * 详细说明请参考：[🧊 Visual Background & Mica Effects](https://github.com/yuuqilin/FlexFox#-visual-background--mica-effects)
  * 若背景被其他窗口遮挡，可使用快捷键 <kbd>Win</kbd> + <kbd>Home</kbd> 最小化所有非活动窗口，也可以设置为鼠标手势或使用脚本自动执行。  

  使用原生 Mica 背景的效果展示。（YouTube 网页内容的透明效果是通过搭配 [Transparent Zen](https://addons.mozilla.org/firefox/addon/transparent-zen/) 扩展实现的） 
  
  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/seashore-mica.webp" alt="示例展示了 Firefox 标签页和工具栏背后的 Mica 背景效果。" width="96%" />

* 若系统不支持 Mica，或希望使用不受窗口遮挡影响的固定壁纸，可以启用 FlexFox 提供的 **自定义浏览器壁纸** 功能。
  * 在 `about:config` 中启用以下选项：
    ```
    uc.flex.browser-wallpaper-enabled = true
    uc.flex.browser-wallpaper-index = 1
    uc.flex.browser-wallpaper-acrylic-disabled = false
    browser.tabs.allow_transparent_browser = true
    uc.flex.browser-wallpaper-transparency-level = 2
    uc.flex.browser-wallpaper-contrast-level = 2
    ```
  * **需要重启 Firefox 浏览器。**
  * 壁纸文件需命名为 `main-image-1.jpg` 至 `main-image-9.jpg`，存放于 `../icons/wallpaper/` 文件夹中。
  * 默认启用 **Acrylic 模糊效果**，外观类似原生 Mica，但并非完全相同。
  * 启用 **自定义浏览器壁纸** 功能后将覆盖系统原生的 Mica 背景。如果同时启用 Mica 和壁纸，显示的是壁纸。  

  启用自定义壁纸后可见，与原生 Mica 相比，模糊程度、色调和背景材质都有所不同。  

  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/seashore-acrylic.webp" alt="示例展示了启用 Acrylic 模糊效果的自定义壁纸，模拟了 Mica 效果的视觉风格。" width="96%" />

  关闭自定义壁纸的 Acrylic 模糊效果后，背景图会变得非常清晰。可通过调整遮罩透明度来平衡网页文字的可读性。  

  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/churning-in-the-chukchi-sea-no-acrylic.webp" alt="启用自定义壁纸但关闭 Acrylic 模糊效果的示例，壁纸清晰可见。" width="96%" />

* 示例壁纸的来源与鸣谢：
  * [a blue and purple background with wavy shapes (Unsplash)](https://unsplash.com/photos/a-blue-and-purple-background-with-wavy-shapes-1hg6NpO0kIk) – 作为 Firefox 新标签页自定义功能中的内建背景之一提供。
  * [Seashore Waves (Unsplash)](https://unsplash.com/photos/seashore-DA_tplYgTow) – 作为 Firefox 新标签页自定义功能中的内建背景之一提供。
  * [Churning in the Chukchi Sea (NASA)](https://www.visibleearth.nasa.gov/images/92412/churning-in-the-chukchi-sea/92412t) ([下载](https://www.bing.com/th/id/OBTQ.BTF2993094BEFFA1DE53FBFEA6FF54B81C71E858DDE1458F62454AF39BE5112D33?qlt=100&w=3840&h=2160&rs=1&c=4))

* 要让 Sidebery 和网页内容显示 Mica 背景或壁纸，需要启用 `browser.tabs.allow_transparent_browser`。
  * 页面透明效果需安装 [Transparent Zen](https://addons.mozilla.org/firefox/addon/transparent-zen/) 扩展。
  * 若部分页面显示为全透明导致难以阅读，建议搭配 [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) 使用。

* 新增选项：`uc.flex.sidebery-apply-expand-speed-to-toolbars`
  * 启用后，会将 Sidebery 与原生垂直标签页使用的展开/折叠动画速度应用到导航栏和书签工具栏，统一所有动画速度。
  * 动画速度统一后，也可以使用 `uc.flex.sidebery-fast-hover-expand` 或 `uc.flex.sidebery-slow-hover-expand` 来调整导航栏和书签工具栏的动画速度。
  * 启用 Mica 或自定义壁纸时，FlexFox 会在内部自动统一动画速度，此时无需手动设置这个选项。

<a href="#updates-top-4.0">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.8"></a>
<details>
<summary>📦 <b>v3.8.x 更新记录</b></summary>

**v3.8.3**
* 修复了 `z-index` 的变更未遵循动画延迟的问题。
* 修正了在原生垂直标签页中，悬停时图标提前移动的问题。
* 为兼容横向标签页模式，调整了默认的折叠速度。

**v3.8.2**
* 优化了在启用 `uc.flex.enable-rounded-web-content` 且打开开发者工具时的阴影显示效果。
* 修复了开发者工具打开时，网页容器与工具同侧边缘出现的背景颜色溢出问题。
* 重构了 `uc.flex.enable-rounded-web-content` 的内部处理方式。
* 调整了 `uc.flex.fully-hide-toolbox` 和 “隐藏顶部栏” 快捷键的行为逻辑。

**v3.8.1**
* 调整了网页加载过程中的背景颜色处理方式。无论是否启用 `uc.flex.enable-rounded-web-content`，背景颜色现在都会根据“网站外观”中设置的配色模式显示为浅色或深色。

**v3.8.0**
* 修复了加载网页时出现的闪烁问题。
* 当未启用 `uc.flex.enable-rounded-web-content` 时，网页加载过程中的背景颜色将根据“网站外观”中设置的配色模式显示为浅色或深色。启用该选项时，背景颜色将根据当前主题显示。

**v3.7.9**
* 修复了 v3.7.7 引入的回退问题：当启用 `uc.flex.disable-sidebery-autohide` 时，侧栏彩带无法展开。
* 重构了侧栏的 z-index 处理逻辑。
* 废弃了 `--uc-web-content-margin-small` 和 `--uc-web-content-margin-large` 变量，统一改用 `--uc-web-content-margin`。

**v3.7.8**
* 修复 v3.7.7 引入的问题，在完全隐藏 Sidebery 或进入全屏模式时，侧栏彩带无法显示的问题。
* 修复在启用新版侧栏但未使用原生垂直标签页时，侧栏彩带无法展开的问题。
* 修复多种情况下，网页阴影无法覆盖工具栏或侧栏，以及网页边距未正确添加的问题。

**v3.7.7**
* 修复折叠原生垂直标签页或侧栏标题时，动画过渡效果失效的问题。
* 修复开启“悬停时展开侧栏”并保持侧栏展开状态时，打开侧栏面板会遮挡原生垂直标签页的问题。
* 修复在 Sidebery 活动时，网页区域的阴影无法覆盖侧栏彩带的问题。
* 修正启用 `uc.flex.sidebery-fast-hover-expand` 时，Sidebery 折叠动画的过渡效果。

**v3.7.6**
* 新增一个菜单图标，并修复了一个现有图标的显示问题。

**v3.7.5**
* 优化了 v3.7.4 中引入的动画效果，修复了 Sidebery 折叠时出现的闪烁问题。

**v3.7.4**
* 改进了在启用 `uc.flex.sidebery-slow-hover-expand` 时，Sidebery 处于折叠状态下，点击树形标签页的根节点时，能够切换到根节点标签页，而不是折叠整个树分支。

**v3.7.3**
* 修复了在全屏模式下，查找栏位置过高导致被导航栏遮挡的问题。
* 调整了侧栏工具区域与原生垂直标签页之间边框和分隔线重复显示的问题。
* 修复启用 `uc.flex.sidebery-slow-hover-expand` 时，在 Sidebery 尚未完全展开前点击标签页可能会意外关闭标签页的问题。

**v3.7.2**
* 修复 Sidebery 展开时树状缩进线提前出现，未与动画同步的问题。

**v3.7.1**
* 修复在水平标签页模式下启用 `uc.flex.enable-rounded-web-content` 时，网页内容周围的间距区域背景颜色与工具栏不一致的问题。
* 修复同时启用 `uc.flex.revert-to-original-sidebar-icon` 和 `uc.flex.auto-hide-navbar-icons` 时，侧边栏开关按钮图标无法隐藏的问题。
* 新增选项 `uc.flex.remove-sidebar-stripe`，在 Sidebery 激活时可移除侧边栏彩带。如需切换到其他侧边栏工具或扩展，垂直标签页模式下可按 <kbd>F1</kbd> 显示工具按钮，水平模式下可按 <kbd>Ctrl</kbd> + <kbd>B</kbd> 恢复显示侧边栏表头。  

   <img src="https://github.com/yuuqilin/media-assets/blob/FlexFox/assets/remove-sidebar-stripe.gif" alt="移除侧边栏彩带" width="55%" />

**v3.7.0**
* 改进了 Sidebery 的展开与收起动画，解决了悬停时标签页抖动的问题。
  （旧版在动画过程中，padding 和自动计算的宽度不协调，导致标签页位置阶段性跳动，无法顺畅过渡，看起来会有明显的抖动感。）
* 修复启用 `uc.flex.sidebery-slow-hover-expand` 后，侧边栏与 Sidebery 的动画时序不同步的问题。
* 为了让 Sidebery 内部的动画与外部容器保持同步，现在在 `uc-sidebery.css` 中也定义了控制展开动画的变量。
  如果你曾将 `uc-variables.css` 中的变量复制到 `uc-user-settings.css` 来自定义动画时间，请务必也将对应的定义（包含正确的 `@media` 查询语句和 `#root` 选择器）从 `uc-sidebery.css` 复制到 `uc-custom-content.css`，并使用相同的数值。这样才能确保 userChrome 和 userContent 样式之间的动画效果保持一致。

<a href="#updates-top-3.8">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.6"></a>
<details>
<summary>📦 <b>v3.6.x 更新记录</b></summary>

**v3.6.10**
* 修复了 v3.6.8 引入的问题：当启用“悬停时展开侧栏”并处于 Sidebery 活动状态时，展开后的侧栏工具栏无法正常显示。

**v3.6.9**
* 修复 v3.6.8 引起的问题：在原生水平标签页模式下，侧栏标题条的颜色消失。
* 修复 v3.6.8 引起的问题：在原生水平标签页模式下，打开侧栏标题时，Sidebery 无法保持展开状态。

**v3.6.8**
* 修复了Nightly 142导致的侧栏开关按钮在悬停时高亮尺寸错误的问题。
* 改进了 `uc.flex.enable-rounded-web-content` 的显示效果：现在网页容器的阴影和圆角不会被裁剪，相关样式已重构，复杂度大幅降低。
* 调整了侧栏与导航栏的层叠样式处理方式，从原来的固定数值改为悬停时动态提升。
* 修复在启用“悬停时展开侧栏”并启用 Sidebery 时，侧栏工具栏无法完全展开的问题。
* 优化了在使用原生水平标签页布局时，侧栏标题栏与主题背景颜色之间的显示兼容性。

**v3.6.7**
* 优化了 `uc.flex.auto-hide-navbar-icons` 的显示逻辑。现在即使鼠标未悬停，打开菜单的按钮也会和菜单一起保持可见。
* 统一了地址栏、导航栏和书签工具栏隐藏按钮的动画效果。你可以将下列变量从 `uc-variables.css` 中复制到 `uc-user-settings.css` 并修改，以自定义转场效果：

  ```css
  --uc-autohide-navbar-icons-duration
  --uc-hover-navbar-icons-duration
  --uc-autohide-navbar-icons-type
  --uc-collapse-navbar-icons-duration
  ```

**v3.6.6**
* 修复了由于 Nightly v141 的变更导致 macOS 风格的窗口控制按钮无法显示的问题。
  * [Bug 1789579](https://bugzilla.mozilla.org/show_bug.cgi?id=1789579)
* 增加并补全了更多缺失的菜单图标。
* 新增选项 `uc.flex.auto-hide-navbar-icons`。启用后，导航栏中的工具按钮图标会默认隐藏，鼠标悬停时显示。窗口控制按钮、地址栏以及侧栏切换按钮（FlexFox 图标）会始终显示。如果侧栏按钮被移动到导航栏的中间位置（不是最左或最右），或者启用了 `uc.flex.revert-to-original-sidebar-icon` 选项，该按钮也会跟随隐藏。
* 重要更新：FlexFox 现在可以根据当前 Firefox 主题自动切换 Sidebery 的背景颜色。要启用此功能，请在 Sidebery 的设置中，将「外观」下的「配色模式」设为 “firefox”。

**v3.6.5**
* 增强了对主题的兼容性：只要不使用 Firefox 内建主题，工具栏颜色现在会自动跟随所用主题。只有在使用 Firefox Color 且未设置背景图片时，才需要手动启用 `uc.flex.allow-addons-to-change-toolbar-color` 选项。
* 修复启用 `uc.flex.enable-rounded-web-content` 时，若设置为“隐藏标签页和侧栏”且关闭垂直标签页，侧边误出现边距的问题。
* 优化扩展面板（扩展按钮汇总面板）的显示效果，使按钮更易查看和点击。  

    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/unified-extensions-panel.webp" alt="改进后的扩展面板布局和按钮间距" width="175px" />
* 新增 `uc.flex.menu-item-spacing` 选项，用于调整菜单项之间的间距。  
  可选字符串值如下：  
  `"1"` 或 `"small"` = 较小间距（默认值，与旧版相同）  
  `"2"` 或 `"medium"` = 中等间距  
  `"3"` 或 `"large"` = Firefox 默认的最宽间距  

  你也可以使用以下变量分别控制不同类型菜单的间距：

  ```
  --uc-app-menu-item-padding-block            // 应用菜单项间距
  --uc-menu-item-padding-block                // 书签菜单和系统菜单
  --uc-content-area-context-menu-item-padding-block // 页面右键菜单
  --uc-appMenu-zoom-controls-x-offset         // 缩放控制按钮的位置微调
  ```
* 为统一 `uc-aboutconfig.css` 和 `uc.flex.menu-item-spacing` 的设置格式，`uc.flex.findbar-position` 的取值范围已从 `"0"`–`"2"` 调整为 `"1"`–`"3"`。  
  可选字符串值包括：  
  `"1"` 或 `"top-center-left"` = 顶部左侧  
  `"2"` 或 `"top-right"` = 右上角  
  `"3"` 或 `"bottom-right"` = 右下角  
* 修复菜单中复选项（checkbox）文字错位的问题，并为更多菜单项补充图标，提升排版一致性。

**v3.6.4**
* 修复了 Nightly v141 导致的侧栏布局异常问题。
  * [Bug 1954155](https://bugzilla.mozilla.org/show_bug.cgi?id=1954155)
  * [Bug 1972060](https://bugzilla.mozilla.org/show_bug.cgi?id=1972060)
* 改进了 `uc.flex.dim-urlbar-popup-backdrop` 的显示效果，为暗背景添加了淡入动画。
* 新增选项 `uc.flex.show-flexfox-version-info-in-about-config`，启用后可在 `about:config` 页面显示当前使用的 FlexFox 版本，方便确认版本号。
* 优化了 `about:config` 页面显示，已修改的选项现在会更明显地高亮显示。如果启用了“悬停时展开侧栏”，还会在页面中显示 FlexFox 已停用垂直标签页优化的提示信息，显示时长为 12 秒。

**v3.6.3**
* `uc.flex.enable-rounded-web-content` 现在兼容在侧栏设置中启用“隐藏标签页和侧栏”的情况，确保在开发者工具固定在网页左侧或右侧时，网页内容区域依然保有适当边距。
* 修复了一个长期存在的问题：
  * 当 Sidebery 的导航栏面板数量不足一整行时，鼠标悬停在导航栏上会导致整个 Sidebery 向上偏移，引起界面抖动。
  * 这不是预期的行为，FlexFox 应该在所有状态下保持稳定。这么久没有发现，是因为我自己的使用环境中面板数量一直较多。
  * 此问题现已修复，同时也重新设计了导航栏展开的动画效果，以适配 Sidebery 自动隐藏和使用 `Lock Sidebery` 快捷键固定展开的两种情况。
  * 此次修复通过 `userContent.css` 实现，用户不需要修改 Sidebery 本体的样式，只需按正常流程更新 FlexFox 即可。

**v3.6.2**
* 提升了 `uc.flex.disable-bookmarks-autohide` 选项在多种情境下的兼容性。
* 提升了 `uc.flex.enable-rounded-web-content` 选项在水平标签页模式下使用开发者工具时的兼容性。
* 移除旧的规则和变量，改用更高效的选择器。
* 降低 Sidebery 和原生垂直标签页变量赋值时的判断开销。
* 相比 v3.6.1 性能提升约 **7%**，与默认 Firefox UI 的差距小于 2 毫秒。

**v3.6.1**
* 利用 Firefox 的新特性，移除已不再需要的 `:has()` 和 `:is()` 选择器，改用 `@media` 查询替代属性判断，并通过新的内建属性简化选择器结构。
* 实测性能变化低于 2%，属于误差范围，几乎无明显提升。
* 新增 `uc.flex.disable-bookmarks-autohide` 与“仅在新标签页显示书签工具栏”设置的兼容性。
* 提升“悬停时展开侧栏”功能在多种情况下的兼容表现。

**🔥 v3.6.0 重大性能更新**
> [!WARNING]
> * 修复了 v3.5.1 引入的严重性能下降问题。
>   * 问题源自 v3.5.1 中新增的 “圆角与悬浮式网页内容样式” 功能。
>   * 最明显的表现是在点击 “列出所有标签页” 按钮时，标签页列表的展开速度非常缓慢，通常需要 0.5 秒以上。
>   * 此外，在使用开发者工具或浏览器工具箱时，浏览器界面也会明显卡顿。
>   * 熟悉 FlexFox 历史更新的用户可能已经猜到，问题再次与 `:root:has()` 选择器有关。
> * 此性能问题现已修复，并在原有基础上做了一定优化。
> * 相比 v3.5.8，界面响应速度约提升了 **17 倍**。
> * ⬆️ 强烈建议尽快升级到此版本。

<a href="#updates-top-3.6">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.5"></a>
<details>
<summary>📦 <b>v3.5.x 更新记录</b></summary>

**v3.5.8**
* 提升主题背景与书签工具栏在多种布局状态下的兼容性，包括 `Lock Sidebery`、`Collapse sidebar`、`Hide tabs and sidebar`、`Move sidebar to the right` 等情境。
* 补全 Firefox 原生菜单中 AI 聊天机器人和书签工具栏的勾选图标。
* 启用 `uc.flex.enable-rounded-web-content` 时，状态栏也会应用圆角样式。
* 重命名部分变量，使其更清晰易用。

**v3.5.7**
* 修复了 v3.5.5 引入的问题：当书签工具栏自动展开时，主题背景图在导航栏与工具栏之间出现断层，无法连续衔接。

**v3.5.6**
* 修复了在侧边栏置于右侧、且启用 `uc.flex.fully-hide-sidebery`、使用 `Hide Sidebery` 快捷键或进入全屏模式时出现的多个显示异常。
* 重构了右侧侧边栏的排版逻辑，简化了规则，减少判断流程的复杂性。

**v3.5.5**
* 修复 Sidebery 放在右侧，并启用 `uc.flex.disable-sidebery-autohide`、快捷键 `Hide Sidebery` 或进入全屏模式时，展开侧边栏彩带后，彩带中的工具按钮显示错位的问题。
* 导航栏高度已调整为 Firefox 默认值，整体界面更为紧凑。而在旧版 FlexFox 中，导航栏高度更高，在视觉上与侧边栏的宽度更为接近。
* 新增选项 `uc.flex.increase-navbar-height`，启用后可将导航栏高度恢复为旧版 FlexFox 的样式。

**v3.5.4**
* 提升了兼容性：当启用快捷键 `Lock Sidebery` 或设定 `uc.flex.disable-sidebery-autohide` 固定原生垂直标签页为展开状态时，即使通过侧边栏按钮切换为折叠状态，原生垂直标签页的版式也不会错乱，能保持一致的显示效果。
* 启用 `Lock Sidebery` 后，原生垂直标签页的宽度现在会与 Sidebery 保持一致，切换时不会因宽度变化而造成画面跳动。同时，在此状态下启用 `uc.flex.increase-sidebery-expanded-width`，也会一并扩大原生面板的展开宽度。

**v3.5.3**
* 修复了 v3.5.2 引入的问题：启用 `uc.flex.enable-rounded-web-content` 时，开发者工具面板在嵌入主窗口时无法调整大小。
* 优化了地址栏的显示与行为：
  * 修复了地址栏中权限相关图标（如定位请求、通知、摄像头/麦克风共享等）的错位问题。
  * 当鼠标未悬停时，隐藏更多图标，使默认状态下更简洁。
  * 确保阅读模式和画中画图标在功能启用时始终显示。
* 改进了 `uc-pdf.js.css` 的 PDF 检测与样式支持。现在不仅支持本地 PDF 文件，也能正确识别并样式化一些虽然 URL 不以 `.pdf` 结尾、但页面本身是 PDF 查看器的学术网站。
* 过去使用 `Lock Sidebery` 快捷键将 Sidebery 保持展开时，悬停动画会导致页面元素发生轻微抖动，通常需要启用 `uc.flex.disable-sidebery-hover-animations` 选项来规避这个问题。现在通过改进行为判断机制，在 Sidebery 固定展开时会自动停用悬停动画，无需额外设置，因此该选项已不再需要，相关设置也已被移除。

**v3.5.2**
* 修复启用 `uc.flex.move-pip-volume-to-top` 时，画中画窗口的音量滑块长度过短的问题。
* 新增选项 `uc.flex.disable-flexfox`，可在 Firefox 运行中立即停用所有 FlexFox 样式与功能。
* 新增选项 `uc.flex.skip-loading-uc-*.css`，允许选择性跳过加载位于 `./components/` 和 `./content/` 目录下的特定 `uc-*.css` 文件。例如设置 `uc.flex.skip-loading-uc-newtab.css` 为 true，可跳过加载 `./content/uc-newtab.css` 文件。

**v3.5.1**
* 修复 v3.4.7 引入的回归问题：当启用 `uc.flex.disable-sidebery-autohide` 或使用快捷键 `Lock Sidebery` 时，原生垂直标签页在悬停时会发生闪烁，若分栏在右侧时，展开位置也会异常。
* 让画中画 (PiP) 的音量控制按钮始终可见。致谢 Reddit 用户 u/endgame0。
* 新增选项 `uc.flex.move-pip-volume-to-top`，将 PiP 的音量按钮移至上方（布尔值）。致谢 Reddit 用户 u/endgame0。
* 新增选项 `uc.flex.dim-urlbar-popup-backdrop`，在地址栏下拉建议列表展开时暗化背景。支持数值 `0`（关闭）至 `2`，数值越大，背景越暗。
* 新增选项 `uc.flex.enable-rounded-web-content`，为网页内容区域添加边距、圆角和阴影。可设置为 `0`（关闭）至 `2`，数值越大，边距越宽。启用后，网页内容呈现出柔和的卡片式悬浮感，整体视觉风格类似 Zen 或 Microsoft Edge 浏览器。
  可通过以下变量快速调整外观：`--uc-web-content-margin-small`、`--uc-web-content-margin-large` 和 `--uc-web-content-radius-box`。

  下图为 `uc.flex.enable-rounded-web-content` 设为 `1` 时的 FlexFox 显示效果：
  
  <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/flexfox-rounded-web-content.webp" alt="FlexFox 卡片式网页显示效果预览" width="96%" />

**v3.5.0**
* 修复了在 Firefox v141 及以上版本中，原生垂直标签页的固定标签显示为垂直排列的问题（应为水平排列）。
* 修复了当固定标签数量少于 4 个时，标签宽度溢出的问题。
* 修复了当侧边栏工具按钮少于 6 个时，设置按钮位置不对齐，以及工具栏展开方向错误的问题（原本应水平展开，却变为垂直）。
* 统一了原生垂直标签页中侧边栏工具按钮的排列样式。无论 Sidebery 是否启用，侧边栏是否展开，按钮数量是多是少，展开或折叠状态下，均能保持一致、整齐的间距与布局。

<a href="#updates-top-3.5">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.4"></a>
<details>
<summary>📦 <b>v3.4.x 更新记录</b></summary>

**v3.4.10**
* 修复了查找栏背景颜色显示异常的问题。

**v3.4.9**
* 修复了 v3.4.8 中地址栏在鼠标悬停时无法显示外框的问题。
* 新标签页的搜索框也已支持 `uc.flex.revert-to-original-flat-corner-style` 选项，可还原为 Firefox 默认的圆角样式。

**v3.4.8**
* 修复了在地址栏聚焦时，地址栏与下拉建议列表边缘未对齐的问题。
* 新增选项 `uc.flex.revert-to-original-flat-corner-style`，设置为 `true` 后可关闭 FlexFox 的圆角设计，还原为 Firefox 默认的较平缓圆角风格。你也可以在 `uc-variables.css` 中调整该选项下的 `*-radius` 变量，自定义地址栏、搜索框和查找栏的圆角大小。

  <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/firefox-original-flat-corner-style.webp" alt="Firefox 默认圆角样式预览" width="72%" />

**v3.4.7**
* 修复了将原生垂直选项卡放在右侧时，鼠标移到屏幕最右边无法顺畅展开的问题。
* 修复了原生垂直选项卡在右侧无法显示滚动条的问题。
* 调整了原生垂直选项卡在左侧展开时左侧留白不足的问题。

**v3.4.6**
* 修复了 Firefox v140+ 中分组标签（tab group）的尺寸和位置显示异常的问题。
* 修复了在启用 `uc.flex.show-pin-tabs-separator-in-expanded-state` 选项时，仍无法显示固定标签页与普通标签页之间分隔线的问题（v140 起结构发生变化导致该问题）。

**v3.4.5**
* 修复 v3.4.3 引入的回归问题：在原生垂直选项卡处于折叠模式时，显示宽度异常。

**v3.4.4**
* 修复了 Nightly v140 中 Sidebery 无法展开的问题。
* 增强了对主题的兼容性：如果主题设置了背景图片（包括透明图片），FlexFox 会自动允许主题覆盖内建配色，无需手动启用 `uc.flex.allow-addons-to-change-toolbar-color` 选项。
* 支持 [Firefox Color](https://color.firefox.com/)，用户现在可以自由调整浏览器界面配色。

  * 请在 Firefox Color 网站中的「Custom backgrounds」标签页中选择任意一张背景图片，FlexFox 就会允许 Firefox Color 覆盖内建配色方案。
  * Firefox Color 内置的部分「Preset themes」主题没有背景图。要让这些主题完全生效，请选择一张背景图，或手动启用 `uc.flex.allow-addons-to-change-toolbar-color` 选项。否则只会改变文字颜色，工具栏等背景颜色则不会变动。

<p>这是使用 Firefox Color 套用 <a href="https://github.com/rose-pine/firefox">Rosé Pine Moon</a> 主题后的 FlexFox 显示效果：</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/firefox-color-rose-pine-moon.webp" alt="FlexFox with Rosé Pine Moon theme" width="96%" />

**v3.4.3**
* 修复启用 `uc.flex.add-ui-text-stroke` 时，Sidebery 误用指定字体的问题。
* 修复在使用水平标签页时，导航栏第一个元素后方多出不必要的空白的问题。
* 提升在仅启用新版侧边栏但未启用原生垂直选项卡时的兼容性：

  * 侧边栏彩带现在能正确显示高亮颜色
  * 彩带展开时设置按钮不再发生偏移

> [!NOTE]
> 注意：不推荐在未启用原生垂直选项卡的情况下单独使用新版侧边栏，因为 FlexFox 的优化是基于垂直选项卡模式设计的。

**v3.4.2**
- 修复在 Firefox v138 中使用原生垂直选项卡的保持展开模式时出现的布局问题。由于宽度处理不正确，导致悬停时抖动，以及书签工具栏未能正确对齐。

**v3.4.1**
- 修复完全隐藏 Sidebery 时，侧边栏彩带展开高度不正确的问题。
- 修复侧边栏在右侧且原生垂直选项卡完全隐藏时，展开宽度不正确的问题。
- 修复同时启用 `uc.flex.disable-native-vertical-tabs-autohide` 和 `uc.flex.fully-hide-sidebery` 时，原生垂直选项卡无法展开的问题。
- 废弃 `uc.flex.disable-native-vertical-tabs-autohide` 选项。现在使用 `uc.flex.disable-sidebery-autohide` 可统一控制 Sidebery 和原生垂直选项卡是否保持展开。

**v3.4.0**
- 修复使用快捷键切换完全隐藏 Sidebery 时，鼠标触发区域的宽度无法按 `--uc-hover-sidebar-trigger-width` 自定义设置生效的问题。
- 重要更新：FlexFox 现已支持完全隐藏 **原生垂直选项卡**。
  现有选项 `uc.flex.fully-hide-sidebery` 和快捷键 `Hide Sidebery` 除了可以隐藏 Sidebery，也同样适用于 Firefox 自带的垂直选项卡。此外，进入全屏模式（<kbd>F11</kbd>）时也会自动隐藏原生垂直选项卡。
  在窗口未最大化时，`--uc-hover-sidebar-trigger-width` 除了控制 Sidebery 的触发宽度，也用于原生垂直选项卡的触发区域。至此，所有适用于 Sidebery 的相关设置（如显示/隐藏速度）也会同步应用于原生垂直选项卡，实现一致的行为体验。

<a href="#updates-top-3.4">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.3"></a>
<details>
<summary>📦 <b>v3.3.x 更新记录</b></summary>

**v3.3.5**
- 修复了 Firefox v140+ 中菜单图标出现多余空白的问题。

**v3.3.4**
- 当侧边栏按钮不在导航栏的首位或末位时，其大小将恢复为正常工具栏按钮的尺寸，不再放大。
- 为了配合彩色书签文件夹的视觉效果，更新了“列出所有标签页”按钮的图标。设置 `uc.flex.revert-to-original-sidebar-icon` 为 `true` 可恢复为 Firefox 默认图标。

**v3.3.3**
- 修复了原生垂直选项卡模式下圆角显示异常的问题。

**v3.3.2**
- 原生水平标签页模式下，现在 Header Stripe 也支持渐变色显示。（顺带一提，你可以通过修改 `--uc-gradient-highlight` 变量来自定义渐变的颜色。）
- 修复了在水平标签页模式中，当侧边栏按钮位于最右侧时，会与窗口控制按钮重叠的问题。
- 当书签项目是导航栏的第二个元素时，如果没有显式设置 `uc.flex.disable-nav-bar-first-item-right-padding` 为 false，就会始终添加左侧间距。
- 在 Sidebery 未启用时，恢复了 Firefox 原生的垂直选项卡与内容区域的圆角样式。若要改为直角，可将 **原生选项** `sidebar.revamp.round-content-area` 设置为 false。
- 修复了菜单图标显示错误图像的问题。

**v3.3.1**
- 新增快捷键，用于隐藏所有顶部工具栏和 Sidebery。

**v3.3.0**
- 修复了在启用 `expand-on-hover` 并同时使用 `uc.flex.fully-hide-sidebery` 或处于全屏模式时，Sidebery 无法展开的问题。
- 修复了侧边栏按钮位于屏幕最右侧时显示位置不正确的问题。

**v3.2.8**
- 移除 `uc.flex.add-bookmarks-left-margin` 选项。现在在使用原生垂直选项卡或 Sidebery 时，FlexFox 会自动在导航栏第一个项目后添加空隙，以便和垂直选项卡对齐，整体视觉上更整洁。这项功能会自动适配，在全屏或垂直选项卡隐藏时自动停用。
- 新增选项 `uc.flex.disable-nav-bar-first-item-right-padding`，可关闭上述自动添加空隙的行为。
- 侧栏切换按钮图标现在替换为 FlexFox 的 logo。虽然默认位于导航栏最左侧，但用户仍可通过 Firefox 的“自定义工具栏”自由调整位置。若侧栏设在右侧，Firefox 会默认将此图标移至导航栏最右端，但 FlexFox 会将它进一步移至整个窗口的最右边（位于菜单按钮和窗口控制按钮的右边），实现与右侧垂直选项卡的对齐效果。
- 新增选项 `uc.flex.revert-to-original-sidebar-icon`，可将图标恢复为 Firefox 默认样式。
- 新增选项 `uc.flex.revert-to-original-bookmark-star-icon`，将地址栏的书签星星图标恢复为 Firefox 原始的五角星图标（FlexFox 默认为心形图标）。
- 实验功能：新增 `uc.flex.enable-gradient-highlight` 选项，将 FlexFox logo、侧栏彩带、书签图标改为渐变色。此选项为数值类型，设为 `0` 关闭，`1` 开启。目前仅提供一组渐变色，未来会支持更多区域和样式，通过设置 1\~X 进行切换。

**v3.2.7**  
- 新增选项 `uc.flex.disable-menu-icons`，允许用户停用菜单图示。  

**v3.2.6**
- 修正了一个图标的尺寸。

**v3.2.5**  
- 补充了部分菜单缺失的图标。  

**v3.2.4**  
- 当你在侧边栏设置中启用 **“悬停时展开侧栏”** 时，FlexFox 会停用其改进的垂直选项卡自动折叠机制，改为采用 Firefox 原生的行为。在这种模式下，Sidebery 也可以通过快捷键 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> 或侧边栏开关按钮，切换**自动折叠**和**保持展开**两种状态。  
- 此外，Sidebery 在保持展开状态时，悬停时的动画效果可能会导致界面轻微抖动。为了改善视觉稳定性，现在可以使用新选项 `uc.flex.disable-sidebery-hover-animations` 来关闭这些动画。不过，关闭动画后，在折叠状态下的显示效果可能不如默认状态整洁。  

**v3.2.3**  
- 继续修复在使用 Firefox 原生垂直选项卡的“悬停时展开侧栏”模式下出现的显示问题。  

**v3.2.2**  
- 修复使用 Firefox 原生垂直选项卡的“悬停时展开”模式时出现的各种显示问题。  

**v3.2.1**  
- 修复原生垂直选项卡展开时被侧栏遮挡的问题。  

**v3.2.0**  
- 修复侧栏切换按钮在悬停时背景消失的问题。  
- 完全支持 Firefox v138 的原生垂直选项卡“悬停时展开侧栏”模式。  
  启用该设置后，FlexFox 的自动折叠功能将被关闭，改为使用 Firefox 原生的自动折叠行为。  
  在该模式下，垂直选项卡的宽度可以自由调整。  

<a href="#updates-top-3.3">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.1"></a>
<details>
<summary>📦 <b>v3.1.x 更新记录</b></summary>

**v3.1.9**  
- 修复启用主题时侧边栏切换按钮消失的问题。  
- 修复禁用 Sidebery 自动隐藏功能后，书签工具栏和导航栏未正确偏移的问题。  

**v3.1.8**  
- Nightly v140 开始，在扩展面板窗口中也会显示侧边栏表头（sidebar-panel-header），影响了 Sidebery 的排版。本次更新移除了这一表头，恢复紧凑布局。  
- 调整了导航栏与垂直选项卡之间的对齐方式。 

**v3.1.7**  
- 修复了原生垂直选项卡展开时动画延迟的问题，现在文字标签的显示时机与选项卡宽度的变化同步。  
- 优化了 PowerShell 安装脚本中的下载大小预估，使其更接近实际文件大小。  

**v3.1.6**
- 用户现在可以在 `content` 文件夹中创建 `uc-custom-content.css` 文件，用于定义网页内容的自定义样式。该文件会在 `userContent.css` 的最后被导入，因此能覆盖之前的样式。此外，它并不包含在 FlexFox 项目本体中，所以在更新 FlexFox 时不会被覆盖，内容会被完整保留。
- 重新调整了项目的文件结构，以简化通过 Git 克隆方式进行更新的流程。这一改动也为未来即将推出的安装与更新脚本做好了准备。

**v3.1.5**  
- 在启用新版侧边栏时减少了不必要的样式规则应用。 
- 修复了旧版侧边栏中，鼠标悬停在切换器菜单上时导致侧边栏折叠的问题。  
_注：这个 Bug 已经存在多年，由于影响较小且修复它会带来一些性能损耗，因此之前一直没有处理。现在 FlexFox 已经完全迁移到新版侧边栏，这次修复也为旧版划下一个完美的句号。_

**v3.1.4**  
- 微调了查找栏的显示位置。

**v3.1.3**  
- 修复了当查找栏位于右下角时，无法显示匹配结果数量的问题。

**v3.1.2**

- Findbar（查找栏）的默认位置从“上方中央偏左”更改为“右上角”。添加字符串类型的选项 `uc.flex.findbar-position`：
  - 设置为 `"top-center-left"` 或 `"0"` 时，Findbar 将显示在之前的默认位置（上方中央偏左）。
  - 设置为 `"top-right"` 或 `"1"` 时，将显示在新的默认位置（右上角）。
  - 设置为 `"bottom-right"` 或 `"2"` 时，将回到 Firefox 原本的默认位置（右下角）。
- 移除了 `--uc-findbar-top` 变量，Findbar 位置现在通过 `--uc-findbar-x-position` 和 `--uc-findbar-y-position` 两个变量进行控制，用户可以自由调整位置。
- 移除了侧边栏最小宽度的硬编码限制，最小宽度现在完全由用户自定义变量 `--uc-sidebar-width` 控制。

**v3.1.1**

- 将 Sidebery 折叠/展开的默认动画类型改为 `ease-in-out`，与 Firefox 原生垂直选项卡的效果一致（之前 Sidebery 使用的是 `linear`）。用户可以在 `uc-user-settings.css` 中通过设置 `--uc-autohide-transition-type` 变量自定义动画效果。
- 现在 Firefox 原生垂直选项卡的动画类型也可以通过 `--uc-autohide-transition-type` 变量进行修改。
- 修复了在未最大化窗口状态下启用新版侧边栏并开启 `uc.flex.fully-hide-sidebery` 选项时，窗口边缘出现多余空白并导致 Sidebery 高度显示异常的问题。

随着本次更新完成了对原生垂直选项卡与 `uc.flex.fully-hide-sidebery` 的兼容性处理，FlexFox v3.1.1 已实现与旧版水平选项卡模式完全一致的功能，用户可以无缝迁移使用。

**v3.1.0**
- 刷新了 `uc-variables.css` 的结构。常用且可自定义的变量现在集中放在文件开头，并配有清淅的说明。
- 重构了 FlexFox 对工具栏背景颜色的覆盖逻辑。此次更新应彻底修复在启用主题时背景图错位、透明度异常，以及窗口非激活状态下显示不正确的问题。
- 优化了垂直选项卡在展开和折叠时的动画流畅度。
- 调整了导航栏的位置，使其按钮更好地与垂直选项卡对齐。
- 切换 `uc.flex.allow-addons-to-change-toolbar-color` 时不再导致侧边栏上下晃动。

<a href="#updates-top-3.1">🔝 返回本段顶部</a>
</details>

<a id="updates-top-3.0"></a>
<details>
<summary>📦 <b>v3.0.x 更新记录</b></summary>

**v3.0.7**
- 修复在使用 Firefox 原生标签页（包括水平和垂直选项）时，当前激活标签页背景高亮显示异常的问题。  
- 修复在启用菜单栏并将书签栏设置为自动隐藏的情况下，主题背景图在导航栏与书签栏之间出现错位的问题。  
- 修复 Firefox 窗口处于非活动状态时，菜单栏的背景颜色未能正确变化的问题。

**3.0.6**
- 将多个引入的样式更新为最新版本。  
  - 为查找栏失去焦点后自动关闭添加了动画效果。  
  - 优化了在打开面板时导航栏保持显示的行为。  
- 为避免潜在错误和调试困难，修正了一处不符合标准的语法写法。

**v3.0.5**  
- 修复启用 `uc.flex.allow-addons-to-change-toolbar-color` 时，侧边栏彩带位置偏移的问题。

**v3.0.4**  
- 修复了一个打字错误。  
- 修复了在启用新版侧边栏的 `隐藏标签页和侧栏` 选项时，书签工具栏的水平偏移问题。

**v3.0.3**  
- 修复启用 `uc.flex.fully-hide-sidebery` 或处于全屏模式时，侧边栏彩带无法展开的问题，同时也修复了在相同条件下彩带与 Sidebery 动画不同步的问题。  
- 修复主题颜色问题，解决菜单栏背景色与下方导航工具栏不一致的情况。

**v3.0.2**  
- 修复了新版侧边栏放在右侧时展开与折叠的动画效果问题。  
- 现在原生垂直选项卡使用与 Sidebery 相同的展开/折叠速度。你可以使用 `uc.flex.sidebery-fast-hover-expand` 或 `uc.flex.sidebery-slow-hover-expand` 选项来加快或减慢速度，或者直接修改 `--uc-autohide-*` 和 `--uc-hover-*` 变量，设定你喜欢的动画速度。

**v3.0.1**
- 修复同时启用 `uc.flex.disable-bookmarks-autohide` 和新版侧边栏时，侧边栏彩带位置显示错误的问题。  
- 修复同时启用 `uc.flex.disable-sidebery-autohide` 和新版侧边栏时，侧边栏彩带宽度显示异常的问题。

**v3.0.0**
- 将 Firefox 原生垂直选项卡与 Sidebery 整合。  
  - 当 Sidebery 启用时，原生垂直选项卡会自动隐藏。新版侧边栏会折叠为 Sidebery 顶部的一条细长彩色条带。将鼠标悬停在彩带上可以显示侧边栏工具按钮。  
  - 当 Sidebery 被禁用（例如启用其他侧边栏工具或扩展）时，则会显示原生垂直选项卡。  
  - 使用 F1 键快速切换 Sidebery 时，由于 Sidebery 与原生垂直选项卡共享相同的宽度与布局，界面切换看起来非常流畅自然。  
  - 支持自动适配左右两侧的侧边栏布局，可根据 UI 位置灵活调整。  
- 添加数值选项 `uc.flex.max-visible-vertical-pinned-tabs`（可设范围：4–6）。此选项用于控制原生垂直选项卡面板中，每一列在垂直方向上最多可显示的钉选标签页数量。默认值为 4。若垂直排列的钉选标签页超过此值，将出现滚动条。

> [!IMPORTANT]
> 原生垂直选项卡支持自动折叠和鼠标悬停展开。可通过`展开侧边栏`按钮（Alt+Ctrl+Z）启用该功能。 
> <details>
> <summary>🖼️ <b>原生垂直选项卡自动折叠效果示例</b></summary>
> <p>原生垂直选项卡展开，<code>uc.flex.show-pin-tabs-separator-in-expanded-state</code> 为 false</p>
> <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/vertical-tabs-expanded.webp" alt="vertical-tabs-expanded" width="50%" />
> <p>原生垂直选项卡折叠，<code>uc.flex.show-pin-tabs-separator-in-expanded-state</code> 为 false</p>
> <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/vertical-tabs-collapsed.webp" alt="vertical-tabs-collapsed" width="50%" />
> </details>  

> [!TIP]
> **用户现在可以在 `components` 文件夹中创建 `uc-user-settings.css` 文件，以自定义 FlexFox 的样式。该文件会在 FlexFox 之后加载，并覆盖其样式，因此即使将来更新，用户的自定义修改也会保留。**  
> **详细步骤请参见：[User-Customizable Styles (`uc-user-settings.css`)](https://github.com/yuuqilin/FlexFox?tab=readme-ov-file#-user-customizable-styles-uc-user-settingscss)**

<a href="#updates-top-3.0">🔝 返回本段顶部</a>
</details>

<a id="updates-top-2.0"></a>
<details>
<summary>📦 <b>v2.x.x 更新记录</b></summary>

**v2.1.2**  
- 修复了在启用原生垂直选项卡并将 `uc.flex.disable-bookmarks-autohide` 设为 true 时，书签栏出现偏移的问题。  
- 修复了全屏模式下地址栏过渡动画延迟的问题。  

**v2.1.1**  
- 修复了 Firefox v137 中原生垂直选项卡背景变成透明的问题。  
- 添加 `uc.flex.disable-native-vertical-tabs-autohide` 选项，设为 true 时可关闭自动折叠原生垂直选项卡的功能。 

**v2.1.0**  
- 原生垂直选项卡支持自动折叠和鼠标悬停展开。可通过`展开侧边栏`按钮（Alt+Ctrl+Z）启用该功能。  
- 添加选项 `uc.flex.show-pin-tabs-separator-in-expanded-state`，可在使用原生垂直选项卡时，为固定标签页面板显示分隔线。  
- 修复启用原生垂直选项卡时无法应用主题，以及自动隐藏书签栏时主题背景图损坏的问题。  
- **现在用户可以在 `components` 文件夹中创建 `uc-user-settings.css`，用于自定义 FlexFox 的样式。该文件在 FlexFox 之后加载，因此即使 FlexFox 更新，也不会影响用户的自定义修改。**  
- 原生垂直选项卡与 Sidebery 尚未整合，当前只能二选一使用。  

侧边栏工具按钮的设计借鉴了 @Godiesc 的 [firefox-gx](https://github.com/Godiesc/firefox-gx)。感谢 @Godiesc 提供了这样出色的实现。  

**v2.0.3**  
- 添加了 `sidebar-positionend` 属性，以兼容 Firefox v138+，并对新版侧边栏的宽度做了轻微调整。  

**v2.0.2**  
- 更新 `@media` 规则以兼容 Firefox v137+。  

**v2.0.1**  
- 窗口未最大化时，在顶部添加了1px的边框。  
- 清理样式，移除了不必要的规则和注释。  

**v2.0.0**:  
- 核心功能完全重写，速度比旧版提升28倍。  
   - 启动后首次打开右键菜单的时间为13ms，与Firefox原生主题完全一致。  
   - 在205个标签页的情况下，打开“列出所有标签页”菜单的时间为26ms，也与原生主题无差异。  
   - 换句话说，经过重写后，v2.0.0对Firefox的性能几乎完全没有影响。  
- 修复了Nightly (v135)的地址栏和原生垂直标签页的显示问题。 

<details>
<summary>🖼️ <b>新功能的展示效果</b></summary>
<p>启用深色主题和<code>uc.flex.disable-sidebery-autohide</code>的新FlexFox：</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/disable-sidebery-autohide.webp" alt="disable-sidebery-autohide" width="98%" />
<p>与<code>uc.flex.fully-hide-toolbox</code>结合使用的效果：</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/disable-sidebery-autohide-with-fully-hide-toolbox.webp" alt="disable-sidebery-autohide-with-fully-hide-toolbox" width="98%" />
</details>

<a href="#updates-top-2.0">🔝 返回本段顶部</a>
</details>

<a id="updates-top-1.0"></a>
<details>
<summary>📦 <b>v1.x.x 更新记录</b></summary>

**v1.1.1**:
- 修正了应用主题时查找栏背景颜色显示异常的问题。

**v1.1.0**:
- 修复启用主题背景图时，悬停展开书签工具栏时背景图断裂的问题。
- 调整了缩放级别文本的亮度。
- 修正了 Nightly (v135) 版本中窗口控制按钮位置的问题，解决了 `tabsintitlebar` 被弃用后与 `customtitlebar` 的兼容性问题。
- 添加选项 `uc.flex.disable-sidebery-autohide`，可停用 Sidebery 自动折叠。

> [!IMPORTANT]  
> 在导入 v1.1.0 版的 `sidebery-styles.json` 之前，请先清除旧版样式。打开 Sidebery 设置（齿轮图标）> `Styles editor` > 将 `Sidebar` 和 `Group page` 两个页面下的样式全部清除后，再导入新版样式。  
> 导入 `sidebery-settings.json` 时可能会导致面板数据丢失，请务必先使用快照功能备份面板数据。

**v1.0.4**:
- 当网页缩放比例不是默认值时，固定显示缩放比例图标。
- 当网页已加书签时，固定显示书签星标图标。  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/urlbar-star-light.webp" alt="urlbar-star-light" width="380" />  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/urlbar-star-dark.webp" alt="urlbar-star-dar" width="380" />

**v1.0.3**:
- 优化了开启 `uc.flex.allow-addons-to-change-toolbar-color` 选项时的性能，相较于v1.0.2速度提升了1.4倍。

**v1.0.2**:
- 改善地址栏切换器和图标的显示效果。
- 添加选项 `uc.flex.allow-addons-to-change-toolbar-color`，允许主题和扩展修改工具栏背景图片和颜色。  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/allow-addons-to-change-toolbar-color.webp" alt="allow-addons-to-change-toolbar-color" width="98%" />

**v1.0.1**:  
- 修复了URL栏追踪保护图标无法隐藏的问题。
- 添加了`uc-pdf.js.css`。
- 添加了LICENSE文件。

**v1.0.0**:
- 性能大幅提升，相比之前的版本运行速度提高了 **100 倍**。打开右键菜单的延迟仅增加 **16ms**，与默认界面几乎无异。

> [!IMPORTANT]
> 如果您在 Firefox v133 之前的版本使用过 FlexFox，更新前请重置设置：在 `about:config` 中搜索 `uc.flex.` 并删除所有相关条目。

<a href="#updates-top-1.0">🔝 返回本段顶部</a>
</details>