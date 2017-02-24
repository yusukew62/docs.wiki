# C

## C実践プログラミング

**5章**

* Cには組み込みの文字列型は用意されていないため、文字列は文字配列として作り上げる
* Cではある配列を別の配列に代入することはできないため、標準ライブラリ関数のstrcpyを用いる
* 文字列変数を扱うための関数には、strcpy, strcat, strlen, strcmpなどがある

**6章**

* strcmpは2つの文字列が等価の場合は0を返すため、if文ではif(strcmp(str1,str2)==0)として使用する

## ヘルプ

### man

キーワード検索

```bash
# man -k <キーワード>
```

例としてlibpcapを含むmanページ一覧を表示

```bash
# man -k libpcap
pcap-config          (1)  - write libpcap compiler and linker flags to standard output
pcap_geterr          (3pcap)  - get or print libpcap error message text
pcap_geterr [pcap_perror] (3pcap)  - get or print libpcap error message text
pcap_lib_version     (3pcap)  - get the version information for libpcap
pcap-linktype        (7)  - link-layer header types supported by libpcap
pcap_perror          (3pcap)  - get or print libpcap error message text
pcap_perror [pcap_geterr] (3pcap)  - get or print libpcap error message text
pcap-savefile        (5)  - libpcap savefile format
pcap-tstamp          (7)  - packet time stamps in libpcap
```