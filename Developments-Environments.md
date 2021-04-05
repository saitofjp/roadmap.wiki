開発は1人で成立することはほとんどなく、開発者をスケールさせる必要があります。

従来のコマンド&コントロール型のマネジメントから、開発者の効果を高めることで開発効果を高めることが重要になりました。
そのため、個々がオーナシップを発揮して効率的な環境作りすることやコミュニケーションが重要になります。

ようするに、他人の部屋がどんなに汚れててもいいけど、それが自分の部屋だったら嫌だよねの精神。

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) hogehoge
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) sageage
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャを知る 🌱[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 🌱[[Computer Science]]

## Documentation/コミュニケーション Tool

コミュニケーションコストは高いことを常に意識し、チーム全体のコミュニケーションコストを下げるのが大事。
オンラインのドキュメンテーションツールを用意する。Slack等のチャットツールを用意する。

* ドキュメンテーション
  * Confluence
  * GoogleDrive
  * Github wiki 
  * Doc Repository
* チャットツール
  * Slack
* フォーマット
  * Markdown/Asciidoc/ChangeLog
* Readme/Development Wiki
  * これだけ見ると良い1ページを作りましょう。更新しやすいとこに
  * 要件/設計/仕様/環境構築/ビルド方法/テスト方法/試験環境/会議体/連絡先/インセプションデッキ

## タスク/Issues管理

一度は使って覚えよう。残さないより残すほうが何億倍もマシ。チケットが溢れ整理できないのはどうにかなる。というか、無い場合それだけ潜在的な課題を見過ごしてるだけ。

* 課題管理ツール
  * JIRA
  * Readmine
  * Github Issuess
* Issuessの見直し文化

## 開発環境/フレームワーク

* IntelliJ IDEAとVisual Studio Codeがだいたい人気
* プログラミングスタイル/コーディングスタイル
  * コード解析/lint/pep8/findbugs/SonarQube
  * フォーマッタ/コーディング標準
* SDK/フレームワーク/ライブラリの違い

## GitHub/コードレビュー/PR

* ブランチモデル
  * git-flow/github-flow
  * Semntic Versinong
* コミットの単位とメッセージ
  * 作業ログではない
* コードレビュー
  * コミュニケーションとのそれ
  * 攻撃じゃない。ほめても良い悩んでも良い。書き中

## パッケージマネージャとBuildツール

ライブラリはライブラリに依存します。その管理のためにパッケージマネージャがあります。

パッケージマネージャは、プロダクトの構造やライフサイクルの定義があることもあります。
プロダクトも、その構造に合わせることで、様々なエコシステムの恩恵を受けることが出来ます。

make
ant
maven
  gradle

## 📜 Resources


