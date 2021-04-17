WWW/HTTPは、何となくでも身に付きますが、いつまでも得体のしれないモノにしておくのはもったいないです。

HTTP/1は、非常にシンプルな仕様です。ですが、ブラウザでインタラクティブに綺麗に描画れるページもHTTPからの応用発展です。比較的歴史の浅い分野ですが、今日のIT発展のメインストリームであり、様々な分野の成果が集まり応用されるため、興味深くも複雑な世界が広がります。

基礎を一度理解してしまえば、まるでマトリックスのネオのように、Webの世界がコードとして見え、敵の弾丸も簡単につかむことが出来るようになるかも。

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important)  WWW/HTTP
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) 書籍がお勧め。読もう。
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) Web Application
* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) Frontend/Backend/Mobileどれか
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) Webブラウザはどう動くのか
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) Web API/RESTful
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) Web Design/Direction
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) セキュリティとの戦い 🗺[[Quality/Security]]
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) 💼[[DBMS]]
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) OSとかネットワークも基礎 💼[[OS/Networking]]

## WWW/HTTP

* WWW
  * URI
  * MIMEタイプ / Semantic Web / Web2.0
* HTTP
  * HTTP 非常にシンプルなテキストベースプロトコル (TCPとか比べると)
  * HTTP Messagesの構造
  * HTTP サーバー/apache/nginx
  * HTTP/1.1 HTTP/2 WebSocket
  * HTTPS SSL/TLS なぜいる？
* HTML/CSS
  * HTML/CSSの基礎
  * HTMLの構造
  * XHML(構造/参照)
  * HTML5
* Internet/Network
  * 📜[How the Internet Works](https://www.youtube.com/watch?v=7_LPdttKXPc)
  * TCP/IP と レイヤ -> さらに詳しく 💼(OS/Networking)
  * DNS

## 書籍がお勧め

* 📜[Webを支える技術](https://gihyo.jp/book/2010/978-4-7741-4204-3) 
  * 少しだけ古い。HTTP/2無い
  * microformats/Atom辺りは、もう飛ばしても
* 📜[Real World HTTP 第2版](https://www.oreilly.co.jp/books/9784873119038/)
  * 歴史と体系的で↑より新しめ。http/3もいる。sampleがgo
  * ある程度の理解がある人は、この本で語彙が一気に広がる。

## Webブラウザはどう動くのか

📜[How Browsers Work: Behind the scenes of modern web browsers \- HTML5 Rocks](https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/)

* 名前解決はいつ？
* CSS/JS/Imageの取得は?
* HTMLの解釈は
* スタイルの適用のループ


## Web Application

様々な技術の集合体。明確な仕様が固まってないとこ多し。

CGIでFormベースのアプリケーションが作られアプリとしての利用が始まる。形態はサーバーサイドレンダリングだった。
AjaxによりJavaScript/DOMが重要になり、HTML5で仕様が明確化。WebApiも見直されて行く。
クライアントサイドのMVCライブラリの登場で、SPAなどの形態が普及し、Frontendという概念も落ち着く。

* 仕様としてのCGI
* クッキー
  * セッション
* HTML フォームベースのアプリ
  * POST/GET
  * multipart/form-data 
  * submitとbrowser.back
* アプリケーションの進化
  * サーバーサイドレンダリング(旧)とフォーム
  * Ajax
  * SPA
  * SSR/JAM
* Webセキュリティ
  * CORS/XSS/CRF
  * さらに詳しく 🗺 [[Quality/Security]]

## Web API/RESTful

まずは📜[Webを支える技術](https://gihyo.jp/book/2010/978-4-7741-4204-3) または、📜[Web API: The Good Parts](https://www.oreilly.co.jp/books/9784873116860/)。
📜[RESTful Webサービス](https://www.oreilly.co.jp/books/9784873113531/) で、RESTFullまで知っておくと設計にも役立つが深さも相応。

OAS/gRPC/GraphQL 等の新しい変化も。

* データフォーマット
  * JSON 
* Rest/RESTful
  * POST/GET 以外のMethod 
  * Status による表現
  * Http Headerに準拠した動作
  * HATEOAS
  * 冪等性/ステートレス 
* 栄枯盛衰(SOAP/XML-RPC/REST/OAS)
  * [WebAPIのこれまでとこれから](https://www.slideshare.net/yohei/webapi-36871915) その後OASが流行る
  * 重厚な仕様 -> 自由な仕様 -> 自由なまま厳密化？ は、結構繰り返されるアーキの変異
* OAS/GraphQL/gRPC

## Web Design/Direction

* Web Design　三大要素
  * レイアウト(と配置)/タイポグラフィ/Color
* UI/UX
  * レスポンシブ/アクセシビリティ
  * ペルソナ/パーソナライズ/ドッグフーディング
* Web Direction
  * 情報設計/サイトマップ/ワイヤーフレーム
  * [［図解］Webサイト構築プロジェクト・ワークフロー ](https://xtech.nikkei.com/it/article/COLUMN/20090612/331860/)
  * SEO

## Frontend

* HTML
  * Event駆動/DOM/HTML5/Windowオブジェクト
  * ECMAScript/JavaScript/Typescript
* CSS
  * ボックスモデル/Collapsing Margins 📜[CSS 基本ボックスモデル| MDN](https://developer.mozilla.org/ja/docs/Web/CSS/CSS_Box_Model)
  * Modern CSS
* Ajax/SPA
  * XHR/FetchApi
  * SPA
  * MVC
  * vdom/components base View 
* ビルドツール
  * Node.js/NPM
  * Webpack/トランスコンパイラ
* Next
  * JIT
  * PWA
  * WebComponets

breakdown 🌾 [[Frontend]]

## Backend

* Web三層システム
  * Web+DBアプリケーション
* Web Framework
  * Web MVC
  * 📜[JavaによるRESTfulシステム構築](https://www.oreilly.co.jp/books/9784873114675/) javaでやるならとりあえずこれ
* トランザクション/排他制御
  * トランザクション
  * 悲観ロック/楽観ロック
* セッションと認証/認可
  * 非公開URL/ワンタイムURL
* バッチ処理
* セキュリティと暗号化
  * ハッシュ
  * 🗺 Quality/Security
* 大規模/分散システム
  * クエリの最適化
  * Cache
  * NoSQL
  * ロードバランサー
  * Job/Queue
  * 分散システム Micorporifle OAS

breakdown 🌾 [[Backend]]

## ⛏️ Mobile(Android/iPhone)

* Android
  * 基本/JVM
  * Activity/Fragments
  * Android Compornents
* iPhone
  * Swift/Objective-C 
* クロスプラットフォーム
  * ReactNative
  * XMAIN

## 📜 Resources

* https://github.com/kamranahmedse/developer-roadmap
* [リソースモデリングパターン](http://rest-pattern.hatenablog.com/)
* [UI Design patterns](http://ui-patterns.com/patterns)
* [色彩センスのいらない配色講座](https://www.slideshare.net/marippe/ss-9003317)
