## アプリケーション作成手順メモ

プロジェクトの作成

```bash
# mkdir testdjango
# cd testdjango
# django-admin startproject mysite
# cd mysite
# tree
.
└── mysite
    ├── manage.py
    └── mysite
        ├── __init__.py
        ├── settings.py
        ├── urls.py
        └── wsgi.py
```

webサーバの起動

```bash
# python manage.py runserver 0.0.0.0:8080
```

ブラウザからアクセスする

```text
http://127.0.0.1:8080/
```

アプリ作成

```bash
# python manage.py startapp polls
# tree
.
├── db.sqlite3
├── manage.py
├── mysite
│   ├── __init__.py
│   ├── __pycache__
│   │   ├── __init__.cpython-35.pyc
│   │   ├── settings.cpython-35.pyc
│   │   ├── urls.cpython-35.pyc
│   │   └── wsgi.cpython-35.pyc
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── polls
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── migrations
    │   └── __init__.py
    ├── models.py
    ├── tests.py
    └── views.py
```
    
polls/view.pyを作成する
* HttpRequestをインポート
* index()関数を作成する

polls/urls.pyを新規作成する
* URLとの対応づけを記載する
* URLパターンには、接続先URLと呼び出すviewメソッドとの対応を書く

mysite/urls.py
* pollsアプリのURL対応を参照できるようincludeをインポート
* URLパターンには、接続先アプリとの対応を書く

DB連携／日本語対応の設定(settings.py)
* DBエンジンの選択
* DB名の名前
* タイムゾーンの選択（日本語対応）

```bash
.
├── db.sqlite3
├── manage.py
├── mysite
│   ├── __init__.py
│   ├── __pycache__
│   │   ├── __init__.cpython-35.pyc
│   │   ├── settings.cpython-35.pyc
│   │   ├── urls.cpython-35.pyc
│   │   └── wsgi.cpython-35.pyc
│   ├── settings.py
│   ├── settings.py.org
│   ├── urls.py
│   ├── urls.py.org
│   └── wsgi.py
└── polls
    ├── __init__.py
    ├── __pycache__
    │   ├── __init__.cpython-35.pyc
    │   ├── urls.cpython-35.pyc
    │   └── views.cpython-35.pyc
    ├── admin.py
    ├── apps.py
    ├── migrations
    │   └── __init__.py
    ├── models.py
    ├── tests.py
    ├── urls.py
    ├── views.py
    └── views.py.org
```

DBのテーブル作成

```bash
# python manage.py migrate
```

モデルの作成(polls/models.py)
* models.Modelを継承したclassを作成する
* データを定義する

プロジェクトにアプリケーションを含める（mysite/settings.py）
* INSTALLED_APPSにクラスを含める
* 対象はアプリ名からディレクトリ名、クラス名をドットでつなぎ、polls.apps.PollsConfigとする

Djangoにモデルの変更を伝える

```bash
# python manage.py make migrations polls
```

どのようなSQLを発行しているか確認する

```bash
# python manage.py sqlmigrate polls 0001
```

モデルに__str__()メソッドを追加する（任意）

管理ユーザの作成

```bash
# python manage.py createsuperuser
```

管理ユーザで管理サイトへのアクセス確認
```http
Webブラウザからアクセスする
http://127.0.0.1:8080/admin/
```

Pollsアプリを管理サイト上で編集できるようにする
```text
admin.site.register(Question)
```

管理サイトをリロードするとアプリ名とエントリ名が追加されていることを確認する  
管理画面からアイテムの追加や編集ができる

ビューのテンプレートを作成する  
テンプレート格納用のディレクトリを作成する

```bash
# mkdir -p testdjango/mysite/polls/templates/polls/
```

テンプレートファイル(html)を作成する
```text
testdjango/mysite/polls/templates/polls/index.html
```

ビューにテンプレートを読み込ませる  
テンプレートを使用するためにpolls/views.pyを更新する  
A)loader.get_template()でテンプレートを読み込み、HttpResponseでtemplate.render()を返す方法  
B)HTTResponseの代わりにrender()で返す方法  
Bの方法のほうがシンプルに実装できると思う  

404エラー用ページの作成  
Question.objectsがない場合に、例外で送出するようにexceptでraiseを投げる

テンプレート内のハードコードされたURLを削除し、変数に置き換える  
テンプレートタグの {% url %}、url()のname引数を用いて置き換える

複数アプリに対応するようURL名の名前空間を定義する  
polls/urls.pyのapp_nameにアプリケーション名’polls’を追加する  
テンプレートファイルのURL指定{% url %}で、アプリケーション名を追記する ‘polls:detail’

フォームの作成