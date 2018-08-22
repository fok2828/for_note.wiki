## Prepare job:
Environment: Ubuntu 16.04 LTS

## Prerequisite
#### Create a new sudo user
* `sudo adduser foo`    
* `sudo usermod -aG sudo foo`    
* `sudo vim /etc/sudoers`   add `foo ALL=(ALL:ALL) ALL` after `root ALL=(ALL:ALL) ALL`    

#### open port from firewall
* `sudo /etc/init.d/ufw start`    
* `sudo ufw enable`    
* `sudo ufw allow 80/tcp`    
* `sudo ufw allow 443/tcp`    
* `sudo ufw allow 22/tcp`    

#### Install docker
* `sudo apt-get update`    
* `sudo apt-get install -y docker.io`    
* `sudo docker pull ubuntu`    
* `docker run -i -t -u 0 --name apachessl --hostname apachessl -p 80:80 -p2201:22 -p 443:443 ubuntu`    

#### Install something in docker
* `passwd`    then, add user.    
* `sudo apt-get update`    
* `sudo apt-get install vim`    
* `sudo apt-get install git`    
* `sudo apt-get install net-tools`    
* `sudo apt-get install apache2` turn on /etc/init.d/apache2 start    
* `sudo apt-get install ssh` turn on /etc/init.d/apache2 start    
* `sudo apt-get install python3-all`    
* `sudo apt-get install python3-pip`    
* `sudo apt-get install python-pip python-dev build-essential`    
* `python -m pip install --upgrade pip`    
* `python -m pip install --upgrade virtualenv`    
* `sudo virtualenv /var/www/linebot`    


### Ref Link
#### ssl
https://certbot.eff.org/lets-encrypt/ubuntuxenial-apache
#### Allow root login
https://askubuntu.com/questions/951581/how-to-enable-ssh-root-access-ubuntu-16-04/951583


Environment: CentOS 7     
[set up all the thing I need](initial_job)

https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-14-04
