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

gh-pagesにhtmlファイルが作成  
CNAMEファイルを作成

```bash
# git checkout gh-pages
# vim CNAME
blog.yusukew62.net
```

ローカルリポジトリにコミット  
作成した記事をリモートリポジトリへpush

```bash
# git commit -m'Added new post'
# git push -f gh-pages:master
```

sourceブランチ内のファイルがrstファイルの原稿となる  
原稿もリモートリポジトリのsouceブランチにpushする

```bash
# git push -f origin source:source
```

## 投稿した記事

[Python製静的HTMLジェネレータのPelicanでGitHub Pagesを公開する方法](http://qiita.com/yusukew62/items/7b01d2370cdbe170b28d)