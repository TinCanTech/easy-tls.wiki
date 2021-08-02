This page describes how to build and inline a TLS-Crypt-v2 key

These steps **must** be done in the order shown.

### Build a Server TLS-Crypt-V2 key
Use Easy-TLS inter-active `build` menu:
- `./easytls build`
- Select `[3] TLS-Crypt-V2 key for Server    - Advanced TLS-Crypt-v2 Server key`
  - Enter your server common-name. eg: `server`

  Command line to build a TLS-Crypt-v2 key:
  - `./easytls btcv2s <server-name>`

"But wait" I hear you exclaim, "The inter-active menu is not finished!"<br>
The inter-active menu now moves automatically to the `inline` menu.

  - Press enter - You **do** want a _corresponding_ `inline` file.
  - Press enter: You **do** have the private key for this X509 certificate.
  - ~Press enter: You can not use a Diffie-Hellman parameters file in No-CA mode.~
  - Type `yes`: The file you will over-write will be correctly recreated with a TLS-AUTH inline file.

### Build a Client TLS-Crypt-V2 key
Use Easy-TLS inter-active `build` menu:
- `./easytls build`
- Select `[4] TLS-Crypt-V2 key for Client    - Advanced TLS-Crypt-v2 Client key`
  - Enter your **Server** common-name. eg: `server`
  - Enter your **Client** common-name. eg: `alice`
  - Press enter - Use your configured `cusom-group` or the default `EASYTLS`
  - Press enter - This is not a `sub-key`.
  - Press enter - This key will not be locked to hardware.

"But wait" I hear you exclaim, again, "The inter-active menu is not finished!"<br>
The inter-active menu now moves automatically to the `inline` menu.

  - Press enter - You **do** want a _corresponding_ `inline` file.
  - Press enter: You **do** have the private key for this X509 certificate.
  - Press enter: You **do** want to include the client metadata in the inline file.
  - Press enter: You **do not** want to include the hardware addresses in the client metadata.
  - Type `yes`: The file you will over-write will be correctly recreated with a TLS-AUTH inline file.

  Command line to build a Client TLS-Crypt-v2 key:
  - `./easytls btcv2c <server-name> <client-name>`

### Bonus
- In No-CA mode the peer-fingerprints have been automatically shared.