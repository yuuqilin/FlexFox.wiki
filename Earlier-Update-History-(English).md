# 🗂 Archived Update History

This page contains update logs from earlier versions of FlexFox.  
For the latest changes, see the main README.

<a id="updates-top-6.5"></a>
<details>
<summary>📦 <b>Updates in v6.5.x</b></summary>

** v6.5.7**

* Added support for Sidebery’s vertical navigation bar layout.
  * FlexFox now provides dedicated styling for the vertical layout, fixing issues such as misaligned icons and clipped pinned tabs.
  * To enable it, open **Sidebery Settings** (gear icon) > **Navigation bar** > **Layout** > **Vertical**.
  * You may also want to enable `uc.flex.increase-sidebery-expanded-width`. The vertical navigation bar uses 44px of the expanded sidebar width, leaving less room for tab titles and pinned tabs. For example, a five-column pinned-tab layout may be reduced to four columns. This option increases the expanded width so the tab area can retain approximately the same usable width as before.  
  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/FlexFox/assets/sidebery-navbar-dark.webp" width="31%">&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/yuuqilin/media-assets/FlexFox/assets/sidebery-navbar-light.webp" width="31%">  
* Fixed the bookmark star icon disappearing when `uc.flex.style-urlbar = 4`.
* Fixed the bookmarks toolbar and Sidebery failing to expand when `browser.nova.enabled` was enabled.
  * Nova UI is still under development and may change at any time. FlexFox does not currently support Nova UI; this fix only preserves basic functionality.
