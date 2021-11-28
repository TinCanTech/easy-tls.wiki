This page explains the Easy-TLS hierarchy and requirements

# Required: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls)
You must use `easytls`, so, this must be the **Root**.<br>
Does **not** require `root` access.

- Generate OpenVPN TLS keys, for use with: `--tla-auth`, `--tls-crypt` & `--tls-crypt-v2`.<br>
    - Specifically, generate extended key `metadata` for TLS-Crypt-V2 Keys.
- Generate various types of OpenVPN compatible `.inline` files.
- Maintain the integrity of certificate and key status.
- Requires: Easy-RSA 3.0.5+, OpenVPN 2.5+, OpenSSL 1.1+

> ## Required: [**`easytls-cryptv2-verify.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.sh)<br>
> This script executes various security tests on TLS-Crypt-V2 Key `metadata`. (Optionally, X509 certificates)
> - **Requires**: [**`easytls-metadata.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-metadata.lib)
> - Optional: `N/A`
> - Does **not** require `root` access. (Although, that is the easy option)
> - Windows requires Easy-RSA 3.0.5+
> - Optionally requires OpenSSL 1.1+

>> ### Optional: [**`easytls-client-connect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-connect.sh)<br>
>> - **Requires**: [**`easytls-metadata.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-metadata.lib)
>> - Optional: [**`easytls-conntrac.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-conntrac.lib)
>> - Does **not** require `root` access. (Although, that is the easy option)
>> - Windows requires Easy-RSA 3.0.5+

>> ### Optional: [**`easytls-client-disconnect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-disconnect.sh)<br>
>> - **Requires**: `N/A`
>> - Optional: [**`easytls-conntrac.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-conntrac.lib)
>> - Does **not** require `root` access. (Although, that is the easy option)
>> - Windows requires Easy-RSA 3.0.5+

