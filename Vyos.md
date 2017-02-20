# VyOS

## インストール

VyOSのサイトからISOをダウンロード  
ESXiのストレージ領域にアップロード  
Debianベースで仮想マシンを作成  
初期ID・PWは vyos/vyos  

## 初期設定

編集モード

```bash
# configure
```

eth0へIPアドレスの割当

```bash
# set interfaces ethernet eth0 address 192.168.1.38/24
```

SSHログイン設定

```bash
# set service ssh
```

設定の確認、保存

```bash
# show
# commit
```

これでSSHクライアントからssh接続でログインできるようになった

```bash
[wmba13@yusukew62 ~]$ ssh vyos@vyos01
Welcome to VyOS
vyos@vyos01's password:
Linux vyos 3.13.11-1-amd64-vyos #1 SMP Wed Aug 12 02:08:05 UTC 2015 x86_64
Welcome to VyOS.
This system is open-source software. The exact distribution terms for
each module comprising the full system are described in the individual
files in /usr/share/doc/*/copyright.
Last login: Mon Feb 20 19:27:05 2017 from 192.168.1.3
```
