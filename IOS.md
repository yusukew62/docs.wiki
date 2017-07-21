# IOS

## 1.ネットワークデバイスの管理とセキュリティ

### 1-1.パスワードによる管理アクセスの保護


## 2.その他

### 2-1.割り込みメッセージのコマンド再表示

```text
RT1(config)#line console 0
RT1(config-line)#logging synchronous
```

### 2-2.インターフェイス説明文

```text
RT1(config-if)#description Home Network
RT1(config-if)#do show interface fastethernet 0 | include Description
  Description: Home Network
```

## 参考

### Catalyst

#### ユーザEXECモードコマンド

```
SW1>?
Exec commands:
  access-enable    Create a temporary Access-List entry
  clear            Reset functions
  connect          Open a terminal connection
  disable          Turn off privileged commands
  disconnect       Disconnect an existing network connection
  enable           Turn on privileged commands
  exit             Exit from the EXEC
  help             Description of the interactive help system
  lock             Lock the terminal
  login            Log in as a particular user
  logout           Exit from the EXEC
  name-connection  Name an existing network connection
  ping             Send echo messages
  rcommand         Run command on remote switch
  resume           Resume an active network connection
  set              Set system parameter (not config)
  show             Show running system information
  systat           Display information about terminal lines
  telnet           Open a telnet connection
  terminal         Set terminal line parameters
  traceroute       Trace route to destination
  tunnel           Open a tunnel connection
  where            List active connections
```

#### 特権EXECモードコマンド

```
SW1#?
Exec commands:
  access-enable    Create a temporary Access-List entry
  access-template  Create a temporary Access-List entry
  archive          manage archive files
  cd               Change current directory
  clear            Reset functions
  clock            Manage the system clock
  cns              CNS agents
  configure        Enter configuration mode
  connect          Open a terminal connection
  copy             Copy from one file to another
  debug            Debugging functions (see also 'undebug')
  delete           Delete a file
  dir              List files on a filesystem
  disable          Turn off privileged commands
  disconnect       Disconnect an existing network connection
  dot1x            Dot1x Exec Commands
  enable           Turn on privileged commands
  erase            Erase a filesystem
  exit             Exit from the EXEC
  format           Format a filesystem
  fsck             Fsck a filesystem
  help             Description of the interactive help system
  lock             Lock the terminal
  login            Log in as a particular user
  logout           Exit from the EXEC
  mkdir            Create new directory
  more             Display the contents of a file
  name-connection  Name an existing network connection
  no               Disable debugging functions
  ping             Send echo messages
  pwd              Display current working directory
  rcommand         Run command on remote switch
  reload           Halt and perform a cold restart
  rename           Rename a file
  resume           Resume an active network connection
  rmdir            Remove existing directory
  rsh              Execute a remote command
  rtr              RTR Exec Configuration
  send             Send a message to other tty lines
  set              Set system parameter (not config)
  setup            Run the SETUP command facility
  show             Show running system information
  systat           Display information about terminal lines
  telnet           Open a telnet connection
  terminal         Set terminal line parameters
  test             Test subsystems, memory, and interfaces
  traceroute       Trace route to destination
  tunnel           Open a tunnel connection
  udld             UDLD protocol commands
  undebug          Disable debugging functions (see also 'debug')
  verify           Verify a file
  vlan             Configure VLAN parameters
  vmps             VMPS actions
  vtp              Configure global VTP state
  where            List active connections
  write            Write running configuration to memory, network, or terminal
```

#### ユーザEXECモードと特権EXECモードの差分

```diff
--- user_exec   2017-07-01 15:07:15.853718262 +0900
+++ admin_exec  2017-07-01 15:08:03.533719952 +0900
@@ -1,25 +1,58 @@
-SW1>?
+SW1#?
 Exec commands:
   access-enable    Create a temporary Access-List entry
+  access-template  Create a temporary Access-List entry
+  archive          manage archive files
+  cd               Change current directory
   clear            Reset functions
+  clock            Manage the system clock
+  cns              CNS agents
+  configure        Enter configuration mode
   connect          Open a terminal connection
+  copy             Copy from one file to another
+  debug            Debugging functions (see also 'undebug')
+  delete           Delete a file
+  dir              List files on a filesystem
   disable          Turn off privileged commands
   disconnect       Disconnect an existing network connection
+  dot1x            Dot1x Exec Commands
   enable           Turn on privileged commands
+  erase            Erase a filesystem
   exit             Exit from the EXEC
+  format           Format a filesystem
+  fsck             Fsck a filesystem
   help             Description of the interactive help system
   lock             Lock the terminal
   login            Log in as a particular user
   logout           Exit from the EXEC
+  mkdir            Create new directory
+  more             Display the contents of a file
   name-connection  Name an existing network connection
+  no               Disable debugging functions
   ping             Send echo messages
+  pwd              Display current working directory
   rcommand         Run command on remote switch
+  reload           Halt and perform a cold restart
+  rename           Rename a file
   resume           Resume an active network connection
+  rmdir            Remove existing directory
+  rsh              Execute a remote command
+  rtr              RTR Exec Configuration
+  send             Send a message to other tty lines
   set              Set system parameter (not config)
+  setup            Run the SETUP command facility
   show             Show running system information
   systat           Display information about terminal lines
   telnet           Open a telnet connection
   terminal         Set terminal line parameters
+  test             Test subsystems, memory, and interfaces
   traceroute       Trace route to destination
   tunnel           Open a tunnel connection
+  udld             UDLD protocol commands
+  undebug          Disable debugging functions (see also 'debug')
+  verify           Verify a file
+  vlan             Configure VLAN parameters
+  vmps             VMPS actions
+  vtp              Configure global VTP state
   where            List active connections
+  write            Write running configuration to memory, network, or terminal
```