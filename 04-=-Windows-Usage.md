# Using Easy-TLS in Windows

* You MUST install **Easy-RSA v3** and **OpenVPN** which provide the shell to run all the scripts.

* `easytls` does NOT support any `PATH` with spaces '` `' in it.<br>
  You need to copy **Easy-RSA v3** directory to your `HOME` directory and install`easytls` there.

* Use `EasyRSA-Start.bat` to start the shell and then use `./easytls` from the prompt.

* Use Easy-TLS interactive menus.

***

* Using the Server Verify and Client-Connect scripts also requires the Easy-RSA shell.

* Use `easytls script` interactive menu to write a configuration file for your server.<br>

  Here is a working example of `easytls-cryptv2-verify.sh` for Windows..<br>
  https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.bat<br>

  Here is a working example of `easytls-cryptv2-client-connect.sh` for Windows..<br>
  https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-client-connect.bat<br>

