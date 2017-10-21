# OpenSSL

## 1.opensslコマンドの一覧

opensslコマンド群の表示
 - Standard commands
 - Message Digest commands ('dgst')
 - Cipher commands ('enc')

```bash
# openssl ?
```

opensslコマンドの詳細表示

```bash
# openssl <コマンド> ?
```

## 2.秘密鍵の作成

鍵長は指定しないと標準値(1024bit)  
pem形式（テキスト）で標準出力される  
リダイレクトまたは-outでファイル名を指定しファイルへ出力する
```bash
# openssl genrsa 2048 -out private-key.pem
```

鍵の中身を確認  
"-----BEGIN RSA PRIVATE KEY-----"から"-----END RSA PRIVATE KEY-----"の間が秘密鍵の中身
```bash
# cat private-key.pem
-----BEGIN RSA PRIVATE KEY-----
（鍵の中身）
-----END RSA PRIVATE KEY-----
```

秘密鍵を暗号化する場合は暗号化方式を指定して作成する  
パスワードを求められるので入力
```bash
# openssl genrsa -aes256
e is 65537 (0x10001)
Enter pass phrase:
Verifying - Enter pass phrase:
```

暗号化後も鍵の中身は直接見れるが、他プログラムから利用する際にパスワードを訊かれるようになる  
鍵の中身に暗号化方式やパスフレーズ等の情報が追加されている
```bash
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-256-CBC,663E1C0A9D2CBCC325AE0293AD72B0D8

（鍵の中身）
-----END RSA PRIVATE KEY-----
```

## 公開鍵の作成

## X.509証明書の作成

## SSL/TLSクライアントのテスト

## SSL/TLSサーバのテスト

