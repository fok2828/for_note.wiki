The ref links are clear enough, just note something I encountered when I deploy them.    
1. Remember to change the user(www-data) of the socket file    
2. Do not forget to remove nginx config files if they have the same port with same server name    
3. Remember to add IP or server name in `ALLOWED_HOSTS` to django setting.py file    
4. Check log of nginx(`/var/log/nginx/error.log`)

Ref:    
https://www.linode.com/docs/web-servers/nginx/deploy-django-applications-using-uwsgi-and-nginx-on-ubuntu-14-04/    
https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-14-04
    
    
After you finish deploying, follow the following link to set ssl    

Ref:    
https://certbot.eff.org/lets-encrypt/ubuntuxenial-apache