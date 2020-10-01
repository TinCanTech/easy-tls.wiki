# Metadata access policy details
EasyTLS TLS-Crypt-V2 `metadata` honours the intent as detailed [here, by syzzer](https://github.com/OpenVPN/openvpn/blob/master/doc/tls-crypt-v2.txt).

EasyTLS creates the following client metadata single-word fields:

1.  `easytls` <br>
    Automatically created <br>
    `$EASYTLS_VERSION` is completely ignored except for the encryption of the key ..

2.  `CA-Identity` <br>
    Automatically created <br>
    This is the CA-certificate-fingerprint hexadecimal value only. <br>

3.  `Client-certificate-serial-number` <br>
    Automatically created <br>

4.  `Client-certificate-CommonName` <br>
    Automatically created <br>

5.  `Creation-Date` <br>
    Automatically created <br>
    `%s     seconds since 1970-01-01 00:00:00 UTC` <br>

6.  `Custom-Group` <br>
    User defined by option `-c|custom-group` <br>
    Default: `EASYTLS` (Ignored, unless specified)<br>
    `easytls-cryptv2-verify.sh` default Custom-Group: `EASYTLS` <br>

7.  `Hardware-Address-Hardware-Address ..` <br>
    User defined by option `--hw-addr` <br>
    Default: `$EASYTLS_VERSION` (Ignored, unless specified)<br>
    https://github.com/TinCanTech/easy-tls/wiki/EasyTLS-Help-Hardware-Address-Access-Policy <br>
    `Hardware-Address` can be specified multiple times. (eg. Client Ethernet & Wifi)