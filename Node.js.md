## 環境構築

nvmのインストール

```bash
# git clone https://github.com/creationix/nvm.git ~/.nvm
```

設定反映

```bash
# source ~/.nvm/nvm.sh
```

利用できるnode.jsのバージョンを確認

```bash
# nvm ls-remote
```

バージョンを指定してnode.jsをインストール

```bash
# nvm install v6.9.4
```

現在使われているバージョンを確認

```bash
# nvm ls
         v6.9.4
->       v7.4.0
         system
default -> v6.9.4
node -> stable (-> v7.4.0) (default)
stable -> 7.4 (-> v7.4.0) (default)
iojs -> N/A (default)
lts/* -> lts/boron (-> v6.9.4)
lts/argon -> v4.7.2 (-> N/A)
lts/boron -> v6.9.4
```

nvm useでバージョンの切り替え

```bash
# nvm use v6.9.4
Now using node v6.9.4 (npm v3.10.10)
```

.nvmrcからバージョンを読み込んで切り替え

```bash
# node -v
v6.9.4
# echo "v7.4.0" > .nvmrc
# cat .nvmrc
v7.4.0
# nvm run -v
Found '/Users/wmba13/Nodejs/nvmtest/.nvmrc' with version <v7.4.0>
Running node v7.4.0 (npm v4.0.5)
v7.4.0
```