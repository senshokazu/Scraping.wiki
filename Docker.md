# Docker内でPythonを動かすための環境構築

##  Step1 、[DokcerHub](https://hub.docker.com/) から 公式のpythonイメージファイルをダウンロード
イメージファイルをダウンロードするためである。

```bash
docker pull python:3.6
```

## Step2 オリジナルイメージファイルや.bashrcの作成

イメージファイルをカスタムしたい場合、ダウンロードしたimageファイル(step1でダウンロードしたやつ)を元に新たなイメージファイルを作成するのが一般的である。イメージファイルの詳細ははDockerfile内のコメントを参照すること。
イメージファイルとコンテナを作成するため以下のコマンドを実行する。

```
#イメージファイル作成
docker build -t イメージ名 .
```

## Step3 コンテナ作成・起動

コンテナを作成＆起動するためのコマンド

```
docker run -i -t イメージ名 /bin/bash
```


### ※一度作成したコンテナに入るためのコマンド

```
#docker ps でコンテナが起動しているか確認。 起動してなかった場合以下のコマンドを実行する
docker start コンテナID

#コンテナ入る
docker exec -it コンテナID /bin/bash
```


