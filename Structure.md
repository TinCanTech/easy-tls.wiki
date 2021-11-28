This page explains the Easy-TLS hierarchy

# [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls)
You must use `easytls`, so, this must be the **Root**.

- Generate OpenVPN TLS keys, for use with: `--tla-auth`, `--tls-crypt` & `--tls-crypt-v2`.<br>
    - Specifically, generate extended key `metadata` for TLS-Crypt-V2 Keys.
- Generate various types of OpenVPN compatible `.inline` files.
- Maintain the integrity of certificate and key status.

> ## [**`easytls-cryptv2-verify.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.sh)<br>
> This script executes various tests on TLS-Crypt-V2 Key `metadata`.
> - **Requires**: [**`easytls-metadata.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-metadata.lib)
> - Optional: `N/A`

>> [**`easytls-client-connect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-connect.sh)<br>
>> - **Requires**: [**`easytls-metadata.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-metadata.lib)
>> - Optional: [**`easytls-conntrac.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-conntrac.lib)

>> [**`easytls-client-disconnect.sh`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-client-disconnect.sh)<br>
>> - **Requires**: `N/A`
>> - Optional: [**`easytls-conntrac.lib`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-conntrac.lib)

