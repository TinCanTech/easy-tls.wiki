# Hardware address access policy details

Save your client hardware-address into the client key-metadata and 
then have the server verify the client key hardware-address to the 
client pushed hardware-address.

hardware-address = MAC address, or what ever ..

## Use

Use `easytls` to create your client TLS-Crypt-V2 key with optional hardware addresses:<br>
```
easytls --hw-addr=ab1234567890 --hw-addr=cd0987654321 build-tls-crypt-v2-client server-01 client-05 tincantech
```

In the example above `--hw-addr=ab1234567890 --hw-addr=cd0987654321` could be the client Ethernet and Wifi MAC addresses.

**Note:** <br>
The client must use OpenVPN option `--push-peer-info` in order to push the hardware-address. <br>
This is not fool proof because a suitably skilled client can edit the OpenVPN source code and forge their hardware-address. <br>
The server side verification script `easytls-cryptv2-client-connect.sh` has not been released yet. <br>