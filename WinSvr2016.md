# WinSvr2016

* [WinSvr2016 評価版](https://www.microsoft.com/ja-jp/evalcenter/evaluate-windows-server-2016)

## 1.初期設定

※手順は可能なものはGUIとCLIを両方載せている
※コマンドプロンプトとPowerShellも同上

### 1-1.コマンドレットのヘルプ更新

```powershell
PS> Update-Help
```

### 1-2.ローカルサーバーの初期構成

**リモート管理の有効化(既定で有効)**

```
リモート管理
 -> 他のコンピュータからこのサーバーのリモート管理を有効にする
```

```powershell
PS> Configure-SMRemoting.exe -enable
```

**リモートデスクトップの有効化**

```
リモートデスクトップの有効化
 -> このコンピューターへのリモート接続を許可する
```

### 1-3.リモートサーバーの管理

**管理先(リモートサーバ側)の設定**

ファイアウォール無効化

```
コントロールパネル\システムとセキュリティ\Windows ファイアウォール\設定のカスタマイズ
 -> プライベート ネットワークの設定 で Windows ファイアウォールを無効にする
 -> パブリック ネットワークの設定 で Windows ファイアウォールを無効にする
```

```powershell
PS> Set-NetFirewallProfile -Enabled False
```

WinRMサービスの実行とリモートアクセスの許可設定

```
> winrm quickconfig
[y/n?] y
```

Powershell Remotingの有効化

```powershell
PS> Enable-PSRemoting -Force
```

**管理元(ローカルサーバー側)の設定**

ADに参加していないノードはIPアドレスベースで登録

```
ダッシュボード -> 管理するサーバーの追加 -> [DNS]タブ -> IPアドレスで検索して追加
```

TrustedHostsに管理対象サーバのIPを追加

```
> winrm set winrm/config/client @{TrustedHosts="192.168.1.14, 192.168.1.27"}
```

```powershell
PS> Set-Item WSMan:\localhost\Client\TrustedHosts -Value "192.168.1.14, 192.168.1.27" -Force
```

## 2.ID管理

### 2-1.Active Directory ドメインサービスのインストール

サーバーマネージャーから以下の順に実行

役割と機能の追加ウィザード

```
役割と機能の追加
役割ベースまたは機能ベースのインストール
サーバープールからサーバーを選択
Active Directory ドメイン サービス をチェック
インストール実行
```

このサーバをドメインコントローラへ昇格する のリンクから以下の順でダイアログを進める

Active Directory ドメイン サービス構成ウィザード

```
新しいフォレストを追加する
ルートドメイン: yusukew62.local
ドメインネーム システム（DNS）サーバー をチェック
ディレクトリサービス復元（DSRM）のパスワードを設定
NetBIOSドメイン名: LOCALAD
データベースフォルダ: C:\Windows\NTDS
ログファイルフォルダ: C:\Windows\NTDS
SYSVOLフォルダパス: C:\Windows\SYSVOL
インストール実行
```

インストール後に再起動される

```
サインイン画面のIDが NetBIOSドメイン名\ID名(LOCALAD\Administrator) であることを確認
サーバマネージャに「AD DS」と「DNS」が追加されていることを確認
```

### 2-2.２台目以降のAD追加

2-1と同様の手順で Active Directory をインストール

2台目以降の手順は下記

Active Directory ドメイン サービス構成ウィザード

```
既存のドメインにドメイン コントローラーを追加する
ドメイン: yusukew62.local（１台目のドメインを入力）
資格情報: LOCALAD\Administrator（１台目の NetBIOSドメイン名\ID名）
```

## 3.DNSサーバ

**DNSサーバーのインストール**

サーバーマネージャーから以下の順に実行

役割と機能の追加ウィザード

```
役割と機能の追加
役割ベースまたは機能ベースのインストール
サーバープールからサーバーを選択
DNSサーバー をチェック
インストール実行
```

**前方参照ゾーンの作成**

サーバーマネージャー [ツール]->[DNS] メニューを選択

DNSマネージャー

```
前方参照ゾーン フォルダを選択
新しいゾーン を押下
プライマリゾーン を選択
ゾーン名: yusukew62.org
次の名前で新しくファイルを作成する: yusukew62.org.dns
動的更新を許可しない
```

**逆引き参照ゾーンの作成**

DNSマネージャー

```
逆引き参照ゾーン フォルダを選択
新しいゾーン を押下
プライマリゾーン を選択
IPv4逆引き参照ゾーン を選択
ネットワーク ID: 192.168.1.
次の名前で新しくファイルを作成する: 1.168.192.in-addr.arpa.dns
動的更新を許可しない
```

**リソースレコードの登録**

DNSマネージャー

```
前方参照ゾーン -> yusukew62.org を選択
新しいホスト（AまたはAAAA）を選択
名前: winsvr2016_full3
IPアドレス: 追加ホストのIPアドレスを入力する
名前: winsr2016_full
IPアドレス: 192.168.1.14
関連付けられたポインター（PTR）レコードを作製する
```