BtoCの隆盛により、ラージスケールではないサービスが難しく。洗練されたアーキテクチャは、アプリケーション構築そのものへフィードバックも始まっています。そのため、アクセス数が低いので関係ない。と言い難くなったのが昨今の状況です。

また、近年はSNSの話題等で、急激にアクセスが増える状況が増え、それに対処する仕組みも重要になってきています。

単純に大規模にするというイメージですが、トレードオフの関係が非常に多いのも特徴です。採用するアーキテクチャは、何を獲得して何を失ってるか理解することが重要です。CAP定理等などが象徴的でしょう。


## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) スケーラビリティとアベイラビリティ
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) レプリケーション/パーティショニング
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 非同期処理
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) NoSQL
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 💼[[Distributed Systems]] マイクロサービス
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) キャッシング
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) メッセージパッシング
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) チューニング　
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) 別視点からまとめただけ 💼[[Runtime Environments]]
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) OSとかネットワークも基礎 💼[[OS/Networking]]

## お勧め

ぶっちゃけ元ネタ。
https://github.com/donnemartin/system-design-primer/blob/master/README-ja.md


## スケーラビリティ（Scalability）と　レイテンシ

処理量の増大に適応できる能力。

* 捌ける量を増やす
  * スケールアウト
   * オートスケールとタイムラグ
  * スケールアップ
   * スケールアップに頼れない理由 
* 捌ける性能
  * レイテンシ
  * スループット
  * レイテンシが悪いとスループットは下がる 
  * HTTPのチューニングに必須

## アベイラビリティ(Availability)とCAP理論

Aは、正常に継続的に処理できる能力。

* アベイラビリティとは可用性とも
  * 冗長化との関係
  * HA hogehogeとは、だいたい High Availabilityの略
* CAP理論
  * 一貫性
  * RDBMSが担保してるACID
  * 💼[[Distributed Systems]] 世代はBASEと結果整合のモデル

## ScalabilityとAvailabilityの関係

スケールアウトによってScalabilityを担保すると、マシン障害も起きやすくなる。
障害も常に起きる前提で冗長化することで、Availabilityも担保する。

両者は密接に関係する。所謂クラウドと呼ばれるものは、だいたいこの戦略のアーキテクチャに。

もちろんトレードオフが発生していて、一貫性（Consistency）を引き換えにすることが多く、結果整合モデルが採用される。
これらの特性をまとめてBASE（Basically Available, Soft state, Eventual consistency）と呼ぶ。AWSで言えば、DynamoDB/S3....諸々。

## ロードバランシング(負荷分散)

台数を増やしても1台にリクエストが集中したら意味がない。リクエストの集中をホットノードと呼ぶことも。

経路を意識することが大事。層によって方法が異なる。

* DNSラウンドロビン
  * クライアントの経路を分ける。
* ロードバランサー
  * 後続の経路を分ける。
    * FWなどの機能拡張も
  * 振り分けの方法
    * ラウンドロビン/リースト
    * セッションの維持
    * レイヤによって機能違う。高いほど高機能/低パフォーマンス。近年パフォーマンスはほぼほぼ気にしない。。
* リバースプロキシ
  * ロードバランシング目的ではないことも
　* アプリケーションの手前
  * HTTPDサーバーなどの機能が多い
* アプリケーションの分散システム化
  * マイクロサービス...
* CDN
  * クライアントに適した場所に配置してしまう。
* トラフィックバースト

## レプリケーション/パーティショニング

ストレージのスケーラビリティは難しい。CAP定理が突き刺さる。

* レプリケーション
  * 複製
  * マスター/スレーブ
  * Readレプリカというのはスレーブ
  * 昇格の仕組み
* パーティショニング
  * データを分ける
  * シャーディング/フェデレーション
    * 水平/垂直
　* シャーディング
   * コンシステントハッシング
   * DynamoDBで理解するシャーディング

## NoSQL

* 種別
  * キーバリューストア
  * ドキュメントストア
  * ワイドカラムストア(列志向)
  * グラフデータベース
* トレードオフ
  * トランザクション(ACID特性) RDBMSが優れすぎてるだけ
  * 結合や検索
