# pythonでmysql使用方法  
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

#mysqlコンテナ立て方及び外部コンテナからの接続方法


