Welcome to the ruby-on-rails-pg-on-docker wiki!

# 学習Log
## rails generate
色々なファイルを作成するコマンド  
`generate`は`g`に省略できる

### migration
`$ rails generate migration 名前 [カラム名:型] [オプション]`  
マイグレーションファイルを作成するコマンド

#### マイグレーションファイルとは
Rails からデータベースのテーブルを管理（テーブル定義の作成・変更を行うファイル）するためのファイル  
DDLを書かなくてもテーブルの作成、削除カラムの追加、削除などができる

### model
`$ rails generate model 名前 [カラム名:型] [オプション]`  
モデルとマイグレーションファイルを作成するコマンド  
id, created_at, updated_atは自動で作成される

### 指定できる型
binary  
boolean  
date  
datetime  
decimal  
float  
integer  
primary_key  
string  
text  
time  
timestamp  

### generateで作成したファイルを消したいとき
`$ rails destroy 名前`

### マイグレーション実行
作成したマイグレーションファイルから実際のDBに作成するには下記のコマンドを実行する  
`$ rake db:migrate`

#### 結果の確認
`$ rake db:migrate:status`

#### ロールバック
`$ rake db:rollback`  
downが実行されるっぽい

### その他
https://qiita.com/zaru/items/cde2c46b6126867a1a64

## rails console
コマンドラインでRailsアプリケーションとやり取りすることができる  
実行する環境を指定することも可能  
※データを変えたく無いときは`--sandbox`を指定する  
`$ rails console -e staging`