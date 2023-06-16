品質属性とは、「安全」、「高可用性」、「ポータブル」、「スケーラブル」のそれらの項目で、システムが満たすべき品質属性を定義したものを非機能要件と言います。

99%と99.999%のシステムは、コスト差で行けば倍近くなります。そのトレードオフもアーキテクチャの仕事

## 🗺 Roadmap

* ![Personal must know](https://shields.io/badge/-Personal%20must%20know-important) hogehoge
* ![Good to know](https://shields.io/badge/-Good%20to%20know-success) sageage
* ![Possibility](https://shields.io/badge/-Possibility-informational) ソフトウェアアーキテクチャを知る 🌱[[Architectures]]
* ![Possibility](https://shields.io/badge/-Possibility-informational) プログラムはなぜ動くか 🌱[[Computer Science]]

## 品質属性/非機能要件

* 品質属性
  * 機能性
  * 信頼性
  * 使用性
  * 効率性
  * 保守性
  * 移植性
* 非機能要件
  * 可⽤性
スケーラビリティ

### 🌱:非機能仕様=アプリケーションアーキテクチャ作ってますか?

こんなもの作てったよ。
* アプリケーションレイヤ
* データの整合性
  * トランザクション
  * 排他制御 ロック
* セキュリティ
  * 認証/権限
  * セッション
  * 個人情報の扱い
* 例外/エラー設計
 * 管理者に連絡が必要なエラー
* ログ

## 作りこみではなく設計

## 技術的負債

https://note.com/cyberz_cto/n/n26f535d6c575#HPZ6C
技術的負債/凝集/結合度/Clean Architecture 

## リーダブルコード

とりあえず読め。

## セキュリティ

セキュリティの3要素 ✓ 機密性 ✓ 完全性 ✓ 可用性 ⚫ セキュリティ技術 ✓ 暗号 ✓ ワンタイムパスワード ✓ ブロックチェーン ✓ 生体認証 ⚫ 情報セキュリティマネジメントシステム（ISMS）

個人情報保護
匿名化
暗号化

レイヤ
* ファイアウォール
設計
多層セキュリティ

## Webセキュリティ

体系的に学ぶ 安全なWebアプリケーションの作り方 

第三者/仲介/乗っ取り
ペネトレーションテスト 脆弱性診断

OWASP
Same-origin policy/Content Security Policy/

HTML5時代のsecurity [Webアプリ開発者のためのHTML5セキュリティ入門](https://www.slideshare.net/muneakinishimura/webhtml5-31749532)

## 認証/認可

OAuth2/OIDC
[はじめに｜認証と認可の超サマリ　OAuth とか OpenID Connect とか SAML とかをまとめてざっと把握する本](https://zenn.dev/suzuki_hoge/books/2021-05-authentication-and-authorization-0259d3f/viewer/opening)

## Scalability/Availability

ScalabilityとAvailabilityは、セットで考えることになる。

詳細はこちら
https://github.com/saitofjp/roadmap/wiki/Large-scale-Systems

システムアーキテクチャそのものにインパクトも

## 性能/負荷テスト

* スループット
* 応答時間
* 限界テスト
* 耐久テスト

詳解パフォーマンス

## SLI/SLA/SLO


## 📜 Resources

* システムパフォーマンス
* [JSON Web Token の効用 \- Qiita](https://qiita.com/kaiinui/items/21ec7cc8a1130a1a103a)
* MFA
[徳丸本に載っていないWebアプリケーションセキュリティ](https://www.slideshare.net/ockeghem/phpcondo)
https://www.ogis-ri.co.jp/otc/hiroba/technical/JavaPress_ISO9126/index.html