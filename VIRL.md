# VIRL

## 1.はじめに

ESXi 6.0.0 (Build 3620759)上に構築  
構築する環境は外部ネットワークとの接続は不要のため物理NICが１つのものを使う  
OVAファイルは1ギガバイトを超えるため、tarを使用してOVFファイルとVMDKファイルを抽出  
VM作成時にOVFファイルとVMDKファイルからVMを作成する  

## 2.構築手順

公式サイトの手順 "[Installing VIRL using the vSphere Web Client](http://virl-dev-innovate.cisco.com/vs.web.php)"をもとに実施する

## 3.基本操作の練習

### 3-1.プロジェクトの作成
Projects workspaceから作成  
PropertiesのManagement Networkで"Private simulation network"を選択  
Enable CDP、IP Address Familyの選択は任意  

### 3-2.オブジェクトの配置／結線
Topology Paletteからオブジェクトの配置と結線  

### 3-3.コンフィグの生成
* コンフィグを自動生成する場合  
Build Initial configurationでコンフィグを生成  
* コンフィグを自動生成しない場合  
AutoNetKitで"Auto-generate the configuration 〜"を無効後、Build Initial configurationする  
※ノードへのログイン設定等を作成したほうが良いため、コンフィグを自動生成後、不要設定を削除してから開始したほうが良い  
※サーバへのtelnet/ssh等でログインできない場合は、コンフィグが作成されていない場合が多い  

### 3-4.シミュレーションの開始
Launch simucationを実行  

### 3-5.機器のログイン情報確認
VM Maestroのシミュレーションモード実行後、正常ノードを右クリックしSSH接続先を確認する  

### 3-5.機器へコンソール接続
* VM Maestoro上でログインする場合  
ネットワークノードを右クリックしtelnetで接続  
* SSHクライアントからログインする場合  
mgmx LXCを踏み台にして各ノードへログインする  

mgmx LXCへクライアント端末（MacOS等）からSSHログイン  
ID/PWは"guest/guest"
```
$ ssh -p 10000 guest@192.168.1.13
guest@192.168.1.13's password:
```
LXCからノードへSSH接続  
ID/PWは"cisco/cisco"
```
guest@mgmt-d17fgS$ ssh cisco@10.255.0.5
Warning: Permanently added '10.255.0.5' (RSA) to the list of known hosts.

cisco@10.255.0.5's password:
New_York#
```

## 4.検証手順

### 4-1.初回起動
ノードのコンフィグを変更し  
Auto-generateのチェックは外すこと  
設定を保存  
シミュレーションを実行  
※LXC（ポート番号10000）を経由してノードへログインする

### 4-2.VIRL Maestroからコンフィグ変更する場合
デザイン変更からコンフィグを修正する  
※生成されたシミュレーション上（プロジェクト名-ユニーク番号)ではコンフィグはread-onlyのため  
設定を保存  
シミュレーションを実行  
※すでにLXCを起動している場合は、ポート番号が連番のLXCが新規に作成され（ポート番号：10001）、LXC経由でノードへログインする

### 4-3.ノード上からコンフィグ変更する場合
コンフィグを修正後、IOSvならcopy running-config startup-configでコンフィグ保存  
reloadでノードを再起動してもコンフィグは保存されていた  

### 4-4.シミュレーション終了前
Extract configuration(s)でシミュレーションで稼働中のコンフィグを、デザインのコンフィグに反映（上書き）させる  

## 5.参考

* [VIRL公式ページ](http://virl-dev-innovate.cisco.com/)
* [Youtube CiscoVIRL](https://www.youtube.com/c/CiscoVIRL)
* [ESXi6 Update2 に Cisco VIRL をインストールする](http://sig9.hatenablog.com/entry/2016/10/06/120000#List-of-Cisco-salt-masters)  
上記サイトは外部ネットワーク接続環境として構築しているため、NICを５つ使用する設定方法となっている
