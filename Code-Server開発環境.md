# 必要なモノ

* Chrome ぶらうざ
* Cloud9が使えるAWS アカウント

# 流れ
1. [🐠 cloud9 のセットアップ](#-1-cloud9-のセットアップ)
2. [🐠 code-serverのセットアップ](#-2-code-serverのセットアップ)
3. [🐠 Visual Studio Code を開く](#-3--visual-studio-code-を開く)
4. [🐠 Visual Studio Code の最小設定](#-4-visual-studio-code-の最小設定)
5. [🐠 利用時の注意](#-5-利用時の注意)


# 🐠 1. cloud9 のセットアップ

## cloud9のホームから”Create enviroment”で作成開始
![image6](https://user-images.githubusercontent.com/1540573/154610789-0a083eea-db56-400f-85ff-d5e960206cad.png)
![image4](https://user-images.githubusercontent.com/1540573/154610820-cb5f9a6b-18db-4229-8b1f-4a680178cba6.png)

## “Name”を設定

* iam名(ログインユーザ)とかが分かりやすい

![image5](https://user-images.githubusercontent.com/1540573/154610879-516b288d-5bc8-4094-8a31-8a697c2ddd52.png)

Next Step

## "Other instance type"で、”t2.medium” を選択

* Instance Typeだけ変更します。
* それ以外は**デフォルト**で問題なし

![image3](https://user-images.githubusercontent.com/1540573/154610956-3031f721-86d6-4ee8-94ba-ed2128cb8278.png)

Next Step

## Review画面

* 確認して設定通りなら "Create environment "

## 作成完了

![image](https://user-images.githubusercontent.com/1540573/154611750-5297f987-c52c-4e4d-8a64-d31d48812ddf.png)
まってください

* これでまずCloud9 が使えます
* EC2 Linuxで動いてます。
  * 本人以外はSSh接続できないので、安心です。
  * Terminal/AWSリソース Explorer/AWS cli/dockerとか結構そろってて便利です。
  * Lambdaの開発とか便利です
* 自動停止します
  * cloud9は、閉じてから一定時間後にec2が勝手に停止します。
  * 止まった場合は、cloud9のホームから"Open IDE"で復帰できます。

![image](https://user-images.githubusercontent.com/1540573/154614696-32c12a41-a84b-4541-92ae-16c82ee99bd3.png)

# 🐠 2. code-serverのセットアップ

## cloud9上でTerminalを開く

![image1](https://user-images.githubusercontent.com/1540573/154611533-4151ef85-b733-44ea-a47c-ca5d0bd91372.png)

## code-serverのinnstallと初回起動

```
curl -fsSL https://code-server.dev/install.sh | sh
code-server
```

↓のように無事起動したら、"Ctrl+c"で一旦終了

![image](https://user-images.githubusercontent.com/1540573/154612011-9bf47921-7b3a-4767-9d1e-0497040ca458.png)


## code-serverのconfig設定

```
~/.config/code-server/config.yaml
```
を、エディタで開く。

```
# viで良いなら
vi ~/.config/code-server/config.yaml
```

↓のように設定して保存
```
bind-addr: 0.0.0.0:8080
auth: none
password: //元のまま//
cert: false
```
authはcloud9側を利用するので無くても安心です。


再度起動して設定が反映されてたら、また終了
```
code-server
```
![image](https://user-images.githubusercontent.com/1540573/154612709-b2d9af4d-c7c7-40ba-baf8-10fb339b1640.png)


## code-serverをサービスに登録

サービスに登録して起動
```
sudo systemctl enable --now code-server@$USER

sudo systemctl start code-server@$USER
```
これで次回からは勝手に起動するようになります。

ちなみに手動での起動と停止する場合はこんな感じ
```
 sudo systemctl stop code-server@$USER
 sudo systemctl start code-server@$USER
```

# 🐠 3.  Visual Studio Code を開く

## **cloud9**からPreiveを開く
![image](https://user-images.githubusercontent.com/1540573/154612933-9eaaf1e3-3ffd-430c-8a65-e8b29146e37e.png)

## "Popout into new window"をクリックして、新しいウィンドウ開く

![image](https://user-images.githubusercontent.com/1540573/154613081-f9e915c0-3a56-4605-8033-5ff666287e19.png)


## **Google Chrom**のアプリとしてインストール

* これでキーボードショートカットが使えるようになります

![image](https://user-images.githubusercontent.com/1540573/154613250-06451765-206e-4dea-b824-b90825cf6588.png)
![image](https://user-images.githubusercontent.com/1540573/154613481-61e179c5-9321-411e-ab3a-e3f45d908e94.png)

独立したWindowになったら完成です

![image](https://user-images.githubusercontent.com/1540573/154613632-feb6d1c5-b560-4140-93e9-e6203e5792a3.png)

# 🐠 4. Visual Studio Code の最小設定

## settingsを開く

![image](https://user-images.githubusercontent.com/1540573/154613675-c8bd5f86-6f17-4b63-802c-b3357f82f5d4.png)

## Opern Settings (JSON)で、直接編集

![image](https://user-images.githubusercontent.com/1540573/154613756-6d192a63-6662-471f-9c99-694368d75deb.png)

下記のように編集して保存

![image](https://user-images.githubusercontent.com/1540573/154613928-edf77bdb-8708-4eec-b9f1-6996c9d3ccb5.png)

貼り付け用
```
{
    "terminal.integrated.shellArgs.linux": [
        "-l"
      ]
}
```
(これが無いと、ターミナルが.bashprofile読んでくれない)

## "Get Started"のタブに戻って、「Darkカラー」にする!!

理由はかっこいい以外ありません!!
それ以外のGet Startedは適当でOK

![image](https://user-images.githubusercontent.com/1540573/154614016-84fbd9f6-a7af-4440-988e-6ccef7bcea6a.png)


## Visual Studio Code(VS Code)として遊ぶ

* 基本同じです。
* Ctrl+@ -> ターミナルが開きます。ec2まんま使えます。
* Ctrl+Shift+p -> とりあえずコマンドが検索できます。

# 🐠 5. 利用時の注意

* 別windowでcloud9が開いてないと止まってしまいます。
  * cloud9のプレビュー機能で動かしてるため
  * そのためcloud9のセッションに依存するためauth:falseでも安全です。
  * 他の人にはアクセスできません

* VS Codeの起動は↓からできます

![image](https://user-images.githubusercontent.com/1540573/154614884-2d1ccb51-e200-4dd3-9d8f-119bb7bc5ba8.png)




