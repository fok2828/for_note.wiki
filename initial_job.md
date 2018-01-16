## Update yum
`sudo yum -update`    
`sudo yum install wget`    

## Add User ([ref Link](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-a-centos-7-server))
`sudo adduser test`    
`sudo passwd test`    
`sudo usermod -aG wheel test` (create sudo right for user `test`)    

## Install git
`sudo yum install git`    

## Install SSH
`sudo yum install openssh openssh-server openssh-clients openssl-libs`    
`sudo systemctl restart sshd.service`    

## Install httpd ([firewall ref Link](https://www.phpini.com/linux/rhel-centos-enable-firewall-ports))
`sudo yum install httpd`  
`sudo systemctl start firewalld`  
`sudo firewall-cmd --permanent --add-port=80/tcp`     
`sudo firewall-cmd --permanent --add-port=443/tcp`    
`sudo firewall-cmd --permanent --add-port=3306/tcp`    
`sudo firewall-cmd --permanent --add-port=22/tcp`    
`sudo firewall-cmd --reload`    
`sudo firewall-cmd --list-all` (check if success, or `netstat -tulpn`)    

## Install MySQL 5.7  (Ref Link [click here](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-centos-7))    
`sudo wget https://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm`    
`sudo md5sum mysql57-community-release-el7-9.noarch.rpm`    
`sudo rpm -ivh mysql57-community-release-el7-9.noarch.rpm`    
`sudo yum install mysql-server`    
`sudo systemctl start mysqld`  (To activate mysql server)    
`sudo systemctl status mysqld` (Check if mysql server has been activated)    
`sudo grep 'temporary password' /var/log/mysqld.log` (Write down the temporary password)     
`sudo mysql_secure_installation`  (Re-set root password)    
[Create User and Find root password](create_user_find_password)    

## Install python3 (Ref Link [click here](http://ask.xmodulo.com/install-python3-centos.html))    
`sudo yum -y install yum-utils`    
`sudo yum groupinstall development`    
`sudo yum install https://centos7.iuscommunity.org/ius-release.rpm`     
`sudo yum install python36u`    
`sudo yum install python36u-pip`    
`sudo yum install python36u-devel`    

## Install PHP 5.6  (Ref Link [click here](https://www.phpini.com/php/rhel-7-centos-7-yum-%E5%AE%89%E8%A3%9D-php-5-5-5-6-5-7))    
`sudo wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`    
`sudo wget http://rpms.famillecollet.com/enterprise/remi-release-7.rpm`    
`sudo rpm -Uvh remi-release-7*.rpm epel-release-7*.rpm`    
`sudo vi /etc/yum.repos.d/remi.repo`  (set enable=1 at remi and remi-php56)        
`sudo yum install php php-mysql php-gd`     
`sudo yum install php-mbstring`    
`sudo yum install php-dom`   