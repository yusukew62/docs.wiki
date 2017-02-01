# bind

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
