It appears this new standard is required to use SSH Key Auth with Ubuntu 22.04 LTS+

_The solution for me was to use ECDSA algorithm for creating the keypair._

_You can create it with this command: ssh-keygen -t ecdsa -b 521 (521 is the maximum and recommended key size)._

https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-22-04

https://askubuntu.com/questions/1409733/ubuntu-22-04-lts-ssh-server-refuses-auth-key-works-fine-on-20-04-lts