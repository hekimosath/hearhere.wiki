Welcome to the hearhere wiki!

https://ukiito.com/how-to-make-rails-table/
## テーブル作成
### ・データ型が「text」の「content」カラムがある「posts」テーブルを作成したい場合。
`rails g model Post content:text`

### 複数カラムを持ったテーブルの作成
`rails g model User name:string age:integer gender:string hometown:string`

### テーブルを構成するコマンド
`rails db:migrate`

### カラム追加（マイグレーションファイルの作成。作成後db:migrate必須）
`rails g migration Add<カラム名>To<テーブル名> <カラム名>:<型>`
`rails generate migration AddTitleToPosts title:string`

## コントローラ（Viewも）作成
`rails g controller コントローラ名 アクション名`

`rails g controller book new`

## CSSプリコンパイル（本番環境でやるらしい）
`rake assets:precompile:all`

## 変数の確認
`debug 変数`

## formをAJAX送信させたくないとき
https://qiita.com/kenya-112163/items/92083cd3f24b841723ff


## ログイン機能参考
https://qiita.com/d0ne1s/items/7c4d2be3f53e34a9dec7