プログラミング言語は、背景に計算機科学のアーキテクチャを持ち、互いに影響を与えながら成長しているので、一つを熟知することことで多言語の習得が容易になる。
逆に言うと、丁寧にやるならどの言語からでも良いし、軽い感じでやってると切り替えの学習コストが高いまま。かもね。

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 一つのプログラミング言語は熟知する
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 概念を理解する
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) パラダイムを知る1
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) その他の言語
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) パラダイムを知る2
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) 関数型プログラミングを理解する
* ![Possibility](https://shields.io/badge/-Possibility-informational) 次世代系の言語を触る
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャをさらに 💼[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 💼[[Computer Science]]

## プログラミング言語

熟知ってリファレンス読み漁るぐらいはしよう。

  * 🚧 🌾 [[Java]]
  * 🚧 🌾 [[Python]]
  * 🚧 🌾 [[PHP]]
  * JavaScript With TypeScript
  * Haskell

## 次世代

特徴は、シンプル,モダンなオブジェクト指向プログラミング,関数型言語との記述レベルでの統合, 並行並列処理時のメモリ管理の安全性と信頼性。

* GO
* Kotolin
* Scala(永遠の次世代w)
* Rust
* 📜 [イマドキと言われる言語機能について](https://keens.github.io/slide/imadokitoiwarerugengokinounitsuite/)

## その他の言語

SVGは画像であり画像じゃない。

* データ記述言語の種類
  * マークアップ言語
  * データ・シリアライゼーション
* マークアップ言語 -> SGM, HTML, XML 
  * スタイルシート言語 ->  CSS, XSLT
  * スキーマ言語 -> DTD(DOCTYPE)
* データ・シリアライゼーション
    * JSON/YAML
    * SVG
* 問い合わせ言語
  * SQL
* 仕様記述言語
  * UML

## 概念

* 高級言語と機械語 🌱[[Computer Science]]
* 基本データ型/コレクション型
* 式と文と値/宣言と定義
* 参照/スコープ
* マルチスレッド/プロセス
* 例外/エラー処理
* お勧め
  * 📜 [コンピュータプログラミングの概念・技法・モデル](https://www.shoeisha.co.jp/book/detail/9784798113463) が欲しい。
  * 📜 [実装パターン ケント・ベック](https://www.amazon.co.jp/dp/4894712873) JUnitの人が書いた本１ 
  * * [新人プログラマに知ってもらいたいメソッドを読みやすく維持するいくつかの原則 \- Qiita](https://qiita.com/hirokidaichi/items/c9a76191216f3cc6c4b2)


## パラダイム ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important)

 関数型プログラミングまで、頑張ろう。

  * 構造化プログラミング/構造化定理
  * オブジェクト指向プログラミング
    * 📜 [Head Firstオブジェクト指向分析設計](https://www.oreilly.co.jp/books/9784873113494/) 読みやすく面白いのに飛躍的に理解できた本
  * デザインパターン
    * ソフトウェパターン/オブジェクト指向設計 💼[[Architectures]] 
  * 軽量プログラミング言語
    * 実行形態(インタプリタとコンパイラ)
  * 関数型プログラミング
    * クロージャ/高階関数
    * 📜 [Javaによる関数型プログラミング](https://www.oreilly.co.jp/books/9784873117041/) JavaerならStreamの勉強にもなりお勧め
  * Modenなあれそれ
    * [null安全でない言語は、もはやレガシー言語だ \- Qiita](https://qiita.com/koher/items/e4835bd429b88809ab33)
    * [getter/setterとはなんだったのか \- プログラマーの脳みそ](https://nagise.hatenablog.jp/entry/20141010/1412930502)
　  * 宣言的
    * Immutable object

## パラダイム  ![Good to know](https://shields.io/badge/-Good%20to%20know-success)

  * イベント駆動プログラミング
  * 並列処理/非同期処理/NIO(Non Blocking IO)
    * async/リアクティブプログラミング/アクターモデル/
  * データ解析用途ライブラリ 💼[[Data Analysis]]
  * 純粋関数型言語のパラダイム
    * 型システム/型推論
  * Windowsプログラミング

## 📜 Resources

* [新人プログラマに知っておいてもらいたい人類がオブジェクト指向を手に入れるまでの軌跡 \- Qiita](https://qiita.com/hirokidaichi/items/591ad96ab12938878fe1)
* [例外設計における大罪](https://www.slideshare.net/t_wada/exception-design-by-contract)
* [Scala関数型デザイン＆プログラミング](https://book.impress.co.jp/books/1114101091)　Scalaでガチの関数型言語出来る本。個人的におすすめ
* [なぜNullはダメか \| To Be Decided](https://www.kaitoy.xyz/2015/07/26/why-null-is-bad/) nullは犯罪
* [オブジェクト指向エクササイズのススメ](https://www.slideshare.net/yojik/ss-1033616) オブジェクト指向プログラミングが飛躍的にレベル上がるやつ
