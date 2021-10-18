

Following are the Changes to the **Configuration file** `prosody.cfg.lua` :  <br>
<br>
Path : `/etc/prosody/prosody.cfg.lua`  <br>
* Give admin privileges to your user by adding the user in the `admins = {admin1@localhost}` (syntax is user_name@localhost)
* Set `c2s_require_encryption = false`
* Replace `log = {}` with <br>
```
log = {
    debug = "/var/log/prosody/prosody.log"; 
    error = "/var/log/prosody/prosody.err";   
}
```
* Set (Component should be indented w.r.t VirtualHost <br>
&nbsp;&nbsp;VirtualHost "localhost" <br>
 &nbsp;&nbsp;&nbsp;&nbsp;Component "pubsub.localhost" "pubsub" <br>

* In modules enabled, inside admin interfaces uncomment admin_telnet <br>
<br>
<br>

**Starting Prosody Server** <br>

1. `sudo /etc/init.d/prosody start` <br>
2. `sudo telnet localhost 5582` <br>

* Register a user admin1@localhost with the prosody server from the terminal.
* Enter `user:create("admin1@localhost","your_password")`


**For Debugging** <br>

Check Prosody Server Log File : `/var/log/prosody/prosody.log` <br>
Inside the admin telnet interface enter the command module:list() and confirm if `tls` is present in localhost list. <br>
help command gives the list of all commands that can be given to this interface.<br>






