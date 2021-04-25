# Using Easy-TLS in Windows

* You must install Easy-RSA v3 which provides the shell to run all the scripts.

* Use `EasyRSA-Start.bat` to start the shell and then use `./easytls` from the prompt.

* Use Easy-TLS interactive menus.

* Using the Server Verify and Client-Connect scripts also requires the Easy-RSA shell.<br>

  Here is a working example of `easytls-cryptv2-verify.sh` for Windblows..<br>
  https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-verify.bat<br>

  Here is a working example of `easytls-cryptv2-client-connect.sh` for Windows..<br>
  https://github.com/TinCanTech/easy-tls/blob/master/easytls-cryptv2-client-connect.bat<br>

  Please see the REMarks in the batch file for instructions.

* Use `easytls script` interactive menu to write a configuration file for your server.

***

* **Verify**<br>

  * Add these line(s) to your OpenVPN Server config file:
  ```
  tls-crypt-v2-verify /path/to/easytls-cryptv2-verify.bat
  writepid /tmp/easytls-server.pid
  ```
  `/tmp` MUST point to your chosen temporary directory.<br>
  `/easytls-server.pid` is the default file name which Easy-TLS uses.<br>

  * This line MUST be edited in your OpenVPN Server `easytls-cryptv2-verify.bat` file:<br>
  ```
  sh.exe easytls-cryptv2-verify.sh -v -c=et-tdir1 -g=tincantech -t=/tmp >> %LOG_FILE% 2>&1
  ```

  `-c=et-tdir1` MUST point to your working Easy-RSA PKI.<br>
  `-g=tincantech` MUST use your Custom-Group.<br>
  `-t=/tmp` MUST point to your chosen temporary directory.

***

* **Client Connect**<br>

  * Add these line(s) to your OpenVPN Server config file:
  ```
  client-connect /path/to/easytls-cryptv2-client-connect.bat
  ```

  * This line MUST be edited in your OpenVPN Server `easytls-cryptv2-client-connect.bat` file:<br>
  ```
  sh.exe easytls-cryptv2-client-connect.sh -v -p -t=/tmp >> %LOG_FILE% 2>&1
  ```

  `-t=/tmp` MUST point to your chosen temporary directory.