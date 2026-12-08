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


scripting
{
# simple script that can welcome you and show your disks and memory in one execution 

file name- /myinfo.sh
create a text file then edit with sudo nano then the file name          # name the file so it can be organised and readable 
echo "Hello, brazil"
echo "frosty"
echo "192.168.0.67"
echo "--- Disk ---"
df -h /
echo "--- Memory ---"
free -h

# exit
# add chmod command so you can be able to execute it 
nano chmod 
adding the chmod command as all it is right now is a file that can be executed 





}

 
