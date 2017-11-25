# VIRL

## 1.環境構築

ESXi 6.0.0 (Build 3620759)上に構築  
構築する環境は外部ネットワークとの接続は不要のため物理NICが１つのものを使う  
OVAファイルは1ギガバイトを超えるため、tarを使用してOVFファイルとVMDKファイルを抽出  
VM作成時にOVFファイルとVMDKファイルからVMを作成する  

## 2.参考

* [Youtube CiscoVIRL](https://www.youtube.com/c/CiscoVIRL)
* [ESXi6 Update2 に Cisco VIRL をインストールする](http://sig9.hatenablog.com/entry/2016/10/06/120000#List-of-Cisco-salt-masters)  
上記サイトは外部ネットワーク接続環境として構築しているため、NICを５つ使用する設定方法となっている
