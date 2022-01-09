# Easy-TLS temporary directory
The temporary directory is used by Easy-TLS server scripts to share TLS-Crypt-V2 key metadata.<br>
- From `easytls-cryptv2-verify.sh` 
  - To `easytls-client-connect.sh` and `easytls-client-disconnect.sh`.

Recommended settings are: <br>
* **Linux** using `systemd` <br>
  Use `/tmp` which is protected by `systemd`**:**`PrivateTmp=true` <br>
  Configure: `./easytls config tmp.dir /tmp` (This is set by default) <br>

* **Linux** using `sysV` <br>
  Use `/var/easytls` (Any subdirectory of `/var` is suitable) <br>
  Configure: `./easytls config tmp.dir /var/easytls` <br>
  This directory must be created by root: `sudo mkdir /var/easytls` <br>

* **Windows** <br>
  Use `C:\Windows\Temp` (This is set by default, any directory is suitable) <br>

For a busy Server, it may be more suitable to locate the temporary directory on a virtual media.