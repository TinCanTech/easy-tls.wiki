This page is intended as an introduction to how Easy-TLS uses TLS-Crypt-V2 Keys.

----

# Easy-TLS TLS-Crypt-V2 Keys

You may like to know, _how do TLS-Crypt-V2 keys differ from other TLS keys in OpenVPN_ ?

**TLS-Auth** and **TLS-Crypt** keys are **pre-shared** keys and the same key must be used by the Server and all the Clients.<br>
**TLS-Crypt-V2** allows each Client to use its own **unique** key, or any other combination of unique vs. pre-shared keys.<br>

With that in mind, Easy-TLS default mode is to create a unique TLS-Crypt-V2 key per X509 Server and X509 Client.<br>
- In this mode, it is also possible to create `sub` keys, which allow each Client to have more than one TLS-Crypt-V2 key per X509 certificate.

Also, allowed are GROUP keys.  These are exactly the same as a standard TLS-Crypt-V2 Client key, except they are intended to be used by the same _class_ of clients. (You can arbitrarily chose the class of choice. eg. `family`)

Server TLS-Crypt-V2 keys can are free to span any hierarchy (On my TODO list).

Client TLS-Crypt-V2 keys are then subject to the access rules which Easy-TLS can leverage.

The simplest level of access policy is the Easy-TLS `disabled-list`.  Any TLS-Crypt-V2 key can be `disabled/enabled` immediately via this list.



