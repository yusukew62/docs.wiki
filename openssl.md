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

## 2.秘密鍵

### 2-1.RSA秘密鍵の作成

RSA暗号化方式の鍵を生成する  
鍵長は指定しないと標準値(1024bit)  
pem形式（base64でエンコードされたデータ）で標準出力される  
リダイレクトまたは-outでファイル名を指定しファイルへ出力する
```bash
# openssl genrsa 2048 -out private-key.pem
```

秘密鍵を暗号化する場合は暗号化方式を指定して作成する  
パスワードを求められるので入力
```bash
# openssl genrsa 2048 -aes256 -out private-key.pem
e is 65537 (0x10001)
Enter pass phrase:
Verifying - Enter pass phrase:
```
### 2-2.RSA秘密鍵の確認

鍵の中身を確認  
"-----BEGIN RSA PRIVATE KEY-----"から"-----END RSA PRIVATE KEY-----"の間が秘密鍵の中身
```bash
# cat private-key.pem
-----BEGIN RSA PRIVATE KEY-----
（鍵の中身）
-----END RSA PRIVATE KEY-----
```

暗号化後もcatなどで鍵の中身は直接見ることができる  
暗号化後は鍵の中身に暗号化方式やパスフレーズ等の情報が追加されている
```bash
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-256-CBC,663E1C0A9D2CBCC325AE0293AD72B0D8

（鍵の中身）
-----END RSA PRIVATE KEY-----
```

opensslコマンドなどプログラムから利用する際にパスワードを訊かれるようになる
```bash
# openssl rsa -in private-key.pem
Enter pass phrase for private-key.pem:
```

## 3.公開鍵の作成

### 3-1.RSA公開鍵の作成

RAS秘密鍵からRSA公開鍵を作成する  
-inで秘密鍵を指定、-puboutオプションで公開鍵が作成される  
"-----BEGIN PUBLIC KEY-----"から"-----END PUBLIC KEY-----"の間が公開鍵の中身
```bash
# openssl rsa -in private-key.pem -pubout
writing RSA key
-----BEGIN PUBLIC KEY-----
（鍵の中身）
-----END PUBLIC KEY-----
```

### 3-2.RSA公開鍵の確認

catで確認可能  
opensslコマンドで確認する場合は、-pubinで公開鍵であることと -inで鍵を指定する
```bash
# openssl rsa -pubin -in public-key.pem
writing RSA key
-----BEGIN PUBLIC KEY-----
（鍵の中身）
-----END PUBLIC KEY-----
```


## X.509証明書の作成

## SSL/TLSクライアントのテスト

## SSL/TLSサーバのテスト

