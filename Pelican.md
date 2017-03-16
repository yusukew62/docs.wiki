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

sourceブランチ内のファイルがrstファイルの原稿となる
原稿もリモートリポジトリのsouceブランチにpushする

```bash
# git push -f origin source:source
```

 2407  git branch
 2408  git push -f gh-pages:master
 2409  history| grep gh-page
 2410  git push -f origin gh-pages:master
```

## 投稿した記事

[Python製静的HTMLジェネレータのPelicanでGitHub Pagesを公開する方法](http://qiita.com/yusukew62/items/7b01d2370cdbe170b28d)