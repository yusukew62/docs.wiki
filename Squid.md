# Squid

## インストールから動作確認まで

最新のSquidをインストールするためにSquidダウンロード用のyumリポジトリを作成

```bash
# cat /etc/yum.repo.d/squid.repo
[squid]
name=Squid repo for CentOS Linux -
#IL mirror
baseurl=http://www1.ngtech.co.il/repo/centos/$releasever/$basearch/
failovermethod=priority
enabled=1
gpgcheck=0
```

squidのインストール

```bash
# yum install squid
```

サービス起動とchkconfigを有効にする

```bash
# service squid start
# chkconfig squid on
```

## 設定