# Elasticsearch

## 1.環境構築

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

## 2.補助ツール

### 2-1.jq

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

## 3.動作確認

### 3-1.GET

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

### 3-2.POST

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


### 3-3.DELETE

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

### 3-4.インデックス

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
        "point": { "type": "integer" },
        "date": { "type": "date", "format": "yyyy-MM-dd" }
      }
    }
  }
}
'
```

### 3-5.テンプレート

テンプレートの作成

```bash
# curl -XPUT localhost:9200/_template/sample_template_id -d '
{
  "template": "sample_index-*",
  "settings": {
    "number_of_shards": 1
  },
  "mappings": {
    "sample_type": {
      "_all": { "enabled": false },
      "properties": {
        "name": { "type": "text" },
        "sex": { "type": "text" },
        "age": { "type": "integer" },
        "hobby": { "type": "text" },
        "point": { "type": "integer" },
        "date": { "type": "date", "format": "yyyy-MM-dd" }
      }
    }
  }
}
'
```

サンプルデータ投入

```bash
# curl -XPOST localhost:9200/sample_index-2017-06-05/sample_type/ -d '{"name":"yusuke","sex":"m","age":"30","hobby":"baseball","date":"2017-06-05", "point": "2000" }'
```

上記サンプルデータを大量登録するため、以下のようなスクリプトを作成した

```bash
#!/bin/sh

for i in `seq -w 1 100`
do
  timestamp=$(date "+%Y-%m-%d" -d "$i days")
  point=$RANDOM
  data1='{"name":"yusuke","sex":"m","age":"30","hobby":"baseball","date":"'
  data2='","point":"'
  data3='"}'
  data=$data1$timestamp$data2$point$data3
  echo $data
  curl -X POST -H "Content-Type: application/json" localhost:9200/sample_index-$timestamp/sample_type/ -d $data 2>/dev/null
done
```
search APIで動作確認

```bash
# curl -XGET localhost:9200/sample_index-*/sample_type/_search -d '
{
  "query": {
    "query_string": {
      "query": "age:30"
    }
  }
}
' | jq .
```

以下のように出力される

```json
{
  "took": 14,
  "timed_out": false,
  "_shards": {
    "total": 100,
    "successful": 100,
    "failed": 0
  },
  "hits": {
    "total": 100,
    "max_score": 1,
    "hits": [
      {
        "_index": "sample_index-2017-06-04",
        "_type": "sample_type",
        "_id": "AVxs3T0Js5CUBYUPRRVB",
        "_score": 1,
        "_source": {
          "name": "yusuke",
          "sex": "m",
          "age": "30",
          "hobby": "eating",
          "date": "2017-06-04",
          "point": "18182"
        }
      },
省略
      {
        "_index": "sample_index-2017-06-13",
        "_type": "sample_type",
        "_id": "AVxs3T6Ys5CUBYUPRRVK",
        "_score": 1,
        "_source": {
          "name": "yusuke",
          "sex": "m",
          "age": "30",
          "hobby": "eating",
          "date": "2017-06-13",
          "point": "18549"
        }
      }
    ]
  }
}
```
## 4.インデックス

### 4-1.Squid

```text
テンプレート名: squid_template_id
インデックス名： suqid_index-*
タイプ名： squid_type
```

#### 4-1-1.テンプレート作成

以下のクエリを実行しテンプレート登録

```bash
#!/bin/sh

