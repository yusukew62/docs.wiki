# Fluentd

## 環境構築

```bash
# curl -L https://toolbelt.treasuredata.com/sh/install-redhat-td-agent2.sh | sh
```

## エージェント側

```bash
# mkdir -p /etc/td-agent/conf.d/
```

設定差異

```diff
# cd /etc/td-agent/
# diff -wu td-agent.conf.org td-agent.conf
--- td-agent.conf.org   2017-05-29 20:28:21.877053487 +0900
+++ td-agent.conf       2017-05-29 21:32:35.650050897 +0900
@@ -8,24 +8,24 @@
 # @see http://docs.fluentd.org/articles/http-to-td
 #
 # This section matches events whose tag is td.DATABASE.TABLE
-<match td.*.*>
-  @type tdlog
-  apikey YOUR_API_KEY
-
-  auto_create_table
-  buffer_type file
-  buffer_path /var/log/td-agent/buffer/td
-
-  <secondary>
-    @type file
-    path /var/log/td-agent/failed_records
-  </secondary>
-</match>
+#<match td.*.*>
+#  @type tdlog
+#  apikey YOUR_API_KEY
+#
+#  auto_create_table
+#  buffer_type file
+#  buffer_path /var/log/td-agent/buffer/td
+#
+#  <secondary>
+#    @type file
+#    path /var/log/td-agent/failed_records
+#  </secondary>
+#</match>

 ## match tag=debug.** and dump to console
-<match debug.**>
-  @type stdout
-</match>
+#<match debug.**>
+#  @type stdout
+#</match>

 ####
 ## Source descriptions:
@@ -33,9 +33,9 @@

 ## built-in TCP input
 ## @see http://docs.fluentd.org/articles/in_forward
-<source>
-  @type forward
-</source>
+#<source>
+#  @type forward
+#</source>

 ## built-in UNIX socket input
 #<source>
@@ -46,17 +46,17 @@
 # POST http://localhost:8888/<tag>?json=<json>
 # POST http://localhost:8888/td.myapp.login?json={"user"%3A"me"}
 # @see http://docs.fluentd.org/articles/in_http
-<source>
-  @type http
-  port 8888
-</source>
+#<source>
+#  @type http
+#  port 8888
+#</source>

 ## live debugging agent
-<source>
-  @type debug_agent
-  bind 127.0.0.1
-  port 24230
-</source>
+#<source>
+#  @type debug_agent
+#  bind 127.0.0.1
+#  port 24230
+#</source>

 ####
 ## Examples:
@@ -105,3 +105,4 @@
 #    path /var/log/td-agent/td-%Y-%m-%d/%H.log
 #  </store>
 #</match>
+@include conf.d/*.conf
```

例としてSquidのaccess.logの転送で試す

```bash
# cat proxy.conf
<source>
  @type tail
  format none
  path /var/log/squid/access.log
  pos_file /var/log/td-agent/squid-access.log.pos
  tag squid.access
  format none
</source>
<match squid.access>
  @type forward
  <server>
    host 192.168.1.28
    port 24224
  </server>
</match>
```

パーミッション設定

```bash
# chmod 755 /var/log/squid/
# chmod 644 /var/log/squid/access.log
```

サービス起動

```bash
# service td-agent start
```

posファイルができていることを確認

```bash
# ls -l /var/log/td-agent/squid-access.log.pos
```

## サーバ側

```bash
# mkdir -p /etc/td-agent/conf.d/
```

設定差異

```diff
--- td-agent.conf.org   2017-05-29 21:32:56.207058323 +0900
+++ td-agent.conf       2017-05-29 21:34:12.844058230 +0900
@@ -8,24 +8,24 @@
 # @see http://docs.fluentd.org/articles/http-to-td
 #
 # This section matches events whose tag is td.DATABASE.TABLE
-<match td.*.*>
-  @type tdlog
-  apikey YOUR_API_KEY
-
-  auto_create_table
-  buffer_type file
-  buffer_path /var/log/td-agent/buffer/td
-
-  <secondary>
-    @type file
-    path /var/log/td-agent/failed_records
-  </secondary>
-</match>
+#<match td.*.*>
+#  @type tdlog
+#  apikey YOUR_API_KEY
+#
+#  auto_create_table
+#  buffer_type file
+#  buffer_path /var/log/td-agent/buffer/td
+#
+#  <secondary>
+#    @type file
+#    path /var/log/td-agent/failed_records
+#  </secondary>
+#</match>

 ## match tag=debug.** and dump to console
-<match debug.**>
-  @type stdout
-</match>
+#<match debug.**>
+#  @type stdout
+#</match>


 ####
 ## Source descriptions:
@@ -33,9 +33,9 @@

 ## built-in TCP input
 ## @see http://docs.fluentd.org/articles/in_forward
-<source>
-  @type forward
-</source>
+#<source>
+#  @type forward
+#</source>

 ## built-in UNIX socket input
 #<source>
@@ -46,17 +46,17 @@
 # POST http://localhost:8888/<tag>?json=<json>
 # POST http://localhost:8888/td.myapp.login?json={"user"%3A"me"}
 # @see http://docs.fluentd.org/articles/in_http
-<source>
-  @type http
-  port 8888
-</source>
+#<source>
+#  @type http
+#  port 8888
+#</source>

 ## live debugging agent
-<source>
-  @type debug_agent
-  bind 127.0.0.1
-  port 24230
-</source>
+#<source>
+#  @type debug_agent
+#  bind 127.0.0.1
+#  port 24230
+#</source>

 ####
 ## Examples:
@@ -105,3 +105,4 @@
 #    path /var/log/td-agent/td-%Y-%m-%d/%H.log
 #  </store>
 #</match>
+@include conf.d/*.conf
```

例としてSquidのaccess.logの転送で試す

```bash
# cat efk.conf
<source>
  @type forward
  port 24224
</source>
<match squid.access>
  @type file
  path /var/log/fluent/access.log
</match>
```

パーミッション設定

```bash
# mkdir -p /var/log/fluent/
# chmod 755 /var/log/fluent/
# chown td-agent:td-agent /var/log/fluent/
```

サービス起動

```bash
# service td-agent start
```

ログ確認

```bash
# ls /var/log/fluent/access.log.*
```

## その他

* 構文チェックは[fluentular](http://fluentular.herokuapp.com/)で行う