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
    This field is automatically checked. <br>
    Use `easytls-cryptv2-verify.sh -c|--ca=<Path-to-CA>` to specify the correct CA.<br>

    There are three ways which `easytls-cryptv2-verify.sh` can verify the CA-Identity:<br>
    * The default method is to use `openssl` to generate the CA fingerprint each time.<br>
    * The second method is to read the CA-Identity file. (Faster)<br>
      Example: `easytls-cryptv2-verify.sh --cache-id`<br>
      The CA-Identity file is automatically created by EasyTLS.<br>
    * The third method is to preload the CA-Identity as a parameter to calling the script. (Fastest)<br>
      Example: `easytls-cryptv2-verify.sh --preload-cache-id=<CA-IDENTITY>`<br>
      CA-IDENTITY can be copied from the CA-Identity file.<br>

3.  `Client-certificate-serial-number` <br>
    Automatically created <br>
    This field is automatically checked. <br>

    There are three ways which `easytls-cryptv2-verify.sh` can verify the Client-certificate-serial-number:<br>
    * The default method is to search the Certificate revocation list for the client serial number.<br>
      `openssl` is used to verify both the CA and CRL prior to checking the client serial number.<br>
    * The second method is to use `openssl ca` to check the certificate status.<br>
      This is not recommended by OpenSSL, which always returns an error even when it succeeds.<br>
      This method is disabled by default.<br>
    * The third method is search the CA `index.txt` file. (Preferred/Fastest)<br>
      This method does not need to load `openssl` to verify any files.<br>

4.  `Client-certificate-CommonName` <br>
    Automatically created <br>
    This field is automatically checked. <br>

5.  `Creation-Date` <br>
    Automatically created <br>
    `%s     seconds since 1970-01-01 00:00:00 UTC` <br>
    This field is automatically checked. <br>
    Use `easytls-cryptv2-verify.sh  -t|--tls-age=<Days>` to specify your desired expiration date.<br>
    Disable this check by using `easytls-cryptv2-verify.sh  -t|--tls-age=0` <br>
    Default age is 1825 days (5 years) <br>

6.  `Custom-Group` <br>
    User defined by option `-c|custom-group` <br>
    This field is automatically checked. <br>
    Use `easytls-cryptv2-verify.sh  -g|--custom-group=<CUSTOM-GROUP>` to specify your Custom-Group.<br>
    Default Custom-Group is `EASYTLS` (Ignored, unless specified)<br>

7.  `Hardware-Address-Hardware-Address ..` <br>
    User defined by option `--hw-addr` <br>
    Default: `$EASYTLS_VERSION` (Ignored, unless specified)<br>
    `Hardware-Address` can be specified multiple times. (eg. Client Ethernet & Wifi) <br>
    See: https://github.com/TinCanTech/easy-tls/wiki/EasyTLS-Help-Hardware-Address-Access-Policy <br>
