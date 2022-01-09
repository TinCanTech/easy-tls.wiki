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
Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) to a new folder or Easy-RSA folder.<br>
This is the only file that a Client can use. (Generally, clients do not require **any** Easy-TLS files)<br>
All TLS-keys are produced by the Server.<br>
A Client can use Easy-TLS to create a self-signed certificate/key pair.

### Server

Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) to your `easyrsa3` working directory.

For full support, you will also need these scripts for use by your OpenVPN Server:
+ [**`easytls-cryptv2-verify.sh (1)`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.sh) - **Can be used stand-alone**<br>
  Used by Openvpn-Server to enforce TLS-Crypt-V2 `metadata` access policy rules.<br>

+ [**`easytls-client-connect.sh (2)`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-connect.sh) - **Requires script `(1)(3)`**<br>
  Used by Openvpn-Server to enforce `TLS-Key-type` and `address-filter` access policy rules.<br>

+ [**`easytls-client-disconnect.sh (3)`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-disconnect.sh) - **Requires script `(1)(2)`**<br>
  This Disconnect script is **required by** the Connect script.

+ Optional - [**`easytls-conntrac.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-conntrac.lib) - **Requires script `(1)(2)(3)`**<br>
  Connection tracking plug-in, required for optional connection tracking.
