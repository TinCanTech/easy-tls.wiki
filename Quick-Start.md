## Before you begin: 
  * In **Normal mode**, Easy-TLS requires that you have installed OpenVPN and Easy-RSA.<br>
  * In **No-CA mode**, Easy-TLS only requires that you have installed OpenVPN.<br>
    **Note**: If you are using Windows then Easy-TLS **always** requires Easy-RSA.

### Start like this:
  Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) and [**`easytls-openssl.cnf`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-openssl.cnf) to your Easy-RSA working directory<br>

  Use the following:<br>
  `./easytls init-tls`<br>
  or `./easytls init-tls no-ca`<br>
  `./easytls selfsign` (Specify `init-tls no-ca` to use self-signed certificates)<br>
  `./easytls status`<br>
  `./easytls build`<br>
  `./easytls inline`<br>
  `./easytls remove`<br>
  `./easytls scripts`<br>
  `./easytls help`<br>
  `./easytls help <command>` - Show specific help for `<command>`<br>
  `./easytls help options` - Show options help<br>
  `./easytls help abb` - Show abbreviations<br>
  `./easytls help config` - Show configuration elements<br>

[**Quick start guide: Client only No CA mode**](https://github.com/TinCanTech/easy-tls/wiki/Quick-Start-Client-only-No-CA-mode)

[**Quick start guide: Server only No CA mode**](https://github.com/TinCanTech/easy-tls/wiki/Quick-Start-Server-Only-No-CA-mode)

[**Quick start guide: Full No CA mode**](https://github.com/TinCanTech/easy-tls/wiki/Quick-Start-Full-No-CA-mode)

[**Quick start guide: Normal mode**](https://github.com/TinCanTech/easy-tls/wiki/Quick-Start-Normal-mode)
