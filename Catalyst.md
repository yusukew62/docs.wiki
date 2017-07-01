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

VLANの作成

```text
SW1>enable
SW1#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#vlan 2
```

VLAN名の設定（任意）

```text
SW1(config-vlan)#name Dev
```

アクセスポートの設定（任意）

```text
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport mode access
```

スイッチポートにVLANを割り当てる（VLANメンバーシップ）

```text
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport access vlan 2
```

設定の確認  
VLAN情報の確認

```text
SW1#show vlan id 2

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
2    Dev                              active    Fa0/2

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
2    enet  100002     1500  -      -      -        -    -        0      0   

Remote SPAN VLAN
----------------
Disabled

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
```

switchportのVLAN情報の確認

```text
SW1#show interfaces fastEthernet 0/2 switchport 
Name: Fa0/2
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 2 (Dev)
Trunking Native Mode VLAN: 1 (default)
Voice VLAN: none
Administrative private-vlan host-association: none 
Administrative private-vlan mapping: none 
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk private VLANs: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
Capture VLANs Allowed: ALL
Protected: false
Appliance trust: none
```

スイッチポートに割り当てたVLAN IDの確認

```text
SW1#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    2          a-full    100 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
```

## 4.スイッチの設定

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

## 6.復旧

### イメージ破損からの復旧方法

* [イメージの破損や消失からの Catalyst 固定構成スイッチの回復](http://www.cisco.com/c/ja_jp/support/docs/switches/catalyst-2950-series-switches/41845-192.html)
* [Catalyst Switch - Password Recovery](http://www.infraexpert.com/study/ciscoios13.html)
* [Catalyst 2940 Image File](https://doc.lagout.org/network/Cisco/IOS%20Collection/CAT2940/)
* [Loading an IOS on a switch via Xmodem](https://supportforums.cisco.com/blog/151336/loading-ios-switch-xmodem)

## 7.VLAN

### 7-1.VLANメリット

* 通信効率の向上
* 柔軟なネットワーク設計
* セキュリティの強化

### 7-2.VLANの動作

* CatalystスイッチにはデフォルトでVLAN1が「default」という名前で生成されている
* このVLAN1をデフォルトVLANといい、スイッチのすべてのイーサネットポートにデフォルトで割り当てられている

```text
SW1#show vlan name default
```

### 7-3.スイッチポートとは

* スイッチポートとはレイヤ２専用の物理ポートのこと
* スイッチポートにはアクセスポートとトランクポートがある

|*スイッチ* |*説明*                                                              |
|:---------|:-------------------------------------------------------------------|
|L2スイッチ |すべての物理ポートはスイッチポート                                    |
|L3スイッチ |レイヤ２処理を行うスイッチポートやレイヤ３処理を行うルーテッドポートにきる|

### 7-4.スイッチポートの種類

|*種類*       |*説明*                                                      |
|:------------|:-----------------------------------------------------------|
|アクセスポート |１つのVLANを割り当てることができ、そのVLANフレームのみを転送する |
|トランクポート |複数のVLANを割り当てることができ、複数のVLANフレームを転送する  |

#### 7-4-1.アクセスポート

* 一般的に、クライアントPCやサーバが接続されるポートはアクセスポートとして使用される
* スタティックVLANとダイナミックVLANがある  

|*種類*         |*説明*                                                        |
|:--------------|:-------------------------------------------------------------|
|スタティックVLAN  |ポートにVLANを手動で割り当てる（ポートベースVLAN）                 |
|ダイナミックVLAN |送信元MACアドレスに基づいて動的にVLANを割り当てる（MACベースVLAN） | 

#### 7-4-2.トランクポート

* 一般的に、スイッチやルータなどのネットワーク機器が接続されるポートとして使用される
* スイッチ間の接続  
  アクセスポートで接続: VLANの数だけスイッチ間を接続するためのスイッチポートが必要となる  
  トランクポートで接続: VLANの数とは関係なしに、スイッチ間を接続するためのスイッチポートは最低１つだけで済む

|*トランクプロトコル* |*説明*                                                 |
|:------------------|:-----------------------------------------------------|
|IEEE 802.1Q        |IEEEで標準化され、他ベンダのスイッチとトランクを構成できる |
|ISL                |シスコ独自のプロトコルであり、ほとんど使用されていない      |

#### 7-4-3.IEEE 802.1Q

* IEEE 802.1Qは、トランクポートからフレームを送信する際にVLAN IDなどの識別情報を挿入する方法などを規定した標準プロトコル
* IEEE 802.1Qは、ネイティブVLANという機能があり、タグを挿入しないでそのまま送信する  
  トランクポートでタグなしのフレームを受信するとネイティブVLANからのトラフィックであると認識される  
  トランクリンクの両端でネイティブVLANの番号を一致させておく必要がある