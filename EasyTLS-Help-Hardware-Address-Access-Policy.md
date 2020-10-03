# Hardware address access policy details

Save your client hardware-address into the client key-metadata and 
then have the server verify the client key hardware-address to the 
client pushed hardware-address.

hardware-address = MAC address, or what ever ..

## Use

* Use `easytls` to create your client TLS-Crypt-V2 key with optional hardware addresses:
```
easytls --hw-addr=ab1234567890 --hw-addr=cd0987654321 build-tls-crypt-v2-client server-01 client-05 tincantech
```
  In the example above `--hw-addr=ab1234567890 --hw-addr=cd0987654321` could be the client Ethernet and Wifi MAC addresses.  Change the Custom-Group to your preference.<br>

***

* Use `easytls-cryptv2-verify.sh` in your server config to extract the key metadata:<br>
```
tls-crypt-v2-verify 'easytls-cryptv2-verify.sh -v -c=./pki1 -g=tincantech --verify-via-index -x=24 --cache-id -t=/tmp --pid-file=/tmp/easytls-srv.pid'

writepid /tmp/easytls-srv.pid
```
  This script needs access to the server PID.

***

* Use `easytls-cryptv2-client-connect.sh` in your server config to verify hardware addresses extracted from the key:<br>
```
client-connect '../easytls-cryptv2-client-connect.sh -v -t=/tmp -r'
```
  `-r` means that clients are required to use `--push-peer-info` and will be disconnected if they do not.<br>

***

**Note:** <br>
The client must use OpenVPN option `--push-peer-info` in order to push the hardware-address. <br>
This is not _fool_ proof .. OpenVPN source code is open ... <br>