curl -XPUT localhost:9200/_template/squid_template_id -d '
{
  "template": "squid_index-*",
  "settings": {
    "number_of_shards": 1
  },
  "mappings": {
    "squid_type": {
      "_all": { "enabled": false },
      "properties": {
        "src_ip": { "type": "ip" },
        "user_name_ident": { "type": "text"},
        "user_name": { "type": "text" },
        "local_time": { "type": "date", "format": "DD/MMM/YYYY:HH:mm:ss ZZ" },
        "request_method": { "type": "text" },
        "request_url" : { "type": "text" },
        "request_protocol_version" : { "type": "text" },
        "status_code": { "type": "text" },
        "total_size_of_request": { "type": "integer" },
        "referer": { "type": "text" },
        "user_agent": { "type": "text" },
        "squid_request_status": { "type": "text" },
        "squid_hierarchy_status": { "type": "text" },
        "x_forwarded_for": { "type": "text" }
      }
    }
  }
}
'
```

テンプレート作成確認

```bash
# curl -XGET localhost:9200/_template/squid_template_id | jq .
{
  "squid_template_id": {
    "order": 0,
    "template": "squid_index-*",
    "settings": {
      "index": {
        "number_of_shards": "1"
      }
    },
    "mappings": {
      "squid_type": {
        "_all": {
          "enabled": false
        },
        "properties": {
          "total_size_of_request": {
            "type": "integer"
          },
          "referer": {
            "type": "text"
          },
          "status_code": {
            "type": "text"
          },
          "squid_request_status": {
            "type": "text"
          },
          "user_name": {
            "type": "text"
          },
          "user_name_ident": {
            "type": "text"
          },
          "request_method": {
            "type": "text"
          },
          "request_url": {
            "type": "text"
          },
          "x_forwarded_for": {
            "type": "text"
          },
          "src_ip": {
            "type": "ip"
          },
          "local_time": {
            "format": "DD/MMM/YYYY:HH:mm:ss ZZ",
            "type": "date"
          },
          "request_protocol_version": {
            "type": "text"
          },
          "user_agent": {
            "type": "text"
          },
          "squid_hierarchy_status": {
            "type": "text"
          }
        }
      }
    },
    "aliases": {}
  }
}
```
#### 4-1-2.データ登録

データを登録する

```bash
#!/bin/sh

# 192.168.1.4 - - [03/Jun/2017:22:49:56 +0900] "CONNECT www.google-analytics.com:443 HTTP/1.1" 200 29758 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:53.0) Gecko/20100101 Firefox/53.0" "TCP_TUNNEL:HIER_DIRECT" "-"

curl -X POST -H "Content-Type: application/json" localhost:9200/squid_index-2017-06-04/squid_type/ -d '{"src_ip":"192.168.1.4","user_name_ident":"-","user_name":"-","local_time":"04/Jun/2017:03:45:50 +0900","request_method":"CONNECT","request_url":"www.google-analytics.com:443","request_protocol_version":"HTTP/1.1","status_code":"200","total_size_of_request":"29758","referer":"-","user_agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:53.0) Gecko/20100101 Firefox/53.0","squid_request_status":"TCP_TUNNEL","squid_hierarchy_status":"HIER_DIRECT","x_forwarded_for":"-"}'
```

データ登録を確認

```bash
# curl -XGET localhost:9200/squid_index-2017-06-04/_search -d '
{
  "query": {
    "query_string": {
      "query": "request_url:*google*"
    }
  }
}
' 2>/dev/null | jq .
```

出力結果

```json
{
  "took": 0,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "hits": {
    "total": 1,
    "max_score": 1,
    "hits": [
      {
        "_index": "squid_index-2017-06-04",
        "_type": "squid_type",
        "_id": "AVxwDR8Ts5CUBYUPRRxX",
        "_score": 1,
        "_source": {
          "src_ip": "192.168.1.4",
          "user_name_ident": "-",
          "user_name": "-",
          "local_time": "04/Jun/2017:03:45:50 +0900",
          "request_method": "CONNECT",
          "request_url": "www.google-analytics.com:443",
          "request_protocol_version": "HTTP/1.1",
          "status_code": "200",
          "total_size_of_request": "29758",
          "referer": "-",
          "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:53.0) Gecko/20100101 Firefox/53.0",
          "squid_request_status": "TCP_TUNNEL",
          "squid_hierarchy_status": "HIER_DIRECT",
          "x_forwarded_for": "-"
        }
      }
    ]
  }
}
```

テンプレート作成／データ登録をやり直す場合は、テンプレートとデータを全て削除した上で、テンプレート登録後にデータ登録をする

```bash
# curl -XDELETE localhost:9200/_template/squid_template_id
# curl -XDELETE localhost:9200/squid_index-*
# sh create_index.sh
# sh regist_data.sh
```