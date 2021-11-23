This page describes the **fastest** way to use Easy-TLS.

# TLS-Crypt-v2 Server/Client GROUP Keys
**Easy-TLS v2.6** introduced TLS-Crypt-V2 Server/Client GROUP Keys.

### How TLS-Crypt-V2 GROUP Keys differ from normal Client Keys:
- **GROUP keys can be used by multiple clients**.<br>
- Normal keys can be used by multiple clients but Easy-TLS expects each X509 client to have it's own key.<br>
  Possibly, multiple client keys via option `--subkey-name`.

Put simply, use `easytls` to create a **Server** GROUP key.<br>
eg. `Organisation-Unit`

Then create as many **Client** GROUP keys as are desired.<br>
eg. `Accounts`, `Sales`, `UK-Sales` or `Family` and `Friends` 

## Create GROUP keys
Server:
  ```
  ./easytls build-tls-crypt-v2-group-server \
      <SERVER_GROUP_NAME>
  ```

- Abbreviation: `bc2gs`<br>

Client:
  ```
  ./easytls build-tls-crypt-v2-group-client \
      <SERVER_GROUP_NAME> <CLIENT_GROUP_NAME>
  ```

- Abbreviation: `bc2gc`<br>

It is possible to add hardware lockdown to client Group keys but it is unlikely to be of value.

## Inline GROUP keys

Server:
  ```
  ./easytls inline-tls-crypt-v2-group-server \
      <SERVER_X509_COMMON_NAME> <SERVER_GROUP_NAME>
  ```

- Abbreviation: `ic2gs`<br>

Client:
  ```
  ./easytls inline-tls-crypt-v2-group-client \
      <CLIENT_X509_COMMON_NAME> <CLIENT_GROUP_NAME>
  ```

- Abbreviation: `ic2gc`<br>
 
## Migrating from Old TLS Keys

[[TODO]]
