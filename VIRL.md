# VIRL

## 1.はじめに

ESXi 6.0.0 (Build 3620759)上に構築  
構築する環境は外部ネットワークとの接続は不要のため物理NICが１つのものを使う  
OVAファイルは1ギガバイトを超えるため、tarを使用してOVFファイルとVMDKファイルを抽出  
VM作成時にOVFファイルとVMDKファイルからVMを作成する  

## 2.構築手順

公式サイトの手順 "[Installing VIRL using the vSphere Web Client](http://virl-dev-innovate.cisco.com/vs.web.php)"をもとに実施する

## 3.参考

* [VIRL公式ページ](http://virl-dev-innovate.cisco.com/)
* [Youtube CiscoVIRL](https://www.youtube.com/c/CiscoVIRL)
* [ESXi6 Update2 に Cisco VIRL をインストールする](http://sig9.hatenablog.com/entry/2016/10/06/120000#List-of-Cisco-salt-masters)  
上記サイトは外部ネットワーク接続環境として構築しているため、NICを５つ使用する設定方法となっている
