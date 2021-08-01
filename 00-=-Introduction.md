# Welcome to the Easy-TLS wiki!

This script is intended to:
* Generate OpenVPN specific TLS keys
* Generate OpenVPN specific `.inline` files, which include:
  * OpenVPN specific TLS keys and required settings
  * An Easy-RSA generated x509 Public Key Infra-structure
* Marshal requirements to maintain valid `.inline` status

## Minimum requirements:
* Openvpn 2.5
* Easy-RSA 3.0.7

Supports all "popular" OS:
* Minimum requirement: All code must be compatible with EasyRSA3 for Windows.

## Installation:
* Simply copy the `easytls` script to your `easyrsa3` working directory.<br>
* Windows users must start Easy-RSA using `EasyRSA-Start.bat` to start the shell<br>
  and then use `./easytls` in the same way you would use `./easyrsa`.
* If you have installed Easy-RSA from an official install package then you can <br>
  use `git` to `clone` Easy-TLS directly into your Easy-RSA installation.<br>
  **NOTICE**: While this is useful for testing, once Easy-TLS has been officially released<br>
  it will **not** be advisable to install using `git clone`.

## Howto:
* https://github.com/TinCanTech/easy-tls/blob/master/EasyTLS-Howto-ii.md

## Usage:
* Start like this:
  Download `easytls` to your Easy-RSA working directory<br>
  Use the following:<br>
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
