# Routing

## 1.ルータを使用したVLAN間ルーティング

* ルータを使用したVLAN間ルーティング
* L3スイッチを使用したVLAN間ルーティング

|*構成*                                                 |*説明*                                                            |
|:------------------------------------------------------|:-----------------------------------------------------------------|
|ルータとL2スイッチのアクセスポートを接続                   |VLANと同じ数のスイッチポートとルータのI/Fが必要なためスケーラブルでない |
|ルータとL2スイッチのトランクポートを接続(Router on a stick) |スイッチとルータ間のトランク接続がシングルトラフィックパスとなるため遅延のデメリットがある（L3スイッチで解決可能） |

## 2.Router on a stick

* ルータ：サブインタフェースの設定
* スイッチ：トランク接続の設定
* PC：デフォルトゲートウェイの設定

### 2-1.ルータの設定

管理VLAN用サブインタフェースの作成
```text
RT1(config)#interface fastEthernet 0.1
RT1(config-subif)#encapsulation dot1q 1
RT1(config-subif)#ip address 172.16.1.254 255.255.255.0
RT1(config-subif)#exit
```

VLAN10用サブインタフェースの作成
```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#encapsulation dot1q 10
RT1(config-subif)#ip address 172.16.10.254 255.255.255.0
RT1(config-subif)#exit
```

VLAN20用サブインタフェースの作成
```text
RT1(config)#interface fastEthernet 0.20
RT1(config-subif)#encapsulation dot1q 20
RT1(config-subif)#ip address 172.16.20.254 255.255.255.0
RT1(config-subif)#exit
```

ネイティブVLAN用サブインタフェースの作成
```text
RT1(config)#interface fastEthernet 0.99
RT1(config-subif)#encapsulation dot1q 99 native
RT1(config-subif)#exit
```

インタフェースの有効化
```text
RT1(config)#interface fastEthernet 0
RT1(config-if)#no shutdown
```

### 2-2.スイッチの設定

VLANの作成
```text
SW1(config)#vlan 10,20,99
SW1(config-vlan)#exit
```

Fa0/1-3はアクセスポート（Fa0/1は管理VLAN用、Fa0/2-3はVLAN用）  
Fa0/4はトランクポート
```text
SW1(config)#interface range fastEthernet 0/1 - 3
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#exit
```

Fa0/2-3のアクセスポートにVLANを割り当てる  
Fa0/2
```text
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport access vlan 10
SW1(config-if)#exit
```

Fa0/3
```text
SW1(config)#interface fastEthernet 0/3
SW1(config-if)#switchport access vlan 20
SW1(config-if)#exit
```

Fa0/4
```text
SW1(config)#interface fastEthernet 0/4
SW1(config-if)#switchport mode trunk
SW1(config-if)#switchport nonegotiate
SW1(config-if)#switchport trunk native vlan 99
SW1(config-if)#exit
```

Fa0/1
```text
SW1(config)#interface vlan 1
SW1(config-if)#ip address 172.16.1.100 255.255.255.0
SW1(config-if)#no shutdown
SW1(config-if)#exit
```

デフォルトゲートウェイの設定
```text
SW1(config)#ip default-gateway 172.16.1.254
SW1(config)#exit
```

### 2-3.PCの設定

Windowsでの場合
```text
1.PCへLANケーブルを刺す
2.ネットワークアダプターの設定からIPアドレスを設定する
3.WindowsファイアウォールでICMPv4を許可する
4.コマンドプロンプト上で対向PCへping確認をする
```

### 2-4.ルータの確認

IPアドレスの確認
```text
RT1#show ip interface brief
```

ルーティングの確認
```text
RT1#show ip route | include 172
```

サブインタフェースで受信されたパケット数の確認
```text
RT1#show vlans
```

### 2-5.スイッチの確認

トランクポートの確認
```text
SW1#show interfaces trunk
```

アクセスポートの確認
```text
SW1#show interfaces switchport
```

VLANとアクセスポートの確認
```text
SW1#show vlan brief
```

管理用VLANの確認
```text
SW1#show interfaces vlan 1
```

デフォルトゲートウェイの確認
```text
SW1#show running-config | include default-gateway
```

## 3.L3スイッチを使用したVLAN間ルーティング

* IPルーティングの有効化
* SVIの設定

### 3-1.L3スイッチの設定

VLAN作成(99はネイティブVLAN)
```text
DSW(config)#vlan 10,20,99
DSW(config-vlan)#exit
```

Fa0/1-3をトランクポートに設定  
明示的に802.1Qプロトコルを使用
```text
DSW(config)#interface range fastEthernet 0/1 - 3
DSW(config-if-range)#switchport trunk encapsulation dot1q
DSW(config-if-range)#switchport mode trunk
```

ネイティブVLANを設定
```text
DSW(config-if-range)#switchport trunk native vlan 99
DSW(config-if-range)#switchport nonegotiate
DSW(config-if-range)#exit
```

IPルーティング機能の有効化
```text
DSW(config)#ip routing
```

VLAN1の設定  
VLAN1はデフォルトで作成されているが無効のため有効化する
```
DSW(config)#interface vlan 1
DSW(config-if)#ip address 172.16.1.254 255.255.255.0
DSW(config-if)#no shutdown
DSW(config-if)#exit
```

VLAN10の設定  
追加作成のSVIはデフォルトで有効のため"no shutdown"は不要
```text
DSW(config)#interface vlan 10
DSW(config-if)#ip address 172.16.10.254 255.255.255.0
DSW(config-if)#exit
```

VLAN20の設定
```text
DSW(config)#interface vlan 20
DSW(config-if)#ip address 172.16.20.254 255.255.255.0
DSW(config-if)#exit
```

### 3-2.L2スイッチの設定

VLANの作成
```text
SW1(config)#vlan 10,20
SW1(config-vlan)#exit
```

Fa0/1-3をスイッチポートに設定
```text
SW1(config)#interface range fastEthernet 0/1 - 3
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#exit
```

Fa0/2をアクセスポート、VLAN10に設定
```text
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport access vlan 10
SW1(config-if)#exit
```

Fa0/3をアクセスポート、VLAN20に設定
```text
SW1(config)#interface fastEthernet 0/3
SW1(config-if)#switchport access vlan 20
SW1(config-if)#exit
```

Fa0/4をトランクポート、ネイティブVLAN99に設定
```text
SW1(config)#interface fastEthernet 0/4
SW1(config-if)#switchport mode trunk
SW1(config-if)#switchport trunk native vlan 99
SW1(config-if)#switchport nonegotiate
SW1(config-if)#exit
```

管理用VLAN1のIPアドレスを設定し有効化
```text
SW1(config)#interface vlan 1
SW1(config-if)#ip address 172.16.1.100 255.255.255.0
SW1(config-if)#no shutdown
SW1(config-if)#exit
```

デフォルトゲートウェイを設定
```text
SW1(config)#ip default-gateway 172.16.1.254
SW1(config)#exit
```