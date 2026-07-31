# 🗂 過去の更新履歴

このページには、FlexFox の過去バージョンに関する更新履歴がまとめられています。  
最新の変更については、README をご確認ください。

<a id="updates-top-6.5"></a>
<details>
<summary>📦 <b>v6.5.xの更新</b></summary>

**v6.5.7**

* Sidebery のナビゲーションバーの垂直レイアウトに対応しました。
  * 垂直レイアウト専用のスタイルを追加し、アイコンの位置ずれやピン留めタブが途中で切れる問題を修正しました。
  * Sidebery の設定（歯車アイコン）から、**ナビゲーションバー** > **レイアウト** > **垂直** を選択すると有効にできます。
  * 必要に応じて `uc.flex.increase-sidebery-expanded-width` も有効にしてください。垂直ナビゲーションバーは展開時のサイドバー幅を 44px 使用するため、タブタイトルの表示領域が狭くなり、ピン留めタブの列数も減る場合があります。たとえば、5 列に設定していても 4 列になることがあります。このオプションを有効にすると展開幅が広がり、従来とほぼ同じタブ領域を確保できます。  
  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/FlexFox/assets/sidebery-navbar-dark.webp" width="31%">&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/yuuqilin/media-assets/FlexFox/assets/sidebery-navbar-light.webp" width="31%">  
* `uc.flex.style-urlbar = 4` の使用時に、アドレスバーのブックマーク用スターアイコンが表示されなくなる問題を修正しました。
* `browser.nova.enabled` の有効時に、ブックマークツールバーと Sidebery を展開できなくなる問題を修正しました。
  * Nova UI は現在も開発中で、仕様やデザインが変更される可能性があります。FlexFox は現時点では Nova UI に対応しておらず、この修正は基本機能を維持するための暫定的なものです。
