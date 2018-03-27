# WinSvr2016

* [WinSvr2016 評価版](https://www.microsoft.com/ja-jp/evalcenter/evaluate-windows-server-2016)

## 1.初期設定

**コマンドレット**

コマンドレットのヘルプ更新

```powershell
PS> Update-Help
```

**ローカルサーバー**

リモート管理の有効化(既定で有効)

```
リモート管理
 -> 他のコンピュータからこのサーバーのリモート管理を有効にする
```

```powershell
PS> Configure-SMRemoting.exe -enable
```

リモートデスクトップの有効化

```
リモートデスクトップの有効化
 -> このコンピューターへのリモート接続を許可する
```
