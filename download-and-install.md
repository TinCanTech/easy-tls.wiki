This page describes the various way to install Easy-TLS.

## Pre-requisites:
- OpenVPN version 2.5+
- Easy-RSA version 3.0.5+
- OpenSSL version 1.1.0+

**Windows notes**:
- If you are using Windows then you **must** install Openvpn **and** Easy-RSA using the **official Openvpn-Installer**.
- You **must** install Easy-**TLS** into your Easy-**RSA** working directory.<br>
  Default: `C:\Program Files\Openvpn\easy-rsa`

### Client
Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) and [**`easytls-openssl.cnf`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-openssl.cnf) to a new folder or Easy-RSA folder.<br>
These are the only files that a Client can use. (Generally, clients do not require **any** Easy-TLS files)

### Server
Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) and [**`easytls-openssl.cnf`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-openssl.cnf) to a new folder or Easy-RSA folder.<br>

For full support, you will also need these scripts for use by your OpenVPN Server:
+ [**`easytls-cryptv2-verify.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.sh)<br>
  This script is used by Openvpn-Server to manage TLS-Crypt-V2 Metadata access policy rules.<br>
  Also required for EasyTLS hardware-address access policy rules.

+ [**`easytls-verify.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-verify.sh)<br>
  This script is  is used by Openvpn-Server to manage TLS verification.<br>
  Also required for EasyTLS hardware-address access policy rules.

+ [**`easytls-client-connect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-connect.sh)<br>
  This script is used by Openvpn-Server to manage hardware-address access policy rules.

+ [**`easytls-client-disconnect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-disconnect.sh)<br>
  This script is used by Openvpn-Server to manage connection tracking only.

+ [**`easytls-metadata.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-metadata.lib)<br>
  This library is used by Openvpn-Server to populate metadata fields.

+ [**`easytls-conntrac.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-conntrac.lib)<br>
  This script is used by Openvpn-Server to manage connection tracking.

Alternatively, you can use the latest Easy-TLS installation zip file here:
https://github.com/TinCanTech/easy-tls/releases