* Firefox Beta v153 の変更により、`window.svg` アイコンが変形していた問題を修正しました。 [Bug 2032240](https://bugzilla.mozilla.org/show_bug.cgi?id=2032240)
* Firefox Nightly v154 の変更により発生していた複数のレイアウト問題を修正しました。 [Bug 2046942](https://bugzilla.mozilla.org/show_bug.cgi?id=2046942)

## **v6.5.6**

### 更新

* Sidebery の動作と表示の一貫性を改善しました。

  * Sidebery の展開・折りたたみアニメーションをより滑らかにし、レイアウト処理の負荷を軽減しました。
  * 検索ボックスの展開・折りたたみ時に発生していた反動のような動きを修正し、幅を下のタブ一覧と揃えました。
  * 分割ビュー使用時の角丸処理を改善しました。Sidebery に隣接するウェブコンテンツのみ隣接側の角を直角にし、もう一方の分割ビューは四隅の角丸を維持するようになりました。
  * `uc.flex.sidebery-allow-resizable-width` を有効にした折りたたみ状態で、閉じるボタンとツリー分岐の展開ボタンの位置を調整し、タブアイコン付近での誤クリックを減らしました。
  * `uc.flex.sidebery-allow-resizable-width` を有効にした折りたたみ状態で、ナビゲーションバーのタブパネルを正しく展開できない問題を修正しました。
  * 角丸ウェブコンテンツの余白を有効にしている場合に、Sidebery のパネル設定ダイアログで上側と側面の余白が消えていた問題を修正しました。

* `uc.flex.enable-rounded-web-content` の動作を改善し、サイドバーパネルの下側余白をウェブコンテンツ領域と揃えるようにしました。これにより、両方の高さが視覚的に揃います。

### 変更

* ネイティブ垂直タブが折りたたまれている間は、リサイズ用の分割線を表示しないようにしました。分割線はサイドバー展開時のみ表示され、折りたたみ時の見た目がよりすっきりします。

### 修正

* v6.5.0 で発生した回帰を修正しました。`uc.flex.sidebery-allow-resizable-width` と `Lock Sidebery` を同時に有効にすると、ピン留めタブが自動的に折り返されない問題がありました。

* v6.5.3 で発生した回帰を修正しました。Sidebery の新しいタブボタンの左右に影がはみ出して表示される問題がありました。

* Firefox Beta v153 の変更により、PDF ツールバーの自動非表示が機能しなくなっていた問題を修正しました。 [Bug 2045670](https://bugzilla.mozilla.org/show_bug.cgi?id=2045670)

* Firefox Beta v153 の変更により、`view-opentabs.svg` アイコンが変形していた問題を修正しました。 [Bug 2032258](https://bugzilla.mozilla.org/show_bug.cgi?id=2032258)

* Firefox Nightly v154 の変更により、Sidebery の展開時にタブが上下に揺れる問題を修正しました。 [Bug 2048146](https://bugzilla.mozilla.org/show_bug.cgi?id=2048146)

* Firefox Nightly v154 で追加された App メニューの「PDF を編集...」項目にアイコンを追加しました。 [Bug 2047915](https://bugzilla.mozilla.org/show_bug.cgi?id=2047915)

## **v6.5.5**

![プレビュー: about:config の設定項目説明](https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/about-config-preference-descriptions.webp)

### 新機能

- `about:config` ページの使いやすさを改善しました。
  - FlexFox のバージョン表示を中央に配置し、バージョン番号を確認しやすくしました。
  - FlexFox 設定項目一覧の右側に、対応する短い説明を表示するようにしました。
  - 設定項目の説明は完全な `uc.flex` 一覧に合わせて配置されます。対応を保つには、`user.js` をインポートするか、すべての FlexFox 設定項目を手動で追加してください。

- PowerShell インストーラーを刷新しました。
  - インストーラーは `scripts/install-flexfox.ps1` に変更されました。
  - インストール済みの FlexFox バージョンを検出し、必要な場合のみ最新リリースをダウンロードします。
  - ダウンロードしたパッケージの SHA-256 検証を追加しました。
  - Firefox プロファイル一覧から選択するか、任意のプロファイルパスを入力できるメニューを追加しました。
  - 非対話式インストール用のコマンドラインオプションを追加しました。`-ProfilePath 'path'` でプロファイルパスを指定し、`-Silent` で確認なしのインストールを実行できます。
  - 詳細は [PowerShell Script](https://github.com/yuuqilin/FlexFox#-powershell-script) をご覧ください。

- Git Pull 自動化スクリプトを更新しました。
  - Firefox プロファイル一覧から選択するか、任意の作業ディレクトリを入力できるメニューを追加しました。
  - 非対話式更新用のコマンドラインオプションを追加しました。`-ProfilePath 'path'` で作業ディレクトリを指定し、`-Silent` で確認なしの更新を実行できます。
  - ユーザーが変更したファイルの保持と、Git 競合発生時の処理を改善しました。
  - 詳細は [Git Pull](https://github.com/yuuqilin/FlexFox#-git-pull) をご覧ください。

### 互換性のない変更

- `uc.flex.show-flexfox-version-info-in-about-config` の設定タイプを真偽値から整数値へ変更しました。
  - `0`: FlexFox のバージョン情報を表示しません。
  - `1`: バージョン情報のみ表示します。
  - `2`: バージョン情報と設定項目の説明を表示します。これがデフォルトです。
  - 既存の設定を削除してから、同じ名前で新しい設定を作成し、種類に「整数値」を選択してください。

### 更新

- インストール手順を簡略化するため、`user.js` を `scripts` フォルダーからルートフォルダーへ移動しました。

### 削除

- ルートフォルダーの `deploy-userchrome.ps1` を削除しました。

**v6.5.4**

* URLバーのテキスト中央揃えを有効にしている場合に、URLバーのズーム表示ボタン周辺の間隔が詰まりすぎる問題を修正しました。
* 現在のセットアップ手順との混同を避けるため、プロジェクト内に残っていた古いSidebery用スタイルファイルを削除しました。
* READMEの内容を整理し、設定オプションを探しやすくし、実用的な使用ガイドを追加する形でドキュメントを見直しました。

**v6.5.3**

* アドレスバーのボタンサイズと間隔を調整し、より整った配置になるよう改善しました。
* Nightly v153 の変更により、アドレスバーのボタン位置がずれる問題を修正しました。([Bug 2039721](https://bugzilla.mozilla.org/show_bug.cgi?id=2039721))
* Nightly v153 の変更により、ネイティブ垂直タブ使用時に FlexFox のスタイルが完全に機能しなくなる問題を修正しました。([Bug 1904860](https://bugzilla.mozilla.org/show_bug.cgi?id=1904860))
* 水平タブモードで「Sidebar Stripe」を展開した際に背景が消失して透明になる、v6.0.7 で発生したデグレードを修正しました。
* 水平タブモードで `uc.flex.style-sidebar-button = 3` を使用した際、アイコンがグレースケール表示になる、v6.5.0 で発生したデグレードを修正しました。
* Sidebery でツリーガイドラインが重複して表示される問題、およびガイドラインが途切れる問題を修正しました。
* Sidebery の「スタイルエディター」内に古いスタイルが残っている場合、`uc.flex.sidebery-disable-icon-scaling` オプションが正常に動作しなくなる問題を修正しました。
FlexFox v6 は引き続き旧バージョンのスタイルとの互換性を維持していますが、将来的な競合を防ぎ、重複したスタイル処理を減らしてパフォーマンスを向上させるため、旧スタイルの削除を強く推奨します。
Sidebery のナビゲーションバー → 設定（歯車アイコン）→ スタイルエディター に進み、「サイドバー」および「グループページ」のタブ内に残っている旧スタイルをすべて削除してください。
v6 における互換性変更の詳細については、v6.0.0 のリリースノートをご参照ください。
https://github.com/yuuqilin/FlexFox/releases/tag/v6.0.0

**v6.5.2**

* ネイティブ垂直タブの折りたたみモード時のレイアウトに対応しました。折りたたみモードはサイドバーボタンから切り替えられます（アイコンがグレースケール表示になり、サイドバーは展開されなくなります）。
* 新しい設定項目 `uc.flex.sidebery-disable-icon-scaling` を追加しました。`true` に設定すると、Sidebery のピン留めタブおよびタブパネルのアイコン拡大表示を無効化できます。
* Sidebery の最上位タブが展開時に追加されていた余分なインデントを削除しました。 (#35)
* Sidebery の最上位タブにツリーガイドラインが二重表示される問題を修正しました。 (#35)
* macOS における Sidebar Button アイコンの配置および間隔の問題を修正しました。 (#35)

**v6.5.1**

* Beta v152 で導入された、ブックマークメニューのブラー効果が消失し、パネルの枠線カラーがはみ出して表示される問題を修正しました。([Bug 2017979](https://bugzilla.mozilla.org/show_bug.cgi?id=2017979))
* macOS における Sidebar Button の位置を調整しました。(#35)

**Credits**

以下は、v6.5 のリリースノートに掲載した **🎬 Feature Showcase Video** で使用したリソースのクレジットです。初版のリリースノートで記載が漏れていたため、動画内で使用したテーマ、壁紙、ソフトウェア、音楽の出典を補足いたします。

**Firefox テーマ**

* Animated│Geometric Hexagon

  * https://addons.mozilla.org/firefox/addon/animated-geometric-hexagon

* Black Rain (Animated) Night Edition

  * https://addons.mozilla.org/firefox/addon/blk-r-animated-night-edition

**ライブ壁紙ソフトウェア**

* Lively Wallpaper

  * https://github.com/rocksdanister/lively

**静止画壁紙**

* Opera GX

  * https://www.opera.com/gx

**ライブ壁紙**

* Summer Village Coastal Live Wallpaper

  * https://moewalls.com/lifestyle/summer-village-coastal-live-wallpaper

**BGM**

* Malmen, Joule - "Tomorrow Without You" (XM, 2009) [Oscilloscope Visualization]

  * https://www.youtube.com/watch?v=5kwlIAVPYmg

## 🦊 v6.5.0 シリーズ – メジャーアップデート

### 🎬 機能紹介動画

v6.5 の新機能紹介動画:

https://github.com/user-attachments/assets/64be5a0e-f97e-4257-aac8-63245791d07b

より高画質で視聴する場合:

[YouTube Link](https://www.youtube.com/watch?v=lhf1mpXDIOM)

### 🧊 改善: Mica バックドロップがすべてのテーマで利用可能に

* `uc.flex.browser-mica-force-enabled-on-all-themes` を追加:

  * Firefox の Mica バックドロップは、既定では `システムテーマ — 自動` の場合のみ有効です。
  * このオプションを有効にすると、すべてのテーマで Mica を利用できます。
  * Windows のライト / ダークテーマ設定と Mica を切り離し、現在の Firefox テーマカラーと組み合わせて利用できます。
  * Firefox ネイティブ設定 `widget.windows.mica` を有効にする必要があります。

### 🖼️ 改善: アニメーション壁紙に対応

* `uc.flex.browser-wallpaper-enabled` を拡張:

  * 壁紙は複数の画像形式に対応し、アニメーション画像も利用できます。
  * JPG / WebP / PNG / APNG / AVIF / GIF / Animated WebP:

    * ファイル名を `main-image-*.jpg` に変更します。`*` は `1-9` のインデックス番号です。
    * 拡張子は常に `.jpg` を使用します。
    * `../icons/wallpaper/` に配置します。
  * SVG:

    * ファイル名を `main-image-*.svg` に変更します。
    * 拡張子は `.svg` である必要があります。
    * `uc.flex.browser-wallpaper-svg-enabled` を有効にする必要があります。
  * アニメーション壁紙素材は [Motion Backgrounds](https://motionbgs.com/) から入手できます。
  * [FFmpeg](https://ffmpeg.org/) または [ScreenToGif](https://github.com/NickeManarin/ScreenToGif/) を使用して MP4 をアニメーション WebP に変換できます。
  * 壁紙には既定で Mica の見た目を再現するための Acrylic ブラー効果が適用されます。
  * ぼかしのない壁紙を表示するには `uc.flex.browser-wallpaper-acrylic-disabled` を有効にしてください。

### 🖼️ 改善: 現在のテーマ背景を壁紙として使用可能に

* `uc.flex.browser-wallpaper-index` を拡張:

  * 値の範囲を `1-9` から `0-9` に拡張しました。
  * 既定値は `0` に変更されました。
  * `0` を指定すると、現在の Firefox テーマの背景画像をブラウザー全体の壁紙として使用します。
  * `1-9` を指定すると、現在のテーマカラーと組み合わせてカスタム壁紙を利用できます。

* `uc.flex.browser-wallpaper-align-horizontal` を追加:

  * 壁紙をウィンドウサイズに合わせてトリミングする際の水平方向の配置を設定します。
  * 文字列値:

    * `'auto'` または `'0'` = 自動 (既定)
    * `'left'` または `'1'` = 左寄せ
    * `'center'` または `'2'` = 中央揃え
    * `'right'` または `'3'` = 右寄せ

### 👁️ 改善: 透明ページを修正する軽量機能

* ショートカットとツールバーボタン `Solid Page` を追加:

  * サイドバーや Web コンテンツ領域に Mica や壁紙を表示するには、`browser.tabs.allow_transparent_browser` を有効にする必要があります。
  * 有効化すると、一部のサイトでは背景色がなくなり完全に透明になる場合があります。
  * この副作用により、Mica や壁紙機能は日常利用では実用性が低くなっていました。
  * [UltimaDark](https://addons.mozilla.org/firefox/addon/ultimadark/) や [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) を利用すると修正できます。
  * ただし、これらの拡張機能はページ読み込み速度に影響する場合があります。
  * v6.5 では軽量な修正機能 `Solid Page` を追加しました。
  * サイトごとの設定は記憶できませんが、ワンクリックで実色背景へ切り替えられます。
  * パフォーマンスへの影響はありません。
  * 使用するには [UserChrome Toggle Extended](https://addons.mozilla.org/firefox/addon/userchrome-toggle-extended/) をインストールし、下の画像を参考に設定してください。
  * 左上の `Apply changes` を押して設定を適用してください。
  * 既定のショートカットは <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>6</kbd> です。必要に応じて歯車ボタンのメニュー内にある **拡張機能のショートカットキーの管理** から変更できます。

    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/userchrome-toggle-extended-solid-page.webp" alt="userchrome-toggle-extended-solid-page.webp" width="50%" />  

* `uc.flex.browser-solid-page-color-scheme` を追加:

  * `Solid Page` のカラースキームを設定します。
  * 値:

    * `0` = 強制ダーク
    * `1` = 強制ライト (既定)
    * `2` = Firefox の「ウェブサイトの外観」設定に従う

### 📄 改善: Mica と壁紙を表示できるページを拡充

* すべての Firefox 組み込み `about:` ページが Mica と壁紙に対応しました。
* 一覧は `about:about` で確認できます。
* Sidebery のグループページにも対応しました。

### 🛠️ 修正

* macOS で信号機ボタンが消える問題を修正しました。 (#35)
* macOS でサイドバーボタンのスタイルが適用されない問題を修正しました。
* macOS で水平タブが展開できない問題を修正しました。
* ツールバーやサイドバー展開時の背景が透明になる複数の問題を修正しました。
* ブックマークツールバーが `常に表示する` 以外の場合に発生する複数のレイアウト問題を修正しました。
* 水平タブと新しいサイドバーを併用した際の複数のレイアウト問題を修正しました。
* v6.0.7 の回帰により ESR v140 の URL バーボタンスタイルが失われる問題を修正しました。
* Firefox Beta v152 の変更によるサイドバーボタンスタイルの問題を修正しました。[Bug 2028947](https://bugzilla.mozilla.org/show_bug.cgi?id=2028947)
* Firefox Nightly v153 の変更による `about:` ページのスタイル問題を修正しました。[Bug 1987439](https://bugzilla.mozilla.org/show_bug.cgi?id=1987439)

### ⚡ 最適化

* 大規模なコードリファクタリングを行い、複雑さを軽減して保守性を向上させました。
* ただし、目立ったパフォーマンス向上はありません。

<a href="#updates-top-6.5">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-6.0"></a>
<details>
<summary>📦 <b>v6.0.xの更新</b></summary>

**v6.0.8**

- v150 の変更により、カスタム壁紙機能が動作しなくなっていた問題を修正しました。[Bug 2005854](https://bugzilla.mozilla.org/show_bug.cgi?id=2005854)
- `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar = 3` と `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs = 1` を同時に有効化した際に、ブックマークツールバーの背景画像がずれる問題を修正しました。
- 新しいタブページおよびアドオンマネージャーのスタイルを調整しました。
- コンテキストメニュー項目のアイコンを追加しました。

**v6.0.7**

- v149 の不具合により、「タブ読み込み中の白い背景のちらつきを防ぐ」機能が動作しなくなっていた問題を修正しました。[Bug 2027798](https://bugzilla.mozilla.org/show_bug.cgi?id=2027798)
- v150 の変更により、水平タブモードでナビゲーションバーを展開した際に、テーマの背景画像が表示されなくなる問題を修正しました。[Bug 1952602](https://bugzilla.mozilla.org/show_bug.cgi?id=1952602)
- v151 の変更により、Search Mode Switcher のスタイルが適用されなくなっていた問題を修正しました。[Bug 1998985](https://bugzilla.mozilla.org/show_bug.cgi?id=1998985)
- v151 の変更により、URL バーのスタイルが適用されなくなっていた問題を修正しました。[Bug 2008598](https://bugzilla.mozilla.org/show_bug.cgi?id=2008598)
- v151 の変更により、`uc.flex.menu-item-spacing` オプションおよびパネルのスタイルが動作しなくなっていた問題を修正しました。[Bug 2019097](https://bugzilla.mozilla.org/show_bug.cgi?id=2019097)
- v152 の変更により、Findbar ボタンのホバー時のハイライトが表示されなくなっていた問題を修正しました。[Bug 2017970](https://bugzilla.mozilla.org/show_bug.cgi?id=2017970)
- v152 の変更により、タブにカーソルを合わせた際の背景色トランジションアニメーションが動作しなくなっていた問題を修正しました。[Bug 2023619](https://bugzilla.mozilla.org/show_bug.cgi?id=2023619)
- Nightly v152 の変更により、ツールバーの背景色が消失し、テーマの背景画像がずれる問題を修正しました。[Bug 2034495](https://bugzilla.mozilla.org/show_bug.cgi?id=2034495)
- 水平タブモードでブックマークツールバーを展開した際に、下部のアウトラインがずれる問題を修正しました。
- `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar = 3` 使用時に、ブックマークツールバーの背景画像がずれる問題を修正しました。
- 最近の Firefox バージョンで追加された複数のメニュー項目にアイコンを追加しました

**v6.0.6**

- 改善: Web コンテンツにアウトライン（`uc.flex.style-web-content-outline = 2`）を適用した際、自動非表示のブックマークツールバーを展開しても上部の枠線が覆われないようにしました。
- 修正:
  - ネイティブ垂直タブが展開できない問題を修正しました。（Nightly v150、[Bug 2013773](https://bugzilla.mozilla.org/show_bug.cgi?id=2013773)）
  - コンテキストメニューのアイコンに `uc.flex.style-sidebar-stripe-color` の色が適用されない問題を修正しました。（Beta v149、[Bug 2012180](https://bugzilla.mozilla.org/show_bug.cgi?id=2012180)）
  - 「分割ビュー」での「ページ内検索」のチェックボックスを再表示しました。（Release v147、[Bug 1987142](https://bugzilla.mozilla.org/show_bug.cgi?id=1987142)）
- 一時的な対応: `uc.flex.enable-rounded-web-content` を有効にしている場合、Web コンテンツの角丸が完全に適用されない問題を一時的に緩和しました。

**v6.0.5**

* Firefox v148 の変更により発生した回帰を修正しました。新しいタブページの検索ボックスのスタイルが適用されなくなっていました。([Bug 2002027](https://bugzilla.mozilla.org/show_bug.cgi?id=2002027))
* `uc.flex.style-urlbar-center-text` を有効にした際のアドレスバーのテキスト中央配置の計算方法を調整しました。

## v6.0.4

### ✨ 新機能（ネイティブ垂直タブおよび Sidebery のみ）

![Image](https://github.com/user-attachments/assets/596ef515-6d39-4a00-a7eb-c7e60c13f68d)

* 新しいオプション `uc.flex.style-tab-items-add-hover-trail`（Boolean）を追加:

  * タブにホバー時のトレイル効果を制御します。
  * これまでは `uc.flex.style-tab-items = 2` の場合にのみ有効でした。
  * 現在は、任意のタブスタイルで独立して有効化または無効化できます。
  * デフォルトで有効。`false` に設定すると無効化できます。

**v6.0.3**
* `uc.flex.enable-rounded-web-content` を有効にした際、シャドウが誤った側に表示される問題を修正しました。

## 🦊 v6.0.2

### ⚠️ 互換性のない変更

* `uc.flex.style-urlbar` オプションの値の範囲および動作仕様を変更しました。
  * 値の範囲を従来の `0`～`4` から `1`～`4` に変更しました。値 `0` が持っていた機能は、新しいオプション `uc.flex.auto-hide-urlbar-icons` に分離されています。
  * 値 `2`～`4` に含まれていたテキスト中央揃えの機能は、新しいオプション `uc.flex.style-urlbar-center-text` に分離されました。
  * 変更後の値は、URL バーの外観のみを制御します。
    * `1` = Flat（既定、従来と同じ）
    * `2` = Inset（バーが埋め込まれたデザイン）
    * `3` = Debossed（凹んだデザイン）
    * `4` = Seamless（ナビゲーションバーと一体化したデザイン）

### ✨ 新機能

* `uc.flex.auto-hide-urlbar-icons` (Boolean) を追加しました。既定で有効で、アドレスバーのアイコンを自動的に非表示にし、アドレスバーにカーソルを合わせると左右からスライドするアニメーションで表示されます。
* `uc.flex.style-urlbar-center-text` (Boolean) を追加しました。URL バーのテキストを中央揃えにします。

### 🛠️ 修正

* `uc.flex.style-urlbar` を `4` に設定した場合に、Trust Panel アイコンが非表示にならない問題を修正しました。
* `uc.flex.style-tab-items` を `2` に設定した場合に、Sidebery の下部ボタンでホバー時のハイライトが表示されない問題を修正しました。 (#31)
* `uc.flex.show-pin-tabs-separator-in-expanded-state` が有効な場合に、ピン留めタブの区切り線をカーソルで展開するとピン留めタブがずれる問題を修正しました。
* Firefox Nightly v148 の変更により、サイドバートグルボタン（Firefox ロゴ）および検索バーのボタンで背景色とホバー時のハイライトが表示されなくなる問題を修正しました。 ([Bug 2008041](https://bugzilla.mozilla.org/show_bug.cgi?id=2008041))

**v6.0.1**
- Sidebery の **密度** を **デフォルト** 以外に設定した際に発生していたレイアウトや表示の不整合を修正しました。

## 🦊 v6.0.0 – 主要機能アップデート

> [!IMPORTANT]
> **今回のアップデートには互換性のない変更が含まれています。** いくつかのオプションが廃止または変更され、古い Sidebery スタイルは使用されなくなりました。アップデートの前に、この変更履歴をよくお読みください。
>
> アップデート後は、競合を防ぐために **必ず Sidebery のスタイルエディターから古いスタイルを削除してください。**
> **Sidebery のナビゲーションバー → 設定（歯車アイコン） → スタイルエディター** に進み、**「サイドバー」** と **「グループページ」** のタブ内に残っている旧スタイルをすべて削除してください。

---

### 🎨 新機能: 10 種類のカラーテーマ

![Image](https://github.com/user-attachments/assets/f5b4550d-8bd6-4f41-8206-7114399d69fe)

* `uc.flex.style-sidebar-stripe-color` を追加:

  * サイドバーのストライプ、サイドバーボタン（Firefox ロゴ）、ブックマークスターアイコンの色を制御します。
  * ダークモードでは、タブの枠線、背景、ハイライト、そして Sidebery のナビゲーションアイコンにも適用されます。
  * 値: `0` = クラシック（従来バージョンと同じ・デフォルト）; `1` = レッド; `2` = オレンジ; `3` = イエロー; `4` = グリーン; `5` = シアン; `6` = ブルー; `7` = バイオレット; `8` = パープル; `9` = ピンク; `10` = グレー

* `uc.flex.style-sidebar-stripe-color-apply-to-all-icons`（Boolean）を追加:

  * サイドバーストライプの色をすべてのアイコンに適用します。
  * ダークモードでは、アドレスバーや Web 領域の枠線にも適用されます。
  * また、このオプションは `uc.flex.revert-to-original-bookmark-star-icon` が有効な場合でも、Firefox デフォルトのブックマークスターアイコンの色を上書きします。

* `uc.flex.style-sidebar-stripe-color-use-gradient`（Boolean）を追加:

  * `uc.flex.style-sidebar-stripe-color` で選択した色に基づいたグラデーション表現を適用します。
  * このグラデーションは、サイドバーストライプ、サイドバーボタンアイコン（Firefox ロゴ）、ブックマークスターアイコン、そしてブックマークフォルダアイコンに適用されます。

---

### 🗂 新機能: 「すべてのタブを表示」ボタンのアイコン

<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/b9f8d20d-aa84-4310-97df-b34506971ac6" />
<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/033c7c53-fb3f-4546-8f04-69ad0f9d7046" />
<img width="106" height="108" alt="Image" src="https://github.com/user-attachments/assets/d0932b40-5608-4797-934e-0e1c86ab6a71" />

* `uc.flex.style-all-tabs-button` を追加:

  * 「すべてのタブを表示」ボタンのアイコンを設定します。
  * 値:

    * `0` = Firefox デフォルトのアイコン
    * `1` = フィルター（従来バージョンと同じ・デフォルト）
    * `2` = シェブロン

---

### 📌 新機能: Sidebery 折りたたみ時のナビゲーションアイコン

<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/3ed3abf5-b7bb-4dd5-a0e4-99e4060ea7ee" />
<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/166ee87e-4f87-4bff-8989-49f2332e18f8" />
<img width="56" height="106" alt="Image" src="https://github.com/user-attachments/assets/aac5d1da-0b86-4d28-9db0-1e513b55ccea" />

* `uc.flex.style-sidebery-nav-icon` を追加:

  * Sidebery が折りたたまれている時に表示されるナビゲーションアイコンを設定します。
  * 値:

    * `0` = アクティブパネルのアイコンを使用（新しいデフォルト）
    * `1` = Sidebery ロゴ
    * `2` = シェブロン（以前のデフォルト）

* `uc.flex.style-sidebery-nav-icon-use-active-panel-color`（Boolean）を追加:

  * 現在のアクティブパネルの色をナビゲーションアイコンに適用します。

---

### 📑 新機能: タブの枠線・背景スタイル

<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/7f4b1374-a183-46f5-86e3-810a88d5a62a" />
<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/9717eac6-f2d7-4752-95ec-d64b222dc08a" />
<img width="276" height="298" alt="Image" src="https://github.com/user-attachments/assets/99f9f4e6-60d5-4be0-9589-51d108ec199b" />

*(ネイティブ垂直タブおよび Sidebery のみ)*

* `uc.flex.style-tab-items` を追加:

  * タブ項目の見た目を設定します。
  * 値:

    * `1` = ピン留めタブ： 枠線のみ、背景なし。ライトテーマではアドレスバーの枠線色と一致し、ダークテーマではサイドバーストライプの色と一致します。（従来バージョンと同じ・デフォルト）

    * `2` = ピン留めタブ： 背景のみ、枠線なし。ライトテーマではアドレスバーの背景色と一致し、ダークテーマではサイドバーストライプの色と一致します。

      タブ： すべてのタブに滑らかなホバーアニメーションが適用され、枠線とハイライトにはサイドバーストライプの色が使用されます。

---

### 🗃 新機能: タブグループスタイル

![Image](https://github.com/user-attachments/assets/631e6805-63c3-432d-9988-e551c62f01c7)

*(ネイティブ垂直タブのみ)*

* `uc.flex.style-tab-groups` を追加:

  * タブグループの見た目を設定します。
  * 値:

    * `0` = ツリーレイアウト（展開/折りたたみインジケーターなし）
    * `1` = ツリーレイアウト（三角形のインジケーター付き、従来のデフォルト）
    * `2` = ボックスレイアウト（フォルダアイコン付き）

* `uc.flex.style-tab-groups-add-transition` を追加:

  * タブグループの展開・折りたたみ時のトランジションと、インジケーターの回転アニメーションを設定します。
  * 値:

    * `0` = トランジションなし
    * `1` = 展開/折りたたみトランジションを有効化
    * `2` = トランジション + 回転インジケーター（デフォルト）

* `uc.flex.style-tab-groups-center-label-text`（Boolean）を追加:

  * タブグループのラベルテキストを中央揃えにします。

---

### ⚠️ 互換性のない変更

#### 廃止

以下のオプションは廃止され、現在は効果がありません。Firefox の高度な設定（about:config）から削除してください。

* `uc.flex.style-tab-group`

  * 置き換え先:

    * `uc.flex.style-tab-groups`
    * `uc.flex.style-tab-groups-add-transition`
    * `uc.flex.style-tab-groups-center-label-text`

* `uc.flex.enable-gradient-highlight`

  * `uc.flex.style-sidebar-stripe-color-use-gradient` に置き換えられました。

* `uc.flex.revert-to-original-sidebar-icon`

  * この機能は `uc.flex.style-sidebar-button = 0` に統合されました。

---

#### 更新

* `uc.flex.style-sidebar-button`

  * 値の範囲を `1–4` から `0–4` に更新
  * `0` = Firefox デフォルトのアイコン

* `uc.flex.show-tab-count-in-alltabs-button`

  * 値の範囲を `0–4` から `0–2` に更新
  * `0` = タブ数を表示しない（デフォルト）
  * `1` = すべてのタブ数を表示
  * `2` = 読み込み済みタブのみ表示
  * アイコンの外観は `uc.flex.style-all-tabs-button` で設定します。

---

#### 削除

* これまで `sidebery-styles.json` を通してインポートしていた古い Sidebery 用スタイルは、すべて `uc-sidebery.css` に移行されました。v6 以降、FlexFox は Sidebery スタイルエディター経由で注入するスタイルに依存しなくなります。

  * 以前のバージョンからアップグレードした場合、これらのレガシースタイルは Sidebery のスタイルエディター内に残ったままになります。アップデート後は、不要な CSS の処理を避け、競合を防ぐため削除することを推奨します。
  * v6 以降は `sidebery-styles.json` は提供されません。新規導入の場合は `sidebery-settings.json` をインポートするだけで完了します。
  * その後、`uc.flex.skip-loading-uc-sidebery.css` を使用することで、FlexFox のデフォルト Sidebery スタイルを完全に無効化でき、他のカスタムスタイルとの組み合わせをより柔軟に行えます。

---

### 🛠 改善と修正

* さまざまなビジュアル改善および不具合修正。
* Nightly v148 で追加された新機能 **Trust Panel** に対応。この機能は `browser.urlbar.trustPanel.featureGate` により制御されており、v148 ではデフォルトで有効化される予定です。
* Nightly v148 で発生したリグレッションを修正：ネイティブ垂直タブでピン留めタブにホバーした際、サイドバーが展開状態を維持できず、自動的に折りたたまれてしまう問題です。
  関連: [Bug 2000063](https://bugzilla.mozilla.org/show_bug.cgi?id=2000063)

<a href="#updates-top-6.0">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-5.7"></a>
<details>
<summary>📦 <b>v5.7.xの更新</b></summary>

**v5.7.5**
* `uc.flex.disable-sidebery-autohide` または `Lock Sidebery` を有効にした際に、タブグループの展開・折りたたみアニメーションが動作しなくなる問題を修正しました。
* タブグループのラベルを中央揃えにして文字を入力していない場合、展開・折りたたみインジケーターが中央に配置されない問題を修正しました。
* Sidebery のナビゲーションバーと固定タブパネルのレイアウト間隔を調整し、Sidebery の検索バーのレイアウトに対応しました。また、検索バーに展開・折りたたみアニメーションを追加しました。

**v5.7.4**
* v5.7.3 で発生していた、タブグループ内で「分割ビュー」の背景がはみ出してしまう不具合を修正しました。

**v5.7.3**
* v5.7.1 で発生していた「分割ビュー」の高さが正しく表示されない不具合を修正しました。
* タブグループ内の「分割ビュー」に展開と折りたたみのアニメーションを追加しました。アニメーションは `uc.flex.style-tab-group` を `2` または `4` に設定している場合に有効になります。

**v5.7.2**
* v5.7.1 で発生していた、タブグループ内のタブの高さが正しく表示されない不具合を修正しました。

**v5.7.1**
* v5.5.4 で発生していた不具合を修正しました。タブグループの展開・折りたたみアニメーションを無効にしている場合、折りたたんだ際に下部へ余計な空白が生じ、タブやタブグループの間隔が不揃いになる問題がありました。
* タブグループの展開・折りたたみアニメーションを改善し、より自然で滑らかな動きになるよう調整しました。

**v5.7.0**

**新機能**

* `uc.flex.style-web-content-outline` を追加しました。Web コンテンツ領域の枠線を設定できます（`0`～`2`）:
  * `0` = 枠線なし（既定）
  * `1` = 「分割ビュー」でフォーカス中のコンテンツにのみ強調枠線を表示
  * `2` = すべてのコンテンツに薄い枠線を表示

**変更点**

* `uc.flex.revert-to-original-flat-corner-style` をブール値から数値（`0`～`3`）に変更し、動作を拡張しました。
  * Firefox v145 で既定の角丸が 4px から 8px に変更されたため、このオプションで旧仕様の角丸に戻せます。
  * 旧バージョンから更新する場合は、従来のオプションを削除し、新しい数値オプションとして登録し直してください。
  * `0` = URL バーと検索バーに FlexFox の角丸（9999px、既定）を適用
  * `1` = すべての要素を v145 以降の 8px 角丸に統一
  * `2` = すべての要素を v145 以前の直角（4px）に統一
  * `3` = URL バーと検索バーのみ FlexFox の角丸、その他は直角に設定
* `uc.flex.style-urlbar` の範囲を `1`～`4` から `0`～`4` に拡張しました。
  * `0` = スタイル `1` と同じレイアウトですが、URL バー内のアイコンが自動的に非表示になりません。
* `uc.flex.max-visible-horizontal-pinned-tabs` の範囲を `1`～`5` から `0`～`5` に拡張しました。
  * `0` にすると水平タブモードでのピン留めタブの自動折りたたみが無効になります。

**互換性**

* Firefox v146 の 「分割ビュー」 に水平タブモードでも対応しました。
  FlexFox は縦型タブと横型タブのどちらでも分割ビューを利用できます。

**修正**

* v5.0.2 のロールバックにより、`uc.flex.enable-rounded-web-content` 無効時に左上の角丸が欠け、色がはみ出す問題を修正しました。
* Firefox Nightly v147 の変更によって発生した角丸欠落と色のにじみを修正しました。

**補足**

* v5.6.2 で追加された `uc.flex.enable-translucent-urlbar-popup-and-menus` は、Mica やカスタム壁紙を使用していない状況でも、URL バーとメニューに半透明の背景を適用できます。前回の更新ログでは触れていませんでしたが、この背景の透明度は Mica 使用時と同様に、`uc.flex.browser-mica-transparency-level` で調整できます。数値範囲は `0`〜`4`、デフォルトは `2`、数値が大きいほど透明になります。

下の動画では、Web コンテンツ領域の枠線効果、v145 以前の角丸なし UI の再現、URL バーとメニューの透明度調整など、v5.7.0 のいくつかのオプションを紹介しています。

https://github.com/user-attachments/assets/b9bfb50c-f7e2-45bc-8959-9f6ed51a6a87

**v5.6.2**
* `uc.flex.enable-translucent-urlbar-popup-and-menus` を追加：URL バーのポップアップや各種メニューに半透明とぼかしの背景を適用します。通常、FlexFox は Mica またはカスタム壁紙を使用している場合のみこれらの効果を有効化しますが、このオプションを使えば Mica や壁紙がなくても半透明のポップアップとメニューを使用できます。すでに Mica またはカスタム壁紙を有効にしている場合は設定する必要はありません。
* v146 の新機能「リンク先をプレビュー」に対応しました。
* 右クリックメニューの新しい項目「Google Lens で画像を検索」、「分割ビューを追加」、「リンク先をプレビュー」、「ノートを追加」のアイコンを追加しました。
* v146 の変更により、垂直タブ使用時の「分割ビュー」が動作しなくなっていた問題を修正しました。 [Bug 1991763](https://bugzilla.mozilla.org/show_bug.cgi?id=1991763)
  * 「分割ビュー」は v145 では利用できません。v146 以降では、ネイティブ設定 `browser.tabs.splitView.enabled` を有効化することで使用できます。
  * この機能は開発中のため、v146 と v147 では外観が少し異なります。FlexFox は v147 を基準に最適化しており、v146 でも動作しますが見た目が完全ではない場合があります。
* v146 の変更によって、水平タブ使用時にサイドバーのヘッダーを展開するとサイドバーのストライプの下部に黒い線が表示されてしまう問題を修正しました。
* Nightly v147 の変更により、`uc.flex.enable-rounded-web-content` を有効にした際に開発者ツールの影が表示されなくなる問題を修正しました。

以下の動画では、v5.6.x シリーズで追加された新機能を紹介しています。水平タブの自動非表示に追加された新モード、URL バーのポップアップとメニューの半透明化、そして Tab Split View のタブスタイルが確認できます。

https://github.com/user-attachments/assets/74a7ee92-cc47-4864-9fb2-eaf663f0a160

**v5.6.1**
* v5.6.0 で発生した不具合を修正しました。Mica と垂直タブを有効にした状態でタブグループのプレビューパネルを開くと、タブの Mica 背景が消えてしまう問題がありました。
* `uc.flex.fully-hide-toolbox`、`Hide Topbar`、`Hide All`、全画面表示モードでもタブグループのプレビューパネルが正しく表示されるようになりました。

**v5.6.0**
* `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` の動作を拡張しました。
  水平タブモードでこの設定値を `3` にすると、新しい第3モードが有効になります。
  レイアウトはモード `2` と同じですが、ナビゲーションバーにカーソルを合わせてもタブバーは表示されず、画面の最上部にカーソルが到達した時だけタブバーが表示されます。
  ブックマークツールバーやナビゲーションバーを操作した際にタブバーが意図せず表示され、カーソル位置がずれる問題を避けられます。
  タブバーを表示する判定位置は `--uc-tabstoolbar-hover-trigger-width` で調整できます。
* Firefox v145 の新機能「タブグループプレビューパネル」に、水平方向タブモードでの対応を追加しました。
  プレビューパネル内のタブを問題なく選択・切り替えでき、垂直タブ・水平タブのどちらでも一貫した動作になります。
* 上記の変更は [firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks) をベースにしています。協力いただいた **@MrOtherGuy** に感謝します。
* Mica またはカスタム壁紙使用時に、ナビゲーションバーの通知がブックマークツールバーの表示を維持できず、コンテンツ領域が不必要に切り取られてしまう問題を修正しました。
* Firefox v146 の変更が原因で、Sidebery の新しいタブボタン下部に隙間が生じていた問題を修正しました。
* Firefox v147 の変更により、コンテンツ領域の角丸とシャドウが無効化されていた問題を修正しました。関連バグ: [Bug 1941635](https://bugzilla.mozilla.org/show_bug.cgi?id=1941635)

<a href="#updates-top-5.7">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-5.5"></a>
<details>
<summary>📦 <b>v5.5.xの更新</b></summary>

**v5.5.4**
* Firefox v145で追加された**タブグループのプレビューパネル**に対応しました。
  * この機能は、Firefoxの設定項目 `browser.tabs.groups.hoverPreview.enabled` で無効化できます。
* `uc.flex.style-window-controls-shrink-size` を有効にした際、Windows 11で Snap Layouts のフライアウトメニューが表示されない問題を修正しました。
* ネイティブ垂直タブにおけるピン留めタブ、通常タブ、タブグループの間隔を微調整し、より洗練された見た目にしました。
* Firefox v146で導入された**タブスプリットビュー**機能に対応しました。

**v5.5.3**
* ナビゲーションバーの自動非表示時に `uc.flex.move-window-controls-to-left` が無効になる問題を修正。
* 複数のウィンドウ関連オプション併用時のツールバーアイコンの間隔を調整。
* タスクバータブの余白と配置を改善（角丸コンテンツや水平タブ使用時）。
* ネイティブタブの右クリックメニューに AI 項目のアイコンを追加。

**v5.5.2**
* `uc.flex.move-urlbar-popup-to-center` を有効にした際、全画面表示または `Hide Topbar` モードで URL バーのトランジションアニメーションが消えてしまう問題を修正しました。
* 水平タブレイアウト時に、サイドバーのヘッダー枠線の色が Sidebery と一致しない問題を修正しました。
* 以下の動画は、v5.5.x 系で追加された複数の UI オプションを組み合わせて実現できる外観を紹介しています。

https://github.com/user-attachments/assets/76110885-18c4-4667-87b3-bb7f7764d452

**v5.5.1**
* `uc.flex.remove-sidebar-stripe` を有効にした際、Sidebery パネルの上下の境界線の色が一致しない問題を修正しました。
* `uc.flex.move-urlbar-popup-to-center` を有効にして水平タブを使用している場合に、URL バーのアニメーション遷移が消える問題を修正しました。
* Nightly v145 の更新により発生した、縦型タブのタブグループラベルの角丸が他のタブと一致しない問題を修正しました。 [Bug 1989112](https://bugzilla.mozilla.org/show_bug.cgi?id=1989112)
* Nightly v145 の更新により発生した、URL バーのアイコンの角丸が消える問題を修正しました。 [Bug 1992450](https://bugzilla.mozilla.org/show_bug.cgi?id=1992450)
* 新しいオプション `uc.flex.enable-rounded-web-content-at-sidebery-corner` を追加しました。`uc.flex.enable-rounded-web-content` が有効な場合、Sidebery のカラーストライプ側の角にも角丸効果を適用します。

**✨ FlexFox v5.5.0 – UI / UX の改善**

* `uc.flex.style-sidebar-button` を追加。サイドバー切り替えボタンのアイコンを変更可能 (`1`～`4`)。
  * `1` = Firefox Master Brand Logo（既定、従来と同じ）
  * `2` = Firefox Browser Logo
  * `3` = Firefox System 1 Logo
  * `4` = Mozilla Flag Symbol
* `uc.flex.style-toolbar-bgcolor` を追加。ナビゲーションバーとサイドバーの背景色を変更可能 (`1`～`2`)。
  * `1` = Tokyo Night テーマ（既定、従来と同じ）
  * `2` = Firefox Acorn Design
* `uc.flex.style-urlbar` を追加。URLバーの外観を切り替え可能 (`1`～`4`)。
  * `1` = Flat（既定、従来と同じ）
  * `2` = Inset（バーが埋め込まれたデザイン、中央揃えの文字）
  * `3` = Debossed（凹んだデザイン、中央揃えの文字）
  * `4` = Seamless（ナビゲーションバーと完全に一体化、中央揃えの文字）
* `uc.flex.move-urlbar-popup-to-center` を追加。URLバーのポップアップ位置を調整 (`0`～`2`)。
  * `0` = 無効（既定）
  * `1` = フォーカス時に中央へ移動
  * `2` = 入力中のみ中央へ移動
* `uc.flex.dim-urlbar-popup-backdrop` の背景暗化効果を新しい挙動に合わせて更新 (`0`～`2`)。
  * `0` = 暗化なし（既定）
  * `1` = 35% 暗化
  * `2` = 50% 暗化
* `uc.flex.style-window-controls` を追加。ウィンドウコントロールのアイコンを変更可能 (`1`～`3`)。
  * `1` = Traffic Light Buttons（既定、従来と同じ）
  * `2` = Yosemite Window Buttons
  * `3` = Yosemite GTK テーマ
* `uc.flex.style-window-controls-shift-up` を追加。ウィンドウコントロールをわずかに上方向へ移動（既定値: `False`）。
* `uc.flex.style-window-controls-shrink-size` を追加。ウィンドウコントロールを小型化（既定値: `False`）。
* `uc.flex.move-window-controls-to-left` を追加。ウィンドウコントロールをナビゲーションバーまたは水平タブバーの左端へ移動（既定値: `False`）。

  * 注: `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` が有効で、かつ `uc.flex.restore-window-controls-on-tabbar` が無効の場合、この設定は反映されません。
* URLバーのポップアップのシャドウを改善。
* Findbar の外観を調整し、サイズや角の滑らかさ、陰影、アニメーションの動きを最適化。
* `uc.flex.enable-colored-bookmarks-folder-icons` が “Other Bookmarks” フォルダーに対応。
* `uc.flex.style-tab-group` のアニメーション有効時、インジケーターに回転エフェクトを追加。
* `uc.flex.style-tab-group` = `2` または `4` のとき、折りたたまれたタブが表示されない問題を修正。
* `uc.flex.remove-sidebar-stripe` と `uc.flex.show-tab-count-in-alltabs-button` を併用した際のカウント不具合を修正。
* `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` = `2` かつ `uc.flex.show-tab-close-button-on-favicon-hover` が有効な場合に、アイコンが隠れない問題を修正。
* Firefox v143 による URL バー内の検索エンジン切り替えボタンのスタイル崩れを修正（[Bug 1980913](https://bugzilla.mozilla.org/show_bug.cgi?id=1980913)）。
* その他多数のバグ修正と調整。
* `uc.flex.show-flexfox-version-info-in-about-config` が既定で有効化されました。無効にするには `False` に設定してください。

**v5.0.3**

* URL バーにフォーカスしている時は、水平タブバーが常に表示されるように改善しました。
* アクティブなタブの幅が変化する際のアニメーション速度を、`uc.flex.sidebery-fast-hover-expand` と `uc.flex.sidebery-slow-hover-expand` で調整できるようになりました。
* `uc.flex.sidebery-allow-resizable-width` を有効にして折りたたみ状態にした時の音量アイコンの位置を調整しました。
* 「カーソルを合わせた時にサイドバーを展開する」と `uc.flex.fully-hide-sidebery` を同時に有効にすると、ネイティブ垂直タブが展開できない不具合を修正しました。 (#21)
* ネイティブ垂直タブで、ピン留めタブから DOM フルスクリーンに入って終了した後にアイコンがずれる不具合を修正しました。
* タブグループ作成時に「完了」と「キャンセル」ボタンの文字が表示されない不具合を修正しました。
* v5.0.2 で発生したリグレッションを修正しました。`Lock Sidebery` と `Hide Sidebery` を同時に有効にすると、ネイティブ垂直タブが展開できなくなる問題です。
* `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` を有効にした状態で、タブバーを展開するためにカーソルを合わせた際に、タブバーとナビゲーションバーの間を移動すると点滅する問題を修正しました。
* コンテキストメニューに「Copilot」と「新しいグループにタブを追加」のアイコンを追加しました。
* ネイティブ垂直タブのタブグループの外観を変更できるオプション `uc.flex.style-tab-group` を追加しました：
  * `1`（デフォルト）：展開/折りたたみインジケーターあり、アニメーションなし
  * `2`：インジケーターあり、展開/折りたたみアニメーションあり
  * `3`：ラベル中央揃え、インジケーターなし、アニメーションなし
  * `4`：ラベル中央揃え、インジケーターなし、アニメーションあり

**v5.0.2**

* **パフォーマンス**: 一部コードをリファクタリングし、ネイティブ垂直タブの展開・折りたたみアニメーションのCPU使用率を v4.0.5 と比べて40％削減しました。Firefox標準の「カーソルを合わせた時にサイドバーを展開する」オプションと同等の性能ですが、依然として Sidebery より2倍重いです。Sidebery はネイティブ垂直タブより高速で機能豊富、バグも少なく、利用を推奨します。
* **ビジュアル**: Mica やカスタム壁紙を有効にした際に、折りたたみアニメーションで発生するゴースト（ghosting）現象を修正しました。
* **新しいオプション**: `uc.flex.restore-window-controls-on-tabbar` を追加しました。水平タブモードでタブバー上にウィンドウコントロールボタンを復元できます。
* **その他**: 複数の細かな不具合を修正しました。

**v5.0.1**

* `uc.flex.sidebery-allow-resizable-width` の使いやすさを改善しました。
  * サイドバーボタン（Firefox ロゴ）で折りたたみ状態に切り替えた際に、Sidebery が左右に揺れて画面が大きく乱れる問題を防止しました。
  * Sidebery の幅が狭くなった時にピン留めタブが自動で折り返され、はみ出してクリックできなくなるのを回避できるようになりました。
* `uc.flex.max-visible-vertical-pinned-tabs` がネイティブ垂直タブだけでなく Sidebery のピン留めタブパネルにも対応するようになりました。
  * デフォルト値は `4` で、最大 4 行まで表示され、それ以上はスクロールできます。
  * 設定範囲が `2`～`8` に拡大されました。
  * `0` を設定すると高さ制限が解除され、無制限に展開できます。
* Firefox の「ツールバーカスタマイズ」モードで `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` を有効にしていると、ホバーしていない時にウィンドウ操作ボタンが消えてしまう問題を修正しました。
* Nightly v144 の変更によってタググループラベルの外観が崩れてしまう問題を修正しました。 [Bug 1981197](https://bugzilla.mozilla.org/show_bug.cgi?id=1981197)
* Nightly v144 の変更によって、ネイティブ垂直タブを折りたたみ状態に切り替えた時に幅が崩れてしまう問題を修正しました。 [Bug 1985296](https://bugzilla.mozilla.org/show_bug.cgi?id=1985296)
* Nightly v144 の変更によって `uc.flex.show-tab-count-in-alltabs-button` のカウンターが動作しなくなる問題を修正しました。 [Bug 1985296](https://bugzilla.mozilla.org/show_bug.cgi?id=1985296)

**✨ v5.0.0 – 主な機能アップデート**

* Sidebery に 2 種類の新しいレイアウトモードを追加
  * `uc.flex.sidebery-allow-resizable-width` を追加：サイドバーの仕切りをドラッグして Sidebery の幅を自由に変更できます。
  * このオプションを有効にすると Sidebery の自動折りたたみは無効になりますが、サイドバーの切り替えボタン（Firefox ロゴ）で展開／折りたたみを操作できます。
  * 自動折りたたみを一時的に戻したい場合は、`Hide Sidebery` ショートカットを使うか、<kbd>F1</kbd> でネイティブの垂直タブに切り替えてください。
* 水平タブに 3 種類の新しいレイアウトモードを追加し、機能を最適化
  * 旧オプション `uc.flex.disable-tabs-toolbar-autohide` を廃止。Sidebery が有効でないときでも、水平タブはデフォルトで表示されます。
  * `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` を追加：Sidebery が有効でないときに水平タブを自動で隠し、ナビゲーションバーにカーソルを合わせると表示します。設定値：`0` = 無効、`1` = ナビゲーションバーの下に表示、`2` = 上に表示。
  * `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` を追加：Sidebery が有効でないときにナビゲーションバーを自動で隠し、水平タブにカーソルを合わせると表示します。設定値：`0` = 無効、`1` = 有効。前の自動非表示設定より優先されます。
  * `uc.flex.disable-tab-close-button-on-inactive-horizontal-tabs` を追加：水平タブモードで、デフォルトでは非アクティブタブにカーソルを合わせると閉じるボタンが表示されます。タブ数が増えて幅が狭くなると、誤クリックを防ぐためにボタンは自動的に縮小して右上に移動します。このオプションを有効にすると、閉じるボタンを完全に非表示にできます。
  * `uc.flex.show-tab-close-button-on-favicon-hover` を追加：水平タブモードで、閉じるボタンをファビコンと統合してスペースを節約します。閉じるボタンはファビコンにカーソルを合わせたときのみ表示されます。このオプションを有効にすると、上記の自動縮小・移動の挙動が無効化されます。
  * `uc.flex.increase-active-horizontal-tab-min-width` を追加：タブが狭まったときにもアクティブタブを広めに確保し、他のタブと区別しやすくなるようにします。設定値：
    * `0` = 無効
    * `1` = 最小幅 1.8 倍、アニメーションなし
    * `2` = 最小幅 1.8 倍、アニメーションあり
    * `3` = 最小幅 2 倍、アニメーションなし
    * `4` = 最小幅 2 倍、アニメーションあり
    * デフォルト：`1`（有効）。すべてのタブを固定幅にしたい場合は `0` を設定してください。
  * 水平ピン留めタブは可視数を超えると自動的に折りたたまれます。可視ピン留めタブの既定値は 10 個です。`uc.flex.max-visible-horizontal-pinned-tabs` で調整できます（設定値 `1`～`5` は 2～10 個に対応）。
* `uc.flex.auto-hide-window-controls` を追加：ナビゲーションバー上のウィンドウコントロールを自動で隠し、端にカーソルを合わせると表示します。
* `uc.flex.show-tab-count-in-alltabs-button` を追加：「すべてのタブを一覧」ボタンに現在開いているタブの合計数を表示します。設定値：
  * `0` = 無効
  * `1` = アイコン＋数（全タブ）
  * `2` = アイコン＋数（読み込み済みタブのみ）
  * `3` = 数字のみ（全タブ）
  * `4` = 数字のみ（読み込み済みタブのみ）
* `uc.flex.show-tab-number-in-tab-label` を追加：ネイティブタブラベルに番号を表示し、ラベルが狭くて全文が見えないときでも素早く識別できます。
* 水平タブ時の Firefox ロゴ表示を改善：Sidebery が有効なときのみ位置移動と拡大が行われます。
* ネイティブ垂直タブの音量アイコンの見た目を改善し、違和感を軽減しました。
* `uc.flex.disable-sidebery-autohide` と `Hide Sidebery` を併用した場合に発生していた Mica 背景の透過問題を修正しました。
* UI テーマとページテーマが逆になっているとき、全画面表示でコンテンツの角丸が正しく解除されない問題を修正しました。
* Mica バックドロップとカスタム壁紙関連のコードをリファクタリングし、パフォーマンスを約 4% 向上しました。

<a href="#updates-top-5.5">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-4.0"></a>
<details>
<summary>📦 <b>v4.x.xの更新</b></summary>

**v4.5.1**
* Firefox v142 で発生したリグレッションを修正。「サイドバーのカスタマイズ」 → 「カーソルを合わせた時にサイドバーを展開する」を有効にすると、ネイティブ垂直タブが繰り返し展開／折りたたみされる問題が解消されました。 [Bug 1957008](https://bugzilla.mozilla.org/show_bug.cgi?id=1957008)  
  （注意: このオプションを有効にすると FlexFox の最適化が無効化されるため、通常利用では推奨されません。）
* 検索バーの幅を修正。文字サイズの拡大・縮小設定によって幅が長すぎたり短すぎたりする問題を解消しました。
* ピン留めされたタブとアクティブなタブの背景色や枠線色をカスタマイズできる変数を追加しました:
  * **ネイティブ垂直タブ** 用: `components\uc-user-settings.css` に追加してください。
    ```css
    /* ピン留めされたタブの枠線色 */
    --uc-vt-pinned-tab-border-color: light-dark(rgba(0, 0, 0, 0.22), rgba(172, 112, 255, 0.7));
    /* 読み込まれていないピン留めタブの枠線色 */
    --uc-vt-pinned-tab-unloaded-border-color: light-dark(rgba(0, 0, 0, 0.1), rgba(172, 112, 255, 0.28));
    /* アクティブなタブの背景色 */
    --uc-vt-active-tab-bgcolor: light-dark(#ea4c895e, #9651ff80);
    /* アクティブなタブの内側の枠線シャドウ（アウトライン） */
    --uc-vt-active-tab-border-shadow: 0 0 0 1px light-dark(rgba(0, 0, 0, 0.6), rgba(255, 255, 255, 0.467));
    /* アクティブなタブの下に表示されるドロップシャドウ */
    --uc-vt-active-tab-drop-shadow: 0 1px 3px -1px light-dark(rgba(0, 0, 0, 0.196), rgba(0, 0, 0, 0.212));
    ```
  * **Sidebery** 用: `content\uc-custom-content.css` に追加してください。
    ```css
    /* ピン留めされたタブの枠線色 */
    --uc-sb-pinned-tab-border-color: light-dark(rgba(0, 0, 0, 0.22), rgba(172, 112, 255, 0.7));
    /* 読み込まれていないピン留めタブの枠線色 */
    --uc-sb-pinned-tab-unloaded-border-color: light-dark(rgba(0, 0, 0, 0.1), rgba(172, 112, 255, 0.28));
    /* アクティブなタブの背景色 */
    --uc-sb-active-tab-bgcolor: light-dark(#ea4c895e, #9651ff80);
    /* アクティブなタブの内側の枠線シャドウ（アウトライン） */
    --uc-sb-active-tab-border-shadow: 0 0 0 1px light-dark(rgba(0, 0, 0, 0.6), rgba(255, 255, 255, 0.467));
    /* アクティブなタブの下に表示されるドロップシャドウ */
    --uc-sb-active-tab-drop-shadow: 0 1px 3px -1px light-dark(rgba(0, 0, 0, 0.196), rgba(0, 0, 0, 0.212));
    ```
* 未読み込みのタブの見た目を Sidebery と同じ挙動に変更しました:
  * Firefox には未読み込みタブの表示を制御する 2 つの設定があります:
    * `browser.tabs.fadeOutExplicitlyUnloadedTabs` — 破棄されたタブを制御（既定: 有効）
    * `browser.tabs.fadeOutUnloadedTabs` — 起動時に復元される保留中のタブを制御（既定: 無効）
  * Firefox の既定動作では、未読み込みタブのアイコンはグレースケール化されフェードアウトしますが、ラベル文字列はそのまま表示されます。
  * FlexFox では Sidebery と同じ挙動に変更しました。アイコンはカラーのままラベルと同時にフェードアウトし、より統一感があり見やすい表示になります。
  * Sidebery と同じ効果を得たい場合は、上記 2 つの設定を有効にしてください。利用したくない場合は無効のままで構いません。

**v4.5.0**
* Sidebery の展開／折りたたみアニメーションを再構築し、より滑らかで自然な動きに改善しました。
* Sidebery をサイドバーのボタンと中央揃えで整列しました。
* ネイティブ垂直タブの外観を最適化しました：
  * Sidebery と統一感のあるデザインになり、切り替えがスムーズになりました。
  * タブグループラベルの背景色を柔らかくし、閲覧中の視認性を向上させました。
  * 音声再生アイコンをサイトアイコンと重ねて省スペース化しました。
  * アクティブなタブが一目で分かるように強調表示を改善しました。
  * ピン留めタブを背景色の強調から控えめな枠線表示に変更しました。
* ピン留めタブパネルを再構築しました：
  * `uc.flex.max-visible-horizontal-pinned-tabs` を追加。1 行に表示するピン留めタブの数を 2～5 で設定できます（既定値 5）。
  * Sidebery とネイティブ垂直タブの両方に対応しています。
  * `uc.flex.max-visible-vertical-pinned-tabs` は `0`（制限なし）も設定可能になり、タブ数に応じて自動的に拡張されます。
* ピン留めタブと通常タブの間にある仕切り線を改善しました：
  * `uc.flex.show-pin-tabs-separator-in-expanded-state` で有効化できます（デフォルトでは無効）。
  * 長さを短くして中央に配置し、視覚的な干渉を抑えました。
  * ホバー時のみ全体に展開されるようになり、高さ調整は可能なまま、通常のタブ操作を妨げません。
* ブックマークスターのホバーや編集時の表示を直感的な動作に合わせて改善しました。
* ブラウザーのテーマとウェブサイトの配色が異なる場合に発生していた角丸部分の背景のはみ出しを修正しました。
* Nightly v144 の変更によりサイドバーのツールが展開できなかった問題を修正しました。 [Bug 1972629](https://bugzilla.mozilla.org/show_bug.cgi?id=1972629)  
  <p>
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-resize.webp"
         alt="新しいネイティブ垂直タブの仕切り線（ホバー時／リサイズ可能状態）"
         height="510" hspace=15 />
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-collapsed.webp"
         alt="新しいネイティブ垂直タブの仕切り線（パネル折りたたみ時）"
         height="510" hspace=15 />
    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/new-vt-splitter-expanded.webp"
         alt="新しいネイティブ垂直タブの仕切り線（パネル展開時）"
         height="510" hspace=15 />
  </p>

**v4.0.5**
* v142で追加された折りたたみタブグループのオーバーフローカウンターに対応しました。 [Bug 1949401](https://bugzilla.mozilla.org/show_bug.cgi?id=1949401)
* タブグループのデザインを調整し、サイズや配置を改善しました。
* ネイティブ垂直タブとSideberyの展開幅を統一しました。両者は同じ幅になり、`uc.flex.increase-sidebery-expanded-width` オプションを使うことでネイティブ垂直タブの展開幅をさらに広げることができます。
* ネイティブ垂直タブにカーソルを合わせた際、ピン留めタブの幅が早く変わってしまう問題を修正しました。
* v4.0.4で導入された組み込みページの半透明効果における表示不具合を修正しました。
* PDFビューアウィンドウとメニューに半透明背景のサポートを追加しました。Micaやカスタム壁紙が有効で、`browser.tabs.allow_transparent_browser` を使用している場合に適用されます。
* 表示スケーリングを変更した際にメニューアイコンがずれて表示される問題を修正しました。
* 表示スケーリングを変更した際にネイティブ垂直タブが中央に配置されない問題を修正しました。

**v4.0.4**
* Nightly v143 の変更により、組み込みページの半透明背景が表示されなくなっていた問題を修正しました。 [Bug 1980414](https://bugzilla.mozilla.org/show_bug.cgi?id=1980414)
* v141 の変更により、テーマの背景画像がブックマークツールバーとナビゲーションバーの間でずれて、画像が途切れて見える問題を修正しました。 [Bug 1971941](https://bugzilla.mozilla.org/show_bug.cgi?id=1971941)
* ネイティブ垂直タブが折りたたみ状態のときに、タブのハイライトが中央に配置されない問題を修正しました。 #17
* アドレスバーにフォーカスしたときの内側の陰影効果を調整しました。 #17
* macOS 風ウィンドウ操作ボタンの色をカスタマイズできる変数を追加しました。 #17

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
* Nightly v143 の変更によって発生していたレイアウトの不具合を修正しました。メニューバー有効時の背景画像のズレ、および `uc.flex.disable-bookmarks-autohide` を有効にした際のサイドバーのストライプの位置ズレが含まれます。[Bug 1979014](https://bugzilla.mozilla.org/show_bug.cgi?id=1979014)
* Firefox 141 Beta 2 の変更により水平タブモードで消えていたサイドバーのストライプ色を復元しました。[Bug 1973777](https://bugzilla.mozilla.org/show_bug.cgi?id=1973777)

**v4.0.2**
* Nightly v143 の仕様変更により、ブックマークのサブフォルダーに設定したカラーアイコンが表示されなくなっていた問題を修正しました。[Bug 1979338](https://bugzilla.mozilla.org/show_bug.cgi?id=1979338)
* Nightly v143 の変更によって非表示になっていた、折りたたみ状態の垂直タブ下部のセパレーターを復元しました。[Bug 1977243](https://bugzilla.mozilla.org/show_bug.cgi?id=1977243)
* Nightly v143 の変更により発生していた、折りたたみ状態の垂直タブの表示位置ズレを修正しました（タブやアイコンが中央から左にずれて表示されていた問題）。[Bug 1936927](https://bugzilla.mozilla.org/show_bug.cgi?id=1936927)

**v4.0.1**
* `browser.tabs.allow_transparent_browser` を有効にした状態で Mica バックドロップまたはカスタム壁紙を使用している場合：
  * 「設定」「アドオンマネージャー」「新しいタブ」などの組み込みページに半透明の背景を追加。  

    <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/translucent-about-preferences.webp" alt="「設定」ページ（`about:preferences`）に適用された半透明の背景効果" width="96%" />

  * アドレスバーのドロップダウンと検索バーに背景のぼかし効果を追加。
  * カスタム壁紙モードでは、ドロップダウン全体にぼかしが適用され、ナビゲーションバーの上にも効果が反映されます。
* カスタム壁紙モード時のメニューの透明度が `uc.flex.browser-wallpaper-transparency-level` の設定値に従うようになり、壁紙の透明度と一致するようになりました。
* アプリメニューおよびコンテキストメニューで、これまでアイコンがなかった3項目にアイコンを追加。
* Firefox Nightly v143 の仕様変更により、アドレスバーのスタイルが適用されなくなっていた問題を修正（[Bug 1980372](https://bugzilla.mozilla.org/show_bug.cgi?id=1980372)）。

**🧊 v4.0.0 – 主な機能アップデート**
* Windows 11 の **Mica 背景効果** に対応しました。
  * 有効にするには、`about:config` に以下の設定を追加してください：
    ```
    widget.windows.mica = true
    widget.windows.mica.popups = 2
    widget.windows.mica.toplevel-backdrop = 2
    browser.tabs.allow_transparent_browser = true
    uc.flex.browser-mica-transparency-level = 2
    ```
  * テーマは `システムテーマ — 自動` に設定しておく必要があります。他のテーマでは Mica は反映されません。
  * **Firefoxの再起動が必要です。**
  * 詳細設定はこちらをご覧ください: [🧊 Visual Background & Mica Effects](https://github.com/yuuqilin/FlexFox#-visual-background--mica-effects)
  * 背景が他のウィンドウに隠れて見えない場合は、<kbd>Win</kbd> + <kbd>Home</kbd> キーで他のウィンドウをすべて最小化できます。マウスジェスチャーや自動化スクリプトでの操作も可能です。  

  ネイティブの Mica 背景効果を表示した例です。YouTube のようなウェブページの透明効果には [Transparent Zen](https://addons.mozilla.org/firefox/addon/transparent-zen/) 拡張機能を使用しています。  
  
  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/seashore-mica.webp" alt="Firefox のツールバーやタブの後ろに Mica 背景効果が表示されている例。" width="96%" />

* Mica が使用できない場合や、固定された壁紙を表示したい場合には、**カスタム背景壁紙**機能を利用できます。
  * `about:config` に以下の設定を追加して有効にします：
    ```
    uc.flex.browser-wallpaper-enabled = true
    uc.flex.browser-wallpaper-index = 1
    uc.flex.browser-wallpaper-acrylic-disabled = false
    browser.tabs.allow_transparent_browser = true
    uc.flex.browser-wallpaper-transparency-level = 2
    uc.flex.browser-wallpaper-contrast-level = 2
    ```
  * **Firefoxの再起動が必要です。**
  * `../icons/wallpaper/` フォルダに `main-image-1.jpg` ～ `main-image-9.jpg` を保存すると、最大9枚の画像を切り替えて使用できます。
  * デフォルトで **Acrylic ぼかし効果** が適用され、Mica に似た外観になります（完全に同じではありません）。
  * **カスタム背景壁紙**機能を有効にすると、Mica の背景が上書きされます。Mica と壁紙を同時に有効にした場合は、壁紙が表示されます。  

  Acrylic ぼかしを有効にしたカスタム背景壁紙の例です。ネイティブの Mica と比べて、ぼかしの強さや色調、質感が異なります。  

  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/seashore-acrylic.webp" alt="Acrylic ぼかしが適用されたカスタム壁紙の例。Mica 効果に似た見た目です。" width="96%" />

  Acrylic ぼかしを無効にしたカスタム壁紙の例です。背景がくっきり表示されるため、透明度の設定で文字の読みやすさを調整できます。  

  <img src="https://raw.githubusercontent.com/yuuqilin/media-assets/refs/heads/FlexFox/assets/churning-in-the-chukchi-sea-no-acrylic.webp" alt="Acrylic ぼかしを無効にしたカスタム壁紙の例。背景画像がくっきり表示されます。" width="96%" />

* サンプル壁紙の出典とクレジット：
  * [a blue and purple background with wavy shapes (Unsplash)](https://unsplash.com/photos/a-blue-and-purple-background-with-wavy-shapes-1hg6NpO0kIk) – Firefox の新しいタブのカスタマイズ機能に組み込まれている背景のひとつです。
  * [Seashore Waves (Unsplash)](https://unsplash.com/photos/seashore-DA_tplYgTow) – Firefox の新しいタブのカスタマイズ機能に組み込まれている背景のひとつです。
  * [Churning in the Chukchi Sea (NASA)](https://www.visibleearth.nasa.gov/images/92412/churning-in-the-chukchi-sea/92412t) ([ダウンロード](https://www.bing.com/th/id/OBTQ.BTF2993094BEFFA1DE53FBFEA6FF54B81C71E858DDE1458F62454AF39BE5112D33?qlt=100&w=3840&h=2160&rs=1&c=4))

* Sidebery やウェブページに Mica や壁紙の背景を表示するには、`browser.tabs.allow_transparent_browser` を有効にしてください。
  * ページの透明化には [Transparent Zen](https://addons.mozilla.org/firefox/addon/transparent-zen/) 拡張機能が必要です。
  * 背景が透けて読みにくくなる場合は [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) との併用がおすすめです。

* 新オプション：`uc.flex.sidebery-apply-expand-speed-to-toolbars`
  * Sidebery とネイティブの垂直タブで使われている開閉アニメーションの速度を、ナビゲーションバーとブックマークツールバーにも適用し、すべてのアニメーション速度を統一します。
  * 統一後は、`uc.flex.sidebery-fast-hover-expand` または `uc.flex.sidebery-slow-hover-expand` を使って、ナビゲーションバーやブックマークツールバーの速度も調整できます。
  * Mica やカスタム壁紙を有効にすると、FlexFox が内部的にアニメーション速度を自動で統一するため、その場合はこのオプションを手動で設定する必要はありません。

<a href="#updates-top-4.0">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.8"></a>
<details>
<summary>📦 <b>v3.8.xの更新</b></summary>

**v3.8.3**
* `z-index` の変更がアニメーションの遅延に従わない不具合を修正しました。
* Firefox標準の縦型タブで、ホバー時にアイコンがアニメーションの遅延前に移動してしまう問題を修正しました。
* 横型タブモードとの互換性のため、デフォルトの折りたたみ速度を調整しました。

**v3.8.2**
* `uc.flex.enable-rounded-web-content`を有効にし、開発ツールを表示している際のシャドウ表示を改善しました。
* 開発ツールを表示中に、ウェブページコンテナとツールが接する辺に発生していた背景色のにじみを修正しました。
* `uc.flex.enable-rounded-web-content`の処理方法を内部的にリファクタリングしました。
* `uc.flex.fully-hide-toolbox`および "Hide Topbar" ショートカットの動作を調整しました。

**v3.8.1**
* ページ読み込み中の背景色の処理方法を変更しました。`uc.flex.enable-rounded-web-content` の設定にかかわらず、「ウェブサイトの外観」で指定された配色モードに従うようになりました。

**v3.8.0**
* ページ読み込み時に発生していた画面のちらつきを修正しました。
* `uc.flex.enable-rounded-web-content` が無効な場合、ページ読み込み中の背景色は「ウェブサイトの外観」で設定された配色モードに従うようになりました。有効な場合は、使用中のテーマに基づいて背景色が表示されます。

**v3.7.9**
* `uc.flex.disable-sidebery-autohide`を有効にした際に、サイドバーのストライプが展開されない不具合（v3.7.7で発生）を修正しました。
* サイドバーのz-indexの処理ロジックを整理しました。
* `--uc-web-content-margin-small`および`--uc-web-content-margin-large`の変数を廃止し、`--uc-web-content-margin`に統一しました。

**v3.7.8**
* v3.7.7で発生した、Sideberyを完全に非表示にしたり全画面表示にした際に、サイドバーのストライプが表示されなくなる不具合を修正しました。
* 新しいサイドバーのレイアウトを使用していても、ネイティブ垂直タブを無効にしている場合に、サイドバーのストライプが展開しない問題を修正しました。
* ページの影がツールバーやサイドバーの上に表示されない、または余白が正しく適用されない複数のケースを修正しました。

**v3.7.7**
* ネイティブ垂直タブやサイドバーのヘッダーを折りたたむ際に、アニメーションの遷移効果が適用されない問題を修正しました。
* 「カーソルを合わせた時にサイドバーを展開する」を有効にした状態で、サイドバーを展開したままパネルを開くとネイティブ垂直タブに重なってしまう問題を修正しました。
* Sideberyがアクティブなとき、ページの影がサイドバーのストライプに重ならない問題を修正しました。
* `uc.flex.sidebery-fast-hover-expand` オプション使用時のSideberyの折りたたみアニメーションを調整しました。

**v3.7.6**
* 新しいメニューアイコンを追加し、既存のアイコン表示の不具合を修正しました。

**v3.7.5**
* v3.7.4で追加されたアニメーション効果を調整し、Sideberyが折りたたまれているときに発生していたちらつき現象を修正しました。

**v3.7.4**
* `uc.flex.sidebery-slow-hover-expand` を有効にしたとき、Sidebery が折りたたまれている状態でツリータブのルートをクリックすると、ツリー全体を折りたたむのではなく、ルートタブに切り替わるように動作が改善されました。

**v3.7.3**
* 全画面表示の際、検索バーの位置が上に寄りすぎてナビゲーションバーに重なる問題を修正しました。
* サイドバーのツール領域とネイティブ垂直タブの間で、境界線と区切り線が二重に表示される問題を調整しました。
* `uc.flex.sidebery-slow-hover-expand` を有効にしている場合、Sidebery が完全に展開される前にタブをクリックすると、意図せず閉じてしまうことがある問題を修正しました。

**v3.7.2**
* Sidebery の展開アニメーション中に、ツリーの接続線が早く表示されてしまう問題を修正しました。

**v3.7.1**
* 横型タブモードで `uc.flex.enable-rounded-web-content` オプションを有効にした際、ウェブコンテンツの周囲に追加される余白の背景色がツールバーと一致しない問題を修正しました。
* `uc.flex.revert-to-original-sidebar-icon` と `uc.flex.auto-hide-navbar-icons` の両方を有効にしても、サイドバーのトグルボタンのアイコンが非表示にならない問題を修正しました。
* 新オプション `uc.flex.remove-sidebar-stripe` を追加しました。Sidebery がアクティブなときにサイドバーのストライプを非表示にできます。サイドバーのツールや拡張機能に切り替えるには、縦型タブモードでは <kbd>F1</kbd> を押してツールボタンを表示し、横型タブモードでは <kbd>Ctrl</kbd> + <kbd>B</kbd> を押してサイドバーヘッダーを再表示してください。  

   <img src="https://github.com/yuuqilin/media-assets/blob/FlexFox/assets/remove-sidebar-stripe.gif" alt="サイドバーストライプ非表示" width="55%" />

**v3.7.0**
* Sideberyの展開・折りたたみアニメーションを改善し、ホバー時のタブのちらつきを解消しました。
  （従来は`padding`や自動計算された`width`の変化が段階的に発生し、タブの位置が滑らかに遷移せず、不自然な揺れが生じていました。）
* `uc.flex.sidebery-slow-hover-expand` オプション有効時に、サイドバーと Sidebery のアニメーションのタイミングが合わない問題を修正しました。
* サイドバーのアニメーション速度に関する変数は、Sidebery 内部のアニメーションと同期させるために `uc-sidebery.css` にも定義されるようになりました。
  `uc-variables.css` の変数を `uc-user-settings.css` にコピーしてカスタマイズしている場合は、同じ値の変数定義を `uc-sidebery.css` から `uc-custom-content.css` にもコピーしてください。その際、`@media` クエリと `#root` セレクタを含めるのを忘れないようにしてください。userChrome と userContent の間でアニメーションのタイミングを一致させるために必要です。

<a href="#updates-top-3.8">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.6"></a>
<details>
<summary>📦 <b>v3.6.xの更新</b></summary>

**v3.6.10**
* v3.6.8で発生した不具合を修正しました。Sideberyがアクティブな状態で「カーソルを合わせた時にサイドバーを展開する」設定を有効にしていると、展開されたサイドバーのツールバーが表示されない問題が発生していました。

**v3.6.9**
* v3.6.8で発生した不具合を修正：ネイティブの横型タブモードで、サイドバーのヘッダーストライプの色が表示されなくなる問題を修正しました。
* v3.6.8で発生した不具合を修正：ネイティブの横型タブモードでサイドバーヘッダーを開いた際、Sideberyが展開状態を維持できなくなる問題を修正しました。

**v3.6.8**
* Nightly 142で発生した、サイドバー切り替えボタンのホバー時のハイライトサイズが正しく表示されない問題を修正しました。
* `uc.flex.enable-rounded-web-content` の表示を改善。ページコンテナの影や角丸が正常に表示されるようになり、スタイル全体を再構築してパフォーマンスと可読性を向上させました。
* サイドバーとナビゲーションバーのz-indexの処理を見直し、固定値ではなくホバー時に動的に切り替わるようになりました。
* 「カーソルを合わせた時にサイドバーを展開する」が有効かつSideberyがアクティブなとき、サイドバーツールバーが完全に展開されない問題を修正しました。
* ネイティブの横型タブレイアウト使用時に、サイドバーのヘッダーとテーマの背景色の表示がより自然になるよう調整しました。

**v3.6.7**
* `uc.flex.auto-hide-navbar-icons` の動作を改善しました。ポップアップを開くボタンは、ホバーしていない場合でもメニューと一緒に表示されたままになります。
* アドレスバー・ナビゲーションバー・ブックマークツールバーの非表示ボタンのアニメーションを統一しました。`uc-variables.css` から以下の変数を `uc-user-settings.css` にコピーして編集することで、遷移効果を調整できます：

  ```css
  --uc-autohide-navbar-icons-duration
  --uc-hover-navbar-icons-duration
  --uc-autohide-navbar-icons-type
  --uc-collapse-navbar-icons-duration
  ```

**v3.6.6**
* Nightly v141の変更によってmacOS風ウィンドウ操作ボタンが表示されなくなっていた問題を修正しました。
  * [Bug 1789579](https://bugzilla.mozilla.org/show_bug.cgi?id=1789579)
* メニュー内で欠けていたアイコンを追加・補完しました。
* 新オプション`uc.flex.auto-hide-navbar-icons`を追加しました。このオプションを有効にすると、ナビゲーションバーのツールボタンアイコンが自動的に非表示になり、ホバー時にのみ表示されるようになります。ウィンドウ操作ボタン、URLバー、FlexFoxロゴのサイドバー切り替えボタンは常に表示されます。ただし、サイドバーボタンがナビゲーションバーの最左端・最右端以外の位置に移動された場合や、`uc.flex.revert-to-original-sidebar-icon`オプションが有効な場合は、このボタンも自動非表示の対象となります。
* 大きな改良点として、FlexFoxはFirefoxのテーマに合わせてSideberyの背景色を自動で切り替えられるようになりました。この機能を使用するには、Sideberyの「設定」→「外観」→「カラースキーム」で「firefox」を選択してください。

**v3.6.5**
* テーマとの互換性を強化。Firefoxの組み込みテーマ以外を使用している場合、ツールバーの色が自動的にテーマに従うようになりました。`uc.flex.allow-addons-to-change-toolbar-color` オプションは、Firefox Color を背景画像なしで使用する場合のみ必要です。
* `uc.flex.enable-rounded-web-content` オプション有効時に、サイドバーが「タブとサイドバーを非表示」に設定され、垂直タブが無効な状態でも、サイドマージンが誤って適用される問題を修正。
* 拡張機能パネル（拡張機能ボタン一覧パネル）の表示を改善。ボタンが見やすくなり、クリックもしやすくなりました。  

    <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/unified-extensions-panel.webp" alt="拡張機能パネルのレイアウトとボタン間隔を改善" width="175px" />
* メニュー項目の間隔を調整するための `uc.flex.menu-item-spacing` オプションを追加しました。  
  指定可能な文字列値は以下の通りです：  
  `"1"` または `"small"` = コンパクトな間隔（デフォルト。従来バージョンと同様）  
  `"2"` または `"medium"` = 中程度の間隔  
  `"3"` または `"large"` = Firefox 標準の広い間隔  

  以下の変数を使用すれば、各メニューごとにより細かく調整できます：

  ```
  --uc-app-menu-item-padding-block            // アプリメニューの間隔
  --uc-menu-item-padding-block                // ブックマークやシステムメニュー
  --uc-content-area-context-menu-item-padding-block // ページの右クリックメニュー
  --uc-appMenu-zoom-controls-x-offset         // 拡大・縮小ボタンの配置調整
  ```
* `uc-aboutconfig.css` および `uc.flex.menu-item-spacing` の設定形式に合わせて、`uc.flex.findbar-position` の値の範囲を `"0"`〜`"2"` から `"1"`〜`"3"` に変更しました。  
  設定可能な値は以下の通りです：  
  `"1"` または `"top-center-left"` = 左寄せ上部  
  `"2"` または `"top-right"` = 右上  
  `"3"` または `"bottom-right"` = 右下  
* メニュー内のチェックボックス項目の文字位置ずれを修正し、より多くの項目に補完用のアイコンを追加しました。

**v3.6.4**
* Nightly v141 によって発生したサイドバーのレイアウト崩れを修正しました。
  * [Bug 1954155](https://bugzilla.mozilla.org/show_bug.cgi?id=1954155)
  * [Bug 1972060](https://bugzilla.mozilla.org/show_bug.cgi?id=1972060)
* `uc.flex.dim-urlbar-popup-backdrop` の背景暗転にフェードアニメーションを追加し、表示効果を改善しました。
* `about:config` 上に FlexFox のバージョン情報を表示できる `uc.flex.show-flexfox-version-info-in-about-config` を追加しました。
* `about:config` の表示を改善し、変更された設定がより見つけやすくなりました。また、「カーソルを合わせた時にサイドバーを展開する」オプションが有効な場合、FlexFox による垂直タブの最適化が無効化されている旨の通知が12秒間表示されます。

**v3.6.3**
* サイドバー設定で「タブとサイドバーを非表示にする」が有効な場合でも、`uc.flex.enable-rounded-web-content` オプションがウェブ開発ツールとの併用に対応するようになりました。ツールが左右にドッキングされた際にも、コンテンツの周囲に適切な余白が確保されます。
* Sidebery のナビゲーションバーにおいて、パネルの数が1行未満のときにホバーすると、Sidebery 全体が上にズレて画面がちらつく問題を修正しました。
  * 本来意図していない挙動であり、今後はどのような状態でも安定して表示されるようになります。
  * 私自身の環境では常にパネル数が1行を超えていたため、これまで気付かずにいました。
  * ナビゲーションバーの展開アニメーションも調整され、Sidebery の自動非表示と `Lock Sidebery` ショートカットの併用にも対応しました。
  * 修正は `userContent.css` 経由で反映されるため、Sidebery 本体のスタイルは更新不要です。FlexFox の通常アップデートのみで適用されます。

**v3.6.2**
* `uc.flex.disable-bookmarks-autohide` オプション有効時の互換性を、さまざまなケースで向上させました。
* `uc.flex.enable-rounded-web-content` オプション有効時、横型タブモードでウェブ開発ツールを使用する際の互換性を改善しました。
* 古いルールや変数を削除し、より効率的なセレクターに置き換えました。
* Sidebery およびネイティブ垂直タブ関連の変数処理にかかる条件判定の負荷を軽減しました。
* v3.6.1 と比べてパフォーマンスが約 **7％** 向上し、FlexFox を無効にした場合との差は 2ms 未満となりました。

**v3.6.1**
* Firefox の新しい機能を活用し、不要になった `:has()` や `:is()` の判定を削除しました。属性チェックの代わりに `@media` を使用し、新たに追加された属性によって複雑なセレクターを簡素化しています。
* 実測ではパフォーマンスへの影響は 2% 未満で、体感できる違いはありませんでした。
* `uc.flex.disable-bookmarks-autohide` オプションが、「新しいタブでのみブックマークツールバーを表示」設定と併用できるようになりました。
* 「カーソルを合わせた時にサイドバーを展開する」機能の互換性を、さまざまな状況で改善しています。

**🔥 v3.6.0 パフォーマンス大幅改善アップデート**
> [!WARNING]
> * v3.5.1で発生した深刻なパフォーマンス低下を修正しました。
>   * 原因は、v3.5.1で追加された「丸みと浮かせたようなWeb表示スタイル」機能でした。
>   * 特に「タブを一覧表示します」ボタンを押した際、タブ一覧が表示されるまでに約0.5秒以上かかるほど反応が遅くなる現象が見られました。
>   * また、ウェブ開発ツールやブラウザツールボックスを使用中にも、UI全体の動作が重くなることがありました。
>   * 過去のFlexFox更新を追っている方はお気づきかもしれませんが、今回も原因は`:root:has()`セレクターによるものでした。
> * このパフォーマンス低下は修正され、元の速度もさらに最適化されています。
> * v3.5.8と比べて、処理速度はおよそ**17倍**に向上しています。
> * ⬆️ できるだけ早めのアップデートをおすすめします。

<a href="#updates-top-3.6">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.5"></a>
<details>
<summary>📦 <b>v3.5.xの更新</b></summary>

**v3.5.8**
* `Lock Sidebery`、`Collapse sidebar`、`Hide tabs and sidebar`、`Move sidebar to the right` など、複数の状態においてテーマ背景やブックマークツールバーの表示互換性を改善しました。
* Firefox 標準メニュー内にある AI チャットボットやブックマークツールバーのチェックマークアイコンが表示されるように修正しました。
* `uc.flex.enable-rounded-web-content` を有効にした際、ステータスパネルにも角丸が適用されるようになりました。
* 一部の変数名を、より分かりやすい名称に変更しました。

**v3.5.7**
* v3.5.5で発生した不具合を修正。ブックマークツールバーが自動展開される際、ナビゲーションバーとの間でテーマの背景画像が途切れてしまう問題を解消しました。

**v3.5.6**
* サイドバーを右側に配置した際に、`uc.flex.fully-hide-sidebery` や `Hide Sidebery` のショートカット、または全画面モードを有効にすると発生する複数の表示不具合を修正しました。
* サイドバーを右側に置いたときのレイアウト処理を整理し、ルールを簡潔化しました。

**v3.5.5**
* Sidebery を右側に配置し、`uc.flex.disable-sidebery-autohide` や `Hide Sidebery` のショートカット、またはフルスクリーンモードを有効にしている場合に、サイドバーのストライプ内のツールボタンがずれて表示される問題を修正しました。
* ナビゲーションバーの高さを Firefox のデフォルトに変更しました。これにより全体的によりコンパクトな印象になります。以前の FlexFox バージョンでは、ナビゲーションバーがより高く、サイドバーの幅と視覚的に近いバランスでした。
* ナビゲーションバーの高さを従来の FlexFox のレイアウトに戻す `uc.flex.increase-navbar-height` オプションを追加しました。

**v3.5.4**
* `Lock Sidebery` ショートカットを使用するか、`uc.flex.disable-sidebery-autohide` を有効にしている場合でも、Firefoxのサイドバー切り替えボタンで折りたたみ状態にしてもレイアウトが崩れず、表示が一貫するようになりました。
* `Lock Sidebery` 有効時には、Firefox標準の縦型タブパネルもSideberyと同じ幅に揃うようになり、切り替え時にレイアウトが揺れることがなくなりました。また、`uc.flex.increase-sidebery-expanded-width` を有効にすると、標準のパネルの幅も拡張されます。

**v3.5.3**
* `uc.flex.enable-rounded-web-content` を有効にすると、開発者ツールがブラウザウィンドウ内にドッキングされている場合にリサイズできなくなる不具合（v3.5.2で発生）を修正しました。
* アドレスバーの見た目と動作を改善しました：
  * アドレスバー内に表示される位置情報や通知、カメラ／マイク共有などの許可関連アイコンの位置ずれを修正しました。
  * ホバーしていないときに、さらに多くのアイコンを非表示にして、初期状態でよりすっきりとした見た目にしました。
  * リーダーモードやPiP（ピクチャー・イン・ピクチャー）のアイコンは、それぞれの機能が有効な場合に常に表示されるようにしました。
* `uc-pdf.js.css` によるPDF検出とスタイリングを改善しました。`.pdf` で終わらないURLであっても、ページ自体がPDFビューアである学術サイトでも、スタイルが正しく適用されるようになりました。
* 以前は `Lock Sidebery` ショートカットでSideberyを常時表示にした際、ホバーアニメーションによってわずかなレイアウトのズレが発生することがあり、その対策として `uc.flex.disable-sidebery-hover-animations` オプションを有効にする必要がありました。現在は動作判定の改良により、Sideberyを固定表示している場合はホバーアニメーションが自動で無効化されるようになったため、このオプションは不要となり、設定自体も削除されました。

**v3.5.2**
* `uc.flex.move-pip-volume-to-top` を有効にした際、PiP ウィンドウ内の音量スライダーが短すぎる不具合を修正しました。
* 新オプション `uc.flex.disable-flexfox` を追加。Firefox を再起動せずに FlexFox の全スタイルを一時的に無効化できます。
* 新オプション `uc.flex.skip-loading-uc-*.css` を追加。`./components/` や `./content/` フォルダー内の特定の `uc-*.css` ファイルの読み込みを個別にスキップできます。たとえば、`uc.flex.skip-loading-uc-newtab.css` を true に設定すると、`./content/uc-newtab.css` の読み込みが無効化されます。

**v3.5.1**
* v3.4.7 で発生した不具合を修正：`uc.flex.disable-sidebery-autohide` を有効にするか `Lock Sidebery` ショートカットを使用すると、ネイティブの縦型タブでホバー時にちらつきが発生し、タブが右側にある場合に展開位置がずれる問題がありました。
* ピクチャ・イン・ピクチャ (PiP) の音量調整ボタンを常に表示するように変更。Reddit の u/endgame0 氏に感謝。
* 新オプション `uc.flex.move-pip-volume-to-top` を追加。PiP の音量ボタンを上部に移動します（ブール値）。Reddit の u/endgame0 氏に感謝。
* 新オプション `uc.flex.dim-urlbar-popup-backdrop` を追加。アドレスバーのドロップダウンが展開された際に背景を暗くします。`0`（無効）から `2` までの数値を設定でき、数値が大きいほど暗さが増します。
* 新オプション `uc.flex.enable-rounded-web-content` を追加。Web コンテンツ領域にマージン、角丸、影を追加します。`0`（無効）～`2` まで設定可能で、数値が大きいほどマージンが広がります。カードのように柔らかく浮かび上がるスタイルになり、Zen や Microsoft Edge に近い外観になります。
  外観は、`--uc-web-content-margin-small`、`--uc-web-content-margin-large`、`--uc-web-content-radius-box` の各変数で簡単に調整できます。

  下図は `uc.flex.enable-rounded-web-content` を `1` に設定した FlexFox の表示例です：
  
  <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/flexfox-rounded-web-content.webp" alt="FlexFoxのrounded web content表示例" width="96%" />

**v3.5.0**
* Firefox v141以降で、ピン留めされたタブが縦に並んでしまう表示の不具合を修正しました（本来は横に並ぶべき）。
* ピン留めされたタブが3つ以下のときに、タブの幅がはみ出す問題を修正しました。
* サイドバーのツールボタンが5個以下のときに、設定ボタンの位置がずれる、またツールバーの展開方向が縦になってしまう問題を修正しました。
* ネイティブの縦型タブにおけるサイドバーツールボタンの表示スタイルを統一しました。Sideberyの有効・無効、サイドバーの展開状態、ボタン数の多少にかかわらず、すべてのパターンで一貫した整った間隔で表示されるようになりました。

<a href="#updates-top-3.5">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.4"></a>
<details>
<summary>📦 <b>v3.4.xの更新</b></summary>

**v3.4.10**
* 検索バーの背景色が正しく表示されない不具合を修正しました。

**v3.4.9**
* v3.4.8で発生した不具合により、アドレスバーにホバーしてもアウトライン（外枠）が表示されなくなっていた問題を修正しました。
* 新しいタブの検索ボックスも `uc.flex.revert-to-original-flat-corner-style` オプションに対応し、Firefox標準の角丸スタイルに戻せるようになりました。

**v3.4.8**
* アドレスバーにフォーカスした際、候補ポップアップとバー本体の境界がずれて見える問題を修正しました。
* 新しいオプション `uc.flex.revert-to-original-flat-corner-style` を追加しました。これを `true` に設定すると、FlexFox の丸みを帯びたデザインを無効化し、Firefox 標準のフラットな角丸スタイルに戻すことができます。さらに、`uc-variables.css` 内の該当オプション下にある `*-radius` 変数を編集することで、アドレスバー・検索バー・検索パネルの角の丸みを個別に調整できます。

  <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/firefox-original-flat-corner-style.webp" alt="Firefox標準の角丸スタイルのプレビュー" width="72%" />

**v3.4.7**
* ネイティブの縦型タブを右側に配置した際、画面端にマウスを移動してもスムーズに展開できなかった問題を修正しました。
* 縦型タブを右側に表示した場合にスクロールバーが表示されない不具合を修正しました。
* 左側に縦型タブを展開した際、左端の余白が不十分だった問題を調整しました。

**v3.4.6**
* Firefox v140以降で、タブグループラベルのサイズや位置がずれていた問題を修正しました。
* `uc.flex.show-pin-tabs-separator-in-expanded-state` オプションを有効にしても、ピン留めタブと通常タブの間に区切り線が表示されない問題を修正しました（v140での内部構造の変更に対応）。

**v3.4.5**
* v3.4.3で発生したリグレッションを修正：ネイティブの縦型タブが「折りたたみ」モードのときに、タブパネルの幅が正しく表示されない問題を修正しました。

**v3.4.4**
* Nightly v140でSideberyが展開できなくなる不具合を修正しました。
* テーマとの互換性を強化しました。テーマに背景画像（透明なものを含む）が設定されている場合、FlexFox は自動的にテーマが内蔵カラーパレットを上書きできるようにします。これにより、`uc.flex.allow-addons-to-change-toolbar-color` オプションを手動で設定する必要がなくなります。
* [Firefox Color](https://color.firefox.com/) に対応しました。ユーザーはブラウザー全体の配色を自由にカスタマイズできるようになります。

  * Firefox Color のウェブサイトで「Custom backgrounds」タブを開き、任意の背景画像を選択すると、FlexFox は Firefox Color による配色の上書きを許可します。
  * Firefox Colorの「Preset themes」には一部、背景画像が設定されていないテーマがあります。これらは画像を選ぶか、`uc.flex.allow-addons-to-change-toolbar-color`オプションを有効にすることで完全に適用されます。背景画像がないままだと、文字色は変わってもツールバーの背景色は反映されません。

<p>こちらは、Firefox Color を使って <a href="https://github.com/rose-pine/firefox">Rosé Pine Moon</a> テーマを適用したときの FlexFox の表示例です：</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/firefox-color-rose-pine-moon.webp" alt="FlexFox with Rosé Pine Moon theme" width="96%" />

**v3.4.3**
* `uc.flex.add-ui-text-stroke` を有効にした際、Sidebery に意図しないフォントが適用されてしまう問題を修正しました。
* 水平タブ使用時、ナビゲーションバーの先頭要素の後に不要な余白が追加されていた問題を修正しました。
* 新しいサイドバーのみを有効にしてネイティブの垂直タブを無効にした場合に発生する以下の不具合を修正しました：

  * サイドバーのストライプが正しくハイライトされない問題
  * ストライプ展開時に設定ボタンの位置がずれる問題

> [!NOTE]
> 補足：FlexFox はネイティブの垂直タブを前提に設計されているため、新しいサイドバーのみの使用は非推奨です。

**v3.4.2**
- Firefox v138 において、ネイティブの縦型タブを「常時展開モード」で使用した際に発生していたレイアウトの不具合を修正しました。幅の処理が正しく行われず、ホバー時のちらつきやブックマークツールバーのずれが発生していました。

**v3.4.1**
- Sidebery を完全に非表示にした状態で、サイドバーのストライプが正しく展開されない問題を修正しました。
- サイドバーが右側にあり、かつネイティブの縦型タブを完全に非表示にしていると、展開後の幅が正しくない問題を修正しました。
- `uc.flex.disable-native-vertical-tabs-autohide` と `uc.flex.fully-hide-sidebery` の両方を有効にした際に、ネイティブの縦型タブが展開できなくなる不具合を修正しました。
- `uc.flex.disable-native-vertical-tabs-autohide` オプションは廃止され、今後は `uc.flex.disable-sidebery-autohide` を使用して、Sidebery とネイティブ縦型タブの両方を常時展開状態に固定できるようになりました。

**v3.4.0**
- Sidebery を完全に非表示に切り替えた際、マウスカーソルで再表示させるためのトリガー領域の幅が、カスタム設定どおりに反映されない問題を修正しました。
- 重要な更新：FlexFox が Firefox の**ネイティブ縦型タブ**の完全非表示にも対応しました。
  これまでの `uc.flex.fully-hide-sidebery` オプションと `Hide Sidebery` のショートカットは、Sidebery に加えてネイティブの縦型タブも対象になります。さらに、<kbd>F11</kbd>で全画面表示に切り替えた際にも、自動で非表示になります。
  ウィンドウが最大化されていない場合、`--uc-hover-sidebar-trigger-width` の値は、Sidebery だけでなくネイティブ縦型タブの再表示トリガー領域の幅も制御します。これにより、Sidebery に対する動作設定がそのままネイティブ縦型タブにも反映され、統一された挙動が実現されます。

<a href="#updates-top-3.4">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.3"></a>
<details>
<summary>📦 <b>v3.3.xの更新</b></summary>

**v3.3.5**
- Firefox v140以降で発生していたメニューアイコン周辺の余白の問題を修正しました。

**v3.3.4**
- サイドバー・ボタンがナビゲーションバーの先頭または末尾以外にある場合、そのサイズが通常のツールバーボタンと同じ大きさに戻るようになりました。
- カラーブックマークフォルダーとのデザイン統一のため、「すべてのタブを表示」ボタンのアイコンを変更しました。`uc.flex.revert-to-original-sidebar-icon` を `true` に設定すると、元のFirefoxアイコンに戻せます。

**v3.3.3**
- ネイティブの縦型タブモードで角の丸みが正しく表示されない問題を修正しました。

**v3.3.2**
- ネイティブの横型タブモードで、ヘッダーストライプにグラデーションが表示されるようになりました。（ちなみに、`--uc-gradient-highlight` 変数を使えばグラデーションの色をカスタマイズできます。）
- 横型タブモードで、サイドバーボタンが右端にある場合にウィンドウ操作ボタンと重なってしまう問題を修正しました。
- ナビゲーションバーの2番目の要素がブックマークアイテムの場合、`uc.flex.disable-nav-bar-first-item-right-padding` が `false` に設定されていない限り、左側に常に余白が追加されるようになりました。
- Sideberyが非アクティブなとき、Firefox標準の縦型タブおよびコンテンツ領域の角丸が復元されます。角丸を無効にするには、**Firefox標準の**設定オプション `sidebar.revamp.round-content-area` を `false` に設定してください。
- メニューアイコンが誤った画像を表示していた問題を修正しました。

**v3.3.1**
- すべての上部バーと Sidebery を非表示にするショートカットを追加しました。

**v3.3.0**
- `expand-on-hover` を有効にしている状態で `uc.flex.fully-hide-sidebery` またはフルスクリーンを併用した際に、Sidebery が展開されなくなる問題を修正しました。
- サイドバー切り替えボタンが画面右端にあるときに、位置がずれる問題を修正しました。

**v3.2.8**
- `uc.flex.add-bookmarks-left-margin` オプションを削除しました。現在は、ネイティブの縦型タブや Sidebery 使用時に、ナビゲーションバーの最初のアイテムの後ろに自動で余白が追加されます。これにより縦タブとの視覚的な整列が自然になり、ツールバーの他の項目と適度に区切られます。このスペースは、全画面表示や縦タブが非表示のときには自動で無効になります。
- この挙動を無効化するオプション `uc.flex.disable-nav-bar-first-item-right-padding` を追加しました。
- サイドバー切り替えボタンのアイコンが FlexFox のロゴに置き換えられました。このロゴはナビゲーションバーの最左端に表示されるよう設計されていますが、Firefox の「ツールバーをカスタマイズ」機能を使って、任意の場所に移動できます。サイドバーが右側にある場合、Firefox は通常このアイコンをナビゲーションバーの右端に自動で移動しますが、FlexFox はさらに画面の最右端（ハンバーガーメニューやウィンドウ制御ボタンのさらに右）へ移動させ、右側の縦型タブと整列するようにしています。
- 上記の動作を無効にして、元のサイドバーアイコンに戻す `uc.flex.revert-to-original-sidebar-icon` オプションを追加しました。
- アドレスバーのブックマーク（星型）アイコンを Firefox の標準アイコンに戻す `uc.flex.revert-to-original-bookmark-star-icon` オプションを追加しました（FlexFox のデフォルトはハート型アイコン）。
- 実験的機能：`uc.flex.enable-gradient-highlight` オプションを追加。FlexFox ロゴ、サイドバーストライプ、ブックマークアイコンにグラデーション色を適用します。値は `0`（無効）または `1`（有効）を指定してください。現在は 1 種類のグラデーションのみ利用可能ですが、今後さらに多くの部位と色が追加される予定です。

**v3.2.7**  
- メニューのアイコン表示を無効にできる `uc.flex.disable-menu-icons` オプションを追加しました。  

**v3.2.6**
- アイコンのサイズを修正しました。

**v3.2.5**  
- 一部のメニューに欠けていたアイコンを追加しました。  

**v3.2.4**  
- サイドバー設定の **「カーソルを合わせた時にサイドバーを展開する」** を有効にすると、FlexFox のカスタム折りたたみ機能は無効化され、Firefox 標準の自動折りたたみ挙動が使用されるようになりました。この状態でも、Sidebery は <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> のショートカットキーやサイドバーの切り替えボタンを使って、**自動折りたたみ**と**常に展開**の状態を切り替えることができます。  
- また、Sidebery が常に展開された状態のときに、マウスホバー時のアニメーションによって軽微な画面の揺れが発生することがあります。これを抑えるために、アニメーションを無効化するオプション `uc.flex.disable-sidebery-hover-animations` を追加しました。ただし、無効化すると折りたたみ時の見た目の整然さがやや損なわれる場合があります。  

**v3.2.3**  
- Firefoxの「ホバーでサイドバーを展開」モード（ネイティブの縦型タブ）における表示の不具合を引き続き修正しました。  

**v3.2.2**  
- Firefoxのネイティブ縦型タブにおける「ホバーで展開」モード使用時の表示崩れをいくつか修正しました。  

**v3.2.1**  
- ネイティブの垂直タブを展開した際、サイドバーに隠れてしまう不具合を修正しました。  

**v3.2.0**  
- サイドバー切り替えボタンのホバー時に背景が消える不具合を修正しました。  
- Firefox v138で追加されたネイティブの垂直タブ「カーソルを合わせた時にサイドバーを展開する」モードに完全対応。  
  この設定を有効にすると、FlexFoxの垂直タブ自動折りたたみ機能は無効化され、Firefox標準の動作が使われます。  
  このモードでは、垂直タブバーの幅を自由に調整できます。  

<a href="#updates-top-3.3">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.1"></a>
<details>
<summary>📦 <b>v3.1.xの更新</b></summary>

**v3.1.9**  
- テーマ適用時にサイドバーの切り替えボタンが消える不具合を修正しました。  
- Sideberyの自動非表示を無効にした際、ブックマークツールバーとナビゲーションバーの位置が正しく調整されない問題を修正しました。 

**v3.1.8**  
- Nightly v140で、拡張パネルウィンドウでもサイドバーのヘッダーが表示されるようになったため、これを非表示にし、Sideberyなどのレイアウトを元に戻しました。  
- ナビゲーションバーと縦型タブの整列を調整しました。  

**v3.1.7**  
- Firefox標準の縦型タブを展開する際、アニメーションのタイミングがずれていた問題を修正しました。タブのラベル表示が幅の変化と同期するようになりました。  
- PowerShellインストーラーにおけるダウンロードファイルのサイズ推定値をより実際のサイズに近づけました。  

**v3.1.6**
- `content`フォルダに `uc-custom-content.css` を作成することで、ウェブページの表示に対する独自スタイルを適用できるようになりました。このファイルは `userContent.css` の末尾で読み込まれるため、前のスタイルを上書きできます。また、FlexFox本体には含まれていないため、今後のアップデートでも内容が上書きされることはありません。
- Gitクローン＋pullによる更新を行うユーザー向けに、プロジェクトのディレクトリ構成を整理しました。将来リリース予定のインストール・アップデートスクリプトにも対応しています。

**v3.1.5**  
- 新しいサイドバーが有効な場合に、不要なスタイルルールの適用を回避するようにしました。 
- クラシックサイドバーで、切り替えメニュー（スイッチャー）にカーソルを合わせた際にサイドバーが折りたたまれてしまう、長年の不具合を修正しました。  
_補足：このバグは長らく存在していましたが、影響が軽微で、修正にはわずかな性能コストが伴うため、これまで放置されていました。FlexFox が新しいサイドバーに完全移行した今、旧バージョンに区切りをつける形で修正を行いました。_

**v3.1.4**  
- Findbarの表示位置を微調整しました。

**v3.1.3**  
- Findbarを右下に配置した際に、一致件数が表示されない問題を修正しました。

**v3.1.2**

- Findbar（検索バー）のデフォルト位置が、*上部中央やや左寄り*から*右上*に変更されました。文字列型の新しい設定オプション `uc.flex.findbar-position` が追加されています：
  - `"top-center-left"` または `"0"` を指定すると、以前のデフォルトである上部中央左寄りに表示されます。
  - `"top-right"` または `"1"` を指定すると、現在のデフォルトである右上に表示されます。
  - `"bottom-right"` または `"2"` を指定すると、Firefox本来の下部右側に表示されます。
- `--uc-findbar-top` 変数は廃止されました。代わりに `--uc-findbar-x-position` と `--uc-findbar-y-position` により、任意の位置への調整が可能になりました。
- サイドバーの最小幅に関するハードコードを撤廃し、`--uc-sidebar-width` 変数によって最小幅を自由に設定できるようになりました。

**v3.1.1**

- Sideberyの折りたたみ・展開アニメーションのデフォルトを`ease-in-out`に変更し、Firefoxのネイティブ縦型タブと動作を統一しました（以前はSideberyが`linear`を使用していました）。アニメーションの種類は`uc-user-settings.css`内の`--uc-autohide-transition-type`変数でカスタマイズ可能です。
- Firefox標準の縦型タブのアニメーションも`--uc-autohide-transition-type`によって変更可能になりました。
- 新しいサイドバーを有効にしていてウィンドウが最大化されていない状態で、`uc.flex.fully-hide-sidebery`オプションを使うと、ウィンドウ端に余白が発生し、Sideberyの高さが正しく表示されない問題を修正しました。

今回のアップデートにより、旧バージョンの水平タブモードで利用可能だった全機能が縦型タブモードでも完全に利用可能となりました。FlexFox v3.1.1で、よりスムーズな移行が可能になります。

**v3.1.0**
- `uc-variables.css`の構成を見直し。ユーザーがよく使うカスタマイズ可能な変数をファイルの先頭にまとめ、分かりやすい説明を追加しました。
- FlexFoxによるツールバー背景色の上書き処理を全面的に再設計。テーマ適用時に発生していた背景画像のずれ、透明度の不具合、非アクティブウィンドウ時の表示崩れなどがすべて解消されたはずです。
- 垂直タブの折りたたみ／展開時のアニメーションがよりスムーズになりました。
- ナビゲーションバーの位置を微調整し、垂直タブとの整合性を改善しました。
- `uc.flex.allow-addons-to-change-toolbar-color`を切り替えても、サイドバーが上下にずれることがなくなりました。

<a href="#updates-top-3.1">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-3.0"></a>
<details>
<summary>📦 <b>v3.0.xの更新</b></summary>

**v3.0.7**
- Firefoxのネイティブタブ（横型・縦型の両方）を使用している場合に、アクティブなタブの背景ハイライトが正しく表示されない問題を修正しました。  
- メニューバーを表示し、ブックマークバーを自動的に隠す設定にしていると、テーマの背景画像がナビゲーションバーとブックマークバーの間でずれて表示される問題を修正しました。  
- Firefoxウィンドウが非アクティブ状態のときに、メニューバーの背景色が正しく切り替わらない問題を修正しました。

**3.0.6**
- インポートしている複数のスタイルを最新版に更新。  
  - 検索バーがフォーカスを失ったときの閉じるアニメーションを追加。  
  - パネルが開いている際にナビゲーションバーが非表示にならないよう挙動を改善。  
- 潜在的な不具合やデバッグの困難を避けるため、非標準の構文を修正しました。

**v3.0.5**  
- `uc.flex.allow-addons-to-change-toolbar-color` を有効にした際に発生する、サイドバーストライプの位置ずれを修正しました。

**v3.0.4**  
- タイプミスを修正しました。  
- 新しいサイドバーのオプション `タブとサイドバーを隠す` を有効にした際に、ブックマークツールバーの水平方向のずれを修正しました。

**v3.0.3**  
- `uc.flex.fully-hide-sidebery` が有効、または全画面モードの際に、サイドバーストライプが展開できない問題を修正しました。併せて、同条件下で発生していたサイドバーストライプと Sidebery のアニメーションの同期ズレも修正しています。  
- メニューバーの背景色がナビゲーションツールバーと一致しないテーマの表示不具合を修正しました。

**v3.0.2**  
- サイドバーが右側にある場合の展開・折りたたみアニメーションの不具合を修正しました。  
- ネイティブの縦型タブもSideberyと同じ展開／折りたたみ速度になりました。`uc.flex.sidebery-fast-hover-expand` または `uc.flex.sidebery-slow-hover-expand` オプションで速度を調整できます。または `--uc-autohide-*` および `--uc-hover-*` の変数を直接編集して、お好みの速度に変更することもできます。

**v3.0.1**  
- `uc.flex.disable-bookmarks-autohide` を使用中に、新しいサイドバーのサイドバーストライプの位置がずれる問題を修正しました。  
- `uc.flex.disable-sidebery-autohide` を使用中に、サイドバーストライプの幅が不正になる問題を修正しました。

**v3.0.0**
- Firefoxのネイティブ縦型タブとSideberyを統合しました。  
  - Sideberyが有効な場合、ネイティブの縦型タブは自動的に非表示になり、新しいサイドバーはSidebery上部の細いカラーストライプ（サイドバーストライプ）に折りたたまれます。サイドバーストライプにマウスカーソルを合わせると、サイドバーのツールボタンが表示されます。  
  - Sideberyが無効な場合（たとえば別のサイドバーツールや拡張機能を開いたとき）は、代わりにネイティブの縦型タブが表示されます。  
  - F1キーでSideberyを素早く切り替えると、Sideberyとネイティブの縦型タブは同じ幅とレイアウトを共有しているため、シームレスに切り替わるように見えます。  
  - サイドバーが左側・右側のどちらに配置されていても、自動でレイアウトが調整され、UIに適応します。  
- 数値オプション `uc.flex.max-visible-vertical-pinned-tabs` を新たに追加しました（設定可能範囲：4～6）。このオプションは、ネイティブの縦型タブパネルの各列に縦方向で表示できるピン留めタブの数を制御します。初期値は4です。縦に並ぶピン留めタブの数がこの値を超えると、スクロールバーが表示されます。

> [!IMPORTANT]
> ネイティブの縦型タブが自動的に折りたたまれ、ホバーで展開されます。`サイドバーを展開します`ボタン（Alt+Ctrl+Z）でこの機能を有効にできます。 
> <details>
> <summary>🖼️ <b>ネイティブ垂直タブの自動折りたたみのデモ</b></summary>
> <p><code>uc.flex.show-pin-tabs-separator-in-expanded-state</code> が false の状態でネイティブ垂直タブを展開した例</p>
> <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/vertical-tabs-expanded.webp" alt="vertical-tabs-expanded" width="50%" />
> <p><code>uc.flex.show-pin-tabs-separator-in-expanded-state</code> が false の状態でネイティブ垂直タブを折りたたんだ例</p>
> <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/vertical-tabs-collapsed.webp" alt="vertical-tabs-collapsed" width="50%" />
> </details> 

> [!TIP]
> **ユーザーは現在、`components` フォルダー内に `uc-user-settings.css` ファイルを作成することで、FlexFox のスタイルをカスタマイズできます。このファイルは FlexFox の後に読み込まれ、そのスタイルを上書きするため、将来的なアップデート後もカスタム変更が保持されます。**  
> **詳細は次のセクションをご覧ください: [User-Customizable Styles (`uc-user-settings.css`)](https://github.com/yuuqilin/FlexFox?tab=readme-ov-file#-user-customizable-styles-uc-user-settingscss)**

<a href="#updates-top-3.0">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-2.0"></a>
<details>
<summary>📦 <b>v2.x.xの更新</b></summary>

**v2.1.2**  
- ネイティブの縦型タブと `uc.flex.disable-bookmarks-autohide` が両方有効な場合に、ブックマークバーがずれる問題を修正しました。  
- フルスクリーン時にURLバーの遷移が遅れる問題を修正しました。  

**v2.1.1**  
- Firefox v137でネイティブ縦型タブの背景が透過になる問題を修正しました。  
- `uc.flex.disable-native-vertical-tabs-autohide` オプションを追加しました。trueに設定するとネイティブ縦型タブの自動折りたたみを無効化できます。  

**v2.1.0**  
- ネイティブの縦型タブが自動的に折りたたまれ、ホバーで展開されます。`サイドバーを展開します`ボタン（Alt+Ctrl+Z）でこの機能を有効にできます。  
- 新しいオプション `uc.flex.show-pin-tabs-separator-in-expanded-state` を追加し、ネイティブの垂直タブ使用時にピン留めタブのパネルに区切り線を表示できるようになりました。  
- ネイティブの縦型タブを有効にした際にテーマが適用されない不具合と、ブックマークバーを自動的に非表示にした時に背景画像が崩れる問題を修正。  
- **`components` フォルダに `uc-user-settings.css` を作成することで、FlexFox のスタイルをユーザーが自由に上書きできるようになりました。このファイルは FlexFox より後に読み込まれるため、FlexFox を更新しても設定が上書きされることはありません。**  
- ネイティブの縦型タブとSideberyの統合はまだ未対応で、同時には使用できません。  

サイドバーのツールボタンのデザインは、@Godiesc 氏の [firefox-gx](https://github.com/Godiesc/firefox-gx) を参考にしています。優れた実装に感謝します。  

**v2.0.3**  
- Firefox v138+との互換性を確保するために、`sidebar-positionend`属性を追加し、新しいサイドバーの幅を少し調整しました。  

**v2.0.2**  
- `@media` ルールを Firefox v137+ に対応するよう更新。  

**v2.0.1**  
- ウィンドウが最大化されていない時、上部に1pxの枠線を追加しました。  
- スタイルを整理し、不要なルールやコメントを削除しました。  

**v2.0.0**:  
- コア機能を完全に再設計し、旧バージョンと比べ速度が28倍向上しました。  
   - 起動後、初回の右クリックメニューの表示時間は13msで、Firefoxのネイティブテーマと全く同じ速度です。  
   - タブが205個ある状態で「すべてのタブを一覧表示」を開く時間も26msで、こちらもネイティブテーマと同等です。  
   - つまり、再設計により、v2.0.0がFirefoxのパフォーマンスに与える影響はほぼ皆無と言えます。  
- Nightly (v135)のアドレスバーとネイティブ縦型タブの表示問題を修正しました。  

<details>
<summary>🖼️ <b>新機能の使用例</b></summary>
<p>ダークテーマで<code>uc.flex.disable-sidebery-autohide</code>を有効化したFlexFox：</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/disable-sidebery-autohide.webp" alt="disable-sidebery-autohide" width="98%" />
<p><code>uc.flex.fully-hide-toolbox</code>と組み合わせた表示：</p>
<img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/disable-sidebery-autohide-with-fully-hide-toolbox.webp" alt="disable-sidebery-autohide-with-fully-hide-toolbox" width="98%" />
</details>

<a href="#updates-top-2.0">🔝 セクションの先頭へ戻る</a>
</details>

<a id="updates-top-1.0"></a>
<details>
<summary>📦 <b>v1.x.xの更新</b></summary>

**v1.1.1**:
- テーマ適用時に検索バーの背景色が正しく表示されない問題を修正しました。

**v1.1.0**:
- テーマ背景が有効で、ブックマークツールバーの自動非表示を使用する際に、ホバーで背景画像が途切れる問題を修正しました。
- ズームレベルのテキストの明るさを調整しました。
- Nightly (v135) におけるウィンドウコントロールの位置の問題を修正しました。`tabsintitlebar` 廃止後の `customtitlebar` との互換性を対応済み。
- Sideberyの自動折りたたみを無効化するオプション`uc.flex.disable-sidebery-autohide`を追加しました。

> [!IMPORTANT]
> v1.1.0版の`sidebery-styles.json`をインポートする前に、旧バージョンのスタイルを削除してください。Sideberyの設定（歯車アイコン）> `Styles editor` > `Sidebar` と `Group page` の両セクションでスタイルをすべてクリアしてから、新しいスタイルをインポートしてください。  
> また、`sidebery-settings.json` をインポートすると、パネルデータが失われる場合がありますので、必ず事前にスナップショットでバックアップを作成してください。

**v1.0.4**:
- ウェブページのズームレベルがデフォルトでない場合、ズームレベルアイコンを常に表示するようにしました。
- ウェブページがブックマーク済みの場合、ブックマークの星アイコンを常に表示するようにしました。  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/urlbar-star-light.webp" alt="urlbar-star-light" width="380" />  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/urlbar-star-dark.webp" alt="urlbar-star-dar" width="380" />

**v1.0.3**:
- `uc.flex.allow-addons-to-change-toolbar-color` オプション有効時のパフォーマンスを最適化し、v1.0.2と比較して速度が1.4倍向上しました。

**v1.0.2**:
- URLバーのスイッチャーとチックレットの表示を改善。
- テーマや拡張機能がツールバー背景を変更可能にするオプション `uc.flex.allow-addons-to-change-toolbar-color` を追加。  
   <img src="https://github.com/yuuqilin/media-assets/raw/FlexFox/assets/allow-addons-to-change-toolbar-color.webp" alt="allow-addons-to-change-toolbar-color" width="98%" />

**v1.0.1**:  
- URLバーのトラッキング保護アイコンが非表示にならない問題を修正しました。 
- `uc-pdf.js.css` を追加しました。 
- LICENSEファイルを追加しました。

**v1.0.0**:
- パフォーマンスが劇的に向上し、従来版と比べて約100倍の高速化を実現しました。コンテキストメニューの表示にかかる時間は標準UIと比べてわずか**16ms**の差に抑えられています。

> [!IMPORTANT]
> Firefox v133より前のバージョンでFlexFoxをお使いの方は、アップデート前に`about:config`で`uc.flex.`を検索し、該当する設定をすべて削除してください。

<a href="#updates-top-1.0">🔝 セクションの先頭へ戻る</a>
</details>