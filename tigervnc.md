# tigervnc

## GUI環境インストール

```bash
# yum groups install "GNOME Desktop"
```

## GUI環境設定

CentOS7のコンソール上(vSphere Clientのコンソール等)からコマンドを実行
```bash
# startx
```

デスクトップ画面が表示され下記を設定
```text
言語 -> キーボード -> 位置情報サービス -> オンラインアカウント
```

設定後、サーバOSを再起動
```bash
# shutdown -r now or GUI上から再起動
```

起動モードを確認
```bash
# systemctl get-default
graphical.target
```

デフォルトの起動モードを設定
```bash
# systemctl set-default graphical.target
```

設定を確認
```
# ls -l /etc/systemd/system/default.target
lrwxrwxrwx 1 root root 40 12月 12 04:43 /etc/systemd/system/default.target -> /usr/lib/systemd/system/graphical.target
```



## tigervncインストール

tigervncインストール
```bash
# yum install tigervnc-server
```

インストールファイル確認
```
# rpm -qs tigervnc-server
通常          /etc/sysconfig/vncservers
通常          /usr/bin/vncserver
通常          /usr/bin/vncserver_wrapper
通常          /usr/bin/x0vncserver
通常          /usr/lib/systemd/system/vncserver@.service
通常          /usr/lib/systemd/system/xvnc.socket
通常          /usr/lib/systemd/system/xvnc@.service
通常          /usr/share/man/man1/vncserver.1.gz
通常          /usr/share/man/man1/x0vncserver.1.gz
```

ユーザ作成
```bash
# useradd permit
```

パスワード設定
```bash
# passwd permit
ユーザー permit のパスワードを変更。
新しいパスワード:
よくないパスワード: このパスワードは 8 未満の文字列です。
新しいパスワードを再入力してください:
passwd: すべての認証トークンが正しく更新できました。
```

vncパスワード設定
```
# su - permit
$ pwd
/home/permit
$ vncpasswd permit
Password:
Verify:
Would you like to enter a view-only password (y/n)? n
A view-only password is not used
```

