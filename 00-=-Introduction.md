Easy-TLS script does **not** require `root` access to your system.
- `easytls` - For building your TLS environment.<br>

Easy-TLS Server-side verification scripts **do** need `root` access to your system because they run under Openvpn:
- `easytls-cryptv2-verify.sh` - TLS-Crypt-V2 key verification and access tool.
- `easytls-verify.sh` - TLS component verification and access tool.
- `easytls-client-connect.sh` - High level hardware-address verification and access tool.

Easy-TLS is intended to:
* Generate OpenVPN specific TLS keys
* Generate OpenVPN specific `.inline` files, which include:
  * OpenVPN specific TLS keys and required settings
  * Easy-RSA generated x509 Public Key Infra-structure
* Marshal requirements to maintain valid `.inline` status

## Minimum requirements:
* Openvpn 2.5
* Easy-RSA 3.0.7

Supports all "popular" OS:
* Minimum requirement: All code must be compatible with EasyRSA3 for Windows.

## Installation:
* Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) and [**`easytls-openssl.cnf`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-openssl.cnf) to your `easyrsa3` working directory.<br>
* Windows users must start Easy-RSA using `EasyRSA-Start.bat` to start the shell<br>
  and then use `./easytls` in the same way you would use `./easyrsa`.

### Full Installation:
Also download the following scripts:
- [**`easytls-cryptv2-verify.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.sh)
- [**`easytls-verify.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-verify.sh)
- [**`easytls-client-connect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-connect.sh)

## Howto and wiki:
* https://github.com/TinCanTech/easy-tls/blob/master/EasyTLS-Howto-ii.md
* https://github.com/TinCanTech/easy-tls/wiki

## Usage:
* Start like this:
  `./easytls init-tls`<br>
  `./easytls selfsign` (Specify `init-tls no-ca` to use self-signed certificates)<br>
  `./easytls build`<br>
  `./easytls inline`<br>
  `./easytls remove`<br>
  `./easytls scripts`<br>
  `./easytls help`<br>
  `./easytls help <command>` - Show specific help for `<command>`<br>
  `./easytls help options` - Show options help<br>
  `./easytls help abb` - Show abbreviations<br>
  `./easytls help config` - Show configuration elements<br>
