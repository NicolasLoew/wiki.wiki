This happens sometimes with (NAT)VPS that have only a little amount of RAM.

append to /etc/fstab (64M should be enough for most cases)

`none /run tmpfs defaults,size=64M 0 0` 

`mount -o remount /run` #mount /run again

`df -h /run` #check df again