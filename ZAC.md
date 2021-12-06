# ZAC

## 初期構築

### ホスト名

ホスト名の設定
```
# nmcli general hostname zac01
```

ホスト名の確認
```
# nmcli general hostname
```

### ネットワーク

デバイスを確認
```
# nmcli dev
※ ens192として以下は記載
```

インターフェイスを有効化
```
# nmcli con mod ens192 connection.autoconnect yes
```

IPアドレス、サブネットマスクを変更
```
# nmcli con mod eno16777984 ipv4.addresses 192.168.1.121/24 
```

デフォルトゲートウェイを設定
```
# nmcli con mod ens192 ipv4.gateway 192.168.1.1
```

DNS設定
```
# nmcli con mod ens192 ipv4.dns 192.168.1.1
```

IPを固定割り当てに設定 (DHCP は "auto"に変更)
```
# nmcli con mod ens192 ipv4.method manual
```

インターフェースを再起動して設定を反映
```
# nmcli con down ens192
# nmcli con up ens192
```

設定確認
```
# nmcli dev show ens192
# ip addr
```

ネットワーク再起動
```
# systemctl restart network
```

ファイル確認
```
# cat /etc/sysconfig/network-scripts/ifcfg-ens192
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens192
UUID=ea477950-8b58-49f8-a2c6-4698d714a3eb
DEVICE=ens192
ONBOOT=yes
IPADDR=192.168.1.121
PREFIX=24
GATEWAY=192.168.1.1
DNS1=192.168.1.1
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

firewalld起動確認
```bash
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
