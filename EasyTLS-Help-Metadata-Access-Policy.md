# Metadata access policy details
EasyTLS TLS-Crypt-V2 `metadata` honours the intent as detailed [here, by syzzer](https://github.com/OpenVPN/openvpn/blob/master/doc/tls-crypt-v2.txt).

EasyTLS creates the following client metadata single-word fields:

1.  `easytls` <br>
    Automatically created <br>
    `$EASYTLS_VERSION` is completely ignored except for the encryption of the key .. <br>
    This field is mandatory. <br>

2.  `CA-Identity` <br>
    Automatically created <br>
    This is the CA-certificate-fingerprint hexadecimal value only. <br>
    This field is automatically checked. 
    Use `easytls-cryptv2-verify.sh -c|--ca=<Path-to-CA>` to specify the correct CA.<br>

3.  `Client-certificate-serial-number` <br>
    Automatically created <br>
    This field is automatically checked. <br>

4.  `Client-certificate-CommonName` <br>
    Automatically created <br>
    This field is automatically checked. <br>

5.  `Creation-Date` <br>
    Automatically created <br>
    `%s     seconds since 1970-01-01 00:00:00 UTC` <br>
    This field is automatically checked. <br>
    Use `easytls-cryptv2-verify.sh  -t|--tls-age=<Days>` to specify your desired expiration date.<br>
    Disable this check by using `easytls-cryptv2-verify.sh  -t|--tls-age=0`
    Default age is 1825 days (5 years)

6.  `Custom-Group` <br>
    User defined by option `-c|custom-group` <br>
    This field is automatically checked. <br>
    Use `easytls-cryptv2-verify.sh  -g|--custom-group=<CUSTOM-GROUP>` to specify your Custom-Group.<br>
    Default Custom-Group is `EASYTLS` (Ignored, unless specified)<br>

7.  `Hardware-Address-Hardware-Address ..` <br>
    User defined by option `--hw-addr` <br>
    Default: `$EASYTLS_VERSION` (Ignored, unless specified)<br>
    https://github.com/TinCanTech/easy-tls/wiki/EasyTLS-Help-Hardware-Address-Access-Policy <br>
    `Hardware-Address` can be specified multiple times. (eg. Client Ethernet & Wifi)