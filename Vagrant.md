# Vagrant

## boxからVMを作成する方法
Vagrantfile 作成

```bash
# vagrant init
```
Vagrantfile 修正(box選択、ネットワーク設定、provisioning)
```bash
# vi Vagrantfile
```

VM 作成
```bash
# vagrant up
```

ゲストOSへSSHし、ネットワーク設定を行う
```bash
# vagrant ssh
# sudo rm /etc/udev/rules.d/70-persistent-net.rules
# vagrant reload
```

再度ゲストOSへSSHし、eth1にVagrantfileで設定したIPが割り当てられたか確認
```bash
# vagrant ssh
# ifconfig
```

VMからboxを作成する方法
VM から package.box を作成
```bash
# vagrant package
```
作成された package.box を別名で box リストに追加する
```bash
# vagrant box add [新たなボックス名] package.box
```
元ファイルを削除する
```bash
# rm package.box
```