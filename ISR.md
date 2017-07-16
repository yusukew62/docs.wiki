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

## 3.その他

### 3-1.割り込みメッセージのコマンド再表示

```text
RT1(config)#line console 0
RT1(config-line)#logging synchronous
```

### 3-2.インターフェイス説明文

```text
RT1(config-if)#description Home Network
RT1(config-if)#do show interface fastethernet 0 | include Description
  Description: Home Network
```
