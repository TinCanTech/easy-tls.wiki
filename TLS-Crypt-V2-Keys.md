This page is intended as an introduction to how Easy-TLS uses TLS-Crypt-V2 Keys.

----

# Easy-TLS TLS-Crypt-V2 Keys

You may like to know, _how do TLS-Crypt-V2 keys differ from other TLS keys in OpenVPN_ ?

TLS-Auth and TLS-Crypt keys are pre-shared keys and the same key must be used by the Server and all the Clients.<br>

TLS-Crypt-V2 allows each client to use its own unique key, or any other combination of unique vs. pre-shared keys.<br>

With that in mind, Easy-TLS default mode is to create a unique TLS-Crypt-V2 key per X509 Server and X509 Client.<br>

