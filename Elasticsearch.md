# Elasticsearch

## 環境構築

公式サイトの[Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/rpm.html)のインストール手順をもとに行う

リポジトリ設定

```bash
# rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```

リポジトリ作成

```bash
# cd /etc/yum.repo.d/
# cat > elasticsearch.repo <<EOF
[elasticsearch-5.x]
name=Elasticsearch repository for 5.x packages
baseurl=https://artifacts.elastic.co/packages/5.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
EOF
```

Elasticsearchインストール

```bash
# yum install elasticsearch
```

OpenJDKインストール

```bash
# yum install java-1.8.0-openjdk-devel
```

バインドするアドレスとポート設定  

```diff
# diff -wu elasticsearch.yml.org elasticsearch.yml
--- elasticsearch.yml.org       2017-04-29 02:45:56.000000000 +0900
+++ elasticsearch.yml   2017-05-28 12:23:13.094975141 +0900
@@ -53,6 +53,7 @@
 # Set the bind address to a specific IP (IPv4 or IPv6):
 #
 #network.host: 192.168.0.1
+network.host: localhost
 #
 # Set a custom port for HTTP:
 #
```

サービス登録

```bash
# chkconfig --add elasticsearch
# chkconfig elasticsearch on
```

サービス起動

```bash
# service elasticsearch start
```

## 補助ツール

jqインストール

```bash
# curl -L http://stedolan.github.io/jq/download/linux64/jq -o /usr/local/bin/jq
# chmod 755 -R /usr/local/bin/
```

/usr/local/binのPATHを通す

```diff
# diff -wu /etc/profile.org /etc/profile
--- /etc/profile.org    2017-03-22 06:56:32.000000000 +0900
+++ /etc/profile        2017-05-28 13:44:20.594187333 +0900
@@ -52,6 +52,7 @@
     export HISTCONTROL=ignoredups
 fi

+PATH=$PATH:/usr/local/bin
 export PATH USER LOGNAME MAIL HOSTNAME HISTSIZE HISTCONTROL

 # By default, we want umask to get set. This sets it for login shell
```

## 動作確認

### GET

```bash
# curl -XGET localhost:9200
{
  "name" : "VIcrV6f",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "oAtHZZyYQn67FGroxQUtnw",
  "version" : {
    "number" : "5.4.0",
    "build_hash" : "780f8c4",
    "build_date" : "2017-04-28T17:43:27.229Z",
    "build_snapshot" : false,
    "lucene_version" : "6.5.0"
  },
  "tagline" : "You Know, for Search"
}
```

### POST

```bash
# curl -XPOST localhost:9200/sample_index/sample_type/ -d '{
"user": "yusukew62",
"email": "yusuke.w62@gmail.com",
"@timestamp": "2017-05-28T12:35:00+0900",
"action": "login"
}'
```

下記が出力されること

```json
{"_index":"sample_index","_type":"sample_type","_id":"AVxNH1Imrf3mmCnVeq5H","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"created":true}
```

またはjqコマンドに渡して

```bash
curl -XPOST localhost:9200/sample_index/sample_type/ -d '{
"user": "yusukew62",
"email": "yusuke.w62@gmail.com",
"@timestamp": "2017-05-28T12:35:00+0900",
"action": "login"
}' 2>/dev/null | jq .
```

出力例

```json
{
  "_index": "sample_index",
  "_type": "sample_type",
  "_id": "AVxNfEfcx5Qj0H2D-Dov",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "created": true
}
```


### DELETE

```bash
# curl -XDELETE localhost:9200/sample_index/
```

下記が出力されること

```json
{"acknowledged":true}
```

またはjqコマンドに渡して

```bash
# curl -XDELETE localhost:9200/sample_index/ 2>/dev/null | jq .
```

出力例

```json
{
  "acknowledged": true
}
```

### インデックス／テンプレート

インデックスの作成

```bash
# curl -XPUT localhost:9200/sample_index -d '
{
  "mappings": {
    "user": {
      "_all": { "enabled": false },
      "properties": {
        "name": { "type": "text" },
        "sex": { "type": "text" },
        "age": { "type": "integer" },
        "hobby": { "type": "text" },
        "date": { "type": "date", "format": "yyyy-MM-dd" }
      }
    }
  }
}
'
```

テンプレートの作成

```bash
# curl -XPUT localhost:9200/_template/sample_index -d '
{
  "template": "sample_*",
  "mappings": {
    "user": {
      "_all": { "enabled": false },
      "properties": {
        "name": { "type": "text" },
        "sex": { "type": "text" },
        "age": { "type": "integer" },
        "hobby": { "type": "text" },
        "date": { "type": "date", "format": "yyyy-MM-dd" }
      }
    }
  }
}
'
```

サンプルデータ投入

```bash
# curl -XPOST localhost:9200/sample_index/sample_type/$i -d '{"name":"yusuke","sex":"m","age":"29","hobby":"baseball","date":"2017-5-30"}'
```

search APIで動作確認

```bash
# curl -XGET localhost:9200/sample_index/sample_type/_search -d '
{
  "query": {
    "query_string": {
      "query": "age:29"
    }
  }
}
'
```

## プラグイン

プラグインのインストール

```bash
# /usr/share/elasticsearch/bin/plugin install lmenezes/elasticsearch-kopf
```

## インデックス

### Squid

```text
インデックス名： suqid_index
タイプ名： access_log
```

