# Setting up SSH Keys on a new VPS (Ubuntu)

This script can be used for easier setup: https://github.com/NicolasLoew/vps/blob/master/setupvps.sh


## 1. Generating a ssh key (e.g. using MobaXTerm)

Generate a new SSH Key using e.g. MobaXTerm or via cli:

`ssh-keygen`

Public key is usually named smth like _id_rsa.pub_

Private Key file is usually named smth like _xxx.ppk_ (keep safe)

## 2. Create ~/.ssh directory (or check if it already exists and create it, if it doesn't)

`mkdir -p ~/.ssh`

## 3. Authorized Keys and CHMOD

Test if authorized_keys exists and create it if not.
`echo test >> ~/.ssh/authorized_keys`

CHMOD

` chmod -R go= ~/.ssh`

`cd .ssh`

Now add public key (ctrl+O and ctrl+X to save and exit)
`sudo nano authorized_keys`
   
`sudo service ssh restart`

`sudo service sshd restart`

## Edit SSHD Config in order to allow SSH Key auth only

Edit according to the sample below; save and exit.

`sudo nano /etc/ssh/sshd_config`
   
#change port
   
#add    

#PermitRootLogin no

#MaxAuthTries 3

#PubkeyAuthentication yes

#PasswordAuthentication no

#ChallengeResponseAuthentication no

#with Ubuntu 24 or later ChallengeResponseAuthentication no is replaced by KbdInteractiveAuthentication no

## 4. Restart SSH and SSHD for changes to take effect

`sudo systemctl restart ssh`

`service ssh restart`

`sudo service sshd restart`

`sudo service sshd status`