* Fixed the distorted `window.svg` icon caused by changes in Firefox Beta v153. [Bug 2032240](https://bugzilla.mozilla.org/show_bug.cgi?id=2032240)
* Fixed multiple layout issues caused by changes in Firefox Nightly v154. [Bug 2046942](https://bugzilla.mozilla.org/show_bug.cgi?id=2046942)

## **v6.5.6**

### Updated

* Improved Sidebery behavior and visual consistency.

  * Improved the smoothness of Sidebery expand and collapse animations while reducing layout cost.
  * Fixed the search box bounce during expand and collapse animations, and aligned its width with the tab list below.
  * Refined Split View support so only the web content area adjacent to Sidebery uses squared corners. The other split view pane now keeps rounded corners on all sides.
  * Adjusted the close button and tree branch expand button positions when `uc.flex.sidebery-allow-resizable-width` is enabled in collapsed mode, reducing accidental clicks near tab icons.
  * Fixed the tab panel in the navigation bar not expanding correctly in collapsed mode when `uc.flex.sidebery-allow-resizable-width` is enabled.
  * Restored the missing top and side margins in Sidebery’s panel settings dialog when rounded web content margins are enabled.

* Improved `uc.flex.enable-rounded-web-content` by synchronizing the bottom margin of sidebar panels with the web content area, keeping both areas visually aligned.

### Changed

* Native vertical tabs no longer show the resize splitter while collapsed. The splitter is now shown only when the sidebar is expanded, keeping the collapsed layout cleaner.

### Fixed

* Fixed a regression introduced in v6.5.0 where pinned tabs could not wrap automatically when `uc.flex.sidebery-allow-resizable-width` and `Lock Sidebery` were enabled at the same time.

* Fixed a regression introduced in v6.5.3 where the Sidebery new tab button showed shadow overflow on both sides.

* Fixed PDF toolbar auto-hide being broken by changes in Firefox Beta v153. [Bug 2045670](https://bugzilla.mozilla.org/show_bug.cgi?id=2045670)

* Fixed the distorted `view-opentabs.svg` icon caused by changes in Firefox Beta v153. [Bug 2032258](https://bugzilla.mozilla.org/show_bug.cgi?id=2032258)

* Fixed tab jitter when Sidebery expands, caused by changes in Firefox Nightly v154. [Bug 2048146](https://bugzilla.mozilla.org/show_bug.cgi?id=2048146)

* Added an icon for the new “Edit PDF...” item in the App Menu introduced in Firefox Nightly v154. [Bug 2047915](https://bugzilla.mozilla.org/show_bug.cgi?id=2047915)

## **v6.5.5**

![Preview: about:config preference descriptions](https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/about-config-preference-descriptions.webp)

### New

- Improved the `about:config` experience.
  - Centered the FlexFox version entry and made the version number easier to identify.
  - Added short descriptions next to the FlexFox preference list.
  - Preference descriptions are aligned with the full `uc.flex` list. To keep them matched, import `user.js` or manually add all FlexFox preferences.

- Reworked the PowerShell installer.
  - The installer is now `scripts/install-flexfox.ps1`.
  - It detects the installed FlexFox version and downloads the latest release only when needed.
  - Added SHA-256 verification for downloaded packages.
  - Added an interactive menu for selecting a Firefox profile or entering a custom profile path.
  - Added command-line options for unattended installation: use `-ProfilePath 'path'` to specify the profile path and `-Silent` to run without prompts.
  - See [PowerShell Script](https://github.com/yuuqilin/FlexFox#-powershell-script) for details.

- Updated the Git Pull automation scripts.
  - Added an interactive menu for selecting a Firefox profile or entering a custom working directory.
  - Added command-line options for unattended updates: use `-ProfilePath 'path'` to specify the working directory and `-Silent` to run without prompts.
  - Improved handling of user-modified files and Git conflicts.
  - See [Git Pull](https://github.com/yuuqilin/FlexFox#-git-pull) for details.

### Breaking

- Changed `uc.flex.show-flexfox-version-info-in-about-config` from a Boolean preference to a Number preference.
  - `0`: Hide FlexFox version information.
  - `1`: Show version information only.
  - `2`: Show version information and preference descriptions. This is the default.
  - Delete the old preference, then create a new preference with the same name and select Number as the type.

### Updated

- Moved `user.js` from the `scripts` folder to the root folder to simplify installation.

### Removed

- Removed `deploy-userchrome.ps1` from the root folder.

**v6.5.4**

* Fixed cramped spacing around the URL bar zoom indicator when centered URL bar text is enabled.
* Removed obsolete legacy Sidebery style files from the project to avoid confusion with the current setup process.
* Reworked the documentation with a more focused README, clearer preference references, and practical usage guides.

**v6.5.3**

* Improved address bar button sizes and spacing for a cleaner, more aligned layout.
* Fixed misaligned address bar buttons caused by changes in Nightly v153. ([Bug 2039721](https://bugzilla.mozilla.org/show_bug.cgi?id=2039721))
* Fixed a Nightly v153 compatibility issue that completely broke FlexFox styles when using native vertical tabs. ([Bug 1904860](https://bugzilla.mozilla.org/show_bug.cgi?id=1904860))
* Fixed a v6.0.7 regression where expanding the Sidebar Stripe caused its background to turn transparent in horizontal tab mode.
* Fixed a v6.5.0 regression where icons turned grayscale when `uc.flex.style-sidebar-button = 3` was applied in horizontal tab mode.
* Fixed duplicated and broken tree guide lines in Sidebery.
* Fixed an issue where legacy styles left in the Sidebery Styles editor prevented the `uc.flex.sidebery-disable-icon-scaling` option from working correctly.
Although v6 remains compatible with legacy styles injected into the Sidebery Styles editor, clearing them is strongly recommended to avoid future conflicts, reduce duplicate style processing, and improve performance.
Go to **Sidebery Navigation bar → Settings (gear icon) → Styles editor**, then delete all legacy styles in the **Sidebar** and **Group Page** tabs.
For more details regarding v6 breaking changes, please refer to the v6.0.0 release notes:
https://github.com/yuuqilin/FlexFox/releases/tag/v6.0.0

**v6.5.2**

* Added collapsed mode layout support for Native Vertical Tabs. Collapsed mode can be toggled using the Sidebar Button (the icon turns grayscale and the sidebar remains collapsed).
* Added a new preference: `uc.flex.sidebery-disable-icon-scaling`. Set it to `true` to disable icon scaling for Sidebery pinned tabs and tab panels.
* Removed the extra indentation applied to Sidebery top-level tabs when expanded. (#35)
* Fixed an issue where Sidebery top-level tabs could display duplicate tree guide lines. (#35)
* Fixed Sidebar Button icon alignment and spacing issues on macOS. (#35)

**v6.5.1**

* Fixed an issue introduced in Beta v152 where bookmark menu blur effects disappeared and panel border colors could bleed outside the panel. ([Bug 2017979](https://bugzilla.mozilla.org/show_bug.cgi?id=2017979))
* Adjusted the Sidebar Button position on macOS. (#35)

**Credits**

The following credits were omitted from the original v6.5 release notes and are provided here for anyone looking for the themes, wallpapers, software, or music featured in the **🎬 Feature Showcase Video**.

**Firefox Themes**

* Animated│Geometric Hexagon

  * https://addons.mozilla.org/firefox/addon/animated-geometric-hexagon

* Black Rain (Animated) Night Edition

  * https://addons.mozilla.org/firefox/addon/blk-r-animated-night-edition

**Animated Wallpaper Software**

* Lively Wallpaper

  * https://github.com/rocksdanister/lively

**Static Wallpaper**

* Opera GX

  * https://www.opera.com/gx

**Animated Wallpaper**

* Summer Village Coastal Live Wallpaper

  * https://moewalls.com/lifestyle/summer-village-coastal-live-wallpaper

**Background Music**

* Malmen, Joule - "Tomorrow Without You" (XM, 2009) [Oscilloscope Visualization]

  * https://www.youtube.com/watch?v=5kwlIAVPYmg

## 🦊 v6.5.0 Series – Major Feature Update

### 🎬 Feature Showcase Video

Watch the v6.5 feature showcase:

https://github.com/user-attachments/assets/64be5a0e-f97e-4257-aac8-63245791d07b

For better video quality, watch on YouTube:

[YouTube Link](https://www.youtube.com/watch?v=lhf1mpXDIOM)

### 🧊 Improved: Mica Backdrop Works with All Themes

* Added `uc.flex.browser-mica-force-enabled-on-all-themes`:

  * By default, Firefox only enables the Mica backdrop when the theme is set to `System theme — auto`.
  * This option allows Mica to work with any Firefox theme.
  * It decouples the Mica backdrop from the Windows light/dark theme setting, allowing Mica to match the active Firefox theme instead.
  * Requires the native Firefox preference `widget.windows.mica` to be enabled.

### 🖼️ Improved: Animated Wallpaper Support

* Expanded `uc.flex.browser-wallpaper-enabled`:

  * Wallpapers now support multiple image formats, including animated images.
  * JPG / WebP / PNG / APNG / AVIF / GIF / Animated WebP:

    * Rename the file to `main-image-*.jpg`, where `*` corresponds to index `1-9`.
    * The file extension must always remain `.jpg`.
    * Place the file in `../icons/wallpaper/`.
  * SVG:

    * Rename the file to `main-image-*.svg`.
    * The file extension must be `.svg`.
    * Requires `uc.flex.browser-wallpaper-svg-enabled` to be enabled.
  * Animated wallpaper resources can be downloaded from [Motion Backgrounds](https://motionbgs.com/).
  * MP4 videos can be converted into animated WebP images using [FFmpeg](https://ffmpeg.org/) or [ScreenToGif](https://github.com/NickeManarin/ScreenToGif/).
  * Wallpapers use an acrylic blur effect by default to mimic the Mica appearance.
  * To display wallpapers without blur, enable `uc.flex.browser-wallpaper-acrylic-disabled`.

### 🖼️ Improved: Use the Current Theme Background as Wallpaper

* Expanded `uc.flex.browser-wallpaper-index`:

  * The value range has been expanded from `1-9` to `0-9`.
  * The default value is now `0`.
  * Setting the value to `0` uses the current Firefox theme background as the browser wallpaper.
  * Values `1-9` continue to use custom wallpapers while preserving the active theme colors.

* Added `uc.flex.browser-wallpaper-align-horizontal`:

  * Controls horizontal alignment when wallpapers are cropped to fit the browser window.
  * String values:

    * `'auto'` or `'0'` = Automatic (default)
    * `'left'` or `'1'` = Align left
    * `'center'` or `'2'` = Center
    * `'right'` or `'3'` = Align right

### 👁️ Improved: Lightweight Fix for Transparent Pages

* Added the `Solid Page` shortcut and toolbar button:

  * Displaying Mica or wallpapers inside the sidebar and web content area requires enabling `browser.tabs.allow_transparent_browser`.
  * Some websites become fully transparent when this preference is enabled, making content difficult to read.
  * This limitation has historically reduced the practicality of Mica and wallpaper features for daily browsing.
  * [UltimaDark](https://addons.mozilla.org/firefox/addon/ultimadark/) or [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) can solve this issue.
  * However, these extensions may impact page loading performance.
  * v6.5 introduces a lightweight built-in solution called `Solid Page`.
  * It does not support per-site settings, but provides an instant toggle for applying a solid page background.
  * The feature has virtually no performance impact.
  * To use it, install [UserChrome Toggle Extended](https://addons.mozilla.org/firefox/addon/userchrome-toggle-extended/) and configure it using the image below.
  * Remember to click `Apply changes` in the upper-left corner for the configuration to take effect.
  * The default shortcut is <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>6</kbd> and can be customized through **Manage Extension Shortcuts** in the gear button menu.

    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/userchrome-toggle-extended-solid-page.webp" alt="userchrome-toggle-extended-solid-page.webp" width="50%" />  

* Added `uc.flex.browser-solid-page-color-scheme`:

  * Controls the color scheme used by `Solid Page`.
  * Values:

    * `0` = Force dark
    * `1` = Force light (default)
    * `2` = Follow Firefox's 'Website appearance' setting

### 📄 Improved: More Pages Support Mica and Wallpapers

* All built-in `about:` pages now support Mica backdrops and wallpapers.
* A complete list can be viewed from `about:about`.
* Added support for Sidebery Group Pages.

### 🛠️ Fixed

* Fixed missing traffic-light window controls on macOS. (#35)
* Fixed sidebar button styling issues on macOS.
* Fixed horizontal tabs not expanding correctly on macOS.
* Fixed multiple cases where toolbar and sidebar expansion backgrounds became transparent.
* Fixed several layout issues when the bookmark toolbar display mode was not set to `Always Show`.
* Fixed multiple layout issues when using horizontal tabs together with the revamped sidebar.
* Fixed a regression introduced in v6.0.7 that broke URL bar button styling on Firefox ESR 140.
* Fixed sidebar button styling issues caused by Firefox Beta 152 changes. [Bug 2028947](https://bugzilla.mozilla.org/show_bug.cgi?id=2028947)
* Fixed `about:` page styling issues caused by Firefox Nightly 153 changes. [Bug 1987439](https://bugzilla.mozilla.org/show_bug.cgi?id=1987439)

### ⚡ Optimized

* Refactored a large amount of code to reduce complexity and improve maintainability.
* However, there are no noticeable performance improvements.

<a href="#updates-top-6.5">🔝 Back to top of this section</a>
</details>

<a id="updates-top-6.0"></a>
<details>
<summary>📦 <b>Updates in v6.0.x</b></summary>

**v6.0.8**

- Fixed an issue introduced in v150 that broke the Custom Wallpaper feature. [Bug 2005854](https://bugzilla.mozilla.org/show_bug.cgi?id=2005854)
- Fixed a misaligned bookmarks toolbar background image when both `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar = 3` and `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs = 1` are enabled.
- Updated the styling for the New Tab page and the Add-ons Manager.
- Added an icon for a context menu item.

**v6.0.7**

- Fixed an issue introduced in v149 where the "prevent white background flashing while tabs are loading" feature stopped working. [Bug 2027798](https://bugzilla.mozilla.org/show_bug.cgi?id=2027798)
- Fixed an issue introduced in v150 where the navigation bar lost the theme background image when expanded in horizontal tabs mode. [Bug 1952602](https://bugzilla.mozilla.org/show_bug.cgi?id=1952602)
- Fixed an issue introduced in v151 that broke the styling of the Search Mode Switcher. [Bug 1998985](https://bugzilla.mozilla.org/show_bug.cgi?id=1998985)
- Fixed an issue introduced in v151 that broke the styling of the URL bar. [Bug 2008598](https://bugzilla.mozilla.org/show_bug.cgi?id=2008598)
- Fixed an issue introduced in v151 where the `uc.flex.menu-item-spacing` option and panel styling no longer worked. [Bug 2019097](https://bugzilla.mozilla.org/show_bug.cgi?id=2019097)
- Fixed an issue introduced in v152 where Findbar buttons no longer showed hover highlights. [Bug 2017970](https://bugzilla.mozilla.org/show_bug.cgi?id=2017970)
- Fixed an issue introduced in v152 where the tab hover background transition animation no longer worked. [Bug 2023619](https://bugzilla.mozilla.org/show_bug.cgi?id=2023619)
- Fixed issues introduced in Nightly v152 where toolbar background colors disappeared and theme background images became misaligned. [Bug 2034495](https://bugzilla.mozilla.org/show_bug.cgi?id=2034495)
- Fixed a misaligned bottom outline when the bookmarks toolbar is expanded in horizontal tabs mode.
- Fixed a misaligned bookmarks toolbar background image when `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar = 3`.
- Added icons for several new menu items introduced in recent Firefox versions.

**v6.0.6**

- Improvement: When applying a web content outline (`uc.flex.style-web-content-outline = 2`), the expanded auto-hidden Bookmarks Toolbar no longer covers the top border.
- Fixes:
  - Native vertical tabs could not expand. (Nightly v150, [Bug 2013773](https://bugzilla.mozilla.org/show_bug.cgi?id=2013773))
  - Context menu icons were not tinted by `uc.flex.style-sidebar-stripe-color`. (Beta v149, [Bug 2012180](https://bugzilla.mozilla.org/show_bug.cgi?id=2012180))
  - Restored the Find in Page checkboxes in Split View. (Release v147, [Bug 1987142](https://bugzilla.mozilla.org/show_bug.cgi?id=1987142))
- Temporary mitigation: Web content cannot be fully rounded when `uc.flex.enable-rounded-web-content` is enabled.

**v6.0.5**

* Fixed a regression introduced by Firefox v148 changes that caused the New Tab page search box styling to stop working. ([Bug 2002027](https://bugzilla.mozilla.org/show_bug.cgi?id=2002027))
* Adjusted the text centering calculation in the address bar when `uc.flex.style-urlbar-center-text` is enabled.

## v6.0.4

### ✨ New (Native Vertical Tabs and Sidebery only)

![Image](https://github.com/user-attachments/assets/596ef515-6d39-4a00-a7eb-c7e60c13f68d)

* Added a new option `uc.flex.style-tab-items-add-hover-trail` (Boolean):

  * Controls the trailing effect when hovering over tabs. 
  * Previously, this effect was only active when `uc.flex.style-tab-items = 2`.
  * Now, the effect can be independently enabled or disabled for any tab style.
  * Enabled by default. Set to `false` to disable it.

**v6.0.3**
* Fixed an issue where the shadow was rendered on the wrong side when `uc.flex.enable-rounded-web-content` was enabled.

## 🦊 v6.0.2

### ⚠️ Breaking Changes

* The `uc.flex.style-urlbar` option has been reworked, including changes to its value range and behavior.
  * The value range has changed from `0`–`4` to `1`–`4`. The previous behavior of value `0` has been moved to a new option, `uc.flex.auto-hide-urlbar-icons`.
  * The text-centering behavior previously included in values `2`–`4` has been separated into a new option, `uc.flex.style-urlbar-center-text`.
  * The updated values now control the URL bar appearance only:
    * `1` = Flat (default, same as before)
    * `2` = Inset (embedded look)
    * `3` = Debossed (pressed-in look)
    * `4` = Seamless (fully merged into the navigation bar)

### ✨ New

* Added `uc.flex.auto-hide-urlbar-icons` (Boolean), enabled by default, which automatically hides URL bar icons and reveals them with a slide-in animation from both sides when hovering over the URL bar.
* Added `uc.flex.style-urlbar-center-text` (Boolean) to center the URL bar text.

### 🛠️ Fixed

* Fixed an issue where the Trust Panel icon could not be hidden when `uc.flex.style-urlbar` was set to `4`.
* Fixed an issue where Sidebery bottom buttons did not show hover highlights when `uc.flex.style-tab-items` was set to `2`. (#31)
* Fixed an issue where pinned tabs shifted when expanding the pinned tabs separator on hover with `uc.flex.show-pin-tabs-separator-in-expanded-state` enabled.
* Fixed missing background colors and hover highlights for the Sidebar Toggle Button (Firefox logo) and find bar buttons caused by changes in Firefox Nightly v148. ([Bug 2008041](https://bugzilla.mozilla.org/show_bug.cgi?id=2008041))

**v6.0.1**
- Fixed layout and styling inconsistencies in Sidebery when **Density** is set to values other than **Default**.

## 🦊 v6.0.0 – Major Feature Update

> [!IMPORTANT]
> **This update includes several incompatible changes.** Some options have been deprecated or updated, and older Sidebery styles are no longer used. Please read this changelog carefully before updating.
>
> After upgrading, **you must remove the old styles from the Sidebery Styles Editor** to avoid conflicts.
> Go to **Sidebery Navigation bar → Settings (gear icon) → Styles editor**, then delete all legacy styles in the **Sidebar** and **Group Page** tabs.
>
> For other languages: **[日本語](https://github.com/yuuqilin/FlexFox/blob/main/README_%E6%97%A5%E6%9C%AC%E8%AA%9E%E7%89%88.md#-%E6%9C%80%E6%96%B0%E6%83%85%E5%A0%B1)** | **[简体中文](https://github.com/yuuqilin/FlexFox/blob/main/README_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87.md#-%E6%9B%B4%E6%96%B0%E5%86%85%E5%AE%B9)**

---

### 🎨 New: 10 Optional Color Themes

![Image](https://github.com/user-attachments/assets/f5b4550d-8bd6-4f41-8206-7114399d69fe)

* Added `uc.flex.style-sidebar-stripe-color`:

  * Controls the color of the sidebar stripe, sidebar button (Firefox logo), and the bookmark star icon.
  * In Dark Mode, it also applies to tab borders, backgrounds, highlights, and the Sidebery navigation icon.
  * Values: `0` = Classic (same as previous versions, default); `1` = Red; `2` = Orange; `3` = Yellow; `4` = Green; `5` = Cyan; `6` = Blue; `7` = Violet; `8` = Purple; `9` = Pink; `10` = Gray.

* Added `uc.flex.style-sidebar-stripe-color-apply-to-all-icons` (Boolean):

  * Applies the sidebar stripe color to all icons.
  * In Dark Mode, it also applies to URL bar and web area borders.
  * This option also overrides Firefox's default bookmark star icon color (when `uc.flex.revert-to-original-bookmark-star-icon` is enabled).

* Added `uc.flex.style-sidebar-stripe-color-use-gradient` (Boolean):

  * Applies a gradient variant based on the color selected in `uc.flex.style-sidebar-stripe-color`.
  * These gradient colors apply to the sidebar stripe, sidebar button icon (Firefox logo), bookmark star icon, and bookmark folder icons.

---

### 🗂 New: “List All Tabs” Button Icons

<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/b9f8d20d-aa84-4310-97df-b34506971ac6" />
<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/033c7c53-fb3f-4546-8f04-69ad0f9d7046" />
<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/d0932b40-5608-4797-934e-0e1c86ab6a71" />

* Added `uc.flex.style-all-tabs-button`:

  * Sets the icon for the “List All Tabs” button.
  * Values:

    * `0` = Firefox default icon
    * `1` = Filter (same as previous versions, default)
    * `2` = Chevron

---

### 📌 New: Sidebery Collapsed Navigation Icons

<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/3ed3abf5-b7bb-4dd5-a0e4-99e4060ea7ee" />
<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/166ee87e-4f87-4bff-8989-49f2332e18f8" />
<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/aac5d1da-0b86-4d28-9db0-1e513b55ccea" />

* Added `uc.flex.style-sidebery-nav-icon`:

  * Sets the navigation icon shown when Sidebery is collapsed.
  * Values:

    * `0` = Use active panel icon (new default)
    * `1` = Sidebery Logo
    * `2` = Chevron (previous default)

* Added `uc.flex.style-sidebery-nav-icon-use-active-panel-color` (Boolean):

  * Sets the navigation icon to use the color defined by the current active panel.

---

### 📑 New: Tab Border and Background Styles

<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/7f4b1374-a183-46f5-86e3-810a88d5a62a" />
<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/9717eac6-f2d7-4752-95ec-d64b222dc08a" />
<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/99f9f4e6-60d5-4be0-9589-51d108ec199b" />

*(Native Vertical Tabs and Sidebery only)*

* Added `uc.flex.style-tab-items`:

  * Sets the appearance of tab items.
  * Values:

    * `1` = Pinned tabs: Borders only, no background. In light mode, the border color matches the URL bar border. In dark mode, it matches the sidebar stripe. (Same as previous versions, default)

    * `2` = Pinned tabs: Background only, no borders. In light mode, the background color matches the URL bar background. In dark mode, it matches the sidebar stripe.

      Tabs: Feature smooth hover transition animations, and their borders and highlights use the sidebar stripe color.

---

### 🗃 New: Tab Group Styles

![Image](https://github.com/user-attachments/assets/631e6805-63c3-432d-9988-e551c62f01c7)

*(Native Vertical Tabs only)*

* Added `uc.flex.style-tab-groups`:

  * Sets the appearance of tab groups.
  * Values:

    * `0` = Tree layout, no expand/collapse indicator
    * `1` = Tree layout with triangle indicator (same as previous versions, default)
    * `2` = Box layout with folder icon

* Added `uc.flex.style-tab-groups-add-transition`:

  * Sets the expand/collapse transition and rotating indicator animation for tab groups.
  * Values:

    * `0` = No transition
    * `1` = Enable expand/collapse transition
    * `2` = Enable transition + rotating indicator (default)

* Added `uc.flex.style-tab-groups-center-label-text` (Boolean):

  * Centers the tab group label text.

---

### ⚠️ Breaking Changes

#### Deprecated

The following options are deprecated and no longer have any effect. Please remove them from your Firefox preferences (about:config):

* `uc.flex.style-tab-group`

  * Replaced by:

    * `uc.flex.style-tab-groups`
    * `uc.flex.style-tab-groups-add-transition`
    * `uc.flex.style-tab-groups-center-label-text`

* `uc.flex.enable-gradient-highlight`

  * Replaced by `uc.flex.style-sidebar-stripe-color-use-gradient`

* `uc.flex.revert-to-original-sidebar-icon`

  * Its functionality is now included under `uc.flex.style-sidebar-button = 0`.

#### Updated

* `uc.flex.style-sidebar-button`

  * Value range updated from `1–4` to `0–4`
  * `0` = Firefox default icon

* `uc.flex.show-tab-count-in-alltabs-button`

  * Value range updated from `0–4` to `0–2`
  * `0` = Do not display tab counter (default)
  * `1` = Show count of all tabs
  * `2` = Show count of loaded tabs only
  * Icon appearance is now controlled by `uc.flex.style-all-tabs-button`.

#### Removed

* The old Sidebery styles that were previously imported through `sidebery-styles.json` have now been fully migrated to `uc-sidebery.css`. Starting from v6, FlexFox no longer relies on styles injected via the Sidebery Styles Editor.

  * If you are upgrading from an earlier version, please delete the legacy styles still remaining in the Sidebery Styles Editor after updating to avoid unnecessary CSS overhead and potential conflicts.
  * From v6 onward, `sidebery-styles.json` is no longer provided. New installations only need to import `sidebery-settings.json`.
  * After that, you can completely disable FlexFox's default Sidebery styling with `uc.flex.skip-loading-uc-sidebery.css`, allowing more flexibility when combining other custom styles.

---

### 🛠 Improvements and Fixes

* Various visual refinements and bug fixes.
* Added styling support for the new **Trust Panel** feature introduced in Nightly v148. This feature is controlled by `browser.urlbar.trustPanel.featureGate` and will be enabled by default in v148.
* Fixed a regression introduced in Nightly v148: when hovering over pinned tabs in native vertical tabs, the sidebar would not maintain the hover state and would automatically collapse.
  Related: [Bug 2000063](https://bugzilla.mozilla.org/show_bug.cgi?id=2000063).

<a href="#updates-top-6.0">🔝 Back to top of this section</a>
</details>

<a id="updates-top-5.7"></a>
<details>
<summary>📦 <b>Updates in v5.7.x</b></summary>

**v5.7.5**
* Fixed an issue where the expand and collapse animations for tab groups stopped working when `uc.flex.disable-sidebery-autohide` or `Lock Sidebery` was enabled.
* Fixed the misalignment of the expand/collapse indicator when tab group labels were centered and the label field was left empty.
* Adjusted the spacing for Sidebery's navigation bar and pinned tab panels. Added layout support for the Sidebery Search Bar along with a new expand and collapse animation.

**v5.7.4**
* Fixed a regression introduced in v5.7.3 where Tab Split View caused background overflow inside tab groups.

**v5.7.3**
* Fixed a regression introduced in v5.7.1 that caused Tab Split View to be displayed with an incorrect height.
* Added expand and collapse animations for Tab Split View inside tab groups. The animations are enabled when `uc.flex.style-tab-group` is set to `2` or `4`.

**v5.7.2**
* Fixed a regression introduced in v5.7.1 where tabs inside tab groups were displayed with an incorrect height.

**v5.7.1**
* Fixed a regression introduced in v5.5.4. When the tab-group expand and collapse animation was disabled, collapsing a tab group left extra vertical space below it. This caused inconsistent spacing between tabs and tab groups.
* Improved the expand and collapse animation for tab groups to provide a smoother visual transition.

**v5.7.0**

**New**

* Added `uc.flex.style-web-content-outline` to control the outline of the web content area (`0`–`2`):
  * `0` = No outline (default)
  * `1` = Shows a highlighted outline only on the focused web content panel in Tab Split View
  * `2` = Shows an outline on all web content panels

**Changes**

* Updated `uc.flex.revert-to-original-flat-corner-style` from a boolean to a numeric option (`0`–`3`) and expanded its behavior:
  * Firefox v145 changed the default corner radius from 4px to 8px. This option lets users restore older radii.
  * Users upgrading from older versions should delete the previous option and recreate it as a numeric entry.
  * `0` = FlexFox rounded style for the URL Bar and Search Bar (9999px, default)
  * `1` = Firefox v145+ rounded style for all elements (8px)
  * `2` = Pre-v145 square style for all elements (4px)
  * `3` = FlexFox rounded style for the URL Bar and Search Bar while other elements use the pre-v145 square style
* Extended `uc.flex.style-urlbar` from `1`–`4` to `0`–`4`:
  * `0` = Same layout as style `1` but the icons inside the URL bar never auto-hide.
* Extended `uc.flex.max-visible-horizontal-pinned-tabs` from `1`–`5` to `0`–`5`:
  * `0` disables automatic collapsing of pinned tabs in horizontal tab mode.

**Compatibility**

* Added support for Firefox v146 “Tab Split View” in horizontal tab mode.
  FlexFox now supports Tab Split View in both vertical and horizontal tab layouts.

**Fixes**

* Fixed a v5.0.2 regression that caused missing top-left rounding and color overflow when `uc.flex.enable-rounded-web-content` was disabled.
* Fixed rounding and color overflow issues introduced by Firefox Nightly v147.

**Notes**

* The option `uc.flex.enable-translucent-urlbar-popup-and-menus`, introduced in v5.6.2, allows the URL bar and menus to use a translucent background even when Mica or custom wallpapers are not enabled. The previous changelog did not mention that its transparency level can be adjusted with `uc.flex.browser-mica-transparency-level`, which works the same way as when Mica is active. The range is `0` to `4`, the default is `2`, and higher values produce a more transparent background.

The video below demonstrates several v5.7.0 options, including the web content border effect, restoring the pre-v145 square UI, and adjusting the URL bar and menu transparency.

https://github.com/user-attachments/assets/b9bfb50c-f7e2-45bc-8959-9f6ed51a6a87

**v5.6.2**
* Added `uc.flex.enable-translucent-urlbar-popup-and-menus`: enables a translucent and blurred background for the urlbar popup and various menus. FlexFox normally applies these effects only when Mica or a custom wallpaper is active, and this option allows you to use the translucent popup and menu background even without them. If Mica or a custom wallpaper is already enabled, you don't need this option.
* Added support for v146's new feature “Preview Link”.
* Added menu icons for the new context menu items “Search Image with Google Lens”, “Add Split View”, “Preview Link”, and “Add Note”.
* Fixed broken support for “Tab Split View” in vertical tab mode caused by changes in v146. [Bug 1991763](https://bugzilla.mozilla.org/show_bug.cgi?id=1991763)
  * Tab Split View is unavailable on v145. Starting with v146, it can be enabled by turning on the native preference `browser.tabs.splitView.enabled`.
  * The feature is still under development. Its appearance differs between v146 and v147. FlexFox is optimized for v147. It works on v146, but the visuals may not be fully polished.
* Fixed an issue caused by changes in v146 where a black line appeared at the bottom of the sidebar stripe when expanding the sidebar header in horizontal tab mode.
* Fixed an issue where the shadow of Web Developer Tools would not display when `uc.flex.enable-rounded-web-content` is enabled on Nightly v147.

The video below demonstrates the new features introduced in the v5.6.x series, including the new auto-hide mode for horizontal tabs, translucent backgrounds for the urlbar popup and menus, and the tab style of Tab Split View.

https://github.com/user-attachments/assets/74a7ee92-cc47-4864-9fb2-eaf663f0a160

**v5.6.1**
* Fixed a regression in v5.6.0 where tabs lost their Mica background when the **Tab Group Preview Panel** was shown with Mica and Vertical Tabs enabled.
* Added support for showing the **Tab Group Preview Panel** in `uc.flex.fully-hide-toolbox`, `Hide Topbar`, `Hide All`, and fullscreen modes.

**v5.6.0**
* Expanded the behavior of `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar`.
  A new third mode is now available when this option is set to `3` in horizontal tab mode.
  This mode uses the same layout as mode `2`, but hovering over the navigation bar will no longer reveal the tab bar. The tab bar only appears when the cursor reaches the very top edge of the screen. This avoids accidental tab bar activation when using the bookmarks toolbar or interacting with the navigation bar.
  The trigger height can be customized with `--uc-tabstoolbar-hover-trigger-width`.
* Added support for the new **Tab Group Preview Panel** introduced in Firefox v145 when using horizontal tabs.
  The preview panel now works consistently in both vertical and horizontal tab modes, allowing tab selection and switching from within the panel.
* The above improvements are based on work from [firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks). Special thanks to **@MrOtherGuy** for the help.
* Fixed an issue where notification banners in the navigation bar failed to keep the bookmarks toolbar visible when Mica or a custom wallpaper was enabled. This caused unnecessary clipping of the content area.
* Fixed a regression in Firefox v146 that left a gap below Sidebery's New Tab Button.
* Fixed a regression in Firefox v147 where rounded corners and shadows for the web content area stopped working. Related to [Bug 1941635](https://bugzilla.mozilla.org/show_bug.cgi?id=1941635).

<a href="#updates-top-5.7">🔝 Back to top of this section</a>
</details>

<a id="updates-top-5.5"></a>
<details>
<summary>📦 <b>Updates in v5.5.x</b></summary>

**v5.5.4**
* Added support for the new **tab group preview panel** introduced in Firefox v145.
  * You can turn off this Firefox feature with the built-in preference `browser.tabs.groups.hoverPreview.enabled`.
* Fixed an issue on Windows 11 where the Snap Layouts fly-out menu would not appear when `uc.flex.style-window-controls-shrink-size` was enabled.
* Adjusted the spacing of pinned tabs, regular tabs, and tab groups in native vertical tabs to achieve a more refined and polished appearance.
* Added support for the **tab split view** feature introduced in Firefox v146.

**v5.5.3**
* Fixed `uc.flex.move-window-controls-to-left` not working when the navbar was auto-hidden.
* Adjusted toolbar icon spacing when combining multiple options like window control and rounded content settings.
* Improved layout for taskbar tabs with rounded content or horizontal tab mode.
* Added icons for AI items in the native tab context menu.

**v5.5.2**
* Fixed the issue where the URL bar transition animation disappeared when `uc.flex.move-urlbar-popup-to-center` was enabled in fullscreen or `Hide Topbar` mode.
* Fixed the sidebar header border color mismatch with Sidebery in horizontal tab layout mode.
* The video below demonstrates the visual result achieved by combining several new UI options introduced in the v5.5.x series.

https://github.com/user-attachments/assets/76110885-18c4-4667-87b3-bb7f7764d452

**v5.5.1**
* Fixed inconsistent top and bottom border colors in the Sidebery panel when `uc.flex.remove-sidebar-stripe` is enabled.
* Fixed a missing animation issue with the URL bar transition when using horizontal tabs with `uc.flex.move-urlbar-popup-to-center` enabled.
* Fixed mismatched corner rounding on tab group labels in vertical tabs introduced by Nightly v145. [Bug 1989112](https://bugzilla.mozilla.org/show_bug.cgi?id=1989112)
* Fixed missing rounded corners on URL bar icons introduced by Nightly v145. [Bug 1992450](https://bugzilla.mozilla.org/show_bug.cgi?id=1992450)
* Added a new option `uc.flex.enable-rounded-web-content-at-sidebery-corner`, which also applies a rounded corner to the web content area on the side adjacent to the Sidebery colored stripe when `uc.flex.enable-rounded-web-content` is enabled.

**✨ FlexFox v5.5.0 – UI and UX Enhancements**

* Added `uc.flex.style-sidebar-button` to switch the sidebar toggle icon (`1`–`4`):
  * `1` = Firefox Master Brand Logo (default, same as before)
  * `2` = Firefox Browser Logo
  * `3` = Firefox System 1 Logo
  * `4` = Mozilla Flag Symbol
* Added `uc.flex.style-toolbar-bgcolor` to change the background color of the navbar and sidebar (`1`–`2`):
  * `1` = Tokyo Night theme (default, same as before)
  * `2` = Firefox Acorn Design
* Added `uc.flex.style-urlbar` to customize the URL bar appearance (`1`–`4`):
  * `1` = Flat (default, same as before)
  * `2` = Inset (embedded look with centered text)
  * `3` = Debossed (pressed-in look with centered text)
  * `4` = Seamless (fully merged into the navbar, centered text)
* Added `uc.flex.move-urlbar-popup-to-center` to reposition the URL bar popup (`0`–`2`):
  * `0` = Disabled (default)
  * `1` = Center when focused
  * `2` = Center only when typing
* Updated `uc.flex.dim-urlbar-popup-backdrop` to match the new popup behavior (`0`–`2`):
  * `0` = No dimming (default)
  * `1` = 35% dim when open
  * `2` = 50% dim when open
* Added `uc.flex.style-window-controls` to switch the window control icons (`1`–`3`):
  * `1` = Traffic Light Buttons (default, same as before)
  * `2` = Yosemite Window Buttons
  * `3` = Yosemite GTK Theme
* Added `uc.flex.style-window-controls-shift-up` to slightly raise the window controls (default: `False`).
* Added `uc.flex.style-window-controls-shrink-size` to reduce the size of window controls (default: `False`).
* Added `uc.flex.move-window-controls-to-left` to move window controls to the left edge of the navbar or horizontal tab bar (default: `False`).

  * Note: This option has no effect when `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` is enabled without `uc.flex.restore-window-controls-on-tabbar`.
* Improved the shadow rendering of the URL bar popup.
* Refined the Findbar's design for better proportions, smoother corner transitions, added depth shadows, and more fluid open/close animations.
* Improved `uc.flex.enable-colored-bookmarks-folder-icons` with support for the “Other Bookmarks” folder.
* Enhanced `uc.flex.style-tab-group` with rotation animations for group indicators when animation is enabled.
* Fixed an issue where folded tabs would not display when `uc.flex.style-tab-group` = `2` or `4`.
* Fixed a counting issue when both `uc.flex.remove-sidebar-stripe` and `uc.flex.show-tab-count-in-alltabs-button` were enabled.
* Fixed an issue where tab favicons failed to hide when `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` = `2` with `uc.flex.show-tab-close-button-on-favicon-hover`.
* Fixed the broken style of the search engine switch button in the URL bar caused by Firefox v143 ([Bug 1980913](https://bugzilla.mozilla.org/show_bug.cgi?id=1980913)).
* Various minor bug fixes and improvements.
* `uc.flex.show-flexfox-version-info-in-about-config` is now enabled by default. Set it to `False` to disable.

**v5.0.3**

* Improved auto-hide of the horizontal tab bar so it stays visible when the URL bar is focused.
* Added controls to adjust the animation speed of active tab width changes with `uc.flex.sidebery-fast-hover-expand` and `uc.flex.sidebery-slow-hover-expand`.
* Adjusted the volume icon position in collapsed mode when `uc.flex.sidebery-allow-resizable-width` is enabled.
* Fixed native vertical tabs not expanding when “Expand sidebar on hover” and `uc.flex.fully-hide-sidebery` were both enabled. (#21)
* Fixed tab icon misalignment in native vertical tabs after entering and exiting DOM fullscreen from a pinned tab.
* Fixed missing text on the “Done” and “Cancel” buttons when creating a tab group.
* Fixed a regression in v5.0.2 where native vertical tabs would not expand with both `Lock Sidebery` and `Hide Sidebery` enabled.
* Fixed a flicker issue when hovering to expand the tab bar with `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` enabled, caused by moving the mouse across the tab bar and navbar.
* Added two new context menu icons: “Copilot” and “Add Tab to New Group”.
* Added option `uc.flex.style-tab-group` to customize tab group appearance in native vertical tabs:
  * `1` (default): expand/collapse indicator, no animation
  * `2`: indicator with expand/collapse animation
  * `3`: centered label, no indicator, no animation
  * `4`: centered label, no indicator, with animation

**v5.0.2**

* **Performance**: Refactored parts of the code. CPU usage of the expand/collapse animation for native vertical tabs is now 40% lower compared to v4.0.5. Performance is on par with Firefox's built-in *Expand sidebar on hover* option, though still about twice as heavy as Sidebery. Sidebery is faster, more feature-rich, and more stable than native vertical tabs, and is recommended.
* **Visuals**: Fixed ghosting artifacts in collapse animations when Mica or custom wallpapers are enabled.
* **New option**: Added `uc.flex.restore-window-controls-on-tabbar`, which restores the window control buttons to the tab bar in horizontal tabs mode.
* **Other**: Various minor bug fixes.

**v5.0.1**

* Improved usability of `uc.flex.sidebery-allow-resizable-width`
  * Prevented Sidebery from shifting left and right when toggled into collapsed mode using the sidebar button (Firefox Logo).
  * Pinned tabs now wrap automatically when the sidebar width becomes narrow, ensuring they remain accessible instead of overflowing.
* Extended `uc.flex.max-visible-vertical-pinned-tabs` to also control the maximum height of pinned tabs in Sidebery.
  * Default remains `4` (up to 4 rows visible, with scroll available for overflow).
  * Value range expanded to `2`–`8`.
  * Setting `0` removes the height limit, allowing unlimited expansion.
* Fixed an issue where the window control buttons disappeared when not hovered while Firefox was in Customize Toolbar mode with `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` enabled.
* Fixed the broken appearance of tag group labels caused by Nightly v144 changes. [Bug 1981197](https://bugzilla.mozilla.org/show_bug.cgi?id=1981197)
* Fixed a width collapse issue in native vertical tabs when toggling to collapsed mode, caused by Nightly v144 changes. [Bug 1985296](https://bugzilla.mozilla.org/show_bug.cgi?id=1985296)
* Fixed the counter malfunction in `uc.flex.show-tab-count-in-alltabs-button` due to Nightly v144 changes. [Bug 1985296](https://bugzilla.mozilla.org/show_bug.cgi?id=1985296)

**✨ v5.0.0 – Major Feature Update**

* Added two new layout modes for Sidebery
  * Added `uc.flex.sidebery-allow-resizable-width`: allows adjusting Sidebery width by dragging the sidebar splitter.
  * Enabling this option disables Sidebery's auto-collapse, but you can still toggle its expanded/collapsed state with the sidebar toggle button (Firefox Logo).
  * To temporarily restore auto-collapse, use the `Hide Sidebery` shortcut or press <kbd>F1</kbd> to switch to native vertical tabs.
* Added three new layout modes and optimizations for horizontal tabs
  * Deprecated the old option `uc.flex.disable-tabs-toolbar-autohide`. Horizontal tabs are now visible by default when Sidebery is not active.
  * Added `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar`: hides horizontal tabs when Sidebery is not active and shows them on hover. Values: `0` = Off, `1` = Tabs below navbar, `2` = Tabs above navbar.
  * Added `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs`: hides the navbar when Sidebery is not active and shows it on hover. Values: `0` = Off, `1` = On. This option overrides the previous auto-hide-horizontal-tabs setting.
  * Added `uc.flex.disable-tab-close-button-on-inactive-horizontal-tabs`: in horizontal tab mode, by default FlexFox shows the close button on hover for inactive tabs. As tabs become narrower due to more tabs opening, the button automatically shrinks and moves to the top-right to prevent accidental clicks. Enable this option to completely remove the close button.
  * Added `uc.flex.show-tab-close-button-on-favicon-hover`: in horizontal tab mode, merges the close button with the favicon to save space. The close button is shown only when hovering over the favicon. Enabling this option disables the close button's auto-shrink-and-reposition behavior described above.
  * Added `uc.flex.increase-active-horizontal-tab-min-width`: keeps the active tab wider when horizontal tabs shrink, so its label remains distinguishable and easier to identify among other tabs. Values:
    * `0` = Off
    * `1` = Minimum width 1.8×, no animation
    * `2` = Minimum width 1.8×, with animation
    * `3` = Minimum width 2×, no animation
    * `4` = Minimum width 2×, with animation
    * Default: `1` (enabled). Set to `0` if you prefer all tabs to keep a fixed width.
  * Pinned horizontal tabs now automatically collapse when exceeding the visible limit. Default visible pinned tabs is 10. Use `uc.flex.max-visible-horizontal-pinned-tabs` to adjust the setting (range `1`–`5`, corresponding to 2–10 visible pinned tabs).
* Added `uc.flex.auto-hide-window-controls`: automatically hides window control buttons on the navbar, showing them only when hovering at the edge.
* Added `uc.flex.show-tab-count-in-alltabs-button`: displays the total number of open tabs on the "List All Tabs" button. Values:
  * `0` = Off
  * `1` = Icon + number (all tabs)
  * `2` = Icon + number (loaded tabs only)
  * `3` = Number only (all tabs)
  * `4` = Number only (loaded tabs only)
* Added `uc.flex.show-tab-number-in-tab-label`: shows index numbers on native tab labels so you can quickly identify tabs when labels are too narrow to show full titles.
* Improved Firefox logo behavior in horizontal tabs: it now only shifts and scales when Sidebery is enabled.
* Improved the volume icon's appearance in native vertical tabs to make it look less abrupt.
* Fixed a transparency issue with the Mica background that occurred when both `uc.flex.disable-sidebery-autohide` and `Hide Sidebery` were used.
* Fixed fullscreen web content corner rounding not being removed correctly when UI theme and page theme were opposite.
* Refactored Mica backdrop and custom wallpaper code, slightly improving performance (\~4%).

<a href="#updates-top-5.5">🔝 Back to top of this section</a>
</details>

<a id="updates-top-4.0"></a>
<details>
<summary>📦 <b>Updates in v4.x.x</b></summary>

**v4.5.1**
* Fixed a regression introduced in Firefox v142 where enabling “Customize Sidebar” → “Expand sidebar on hover” caused the native vertical tabs to repeatedly expand and collapse. [Bug 1957008](https://bugzilla.mozilla.org/show_bug.cgi?id=1957008)  
  (Note: This option disables FlexFox optimizations, so it is not recommended for everyday use.)
* Corrected the width of the find bar, which could display too short or too long under different text zoom levels.
* Added new variables for customizing the background and border colors of pinned and active tabs:
  * For **native vertical tabs**, add these to `components\uc-user-settings.css`:
    ```css
    /* Border color for pinned tabs */
    --uc-vt-pinned-tab-border-color: light-dark(rgba(0, 0, 0, 0.22), rgba(172, 112, 255, 0.7));
    /* Border color for unloaded pinned tabs */
    --uc-vt-pinned-tab-unloaded-border-color: light-dark(rgba(0, 0, 0, 0.1), rgba(172, 112, 255, 0.28));
    /* Background color for the active tab */
    --uc-vt-active-tab-bgcolor: light-dark(#ea4c895e, #9651ff80);
    /* Inner border shadow (outline) for the active tab */
    --uc-vt-active-tab-border-shadow: 0 0 0 1px light-dark(rgba(0, 0, 0, 0.6), rgba(255, 255, 255, 0.467));
    /* Drop shadow beneath the active tab */
    --uc-vt-active-tab-drop-shadow: 0 1px 3px -1px light-dark(rgba(0, 0, 0, 0.196), rgba(0, 0, 0, 0.212));
    ```
  * For **Sidebery**, add these to `content\uc-custom-content.css`:
    ```css
    /* Border color for pinned tabs */
    --uc-sb-pinned-tab-border-color: light-dark(rgba(0, 0, 0, 0.22), rgba(172, 112, 255, 0.7));
    /* Border color for unloaded pinned tabs */
    --uc-sb-pinned-tab-unloaded-border-color: light-dark(rgba(0, 0, 0, 0.1), rgba(172, 112, 255, 0.28));
    /* Background color for the active tab */
    --uc-sb-active-tab-bgcolor: light-dark(#ea4c895e, #9651ff80);
    /* Inner border shadow (outline) for the active tab */
    --uc-sb-active-tab-border-shadow: 0 0 0 1px light-dark(rgba(0, 0, 0, 0.6), rgba(255, 255, 255, 0.467));
    /* Drop shadow beneath the active tab */
    --uc-sb-active-tab-drop-shadow: 0 1px 3px -1px light-dark(rgba(0, 0, 0, 0.196), rgba(0, 0, 0, 0.212));
    ```
* Adjusted the appearance of unloaded tabs in native vertical tabs to match Sidebery's behavior:
  * Firefox has two built-in preferences controlling unloaded tabs:
    * `browser.tabs.fadeOutExplicitlyUnloadedTabs` — controls discarded tabs (default: enabled)
    * `browser.tabs.fadeOutUnloadedTabs` — controls pending tabs restored at startup (default: disabled)
  * In Firefox's default behavior, discarded and pending tab icons are grayscaled and faded, but the tab labels remain fully opaque.
  * FlexFox changes this to match Sidebery: both icons and labels fade together, while icons remain in color. This provides a more consistent and recognizable look.
  * To get the same effect as Sidebery, enable both preferences. If you prefer not to use this feature, disable them instead.

**v4.5.0**
* Rebuilt Sidebery expand/collapse animation for smoother transitions without jitter.
* Centered and aligned Sidebery with sidebar buttons.
* Improved appearance of native vertical tabs:
  * Unified style with Sidebery for seamless switching.
  * Softer tab group labels to reduce distraction.
  * Merged sound indicator with site icon to save space.
  * Clearer highlight for the active tab to make navigation easier.
  * Changed pinned tabs from bright backgrounds to subtle outlines for better clarity.
* Reworked pinned tab panel:
  * Added `uc.flex.max-visible-horizontal-pinned-tabs` to set how many pinned tabs are shown per row (2–5, default 5).
  * Works with both Sidebery and native vertical tabs.
  * Extended `uc.flex.max-visible-vertical-pinned-tabs` option to allow `0` (no limit), so the panel can expand with tab count.
* Improved separator between pinned and regular tabs:
  * Controlled by `uc.flex.show-pin-tabs-separator-in-expanded-state` (disabled by default).
  * Shortened and centered the handle to reduce visual distraction.
  * Expands to full length only when hovered, keeping resizing available without interfering with normal tab access.
* Improved logic for bookmark star hover and editing states to better match expected actions.
* Fixed background bleed issue on rounded corners when browser and website theme modes differ.
* Fixed a regression in Nightly v144 that broke sidebar tool expansion. [Bug 1972629](https://bugzilla.mozilla.org/show_bug.cgi?id=1972629)  
  <p>
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-resize.webp"
         alt="New native vertical tabs design, splitter in hover state for resizing the panel"
         height="510" hspace=15 />
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-collapsed.webp"
         alt="New native vertical tabs design, splitter appearance with the panel collapsed"
         height="510" hspace=15 />
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-expanded.webp"
         alt="New native vertical tabs design, splitter appearance with the panel expanded"
         height="510" hspace=15 />
  </p>

**v4.0.5**
* Added support for the new collapsed tab group overflow counter introduced in v142. [Bug 1949401](https://bugzilla.mozilla.org/show_bug.cgi?id=1949401)
* Updated the appearance of tab groups, including size and alignment adjustments.
* Unified the expanded width of native vertical tabs and Sidebery. Both now share the same width, and the option `uc.flex.increase-sidebery-expanded-width` can be used to extend the width for native vertical tabs.
* Fixed an issue where pinned tab width changed too early when hovering over native vertical tabs.
* Fixed a visual glitch in the translucent effect on built-in pages introduced in v4.0.4.
* Added translucent background support for the PDF viewer window and menus when Mica or a custom wallpaper is enabled with `browser.tabs.allow_transparent_browser`.
* Fixed misaligned menu icons at different display scaling levels.
* Fixed native vertical tabs not centering correctly under different display scaling levels.

**v4.0.4**
* Fixed an issue in Nightly v143 where translucent backgrounds for built-in pages stopped working. [Bug 1980414](https://bugzilla.mozilla.org/show_bug.cgi?id=1980414)
* Fixed a problem introduced in v141 where the theme background image was misaligned between the Bookmarks Toolbar and Navigation Bar, causing a visible break. [Bug 1971941](https://bugzilla.mozilla.org/show_bug.cgi?id=1971941)
* Fixed an alignment issue where the tab highlight in collapsed native vertical tabs was not centered. #17
* Adjusted the inner shadow effect when the address bar is focused. #17
* Added new variables for customizing the colors of macOS-style window control buttons. #17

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
* Fixed layout issues caused by changes in Nightly v143, including misaligned theme background when the menu bar is enabled and incorrect sidebar stripe positioning when `uc.flex.disable-bookmarks-autohide` is set. [Bug 1979014](https://bugzilla.mozilla.org/show_bug.cgi?id=1979014)
* Restored sidebar stripe color in horizontal tab mode, which was lost due to changes in Firefox 141 Beta 2. [Bug 1973777](https://bugzilla.mozilla.org/show_bug.cgi?id=1973777)

**v4.0.2**
* Fixed an issue caused by changes in Nightly v143 that prevented colored bookmark subfolder icons from displaying properly. [Bug 1979338](https://bugzilla.mozilla.org/show_bug.cgi?id=1979338)
* Restored the bottom separator for collapsed vertical tabs, which was missing due to changes in Nightly v143. [Bug 1977243](https://bugzilla.mozilla.org/show_bug.cgi?id=1977243)
* Corrected a visual alignment issue with collapsed vertical tabs introduced in Nightly v143. Tabs and icons were slightly offset to the left and no longer centered. [Bug 1936927](https://bugzilla.mozilla.org/show_bug.cgi?id=1936927)

**v4.0.1**
* When using a Mica backdrop or custom wallpaper with `browser.tabs.allow_transparent_browser` enabled:
  * Added translucent backgrounds for built-in pages like **Settings**, **Add-ons Manager**, and **New Tab**.  

    <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/translucent-about-preferences.webp" alt="Translucent background effect applied to the Settings (`about:preferences`) page" width="96%" />
    
  * Enabled background blur for the address bar dropdown and the find bar.
  * In custom wallpaper mode, the blur effect for the dropdown is fully visible, including areas over the navigation bar.
* In custom wallpaper mode, menu transparency now follows the `uc.flex.browser-wallpaper-transparency-level` setting, keeping it consistent with the wallpaper's transparency level.
* Added icons to three previously unthemed items in the App Menu and context menus.
* Fixed a styling issue with the address bar caused by a selector change in Firefox Nightly v143 ([Bug 1980372](https://bugzilla.mozilla.org/show_bug.cgi?id=1980372)).

**🧊 v4.0.0 – Major Feature Update**
* Added support for the **Mica visual effect** on Windows 11.
  * To enable Mica, configure the following settings in `about:config`:
    ```
    widget.windows.mica = true
    widget.windows.mica.popups = 2
    widget.windows.mica.toplevel-backdrop = 2
    browser.tabs.allow_transparent_browser = true
    uc.flex.browser-mica-transparency-level = 2
    ```
  * Be sure to set the theme to `System theme — auto`; Mica won't take effect under other themes.
  * **Requires restarting Firefox.**
  * For details, see: [🧊 Visual Background & Mica Effects](https://github.com/yuuqilin/FlexFox#-visual-background--mica-effects)
  * If the Mica background appears obstructed by inactive windows, you can use the shortcut <kbd>Win</kbd> + <kbd>Home</kbd> to minimize all other windows. For convenience, consider assigning this action to a mouse gesture or automation script.  

  Displays the native Mica background effect. Web content transparency (as shown on YouTube) is achieved using the [Transparent Zen](https://addons.mozilla.org/firefox/addon/transparent-zen/) extension.  
  
  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/seashore-mica.webp" alt="Example showing the native Mica background effect behind Firefox tabs and toolbars." width="96%" />

* For systems that don't support Mica or prefer a fixed wallpaper, FlexFox now supports **custom background wallpapers** for the browser.
  * Enable it via the following settings in `about:config`:
    ```
    uc.flex.browser-wallpaper-enabled = true
    uc.flex.browser-wallpaper-index = 1
    uc.flex.browser-wallpaper-acrylic-disabled = false
    browser.tabs.allow_transparent_browser = true
    uc.flex.browser-wallpaper-transparency-level = 2
    uc.flex.browser-wallpaper-contrast-level = 2
    ```
  * **Requires restarting Firefox.**
  * Supports up to 9 images named `main-image-1.jpg` to `main-image-9.jpg`, placed in `../icons/wallpaper/`.
  * Wallpapers use an **Acrylic blur effect** by default. While not identical to native Mica, it offers a similar visual style.
  * Enabling the **custom background wallpapers** feature overrides the native Mica background. If both Mica and wallpaper are enabled, the wallpaper will be shown.  

  Shows the custom background wallpaper feature with Acrylic blur enabled. Compared to native Mica, the blur, tone, and texture are distinct.  

  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/seashore-acrylic.webp" alt="Example showing a custom wallpaper with Acrylic blur, mimicking the Mica look without relying on Windows support." width="96%" />

  A custom wallpaper with Acrylic blur disabled. The wallpaper appears sharp and clear; use the transparency level setting to maintain text readability.  

  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/churning-in-the-chukchi-sea-no-acrylic.webp" alt="Example showing a custom wallpaper with Acrylic blur disabled, revealing the wallpaper in full clarity." width="96%" />

* Sample wallpaper sources and credits:
  * [a blue and purple background with wavy shapes (Unsplash)](https://unsplash.com/photos/a-blue-and-purple-background-with-wavy-shapes-1hg6NpO0kIk) – Provided as one of the built-in background options in Firefox's new tab customization.
  * [Seashore Waves (Unsplash)](https://unsplash.com/photos/seashore-DA_tplYgTow) – Provided as one of the built-in background options in Firefox's new tab customization.
  * [Churning in the Chukchi Sea (NASA)](https://www.visibleearth.nasa.gov/images/92412/churning-in-the-chukchi-sea/92412t) ([Download](https://www.bing.com/th/id/OBTQ.BTF2993094BEFFA1DE53FBFEA6FF54B81C71E858DDE1458F62454AF39BE5112D33?qlt=100&w=3840&h=2160&rs=1&c=4))

* To display Mica or wallpaper backgrounds behind Sidebery and web content, `browser.tabs.allow_transparent_browser` must be enabled.
  * Web content transparency requires the [Transparent Zen](https://addons.mozilla.org/firefox/addon/transparent-zen/) extension.
  * If some pages become unreadable due to full transparency, pairing it with [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) is recommended.

* New option: `uc.flex.sidebery-apply-expand-speed-to-toolbars`
  * Applies the expand/collapse animation speed used by Sidebery and native vertical tabs to the navigation bar and bookmarks toolbar, unifying all animation speeds.
  * Once unified, you can use `uc.flex.sidebery-fast-hover-expand` or `uc.flex.sidebery-slow-hover-expand` to adjust the animation speed of the navigation bar and bookmarks toolbar.
  * When Mica or custom wallpaper is enabled, FlexFox will automatically unify animation speeds internally, so manual adjustment of this option is not needed in those cases.

<a href="#updates-top-4.0">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.8"></a>
<details>
<summary>📦 <b>Updates in v3.8.x</b></summary>

**v3.8.3**
* Fixed an issue where `z-index` changes did not respect transition delays.
* Resolved a timing issue where tab icons in the native vertical tabs layout shifted too early on hover.
* Adjusted the default collapse speed for better compatibility with horizontal tab mode.

**v3.8.2**
* Improved shadow rendering when `uc.flex.enable-rounded-web-content` is enabled and DevTools is open.
* Fixed background color bleeding along the edge shared by the webpage container and DevTools when docked.
* Refactored the internal handling of `uc.flex.enable-rounded-web-content`.
* Updated the behavior of `uc.flex.fully-hide-toolbox` and the "Hide Topbar" shortcut.

**v3.8.1**
* Updated how background color is handled during page load. It now always follows the color scheme set in **Website appearance**, regardless of whether `uc.flex.enable-rounded-web-content` is enabled.

**v3.8.0**
* Fixed a screen flicker issue that occurred when loading pages.
* The background color during page load now follows the color scheme set in **Website appearance** if `uc.flex.enable-rounded-web-content` is disabled. When this option is enabled, the background color instead follows the current theme.

**v3.7.9**
* Fixed a regression from v3.7.7 where the sidebar stripe could not expand when `uc.flex.disable-sidebery-autohide` was enabled.
* Refactored the z-index logic for the sidebar.
* Deprecated the `--uc-web-content-margin-small` and `--uc-web-content-margin-large` variables in favor of a unified `--uc-web-content-margin`.

**v3.7.8**
* Fixed a regression in v3.7.7 where the sidebar stripe would not appear when Sidebery is fully hidden or in fullscreen mode.
* Fixed an issue where the sidebar stripe failed to expand when using the new sidebar layout without native vertical tabs.
* Fixed several cases where page shadows failed to appear above the toolbar or sidebar, and page margins were missing.

**v3.7.7**
* Fixed missing transition effects when collapsing the native vertical tabs or the sidebar header.
* Fixed an issue where opening the sidebar panel while using **Expand sidebar on hover** and keeping the sidebar expanded would overlap the native vertical tabs.
* Fixed a visual bug where page shadows could not overlay the sidebar stripe when Sidebery is active.
* Adjusted the collapse transition of Sidebery when `uc.flex.sidebery-fast-hover-expand` is enabled.

**v3.7.6**
* Added a new menu icon and fixed a display issue with an existing one.

**v3.7.5**
* Refined the animation behavior introduced in v3.7.4 and fixed a flickering issue that occurred when Sidebery was collapsed.

**v3.7.4**
* Improved behavior when `uc.flex.sidebery-slow-hover-expand` is enabled. When Sidebery is in a collapsed state, clicking the root of a tree-style tab will now switch to the root tab, instead of collapsing the entire tree branch.

**v3.7.3**
* Fixed an issue where the findbar appeared too high in fullscreen mode, causing it to be covered when the navigation bar was revealed.
* Corrected overlapping borders and divider lines between the sidebar tool area and the native vertical tabs.
* Fixed an issue where clicking a tab in Sidebery before it fully expanded (when `uc.flex.sidebery-slow-hover-expand` was enabled) could cause the tab to close unintentionally.

**v3.7.2**
* Fixed an issue where tree indent lines appeared too early during Sidebery's expansion animation.

**v3.7.1**
* Fixed an issue where the margin area around web content appeared in a different color from the toolbar when `uc.flex.enable-rounded-web-content` was enabled in horizontal tab mode.
* Fixed an issue where the sidebar toggle button icon could not be hidden when both `uc.flex.revert-to-original-sidebar-icon` and `uc.flex.auto-hide-navbar-icons` were enabled.
* Added a new option `uc.flex.remove-sidebar-stripe`, which removes the sidebar stripe when Sidebery is active. To access other sidebar tools or extensions, press <kbd>F1</kbd> in vertical tabs mode to show the sidebar tool buttons, or <kbd>Ctrl</kbd> + <kbd>B</kbd> in horizontal tabs mode to restore the sidebar header.  

   <img src="https://github.com/yuuqilin/media-assets/blob/FlexFox/assets/remove-sidebar-stripe.gif" alt="Sidebar stripe removed" width="55%" />

**v3.7.0**
* Improved the expand/collapse animation of Sidebery to eliminate flickering during hover.
  (Previously, inconsistent transitions in `padding` and auto-calculated `width` caused tabs to shift in multiple steps instead of moving smoothly, resulting in a jittery or shaky visual effect.)
* Fixed a timing mismatch between the sidebar and Sidebery animations when `uc.flex.sidebery-slow-hover-expand` is enabled.
* Variables controlling sidebar transition speed are now also defined in `uc-sidebery.css` to allow Sidebery's internal animations to stay in sync with the outer container.
  If you've customized the animation speed by copying variables from `uc-variables.css` to `uc-user-settings.css`, you must also copy the corresponding definitions (including the correct `@media` query and `#root` selector) from `uc-sidebery.css` to `uc-custom-content.css`, using the same values. This ensures consistent timing across both userChrome and userContent stylesheets.

<a href="#updates-top-3.8">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.6"></a>
<details>
<summary>📦 <b>Updates in v3.6.x</b></summary>

**v3.6.10**
* Fixed a regression introduced in v3.6.8 where the expanded sidebar toolbar failed to appear when Sidebery was active and "Expand sidebar on hover" was enabled.

**v3.6.9**
* Fixed a regression in v3.6.8 where the Sidebar Header Stripe color was missing in native horizontal tab mode.
* Fixed a regression in v3.6.8 where opening the Sidebar Header would no longer keep Sidebery expanded in native horizontal tab mode.

**v3.6.8**
* Fixed incorrect hover highlight sizing on the sidebar toggle button caused by Nightly 142.
* Improved `uc.flex.enable-rounded-web-content`: page containers now display shadows and rounded corners correctly without clipping. The underlying styles were completely rewritten for better performance and reduced complexity.
* Changed how z-index is handled for the sidebar and navigation bar — now they elevate dynamically on hover instead of using static values.
* Fixed an issue where the sidebar toolbar could not fully expand when "Expand sidebar on hover" was enabled and Sidebery was active.
* Improved compatibility between the Sidebar Header and theme backgrounds when using the native horizontal tabs layout.

**v3.6.7**
* Improved the visibility behavior of `uc.flex.auto-hide-navbar-icons`. Buttons that open popups now remain visible along with their menus, even when not hovered.
* Standardized animation for hiding buttons in the URL bar, navigation bar, and bookmarks toolbar. You can adjust the transition by copying the following variables from `uc-variables.css` and overriding them in `uc-user-settings.css`:

  ```css
  --uc-autohide-navbar-icons-duration
  --uc-hover-navbar-icons-duration
  --uc-autohide-navbar-icons-type
  --uc-collapse-navbar-icons-duration
  ```

**v3.6.6**
* Fixed an issue caused by Nightly v141 that prevented macOS-style window control buttons from appearing.
  * [Bug 1789579](https://bugzilla.mozilla.org/show_bug.cgi?id=1789579)
* Added more missing menu icons to improve visual consistency.
* Introduced a new option: `uc.flex.auto-hide-navbar-icons`. When enabled, toolbar button icons in the navigation bar will be hidden by default and shown on hover. Window controls, the URL bar, and the Sidebar toggle (FlexFox logo) remain visible by default. If the Sidebar button is moved away from the far left or far right edge, or if `uc.flex.revert-to-original-sidebar-icon` is enabled, it will also follow the auto-hide behavior.
* Major improvement: FlexFox can now automatically adapt the Sidebery background color based on the current Firefox theme. To enable this feature, set the **Color scheme** in Sidebery's **Appearance** settings to `"firefox"`.

**v3.6.5**
* Improved compatibility with themes. When using any non-default Firefox theme, toolbar colors now follow the theme automatically. The `uc.flex.allow-addons-to-change-toolbar-color` option is only needed when using Firefox Color without a background image.
* Fixed an issue where side margins were incorrectly applied when `uc.flex.enable-rounded-web-content` was enabled, the sidebar was set to "Hide tabs and sidebar", and vertical tabs were disabled.
* Improved the unified extensions panel appearance, making extension buttons easier to view and click.  

    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/unified-extensions-panel.webp" alt="Improved layout and spacing in the unified extensions panel" width="175px" />
* Added `uc.flex.menu-item-spacing` option to control spacing between menu items.  
  Accepts string values:  
  `"1"` or `"small"` = compact spacing (default; same as in earlier versions)  
  `"2"` or `"medium"` = moderately spaced  
  `"3"` or `"large"` = Firefox default (widest spacing)  

  You can also use the following variables for more granular control:

  ```
  --uc-app-menu-item-padding-block            // App menu item spacing
  --uc-menu-item-padding-block                // Bookmarks & system menus
  --uc-content-area-context-menu-item-padding-block // Page context menu
  --uc-appMenu-zoom-controls-x-offset         // Adjusts zoom control alignment
  ```
* Updated the accepted range for `uc.flex.findbar-position` to match the structure used by `uc-aboutconfig.css` and `uc.flex.menu-item-spacing`.  
  Accepts string values:  
  `"1"` or `"top-center-left"` = top left  
  `"2"` or `"top-right"` = top right  
  `"3"` or `"bottom-right"` = bottom right  
* Fixed alignment issues in menus involving checkbox items, and added fallback icons for more menu entries.

**v3.6.4**
* Fixed layout issues in the sidebar caused by Nightly v141.
  * [Bug 1954155](https://bugzilla.mozilla.org/show_bug.cgi?id=1954155)
  * [Bug 1972060](https://bugzilla.mozilla.org/show_bug.cgi?id=1972060)
* Improved the visual effect of `uc.flex.dim-urlbar-popup-backdrop` by adding a fade animation to the darkened background.
* Added `uc.flex.show-flexfox-version-info-in-about-config`, which displays the current FlexFox version in `about:config` for easier version tracking.
* Refined the appearance of the `about:config` page. Modified preferences are now more clearly highlighted. Additionally, if 'Expand sidebar on hover' is enabled, a 12-second notice will appear in `about:config` indicating that FlexFox's vertical tab optimizations are disabled.

**v3.6.3**
* Added compatibility for `uc.flex.enable-rounded-web-content` when "Hide tabs and sidebar" is enabled in the sidebar settings, ensuring proper spacing around the web content when using the Developer Tools docked to the side.
* Fixed a long-standing issue where Sidebery would shift upward and cause layout jitter when hovering over the Navigation Bar, especially when the number of panels was less than one full row.

  * This behavior was unintended and has now been resolved.
  * I hadn't noticed this before because, in my own setup, the number of panels always exceeded a full row.
  * The expansion animation for the Navigation Bar has also been refined to support both auto-hide and the `Lock Sidebery` shortcut.
  * This fix is applied via `userContent.css`, so you don't need to modify the internal Sidebery styles. Just update FlexFox as usual.

**v3.6.2**
* Improved compatibility for `uc.flex.disable-bookmarks-autohide` in various scenarios.
* Improved compatibility for `uc.flex.enable-rounded-web-content` when using Developer Tools in horizontal tab mode.
* Removed outdated rules and variables, replacing them with more efficient selectors.
* Reduced conditional overhead during variable assignment for Sidebery and native vertical tabs.
* Performance improved by about **7%** compared to v3.6.1, with less than a 2ms difference from the default Firefox UI.

**v3.6.1**
* Removed outdated `:has()` and `:is()` selectors by taking advantage of new Firefox features. Replaced attribute checks with `@media` queries and simplified selectors using newer built-in attributes.
* Performance impact is negligible (less than 2% in tests), with no noticeable speedup.
* Added compatibility between `uc.flex.disable-bookmarks-autohide` and the "Only Show Bookmarks Toolbar on New Tab" setting.
* Improved support for the "Expand sidebar on hover" feature in more scenarios.

**🔥 v3.6.0 Major Performance Update**
> [!WARNING]
> * Fixed a serious performance regression introduced in v3.5.1.
>   * The issue was caused by the new “Rounded & Floating Web Content” feature added in v3.5.1.
>   * One of the most noticeable symptoms was the sluggish response when opening the “List All Tabs” panel — it could take over 0.5 seconds to appear.
>   * The browser UI also became noticeably unresponsive when using DevTools or the Browser Toolbox.
>   * As some long-time users may have guessed, the culprit was once again a `:root:has()` selector affecting rendering performance.
> * This regression has now been resolved, and performance has also been slightly optimized.
> * Compared to v3.5.8, the response time is now approximately **17× faster**.
> * ⬆️ We recommend updating to this version as soon as possible.

<a href="#updates-top-3.6">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.5"></a>
<details>
<summary>📦 <b>Updates in v3.5.x</b></summary>

**v3.5.8**
* Improved compatibility of theme backgrounds and the bookmarks toolbar across multiple layout states, including `Lock Sidebery`, `Collapse sidebar`, `Hide tabs and sidebar`, and `Move sidebar to the right`.
* Restored missing checkmark icons in Firefox's native menus for AI chatbots and the Bookmarks toolbar.
* Status panel now adopts rounded corners when `uc.flex.enable-rounded-web-content` is enabled.
* Renamed some variables for better clarity and usability.

**v3.5.7**
* Fixed a regression from v3.5.5 that caused a visual break in theme background images between the navigation bar and the bookmarks toolbar when the toolbar auto-expanded.

**v3.5.6**
* Fixed various display issues when the sidebar is on the right and `uc.flex.fully-hide-sidebery`, the `Hide Sidebery` shortcut, or fullscreen mode is active.
* Refactored sidebar layout logic for right-side positioning to streamline the rules and reduce complexity.

**v3.5.5**
* Fixed misaligned toolbar buttons inside the sidebar stripe when Sidebery is placed on the right and either `uc.flex.disable-sidebery-autohide`, the `Hide Sidebery` shortcut, or fullscreen mode is active.
* The navbar height now uses Firefox's default, which has a more compact appearance. In earlier FlexFox versions, the taller navbar was visually closer in size to the sidebar width.
* Added `uc.flex.increase-navbar-height`, which restores the thicker navbar height from previous FlexFox layouts.

**v3.5.4**
* Improved compatibility with native vertical tabs when using the `Lock Sidebery` shortcut or enabling `uc.flex.disable-sidebery-autohide`. Even if the sidebar toggle button switches the panel to collapsed mode, the layout remains consistent and unaffected.
* When `Lock Sidebery` is active, the native vertical tab panel now matches Sidebery's width, preventing layout shifts when switching between them. The `uc.flex.increase-sidebery-expanded-width` option will now also increase the expanded width of the native panel when applicable.

**v3.5.3**
* Fixed a regression introduced in v3.5.2 where enabling `uc.flex.enable-rounded-web-content` made it impossible to resize the Developer Tools panel when it's docked inside the main browser window.
* Improved the appearance and behavior of the URL bar:
  * Fixed misalignment of permission-related icons (e.g. location access, notifications, camera/microphone sharing) that appear within the URL bar.
  * Hid more icons when the URL bar is not hovered, making it cleaner by default.
  * Ensured Reader Mode and PiP icons remain visible when those features are active.
* Improved PDF detection and styling with `uc-pdf.js.css`. Styles now apply correctly not only to local PDF files, but also to PDF pages from academic websites where the URL doesn't end in `.pdf`.
* Previously, keeping Sidebery open using the `Lock Sidebery` shortcut could cause subtle layout jittering when hovering, due to hover animations. This was usually mitigated by enabling the `uc.flex.disable-sidebery-hover-animations` option. With improved behavior detection, these animations are now automatically disabled when Sidebery is locked open, making the option unnecessary. The option has been deprecated.

**v3.5.2**
* Fixed an issue where the PiP volume slider was too short when `uc.flex.move-pip-volume-to-top` was enabled.
* Added a new option `uc.flex.disable-flexfox`, which allows you to instantly disable all FlexFox styles while Firefox is running.
* Added a new option `uc.flex.skip-loading-uc-*.css`, which lets you selectively skip loading specific `uc-*.css` files under `./components/` and `./content/`. For example, enabling `uc.flex.skip-loading-uc-newtab.css` will prevent `./content/uc-newtab.css` from loading.

**v3.5.1**
* Fixed a regression introduced in v3.4.7 where native vertical tabs would flicker on hover and expand incorrectly when positioned on the right, if `uc.flex.disable-sidebery-autohide` was enabled or the `Lock Sidebery` shortcut was used.
* Made the picture-in-picture (PiP) volume control button always visible. Credit to u/endgame0 on Reddit.
* Added a new option: `uc.flex.move-pip-volume-to-top` – moves the PiP volume button to the top (boolean). Credit to u/endgame0 on Reddit.
* Added a new option: `uc.flex.dim-urlbar-popup-backdrop` – dims the background when the address bar dropdown is open. Accepts values from `0` (disabled) to `2`; higher values increase the dimming effect.
* Added a new option: `uc.flex.enable-rounded-web-content` – adds margins, rounded corners, and drop shadows around the web content area. Accepts values from `0` (disabled) to `2`; higher values increase the margin. This creates a soft, floating card appearance for web content, resembling the visual style of Zen or Microsoft Edge.
  You can quickly adjust the appearance using the following variables: `--uc-web-content-margin-small`, `--uc-web-content-margin-large`, and `--uc-web-content-radius-box`.

  Below is a preview of FlexFox with `uc.flex.enable-rounded-web-content` set to `1`: <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/flexfox-rounded-web-content.webp" alt="Rounded web content preview in FlexFox" width="96%" />

**v3.5.0**
* Fixed a display issue where pinned tabs in native vertical tabs were incorrectly stacked vertically in Firefox v141+.
* Fixed an overflow issue with pinned tab width when fewer than 4 tabs are pinned.
* Fixed misalignment of the settings button in the sidebar when there are 5 or fewer tool buttons, and ensured the toolbar expands horizontally as intended.
* Standardized the spacing and layout of native vertical tab sidebar tool buttons across all scenarios—whether Sidebery is active or not, the sidebar is expanded or collapsed, and regardless of the number of buttons. The layout now remains clean and consistent at all times.

<a href="#updates-top-3.5">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.4"></a>
<details>
<summary>📦 <b>Updates in v3.4.x</b></summary>

**v3.4.10**
* Fixed an issue where the Findbar displayed the wrong background color.

**v3.4.9**
* Fixed a regression introduced in v3.4.8 where the address bar outline no longer appeared on hover.
* The search box on the New Tab page now also supports the `uc.flex.revert-to-original-flat-corner-style` option, allowing it to revert to Firefox's default rounded corners.

**v3.4.8**
* Fixed misalignment between the address bar and its suggestion dropdown when the URL bar is focused.
* Added a new option `uc.flex.revert-to-original-flat-corner-style`. When set to `true`, this restores Firefox's default flatter corner style instead of FlexFox's rounded design. You can also customize the corner radius of the address bar, search bar, and find bar by adjusting the `*-radius` variables under this option in `uc-variables.css`.

  <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/firefox-original-flat-corner-style.webp" alt="Firefox original flat corner style preview" width="72%" />

**v3.4.7**
* Fixed an issue where the native vertical tabs couldn't smoothly expand when placed on the right and the mouse moved to the edge of the screen.
* Fixed missing scrollbars when native vertical tabs were on the right side.
* Adjusted spacing to ensure proper left padding when vertical tabs expand from the left.

**v3.4.6**
* Fixed layout issues with tab group labels in Firefox v140+, where size and alignment were incorrect.
* Restored the separator between pinned and regular tabs when using `uc.flex.show-pin-tabs-separator-in-expanded-state` in Firefox v140+, which had stopped appearing due to structural changes.

**v3.4.5**
* Fixed a regression introduced in v3.4.3 where the width of the native vertical tabs in collapsed mode was incorrect.

**v3.4.4**
* Fixed an issue that prevented Sidebery from expanding in Nightly v140.
* Improved theme compatibility: if the theme includes a background image (even a transparent one), FlexFox now automatically allows the theme to override the built-in color palette, without needing to manually enable `uc.flex.allow-addons-to-change-toolbar-color`.
* Added support for [Firefox Color](https://color.firefox.com/), allowing users to freely customize the browser's appearance.

  * To allow Firefox Color themes to override FlexFox's built-in palette, select any background image in the **Custom backgrounds** tab on the Firefox Color site.
  * Some **Preset themes** in Firefox Color do not include background images. To make them apply fully, either pick a background image or manually enable the `uc.flex.allow-addons-to-change-toolbar-color` setting. Without a background image or this setting, text colors may change, but toolbar backgrounds will not.

<p>Here's how FlexFox looks with the <a href="https://github.com/rose-pine/firefox">Rosé Pine Moon</a> theme applied via Firefox Color:</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/firefox-color-rose-pine-moon.webp" alt="FlexFox with Rosé Pine Moon theme" width="96%" />

**v3.4.3**
* Fixed an issue where enabling `uc.flex.add-ui-text-stroke` caused Sidebery to use an unintended font.
* Fixed extra padding after the first navigation bar item when using horizontal tabs.
* Improved compatibility when only the new sidebar is enabled without native vertical tabs:

  * Sidebar stripe now highlights correctly.
  * Sidebar settings button no longer shifts position when the stripe expands.

> [!NOTE]
> Using the new sidebar without native vertical tabs is still not recommended, as FlexFox is designed and optimized around the vertical tab layout.

**v3.4.2**
- Fixed layout issues with native vertical tabs in Firefox v138 when using Always-Open Mode. Incorrect width handling caused jitter on hover and misalignment of the bookmarks toolbar.

**v3.4.1**
- Fixed an issue where the sidebar stripe did not expand to the correct height when Sidebery was fully hidden.
- Fixed incorrect width when expanding the native vertical tabs while the sidebar was on the right and fully hidden.
- Fixed an issue where native vertical tabs could not be expanded when both `uc.flex.disable-native-vertical-tabs-autohide` and `uc.flex.fully-hide-sidebery` were enabled.
- Deprecated `uc.flex.disable-native-vertical-tabs-autohide`. Use `uc.flex.disable-sidebery-autohide` instead to enable always-open mode for both Sidebery and native vertical tabs.

**v3.4.0**
- Fixed an issue where the trigger area for showing Sidebery after hiding it via shortcut could not use the custom width set by `--uc-hover-sidebar-trigger-width`.
- Major update: FlexFox now supports fully hiding the **built-in vertical tabs**.
  The existing option `uc.flex.fully-hide-sidebery` and the shortcut `Hide Sidebery` now also apply to native vertical tabs. When entering fullscreen mode (`F11`), native vertical tabs are automatically hidden as well.
  When the window is not maximized, the `--uc-hover-sidebar-trigger-width` value also controls the trigger area for native vertical tabs. This means all settings that apply to Sidebery—such as show/hide speed—now apply to native vertical tabs too, offering a unified behavior.

<a href="#updates-top-3.4">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.3"></a>
<details>
<summary>📦 <b>Updates in v3.3.x</b></summary>

**v3.3.5**
- Fixed extra spacing around menu icons introduced in Firefox v140+.

**v3.3.4**
- When the sidebar button is not at the first or last position on the navigation bar, its size will now revert to the standard toolbar icon size instead of being enlarged.
- The `List all tabs` button icon has been updated for better visual harmony with the colored bookmark folders. You can revert to the original Firefox icon by setting `uc.flex.revert-to-original-sidebar-icon` to `true`.

**v3.3.3**
- Fixed an issue where corner rounding was not rendered correctly in native vertical tabs mode.

**v3.3.2**
- The header stripe in native horizontal tab mode now supports gradient highlights. (By the way, you can customize the gradient color using the `--uc-gradient-highlight` variable.)
- Fixed an issue where the sidebar button overlapped with the window controls when placed at the far right in horizontal tab mode.
- Left padding is now always added when bookmarks items are the second element in the navigation bar, unless `uc.flex.disable-nav-bar-first-item-right-padding` is explicitly set to `false`.
- When Sidebery is inactive, native Firefox rounded corners for vertical tabs and the content area are restored. To revert to square corners, set the **built-in** Firefox option `sidebar.revamp.round-content-area` to `false`.
- Fixed an issue where a menu icon displayed the wrong image.

**v3.3.1**
- Add shortcut for hiding all topbars and Sidebery.

**v3.3.0**
- Fixed an issue where Sidebery would not expand when using `expand-on-hover` together with `uc.flex.fully-hide-sidebery` or in fullscreen mode.
- Resolved a display issue where the sidebar toggle button appeared misaligned when positioned on the far right of the screen.

**v3.2.8**
- Removed the `uc.flex.add-bookmarks-left-margin` option. Padding is now automatically added after the first item in the navigation bar when using native vertical tabs or Sidebery. This visually separates it from the rest of the toolbar items and aligns it more cleanly with the vertical tab column. The spacing adjusts dynamically and disables itself in fullscreen or when vertical tabs are hidden.
- Added a new option: `uc.flex.disable-nav-bar-first-item-right-padding`, which disables the above behavior.
- The sidebar toggle icon is now replaced with the FlexFox logo. Although it's designed to appear on the far left of the navigation bar, users can move it freely using Firefox's Customize Toolbar. If the sidebar is placed on the right, Firefox normally moves this icon to the far right of the navigation bar, but FlexFox pushes it even further to the edge of the screen—past the hamburger menu and window controls—so it aligns cleanly with the right-side vertical tabs.
- Added option: `uc.flex.revert-to-original-sidebar-icon`, which restores Firefox's default sidebar icon.
- Added option: `uc.flex.revert-to-original-bookmark-star-icon`, which brings back Firefox's original bookmark star icon (instead of FlexFox's heart-shaped version).
- Experimental feature: `uc.flex.enable-gradient-highlight` adds gradient colors to the FlexFox logo, the sidebar stripe, and the bookmark star icon. The value should be set to `0` (off) or `1` (on). Only one preset gradient is currently available, but support for more areas and styles is planned for future updates.

**v3.2.7**  
- Added `uc.flex.disable-menu-icons` option to allow disabling menu icons.  

**v3.2.6**
- Fixed the size of an icon.

**v3.2.5**  
- Added missing icons for some menus.  

**v3.2.4**  
- When the sidebar setting **“Expand sidebar on hover”** is enabled, FlexFox now defers to Firefox's native auto-collapse behavior for vertical tabs. In this mode, Sidebery also supports toggling between **auto-collapse** and **keep expanded** states using the <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> shortcut or the sidebar toggle button.  
- A new preference, `uc.flex.disable-sidebery-hover-animations`, has been added to disable hover animations in Sidebery when it is pinned open. This helps reduce slight visual jitter caused by those animations, though it may slightly impact the visual neatness of the collapsed state.  

**v3.2.3**  
- Continued fixes for display glitches in expand-on-hover mode (native vertical tabs).  

**v3.2.2**  
- Fixed various display issues when using Firefox's native vertical tabs in expand-on-hover mode.  

**v3.2.1**  
- Fixed an issue where native vertical tabs were obscured by the sidebar when expanded.  

**v3.2.0**  
- Fixed a bug where the sidebar toggle button lost its background on hover.  
- Full support for Firefox v138's native vertical tabs in *expand-on-hover* mode.  
  When the new sidebar setting **“Expand sidebar on hover”** is enabled, FlexFox's own auto-collapse feature for vertical tabs is disabled in favor of the native behavior.  
  In this mode, the width of the vertical tab bar can be freely adjusted.  

<a href="#updates-top-3.3">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.1"></a>
<details>
<summary>📦 <b>Updates in v3.1.x</b></summary>

**v3.1.9**  
- Fixed an issue where the sidebar toggle button would disappear when a theme was applied.  
- Fixed incorrect layout offsets for the bookmarks toolbar and navigation bar when Sidebery's auto-hide was disabled. 

**v3.1.8**  
- Removed the sidebar header that now appears in *web extension panel windows* (introduced in Nightly v140), restoring the intended compact layout for extensions like Sidebery.  
- Adjusted alignment between the navigation bar and vertical tabs.  

**v3.1.7**  
- Fixed a timing issue in the native vertical tabs animation. Tab label appearance now syncs properly with the tab width expansion.  
- Improved the file size estimation in the PowerShell installer script to more accurately reflect the actual download size.  

**v3.1.6**  
- Users can now create a `uc-custom-content.css` file in the `content` folder to apply custom styles for web content. It is imported at the end of `userContent.css`, allowing it to override previous styles. Since this file is not part of the FlexFox repository, its contents will remain untouched during future updates.  
- Restructured the project directory to simplify the update process for users who update via Git clone and pull. This change also lays the foundation for the upcoming install/update script.  

**v3.1.5**  
- Reduced unnecessary style rules when the new sidebar is enabled.  
- Fixed a long-standing bug in the classic sidebar where the sidebar would collapse when hovering over the switcher menu.  
_Note: This bug had existed for quite some time. Since its impact was minor and fixing it required a slight performance cost, it was previously left unaddressed. Now that FlexFox has fully transitioned to the new sidebar, this patch closes the chapter on the legacy version with a proper fix._

**v3.1.4**  
- Fine-tuned the positioning of the findbar.

**v3.1.3**  
- Fixed an issue where the findbar failed to display match count when positioned in the bottom-right corner.

**v3.1.2**

- The default position of the findbar has been changed from *top-center-left* to *top-right*. A new string-based preference `uc.flex.findbar-position` has been added:
  - `"top-center-left"` or `"0"` moves the findbar to the previous default location near the top center-left.
  - `"top-right"` or `"1"` places it in the new default location at the top right.
  - `"bottom-right"` or `"2"` sets it to Firefox's original position at the bottom right.
- The `--uc-findbar-top` variable has been removed. Findbar placement is now controlled using `--uc-findbar-x-position` and `--uc-findbar-y-position`, allowing full customization.
- The hardcoded minimum width of the sidebar has been removed. The value is now fully controlled via the `--uc-sidebar-width` variable.

**v3.1.1**

- Updated the default animation for collapsing/expanding Sidebery to `ease-in-out` to match Firefox's native vertical tabs (previously Sidebery used `linear`). Users can customize the transition type via the `--uc-autohide-transition-type` variable in `uc-user-settings.css`.
- The animation type for Firefox's native vertical tabs is now also controlled by `--uc-autohide-transition-type`, allowing user customization.
- Fixed an issue where enabling the `uc.flex.fully-hide-sidebery` option in a non-maximized window would leave unwanted blank space at the edge and cause incorrect Sidebery height.

With this update, all previously missing features from the horizontal tab mode are now fully compatible with Firefox's native vertical tabs. FlexFox v3.1.1 brings complete feature parity, making it seamless for users to switch from the old setup.

**v3.1.0**
- Refactored the structure of `uc-variables.css`. Frequently used and user-customizable variables are now grouped at the top of the file with clearer descriptions.
- Overhauled the logic for overriding the toolbar background color in FlexFox. This update should fully resolve issues with theme background image alignment, transparency handling, and incorrect display when the window is inactive.
- Improved animation smoothness when expanding or collapsing vertical tabs.
- Adjusted the navbar positioning so that its buttons align better with vertical tabs.
- Toggling `uc.flex.allow-addons-to-change-toolbar-color` no longer causes the sidebar to shift vertically.

<a href="#updates-top-3.1">🔝 Back to top of this section</a>
</details>

<a id="updates-top-3.0"></a>
<details>
<summary>📦 <b>Updates in v3.0.x</b></summary>

**v3.0.7**
- Fixed incorrect background highlight for the active tab when using Firefox's native tabs (both horizontal and vertical layouts).  
- Fixed a visual glitch in themes where the background image did not align properly between the navigation bar and bookmarks bar, when the menubar was shown and the bookmarks bar was set to auto-hide.  
- Fixed an issue where the menubar background color did not update correctly when the Firefox window was inactive.

**3.0.6**
- Updated multiple imported styles to their latest versions.  
  - Added a closing animation to the find bar when it loses focus.  
  - Improved behavior to keep the navigation bar visible when various panels are open.  
- Fixed a non-standard syntax to prevent potential bugs and ease future debugging.

**v3.0.5**  
- Fixed the position offset of the sidebar stripe when `uc.flex.allow-addons-to-change-toolbar-color` is enabled.

**v3.0.4**  
- Fixed a typing mistake.  
- Fixed the horizontal offset of the bookmarks toolbar when the new sidebar option `Hide tabs and sidebar` is enabled.

**v3.0.3**  
- Fixed an issue where the sidebar stripe could not expand when `uc.flex.fully-hide-sidebery` was enabled or in fullscreen mode. This update also resolves a transition desync between the sidebar stripe and Sidebery under the same conditions.  
- Corrected a theme color issue where the menu bar displayed an inconsistent background color compared to the navigation toolbar.

**v3.0.2**
- Fixed animation issue when the new sidebar is placed on the right side.  
- Native vertical tabs now use the same expand/collapse speed as Sidebery. You can adjust the speed using the `uc.flex.sidebery-fast-hover-expand` or `uc.flex.sidebery-slow-hover-expand` options, or by directly modifying the `--uc-autohide-*` and `--uc-hover-*` variables to suit your preference.

**v3.0.1**  
- Fixed an issue where the position of the sidebar stripe was incorrect when both `uc.flex.disable-bookmarks-autohide` and the new sidebar were enabled.  
- Fixed an issue where the width of the sidebar stripe displayed incorrectly when both `uc.flex.disable-sidebery-autohide` and the new sidebar were enabled.

**v3.0.0**
- Integrated Firefox's native vertical tabs with Sidebery.
  - When Sidebery is active, the native vertical tabs are automatically hidden. The new sidebar collapses into a slim colored stripe at the top of Sidebery. Hovering over the stripe reveals the sidebar toolbar buttons.
  - When Sidebery is inactive (e.g., when another sidebar tool or extension is opened), the native vertical tabs are shown instead.
  - When using the F1 key to quickly toggle Sidebery, since Sidebery and native vertical tabs share the same width and layout, the switch appears seamless.
  - Supports automatic layout adjustment for both left- and right-sided sidebars, adapting to different UI placements.
- Added a new numeric option `uc.flex.max-visible-vertical-pinned-tabs` (accepted values: 4–6). This controls how many pinned tabs can be displayed vertically in each column of the native vertical tabs panel. The default is 4. If the number of vertically stacked pinned tabs exceeds this, a scrollbar will appear. 

> [!IMPORTANT]
> Built-in vertical tabs now automatically collapse and expand on hover. Use the `Expand sidebar` button (Alt+Ctrl+Z) to enable this feature.  
> <details>
> <summary>🖼️ <b>Auto-collapse demo for native vertical tabs</b></summary>
> <p>Native vertical tabs expanded, with <code>uc.flex.show-pin-tabs-separator-in-expanded-state</code> set to false</p>
> <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/vertical-tabs-expanded.webp" alt="vertical-tabs-expanded" width="50%" />
> <p>Native vertical tabs collapsed, with <code>uc.flex.show-pin-tabs-separator-in-expanded-state</code> set to false</p>
> <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/vertical-tabs-collapsed.webp" alt="vertical-tabs-collapsed" width="50%" />
> </details>  

> [!TIP]
> **Users can now create a `uc-user-settings.css` file in the `components` folder to customize FlexFox styles. This file loads after FlexFox and overrides its styles, so custom changes remain intact even after future updates.**  
> **See this section: [User-Customizable Styles (`uc-user-settings.css`)](https://github.com/yuuqilin/FlexFox?tab=readme-ov-file#-user-customizable-styles-uc-user-settingscss)**

<a href="#updates-top-3.0">🔝 Back to top of this section</a>
</details>

<a id="updates-top-2.0"></a>
<details>
<summary>📦 <b>Updates in v2.x.x</b></summary>

**v2.1.2**  
- Fixed an issue where the bookmarks bar would shift when both native vertical tabs and `uc.flex.disable-bookmarks-autohide` were enabled.  
- Fixed a delay in the URL bar transition when entering fullscreen mode.  

**v2.1.1**  
- Fixed an issue where the native vertical tabs background became transparent in Firefox v137.  
- Added the `uc.flex.disable-native-vertical-tabs-autohide` option to disable auto-collapsing of native vertical tabs when set to true.  

**v2.1.0**  
- Built-in vertical tabs now automatically collapse and expand on hover. Use the `Expand sidebar` button (Alt+Ctrl+Z) to enable this feature.  
- Added a new option `uc.flex.show-pin-tabs-separator-in-expanded-state` to display a separator line in the pinned tabs panel when using native vertical tabs.  
- Fixed an issue where themes couldn't be applied when using built-in vertical tabs, and a bug where the theme background image broke when auto-hiding the bookmarks bar.  
- **Users can now create a `uc-user-settings.css` file in the `components` folder to customize FlexFox styles. This file loads after FlexFox and overrides its styles, so custom changes remain intact even after future updates.**  
- Native vertical tabs and Sidebery are not yet integrated. Only one can be used at a time.  

The sidebar tool button design is based on [firefox-gx](https://github.com/Godiesc/firefox-gx) by @Godiesc. Thanks to @Godiesc for the excellent implementation.  

**v2.0.3**  
- Added `sidebar-positionend` attribute for compatibility with Firefox v138+, with a slight tweak to the width of the new sidebar.  

**v2.0.2**  
- Updated `@media` rule for Firefox v137+ compatibility.  

**v2.0.1**  
- Added a 1px border to the top when the window is not maximized.  
- Cleaned up the styles by removing unnecessary rules and comments.  

**v2.0.0**:  
- Completely rewritten core functionality, achieving a 28x speed improvement over the previous version.  
   - The first right-click menu opening after launch now takes just 13ms, matching Firefox's native theme performance.  
   - Opening the "List All Tabs" menu with 205 tabs takes 26ms, also on par with the native theme.  
   - In other words, after this rewrite, v2.0.0 has almost no impact on Firefox's performance.  
- Fixed display issues with the address bar and native vertical tabs in Nightly (v135).  

<details>
<summary>🖼️ <b>Experience the new feature in action</b></summary>
<p>FlexFox with the dark theme and <code>uc.flex.disable-sidebery-autohide</code> enabled:</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/disable-sidebery-autohide.webp" alt="disable-sidebery-autohide" width="96%" />
<p>Combined with <code>uc.flex.fully-hide-toolbox</code>:</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/disable-sidebery-autohide-with-fully-hide-toolbox.webp" alt="disable-sidebery-autohide-with-fully-hide-toolbox" width="96%" />
</details>

<a href="#updates-top-2.0">🔝 Back to top of this section</a>
</details>

<a id="updates-top-1.0"></a>
<details>
<summary>📦 <b>Updates in v1.x.x</b></summary>

**v1.1.1**:
- Resolved an issue where the Findbar's background color did not display correctly when a theme was applied.

**v1.1.0**:
- Fixed background image clipping on hover with bookmarks toolbar auto-hide enabled and theme background active.
- Adjusted zoom level text brightness.
- Corrected window controls positioning in Nightly (v135). Resolved compatibility with `customtitlebar` after `tabsintitlebar` deprecation.
- Added preference `uc.flex.disable-sidebery-autohide` to disable Sidebery auto-collapse.

> [!IMPORTANT]
> Before importing the v1.1.0 version of `sidebery-styles.json`, clear the old styles first. Open Sidebery settings (via the gear icon) > `Styles editor` > clear all styles under both the `Sidebar` and `Group page` sections, then import the new styles.  
> Importing `sidebery-settings.json` may occasionally cause panel data loss. Be sure to create a snapshot backup of your panel data beforehand.

**v1.0.4**:
- The zoom level icon is now always visible when the webpage is not at the default zoom level.
- The bookmark star icon is now always visible when the webpage has already been bookmarked.  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/urlbar-star-light.webp" alt="urlbar-star-light" width="380" />  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/urlbar-star-dark.webp" alt="urlbar-star-dar" width="380" />

**v1.0.3**:
- Optimized performance when the `uc.flex.allow-addons-to-change-toolbar-color` option is enabled, improving speed by 1.4x compared to v1.0.2.

**v1.0.2**:
- Improve URL bar switcher and chicklet visuals.  
- Add option `uc.flex.allow-addons-to-change-toolbar-color` to allow themes and addons to customize toolbar background image and color.  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/allow-addons-to-change-toolbar-color.webp" alt="allow-addons-to-change-toolbar-color" width="96%" />

**v1.0.1**:
- Fixed the issue where the tracking protection icon in the URL bar was not hidden.
- Added `uc-pdf.js.css`.
- Added LICENSE file.

**v1.0.0**:
- Performance has improved dramatically, running 100x faster than previous versions. Opening the context menu now only adds **16ms** of latency compared to the default interface.

> [!IMPORTANT]
> If you previously used FlexFox on Firefox versions earlier than v133, reset all settings by navigating to `about:config`, searching for `uc.flex.`, and removing all entries before updating.

<a href="#updates-top-1.0">🔝 Back to top of this section</a>
</details>