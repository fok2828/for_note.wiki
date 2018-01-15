##  How to reset root password    
1.  find the temporary password    
    *  find temporary password from log:    
        `sudo cat /var/log/mysqld.log | grep 'temporary password'`    
    *  login MySQL and change the password with MySQL commands:    
        `mysql -uroot -h127.0.0.1 -p -P3306`    
        `ALTER USER 'root'@'localhost' IDENTIFIED BY '12345678';`    
1.  Another way to change the root password if don't have temporary password, [Click Here](http://crashmag.net/resetting-the-root-password-for-mysql-running-on-rhel-or-centos)

##  How to create a new user([ref link](https://dev.mysql.com/doc/refman/5.7/en/adding-users.html))    
1.  Create user    
    `CREATE USER 'test'@'%' IDENTIFIED BY '123456';`    
    *  test is the user for connecting to MySQL    
    *  % means which database could connect    
    *  123456 means user's password     
1.  Add privileges for the user    
    `GRANT ALL PRIVILEGES ON *.* TO 'test'@'%';`    
    `GRANT ALL PRIVILEGES ON *.* TO 'test'@'%';`    
    *  ALL PRIVILEGES could separate to SELECT,INSERT,UPDATE,DELETE,CREATE,DROP    
    *  First * means which database    
    *  % means which IP or domain name could connect by this account    
1.    Refresh  
    `FLUSH PRIVILEGES;`