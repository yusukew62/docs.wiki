# Yum

## 手順

### 1. 自作Yumリポジトリ作成手順

### 2. GitHubに自作Yumリポジトリを公開する方法

#### 1. createrepoのインストール

```shell-session
# yum install createrepo
```

#### 2. GitHub上にリポジトリの作成

```
GitHub上にリポジトリを作成する
```

#### 3. yumリポジトリ用ディレクトリの作成

```shell-session
# git clone <作成したリポジトリのURL>
```

#### 4. yumリポジトリの作成

ここでは rpm.repo がリポジトリ名とする

```shell-session
# mkdir -p rpm.repo/el6/
# cp -p *rpm rpm.repo/el6/
# createrepo rpm.repo/el6/
# git push origin master
```

##### 5. repoファイル作成

```shell-session
# vi /etc/yum.repos.d/<リポジトリ名(任意)>.repo
```

以下とした

```bash
[<リポジトリID任意)]
name=リポジトリ名(任意)
baseurl=https://github.com/<GitHubアカウント名>/rpm.repo/raw/master/el6/
enabled=1
gpgcheck=0
```

#### 6. 動作確認

```shell-session
# yum clean all
# yum repolist
```

以下を確認

* 作成したリポジトリID、リポジトリ名が表示されること  
* 状態にリポジトリに含めたRPMパッケージ数が表示されること

## 参考

* [GitHubに自作yumリポジトリを公開する方法](http://qiita.com/yusukew62/items/ceacdbed4ef4a91d275d)