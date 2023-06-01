Editing /etc/fstab


You’ll want to remove the mount and chown commands from that script (plexmount.sh), they’re unnecessary since you’re using your fstab.

Try changing your fstab’s last line to the following (switch out the uid and gid to match your user and group, which you can find out by running _id ympker_)

`UUID=8EDE4C27DE4C09C3 /mnt/8EDE4C27DE4C09C3 auto nosuid,nodev,nofail,x-gvfs-show,uid=1000,gid=1000,umask=022 0 1`

https://hostballs.com/t/issue-with-mounting-external-hard-drive-ubuntu-20-04-lts/8620