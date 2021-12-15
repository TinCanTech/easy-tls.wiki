This page describes the **fastest** way to use Easy-TLS.

**Required**: [**`download-and-install`**](https://github.com/TinCanTech/easy-tls/wiki/download-and-install)

# TLS-Crypt-v2 Client GROUP Keys
**Easy-TLS v2.6** introduced TLS-Crypt-V2 Server/Client GROUP Keys.

**Note**: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) is required.  Versions prior to **v2.7.0** do **not** create keys with the correct names.

**Note**: All Server TLS-Crypt-V2 keys are Group keys, by default.

Editorial: _Using a GROUP key has the side effect of being able to arbitrarily classify clients_.

### How TLS-Crypt-V2 GROUP Keys differ from normal Client Keys:
- **GROUP keys can be used by multiple clients**.<br>
- Normal keys can be used by multiple clients but Easy-TLS expects each X509 client to have it's own key.<br>
  Possibly, multiple client keys via option `--subkey-name`.

Put simply, use `easytls` to create a **Server** GROUP key.<br>
eg. `Organisation-Unit`<br>
**Note**: If you already have a TLS-Crypt-V2 key for your Server then you can (and should) use that key to generate Client keys from. You do **not** require a new Server Group key.

Then create as many **Client** GROUP keys as are desired.<br>
eg. `Accounts`, `Sales`, `UK-Sales` or `Family` and `Friends` 

## Create GROUP keys
**Server**:

- **Note**: If you already have a TLS-Crypt-V2 Server key then you do **not** need a new one, skip this single step.<br>

  ```
  ./easytls build-tls-crypt-v2-group-server \
      <SERVER_GROUP_NAME>
  ```

- Abbreviation: `bc2gs`<br>

**Client**:

- **Note**: You can **not** skip this step.<br>

  ```
  ./easytls build-tls-crypt-v2-group-client \
      <SERVER_KEY_NAME> <CLIENT_GROUP_NAME> <HWADDR> <HWADDR> <IP-RANGE> <IP-RANGE>
  ```

- Abbreviation: `bc2gc`<br>

- **Note**: If you already have a TLS-Crypt-V2 Server key then use that name for `<SERVER_KEY_NAME>`

It is possible to add Hardware and/or IP-Address lock-down to client Group keys but it is unlikely to be of value.
- `HWADDR` (MAC-Address) eg: `01:23:45:67:89:0A`
- `IP-RANGE` (CIDR) as: `network/bits`. eg. `1.2.3.0/24`, `2000:1:2:3::/64` (IPv4/6)

## Inline GROUP keys

**Server**:
  ```
  ./easytls inline-tls-crypt-v2-server \
      <SERVER_X509_COMMON_NAME> <SERVER_GROUP_NAME>
  ```

- Abbreviation: `ic2s`<br>
- **Note**: All Server TLS-Crypt-V2 keys are suitable as Group keys, by default.

**Client**:
  ```
  ./easytls inline-tls-crypt-v2-group-client \
      <CLIENT_X509_COMMON_NAME> <CLIENT_GROUP_NAME>
  ```

- Abbreviation: `ic2gc`<br>

## GROUP Key hierarchy example
This hierarchy may not be what you expect.

Using Easy-TLS, each TLS-Crypt-V2 Client GROUP Key can be individually `disabled` on a per Server basis.<br>
These keys can be `disabled` and `enabled` on-the-fly, without requiring a Server to reload or restart.<br>
This allows groups of users to be effectively _herded_ from server to server, given a little time.<br>

**Standard**: One Server Key per Server.
```
===[*]: OpenVPN Server
    |
    +-> [S-HELIOS]: Single Server GROUP key.
         |
         +-> [C1-Mercury]: Client GROUP key #1 Family. (x6 users)
         |
         +-> [C2-Venus]: Client GROUP key #2 Friends. (x11 users)
         |
         +-> [C3-Mars]: Client GROUP key #3 Other. (x3 users)
         |
         ...
```

**Alternate**: One Server Key per Data-Centre
```
===[*]: [S-HELIOS]: Single Server GROUP key.
    |
    +-> OpenVPN Server #1
    |    |
    |    +-> [C1-Mercury]: Client GROUP key #1 Family. (x6 users)
    |    |
    |    +-> [C2-Venus]: Client GROUP key #2 Friends. (x11 users)
    |    |
    |    +-> [*C3-Mars]: Client GROUP key #3 Other. (x3 users)
    |    |
    |    ...
    |
    +-> OpenVPN Server #2
    |    |
    |    +-> [*C3-Mars]: Client GROUP key #3 Other. (x3 users)
    |    |
    |    +-> [C4-Jupiter]: Client GROUP key #4 Office. (x2 users)
    |    |
    |    +-> [C5-Saturn]: Client GROUP key #5 Remote#1 (x1 users)
    |    |
    |    ...
    |
    ...
```
**Note**: In order to deploy a Server TLS-Crypt-V2 key as a _Data-Centre_ key, some manual work is required.

## Migrating from Old TLS Keys

[[TODO]]
