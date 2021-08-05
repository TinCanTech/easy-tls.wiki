# Quick Start in normal mode
You must setup your Easy-RSA PKI first.
* Required files:
  - CA certificate `pki/ca.crt`
  - Server certificate `pki/server-name.crt`
  - Client certificates `pki/client-name-01.crt`, `pki/client-name-02.crt` etc..
## Start Easy-TLS
* Initialise: `./easytls init-tls`

### Configure your Easy-TLS `custom.group`
The `custom.group` identifies `inline` files and TLS-Crypt-v2 files created in your group. Default: `EASYTLS`
- `./easytls config custom.group Your-Custom-Group`<br>
  Your `custom.group` will be included in all Client TLS-Crypt-V2 keys and all `inline` files.<br>
  Abbreviation: `./easytls cf cg Your-Custom-Group`<br>
  Example `custom.group` is `TinCanTech`

- `./easytls config tmp.dir <temp-dir>`<br>
  Abbreviation: `./easytls cf td /tmp`<br>
  This is only used by Server side verification scripts used with your Openvpn Server.<br>
  Recommanded settings:
  - Linux with `systemd`: `/tmp` (This is the default for Linux)<br>
  - Linux without `systemd`: `/var/tmp/easytls` (You must create this directory)<br>
  - Windows: `C:\Windows\Temp` (This is the default for Windows)

- `./easytls config inline.metadata on|off`<br>
  Abbreviation: `./easytls cf im on|off`<br>
  Add TLS-Crypt-V2 `metadata` to Client `inline` files. Default `on`<br>

- `./easytls config inline.hardware on|off`<br>
  Abbreviation: `./easytls cf ih on|off`<br>
  Add TLS-Crypt-V2 hardware-address to Client `inline` files. Default `off`<br>

### Build and `inline` standard TLS keys:
- Easy-TLS has an inter-active menu to build all TLS keys: `./easytls build`
- Easy-TLS has an inter-active menu to inline all TLS keys: `./easytls inline`
- Easy-TLS has an inter-active menu to remove all TLS keys and inline files: `./easytls remove`

- Build a TLS-Auth key `./easytls build-tls-auth`<br>
  Abbreviation: `./easytls bta`<br>
- Inline a TLS-Auth key `./easytls inline-tls-auth common-name 0|1`<br>
  Abbreviation: `./easytls ita common-name 0|1`<br>
  `common_name` is the name of the Server or Client certificate.<br>
  `0|1` is the `--key-direction` - `0` for Servers and `1` for Clients.<br>

- Build a TLS-Crypt key `./easytls build-tls-crypt`<br>
  Abbreviation: `./easytls btc`<br>
- Inline a TLS-Crypt key `./easytls inline-tls-crypt common-name`<br>
  Abbreviation: `./easytls itc common-name`<br>
  `common_name` is the name of the Server or Client certificate.<br>

  If you are using `--tls-auth` or `--tls-crypt` for your Openvpn server<br>
  then you only need one of these keys.

### Build and `inline` advanced TLS-Crypt-V2 keys:
- Build a **Server** TLS-Crypt-V2 key (Must be done first):
  - `build-tls-crypt-v2-server server-name`<br>
     Abbreviation: `./easytls btcv2s server-name`

- Build multiple Client TLS-Crypt-V2 keys:
  - Build a simple **Client** key:
    - `./easytls build-tls-crypt-v2-client server-name client-name-01`<br>
      Abbreviation: `./easytls btcv2c server-name client-name-01`

  - Build a second simple key for the same Client:
    - `./easytls --subkey-name=key2 build-tls-crypt-v2-client server-name client-name-01`<br>
      Abbreviation: `./easytls -k=key2 btcv2c server-name client-name-01`<br>
      For option `-k|--subkey-name=<NAME>`, <NAME> can be any contiguous word of your choice.<br>
      eg: `home` or `head-office`

  - Build a key with hardware-lockdown for the same Client:
    - `./easytls --subkey-name=hw-lock build-tls-crypt-v2-client server-name client-name-01 AA:AA:AA:AA:AA:AA`<br>
      Abbreviation: `./easytls -k=hw-lock btcv2c server-name client-name-01 AA:AA:AA:AA:AA:AA`<br>
      Replace `AA:AA:AA:AA:AA:AA` with the MAC address of your client ethernet card.<br>
      Each single Client key can be locked to a single or multiple hardware addresses.<br>
      eg. Ethernet and WiFi address: `AA:AA:AA:AA:AA:AA BB:BB:BB:BB:BB:BB`

### Remove `inline` files and TLS keys:
It is not possible to edit any key file **and**, in normal mode, Easy-TLS does not allow editing `inline` files.<br>
If you make a mistake along the way the use `./easytls remove` to delete `inline` and/or key files.

### Configuring Easy-TLS Server side Authentication scripts
Once you have got to this stage you can use `./easytls script` to configure the scripts for use by your server.<br>
The defaults are the best starting point. Then raise or lower your security level to accomodate for your clients.<br>

OpenVPN allows for a Server to use either TLS-AUTH or TLS-Crypt but both can be combined with TLS-Crypt-V2.<br>
So your Server could have either [ TLS-AUTH and TLS-Crypt-V2 ]  or [ TLS-Crypt and TLS-Crypt-V2 ].<br>
Easy-TLS accommodates this feature with the following security settings.<br>

Note:
- Level `0-2` Allow for all types of TLS keys to connect.
- Level `3-5` Only allow TLS-Crypt-V2 keys to connect.

Security levels:
* All type of TLS keys can connect:
```
  [0] Low - Allow all keys to connect, hwaddr verification is not enforced.

  [1] Default - TLS-Crypt-V2 keys with a hwaddr mismatch will be disconnected.
      Do not require clients to push a hwaddr.
      TLS Auth and Crypt-v1 keys can connect.

  [2] Medium - Require all clients to push a hwaddr.
      TLS Auth and Crypt-v1 keys can connect but must push a hwaddr.
```
* Only TLS-Crypt-V2 keys can connect:
```
  [3] Medium-High - Only TLS-Crypt-V2 keys can connect.
      TLS-Crypt-V2 keys without a Hardware-address can still connect.
      Do not require clients to push a hwaddr.
      TLS Auth and Crypt-v1 keys can NOT connect. [Level: 3-5]

  [4] High - Only TLS-Crypt-V2 keys can connect.
      TLS-Crypt-v2 keys without a hwaddr can connect but must push a hwaddr.

  [5] Very High - hwaddr verification is enforced on all clients.
      TLS-Crypt-V2 key must have a hwaddr and client must push a hwaddr.
```
Note: Levels `4 and 5` may not work with some Client apps. (eg: Android)
