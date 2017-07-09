# ISR

## 1.事前準備

## 2.基本設定

主にルータの基本設定は以下を行う

* ホスト名
* IPアドレスとサブネットマスク
* 二重モードと速度の設定
* 設定の保存

### 2-1.ホスト名

```text
Router(config)#hostname RT1
```

### 2-2.IPアドレスとサブネットマスク

```text
RT1(config-if)#ip address 172.16.1.1 255.255.255.0
RT1(config-if)#no shutdown
```

### 2-3.二重モードと速度の設定

```text
RT1(config-if)#duplex auto
RT1(config-if)#speed auto
```

### 2-4.設定の保存

```text
RT1#copy running-config startup-config
Destination filename [startup-config]?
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

## 4.その他

### 4-1.割り込みメッセージのコマンド再表示

```text
RT1(config)#line console 0
RT1(config-line)#logging synchronous
```

### 4-2.インターフェイス説明文

```text
RT1(config-if)#description Home Network
RT1(config-if)#do show interface fastethernet 0 | include Description
  Description: Home Network
```
