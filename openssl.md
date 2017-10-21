# OpenSSL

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

## 秘密鍵の作成

鍵長は指定しないと標準値(1024bit)  
pem形式（テキスト）で標準出力される  
ファイルへのリダイレクトまたは-outオプションでファイルへ出力
```bash
# openssl genrsa 2048
```

## 公開鍵の作成

## X.509証明書の作成

## SSL/TLSクライアントのテスト

## SSL/TLSサーバのテスト

