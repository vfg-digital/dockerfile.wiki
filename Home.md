Welcome to the dockerfile wiki!

Twistlock endpoints mapping   
     
|Host|Docker|Note|  
|----|------|----|
|/var/run/docker.sock|/var/run/docker.sock| Socket per comunicare col demone docker |
||/var/lib/twistlock|Twistlock state configuration|
||/var/lib/twistlock/certificates|Where certificates are stored|
||/var/lib/twistlock/scripts/twistlock.cfg|Configuration file|
||/var/lib/twistlock/scripts/twistlock.sh|Setup file|
|/var/lib/twistlock| NFS ||
|/var/lib/twistlock-backup| NFS ||
