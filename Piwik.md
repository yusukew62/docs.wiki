# Piwik

## 環境構築

Piwikのインストール

phpとmysqlのインストール

```bash
# yum install mysql-server php php-pdo php-mysql php-gd php-mbstring php-xml
```

mysqlのサービス起動

```bash
# service mysqld start
```

初期設定

```bash
# /usr/bin/mysql_secure_installation
# mysql -u root
```

piwikのインストール

```bash
# yum install wget unzip
# wget http://builds.piwik.org/latest.zip
```

piwikの配置

```bash
# mv latest.zip /var/www/html/
# cd /var/www/html/
# unzip latest.zip
# chown -R apache:apache piwik/
```

httpdのサービス起動

```bash
# service httpd start
```

iptablesの設定

```bash
# vi /etc/sysconfig/iptables
# service iptables restart
```

Webブラウザからpiwikへ接続

```text
http://<IPアドレス>/piwik/
```