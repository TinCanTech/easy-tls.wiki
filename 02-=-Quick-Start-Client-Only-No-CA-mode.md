This page describes how a Client can use Easy-TLS to build their own self-signed certificate/key pair and inline file for use with OpenVPN.<br>

Download: [**`easytls`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls) and [**`easytls-openssl.cnf`**](https://github.com/TinCanTech/easy-tls/blob/master/easytls-openssl.cnf) to a new folder.
## Easy-TLS **No-CA** mode
* Easy-TLS in **No-CA** mode does **not** require an Easy-RSA PKI<br>
### Use Easy-TLS in **No-CA** mode as a Client only
1. Initialise Easy-TLS in **No-CA** mode: **`./easytls init-tls no-ca`**<br>
2. Create your self-signed **client** X509 certificate: **`./easytls self-sign-client alice`**<br>
Instead of `alice` use your own name.<br>

    This will create your public certificate and private key pair:
    - `./pki/easytls/alice.crt`<br>
    - `./pki/easytls/alice.key`<br>

    This will also generate your unique fingerprint:
    - `./pki/easytls/alice.fpr`<br>
    This is the **only** data which you must share with your Server.<br>

    This will also generate your OpenVPN `inline` file:
    - `./pki/easytls/alice.inline`<br>

You must now contact your Server administrator to get the Server fingerprint.<br>
Then add that fingerprint to your Client `inline` file.<br>

3. Add your the Server fingerprint to your Client `inline` file:<br>
    - Open your `inline` file in a text editor and locate this section:
    ```
    <peer-fingerprint>
     * Replace this line with your peer's fingerprint *
    </peer-fingerprint>
    ```  
    - Add the Server fingerprint:
    ```
    <peer-fingerprint>
    60:94:4E:25:E8:F3:87:34:23:66:D3:24:0C:92:75:FA:A3:27:56:B8:D9:1D:DB:64:87:21:F5:56:7A:8D:4A:3D
    </peer-fingerprint>
    ```

You can now use your `inline` file in an OpenVPN configuration file to connect to your server.