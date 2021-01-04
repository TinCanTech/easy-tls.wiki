# Details

A single X509 client certificate can have unlimited TLS-Crypt-V2 client keys to chose from to connect to a specific server.

Option `--sub-key-name=Name` allows Easy-TLS to manage these unlimited keys.

----

## Usage

The following commands support Sub-Keys:

* `--sub-key-name=bob build-tls-crypt-v2-client alice`

  The new key file will be: `easytls/alice-bob-tls-crypt-v2.key`

* `--sub-key-name=bob inline-tls-crypt-v2 alice`

  The new Inline file will be: `easytls/alice-bob.inline`

* `--sub-key-name=bob inline-remove alice`

  This will remove the Inline file: `easytls/alice-bob.inline` and update the inline index.

* `--sub-key-name=bob inline-renew alice` - **TODO**

  This will renew the Inline file: `easytls/alice-bob.inline` and update the inline index.

* `--sub-key-name=bob disable alice`

  This will disable the client: X509 Certificate `alice` with TLS-Crypt-V2 key `bob`.

* `--sub-key-name=bob enable alice`

  This will enable the client: X509 Certificate `alice` with TLS-Crypt-V2 key `bob`.

----

## PKI Hierarchy integrated with multiple Sub TLS-Crypt-V2 keys.

```
* X509
|
 \
  |- Certificate Authority (CA) Certificate.
  |
  |\
  | \
  |  |-- Server Certificate: `server01.crt`
  |   \
  |    \
  |     |---- TLS-Crypt-V2 server01 key: `server01-tls-crypt-v2.key`
  |     |---- Inline file: `server01.inline`
  |
  |\
  | \
  |  |-- Client Certificate: `alice.crt`
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 alice key: `alice-tls-crypt-v2.key`
  |  |  |---- Inline file: `alice.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 alice key `--sub-key-name=WORK`: `alice-WORK-tls-crypt-v2.key`
  |  |  |---- Inline file: `alice-TEST01.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 alice key `--sub-key-name=LAPTOP`: `alice-LAPTOP-tls-crypt-v2.key`
  |  |  |---- Inline file: `alice-LAPTOP.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 alice key `--sub-key-name=PHONE`: `alice-PHONE-tls-crypt-v2.key`
  |  |  |---- Inline file: `alice-PHONE.inline`
  |
  |\
  | \
  |  |-- Client Certificate: `bob.crt`
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 bob key: `bob-tls-crypt-v2.key`
  |  |  |---- Inline file: `bob.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 bob key `--sub-key-name=HOME`: `bob-HOME-tls-crypt-v2.key`
  |  |  |---- Inline file: `bob-HOME.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 bob key `--sub-key-name=LAPTOP`: `bob-LAPTOP-tls-crypt-v2.key`
  |  |  |---- Inline file: `bob-LAPTOP.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 bob key `--sub-key-name=PHONE`: `bob-PHONE-tls-crypt-v2.key`
  |  |  |---- Inline file: `bob-PHONE.inline`
  |
  |
  .
  .
```

