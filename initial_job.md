## Update yum
`sudo yum -update`

## Add User ([ref Link](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-centos-quickstart))
`sudo adduser test`    
`sudo passwd test`    
`sudo usermod -aG wheel test` (create sudo right for user `test`)    

## Install git
`sudo yum install git`    

## Install SSH
`sudo yum install openssh openssh-server openssh-clients openssl-libs`    
`sudo systemctl restart sshd.service`    

## Install httpd
`sudo yum install httpd`  
`sudo systemctl start firewall-cmd`  
`sudo firewall-cmd --permanent --add-port=80/tcp`     
`sudo firewall-cmd --permanent --add-port=443/tcp`    
`sudo firewall-cmd --permanent --add-port=3306/tcp`    
`sudo firewall-cmd --permanent --add-port=22/tcp`    
`sudo firewall-cmd --reload`
`sudo systemctl start httpd`
