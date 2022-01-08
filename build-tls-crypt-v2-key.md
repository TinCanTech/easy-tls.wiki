This page describes how to build a TLS-Crypt-v2 key

### Build a SERVER TLS-Crypt-V2 key
- Command line:<br>
  - `./easytls build-tls-crypt-v2-server <server-name>`<br>
- Options:
  - `--inline` - Create a corresponding `inline` file.

### Build a CLIENT TLS-Crypt-V2 key
- **Command line**:<br>
  - `./easytls build-tls-crypt-v2-server <server-name> <client-name>`
- **Options**:
  - `--inline` Create a corresponding `.inline` file.
  - `--sub-key=<NAME>` Create a **TLS-Crypt-V2-Client-Sub-key** file.
  - `--custom-group=<GROUP-NAME>` Use a **Custom-Group**
- **`filter-addresses`**
  - Appended to the end of the command.
  - Hardware-addresses: `AA:BB:CC:11:22:33`
  - Internet-addresses V4: `1.2.3.0/24`, `1.2.3.4/32` (Address/mask must be valid for Easy-TLS)
  - Internet-addresses V6: `2001:a:b:c::/64`, 2001:a:b:c::c0ff:ee/128` (Address/mask must be valid for Easy-TLS)

### Bonus
- In No-CA mode the peer-fingerprints have been automatically shared.