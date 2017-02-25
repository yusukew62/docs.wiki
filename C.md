# C

## C実践プログラミング

**2章**

* man は -k オプションでキーワード検索できる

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

**5章**

* Cには組み込みの文字列型は用意されていないため、文字列は文字配列として作り上げる
* Cではある配列を別の配列に代入することはできないため、標準ライブラリ関数のstrcpyを用いる
* 文字列変数を扱うための関数には、strcpy, strcat, strlen, strcmpなどがある

**6章**

* strcmpは2つの文字列が等価の場合は0を返すため、if文ではif(strcmp(str1,str2)==0)として使用する
* sqrtは関数ライブラリのためコンパイル時にリンクの指定をする必要があり、リンク指定をしない場合ldでエラーがでて終了する
```bash
# gcc -g -Wall -o ex6-1 ex6-1.c
/tmp/ccF0pvam.o: In function `main':
/root/c-practice/ex06/ex6-1.c:28: undefined reference to `sqrt'
collect2: ld はステータス 1 で終了しました
```
解説
```text
ld がプログラム a.out を作り上げる際に sqrt という 関数がどこにも無かったので, 最後まで実行できなかったというエラーメッセージ。
gcc(ld) は, デフォルトでは 標準 C ライブラリ /usr/lib/libc.a(/usr/lib/libc.so) にある関数しかライブラリをリンクしない。
sqrt は数学関数ライブラリのためこのような事が起こる。標準ライブラリ以外のライブラリにある関数をリンクするにはgccにオプション-lを加えてコンパイルする。
数学関数ライブラリは /usr/lib/libm.a(/usr/lib/libm.so) であり、これをリンクするには次のようにコマンドを打つ。
# gcc <ソース.c> -lm
他のライブラリをリンクする時も同様に -l の後のアルファベットを指定する。
```
以下の通りコンパイル
```bash
# gcc -g -Wall -lm -o ex6-1 ex6-1.c
```
libmがリンクされた
```bash
# ldd ex6-1
        linux-vdso.so.1 =>  (0x00007ffe699f7000)
        libm.so.6 => /lib64/libm.so.6 (0x00007f9902e4e000)
        libc.so.6 => /lib64/libc.so.6 (0x00007f9902aba000)
        /lib64/ld-linux-x86-64.so.2 (0x000056068eef4000)
```
sqrtが呼べて平方根を求められた
```bash
# ./ex6-1 
Enter x, y on pointA: 1 1
Enter x, y on pointB: 2 2
2.000000 1.414214
```
