# BIND

## 1.インストール
```
# yum install bind bind-utils
```

## 2.hintファイルの取得
```
# wget https://www.internic.net/domain/named.root
# mv named.root /var/named/etc/
```

## 3.サーバ側設定
named.confの設定

```bash
# cat /etc/named.conf
options {
        directory "/var/named";

        allow-query {
                127.0.0.1;
                192.168.1.0/24;
        };
        allow-recursion {
                127.0.0.1;
                192.168.1.0/24;
        };
        allow-transfer {
                127.0.0.1;
                192.168.1.0/24;
        };
        forwarders {
                192.168.1.1;
                202.219.2.43;
                202.248.130.123;
        };
};

controls {
        inet 127.0.0.1 allow { 127.0.0.1; } keys { "rndc-key"; };
};

logging {
        category lame-servers { null; };
};

include "/etc/rndc.key";

zone "yusukew62.net" IN {
        type master;
        file "yusukew62.net.db";
        allow-update { none; };
};

zone "1.168.192.in-addr.arpa" IN {
        type master;
        file "1.168.192.in-addr.arpa.db";
        allow-update { none; };
};
```

rndc.keyの設定

```bash
# cat /etc/rndc.key
key "rndc-key" {
        algorithm hmac-md5;
        secret "tJ7A5Vs+tr63J+fjtn1Eog==";
};
```