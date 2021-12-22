This page describes Easy-TLS Access levels
# Easy-TLS Access Levels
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
