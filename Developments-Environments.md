なんか文章が多いな。。。

開発は1人で成立することはほとんどなく、開発者をスケールさせる必要があります。

従来のコマンド&コントロール型のマネジメントから、開発者の効果を高めることで開発効果を高めることが重要になりました。
そのため、個々がオーナシップを発揮して効率的な環境作りすることやコミュニケーションが重要になります。

ようするに、他人の部屋がどんなに汚れててもいいけど、それが自分の部屋だったら嫌だよねの精神。

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) hogehoge
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) sageage
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャを知る 🌱[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 🌱[[Computer Science]]

## コミュニケーション

コミュニケーションコストは高いことを常に意識し、チーム全体のコミュニケーションコストを下げていくのが大切です。
例えば、アジャイル開発のデイリースクラムは、毎日定期開催でコミュニケーションコスト中の調整コストを減らします。

ようするにコミュニケーションを減らすことじゃないよ？

* なぜ、メールよりもSlack等のチャットツール？
* Face To Face

## Documentation

開発に関わる全て書かれた1ページがあると、みんな助かります。インセプションデッキの開発版を作ると良いでしょう。
"要件/設計/仕様/環境構築/ビルド方法/テスト方法/試験環境/会議体/連絡先/" まずは、一か所になんでも詰めておきましょう。

オンラインのドキュメンテーションツールを用意して、気軽に更新できる環境が大事です。プロジェクトのReadmeやソースコードに近い場所に残す等も有用。

* ドキュメンテーション
  * Confluence
  * GoogleDrive
  * Github wiki 
  * Doc Repository
* フォーマット
  * Markdown/Asciidoc/ChangeLog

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