データの取り込み  
senseより
データの取り込みリクエスト  

```json
PUT squid_index/access_log/1
{
  "timestamp": "1484477447.597",
  "elapsed_time": "116",
  "client_address": "192.168.1.3",
  "log_tag": "TCP_MISS",
  "http_code": "200",
  "size": "907",
  "request_method": "POST",
  "url": "http://ocsp.digicert.com/",
  "ident": "-",
  "hierarchy_data": "HIER_DIRECT",
  "hostname": "117.18.237.29",
  "content_type": "application/ocsp-response"
}
```

取り込み結果

```json
{
  "_index": "squid_index",
  "_type": "access_log",
  "_id": "1",
  "_version": 1,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "created": true
}
```

取り込み結果確認レスポンス  

```json
GET squid_index/access_log/1
```

レスポンス

```json
{
  "_index": "squid_index",
  "_type": "access_log",
  "_id": "1",
  "_version": 1,
  "found": true,
  "_source": {
    "timestamp": "1484477447.597",
    "elapsed_time": "116",
    "client_address": "192.168.1.3",
    "log_tag": "TCP_MISS",
    "http_code": "200",
    "size": "907",
    "request_method": "POST",
    "url": "http://ocsp.digicert.com/",
    "ident": "-",
    "hierarchy_data": "HIER_DIRECT",
    "hostname": "117.18.237.29",
    "content_type": "application/ocsp-response"
  }
}
```

マッピング

```json
{
  "squid_index": {
    "mappings": {
      "access_log": {
        "properties": {
          "client_address": {
            "type": "string"
          },
          "content_type": {
            "type": "string"
          },
          "elapsed_time": {
            "type": "string"
          },
          "hierarchy_data": {
            "type": "string"
          },
          "hostname": {
            "type": "string"
          },
          "http_code": {
            "type": "string"
          },
          "ident": {
            "type": "string"
          },
          "log_tag": {
            "type": "string"
          },
          "request_method": {
            "type": "string"
          },
          "size": {
            "type": "string"
          },
          "timestamp": {
            "type": "string"
          },
          "url": {
            "type": "string"
          }
        }
      }
    }
  }
}
```

senseでの検索方法

```json
GET squid_index/_search 
{
  "query": {
    "query_string": {
      "query": "http_code:200"
    }
  }
}
```

マッチング成功結果

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "failed": 0
  },
  "hits": {
    "total": 1,
    "max_score": 0.30685282,
    "hits": [
      {
        "_index": "squid_index",
        "_type": "access_log",
        "_id": "1",
        "_score": 0.30685282,
        "_source": {
          "timestamp": "1484477447.597",
          "elapsed_time": "116",
          "client_address": "192.168.1.3",
          "log_tag": "TCP_MISS",
          "http_code": "200",
          "size": "907",
          "request_method": "POST",
          "url": "http://ocsp.digicert.com/",
          "ident": "-",
          "hierarchy_data": "HIER_DIRECT",
          "hostname": "117.18.237.29",
          "content_type": "application/ocsp-response"
        }
      }
    ]
  }
}

```

マッチング失敗結果

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "failed": 0
  },
  "hits": {
    "total": 0,
    "max_score": null,
    "hits": []
  }
}

```

サンプルデータ２つめ  
インプット結果

```json
PUT squid_index/access_log/2
{
  "timestamp": "1484477482.292",
  "elapsed_time": "117",
  "client_address": "192.168.1.3",
  "log_tag": "TCP_MISS",
  "http_code": "200",
  "size": "865",
  "request_method": "POST",
  "url": "http://clients1.google.com/ocsp",
  "ident": "-",
  "hierarchy_data": "HIER_DIRECT",
  "hostname": "2404:6800:4004:80d::200e",
  "content_type": "application/ocsp-response"
}
```

レスポンス結果

```json
{
  "_index": "squid_index",
  "_type": "access_log",
  "_id": "2",
  "_version": 1,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "created": true
}
```

リクエスト

```json
GET squid_index/_search 
{
  "query": {
    "query_string": {
      "query": "http_code:200"
    }
  }
}
```

データ出力結果

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "failed": 0
  },
  "hits": {
    "total": 2,
    "max_score": 0.30685282,
    "hits": [
      {
        "_index": "squid_index",
        "_type": "access_log",
        "_id": "2",
        "_score": 0.30685282,
        "_source": {
          "timestamp": "1484477482.292",
          "elapsed_time": "117",
          "client_address": "192.168.1.3",
          "log_tag": "TCP_MISS",
          "http_code": "200",
          "size": "865",
          "request_method": "POST",
          "url": "http://clients1.google.com/ocsp",
          "ident": "-",
          "hierarchy_data": "HIER_DIRECT",
          "hostname": "2404:6800:4004:80d::200e",
          "content_type": "application/ocsp-response"
        }
      },
      {
        "_index": "squid_index",
        "_type": "access_log",
        "_id": "1",
        "_score": 0.30685282,
        "_source": {
          "timestamp": "1484477447.597",
          "elapsed_time": "116",
          "client_address": "192.168.1.3",
          "log_tag": "TCP_MISS",
          "http_code": "200",
          "size": "907",
          "request_method": "POST",
          "url": "http://ocsp.digicert.com/",
          "ident": "-",
          "hierarchy_data": "HIER_DIRECT",
          "hostname": "117.18.237.29",
          "content_type": "application/ocsp-response"
        }
      }
    ]
  }
}
```
