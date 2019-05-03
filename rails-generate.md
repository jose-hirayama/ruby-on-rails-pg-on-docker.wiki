Welcome to the ruby-on-rails-pg-on-docker wiki!

# Ruby on Rails
## rails generate
色々なファイルを作成するコマンド  
`generate`は`g`に省略できる

### migration
`$ rails generate migration 名前 [カラム名:型] [オプション]`  
マイグレーションファイルを作成するコマンド

#### マイグレーションファイルとは
Rails からデータベースのテーブルを管理（テーブル定義の作成・変更を行うファイル）するためのファイル  
DDLを書かなくてもテーブルの作成、削除カラムの追加、削除などができる

#### 指定できる型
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

#### Foreign Key
`t.references`で接続先のテーブルを指定し、`foreign_key: true`でFKを貼る  
カラム名は自動で「テーブル名＋_id」になる
```Ruby
class CreateTasks < ActiveRecord::Migration[5.2]
  def change
      create_table :tasks do |t|
      t.references :user, foreign_key: true

      t.timestamps
    end
  end
end
```  
任意のカラム名にしたい場合は下記  
```Ruby
class CreateTasks < ActiveRecord::Migration[5.2]
  def change
      create_table :tasks do |t|
      t.references :registered_user

      t.timestamps
    end

    add_foreign_key :tasks, :users, column: :registered_user_id
  end
end
```
[参考](https://suin.io/547)

### ON DELETE CASCADE
```Ruby
class CreateTaskToLabels < ActiveRecord::Migration[5.2]
  def change
    create_table :task_to_labels do |t|
      t.references :task, :null => false
      t.references :label, :null => false

      t.timestamps
    end

    add_foreign_key :task_to_labels, :tasks, on_delete: :cascade
    add_foreign_key :task_to_labels, :labels, on_delete: :cascade
  end
end
```

### マイグレーション実行
作成したマイグレーションファイルから実際のDBに作成するには下記のコマンドを実行する  
`$ rake db:migrate`

#### 結果の確認
`$ rake db:migrate:status`

#### ロールバック
`$ rake db:rollback`  
downが実行されるっぽい

### model
MVCのMにあたる   
`$ rails generate model 名前 [カラム名:型] [オプション]`  
モデルとマイグレーションファイルを作成するコマンド  
id, created_at, updated_atは自動で作成される

#### validates
DBに持つ項目のバリデーションはmodelのvalidatesで行う   
[Active Recordバリデーション - RAILS GUIDES](https://railsguides.jp/active_record_validations.html)

### generateで作成したファイルを消したいとき
`$ rails destroy 名前`

### その他
https://qiita.com/zaru/items/cde2c46b6126867a1a64

## rails console
コマンドラインでRailsアプリケーションとやり取りすることができる  
実行する環境を指定することも可能  
※データを変えたく無いときは`--sandbox`を指定する  
`$ rails console -e staging`