今の時代に、ウォーターフォールを学ぶ必要があるか。という議論もありますが、フトウェア開発工程を説明するのに、順次実行をするウォーターフォールはちょうど良いと思います。私達はいかに軽量（アジャイル）に実現するかが腕の見せ所になるのではないでしょうか。

Production Readinessは、最近使われ始めました。まあ意味的には、そのままです。従来開発者が立ち入らない世界

[システム開発ライフサイクル \- Wikipedia](https://ja.wikipedia.org/wiki/%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E9%96%8B%E7%99%BA%E3%83%A9%E3%82%A4%E3%83%95%E3%82%B5%E3%82%A4%E3%82%AF%E3%83%AB)

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) hogehoge
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) sageage
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャを知る 🌱[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 🌱[[Computer Science]]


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

## ウォーターフォールとソフトウエア開発工程

ソフトウエア開発工程は16p～45p辺りが非常に分かりやすくまとまっててお勧め。別のページもすばらしいけど。
[Application Development Oveview](https://www.slideshare.net/Yanagi/application-development-oveview)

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

CI/CDの違いはテストに出ます。

* CI
* CD 
* 構成要素
  * CIツール Jenkins
　* アーティファクト(成果物)管理
  * ワークフロー管理(本番適用..ステージ)

## プロダクションやQA環境

* 作ったものをどこでテストするか。
* アプリケーション環境は、最低でも二ついる。

## Production Readiness

* あとでもってくる

## 📜 Resources

* https://en.wikipedia.org/wiki/Software_development_process

[エッセンシャルスクラム（和智 右桂 和智 右桂 髙木 正弘 髙木 正弘 Kenneth S\. Rubin 岡澤 裕二 岡澤 裕二 角 征典 角 征典）｜翔泳社の本](https://www.shoeisha.co.jp/book/detail/9784798130507)

* [「アジャイルな組織」の理想形とは？ \- Graat（グラーツ）](https://www.graat.co.jp/blogs/cjurncd942v4u083076vhd3ih)
* アジャイルサムライ
スクラムブートキャンプ
[アジャイルソフトウェア開発の奥義 第2版 オブジェクト指向開発の神髄と匠の技 \| ロバート・C・マーチン, Robert C\. Martin, 瀬谷 啓介 \|本 \| 通販 \| Amazon](https://www.amazon.co.jp/dp/4797347783/ref=cm_sw_r_cp_ep_dp_mqO0BbG0ZK7BR)

Being Geek
アイデアを組織に広めるための

## ToyBox

* アジャイルソフトウェ要求
* チームジャーニー

アジャイルプラクティス　達人プログラマに学ぶ現場開発者の習慣

