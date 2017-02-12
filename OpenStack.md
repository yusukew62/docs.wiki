# OpenStack

## インストール手順

名前解決の設定

```bash
$ vi /etc/resolv.conf
```

パッケージを更新

```
$ yum update
```

一度再起動

```bash
$ shutdown -r now
```

NetworkManagerを停止

```
$ systemctl stop NetworkManager
```

OpenStackのリポジトリをインストール

```bash
$ yum install centos-release-openstack-mitaka
```

OpenStackのパッケージをインストール

```bash
$ yum install openstack-packstack
```

OpenStackをインストール

```bash
$ packstack --allinone
```

インストール完了  
下記メッセージが表示されること

```text
 **** Installation completed successfully ******
```

### インストール後の設定

* 日本語
* タイムゾーンを日本

### 参考
* [OpenStackをCentOS7.2にインストール](http://ossfan.net/setup/openstack-01.html)
* [公式ガイド](http://docs.openstack.org/ja/)
