# mysql
## pythonでmysql使用方法
以下の２つのパッケージをダウンロードする。
```
#apt-get install -y mysql-server default-libmysqlclient-dev
```

パッケージを探しても見つからない場合

```
apt-cache search 探したいパッケージ名
```
で検索するのがよい

### Can't connect to local MySQL server through socket エラー
コンテナを再起動あるいは、DBが起動しているかの確認をする。

# mysqlコンテナ立て方及び外部コンテナからの接続方法  
※mysqlバージョン8は認証エラーにより現在外部から接続できないので、以下バージョン5.7をインストールして進める。

## mysqlのイメージをダウンロード&コンテナ作成

```
#バージョンを指定しない場合、defaultはlatestになる。
docker pull mysql:5.7

# -d コンテナをバックグラウンドで動かす
# -pオプションで、クライアントのポート番号:サーバー側(mysql)のポート番号を指定
# イメージ名はバージョン名を指定しないと、latestになってしまうので注意。
docker run --name mysql -e MYSQL_ROOT_PASSWORD=mysql -d -p 3306:3306 mysql:5.7

```

## 外部クライアントとmysqlコンテナ接続方法
### mysqlコンテナ設定
立てたばかりのmysqlに対して、外部クライアントのIPアドレスを登録する。 参考[URL](http://linuxserver.jp/%E3%82%B5%E3%83%BC%E3%83%90%E6%A7%8B%E7%AF%89/db/mysql/%E5%A4%96%E9%83%A8%E6%8E%A5%E7%B6%9A%E8%A8%B1%E5%8F%AF%E8%A8%AD%E5%AE%9A)  [URLその②](https://qiita.com/ritukiii/items/afdc91e68d0cf3e0f383)

```
USE mysql;
#登録されているユーザーとホストを確認
select user,host from mysql.user;

#外部ホストからの接続を許可するには下記コマンドを実行
grant all privileges on 利用するDB名.* to ユーザー名@"ホスト名" identified by 'パスワード' with grant option;
```

### 外部クライアント接続
```
# --link 接続先コンテナ名(mysql)：エイリアス名(mysql)
docker run --name コンテナ名 --link mysql：mysql -it -d イメージ名

#mysqlコンテナ接続
mysql -h エイリアス名(mysql) -uroot -p
```

# mongodb
##debianでのインストール
```
apt-get update && apt-get install mongodb
```