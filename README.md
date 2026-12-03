<p align="center">
  <img src="assets/room-series-banner-six.png" width="960" alt="船に乗るroomシリーズの6人のキャラクター">
</p>

# roomシリーズ

**ブラウザからはじめる、セキュリティの基礎。**

日本語 · [English](README.en.md) ｜ [BLUE：守るために学ぶ](#blue-series) · [RED：弱点を確かめる](#red-series) · [オフラインで使う](#offline) · [質問・不具合を報告する](#support)

Linuxコマンド、ログ、ネットワーク、セキュリティ調査を、ひとつずつ試せる自習教材です。ソフトウェアのインストールが難しい職場でも使えるよう、ブラウザだけで動作し、HTMLを保存すればオフラインで演習できます。

**BLUE**では守るための基礎・検知・調査を、**RED**では攻撃手法を通じた弱点の検証・影響の確認・報告を学びます。どちらも、観察した事実を根拠にして考えることを大切にしています。

<a name="blue-series"></a>

## BLUE SERIES — 守るための基礎・検知・調査

<img src="assets/blue-series.svg" width="960" alt="BLUE SERIES：守るための基礎・検知・調査">

ログを読むところから、コマンド操作、通信の読解、SOCの判断、脅威ハンティングへ。既存の6教材をBLUEシリーズとしてまとめています。

### 1. SOCroom-easy — はじめてのログとSOC業務

初級・中級・上級の**63問**で、時刻・アカウント・処理結果を読み取り、検索・資料の照合・短い報告を練習します。Linuxの知識がなくても始められます。日本語・英語対応。

[教材を開く](https://retiacole.github.io/socroom-easy/) · [説明・ソース](https://github.com/retiacole/socroom-easy)

### 2. Linuxroom — 調査に使うコマンドの基礎

ファイルの移動・閲覧から、検索・集計・パイプまで、**3段階121課題・49コマンド**を練習します。ひとつずつ操作をつなぎ、途中の結果を見ながら理解できます。日本語・英語対応。

[教材を開く](https://retiacole.github.io/linuxroom/) · [説明・ソース](https://github.com/retiacole/linuxroom)

### 3. Logroom — コマンドでログを調べる

認証・Web・DNSなどのログを検索・集計・照合します。**本編10ケース・104問、準備4問、根拠付きの出口演習2本**を収録。61コマンドを使い、証拠から何が起きたのかを考えます。日本語・英語・タイ語対応。

[教材を開く](https://retiacole.github.io/logroom/) · [説明・ソース](https://github.com/retiacole/logroom)

### 4. pcaproom-easy — パケットから通信を読む

Wireshark風の画面で、DNS・TCP・HTTPなどのプロトコルと通信の流れを確認します。**54演習・101設問**を通じて、パケットのどこに根拠があるかを確かめます。日本語・英語対応。

[教材を開く](https://retiacole.github.io/pcaproom-easy/) · [説明・ソース](https://github.com/retiacole/pcaproom-easy)

### 5. SOCroom — 調査・判断・対応・報告

操作チュートリアル、端末隔離の実行確認まで進む**ガイド付き実務演習6件、難易度別15件**を収録。ログ・資料・照会を組み合わせて状況を判断します。時間制限なし・2件並行の練習も選べます。日本語・英語対応。

[教材を開く](https://retiacole.github.io/socroom/) · [説明・ソース](https://github.com/retiacole/socroom)

### 6. ThreatHunting-room — 仮説から始める調査

**本編38問、操作チュートリアル、任意の卒業演習**で、証拠・反証・観測の限界を確かめます。分かったことを整理し、次の調査計画や改善へつなげます。日本語・英語対応。

[教材を開く](https://retiacole.github.io/threathunting-room/) · [説明・ソース](https://github.com/retiacole/threathunting-room)

### おすすめの学習順

迷ったら、**SOCroom-easy初級 → Linuxroom初級 → SOCroom-easy中級・上級 → Logroom → pcaproom-easy → SOCroom → ThreatHunting-room**の順で進められます。

<details>
<summary>各段階で練習することを見る</summary>

1. **SOCroom-easy初級**：画面上のログを読み、時刻・アカウント・処理結果に慣れる。
2. **Linuxroom初級**：ファイルの移動・閲覧・検索・集計の操作を練習する。
3. **SOCroom-easy中級・上級**：より複雑なログと調査課題に取り組む。
4. **Logroom**：コマンドでログを検索・集計・照合し、証拠から出来事を考える。
5. **pcaproom-easy**：パケットの詳細と、DNS・TCP・HTTPの通信の流れを読む。
6. **SOCroom**：操作チュートリアル → ガイド付き実務演習 → 難易度「低」の順に、調査・判断・報告をつなげる。
7. **ThreatHunting-room**：仮説をログや反証と比較し、次のハントや改善を計画する。

</details>

全問クリアしてから次へ進む必要はありません。Linux操作に慣れていれば初級を省略でき、ネットワークに興味があればpcaproom-easyから始めても大丈夫です。Logroomとpcaproom-easyは順番を入れ替えたり、並行して進めたりできます。

### BLUEの関連教材

主要6教材に加えて、特定のツールや日常のIT調査を練習できます。

- **[Wazuhroom](https://retiacole.github.io/wazuhroom/)**：Wazuhを使うSOC業務の基本フロー。操作入門1件と調査6件で、アラート確認から調査・判断・報告まで。 [説明・ソース](https://github.com/retiacole/wazuhroom)
- **[WindowsCLIroom](https://retiacole.github.io/windowsCLIroom/)**：WindowsコマンドによるITトラブルシューティング。5コース・56レッスンで、ファイル・PC・ネットワーク・AD環境の確認から復旧まで。 [説明・ソース](https://github.com/retiacole/windowsCLIroom)
- **[PowerShellroom](https://retiacole.github.io/powershellroom/)**：PowerShellのオブジェクトとパイプライン。5コース・50レッスンで、CSV/JSON・プロセス・サービス・DNS/TCP/HTTPの確認と報告を練習。 [説明・ソース](https://github.com/retiacole/powershellroom)

3教材とも日本語・英語、オフラインに対応しています。

### BLUEシリーズのパンフレット

主要6教材・おすすめの学習順・オフラインでの始め方を、URLとQRコード付きのA4・2ページにまとめています。REDシリーズは掲載していません。各教材の最新内容は、それぞれのREADMEをご覧ください。

[日本語版PDF](brochures/logroom-series-brochure-ja.pdf?raw=true) · [English PDF](brochures/logroom-series-brochure-en.pdf?raw=true)

<a name="red-series"></a>

## RED SERIES — 弱点の発見・検証・報告

<img src="assets/red-series.svg" width="960" alt="RED SERIES：弱点の発見・検証・報告">

攻撃手法を学び、弱点が成立する条件と、実際に確認できた影響を整理するシリーズです。侵入できたこと、取得できた権限、読み取れたデータを区別し、証拠に基づいて報告します。

### 第1弾：pentestroom

<a href="https://retiacole.github.io/pentestroom/"><img src="assets/pentestroom-banner.png" width="960" alt="pentestroomの紹介：船の右端にいる赤髪の戦士を描いたREDシリーズのバナー"></a>

**観察する。確かめる。根拠を残して、伝える。**

初心者が解説を読みながら、ペネトレーションテストの流れを体験する教材です。日本語・英語に対応しています。

- **はじめてのPentest**：対象と範囲の確認、ポートスキャン、サービスの調査、PoCの確認、侵入、権限の確認、報告まで。
- **8つのWeb脆弱性ラボ**：SQLインジェクション、コマンドインジェクション、IDOR、パストラバーサル、ファイルアップロード、認証・本人確認、SSRF、XSS。HTTPリクエストとHTTPレスポンスを観察し、証拠を選び、修正前後を比較します。
- **実践ミッションと振り返り**：複数の記録をまとめ、結論を支える証拠を選んで報告します。

BLUEをすべて終える必要はありません。pentestroom内の操作入門から始められます。キャラクターは紹介ページにだけ登場し、演習画面は職場での自習に使える落ち着いた構成です。

**[紹介ページを見る](https://retiacole.github.io/pentestroom/) · [演習を直接開く](https://retiacole.github.io/pentestroom/pentestroom.html)**
[説明・ソース・オフライン版](https://github.com/retiacole/pentestroom)

REDの教材は、今後このシリーズに追加していきます。

<a name="offline"></a>

## 職場・オフラインで使うには

1. 各リポジトリのREADMEから、オフライン用HTMLを保存します。
2. 保存したHTMLを、JavaScriptが利用できるブラウザで開きます。
3. 進捗の保存・書き出し方法は、各教材の案内を確認してください。

コマンド、HTTP通信、調査画面は、基礎を理解するための学習用シミュレーターです。実際のOSや専門ツールのすべてのコマンド・オプション・挙動を再現するものではありません。

<a name="support"></a>

## 質問・不具合・改善提案

**[質問・不具合を報告する](https://github.com/retiacole/retiacole/issues/new/choose)**

教材で分かりにくかった点、動作の問題、改善のアイデアを、日本語・英語どちらでもお寄せください。「質問・改善提案」または「不具合報告」を選び、フォームに分かる範囲で記入できます。

教材ごとのREADMEにも同じ案内があります。シリーズ全体の相談や、どの教材の窓口か迷う場合は、上の共通窓口をご利用ください。

投稿にはGitHubアカウントが必要です。投稿内容と返信は公開されるため、個人情報や社内の機密情報は含めないでください。返信は投稿したIssue上で行います。

## その他のプロジェクト

[Hanabi simulator](https://retiacole.github.io/hanabi-simulator/) — 10種類の花火を、重力・空気抵抗・風・煙とともに観察できる3D花火シミュレーター。 [説明・ソース](https://github.com/retiacole/hanabi-simulator)

[綴 · Markdown Editor](https://github.com/retiacole/markdown-editor) — 日本語・英語を切り替えられるMarkdownエディタ。ライブプレビュー、検索・置換、タブ編集、HTML・PDF書き出しに対応。 [HTMLファイル](https://github.com/retiacole/markdown-editor/blob/main/index.html)

---

制作にはAI（OpenAI Codex）を活用しています。
