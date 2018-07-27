# Railsプロジェクトインストール例

```
$ vagrant ssh
$ cd work

$ bundle init
$ sed -i -e "s/# gem \"rails\"/gem \"rails\"/" Gemfile
$ bundle install --path vendor/bundle
$ bundle exec rails new .
$ bundle exec spring binstub --all
```

デフォルトだとsqlite3の設定になります。

```
* MySQL
$ bundle exec rails new . -d mysql
* PostgreSQL
$ bundle exec rails new . -d postgresql
```
