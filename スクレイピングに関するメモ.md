bash on windows から python を起動するときは、事前にbashrcを読み込ませる。

実行コマンド

```bash
source ~/.bashrc
```

----------------------------------------------------------------

python 仮想環境 venvの使い方

```bash
###scrapingの部分はファイル名を記入。
python -m venv scraping

###シェルの先頭に(scraping)が表示されることを確認
. scraping/Scripts/activate

###仮想環境から抜けるとき
deactivate
```

---------------------------------------------------------------
html読み込み方
```
###ユーザーエージェントで偽造しないとforbiddenエラーを食らう
###理由はロボット対策で、機械的なユーザーエージェントは多くのhttpsで禁止されているからである。
import urllib.request
req = urllib.request.Request('https://gihyo.jp/dp', headers={'User-Agent': 'Mozilla/5.0'})
reo = urllib.request.urlopen(req)
```

------------------------------------------------------------------

urlopen_encoding.py と urlopen_meta.pyについて

この２つのファイルはHTPPResponse.read()メソッドで取得したレスポンスボディ(byte型である)を文字列として扱うために、文字コードを指定してエンコードするファイルである。
それぞれ、
・content-type ヘッダ から文字コード取得
・metaタグから文字コードを取得するファイル
となっている。
基本的に、content-typeでエンコードするが、そこでunicodeErrorが発生した場合、metaタグからエンコードするという使い方をする。

-------------------------------------------------------------------

HTTPレスポンスについて(参考URL http://wa3.i-3-i.info/word1848.html)

・HTTPレスポンスは３つの部品から成り立つ。

	１． HTTPステータスライン(ステータスライン)	
	２． HTTPレスポンスヘッダ(ヘッダ)
	３． HTTPレスポンスボディ(レスポンスボディ)

	・HTTPレスポンスの構造としては

		「ステータスライン」
		「ヘッダ」
		「空行(CR+LF)」
		「レスポンスボディ」

	となっている

・またHTTPレスポンスボディはHTMLファイルの中身であり、

	```html

	<!DOCTYPE html>\r\n
	<html lang="ja">\r\n
	<head>\r\n

	```
	というやつである。


-------------------------------------------------------------------

HTMLにおける文字エンコーディングについて(参考URL https://www.w3.org/International/questions/qa-html-encoding-declarations.ja)


・HTML5ファイルのエンコーディング指定は一般的に、
	「meta要素でcharset属性を使うか、http-equivとcontent属性（プラグマ・ディレクティブと呼ばれています）を使う」

	書き方の例：
	```html
	<!DOCTYPE html>
	<html lang="en">
	<head>
	<meta charset="utf-8"/>

	```
・指定方法として
	「文字エンコーディング宣言は必ずファイルの先頭から1024バイトまでに含まれるべきである。従って、head開始タグの直後に置くのが最善である」 
	html5の仕様書にもそのように書かれている。URL(https://momdo.github.io/html5/document-metadata.html#charset)

	書き方の例：
	```html
	<!DOCTYPE html>
	<html lang="en">
	<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>

	```
-------------------------------------------------------------------
