開発は1人で成立することはほとんどなく、開発者をスケールさせる必要があります。

* 従来のコマンド&コントロール型のマネジメントから、開発者の効果を高めることで開発効果を高めることが重要になりました。
* 個々がオーナシップを発揮し、開発者の効果が最大になるたための、環境作りすることやコミュニケーションが重要になります。
* ようするに、他人の部屋がどんなに汚れててもいいけど、それが自分の部屋だったら嫌だよねの精神。

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) Communication
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) タスク/Issues管理
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 開発環境/フレームワーク
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) ブランチモデル/コードレビュー/PR
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) Documentation
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) パッケージマネージャとビルドツール
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャを知る 🌱[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 🌱[[Computer Science]]

## Communication

コミュニケーションコストは高いことを常に意識し、チーム全体のコミュニケーションコストを下げることが大切です。例えば、アジャイル開発は、毎日定期開催でコミュニケーションコスト中の調整コストを減らします。

ようするにコミュニケーションを減らすことじゃないよ？

* 同期コミュニケーションと非同期コミュニケーション
* メールのオーバーヘッド
* チャットツール
  * 個人よりもチャンネル
  * リアクションの多め
* アジャイル開発でコミュニケーションが重視


## Documentation

適切に書かれたドキュメントは、将来の私達の危機を救うでしょう。大切なのは、維持管理することです。お宝は発見しないと価値はないのです。
🤔 維持管理が重要てきなのざっくりまとめた言葉が欲しい

* 質
  * 5W1H
  * howではなくwhy
  * 概要と読み手
* 維持管理
  * 更新するページとしないページ
  * アクセスの容易さ
    * 目次から辿れること。
    * Readmeやソースコードに近い場所
  * レビューのしやすさ
  * オンラインドキュメントテーションツールが必要な理由
* ドキュメンテーション Tool
  * Confluence
  * GoogleDrive
  * Github wiki 
  * Doc Repository
* フォーマット
  * Markdown/Asciidoc/ChangeLog
* アジャイル開発とドキュメント
  * 変更速度とドキュメントのトレードオフ

### 🌱:これだけ見て

開発に関わる全て書かれた1ページをよく用意していました。新人が来たらこれだけ読んで。と言えるページを作っていました。
"要件/設計/仕様/環境構築/ビルド方法/テスト方法/試験環境/会議体/連絡先/" まずは、一か所になんでも詰めておきましょう。

## タスク/Issues管理

課題は残さないより残すほうが何億倍もマシです。チケット溢れは、整理でどうにかなりますが、潜在的な課題を見つけことはどうにもできないのです。

コードに紐づいたIssueは、未来のあなたへの資産になります。

* 課題管理ツール
  * JIRA
  * Readmine
  * Github Issuess
* Issuesの文化
  * 気軽に作る
  * 共有する
  * 棚卸で管理
* トレーサビリティ
  * コードに紐づける
  * リンクする
  * 参照回数が高いものはドキュメント化

## 開発環境/フレームワーク

硬すぎる開発環境は、不便で。柔らかすぎる開発環境は、品質がカオスで。開発者のモチベーションを奪います。

IDEの使いこなしは、開発の速度に直結します。5分と1日の差ぐらいに。

* IntelliJ IDEAとVisual Studio Codeがだいたい人気
  * リファクタリング方法
  * 拡張ツール
* プログラミングスタイル/コーディングスタイル
  * コード解析/lint/pep8/findbugs/SonarQube
  * フォーマッタ/コーディング標準
* フレームワーク
  * SDK/フレームワーク/ライブラリの違い
  * 8:2の法則

## ブランチモデル/コードレビュー/PR


ブランチモデルを理解し、マージ漏れを防ぎましょう。コンフリクトは発生するモノだと認識しながら減らすことを心がけましょう。

コードレビューは、慣れるまで難しい。は、みなが経験する道です。人々のコミュニケーションであることを忘れないのが大切。今時コードレビュー(以下略)

* ブランチモデル
  * git-flow/github-flow
  * Semntic Versinong
  * コンフリクト解消
* コードレビュー
  * レビュアーとレビュィーの受け取り方の違い
  * mustとgood
  * ほめるコメント
* コミットの単位とメッセージ
  * 作業ログではない。と面倒さ

## パッケージマネージャとビルドツール

利用するだけではなく、プロジェクト構造を合わせることで、様々なエコシステムの恩恵を受けることが出来ます。

* 種類
  * ビルド時のステップや環境を調和させるのがビルドツール
  * ライブラリもライブラリに依存するためパッケージマネージャ
  * 統合しライフサイクルを定義し、プロジェクト管理ツール
  * FrontendのJavascirpt等で流行ったトランスコンパイラ
* ビルドツール
  * make
  * ant
* パッケージマネージャ
  * npm/npx
  * gradle
* プロジェクト管理
  * maven 
トランスコンパイラ
  * Babel

## 📜 Resources

* [nohello](https://sbmueller.github.io/nohello/)
