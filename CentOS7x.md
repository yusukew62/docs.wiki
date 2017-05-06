# CentOS7x

## 初期構築

### ホスト名

ホスト名の設定
```bash
# vi /etc/hostname
<ホスト名>
```

### ネットワーク

NICの設定
```
```

### DNS

DNS設定
```
```

### パッケージ更新

パッケージ更新
```bash
# yum -y update
```

### セキュリティ

selinux無効化
```bash
# cp -pi /etc/selinux/config /etc/selinux/config.org
# vi /etc/selinux/config
SELINUX=disabledにする
# reboot
```

firewalld  
firewalldインストール
```bash
# yum install firewalld
```
firewalld起動
```bash
# systemctl start firewalld
# systemctl status firewalld
```

### vmware-tools

vmware-tools  
リポジトリ作成
```bash
# touch /etc/yum.repos.d/vmware-tools.repo
# cat > /etc/yum.repos.d/vmware-tools.repo <<EOF
[vmware-tools]
name = VMware Tools
baseurl = http://packages.vmware.com/packages/rhel7/x86_64/
enabled = 1
gpgcheck = 1
EOF
```

インストール
```bash
# rpm --import http://packages.vmware.com/tools/keys/VMWARE-PACKAGING-GPG-RSA-KEY.pub
# yum install open-vm-tools-devel
```

サービス起動／ステータス確認
```bash
# systemctl start vmtoolsd.service
# systemctl status vmtoolsd.service
```

### 監視

zabbix-agent  
zabbix agentインストール
```bash
# rpm -ivh http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/zabbix-release-3.0-1.el6.noarch.rpm
# yum install zabbix-agent
```

※ 2.0リポジトリでzabbix-agentをインストール後、3.0リポジトリに入れ替えたが2.0を引きに行っていた  
※ 一度 vi /etc/yum.repo/zabbix の gpgを0で無効化した後、引きにいったら3.0が引けた、その後 gpgを1に戻しても問題なかった
```bash
# cp -pi /etc/zabbix/zabbix_agent.conf /etc/zabbix/zabbix_agent.conf.org
```

zabbix_agent.confの設定
```bash
# vi /etc/zabbix/zabbix_agent.conf
Server=<ZabbixサーバのIPアドレス>
ServerActive=<ZabbixサーバのIPアドレス>
# Hostname=Zabbix server Hostnameパラメータをコメントアウト
HostnameItem=system.hostname
HostMetadataItem=system.uname
```

サービス設定
```bash
# chkconfig zabbix-agent on
# service zabbix-agent start
```

zabbix-agentのポート開放  
1500の開放
```bash
# firewall-cmd --add-port=10050/tcp --permanent
# systemctl restart firewalld
```