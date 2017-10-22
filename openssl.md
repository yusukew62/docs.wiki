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

## 3.公開鍵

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

## 4.CSR(証明書署名要求)

### 4-1.CSRの作成

openssl reqでCSR系のコマンド  
-newで新規作成、-keyで秘密鍵を指定  
デフォルトで標準出力のためリダイレクトで出力先ファイルを指定
```bash
# openssl req -new -key private-key.pem > csr.pem
```

### 4-2.CSRの確認

catで確認可能  
```text
# cat csr.pem
-----BEGIN CERTIFICATE REQUEST-----
（CSRの中身）
-----END CERTIFICATE REQUEST-----
```

opensslコマンドで確認する場合は、-inでCSRの指定することで、catと同様の結果が出力できる  
詳細を確認する場合は、-textでテキスト形式で表示できる
```bash
# openssl req -in csr.pem -text
```
CN(common name)などが確認できる
```text
        Subject: C=JP, L=Tokyo, O=Default Company Ltd, CN=www.yusukew62.net
```

CSRは公開鍵に署名要求を追加したものなので、当然公開鍵の情報も含まれている  
-pubkeyで公開鍵の中身を表示  
openssl rsaで秘密鍵から作成した公開鍵と同一の内容が確認できる
```bash
# openssl req -in csr.pem -pubkey
-----BEGIN PUBLIC KEY-----
（公開鍵の中身）
-----END PUBLIC KEY-----
-----BEGIN CERTIFICATE REQUEST-----
（CSRの中身）
-----END CERTIFICATE REQUEST-----
```

## 5.証明書

### 5-1.証明書の作成

openssl x509で証明書系のコマンド  
-reqでCSRを指定、-inでファイル名を指定、-signkeyで署名に使用する秘密鍵を指定  
以下は自分自身の秘密鍵で署名  
デフォルトで標準出力のためリダイレクトで証明書を出力するファイルを指定
```bash
# openssl x509 -req -in csr.pem -signkey private-key.pem > crt.pem
Signature ok
subject=/C=JP/L=Tokyo/O=Default Company Ltd/CN=www.yusukew62.net
Getting Private key
-----END CERTIFICATE-----
```

### 5-2.証明書の確認

catで中身を確認
```text
# cat crt.pem
-----BEGIN CERTIFICATE-----
（証明書の中身）
-----END CERTIFICATE-----
```

-serialでシリアル番号（この認証局が発行した証明書に一意に付けられる番号）の確認
```bash
# openssl x509 -in crt.pem -serial
serial=A9BEB52453E11A81
-----BEGIN CERTIFICATE-----
（証明書の中身）
-----END CERTIFICATE-----
```

### 5-3.ハッシュ値の確認

秘密鍵、証明書、CSRのModulusが一致することで整合性を確認できる  
それぞれ -nooutで渡さないと正しい比較ができない  
Modulus値は長いため、md5sumもしくはopenssl md5に渡してハッシュ値として
```bash
# openssl rsa -noout -modulus -in private-key.pem | openssl md5
(stdin)= 5908e26c1932a042bf08be8f143b0eab
```
```bash
# openssl x509 -noout -modulus -in crt.pem | openssl md5
(stdin)= 5908e26c1932a042bf08be8f143b0eab
```
```bash
# openssl req -noout -modulus -in csr.pem | openssl md5
(stdin)= 5908e26c1932a042bf08be8f143b0eab
```

## SSL/TLSクライアントのテスト

## SSL/TLSサーバのテスト

