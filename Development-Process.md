今の時代に、ウォーターフォールを学ぶ必要があるか。という議論もありますが、フトウェア開発工程を説明するのに、順次実行をするウォーターフォールはちょうど良いと思います。私達はいかに軽量（アジャイル）に実現するかが腕の見せ所になるのではないでしょうか。

Production Readinessは、最近使われ始めました。まあ意味的には、そのままです。従来開発者が立ち入らない世界

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) hogehoge
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) sageage
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャを知る 🌱[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 🌱[[Computer Science]]

## お勧め

📜 [Application Development Oveview](https://www.slideshare.net/Yanagi/application-development-oveview)
16P～ここで扱ってることが、ほぼ網羅して、丁寧にまとめてあって勧め。

## 方法論

厳密に、ウォーターフォールの対義するのは、アジャイル会派うではなく、反復型開発というのが正しいでしょう。
アジャイル開発は、適応的な開発が目的です。そのための手法として反復型開発を選んでいことが大切です。
反復するだけではなアジャイルではありません。

* ウォーターフォール
* 反復型開発
  * Rapid/Spiral/RUP (比較的長期 1か月)
  * アジャイル開発

## アジャイル開発

* アジャイルマニュフェスト
  * アジャイル開発は、マニュフェスト読むのが一番
* xp(エクストリームプログラミング)
  * JUnitの人の本。アジャイル開発という言葉の定着前は、これでした。
* スクラム
  * もう言わずもがな
  * 大本は、日本人の論文。1986年に製品開発の手法論文。ぶっちゃけアジャイル開発そのまま
* 大規模化の波/組織文化への接続
  * Spotifyモデル
  * SAFe
* アジャイル的なその他
  * kanban トヨタ略
  * lean トヨタ略

## アジャイル宣言の背後にある原則

どんなプラクティスを覚えるよりも、下の宣言を言葉一つまでかみ砕いて飲み込むことが最も重要です。

[アジャイル宣言の背後にある原則](http://agilemanifesto.org/iso/ja/principles.html)

## アジャイル開発　プラクティス

原則を理解したら、あとはどうやるか。

* 全員同席
* 共同所有
* 継続的インテグレーション
* ストーリー
* 完了条件の明確化
* レトロスペクティブ
* デイリースクラム
* ペアプロ/モブプロ
* スゥオーミング

## アジャイル開発は計画しないんでしょ

読んどけ

* アジャイルな見積もり　https://www.amazon.co.jp/dp/B00IR1HYGW

## ⛏️ チームマネジメントとしての一般化

* スクラム
* フィードバック

## ウォーターフォールとソフトウエア開発工程

* ウォーターフォールの問題点
  * 後戻りできない。と誤解されがちですが、変更管理を含めれば可能です。
  * 「間違わない」を前提として、重厚なモデルをくみ上げて、プロセスを遂行するための柔軟性の低さ。
* 工程
  * 要求分析
  * 設計/仕様/アーキテクチャ
  * 実装
  * 評価/QA
  * 文書化
  * 保守
* 工程2
  * 要件定義
  * 外部設計(基本設計)
  * 内部設計(詳細設計)
  * 実装
  * 単体テスト
  * 結合テスト
  * システムテスト
* プロジェクトマネジメントの関係性
  * PMBOK

## テストとQA

実は深い世界。

* IEEE Std 829
  * テスト計画
  * テスト設計仕様書
  * テストケース仕様書
  * テストAudit
  * テストレポート 
  * テストインシデント管理
* QA(品質保証)
  * ソフトウェアテストは、品質保証プロセスの一つ
  * コードレビューや変更構成管理も品質保証の一部
* 性能テスト/機能テスト
* 検証/妥当性
  * 検証 設計の仕様通り
  * 妥当性 エンドユーザーの意図通り
  * 受入テスト
* トップダウンとボトムアップ
* ホワイトボックス/ブラックボックス
* 単体テスト/結合テスト(システムテスト)
* 回帰テスト
* 指標
  * 信頼度成長曲線/バグ収束曲線
* データベーステスト/セキュリティテスト
* 方法論
  * BBD(テストじゃないが)
  * テスト自動化
  * 静的解析
  * [Testing Strategies in a Microservice Architecture](https://martinfowler.com/articles/microservice-testing/)

## CI/CD

CI/CDにおいてもっとも大切なのは、"Continuous"継続的であること。
３回手動でやるなら自動化のコストに合うと言われています。

<img src="https://user-images.githubusercontent.com/1540573/125880802-66676cf7-8a64-4b49-adab-da35313a4ed6.png" width="600">

[引用元](https://hashnode.com/post/continuous-integration-continuous-delivery-and-continuous-deployment-cicd-an-overview-ckappmie103n34us15emhinhg)

Plan(ビジネス)とOperate(Ops)との統合もあり、前者はアジャイル開発、後者はDevOpsに繋がります。

歴史的には、アジャイル開発でCIが注目され、CDの領域に拡大することで運用も含めたDevOpsと発展していきました。

* CI
  * 継続してbuild/テストする
* CD 
  * 継続してdeployする
* 構成要素
  * bui
  * UT/E2E/Inspect 
  * CIツール Jenkins
  * アーティファクト(成果物)管理
  * deploy ワークフロー管理(本番適用..ステージ)

## 開発"展開"環境

開発環境や本番環境のようにサービスは複数の環境で動作します。
開発初期に忘れがちですが、可搬性の設計を忘れると歪な環境が生まれていきます。

ConfigrationやIaaCは、最低でもこのために役立ちます。

* local
* dev
* Integration
* Test/QA
* Starging
* Production 

## Production Readiness

サービスを本番環境に配置できる信頼性、が担保されている状態や準備やそのレビューの活動。

開発と運用が別れていた時代は、開発はパフォーマンス等の一部だけをチェックして、それ以外は運用、、なんてことも。

マイクロサービスアーキテクチャでは、サービスの依存関係が起因する障害も加わり、より重要視されるようになっています。
これらを効率よく実現するためにはDevOps等による組織の境界等が排除されている必要があります。

* 対象
  * システム
  * 運用
  * デプロイ管理
* 項目
  * スケーラビリティ
  * 信頼性
  * 障害/回復性
  * パフォーマンス
  * 監視(オブザーバビリティ)
  * 構成管理
  * 等々
* マイクロサービスの文脈によく出るアーキテクチャ
  * サーキットブレーカー
  * レートリミット
  * バックプレッシャー

## 📜 Resources

* https://en.wikipedia.org/wiki/Software_development_process

[エッセンシャルスクラム（和智 右桂 和智 右桂 髙木 正弘 髙木 正弘 Kenneth S\. Rubin 岡澤 裕二 岡澤 裕二 角 征典 角 征典）｜翔泳社の本](https://www.shoeisha.co.jp/book/detail/9784798130507)

* [「アジャイルな組織」の理想形とは？ \- Graat（グラーツ）](https://www.graat.co.jp/blogs/cjurncd942v4u083076vhd3ih)
* アジャイルサムライ
スクラムブートキャンプ
[アジャイルソフトウェア開発の奥義 第2版 オブジェクト指向開発の神髄と匠の技 \| ロバート・C・マーチン, Robert C\. Martin, 瀬谷 啓介 \|本 \| 通販 \| Amazon](https://www.amazon.co.jp/dp/4797347783/ref=cm_sw_r_cp_ep_dp_mqO0BbG0ZK7BR)
* チームジャーニー
* アジャイルプラクティス　達人プログラマに学ぶ現場開発者の習慣
* Being Geek
アイデアを組織に広めるための

## ToyBox

* アジャイルソフトウェ要求

