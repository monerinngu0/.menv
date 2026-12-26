Enable-NetFirewallRule -DisplayName "menv8000"
mserver --root ~/music


### IPアドレスが変わった時
$lanIp = (Get-NetIPAddress -InterfaceAlias "Wi-Fi" -AddressFamily IPv4 |
    Select-Object -First 1).IPAddress

### 確認
netsh interface portproxy show all

### 削除
netsh interface portproxy delete v4tov4 listenaddress=192.168.10.[15] listenport=8000

### 追加更新
netsh interface portproxy add v4tov4 listenaddress=$lanIp listenport=8000 connectaddress=127.0.0.1 connectport=8000

"http://${lanIp}:8000/song/"

$lanIp

# 終了時
Disable-NetFirewallRule -DisplayName "menv8000"

## 1. Windowsのportproxyを追加する

管理者権限のPowerShellで実行する。

```powershell
netsh interface portproxy add v4tov4 listenaddress=192.168.10.6 listenport=8000 connectaddress=127.0.0.1 connectport=8000
```

この設定は次の転送を行う。

```text
192.168.10.6:8000
  ↓
127.0.0.1:8000
```

### portproxyを確認

```powershell
netsh interface portproxy show all
```

正常例：

```text
Listen on ipv4:             Connect to ipv4:

Address         Port        Address         Port
--------------- ----------  --------------- ----------
192.168.10.6    8000        127.0.0.1       8000
```

### portproxyを削除

```powershell
netsh interface portproxy delete v4tov4 listenaddress=192.168.10.6 listenport=8000
```

## 2. WindowsファイアウォールでTCP 8000番を許可する

管理者権限のPowerShellで実行する。

### ルールを追加

LAN内の `192.168.10.0/24` からのみ許可する設定：

```powershell
netsh advfirewall firewall add rule name="menv8000" dir=in action=allow protocol=TCP localport=8000 profile=private remoteip=192.168.10.0/24
```

切り分けのため、接続元を一時的に制限しない場合：

```powershell
netsh advfirewall firewall add rule name="menv8000" dir=in action=allow protocol=TCP localport=8000 profile=any remoteip=any
```

### ルールを確認

```powershell
netsh advfirewall firewall show rule name="menv8000"
```

正常例：

```text
Enabled:        Yes
Direction:      In
Protocol:       TCP
LocalPort:      8000
Action:         Allow
```

### 接続元を変更

すべての接続元を許可：

```powershell
netsh advfirewall firewall set rule name="menv8000" new remoteip=any
```

家庭内LANのみに制限：

```powershell
netsh advfirewall firewall set rule name="menv8000" new remoteip=192.168.10.0/24 profile=private
```

### ルールを削除

```powershell
netsh advfirewall firewall delete rule name="menv8000"
```

## 3. DHCPによるWindowsのIPアドレス変更に対応する

特定のLAN IPに依存しないようにするには、portproxyの待ち受けアドレスを `0.0.0.0` に変更する。管理者権限のPowerShellで実行する。

```powershell
netsh interface portproxy show all
# 既存の設定を削除（192.168.10.3 は登録済みの待ち受けIPに置き換える）
netsh interface portproxy delete v4tov4 listenaddress=192.168.10.3 listenport=8000
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=8000 connectaddress=127.0.0.1 connectport=8000
netsh interface portproxy show all
```

`0.0.0.0` はすべてのIPv4インターフェースでの待ち受けを意味する。Firewallは上記のPrivateプロファイル・LAN内限定のルールを維持する。mserverには認証なしのファイル操作APIがあるため、インターネットに公開しないこと。

WSLで `mserver` を起動した状態で、PowerShellから確認する。

```powershell
curl.exe http://127.0.0.1:8000/ping
$lanIp = (Get-NetIPAddress -InterfaceAlias 'Wi-Fi' -AddressFamily IPv4 | Select-Object -First 1).IPAddress
curl.exe "http://${lanIp}:8000/ping"
```

両方で `ok: true` が返れば、同じLAN内の端末から `http://<WindowsのLAN IP>:8000/song/` にアクセスできるか確認する。portproxyとFirewallの設定は通常再起動後も維持され、同じサブネット内でIPが変わった場合は接続先URLだけ更新すればよい。

ただし、`0.0.0.0:8000` がWSLのlocalhost転送と競合する場合がある。接続に失敗したらワイルドカードの設定を削除し、現在のLAN IPを指定する方法に戻す。

```powershell
netsh interface portproxy delete v4tov4 listenaddress=0.0.0.0 listenport=8000
netsh interface portproxy add v4tov4 listenaddress=$lanIp listenport=8000 connectaddress=127.0.0.1 connectport=8000
```
