# Elasticsearch

## 環境構築

リポジトリ設定
```bash
# rpm key inport
# rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch
```
リポジトリ作成
```bash
# touch /etc/yum.repos.d/elasticsearch.repo
# cat /etc/yum.repos.d/elasticsearch.repo
[elasticsearch-2.x]
name=Elasticsearch repository for 2.x packages
baseurl=https://packages.elastic.co/elasticsearch/2.x/centos
gpgcheck=1
gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
[kibana-4.4]
name=Kibana repository for 4.4.x packages
baseurl=http://packages.elastic.co/kibana/4.4/centos
gpgcheck=1
gpgkey=http://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```
パッケージインストール
```bash
# yum install elasticsearch
```
OpenJDK
```bash
# yum install java-1.8.0-openjdk-devel
```
バインドするアドレス設定  
ここでは例として 192.168.1.63 とする
```bash
# vi /etc/elasticsearch/elasticsearch.yml
network.host: 192.168.1.63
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
起動確認
```bash
# curl localhost:9200
{
"name" : "Geb",
"cluster_name" : "elasticsearch",
"version" : {
"number" : "2.3.5",
"build_hash" : "90f439ff60a3c0f497f91663701e64ccd01edbb4",
"build_timestamp" : "2016-07-27T10:36:52Z",
"build_snapshot" : false,
"lucene_version" : "5.5.0"
},
"tagline" : "You Know, for Search"
}
```
サンプルのインデックス作成
```bash
# curl -XPOST 'http://192.168.1.63:9200/sample_index/type01/' -d '{
"user" : "test",
"@timestamp" : "2016-08-28T18:00:00+0900",
"action" : "login"
}'
```
下記出力が表示されることを確認
```bash
{"acknowledged":true}
```
プラグインのインストール
```bash
# /usr/share/elasticsearch/bin/plugin install lmenezes/elasticsearch-kopf
```

## 動作確認
インデックス作成(PUT)/削除(DELETE)/参照(GET)
```text
インデックス名： suqid_index
タイプ名： access_log
```
senseより
```http
PUT squid_index
DELETE squid_index
GET squid_index
```
curlより
```bash
$ curl -XPUT 192.168.1.63:9200/squid_index
$ curl -XDELETE 192.168.1.63:9200/squid_index
$ curl -XGET 192.168.1.63:9200/squid_index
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
