# Kibana

## 環境構築

公式サイトの[Kibana](https://www.elastic.co/guide/en/kibana/current/rpm.html)のインストール手順をもとに行う

リポジトリ設定

```bash
# rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```

リポジトリ作成

```bash
# cd /etc/yum.repo.d/
# cat > kibana.repo <<EOF
[kibana-5.x]
name=Kibana repository for 5.x packages
baseurl=https://artifacts.elastic.co/packages/5.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
EOF
```

Kibanaインストール

```bash
# yum install kibana
```

サービス登録

```bash
# chkconfig --add kibana
# chkconfig kibana on
```

サービス起動

```bash
# service kibana start
```
