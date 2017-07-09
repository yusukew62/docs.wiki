# Catalyst

## 1.事前準備

* BBルータのLAN設定「LAN側MDI/MDI-Xモード」を自動設定にしておく  
PR500KIの場合) 詳細設定->高度な設定->LAN側MDI/MDI-Xモードを自動設定

## 2.基本設定

主にスイッチの基本設定は以下を行う

* ホスト名
* 管理用IPアドレス
* デフォルトゲートウェイ
* 二重モードと速度の設定
* Auto MDI/MDIXの設定
* リモート接続設定
* パスワード設定
* 設定の保存

### 2-1.ホスト名

```text
Switch(config)#hostname SW1
```

### 2-2.管理用IPアドレス

```text
SW1(config)#interface vlan 1
SW1(config-if)#ip address 192.168.1.80 255.255.255.0
SW1(config-if)#no shutdown
```

### 2-3.デフォルトゲートウェイ

```
SW1(config)#ip default-gateway 192.168.1.1
```

### 2-4.二重モードと速度の設定

Fa0/1の設定を変更する  

```text
SW1(config)#interface fastEthernet 0/1
SW1(config-if)#speed auto
SW1(config-if)#duplex auto
```

### 2-5.Auto MDI/MDIXの設定

設定前の確認

```text
SW1(config-if)#mdix auto
```

### 2-6.リモート接続設定

```text
SW1(config)#line vty 0 4
SW1(config-line)#password password
SW1(config-line)#login
```

MacOSXのターミナルからtelnet接続確認

```bash
$ telnet 192.168.1.80
```

### 2-7.パスワード設定

```
SW1(config)#enable password password
```

### 2-8.設定の保存

現在のコンフィグをNVLAMに保存

```text
SW1#copy running-config startup-config
```

## 3.スタティックVLANの設定

* VLANの作成
* VLAN名の設定（オプション）
* アクセスポートの設定（オプション）
* スイッチポートにVLANを割り当てる（VLANメンバーシップ）

### 3-1.VLANの作成

```text
SW1(config)#vlan 2
```

### 3-2.LAN名の設定（オプション）

```text
SW1(config-vlan)#name Dev
```

### 3-3.アクセスポートの設定（オプション）

```text
SW1(config-if)#switchport mode access
```

### 3-4.スイッチポートにVLANを割り当てる（VLANメンバーシップ）

```text
SW1(config-if)#switchport access vlan 2
```

## 4.トランクポートの設定

* トランクプロトコルの設定（IEEE 802.1QとISLの両方サポートの場合）
* トランクポートの設定
* ネイティブVLANの設定（オプション）
* DTPの無効化（オプション）

### 4-1.トランクプロトコルの設定（IEEE 802.1QとISLの両方サポートの場合）

Catalyst 2940

```text
サポート対象外のため割愛
```

```text
SW1#show interfaces fastEthernet 0/3 capabilities | include Trunk encap
  Trunk encap. type:     802.1Q
```

Catalyst 3560

```text
SW2(config-if)#switchport trunk encapsulation dot1q
```

```text
SW2#show interfaces fastEthernet 0/3 capabilities | include Trunk encap
  Trunk encap. type:     802.1Q,ISL
```

### 4-2.トランクポートの設定

```text
SW1(config-if)#switchport mode trunk
```

```text
SW2(config-if)#switchport mode trunk
```

### 4-3.DTPの無効化（オプション）

```text
SW1(config-if)#switchport nonegotiate
```

```text
SW2(config-if)#switchport nonegotiate
```

### 4-4.ネイティブVLANの設定（オプション）

作成したスタティックVLANをトランクポートのネイティブVLANとする

```text
SW1(config-if)#switchport trunk native vlan 2
```

```text
SW2(config-if)#switchport trunk native vlan 2
```

### 4-5.トランクポートの設定確認

```text
SW1#show interfaces trunk
```

```text
SW2#show interfaces trunk
```

トランクポートとして動作している場合、show vlanコマンドでPorts表示されない

```text
SW1#show vlan brief
```

```text
SW2#show vlan brief
```

## 5.VLAN間ルーティング

* ルータを使用したVLAN間ルーティング
* L3スイッチを使用したVLAN間ルーティング

### 5-1.ルータを使用したVLAN間ルーティング

|*構成*                                                 |*説明*                                                            |
|:------------------------------------------------------|:-----------------------------------------------------------------|
|ルータとL2スイッチのアクセスポートを接続                   |VLANと同じ数のスイッチポートとルータのI/Fが必要なためスケーラブルでない |
|ルータとL2スイッチのトランクポートを接続(Router on a stick) |スイッチとルータ間のトランク接続がシングルトラフィックパスとなるため遅延のデメリットがある（L3スイッチで解決可能） |

## 6.Router on a stick

* ルータ：サブインタフェースの設定
* スイッチ：トランク接続の設定
* PC：デフォルトゲートウェイの設定

### 6-1.ルータの設定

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

### 6-2.スイッチの設定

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

### 6-3.PCの設定

