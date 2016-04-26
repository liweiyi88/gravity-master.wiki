1. Follow the  [Tutorial](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html) to open a EC2 instance and install LAMP.

2. Install GIT

3. Set timezone by updating /etc/php.ini

3. Clone the Repository and install Composer

4. Update dependency library.

4. Config the virtual host. [Tutorial](http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html)
If .htaccess is not working, check /etc/httpd/conf/httpd.conf to update 'AllowOverwrite All'.

5. Update permission to /var/logs, /var/cache, /var/sessions [Tutorial](http://symfony.com/doc/current/book/installation.html)

6. Update permission to /web/uploads


***

Clone new package and subdomain.

1. After cloning the package from github, it needs to update the Linux User group to the new package (e.g. assign www as the user group), otherwise you can't download composer.

