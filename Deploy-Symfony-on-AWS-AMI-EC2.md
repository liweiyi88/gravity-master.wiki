1. Follow the  [Tutorial](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html) to open a EC2 instance and install LAMP.

2. install GIT

3. modify the /etc/php.ini to set the timezone

3. Clone the Repository and install Composer

4. Config the virtual host. [Tutorial](http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html)
If .htaccess is not working, check /etc/httpd/conf/httpd.conf to update 'AllowOverwrite All'.

5. update the permission to /var/logs, /var/cache, /var/sessions. [Tutorial](http://symfony.com/doc/current/book/installation.html)
