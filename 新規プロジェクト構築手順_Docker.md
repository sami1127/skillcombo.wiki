# 準備
```
$ mkdir project_root
$ cd project_root
```

# Laradock
## Laradock取得
```
$ git clone https://github.com/Laradock/laradock.git
$ cd laradock
$ cp env-example .env
```

## .envの変更
```
$ cp env-example .env
```

Laradockの.envを以下のように変更

```
MYSQL_VERSION=5.7
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_PORT=3306
MYSQL_ROOT_PASSWORD=root
WORKSPACE_INSTALL_XDEBUG=true
PHP_FPM_INSTALL_XDEBUG=true
```

## php-fpmコンテナおよびworkspaceコンテナの設定を変更
以下2ファイルを両方変更する必要があります。

### 対象ファイル
```
laradock/php-fpm/xdebug.ini
laradock/workspace/xdebug.ini
```
### 変更内容
```
xdebug.remote_host=docker.for.mac.localhost
xdebug.remote_connect_back=0
xdebug.remote_port=9001 # php-fpmの使用portが9000のため変更
xdebug.idekey=PHPSTORM

xdebug.remote_autostart=1
xdebug.remote_enable=1
xdebug.cli_color=1
xdebug.profiler_enable=0
xdebug.profiler_output_dir="~/xdebug/phpstorm/tmp/profiling"
```

## スケジューラのコメントアウト
laradock/workspace/crontab/laradock
```
# * * * * * laradock php /var/www/artisan schedule:run >> /dev/null 2>&1  # この行をコメントアウト
```

## MySQLの設定

```
$ cd mysql/docker-entrypoint-initdb.d
$ cp createdb.sql.example createdb.sql
$ vi createdb.sql
```
以下を追加
```
CREATE DATABASE IF NOT EXISTS `myapp` COLLATE 'utf8_general_ci' ;
GRANT ALL ON `myapp`.* TO 'root'@'%' ;
```

```
$ cd ..
$ vi my.cnf
```
最終行に以下を追記
```
explicit_defaults_for_timestamp = true
```

## container up
初回の場合30分ほどかかるので注意。
```
$ docker-compose up -d nginx mysql phpmyadmin
```

## DB作成
```
$ docker-compose exec mysql bash
$ mysql -u root -p < /docker-entrypoint-initdb.d/createdb.sql
$ exit
```

※mysqlコンテナが立ち上がっておらず、`exec mysql bash`でエラーになる場合はコンテナを再作成すれば解消できます。

## プロジェクト作成
```
$ docker-compose exec workspace bash
$ composer create-project --prefer-dist laravel/laravel myapp
```

## Laravelプロジェクト.envファイル変更
```
$ cd myapp
$ vi .env
```
```
DB_HOST=mysql
DB_DATABASE=myapp
DB_USER=root
```

## DB接続を確認
```
$ php artisan migrate
```

## 動作確認
以下にアクセスしてLaravelのindex.phpが出れば成功  
[http://localhost/](http://localhost/)
PHPMyAdminは以下  
[http://localhost:8080/](http://localhost:8080/)