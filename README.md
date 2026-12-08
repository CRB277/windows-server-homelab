# windows-server-homelab

confoig
{
host r730
name-frosty 192.168.0.67
user brazil

}

ssh
 activation on debian server 
 {
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl status ssh        # should say "active (running)" – press q to exit
ip -br a      # should say the ip adress of the server and other eno's 

all that needed is to then copy the ip adress on the ip grab and use another system and type 
username@192.168.0.67 then the password 
 }

 
