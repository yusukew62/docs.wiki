# Regexp

## サンプル

### Squid

例

```
192.168.1.4 - - [30/May/2017:03:47:01 +0900] "CONNECT shavar.services.mozilla.com:443 HTTP/1.1" 200 3396 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:53.0) Gecko/20100101 Firefox/53.0" "TCP_TUNNEL:HIER_DIRECT" "-"
```

正規表現

```
^([\d.]+) (-) (-) (\[\w.+\]) ("\w.+") (\d+) (\d+) ("-") (".+") (".+") ("-")
```

match

```
1.	192.168.1.4
2.	-
3.	-
4.	[30/May/2017:03:47:01 +0900]
5.	"CONNECT shavar.services.mozilla.com:443 HTTP/1.1"
6.	200
7.	3396
8.	"-"
9.	"Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:53.0) Gecko/20100101 Firefox/53.0"
10.	"TCP_TUNNEL:HIER_DIRECT"
11.	"-"
```