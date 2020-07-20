Welcome to the easy-tls wiki!

This script is intended to:
* Generate OpenVPN specific TLS keys
* Generate OpenVPN specific `.inline` files, which include:
  * OpenVPN specific TLS keys and required settings
  * An Easy-RSA generated x509 Public Key Infra-structure
* Marshal requirements to maintain valid `.inline` status

Minimum requirements:
* Openvpn 2.4
* Easy-RSA 3.0.7

Supports all "popular" OS:
* Minimum requirement: All code must be compatible with EasyRSA3 for Windows.

Installation:
* Simply copy the `easytls` script to your `easyrsa3` working directory.

Howto:
* https://github.com/TinCanTech/easy-tls/blob/master/Howto.txt

THE FOLLOWING ITEMS NEED TO BE ADDED TO `Howto.txt`

Using "Cache ID"
* `easytls` saves the CA fingerprint to a text file which `tls-crypt-v2-verify.sh` reads, instead of using `openssl` to extract the CA fingerprint from the certificate.

* Currently, use option `--cache-id`.  See respective `help` for usage details.

* My test showed an almost 1 second improvement running the unit test **a lot**.