pythonでmysqlをつかうには2つのパッケージが必要になる。

```
#apt-get install -y mysql-server default-libmysqlclient-dev
```

パッケージを探しても見つからない場合

```
apt-cache search 探したいパッケージ名
```
で検索するのがよい

##  Can't connect to local MySQL server through socket エラー
コンテナを再起動すればおｋ