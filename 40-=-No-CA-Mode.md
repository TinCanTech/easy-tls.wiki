# Introduction
OpenVPN can run in Peer-Fingerprint mode which means that it does not require a CA and full PKI from Easy-RSA.

Easy-TLS can be run in No CA Mode which also no longer requires a CA and full PKI.

## Requirements
- Easy-RSA3: Required only for initialisation - https://github.com/OpenVPN/easy-rsa
- Easy-TLS: Required for building TLS-Crypt-V2 keys - https://github.com/TinCanTech/easy-tls
- Easy-PFP: Required to build self-signed certificates - https://github.com/TinCanTech/easy-pfp

## Setup
- Install Easy-RSA3 first and initialise: `./easyrsa init-pki`
- Download `easypfp` and `openssl-easypfp.cnf` into your Easy-RSA3 working directory.<br>
  Create self signed server certificate: `./easypfp -us your-server-name`<br>
  Create self signed client certificates: `./easypfp -uc your-client-name`<br>
- Download the complete file list for Easy-TLS into your Easy-RSA3 working directory.<br>
  Initialise Easy-TLS in No CA mode: `./easytls init-tls no-ca`<br>
  Set your `CUSTOM_GROUP`: `./easytls config custom.group your-custom-group`<br>
  Build TLS-Crypt-V2 Server key: `./easytls build-tls-crypt-v2-server your-server-name`<br>
  Build TLS-Crypt-V2 Client keys: `./easytls build-tls-crypt-v2-client your-server-name your-client-name`<br>
  Optionally, you can add MAC hardware address to the client keys.  Sub-keys are also supported.

## Using the certs and keys
- The Server and client certs and keys are located in `./selfsign` directory in your Easy-RSA working directory.<br>
  To list a node to your terminal use `easypfp <your-server-or-client-name>`<br>
  This will show the complete certificate, key and finger-print for any node.<br>
  This output can be copied as-is into your OpenVPN config file.<br>
  Note: The finger-print is copied to the peer, it is not used in the same config as the cert and key.

## Configuring Openvpn Server to use Easy-TLS scripts
- Use Easy-TLS interactive script menu: `./easytls script` and follow the instructions.

### Notes
- Not all Easy-TLS functions work in No-CA mode.  I am working on improvements.