Windowsでの場合
```text
1.PCへLANケーブルを刺す
2.ネットワークアダプターの設定からIPアドレスを設定する
3.WindowsファイアウォールでICMPv4を許可する
4.コマンドプロンプト上で対向PCへping確認をする
```

### 6-4.ルータの確認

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

### 6-5.スイッチの確認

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

## 7.L3スイッチを使用したVLAN間ルーティング

## 8.スイッチの設定

### スタティックMACアドレスの登録／削除

スタティックMACアドレスの登録  
MACアドレスはダミーで登録時間(YYYY.mmdd.HHMM)とした

```text
SW1#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#mac-address-table static 2017.0320.1750 vlan 2 interface fastEthernet 0/3
SW1(config)#exit
```

スタティックMACアドレスが登録されたことを確認

```text
SW1#show mac-address-table static 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
 All    000f.8f5e.8c00    STATIC      CPU
 All    0100.0ccc.cccc    STATIC      CPU
 All    0100.0ccc.cccd    STATIC      CPU
 All    0100.0cdd.dddd    STATIC      CPU
   2    2017.0320.1750    STATIC      Fa0/3 
Total Mac Addresses for this criterion: 5
```

スタティックMACアドレスの削除

```text
SW1(config)#no mac-address-table static 2017.0320.1750 vlan 2 interface fastEthernet 0/3
SW1(config)#exit
```

削除されたことを確認

```text
SW1#show mac-address-table static
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
 All    000f.8f5e.8c00    STATIC      CPU
 All    0100.0ccc.cccc    STATIC      CPU
 All    0100.0ccc.cccd    STATIC      CPU
 All    0100.0cdd.dddd    STATIC      CPU
Total Mac Addresses for this criterion: 4
```

## 7.復旧

### イメージ破損からの復旧方法

* [イメージの破損や消失からの Catalyst 固定構成スイッチの回復](http://www.cisco.com/c/ja_jp/support/docs/switches/catalyst-2950-series-switches/41845-192.html)
* [Catalyst Switch - Password Recovery](http://www.infraexpert.com/study/ciscoios13.html)
* [Catalyst 2940 Image File](https://doc.lagout.org/network/Cisco/IOS%20Collection/CAT2940/)
* [Loading an IOS on a switch via Xmodem](https://supportforums.cisco.com/blog/151336/loading-ios-switch-xmodem)

## 9.VLAN

### 9-1.VLANメリット

* 通信効率の向上
* 柔軟なネットワーク設計
* セキュリティの強化

### 9-2.VLANの動作

* CatalystスイッチにはデフォルトでVLAN1が「default」という名前で生成されている
* このVLAN1をデフォルトVLANといい、スイッチのすべてのイーサネットポートにデフォルトで割り当てられている

```text
SW1#show vlan name default
```

### 9-3.スイッチポートとは

* スイッチポートとはレイヤ２専用の物理ポートのこと
* スイッチポートにはアクセスポートとトランクポートがある

|*スイッチ* |*説明*                                                              |
|:---------|:-------------------------------------------------------------------|
|L2スイッチ |すべての物理ポートはスイッチポート                                    |
|L3スイッチ |レイヤ２処理を行うスイッチポートやレイヤ３処理を行うルーテッドポートにきる|

### 9-4.スイッチポートの種類

|*種類*       |*説明*                                                      |
|:------------|:-----------------------------------------------------------|
|アクセスポート |１つのVLANを割り当てることができ、そのVLANフレームのみを転送する |
|トランクポート |複数のVLANを割り当てることができ、複数のVLANフレームを転送する  |

#### 9-4-1.アクセスポート

* 一般的に、クライアントPCやサーバが接続されるポートはアクセスポートとして使用される
* スタティックVLANとダイナミックVLANがある  

|*種類*         |*説明*                                                        |
|:--------------|:-------------------------------------------------------------|
|スタティックVLAN  |ポートにVLANを手動で割り当てる（ポートベースVLAN）                 |
|ダイナミックVLAN |送信元MACアドレスに基づいて動的にVLANを割り当てる（MACベースVLAN） | 

#### 9-4-2.トランクポート

* 一般的に、スイッチやルータなどのネットワーク機器が接続されるポートとして使用される
* スイッチ間の接続  
  アクセスポートで接続: VLANの数だけスイッチ間を接続するためのスイッチポートが必要となる  
  トランクポートで接続: VLANの数とは関係なしに、スイッチ間を接続するためのスイッチポートは最低１つだけで済む

|*トランクプロトコル* |*説明*                                                 |
|:------------------|:-----------------------------------------------------|
|IEEE 802.1Q        |IEEEで標準化され、他ベンダのスイッチとトランクを構成できる |
|ISL                |シスコ独自のプロトコルであり、ほとんど使用されていない      |

#### 9-4-3.IEEE 802.1Q

* IEEE 802.1Qは、トランクポートからフレームを送信する際にVLAN IDなどの識別情報を挿入する方法などを規定した標準プロトコル
* IEEE 802.1Qは、ネイティブVLANという機能があり、タグを挿入しないでそのまま送信する  
  トランクポートでタグなしのフレームを受信するとネイティブVLANからのトラフィックであると認識される  
  トランクリンクの両端でネイティブVLANの番号を一致させておく必要がある