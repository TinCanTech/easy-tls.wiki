This page describes how a Server can use Easy-TLS to build their own self-signed certificate/key pair and inline file for use with OpenVPN<br>

Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) and [**`easytls-openssl.cnf`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-openssl.cnf) to a new folder.
## Easy-TLS **No-CA** mode
* Easy-TLS in **No-CA** mode does **not** require an Easy-RSA PKI<br>
  Also see: [**Quick Start guide: Server Only Full CA mode**](https://github.com/TinCanTech/easy-tls/wiki/04-=-Quick-Start-Full-No-CA-mode)
### Use Easy-TLS in **No-CA** mode as a Server only
1. Initialise Easy-TLS in **No-CA** mode: **`./easytls init-tls no-ca`**<br>
2. Create your self-signed **Server** X509 certificate: **`./easytls self-sign-server wiscii`**<br>
Instead of `wiscii` use your Server name.

    This will create your public certificate and private key pair:
    - `./pki/easytls/wiscii.crt`<br>
    - `./pki/easytls/wiscii.key`<br>

    This will also generate your unique fingerprint:
    - `./pki/easytls/wiscii.fpr`<br>
      This is the **only** data which you must share with your Clients.<br>

    This will also generate your OpenVPN `inline` file:
    - `./pki/easytls/wiscii.inline`<br>

You must now contact your Clients to get their Client fingerprints.<br>
Then add those fingerprints to your Server `inline` file.<br>

3. Add your the Client fingerprints to your Server `inline` file:<br>
    - Open your `inline` file in a text editor and locate this section:
    ```
    <peer-fingerprint>
     * Replace this line with your peer's fingerprint *
    </peer-fingerprint>
    ```  
    - Add the Client fingerprints:
    ```
    <peer-fingerprint>
    60:94:4E:25:E8:F3:87:34:23:66:D3:24:0C:92:75:FA:A3:27:56:B8:D9:1D:DB:64:87:21:F5:56:7A:8D:4A:3D
    8F:95:E2:F2:E4:3B:69:9A:E5:CD:33:90:A3:7B:C8:FA:AB:6E:52:59:AE:0F:21:7C:A1:D8:DC:CE:8D:BA:6A:97
    </peer-fingerprint>
    ```

You can now use your `inline` file in an OpenVPN configuration file for your Clients to connect to your Server.


