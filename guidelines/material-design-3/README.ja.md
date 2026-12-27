# Material Design 3 UIデザインガイドライン

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) · [Repository](../../README.md)

## デザインディレクション

UI実装時は、GoogleのMaterial Design 3（M3）を基本のデザイン言語とする。
単にカードや角丸を使用するのではなく、**Googleのアプリのような明快な情報階層、トーンの揃った面、端末幅に応じたレイアウト、操作に反応するUI**を実際の画面に反映すること。

- ブランド固有の配色・用途・業務仕様を維持し、M3の色の役割、書体、形状、操作状態を共通化する。
- M3を指定された画面では、AppleのLiquid Glass風の質感を混在させない。透明ガラスや大きな影ではなく、面の色と形で階層を表現する。
- 管理画面では読みやすさと情報密度を優先し、一般ユーザー向け画面では余白とメリハリを重視する。Material 3 Expressiveの強い形状・動きは、用途に合う重要な場面に限定する。
- 既存のデザインシステムやコンポーネントを活用する。特定のUIライブラリの導入は必須ではない。

## 1. レイアウトとAdaptive Design

画面をApp bar（上部の文脈・操作）、Navigation（主要な移動）、Pane（内容）に分け、コンテンツを中心に構成する。端末名ではなく利用可能なウィンドウの幅・高さでレイアウトを選ぶ。

### Canonical layouts

内容と操作の関係に応じて、次の3種類を使い分ける。

| レイアウト | 適した用途 | 狭い画面 | 広い画面 |
| --- | --- | --- | --- |
| Feed | 商品・記事・作品などを比較しながら探す | 縦1列または無理のないグリッド | 内容に応じて列数を増やす |
| List-detail | メール・注文・課題など、一覧から対象を選び詳細を確認する | 一覧と詳細を個別に表示 | 一覧と選択中の詳細を横に並べる |
| Supporting pane | 編集、地図、分析など、主画面に補助情報や操作が必要 | 補助情報を折りたたみ、シートや切替で開く | 主領域を大きく確保し、補助領域を隣に置く |

- List-detailの詳細は単体でも意味を持つ。Supporting paneは主領域の内容を補佐する。この違いで選択する。
- 幅の狭い端末でPCの2列を無理に縮小しない。広い画面でも不要な分割を増やさない。
- 選択中の項目、スクロール位置、入力中の内容をできる限り保持する。詳細から戻ると元の一覧状態に戻る。
- 一時的な操作にはシートやダイアログを使えるが、多段のモーダルは避ける。

### ブレークポイントとナビゲーション

M3のWindow size classを参考にしたWeb向け初期値。単位はCSS pxであり、Androidのdpと同一の物理寸法を示すものではない。

| 幅 | 基本構成 |
| --- | --- |
| Compact: 600px未満 | 1ペイン。主要な遷移先が少数なら下部Navigation bar、その他はメニュー |
| Medium: 600〜839px | Navigation railを検討。読みやすい幅を確保し、必要な場合のみ複数ペイン |
| Expanded: 840〜1199px | Railまたはサイドメニュー。内容に応じて2ペイン |
| Large: 1200〜1599px / Extra-large: 1600px以上 | 幅のあるRailやDrawer、複数ペイン、コンテンツの最大幅を活用 |

- 主要ナビゲーションの意味・順序・選択状態は幅が変わっても一定にする。タブは同一ページ内の分類に使い、主要画面遷移と混同しない。
- 選択状態はトーンのある背景、アイコンの塗り、文字などを組み合わせて示す。固定ナビゲーションが本文やフォーカスを隠さないようにする。
- 4pxまたは8pxを間隔の基準とし、外側の余白16〜24px、広い画面の余白24〜32px、ペイン間16〜24pxから調整する。利用可能な高さ、文字拡大、長い日本語・韓国語でも崩れない構成にする。
- FeedのWeb実装では、カードの最小幅を確保して列数を変える。横幅を埋めるだけの引き伸ばしや不要な横スクロールを避ける。

## 2. 配色とデザイントークン

