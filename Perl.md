## perlbrew のインストール

libyaml のインストール
```bash
# yum install libyaml
```
perl-YAML のインストール
```bash
# yum install perl-YAML-*
```
perlbrew のインストール
```bash
# curl -L http://install.perlbrew.pl | bash
```
perlbrew のパス設定
```bash
# source ~/perl5/perlbrew/etc/bashrc
```

perlbrew の設定
perlbrew の初期化
```bash
# perlbrew init
```
Perl の指定バージョンのインストール
```bash
# perlbrew install perl-5.22.0
```
Perl のバージョン変更
```bash
# perlbrew switch perl-5.22.0
```