## GitHub Pagesへの投稿

source ブランチへ切り替え

```bash
# git checkout source
# git branch
  gh-pages
  master
* source
```

記事を作成し、htmlファイルを作成

```bash
# vi content/20170313.rst
# make html
```

ローカルサーバを立てて作成したページを確認

```bash
# make serve
```

Webブラウザで以下へアクセス

```text
127.0.0.1:8080
```

作成した記事をローカルリポジトリにpush  
sourceリポジトリは主にrstファイルのみ管理するため、htmlやpycファイルは管理対象外とする

```bash
# git add content/20170313.rst
# git rm --cached __pycache__/pelicanconf.cpython-35.pyc
# git rm --cached -r output/
# git commit -m 'Added 20170313.rst'
```

sourceブランチ内のファイルがrstファイルの原稿となる  
原稿もリモートリポジトリのsouceブランチにpushする

```bash
# git push -f origin source:source
```

gh-pagesにhtmlファイルを出力する

```bash
# ghp-import output
```

gh-pagesブランチへブランチ変更  
CNAMEファイルが消えてしまうため再作成

```bash
# git checkout gh-pages
# vim CNAME
blog.yusukew62.net
```

ローカルリポジトリにコミット  
作成した記事をリモートリポジトリへpush

```bash
# git commit -m'Added new post'
# git push -f origin gh-pages:master
```

## 投稿した記事

[Python製静的HTMLジェネレータのPelicanでGitHub Pagesを公開する方法](http://qiita.com/yusukew62/items/7b01d2370cdbe170b28d)