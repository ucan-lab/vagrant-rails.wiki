# Railsプロジェクトインストール例

```
$ vagrant ssh
$ cd work

$ bundle init
$ sed -i -e "s/# gem \"rails\"/gem \"rails\"/" Gemfile
$ bundle install --path vendor/bundle
$ bundle exec rails new .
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

## MySQL 例

```
$ sed -i -e "s/username: root/username: vagrant/" config/database.yml
$ sed -i -e "s/password:/password: P@ssw0rd/" config/database.yml
$ bundle exec rake db:create

$ bundle exec rails g model Article title:string content:text
$ bundle exec rake db:migrate
$ bundle exec rails r 'Article.create(title: "hello", content: "world")'
$ bundle exec rails db
```

パスワード: `P@ssw0rd`

```
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| work_development   |
| work_test          |
+--------------------+

mysql> use work_development
Database changed

mysql> show tables;
+----------------------------+
| Tables_in_work_development |
+----------------------------+
| ar_internal_metadata       |
| articles                   |
| schema_migrations          |
+----------------------------+

mysql> desc articles;
+------------+--------------+------+-----+---------+----------------+
| Field      | Type         | Null | Key | Default | Extra          |
+------------+--------------+------+-----+---------+----------------+
| id         | bigint(20)   | NO   | PRI | NULL    | auto_increment |
| title      | varchar(255) | YES  |     | NULL    |                |
| content    | text         | YES  |     | NULL    |                |
| created_at | datetime     | NO   |     | NULL    |                |
| updated_at | datetime     | NO   |     | NULL    |                |
+------------+--------------+------+-----+---------+----------------+

mysql> select * from articles;
+----+-------+---------+---------------------+---------------------+
| id | title | content | created_at          | updated_at          |
+----+-------+---------+---------------------+---------------------+
|  1 | hello | world   | 2018-07-28 13:23:51 | 2018-07-28 13:23:51 |
+----+-------+---------+---------------------+---------------------+
```