同系統の色で面をまとめ、操作の優先度に応じてアクセントを使用する。すべての要素にブランド色を使わない。

| 色の役割 | 用途 |
| --- | --- |
| Primary / On Primary | 最も重要な操作とその上の文字・アイコン |
| Secondary / Tertiary | 補助的な選択、識別、限定的な強調 |
| Primary Container等 / 対応するOn色 | 穏やかな強調面と、それに対応する文字・アイコン |
| Surface / On Surface | 背景と通常の文字 |
| Surface Container（Low〜Highest等） | ナビゲーションやカードなどの面の区別 |
| Outline / Outline Variant | 操作境界や控えめな区切り |
| Error / On Error等 | 入力エラーや異常の明示 |

- 塗りと文字色は役割ごとに組み合わせる。ライト・ダークモードで同じ意味のトークンを使い、明暗に応じて値だけを変える。
- ブランドの基準色から調和したトーンを設計する。対応環境でDynamic Colorを採用してもよいが、固定テーマを用意し、ブランドや意味色を壊さない。Google固有の配色を機械的にコピーする必要はない。
- `--color-primary`、`--color-on-primary`、`--color-surface` のような意味を持つトークンで共通化する。個別コンポーネントに色の直書きを繰り返さない。

## 3. タイポグラフィとアイコン

**RobotoまたはRoboto Flexを基準に、ブランド書体や各言語に対応するフォントを組み合わせる。** Webでは例として次のスタックを使用する。必要な書体は利用許諾を確認して読み込み、未読み込み時も自然に表示する。

```css
font-family: Roboto, "Noto Sans JP", "Noto Sans KR", system-ui, sans-serif;
```

- Display、Headline、Title、Body、Labelを文章の役割に合わせて使い分ける。サイズとウェイトで階層を示し、見出しをすべて太く大きくしない。
- Web向けの目安はDisplay 36〜48px、Headline 24〜32px、Title 18〜22px、Body 14〜16px、Label 12〜14px。相対単位も活用し、本文の行間は1.5前後を起点に調整する。
- 数値比較には等幅数字、コードやログには等幅書体を活用する。ラベルは短く、自然で具体的な文言にする。
- アイコンはMaterial Symbolsなど意味が分かるものを選び、線の太さ・サイズ・スタイルを揃える。通常24px程度を起点とし、選択中は塗りなどで区別できる。アイコンの見た目と押せる面積を別に考える。

## 4. ShapeとElevation

- 形状は役割に合わせて数種類のトークンに統一する。Web向け初期値は入力欄4〜8px、カード12〜16px、シートやダイアログ24〜28px、通常のピル型ボタンは十分な角丸。すべての要素をカプセルにしない。
- 基本の面は不透明で、ニュートラルなSurfaceカラーを用いる。隣接する面にわずかな色の差をつけて前後関係を示す。
- 影は浮遊操作、メニュー、重なる面など必要な箇所に限定する。Elevated、Filled、Outlinedのカードを使い分け、単なる枠や影のためにカードを重ねない。
- ダイアログの背後には視線を集中させるScrimを設ける。強いグラデーション、立体効果、濃い影で階層を代用しない。

## 5. コンポーネントの設計

- 主要操作はFilled button、補助操作はTonal / Outlined / Text buttonを用途ごとに選択する。FAB（Floating Action Button）は明確で頻繁に使う主要操作がある場合だけ採用する。
- ボタンやフィールドの高さ、ラベルと入力欄の間隔、行の整列を揃える。入力ラベルは常に認識できるようにし、placeholderで代用しない。エラーは該当項目の近くに理由と修正方法を表示する。
- 一覧は情報が比較しやすい位置に要素を揃え、行自体が詳細への導線なら行全体を操作可能にする。選択にはCheckbox、Radio、Switchを意味に応じて使い分ける。
- Chipは絞り込みや選択済み条件の表示など実際の用途に限る。バッジは注意が必要な件数・状態を優先し、無意味に増やさない。
- 一時的な結果通知にはSnackbarを使う。重要な失敗や要確認事項はすぐ消える通知だけに頼らない。重大な操作の確認にはDialogを使い、長い編集は専用画面を優先する。
- 読み込み表示は処理に合うProgress indicatorやSkeletonを選び、本表示と同じ領域を確保する。空状態・エラー状態では次にできる操作を示す。

