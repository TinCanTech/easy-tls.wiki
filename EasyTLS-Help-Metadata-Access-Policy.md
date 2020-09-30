# Metadata access policy details
EasyTLS TLS-Crypt-V2 metadata [as described by syzzer](https://github.com/OpenVPN/openvpn/blob/master/doc/tls-crypt-v2.txt).

EasyTLS creates the following metadata single-word fields:

1.  `'easytls-'$EASYTLS_VERSION` <br>
    `$EASYTLS_VERSION` is completely ignored except for the encryption of the key ..

2.   CA-Identity <br>
     This is the CA-certificate-fingerprint hexadecimal value only. <br>

3.  Client-certificate-serial-number <br>

4.  Client-certificate-CommonName <br>

5.  Creation-Date <br>
    `%s     seconds since 1970-01-01 00:00:00 UTC` <br>

6.  Custom-Group <br>
    Default: `EASYTLS` <br>
    `easytls-cryptv2-verify.sh` default Custom-Group: `EASYTLS` <br>

7.  Hardware-Address <br>
    Default: `$EASYTLS_VERSION` <br>
    https://github.com/TinCanTech/easy-tls/wiki/EasyTLS-Help-Hardware-Address-Access-Policy#use