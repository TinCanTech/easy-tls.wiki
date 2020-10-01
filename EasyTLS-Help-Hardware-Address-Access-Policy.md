# Hardware address access policy details

Save your client hardware-address into the client key-metadata and 
then have the server verify the client key hardware-address to the 
client pushed hardware-address.

hardware-address = MAC address, or what ever ..

## Use

Use `easytls` to create your client TLS-Crypt-V2 key with optional hardware addresses:<br>
```
easytls --hw-addr=ab1234567890 --hw-addr=cd0987654321 --hw-addr=0000000000 build-tls-crypt-v2-client server-01 client-05 tincantech
```

In the example above `--hw-addr=ab1234567890 --hw-addr=cd0987654321` could be the client Ethernet and Wifi MAC addresses.

```
easytls --hw-addr=0000000000 build-tls-crypt-v2-client server-01 client-05 tincantech
```

In the example above the `--hw-addr=0000000000` has a special purpose, as does `--hw-addr=FFFFFFFFFFFF`

Using the `easytls-cryptv2-client-connect.sh` to verify the hardware-address these addresses have specific meaning:
* `--hw-addr=000000000000` allows the client to connect from any device but only one device at a time and only the first device.
* `--hw-addr=FFFFFFFFFFFF` allows the client to connect from any device any number of times. <br>
  This option is dependent upon OpenVPN Server `--duplicate-cn` option.

Any combination of hardware-addresses are valid and the verification script can be configured for the desired level of access control.

**Note:** <br>
The client must use OpenVPN option `--push-peer-info` in order to push the hardware-address. <br>
This is not fool proof because a suitably skilled client can edit the OpenVPN source code and forge their hardware-address. <br>
The server side verification script `easytls=cryptv2-client-connect.sh` has not been released yet. <br>