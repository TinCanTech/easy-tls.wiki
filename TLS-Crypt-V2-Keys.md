This page is intended as an introduction to how Easy-TLS uses TLS-Crypt-V2 Keys.

----

# Easy-TLS TLS-Crypt-V2 Keys

You may like to know; _How do TLS-Crypt-V2 keys differ from other TLS keys in OpenVPN_ ?

-  **TLS-Auth** and **TLS-Crypt** keys are **pre-shared** keys. The same key must be used by the Server and all the Clients.<br>

-  **TLS-Crypt-V2** allows each Client to use its own **unique** key, or any other combination of unique vs. pre-shared keys.<br>

----

## Easy-TLS default mode (Requires Easy-RSA)

With that in mind, Easy-TLS default mode is to create a unique TLS-Crypt-V2 key per X509 Server and X509 Client.<br>
- In this mode, it is also possible to create `sub` keys, which allow each Client to have more than one TLS-Crypt-V2 key per X509 certificate.

- Also, allowed are GROUP keys.  These are exactly the same as a standard TLS-Crypt-V2 Client key, except they are intended to be used by the same _class_ of clients. (You can arbitrarily chose the class of choice. eg. `family`)

- Server TLS-Crypt-V2 keys can are free to span any hierarchy (On my TODO list).

- Client TLS-Crypt-V2 keys are then subject to the access rules which Easy-TLS can leverage.

----

## Easy-TLS No-CA mode (Easy-RSA not required)

**Note**: To use self-signed certificates, created by Easy-TLS No-CA Mode, requires **OpenVPN 2.6.0**

To use Easy-TLS in No-CA mode, initialize Easy-TLS like so: `./easytls init no-ca`

- To create self-signed Server certificates use: `./easytls sss <server-name>`<br>
- To create self-signed Client certificates use: `./easytls ssc <client-name>`<br>

With these certificates, in place of a regular PKI, you can now create your TLS-Crypt-V2 key suite.<br>
(Standard TLS-Auth and TLS-Crypt also work in No-CA mode)<br>

----

## East-TLS access levels

The simplest level of access policy is the Easy-TLS `disabled-list`.  Any TLS-Crypt-V2 key can be `disabled/enabled` immediately via this list.

Also, each key is created with a record of its creation date, so that keys can have an arbitrary life-time, defined my `TLSKEY_MAX_AGE`.

Now, there are seven levels of defence which the Server can be set to:<br>

**Note**: Levels `[0]` - `[3]` allow all type of TLS key to connect.
 
- `[0] Lowest` - Allow all valid TLS-AUTH/Crypt/V2 keys to connect.<br>
  Basic TLS-Crypt-V2 key tests are NOT performed. eg. `disabled-list` and `TLSKEY_MAX_AGE`<br>
  Extended TLS-Crypt-V2 key tests are NOT performed.

- `[1] Low` - Functionally equivalent to `[0] Lowest` - Allow all..<br>
  Except, ALL TLS-Crypt-V2 key extended tests are performed.<br>
  Same as `[2] Default`, except `filter-address` mismatches are IGNORED.<br>

- `[2] Default` - Do not require clients to push a HWADDR.<br>
  TLS-Crypt-V2 keys with a HWADDR mismatch will be disconnected.<br>
  TLS-Crypt-V2 keys without a HWADDR can connect.<br>
  TLS Auth and Crypt-v1 keys can connect.<br>

- `[3] Medium` - Require all clients to push a HWADDR.<br>
  TLS-Crypt-V2 keys with a HWADDR mismatch will be disconnected.<br>
  TLS-Crypt-V2 keys without a HWADDR can connect but must push a HWADDR.<br>
  TLS Auth and Crypt-v1 keys can connect but must push a HWADDR.<br>

**Note**: Levels `[4]` - `[6]` allow only TLS-Crypt-V2 keys to connect.

- `[4] Medium-High` - Do not require clients to push a HWADDR.<br>
  TLS-Crypt-V2 keys without a Hardware-address can connect.<br>

- `[5] High` - Require all clients to push a HWADDR.<br>
  TLS-Crypt-v2 keys without a HWADDR can connect but must push a HWADDR.<br>

- `[6] Highest` - HWADDR verification is enforced on all clients.<br>
  TLS-Crypt-V2 key must have a HWADDR and client must push a HWADDR.<br>

Note:
- Currently, IP `filter-addresses` are automatically integrated.<br>
  If a key contains IP `filter-addresses` then these are matched automatically,<br>
  if option `PEER_IP_MATCH` is set. Otherwise, mismatches are ignored.
