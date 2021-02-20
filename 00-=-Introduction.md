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
  While this is useful for testing, once Easy-TLS has been officially released<br>
  It will **not** be advisable to install using `git clone`.

## Howto:
* https://github.com/TinCanTech/easy-tls/blob/master/EasyTLS-Howto-ii.md

## Usage:
* Start like this:
  Download `easytls` to your Easy-RSA working directory<br>
  Use the following:<br>
  `./easytls init-tls`<br>
  `./easytls build`<br>
  `./easytls inline`<br>
  `./easytls remove`<br>
  `./easytls help`<br>

### The following items can also be found in `EasyTLS-Howto-ii.md` or NEED TO BE ADDED TO IT!

### Using "Cache ID"
* EasyTLS saves the Identity to a text file which `easytls-cryptv2-verify.sh` reads, instead of loading `openssl` to extract the CA fingerprint and `sed` to format it.

* Use: `easytls save-id` and `easytls-cryptv2-verify.sh` option `--cache-id`.  See respective `help` for usage details.

  My test showed an almost 1 second improvement running the unit test **a lot**.

### Using "Preload Cache ID"
* Load the Identity as a command line parameter when OpenVPN calls `easytls-cryptv2-verify.sh`.
 This eliminates the need to repeatedly `cat` the Identity file.

* Use: `easytls-cryptv2-verify.sh` option `--preload-cache-id=<ID>`.  See `help` for usage details.


### What is Identity ?
* Identity is the CA certificate fingerprint formatted to one contiguous string.

  EG:

  OpenSSL fingerprint output: `SHA1 Fingerprint=95:DC:<..snipped..>:03:DA`

  EasyTLS Identity format: `95DC<..snipped..>03DA`
