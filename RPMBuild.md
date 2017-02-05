# RPMBuild

## 環境構築

[CentOS6x](https://github.com/yusukew62/docs/wiki/CentOS6x)を参照

## コマンド

ソースRPMのダウンロード
```bash
# yumdownloader --source bind
# ls -l bind-*src*
-rw-r--r--. 1 root root 8849624  1月 17 22:13 2017 bind-9.8.2-0.47.rc1.el6_8.4.src.rpm
```

ソースRPMからcpio形式に戻してファイルを取り出す
```bash
# rpm2cpio bind-9.8.2-0.47.rc1.el6_8.4.src.rpm > bind-9.8.2-0.47.cpio
# file bind-9.8.2-0.47.cpio
bind-9.8.2-0.47.cpio: ASCII cpio archive (SVR4 with no CRC)
```

ソースRPMからspecファイルだけ取り出す
```bash
# rpm2cpio bind-9.8.2-0.47.rc1.el6_8.4.src.rpm | cpio -i "*.spec"
18701 blocks
# file bind.spec
bind.spec: UTF-8 Unicode English text
```