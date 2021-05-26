開発は1人で成立することはほとんどなく、開発者をスケールさせる必要があります。

* 従来のコマンド&コントロール型のマネジメントから、開発者が自ら開発の効果を高めることが重要になりました。
* 個々がオーナシップを発揮し、効果を最大にする、環境作り/コミュニケーションが重要になります。
* ようするに、他人の部屋がどんなに汚れててもいいけど、それが自分の部屋だったら嫌だよねの精神。

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) Communication
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) タスク/Issues管理
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 開発環境
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) プログラミングスタイル/コーディングスタイル
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) ブランチモデル/コードレビュー
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 自動テスト/デバッグ/リファクタリング
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) Documentation
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) フレームワーク/ライブラリ
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) パッケージマネージャとビルドツール
* ![Possibility](https://shields.io/badge/-Possibility-informational) アプリケーション基盤を作るには 💼[[Architectures]]

## Communication

コミュニケーションコストは高いことを常に意識し、チーム全体のコミュニケーションコストを下げることが大切です。例えば、アジャイル開発は、毎日定期開催でコミュニケーションコスト中の調整コストを減らします。

ようするにコミュニケーションを減らすことじゃないよ？

* 同期コミュニケーションと非同期コミュニケーション
  * メールのオーバーヘッド
* チャットツール
  * 📜 [nohello](https://sbmueller.github.io/nohello/)
  * 個人よりもチャンネル
  * リアクションの多め
* アジャイル開発のコミュニケーション
  * 心理的安全
  * オーナーシップ/自己組織
  * サーバントリーダシップ
  * 📜 [Team Geek](https://www.oreilly.co.jp/books/9784873116303/)
  * ボーイスカウト・ルール/割れ窓理論
  
## Documentation

ドキュメントを陳腐化しないこと。お宝は埋もれたら無いのと同じです。

* 質
  * 5W1H
  * howではなくwhy
  * 用語の統一
  * 概要と読み手
* 陳腐化
  * 更新するページ/しないページ
  * 更新容易/履歴
  * 容易なアクセス ->  目次から辿れる/Readmeソースコードに近い
  * レビューのしやすさ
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

開発に関わる全て書かれた1ページをよく用意していました。新人が来たらこれだけ見て。と言えるページを作っていました。
"要件/設計/仕様/環境構築/ビルド方法/テスト方法/試験環境/会議体/連絡先/" まずは、一か所になんでも詰めておきましょう。

## タスク/Issues管理

課題は残さないより残すほうが何億倍もマシ。チケット溢れは整理でどうにかなりますが、潜在的な課題が勝手に見つかることはないのです。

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

## 開発環境

硬すぎる開発環境は、不便で。柔らかすぎる開発環境は、品質がカオスで。開発者のモチベーションを奪います。
try&errorが出来る環境を用意するのは必須な時代です。

* IntelliJ IDEAとVisual Studio Codeがだいたい人気
  * 補完/リファクタリング
  * 拡張ツール
* 開発環境
  * Vagrant/Docker

## フレームワーク/ライブラリ

* フレームワーク代表的なの知っておく
* 違い
  * SDK/フレームワーク/ライブラリの違い
* アプリケーション基盤として必要なモノ
  * 構造
  * コンフィグレーション
  * 共通機能
  * 横断的機能
  * 8:2の法則

### 🌱:フレームワークはバロメーター？

フレームワークは、プロジェクト環境に合わせて拡張したアプリケーション基盤として、ある程度独自のフレームワーキングさせることが多いです。というか、全くしてないプロジェクトと、独自がめちゃくちゃ多いプロジェクトは、だいたい品質がやばい。また、フレームワークを熟知してる/アプリケーション基盤を準備系系のあるエンジニアはだいたい能力が高いです。というか面談でだいたいきくわ。

## コーディングスタイル /　プログラミングスタイル

プログラム言語は時代によって変化するもので、その記述方法も変わっていきます。
for-iループしてるなよてめー

* コーディングスタイル
  * コード解析/lint/pep8/findbugs/SonarQube
  * フォーマッタ/コーディング標準
* プログラミングスタイル
  * Modern/God Parts
  * Pythonicのようなプログラミング哲学

## 自動テスト/デバッグ/リファクタリング

単体テスト等の開発フェーズに紐づくテストは 🗺 [[Developments Process]]

* 自動テスト
  * xUnit Test
  * Integration Test / Component Test / Contract Test
  * E2E / Selenium
  * Mock / Stub /Spy
* デバッグ色々
  * 分割統治法
  * デバッグコード(printf/ログ)
  * ブレイクポイント
  * スレッド/ヒープダンプ/プロファイラ
  * メモリリーク/デッドロック
* リファクタリング
  * 📜 [リファクタリング：プログラムの体質改善テクニック](https://www.ogis-ri.co.jp/otc/hiroba/OoBook/Refactoring/Refactoring.html)をとりあえず
  * コードのにおい
  * Fat Controller / Fat model
  * さらに詳しく 💼[[Architectures]] 技術的負債, 凝集度

## ブランチモデル/コードレビュー

コンフリクトは発生するモノだと認識しながら減らすことを心がけましょう。

コードレビューは、慣れるまで難しい。は、みなが経験する道です。人々のコミュニケーションであることを忘れないのが大切。今時コードレビュー(以下略)

* ブランチモデル
  * git-flow/github-flow
  * Semntic Versinong
  * コンフリクト解消
  * merge or rebase or squash merge
* コードレビュー
  * レビュアーとレビュィーの受け取り方の違い
  * mustとgood
  * コメントによる補足
  * 称えるコメント
* コミットの単位とメッセージ
  * 作業ログではない。と面倒さ

## パッケージマネージャ/ビルドツール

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

* [コードレビューのレビューはマネージャーの仕事 \| POSTD](https://postd.cc/code-review-review-is-the-managers-job/)
* [『Team Geek』読んだ ~HRT\(謙虚/尊敬/信頼\)の精神を知り会社でサバイブしていく方法~ \- Hack Your Design\!](https://blog.toshimaru.net/team-geek/)
* [肥大化したActiveRecordモデルをリファクタリングする7つの方法（翻訳）](https://techracho.bpsinc.jp/hachi8833/2021_01_07/14738)
* [Git チームワークフロー: マージ \(merge\)、それともリベース \(rebase\) ? \- Atlassian Japan 公式ブログ \| アトラシアン株式会社](https://www.atlassian.com/ja/blog/author/npaolucci)
* [Testing Strategies in a Microservice Architecture](https://martinfowler.com/articles/microservice-testing/)
* [コードレビューのベストプラクティス \| POSTD](https://postd.cc/code-review-best-practices/)
