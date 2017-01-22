## Ansibleの環境構築から動作確認まで

例として以下の構成とする

|No   |Hostname  | IP Address |SSH Port|
|:----|:---------|:-----------|:-------|
|1号機|stywdev001|192.168.1.10|14022    |
|2号機|stywdev002|192.168.1.20|14022    |
|3号機|stywdev003|192.168.1.30|14022    |

epel repo のインストール
```bash
# wget http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
# rpm -ivh epel-release-6-8.noarch.rpm
# ls -l /etc/yum.repos.d/epel-*
-rw-r--r-- 1 root root 1056 Nov  5  2012 epel-testing.repo
-rw-r--r-- 1 root root  957 Nov  5  2012 epel.repo
```
ansible のインストール
```bash
# yum install ansible
# ansible --version
ansible 1.9.1
  configured module search path = None
```
SSH接続設定
* 各サーバー(例：2号機、3号機)上で、ansibleユーザを作成する
* 各サーバー上で、rootとansibleユーザのパスワードを設定する
* 秘密鍵と公開鍵をansibleサーバー(例：1号機)で作成する
* 公開鍵を各サーバーに配布する
* ansible サーバーから接続先ホストのssh config設定(ホスト名、IPアドレス、接続ポート)
```bash
# vi .ssh/config
# chmod 600 .ssh/config
```
公開鍵を各サーバーへ配布
2号機への配布
```bash
# ssh-copy-id ansible@stywdev002
ansible@192.168.1.20's password: 
Now try logging into the machine, with "ssh 'ansible@stywdev002'", and check in:

  .ssh/authorized_keys

to make sure we haven't added extra keys that you weren't expecting.
```
3号機への配布
```bash
# ssh-copy-id ansible@stywdev003
ansible@192.168.1.30's password: 
Now try logging into the machine, with "ssh 'ansible@stywdev003'", and check in:

  .ssh/authorized_keys

to make sure we haven't added extra keys that you weren't expecting.
```
各サーバーへパスワードなしでログインできるか確認する
```bash
# ssh ansible@stywdev002
# ssh ansible@stywdev003
```
Inventory ファイルを作成する
既存ファイルをバックアップする
```bash
# cp -pi /etc/ansible/hosts /etc/ansible/hosts.org
```
以下のようなファイルを作成した
```bash
# cat /etc/ansible/hosts
[test]
ansible@192.168.1.20:14022
ansible@192.168.1.30:14022
```
各ホストへ ping で通信し、success が表示されれば成功
```bash
# ansible all -i hosts -m ping
ansible@192.168.1.20 | success >> {
    "changed": false, 
    "ping": "pong" 
}

ansible@192.168.1.30 | success >> {
    "changed": false, 
    "ping": "pong" 
}
```
ユーザ作成のテスト  
各ホストに作成したユーザ(ansible)が sudo を実行できるように、visudo で権限を付与した

以下を追加
```bash
ansible ALL=(ALL)       ALL
```
playbook のテスト
例として haldを停止する playbook を作成し、実行する
```bash
playbook.yml

- hosts: test
  sudo: yes
  tasks:
  - name: stop hald and disabled
    service: name=haldaemon state=stopped enabled=no
```
```bash
# ansible-playbook playbook.yml -K
```
対象ホストの情報を取得する
```bash
# ansible -m setup -i /etc/ansible/hosts ansible@stywdev002
```