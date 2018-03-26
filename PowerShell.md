# PowerShell

## 参考リンク

* [Microsoft - PowerShell Documentation](https://docs.microsoft.com/ja-jp/powershell/)
* [Microsoft - PowerShell Scripting](https://docs.microsoft.com/ja-jp/powershell/scripting/powershell-scripting?view=powershell-6)
* [GitHub - PowerShell](https://github.com/PowerShell/PowerShell#get-powershell)
* [GitHub - Lerning-PowerShell](https://github.com/PowerShell/PowerShell/tree/master/docs/learning-powershell)
* [GitHub - PowerShell Beginner’s Guide](https://github.com/PowerShell/PowerShell/blob/master/docs/learning-powershell/powershell-beginners-guide.md)

## 1.基本操作

**オブジェクト・変数**

```powershell
PS C:\Users\Yusuke> $i = 123

PS C:\Users\Yusuke> $i
123
```

**オブジェクトのメンバー確認**

```powershell
PS C:\Users\Yusuke> $i | Get-Member


   TypeName: System.Int32

Name        MemberType Definition                                                                                           
----        ---------- ----------                                                                                           
CompareTo   Method     int CompareTo(System.Object value), int CompareTo(int value), int IComparable.CompareTo(System.Obj...
Equals      Method     bool Equals(System.Object obj), bool Equals(int obj), bool IEquatable[int].Equals(int other)         
GetHashCode Method     int GetHashCode()                                                                                    
GetType     Method     type GetType()                                                                                       
（省略）
```

**オブジェクトのプロパティ・メソッド操作**

```powershell
PS C:\Users\Yusuke> $i.GetType().FullName
System.Int32

PS C:\Users\Yusuke> $i.CompareTo(123)
0
```

**配列**

```powershell
PS C:\Users\Yusuke> @(1,2,3)
1
2
3

PS C:\Users\Yusuke> $array = @(1, 2, 3)

PS C:\Users\Yusuke> $array
1
2
3
```

**ハッシュ**

```powershell
PS C:\Users\Yusuke> @{ Name = "Yusuke"; Account = "yusukew62"; Address = "Tokorozawa"; }

Name                           Value                                                                                        
----                           -----                                                                                        
Account                        yusukew62                                                                                    
Name                           Yusuke                                                                                       
Address                        Tokorozawa                                                                                   



PS C:\Users\Yusuke> $hash = @{ Name = "Yusuke"; Account = "yusukew62"; Address = "Tokorozawa"; }

PS C:\Users\Yusuke> $hash

Name                           Value                                                                                        
----                           -----                                                                                        
Account                        yusukew62                                                                                    
Name                           Yusuke                                                                                       
Address                        Tokorozawa    
```

**if/elseif/else**

```powershell
PS C:\Users\Yusuke> $grade = 85

PS C:\Users\Yusuke> 
if ($grade -ge 90) { "Grade: A" } 
elseif ($grade -ge 65) {"Grade: B" }
else { "Grade: C " }
Grade: B
```

**for**

```powershell
PS C:\Users\Yusuke> 
for ($i = 0; $i -lt 5; $i++) {
  Write-Output $i
}
0
1
2
3
4
```

**foreach**

foreachもしくは%指定可能
```powershell
PS C:\Users\Yusuke> 
foreach ($i in 0..4) {
  Write-Output $i
}
0
1
2
3
4
```

**while**

```powershell
PS C:\Users\Yusuke> 
$i = 0
while ($i -lt 5) {
  Write-Output $i
  $i++
}
0
1
2
3
4
```

**do**

```powershell
PS C:\Users\Yusuke> 
$i = 0
do {
  Write-Output $i
  $i++
} while ($i -lt 5)
0
1
2
3
4
```

**switch**

```powershell
PS C:\Users\Yusuke> 
$myos = "Win"
switch ($myos) {
  "MacOS" { $os = "MacOS"}
  "Win" { $os = "Win" }
  Default { $os = "Other" }
}
Write-Output $os
Win

PS C:\Users\Yusuke> 
$myos = "Linux"
switch ($myos) {
  "MacOS" { $os = "MacOS"}
  "Win" { $os = "Win" }
  Default { $os = "Other" }
}
Write-Output $os
Other
```

**function**

```powershell
PS C:\Users\Yusuke> 
function Sqrt([int]$Value) {
  Write-Output "${Value}の平方根"
  return [Math]::Sqrt($Value)
}

PS C:\Users\Yusuke> Sqrt
0の平方根
0

PS C:\Users\Yusuke> Sqrt 1
1の平方根
1

PS C:\Users\Yusuke> Sqrt 2
2の平方根
1.4142135623731
```

functionの戻り値と型タイプ

```powershell
PS C:\Users\Yusuke> $result = Sqrt 3

PS C:\Users\Yusuke> $result.Count
2

PS C:\Users\Yusuke> $result[0]
3の平方根

PS C:\Users\Yusuke> $result[0].GetType().FullName
System.String

PS C:\Users\Yusuke> $result[1]
1.73205080756888

PS C:\Users\Yusuke> $result[1].GetType().FullName
System.Double

PS C:\Users\Yusuke> $result[2]

PS C:\Users\Yusuke> 
```

**高度な関数**

高度な関数のパラメータは[about_Functions_Advanced_Parameters](https://technet.microsoft.com/ja-jp/library/hh847743.aspx)を参照

```powershell
PS C:\Users\Yusuke> 
function test-func {
    [CmdletBinding()]
    param($name, $age, $addr)
    $PSCmdlet.MyInvocation.BoundParameters
}

PS C:\Users\Yusuke> test-func -name "yusuke" -age 30 -addr "Tokorozawa"

Key  Value     
---  -----     
name yusuke    
age  30        
addr Tokorozawa
```

**フィルター**

whereもしくは?指定も可能
```powershell
PS C:\Users\Yusuke> Write-Output "Hello" | Where-Object { $_ -eq "Hello" }
Hello

PS C:\Users\Yusuke> Write-Output "Hello" | Where-Object { $_ -eq "Bello" }
```

**try/catch**

```powershell
PS C:\Users\Yusuke> 
try {
  10 / 1
} catch {
  Write-Output "Catch"
}
10

PS C:\Users\Yusuke> 
try {
  10 / 0
} catch {
  Write-Output "Catch"
}
Catch
```
**class**

classの作成

```powershell
PS C:\Users\Yusuke> 
class Sample {
  [string] $name
  [int] $age
  [string] $address

  [void]SetMyInfo([string]$name, [int]$age, [string]$address) {
      $this.name = $name
      $this.age = $age
      $this.address = $address
  }

  [string]GetMyInfo() {
      return ("Name: {0}, Age: {1}, Address: {2}" -f $this.name, $this.age, $this.address)
  }
}
```

classのインスタンス化

```powershell
PS C:\Users\Yusuke> $obj = New-Object Sample

もしくは

PS C:\Users\Yusuke> $obj = [Sample]::new()
```

メソッド実行、オブジェクトの確認

```powershell
PS C:\Users\Yusuke> $obj.SetMyInfo("yusukew62", 30, "Tokorozawa")

PS C:\Users\Yusuke> $obj.GetMyInfo()
Name: yusukew62, Age: 30, Address: Tokorozawa

PS C:\Users\Yusuke> $obj

name      age address   
----      --- -------   
yusukew62  30 Tokorozawa
```

## 2.コマンドレット

**コマンドレットの検索**

```powershell
PS C:\Users\Yusuke> Get-Command Get-MsolUser*

CommandType     Name                                               Version    Source                             
-----------     ----                                               -------    ------                             
Cmdlet          Get-MsolUser                                       1.1.166.0  MSOnline                           
Cmdlet          Get-MsolUserByStrongAuthentication                 1.1.166.0  MSOnline                           
Cmdlet          Get-MsolUserRole                                   1.1.166.0  MSOnline   
```

**コマンドレットのヘルプ表示**

```powershell
PS C:\Users\Yusuke> Get-Help Get-Content
```

**エイリアス表示**

```powershell
PS C:\Users\Yusuke> Get-Alias

CommandType     Name                                               Version    Source                             
-----------     ----                                               -------    ------                             
Alias           % -> ForEach-Object                                                                              
Alias           ? -> Where-Object                                                                                
Alias           ac -> Add-Content                                                                                
Alias           asnp -> Add-PSSnapin                                                                             
Alias           cat -> Get-Content                                                                               
Alias           cd -> Set-Location 
（省略）
```

**オブジェクトのメンバー情報表示**

```powershell
PS C:\Users\Yusuke> Get-ChildItem | Get-Member


   TypeName: System.IO.DirectoryInfo

Name                      MemberType     Definition                                                              
----                      ----------     ----------                                                              
LinkType                  CodeProperty   System.String LinkType{get=GetLinkType;}                                
Mode                      CodeProperty   System.String Mode{get=Mode;}                                           
Target                    CodeProperty   System.Collections.Generic.IEnumerable`1[[System.String, mscorlib, Ve...
（省略）                              
```

**オブジェクトからデータ抽出**

Where-Object(where)を使う

```powershell
PS C:\Users\Yusuke> Get-ChildItem | where { $_.Name -like "D*" }


    Directory: C:\Users\Yusuke


Mode                LastWriteTime         Length Name                                                            
----                -------------         ------ ----                                                            
d-r---       2018/03/25      8:55                Desktop                                                         
d-r---       2018/03/21     13:17                Documents                                                       
d-r---       2018/03/24      0:26                Downloads                                                       
d-r---       2018/03/21     15:14                Dropbox      
```

**ファイルやオブジェクトの中身の検索**

Select-String(sls)を使う

```powershell
PS C:\Users\Yusuke> Get-Content .\.gitconfig | sls "name"

	name = yusukew62
```

**反復処理**

```powershell
PS C:\Users\Yusuke> Get-Content .\.bash_history | foreach { $_.ToUpper() }
GIT LOG
GIT STATUS
（省略）
```

**オブジェクトの特定のプロパティを表示**

```powershell
PS C:\Users\Yusuke> Get-ChildItem | select Mode, Name

Mode   Name         
----   ----         
d----- .VirtualBox  
d-r--- Contacts     
d-r--- Desktop      
（省略）
```

存在しないプロパティを指定

```powershell
PS C:\Users\Yusuke> Get-ChildItem | select Mode, Name, Hoge

Mode   Name          Hoge
----   ----          ----
d----- .VirtualBox       
d-r--- Contacts          
d-r--- Desktop           
```

**オブジェクトパイプライン**

powershellはunix/linuxのshellと異なりオブジェクトをパイプする

```powershell
PS C:\WINDOWS\system32> @(1, 2, @(3, 4), 5) | foreach { "$($_.GetType()): $_" }
int: 1
int: 2
System.Object[]: 3 4
int: 5
```

**begin/process/end**

```powershell
PS C:\WINDOWS\system32> 
function test-func {
  begin {
    echo "begin"
  }
  process {
    echo "process"
  }
  end {
    echo "end"
  }
}

PS C:\WINDOWS\system32> test-func
begin
process
end

PS C:\WINDOWS\system32> 1..3 | test-func
begin
process
process
process
end

PS C:\WINDOWS\system32> 1..3 | test-func | test-func
begin
process
process
process
process
process
end

PS C:\WINDOWS\system32> 1..3 | foreach { test-func }
begin
process
end
begin
process
end
begin
process
end
```

## 3.モジュール

* [Pester](https://github.com/pester/Pester): Powershell用テストフレームワーク

## 4.参考

* [Slideshare - オープンソースになったPowershellを学ぼう](https://www.slideshare.net/stknohg/powershell-77893763)