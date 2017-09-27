# vThunder

[トライアル版](http://www.a10networks.co.jp/vthunder_trial/index.html)の検証結果をまとめる

## インストール

[「Thunderシリーズ」の仮想アプライアンス版 vThunder評価版ダウンロード](https://info.a10networks.com/JP_Content_vThunderTrial_GLM_TY-Page.html?aliId=58154755) から評価版をダウンロードし、OVFファイルとVMDKファイルから仮想マシンを作成する。

## ライセンス

[vThunder ライセンスキー インストール⼿順](https://info.a10networks.com/rs/417-GUB-995/images/D-030-03-0071-01-JP.pdf)を参考にライセンスキーをインストール  
今回はapache httpdのサーバを立てていたのでライセンスキーを置き、インストールした

```
vThunder(NOLICENSE)#import glm-license vThunder_Trial_5_Mbps_15246.txt http://192.168.1.25/vThunder_Trial_5_Mbps_15246.txt
User name []?
Password []?
Done.
```
なお、apache httpd上のアクセスログを見るとvThunderにはwgetが入っていると思われる
```bash
192.168.1.31 - - [27/Sep/2017:21:44:05 +0900] "GET /vThunder_Trial_5_Mbps_15246.txt HTTP/1.0" 200 1772 "-" "Wget/1.12 (linux-gnu)"
```