# 更新

## キャッシュクリア

~~~bash
$ php app/console cache:clear
.
~~~

もしくは:

~~~bash
$ rm -rf app/cache
.
~~~

## Mautic更新

レポジトリ からインストールしているのであれば、 [マージ](merge) する。

更新確認:

~~~bash
$ php app/console mautic:update:find
.
~~~

必要であれば:

~~~bash
$ php app/console mautic:update:apply
.
~~~

## データベースマイグレーション

確認:

~~~bash
$ php app/console doctrine:migration:status
.
~~~

適用:

~~~bash
$ php app/console doctrine:migration:migrate
.
~~~

## 記事

- [Uh Oh, Mautic upgrade was not successful - John Linhart](https://johnlinhart.com/blog/uh-oh-mautic-upgrade-was-not-successful)
