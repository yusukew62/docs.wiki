# Sublime Text

## プロジェクト管理

squidのソースコードを元に説明  
Project -> Save Project As ... -> ex) mySquidProject  
Project -> Edit Project -> 編集し保存

### フォルダで制限

squidのsrc/httpのみで作業をする場合  

```text
{
	"folders":
	[
		{
			"path": "C:\\Users\\Yusuke\\Desktop\\squid-3.5.26\\src\\http",
		},
	]
}
```

### 拡張子で制限

squidのsrc/httpかつ拡張子を.ccと.hのみで作業する場合  

```text
{
	"folders":
	[
		{
			"path": "C:\\Users\\Yusuke\\Desktop\\squid-3.5.26\\src\\http",
			"file_include_patterns": ["*.cc", "*.h"],
		},
	]
}
```

## スニペット

### スニペットの新規作成

Tools -> Developer -> New Snippet...  

```text
<snippet>
	<content><![CDATA[
	echo "Hi, ${1:yusukew62}";
]]></content>
	<!-- Optional: Set a tabTrigger to define how to trigger the snippet -->
	<tabTrigger>hello</tabTrigger>
	<!-- Optional: Set a scope to limit where the snippet will trigger -->
	<!-- <scope>source.python</scope> -->
</snippet>
```

以下の場所に保存、ファイルの拡張子は"sublime-snippet"としなければsnippetと解釈されない  

```text
C:\Users\Yusuke\AppData\Roaming\Sublime Text 3\Packages\User\hello.sublime-snippet  
```

新規タブを開き"hello"と入力後、Ctrl+Tabを入力し、作成したスニペットが表示されることを確認
```text
	echo "Hi, yusukew62";
```

## ビルド

### ビルド作成

Tools -> Build System -> New Build System...

```text
{
	"cmd": ["php", "$file"]
}
```

以下の場所に保存、ファイルの拡張子は"sublime-build"としなければbuildと解釈されない  

```text
C:\Users\Yusuke\AppData\Roaming\Sublime Text 3\Packages\User\php.sublime-build
```

Tools -> Build System -> 先ほど作成したphpがあることを確認して選択  
Tools -> Build System -> Build を押下して実行されることを確認


## パッケージ

### PackageControlの導入

* [PackageControlのインストール](https://packagecontrol.io/installation)

View -> Show Console -> コンソールに上記サイトのPythonコードをコピー＆ペースト -> エンターで実行