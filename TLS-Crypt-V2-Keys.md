This page is intended as an introduction to how Easy-TLS uses TLS-Crypt-V2 Keys.

----

# Easy-TLS TLS-Crypt-V2 Keys

You may like to know, _how do TLS-Crypt-V2 keys differ from other TLS keys in OpenVPN_ ?

-  **TLS-Auth** and **TLS-Crypt** keys are **pre-shared** keys and the same key must be used by the Server and all the Clients.<br>

-  **TLS-Crypt-V2** allows each Client to use its own **unique** key, or any other combination of unique vs. pre-shared keys.<br>

### Easy-TLS default mode - Requires Easy-RSA

With that in mind, Easy-TLS default mode is to create a unique TLS-Crypt-V2 key per X509 Server and X509 Client.<br>
- In this mode, it is also possible to create `sub` keys, which allow each Client to have more than one TLS-Crypt-V2 key per X509 certificate.

- Also, allowed are GROUP keys.  These are exactly the same as a standard TLS-Crypt-V2 Client key, except they are intended to be used by the same _class_ of clients. (You can arbitrarily chose the class of choice. eg. `family`)

- Server TLS-Crypt-V2 keys can are free to span any hierarchy (On my TODO list).

- Client TLS-Crypt-V2 keys are then subject to the access rules which Easy-TLS can leverage.

### East-TLS access levels

| [0] Lowest - Allow all valid TLS-AUTH/Crypt/V2 keys to connect.
|     ALL TLS-Crypt-V2 key extended tests are NOT peformed.
| [1] Low - Functionally equivalent to [0] Low - Allow all..
|     Except, ALL TLS-Crypt-V2 key extended tests are peformed.
|     Same as default [2], except hwaddr-mismatches are IGNORED.
| [2] Default - Do not require clients to push a hwaddr.
|     TLS-Crypt-V2 keys with a hwaddr mismatch will be disconnected.
|     TLS-Crypt-V2 keys without a hwaddr can connect.
|     TLS Auth and Crypt-v1 keys can connect.
| [3] Medium - Require all clients to push a hwaddr.
|     TLS-Crypt-V2 keys with a hwaddr mismatch will be disconnected.
|     TLS-Crypt-V2 keys without a hwaddr can connect but must push a hwaddr.
|     TLS Auth and Crypt-v1 keys can connect but must push a hwaddr.
+----------------------------------------
| TLS-Crypt-V2 ONLY
+----------------------------------------
|| [4] Medium-High - Do not require clients to push a hwaddr.
||     TLS-Crypt-V2 keys without a Hardware-address can connect.
|| [5] High - Require all clients to push a hwaddr.
||     TLS-Crypt-v2 keys without a hwaddr can connect but must push a hwaddr.
|| [6] Very-High - hwaddr verification is enforced on all clients.
||     TLS-Crypt-V2 key must have a hwaddr and client must push a hwaddr.


The simplest level of access policy is the Easy-TLS `disabled-list`.  Any TLS-Crypt-V2 key can be `disabled/enabled` immediately via this list.