## 6. モーションと操作状態

- 操作できる要素にはHover、Focus、Pressed、Selected、Disabledを明確に設計する。MaterialのState layer（薄い状態色の重ね合わせ）や控えめなRippleで反応を伝える。キーボードフォーカスは別途明示する。
- メニューやシートは発生元・位置と対応する方向に展開する。タブ間の移動は短く水平に、一覧から詳細へは関係が理解できる遷移にする。
- 日常的な業務画面は機能的で短いStandard系の動きを基本とし、Expressiveな弾性や形状変化は重要な操作に限定する。Web向け初期値は状態変化120〜180ms、メニュー200〜280ms、画面遷移250〜350ms程度。アニメーションを待たなければ次の操作ができない設計は避ける。
- `prefers-reduced-motion` を尊重し、移動や形状変化を減らしても内容・操作を維持する。自動で動き続ける装飾を避け、必要な場合は停止等の手段を提供する。

## 7. アクセシビリティ

- WebはWCAG 2.2 AAを目標にする。通常文字4.5:1以上、大きな文字3:1以上、識別に必要な非テキストUI境界や状態表示3:1以上を基準に、実際の色の組み合わせを確認する。
- タッチ可能な操作領域は48×48 CSS px程度を初期目標とし、密度を高める場合も操作の区別と十分な間隔を保つ。
- 色だけで状態を伝えない。適切なHTML要素、ラベル、選択状態、フォーカス順、ダイアログのフォーカス管理を用い、キーボードや支援技術からも操作できるようにする。
- 文字拡大・画面拡大・横向き・狭い幅でも機能を失わない。ドラッグやジェスチャーのみを操作手段にしない。

## 参考資料

> **参考資料の参照方針（AI向け）**
> 本ファイルを基本の設計指針とし、原則としてリンク先を読み込む必要はない。実装に必要な情報が不足する場合や、最新の公式仕様を確認する必要がある場合に限り、該当する資料・箇所だけを参照する。すべてのリンクを一括取得したり関連ページを網羅したりしない。

- [Material Design 3 — Canonical layout examples](https://m3.material.io/foundations/layout/canonical-examples/overview)
- [Material Design 3 — Scaffold](https://m3.material.io/m3/pages/scaffold)
- [Android Developers — Canonical layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts)
- [Android Developers — Window size classes](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes)
- [Android Developers — Adaptive navigation](https://developer.android.com/develop/adaptive-apps/guides/build-adaptive-navigation)
- [Material Design 3 — Grids & spacing](https://m3.material.io/foundations/layout/grids-spacing/density)
- [Material Design 3 — Color roles](https://m3.material.io/styles/color/the-color-system/)
- [Material Design 3 — Design tokens](https://m3.material.io/m3/pages/design-tokens)
- [Material Design 3 — Typography](https://m3.material.io/styles/typography/overview)
- [Material Design 3 — Fonts](https://m3.material.io/styles/typography/fonts)
- [Material Design 3 — Shape](https://m3.material.io/styles/shape/overview-principles)
- [Material Design 3 — Elevation](https://m3.material.io/styles/elevation/applying-elevation)
- [Material Design 3 — Components](https://m3.material.io/components/)
- [Material Design 3 — States](https://m3.material.io/m3/pages/interaction-states)
- [Material Design 3 — Motion](https://m3.material.io/styles/motion)
- [Material Design 3 — Transitions](https://m3.material.io/styles/motion/transitions)
- [Google Fonts — Material Symbols](https://developers.google.com/fonts/docs/material_symbols)
- [Material Design 3 — Accessibility](https://m3.material.io/foundations/designing/structure)
- [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)

本書はGoogleのMaterial Design 3をWebアプリ向けに解釈した独自の設計指針。数値、CSS、適用例は本書で定めた初期案であり、Google公式の指定値ではない。Googleによる公式ガイドライン・公認を示すものではない。
