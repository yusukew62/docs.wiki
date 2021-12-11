# minidlna

## epelリポジトリインストール

epelリポジトリインストール
```bash
# yum install epel-release
```

## nux-dextopリポジトリインストール

nux-dextopリポジトリインストール
```
# rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm
```

インストールファイルを確認
```bash
# rpm -qs nux-dextop-release
通常          /etc/pki/rpm-gpg
通常          /etc/pki/rpm-gpg/RPM-GPG-KEY-nux.ro
通常          /etc/yum.repos.d
通常          /etc/yum.repos.d/nux-dextop.repo
```

## minidlnaパッケージインストール

minidlnaパッケージ確認
```
# yum info minidlna
読み込んだプラグイン:fastestmirror
Loading mirror speeds from cached hostfile
 * base: ftp.iij.ad.jp
 * epel: ftp.riken.jp
 * extras: ftp.iij.ad.jp
 * nux-dextop: mirror.li.nux.ro
 * updates: ftp.iij.ad.jp
利用可能なパッケージ
名前                : minidlna
アーキテクチャー    : x86_64
バージョン          : 1.1.6
リリース            : 1.el7.nux
容量                : 160 k
リポジトリー        : nux-dextop/x86_64
要約                : Lightweight DLNA/UPnP-AV server targeted at embedded systems
URL                 : http://sourceforge.net/projects/minidlna/
ライセンス          : GPLv2
説明                : MiniDLNA (aka ReadyDLNA) is server software with the aim of being
                    : fully compliant with DLNA/UPnP-AV clients.
                    :
                    : The minidlna daemon serves media files (music, pictures, and
                    : video) to clients on your network.  Example clients include
                    : applications such as Totem and XBMC, and devices such as portable
                    : media players, smartphones, and televisions.
```

minidlnaパッケージインストール
```bash
# yum install minidlna
```

インストールファイル確認
```
# rpm -qs minidlna
通常          /etc/minidlna.conf
通常          /run/minidlna
通常          /usr/lib/systemd/system/minidlna.service
通常          /usr/lib/tmpfiles.d/minidlna.conf
通常          /usr/sbin/minidlnad
通常          /usr/share/doc/minidlna-1.1.6
通常          /usr/share/doc/minidlna-1.1.6/AUTHORS
通常          /usr/share/doc/minidlna-1.1.6/COPYING
通常          /usr/share/doc/minidlna-1.1.6/LICENCE.miniupnpd
通常          /usr/share/doc/minidlna-1.1.6/NEWS
通常          /usr/share/doc/minidlna-1.1.6/README
通常          /usr/share/doc/minidlna-1.1.6/TODO
通常          /usr/share/locale/da/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/de/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/es/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/fr/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/it/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/ja/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/ko/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/nb/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/nl/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/pl/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/ru/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/sl/LC_MESSAGES/minidlna.mo
通常          /usr/share/locale/sv/LC_MESSAGES/minidlna.mo
通常          /usr/share/man/man5/minidlna.conf.5.gz
通常          /usr/share/man/man8/minidlnad.8.gz
通常          /var/cache/minidlna
通常          /var/log/minidlna
```

