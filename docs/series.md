# roomシリーズの運用 / Series maintenance

プロフィールは `README.md`（日本語）と `README.en.md`（英語）で管理します。どちらも共通紹介 → BLUE → RED → オフライン案内 → その他の順です。`blue-series`、`red-series`、`offline` のアンカーは、各教材からのリンクに使うため維持してください。

Both overview files use the same order: shared introduction, BLUE, RED, offline use, and other projects. Keep the `blue-series`, `red-series`, and `offline` anchors stable for links from individual courses.

## キャラクターの担当 / Character assignments

共通の船には6人が登場します。BLUEの既存担当を保ち、REDでも1人につき1教材を担当します。REDの未割当欄は将来の管理用で、公開概要に架空の教材や準備中カードを追加するものではありません。

The shared ship has six characters. Preserve their existing BLUE assignments; each may also represent one RED course. Unassigned RED slots are planning information, not published or announced courses.

| Stable character ID | 外見 / Appearance | BLUE | RED |
| --- | --- | --- | --- |
| `wizard` | 紫の帽子、杖と本 / Purple hat, staff and book | [Linuxroom](https://github.com/retiacole/linuxroom) | 未割当 / Unassigned |
| `knight` | 青い羽飾り、剣と盾 / Blue plume, sword and shield | [SOCroom](https://github.com/retiacole/socroom) | 未割当 / Unassigned |
| `cleric` | 白と青の衣装、杖と本 / White and blue robes, staff and book | [pcaproom-easy](https://github.com/retiacole/pcaproom-easy) | 未割当 / Unassigned |
| `martial-artist` | 黒髪、オレンジ色の道着 / Dark hair, orange martial-arts outfit | [SOCroom-easy](https://github.com/retiacole/socroom-easy) | 未割当 / Unassigned |
| `ranger` | 緑のフード、ランタンと虫眼鏡 / Green hood, lantern and magnifying glass | [ThreatHunting-room](https://github.com/retiacole/threathunting-room) | 未割当 / Unassigned |
| `warrior` | 赤髪、鎧と丸盾、船の右端 / Red hair, armor and round shield; rightmost on the ship | [Logroom](https://github.com/retiacole/logroom) | [pentestroom](https://github.com/retiacole/pentestroom) |

担当は各BLUE教材の `docs/images/*-character.png` とREADMEの紹介画像に対応します。pentestroomのキャラクターはREADME・紹介ページのみに使用し、演習のホーム、操作画面、完了画面には出しません。

Assignments correspond to the character artwork in each BLUE repository's `docs/images` directory and README. In pentestroom, use the character only on the README and introduction page, never on the exercise home, workbench, or completion screens.

## デザイン / Design

- 共通マストヘッド：`assets/room-series-banner-six.png`。6人と船をシリーズ共通の顔として残します。
- BLUE：`assets/blue-series.svg`。濃紺 `#102e50`、青 `#1d4ed8`、水色 `#38bdf8`。
- RED：`assets/red-series.svg`。深い赤 `#481f28`、赤 `#dc3b45`、コーラル `#fb8279`。
- 色だけに頼らず、シリーズ名と学習テーマを本文にも記載します。SVG内の文章は概要の代わりにせず、画像の代替テキストも付けます。
- GitHub READMEでは任意のCSSに依存せず、画像・Markdown・対応しているHTMLだけで構成します。各教材は同じSVGをローカルに持ち、プロフィールの画像配信に依存しないようにします。

Keep the shared masthead. Use the BLUE and RED SVG banners consistently, repeat their meaning in normal text, provide image alternatives, and avoid arbitrary CSS in GitHub READMEs. Individual course repositories keep local copies of their series banner.

## 教材を追加するとき / Adding a course

1. 教材名、テーマ、URL、対応言語、オフライン用HTMLの入手方法を決めます。既存教材のURLは変えません。
2. REDの場合は未割当の担当者を選び、この表を更新します。主要BLUE6教材とWazuh・Windows CLI・PowerShellの関連教材を混同しないようにします。
3. 紹介ページ、演習への直接リンク、リポジトリを公開・確認してから、日英の概要に同じ教材を追加します。
4. 教材の数や対応機能は、公開されているREADMEと照合します。パンフレットを更新する場合は、その掲載範囲も明記します。

Define the course, scope, URLs, supported languages, and offline instructions; assign an available RED character; verify publication before adding both overview entries; and keep stated counts and brochure scope aligned with published content.
