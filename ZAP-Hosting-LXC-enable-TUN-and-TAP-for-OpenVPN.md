From ZAP Wiki

# Activate Tun
First of all the network driver TUN must be activated. This step is not required for root servers. To do this you have to create a new file called tunscript.sh in the /usr/sbin folder.

`nano /usr/sbin/tunscript.sh `

Insert the following lines afterwards:

`#!/bin/bash`

`mkdir /dev/net`

`mknod /dev/net/tun c 10 200`

`chmod 0666 /dev/net/tun`

Save the file by pressing 'STRG+O', then 'Y' and finally press 'Enter'. To exit the file press 'CTRL+X'.

After that run the following command:

`chmod +x /usr/sbin/tunscript.sh`

Once you have done this, run crontab -e and select the nano editor [1]. Add this line to the end of the file: `@reboot /usr/sbin/tunscript.sh || exit 1`

Save the file by pressing 'STRG+O', then 'Y' and finally press 'Enter'. To exit the file press 'CTRL+X'.

You should then be able to continue after a restart.