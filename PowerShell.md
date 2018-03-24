# PowerShell

## Link

* [PowerShell](https://docs.microsoft.com/ja-jp/powershell/scripting/powershell-scripting?view=powershell-6)
* [GitHub - PowerShell](https://github.com/PowerShell/PowerShell#get-powershell)
* [GitHub - Lerning-PowerShell](https://github.com/PowerShell/PowerShell/tree/master/docs/learning-powershell)
* [GitHub - PowerShell Beginner’s Guide](https://github.com/PowerShell/PowerShell/blob/master/docs/learning-powershell/powershell-beginners-guide.md)

## 基本操作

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