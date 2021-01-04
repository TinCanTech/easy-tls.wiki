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
  |  |-- Server01 Certificate.
  |   \
  |    \
  |     |---- TLS-Crypt-V2 Server01 key: `Server01-tls-crypt-v2.key`
  |     |---- Inline file: `Server01.inline`
  |
  |\
  | \
  |  |-- Client01 Certificate.
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 Client01 key: `Client01-tls-crypt-v2.key`
  |  |  |---- Inline file: `Client01.inline`
  |  |
  |  |\
  |  | \
  |  |  |---- TLS-Crypt-V2 Client01 key `--sub-key-name=TEST01`: `Client01-TEST01-tls-crypt-v2.key`
  |  |  |---- Inline file: `Client01-TEST01.inline`
  |  |
  |  |
  ....
```

