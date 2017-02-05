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

## RPMパッケージ作成

### tarボールから作成する場合

**tarボールにspecファイルが含まれている場合**  
特に問題なければ以下で一発成功する
```bash
# rpmbuild -ta xxxx.tar.gz
```
エラーがrpmバージョンによる場合は一度tarボールを解凍し、specファイルを修正してから試す  
例）Licenseのタグ名変更（rpm3まで Copyright, rpm4以降 License)
```bash
# rpmbuild -ta --clean bind-9.11.0-P2.tar.gz
エラー: 21 行目: 不明なタグ: Copyright: distributable
# tar zxf bind-9.11.0-P2.tar.gz
# ls -ld bind-9.11.0-P2
drwxr-xr-x. 12 10292 9901 4096 12月 12 12:40 2016 bind-9.11.0-P2
```
rpmbuildツリーの確認
```bash
# tree rpmbuild/
rpmbuild/
├── BUILD
├── BUILDROOT
├── RPMS
├── SOURCES
├── SPECS
└── SRPMS
```
以下オプションより選択する
```text
  -tp                           <tarball> から %prep
                                (ソース展開とパッチ適用)まで実行

  -tc                           <tarball> から %build (%prep
                                とコンパイル) まで実行

  -ti                           <tarball> から %install (%prep, %build,
                                インストール) まで実行

  -ta                           <tarball>
                                を元に、バイナリ/ソースパッケージを作成

  -tb                           <tarball>
                                を元に、バイナリパッケージのみを作成

  -ts                           <tarball>
                                を元に、ソースパッケージのみを作成
```
tarボールからrpmファイルの作成
```bash
# rpmbuild -ta --clean bind-9.11.0-P2.tar.gz
```
rpmビルドツリーの確認
```bash
# tree rpmbuild/
rpmbuild/
├── BUILD
├── BUILDROOT
├── RPMS
│   └── x86_64
│       ├── idnkit-1.0-rc1.x86_64.rpm
│       ├── idnkit-debuginfo-1.0-rc1.x86_64.rpm
│       └── idnkit-devel-1.0-rc1.x86_64.rpm
├── SOURCES
├── SPECS
└── SRPMS
    └── idnkit-1.0-rc1.src.rpm

7 directories, 4 files
```

### ソースRPMから作成する場合

以下オプションを用いて実行する
```text
  --rebuild                     <source package>
                                を元にバイナリパッケージを作成
```
rpmビルドツリーの確認
```bash
# tree rpmbuild/
rpmbuild/
├── BUILD
├── BUILDROOT
├── RPMS
├── SOURCES
├── SPECS
└── SRPMS
    └── idnkit-1.0-rc1.src.rpm

6 directories, 1 file
```
ソースRPMからrpmファイルの作成
```bash
# rpmbuild --rebuild --clean rpmbuild/SRPMS/idnkit-1.0-rc1.src.rpm
```
rpmビルドツリーの確認
```bash
# tree rpmbuild/
rpmbuild/
├── BUILD
├── BUILDROOT
├── RPMS
│   └── x86_64
│       ├── idnkit-1.0-rc1.x86_64.rpm
│       ├── idnkit-debuginfo-1.0-rc1.x86_64.rpm
│       └── idnkit-devel-1.0-rc1.x86_64.rpm
├── SOURCES
├── SPECS
└── SRPMS
    └── idnkit-1.0-rc1.src.rpm

7 directories, 4 files
```