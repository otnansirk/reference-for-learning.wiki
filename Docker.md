1. **Remove unused images**.
   Copy and create new file `cleanimages.sh` then paste this command to file and run `./cleanimages.sh`
```
#!/bin/bash

CHECK_NONE=`docker images | grep -i none | awk '{print $3}'`
if [[ -z "$CHECK_NONE" ]];
then echo "no untagged docker"
else for i in $CHECK_NONE; do docker rmi --force $i; done
fi
```