* NoSQL を選ぶ理由
* 📜 [NoSQLデータモデリング技法](https://gist.github.com/matope/2396234)

## キャッシング

キャッシュは、パフォーマンス改善に絶大な効果を発揮することが多いです。

ただし、データの不整合等の致命的な問題が身近になる。安易なキャッシュは身を亡ぼす。

* 箇所
  * クライアント
  * Webサーバー
  * アプリケーション
  * データベース
* ストレージ
  * ローカル/リモート
* キャッシュ更新の手法
  * キャッシュアサイド
  * ライトスルー
  * ライトバック
  * ポーリングリフレッシュ
* 一貫性への多大な影響
  *  Source of Truth
  * [だからお前のデータはぶっ壊れる by キャッシュ \- Qiita](https://qiita.com/saitofjp/items/3b3d5748f901587badd6)

## 非同期処理

なぜ非同期処理が必要か？APIで例えるとリクエストのレスポンスの一貫性が失われたり、単純な話ではない。
ていうか、バッチ処理も非同期処理だよね。


* 非同期処理をステムの基本アーキテクチャ
  * キュー
  * ワーカー
  * https://docs.microsoft.com/ja-jp/azure/architecture/guide/architecture-styles/web-queue-worker
* キュー
  * メッセージキュー
    * キューの実現方法 DB/Redis/Quequeサービス 
  * タスク/JOBキュー
    * スケジュールや優先順位を制御出来ると
    * 複数タスクを制御するとワークフローとも
      * ビジネスワークフローとの混同
  * 設計時の注意
    * キューの溢れ
    * バックプレッシャー
* NIO/BIO
  * C10K問題
  * 並行(concurrent)/並列(pararell)/非同期 の違い
  * マルチスレッド

## メッセージパッシング

キューもメッセージパッシングの手段。メッセージパッシング is コンピュータと呼んで良いほど？

基本は、SQS/SNS理解するのが手っ取り早いのでは。

* 目的
  * イベントの通知
  * データ転送
  * 優先制御(JOB制御)
* 特性
  * 到達確認
  * 重複制御
  * 配信順序
  * 同期/非同期(タイミング)
* 処理モデル
  * Push/Pull
  * Pub/Sub
  * PTP(いわゆるキュー)
  * コンシューマとプロデューサー
* 送信対象
  * Topic
  * Direct
  * Fanount
* QoS
  * 消費 かならず一回。最高一回。最低一回。
  * 配信順序 FIFO/ベストエフォート
  * スループッド
* 活用/発展
  * IOT
  * ワークフロー
  * ストリームプロセッシング
  * アクターモデル
  * イベント駆動アーキテクチャ
* [AWSメッセージング基盤とメッセージキューの勉強資料]

## チューニング

レイテンシの9割は、IO問題。ディスクIO。ネットワークIO。Javaコード数千行 vs API一回では、勝負にならないぐらいAPIが遅い。
安易に処理を見直すのよろしくない。モニタリングが大事。

* モニタリング
  * ロードアベレージ/メモリ関連/CPU関連
* RDBMS
  * バッファプーリング
  * SQLチューニング/インデックス/Explain
  * N+1/Eager loading
  * 非正規化
* HTTPD
  * レイテンシと同時接続
* OS/Network
  * Disk IO と メモリ
  * 大規模になればなるほど、小さいチューニングが効く
  * ネットワーク帯域/IP渇水
* アプリケーション
  * 処理/データアルゴリズムの変更
    * 計算量
  * リアーキテクチャ
    * インデックスサービスの導入
    * 非同期処理 

## 📜 Resources

* [［Web開発者のための］大規模サービス技術入門](https://gihyo.jp/book/2010/978-4-7741-4307-1)　はてなのサービスが大規模化の事例。少し古いがラージスケールの勘所の歴史書感
* [ドラゴンクエストXを支える技術 ── 大規模オンラインRPGの舞台裏](https://gihyo.jp/book/2018/978-4-297-10174-9) RDBMSシステムの最高峰では？アーキテクチャ以外にも大規模ゲームサービスの開発の舞台裏が。相撲はどうやって実現されたのか
* [O'Reilly Japan \- データ指向アプリケーションデザイン](https://www.oreilly.co.jp/books/9784873118703/) スケーラビリティのボトルネックはストレージ。ストレージを再考して、分散システム化