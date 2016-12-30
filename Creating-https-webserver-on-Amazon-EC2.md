##Summary

Guide to setting up an Amazon EC2 server running a secure webserver.

##Steps

* Create EC2 instance.  This version used when writing this doc.
 ![ami](https://github.com/stevekay/misc-notes/blob/master/ami.PNG)
 ```ShellSession
 # uname -a
 Linux ip-172-31-44-99 4.4.35-33.55.amzn1.x86_64 #1 SMP Tue Dec 6 20:30:04 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
 ```

* Set security group to permit inbound ssh (from your ISP's subnet), plus inbound http+https from anywhere.

 Ports | Protocol | Source | launch-wizard-3
 :---: | :------: | :----: | :-------------:
 80 | tcp | 0.0.0.0/0 | ✔
 22 | tcp | 12.34.56.0/24 | ✔
 443 | tcp | 0.0.0.0/0 | ✔

* Ensure your domain 'A' record points at the public IP of your EC2 instance.

 ```ShellSession
 # getent hosts www.mydomain.co.uk 
 12.34.56.78 www.mydomain.co.uk
 # curl -w "\n" http://169.254.169.254/latest/meta-data/public-ipv4
 12.34.56.78
 #
 ```

* Install httpd, mod_ssl and git.

 ```ShellSession
 # yum install -q -y httpd mod_ssl git
 #
 ```

* Configure httpd to *also* listen on 443 for https, rather than just 80 for http.

 ```ShellSession
 # sed -i '/^Listen 80/a Listen 443' /etc/httpd/conf/httpd.conf
 #
 ```



* Install Let's Encrypt

 ```ShellSession
 # git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
 #
 ```

* Configure Let's Encrypt

 ```ShellSession 
 # /opt/letsencrypt/letsencrypt-auto --debug --domains www.mydomain.co.uk --email myname@myemail.co.uk
 Bootstrapping dependencies via Amazon Linux...
 yum is /usr/bin/yum
 Loaded plugins: priorities, update-motd, upgrade-helper
 ...
 #
 ```


* Edit `/etc/httpd/conf/httpd.conf`
 - add Listen 443
 - add VirtualHost section

<VirtualHost 52.209.197.95:443>
        ServerAdmin webmaster@hostmauritius.com
        ServerName www.hpjc.co.uk:443
        DocumentRoot /var/www/hpjc
        <Directory />
                Options FollowSymLinks
                AllowOverride None
        </Directory>
        <Directory /var/www/www.hostmauritius.com/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride None
                Order allow,deny
                allow from all
        </Directory>
        ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
        <Directory "/usr/lib/cgi-bin">
                AllowOverride None
                Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                Order allow,deny
                Allow from all
        </Directory>
        ErrorLog /var/log/apache2/error.log
        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn
        CustomLog /var/log/apache2/ssl_access.log combined
        Alias /doc/ "/usr/share/doc/"
        <Directory "/usr/share/doc/">
                Options Indexes MultiViews FollowSymLinks
                AllowOverride None
                Order deny,allow
                Deny from all
                Allow from 127.0.0.0/255.0.0.0 ::1/128
        </Directory>
        SSLEngine on
</VirtualHost>

## Links

URL | Title
--- | -----
[https://letsencrypt.org/](https://letsencrypt.org/) | Let's Encrypt 
[https://aws.amazon.com/console/](https://aws.amazon.com/console/) | Amazon Web Services console



