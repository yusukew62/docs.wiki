# BIND

## 名前解決クライアント

```bash
$ yum install bind-utils
```

### コマンド例

#### host

```bash
$ host www.nifty.com
www.nifty.com has address 222.158.213.147
```

正引き

```bash
$ host www.google.com
www.google.com has address 216.58.197.196
www.google.com has IPv6 address 2404:6800:4004:817::2004
```

逆引き

```bash
$ host 216.58.197.196
196.197.58.216.in-addr.arpa domain name pointer nrt13s48-in-f4.1e100.net.
196.197.58.216.in-addr.arpa domain name pointer nrt13s48-in-f196.1e100.net.
```

MXレコードタイプを指定してレコードを引く

```bash
$ host -t mx nifty.com
nifty.com mail is handled by 10 mx2.nifty.com.
```

DNSサーバ(ns.google.com)を指定してWebサーバ(www.google.com)の名前を引く

```bash
$ host www.google.com ns.google.com
Using domain server:
Name: ns.google.com
Address: 216.239.32.10#53
Aliases: 

www.google.com has address 172.217.25.196
www.google.com has IPv6 address 2404:6800:4004:81a::2004
```

すべてのレコードタイプを試してみる

```bash
$ host -t a nifty.com
nifty.com has address 222.158.213.148

$ host -t ptr nifty.com
nifty.com has no PTR record

$ host -t ns nifty.com
nifty.com name server ons1.nifty.ad.jp.
nifty.com name server ons0.nifty.ad.jp.

$ host -t mx nifty.com
nifty.com mail is handled by 10 mx2.nifty.com.

$ host -t soa nifty.com
nifty.com has SOA record ons0.nifty.ad.jp. hostmaster.nifty.ad.jp. 2017020100 3600 900 3600000 900

$ host -t hinfo nifty.com
nifty.com has no HINFO record

$ host -t axfr nifty.com
Trying "nifty.com"
; Transfer failed.
Trying "nifty.com"
Host nifty.com not found: 2(SERVFAIL)
; Transfer failed.

$ host -t txt nifty.com
nifty.com descriptive text "v=spf1 include:spf-03.nifty.com include:spf-04.nifty.com include:spf-mmta.nifty.com include:ess-spf.cloud.nifty.com ~all"

$ host -t any nifty.com
nifty.com has SOA record ons0.nifty.ad.jp. hostmaster.nifty.ad.jp. 2017020100 3600 900 3600000 900
nifty.com name server ons0.nifty.ad.jp.
nifty.com name server ons1.nifty.ad.jp.
nifty.com has address 222.158.213.148
nifty.com mail is handled by 10 mx2.nifty.com.
nifty.com descriptive text "v=spf1 include:spf-03.nifty.com include:spf-04.nifty.com include:spf-mmta.nifty.com include:ess-spf.cloud.nifty.com ~all"
nifty.com has SPF record "v=spf1 include:spf-01.nifty.com include:spf-02.nifty.com include:spf-03.nifty.com include:spf-04.nifty.com include:spf-mmta.nifty.com include:ess-spf.cloud.nifty.com ~all"
```

#### dig

```bash
$ dig www.nifty.com

; <<>> DiG 9.8.2rc1-RedHat-9.8.2-0.47.rc1.el6_8.4 <<>> www.nifty.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15047
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;www.nifty.com.                 IN      A

;; ANSWER SECTION:
www.nifty.com.          93      IN      A       222.158.213.147

;; Query time: 40 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Feb  2 07:22:32 2017
;; MSG SIZE  rcvd: 47

```

#### nslookup

```bash
$ nslookup www.nifty.com
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   www.nifty.com
Address: 222.158.213.147
```

DNSサーバ ns1.google.comに直接問い合わせを行う例

```bash
$ nslookup www.google.com ns1.google.com
Server:		ns1.google.com
Address:	216.239.32.10#53

Name:	www.google.com
Address: 172.217.25.196
```

Non-authoritative（権威のない回答）とあるのは、キャッシュサーバが回答を返している

```bash
$ nslookup www.google.com
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
Name:	www.google.com
Address: 172.217.26.4
```

対話モードで実行する例

```bash
$ nslookup
> www.google.com
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
Name:	www.google.com
Address: 172.217.25.196
```

対話モードでデフォルトのDNSサーバを ns1.google.com（216.239.32.10）へ変更したあと、
www.google.comの名前解決を行っている

```bash
$ nslookup
> server 216.239.32.10
Default server: 216.239.32.10
Address: 216.239.32.10#53
> www.google.com
Server:		216.239.32.10
Address:	216.239.32.10#53

Name:	www.google.com
Address: 216.58.200.196
```

## whoisクライアント

```bash
$ whois www.nifty.com
[Querying whois.verisign-grs.com]
[Querying whois.verisign-grs.com]
[whois.verisign-grs.com]

Whois Server Version 2.0

Domain names in the .com and .net domains can now be registered
with many different competing registrars. Go to http://www.internic.net
for detailed information.

No match for domain "WWW.NIFTY.COM".
>>> Last update of whois database: Wed, 01 Feb 2017 13:33:47 GMT <<<

NOTICE: The expiration date displayed in this record is the date the
registrar's sponsorship of the domain name registration in the registry is
currently set to expire. This date does not necessarily reflect the expiration
date of the domain name registrant's agreement with the sponsoring
registrar.  Users may consult the sponsoring registrar's Whois database to
view the registrar's reported date of expiration for this registration.

TERMS OF USE: You are not authorized to access or query our Whois
database through the use of electronic processes that are high-volume and
automated except as reasonably necessary to register domain names or
modify existing registrations; the Data in VeriSign Global Registry
Services' ("VeriSign") Whois database is provided by VeriSign for
information purposes only, and to assist persons in obtaining information
about or related to a domain name registration record. VeriSign does not
guarantee its accuracy. By submitting a Whois query, you agree to abide
by the following terms of use: You agree that you may use this Data only
for lawful purposes and that under no circumstances will you use this Data
to: (1) allow, enable, or otherwise support the transmission of mass
unsolicited, commercial advertising or solicitations via e-mail, telephone,
or facsimile; or (2) enable high volume, automated, electronic processes
that apply to VeriSign (or its computer systems). The compilation,
repackaging, dissemination or other use of this Data is expressly
prohibited without the prior written consent of VeriSign. You agree not to
use electronic processes that are automated and high-volume to access or
query the Whois database except as reasonably necessary to register
domain names or modify existing registrations. VeriSign reserves the right
to restrict your access to the Whois database in its sole discretion to ensure
operational stability.  VeriSign may restrict or terminate your access to the
Whois database for failure to abide by these terms of use. VeriSign
reserves the right to modify these terms at any time.

The Registry database contains ONLY .COM, .NET, .EDU domains and
Registrars.
```

## BINDサーバ

BINDサーバをインストール

```bash
$ yum install bind bind-chroot
```
