## IPアドレス

192.168.1.2 ～ 192.168.1.128: NTT BBルータ払い出しアドレス帯

| IPアドレス     | 役割        | ホスト名    | OS       | 備考    |
|:-------------|:------------|:----------|:---------|:--------|
| 192.168.1.1  | BBルータ     | -         | -        | -       |
| 192.168.1.16 | Master DNS  | ns-in01   | CentOS 6 | -       |
| 192.168.1.17 | Slave DNS   | ns-in02   | CentOS 6 | -       |
| 192.168.1.18 | Cache DNS   | ns-out01  | CentOS 6 | -       |
| 192.168.1.19 | Cache DNS   | unbound01 | CentOS 6 | -       |
| 192.168.1.20 | Cache DNS   | unbound02 | CentOS 6 | -       |
| 192.168.1.21 | Master LDAP | ldap01    | CentOS 6 | RPM     |
| 192.168.1.22 | Slave LDAP  | ldap02    | CentOS 6 | PRM     |
| 192.168.1.23 | Master LDAP | ldap03    | CentOS 6 | Source  |
| 192.168.1.24 | WinSv2012   | winsv2012 | Windows Server 2012 | -       |
| 192.168.1.25 | Web         | web01   | CentOS 6 | -       |
| 192.168.1.26 | GitLab      | gitlab01  | CentOS 6 | -       |
| 192.168.1.27 | Web         | web02   | CentOS 6 | -       |
| 192.168.1.28 | EFK Stack   | efk01     | CentOS 6 | -       |
| 192.168.1.31 | Redmine     | redmine01 | CentOS 7 | -       |
| 192.168.1.32 | VMware ESXi | -         | -        | -       |
| 192.168.1.33 | vCenter     | -         | -        | -       | 
| 192.168.1.35 | FTP         | ftp01     | CentOS 6 | -       | 
| 192.168.1.36 | DHCP        | dhcp01    | CentOS 6 | -       |
| 192.168.1.38 | VyOS        | vyos01    | VyOS     | -       |
| 192.168.1.39 | Samba       | samba01   | CentOS 6 | Samba3系|
| 192.168.1.40 | Samba       | samba02   | CentOS 6 | Samba4系|
| 192.168.1.48 | Jenkins     | jenkins01 | CentOS 7 | -       |
| 192.168.1.49 | Samba       | samba03   | CentOS 7 | -       |
| 192.168.1.51 | Zabbix      | zabbix3   | CentOS 7 | -       |
| 192.168.1.52 | Postfix     | postfix01 | CentOS 6 | -       |
| 192.168.1.61 | Build       | build01   | CentOS 6 | -       |
| 192.168.1.62 | Proxy       | proxy01   | CentOS 6 | -       |
| 192.168.1.63 | Proxy       | proxy02   | CentOS 6 | -       |
| 192.168.1.64 | Test        | test2     | CentOS 6 | -       |
| 192.168.1.65 | IPAM        | phpipam01 | CentOS 6 | -       |
| 192.168.1.80 | L2 Switch   | SW1       | IOS 12.1 | C2940   |
| 192.168.1.xx | L3 Switch   | xx        | IOS xx.x | C3560   |
| 192.168.1.101| DNS         | ns-ix01   | CentOS 6 | -       |
| 192.168.1.102| DNS         | ns-ix02   | CentOS 6 | -       |
| 192.168.1.111| DNS         | ns01   | CentOS 6 | -       |
| 192.168.1.112| DNS         | ns02   | CentOS 6 | -       |
| 192.168.1.121| DNS         | nsx01   | CentOS 6 | -       |
| 192.168.1.122| DNS         | nsx02   | CentOS 6 | -       |
| 192.168.1.131| DNS         | web02   | CentOS 6 | -       |