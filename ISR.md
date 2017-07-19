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

## 3.DHCP

### 3-1.DHCPクライアント

Fa1をDHCPクライアントとしてIPアドレス取得
```text
RT1(config)#interface fastEthernet 1
RT1(config-if)#ip address dhcp
RT1(config-if)#no shutdown
```

### 3-2.DHCPサーバ

DHCPサーバの設定手順

1.DHCPプールの作成
2.ネットワークアドレスの指定
3.デフォルトゲートウェイの指定
4.DHCPオプションの設定
5.リース期間の設定（オプション）
6.除外するIPアドレスの指定

#### 3-2-1.DHCPプールの作成

```text
RT1(config)#ip dhcp pool LANUser
```

#### 3-2-2.ネットワークアドレスの指定

```text
RT1(dhcp-config)#network 172.16.20.0 255.255.255.0
```

#### 3-2-3.デフォルトゲートウェイの指定

```text
RT1(dhcp-config)#default-router 172.16.20.254
```

#### 3-2-4.DHCPオプションの設定

```text
RT1(dhcp-config)#domain-name yusukew62.com
```

#### 3-2-5.リース期間の設定（オプション）

```text
RT1(dhcp-config)#lease 0 12
```

#### 3-2-6.除外するIPアドレスの指定

```text
RT1(config)#ip dhcp excluded-address 172.16.20.101 172.16.20.254
```

#### 3-2-7.DHCPサーバ機能の確認

DHCPプールの表示、アドレスバインディング情報の表示、アドレス競合の表示
```text
RT1#show ip dhcp pool
RT1#show ip dhcp binding
RT1#show ip dhcp conflict
```

## 4.NAT

### 4-1.スタティックNAT

Fa0.10をOutsideとして設定
```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip nat outside
```

Fa0.20をInsideとして設定
```text
RT1(config)#interface fastEthernet 0.20
RT1(config-subif)#ip nat inside
```

Fa0.20の172.16.20.1をFa0.10の172.16.10.2へNAT変換
```text
RT1(config)#ip nat inside source static 172.16.20.1 172.16.10.2
```

PCのIPを172.16.20.1へ設定し、対向機器172.16.10.1へping  
NAT変換を確認
```text
RT1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 172.16.10.2:1     172.16.20.1:1      172.16.10.1:1      172.16.10.1:1
--- 172.16.10.2        172.16.20.1        ---                ---
```

### 4-2.ダイナミックNAT

Fa0.10をOutsideとして設定
```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip nat outside
```

Fa0.20をInsideとして設定
```text
RT1(config)#interface fastEthernet 0.20
RT1(config-subif)#ip nat inside
```

172.16.10.4～172.16.10.7をPoolアドレスとして作成  
変換対象となる内部ローカルアドレスをACLで指定  
```text
RT1(config)#ip nat pool DNAT 172.16.10.4 172.16.10.7 netmask 255.255.255.248
RT1(config)#ip nat inside source list 1 pool DNAT
```

PCのIPを172.16.20.1へ設定し、対向機器172.16.10.1へping  
NAT変換を確認
```text
RT1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
udp 172.16.10.4:53     172.16.10.254:53   172.16.10.1:63021  172.16.10.1:63021
udp 172.16.10.4:53     172.16.10.254:53   172.16.10.1:63636  172.16.10.1:63636
--- 172.16.10.4        172.16.10.254      ---                ---
```

## 5.PAT

### 5-1.プールに定義されたアドレスを使用して変換したPAT

Fa0.10をOutsideとして設定
```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip nat outside
```

Fa0.20をInsideとして設定
```text
RT1(config)#interface fastEthernet 0.20
RT1(config-subif)#ip nat inside
```

Fa0.20の172.16.10.4をNATプールとして作成
```text
RT1(config)#ip nat pool DPAT 172.16.20.4 172.16.20.4 netmask 255.255.255.248
RT1(config)#ip nat inside source list 1 pool DPAT overload
```

PCのIPを172.16.20.1へ設定し、対向機器172.16.10.1へping  
NAT変換を確認
```text
RT1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
udp 172.16.20.4:1      172.16.10.254:53   172.16.10.1:57134  172.16.10.1:57134
udp 172.16.20.4:2      172.16.10.254:53   172.16.10.1:57316  172.16.10.1:57316
udp 172.16.20.4:3      172.16.10.254:53   172.16.10.1:62835  172.16.10.1:62835
```

### 5-2.外部インターフェイスのアドレスを使用して変換したPAT

Fa0.10をOutsideとして設定
```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip nat outside
```

Fa0.20をInsideとして設定
```text
RT1(config)#interface fastEthernet 0.20
RT1(config-subif)#ip nat inside
```

変換対象となる内部ローカルアドレスをACLで指定  
PATの定義  
```text
RT1(config)#access-list 1 permit 172.16.20.0 0.0.0.255
RT1(config)#ip nat inside source list 1 interface fastEthernet 0.10 overload
```

PCのIPを172.16.20.1へ設定し、対向機器172.16.10.1へping  
NAT変換を確認
```text
RT1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 172.16.10.254:1   172.16.20.1:1      172.16.10.1:1      172.16.10.1:1
```

## 6.その他

### 6-1.割り込みメッセージのコマンド再表示

```text
RT1(config)#line console 0
RT1(config-line)#logging synchronous
```

### 6-2.インターフェイス説明文

```text
RT1(config-if)#description Home Network
RT1(config-if)#do show interface fastethernet 0 | include Description
  Description: Home Network
```
