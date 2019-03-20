Welcome to the dockerfile wiki!

Twistlock non-readonly paths:    
* "/var/run"   
* "/tmp"   
* "/var/log"   
* "/var/lib/twistlock"    
* "/data/"


|Host|Docker|Note|
|----|------|----|
|/twistlock_console/var/lib/twistlock-config/twistlock.cfg||Configuration file|
|/twistlock_console/var/lib/twistlock/|/var/lib/twistlock||
|/twistlock_console/config/|/var/lib/twistlock-config||
|/dev/log|/dev/log|Logging|


