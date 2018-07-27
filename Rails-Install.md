# Railsプロジェクトインストール例

```
$ vagrant ssh
$ cd work

$ bundle init
$ sed -i -e "s/# gem \"rails\"/gem \"rails\"/" Gemfile
$ bundle install --path vendor/bundle
$ bundle exec rails new .
$ bundle exec spring binstub --all
$ bundle exec rails s -b 0.0.0.0
```

http://192.168.33.99:3000

デフォルトだとsqlite3の設定になります。

```
* MySQLの場合
$ bundle exec rails new . -d mysql
* PostgreSQLの場合
$ bundle exec rails new . -d postgresql
```

## sqlite3 例

```
$ bundle exec rails g model Article title:string content:text
$ bundle exec rake db:migrate
$ bundle exec rails r 'Article.create(title: "hello", content: "world")'
$ bundle exec rails db

sqlite> .databases
seq  name             file
---  ---------------  ----------------------------------------------------------
0    main             /home/vagrant/work/db/development.sqlite3

sqlite> .tables
ar_internal_metadata  articles              schema_migrations

sqlite> .schema articles
CREATE TABLE "articles" ("id" integer PRIMARY KEY AUTOINCREMENT NOT NULL, "title" varchar, "content" text, "created_at" datetime NOT NULL, "updated_at" datetime NOT NULL);

sqlite> select * from articles;
1|hello|world|2018-07-27 15:23:23.363723|2018-07-27 15:23:23.363723

sqlite> .exit
```
