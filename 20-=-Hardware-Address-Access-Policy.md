# Hardware address access policy details

Save your client hardware-addresses into the client key-metadata and<br>
then have the server verify the client key hardware-addresses to the<br>
client pushed hardware-address.<br>

hardware-address = MAC-address = OpenVPN variable IV_HWADDR<br>

**Note**: The system employed here is vulnerable to X509 certificate serial number collisions.<br>
If an X509 client with multiple TLS-keys tries to connect from two different locations with two<br>
different TLS-keys, at the same time, then the result will be unpredictable.

**Important Caveat**:<br>

* The client **cannot** fake the hardware-addresses that this TLS-key is expected to connect from.

### Interactive commands:

* Use `easytls build` to build a TLS key using the interactive menus.

* Use `easytls inline` to inline a TLS key using the interactive menus.

### Create a TLS-Crypt-V2 key with encrypted hardware addresses:

* Use `easytls` to create your client TLS-Crypt-V2 key with optional hardware addresses:
```
easytls --hw-addr=ab1234567890 --hw-addr=cd0987654321 build-tls-crypt-v2-client server-01 client-05 tincantech
```
  In the example above `--hw-addr=ab1234567890 --hw-addr=cd0987654321` could be the client Ethernet and Wifi MAC addresses.  Change the Custom-Group to your preference.<br>

***

### Verify the TLS-Crypt-V2 metadata from a client key:

* Use `easytls-cryptv2-verify.sh` in your server config to extract the key metadata:<br>
```
tls-crypt-v2-verify '/home/tct/easy-rsa/easyrsa3/easytls-cryptv2-verify.sh -v -c=/home/tct/easy-rsa/easyrsa3/pki -g=MY_CUSTOM_GROUP --via-index --pid-file=/etc/openvpn/server.pid --preload-id=HEX...'

writepid /etc/openvpn/server.pid
```
  This script needs access to the server PID.

***

## Verify the hardware addresses from the verified TLS-Crypt-V2 client key metadata:

* Use `easytls-cryptv2-client-connect.sh` in your server config to verify hardware addresses extracted from the key:<br>
```
client-connect 'easytls-cryptv2-client-connect.sh -v -r'
```
  `-r` means that clients are required to use `--push-peer-info` and will be disconnected if they do not.<br>

***

**Note:** <br>
The client must use OpenVPN option `--push-peer-info` in order to push the hardware-address. <br>
This is not _fool_ proof .. OpenVPN source code is open ... <br>

Successful connection log:
```
2020-10-03 14:02:36 us=299295 127.0.0.1:12709 VERIFY OK: depth=1, CN=ChangeMe
2020-10-03 14:02:36 us=299508 127.0.0.1:12709 VERIFY OK: depth=0, CN=c09
2020-10-03 14:02:36 us=299873 127.0.0.1:12709 peer info: IV_VER=2.6_git
2020-10-03 14:02:36 us=299915 127.0.0.1:12709 peer info: IV_PLAT=linux
2020-10-03 14:02:36 us=299943 127.0.0.1:12709 peer info: IV_PROTO=6
2020-10-03 14:02:36 us=299969 127.0.0.1:12709 peer info: IV_NCP=2
2020-10-03 14:02:36 us=299996 127.0.0.1:12709 peer info: IV_CIPHERS=AES-256-GCM:AES-128-GCM
2020-10-03 14:02:36 us=300022 127.0.0.1:12709 peer info: IV_LZ4=1
2020-10-03 14:02:36 us=300038 127.0.0.1:12709 peer info: IV_LZ4v2=1
2020-10-03 14:02:36 us=300055 127.0.0.1:12709 peer info: IV_LZO=1
2020-10-03 14:02:36 us=300072 127.0.0.1:12709 peer info: IV_COMP_STUB=1
2020-10-03 14:02:36 us=300095 127.0.0.1:12709 peer info: IV_COMP_STUBv2=1
2020-10-03 14:02:36 us=300111 127.0.0.1:12709 peer info: IV_TCPNL=1
2020-10-03 14:02:36 us=300133 127.0.0.1:12709 peer info: IV_HWADDR=XX:b6:fd:31:bc:ca
2020-10-03 14:02:36 us=300150 127.0.0.1:12709 peer info: IV_SSL=OpenSSL_1.1.1f__31_Mar_2020
2020-10-03 14:02:36 us=300171 127.0.0.1:12709 peer info: UV_LONG_STRING=012345678-1-2345678-2-2345678-3-2345678-4-2345678-5-2345678-6-234
2020-10-03 14:02:36 us=300308 127.0.0.1:12709 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, 2048 bit RSA
2020-10-03 14:02:36 us=300359 127.0.0.1:12709 [c09] Peer Connection Initiated with [AF_INET]127.0.0.1:12709
2020-10-03 14:02:36 us=300403 c09/127.0.0.1:12709 MULTI_sva: pool returned IPv4=10.127.121.6, IPv6=(Not enabled)
Ignoring unknown option: /tmp/openvpn_cc_61d582693e63b98d38c835cb7480e75c.tmp
<EXOK> * EasyTLS-cryptv2-client-connect ==> Hardware address correct: c09 XXb6fd31bcca
```